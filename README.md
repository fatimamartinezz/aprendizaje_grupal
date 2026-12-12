# Predicción de cancelaciones de reservas hoteleras

Miembros del grupo: Natalia Benavente Melgar (natalia.benavente@cunef.edu), Fátima Martínez Luna (fatima.martinez@cunef.edu), Ariel Nicolás Nájera Peso (ariel.najera@cunef.edu) y María Pérez García (m.perezgarcia@cunef.edu).

Proyecto de clasificación supervisada binaria que predice, en el momento de realizar una reserva, si esta acabará cancelándose, y estudia qué factores se asocian en mayor medida a la cancelación.

## Problema y objetivo

Las cancelaciones generan pérdidas de ingresos, reducen la ocupación y dificultan la planificación de recursos. Identificar con antelación las reservas con mayor probabilidad de cancelación permitiría a los hoteles mejorar su gestión y adoptar medidas preventivas.

**Preguntas que se quieren responder:**

1. ¿Es posible predecir, en el momento de la reserva, si esta se cancelará a partir de sus características (antelación, tipo de cliente, canal de venta, depósito, etc.)?
2. ¿Qué factores se asocian más a la cancelación?

**Enfoque:**

- Un único modelo entrenado con los dos hoteles, incorporando `hotel` como variable explicativa.
- Solo se utilizan variables conocidas en el momento de la reserva. Se excluyen aquellas que revelan directa o indirectamente su desenlace para evitar fugas de información.
- Se considera que un falso positivo puede tener un elevado coste operativo, por ejemplo, al reasignar una habitación de una reserva que finalmente no se cancela. Por ello, se prioriza la precisión sobre la clase cancelada, sin perder de vista el recall, ajustando el umbral de decisión.
- De forma complementaria, la probabilidad de cancelación se combina con `adr` y el número de noches para estimar el importe económico asociado a las reservas en riesgo.

**Variable objetivo:** `is_canceled` (1 = cancelada, 0 = no cancelada). Los *no-show* se consideran cancelaciones.

## Datos

Se utiliza el conjunto de datos **Hotel Booking Demand**, disponible en Kaggle. Contiene originalmente 119.390 reservas y 32 variables de dos establecimientos, un hotel urbano (*City Hotel*) y un hotel vacacional (*Resort Hotel*), con fechas de llegada comprendidas entre julio de 2015 y agosto de 2017.

**Fuente:** https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand

**Archivo:** `hotel_bookings.csv`.

Los datos proceden originalmente del artículo *Hotel Booking Demand Datasets*, publicado por Antonio, Almeida y Nunes (2019) en la revista *Data in Brief*.

### Diccionario de variables

| Grupo | Variable | Descripción | Tipo estadístico |
|---|---|---|---|
| Establecimiento | `hotel` | Tipo de hotel | Categórica nominal |
| Información temporal | `lead_time` | Días entre la realización de la reserva y la llegada | Cuantitativa discreta |
| Información temporal | `arrival_date_year` | Año de llegada | Cuantitativa discreta |
| Información temporal | `arrival_date_month` | Mes de llegada | Categórica ordinal cíclica |
| Información temporal | `arrival_date_week_number` | Semana del año de llegada | Cuantitativa discreta|
| Información temporal | `arrival_date_day_of_month` | Día del mes de llegada | Cuantitativa discreta|
| Estancia | `stays_in_weekend_nights` | Número de noches de fin de semana | Cuantitativa discreta |
| Estancia | `stays_in_week_nights` | Número de noches entre semana | Cuantitativa discreta |
| Estancia | `meal` | Régimen alimenticio contratado | Categórica nominal |
| Estancia | `reserved_room_type` | Tipo de habitación reservada | Categórica nominal |
| Estancia | `assigned_room_type` | Tipo de habitación asignada | Categórica nominal |
| Cliente | `adults` | Número de adultos | Cuantitativa discreta |
| Cliente | `children` | Número de niños | Cuantitativa discreta |
| Cliente | `babies` | Número de bebés | Cuantitativa discreta |
| Cliente | `country` | País de procedencia | Categórica nominal |
| Cliente | `customer_type` | Tipo de cliente | Categórica nominal |
| Historial | `is_repeated_guest` | Indicador de cliente recurrente | Categórica binaria |
| Historial | `previous_cancellations` | Número de cancelaciones previas | Cuantitativa discreta |
| Historial | `previous_bookings_not_canceled` | Número de reservas previas no canceladas | Cuantitativa discreta |
| Gestión | `market_segment` | Segmento de mercado | Categórica nominal |
| Gestión | `distribution_channel` | Canal de distribución | Categórica nominal |
| Gestión | `booking_changes` | Número de modificaciones de la reserva | Cuantitativa discreta |
| Gestión | `deposit_type` | Tipo de depósito | Categórica nominal |
| Gestión | `agent` | Identificador de la agencia | Categórica nominal |
| Gestión | `company` | Identificador de la empresa | Categórica nominal |
| Gestión | `days_in_waiting_list` | Número de días en lista de espera | Cuantitativa discreta |
| Económica | `adr` | Precio medio diario de la reserva | Cuantitativa continua |
| Preferencias | `required_car_parking_spaces` | Número de plazas de aparcamiento solicitadas | Cuantitativa discreta |
| Preferencias | `total_of_special_requests` | Número de peticiones especiales | Cuantitativa discreta |
| Resultado | `is_canceled` | Indicador de cancelación | Categórica binaria (objetivo) |
| Resultado | `reservation_status` | Estado final de la reserva | Categórica nominal |
| Resultado | `reservation_status_date` | Fecha de actualización del estado | Temporal (fecha) |

