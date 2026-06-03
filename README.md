Markdown
# ConnectaTel Customer Behavior Analysis 📊📞

Este proyecto realiza un análisis exploratorio y limpieza de datos (EDA) para **ConnectaTel**, una empresa de telecomunicaciones en Latinoamérica[cite: 1]. El objetivo es evaluar el comportamiento de los clientes basándose en la información registrada hasta el año 2024, permitiendo modelar perfiles de consumo, identificar anomalías en el negocio y proponer estrategias de retención de clientes[cite: 1].

## 🎯 Objetivos del Proyecto
1. **Limpieza e Imputación Avanzada:** Detectar y resolver problemas de calidad en los datos, tales como valores ausentes (`NaN`), registros *sentinels* (por ejemplo, edades registradas como `-999`) e inconsistencias temporales.
2. **Perfilamiento Estadístico:** Construir un perfil integral del comportamiento histórico de los clientes analizando el consumo de minutos y mensajes por tipo de plan (*Básico* y *Premium*).
3. **Análisis de Distribuciones:** Identificar patrones de consumo y asimetrías en las métricas de uso mediante visualizaciones gráficas avanzadas.

---

## 📁 Datasets Utilizados
El análisis se fundamenta en tres conjuntos de datos microscópicos y estructurados:

* **`plans.csv`** *(2 filas, 8 columnas)*: Detalles de las ofertas comerciales de la empresa. Incluye el nombre del plan, minutos/GB incluidos, mensajes incluidos, costo mensual fijo y tarifas de penalización por excedentes.
* **`users_latam.csv`** *(4,000 filas, 8 columnas)*: Registro demográfico y contractual de los clientes. Contiene el identificador de usuario (`user_id`), nombre, apellido, edad, ciudad, fecha de registro, tipo de plan asignado y fecha de baja (*churn*).
* **`usage.csv`** *(40,000 filas, 6 columnas)*: Historial detallado del uso real de los servicios de telecomunicación. Incluye tipo de consumo (*call* o *text*), fecha del evento, duración de la llamada (minutos) y longitud del mensaje de texto.

---

## ⚙️ Etapas del Análisis Realizadas

### 1. Carga y Exploración Estructural
* Importación de librerías esenciales para el entorno de Ciencia de Datos: `pandas`, `numpy`, `matplotlib` y `seaborn`.
* Inspección preliminar de dimensiones (`.shape`), tipos de datos estructurales y conteos no nulos (`.info()`).

### 2. Identificación de Problemas de Calidad de Datos
* **Evaluación de Ausencias:** Se detectó que el 88% de los usuarios mantiene activa su línea (`churn_date` nulo) y un 12% carecía de asignación correcta de ciudad.
* **Mecanismos MAR (Missing At Random):** En el dataset `usage`, se demostró matemáticamente que los valores nulos en `duration` corresponden al 99.9% a mensajes de texto (`text`), y las ausencias en `length` pertenecen estrictamente a llamadas telefónicas (`call`), validando que las ausencias dependían del tipo de servicio.
* **Aislamiento de Sentinels:** Localización de 55 registros con valores basura (`age = -999`) y 96 variables con caracteres indeterminados (`"?"`) en la columna de ciudades.

### 3. Limpieza y Transformación Operacional
* Conversión explícita y robusta de cadenas a objetos de tiempo (`pd.to_datetime`) con control de errores.
* Remoción de anomalías cronológicas (eliminación de registros atípicos simulados con fechas del año 2026).
* Imputación de la columna `age` sustituyendo los códigos *sentinels* por la mediana general del segmento.

### 4. Construcción del Perfil de Usuario (*Feature Engineering*)
* Agregación de datos a nivel de consumidor para estructurar métricas históricas personalizadas: cantidad total de mensajes (`cant_mensajes`), volumen de llamadas ejecutadas (`cant_llamadas`) y suma de minutos consumidos (`cant_minutos_llamada`).
* Combinación unificada de los hábitos de consumo con la metadata maestra de clientes mediante uniones por la izquierda (`.merge`).

### 5. Análisis Gráfico e Insights Clave
* **Hábitos de Mensajería y Llamadas:** Ambas métricas revelan distribuciones con un marcado sesgo a la derecha (formas asimilables a distribuciones de Poisson). Independientemente de si el cliente posee un plan *Básico* o *Premium*, la mayor concentración de llamadas se fija en 4 eventos y entre 3 a 7 mensajes de texto por usuario, lo que demuestra que un plan comercial más costoso no incentiva de manera orgánica un incremento masivo en el uso ordinario de llamadas.
* **Distribución Demográfica:** Los datos muestran una distribución uniforme en las edades (rango de 18 a 80 años). El plan *Básico* domina la cuota de mercado (~65% frente al ~35% del Premium), con su mayor densidad de clientes centrada entre los 45 y 50 años de edad.

---

## 🚀 Cómo Ejecutar el Notebook

El proyecto está diseñado para ser reproducido de manera ágil de dos formas:

### Opción A: Ejecución en la Nube con Google Colab (Recomendado)
1. Ingresa a [Google Colab](https://colab.research.google.com/).
2. Ve a `Archivo` -> `Abrir notebook` y selecciona la pestaña **GitHub**.
3. Pega la URL pública de tu repositorio, selecciona el archivo `.ipynb` e inicializa el entorno virtual.

### Opción B: Ejecución Local (Jupyter Notebook / JupyterLab)
Asegúrate de contar con Python 3.8+ instalado en tu máquina, abre tu terminal favorita, clona el repositorio e instala las dependencias mediante las siguientes líneas de comandos:

    git clone [https://github.com/madro0131-wq/telecom-analysis.git](https://github.com/madro0131-wq/telecom-analysis.git)
    cd telecom-analysis
    pip install pandas numpy matplotlib seaborn
    jupyter notebook

---

## 🛠️ Guía de Reproducción Completa

Para garantizar que el código se ejecute exactamente igual y que los resultados analíticos sean completamente reproducibles, sigue estas pautas de configuración de archivos:

1. **Estructura de Directorios:** El código utiliza rutas relativas absolutas de entorno. Es necesario mantener los conjuntos de datos ordenados dentro de una carpeta raíz llamada `/datasets/` en la raíz de tu unidad local o de tu entorno virtual de Colab.
2. **Ubicación de Archivos Requeridos:**
    * `/datasets/plans.csv`
    * `/datasets/users_latam.csv`
    * `/datasets/usage.csv`
3. **Flujo Consecutivo:** Ejecuta las celdas de forma secuencial (`Shift + Enter`). No omitas el bloque del **Paso 3 (Limpieza)**, dado que las etapas posteriores (estadísticas agregadas y visualizaciones de Seaborn) dependen de las transformaciones, del tipado correcto de las fechas y del filtro MAR de los valores nulos para evitar errores de ejecución en tiempo de ejecución.
