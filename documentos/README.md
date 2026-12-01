# Documentación del proyecto

Esta carpeta contiene la documentación metodológica y técnica del proyecto.

## Contenido
- Planteamiento del problema
- Objetivos de investigación
- Metodología estadística
- Diccionario de variables
- Informes de análisis
- Conclusiones
- Referencias bibliográficas


## 1. Planteamiento del problema
En pacientes con enfermedad renal crónica y patología renal evaluados en el contexto de hemodiálisis (`s13_hemodialisis.csv`, $n = 160$ pacientes y $55$ variables), existen diversas etiologías subyacentes (*Glomerulonephritis*, *Diabetic Nephropathy* e *Hypertensive Nephrosclerosis*) que pueden asociarse a variaciones en el perfil hematológico, bioquímico, electrolítico y de biomarcadores. Asimismo, el manejo de bases clínicas requiere un control de calidad riguroso para detectar valores atípicos o clínicamente imposibles (como registros negativos en `PCR`, `BNP` y `Volumen_Urina`) antes de realizar inferencias estadísticas. Por ello, surge la necesidad de sistematizar de manera reproducible la depuración, el análisis descriptivo e inferencial y la documentación técnica de esta base de datos.



## 2. Objetivos de investigación

### Objetivo general
Sistematizar y reproducir el análisis estadístico descriptivo e inferencial de las variables clínicas, hematológicas, bioquímicas y urinarias en pacientes con enfermedad renal a partir de la base `s13_hemodialisis.csv`.

### Objetivos específicos
- Verificar la integridad estructural de la base `s13_hemodialisis.csv` ($160$ registros y $55$ variables) e identificar valores clínicamente inconsistentes (`PCR`, `BNP` y `Volumen_Urina` con valores negativos).
- Describir las características demográficas, antropométricas y de laboratorio de la muestra global y estratificada según el diagnóstico de `Enfermedad_Renal`.
- Evaluar la normalidad de las variables cuantitativas principales y comparar indicadores clínicos y bioquímicos entre los tres grupos de `Enfermedad_Renal`.
- Generar salidas reproducibles (tablas en `resultados/` y gráficos en `graficos/`) mediante scripts en lenguaje R.



## 3. Metodología estadística
1. **Diseño y fuente de datos:** Estudio observacional, transversal y analítico basado en el conjunto de datos `s13_hemodialisis.csv` ($N = 160$ observaciones, $55$ variables).
2. **Preprocesamiento y control de calidad:** Importación de la base en **R** (`tidyverse`) manteniendo intacto el archivo original en `datos/`. Se convirtieron `Sexo` y `Enfermedad_Renal` a factores y se recodificaron como `NA` en la copia analítica los valores negativos clínicamente imposibles detectados en `PCR` ($4$ registros), `BNP` ($4$ registros) y `Volumen_Urina` ($1$ registro).
3. **Estadística descriptiva:** Las variables cualitativas (`Sexo`, `Enfermedad_Renal`) se resumieron con frecuencias absolutas ($n$) y porcentajes ($\%$). Las variables cuantitativas se describieron mediante media y desviación estándar ($\text{DE}$), así como mediana y rango intercuartílico ($\text{RIC}$).
4. **Estadística inferencial:** Se evaluó el supuesto de normalidad mediante la prueba de **Shapiro-Wilk** ($\alpha = 0.05$). Para comparar variables cuantitativas entre los tres grupos diagnósticos de `Enfermedad_Renal` se aplicó la prueba no paramétrica de **Kruskal-Wallis** ($\alpha = 0.05$).
5. **Visualización y reproducibilidad:** Generación de gráficos estadísticos en `graficos/` (`.png`, 300 dpi) y tablas de resumen en `resultados/` (`.csv`).



## 4. Diccionario de variables (`s13_hemodialisis.csv`)

### A. Identificación, demografía y diagnóstico
| Variable | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | Numérica discreta | Identificador único del paciente ($1$ a $160$) |
| `Edad` | Numérica continua | Edad del paciente en años |
| `Sexo` | Categórica nominal | Sexo biológico (`Male`, `Female`) |
| `Enfermedad_Renal` | Categórica nominal | Diagnóstico etiológico (`Glomerulonephritis`, `Diabetic Nephropathy`, `Hypertensive Nephrosclerosis`) |