La naturaleza estadística de las variables se distingue de su representación informática. Por ejemplo, `agent` y `company` contienen identificadores numéricos, pero no representan magnitudes cuantitativas.

## Análisis exploratorio

Se realiza un análisis exploratorio de los datos con el objetivo de conocer las características de las reservas, identificar posibles inconsistencias y estudiar la relación entre las variables explicativas y la cancelación.

El análisis incluye:

- Evaluación de dimensiones, tipos de datos, duplicados y valores ausentes.
- Estadísticos descriptivos y coeficientes de asimetría.
- Histogramas de las principales variables numéricas: antelación, noches de estancia, número de huéspedes, historial de reservas y precio medio diario.
- Identificación y revisión individual de valores atípicos.
- Distribución de la variable objetivo y análisis del desequilibrio entre clases.
- Relación entre la cancelación y variables como la antelación, el mes de llegada, el tipo de depósito y la intervención de agencias o empresas.
- Análisis de correlaciones de Pearson entre las variables numéricas.
- Identificación de posibles fuentes de fuga de información.

Las distribuciones de la antelación, la duración de las estancias y el historial de reservas presentan asimetría positiva, con una elevada concentración de observaciones en valores bajos y registros extremos de escasa frecuencia.

El análisis bivariante muestra diferencias en las tasas de cancelación según la antelación de la reserva, la estacionalidad y las condiciones de contratación. Estas relaciones se interpretan como asociaciones y no como relaciones causales.

## Preprocesamiento inicial

El preprocesamiento se aplica sobre una copia del conjunto de datos (`df_limpio`), conservando el DataFrame original para facilitar la comparación y revisión de las decisiones adoptadas.

### Duplicados

Se eliminaron 31.994 registros completamente idénticos, reduciendo el conjunto de datos de 119.390 a 87.396 reservas.

Conservar estos registros podría sobrerrepresentar determinados patrones y provocar que observaciones idénticas aparecieran simultáneamente en entrenamiento y test, inflando artificialmente el rendimiento del modelo.

No obstante, al no disponer de un identificador único de reserva, no puede garantizarse que todas las observaciones idénticas correspondan a duplicados reales.

### Valores ausentes

- `agent` y `company`: la ausencia de información indica que la reserva no se realizó mediante una agencia o empresa, por lo que no se imputa. Se crean los indicadores binarios `tiene_agente` y `tiene_empresa`. Además, el identificador de `agent` se conserva como variable categórica, porque aporta información que el indicador no recoge (las tasas de cancelación por agencia van de ≈ 6 % a ≈ 40 %); se agrupará en la ingeniería de variables, usando solo el conjunto de entrenamiento.
- `country`: los valores ausentes (0,52 %) se conservan como categoría `Desconocido`. La agrupación en los diez países más frecuentes y `Otros` se calcula en la ingeniería de variables usando solo el conjunto de entrenamiento.
- `children`: se eliminan las cuatro reservas con valores ausentes y se convierte la variable a formato entero.

