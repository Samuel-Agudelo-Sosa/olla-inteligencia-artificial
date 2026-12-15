# ¿Qué hay en la olla? — Olla Inteligente (Grupo 50)

Proyecto de Ciencia de Datos y Aprendizaje Automático desarrollado para **Olla Inteligente**, enfocado en potenciar tres funcionalidades clave de su aplicación de cocina a partir del dataset *Food.com Recipes and Interactions* (>230.000 recetas y 1,1 millones de reseñas):

1. **Clasificador automático (Árboles de Decisión):** Predicción de si una receta corresponde a un postre a partir de su perfil nutricional, complejidad e ingredientes (`F1 = 0.7722` en prueba).
2. **Perfiles de recetas (K-Means):** Segmentación no supervisada en `k = 5` familias culinarias según su nutrición y tiempos/pasos de preparación.
3. **Recomendador de ingredientes (Reglas de Asociación):** Sistema de sugerencia *"¿te falta algo?"* mediante FP-Growth basado en co-ocurrencia de ingredientes.

---

## Estructura del repositorio

```text
├── data/                     # Carpeta local para los CSV (ignorada en Git)
│   ├── RAW_recipes.csv
│   └── RAW_interactions.csv
├── olla_inteligente.ipynb    # Desarrollo completo, análisis y función recomendadora
├── informe.pdf               # Informe ejecutivo dirigido al equipo de producto (6 páginas)
├── requirements.txt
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

Si aún no tienes el entorno virtual, créalo desde la raíz del proyecto (verificado con Python 3.14.4):

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

---

## Cómo ejecutar el proyecto

1. Descarga el dataset **Food.com Recipes and Interactions** desde Kaggle.
2. Crea una carpeta `data/` en la raíz del proyecto y ubica dentro los archivos `RAW_recipes.csv` y `RAW_interactions.csv`.
3. Desde la raíz del proyecto, abre el notebook con Jupyter:

   ```bash
   .venv/bin/python -m notebook olla_inteligente.ipynb
   ```

4. Selecciona **Restart Kernel and Run All Cells** (o **Run All** en VS Code seleccionando el entorno `.venv`).
5. Para probar el recomendador en vivo (sustentación), edita la celda final del notebook o llama a `recomendar()` con ingredientes en inglés:

```python
recomendar(["flour", "sugar", "baking powder", "eggs"], reglas, n=5)
```

El recomendador normaliza mayúsculas y espacios internos, filtra reglas triviales (`lift > 1.15`) y devuelve hasta `n` sugerencias que no estén ya en la canasta del usuario.
