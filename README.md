# Análisis temático de proyectos H2020

Proyecto final de Procesamiento de Datos (Máster en Ingeniería de Telecomunicación).

Equipo: Julia Pérez, Lucía Mora, Lucía Fournier y María Sánchez.

> Este README es el informe del proyecto. Cada una redacta la sección de su bloque.

## 1. Problema y conjunto de datos

El objetivo es clasificar proyectos de investigación del programa Horizonte 2020 en su **área
científica** a partir del **resumen** del proyecto. Es un problema de clasificación de texto
multiclase con clases muy desbalanceadas.

Los datos (`projects.xlsx`) contienen **35.378 proyectos** financiados por la Comisión Europea, con
19 variables: identificador, título, resumen, fechas, coste, contribución de la UE, país coordinador,
códigos EuroSciVoc, publicaciones y patentes. Proceden del portal de datos abiertos de la UE
(CORDIS). La jerarquía de categorías está en `SciVocCodes.xlsx` (1.013 términos).

Como entrada de los modelos usamos solo el texto del resumen (`summary`), que no tiene ningún
valor ausente.

## 2. Construcción de la etiqueta (nivel 2 de EuroSciVoc)

EuroSciVoc es una jerarquía de hasta seis niveles. Cada proyecto tiene una lista de códigos, y en
`SciVocCodes.xlsx` cada código tiene su camino completo desde la raíz (`full_code`). Por ejemplo,
`/21/35/155` corresponde a *medical and health sciences / basic medicine / immunology*: el primer
elemento del camino es la categoría de nivel 1 y el segundo, la de nivel 2.

Siguiendo el enunciado:
- recorremos los códigos de cada proyecto **en orden** y nos quedamos con el **primero** que llega
  al nivel 2;
- ignoramos los códigos que no están en la jerarquía o que no llegan al nivel 2;
- descartamos los proyectos sin ningún código válido.

Ejemplo (proyecto 115843): sus códigos son `[155, 56306972, 325, 137, 1609]`. El primero da
*basic medicine* (nivel 2) y *medical and health sciences* (nivel 1). Los demás pertenecen también
a *health sciences* y *biological sciences*; estas áreas las guardamos como **categorías
descartadas** porque las usamos en el análisis de errores (sección 6.4).

| Comprobación | Resultado | Enunciado |
|---|---|---|
| Proyectos conservados | 31.982 (90,40 %) | aprox. 90,31 % |
| Clases de nivel 2 | 39 | — |
| Clases de nivel 1 | 6 | 6 |
| Proyectos con todos sus códigos en la misma área de nivel 2 | 32,2 % | aprox. 32 % |

Conservamos unos 30 proyectos más que la referencia del enunciado. No hemos encontrado la causa,
pero la diferencia (0,09 %) no afecta a los resultados.

El último dato es importante: **dos de cada tres proyectos pertenecen a varias áreas**, y la
etiqueta que predecimos es solo la primera de ellas. Esto pone un techo al rendimiento que puede
alcanzar cualquier modelo.

**Partición.** Dividimos los datos una sola vez en **train (70 %, 22.386)**, **validación (15 %,
4.798)** y **test (15 %, 4.798)**, de forma estratificada por la etiqueta de nivel 2 y con semilla
fija (`random_state=42`). Todo el equipo usa la misma partición (`resultados/particion.csv`). Los
hiperparámetros se eligen con validación y el test solo se usa al final. Para el nivel 1 usamos la
misma partición.

## 3. Análisis exploratorio

**Distribución de las clases.** Las clases están muy desbalanceadas: la mayor (*biological
sciences*, 3.464 proyectos) tiene **385 veces** más proyectos que la menor (*other medical
sciences*, 9 proyectos), y 7 de las 39 clases tienen menos de 100 proyectos. En nivel 1 domina
*natural sciences* (12.523 proyectos), mientras que *agricultural sciences* solo tiene 647.

![Clases de nivel 2](figuras/eda_clases_nivel2.png)

![Clases de nivel 1](figuras/eda_clases_nivel1.png)

**Modelo de referencia (baseline).** Un clasificador que siempre predice la clase más frecuente de
train:

| | Accuracy | Macro-F1 |
|---|---|---|
| Nivel 2 (siempre *biological sciences*) | 0,108 | 0,005 |
| Nivel 1 (siempre *natural sciences*) | 0,392 | 0,094 |

En nivel 1 acierta casi el 40 % sin aprender nada, pero su macro-F1 es prácticamente cero. Por eso
usamos el **macro-F1** como métrica principal y no la accuracy.

**Longitud de los resúmenes.** Los resúmenes son bastante homogéneos: mediana de 276 palabras
(máximo 587). Hay 18 resúmenes casi vacíos (menos de 20 palabras); los mantenemos porque son muy
pocos.

![Longitud de los resúmenes](figuras/eda_longitud_resumenes.png)

**Proyectos por año y por país.** La mayoría de los proyectos empiezan entre 2015 y 2021. Los
países que más proyectos coordinan son Reino Unido, España, Alemania, Francia e Italia.

![Proyectos por año y país](figuras/eda_anio_pais.png)