### Valores Undefined

En `meal`, las categorías `Undefined` y `SC` representan la ausencia de régimen alimenticio y se unifican bajo `SC`.

En `distribution_channel`, se elimina el registro con valor `Undefined` que permanece después de las operaciones previas de limpieza.

### Valores atípicos e inconsistencias

Los valores extremos se analizan de manera individual, considerando su coherencia con el resto de las características de las reservas. No se eliminan automáticamente por su baja frecuencia.

- **Reservas de cero noches:** se eliminan 651 reservas, debido a que el proyecto se centra en reservas hoteleras con pernoctación y no es posible distinguir si son errores, estancias de un día o cancelaciones tardías.
- **Reservas sin adultos:** se eliminan las 385 reservas con 0 adultos, por ser incoherentes (976 en unión con las de cero noches).
- **Reserva con 10 niños:** se elimina 1 reserva, ya que el máximo habitual es 3 y se considera un probable error de registro.
- **Número elevado de adultos:** se conservan las 12 reservas con entre 20 y 55 adultos, acotando `adults` a 4. Todas pertenecen a la categoría `Group`, presentan un precio medio diario igual a cero y fueron canceladas. Aun acotando, siguen siendo 12 filas con `adr` = 0 y canceladas, por lo que el modelo podría aprender ese patrón por otras variables; con 12 casos (0,01 %) el efecto es despreciable.
- **Número elevado de bebés:** se conservan las dos reservas con nueve y diez bebés, acotando `babies` a 2. Aunque son poco frecuentes, no existen evidencias suficientes para considerarlas errores y su impacto es despreciable.
- **Estancias prolongadas:** se identificaron 36 reservas con 30 o más noches, alcanzando un máximo de 69 noches. No se aplica ningún filtro adicional basado exclusivamente en la duración.
- **Antelación elevada:** se identificaron 565 reservas con más de un año de antelación (sobre el conjunto sin duplicados), alcanzando un máximo inicial de 737 días. Estos valores se conservan al considerarse plausibles.
- **Historial de reservas:** se conservan los valores extremos de `previous_cancellations` y `previous_bookings_not_canceled`, cuyos máximos son 26 y 72, respectivamente.
- **Precios anómalos:** se eliminan los dos registros con un precio medio diario negativo o excepcionalmente elevado (−6,38 y 5.400). Los restantes precios elevados se consideran plausibles.
- **Precio medio diario igual a cero:** se conservan los 1.046 registros identificados durante el análisis. El 59 % pertenece al segmento `Complementary`. Además, estas reservas presentan una tasa de cancelación del 13,77 %, frente al 27,83 % de las reservas con precio positivo. Se marcan con el indicador `adr_cero`, y se asume que `adr` es la tarifa contratada y conocida en el momento de la reserva; esta suposición se discute como limitación del proyecto.

### Otras transformaciones

- Conversión de `reservation_status_date` a formato de fecha.
- Creación de `arrival_date` mediante la combinación del año, mes y día de llegada.
- Creación de `dias_hasta_llegada` para estudiar la relación entre la fecha de actualización del estado y la fecha de llegada. Se elimina antes de guardar.
- Reducción de la cardinalidad de las variables categóricas (en el notebook 03).
- Creación de indicadores binarios de intervención de agencias y empresas.

Las variables auxiliares que contienen información posterior a la realización de la reserva no se utilizarán en el entrenamiento.

## Separación del dataset (notebook 02)

Se compararon dos particiones, con un 70 % de las reservas para entrenamiento y un 30 % para test: una **aleatoria estratificada** por `is_canceled` y una **temporal** por fecha de llegada. Se elige la **temporal**: el modelo se usará para predecir reservas futuras y la tasa de cancelación crece con el tiempo (20,5 % en 2015, 26,6 % en 2016 y 32,0 % en 2017). Una partición aleatoria mide el rendimiento dentro del periodo conocido y tiende a ser optimista, mientras que la temporal entrena con el pasado y evalúa con las reservas más recientes. La limitación es que el test cubre solo desde finales de febrero hasta agosto de 2017 (primavera y verano) y no incluye el otoño ni el invierno, por lo que no mide el comportamiento en esas estaciones.