### B. Antropometría y signos vitales / diuresis
| Variable | Tipo | Descripción |
| :--- | :--- | :--- |
| `Peso` | Numérica continua | Peso corporal (kg) |
| `Talla` | Numérica continua | Estatura (cm) |
| `IMC` | Numérica continua | Índice de Masa Corporal (kg/m²) |
| `Presion_Sistolica` | Numérica continua | Presión arterial sistólica (mmHg) |
| `Presion_Diastolica` | Numérica continua | Presión arterial diastólica (mmHg) |
| `Volumen_Urina` | Numérica continua | Volumen urinario (mL) |

### C. Hematología y perfil férrico
| Variable | Tipo | Descripción |
| :--- | :--- | :--- |
| `Hemoglobina` | Numérica continua | Concentración de hemoglobina (g/dL) |
| `Leucocitos` | Numérica continua | Recuento leucocitario |
| `Plaquetas` | Numérica continua | Recuento plaquetario |
| `Hierro` | Numérica continua | Hierro sérico |
| `Ferritina` | Numérica continua | Ferritina sérica |
| `CUIB` | Numérica continua | Capacidad insaturada de fijación de hierro |

### D. Función renal, electrolitos y metabolismo mineral
| Variable | Tipo | Descripción |
| :--- | :--- | :--- |
| `BUN` | Numérica continua | Nitrógeno ureico en sangre (mg/dL) |
| `Creatinina` | Numérica continua | Creatinina sérica (mg/dL) |
| `Acido_Urico` | Numérica continua | Ácido úrico sérico (mg/dL) |
| `Sodio`, `Potasio`, `Cloruro` | Numérica continua | Electrolitos séricos (mEq/L) |
| `Calcio`, `Fosforo`, `Magnesio` | Numérica continua | Minerales séricos (mg/dL) |
| `iPTH` | Numérica continua | Hormona paratiroidea intacta (pg/mL) |

### E. Perfil hepático, proteico, lipídico y glucémico
| Variable | Tipo | Descripción |
| :--- | :--- | :--- |
| `Proteinas_Totales`, `Albunina` | Numérica continua | Proteínas totales y albúmina sérica (g/dL) |
| `AST`, `ALT`, `GGT`, `Fosfatasa_Alcalina` | Numérica continua | Enzimas hepáticas y canaliculares (U/L) |
| `Colesterol_Total`, `Trigliceridos`, `HDL` | Numérica continua | Perfil lipídico sérico (mg/dL) |
| `Glucosa`, `HbA1c` | Numérica continua | Glucemia basal (mg/dL) y hemoglobina glicosilada ($\%$) |

### F. Biomarcadores inflamatorios, cardíacos y tubulares
| Variable | Tipo | Descripción |
| :--- | :--- | :--- |
| `PCR` | Numérica continua | Proteína C reactiva |
| `BNP` | Numérica continua | Péptido natriurético tipo B |
| `B2_Microglobulina` | Numérica continua | Beta-2 microglobulina sérica |
| `NAG` | Numérica continua | N-acetil-beta-D-glucosaminidasa urinaria |
| `A1_Microglobulina` | Numérica continua | Alfa-1 microglobulina urinaria |
| `L_FABP` | Numérica continua | Proteína fijadora de ácidos grasos tipo hepático urinaria |

### G. Bioquímica urinaria
| Variable | Tipo | Descripción |
| :--- | :--- | :--- |
| `Gravedad_Especifica`, `pH` | Numérica continua | Gravedad específica y pH urinario |
| `Sodio_Urina`, `Potasio_Urina`, `Cloruro_Urina` | Numérica continua | Electrolitos en orina |
| `Calcio_Urina`, `Fosforo_Urina`, `Magnesio_Urina` | Numérica continua | Minerales en orina |
| `Nitrogeno_Ureico_Urina`, `Creatinina_Urina`, `Acido_Urico_Urina`, `Proteina_Urina` | Numérica continua | Azoados y proteinuria cuantitativa |



