# Análisis temático de proyectos H2020

Proyecto final de Procesamiento de Datos (Máster en Ingeniería de Telecomunicación).

Equipo: Julia Pérez, Lucía Mora, Lucía Fournier y María Sánchez.

Este README es el informe del proyecto. Cada una ha escrito la parte de su bloque (la tabla de
contribuciones está al final). El código está en `notebooks/`, las figuras en `figuras/` y las
predicciones y tablas de resultados en `resultados/`.

## 1. Problema y conjunto de datos

Queremos clasificar proyectos de investigación del programa Horizonte 2020 en su área científica a
partir del resumen del proyecto. Es un problema de clasificación de texto multiclase y, como se ve
en la sección 3, con clases muy desbalanceadas.

Los datos (`projects.xlsx`) tienen 35.378 proyectos financiados por la Comisión Europea y 19
variables: identificador, título, resumen, fechas, coste, contribución de la UE, país coordinador,
códigos EuroSciVoc, publicaciones y patentes, entre otras. Vienen del portal de datos abiertos de la
UE (CORDIS). La jerarquía de categorías está en `SciVocCodes.xlsx`, con 1.013 términos.

Como entrada de los modelos usamos solo el resumen (`summary`), que además no tiene ningún valor
ausente. Hay otras columnas con muchos ausentes, como `masterCall`, `publicationID` o `patentID`,
pero no las usamos.

## 2. Construcción de la etiqueta (nivel 2 de EuroSciVoc)

### 2.1. Cómo la construimos

EuroSciVoc es una jerarquía de hasta seis niveles. Cada proyecto tiene una lista de códigos y, en
`SciVocCodes.xlsx`, cada código tiene su camino completo desde la raíz (`full_code`). Por ejemplo,
`/21/35/155` es *medical and health sciences / basic medicine / immunology*. El primer número del
camino es la categoría de nivel 1 y el segundo, la de nivel 2. Para "subir" un código hasta
el nivel 2 nos basta con quedarnos con el segundo elemento de su camino.

Seguimos la regla del enunciado:

- recorremos los códigos de cada proyecto en orden y nos quedamos con el primero que llega al
  nivel 2;
- ignoramos los códigos que no están en la jerarquía o que no llegan al nivel 2;
- si un proyecto no tiene ningún código válido, lo descartamos.

Por ejemplo, el proyecto 115843 tiene los códigos `[155, 56306972, 325, 137, 1609]`. El primero ya
llega al nivel 2 y da *basic medicine* (nivel 2) y *medical and health sciences* (nivel 1), y
esa es su etiqueta. Sus otros códigos son de *health sciences* y *biological sciences*. Estas áreas
no las tiramos: las guardamos como "categorías descartadas" porque nos hacen falta en el análisis de
errores (sección 6.4).

### 2.2. Comprobaciones

Antes de seguir comprobamos que nos salían los números que da el enunciado:

| Comprobación | Nosotras | Enunciado |
|---|---|---|
| Proyectos conservados | 31.982 (90,40 %) | aprox. 90,31 % |
| Clases de nivel 2 | 39 | no se indica |
| Clases de nivel 1 | 6 | 6 |
| Proyectos con todos sus códigos en la misma área de nivel 2 | 32,2 % | aprox. 32 % |

De los 3.396 proyectos descartados, 3.326 no tienen ningún código y los otros 70 tienen códigos que
no sirven (no están en la jerarquía o no llegan al nivel 2). Nos quedan unos 30 proyectos más que en
la referencia del enunciado (un 0,09 %). No hemos encontrado de dónde sale la diferencia, pero es tan
pequeña que no creemos que cambie las conclusiones.

El último dato de la tabla es importante: dos de cada tres proyectos son de varias áreas a la vez y
nosotras solo predecimos la primera. Esto pone un techo a lo que puede conseguir cualquier modelo, y
se nota mucho en el análisis de errores (sección 6.4).

### 2.3. Partición en train, validación y test

Dividimos los datos una sola vez: train (70 %, 22.386 proyectos), validación (15 %, 4.798) y test
(15 %, 4.798). La partición es estratificada por la etiqueta de nivel 2, para que las clases pequeñas
tengan proyectos en los tres conjuntos, y tiene semilla fija (`random_state=42`) para que salga
siempre igual.

Hicimos una única partición para todo el equipo (`resultados/particion.csv`), así todos los modelos
se comparan sobre los mismos proyectos. La usamos así:

- train, para entrenar los modelos y ajustar todo lo que se aprende de los datos (vocabulario de
  TF-IDF, Word2Vec, escaladores...);
- validación, para elegir hiperparámetros y comparar configuraciones;
- test, solo al final, una vez elegido todo, para dar el resultado definitivo.

Para el nivel 1 usamos exactamente la misma partición.

## 3. Análisis exploratorio

Todo este análisis está en el notebook 01.

### 3.1. Clases

Las clases están muy desbalanceadas. La más grande (*biological sciences*, 3.464 proyectos) tiene
385 veces más proyectos que la más pequeña (*other medical sciences*, 9 proyectos), y 7 de las 39
clases tienen menos de 100 proyectos. En nivel 1 domina *natural sciences* (12.523 proyectos),
mientras que *agricultural sciences* solo tiene 647.

![Clases de nivel 2](figuras/eda_clases_nivel2.png)

![Clases de nivel 1](figuras/eda_clases_nivel1.png)

### 3.2. Baseline

Como referencia usamos un clasificador que siempre predice la clase más frecuente de train:

| | Accuracy | Macro-F1 |
|---|---|---|
| Nivel 2 (siempre *biological sciences*) | 0,108 | 0,005 |
| Nivel 1 (siempre *natural sciences*) | 0,392 | 0,094 |

En nivel 1 acierta casi el 40 % sin aprender nada, pero su macro-F1 es casi cero porque solo acierta
una clase. Por eso usamos el macro-F1 como métrica principal y no la accuracy (sección 6).

### 3.3. Longitud, años y países

Los resúmenes tienen una longitud bastante parecida: la mediana es de 276 palabras y el máximo, 587.
Hay 18 resúmenes casi vacíos (menos de 20 palabras). Los dejamos porque son muy pocos.

![Longitud de los resúmenes](figuras/eda_longitud_resumenes.png)

La mayoría de los proyectos empiezan entre 2015 y 2021, y los países que más proyectos coordinan son
Reino Unido, España, Alemania, Francia e Italia. Estas variables no las usamos para clasificar, pero
nos sirven para conocer los datos.

![Proyectos por año y país](figuras/eda_anio_pais.png)

### 3.4. Texto