- **Entrenamiento:** 60.460 reservas con llegada anterior al 25 de febrero de 2017 (tasa de cancelación del 25,3 %). **Test:** 25.952 reservas con llegada desde esa fecha (tasa del 33,2 %). La diferencia entre ambas tasas refleja la tendencia creciente de las cancelaciones y condiciona la lectura de los resultados finales.
- **Validación:** validación cruzada temporal (`TimeSeriesSplit`) solo sobre el entrenamiento. El test no se utiliza hasta la evaluación final.
- **Variables eliminadas por fuga de información:** `reservation_status`, `reservation_status_date`, `assigned_room_type`, `booking_changes`, `days_in_waiting_list`, `required_car_parking_spaces` y `total_of_special_requests`. Se conserva `adr`, asumiendo que es la tarifa contratada y conocida al reservar.
- `arrival_date` y `arrival_date_year` no se usan como variables del modelo: la fecha solo sirve para ordenar y separar, y el año 2017, que domina el test, apenas aparece en entrenamiento (enero y febrero).
- Las transformaciones que dependen de los datos (agrupaciones, escalado y codificación) se ajustan solo con el entrenamiento.

## Ingeniería y selección de variables (notebook 03)

Parte de las particiones del notebook 02 y deja `train_fe.parquet`, `test_fe.parquet` y `columnas_modelo.json`. Todo lo que se aprende de los datos se calcula solo con entrenamiento y se aplica igual a test.

### Variables nuevas

| Variable | Cálculo | Motivo |
|---|---|---|
| `total_nights` | noches de fin de semana + noches entre semana | Resume la duración de la estancia. |
| `prop_fin_semana` | noches de fin de semana / `total_nights` | Ratio: distingue escapadas de fin de semana. |
| `total_guests` | adultos + niños + bebés (acotados) | Agregación: número de ocupantes (se elimina después por redundancia exacta). |
| `ratio_cancel_previas` | cancelaciones previas / (cancelaciones previas + reservas previas no canceladas) | Proporción de reservas anteriores del cliente que acabaron canceladas. |
| `log_lead_time`, `log_total_nights`, `log_prev_cancel`, `log_prev_no_cancel` | `log(1 + x)` | Reducen la asimetría de variables con cola larga (p. ej., `lead_time` pasa de 1,64 a −0,61 y las noches de 3,28 a 0,39). |
| `adults_acot`, `babies_acot` | `adults` acotado a 4 y `babies` a 2 | Decisión del EDA sobre valores extremos. |
| `adr_cero`, `tiene_cancel_previas` | indicadores | Marcan reservas sin precio y clientes con cancelaciones previas (relación no monótona). |

`adr` no se transforma: su asimetría es moderada (0,94) y `log(1 + adr)` la empeora (−3,52) por los precios iguales a 0, que se marcan con `adr_cero`. La estacionalidad se recoge con el mes de llegada (*One-Hot*), porque su relación con la cancelación no es lineal ni monótona. La fecha completa, el año y la semana no se usan como variables.

### Agrupación de categorías

- `country`: los 10 países más frecuentes, `Desconocido` y `Otros`.
- `agent`: las 10 agencias más frecuentes, `Sin agencia` y `Otras agencias`.
- `meal`, `reserved_room_type`, `market_segment`, `distribution_channel` y `customer_type`: las categorías con menos del 1 % del entrenamiento pasan a `Otros`.

Se usa agrupación y *One-Hot* en lugar de *target encoding*, que puede filtrar información de la variable objetivo si no se calcula dentro de cada partición de validación.

### Selección de variables

Se parte de 26 candidatas (11 numéricas, 5 binarias y 10 categóricas) y se aplican, solo con entrenamiento:

