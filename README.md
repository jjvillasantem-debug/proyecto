# Determinantes socioeconómicos y demográficos de la esperanza de vida (Grupo 7, Tema 8)

Proyecto reproducible: comparación desarrollados vs en desarrollo (prueba de permutación y bootstrap), regresión lineal múltiple vs Random Forest (R², RMSE, matriz de confusión, F1, ROC-AUC) y aplicación al Perú (Banco Mundial, ONU-WPP 2024, HALE y datos departamentales del INEI de la ficha TG3 del Ceplan).

## Contenido
| Ruta | Descripción |
|---|---|
| `notebooks/Proyecto_Esperanza_Vida_G7.ipynb` | Cuaderno ejecutable (secciones 1-6: introducción, limpieza, EDA, inferencia y remuestreo, modelado, conclusiones) |
| `paper/Articulo_IMRyD_Grupo7.docx` | Artículo científico IMRyD |
| `Dataset_Grupo7.xlsx` | Conjunto de datos consolidado (panel OMS limpio, Perú integrado, departamentos, HALE, diccionario) |
| `docs/diccionario_de_datos.md` / `.csv` | Diccionario de datos y reglas de limpieza |
| `data/raw/` | Archivos originales y la transcripción de HALE |
| `data/processed/` | CSV limpios |
| `figures/html/`, `figures/png/` | Gráficos interactivos (plotly.js) y estáticos |
| `results/` | `resultados.json` y tablas CSV |

## Uso
1. `pip install -r requirements.txt`
2. Abrir el cuaderno en Jupyter o Colab. En Colab, subir `data/raw/` y ajustar la ruta base de la primera celda.
3. Ejecutar todo (semilla 42; 10 000 permutaciones y remuestras).

## Notas
- Si `plotly` o `statsmodels` no están instalados, el cuaderno escribe los HTML con un auxiliar propio y usa un OLS propio con errores robustos agrupados por país. El cuaderno se ejecutó de principio a fin en un entorno local; **no se probó dentro de Colab**.
- La serie del Banco Mundial para el Perú coincide con la de la ONU, así que no es validación independiente.
- HALE se transcribió de la Figura 3 de la ficha (valores aproximados). Los valores del INEI posteriores a 2020 son proyecciones sin COVID-19.
- Los resultados son asociaciones observacionales, no efectos causales.

Fuente de las series del Perú: Ceplan (2026). Reporte de Tendencia global: Incremento de la esperanza de vida al nacer. https://observatorio.ceplan.gob.pe/ficha/tg3
