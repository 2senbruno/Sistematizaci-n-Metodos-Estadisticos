# Sistematización de Métodos Estadísticos
**Universidad Privada San Juan Bautista**  
**Escuela Profesional de Medicina Humana**

## Información académica

| Campo | Descripción |
| :--- | :--- |
| **Universidad** | Universidad Privada San Juan Bautista |
| **Carrera** | Medicina Humana |
| **Curso** | Métodos Estadísticos |
| **Profesor** | Segundo Vicente Castro López |
| **Año académico** | 2026 |
| **Lenguaje del script** | R |

## Integrantes

| N.º | Apellidos y nombres |
| :---: | :--- |
| 1 | Aguilar Mohina, Bruno Fabrizio |
| 2 | Antayhua Condori, Zoranna de los Ángeles |
| 3 | Díaz Silva, David Pedro |
| 4 | Gonzales Ripas, Summy |
| 5 | Mancilla Rivero, Daniela Ariadna |

## Tema de investigación

Caracterización clínica, bioquímica, de biomarcadores y de enfermedad renal en pacientes del conjunto de datos de hemodiálisis (`s13_hemodialisis.csv`).

## Descripción del proyecto

Este repositorio reúne de forma reproducible la preparación, control de calidad, análisis estadístico descriptivo e inferencial y visualización de datos de la base `s13_hemodialisis.csv` ($n = 160$ registros y $55$ variables).

## Objetivo general

Sistematizar y reproducir el análisis estadístico de las variables clínicas, hematológicas, bioquímicas y urinarias en pacientes clasificados según `Enfermedad_Renal`.

## Objetivos específicos

| # | Objetivo específico |
| :---: | :--- |
| 1 | Verificar la estructura y completitud de la base de datos `s13_hemodialisis.csv`. |
| 2 | Detectar y documentar valores atípicos o inconsistencias clínicas (como valores negativos en `PCR`, `BNP` y `Volumen_Urina`). |
| 3 | Describir las características demográficas, antropométricas y de laboratorio de la muestra ($n = 160$). |
| 4 | Evaluar normalidad y comparar variables clínicas seleccionadas entre los grupos de `Enfermedad_Renal` (*Glomerulonephritis*, *Diabetic Nephropathy* y *Hypertensive Nephrosclerosis*). |
| 5 | Exportar tablas de resultados y gráficos estadísticos en `resultados/` y `graficos/`. |

## Estructura del repositorio

| Carpeta | Contenido |
| :--- | :--- |
| `datos` | Base de datos original (`s13_hemodialisis.csv`) y documentación de origen |
| `documentos` | Documentación metodológica y diccionario de las 55 variables |
| `graficos` | Gráficos estadísticos en formato `.png` generados en R |
| `resultados` | Tablas descriptivas y de contrastes estadísticos en `.csv` |
| `scripts` | Script reproducible en R (`01_analisis_hemodialisis.R`) |

## Metodología estadística

| Paso | Procedimiento |
| :---: | :--- |
| 1 | Carga de `s13_hemodialisis.csv` ($160$ filas $\times$ $55$ columnas) y configuración de factores (`Sexo`, `Enfermedad_Renal`). |
| 2 | Revisión de datos faltantes y detección de valores negativos en variables estrictamente no negativas (`PCR`, `BNP`, `Volumen_Urina`). |
| 3 | Cálculo de estadísticos descriptivos globales y por grupo diagnóstico (media, DE, mediana, RIC y frecuencias). |
| 4 | Prueba de normalidad de Shapiro-Wilk y comparación entre grupos de `Enfermedad_Renal` mediante prueba de Kruskal-Wallis. |
| 5 | Generación y guardado de gráficos en `graficos/` y tablas en `resultados/`. |

## Principales resultados

| Indicador | Resultado |
| :--- | :--- |
| **Total de registros / variables** | 160 pacientes / 55 variables |
| **Edad** | Media 56.52 ± 9.19 años (Mediana 55.16; RIC 13.69) |
| **Sexo** | Masculino: 88 (55.00%) \| Femenino: 72 (45.00%) |
| **Glomerulonephritis** | 63 pacientes (39.38%) |
| **Diabetic Nephropathy** | 49 pacientes (30.62%) |
| **Hypertensive Nephrosclerosis** | 48 pacientes (30.00%) |
| **IMC** | Media 24.42 ± 4.81 kg/m² (Mediana 24.22) |
| **Hemoglobina** | Media 12.98 ± 1.67 g/dL (Mediana 13.07) |
| **Creatinina / BUN** | Creatinina: media 1.34 ± 0.45 mg/dL \| BUN: media 18.61 ± 5.64 mg/dL |
| **Valores negativos detectados** | `PCR` (4 registros), `BNP` (4 registros), `Volumen_Urina` (1 registro) |

## Herramientas utilizadas

| Herramienta / Tecnología | Uso en el proyecto |
| :--- | :--- |
| **GitHub** | Control de versiones, organización de carpetas y publicación del repositorio |
| **Lenguaje R** (`tidyverse`, `ggplot2`, `readr`, `forcats`) | Limpieza de datos, estadística descriptiva/inferencial y generación de gráficos en RStudio |

## Consideraciones éticas

| Aspecto | Detalle |
| :--- | :--- |
| **Finalidad** | Uso estrictamente académico para el curso de Métodos Estadísticos (UPSJB) |
| **Anonimización** | Registros identificados únicamente por `id` numérico, sin datos personales sensibles |
| **Integridad de datos** | Conservación íntegra de `s13_hemodialisis.csv` en `datos/` |

## Estado del proyecto

| Aspecto | Estado |
| :--- | :--- |
| **Avance general** | finalizado |
