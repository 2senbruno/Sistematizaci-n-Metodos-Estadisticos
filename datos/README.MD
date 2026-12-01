
# Bases de datos

Esta carpeta contiene la base de datos empleada en el análisis estadístico del proyecto[cite: 12].

## Contenido
- `s13_hemodialisis.csv`: 160 registros y 55 variables clínicas, bioquímicas y urinarias[cite: 12, 19].

## Formatos de archivos
- CSV (`.csv`)[cite: 12]

## Consideraciones
- No se altera el archivo original para mantener la reproducibilidad[cite: 12].
- Se documentan valores negativos en `PCR` (4), `BNP` (4) y `Volumen_Urina` (1) para su tratamiento en el script de R.