Este análisis lo hicimos solo con train, para no mirar validación ni test. Las palabras más
frecuentes (*project*, *research*, *new*, *development*) salen en muchísimos resúmenes y no ayudan a
distinguir áreas: son como palabras vacías propias de este corpus. Por eso en el TF-IDF quitamos las
que aparecen en más de la mitad de los resúmenes (`max_df=0.5`), y el IDF baja el peso del resto
(sección 4.1). Si miramos por clase, detrás de esas palabras generales ya aparece el tema: *cells*,
*immune* o *drug* en *basic medicine*, y *climate* o *water* en ciencias de la tierra.

![Términos más frecuentes](figuras/eda_terminos_frecuentes.png)

![Nube de palabras](figuras/eda_nube_palabras.png)

También leímos algunos resúmenes de cada clase y encontramos cosas raras. Hay etiquetas discutibles:
un proyecto de tours turísticos en coche eléctrico con vídeo de 360 grados está etiquetado como
*earth and related environmental sciences*. Y algunos resúmenes no están del todo limpios: uno
empieza con "TThe" y otro lleva pegado texto de una tabla de participantes. Por eso esperamos que
parte de los errores de los modelos venga de etiquetas así y no de los modelos.

## 4. Representaciones del texto

Probamos tres formas de convertir cada resumen en un vector: TF-IDF, Word2Vec y BERT congelado. En
las tres, todo lo que se aprende de los datos (vocabulario, pesos IDF, vectores de Word2Vec,
escaladores) se ajusta solo con train.

### 4.1. TF-IDF

TF-IDF trata cada resumen como una bolsa de palabras, por lo que primero hay que decidir qué cuenta como
palabra. Seguimos los pasos del notebook de clase Text_Vectorization_I:

1. pasamos a minúsculas y tokenizamos con `wordpunct_tokenize` de NLTK;
2. nos quedamos con los tokens alfabéticos de al menos tres letras (fuera números, puntuación y
   palabras de una o dos letras);
3. quitamos las palabras vacías del inglés (*the*, *of*, *which*...);
4. lematizamos con `WordNetLemmatizer` (por ejemplo, *networks* pasa a *network*).

Elegimos lematizar en vez de hacer stemming porque el lematizador devuelve palabras reales, y así las
palabras más importantes de cada clase (sección 5.1) se pueden leer. Word2Vec usa este mismo
preprocesado (sección 4.2).

El vectorizador se ajusta solo con train, con estos parámetros:

- `min_df=5`: quitamos las palabras que salen en menos de 5 resúmenes (erratas, nombres propios...).
  Es lo mismo que `no_below` en el `filter_extremes` de gensim que usamos en clase.
- `max_df=0.5`: quitamos las que salen en más de la mitad de los resúmenes (*project*, *research*...),
  que son las palabras vacías del dominio que vimos en la sección 3. Equivale a `no_above`.
- `sublinear_tf=True`: usa `1 + log(tf)` en vez de `tf`, para que una palabra repetida 10 veces en un
  resumen no pese 10 veces más.
- Normalización L2, que es la que trae `TfidfVectorizer` por defecto.

Probamos solo palabras sueltas (unigramas) y también palabras sueltas más parejas de palabras
(bigramas, como *climate change* o *machine learning*). Con unigramas el vocabulario tiene 18.829
términos y con bigramas sube a 113.540. En validación los resultados fueron casi iguales (sección
5.1), así que nos quedamos con unigramas, que es más sencillo y mucho más rápido. La matriz es
dispersa (solo el 0,62 % de los valores son distintos de cero). Por eso la guardamos en formato
`scipy.sparse` y nunca la pasamos a una matriz normal. Validación y test se transforman con el mismo
vectorizador ajustado en train.

### 4.2. Word2Vec

Entrenamos Word2Vec nosotras, solo con los resúmenes de train, en vez de usar vectores preentrenados
como GloVe (que vimos en clase). Los resúmenes están llenos de vocabulario científico
(*photovoltaic*, *nanoparticle*, *biomarker*...) que en un modelo general, entrenado con Wikipedia o
noticias, sale poco o nada. Con 22.000 resúmenes pensamos que había texto suficiente para aprender
esas palabras en su contexto. Lo malo es que las palabras que salen poco quedan peor aprendidas.

El preprocesado es el mismo que en TF-IDF (sección 4.1). Después de preprocesar, cada resumen tiene
una mediana de 172 tokens. Las palabras muy repetidas del corpus (*project*, *research*...) aquí no
las quitamos a mano, porque en Word2Vec cada palabra tiene su propio vector.

Probamos vectores de 100 y de 300 dimensiones, con ventana de contexto de 5, frecuencia mínima de 5
(`min_count=5`) y 10 épocas. El vocabulario sale de 24.887 palabras. Para comprobar que los vectores
tenían sentido miramos las palabras más parecidas a algunas palabras: a *solar* le salen
*photovoltaic*, *photovoltaics* o *sunlight*; a *cancer*, *tumour*, *malignancy* o *melanoma*; y a
*quantum*, *qubits*, *qubit* o *topological*. O sea, Word2Vec sí ha aprendido relaciones del
vocabulario científico.

Como hicimos en clase, el vector de cada resumen es la media de los vectores de sus palabras. Así
todos los resúmenes tienen un vector del mismo tamaño, aunque se pierde el orden de las palabras. Las
palabras fuera del vocabulario (OOV), es decir, las que no salen en train o salen menos de 5 veces,
se ignoran al hacer la media. Si un resumen no tuviera ninguna palabra conocida, su vector sería de
ceros, pero no ha pasado con ninguno. Las palabras OOV son el 3,5 % en validación y el 3,4 % en test.

Para clasificar usamos, como en el lab de clasificación, un pipeline con `StandardScaler` y regresión
logística, así el escalado se ajusta solo con train. Elegimos la dimensión y `C` (0,01, 0,1 o 1) con
el macro-F1 de validación en nivel 2. La mejor combinación fue 300 dimensiones y `C = 0,1`, con un
macro-F1 de validación de 0,284. Con 300 dimensiones salió mejor que con 100 para los tres valores de
`C`.

### 4.3. Embeddings contextuales (BERT congelado)

Aquí usamos un Transformer preentrenado de tipo encoder-only (BERT) solo para sacar características,
sin tocar sus pesos. La diferencia con TF-IDF (donde cada dimensión es una palabra) y con Word2Vec (un
vector fijo por palabra) es que en BERT el vector de cada token depende del contexto: *cell* no tiene
el mismo vector en un proyecto de biología que en uno de baterías.

Usamos `bert-base-uncased` (12 capas y vectores de 768 dimensiones). Es el BERT original que vimos en
clase y cabe sin problemas en la GPU gratuita de Colab, lo que nos permite afinarlo después
(sección 5.3) con exactamente la misma arquitectura y comparar los dos enfoques.

