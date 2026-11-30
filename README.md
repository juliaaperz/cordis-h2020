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

Para clasificar utilizamos un pipeline con StandardScaler y regresión logística. Probamos C = 0,01, 0,1 y 1, seleccionando la configuración mediante macro-F1 de validación en nivel 2. La mejor combinación fue Word2Vec de 300 dimensiones y C = 0,1, con un macro-F1 de validación de . El escalado se ajustó únicamente con entrenamiento.
Para clasificar utilizamos un pipeline con StandardScaler y regresión logística. Probamos C = 0,01, 0,1 y 1, seleccionando la configuración mediante macro-F1 de validación en nivel 2. La mejor combinación fue Word2Vec de 300 dimensiones y C = 0,1, con un macro-F1 de validación de 0,286. El escalado se ajustó únicamente con entrenamiento.

### 4.3. Embeddings contextuales (BERT congelado)
<!-- María -->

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
| Word2Vec | 512 | 0,2 | 0,302 |
| TF-IDF | 512 | 0,5 | 0,357 |
| BERT con media | 256 | 0,2 | 0,309 |

La red sobre TF-IDF obtuvo el mayor macro-F1 de validación entre las alternativas probadas. La red sobre Word2Vec mejoró el resultado de la regresión logística sobre esa misma representación: 0,302 frente a 0,286.

Seleccionamos los hiperparámetros con validación en nivel 2 y los reutilizamos para entrenar una red independiente de nivel 1. El conjunto de test se reservó para generar las predicciones finales, sin utilizarlo para elegir configuraciones.

Para analizar el sobreajuste registramos la pérdida de entrenamiento, la pérdida de validación y el macro-F1 de validación en cada época. Un descenso de la pérdida de entrenamiento acompañado de un aumento de la pérdida de validación puede indicar sobreajuste. Utilizamos dropout, weight_decay y parada temprana para limitarlo.

En estos experimentos usamos CrossEntropyLoss sin pesos por clase, por lo que cada ejemplo contribuye por igual a la pérdida. Si las clases están desequilibradas, las más frecuentes pueden influir más en el entrenamiento, mientras que el macro-F1 da el mismo peso a cada clase. Esta es una posible limitación, pero no hemos realizado una comparación con pérdida ponderada que permita atribuirle la diferencia respecto a la regresión logística sobre TF-IDF. La configuración de la red y su regularización también pueden influir. Como mejora futura, proponemos evaluar pesos calculados únicamente con las etiquetas de entrenamiento y seleccionar la alternativa mediante validación.

#### Curvas de aprendizaje

Las siguientes curvas corresponden a las configuraciones seleccionadas para nivel 2.

![Curvas de la red sobre Word2Vec](figuras/w2v_mlp_curvas.png)

![Curvas de la red sobre TF-IDF](figuras/tfidf_mlp_curvas.png)

![Curvas de la red sobre BERT](figuras/bert_mlp_curvas.png)

### 5.3. Fine-tuning de un Transformer
<!-- María -->

## 6. Evaluación comparativa
<!-- Julia -->
### 6.1. Comparación de representaciones y modelos (nivel 2)
### 6.2. Nivel 1 (6 clases)
### 6.3. Incertidumbre del test
### 6.4. Análisis de errores

## 7. Extensión: ¿ayuda la jerarquía?

Comparamos una regresión logística que predice directamente las categorías de nivel 2
con una cascada que predice la raíz y aplica una regresión logística específica de esa raíz.
Ambas usan TF-IDF de unigramas, ajustado solo con entrenamiento, y la configuración
seleccionada en validación en el notebook 02 (C=10 y pesos balanceados).
La extensión parte del notebook 06 compartido por el equipo y reutiliza el
preprocesamiento del notebook 02. Los clasificadores planos se volvieron a
entrenar para esta comparación. La ejecución se realizó con scikit-learn 1.9.1.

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

### Variante suave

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

## 9. Cómo reproducir los resultados
1. Copiar `projects.xlsx` y `SciVocCodes.xlsx` en `data/`.
2. `pip install -r requirements.txt`
3. Ejecutar los notebooks en orden (01 → 06). El 04 se ejecuta en Google Colab.

## Contribuciones