**Texto.** Este análisis se hace solo con train. Los términos más frecuentes (*project*, *research*,
*new*, *development*) aparecen en casi todos los resúmenes y no distinguen áreas: funcionan como
palabras vacías propias de este corpus, y en el TF-IDF las eliminamos con `max_df`. En cambio, por
clase sí aparece el tema: *cells*, *immune* o *drug* en *basic medicine*, y *climate* o *water* en
ciencias de la tierra.

![Términos más frecuentes](figuras/eda_terminos_frecuentes.png)

![Nube de palabras](figuras/eda_nube_palabras.png)

Al revisar ejemplos por clase encontramos también etiquetas discutibles: un proyecto de tours
turísticos en coche eléctrico con vídeo 360° está etiquetado como *earth and related environmental
sciences*. Es una muestra de que parte de los errores de los modelos se deberá al ruido de las
etiquetas y no a los modelos.

## 4. Representaciones del texto
### 4.1. TF-IDF

Usamos solo el resumen de cada proyecto. Pasamos el texto a minúsculas y lo tokenizamos con
`wordpunct_tokenize` de NLTK. Conservamos los tokens alfabéticos de al menos tres caracteres,
eliminamos las palabras vacías en inglés y aplicamos el lematizador WordNet. Por ejemplo,
*networks* pasa a *network*.

Ajustamos el vocabulario y los pesos IDF solo con el conjunto de entrenamiento. Usamos
`min_df=5` para descartar términos que aparecen en menos de cinco resúmenes y `max_df=0.5`
para descartar los que aparecen en más de la mitad. Aplicamos frecuencia sublineal
(`1 + log(tf)`) y normalización L2. Probamos unigramas y la combinación de unigramas y
bigramas. La configuración elegida usa unigramas y da una matriz dispersa de unas 18.830
columnas. Validación y prueba se transforman con el mismo vectorizador.

### 4.2. Word2Vec

Entrenamos Word2Vec únicamente con los resúmenes del conjunto de entrenamiento para aprender representaciones adaptadas al vocabulario científico del corpus. Frente a utilizar embeddings generales preentrenados, esta opción permite aprender relaciones propias de nuestros textos, aunque depende de la cantidad y frecuencia de los términos disponibles.

El preprocesado consiste en pasar a minúsculas, tokenizar, eliminar stopwords del inglés y lematizar. Conservamos únicamente palabras alfabéticas de más de dos caracteres.

Probamos vectores de 100 y 300 dimensiones, con ventana de contexto de 5, frecuencia mínima de 5 y 10 épocas de entrenamiento. El vocabulario obtenido contiene 24.887 palabras.

Representamos cada resumen mediante la media de los vectores de sus palabras conocidas. Así obtenemos un vector de tamaño fijo, aunque perdemos el orden de las palabras. Las palabras fuera del vocabulario (OOV) se ignoran al calcular la media. Si no hay ninguna palabra conocida, se utiliza un vector de ceros.

El porcentaje de tokens OOV fue del 3,5 % en validación y del 3,4 % en test. No se observaron resúmenes sin palabras conocidas.

Para clasificar utilizamos un pipeline con StandardScaler y regresión logística. Probamos C = 0,01, 0,1 y 1, seleccionando la configuración mediante macro-F1 de validación en nivel 2. La mejor combinación fue Word2Vec de 300 dimensiones y C = 0,1, con un macro-F1 de validación de 0,284. El escalado se ajustó únicamente con entrenamiento.

### 4.3. Embeddings contextuales (BERT congelado)

Aquí usamos un Transformer preentrenado (encoder-only) solo como extractor de características, sin tocar sus pesos. A diferencia de TF-IDF (donde cada dimensión es una palabra) o Word2Vec (un vector fijo por palabra), en BERT la representación de cada token cambia según el contexto de la frase: *cell* no tiene el mismo vector en un proyecto de biología que en uno de baterías.

Elegimos `bert-base-uncased` (12 capas, vectores de 768 dimensiones). Es el modelo base que vimos en clase y cabe sin problemas en la GPU gratuita de Colab para poder afinarlo luego en la sección 5.3, así comparamos los dos enfoques manteniendo exactamente la misma arquitectura.

**Longitud de los resúmenes.** BERT tiene un límite estricto de 512 tokens. Como su tokenizador divide las palabras raras en sub-palabras (`photovoltaic` → `photo`, `##vol`, `##taic`), el conteo de palabras de la sección 3 no nos vale y tuvimos que volver a medirlo. La mediana es de 366 tokens por resumen y solo un 0,1 % pasa de 512. Por eso cortamos por el final y nos quedamos con los primeros 512 tokens (que es donde se resume de qué va el proyecto); siendo tan pocos los casos afectados, no merecía la pena trocear los textos y promediarlos.
![Longitud de los resúmenes en tokens de BERT](figuras/bert_longitud_tokens.png)

**De tokens a un vector por documento.** Como BERT saca un vector por cada token, hay que agruparlos (*pooling*) para tener uno solo por proyecto. Probamos las dos formas estándar:
- **media:** promediar los estados ocultos de la última capa, usando la máscara de atención para ignorar el relleno (*padding*).
- **[CLS]:** quedarse directamente con el vector del token especial que BERT mete al principio de cada secuencia.

Sacamos ambos en la misma pasada usando `model.eval()` y `torch.no_grad()` para no alterar los pesos, y decidimos cuál usar mirando validación.