A BERT le pasamos el resumen sin preprocesar (sin quitar palabras vacías ni lematizar), como pide el
enunciado. BERT tiene su propio tokenizador y necesita las frases completas para entender el
contexto.

#### Longitud de los resúmenes

BERT admite como máximo 512 tokens, y un token no es lo mismo que una palabra: el tokenizador parte
las palabras poco frecuentes en varios trozos. Por eso no nos valía el conteo de palabras de la
sección 3 y volvimos a medir la longitud con el propio tokenizador. La mediana es de 366 tokens por
resumen, más que las 276 palabras de la sección 3 por esos trozos y porque los signos de puntuación
también cuentan como tokens. Solo un 0,1 % de los resúmenes pasa de 512.

Decidimos cortar por el final y quedarnos con los primeros 512 tokens, porque el principio es donde
se suele explicar de qué va el proyecto. Como afecta a tan pocos resúmenes, no merecía la pena algo
más complicado, como trocear el texto y hacer la media de los trozos.

![Longitud de los resúmenes en tokens de BERT](figuras/bert_longitud_tokens.png)

#### De tokens a un vector por resumen

BERT saca un vector por cada token y hay que juntarlos (pooling) para tener uno solo por
proyecto. Probamos las dos formas habituales:

- media: la media de los vectores de la última capa de todos los tokens reales, usando la máscara de
  atención (`attention_mask`) para no contar el relleno (padding);
- [CLS]: directamente el vector del token especial que BERT pone al principio de cada texto.

Las dos se calculan en la misma pasada, con `model.eval()` y `torch.no_grad()` para no modificar los
pesos.

#### Clasificador

Igual que con Word2Vec (sección 4.2), usamos un pipeline con `StandardScaler` (ajustado solo con
train) y regresión logística, para que la comparación no dependa del clasificador. Elegimos el
pooling y `C` (0,01, 0,1 o 1) con el macro-F1 de validación en nivel 2:

| Pooling | Mejor C | Macro-F1 en validación |
|---|---|---|
| media | 0,01 | 0,302 |
| [CLS] | 0,01 | 0,282 |

![Comparación de los dos tipos de pooling](figuras/bert_pooling.png)

Nos quedamos con la media y `C = 0,01`. La media sale mejor que [CLS] con los tres valores de `C`.
Una posible explicación es que, sin reentrenar BERT, el vector de [CLS] sigue muy ligado a la tarea
con la que se preentrenó, mientras que la media recoge información de todo el texto. Puede que al
afinar el modelo (sección 5.3) esta diferencia se reduzca, pero no lo hemos comprobado. Que gane la
`C` más pequeña también tiene sentido: con 768 dimensiones densas hace falta bastante regularización
para no sobreajustar.

Guardamos los vectores de la media en Drive (`emb_media_*.npy`, en el mismo orden que
`orden_*.csv`) para usarlos también en la red neuronal de la sección 5.2 sin tener que volver a pasar
todos los resúmenes por BERT.

## 5. Modelos

En todos los modelos seguimos el mismo esquema: entrenamos con train, elegimos los hiperparámetros
con el macro-F1 de validación en nivel 2 y usamos el test una sola vez, al final. Para el nivel 1
reutilizamos la configuración elegida en nivel 2, sin volver a buscar nada. Cada notebook guarda sus
predicciones en `resultados/` y todas se evalúan juntas en la sección 6.

### 5.1. Regresión logística sobre TF-IDF

Es el modelo de scikit-learn que vimos en clase y el primero que probamos. Buscamos entre 12
combinaciones con el macro-F1 de validación en nivel 2:

- representación: unigramas, o unigramas y bigramas;
- `C`, la inversa de la regularización (cuanto más pequeña, más regulariza): 1, 10 o 100;
- `class_weight`: pesos uniformes o `"balanced"`. Con `"balanced"`, los errores en las clases
  pequeñas pesan más al entrenar. Como las clases están tan desbalanceadas y medimos con macro-F1
  (todas las clases cuentan igual), esperábamos que ayudara.

No hace falta escalar, porque los vectores de TF-IDF ya están normalizados.

![Búsqueda de hiperparámetros de la regresión logística](figuras/tfidf_logreg_validacion.png)

La mejor configuración fue unigramas, `C=10` y `class_weight="balanced"`, con un macro-F1 de
validación de 0,396. Con bigramas, lo mejor fue 0,393. Como la diferencia es mínima, nos quedamos con
unigramas: el vocabulario es unas 6 veces más pequeño y entrena mucho más rápido. Los pesos
balanceados sí ayudan bastante: sin ellos, lo mejor con unigramas fue 0,360. Además, `C=10` está en
el medio de los valores probados, y no hacía falta probar valores más extremos.

Los resultados de la tabla son los de las predicciones guardadas en `resultados/`, que son las que se
evalúan en la sección 6. El notebook 02 se volvió a ejecutar al final y en esa última ejecución el
macro-F1 de validación sale 0,396 en nivel 2 y 0,602 en nivel 1, en vez de 0,397 y 0,605. Es una
diferencia mucho más pequeña que la incertidumbre que medimos en la sección 6.3.

| Etiqueta | Accuracy en validación | Macro-F1 en validación | Accuracy en test | Macro-F1 en test |
|---|---|---|---|---|
| Nivel 2 (39 clases) | 0,520 | 0,397 | 0,503 | 0,377 |
| Nivel 1 (6 clases) | 0,658 | 0,605 | 0,651 | 0,602 |

Una ventaja de este modelo es que se puede interpretar: tiene un peso por palabra y por clase, y las
palabras con más peso son las que más empujan hacia esa clase. Por ejemplo, en *computer and
information sciences* salen *software*, *data*, *artificial*, *database* o *machine*; en *basic
medicine*, *pharmaceutical*, *antibiotic*, *immune* o *drug*; y en *earth and related environmental
sciences*, *climate*, *aquatic*, *pollution*, *weather* o *soil*. Son palabras con mucho sentido para
cada área: el modelo se fija en el vocabulario propio de cada una.

### 5.2. Red neuronal en PyTorch

Usamos la misma red sobre las tres representaciones: Word2Vec, TF-IDF y los vectores de BERT congelado
con pooling de media. En este último caso los pesos de BERT no se tocan: solo usamos sus vectores como
entrada.

#### Arquitectura y entrenamiento

Es una red como las del notebook DL2_DeepNetworks_PyTorch de clase, con una capa oculta: entrada,
capa lineal, ReLU, dropout y una capa lineal de salida con una neurona por clase. Probamos cuatro
configuraciones: 256 o 512 neuronas ocultas y dropout de 0,2 o 0,5.

