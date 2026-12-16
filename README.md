# connectatel-analisis
# Análisis de datos 

## 1. Descripción del proyecto

El objetivo de este proyecto es analizar el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones con operaciones en México y Colombia, utilizando información registrada hasta el año 2024.

A través de técnicas de exploración, limpieza, análisis estadístico y visualización de datos, se busca conocer los hábitos de consumo de llamadas y mensajes, identificar valores atípicos y segmentar a los clientes según su edad y nivel de uso  con el fin de optimizar la oferta comercial y mejorar la experiencia del usuario.

## 2. Datasets utilizados

Para realizar el análisis se utilizaron tres archivos CSV:

| Dataset | Descripción | Información principal |
|---|---|---|
| `plans.csv` | Información de los planes disponibles. | Precio, minutos incluidos, GB incluidos y costos por consumo adicional. |
| `users_latam.csv` | Información de los clientes. | Identificador, edad, ciudad, fecha de registro, plan contratado y fecha de baja. |
| `usage.csv` | Registro del uso de los servicios. | Identificador de usuario, fecha, tipo de comunicación, duración de llamadas y longitud de mensajes. |

Los archivos deben estar disponibles para ejecutar el notebook.

## 3. Herramientas y tecnologías

El análisis se desarrolló utilizando:

- **Python:** lenguaje de programación.
- **Pandas:** carga, limpieza y manipulación de datos.
- **NumPy:** operaciones numéricas y creación de segmentos.
- **Matplotlib:** elaboración de visualizaciones.
- **Seaborn:** gráficos estadísticos.
- **Jupyter Notebook / Google Colab:** entorno de desarrollo y ejecución.

## 4. Etapas del análisis

El proyecto se desarrolló en las siguientes etapas:

### Paso 1. Carga y exploración de datos
- Carga de los tres datasets.
- Revisión de las primeras filas.
- Inspección de dimensiones, columnas y tipos de datos.

### Paso 2. Identificación de problemas de calidad
- Detección de valores nulos.
- Identificación de valores inválidos y sentinels.
- Revisión de inconsistencias en variables categóricas.
- Conversión y validación de fechas.

### Paso 3. Limpieza y preparación de datos
- Tratamiento de valores inválidos.
- Estandarización de variables.
- Conservación de valores nulos estructurales.
- Preparación de los datos para el análisis.

### Paso 4. Integración de información
- Agrupación de los registros de uso por cliente.
- Cálculo de mensajes, llamadas y minutos de llamadas.
- Unión de la información de usuarios con sus métricas de consumo.

### Paso 5. Análisis exploratorio y visualización
- Estadísticas descriptivas de las variables.
- Análisis de distribuciones de edad y consumo.
- Comparación de patrones de uso entre los planes Básico y Premium.
- Identificación de valores atípicos mediante diagramas de caja y el método IQR.

### Paso 6. Segmentación de clientes
Se crearon dos tipos de segmentos:

**Por nivel de uso:**
- Bajo uso.
- Uso medio.
- Alto uso.

**Por edad:**
- Joven: menor de 30 años.
- Adulto: de 30 a 59 años.
- Adulto mayor: 60 años o más.

### Paso 7. Insight ejecutivo para stakeholders
- Interpretación de los principales hallazgos.
- Identificación de segmentos con oportunidades comerciales.
- Evaluación de patrones de consumo extremo.
- Elaboración de recomendaciones para mejorar los planes y la fidelización de clientes.

## 5. Cómo ejecutar el notebook

El proyecto puede ejecutarse desde Google Colab o desde un entorno local con Jupyter Notebook.

### Opción B. Ejecutar en Jupyter Notebook

1. Clona o descarga este repositorio.
2. Instala las librerías necesarias.
3. Coloca los archivos CSV en la carpeta indicada por las rutas de lectura del notebook.
4. Abre el archivo `.ipynb` con Jupyter Notebook.
5. Ejecuta las celdas en orden.

Instalación de dependencias:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

## 6. Guía de reproducción

Para reproducir el análisis:

1. Descarga o clona el repositorio.
2. Verifica que los tres datasets estén disponibles.
3. Comprueba que las rutas de los archivos CSV coincidan con las utilizadas en el notebook.
4. Ejecuta las importaciones de librerías.
5. Corre las celdas secuencialmente para cargar, explorar y limpiar los datos.
6. Ejecuta las etapas de integración, análisis exploratorio y segmentación.
7. Revisa las visualizaciones y los resultados del análisis ejecutivo.

**Nota:** El notebook utiliza inicialmente las rutas `/datasets/plans.csv`, `/datasets/users_latam.csv` y `/datasets/usage.csv`. Si ejecutas el proyecto en Google Colab o en otro entorno, debes ajustar esas rutas a la ubicación real de los archivos.

## 7. Principales hallazgos

Entre los resultados del análisis se identificaron:

- El grupo de adultos (30 a 59 años) representa el segmento de edad más numeroso.
- El plan Básico concentra aproximadamente el 64.88% de los clientes.
- Los usuarios registran un promedio de 5.52 mensajes y 4.48 llamadas.
- Se identificaron valores atípicos en mensajes, llamadas y minutos de llamadas.
- Se crearon segmentos de clientes por edad y nivel de uso para orientar posibles estrategias comerciales.

## 8. Conclusiones

El análisis permite conocer mejor los hábitos de consumo de los clientes de ConnectaTel y detectar oportunidades para mejorar su oferta comercial.

Se recomienda mantener una alternativa accesible para los clientes de bajo consumo, fortalecer los beneficios del plan Premium y evaluar un plan intermedio para usuarios con consumo moderado. También se propone desarrollar estrategias de fidelización y paquetes personalizados para clientes con necesidades de comunicación más intensivas.


## Cómo ejecutar el notebook

El proyecto puede ejecutarse en Google Colab.

1. Descargar el archivo `.ipynb` desde este repositorio de GitHub.
2. Ingresar a [Google Colab](https://colab.research.google.com/).
3. Seleccionar **Archivo → Subir notebook** y cargar el archivo descargado.
4. Subir los datasets CSV necesarios (`plans.csv`, `users_latam.csv` y `usage.csv`).
5. Verificar y actualizar las rutas de los archivos en el código, si es necesario.
6. Ejecutar las celdas en orden o seleccionar **Entorno de ejecución → Ejecutar todas**.

**Librerías utilizadas:** Pandas, NumPy, Matplotlib y Seaborn.

## Guía de reproducción

Para reproducir el análisis:

1. Descargar los datasets originales.
2. Abrir el notebook en Google Colab.
3. Cargar los archivos CSV y verificar sus rutas.
4. Ejecutar las celdas para realizar la exploración y limpieza de datos.
5. Continuar con la integración de información, análisis estadístico y visualizaciones.
6. Ejecutar la segmentación de clientes por edad y nivel de uso.
7. Consultar los resultados, gráficos y conclusiones del análisis ejecutivo.
