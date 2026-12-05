# Encargo 3 · Vidas en las vías 🚦

## El encargo
La Secretaría de Movilidad quiere enfocar sus campañas de prevención donde más vidas puede salvar. Necesita saber **qué condiciones hacen más probable que un incidente de tránsito termine con una persona muerta**.

**Pregunta del equipo:** ¿qué tipo de incidente, a qué hora y en qué lugar es más probable que haya muertos?

> Este tema habla de personas reales que perdieron la vida. Lo tratamos con respeto: el objetivo es prevenir.

## La historia que impacta
- Entre 2015 y 2019 hubo **228.627 incidentes** de tránsito registrados en Medellín y **1.236** de ellos tuvieron al menos una persona muerta.
- Los **atropellos** son solo el **9,3 %** de los incidentes, pero son el **48 %** de los incidentes con muertos.
- Un atropello termina con muertos **7,6 veces más** que un choque (2,8 % frente a 0,37 %).
- De noche es mucho peor: a las **11 p. m.** la proporción de incidentes con muertos es casi **5 veces** la de las 8 a. m.

## Los datos (`datos/vias/`)
| Archivo | Filas | Para qué ruta |
|---|---|---|
| `vias_resumen_mensual_2015_2019.csv` | 667 (conteos por mes, clase y gravedad) | Semilla |
| `vias_incidentes_2019.csv` | 45.795 (un incidente por fila, solo 2019) | Semilla, Brote |
| `vias_incidentes_2015_2019.csv` | 228.627 (un incidente por fila) | Brote, Árbol |

**Diccionario de los archivos por incidente**
| Columna | Qué significa |
|---|---|
| `fecha`, `anio`, `mes`, `dia_semana`, `hora` | Cuándo ocurrió |
| `clase_incidente` | Choque, Atropello, Caída de ocupante, Volcamiento, Incendio u Otro |
| `gravedad` | Solo daños, Con heridos o Con muertos |
| `lugar` | Diseño de la vía: Tramo de vía, Intersección, Glorieta, Puente, Ciclorruta, etc. |
| `comuna`, `barrio` | Dónde ocurrió ("Sin información" si no se georreferenció) |
| `hubo_muertos` | SI si la gravedad es "Con muertos" |

**Fuente:** MEData – Alcaldía de Medellín, Secretaría de Movilidad, "Incidentes viales" (`medata.app.medellin.gov.co`), descargado el 4 de diciembre de 2026. Se unificaron nombres repetidos (por ejemplo "Caida Ocupante" y "Caída de Ocupante") y se corrigieron tildes.

## Prompts para Claude (cópialos y ajústalos)
1. `Te adjunto datos de incidentes de tránsito de Medellín. Explícame cada columna y cómo puedo calcular qué porcentaje de incidentes tiene muertos según la clase de incidente.`
2. `Quiero construir un modelo sencillo que diga qué tan probable es que un incidente tenga muertos según la clase, la hora y el lugar. Guíame paso a paso en [Google Sheets / Python].`
3. `Revisa mi conclusión: "[escribe tu conclusión]". ¿Está respaldada por los datos? ¿Qué me falta verificar?`

## ✅ Cifra para verificar con tus propias manos
**En 2019, ¿cuántos incidentes tuvieron `hubo_muertos = SI`?** (Pista: `vias_incidentes_2019.csv` y un filtro o `CONTAR.SI`.)

## Ideas de modelo por ruta
- 🌱 **Semilla:** tabla dinámica con el % de incidentes con muertos por clase y por franja horaria. Esa tabla es un "modelo de riesgo" (semáforo). Extra: línea de tendencia de los incidentes con muertos por mes.
- 🌿 **Brote:** regresión logística o árbol de decisión que estima la probabilidad de muertos según clase, hora, día y lugar.
- 🌳 **Árbol:** compara dos modelos con la métrica AUC y explica por qué la exactitud (accuracy) engaña cuando solo el 0,5 % de los casos tiene muertos.
