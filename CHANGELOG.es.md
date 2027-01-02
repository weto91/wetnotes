# Qué hay de nuevo

[English](CHANGELOG.md)

## 0.8.0

### Servidores de lenguaje

- Go, PHP y Bash van incluidos, sin instalar nada: sugerencias, ayuda, errores, ir a la definición, usos y renombrar.
- Go comprueba los tipos, importa lo que falta y da formato. Bash también da formato. PHP dice dónde falta un punto y coma.

### Arreglos

- Con la palabra ya escrita entera, Intro salta de línea en vez de aceptar la sugerencia.
- Todos los iconos enseñan su descripción al dejar el ratón encima. En Windows, muchos no lo hacían.
- Con la ventana estrecha, los botones de minimizar, maximizar y cerrar siguen a la vista.

## 0.7.0

### Buscador

- Se mueve cogiéndolo por su cabecera, también fuera de WetNotes, en su propia ventana. Se queda donde lo dejes.
- Con doble clic en la cabecera vuelve a su sitio.

### Plugins

- Al apagar y encender Git, el plugin antiguo de pull requests ya no sale dos veces.

## 0.6.0

### Mapa del documento

- Lo que buscas y las palabras marcadas se ven en color, también en el mapa.

### Asistente de IA

- Pídele en el chat que cambie el archivo: te enseña los cambios y los aplica solo si aceptas.
- Responde siempre en el idioma en que le escribes.
- Las instrucciones que lee el modelo se pueden editar.
- La lista de modelos se ve entera y se filtra al escribir. Si un modelo falla, se ve el motivo que da el servicio.

### Git

- Los pull requests de GitHub están en el panel de Git. El plugin aparte ya no hace falta.

### Servidores remotos

- Con «.» y «..» se recorren las carpetas, y se puede ir a una ruta.
- Tus servidores de weterm salen en la lista y se abren en su explorador.

### Tareas

- Añade una línea o una selección con el botón derecho o desde el panel, y quítalas, sin tocar el documento.

## 0.5.0

### En inglés y en español

- WetNotes usa el idioma de Windows. Se cambia en Preferencias › Aspecto.
- Los plugins también están en los dos idiomas.

### Microsoft Store

- WetNotes está preparado para instalarse desde la Store.

## 0.4.1

### Nuevo icono

- La W de WetNotes, con el boli que la escribe. Se ve igual de grande que los demás en el menú del botón derecho.

### Licencia

- WetNotes tiene licencia: MIT con autoría a la vista, la misma que weterm.
- La lista de licencias de los componentes incluye también las gramáticas que colorean el código.

## 0.4.0

### No se pierde nada

- Lo que escribes mientras se guarda un archivo ya no se da por guardado.
- El hexadecimal y el comparador preguntan antes de cerrarse con cambios, se cierren como se cierren.
- Lo último que escribes en el editor visual entra siempre al guardar.
- Si «Guardar como» falla, la pestaña se queda con su archivo de antes.

### Más seguro

- Antes de ejecutar algo que venga en una carpeta (su ESLint, su configuración de Git…), WetNotes pregunta si confías en ella.
- Los plugins en Lua ya no pueden traer programas ni estilos, que se saltaban su aislamiento.
- El cliente de APIs no deja en el archivo de ajustes las claves de cabeceras, parámetros y formularios, y saca las que hubiera.
- Los enlaces de la ayuda del código y de la vista previa se abren en el navegador.

### Más fiable

- El comparador sigue los cambios del documento mientras lo tienes delante.
- Docker y Kubernetes, Notas y Pull requests enseñan siempre lo último que has pedido.
- La consola del depurador ya no rompe letras con tilde.
- Los arreglos de los analizadores y de ortografía salen también en «Arreglos rápidos».

### Nuevo icono

- Una hoja con algo tecleado y algo escrito a mano, de la familia de weterm.

### Plugins

- Antes de publicar una versión se comprueba que sirve a los plugins que ya tienes.

## 0.3.0

### Temas

- Los mismos que weterm: Clásico, Nieve, Niebla, Neón, Lavanda, Ocaso, Tierra, Océano y Bosque, o el que toque según el sistema.
- El personalizado sale de cinco colores. Una paleta copiada en weterm vale aquí.

### Plugins nuevos

- Mermaid, SVG, Árbol JSON, Tabla CSV, Hexadecimal, Decodificador y Convertir formatos.
- Pull requests, Servidores remotos (SFTP, FTP y S3), Docker y Kubernetes, y Cliente de APIs.
- Lenguajes, Más gramáticas y Depurador.
- Asistente de IA, Ortografía y Notas.
- Git: grafo con ramas que se arrastran, comparar dos commits, buscar por autor, archivo o código, y reordenar commits.

### Gestor de plugins

- Cada plugin enseña capturas de cómo funciona.
- Los plugins pueden añadir vistas, formateadores, lenguajes y formas de abrir archivos.

### Más claro

- Los archivos binarios ya no se abren como texto sin avisar.
- Lo que habla con la red va en un programa aparte, que solo se descarga si un plugin lo necesita.

## 0.2.0

### Editor

- Paleta de comandos, e Ir a cualquier cosa: archivos, funciones, líneas y texto.
- Tree-sitter: colores más precisos y selección de la función, la clase o el contenido de las llaves.
- Marcar líneas con una expresión regular para copiarlas, invertirlas o borrarlas en bloque.
- Macros que también graban búsquedas y reemplazos.
- Marcas de colores para seguir palabras e identificadores.
- Comparador de archivos con el motor de VS Code.
- Sugerencias inteligentes para JavaScript, TypeScript, Python, HTML, CSS y JSON.

### Plugins

- Gestor para buscar, instalar varios, actualizar o instalar desde un ZIP.
- Git, Tareas, Registros, Contador de palabras, Insertar y Tablas.

### Ajustes

- Pantalla de preferencias con buscador y editor de atajos.
- Todo en un archivo junto al programa, que se exporta e importa.
- «Editar con WetNotes» en el botón derecho de Windows.

## 0.1.0

### Primera versión

- Las pestañas vuelven al abrir, también lo que no se había guardado.
- Grupos de pestañas y archivo para recuperarlas.
- Los lenguajes de Notepad++, con detección automática.
- Edición de varias líneas a la vez, herramientas de líneas, hashes y codificaciones.
- Vista previa de Markdown y HTML, y editor visual.
