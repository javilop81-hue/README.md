# README.md
1. Objetivo del proyecto

Este proyecto tiene como objetivo analizar el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones, mediante herramientas de Python y Pandas.

Se busca identificar patrones de consumo, características de los clientes y oportunidades de negocio que permitan optimizar los planes de servicio, mejorar la experiencia del cliente y reducir la pérdida de usuarios (churn).

2. Datos utilizados

El análisis utiliza tres conjuntos de datos:

plans.csv: información de los planes, incluyendo precios mensuales, minutos, mensajes y datos incluidos.

users_latam.csv: información de los clientes, como edad, ciudad, fecha de registro, plan contratado y fecha de cancelación.

usage.csv: registros de consumo de los usuarios, incluyendo llamadas, mensajes, fechas, duración y longitud de uso.

Los archivos CSV deben estar disponibles en la carpeta de datos para ejecutar el proyecto.

Periodo analizado: consultar las fechas disponibles en los archivos originales y documentar aquí el intervalo exacto.

3. Herramientas y tecnologías

Python

Pandas

NumPy

Matplotlib

Seaborn

Jupyter Notebook / Google Colab

GitHub

4. Metodología

El proyecto se desarrolló mediante las siguientes etapas:

Carga de datos: importación de los archivos CSV y revisión de su estructura.

Exploración: análisis de dimensiones, tipos de datos, estadísticas descriptivas y valores faltantes.

Limpieza: tratamiento de valores nulos, corrección de tipos de datos y revisión de fechas.

Agregación: integración de información de clientes, planes y consumo.

Visualización: elaboración de histogramas y gráficos para identificar patrones de comportamiento.

Detección de outliers: aplicación del método IQR para identificar valores atípicos.

Segmentación: clasificación de clientes por edad y nivel de uso.

Conclusiones: generación de recomendaciones comerciales basadas en los resultados.

5. Principales hallazgos

Distribución de planes

Plan Básico: 64.88% de los clientes.

Plan Premium: 35.12% de los clientes.

El plan Básico concentra la mayor proporción de usuarios.

Calidad de los datos

Se identificaron valores faltantes en las variables de duración y longitud de uso. Estos faltantes están relacionados principalmente con el tipo de servicio registrado.

En duration, los registros de mensajes presentan una proporción muy elevada de valores faltantes.

En length, los registros de llamadas presentan una proporción muy elevada de valores faltantes.

Esto demuestra la importancia de distinguir los datos que no aplican de los errores de captura.

Segmentación de clientes

Se identificaron tres grupos de uso:

Bajo uso.

Uso medio.

Alto uso.

También se clasificaron los clientes por edad:

Jóvenes: menores de 30 años.

Adultos: de 30 a 59 años.

Adultos mayores: 60 años o más.

Los gráficos muestran una mayor concentración de clientes en el grupo de uso medio y en el segmento de adultos.

6. Recomendaciones de negocio

A partir del análisis se proponen las siguientes estrategias:

Diseñar planes económicos para clientes de bajo consumo.

Fortalecer la oferta Premium para usuarios de alto consumo.

Desarrollar promociones dirigidas al segmento joven.

Crear beneficios de fidelización para clientes con mayor permanencia.

Adaptar los servicios a las necesidades de cada grupo de edad.

Mejorar la calidad y consistencia de los datos para facilitar futuras decisiones.

7. Cómo ejecutar el proyecto

Clonar o descargar este repositorio.

Abrir el notebook ubicado en la carpeta notebooks/.

Instalar las librerías necesarias:

pip install pandas numpy matplotlib seaborn jupyter

Colocar los archivos CSV en la carpeta de datos correspondiente.

Verificar y ajustar las rutas de lectura de los archivos.

Abrir el notebook en Jupyter Notebook o Google Colab.

Ejecutar todas las celdas en orden.

8. Estructura del proyecto

connectatel-analysis/
│
├── data/
│   ├── plans.csv
│   ├── users_latam.csv
│   └── usage.csv
│
├── notebooks/
│   └── connectatel_analysis.ipynb
│
└── README.md

Nota: los archivos CSV pueden mantenerse fuera del repositorio si contienen información que no se puede publicar. En ese caso, se deben proporcionar instrucciones para obtenerlos.

9. Autoría

Proyecto desarrollado como parte de un ejercicio de análisis de datos utilizando Python y Pandas.

Autor: Juan Javier López Rosales
