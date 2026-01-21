# Información del Alumno

## Datos Personales
- **Nombre completo:** Alan Joel Cruz Ortega
- **Matrícula:** 3063734
- **Carrera:** Ingenieria en Desarrollo de Software
- **Semestre:** 7mo

## Datos de la Materia
- **Nombre de la asignatura:** Diseño de aplicaciones Web
- **Nombre del profesor:** Cristopher Gerardo Gaytán Díaz

## Descripción
**Markdown** es un lenguaje de marcado ligero que se utiliza para dar formato a textos de manera sencilla mediante el uso de símbolos del teclado. Es ampliamente usado para crear documentación técnica, archivos README, y contenido en la web debido a su facilidad de lectura y conversión a HTML.

## Opciones de Etiquetado en Markdown

### Títulos y Subtítulos
Sirven para organizar el contenido en secciones jerárquicas. Se utilizan símbolos de gato (`#`) para definirlos. Un `#` representa el título principal (H1), `##` un subtítulo (H2), y así sucesivamente hasta nivel 6.

### Texto en Negritas y Cursivas
Utilizados para dar énfasis al texto.
- **Negritas**: Resaltan palabras o frases importantes. Se crean encerrando el texto entre dos asteriscos (`**`) o dos guiones bajos (`__`).
- *Cursivas*: Dan un énfasis más sutil. Se crean encerrando el texto entre un solo asterisco (`*`) o un guión bajo (`_`).

### Listas Ordenadas y No Ordenadas
Permiten listar elementos de manera estructurada.
- **Listas no ordenadas**: Ideales para elementos sin un orden específico. Se usan guiones (`-`), asteriscos (`*`) o signos de suma (`+`).
- **Listas ordenadas**: Se usan para secuencias o pasos. Se escriben con un número seguido de un punto (ej. `1.`, `2.`).

### Enlaces
Permiten conectar el documento con recursos externos o secciones internas. Se escriben colocando el texto visible entre corchetes `[]` seguido de la URL entre paréntesis `()`.

### Imágenes
Se utilizan para incrustar contenido visual en el documento. La sintaxis es muy similar a la de los enlaces, pero se añade un signo de exclamación `!` al principio: `![Texto alternativo](URL de la imagen)`.

### Bloques de Código
Esenciales para mostrar código fuente sin que el procesador Markdown intente formatearlo.
- **En línea**: Se usan comillas invertidas simples (`` ` ``) para resaltar pequeños fragmentos dentro de un párrafo.
- **Bloque multilínea**: Se usan tres comillas invertidas (```) antes y después del bloque de código. A menudo se puede especificar el lenguaje para el resaltado de sintaxis.

## Comandos de Git

### Ver el estado del repositorio local
- `git status`: Muestra el estado actual del directorio de trabajo y del área de preparación (staging area). Permite ver qué archivos han sido modificados, cuáles están listos para ser confirmados y cuáles no están siendo rastreados.

### Agregar archivos al Stage
Antes de confirmar los cambios, es necesario agregarlos al área de preparación.
- **Archivos individuales**: `git add <nombre_del_archivo>` agrega un archivo específico.
- **Todos los archivos**: `git add .` o `git add -A` agrega todos los archivos modificados y nuevos en el directorio actual y subdirectorios.

### Agregar comentarios a un commit
- `git commit -m "mensaje"`: Crea una confirmación (snapshot) de los cambios que están en el área de preparación. La opción `-m` permite escribir un mensaje breve descriptivo de los cambios realizados.

### Subir cambios al repositorio remoto
- `git push`: Envía las confirmaciones del repositorio local al repositorio remoto (por ejemplo, GitHub o GitLab), actualizando la rama remota con los cambios locales.

### Crear, listar, cambiar y eliminar ramas
Las ramas permiten trabajar en diferentes versiones del código simultáneamente.
- **Crear rama**: `git branch <nombre_rama>` crea una nueva rama.
- **Listar ramas**: `git branch` muestra todas las ramas locales.
- **Cambiar de rama**: `git checkout <nombre_rama>` o `git switch <nombre_rama>` permite moverse a otra rama.
- **Crear y cambiar**: `git checkout -b <nombre_rama>` crea una rama y se mueve a ella en un solo paso.
- **Eliminar rama**: `git branch -d <nombre_rama>` borra una rama (si ya ha sido fusionada).

### Regresar el repositorio a un commit específico (rollback)
- `git reset --hard <hash_del_commit>`: Mueve la rama actual al commit especificado y actualiza el directorio de trabajo para coincidir exactamente con ese commit, descartando todos los cambios posteriores. Es útil para deshacer cambios drásticamente.
- `git revert <hash_del_commit>`: Crea un *nuevo* commit que deshace los cambios introducidos por un commit anterior, sin alterar el historial existente (más seguro para trabajo colaborativo).