1. **Casi constantes** (un valor en más del 99,9 % de las filas): ninguna.
2. **Redundancia** (correlación absoluta superior a 0,90): se elimina `tiene_cancel_previas`, que correlaciona 0,91 con `log_prev_cancel` y con `ratio_cancel_previas`; se conserva el ratio, con mayor información mutua.
3. **Redundancia exacta:** `total_guests` (suma de adultos, niños y bebés) y `tiene_agente` (equivale a «Sin agencia» en `agente_grupo`), que provocarían colinealidad perfecta en la regresión logística.
4. **Relevancia:** información mutua con `is_canceled` e importancia por permutación de un Random Forest ajustado con el 80 % más antiguo del entrenamiento y evaluado con el 20 % más reciente.

Quedan **23 variables** (10 numéricas, 3 binarias y 10 categóricas). Las más importantes son el país (agrupado), la agencia (agrupada) y la antelación (`log_lead_time`), con una caída de PR-AUC de entre 0,10 y 0,14 al barajarlas, seguidas del tipo de depósito, el segmento de mercado, el tipo de cliente y la duración de la estancia. `arrival_date_month` muestra una importancia ligeramente negativa en el tramo más reciente: la estacionalidad aprendida con los años anteriores está mezclada con la tendencia anual y podría no generalizar.

### Preprocesado

Numéricas estandarizadas, binarias sin cambios y categóricas con *One-Hot Encoding* (ignorando categorías no vistas): 79 columnas tras la codificación. Se ajusta solo con entrenamiento. En el notebook 04 se incluye dentro de un `Pipeline`, de modo que se reajusta en cada partición de la validación cruzada.

## Modelado y evaluación (notebook 04)

El notebook 04 usa solo el entrenamiento (`train_fe.parquet`) para decidir el modelo, los hiperparámetros y el umbral. El test se utiliza **una sola vez**, al final.

### Estrategia de evaluación

- **Validación cruzada temporal** (`TimeSeriesSplit`, 5 particiones): cada una entrena con las reservas anteriores y valida con el bloque siguiente. Todos los modelos usan las mismas particiones.
- El preprocesado (estandarización, *One-Hot*) va dentro de un `Pipeline`, de modo que se reajusta en cada partición. En Naive Bayes, que necesita variables discretas, las numéricas se discretizan en 5 intervalos por cuantiles y las categóricas se codifican como enteros.
- **Métrica principal: PR-AUC** (*average precision*), porque resume cómo ordena el modelo las reservas por riesgo y se centra en la clase cancelada. Complementarias: ROC-AUC, precisión, recall y F1. La exactitud solo es una referencia: un modelo que siempre dijera «no cancelada» acertaría el 73,9 %.
- **Necesidad de negocio:** detectar al menos la mitad de las cancelaciones (recall ≥ 0,50) marcando el menor número posible de reservas que luego no se cancelan. Por eso también se compara la **precisión con recall ≥ 0,50**.

### Modelo de referencia, modelo base y candidatos

Resultados en validación cruzada temporal con el umbral 0,5 (media de las 5 particiones):

| Modelo | PR-AUC | ROC-AUC | Precisión | Recall |
|---|---|---|---|---|
| Dummy (referencia) | 0,261 | 0,500 | 0,000 | 0,000 |
| Regresión logística (modelo base) | 0,547 | 0,774 | 0,640 | 0,219 |
| Naive Bayes | 0,511 | 0,747 | 0,570 | 0,359 |
| Árbol de decisión (profundidad 8) | 0,531 | 0,769 | 0,669 | 0,205 |
| Random forest | 0,591 | 0,778 | 0,747 | 0,220 |
| Gradient boosting | 0,566 | 0,759 | 0,687 | 0,249 |

Todos superan al modelo de referencia, cuya PR-AUC (0,261) coincide con la tasa de cancelación. La desviación entre particiones (0,03-0,05) es del mismo orden que muchas de las diferencias entre modelos. El recall bajo con el umbral 0,5 se debe al umbral, no a la calidad del modelo, y se corrige en la elección del umbral.

![Comparación de candidatos](images/04_comparacion_candidatos.png)

### Balanceo de clases

Solo el 25 % de las reservas de entrenamiento se cancelan. Se probó `class_weight="balanced"` (y *prior* uniforme en Naive Bayes). El balanceo **no mejora la capacidad de ordenar las reservas**: la PR-AUC es igual o peor en los cinco modelos (p. ej., regresión logística 0,547 → 0,535 y random forest 0,591 → 0,586). Solo desplaza el recall y la precisión con el umbral 0,5, que es el mismo efecto que se obtiene moviendo el umbral. Como el umbral se elige directamente según la necesidad de negocio, **se decide no balancear**.

