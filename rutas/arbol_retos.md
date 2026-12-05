# 🌳 Ruta Árbol · Retos para quienes quieren ir más lejos

Parte del cuaderno 🌿 Brote de tu encargo y elige **uno o dos** retos. Pide ayuda a Claude, pero **entiende y verifica** cada línea antes de subirla al repo.

## Retos para todos los encargos
1. **Compara dos modelos.** Entrena un segundo modelo (por ejemplo `DecisionTreeRegressor` o `DecisionTreeClassifier` con `max_depth=4`) y compáralo con el del cuaderno usando la **misma métrica y los mismos datos de prueba**. Pon los resultados en una tabla en el README.
2. **Escribe la ficha del modelo.** Copia `MODEL_CARD_plantilla.md` como `modelo/MODEL_CARD.md` y llénala: qué predice, con qué datos, qué tan bien funciona, para qué **no** debe usarse.
3. **Publica una mini app con Gradio** para que cualquiera pruebe tu modelo:
   ```python
   !pip install gradio -q
   import gradio as gr

   def predecir(valor_hoy):
       escenario = pd.DataFrame({"pm25_ayer": [valor_hoy], "fin_de_semana": [0]})
       return round(float(modelo.predict(escenario)[0]), 1)

   gr.Interface(fn=predecir, inputs=gr.Number(label="PM2.5 de hoy"),
                outputs=gr.Number(label="PM2.5 estimado para mañana")).launch(share=True)
   ```
   El enlace público dura unas horas. Para dejarla permanente, publícala gratis en [Hugging Face Spaces](https://huggingface.co/spaces) (requiere cuenta).
4. **Deja una sugerencia como *Issue*** en el repo de otro equipo durante la ronda de tiburones mentores.

## Retos por encargo
| Encargo | Reto |
|---|---|
| 🌫️ Aire | Convierte el problema en clasificación: ¿mañana supera la norma de 37? Mide con *recall* (de los días malos, ¿cuántos detectó?). Usa también `aire_pm25_horario.csv` para predecir la hora pico. |
| 🚇 Metro | En 2019 el modelo se equivoca cerca de 13 %. Prueba un modelo "mismo mes del año anterior" y compáralo. ¿Cuántos meses tardó cada línea en volver al 80 % de lo esperado? |
| 🚦 Vías | Compara regresión logística y árbol de decisión con AUC. Grafica la importancia de cada variable. Explica por qué la exactitud (accuracy) engaña aquí. |
| 🎓 Saber 11 | Compara regresión lineal y árbol de decisión. Agrega `estu_edad` y `fami_educacionpadre`. ¿Cuánto sube el R²? Escribe un párrafo sobre por qué esto no prueba causalidad. |
