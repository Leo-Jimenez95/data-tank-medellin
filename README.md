# 🦈 Aira · Data Tank Medellín



**Encargo:** [Aire]
**Equipo:** ·Jorge Arroyo (@JorgeArroyo5) 
·Jilber Ibica (@jilberibica) 
·Luz Cosmos Osorno Gómez (@LuzCosmos) 
·Leonardo Jimenez (@Leo-Jimenez95)

**Taller:** Data Tank · EstudIA · Universidad EAFIT · 5 de diciembre de 2026

## ❓ La pregunta
¿Podemos anticipar, con el PM2.5 de hoy, el PM2.5 de mañana en cada estación del Valle de Aburrá, para avisar a tiempo a colegios y hospitales?

## 💡 El hallazgo
Sí se puede: con el PM2.5 de hoy, el modelo predice el de mañana con un error promedio de 3,1 µg/m³, la mitad del error que se comete si uno siempre adivina el promedio (6,4 µg/m³).


![Nuestro gráfico](modelo/ComparacionModelo.png)

## 🤖 Los modelos
- **Ruta:** 🌿 Brote (Python) 
-Qué predice: el PM2.5 promedio de mañana (µg/m³) en cada estación del Valle de Aburrá.
Con qué pistas: el PM2.5 de hoy en la misma estación (pm25_ayer) y si mañana es fin de semana (fin_de_semana).
Qué tan bien funciona (probado con abril a julio de 2024, días que los modelos no vieron al entrenar):
Modelo	Se equivoca en promedio (MAE)	R²
Perezoso (siempre el promedio)	6,42 µg/m³	—
"Mañana igual que hoy"	3,42 µg/m³	0,66
Regresión lineal	3,15 µg/m³	0,71
Árbol de decisión (profundidad 4)	3,24 µg/m³	0,70

La regresión lineal es la que menos se equivoca en promedio. El árbol, en cambio, detecta más días peligrosos: de los 54 días-estación de la prueba que superaron 37 µg/m³, el árbol predijo 27 por encima de la norma y la regresión lineal 22. Ninguno de los dos atrapa ni la mitad de los días malos.

Archivos: (modelo/brote_aire.ipynb) · (modelo/ComparacionModelo.png)

Ruta: 🌿 Brote (Python)
Qué predice: el PM2.5 promedio de mañana (µg/m³) en cada estación del Valle de Aburrá.
Con qué pistas: el PM2.5 de hoy en la misma estación y si mañana es fin de semana.
Qué tan bien funciona: la regresión lineal se equivoca en promedio 3,15 µg/m³ y su R² es 0,71. El árbol de decisión se equivoca 3,24 µg/m³ y su R² es 0,70. El modelo perezoso, que siempre predice el promedio, se equivoca 6,42 µg/m³.
Archivos: (modelo/brote_aire.ipynb) · (modelo/ComparacionModelo.png)

## ✅ IA y verificación
Lo que hizo Claude: nos explicó las columnas del dataset y nos propuso preguntas para investigar. También nos guio paso a paso para construir la regresión lineal en Python, ejecutó el cuaderno para comprobar las cifras del encargo y comparó la regresión lineal con el árbol de decisión (MAE y R²). Además, revisó nuestra conclusión y señaló sus límites: el modelo apenas le gana a "mañana igual que hoy", detecta menos de la mitad de los días que superan la norma y el mes no sirve como pista con un solo año de datos.
Lo que verificamos nosotros: contamos las filas de aire_pm25_diario.csv con supera_norma_37 = SI, con (df["supera_norma_37"] == "SI").sum() en Colab [o =CONTAR.SI(N:N; "SI") en Sheets], y obtuvimos 180, igual que la tarjeta del encargo y que Claude. También ejecutamos nosotros mismos el cuaderno y obtuvimos los mismos errores: 6,42 µg/m³ el modelo perezoso, 3,15 la regresión lineal y 3,24 el árbol.

**##📣 Nuestra recomendación**

El Área Metropolitana puede usar el PM2.5 de hoy como alerta temprana sencilla: si una estación pasa de unos 40 µg/m³, avisar a los colegios, hospitales y deportistas de esa zona que mañana probablemente el aire también estará malo y conviene evitar la actividad física al aire libre. Sin embargo, el modelo no debe ser la única alarma, porque detecta menos de la mitad de los días que superan la norma. Recomendamos combinarlo con el pronóstico del clima del SIATA y reforzar las alertas en febrero y marzo, la temporada en que el aire empeora más.

**##🧠 Lo que aprendimos**

El aire de mañana se parece mucho al de hoy, y con un modelo simple redujimos el error a la mitad. Pero un buen error promedio no garantiza que el modelo detecte los días peligrosos, que son justamente los que más importan. También aprendimos que la IA propone y nosotros verificamos: comprobar las cifras con nuestras propias manos nos dio confianza en los resultados.

El umbral de 40 µg/m³ sale de la ecuación de la regresión: con hoy en 40, el modelo predice unos 37 para mañana

---
**Datos:** ver [`datos/README.md`](datos/README.md) para las fuentes y licencias.
