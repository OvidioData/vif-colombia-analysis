# **ANALISIS DE DATOS END TO END**

## **VIOLENCIA INTRAFAMILIAR EN COLOMBIA.**

**Autor:** Ovidio Antonio Guerrero Mosquera<br>
**Fecha:** 27/06/2026<br>
**Fuente:** Reporte Delito Violencia Intrafamiliar — Policía Nacional de Colombia<br>
**Registros:** 660,510 (dataset limpio)<br>
**Cobertura temporal del dataset:** 01/01/2010 — 31/10/2025<br>
**Periodo analizado:** 2010 — 2024 (2025 excluido del análisis de tendencia por año incompleto)<br>

---

# **1. DEFINICION DEL PROBLEMA.**

## **1.1. Tipo de Problema:**

Este dataset registra cada evento reportado de violencia intrafamiliar (VIF) captado por la Policía Nacional de Colombia entre 2010 y 2025. Es un problema de **análisis descriptivo-exploratorio** con componente de series de tiempo, orientado a:

* Identificar patrones geoespaciales (¿Dónde se concentran los hechos?).
* Analizar tendencias temporales (¿Los hechos de VIF están creciendo o reduciéndose?).
* Caracterizar perfiles de víctimas (género, grupo etario).
* Evaluar la modalidad del delito (armas y medios utilizados).

La VIF es un problema de seguridad ciudadana y salud pública.

## **1.2. Objetivos del Análisis:**

* Describir la evolución anual, mensual y semanal de las víctimas de VIF.
* Identificar el perfil de la víctima predominante (género y grupo etario).
* Identificar los departamentos y municipios con mayor concentración de víctimas y hechos (Top 10).
* Determinar los medios y armas más utilizados.
* Analizar la evolución de la participación femenina en el tiempo.

## **1.3. Preguntas del Análisis (Negocio):**

1. ¿Cuál ha sido la tendencia anual del número de víctimas entre 2010 y 2024?
2. ¿Existe estacionalidad mensual o semanal en los hechos de VIF?
3. ¿Cuál es la distribución de víctimas por género?
4. ¿Cuál es la distribución de víctimas por grupo etario?
5. ¿Cuáles son las armas o medios más utilizados en los hechos de VIF?
6. ¿Cuáles son los departamentos y municipios con mayor concentración de víctimas y hechos?
7. ¿Cómo se distribuye el género dentro de cada grupo etario?
8. ¿Cómo ha evolucionado la participación femenina a lo largo del periodo analizado?

---

# **2. ESTRUCTURA DEL PROYECTO.**

```
vif-colombia-analysis/
│
├── data/
│   ├── raw/                        # Dataset original (no incluido en el repositorio)
│   └── processed/                  # Dataset limpio y dataframes exportados
│
├── notebooks/
│   ├── 01_exploracion.ipynb        # Exploración inicial y diagnóstico de calidad del dataset crudo
│   ├── 02_limpieza.ipynb           # Limpieza, normalización y exportación del dataset limpio
│   ├── 03_analisis.ipynb           # Análisis descriptivo con respuesta a las 8 preguntas
│   └── 04_visualizaciones.ipynb    # Visualizaciones en Python (matplotlib)
│
├── outputs/
│   └── figures/                    # 12 gráficos generados por el Notebook 04
│
├── requirements.txt
└── README.md
```

---

# **3. DESCRIPCION DE LOS NOTEBOOKS.**

## **Cuaderno 01 — Exploración Inicial**

Audita el dataset crudo sin modificar ningún valor. Responde 6 preguntas de diagnóstico:

* Estructura del dataset (660,756 filas, 8 columnas).
* Nulos por columna (< 1% en todas las columnas afectadas).
* Duplicados exactos (ninguno en el estado crudo).
* Valores únicos por variable categórica.
* Distribución y valores extremos de la variable `CANTIDAD`.
* Consistencia del rango temporal.

**Decisiones documentadas para el Notebook 02:**
* Normalizar nombres de columnas y texto.
* Imputar nulos con `NO REPORTA` en `genero`, `grupo_etario` y `municipio`.
* Unificar categorías solapadas en `armas_medios` → `ARMA BLANCA`.
* Conservar outliers de `CANTIDAD` (sin criterio objetivo para eliminarlos).

## **Cuaderno 02 — Limpieza y Transformación**

Implementa todas las decisiones documentadas en el Notebook 01. Produce `vif_clean.csv`.