## 5. Informes de análisis
- **Análisis demográfico y diagnóstico:** De los $160$ pacientes evaluados, $88$ ($55.00\%$) correspondieron al sexo masculino y $72$ ($45.00\%$) al sexo femenino. La edad promedio fue de $56.52 \pm 9.19$ años (mediana $55.16$; RIC $13.69$; rango $36.90\text{–}81.52$ años). Según `Enfermedad_Renal`, la etiología más frecuente fue *Glomerulonephritis* ($n = 63; 39.38\%$), seguida por *Diabetic Nephropathy* ($n = 49; 30.62\%$) e *Hypertensive Nephrosclerosis* ($n = 48; 30.00\%$).
- **Análisis descriptivo clínico y bioquímico:** En la muestra total se registró un IMC medio de $24.42 \pm 4.81\text{ kg/m}^2$ (mediana $24.22$), presión arterial sistólica media de $132.12 \pm 11.08\text{ mmHg}$, presión arterial diastólica media de $82.90 \pm 5.37\text{ mmHg}$, hemoglobina media de $12.98 \pm 1.67\text{ g/dL}$, creatinina sérica media de $1.34 \pm 0.45\text{ mg/dL}$ (mediana $1.30$) y BUN medio de $18.61 \pm 5.64\text{ mg/dL}$.
- **Análisis de normalidad y comparación entre grupos:** La prueba de Shapiro-Wilk evidenció distribución no normal en `Edad` ($p = 0.0374$), `PCR` ($p < 0.001$) y `BNP` ($p < 0.001$), mientras que `IMC` ($p = 0.1036$), `Hemoglobina` ($p = 0.1568$), `Creatinina` ($p = 0.0735$) y `BUN` ($p = 0.5990$) mostraron ajuste compatible con normalidad. Mediante la prueba de Kruskal-Wallis entre los tres grupos de `Enfermedad_Renal`, no se hallaron diferencias estadísticamente significativas en `Edad` ($H = 1.647, p = 0.4388$), `IMC` ($H = 0.071, p = 0.9654$), `Hemoglobina` ($H = 0.184, p = 0.9123$), `Creatinina` ($H = 0.684, p = 0.7103$) ni `BUN` ($H = 0.432, p = 0.8058$).



## 6. Conclusiones
1. La población estudiada ($n = 160$) presenta ligero predominio masculino ($55.00\%$), edad media de $56.52$ años y distribución equilibrada entre glomerulonefritis ($39.38\%$), nefropatía diabética ($30.62\%$) y nefroesclerosis hipertensiva ($30.00\%$).
2. No se encontraron diferencias estadísticamente significativas ($p > 0.05$) en hemoglobina, creatinina, BUN, IMC ni edad al comparar los tres grupos de enfermedad renal, indicando homogeneidad clínica y bioquímica entre subgrupos en esta muestra.
3. La auditoría de calidad de datos permitió identificar $9$ valores negativos en variables estrictamente no negativas (`PCR`, `BNP` y `Volumen_Urina`), demostrando la utilidad de la limpieza sistematizada en R para garantizar la validez y reproducibilidad del análisis.



## 7. Referencias bibliográficas
1. Kidney Disease: Improving Global Outcomes (KDIGO) CKD Work Group. KDIGO 2024 Clinical Practice Guideline for the Evaluation and Management of Chronic Kidney Disease. *Kidney International*. 2024;105(4S):S117–S314.
2. R Core Team. *R: A Language and Environment for Statistical Computing*. Vienna, Austria: R Foundation for Statistical Computing; 2026. Disponible en: https://www.R-project.org/
3. Wickham H, Averick M, Bryan J, Chang W, McGowan LD, François R, et al. Welcome to the tidyverse. *Journal of Open Source Software*. 2019;4(43):1686. doi:10.21105/joss.01686
4. Pagano M, Gauvreau K. *Principles of Biostatistics*. 3rd ed. Boca Raton, FL: CRC Press; 2022.
5. Daniel WW, Cross CL. *Biostatistics: A Foundation for Analysis in the Health Sciences*. 11th ed. Hoboken, NJ: John Wiley & Sons; 2018.