- Pérdida: `nn.CrossEntropyLoss`, que ya incluye el softmax.
- Optimizador: Adam con tasa de aprendizaje de 0,001 y `weight_decay` de 0,0001 (regularización L2).
- Mini-lotes de 128 resúmenes, barajados en cada época.
- Un máximo de 50 épocas con parada temprana: después de cada época miramos el macro-F1 de validación
  y guardamos el mejor estado de la red. Si en 5 épocas no mejora, paramos y nos quedamos con los
  pesos de la mejor época. Vigilamos el macro-F1 y no la pérdida porque es la métrica con la que
  comparamos todos los modelos.

Para TF-IDF usamos la misma configuración que en el notebook 02 (`min_df=5`, `max_df=0.5`,
`sublinear_tf=True` y unigramas). Como la matriz es dispersa y muy grande, no la pasamos entera a un
tensor, sino que convertimos cada mini-lote por separado. TF-IDF ya está normalizado y no lo
escalamos. Word2Vec y BERT sí los escalamos con `StandardScaler` ajustado solo con train, igual que en
DL2 se normalizaban las entradas.

#### Resultados en validación

Las mejores configuraciones en nivel 2 fueron:

| Representación | Neuronas ocultas | Dropout | Macro-F1 en validación |
|---|---|---|---|
| Word2Vec | 512 | 0,2 | 0,304 |
| TF-IDF | 512 | 0,2 | 0,354 |
| BERT (media) | 256 | 0,2 | 0,307 |

En las tres representaciones gana el dropout de 0,2, aunque las diferencias entre las cuatro
configuraciones son pequeñas (menos de 0,015 de macro-F1 en cada representación). La red sobre TF-IDF
es la mejor de las tres, igual que pasa con la regresión logística. En validación, la red sobre
Word2Vec saca algo más que la regresión logística sobre Word2Vec (0,304 frente a 0,284), pero en test
esa ventaja desaparece (sección 6.1).

#### Curvas de aprendizaje

Para ver si había sobreajuste guardamos en cada época la pérdida de train, la de validación y el
macro-F1 de validación. Estas son las curvas de las configuraciones elegidas en nivel 2:

![Curvas de la red sobre Word2Vec](figuras/w2v_mlp_curvas.png)

![Curvas de la red sobre TF-IDF](figuras/tfidf_mlp_curvas.png)

![Curvas de la red sobre BERT](figuras/bert_mlp_curvas.png)

En las tres pasa lo mismo: la pérdida de train no para de bajar, pero la de validación llega a su
mínimo pronto (entre la época 3 y la 6) y después empieza a subir, que es la señal típica de
sobreajuste. Con TF-IDF se ve más claro, porque la pérdida de train baja de 0,2. El macro-F1 de
validación, en cambio, sigue subiendo un poco más, y como elegimos por macro-F1, la mejor época es más
tardía: la 9 con Word2Vec, la 15 con TF-IDF y la 10 con BERT. En todos los casos la parada temprana
corta mucho antes del máximo de 50 épocas. Para limitar el sobreajuste usamos el dropout, el
`weight_decay` y la propia parada temprana.

#### Sin pesos por clase

La red se entrena con `CrossEntropyLoss` sin pesos por clase, así que cada resumen cuenta igual en la
pérdida y las clases grandes influyen más. En cambio, el macro-F1 da el mismo peso a cada clase. Puede
ser una de las razones por las que la red no mejora a la regresión logística con pesos balanceados,
pero no lo hemos comprobado: habría que entrenar la red con pesos calculados con las etiquetas de
train y elegir con validación. Lo dejamos como mejora para el futuro.

### 5.3. Fine-tuning de BERT

Ahora usamos el mismo `bert-base-uncased`, pero entrenando también sus pesos. Con BERT congelado
(sección 4.3) los vectores son genéricos, no saben nada de las categorías de EuroSciVoc, y todo el
trabajo de aprender la tarea lo hace la regresión logística. Con `AutoModelForSequenceClassification`
se añade encima de BERT una capa lineal (de 768 al número de clases) que usa el vector de [CLS], y al
entrenar toda la red con nuestras etiquetas las capas internas de BERT también se ajustan para separar
nuestras clases.

#### Configuración

El bucle de entrenamiento es el de los notebooks de PyTorch de clase (`zero_grad`, `backward`,
`step`), con:

- optimizador AdamW con `weight_decay = 0,01` y entropía cruzada como pérdida;
- `max_length = 512` (como en la sección 4.3) y lotes de 16 resúmenes;
- un máximo de 3 épocas;
- precisión mixta (`autocast` en `float16` con `GradScaler`), para que quepa en la memoria de la GPU
  T4 de Colab y cada época vaya más rápido.

El learning rate tiene que ser pequeño (probamos 2e-5 y 3e-5) porque BERT ya sabe mucho del lenguaje
y solo queremos ajustarlo, no estropear lo que ya sabe.

#### Elección del learning rate y de la época

Al acabar cada época evaluamos en validación y guardamos los pesos de la mejor (parada temprana con
paciencia 1 sobre el macro-F1 de validación). Estos son los resultados de los dos learning rates:

| Época | Macro-F1 val (lr = 2e-5) | Macro-F1 val (lr = 3e-5) |
|---|---|---|
| 1 | 0,305 | 0,326 |
| 2 | 0,366 | 0,359 |
| 3 | 0,385 | 0,423 |

Nos quedamos con 3e-5. Las dos curvas se cruzan (en la época 2 va por delante 2e-5), por lo que elegimos
por el mejor macro-F1 de validación conseguido y no por el de una época concreta. Para el nivel 1
entrenamos directamente con estos mismos hiperparámetros, sin hacer otra búsqueda.

![Curvas de aprendizaje del fine-tuning](figuras/bert_finetune_curvas.png)

Con los dos learning rates la pérdida de train baja mucho (de 2,11 a 1,22 con 2e-5 y de 2,02 a 1,17
con 3e-5). La de validación también baja en las tres épocas, aunque cada vez menos (de 1,68 a 1,51 y
1,49 con 2e-5, y de 1,61 a 1,51 y 1,49 con 3e-5), y el macro-F1 de validación sube hasta el final. O
sea, el modelo todavía no había empezado a sobreajustar: el límite de 3 épocas lo pusimos nosotras
por el tiempo de GPU, no porque dejara de mejorar, y probablemente con más épocas habría mejorado algo
más.

