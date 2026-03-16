# Análisis descriptivo de oportunidades de inversión — Airbnb Buenos Aires

## Descripción del proyecto

Este proyecto constituye un análisis descriptivo del mercado de Airbnb en Buenos Aires con el objetivo de identificar oportunidades de inversión y formular recomendaciones estratégicas basadas en datos para un grupo inversor.

El análisis integra tres datasets con información sobre propiedades, disponibilidad y reseñas de huéspedes. A partir de estos datos se examinaron variables clave como precios, tasas de ocupación, ubicación geográfica y valoraciones de usuarios, con el fin de caracterizar el mercado y detectar patrones relevantes para la toma de decisiones.

El proyecto fue desarrollado en dos etapas complementarias: una exploración inicial en Python y un proceso de transformación, modelado y visualización final en Power BI.

### Preguntas que guían el análisis

- ¿Cuáles son las características más rentables de las propiedades?
- ¿Qué tipo de propiedades y en qué ubicaciones presentan mejores oportunidades de inversión?
- ¿Qué relación existe entre los precios y sus valoraciones?
- ¿Qué recomendaciones de inversión podemos realizar?

---

## Estructura del repositorio

```
📁 1-EDA/
   └── EDA_AirBnB.ipynb
📁 2-ETL y Dashboard/
   └── Airbnb_Analysis_PowerBi.pbix
README.md
```



---

## Fuentes de datos

Los datos provienen de tres archivos `.csv` descargados de Inside Airbnb:

- **listings.csv** — información detallada sobre las propiedades: tipo de alojamiento, capacidad, precio por noche, ubicación geográfica y características del anfitrión.
- **calendar.csv** — disponibilidad diaria y precios de cada propiedad a lo largo del tiempo, lo que permite analizar la ocupación y la estacionalidad del mercado.
- **reviews.csv** — reseñas dejadas por los huéspedes, incluyendo fecha de publicación, lo que permite aproximar la actividad histórica y la demanda por zona.

Los tres archivos fueron descargados de https://insideairbnb.com/get-the-data/.

---

## Indicadores clave de rendimiento (KPIs)

| Indicador | Descripción |
|---|---|
| **Precio promedio por noche** | Mide el valor de mercado de las propiedades y permite comparar rentabilidad entre tipos de alojamiento y ubicación. |
| **Tasa de ocupación** | Porcentaje de noches ocupadas sobre el total disponible. |
| **Ingreso mensual estimado** | Combina precio y ocupación en un único indicador: `precio promedio × tasa de ocupación × 30 días`. |
| **Ubicación geográfica** | Variable transversal que permite identificar en qué zonas se concentran las mejores combinaciones de precio, ocupación e ingreso. |

---

## Flujo de trabajo y herramientas

```
Datos crudos (CSV)
      │
      ▼
 Python / Jupyter
  └── EDA: exploración, diagnóstico, visualizaciones iniciales
      │
      ▼
 Power BI / Power Query
  └── ETL: limpieza y transformación definitiva
  └── Modelado: relaciones entre tablas
  └── DAX: medidas calculadas
  └── Dashboard: visualizaciones interactivas
```

---

## Análisis Exploratorio de Datos (EDA) — Python

El análisis exploratorio se realizó en un Jupyter Notebook con las bibliotecas `pandas`, `matplotlib` y `seaborn`. Cada dataset fue analizado individualmente y luego en combinación con los demás.

Para cada archivo se revisaron dimensiones (`.shape`), tipos de datos (`.info`), estadísticas descriptivas (`.describe`), valores nulos (`.isnull().sum()`) y duplicados (`.duplicated().sum()`). Las transformaciones fueron mínimas y siempre sobre copias del dataset original (`.copy()`).

### listings.csv

**Técnicas usadas:**
- `value_counts` para distribución de tipos de alojamiento y propiedad
- Conversión de tipos (`astype`, `str.replace`, `pd.to_numeric` con `errors='coerce'`)
- `groupby` con `mean` y `sort_values` para precio promedio por barrio, dormitorios y capacidad
- `corr` para correlación entre precio y valoración

**Visualizaciones:**
- Histograma de distribución de precios por noche (con filtrado de outliers)
- Boxplot de precios según tipo de alojamiento (con filtrado de outliers)
- Gráfico de barras horizontal: top 10 barrios por precio promedio

