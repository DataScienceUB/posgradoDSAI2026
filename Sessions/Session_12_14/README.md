# Sesiones XX a XX · Aprendizaje supervisado

**Bloque:** XX **Fechas:** XX

Hasta ahora hemos preparado, explorado y modelado datos con herramientas estadísticas. En estas cuatro sesiones damos el salto al **aprendizaje automático supervisado**: construir modelos que aprenden a predecir una respuesta a partir de ejemplos, y —sobre todo— saber **evaluarlos sin engañarnos**. Trabajamos con dos casos reales: predecir qué clientes de una compañía telefónica se darán de baja y clasificar por tema las noticias de portada del *New York Times*.

## Antes de la sesión

Prepara el entorno y las dependencias desde esta carpeta:

```bash
uv sync
```

Los notebooks utilizan estos ficheros, incluidos en `files/`:

- `churn.csv`: 3.333 clientes de una compañía telefónica, con su consumo, sus planes contratados y si se dieron de baja (repositorio de aprendizaje automático de la Universidad de California en Irvine).
- `Boydstun_NYT_FrontPage_Dataset_1996-2006_0.csv`: las más de 31.000 noticias de portada del *New York Times* entre 1996 y 2006, con su título, un resumen y su tema (A. E. Boydstun, *Making the News*, 2013).

Los notebooks se entregan **sin ejecutar**: ejecútalos en orden, desde arriba. Los ejercicios tienen huecos (`None`) y una celda de comprobación que responde `[OK]` o da una pista. Si usas un asistente de código (Copilot, Claude…), lee `AGENTS.md`: le pide que explique el código y respete los nombres de las variables.

## Objetivos de aprendizaje

- **Plantear:** un problema de aprendizaje supervisado: qué es un ejemplo, qué características lo describen y qué se quiere predecir.
- **Evaluar:** un modelo con datos que no ha visto, distinguir el error de entrenamiento del de generalización y evitar la fuga de información.
- **Diagnosticar:** el sobreajuste y el infraajuste con curvas de aprendizaje y de complejidad, en términos de sesgo y varianza.
- **Seleccionar:** modelos e hiperparámetros con validación cruzada, y estimar su rendimiento de forma honesta (test aparte o validación cruzada anidada).
- **Aplicar:** modelos lineales (Naive Bayes, regresión logística, SVM lineal) a textos representados como bolsa de palabras.
- **Aplicar:** modelos no lineales ($k$ vecinos más cercanos, árboles de decisión, SVM con *kernel*) y métodos de conjunto (*bagging*, bosques aleatorios, *boosting*).
- **Medir:** el rendimiento con clases desequilibradas (precisión, sensibilidad, curvas ROC y PR) y elegir el umbral de decisión según los costes.

## Qué haremos

| Notebook | Contenido |
| --- | --- |
| `01_Flujo_de_trabajo_2026.ipynb` | Qué es el aprendizaje automático; representar un problema; un primer modelo; generalización; preprocesado y fuga de información; variabilidad de la estimación; selección de modelos con entrenamiento, validación y test |
| `02_Generalizacion_y_validacion_2026.ipynb` | Error dentro y fuera de la muestra; componentes del aprendizaje; $k$ vecinos más cercanos; curvas de aprendizaje; sobreajuste; sesgo y varianza; validación cruzada, búsqueda de hiperparámetros y validación cruzada anidada; fuga de información; qué hacer cuando un modelo no funciona |
| `03_Modelos_lineales_2026.ipynb` | Modelos generativos y discriminativos; bolsa de palabras y partición temporal; Naive Bayes; regresión logística; SVM lineales y pérdida bisagra; más de dos clases |
| `04_Modelos_no_lineales_y_conjuntos_2026.ipynb` | Medidas para clases desequilibradas y elección del umbral; árboles de decisión; SVM con *kernel*; *bagging*, bosques aleatorios y *boosting*; comparación final |

## Herramientas

| Herramienta | Para qué la usamos |
| --- | --- |
| scikit-learn | Modelos, tuberías, validación cruzada, búsqueda de hiperparámetros y medidas de rendimiento |
| pandas | Leer y preparar los datos de clientes y de noticias |
| NumPy | Cálculos numéricos y las implementaciones a mano |
| Matplotlib | Fronteras de decisión, curvas de aprendizaje y de rendimiento |
| ipywidgets | Controles interactivos para explorar cómo cambian los modelos |

## Para saber más

- [*An Introduction to Statistical Learning, with Applications in Python*](https://www.statlearning.com/), de G. James, D. Witten, T. Hastie, R. Tibshirani y J. Taylor: la referencia de cabecera para estas cuatro sesiones (libre).
- [*Learning from Data*](https://amlbook.com/), de Y. S. Abu-Mostafa, M. Magdon-Ismail y H.-T. Lin: la teoría de la generalización explicada con claridad.
- [*The Elements of Statistical Learning*](https://hastie.su.domains/ElemStatLearn/), de T. Hastie, R. Tibshirani y J. Friedman: el tratamiento más completo (libre).
- [Guía de usuario de scikit-learn](https://scikit-learn.org/stable/user_guide.html): documentación y ejemplos de todos los métodos que usamos.
