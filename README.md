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

Los archivos no se incluyen en el repositorio. En el notebook se cargan desde la ruta `/datasets/`.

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

## 📊 Principales hallazgos

- **Planes:** 64.88% de los clientes tiene plan Básico (2,595) y 35.12% Premium (1,405).
- **Edad:** distribución uniforme entre 18 y 79 años (mediana 47). Segmentos: 50.5% Adultos, 30.6% Adultos Mayores y 19.0% Jóvenes.
  - **Uso:** 73.6% uso medio, 19.4% bajo y 7.0% alto. El consumo es bajo y homogéneo (mediana de 5 mensajes y 4 llamadas por usuario).
- **Ni la edad ni el plan explican el nivel de uso:** Básico y Premium consumen prácticamente lo mismo en llamadas y mensajes, y la proporción de planes es casi igual en los tres grupos de uso.
- **Minutos de llamada sesgados a la derecha:** media de 23.3 frente a mediana de 19.8, con un máximo de 155.7 minutos.
- **Riesgo de baja:** el segmento de **Alto uso** tiene la mayor tasa de churn (14.3% frente a ~11.5% del resto). La baja global es de 11.65%.
- **Valor del plan Premium:** representa el 35% de la base pero aporta cerca del 53% del ingreso fijo.

## 💡 Recomendaciones

1. **Justificar Premium con datos de consumo de GB**, ya que en llamadas y mensajes no se diferencia de Básico.
2. **Evaluar un plan de entrada más económico**, dado que incluso los clientes más activos usan una fracción de lo incluido.
3. **Programa de retención para clientes de Alto uso**, el segmento con mayor tasa de baja.
4. **Campañas de actualización a Premium dirigidas a Adultos (30–59 años)**, la mitad de la base.
5. **Mejorar la captura de datos en origen**, incluyendo el consumo de datos móviles (GB), ausente en este análisis.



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


