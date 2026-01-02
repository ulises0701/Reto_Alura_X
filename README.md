Este repositorio contiene un proyecto de análisis de datos enfocado en la evasión de clientes (churn) de la empresa TelecomX.
El objetivo principal es identificar patrones y factores que influyen en la cancelación del servicio, utilizando datos estructurados y técnicas de análisis exploratorio.

El proyecto sigue una metodología ETL + EDA, ampliamente utilizada en proyectos de análisis y ciencia de datos.

Conjunto de datos

Archivo: TelecomX_Data.json

Formato: JSON

Contenido:

Información demográfica de los clientes

Servicios contratados

Detalles de facturación y pago

Variable objetivo: Churn

Se incluye un diccionario de datos (TelecomX_diccionario.md) para facilitar la comprensión de las columnas.

🛠️ Tecnologías utilizadas

Python 3

Pandas

Jupyter Notebook

Matplotlib y Seaborn

Metodología

El desarrollo del proyecto se organizó en las siguientes etapas:

Extracción de datos

Carga del archivo JSON y exploración inicial del dataset para identificar su estructura, columnas y tipos de datos.

Transformación de datos

Limpieza de datos, tratamiento de valores faltantes, corrección de formatos y estandarización de variables categóricas.
Se creó la variable Cuentas_Diarias a partir del cargo mensual.

Carga y análisis

Se realizó un análisis exploratorio de datos (EDA), utilizando estadísticas descriptivas y visualizaciones para analizar la variable Churn y su relación con variables clave.

4️⃣ Informe final

Se sintetizaron los resultados obtenidos, identificando los principales factores asociados a la evasión de clientes.