### Optimización de hiperparámetros

Se ajustan los tres mejores modelos con la misma validación cruzada temporal y PR-AUC como criterio: regresión logística con rejilla completa (`GridSearchCV`) y random forest y gradient boosting con búsqueda aleatoria (`RandomizedSearchCV`, 14 y 28 combinaciones).

| Modelo | PR-AUC de partida | PR-AUC ajustado | Mejores hiperparámetros |
|---|---|---|---|
| Regresión logística | 0,547 | 0,547 | `C` = 0,3 |
| Random forest | 0,591 | 0,592 | `max_depth` = 14, `min_samples_leaf` = 80, `max_features` = 0,3 |
| Gradient boosting | 0,566 | 0,587 | `learning_rate` = 0,02, `max_leaf_nodes` = 15, `max_depth` = 6, `min_samples_leaf` = 100, `l2_regularization` = 1, `max_iter` = 200 |

El ajuste aporta poco, salvo en gradient boosting (+0,021): regresión logística y random forest ya estaban cerca de su óptimo. Las cinco mejores combinaciones de cada búsqueda son prácticamente equivalentes entre sí, por lo que el resultado no depende de una combinación concreta.

### Elección del algoritmo

Con las predicciones fuera de muestra de la validación cruzada temporal se mide también la precisión que cada modelo consigue con recall ≥ 0,50:

| Modelo ajustado | PR-AUC (CV) | Precisión con recall ≥ 0,50 |
|---|---|---|
| **Random forest** | **0,592** | **0,571** |
| Gradient boosting | 0,587 | 0,555 |
| Regresión logística | 0,547 | 0,531 |

Se elige el **random forest**: gana en la métrica principal y en la precisión con el recall exigido. Su ventaja sobre gradient boosting en PR-AUC (0,005) es menor que la desviación entre particiones (0,03), así que son modelos casi equivalentes; la regresión logística, algo peor, se conserva como modelo base interpretable.

### Umbral de decisión

El umbral se elige solo con el entrenamiento, con las predicciones fuera de muestra: el más alto con el que se sigue detectando al menos el 50 % de las cancelaciones. Resulta **0,378**, con el que fuera de muestra se obtiene precisión 0,571 y recall 0,500, marcando el 22,8 % de las reservas. Exigir más recall obliga a marcar muchas más reservas: con recall 0,8 la precisión baja a 0,449 y se marca el 46,5 %.

### Evaluación final en test

El random forest ajustado, con el umbral 0,378 fijado de antemano, se evalúa una única vez sobre el test (las 25.952 reservas más recientes):

| Métrica en test | Valor |
|---|---|
| PR-AUC | 0,637 (IC 95 %: 0,626-0,648) |
| ROC-AUC | 0,809 (IC 95 %: 0,803-0,814) |
| Precisión (umbral 0,378) | 0,566 (IC 95 %: 0,557-0,576) |
| Recall (umbral 0,378) | 0,697 (IC 95 %: 0,688-0,706) |
| Reservas marcadas | 40,8 % (tasa real de cancelación en test: 33,2 %) |

Matriz de confusión: 12.750 verdaderos negativos, 4.596 falsos positivos, 2.606 falsos negativos y 6.000 verdaderos positivos. De las reservas marcadas se cancela el 56,6 %, frente al 33,2 % que se obtendría marcando al azar (1,71 veces más).

![Resultados en test](images/04_test_resultados.png)

**Cómo leer estas cifras:**