**Transformaciones aplicadas:**

| Transformación | Detalle |
|---|---|
| Normalización de columnas | Minúsculas, sin espacios, sin tildes |
| Normalización de texto | `municipio` a mayúsculas y strip |
| Conversión de tipos | `fecha_hecho` a datetime64, `codigo_dane` a string |
| Extracción de variables temporales | `año`, `mes`, `nombre_mes`, `nombre_dia` |
| Imputación de nulos | `NO REPORTA` en `genero`, `grupo_etario`, `municipio` |
| Unificación de categorías | `CORTANTES`, `PUNZANTES`, `CORTOPUNZANTES`, `ARMA BLANCA / CORTOPUNZANTE` → `ARMA BLANCA` |
| Consolidación de duplicados | 246 filas consolidadas por groupby con suma de `cantidad` |

**Dataset limpio:** 660,510 filas × 12 columnas. Total `cantidad` preservado: 1,391,346 víctimas.

## **Cuaderno 03 — Análisis Descriptivo**

Responde las 8 preguntas analíticas usando `vif_clean.csv`. Exporta 12 dataframes procesados a `data/processed/` para consumo en Power BI y en el Notebook 04.

**Secciones:**

| Sección | Contenido |
|---|---|
| 2 | Análisis temporal (tendencia anual, comparativo 2024 vs 2025, estacionalidad mensual y semanal) |
| 3 | Distribución por género (general y evolución anual) |
| 4 | Distribución por grupo etario |
| 5 | Análisis de armas/medios (métrica: registros, no víctimas) |
| 6 | Análisis geográfico (Top 10 departamentos y municipios por víctimas y por hechos) |
| 7 | Cruce género × grupo etario |
| 8 | Participación femenina en el tiempo |

**Limitación geográfica:** Bogotá D.C. está agrupada dentro de Cundinamarca en el registro de la Policía Nacional, lo que infla artificialmente las cifras de ese departamento.

## **Cuaderno 04 — Visualizaciones**

Genera 12 gráficos en Python (matplotlib) correspondientes a las 8 preguntas analíticas. Los archivos se guardan en `outputs/figures/`.

| Gráfico | Archivo |
|---|---|
| Tendencia anual (panel combinado) | `p1_tendencia_anual.png` |
| Estacionalidad mensual | `p2a_estacionalidad_mensual.png` |
| Estacionalidad semanal | `p2b_estacionalidad_semanal.png` |
| Distribución por género | `p3_distribucion_genero.png` |
| Distribución por grupo etario | `p4_distribucion_etario.png` |
| Armas / medios | `p5_armas_medios.png` |
| Top 10 departamentos por víctimas | `p6a_depto_victimas.png` |
| Top 10 departamentos por hechos | `p6b_depto_hechos.png` |
| Top 10 municipios por víctimas | `p6c_municipio_victimas.png` |
| Top 10 municipios por hechos | `p6d_municipio_hechos.png` |
| Cruce género × grupo etario | `p7_cruce_genero_etario.png` |
| Participación femenina en el tiempo | `p8_participacion_femenina.png` |

---

# **4. COMO REPRODUCIR EL ANALISIS.**

## **4.1. Clone el repositorio:**

```bash
git clone https://github.com/OvidioGuerreroData/vif-colombia-analysis.git
cd vif-colombia-analysis
```

## **4.2. Cree el entorno virtual e instale las dependencias:**

```bash
python -m venv .venv
source .venv/bin/activate        # Mac o Linux
.venv\Scripts\activate           # Windows
pip install -r requirements.txt
```

## **4.3. Descargue el dataset:**

El archivo de datos no está incluido en el repositorio por su tamaño.

Descárguelo desde el portal oficial de datos abiertos de Colombia:
🔗 [Reporte Delito Violencia Intrafamiliar — Policía Nacional](https://www.datos.gov.co/Seguridad-y-Defensa/Reporte-Delito-Violencia-Intrafamiliar-Polic-a-Nac/vuyt-mqpw/about_data)

Una vez descargado, colóquelo en:

`data/raw/Reporte_Delito_Violencia_Intrafamiliar_Policia_Nacional.csv`

## **4.4. Ejecute los notebooks en el siguiente orden:**

```
notebooks/01_exploracion.ipynb
notebooks/02_limpieza.ipynb
notebooks/03_analisis.ipynb
notebooks/04_visualizaciones.ipynb
```
