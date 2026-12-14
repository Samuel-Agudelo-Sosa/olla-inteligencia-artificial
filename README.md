# ¿Qué hay en la olla? — Olla Inteligente

Proyecto de Ciencia de Datos y Aprendizaje Automático desarrollado para **Olla Inteligente**, enfocado en potenciar tres funcionalidades clave de su aplicación de cocina a partir del dataset *Food.com Recipes and Interactions* (>230.000 recetas y 1,1 millones de reseñas):

1. **Clasificador automático (Árboles de Decisión):** Predicción de si una receta corresponde a un postre a partir de su perfil nutricional, complejidad e ingredientes.
2. **Perfiles de recetas (K-Means):** Segmentación no supervisada de recetas en familias culinarias según su nutrición y tiempos/pasos de preparación.
3. **Recomendador de ingredientes (Reglas de Asociación):** Sistema de sugerencia *"¿te falta algo?"* mediante FP-Growth / Apriori basado en co-ocurrencia de ingredientes.

---

## Estructura del repositorio

```text
├── data/                   # Carpeta local para los CSV (ignorada en Git)
│   ├── RAW_recipes.csv
│   └── RAW_interactions.csv
├── notebook.ipynb          # Desarrollo completo, análisis y función recomendadora
├── informe_ejecutivo.pdf   # Informe ejecutivo dirigido al equipo de producto
├── .gitignore
└── README.md
```

---

## Requisitos e instalación

El proyecto utiliza exclusivamente las librerías permitidas:

* `pandas`, `numpy`
* `scikit-learn`
* `mlxtend`
* `matplotlib`, `seaborn`

Para instalar las dependencias en un entorno virtual:

```bash
pip install pandas numpy scikit-learn mlxtend matplotlib seaborn jupyter
```

---

## Cómo ejecutar el proyecto

1. Descarga el dataset **Food.com Recipes and Interactions** desde Kaggle.
2. Crea una carpeta `data/` en la raíz del proyecto y ubica dentro los archivos `RAW_recipes.csv` y `RAW_interactions.csv`.
3. Abre `notebook.ipynb` en Jupyter Notebook o VS Code y ejecuta todas las celdas en orden secuencial (*Run All*).
4. Para probar el recomendador en vivo, utiliza la función definida al final de la Parte 3:

```python
recomendar(['pasta', 'garlic', 'olive oil'], reglas, n=5)
```