**Clasificador.** Entrenamos un pipeline con `StandardScaler` (ajustado solo con train) y regresión logística, igual que en Word2Vec (sección 4.2), para que la comparación sea justa y no dependa del clasificador. Probamos `C` de 0,01, 0,1 y 1 optimizando el macro-F1 de validación en el nivel 2.

| Pooling | Mejor C | Macro-F1 de validación |
| :--- | :---: | :---: |
| **media** | 0,01 | **0,302** |
| **[CLS]** | 0,01 | 0,282 |

![Comparación de los dos tipos de pooling](figuras/bert_pooling.png)

Nos quedamos con **media y C = 0,01**. Tiene sentido que gane la media: sin reentrenar el modelo, el token `[CLS]` sigue arrastrando la representación de la tarea original con la que se preentrenó BERT, mientras que la media recoge información de toda la frase. Cabría esperar que esta diferencia se redujera al afinar los pesos en la sección 5.3, aunque no llegamos a comprobarlo. Que salga la `C` más baja también cuadra: al trabajar con 768 dimensiones densas hace falta regularizar bastante para no sobreajustar.

Guardamos estos vectores promediados en Drive (`emb_media_*.npy`, respetando el orden de `orden_*.csv`) para reutilizarlos en la red neuronal de la sección 5.2 y ahorrar tiempo de cómputo.

## 5. Modelos
### 5.1. Regresión logística

Entrenamos una regresión logística multiclase con los vectores TF-IDF. En el nivel 2
probamos 12 combinaciones de representación (unigramas o unigramas con bigramas),
regularización (`C` de 1, 10 o 100) y pesos por clase (uniformes o balanceados).
Elegimos por macro-F1 de validación, que da el mismo peso a cada clase. Los pesos
balanceados aumentan la importancia de las clases con menos ejemplos durante el
entrenamiento.

En la búsqueda del notebook 02, la mejor configuración fue unigramas, `C=10` y
`class_weight="balanced"`, con un macro-F1 de validación de 0,396. Con bigramas,
la mejor combinación llegó a 0,393. La clasificación de nivel 1 se entrenó por
separado con la misma configuración y la misma partición.

![Búsqueda de hiperparámetros de la regresión logística](figuras/tfidf_logreg_validacion.png)

Al volver a entrenar con esa configuración, el macro-F1 de validación del nivel 2
fue 0,397. La tabla recoge los resultados de los CSV que lee el notebook 05.

| Etiqueta | Accuracy en validación | Macro-F1 en validación | Accuracy en prueba | Macro-F1 en prueba |
|---|---:|---:|---:|---:|
| Nivel 2 (39 clases) | 0,520 | 0,397 | 0,503 | 0,377 |
| Nivel 1 (6 clases) | 0,658 | 0,605 | 0,651 | 0,602 |
### 5.2. Red neuronal en PyTorch

Aplicamos una red neuronal a tres representaciones de los resúmenes: Word2Vec, TF-IDF y embeddings congelados de BERT con pooling de media. Los embeddings de BERT se utilizan como entrada; no se ajustan los pesos de BERT.

La arquitectura es:

Entrada → capa lineal → ReLU → Dropout → capa lineal de salida.

La capa de salida tiene una neurona por clase. Probamos cuatro configuraciones, combinando 256 o 512 neuronas ocultas con dropout de 0,2 o 0,5.

Utilizamos entropía cruzada (CrossEntropyLoss), optimizador Adam, tasa de aprendizaje de 0,001, weight_decay de 0,0001 y lotes de 128 ejemplos. Entrenamos durante un máximo de 50 épocas, con parada temprana tras 5 épocas sin mejora del macro-F1 de validación. Al terminar, recuperamos los pesos de la mejor época.

Para TF-IDF utilizamos min_df=5, max_df=0.5 y sublinear_tf=True. Estandarizamos Word2Vec y BERT con StandardScaler ajustado únicamente sobre entrenamiento. TF-IDF conserva su normalización L2.

Las mejores configuraciones para nivel 2 fueron:

| Representación | Neuronas ocultas | Dropout | Macro-F1 de validación |
|---|---:|---:|---:|
| Word2Vec | 512 | 0,2 | 0,304 |
| TF-IDF | 512 | 0,2 | 0,354 |
| BERT con media | 256 | 0,2 | 0,307 |

La red sobre TF-IDF obtuvo el mayor macro-F1 de validación entre las tres representaciones probadas con la red. La red sobre Word2Vec mejoró el resultado de la regresión logística sobre esa misma representación: 0,304 frente a 0,284.

Seleccionamos los hiperparámetros con validación en nivel 2 y los reutilizamos para entrenar una red independiente de nivel 1. El conjunto de test se reservó para generar las predicciones finales, sin utilizarlo para elegir configuraciones.

Para analizar el sobreajuste registramos la pérdida de entrenamiento, la pérdida de validación y el macro-F1 de validación en cada época. Un descenso de la pérdida de entrenamiento acompañado de un aumento de la pérdida de validación puede indicar sobreajuste. Utilizamos dropout, weight_decay y parada temprana para limitarlo.

En estos experimentos usamos CrossEntropyLoss sin pesos por clase, por lo que cada ejemplo contribuye por igual a la pérdida. Si las clases están desequilibradas, las más frecuentes pueden influir más en el entrenamiento, mientras que el macro-F1 da el mismo peso a cada clase. Esta es una posible limitación, pero no hemos realizado una comparación con pérdida ponderada que permita atribuirle la diferencia respecto a la regresión logística sobre TF-IDF. La configuración de la red y su regularización también pueden influir. Como mejora futura, proponemos evaluar pesos calculados únicamente con las etiquetas de entrenamiento y seleccionar la alternativa mediante validación.

