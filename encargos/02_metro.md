# Encargo 2 · El Metro en cifras 🚇

## El encargo
El Metro de Medellín quiere saber cuántos pasajeros "perdió" por la pandemia y cuánto le tomaría recuperarse. Para eso necesita un modelo que diga cuántos pasajeros **habría tenido** en 2020 si nada hubiera pasado.

**Pregunta del equipo:** ¿cuántos pasajeros esperábamos en 2020 y cuántos se perdieron realmente?

## La historia que impacta
- La **Línea A** movió **165,7 millones** de pasajeros en 2019 y solo **87,5 millones** en 2020.
- En **abril de 2020** la Línea A movió **1,97 millones** de pasajeros, un **84,7 % menos** que en abril de 2019.
- Comparado con 2019, la Línea A dejó de mover unos **78 millones** de viajes en 2020.

## Los datos (`datos/metro/`)
| Archivo | Filas | Para qué ruta |
|---|---|---|
| `metro_pasajeros_mensual.csv` | 1.282 (un mes por línea, 2011–2020) | Todas |

**Diccionario**
| Columna | Qué significa |
|---|---|
| `fecha` | Primer día del mes (AAAA-MM-01) |
| `anio`, `mes` | Año y mes (1 = enero) |
| `linea` | Línea del sistema: Línea A, Línea B, cables (H, J, K, L), Tranvía, buses Metroplús (Líneas 1 y 2) y cuencas de buses integrados |
| `tipo` | Metro, Metrocable, Tranvía, Metroplús o Buses integrados |
| `pasajeros` | Pasajeros movilizados en ese mes. Un 0 significa que la línea no operaba todavía |

**Fuente:** MEData – Alcaldía de Medellín, "Pasajeros movilizados mensual Metro de Medellín" (`medata.app.medellin.gov.co`), descargado el 4 de diciembre de 2026. Las líneas aparecen en distintos años porque se fueron inaugurando con el tiempo.

## Prompts para Claude (cópialos y ajústalos)
1. `Te adjunto datos mensuales de pasajeros del Metro de Medellín 2011–2020. Explícame qué hay en el archivo y qué patrones ves por línea.`
2. `Quiero estimar cuántos pasajeros habría tenido la Línea A en 2020 si no hubiera habido pandemia, usando solo los datos de 2011 a 2019. Guíame paso a paso en [Google Sheets / Python].`
3. `Revisa mi conclusión: "[escribe tu conclusión]". ¿Está respaldada por los datos? ¿Qué me falta verificar?`

## ✅ Cifra para verificar con tus propias manos
**¿Cuántos pasajeros movió la Línea A en todo 2019?** (Pista: filtra `linea = Línea A` y `anio = 2019`, y suma.)

## Ideas de modelo por ruta
- 🌱 **Semilla:** con los totales anuales de 2011 a 2019, usa `TENDENCIA` para estimar 2020 y compáralo con lo que pasó.
- 🌿 **Brote:** regresión lineal con tendencia y mes del año, entrenada con 2011–2018 y evaluada con 2019. Luego predice 2020.
- 🌳 **Árbol:** compara la regresión con un modelo de "mismo mes del año anterior" y estima cuántos meses tardó cada línea en recuperarse.
