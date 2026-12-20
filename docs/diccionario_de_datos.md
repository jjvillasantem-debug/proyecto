# Diccionario de datos — Proyecto Grupo 7

Variables por fuente. Mín/máx/% faltantes se calculan sobre los CSV **crudos**, antes de la limpieza. Los nombres de variable son los del cuaderno.

## A. Panel OMS / Kaggle (183 países, 2000-2015) → data/processed/who_limpio.csv

| Variable | Original / código | Unidad | Descripción | Mín | Máx | % falt. | Fuente |
|---|---|---|---|---|---|---|---|
| `pais` | Country | texto | País (193 en bruto; 183 tras eliminar 10 países sin esperanza de vida) |  |  |  | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `anio` | Year | entero | Año (2000-2015) | 2000 | 2015 | 0.0 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `estatus` | Status | categórica | Developed / Developing; fija por país (32 vs 151 en la muestra limpia) |  |  |  | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `esperanza_vida` | Life expectancy | años | Esperanza de vida al nacer. VARIABLE OBJETIVO | 36.3 | 89.0 | 0.3 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `mort_adulta` | Adult Mortality | por 1000 | Probabilidad de morir entre los 15 y 60 años (ambos sexos). Se marcan como faltantes valores <10 o fuera de [0.4x, 2.5x] la mediana del país | 1.0 | 723.0 | 0.3 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `muertes_infantiles` | infant deaths | conteo | Muertes infantiles (conteo anual; la fuente dice "por 1000 hab." pero llega a 1 800) | 0 | 1800 | 0.0 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `alcohol` | Alcohol | L/persona | Consumo per cápita (≥15 años) de alcohol puro. Valor ~0 con mediana ≥1 L del país se trata como faltante | 0.01 | 17.87 | 6.6 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `gasto_salud_pct_pibpc` | percentage expenditure | índice (no es % real) | Gasto en salud relativo al PIB per cápita según la fuente. Rango 0-19 479: no es un porcentaje interpretable; se usa solo como ln(1+x) | 0.0 | 19479.91 | 0.0 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `hepatitis_b` | Hepatitis B | % | Cobertura de inmunización HepB (niños de 1 año) | 1.0 | 99.0 | 18.8 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `sarampion` | Measles | conteo | Casos de sarampión notificados (la fuente dice "por 1000 hab."; hay valores >200 000) | 0 | 212183 | 0.0 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `imc` | BMI | kg/m² | IMC medio. EXCLUIDA: 1 414 valores fuera de [10, 50] (no plausible como media poblacional) | 1.0 | 87.3 | 1.2 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `muertes_menores5` | under-five deaths | conteo | Muertes de menores de 5 años. Excluida del modelo (colineal con muertes infantiles) | 0 | 2500 | 0.0 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `polio` | Polio | % | Cobertura de inmunización contra polio (1 año). Excluida del RLM-B (r≈0.97 con difteria); incluida en RLM-A y RF | 3.0 | 99.0 | 0.6 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `gasto_salud_total` | Total expenditure | % del gasto público | Gasto público en salud como porcentaje del gasto público total | 0.37 | 17.6 | 7.7 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `difteria` | Diphtheria | % | Cobertura de inmunización DTP3 (1 año) | 2.0 | 99.0 | 0.6 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `vih_sida` | HIV/AIDS | por 1000 nac. vivos | Muertes por VIH/SIDA en menores de 5 años (por 1000 nacidos vivos) | 0.1 | 50.6 | 0.0 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `pib_pc` | GDP | US$ | PIB per cápita. Valores <0.2x o >5x la mediana del país se tratan como faltantes (errores de dígito) | 1.68 | 119172.74 | 15.2 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `poblacion` | Population | habitantes | Población. EXCLUIDA: errores de dígitos (1 167 valores incoherentes) | 34.0 | 1293859294.0 | 22.2 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `delgadez_10_19` | thinness  1-19 years | % | Prevalencia de delgadez, 10-19 años (la etiqueta original dice 1-19 pero la fuente documenta 10-19) | 0.1 | 27.7 | 1.2 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `delgadez_5_9` | thinness 5-9 years | % | Prevalencia de delgadez, 5-9 años. Excluida (colineal) | 0.1 | 28.6 | 1.2 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `idh_ingresos` | Income composition of resources | índice 0-1 | Componente de ingresos tipo IDH. 0 = faltante disfrazado (130 casos). Solo RLM-A y RF | 0.0 | 0.95 | 5.7 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `escolaridad` | Schooling | años | Años esperados de escolaridad. 0 = faltante disfrazado (26 casos) | 0.0 | 20.7 | 5.5 | Kaggle / OMS (Life_Expectancy_Data.csv) |
| `en_desarrollo` | — | 0/1 | 1 si estatus = Developing |  |  |  | Derivada |
| `ln_pib_pc` | — | ln(US$) | Logaritmo natural del PIB per cápita |  |  |  | Derivada |
| `ln_muertes_infantiles` | — | ln(1+conteo) | log(1+x) de muertes infantiles |  |  |  | Derivada |
| `ln_gasto_salud_pct_pibpc` | — | ln(1+índice) | log(1+x) del gasto en salud relativo |  |  |  | Derivada |
| `ln_sarampion` | — | ln(1+conteo) | log(1+x) de casos de sarampión |  |  |  | Derivada |
| `ln_vih_sida` | — | ln(1+x) | log(1+x) de VIH/SIDA |  |  |  | Derivada |
| `le_alta` | — | 0/1 | 1 si esperanza de vida ≥ 70 años (variable de clasificación) |  |  |  | Derivada |