#### Curvas de aprendizaje

Las siguientes curvas corresponden a las configuraciones seleccionadas para nivel 2.

![Curvas de la red sobre Word2Vec](figuras/w2v_mlp_curvas.png)

![Curvas de la red sobre TF-IDF](figuras/tfidf_mlp_curvas.png)

![Curvas de la red sobre BERT](figuras/bert_mlp_curvas.png)

### 5.3. Fine-tuning de un Transformer

En este bloque usamos el mismo `bert-base-uncased`, pero descongelando sus pesos. Con el modelo congelado (sección 4.3), BERT saca vectores genéricos que no saben nada de las categorías EuroSciVoc y todo el peso de aprender la tarea recae en la regresión logística. Al usar `AutoModelForSequenceClassification` (que añade una capa lineal de 768 al número de clases sobre el token `[CLS]`) y entrenar toda la red con nuestras etiquetas, forzamos a que las capas internas de BERT se reajusten para separar nuestras clases.

**Configuración.** Montamos un bucle de entrenamiento en PyTorch con `AdamW` (`weight_decay = 0,01`), entropía cruzada, `max_length = 512`, *batch size* de 16 y un máximo de 3 épocas. Activamos precisión mixta (`autocast` en `float16` con `GradScaler`) para no quedarnos sin memoria en la T4 de Colab y acelerar las épocas. El *learning rate* es muy bajo, del orden de `1e-5`, para ajustar los pesos poco a poco sin destrozar el conocimiento previo del modelo.

**Selección del learning rate y de la época.** Evaluamos en validación al terminar cada época y guardamos los pesos de la mejor (con *early stopping* de paciencia 1 sobre el macro-F1 de validación). Probamos dos *learning rates*:

| Época | Macro-F1 val (lr = 2e-5) | Macro-F1 val (lr = 3e-5) |
| :---: | :---: | :---: |
| 1 | 0,305 | 0,326 |
| 2 | 0,366 | 0,359 |
| 3 | 0,385 | **0,423** |

Nos quedamos con `3e-5`. Las dos curvas se cruzan (en la época 2 va por delante `2e-5`), así que el criterio fue el mejor macro-F1 alcanzado en validación y no el de una época concreta. Para el nivel 1 entrenamos directamente con estos mismos hiperparámetros, sin hacer otra búsqueda aparte.

![Curvas de aprendizaje del fine-tuning](figuras/bert_finetune_curvas.png)

**Lectura de las curvas.** Con los dos *learning rates* la pérdida de entrenamiento cae con fuerza (de 2,11 a 1,22 con `2e-5` y de 2,02 a 1,17 con `3e-5`), pero la de validación también baja en las tres épocas, aunque cada vez menos (1,68 → 1,51 → 1,49 y 1,61 → 1,51 → 1,49), y el macro-F1 de validación sigue subiendo hasta el final. Es decir, el modelo todavía no ha empezado a sobreajustar: el tope de 3 épocas lo pusimos nosotras por el tiempo de GPU disponible, no porque dejara de mejorar, así que con más épocas probablemente habríamos sacado algo más. Aun así, conviene tener en cuenta que la pérdida y el macro-F1 miran cosas distintas: la pérdida penaliza lo calibradas que están las probabilidades (si el modelo se confía demasiado y falla, sube mucho), mientras que el macro-F1 solo evalúa la clase predicha tras el `argmax`. Un modelo puede empezar a descalibrarse antes de que caiga su acierto en clasificación, y por eso usamos el macro-F1 como criterio para guardar el mejor checkpoint.

**Resultados**

| Etiqueta | Macro-F1 en validación | Accuracy en prueba | Macro-F1 en prueba |
| :--- | :---: | :---: | :---: |
| **Nivel 2 (39 clases)** | 0,423 | 0,579 | **0,423** |
| **Nivel 1 (6 clases)** | 0,653 | 0,709 | **0,660** |

Respecto a BERT congelado (sección 4.3), subimos de 0,289 a 0,423 de macro-F1 en nivel 2 y de 0,569 a 0,660 en nivel 1. El salto se nota mucho más en el nivel 2: separar 39 subáreas específicas requiere adaptar las representaciones internas del modelo, mientras que para distinguir 6 grandes áreas generales los vectores preentrenados ya daban una base aceptable.

**Coste computacional.** Extraer los embeddings congelados fue una sola pasada *forward* sobre los 31.982 resúmenes: **4,4 minutos** en la T4 de Colab (181 s de entrenamiento, 42 de validación y 41 de test), y de esa misma pasada salen los dos *poolings*, que quedan guardados en disco y se reutilizan en cualquier modelo posterior, como la red de la sección 5.2. Cada ejecución de *fine-tuning*, en cambio, son unos 642 segundos por época, **32 minutos** las tres, y hubo que repetirla tres veces (los dos *learning rates* de nivel 2 y una más para nivel 1): **más de hora y media de GPU** para obtener un modelo que solo sirve para esta tarea y este nivel.

