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
- Reducción de la cardinalidad de las variables categóricas.
- Creación de indicadores binarios de intervención de agencias y empresas.

Las variables auxiliares que contienen información posterior a la realización de la reserva no se utilizarán en el entrenamiento.

## Plan de trabajo y metodología

### Preparación de los datos

- Excluir `reservation_status`, `reservation_status_date` y las variables derivadas de estas.
- Excluir `booking_changes`, `assigned_room_type` y `days_in_waiting_list`.Se asume que adr está disponible al reservar
- Comprobar la disponibilidad temporal de otras variables, especialmente `adr`.
- Verificar que no quedan valores ausentes ni categorías `Undefined` sin tratar.
- Crear `total_nights` como la suma de las noches entre semana y durante el fin de semana.
- Codificar mediante One-Hot Encoding las variables categóricas y el mes de llegada, cuya relación con la cancelación no es lineal ni monótona.
- Transformar o escalar las variables numéricas cuando el algoritmo lo requiera.
- Tratar `arrival_date_year` con cautela debido a las diferencias temporales observadas en las tasas de cancelación.
- Ajustar las transformaciones que dependan de los datos exclusivamente sobre el conjunto de entrenamiento.
- Realizar una división estratificada por `is_canceled` con semilla fija.

### Técnicas de modelado

- **Modelo base:** regresión logística, por su sencillez e interpretabilidad.
- **Modelos candidatos:** Naive Bayes, árbol de decisión y red bayesiana. Se valorará la incorporación de modelos de conjunto, como Random Forest o Gradient Boosting.
- Los modelos se compararán utilizando las mismas particiones de datos y condiciones de evaluación.
- Los hiperparámetros se ajustarán mediante validación cruzada sobre el conjunto de entrenamiento.
- Se evaluará el efecto del balanceo de clases, aplicándolo exclusivamente a los datos de entrenamiento y dentro de cada partición de validación cruzada.
- Se estudiará el ajuste del umbral de clasificación mediante la curva precisión-recall, priorizando la precisión de la clase positiva y manteniendo un recall mínimo aceptable.

### Evaluación de los resultados

- Se utilizarán como métricas de evaluación la precisión sobre la clase cancelada, recall, F1-score, accuracy, ROC-AUC y PR-AUC.
- Se analizarán las matrices de confusión para identificar los distintos tipos de errores.
- La selección del modelo, los hiperparámetros y el umbral de clasificación se realizará sin utilizar el conjunto de test.
- El conjunto de test se reservará para la evaluación final.
- Los factores asociados a la cancelación se analizarán mediante los coeficientes de la regresión logística y la importancia de variables en los modelos basados en árboles.
- Se combinará la probabilidad estimada de cancelación con el importe de la reserva para calcular el valor económico expuesto al riesgo. Esta estimación no representa necesariamente una pérdida económica efectiva.

## Estructura del proyecto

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
   git clone <https://github.com/fatimamartinezz/aprendizaje_grupal.git>
   cd aprendizaje_grupal
   ```

2. Instalar las dependencias, si no están ya disponibles: `pip install -r requirements.txt`.

3. Comprobar que `data/hotel_bookings.csv` existe (se descarga desde el enlace de Kaggle indicado arriba).

4. Abrir Jupyter y ejecutar los notebooks **en orden** (*Restart & Run All* en cada uno) desde la carpeta `notebooks/`, porque las rutas son relativas (`../data`, `../images`). Cada notebook lee lo que guarda el anterior en `data/processed/`.