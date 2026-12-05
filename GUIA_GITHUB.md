# 🐙 Guía rápida de GitHub · Data Tank

Todo se hace desde el navegador. No hay que instalar nada.

## Palabras clave
| Palabra | Qué es |
|---|---|
| **Repositorio (repo)** | Una carpeta de proyecto en internet que guarda el historial de todos los cambios |
| **Commit** | Una "foto" de un cambio, con un mensaje que dice qué hiciste |
| **README.md** | La portada del repo. Se escribe en **Markdown** (texto con `#` para títulos y `**` para negrita) |
| **Colaborador** | Persona con permiso para hacer commits en el repo |
| **Fork** | Una copia de un repo en tu propia cuenta |
| **Issue** | Un comentario o sugerencia formal sobre un repo |

## 1. Crear tu cuenta (individual)
1. Entra a [github.com/signup](https://github.com/signup).
2. Escribe tu correo, una contraseña y un **nombre de usuario** (será tu dirección: `github.com/tu-usuario`). Elige uno profesional.
3. Confirma el código que llega a tu correo.

## 2. Tu repo de perfil, desde cero (individual) · Hito 0
1. Arriba a la derecha: **+ › New repository**.
2. En **Repository name** escribe **exactamente tu nombre de usuario**. GitHub te dirá que es un repo especial ✨.
3. Marca **Public** y **Add a README file** › **Create repository**.
4. Abre el README › lápiz ✏️ › pega la bio que escribiste con Claude.
   *Prompt sugerido:* `Escríbeme una bio corta en Markdown para mi perfil de GitHub. Soy [nombre], estudio análisis de datos en EstudIA y me interesa [tema]. Usa un título, 3 viñetas y emojis con moderación.`
5. Botón verde **Commit changes** › mensaje: `Mi primer commit` › **Commit changes**. 🎉

## 3. El repo del equipo (lo hace el Capitán)
1. Abre el repo plantilla de la profe (QR en el tablero) › botón verde **Use this template › Create a new repository**.
2. **Owner:** tu cuenta · **Repository name:** el nombre de tu startup (sin espacios, con guiones) · **Public** › **Create repository**.
3. **Settings › Collaborators › Add people** › escribe el usuario de cada compañero.
4. Cada compañero acepta la invitación que le llega al correo (o en [github.com/notifications](https://github.com/notifications)).

## 4. Subir archivos (todos)
1. Entra a la carpeta `modelo/` › **Add file › Upload files**.
2. Arrastra tu archivo (hoja de Excel, imagen PNG o notebook).
3. Escribe un mensaje claro, por ejemplo `Agrego gráfico del PM2.5 por mes` › **Commit changes**.

## 5. Guardar un notebook de Colab en GitHub
En Colab: **Archivo › Guardar una copia en GitHub** › autoriza la primera vez › elige el repo del equipo › en la ruta escribe `modelo/nombre.ipynb` › **Aceptar**.

## 6. Cierre: llévate el proyecto (todos)
1. En el repo del equipo: botón **Fork** (arriba a la derecha) › **Create fork**. Ahora está en tu cuenta.
2. En tu perfil (`github.com/tu-usuario`) › **Customize your pins** › marca el fork › **Save pins**.

## 7. Dejar un Issue (reto Árbol)
En el repo de otro equipo › pestaña **Issues › New issue** › título corto › tu sugerencia "Te propongo…" › **Submit new issue**.
