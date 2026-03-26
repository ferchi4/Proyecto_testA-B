# **Prueba A/B: Sistema de Recomendación Mejorado**

Este proyecto se centra en el análisis estadístico riguroso de una prueba A/B realizada en una tienda de comercio electrónico internacional durante diciembre 2020 - enero 2021. El objetivo principal es evaluar si un sistema de recomendaciones personalizado mejorado incrementa la tasa de conversión en el embudo de compra (product_page → product_card → purchase) para usuarios nuevos de la Unión Europea, determinando si la mejora es estadísticamente significativa y prácticamente relevante para justificar su implementación global.

**Objetivo**

El proyecto se estructura en las siguientes fases principales:

1. **Introducción al Proyecto:** Contexto, motivación y diseño experimental.
2. **Inicialización y Carga de Datos:** Importación de librerías y carga de datasets.
3. **Preprocesamiento y Limpieza de Datos:** Preparación y validación de datos.
4. **Análisis Exploratorio de Datos (EDA):** Exploración de distribuciones y validación de balance.
5. **Construcción del Embudo de Conversión:** Definición y cálculo de tasas por etapa.
6. **Evaluación Estadística A/B:** Pruebas Z de proporciones y análisis de significancia.
7. **Conclusiones Finales del Proyecto:** Síntesis de hallazgos.
8. **Conclusión General del Análisis:** Reflexión y recomendaciones.

**🛠️ Tecnologías Utilizadas**

* **Python:** Lenguaje principal para el análisis de datos.
* **Pandas:** Para la manipulación, limpieza y agregación de datos.
* **NumPy:** Para operaciones numéricas y manejo de arrays.
* **Matplotlib y Seaborn:** Para la visualización de datos, incluyendo gráficos de embudo, distribuciones temporales y comparativas A/B.
* **SciPy:** Para la realización de pruebas estadísticas (prueba Z de proporciones).
* **Jupyter Notebook:** Entorno interactivo para el desarrollo del análisis.

**Pasos Clave**

1. **Introducción al Proyecto:**
   - Se describe el contexto de negocio, la importancia de los sistemas de recomendación y el diseño experimental.
   - Se formulan hipótesis nulas y alternativas, con métricas clave del embudo.

2. **Inicialización y Carga de Datos:**
   - Se importan librerías necesarias y se cargan datasets de eventos, usuarios y asignación A/B.
   - Se realiza exploración inicial de la estructura de datos.

3. **Preprocesamiento y Limpieza de Datos:**
   - Se convierten fechas, se tratan valores nulos y duplicados.
   - Se filtra a usuarios elegibles (UE, registrados el 2020-12-07) y se valida la asignación A/B.

4. **Análisis Exploratorio de Datos (EDA):**
   - Se analiza la distribución de usuarios y eventos por grupo.
   - Se valida el balance A/B y se detectan anomalías temporales.

5. **Construcción del Embudo de Conversión:**
   - Se definen las etapas: product_page, product_card, purchase.
   - Se calculan tasas de conversión por etapa y se comparan grupos A y B.

6. **Evaluación Estadística A/B:**
   - Se aplican pruebas Z de proporciones para cada etapa y la conversión completa.
   - Se evalúa significancia estadística (p-value < 0.05) y umbral práctico (≥10% mejora).

7. **Conclusiones Finales del Proyecto:**
   - Se sintetizan hallazgos clave del EDA, embudo y estadísticas.

8. **Conclusión General del Análisis:**
   - Se reflexiona sobre la fiabilidad del experimento y se formulan recomendaciones de implementación.

**Resultados**

El análisis revela que:

- **Validación del Experimento:** Dataset limpio con usuarios únicos, grupos balanceados (~50% A, ~50% B), período de observación controlado (25 días).
- **Embudo de Conversión:** Tasas varían por etapa; el Grupo B muestra mejoras en algunas etapas, pero se evalúa contra el umbral del 10%.
- **Evaluación Estadística:** Se aplican pruebas Z con α=0.05; la decisión de implementación depende de si se cumple significancia estadística y mejora ≥10% en la conversión completa.
- **Decisión Final:** Condicional a los datos específicos; si ambos criterios se cumplen, se recomienda implementar el sistema de recomendaciones. Caso contrario, no implementar o iterar. El experimento es confiable bajo los parámetros estudiados (usuarios nuevos UE, período estacional), pero con limitaciones como audiencia homogénea y ventana temporal corta.

**Cómo Ejecutar el Proyecto**

1. Clona este repositorio en tu máquina local.
   ```bash
    git clone (https://github.com/ferchi4/Proyecto_spring_12)   ```

2. Asegúrate de tener instaladas las dependencias necesarias:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy jupyter
   ```

3. Coloca los archivos de datos (events.csv, users.csv, ab_test_assignment.csv) en el mismo directorio que el notebook.

4. Abre y ejecuta el archivo `Test AB.ipynb` en Jupyter Notebook.
   ```bash
   jupyter notebook Test AB.ipynb
   ```
