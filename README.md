# chicago-taxi-demand-analysis

## Descripción del Proyecto
Este proyecto analiza datos de viajes en taxi en Chicago para la empresa Zuber, con el objetivo de identificar patrones en el comportamiento de los pasajeros y evaluar el impacto de factores externos, como el clima, en la duración de los viajes.

Se combinan consultas SQL, análisis exploratorio de datos y pruebas estadísticas para generar insights relevantes.

---

## Objetivo

- Analizar patrones de uso de taxis en Chicago
- Identificar empresas y zonas con mayor actividad
- Evaluar el impacto del clima en la duración de los viajes
- Validar una hipótesis mediante pruebas estadísticas

---

## Dataset

Fuentes de datos:

Tablas principales:
- neighborhoods: información de barrios
- cabs: información de vehículos
- trips: datos de viajes
- weather_records: condiciones climáticas

Archivos adicionales:
- project_sql_result_01.csv
- project_sql_result_04.csv
- project_sql_result_07.csv

---

## Metodología

### 1. Extracción de datos (Web Scraping)

- Se obtuvieron datos climáticos desde una página web
- Uso de:
  - requests
  - BeautifulSoup
  - pandas

---

### 2. Análisis Exploratorio (SQL)

Consultas realizadas:
- Número de viajes por empresa
- Empresas con nombres específicos ("Yellow", "Blue")
- Agrupación de empresas principales vs "Other"
- Análisis de barrios con mayor número de viajes

---

### 3. Análisis Exploratorio (Python)

- Carga y limpieza de datos
- Verificación de tipos de datos
- Identificación de los 10 barrios con más viajes
- Visualización de:
  - Empresas vs número de viajes
  - Barrios más populares

---

### 4. Preparación para prueba de hipótesis

- Unión de datos de viajes y clima mediante timestamp
- Clasificación de clima:
  - "Bad": lluvia o tormenta
  - "Good": condiciones normales
- Filtrado de viajes:
  - Desde Loop (id: 50)
  - Hasta O'Hare (id: 63)
  - Solo sábados

---

## Prueba de Hipótesis

Hipótesis planteadas:

- H0: La duración promedio de los viajes no cambia en sábados lluviosos
- H1: La duración promedio de los viajes cambia en sábados lluviosos

Configuración:
- Nivel de significancia: α = 0.05
- Prueba utilizada: comparación de medias (dos muestras independientes)

---

## Resultados

### Estadísticas descriptivas

Sábados lluviosos:
- Número de viajes: 180
- Duración promedio: 2427.21 segundos
- Mediana: 2540
- Desviación estándar: 721.31

Sábados sin lluvia:
- Número de viajes: 888
- Duración promedio: 1999.68 segundos
- Mediana: 1800
- Desviación estándar: 759.20

Porcentaje de días lluviosos:
- 16.85%

---

### Resultado estadístico

- p-value: 6.51e-12

Decisión:
- Se rechaza la hipótesis nula

---

## Análisis

- Existe una diferencia significativa en la duración de los viajes
- Los viajes en días lluviosos son considerablemente más largos
- La diferencia se mantiene incluso considerando:
  - Mediana
  - Desviación estándar
- A pesar de representar solo el 16.85% de los datos, los días lluviosos impactan fuertemente los tiempos de viaje

---

## Conclusiones

- El clima tiene un impacto significativo en la duración de los viajes
- Los días lluviosos incrementan considerablemente el tiempo de traslado
- La evidencia estadística respalda esta conclusión de forma sólida
- Este tipo de análisis puede ayudar a optimizar precios, rutas y disponibilidad de conductores

---
