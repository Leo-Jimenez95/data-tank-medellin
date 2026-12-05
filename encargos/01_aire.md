# Encargo 1 · El aire que respiramos 🌫️

## El encargo
El Área Metropolitana necesita anticipar los días en que el aire del Valle de Aburrá será dañino, para avisar a tiempo a colegios, hospitales y deportistas.

**Pregunta del equipo:** ¿podemos predecir cuánto PM2.5 habrá mañana (y si superará la norma) a partir de lo que sabemos hoy?

## La historia que impacta
- Entre julio de 2023 y julio de 2024 hubo **180 días-estación** en los que el PM2.5 promedio superó la norma diaria colombiana de **37 µg/m³**.
- **Marzo de 2024** fue el peor mes: el promedio del valle llegó a **30,8 µg/m³**, el doble de un mes normal (unos 15 µg/m³).
- El peor día fue el **6 de marzo de 2024** en la **Estación Tráfico Centro: 58,4 µg/m³**.
- El aire empeora en la mañana: el pico es entre las **8 y las 10 a. m.**

> **¿Qué es el PM2.5?** Partículas tan pequeñas (2,5 micras, unas 30 veces más delgadas que un pelo) que entran a los pulmones y a la sangre. Vienen sobre todo de los vehículos y la industria.

## Los datos (`datos/aire/`)
| Archivo | Filas | Para qué ruta |
|---|---|---|
| `aire_pm25_diario.csv` | 5.832 (un día por estación) | Semilla, Brote, Árbol |
| `aire_pm25_horario.csv` | 135.344 (una hora por estación) | Brote, Árbol |
| `estaciones.csv` | 21 | Todas (mapa) |

**Diccionario de `aire_pm25_diario.csv`**
| Columna | Qué significa |
|---|---|
| `fecha` | Día de la medición (AAAA-MM-DD) |
| `anio`, `mes` | Año y mes (1 = enero) |
| `dia_semana`, `es_fin_de_semana` | Día de la semana y si es sábado o domingo |
| `estacion_codigo`, `estacion`, `municipio` | Estación de monitoreo y dónde queda |
| `latitud`, `longitud` | Ubicación de la estación |
| `horas_medidas` | Cuántas horas válidas tuvo ese día (solo se dejan días con 18 o más) |
| `pm25_promedio_dia` | Promedio de PM2.5 del día, en µg/m³ |
| `categoria_ica` | Índice de calidad del aire: Buena, Aceptable, Dañina para grupos sensibles, Dañina para la salud |
| `supera_norma_37` | SI si el promedio del día pasó de 37 µg/m³ |

**Fuente:** SIATA – Sistema de Alerta Temprana de Medellín y el Valle de Aburrá (red de calidad del aire del Área Metropolitana), archivo público `https://siata.gov.co/EntregaData1/Datos_SIATA_Aire_pm25.json`, descargado el 4 de diciembre de 2026. Solo se usaron datos marcados como válidos por el SIATA.

## Prompts para Claude (cópialos y ajústalos)
1. `Te adjunto un archivo de calidad del aire del Valle de Aburrá. Explícame qué significa cada columna como si yo nunca hubiera visto un dataset, y dime 3 preguntas interesantes que podría responder con él.`
2. `Quiero predecir el PM2.5 de mañana usando el PM2.5 de hoy. Explícame paso a paso cómo hacerlo en [Google Sheets / Python], sin saltarte nada.`
3. `Revisa mi conclusión: "[escribe tu conclusión]". ¿Está respaldada por los datos? ¿Qué me falta verificar?`

## ✅ Cifra para verificar con tus propias manos
Claude te puede decir muchas cosas. Comprueba tú esta: **¿cuántas filas de `aire_pm25_diario.csv` tienen `supera_norma_37 = SI`?** (Pista: filtro o `CONTAR.SI`.)

## Ideas de modelo por ruta
- 🌱 **Semilla:** gráfico de dispersión "PM2.5 de ayer" vs "PM2.5 de hoy" con línea de tendencia. La ecuación de la línea es tu modelo.
- 🌿 **Brote:** regresión lineal que predice el PM2.5 de mañana con el de hoy, el mes y el día de la semana.
- 🌳 **Árbol:** clasificador que predice si mañana se superará la norma de 37 µg/m³, comparando dos modelos.