En nivel 1 pasa algo distinto: en la tercera época la pérdida de validación sube (de 0,756 a 0,840),
pero el macro-F1 de validación también sube (de 0,639 a 0,653). Es lo mismo que vimos con la red de la
sección 5.2. La pérdida mide lo seguras que son las probabilidades y castiga mucho los errores en los
que el modelo estaba muy seguro, mientras que el macro-F1 solo mira la clase predicha. Por eso
elegimos la época por el macro-F1 y no por la pérdida.

#### Resultados

| Etiqueta | Macro-F1 en validación | Accuracy en test | Macro-F1 en test |
|---|---|---|---|
| Nivel 2 (39 clases) | 0,423 | 0,579 | 0,423 |
| Nivel 1 (6 clases) | 0,653 | 0,709 | 0,660 |

Respecto a BERT congelado con regresión logística, el macro-F1 en test pasa de 0,289 a 0,423 en nivel
2 y de 0,569 a 0,660 en nivel 1. La mejora es mucho mayor en nivel 2. Una posible explicación es que
para separar 39 subáreas hace falta adaptar BERT a la tarea, mientras que para distinguir 6 grandes
áreas los vectores preentrenados ya funcionaban bastante bien.

A cambio, el coste es mucho mayor. Sacar los vectores congelados fue una sola pasada por BERT sobre
los 31.982 resúmenes: 4,4 minutos en la T4 de Colab (181 segundos para train, 42 para validación y 41
para test). De esa misma pasada salen los dos poolings, que quedan guardados en disco y se pueden
reutilizar en cualquier modelo, como la red de la sección 5.2. En cambio, cada época de fine-tuning
tarda unos 642 segundos, 32 minutos las tres, y hubo que hacerlo tres veces (los dos learning rates de
nivel 2 y otra vez para nivel 1). En total, más de hora y media de GPU para un modelo que solo sirve
para esta tarea y este nivel.

#### Desbalance y limitaciones

Igual que la red de la sección 5.2, y al contrario que la regresión logística sobre TF-IDF, entrenamos
con entropía cruzada sin pesos por clase. Aunque el macro-F1 sube bastante, las clases más pequeñas
siguen sin acertarse: sigue habiendo 6 clases con F1 = 0 que el modelo casi nunca predice (sección
6.4). Habría que probar una entropía cruzada con pesos, pero no nos dio tiempo de GPU en Colab.

Por tiempo solo ajustamos el learning rate: el tamaño de lote y las 3 épocas los dejamos fijos, y no
usamos warmup ni ninguna planificación del learning rate. Tampoco probamos modelos entrenados con
textos científicos, como SciBERT, que seguramente encajarían mejor con estos resúmenes. Y al comparar
la sección 4.3 con esta no aislamos del todo el efecto de entrenar BERT, porque también cambia el
clasificador final (regresión logística frente a la capa lineal sobre [CLS]).

## 6. Evaluación comparativa

Todos los modelos se evalúan en el notebook 05 con el mismo código. Cada notebook guarda sus
predicciones en `resultados/` (`<modelo>_<nivel>_<conjunto>.csv`) y el 05 las lee todas. De esta forma,
ningún modelo se evalúa de forma distinta a los demás. El mejor modelo se elige con el macro-F1 de
validación, y el test solo se usa para dar el resultado final y su incertidumbre.

La métrica principal es el macro-F1, que es la media del F1 de todas las clases, todas con el mismo
peso. Con clases tan desbalanceadas la accuracy engaña (el baseline ya llega al 39 % en nivel 1,
sección 3.2), mientras que el macro-F1 solo es alto si el modelo funciona también en las clases
pequeñas. Damos la accuracy como dato complementario y el F1 por clase en el análisis de errores
(sección 6.4).

### 6.1. Comparación de representaciones y modelos (nivel 2)

| Modelo | Representación | Clasificador | Macro-F1 val | Accuracy test | Macro-F1 test (IC 95 %) |
|---|---|---|---|---|---|
| `bert_finetune` | BERT (fine-tuning) | capa lineal sobre BERT | 0,423 | 0,579 | 0,423 (0,399 a 0,451) |
| `tfidf_logreg` | TF-IDF | regresión logística | 0,397 | 0,503 | 0,377 (0,359 a 0,400) |
| `tfidf_mlp` | TF-IDF | red PyTorch | 0,354 | 0,489 | 0,356 (0,337 a 0,380) |
| `bert_mlp` | BERT congelado | red PyTorch | 0,307 | 0,442 | 0,290 (0,273 a 0,311) |
| `bert_logreg` | BERT congelado | regresión logística | 0,302 | 0,449 | 0,289 (0,270 a 0,311) |
| `w2v_logreg` | Word2Vec | regresión logística | 0,284 | 0,445 | 0,280 (0,264 a 0,299) |
| `w2v_mlp` | Word2Vec | red PyTorch | 0,304 | 0,445 | 0,278 (0,262 a 0,296) |
| baseline | ninguna | clase mayoritaria | 0,005 | 0,108 | 0,005 |

![Macro-F1 en test de todos los modelos](figuras/eval_modelos_nivel2.png)

Todos los modelos superan con mucho al baseline. Lo que sacamos de la comparación:

- El fine-tuning de BERT es el mejor modelo, y la diferencia con el segundo (TF-IDF con regresión
  logística) es significativa: +0,046 de macro-F1, con un intervalo del 95 % de 0,021 a 0,069.
- Representaciones: con el mismo clasificador (regresión logística), TF-IDF supera a Word2Vec
  (+0,098) y a BERT congelado (+0,088), y las dos diferencias son significativas. Word2Vec y BERT
  congelado quedan empatados (-0,010, con un intervalo de -0,030 a 0,009). Ojo: de las tres, solo la
  regresión logística con TF-IDF usa pesos balanceados (en validación le daban +0,036, sección 5.1), así
  que parte de esta ventaja puede venir de ahí.
- BERT congelado frente a fine-tuning: usado solo para sacar características, BERT no mejora a TF-IDF.
  Una posible explicación es que sus pesos se entrenaron con texto general y que, al hacer la media de
  los vectores de los tokens, se diluyen las palabras técnicas que distinguen unas áreas de otras. Con
  fine-tuning pasa de 0,289 a 0,423 (+0,13). TF-IDF, en cambio, conserva justo esas palabras propias
  de cada área (sección 5.1). Además, el enunciado avisa de que las etiquetas se pusieron con
  herramientas automáticas a partir del propio texto, y eso puede favorecer a las representaciones
  basadas en palabras.
- Algoritmos: la red de PyTorch no mejora a la regresión logística con ninguna representación
  (`evaluacion_algoritmos.csv`). Con Word2Vec y BERT congelado quedan empatadas (diferencias de -0,002
  y +0,001). En validación la red sobre Word2Vec sí sacaba más (0,304 frente a 0,284, sección 5.2),
  pero en test esa ventaja desaparece. Con TF-IDF la red es algo peor (-0,022, con un intervalo de
  -0,037 a -0,008). Una posible causa es que la red se entrena sin pesos por clase y la regresión
  logística con `class_weight="balanced"` (sección 5.2). Con más de 22.000 ejemplos, un modelo lineal
  parece suficiente para esta tarea.

