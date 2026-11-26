# SmartRetail: rutas comerciales y priorización de clientes con IA

Laboratorio final de la asignatura de **Inteligencia Artificial** (Grado en Business Analytics, UNIE).

## Problema de negocio
SmartRetail quiere sacar el máximo partido a una campaña comercial con recursos limitados: decidir **qué zonas visitar** y **a qué clientes dar prioridad**.

## Qué he hecho
- **Formulación del problema** como búsqueda en un espacio de estados (zonas comerciales conectadas por costes de desplazamiento).
- **Búsqueda de coste uniforme** para encontrar la ruta de menor coste entre zonas.
- **Modelo de clasificación** para predecir qué clientes responderán a la campaña (edad, ingresos, antigüedad, gasto, visitas web, campañas previas).
- **Comparación de modelos** (Regresión Logística y Random Forest) con accuracy, precision, recall y F1.
- Integración de ambas partes en una recomendación de negocio.

## Tecnologías
Python · pandas · NumPy · scikit-learn · heapq

## Cómo ejecutarlo
Abre `smartretail_ia.ipynb` en Jupyter o Google Colab y ejecuta las celdas en orden. Los datos se generan dentro del propio notebook.
