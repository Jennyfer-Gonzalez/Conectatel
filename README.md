Aquí tienes una propuesta completa y estructurada para el archivo `README.md` de tu repositorio, redactada con un enfoque profesional de **Data Analytics** para destacar tanto tu proceso técnico de limpieza (Data Wrangling) como los hallazgos del análisis exploratorio (EDA).

---

# 📱 Análisis Exploratorio de Clientes — ConnectaTel

## 📋 Descripción del Proyecto

Este proyecto tiene como objetivo evaluar el comportamiento de consumo y el perfil demográfico de los clientes de **ConnectaTel**, una empresa de telecomunicaciones en Latinoamérica, utilizando registros históricos hasta el año **2024**.

A través de un flujo estructurado de exploración, limpieza y visualización de datos, se busca construir un perfil estadístico de los usuarios, identificar anomalías y sentar las bases para estrategias de retención y optimización de planes comerciales.

---

## 🗂️ Estructura de los Datos

El análisis integra tres fuentes de información principales:

| Dataset | Registros | Descripción | Variables Clave |
| --- | --- | --- | --- |
| **`plans.csv`** | 2 | Catálogo de planes comerciales vigentes. | `plan_name`, `messages_included`, `gb_per_month`, `minutes_included`, `usd_monthly_pay` |
| **`users_latam.csv`** | 4,000 | Información demográfica y contractual de los clientes. | `user_id`, `age`, `city`, `reg_date`, `plan`, `churn_date` |
| **`usage.csv`** | 40,000 | Registro transaccional del consumo de servicios. | `id`, `user_id`, `type` (`call`/`text`), `date`, `duration`, `length` |

---

## 🛠️ Metodología y Flujo de Trabajo

### 1. Auditoría y Calidad de Datos

Se realizó un diagnóstico exhaustivo sobre valores faltantes, datos atípicos y consistencia referencial:

* **Valores Sentinels:**
* Se detectaron edades inválidas (`-999`) en `users_latam.csv`, las cuales sesgaban la media hacia abajo e inflaban la desviación estándar. Fueron imputadas utilizando la mediana (`47` años).


* Se identificaron 96 registros con el carácter `"?"` en la columna `city`, los cuales fueron estandarizados como valores nulos (`pd.NA`).




* **Inconsistencias Temporales (Validación Cruzada):**
* Se hallaron 40 usuarios con fecha de registro en el año **2026** (`2026-05-10`), pero con actividad registrada durante **2024**. Se marcaron como `NaT` para evitar distorsiones temporales sin perder los datos de consumo del usuario.




* **Tratamiento de Nulos Estructurales (MAR):**
* `churn_date` (`88.4%` nulos): Se conservaron intactos, ya que representan clientes actualmente activos.


* `duration` y `length` en `usage.csv`: Se comprobó que son *Missing At Random (MAR)* dependientes de la columna `type` (una llamada no tiene longitud de texto y viceversa), por lo que no se imputaron para no generar ruido estadístico.




* **Estandarización Categórica:**
* Unificación de nomenclatura geográfica (`CDMX` $\rightarrow$ `Ciudad de México`, `GDL` $\rightarrow$ `Guadalajara`, `MTY` $\rightarrow$ `Monterrey`).





### 2. Ingeniería de Características (Agregación)

Se consolidó el historial transaccional de `usage.csv` a nivel de usuario (`user_id`) generando tres métricas clave que fueron integradas al perfil demográfico:

* `cant_mensajes`: Total de SMS enviados por usuario.


* `cant_llamadas`: Total de llamadas realizadas por usuario.


* `cant_minutos_llamada`: Volumen total de minutos consumidos en llamadas.



---

## 📊 Principales Hallazgos (Insights)

1. **Distribución de Planes:** El **64.88%** de la base de clientes está suscrita al plan **Básico** (2,595 usuarios), mientras que el **35.12%** pertenece al plan **Premium** (1,405 usuarios).


2. **Perfil Demográfico Homogéneo:** La edad de los usuarios se distribuye de manera uniforme entre los 18 y 79 años (mediana de 47 años), sin diferencias significativas entre los suscriptores de ambos planes.


3. **Patrones de Consumo Similares:** El comportamiento de uso en mensajes (mediana de 5) y llamadas (mediana de 4) es prácticamente idéntico entre usuarios Básico y Premium, lo que sugiere que la elección del plan actual no está impulsada por el volumen de llamadas o SMS.


4. **Detección de Outliers en Minutos:** La variable `cant_minutos_llamada` presenta un sesgo positivo (media de `23.32` min vs. mediana de `19.78` min, con máximos de hasta `155.69` min), evidenciando un segmento de usuarios intensivos (*heavy users*) en voz.


5. **Anomalías de Registro Detectadas:** Se aislaron 28 registros cruzados en `usage.csv` (mensajes con duración fija de `120` y llamadas con longitud fija de `1490`) identificados como posibles errores de captura del sistema.



---

## 💻 Tecnologías Utilizadas

* **Lenguaje:** Python 3


* **Manipulación y Análisis:** `pandas`, `numpy`


* **Visualización:** `matplotlib`, `seaborn`


* **Entorno:** Jupyter Notebook



---

## 🚀 Cómo Ejecutar el Proyecto

1. Clona este repositorio en tu máquina local:
```bash
git clone https://github.com/tu-usuario/analisis-connectatel.git

```


2. Asegúrate de contar con las librerías instaladas:
```bash
pip install pandas numpy matplotlib seaborn jupyter

```


3. Abre el notebook principal para explorar el código y las visualizaciones:
```bash
jupyter notebook analisis_connectatel.ipynb

```



---

### 💡 Recomendaciones de Mejora Adicionales

* **Completa la celda vacía del Paso 2.2:** En tu notebook dejaste una celda de comentario al final de la sección 2.2 (`Valores inválidos o sentinels`) sin responder, aunque ya habías puesto el análisis debajo de cada código. Puedes copiar un breve resumen allí para que el notebook quede 100% completo.
* **Agrega una carpeta `/images`:** Exporta 1 o 2 de tus histogramas (como el de edad o minutos de llamada) y enlázalos en la sección de *Hallazgos* del `README.md`; los reclutadores valoran mucho ver gráficos directamente en la portada del proyecto.