## B. Indicadores del Banco Mundial — Perú (1960-2025) → peru_indicadores_bm.csv

| Variable | Original / código | Unidad | Descripción | Mín | Máx | % falt. | Fuente |
|---|---|---|---|---|---|---|---|
| `esp_vida` | SP.DYN.LE00.IN | ver nombre | Life expectancy at birth, total (years) (1960-2024, 65 años con dato) | 47.73 | 77.94 | 1.5 | Banco Mundial, Perú (indicators_per.csv) |
| `esp_vida_hombres` | SP.DYN.LE00.MA.IN | ver nombre | Life expectancy at birth, male (years) (1960-2024, 65 años con dato) | 47.12 | 75.63 | 1.5 | Banco Mundial, Perú (indicators_per.csv) |
| `esp_vida_mujeres` | SP.DYN.LE00.FE.IN | ver nombre | Life expectancy at birth, female (years) (1960-2024, 65 años con dato) | 48.35 | 80.3 | 1.5 | Banco Mundial, Perú (indicators_per.csv) |
| `pib_pc_usd2015` | NY.GDP.PCAP.KD | ver nombre | GDP per capita (constant 2015 US$) (1960-2025, 66 años con dato) | 2640.31 | 6890.97 | 0.0 | Banco Mundial, Perú (indicators_per.csv) |
| `gasto_salud_pib` | SH.XPD.CHEX.GD.ZS | ver nombre | Current health expenditure (% of GDP) (2000-2023, 24 años con dato) | 4.41 | 6.67 | 63.6 | Banco Mundial, Perú (indicators_per.csv) |
| `gasto_salud_pc_usd` | SH.XPD.CHEX.PC.CD | ver nombre | Current health expenditure per capita (current US$) (2000-2023, 24 años con dato) | 83.64 | 455.36 | 63.6 | Banco Mundial, Perú (indicators_per.csv) |
| `gasto_publico_salud_pib` | SH.XPD.GHED.GD.ZS | ver nombre | Domestic general government health expenditure (% of GDP) (2000-2023, 24 años con dato) | 2.15 | 4.46 | 63.6 | Banco Mundial, Perú (indicators_per.csv) |
| `matricula_secundaria` | SE.SEC.ENRR | ver nombre | School enrollment, secondary (% gross) (1970-2024, 55 años con dato) | 36.26 | 111.4 | 16.7 | Banco Mundial, Perú (indicators_per.csv) |
| `matricula_primaria` | SE.PRM.ENRR | ver nombre | School enrollment, primary (% gross) (1970-2024, 55 años con dato) | 102.79 | 119.07 | 16.7 | Banco Mundial, Perú (indicators_per.csv) |
| `fecundidad` | SP.DYN.TFRT.IN | ver nombre | Fertility rate, total (births per woman) (1960-2024, 65 años con dato) | 1.96 | 6.94 | 1.5 | Banco Mundial, Perú (indicators_per.csv) |
| `urbanizacion` | SP.URB.TOTL.IN.ZS | ver nombre | Urban population (% of total population) (1960-2025, 66 años con dato) | 46.67 | 85.6 | 0.0 | Banco Mundial, Perú (indicators_per.csv) |
| `poblacion_65mas` | SP.POP.65UP.TO.ZS | ver nombre | Population ages 65 and above (% of total population) (1960-2025, 66 años con dato) | 3.56 | 9.47 | 0.0 | Banco Mundial, Perú (indicators_per.csv) |
| `mort_menores5` | SH.DYN.MORT | ver nombre | Mortality rate, under-5 (per 1,000 live births) (1960-2024, 65 años con dato) | 12.9 | 231.1 | 1.5 | Banco Mundial, Perú (indicators_per.csv) |
| `mort_infantil` | SP.DYN.IMRT.IN | ver nombre | Mortality rate, infant (per 1,000 live births) (1960-2024, 65 años con dato) | 11.0 | 154.9 | 1.5 | Banco Mundial, Perú (indicators_per.csv) |
| `mort_adulta_hombres` | SP.DYN.AMRT.MA | ver nombre | Mortality rate, adult, male (per 1,000 male adults) (1960-2024, 65 años con dato) | 129.11 | 380.88 | 1.5 | Banco Mundial, Perú (indicators_per.csv) |
| `mort_adulta_mujeres` | SP.DYN.AMRT.FE | ver nombre | Mortality rate, adult, female (per 1,000 female adults) (1960-2024, 65 años con dato) | 88.37 | 358.96 | 1.5 | Banco Mundial, Perú (indicators_per.csv) |
| `inmunizacion_dpt` | SH.IMM.IDPT | ver nombre | Immunization, DPT (% of children ages 12-23 months) (1980-2024, 45 años con dato) | 16.0 | 99.0 | 31.8 | Banco Mundial, Perú (indicators_per.csv) |
| `inmunizacion_sarampion` | SH.IMM.MEAS | ver nombre | Immunization, measles (% of children ages 12-23 months) (1980-2024, 45 años con dato) | 23.0 | 98.0 | 31.8 | Banco Mundial, Perú (indicators_per.csv) |
| `pobreza_nacional` | SI.POV.NAHC | ver nombre | Poverty headcount ratio at national poverty lines (% of population) (1997-2025, 29 años con dato) | 20.2 | 58.7 | 56.1 | Banco Mundial, Perú (indicators_per.csv) |
| `desempleo` | SL.UEM.TOTL.ZS | ver nombre | Unemployment, total (% of total labor force) (modeled ILO estimate) (1991-2025, 35 años con dato) | 3.21 | 7.18 | 47.0 | Banco Mundial, Perú (indicators_per.csv) |
| `agua_basica` | SH.H2O.BASW.ZS | ver nombre | People using at least basic drinking water services (% of population) (2000-2024, 25 años con dato) | 80.41 | 95.64 | 62.1 | Banco Mundial, Perú (indicators_per.csv) |
| `saneamiento_basico` | SH.STA.BASS.ZS | ver nombre | People using at least basic sanitation services (% of population) (2000-2024, 25 años con dato) | 64.69 | 78.77 | 62.1 | Banco Mundial, Perú (indicators_per.csv) |
| `medicos_1000` | SH.MED.PHYS.ZS | ver nombre | Physicians (per 1,000 people) (1960-2023, 30 años con dato) | 0.51 | 1.69 | 54.5 | Banco Mundial, Perú (indicators_per.csv) |
| `poblacion_total` | SP.POP.TOTL | ver nombre | Population, total (1960-2025, 66 años con dato) | 10174127.0 | 34576665.0 | 0.0 | Banco Mundial, Perú (indicators_per.csv) |
| `ln_pib_pc` | — | ln(US$ 2015) | Logaritmo del PIB per cápita constante |  |  |  | Derivada |

