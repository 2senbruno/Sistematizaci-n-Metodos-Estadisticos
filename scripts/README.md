# ==============================================================================
# 1. IMPORTACIÓN DE BASES DE DATOS
# ==============================================================================
dir.create("resultados", showWarnings = FALSE, recursive = TRUE)
dir.create("graficos", showWarnings = FALSE, recursive = TRUE)

datos <- read_csv("datos/s13_hemodialisis.csv", show_col_types = FALSE)

# ==============================================================================
# 2. LIMPIEZA Y TRANSFORMACIÓN DE DATOS
# ==============================================================================
datos_clean <- datos %>%
  mutate(
    Sexo = factor(Sexo, levels = c("Male", "Female")),
    Enfermedad_Renal = factor(Enfermedad_Renal),
    Volumen_Urina_clean = if_else(Volumen_Urina < 0, NA_real_, Volumen_Urina),
    PCR_clean = if_else(PCR < 0, NA_real_, PCR),
    BNP_clean = if_else(BNP < 0, NA_real_, BNP),
    Categoria_IMC = case_when(
      IMC < 18.5 ~ "Bajo peso",
      IMC < 25.0 ~ "Normopeso",
      IMC < 30.0 ~ "Sobrepeso",
      TRUE ~ "Obesidad"
    ) %>% factor(levels = c("Bajo peso", "Normopeso", "Sobrepeso", "Obesidad"))
  )

# ==============================================================================
# 3. ESTADÍSTICA DESCRIPTIVA
# ==============================================================================
vars_clave <- c(
  "Edad", "IMC", "Hemoglobina", "Creatinina", "BUN",
  "Presion_Sistolica", "Presion_Diastolica",
  "Volumen_Urina_clean", "PCR_clean", "BNP_clean"
)

tabla_descriptiva_general <- map_dfr(vars_clave, function(v) {
  x <- datos_clean[[v]]
  x_val <- x[!is.na(x)]
  tibble(
    variable = v,
    n_validos = length(x_val),
    n_na = sum(is.na(x)),
    media = round(mean(x_val), 2),
    de = round(sd(x_val), 2),
    mediana = round(median(x_val), 2),
    ric = round(IQR(x_val), 2),
    minimo = round(min(x_val), 2),
    maximo = round(max(x_val), 2)
  )
})

tabla_descriptiva_grupos <- datos_clean %>%
  group_by(Enfermedad_Renal) %>%
  summarise(
    n = n(),
    porcentaje = round(n() / nrow(datos_clean) * 100, 2),
    edad_media = round(mean(Edad, na.rm = TRUE), 2),
    edad_de = round(sd(Edad, na.rm = TRUE), 2),
    imc_media = round(mean(IMC, na.rm = TRUE), 2),
    imc_de = round(sd(IMC, na.rm = TRUE), 2),
    hb_media = round(mean(Hemoglobina, na.rm = TRUE), 2),
    hb_de = round(sd(Hemoglobina, na.rm = TRUE), 2),
    creatinina_mediana = round(median(Creatinina, na.rm = TRUE), 2),
    creatinina_ric = round(IQR(Creatinina, na.rm = TRUE), 2),
    bun_media = round(mean(BUN, na.rm = TRUE), 2),
    bun_de = round(sd(BUN, na.rm = TRUE), 2),
    .groups = "drop"
  )

# ==============================================================================
# 4. ESTADÍSTICA INFERENCIAL
# ==============================================================================
tabla_normalidad <- map_dfr(vars_clave, function(v) {
  x_val <- na.omit(datos_clean[[v]])
  sw <- shapiro.test(x_val)
  tibble(
    variable = v,
    prueba = "Shapiro-Wilk",
    estadistico_w = round(unname(sw$statistic), 4),
    p_valor = round(sw$p.value, 4),
    normalidad = if_else(sw$p.value >= 0.05, "Normal", "No normal")
  )
})

vars_comparar <- c("Edad", "IMC", "Hemoglobina", "Creatinina", "BUN")

tabla_inferencial_grupos <- map_dfr(vars_comparar, function(v) {
  kw <- kruskal.test(datos_clean[[v]] ~ datos_clean$Enfermedad_Renal)
  tibble(
    variable = v,
    prueba = "Kruskal-Wallis",
    estadistico_h = round(unname(kw$statistic), 4),
    gl = unname(kw$parameter),
    p_valor = round(kw$p.value, 4),
    interpretacion = if_else(kw$p.value < 0.05, "Diferencia significativa", "Sin diferencia significativa")
  )
})

# ==============================================================================
# 5. GENERACIÓN DE TABLAS Y GRÁFICOS
# ==============================================================================
write_csv(tabla_descriptiva_general, "resultados/01_estadistica_descriptiva_general.csv")
write_csv(tabla_descriptiva_grupos, "resultados/02_estadistica_descriptiva_grupos.csv")
write_csv(tabla_normalidad, "resultados/03_pruebas_normalidad.csv")
write_csv(tabla_inferencial_grupos, "resultados/04_pruebas_inferenciales_grupos.csv")

g1 <- ggplot(datos_clean, aes(x = fct_infreq(Enfermedad_Renal), fill = Enfermedad_Renal)) +
  geom_bar(show.legend = FALSE) +
  labs(
    title = "Distribución de pacientes según Enfermedad Renal",
    subtitle = paste0("n = ", nrow(datos_clean), " registros | Base s13_hemodialisis.csv"),
    x = "Enfermedad Renal",
    y = "Frecuencia absoluta"
  ) +
  theme_minimal()

ggsave("graficos/01_distribucion_enfermedad_renal.png", g1, width = 7, height = 4.5, dpi = 300)

g2 <- ggplot(datos_clean, aes(x = Enfermedad_Renal, y = Hemoglobina, fill = Enfermedad_Renal)) +
  geom_boxplot(alpha = 0.8, show.legend = FALSE) +
  labs(
    title = "Hemoglobina según diagnóstico de Enfermedad Renal",
    x = "Enfermedad Renal",
    y = "Hemoglobina (g/dL)"
  ) +
  theme_minimal()

ggsave("graficos/02_hemoglobina_por_enfermedad_renal.png", g2, width = 7, height = 4.5, dpi = 300)

g3 <- ggplot(datos_clean, aes(x = Enfermedad_Renal, y = Creatinina, fill = Enfermedad_Renal)) +
  geom_boxplot(alpha = 0.8, show.legend = FALSE) +
  labs(
    title = "Creatinina según diagnóstico de Enfermedad Renal",
    x = "Enfermedad Renal",
    y = "Creatinina (mg/dL)"
  ) +
  theme_minimal()

ggsave("graficos/03_creatinina_por_enfermedad_renal.png", g3, width = 7, height = 4.5, dpi = 300)

g4 <- ggplot(datos_clean, aes(x = BUN, y = Creatinina, color = Enfermedad_Renal)) +
  geom_point(alpha = 0.75, size = 2.2) +
  labs(
    title = "Relación entre BUN y Creatinina según Enfermedad Renal",
    x = "BUN (mg/dL)",
    y = "Creatinina (mg/dL)",
    color = "Enfermedad Renal"
  ) +
  theme_minimal()

ggsave("graficos/04_dispersion_bun_creatinina.png", g4, width = 7, height = 4.5, dpi = 300)