**Desbalance.** Entrenamos con entropía cruzada estándar sin pesos por clase (como en la red de la sección 5.2, pero al contrario que en la regresión logística con TF-IDF). Aunque la media sube bastante, el problema de las clases minoritarias sigue ahí: sigue habiendo categorías con F1 = 0 que el modelo casi nunca predice (sección 6.4). La mejora viene de acertar mucho más en las clases frecuentes. Lo lógico habría sido probar una *weighted cross-entropy*, pero por límite de tiempo de GPU en Colab no llegamos a ejecutarlo.

**Limitaciones.** Por tiempo de cómputo solo ajustamos el *learning rate*, dejando fijos el tamaño de lote y las 3 épocas, y sin usar *warmup* ni planificación del learning rate. Tampoco llegamos a probar variantes entrenadas específicamente en textos científicos como SciBERT, que probablemente encajarían mejor con este corpus. Además, al comparar 4.3 y 5.3 no estamos aislando al 100 % el efecto de descongelar BERT, ya que también cambia el clasificador final (regresión logística frente a la capa lineal sobre `[CLS]`).

## 6. Evaluación comparativa

Todos los modelos se evalúan en el notebook `05_evaluacion.ipynb` con el mismo código. Cada notebook
guarda sus predicciones en `resultados/` (`<modelo>_<nivel>_<conjunto>.csv`) y el 05 las lee todas,
así que ningún modelo se evalúa de forma distinta a los demás. El mejor modelo se elige con el
macro-F1 de **validación**; el test solo se usa para dar el resultado final y su incertidumbre.

**Métricas.** La métrica principal es el **macro-F1**: la media del F1 de las 39 clases, todas con el
mismo peso. Con clases tan desbalanceadas, la accuracy engaña (el baseline ya llega al 39 % en nivel 1,
sección 3), mientras que el macro-F1 solo es alto si el modelo funciona también en las clases pequeñas.
Damos la accuracy como dato complementario y el F1 por clase en el análisis de errores (sección 6.4).

### 6.1. Comparación de representaciones y modelos (nivel 2)

| Modelo | Representación | Clasificador | Macro-F1 val | Accuracy test | Macro-F1 test (IC 95 %) |
|---|---|---|---:|---:|---|
| `bert_finetune` | BERT (fine-tuning) | capa lineal + BERT | 0,423 | 0,579 | **0,423** (0,399–0,451) |
| `tfidf_logreg` | TF-IDF | regresión logística | 0,397 | 0,503 | 0,377 (0,359–0,400) |
| `tfidf_mlp` | TF-IDF | red PyTorch | 0,354 | 0,489 | 0,356 (0,337–0,380) |
| `bert_mlp` | BERT congelado | red PyTorch | 0,307 | 0,442 | 0,290 (0,273–0,311) |
| `bert_logreg` | BERT congelado | regresión logística | 0,302 | 0,449 | 0,289 (0,270–0,311) |
| `w2v_logreg` | Word2Vec | regresión logística | 0,284 | 0,445 | 0,280 (0,264–0,299) |
| `w2v_mlp` | Word2Vec | red PyTorch | 0,304 | 0,445 | 0,278 (0,262–0,296) |
| baseline | — | clase mayoritaria | 0,005 | 0,108 | 0,005 |

![Macro-F1 en test de todos los modelos](figuras/eval_modelos_nivel2.png)

Todos los modelos superan con mucho al baseline. Lo que sale de la comparación:

- **El fine-tuning de BERT es el mejor modelo**, y la diferencia con el segundo (TF-IDF + regresión
  logística) es significativa: +0,046 de macro-F1, con un intervalo del 95 % de (0,021–0,069).
- **Representaciones.** Con el mismo clasificador (regresión logística), TF-IDF supera a Word2Vec
  (+0,098) y a BERT congelado (+0,088), y las dos diferencias son significativas. Word2Vec y BERT
  congelado quedan empatados (−0,010, intervalo de −0,030 a 0,009).
- **BERT solo funciona si se ajusta.** Usado como extractor de características, BERT no mejora a TF-IDF:
  sus pesos se entrenaron con texto general y la media de los vectores de los tokens diluye los términos
  técnicos que distinguen unas áreas de otras. Con fine-tuning pasa de 0,289 a 0,423 (+0,13). TF-IDF, en
  cambio, se queda justo con esas palabras específicas de cada área (sección 5.1). Además, el enunciado
  avisa de que las etiquetas se propusieron con herramientas automáticas a partir del propio texto, lo
  que puede favorecer a las representaciones basadas en palabras.
- **Algoritmos.** La red de PyTorch no mejora a la regresión logística con ninguna representación
  (`evaluacion_algoritmos.csv`). Con Word2Vec y BERT congelado quedan empatadas (diferencias de −0,002 y
  +0,001), y con TF-IDF la red es algo peor (−0,022, intervalo de −0,037 a −0,008). Una posible causa
  es que la red se entrena sin pesos por clase y la regresión logística con `class_weight="balanced"`
  (sección 5.2). Con más de 22.000 ejemplos y una representación ya buena, el modelo lineal es suficiente.

### 6.2. Nivel 1 (6 clases)

Repetimos todos los modelos con la etiqueta de nivel 1, con la misma configuración elegida en nivel 2 y
la misma partición (no se ha ajustado nada mirando el nivel 1).