## C. Series ONU-WPP 2024 (ficha TG3) → peru_integrado_1950_2100.csv

| Variable | Original / código | Unidad | Descripción | Mín | Máx | % falt. | Fuente |
|---|---|---|---|---|---|---|---|
| `anio` | Año | entero | Año calendario (1950-2100). Estimaciones hasta 2023; proyecciones desde 2024 | 1950 | 2100 | 0.0 | ONU-WPP 2024 vía ficha TG3 CEPLAN (tg3_ceplan_unwpp_inei.xlsx, hoja Info_fig 1,2, 3) |
| `le_mundo` | World | años | Esperanza de vida al nacer, mundo | 46.39 | 81.73 | 0.0 | ONU-WPP 2024 vía ficha TG3 CEPLAN (tg3_ceplan_unwpp_inei.xlsx, hoja Info_fig 1,2, 3) |
| `le_alc` | Latin America and the Caribbean | años | Esperanza de vida al nacer, América Latina y el Caribe | 48.68 | 86.36 | 0.0 | ONU-WPP 2024 vía ficha TG3 CEPLAN (tg3_ceplan_unwpp_inei.xlsx, hoja Info_fig 1,2, 3) |
| `le_peru` | Peru | años | Esperanza de vida al nacer, Perú (ambos sexos) | 46.03 | 88.35 | 0.0 | ONU-WPP 2024 vía ficha TG3 CEPLAN (tg3_ceplan_unwpp_inei.xlsx, hoja Info_fig 1,2, 3) |
| `le_hombres` | Male Life Expectancy at Birth | años | Perú, hombres | 44.62 | 87.31 | 0.0 | ONU-WPP 2024 vía ficha TG3 CEPLAN (tg3_ceplan_unwpp_inei.xlsx, hoja Info_fig 1,2, 3) |
| `le_mujeres` | Female Life Expectancy at Birth | años | Perú, mujeres | 47.49 | 89.41 | 0.0 | ONU-WPP 2024 vía ficha TG3 CEPLAN (tg3_ceplan_unwpp_inei.xlsx, hoja Info_fig 1,2, 3) |
| `e15` | Life Expectancy at Age 15 | años | Años adicionales esperados a los 15 años (Perú, ambos sexos) | 47.18 | 73.66 | 0.0 | ONU-WPP 2024 vía ficha TG3 CEPLAN (tg3_ceplan_unwpp_inei.xlsx, hoja Info_fig 1,2, 3) |
| `e65` | Life Expectancy at Age 65 | años | Años adicionales esperados a los 65 años (Perú) | 11.24 | 25.37 | 0.0 | ONU-WPP 2024 vía ficha TG3 CEPLAN (tg3_ceplan_unwpp_inei.xlsx, hoja Info_fig 1,2, 3) |
| `e80` | Life Expectancy at Age 80 | años | Años adicionales esperados a los 80 años (Perú) | 4.76 | 12.92 | 0.0 | ONU-WPP 2024 vía ficha TG3 CEPLAN (tg3_ceplan_unwpp_inei.xlsx, hoja Info_fig 1,2, 3) |
| `mi_mundo` | Infant Mortality Rate | por 1000 nac. vivos | Mortalidad infantil, mundo | 9.62 | 138.14 | 0.0 | ONU-WPP 2024 vía ficha TG3 CEPLAN (tg3_ceplan_unwpp_inei.xlsx, hoja Info_fig 1,2, 3) |
| `mi_alc` | Infant Mortality Rate | por 1000 nac. vivos | Mortalidad infantil, América Latina y el Caribe | 3.14 | 141.44 | 0.0 | ONU-WPP 2024 vía ficha TG3 CEPLAN (tg3_ceplan_unwpp_inei.xlsx, hoja Info_fig 1,2, 3) |
| `mi_peru` | Infant Mortality Rate | por 1000 nac. vivos | Mortalidad infantil, Perú | 2.39 | 151.54 | 0.0 | ONU-WPP 2024 vía ficha TG3 CEPLAN (tg3_ceplan_unwpp_inei.xlsx, hoja Info_fig 1,2, 3) |
| `proyeccion` | — | 0/1 | 1 si el año es proyección (>= 2024). Derivada |  |  |  | ONU-WPP 2024 vía ficha TG3 CEPLAN (tg3_ceplan_unwpp_inei.xlsx, hoja Info_fig 1,2, 3) |