### 6.2. Nivel 1 (6 clases)

Repetimos todos los modelos con la etiqueta de nivel 1, con la configuración elegida en nivel 2 y la
misma partición (no hemos ajustado nada mirando el nivel 1).

| Modelo | Macro-F1 test nivel 2 | Macro-F1 test nivel 1 (IC 95 %) |
|---|---|---|
| `bert_finetune` | 0,423 | 0,660 (0,640 a 0,681) |
| `tfidf_logreg` | 0,377 | 0,602 (0,582 a 0,621) |
| `tfidf_mlp` | 0,356 | 0,592 (0,569 a 0,613) |
| `w2v_mlp` | 0,278 | 0,580 (0,559 a 0,600) |
| `w2v_logreg` | 0,280 | 0,572 (0,549 a 0,594) |
| `bert_logreg` | 0,289 | 0,569 (0,549 a 0,589) |
| `bert_mlp` | 0,290 | 0,567 (0,546 a 0,587) |
| baseline | 0,005 | 0,094 |

Para ver si cambia el ranking de las tres representaciones, las comparamos con el mismo clasificador
(regresión logística):

| Comparación | Diferencia en nivel 2 (IC 95 %) | Diferencia en nivel 1 (IC 95 %) |
|---|---|---|
| TF-IDF menos Word2Vec | +0,098 (0,079 a 0,117) | +0,030 (0,008 a 0,051) |
| TF-IDF menos BERT congelado | +0,088 (0,070 a 0,108) | +0,033 (0,013 a 0,054) |
| Word2Vec menos BERT congelado | -0,010 (-0,030 a 0,009) | +0,003 (-0,015 a 0,024) |

![Representaciones en nivel 1 y nivel 2](figuras/eval_representaciones_niveles.png)

El ranking no cambia: TF-IDF sigue primero y Word2Vec y BERT congelado siguen empatados. Lo que cambia
es la distancia. En nivel 1 la ventaja de TF-IDF se queda en la tercera parte (de unos 0,09 a unos
0,03), aunque sigue siendo significativa. Una posible explicación es que para separar 6 grandes áreas
(medicina, ingeniería, humanidades...) basta con una idea general del tema, y eso también lo recogen
los vectores de Word2Vec y BERT. Las diferencias entre representaciones aparecen sobre todo al
distinguir subáreas parecidas.

En la tabla de todos los modelos, los de Word2Vec y BERT congelado cambian de orden respecto al nivel
2, pero se separan menos de 0,015, por debajo de la incertidumbre, así que no lo interpretamos. El
fine-tuning sigue siendo el mejor también en nivel 1 (accuracy de 0,709).

### 6.3. Incertidumbre del test

El test tiene 4.798 proyectos, y con otros 4.798 las métricas saldrían algo distintas. Para medir
cuánto usamos bootstrap, la misma idea de remuestreo que vimos en clase con los random forests:
remuestreamos el test con reemplazamiento 1.000 veces, recalculamos el macro-F1 cada vez y nos
quedamos con el intervalo que contiene el 95 % de los valores. Todos los intervalos de este informe
están calculados así.

- El intervalo de cada modelo tiene un semiancho de entre 0,017 y 0,026 de macro-F1.
- Para comparar dos modelos usamos bootstrap emparejado: en cada remuestreo cogemos los mismos
  proyectos para los dos y calculamos la diferencia. Si el intervalo de la diferencia contiene el 0,
  no podemos decir que un modelo sea mejor que el otro.
- El semiancho de esas diferencias va de unos 0,015 (modelos que se equivocan en proyectos parecidos,
  como la red y la regresión logística sobre TF-IDF) a unos 0,025 (modelos muy distintos).
- Nuestro criterio: una diferencia solo la consideramos significativa si su intervalo emparejado no
  contiene el 0. En la práctica, eso exige diferencias de más de 0,015 a 0,025 de macro-F1, según lo
  parecidos que sean los dos modelos.

Con este criterio, las conclusiones de las secciones 6.1 y 6.2 se sostienen: el fine-tuning es mejor
que todo lo demás, TF-IDF es mejor que Word2Vec y que BERT congelado en los dos niveles, y entre
Word2Vec y BERT congelado no hay diferencia.

Parte de la incertidumbre viene de las clases muy pequeñas. *Other medical sciences* tiene un solo
proyecto en test, y otras cinco clases tienen 14 o menos. Su F1 salta entre 0 y valores altos según
qué proyectos caigan en cada remuestreo, y como en el macro-F1 pesan lo mismo que las grandes, hacen
más ancho el intervalo.

### 6.4. Análisis de errores

Analizamos el mejor modelo (fine-tuning de BERT, nivel 2).

#### F1 por clase

El F1 va de 0 a 0,68 y depende sobre todo del tamaño de la clase: en la figura se ve que las clases
con menos proyectos son las que tienen el F1 más bajo. Las 6 clases con F1 = 0 son de las más
pequeñas, con 14 proyectos o menos en test: *agricultural biotechnology*, *environmental
biotechnology*, *other humanities*, *industrial biotechnology*, *media and communications* y *other
medical sciences*. El fine-tuning no usa pesos por clase y el modelo casi nunca predice estas clases.
Las mejores (*medical biotechnology*, *biological sciences* y *political sciences*) están entre 0,65 y
0,68.

![F1 por clase del mejor modelo](figuras/eval_f1_por_clase.png)

#### Matriz de confusión

Ordenamos las clases por su categoría de nivel 1, así las clases hermanas quedan juntas y las
confusiones entre ellas salen como bloques cerca de la diagonal. Las líneas grises separan las 6
raíces.

![Matriz de confusión normalizada](figuras/eval_matriz_confusion.png)

#### Tipos de error

Clasificamos cada error en tres tipos:

- Categoría descartada: el modelo predice otra de las áreas de nivel 2 a las que también pertenece el
  proyecto (sección 2.1). No es un error de verdad: es lo que pasa por quedarnos con una sola
  etiqueta.
- Hermana: no es una descartada, pero es de la misma categoría de nivel 1 (por ejemplo, *basic
  medicine* frente a *clinical medicine*). Es un error razonable.
- No relacionada: ni descartada ni hermana.