| Modelo | Macro-F1 test nivel 2 | Macro-F1 test nivel 1 (IC 95 %) |
|---|---:|---|
| `bert_finetune` | 0,423 | **0,660** (0,640–0,681) |
| `tfidf_logreg` | 0,377 | 0,602 (0,582–0,621) |
| `tfidf_mlp` | 0,356 | 0,592 (0,569–0,613) |
| `w2v_mlp` | 0,278 | 0,580 (0,559–0,600) |
| `w2v_logreg` | 0,280 | 0,572 (0,549–0,594) |
| `bert_logreg` | 0,289 | 0,569 (0,549–0,589) |
| `bert_mlp` | 0,290 | 0,567 (0,546–0,587) |
| baseline | 0,005 | 0,094 |

Para ver si cambia el ranking de **las tres representaciones**, las comparamos con el mismo clasificador
(regresión logística):

| Comparación | Diferencia nivel 2 (IC 95 %) | Diferencia nivel 1 (IC 95 %) |
|---|---|---|
| TF-IDF − Word2Vec | +0,098 (0,079–0,117) | +0,030 (0,008–0,051) |
| TF-IDF − BERT congelado | +0,088 (0,070–0,108) | +0,033 (0,013–0,054) |
| Word2Vec − BERT congelado | −0,010 (−0,030–0,009) | +0,003 (−0,015–0,024) |

![Representaciones en nivel 1 y nivel 2](figuras/eval_representaciones_niveles.png)

**El ranking no cambia**: TF-IDF sigue primero y Word2Vec y BERT congelado siguen empatados. Lo que
cambia es la distancia. En nivel 1 la ventaja de TF-IDF se reduce a la tercera parte (de unos 0,09 a unos
0,03), aunque sigue siendo significativa. Tiene sentido: separar 6 grandes áreas (medicina, ingeniería,
humanidades...) es más fácil y basta con una idea general del tema, que también capturan los embeddings
densos. Las diferencias entre representaciones aparecen sobre todo al distinguir subáreas parecidas.

En la tabla de todos los modelos, las redes sobre Word2Vec y BERT cambian de posición respecto al nivel 2,
pero esos cambios son menores que la incertidumbre y no los interpretamos. El fine-tuning sigue siendo el
mejor también en nivel 1 (accuracy de 0,709).

### 6.3. Incertidumbre del test

El test tiene 4.798 proyectos: con otros 4.798 las métricas saldrían algo distintas. Para medirlo
usamos **bootstrap**: remuestreamos el test con reemplazamiento 1.000 veces, recalculamos el macro-F1 y nos
quedamos con el intervalo que contiene el 95 % de los valores. Todos los intervalos de este informe están
calculados así.

- El intervalo de cada modelo tiene un semiancho de entre **±0,017 y ±0,026** de macro-F1.
- Para comparar dos modelos usamos **bootstrap emparejado**: en cada remuestreo se usan los mismos
  proyectos para los dos y se calcula la diferencia. Si el intervalo de la diferencia contiene el 0, no
  podemos decir que un modelo sea mejor que el otro.
- El semiancho de esas diferencias va de unos **±0,015** (modelos parecidos, como la red y la regresión
  logística sobre TF-IDF) a unos **±0,025** (modelos muy distintos). **Criterio que aplicamos: una
  diferencia de macro-F1 menor que 0,02–0,025 no la interpretamos** si su intervalo emparejado contiene el 0.

Con este criterio, las conclusiones de las secciones 6.1 y 6.2 son las que se sostienen: el fine-tuning es
mejor que todo lo demás, TF-IDF es mejor que Word2Vec y BERT congelado en los dos niveles, y entre Word2Vec
y BERT congelado no hay diferencia.

Una parte de la incertidumbre viene de las clases muy pequeñas. *Other medical sciences* tiene un solo
proyecto en test, y otras cinco clases tienen 14 o menos. Su F1 salta entre 0 y valores altos según qué
proyectos caigan en cada remuestreo, y como en el macro-F1 pesan lo mismo que las grandes, ensanchan el
intervalo.

### 6.4. Análisis de errores

Analizamos el mejor modelo (fine-tuning de BERT, nivel 2).

**F1 por clase.** El F1 va de 0 a 0,68 y depende sobre todo del tamaño de la clase (correlación de
Spearman de 0,85 entre el F1 y el número de proyectos de test). Las 6 clases con F1 = 0 son de las más
pequeñas, con 14 proyectos o menos en test: *agricultural biotechnology*, *environmental biotechnology*,
*other humanities*, *industrial biotechnology*, *media and communications* y *other medical sciences*. El
fine-tuning no usa pesos por clase, así que el modelo casi nunca predice estas clases. Las mejores
(*medical biotechnology*, *biological sciences*, *political sciences*) están entre 0,65 y 0,68.

![F1 por clase del mejor modelo](figuras/eval_f1_por_clase.png)

**Matriz de confusión.** Ordenamos las clases por su categoría de nivel 1, así las hermanas quedan juntas.
Las líneas grises separan las 6 raíces.

![Matriz de confusión normalizada](figuras/eval_matriz_confusion.png)

**¿Dónde están los errores?** Clasificamos cada error en tres tipos:
- **Categoría descartada**: el modelo predice otra de las áreas de nivel 2 a las que también pertenece el
  proyecto (sección 2). No es un error real: es el coste de quedarnos con una sola etiqueta.
