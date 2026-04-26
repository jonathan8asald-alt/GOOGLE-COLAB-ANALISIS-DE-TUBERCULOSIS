# Análisis de la Incidencia de Tuberculosis a Nivel Mundial

## Introducción
Este repositorio contiene un análisis exhaustivo de la incidencia de tuberculosis a nivel mundial, utilizando datos demográficos y epidemiológicos de la Organización Mundial de la Salud (OMS). El objetivo principal es explorar las tendencias de la enfermedad a lo largo del tiempo, identificar patrones por género, grupo de edad y método de diagnóstico, y calcular la tasa de incidencia en relación con la población. Este análisis busca proporcionar una visión clara de la carga global de la tuberculosis y sus dinámicas.

## Conjunto de Datos
El análisis se basa en dos fuentes de datos principales:

1.  **`population.csv`**: Contiene información sobre la población total por país y año.
2.  **`who.csv`**: Proporciona datos detallados sobre los nuevos casos de tuberculosis, desagregados por país, año, género, grupo de edad y método de diagnóstico. Los métodos de diagnóstico incluyen:
    *   **Smear Positive Pulmonary Tuberculosis (sp)**: Tuberculosis pulmonar con baciloscopia positiva.
    *   **Smear Negative Pulmonary Tuberculosis (sn)**: Tuberculosis pulmonar con baciloscopia negativa.
    *   **Extrapulmonary Tuberculosis (ep)**: Tuberculosis extrapulmonar.
    *   **Relapse Cases (rel)**: Casos de recaída.

## Estructura del Notebook
El notebook está organizado en las siguientes secciones:

### 1. Carga de Datos
*   Montaje de Google Drive para acceso a los archivos CSV.
*   Importación de librerías esenciales como `pandas` y `numpy`.
*   Carga de los datasets `population.csv` y `who.csv` en DataFrames de pandas.

### 2. Limpieza y Manipulación de Datos
*   **Exploración de Valores Nulos**: Identificación y manejo de valores `NaN` en ambos DataFrames. Se realiza una corrección específica para el código ISO2 de Namibia ('NA') y se rellenan otros valores faltantes en los casos de tuberculosis con ceros.
*   **Transformación de Datos**: Utilización de la función `melt()` de pandas para transformar el DataFrame `who` de un formato ancho a uno largo, facilitando el análisis por categorías.
*   **Extracción de Características**: Creación de nuevas columnas (`genero`, `metodo`, `grupoedad`) a partir de la columna 'variable' original, aplicando funciones personalizadas para clasificar los casos según el tipo de diagnóstico, género y grupo de edad.
*   **Renombrado de Columnas**: La columna `value` se renombra a `cases` para mayor claridad.
*   **Fusión de DataFrames**: Combinación del DataFrame de casos de tuberculosis (`who2`) con el DataFrame de población (`pop`) mediante una operación `merge` (`inner join`) para integrar la información demográfica.
*   **Exportación de Datos**: El DataFrame resultante (`df`) se guarda como `tuberculosis.csv` en Google Drive y en el entorno de la sesión.

### 3. Análisis Exploratorio de Datos (EDA)
*   **Resumen por Categorías**: Cálculo de la suma total de casos y su distribución porcentual por:
    *   Género (`genero`)
    *   Método de diagnóstico (`metodo`)
    *   Grupo de edad (`grupoedad`)
*   **Estadísticas Generales**: Determinación del número único de países, el año mínimo y máximo de los datos incluidos en el análisis.
*   **Cálculo de la Tasa de Incidencia**: Implementación de la fórmula de la tasa de incidencia (casos por cada 100,000 habitantes) a nivel de país-año y, posteriormente, a nivel global anual.

### 4. Visualizaciones
*   Importación de librerías de visualización como `matplotlib.pyplot`, `seaborn` y `plotly.express`.
*   Generación de gráficos de barras para visualizar la tasa de incidencia de tuberculosis a lo largo de los años, utilizando `seaborn` y `plotly`.
*   Guardado de las visualizaciones en formato de imagen en Google Drive.

## Requisitos
Para ejecutar este notebook, necesitarás las siguientes librerías de Python:
*   `pandas`
*   `numpy`
*   `matplotlib`
*   `seaborn`
*   `plotly`

Estas pueden instalarse usando `pip`:
```bash
pip install pandas numpy matplotlib seaborn plotly
```

## Cómo Ejecutar el Notebook
1.  Abre el notebook en Google Colab.
2.  Asegúrate de que los archivos `population.csv` y `who.csv` estén disponibles en la ruta especificada dentro de tu Google Drive (`/content/drive/MyDrive/PYTHON/`).
3.  Ejecuta las celdas secuencialmente para replicar el análisis completo, desde la carga de datos hasta las visualizaciones.
