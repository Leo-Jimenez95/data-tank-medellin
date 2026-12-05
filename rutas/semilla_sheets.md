# 🌱 Ruta Semilla · Tu primer modelo sin código (Google Sheets)

Esta ruta es para quien nunca ha programado. Vas a construir un modelo real con una hoja de cálculo y Claude como copiloto.

> 🤖 **Si te pierdes en cualquier paso**, pregúntale a Claude: *"Estoy en Google Sheets y quiero [lo que quieres hacer]. Explícame paso a paso, con los nombres de los menús en español."*

---

## Antes de empezar (5 minutos, todos los encargos)

1. **Descarga tu archivo de datos.** En el repo de tu equipo entra a `datos/` › la carpeta de tu encargo › el archivo › botón **Download raw file** (ícono de flecha hacia abajo, arriba a la derecha).
2. **Abre una hoja nueva:** entra a [sheets.new](https://sheets.new).
3. **⚠️ Paso clave, evita el error más común:** ve a **Archivo › Configuración › Configuración regional** y elige **Estados Unidos**. Guarda.
   *¿Por qué?* Los datos usan punto decimal (18.5). Si tu hoja está en Colombia, Sheets leerá los decimales como texto y nada funcionará. Con esta configuración las fórmulas se separan con **coma** ( , ).
4. **Importa el archivo:** **Archivo › Importar › Subir** › arrastra el CSV › **Reemplazar hoja actual** › **Importar datos**.
5. **Congela la primera fila** para no perder los títulos: **Ver › Inmovilizar › 1 fila**.

Al final de cada encargo vas a **descargar tu hoja** (**Archivo › Descargar › Microsoft Excel**) y una **imagen de tu gráfico** (en el gráfico: tres puntos › **Descargar › PNG**) para subirlas a la carpeta `modelo/` del repo.

---

## 🌫️ Encargo 1 · Aire · Archivo: `aire_pm25_diario.csv`

**Tu modelo:** "El PM2.5 de mañana se parece al de hoy". Lo vas a medir con una línea de tendencia.

1. **Verifica la cifra.** En una celda vacía escribe `=CONTAR.SI(N:N,"SI")`. Debe darte el número de días-estación que superaron la norma.
2. **Crea una hoja nueva** (botón **+** abajo a la izquierda) y llámala `modelo`.
3. En la celda **A1** de `modelo` escribe:
   `=QUERY(Hoja1!A:N,"select A, L where F = 'CEN-TRAF' order by A",1)`
   Esto trae la fecha y el PM2.5 de la **Estación Tráfico Centro**, la más contaminada. *(✏️ Puedes cambiar `CEN-TRAF` por otra estación: mira los códigos en la columna F.)*
4. En **C1** escribe `pm25_ayer`. En **C3** escribe `=B2` y arrastra la fórmula hasta el final. Ahora cada fila tiene el PM2.5 de hoy (B) y el de ayer (C).
5. **Haz el gráfico:** selecciona las columnas B y C desde la fila 3 › **Insertar › Gráfico** › tipo **Gráfico de dispersión**. En el editor, pon `pm25_ayer` (C) en el **eje X** y el PM2.5 de hoy (B) como **serie**.
6. **Agrega el modelo:** en el editor › **Personalizar › Serie** › marca **Línea de tendencia** › en **Etiqueta** elige **Usar ecuación** › marca **Mostrar R²**.
7. **Lee tu modelo.** Verás algo como `y = 0,80x + 5,3`. Se lee: *PM2.5 de mañana ≈ 5,3 + 0,80 × PM2.5 de hoy*. El **R²** (≈ 0,65) dice qué tan bien la línea explica los datos (1 sería perfecto).
8. **Predice:** si hoy hay 45 µg/m³, escribe `=5.3+0.80*45`. ¿Supera la norma de 37?

---

## 🚇 Encargo 2 · Metro · Archivo: `metro_pasajeros_mensual.csv`

**Tu modelo:** la tendencia de 2011 a 2019 te dice cuántos pasajeros "deberían" haber viajado en 2020.

1. **Tabla dinámica:** selecciona todo (clic en la esquina superior izquierda) › **Insertar › Tabla dinámica** › **Hoja nueva**.
   - **Filas:** `anio` · **Valores:** `pasajeros` (resumir por **SUM**) · **Filtros:** `linea` › deja solo **Línea A**.
2. **Verifica la cifra:** el total de 2019 debe ser **165.708.995** pasajeros.
3. **Copia los totales** de 2011 a 2019 a una hoja nueva: años en **A2:A10** y totales en **B2:B10**. En **A11** escribe `2020`.
4. **Tu modelo:** en **C11** escribe `=TENDENCIA(B2:B10,A2:A10,A11)`. Ese es el número de pasajeros esperado en 2020 si no hubiera pasado nada.
5. **Compara:** en **D11** escribe el total real de 2020 (de la tabla dinámica). En **E11**: `=C11-D11`. ¡Esos son los pasajeros perdidos!
6. **Gráfico:** selecciona A1:B10 › **Insertar › Gráfico › Columnas**. Agrega la línea de tendencia en **Personalizar › Serie**.
7. **Extra:** haz otra tabla dinámica con **Filas:** `mes`, **Columnas:** `anio` y el filtro de 2019 y 2020. Calcula el % de cambio de cada mes: `=(2020-2019)/2019`. ¿Qué mes fue el peor?

---

## 🚦 Encargo 3 · Vías · Archivo: `vias_incidentes_2019.csv`

**Tu modelo:** un **semáforo de riesgo**: la probabilidad de que haya muertos según la clase de incidente y la franja del día.

1. **Verifica la cifra:** `=CONTAR.SI(K:K,"SI")` te dice cuántos incidentes de 2019 tuvieron muertos.
2. **Crea dos columnas nuevas:**
   - En **L1** escribe `muertos`, y en **L2**: `=SI(K2="SI",1,0)`. Arrastra hasta el final (doble clic en el cuadrito de la esquina de la celda).
   - En **M1** escribe `franja`, y en **M2**:
     `=SI(E2<6,"1 Madrugada",SI(E2<12,"2 Mañana",SI(E2<18,"3 Tarde","4 Noche")))`. Arrastra.
3. **Tabla dinámica** en hoja nueva: **Filas:** `clase_incidente` · **Columnas:** `franja` · **Valores:** `muertos` resumido por **AVERAGE**.
4. Dale formato de porcentaje (**Formato › Número › Porcentaje**). Ese promedio es la **probabilidad** de que haya muertos.
5. **Haz el semáforo:** selecciona los valores › **Formato › Formato condicional › Escala de colores** (verde = bajo, rojo = alto).
6. **Lee tu modelo:** ¿qué combinación de clase y franja es la más peligrosa?
7. ⚠️ **Ojo con las muestras pequeñas:** mira cuántos casos hay en cada celda (cambia AVERAGE por COUNTA). Un % alto con 10 casos no es tan confiable como uno con 4.000.

---

## 🎓 Encargo 4 · Saber 11 · Archivo: `saber11_medellin_2022_muestra10k.csv`

**Tu modelo:** una línea que predice el puntaje global según el estrato.

1. **Verifica la cifra:** `=PROMEDIO.SI(K:K,"Estrato 1",Z:Z)` te da el puntaje promedio del estrato 1.
2. **Convierte el estrato en número:** en **AA1** escribe `estrato_num`. En **AA2**: `=SI.ERROR(VALOR(DERECHA(K2,1)),"")`. Arrastra hasta el final. ("Sin Estrato" queda vacío.)
3. **Tabla dinámica:** **Filas:** `fami_estratovivienda` · **Valores:** `punt_global` resumido por **AVERAGE**. Haz un gráfico de columnas: esa es la brecha.
4. **Tu modelo:** selecciona las columnas **AA** y **Z** › **Insertar › Gráfico › Dispersión** (eje X = `estrato_num`, serie = `punt_global`). Agrega **Línea de tendencia** con **ecuación** y **R²**.
5. **Lee tu modelo:** verás algo como `y = 14x + 218`. Cada estrato que sube suma unos 14 puntos. El R² es bajo (≈ 0,08): el estrato **solo explica una parte pequeña**. ¿Qué más influirá?
6. **Predice:** ¿qué puntaje esperarías en estrato 3? `=218+14*3`.
7. **Reflexiona:** ¿esto significa que el estrato *causa* el puntaje? Pregúntenle a Claude por la diferencia entre correlación y causalidad.

---

## Errores comunes (y cómo salir)
| Lo que pasa | Por qué | Solución |
|---|---|---|
| Las fórmulas dan `#ERROR!` o los números salen como texto | La configuración regional usa coma decimal | Archivo › Configuración › Configuración regional › Estados Unidos |
| `#NAME?` en una fórmula | La hoja está en inglés | Usa el nombre en inglés: COUNTIF, AVERAGEIF, TREND, IF, IFERROR, VALUE, RIGHT |
| La línea de tendencia no aparece | El gráfico no es de dispersión o el eje X tiene texto | Cambia el tipo de gráfico y revisa que la columna X sea numérica |
| La tabla dinámica suma en vez de promediar | Sheets usa SUM por defecto | En **Valores › Resumir por** elige AVERAGE |