- La PR-AUC de test (0,637) no es directamente comparable con la de validación (0,592): esta métrica depende de la proporción de cancelaciones, que en test es del 33,2 % frente al 25,3 % del entrenamiento. La ROC-AUC (0,809 frente a 0,788), que no depende de esa proporción, es una comparación más justa.
- La **precisión se mantiene** (0,566 frente a 0,571), pero el **recall sube a 0,697** en lugar de 0,50, y se marca el 40,8 % de las reservas en vez del 22,8 % esperado: el test tiene más cancelaciones que el entrenamiento y con el mismo umbral se supera más veces. El umbral cumple el mínimo de recall, pero marca más reservas de las previstas.
- **Frente al modelo base:** la regresión logística obtiene en test PR-AUC 0,604 y ROC-AUC 0,789, y a igual recall (0,697) una precisión de 0,554. El random forest mejora, pero de forma modesta.
- **Por hotel:** el modelo ordena bien en ambos (ROC-AUC 0,799 en *City Hotel* y 0,847 en *Resort Hotel*), pero un único umbral se comporta distinto: en *City Hotel* marca el 50,8 % de las reservas (precisión 0,545, recall 0,802) y en *Resort Hotel* el 22,9 % (precisión 0,649, recall 0,484).
- **Calibración:** el modelo subestima el nivel de cancelación (probabilidad media 0,288 frente a una tasa real de 0,332), consecuencia de la tendencia creciente. Aun así ordena bien el riesgo: la tasa real de cancelación crece desde el 0,2 % en el decil de menor riesgo hasta el 71,7 % en el de mayor riesgo. Las probabilidades sirven para priorizar, no como valores absolutos exactos.

### Factores asociados a la cancelación

- **Importancia por permutación** (caída de PR-AUC en test al barajar cada variable): país de origen (0,150), agencia (0,112), antelación de la reserva (0,073), tipo de depósito (0,039), segmento de mercado (0,024) y tipo de cliente (0,022). La estancia, la tarifa y el hotel pesan bastante menos. Mide en qué se apoya el modelo, no qué causa las cancelaciones.
- **Regresión logística** (para ver la dirección). Con el resto de variables controladas, se asocian con **más** cancelación el depósito no reembolsable (*odds ratio* 4,95), los clientes de Portugal (4,46), las agencias 9 y 240 (3,27 y 2,71) y una mayor antelación (2,21 por desviación típica). Se asocian con **menos** cancelación no tener depósito (0,29), la agencia 28 (0,34), el tipo de cliente *Contract* (0,44) y ser cliente repetido (0,52). El resultado del depósito no reembolsable es contraintuitivo (solo afecta al 1,2 % de las reservas) y probablemente refleja cómo se registra ese tipo de reservas en los datos, por lo que no debe leerse como recomendación. Los *odds ratios* son asociaciones, no causas.

### Dinero en riesgo

Se aproxima el valor de cada reserva como `adr` × noches y el dinero en riesgo como probabilidad de cancelar × valor. En el test, las reservas suman 12,80 M€, el modelo estima 4,08 M€ en riesgo y las reservas realmente canceladas suponían 4,94 M€: el modelo infraestima un 17 %, coherente con la subestimación de las probabilidades.

Priorizar por dinero en riesgo funciona: revisando el **10 %** de las reservas con más riesgo se captura el 41,8 % del ingreso cancelado; con el **20 %**, el 61,0 %; con el **30 %**, el 74,0 % (al azar sería el 10, 20 y 30 %). Con el umbral elegido se marcan 6.000 reservas que sí se cancelan (3,57 M€) y 4.596 que no (2,47 M€); el ingreso cancelado que no se detecta es de 1,36 M€. Es una exposición, no una pérdida efectiva: una habitación cancelada puede volver a venderse.

![Captura del dinero en riesgo](images/04_captura_dinero_en_riesgo.png)

## Conclusiones

- **¿Es posible predecir la cancelación en el momento de la reserva?** Sí, con una capacidad moderada. El random forest (`max_depth` 14, `min_samples_leaf` 80, `max_features` 0,3), sin balanceo y con umbral 0,378, alcanza en test una PR-AUC de 0,637 y una ROC-AUC de 0,809. De cada 100 reservas marcadas, unas 57 se cancelan (frente a 33 al azar) y se detecta el 70 % de las cancelaciones. La mejora frente a la regresión logística, mucho más sencilla, es real pero modesta.
- **¿Qué factores se asocian más a la cancelación?** El país de origen, la agencia, la antelación de la reserva y el tipo de depósito; después, el segmento de mercado y el tipo de cliente. Son asociaciones, no causas: país y agencia recogen probablemente el comportamiento de distintos canales de venta.
- **Valor para el negocio:** revisar primero el 20 % de las reservas con más dinero en riesgo permite capturar el 61 % del ingreso que acaba cancelándose.

