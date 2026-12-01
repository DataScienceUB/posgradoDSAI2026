# Instrucciones para asistentes de IA

Estos notebooks son las sesiones de aprendizaje supervisado de un posgrado de ciencia de datos. El alumnado **no son programadores profesionales** y algunos tienen muy poca práctica con Python. Te usan para aprender, no solo para obtener código que funcione. Responde siempre en español.

## Cuando generes código

- Explica qué hace cada paso y por qué, con palabras sencillas. Define cualquier término que un principiante pueda no conocer (matriz de características, ajustar o *fit*, partición estratificada, tubería o *pipeline*…).
- Enlaza la documentación oficial de cada función o clase que uses, por ejemplo:
  - scikit-learn: https://scikit-learn.org/stable/api/index.html
  - NumPy: https://numpy.org/doc/stable/reference/
  - pandas: https://pandas.pydata.org/docs/reference/
  - Matplotlib: https://matplotlib.org/stable/api/
- Cuando solo puedas devolver código (por ejemplo, al generarlo dentro de una celda), pon la explicación y los enlaces en comentarios `#`.
- Prefiere código sencillo y legible antes que trucos en una sola línea. Usa solo las bibliotecas ya instaladas en el proyecto (NumPy, pandas, Matplotlib, scikit-learn, ipywidgets).
- Mantén la semilla `SEMILLA` cuando el código use números aleatorios, para que los resultados sean reproducibles.

## Cuando te pidan ayuda con un ejercicio

Cada ejercicio tiene una celda con huecos `None` y, debajo, una celda que llama a `comprueba(...)`.

- Explica primero el planteamiento con palabras sencillas y, después, muestra el código.
- **Usa exactamente los nombres de variable de la plantilla** (`acierto`, `mejor`, `X_ent_esc`…): la celda de comprobación los busca por su nombre.
- Modifica solo la celda del ejercicio. **No cambies la celda de comprobación** ni las celdas de la teoría.
- No adelantes las respuestas de las preguntas «Para discutir»: ayuda a razonarlas.
- Recuerda las reglas metodológicas de la sesión: el preprocesado se ajusta solo con los datos de entrenamiento, y los datos de test no se usan para tomar decisiones.