| Modelo | Errores | Categoría descartada | Hermana | No relacionada |
|---|---|---|---|---|
| `bert_finetune` | 2.021 | 52,2 % | 16,1 % | 31,8 % |
| `tfidf_logreg` | 2.384 | 50,4 % | 17,0 % | 32,6 % |
| `tfidf_mlp` | 2.452 | 45,5 % | 17,7 % | 36,8 % |
| `bert_logreg` | 2.643 | 47,1 % | 18,6 % | 34,3 % |
| `bert_mlp` | 2.677 | 46,8 % | 17,9 % | 35,3 % |
| `w2v_logreg` | 2.662 | 45,8 % | 18,6 % | 35,6 % |
| `w2v_mlp` | 2.662 | 46,2 % | 19,0 % | 34,8 % |

El enunciado decía que este era uno de los valores más interesantes, y para nosotras es el resultado
principal del análisis. En todos los modelos, alrededor de la mitad de los errores son predicciones de
otra área a la que el proyecto también pertenece. En el mejor modelo, el 52 % de los errores son de
este tipo y otro 16 % son confusiones entre clases hermanas, así que solo un tercio (unos 640
proyectos, el 13 % del test) son fallos sin relación con la etiqueta. Es el techo que anunciaba el
enunciado: buena parte de lo que cuenta como error se debe a que la etiqueta es ambigua y no al
modelo. Además, los dos mejores modelos son los que tienen más errores de tipo "descartada", es decir,
cuando fallan suelen irse a otra área que también es válida.

Las confusiones más frecuentes del mejor modelo van en la misma línea:

| Real | Predicha | Proyectos | ¿Hermanas? |
|---|---|---|---|
| basic medicine | clinical medicine | 42 | sí |
| biological sciences | clinical medicine | 32 | no |
| basic medicine | biological sciences | 28 | no |
| biological sciences | physical sciences | 27 | sí |
| electrical engineering, electronic engineering, information engineering | environmental engineering | 26 | sí |
| computer and information sciences | electrical engineering, electronic engineering, information engineering | 25 | no |
| economics and business | computer and information sciences | 24 | no |

Varias de las confusiones "no relacionadas" lo son solo para la taxonomía: biología y medicina, o
informática y electrónica, están en raíces distintas de EuroSciVoc (ciencias naturales frente a
medicina, o frente a ingeniería), pero en la práctica muchos proyectos están en la frontera entre las
dos. Así que es probable que incluso el tercio de errores "no relacionados" exagere un poco los fallos
reales del modelo.

## 7. Extensión: ¿ayuda la jerarquía?

Las 39 categorías de nivel 2 cuelgan de 6 categorías de nivel 1, y queríamos ver si aprovechar esa
jerarquía ayuda a clasificar. Comparamos dos formas de hacerlo:

- Plano: un solo clasificador elige directamente entre las 39 clases. Es el modelo de la sección 5.1.
- Jerárquico (en cascada): primero un clasificador elige la categoría de nivel 1 y después otro,
  entrenado solo con los proyectos de esa raíz, elige la subcategoría de nivel 2. Por ejemplo, si el
  primero dice *medical and health sciences*, el segundo solo elige entre *basic medicine*, *clinical
  medicine*, *health sciences*...

A favor del jerárquico: cada clasificador del segundo paso resuelve un problema más pequeño y se puede
especializar en distinguir categorías parecidas. En contra: si el primer paso se equivoca, el segundo
ya no puede acertar (el error se arrastra), y cada clasificador del segundo paso tiene menos datos
para entrenar (desde 451 proyectos en *agricultural sciences* hasta 8.764 en *natural sciences*).

Para que la comparación sea justa, los dos usan lo mismo: TF-IDF de unigramas ajustado solo con train
y la configuración de regresión logística elegida en el notebook 02 (`C=10` y pesos balanceados). Lo
único que cambia es la estructura. Los clasificadores planos se vuelven a entrenar en el notebook 06
para esta comparación. Además calculamos un "oráculo": el jerárquico, pero dándole la raíz verdadera,
para ver cuánto se pierde por fallar en el primer paso.

| Modelo | Accuracy en validación | Macro-F1 en validación | Accuracy en test | Macro-F1 en test |
|---|---|---|---|---|
| plano | 0,520 | 0,397 | 0,503 | 0,377 |
| jerárquico | 0,485 | 0,361 | 0,471 | 0,343 |
| jerárquico con la raíz verdadera (oráculo) | 0,721 | 0,598 | 0,706 | 0,566 |

![Macro-F1 en test](figuras/extension_comparacion.png)

La jerarquía no mejora la clasificación de nivel 2. En test, el jerárquico saca 0,035 menos de
macro-F1 que el plano, con un intervalo del 95 % (1.000 remuestreos emparejados, como en la sección
6.3) de -0,047 a -0,021. Como el intervalo no contiene el 0, la diferencia es significativa y favorece
al plano.

El problema está en el primer paso. Acierta la raíz en el 65,1 % de los proyectos de test (65,8 % en
validación), y sus fallos explican 1.673 de los 2.537 errores del jerárquico, el 65,9 %. Si le damos
la raíz verdadera (oráculo), el macro-F1 sube a 0,566, muy por encima del plano. Es decir, el segundo
paso funciona bien y lo difícil es acertar la raíz. Además, el jerárquico no consigue reducir los
errores entre raíces distintas: en el plano ya son el 65,3 % de los errores, casi lo mismo que en el
jerárquico.

Por clase (figura de abajo, jerárquico menos plano en test), el jerárquico pierde en 28 de las 39
clases y solo gana en 4: *health sciences* (+0,031), *history and archaeology* (+0,029),
*nanotechnology* (+0,016) e *industrial biotechnology* (+0,014). Las que más pierden son *other
engineering and technologies* (-0,183), *educational sciences* (-0,176) y *animal and dairy science*
(-0,114), que son clases pequeñas (155, 95 y 92 proyectos en train). En clases tan pequeñas estas
diferencias pueden cambiar bastante y las tomamos solo como orientativas.

![Cambios de F1 por clase](figuras/extension_diferencia_por_clase.png)

Hay que tener en cuenta que solo hemos probado esta cascada con TF-IDF y regresión logística, sobre
una única partición, y que cada proyecto se evalúa contra una sola etiqueta aunque muchos sean de
varias áreas.

### 7.1. Variante suave

En la cascada, si el primer paso se equivoca de raíz ya no hay arreglo. En la versión suave no
elegimos una sola raíz: para cada subcategoría multiplicamos la probabilidad de su raíz por la
probabilidad de la subcategoría dentro de esa raíz, y elegimos la subcategoría con el producto más
alto. Así una subcategoría puede ganar aunque su raíz no fuera la primera opción. Usamos las mismas
regresiones logísticas, la misma partición y los mismos hiperparámetros que antes.