**Limitaciones**

- Las cancelaciones **crecen con el tiempo**: el modelo subestima el nivel de cancelación en test y el umbral marca más reservas de las previstas (40,8 % frente al 22,8 %). En un uso real habría que reentrenar y recalibrar el umbral periódicamente.
- Un umbral único se comporta de forma distinta en los dos hoteles; un umbral por hotel sería una mejora.
- `adr` se mantiene como variable bajo el supuesto de que es conocida en el momento de la reserva; si no lo fuera, habría que retirarla.
- El test cubre un único periodo (de febrero a agosto de 2017), por lo que el resultado puede no extrapolarse a otras temporadas. La estacionalidad aprendida con los años anteriores puede no generalizar.
- Solo se dispone de dos hoteles portugueses y no hay identificador de reserva, por lo que no puede garantizarse que todos los registros idénticos eliminados fueran duplicados reales.
- Las importancias y los coeficientes describen asociaciones, no relaciones causales.

## Estructura del proyecto

El proyecto se organiza en diferentes directorios para facilitar la reproducibilidad, el mantenimiento del código y la separación entre los datos, los análisis y la documentación.

- `data/`: conjunto de datos original (`hotel_bookings.csv`).
- `data/processed/`: datos limpios y particiones generados por los notebooks (`df_limpio.parquet`, `train.parquet`, `test.parquet`, `train_fe.parquet`, `test_fe.parquet` y `columnas_modelo.json`).
- `notebooks/`: un notebook por etapa (ver tabla siguiente).
- `images/`: gráficos generados por los notebooks.
- `html/`: notebooks exportados a HTML.
- `models/`: modelo final entrenado (`modelo_final.joblib`).
- `reports/` y `docs/`: tablas de resultados (CSV) y documentación adicional.
- `requirements.txt`: dependencias del proyecto.

| Notebook | Etapa | Lee | Guarda |
|---|---|---|---|
| `01_EDA.ipynb` | Análisis exploratorio y limpieza | `hotel_bookings.csv` | `df_limpio.parquet` |
| `02_separacion_dataset.ipynb` | Partición temporal y eliminación de variables con fuga | `df_limpio.parquet` | `train.parquet`, `test.parquet` |
| `03_feature_engineering.ipynb` | Ingeniería y selección de variables | `train.parquet`, `test.parquet` | `train_fe.parquet`, `test_fe.parquet`, `columnas_modelo.json` |
| `04_modelado_hiperparametros_y_conclusiones.ipynb` | Modelos, hiperparámetros, umbral, evaluación final, interpretación y dinero en riesgo | `train_fe.parquet`, `test_fe.parquet` | `models/modelo_final.joblib`, tablas en `reports/` y figuras en `images/` |

El proyecto se organiza en diferentes directorios para facilitar la reproducibilidad, el mantenimiento del código y la separación entre los datos, los análisis y la documentación.

- `data/`: conjunto de datos original (`hotel_bookings.csv`).
- `data/processed/`: datos limpios y particiones generados por los notebooks (`df_limpio.parquet`, etc.).
- `notebooks/`: notebooks por etapas (`01_EDA.ipynb`, `02_separacion_dataset.ipynb`, ...).
- `images/`: gráficos generados por los notebooks.
- `html/`: notebooks exportados a HTML.
- `models/`: modelos entrenados.
- `reports/` y `docs/`: informes y documentación adicional.
- `requirements.txt`: dependencias del proyecto.

## Instrucciones de ejecución

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/fatimamartinezz/aprendizaje_grupal.git
   cd aprendizaje_grupal
   ```

2. Instalar las dependencias, si no están ya disponibles: `pip install -r requirements.txt`.

3. Comprobar que `data/hotel_bookings.csv` existe (se descarga desde el enlace de Kaggle indicado arriba).

4. Abrir Jupyter y ejecutar los notebooks **en orden** (*Restart & Run All* en cada uno) desde la carpeta `notebooks/`, porque las rutas son relativas (`../data`, `../images`). Cada notebook lee lo que guarda el anterior en `data/processed/`. El notebook 04 tarda unos minutos por las búsquedas de hiperparámetros.