## D. Esperanza de vida saludable, HALE (OMS, ficha TG3) → peru_integrado_1950_2100.csv

| Variable | Original / código | Unidad | Descripción | Mín | Máx | % falt. | Fuente |
|---|---|---|---|---|---|---|---|
| `hale_peru` | Perú | años | Esperanza de vida saludable (HALE) del Perú, 2000-2021. TRANSCRITA de la Figura 3 de la ficha (OMS); valores aproximados al decimal publicado | 63.0 | 69.9 | 85.4 | OMS vía ficha TG3 (hale_ficha_tg3_fig3.csv) |
| `hale_americas` | Américas | años | HALE, Américas | 63.2 | 65.8 | 85.4 | OMS vía ficha TG3 (hale_ficha_tg3_fig3.csv) |
| `hale_mundo` | Mundo | años | HALE, mundo | 58.1 | 63.5 | 85.4 | OMS vía ficha TG3 (hale_ficha_tg3_fig3.csv) |

## E. Esperanza de vida departamental, INEI (ficha TG3) → inei_esperanza_vida_departamental_*.csv

| Variable | Original / código | Unidad | Descripción | Mín | Máx | % falt. | Fuente |
|---|---|---|---|---|---|---|---|
| `departamento` | Departamento | texto | 25 unidades: 24 departamentos y el Callao |  |  |  | INEI vía ficha TG3 (hoja Tab.2) |
| `anio` | Año | entero | 1995-2030; los valores posteriores a 2020 son proyecciones del INEI (sin efecto COVID-19) |  |  |  | INEI vía ficha TG3 (hoja Tab.2) |
| `esperanza_vida` | 1995…2030 | años | Esperanza de vida al nacer departamental | 63.6 | 81.6 | 0.0 | INEI vía ficha TG3 (hoja Tab.2) |
| `proyeccion` | — | 0/1 | 1 si anio > 2020. Derivada |  |  |  | INEI vía ficha TG3 (hoja Tab.2) |