| Modelo | Macro-F1 en validación | Macro-F1 en test |
|---|---|---|
| plano | 0,397 | 0,377 |
| jerárquico | 0,361 | 0,343 |
| jerárquico suave | 0,373 | 0,357 |

La variante suave mejora al jerárquico (+0,014, con un intervalo del 95 % de 0,007 a 0,021), pero
sigue por debajo del plano (-0,020, con un intervalo de -0,032 a -0,009). Las dos diferencias son
significativas: suavizar ayuda, pero no lo suficiente para que la jerarquía compense.

## 8. Conclusiones y limitaciones

### Conclusiones

1. El mejor modelo es BERT con fine-tuning: macro-F1 de 0,423 en nivel 2 y de 0,660 en nivel 1. Es el
   único que supera de forma significativa a TF-IDF con regresión logística (+0,046 en nivel 2).
2. Entre las representaciones fijas gana TF-IDF, en los dos niveles. Word2Vec y BERT congelado quedan
   empatados y por debajo. En nuestro caso, usar BERT solo para sacar características no basta: hace
   falta ajustarlo a la tarea.
3. El ranking de las representaciones no cambia al pasar al nivel 1, pero las diferencias son unas
   tres veces más pequeñas. La representación importa sobre todo para distinguir subáreas parecidas.
4. La red de PyTorch no mejora a la regresión logística con ninguna representación.
5. La jerarquía no ayuda (sección 7). La cascada pierde 0,035 de macro-F1 frente al clasificador
   plano, porque dos tercios de sus errores vienen de fallar la raíz. La variante suave reduce la
   pérdida, pero sigue sin llegar al plano.
6. Buena parte del error se debe a la etiqueta y no al modelo. Dos de cada tres proyectos son de
   varias áreas, y en el mejor modelo el 52 % de los errores son otra de esas áreas y un 16 % más son
   clases hermanas. Los fallos sin relación son un tercio de los errores (un 13 % del test).

### Limitaciones

- Una sola etiqueta por proyecto. Seguimos la regla del enunciado (la primera categoría válida), que
  pone un techo a cualquier modelo. Plantearlo como un problema multietiqueta sería más fiel a la
  realidad.
- Ruido en las etiquetas. Hay etiquetas discutibles (sección 3.4), y las etiquetas se pusieron con
  herramientas automáticas a partir del propio texto, lo que puede favorecer a las representaciones
  basadas en palabras.
- Clases muy pequeñas. Seis clases tienen 14 proyectos o menos en test y el fine-tuning no acierta
  ninguno (F1 = 0). Además, estas clases hacen más ancho el intervalo del macro-F1.
- Pesos por clase solo en la regresión logística con TF-IDF. Ni la regresión logística con Word2Vec o
  con BERT congelado, ni la red de PyTorch, ni el fine-tuning los usan, así que ni la comparación de
  representaciones ni la de algoritmos es del todo equivalente.
- Búsqueda de hiperparámetros limitada. Por el tiempo de GPU en Colab, en el fine-tuning solo probamos
  dos learning rates y un máximo de 3 épocas, y el macro-F1 de validación todavía subía en la última.
  Los clasificadores del segundo paso del jerárquico usan la configuración del plano sin volver a
  ajustarla.
- Una única partición. No usamos validación cruzada porque reentrenar BERT varias veces no era viable.
  La incertidumbre del test la medimos con bootstrap, pero no la variación que viene de la partición
  ni de la semilla de entrenamiento: al volver a entrenar las redes en GPU, los resultados cambian en
  el tercer decimal.

## 9. Cómo reproducir los resultados

1. Copiar `projects.xlsx` y `SciVocCodes.xlsx` en `data/`.
2. Instalar las dependencias con `pip install -r requirements.txt`.
3. Ejecutar los notebooks en este orden: 01, 02, 04, 03, 06 y 05.
   - El 04 se ejecuta en Google Colab con GPU. Guarda en Google Drive los vectores de BERT congelado
     (`emb_media_*.npy` y `orden_*.csv`, en la carpeta `cordis_embeddings`). El 03 los necesita para la
     red sobre BERT: en Colab hay que subirlos a `/content/` y en local copiarlos en
     `data/cordis_embeddings/`.
   - El 06 solo necesita lo que genera el 01, porque vuelve a entrenar sus propios clasificadores.
   - El 05 lee las predicciones de todos los modelos en `resultados/`, así que va al final.

Los notebooks detectan si están en Colab: allí leen y guardan los ficheros en `/content/`, y en local
usan las carpetas `data/`, `resultados/` y `figuras/` del repositorio.

## Referencias

- Datos: Comisión Europea, CORDIS. Proyectos de Horizonte 2020 (`projects.xlsx`) y vocabulario
  EuroSciVoc (`SciVocCodes.xlsx`), en las versiones que venían con el enunciado.
- Word2Vec: Mikolov, T., Chen, K., Corrado, G. y Dean, J. (2013). Efficient Estimation of Word
  Representations in Vector Space. arXiv:1301.3781.
- BERT: Devlin, J., Chang, M.-W., Lee, K. y Toutanova, K. (2019). BERT: Pre-training of Deep
  Bidirectional Transformers for Language Understanding. NAACL-HLT 2019.
- Librerías: scikit-learn, PyTorch, Hugging Face Transformers (modelo `bert-base-uncased`), gensim,
  NLTK, pandas, NumPy, Matplotlib y wordcloud.
- Material de clase de Procesamiento de Datos, en el que nos hemos basado para el código:
  Text_Vectorization_I (preprocesado y TF-IDF), Text_Vectorization_II (Word2Vec),
  DL2_DeepNetworks_PyTorch (redes en PyTorch) y lo que vimos sobre BERT y sobre bootstrap.

## Contribuciones

| Persona | Contribución |
|---|---|
| Julia Pérez | Repositorio y organización del equipo. Construcción de la etiqueta, partición train/val/test, análisis exploratorio y baseline (notebook 01). Evaluación comparativa: métricas, intervalos por bootstrap, nivel 1 y análisis de errores (notebook 05). Redacción de las secciones 1, 2, 3 y 6 del informe. |
| Lucía Mora | Preprocesado, TF-IDF y regresión logística (notebook 02). Extensión "¿ayuda la jerarquía?", incluida la variante suave (notebook 06). Secciones 4.1, 5.1 y 7 del informe. |
| Lucía Fournier | Word2Vec y red neuronal en PyTorch sobre las tres representaciones (notebook 03). Secciones 4.2 y 5.2 del informe. |
| María Sánchez | Embeddings contextuales de BERT congelado y fine-tuning en Google Colab (notebook 04). Secciones 4.3 y 5.3 del informe. |
