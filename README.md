Miembros del grupo: Natalia Benavente Melgar (natalia.benavente@cunef.edu), Fátima Martínez Luna (fatima.martinez@cunef.edu), Ariel Nicolás Nájera Peso (ariel.najera@cunef.edu) y María Pérez García (m.perezgarcia@cunef.edu).

# Ruta al repositorio
https://github.com/fatimamartinezz/aprendizaje_grupal.git

# Predicción de cancelaciones de reservas hoteleras

Proyecto de clasificación supervisada binaria que predice, en el momento de hacer la reserva, si esta acabará cancelándose, y que estudia qué factores se asocian más a la cancelación.

## Problema y objetivo

Las cancelaciones generan pérdidas de ingresos, reducen la ocupación y dificultan la planificación de recursos. Identificar con antelación las reservas con mayor probabilidad de cancelación permitiría a los hoteles mejorar su gestión y adoptar medidas preventivas.

**Preguntas que se quieren responder:**

1. ¿Es posible predecir, en el momento de la reserva, si esta se cancelará a partir de sus características (antelación, tipo de cliente, canal de venta, depósito, etc.)?
2. ¿Qué factores se asocian más a la cancelación?

**Enfoque:**

- Un único modelo entrenado con los dos hoteles, con `hotel` como variable.
- Solo se usan variables conocidas en el momento de la reserva. Se excluyen `reservation_status` y `reservation_status_date`, que revelan el resultado, y se revisan `booking_changes`, `assigned_room_type` y `days_in_waiting_list` para evitar fuga de información.
- Un falso positivo es el error más costoso (por ejemplo, al asignar la habitación de una reserva que luego no se cancela), por lo que se prioriza la **precisión sobre la clase cancelada**, sin perder de vista el recall, ajustando el umbral de decisión.
- De forma complementaria, la probabilidad de cancelación se combina con `adr` y el número de noches para estimar el **dinero en riesgo**.

**Variable objetivo:** `is_canceled` (1 = cancelada, 0 = no cancelada). Los *no-show* se consideran cancelación.

## Datos

Se usa el conjunto **Hotel Booking Demand** (Kaggle): 119.390 reservas y 32 variables de dos establecimientos, un hotel urbano (City Hotel) y uno vacacional (Resort Hotel), con llegadas entre julio de 2015 y agosto de 2017.

| Grupo | Variables |
|---|---|
| Tipo de establecimiento | `hotel` |
| Información temporal | `lead_time`, `arrival_date_year`, `arrival_date_month`, `arrival_date_week_number`, `arrival_date_day_of_month` |
| Características de la estancia | `stays_in_weekend_nights`, `stays_in_week_nights`, `meal`, `reserved_room_type`, `assigned_room_type` |
| Características del cliente | `adults`, `children`, `babies`, `country`, `customer_type` |
| Historial del cliente | `is_repeated_guest`, `previous_cancellations`, `previous_bookings_not_canceled` |
| Gestión de la reserva | `market_segment`, `distribution_channel`, `booking_changes`, `deposit_type`, `agent`, `company`, `days_in_waiting_list` |
| Información económica | `adr` |
| Preferencias del cliente | `required_car_parking_spaces`, `total_of_special_requests` |
| Resultado de la reserva | `is_canceled`, `reservation_status`, `reservation_status_date` |

## Preprocesamiento inicial

El preprocesamiento se aplica sobre una copia del conjunto original (`df_limpio`). De los 119.390 registros originales se eliminaron 32.978 (27,6 %): 31.994 duplicados (que dejaron 87.396 reservas) y 984 registros inválidos. El conjunto final contiene **86.412 reservas**, con un 27,7 % de cancelaciones (72,3 % frente a 27,7 %, un desbalance moderado).

**Duplicados.** Se eliminaron los 31.994 registros idénticos. Conservarlos sobrerrepresentaría ciertos patrones y permitiría que una misma reserva apareciera en entrenamiento y en test, inflando artificialmente el rendimiento.

**Valores ausentes.**
- `agent` y `company`: la ausencia indica que la reserva no pasó por agencia o empresa, así que no se imputan. Se sustituyen por los indicadores binarios `tiene_agente` y `tiene_empresa`.
- `country`: no se imputa ni se elimina. Se crea `country_grupo` con los 10 países más frecuentes, "Otros" y "Desconocido".
- `children`: 4 reservas con valor ausente, que se eliminan. La variable se convierte a entero.