## F. Reglas de limpieza aplicadas (panel OMS)
| Regla | Valores afectados |
|---|---|
| escolaridad == 0 | 26 |
| idh_ingresos == 0 | 130 |
| imc fuera de [10,50] | 1414 |
| mort_adulta incoherente | 506 |
| poblacion incoherente | 1167 |
| hepatitis_b incoherente (vs mediana del país) | 168 |
| polio incoherente (vs mediana del país) | 171 |
| difteria incoherente (vs mediana del país) | 171 |
| pib_pc incoherente (vs mediana del país) | 535 |
| alcohol ~0 con mediana >= 1 L | 129 |

- Se eliminan 10 filas sin variable objetivo → 2928 filas, 183 países.
- Imputación: interpolación lineal dentro de cada país (6930 → 2656 faltantes); el resto se rellena con la mediana **del conjunto de entrenamiento** (sin fuga). Winsorización 1 %-99 % ajustada en entrenamiento.
- Banco Mundial: 19,591 de 102,597 filas (19.1 %) eran duplicados exactos y se eliminaron; de 3,827 indicadores se usan 24.

## G. Archivos
- `data/raw/`: `Life_Expectancy_Data.csv`, `indicators_per.csv`, `tg3_ceplan_unwpp_inei.xlsx` y `ficha_tg3_ceplan.pdf` (originales sin modificar) y `hale_ficha_tg3_fig3.csv` (transcripción propia de la Figura 3 de la ficha).
- `data/processed/who_limpio.csv`: panel OMS limpio, interpolado y con variables derivadas.
- `data/processed/peru_indicadores_bm.csv`: Perú, formato ancho (año × indicador, Banco Mundial).
- `data/processed/peru_integrado_1950_2100.csv`: Perú integrado (ONU-WPP + HALE + Banco Mundial; 151 años; columna `proyeccion`). En este archivo las series del Banco Mundial `esp_vida`, `esp_vida_hombres`, `esp_vida_mujeres` y `mort_infantil` llevan el sufijo `_bm` para distinguirlas de las de la ONU; HALE solo existe 2000-2021.
- `data/processed/inei_esperanza_vida_departamental_(ancho,largo).csv`: 25 departamentos × 1995-2030.
- `Dataset_Grupo7.xlsx`: las tres tablas principales en un solo libro.
- `results/`: `resultados.json` y tablas CSV de inferencia, modelos, clasificación e importancia.