- **Hermana**: no es una descartada, pero es de la misma categoría de nivel 1 (por ejemplo, *basic
  medicine* frente a *clinical medicine*). Es un error razonable.
- **No relacionada**: ni descartada ni hermana.

| Modelo | Errores | Categoría descartada | Hermana | No relacionada |
|---|---:|---:|---:|---:|
| `bert_finetune` | 2.021 | **52,2 %** | 16,1 % | 31,8 % |
| `tfidf_logreg` | 2.384 | 50,4 % | 17,0 % | 32,6 % |
| `tfidf_mlp` | 2.452 | 45,5 % | 17,7 % | 36,8 % |
| `bert_logreg` | 2.643 | 47,1 % | 18,6 % | 34,3 % |
| `bert_mlp` | 2.677 | 46,8 % | 17,9 % | 35,3 % |
| `w2v_logreg` | 2.662 | 45,8 % | 18,6 % | 35,6 % |
| `w2v_mlp` | 2.662 | 46,2 % | 19,0 % | 34,8 % |

Este es probablemente el resultado más importante del análisis. **En todos los modelos, alrededor de la
mitad de los errores son predicciones de otra área a la que el proyecto también pertenece.** En el mejor
modelo, el 52 % de los errores son de este tipo y otro 16 % son confusiones entre categorías hermanas, así
que solo un tercio (unos 640 proyectos, el 13 % del test) son fallos sin relación con la etiqueta. Es el
techo que anunciaba el enunciado: buena parte de lo que cuenta como error se debe a la ambigüedad de la
etiqueta y no al modelo. Además, los mejores modelos tienen una proporción algo mayor de errores
"descartada", es decir, cuando fallan suelen fallar hacia otra área válida.

Las confusiones más frecuentes del mejor modelo lo confirman:

| Real | Predicha | Proyectos | ¿Hermanas? |
|---|---|---:|---|
| basic medicine | clinical medicine | 42 | sí |
| biological sciences | clinical medicine | 32 | no |
| basic medicine | biological sciences | 28 | no |
| biological sciences | physical sciences | 27 | sí |
| electrical engineering, electronic engineering, information engineering | environmental engineering | 26 | sí |
| computer and information sciences | electrical engineering, electronic engineering, information engineering | 25 | no |
| economics and business | computer and information sciences | 24 | no |

Varias de las confusiones "no relacionadas" lo son solo para la taxonomía: biología y medicina, o
informática y electrónica, están en raíces distintas de EuroSciVoc (ciencias naturales frente a medicina,
o frente a ingeniería), pero en la práctica muchos proyectos están en la frontera entre las dos. Así que
incluso el tercio de errores "no relacionados" sobreestima los fallos reales del modelo.

## 7. Extensión: ¿ayuda la jerarquía?

Comparamos una regresión logística que predice directamente las categorías de nivel 2
con una cascada que predice la raíz y aplica una regresión logística específica de esa raíz.
Ambas usan TF-IDF de unigramas, ajustado solo con entrenamiento, y la configuración
seleccionada en validación en el notebook 02 (C=10 y pesos balanceados).
Los clasificadores planos se volvieron a entrenar para esta comparación.

| Modelo | Accuracy en validación | Macro-F1 en validación | Accuracy en prueba | Macro-F1 en prueba |
| --- | --- | --- | --- | --- |
| plano | 0,520 | 0,397 | 0,503 | 0,377 |
| jerárquico | 0,485 | 0,361 | 0,471 | 0,343 |
| jerárquico con raíz verdadera (oráculo) | 0,721 | 0,598 | 0,706 | 0,566 |

![Macro-F1 en test](figuras/extension_comparacion.png)

**La jerarquía no mejora la clasificación de nivel 2 en este experimento.**
En prueba, la diferencia de macro-F1 (jerárquico menos plano) fue de −0,035.
El intervalo del 95 % obtenido con 1.000 remuestreos emparejados fue
[−0,047, −0,021]. Como excluye el cero, la diferencia es estadísticamente
significativa y favorece al clasificador plano.

La primera etapa acertó la raíz en el 65,1 % de los proyectos de prueba.
Fallar la raíz explica 1.673 de los 2.537 errores del jerárquico (65,9 %,
aproximadamente el 66 %). Al darle la raíz correcta al segundo clasificador, el macro-F1 sube a 0,566.
En el modelo plano, el 65,3 % de los errores también fueron confusiones entre raíces distintas.

Mayores subidas de F1 por clase: health sciences (+0,031), history and archaeology (+0,029), nanotechnology (+0,016). Mayores bajadas: other engineering and technologies (−0,183), educational sciences (−0,176), animal and dairy science (−0,114).
Estas diferencias por clase son descriptivas y pueden fluctuar en clases con pocos ejemplos.

![Cambios de F1 por clase](figuras/extension_diferencia_por_clase.png)

La comparación mide esta cascada con TF-IDF y regresión logística sobre una única
partición. Además, cada proyecto se evalúa contra una sola etiqueta EuroSciVoc,
aunque algunos proyectos pertenezcan a varias áreas.

### 7.1. Variante suave

En la cascada anterior el segundo clasificador solo considera las subcategorías de
la raíz más probable. En la versión suave, multiplicamos la probabilidad de cada
raíz por la probabilidad de cada subcategoría dentro de ella. Elegimos la
subcategoría con mayor producto. Usamos los mismos modelos y la misma partición.