**Valores *Undefined*.** En `meal`, *Undefined* y *SC* significan lo mismo y se unifican bajo *SC*. En `distribution_channel` quedó una única reserva *Undefined*, que se eliminó.

**Valores atípicos e inconsistencias.**
- Se eliminan las reservas con estancias de cero noches o sin adultos (976), la de 10 niños, y dos registros con `adr` imposible (uno negativo y otro de 5.400).
- Se conservan los valores altos de `adr` (máximo 510, solo 7 reservas por encima de 400) y de `lead_time` (hasta 709 días), por ser plausibles.
- Se conservan por ahora los 1.046 registros con `adr` igual a cero y las 12 reservas con 20 a 55 adultos (probables grupos). Su tratamiento se decide al preparar el modelado.

**Otras transformaciones.** `reservation_status_date` se convierte a fecha y se crean `arrival_date` y `dias_hasta_llegada`, que sirvieron para comprobar que la fecha de estado revela el desenlace de la reserva.

## Plan de trabajo

### Preparación de los datos

- Excluir `reservation_status` y `reservation_status_date`. Eliminar `booking_changes`, `assigned_room_type` y `days_in_waiting_list` si no puede justificarse que se conocen en el momento de la reserva.
- Revisar los registros atípicos conservados (por ejemplo, `adr` igual a cero), documentar el criterio y comprobar que no quedan valores ausentes ni categorías *Undefined* sin tratar.
- Crear `total_nights` (noches de fin de semana + noches entre semana).
- Codificar con one-hot las variables categóricas (`hotel`, `meal`, `market_segment`, `distribution_channel`, `deposit_type`, `customer_type`, `reserved_room_type`, `country_grupo`) y el mes de llegada, cuya relación con la cancelación no es lineal.
- Transformar o escalar las numéricas asimétricas (`lead_time`, `adr`) solo en los modelos sensibles a la escala.
- Tratar `arrival_date_year` con cautela: la tasa de cancelación crece de un año a otro (20,5 % en 2015, 26,6 % en 2016, 32,0 % en 2017) y podría no mantenerse.
- Ajustar todas las transformaciones solo con el conjunto de entrenamiento y aplicarlas después a validación y test.
- Dividir los datos de forma estratificada por `is_canceled` y con semilla fija. Se comparará con una partición temporal (entrenar con los primeros años y probar con el último) y se justificará la elegida.

### Técnicas de modelado

- **Modelo base:** regresión logística, sencilla e interpretable.
- **Modelos candidatos:** Naive Bayes, árbol de decisión y red bayesiana. Si los resultados lo justifican, se valorarán modelos de conjunto como random forest o gradient boosting. La selección final dependerá del rendimiento y de la utilidad para este conjunto de datos.
- Todos los modelos se entrenan con las mismas variables y la misma partición. Los hiperparámetros se ajustan con validación cruzada sobre el conjunto de entrenamiento.
- **Desbalance:** se entrenan los modelos con y sin balanceo, aplicado solo al conjunto de entrenamiento.
- **Umbral de decisión:** no se usa 0,5. Se elige a partir de la curva precisión-recall en validación, el más alto que mantenga un recall mínimo aceptable.

### Evaluación de los resultados

- No se usa la exactitud como métrica principal. Se comparan los modelos con la **precisión sobre la clase cancelada**, el recall, el F1, el AUC y el PR-AUC, y se analiza la matriz de confusión.
- El modelo se selecciona con el conjunto de validación y el test se usa **una única vez** al final.
- Los factores asociados a la cancelación se estudian con los coeficientes de la regresión logística y la importancia de variables en los modelos de árboles, interpretándolos como asociaciones y no como causas.
- Se combina la probabilidad estimada con `adr` y el número de noches para calcular el dinero en riesgo de cada reserva.

## Limitaciones

- Los datos proceden de solo dos hoteles.
- El periodo es limitado (julio de 2015 a agosto de 2017) y 2015 y 2017 son años incompletos, por lo que las diferencias entre años pueden estar condicionadas por la estacionalidad.
- La tendencia creciente de cancelaciones podría no mantenerse en el futuro.