**Observaciones:** la distribución de precios mostró una concentración entre $1.000 y $2.000 por noche. Los `entire home/apt` presentan la mediana más alta y mayor variabilidad. A mayor cantidad de dormitorios y capacidad, mayor es el precio promedio. Villa Gral. Mitre, Puerto Madero y Villa Santa Rita lideran en precio por barrio. No se encontró correlación entre precio y valoración.

### calendar.csv

**Técnicas usadas:**
- `unique` y `value_counts` para explorar la variable `available`
- `mean` con función `lambda (x == "f").mean()` para calcular tasa de ocupación
- `merge` con listings para incorporar `room_type` y `neighbourhood_cleansed`
- `pd.to_datetime` para conversión de fechas y `dt.month` para extracción del mes
- `sort_values` y `head` para filtrar top 10

**Visualizaciones:**
- Gráfico de barras horizontal: tasa de ocupación por tipo de alojamiento
- Gráfico de barras horizontal: top 10 barrios por tasa de ocupación
- Gráfico de barras horizontal: top 10 barrios por ingreso estimado (precio × ocupación)
- Gráfico de línea con marcadores: estacionalidad mensual de la ocupación

**Observaciones:** la tasa de ocupación promedio global fue de aproximadamente 42%. `Shared room`, `private room` y `entire home/apt` presentaron tasas similares (42%–44%), mientras que `hotel room` mostró una tasa significativamente menor (≈20%). Se identificó un patrón estacional claro: temporada alta en enero–abril y noviembre–diciembre (≈50%) y temporada baja en junio–julio (≈25%). Villa Gral. Mitre apareció tanto en el top de precios como en el de ocupación, posicionándose como el barrio con mayor ingreso estimado.

### reviews.csv

**Técnicas usadas:**
- `merge` con listings
- `groupby` para conteo de reseñas por barrio
- `sort_values` y `head` para filtrar top 10

**Visualizaciones:**
- Gráfico de barras horizontal: top 10 barrios por cantidad de reseñas

**Observaciones:** Palermo y Recoleta concentraron la mayor actividad histórica, con volúmenes de reseñas muy superiores al resto, lo que sugiere mercados consolidados con alta rotación de huéspedes y menor riesgo de inversión.

---

## Transformación, modelado y visualización — Power BI

### Transformación en Power Query

Las tres tablas fueron cargadas a partir de sus versiones raw y transformadas de manera independiente antes de ser relacionadas en el modelo.

#### listings

Se eliminaron las columnas no relevantes para el análisis, conservando: `price`, `id`, `neighbourhood_cleansed`, `country`, `room_type`, `bedrooms`, `beds`, `number_of_reviews`, `instant_bookable` y `reviews_per_month`. Se reemplazó el símbolo `$` en la columna `price` para convertirla a tipo numérico. Se aplicaron filtros sucesivos para eliminar filas con valores nulos o erróneos en columnas clave, incluyendo un paso final que excluye los registros donde `bedrooms` es nulo. Las columnas fueron reordenadas y el tipo de dato de `price` fue cambiado a número decimal.

#### calendar

Se quitaron las columnas innecesarias, conservando `listing_id`, `date`, `available` y el campo calculado `occupied`. La columna `available` (tipo texto `"t"`/`"f"`) fue transformada en una columna numérica binaria llamada `occupied`, asignando `1` cuando el valor es `"f"` (propiedad ocupada) y `0` en caso contrario, con tipo entero. Desde `date` se extrajeron las columnas `Mes` y `Año` (tipo entero) y se agregó `mes_nombre` con la fórmula `Text.Start(Date.MonthName([date]), 3)` para obtener las primeras tres letras del nombre del mes.

#### reviews

Se eliminaron las columnas no relevantes, conservando `listing_id` y `date`. Desde esta última se extrajeron `Mes` y `Año` mediante `Date.Month([date])` y `Date.Year([date])`. Esta tabla se utiliza exclusivamente como indicador proxy de actividad histórica.

### Modelado de datos

El modelo sigue un esquema de estrella simplificado donde `listings` actúa como tabla de dimensiones central y `calendar` y `reviews` como tablas de hechos. Se establecieron dos relaciones de uno a muchos (1:*):

- `listings[id]` → `calendar[listing_id]`
- `listings[id]` → `reviews[listing_id]`

La tabla `medidas` es una tabla desconectada que centraliza todas las medidas DAX, siguiendo buenas prácticas de modelado.

