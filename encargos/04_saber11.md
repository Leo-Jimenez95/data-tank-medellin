# Encargo 4 · La brecha en el Saber 11 🎓

## El encargo
La Secretaría de Educación quiere entender qué tanto del puntaje del Saber 11 se explica por el **entorno** del estudiante (estrato, educación de los padres, internet en casa, jornada del colegio) y no solo por su esfuerzo. Así puede decidir dónde poner apoyo extra.

**Pregunta del equipo:** ¿qué factores del entorno predicen mejor el puntaje global del Saber 11 en Medellín?

## La historia que impacta
- En 2022, en Medellín, un estudiante de **estrato 1** sacó en promedio **234,5** puntos y uno de **estrato 5** sacó **295**: **60 puntos** de diferencia.
- Cuando la mamá tiene **posgrado**, el promedio es **309**; cuando no tiene **ninguna** educación, es **207,6**: más de **100 puntos** de brecha.
- Quienes tienen **internet en casa** sacaron en promedio **31,7 puntos más** (255,9 frente a 224,2).
- Por cada estrato que sube, el puntaje promedio sube unos **14 puntos**.

## Los datos (`datos/saber11/`)
| Archivo | Filas | Para qué ruta |
|---|---|---|
| `saber11_medellin_2022_muestra10k.csv` | 10.000 (muestra al azar) | Semilla |
| `saber11_medellin_2022.csv` | 55.342 (todos los evaluados en colegios de Medellín, periodo 2022-2) | Brote, Árbol |

**Diccionario (columnas principales)**
| Columna | Qué significa |
|---|---|
| `cole_naturaleza` | OFICIAL (público) o NO OFICIAL (privado) |
| `cole_jornada` | Mañana, Tarde, Única, Completa, Noche o Sabatina |
| `cole_area_ubicacion`, `cole_genero`, `cole_caracter`, `cole_bilingue` | Características del colegio |
| `cole_nombre_establecimiento` | Nombre del colegio |
| `estu_genero`, `estu_edad` | Género y edad del estudiante (edad calculada a agosto de 2022) |
| `fami_estratovivienda` | Estrato de la vivienda |
| `fami_educacionmadre`, `fami_educacionpadre` | Máximo nivel educativo de la mamá y del papá |
| `fami_tieneinternet`, `fami_tienecomputador`, `fami_tieneautomovil`, `fami_tienelavadora` | Si el hogar tiene ese bien (Si / No) |
| `fami_personashogar`, `fami_cuartoshogar` | Tamaño del hogar |
| `punt_matematicas`, `punt_lectura_critica`, `punt_sociales_ciudadanas`, `punt_c_naturales`, `punt_ingles` | Puntaje de cada prueba (0 a 100) |
| `punt_global` | Puntaje global (0 a 500) |

Las celdas vacías son preguntas que el estudiante no respondió.

**Fuente:** ICFES, "Resultados únicos Saber 11" en datos.gov.co (conjunto `kgxf-xxbe`), filtrado a colegios de Medellín y periodo 20224. Descargado el 4 de diciembre de 2026. Los datos son anónimos; se quitó la fecha de nacimiento y se dejó solo la edad.

## Prompts para Claude (cópialos y ajústalos)
1. `Te adjunto resultados del Saber 11 de Medellín. Explícame las columnas y sugiéreme cómo comparar el puntaje global entre estratos.`
2. `Quiero un modelo sencillo que prediga el puntaje global con variables del entorno. Guíame paso a paso en [Google Sheets / Python].`
3. `Revisa mi conclusión: "[escribe tu conclusión]". ¿Está respaldada por los datos? ¿Confundo correlación con causalidad?`

## ✅ Cifra para verificar con tus propias manos
**¿Cuál es el puntaje global promedio de los estudiantes de estrato 1 en tu archivo?** (Pista: `PROMEDIO.SI`.)

## Ideas de modelo por ruta
- 🌱 **Semilla:** convierte el estrato en número, haz un gráfico de dispersión estrato vs. puntaje con línea de tendencia y usa la ecuación para predecir.
- 🌿 **Brote:** regresión lineal del puntaje global con estrato, educación de la madre, internet, computador y jornada.
- 🌳 **Árbol:** compara regresión lineal y árbol de decisión, e identifica qué variables pesan más. Discute por qué esto **no** prueba causa y efecto.