| Modelo | Macro-F1 en validación | Macro-F1 en prueba |
|---|---:|---:|
| Plano | 0,397 | 0,377 |
| Jerárquico | 0,361 | 0,343 |
| Jerárquico suave | 0,373 | 0,357 |

Frente al jerárquico, la diferencia fue de 0,014 de macro-F1 (IC del 95 % [0,007, 0,021]). El intervalo favorece a la variante suave.
Frente al plano, la diferencia fue de −0,020 de macro-F1 (IC del 95 % [−0,032, −0,009]). El intervalo favorece al modelo plano.

## 8. Conclusiones y limitaciones

**Conclusiones**

1. **El mejor modelo es BERT con fine-tuning**: macro-F1 de 0,423 en nivel 2 y 0,660 en nivel 1. Es el
   único modelo que supera de forma significativa a TF-IDF + regresión logística (+0,046 en nivel 2).
2. **Entre las representaciones fijas gana TF-IDF**, en los dos niveles. Word2Vec y BERT congelado quedan
   empatados y por debajo. Usar un Transformer como extractor de características no basta: hay que
   ajustarlo a la tarea.
3. **El ranking de las representaciones no cambia con la granularidad**, pero en nivel 1 las diferencias
   son tres veces más pequeñas. La representación importa sobre todo para distinguir subáreas parecidas.
4. **La red de PyTorch no mejora a la regresión logística** con ninguna representación.
5. **La jerarquía no ayuda** (sección 7). La cascada pierde 0,035 de macro-F1 frente al clasificador plano,
   porque dos tercios de sus errores vienen de fallar la raíz. La variante suave reduce la pérdida, pero
   sigue sin alcanzar al plano.
6. **Buena parte del error se debe a la etiqueta, no al modelo.** Dos de cada tres proyectos pertenecen a
   varias áreas, y en el mejor modelo el 52 % de los errores son otra de esas áreas y un 16 % más son
   categorías hermanas. Los fallos realmente sin relación son un tercio de los errores (un 13 % del test).

**Limitaciones**

- **Una sola etiqueta por proyecto.** Seguimos la regla del enunciado (la primera categoría válida), que
  pone un techo a cualquier modelo. La formulación multietiqueta sería más fiel al problema real.
- **Ruido en las etiquetas.** Hay etiquetas discutibles (sección 3), y las etiquetas se propusieron con
  herramientas automáticas a partir del propio texto, lo que puede favorecer a las representaciones basadas
  en palabras.
- **Clases muy pequeñas.** Seis clases tienen 14 proyectos o menos en test y el fine-tuning no acierta
  ninguno de ellos (F1 = 0). Además, estas clases hacen más ancho el intervalo del macro-F1.
- **Pesos por clase solo en la regresión logística.** Ni la red de PyTorch ni el fine-tuning usan pesos por
  clase, así que la comparación de algoritmos no es del todo equivalente.
- **Búsqueda de hiperparámetros limitada.** Por el tiempo de GPU en Colab, en el fine-tuning solo probamos
  dos learning rates y un máximo de 3 épocas, y el macro-F1 de validación todavía subía en la última. Los
  clasificadores del paso 2 del jerárquico usan la configuración del plano sin volver a ajustarla.
- **Una única partición.** No usamos validación cruzada porque reentrenar BERT varias veces no era viable.
  La incertidumbre del test la medimos con bootstrap, pero no la variabilidad debida a la partición ni a la
  semilla de entrenamiento: al volver a entrenar las redes en GPU, los resultados cambian en el tercer decimal.

## 9. Cómo reproducir los resultados
1. Copiar `projects.xlsx` y `SciVocCodes.xlsx` en `data/`.
2. `pip install -r requirements.txt`
3. Ejecutar los notebooks en este orden: **01 → 02 → 04 → 03 → 06 → 05**.
   - El 04 se ejecuta en Google Colab con GPU. Guarda en Google Drive los embeddings de BERT congelado
     (`emb_media_*.npy` y `orden_*.csv`, carpeta `cordis_embeddings`). El 03 los necesita para la red sobre
     BERT: en Colab hay que subirlos a `/content/` y en local copiarlos en `data/cordis_embeddings/`.
   - El 06 solo necesita lo que genera el 01 (vuelve a entrenar sus propios clasificadores).
   - El 05 lee las predicciones de todos los modelos en `resultados/`, así que va al final.

## Contribuciones

| Persona | Contribución |
|---|---|
| Julia Pérez | Repositorio y organización del equipo. Construcción de la etiqueta, partición train/val/test, análisis exploratorio y baseline (notebook 01). Evaluación comparativa: métricas, intervalos por bootstrap, nivel 1 y análisis de errores (notebook 05). Redacción de las secciones 1–3, 6 del informe. |
| Lucía Mora | Preprocesado, TF-IDF y regresión logística (notebook 02). Extensión «¿ayuda la jerarquía?», incluida la variante suave (notebook 06). Secciones 4.1, 5.1 y 7 del informe. |
| Lucía Fournier | Word2Vec y red neuronal en PyTorch sobre las tres representaciones (notebook 03). Secciones 4.2 y 5.2 del informe. |
| María Sánchez | Embeddings contextuales de BERT congelado y fine-tuning en Google Colab (notebook 04). Secciones 4.3 y 5.3 del informe. |