### Medidas DAX

| Medida | Descripción |
|---|---|
| `Cantidad_alojamientos` | `DISTINCTCOUNT` de `listings[id]` |
| `Cantidad_reviews` | `COUNT` de `reviews[listing_id]` |
| `Precio_prom` | `AVERAGE` de `listings[price]` |
| `Tasa_ocupacion` | `AVERAGE` de `calendar[occupied]` (1 = ocupado, 0 = disponible) |
| `Ingreso_mensual_estimado` | `Precio_prom × Tasa_ocupacion × 30` |

### Dashboard

#### Página 1: Análisis por barrios

Esta página responde las preguntas centrales del proyecto: ¿en qué barrios conviene invertir y por qué?

**Barrios más rentables — Ingreso mensual** *(barras horizontal)*
Top 10 de barrios por ingreso mensual estimado. Villa Gral. Mitre lidera con $205 mil, seguido por Monte Castro ($88 mil) y Puerto Madero ($84 mil).

**Barrios con mayor demanda — Ocupación** *(barras horizontal)*
Top 10 de barrios por tasa de ocupación. Monte Castro encabeza con 58%, seguido por Villa Gral. Mitre (53%) y Villa Pueyrredón (52%). Cruzar este ranking con el de ingresos permite distinguir los barrios que combinan alta demanda con buen precio.

**Ingreso estimado y ocupación por dormitorios** *(barras + línea, doble eje)*
Relaciona la cantidad de dormitorios con el ingreso mensual estimado (barras) y la tasa de ocupación (línea). Las propiedades de 4 a 6 dormitorios concentran los ingresos más altos, aunque la ocupación tiende a decrecer con el tamaño. *Gráfico nuevo respecto al EDA*, incorporado para orientar la decisión de inversión también por tamaño de propiedad.

**Sweet spots: barrios por ingreso, ocupación y cantidad** *(dispersión con burbujas)*
Integra tres dimensiones: tasa de ocupación (eje X), ingreso estimado (eje Y) y cantidad de alojamientos (tamaño de burbuja). Las líneas de referencia delimitan el cuadrante óptimo. Villa Gral. Mitre se posiciona como outlier positivo. *Gráfico nuevo respecto al EDA*, diseñado para sintetizar el análisis y facilitar la comparación simultánea de múltiples variables.

**Distribución geográfica de barrios** *(mapa)*
Contextualiza espacialmente los rankings anteriores. Los barrios más rentables se distribuyen tanto en zonas céntricas como en el oeste de la ciudad, lo que indica que las oportunidades no se limitan a las zonas turísticas tradicionales.

#### Página 2: Análisis descriptivo

Visión general del mercado con filtros interactivos por tipo de alojamiento y barrio.

**KPIs globales** *(tarjetas)*
24.000 alojamientos · Precio promedio $4.017/noche · Ocupación 42% · Ingreso mensual estimado $51.000. Se actualizan dinámicamente al filtrar.

**Distribución de precios por noche** *(histograma)*
Concentración en el rango $1.000–$4.000, con cola larga que refleja propiedades premium.

**Alojamientos según el tipo** *(barras horizontal)*
`Entire home/apt` domina con 18.324 unidades, seguido de `private room` (4.524), `shared room` (549) y `hotel room` (288).

**Ocupación por tipo de alojamiento** *(dona)*
`Shared room` y `private room` lideran en ocupación (46% y 43%), mientras `hotel room` muestra la tasa más baja (18%).

**Precio promedio vs. tasa de ocupación** *(dispersión)*
*Gráfico nuevo respecto al EDA.* Confirma visualmente la ausencia de correlación entre precio alto y mayor ocupación.

**Estacionalidad** *(líneas)*
Evolución mensual de la tasa de ocupación por tipo de alojamiento. Confirma el patrón estacional: temporada alta en enero–abril y noviembre–diciembre, baja en junio–julio.

**Resumen por tipo de alojamiento** *(tabla)*

| Tipo | Precio promedio | Tasa de ocupación | Ingreso mensual estimado |
|---|---|---|---|
| Shared room | $2.078 | 46% | $28.725 |
| Private room | $2.188 | 43% | $27.991 |
| Entire home/apt | $4.355 | 42% | $54.900 |
| **Total** | **$4.017** | **42%** | **$50.502** |


---

## Herramientas utilizadas

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
