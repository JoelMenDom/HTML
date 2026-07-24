## 📌 Sobre el Repositorio
Repositorio personal para mejorar en HTML, documentación hecha con IA (Claude.ai) para guiarme.

---

Contiene ejercicios desde lo más básico hasta lo más complejo con proyecto final.

---

Listo para usarse en cualquier momento

# 🗂️ SECTOR 1 — Desarrollo Web
## Bloque A: HTML — Estructura del contenido

> Este bloque cubre los temas 1 a 12 del Sector 1. HTML **no es un lenguaje de programación**: no tiene variables, ni bucles, ni condicionales propias. Es un **lenguaje de marcado**: su trabajo es decirle al navegador "esto es un título", "esto es una lista", "esto es un enlace". Por eso es el punto de partida ideal: no hay lógica que aprender todavía, solo aprender a "etiquetar" contenido correctamente. Esa base es imprescindible antes de CSS (que da estilo a esas etiquetas) y JavaScript (que las hace interactivas).

---

## Tema 1: Introducción a la web y primer documento HTML

### 🎯 Qué es y para qué sirve
HTML (**HyperText Markup Language**, "lenguaje de marcado de hipertexto") es el lenguaje que usan todos los navegadores (Chrome, Firefox, Safari...) para saber qué contenido mostrar y cómo está organizado. Cuando visitas una web, ocurre esto:

1. Tu navegador (el **cliente**) pide un documento a un **servidor** (un ordenador remoto que aloja la web).
2. El servidor responde enviando un archivo de texto con extensión `.html`.
3. El navegador **interpreta** (parsea) ese texto, entiende las etiquetas y **renderiza** (dibuja) el resultado visual en pantalla.

Es importante entender que el HTML que escribes **no se ejecuta** como un programa: se **interpreta y se transforma en una estructura visual**. Por eso a HTML no se le llama "programar", sino "maquetar" o "marcar".

### 🤔 Por qué es importante aprenderlo
Todo lo que ves en cualquier página web —texto, imágenes, formularios, botones— está construido sobre HTML. CSS y JavaScript se apoyan siempre en una estructura HTML previa: sin HTML no hay nada que estilizar ni nada con lo que interactuar. Además, un HTML bien estructurado (semántico) mejora la accesibilidad (personas con lectores de pantalla) y el posicionamiento en buscadores (SEO), temas que veremos más adelante en este mismo bloque.

### 🔧 Cómo se usa: la estructura mínima de un documento
Todo documento HTML válido empieza con esta plantilla base:

```html
<!DOCTYPE html>
<!-- Le dice al navegador que use el estándar HTML5 para interpretar el documento.
     Sin esta línea, algunos navegadores antiguos podrían activar el "modo quirks",
     que interpreta el HTML de forma menos predecible. Siempre va en la primera línea. -->

<html lang="es">
<!-- <html> es la etiqueta raíz: TODO el contenido de la página va dentro de ella.
     El atributo lang="es" indica el idioma principal del documento.
     Sirve para que los lectores de pantalla usen la pronunciación correcta
     y para que los traductores automáticos detecten el idioma. -->

  <head>
    <!-- <head> contiene información SOBRE la página (metadatos), no contenido visible.
         Aquí van: la codificación de caracteres, el título de la pestaña, enlaces
         a hojas de estilo CSS, y configuración para dispositivos móviles. -->

    <meta charset="UTF-8">
    <!-- Define la codificación de caracteres como UTF-8, que soporta prácticamente
         todos los caracteres del mundo (tildes, ñ, emojis, símbolos...).
         Sin esto, letras como "á" o "ñ" podrían verse como símbolos extraños. -->

    <title>Mi primera página web</title>
    <!-- El texto que aparece en la pestaña del navegador y en resultados de Google.
         Cada página debería tener un <title> único y descriptivo. -->
  </head>

  <body>
    <!-- <body> contiene TODO el contenido que SÍ se ve en pantalla:
         texto, imágenes, botones, formularios, etc. -->

    <h1>¡Hola, mundo!</h1>
    <!-- <h1> es un encabezado de primer nivel: el título principal de la página. -->

    <p>Este es mi primer documento HTML.</p>
    <!-- <p> define un párrafo de texto normal. -->

  </body>
</html>
<!-- Se cierra la etiqueta raíz, indicando el final del documento. -->
```

**Puntos clave sobre la sintaxis de HTML:**
- Casi todas las etiquetas van en pares: `<etiqueta>contenido</etiqueta>`. La barra `/` en la etiqueta de cierre es obligatoria.
- Algunas etiquetas son "de un solo uso" (no envuelven contenido) y no necesitan cierre, como `<meta>` o `<br>`.
- Las etiquetas pueden **anidarse** unas dentro de otras, pero deben cerrarse en el orden inverso al que se abrieron (si abres `<p><strong>`, debes cerrar `</strong></p>`, nunca al revés).
- Los **atributos** (como `lang="es"` o `charset="UTF-8"`) van dentro de la etiqueta de apertura y aportan información adicional sobre ese elemento.

### 💻 Ejemplo práctico comentado
```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8">
    <title>Ficha de presentación</title>
  </head>
  <body>
    <h1>Ana García</h1>            <!-- Título principal: mi nombre -->
    <p>Estudiante de desarrollo web.</p>  <!-- Un párrafo descriptivo -->
  </body>
</html>
```

### 📝 Ejercicios

**🟢 Fácil**
1. Crea un archivo `index.html` con la estructura mínima obligatoria (doctype, html, head con charset y title, body) y añade un `<h1>` con tu nombre.

**🟡 Medio**
2. Añade al `<body>` un `<h1>` con tu nombre, un `<p>` explicando en 2-3 frases quién eres, y otro `<p>` con tu ciudad. Cambia el `<title>` para que muestre "Portfolio de [tu nombre]".

**🔴 Difícil**
3. Crea un documento con `lang="en"` en vez de `"es"` y, dentro del `<body>`, escribe una breve biografía en inglés usando al menos 3 párrafos `<p>` distintos. Añade un comentario HTML (`<!-- -->`) antes de cada párrafo explicando qué información contiene.

---

## Tema 2: Estructura básica de un documento (profundizando)

### 🎯 Qué es y para qué sirve
Ya viste la plantilla mínima; ahora toca entender **a fondo** qué puede (y suele) ir dentro de `<head>`, y cómo se comentan documentos HTML para dejar anotaciones que el navegador ignora pero que ayudan a cualquier persona (incluido tú en el futuro) a entender el código.

### 🤔 Por qué es importante
Un `<head>` mal configurado provoca problemas reales: acentos rotos, la web se ve mal en el móvil, o buscadores que no entienden de qué trata tu página. Saber qué metaetiquetas existen y para qué sirve cada una evita esos problemas desde el primer día.

### 🔧 Cómo se usa
Dentro de `<head>` es habitual encontrar:
- `<meta charset="UTF-8">` → codificación de caracteres (ya visto).
- `<meta name="viewport" content="width=device-width, initial-scale=1.0">` → indica al navegador móvil que use el ancho real del dispositivo y una escala inicial de 1 (sin zoom). **Sin esta línea, tu web se verá diminuta en móviles.**
- `<title>` → texto de la pestaña (ya visto).
- `<link rel="stylesheet" href="estilos.css">` → conecta una hoja de estilos CSS externa (lo veremos en detalle en el Bloque B).
- `<meta name="description" content="...">` → resumen que Google puede mostrar en los resultados de búsqueda.

Los **comentarios** en HTML se escriben así: `<!-- esto es un comentario -->`. El navegador los ignora por completo; solo son visibles en el código fuente. Se usan para explicar decisiones, desactivar temporalmente una parte del código, o dejar notas para otros desarrolladores.

### 💻 Ejemplo práctico comentado
```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8">
    <!-- El viewport es CLAVE para que la web se vea bien en móviles -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Página de práctica del curso de HTML.">
    <title>Práctica - Estructura HTML</title>
    <!-- Aquí en el futuro conectaremos un archivo CSS -->
    <!-- <link rel="stylesheet" href="estilos.css"> -->
  </head>
  <body>
    <h1>Practicando la cabecera del documento</h1>
  </body>
</html>
```

### 📝 Ejercicios

**🟢 Fácil**
1. A tu documento del Tema 1, añádele la etiqueta `meta viewport` y una `meta description` describiendo el contenido de la página.

**🟡 Medio**
2. Añade tres comentarios HTML distintos en tu documento: uno antes del `<head>` explicando qué es la página, uno dentro del `<head>` explicando para qué sirve el viewport, y uno en el `<body>` señalando dónde empieza el contenido visible.

**🔴 Difícil**
3. Crea un documento HTML con TODO el `<head>` bien formado (charset, viewport, title, description) y, usando comentarios, "desactiva" (comenta) temporalmente un párrafo del `<body>` sin borrarlo, de forma que no se muestre en el navegador pero siga estando en el código.

---

## Tema 3: Texto y semántica

### 🎯 Qué es y para qué sirve
HTML ofrece etiquetas específicas para dar **significado** al texto, no solo apariencia. Esto es la base del "HTML semántico": elegir la etiqueta según lo que el contenido **es**, no según cómo se ve (el aspecto visual se controla luego con CSS).

### 🤔 Por qué es importante
Usar `<strong>` en vez de `<b>`, o `<em>` en vez de `<i>`, no es un capricho: `<strong>` y `<em>` comunican **importancia real** (un lector de pantalla las enfatiza al leerlas en voz alta), mientras que `<b>` e `<i>` son puramente visuales, sin significado. Elegir bien estas etiquetas mejora la accesibilidad y el SEO.

### 🔧 Cómo se usa
- `<h1>` a `<h6>`: encabezados, de mayor (`h1`) a menor (`h6`) importancia. **Debe existir un único `<h1>` por página** (el título principal), y los siguientes niveles se usan de forma jerárquica (no saltar de `h1` a `h4` sin razón).
- `<p>`: párrafo de texto.
- `<strong>`: texto de **importancia fuerte** (semánticamente, no solo negrita visual).
- `<em>`: texto con **énfasis** (semánticamente, no solo cursiva visual).
- `<br>`: salto de línea forzado dentro de un mismo párrafo (etiqueta sin cierre).
- `<hr>`: línea horizontal que separa temáticamente contenido (etiqueta sin cierre).
- `<blockquote>`: cita larga de otra fuente.
- `<span>`: contenedor de texto **sin significado propio**, útil solo para aplicar estilos o JavaScript a una porción concreta de texto dentro de una línea.

### 💻 Ejemplo práctico comentado
```html
<h1>Recetas de cocina</h1>              <!-- Título principal, único en la página -->

<h2>Tarta de manzana</h2>               <!-- Subtítulo: nivel 2, dentro del tema general -->

<p>
  Esta receta es <strong>muy fácil</strong> de preparar   <!-- "muy fácil" tiene importancia real -->
  y queda <em>deliciosa</em> incluso para principiantes.  <!-- "deliciosa" lleva énfasis -->
</p>

<p>
  Primera línea del ingrediente.<br>      <!-- Salto de línea dentro del mismo párrafo -->
  Segunda línea, sin abrir párrafo nuevo.
</p>

<hr>                                     <!-- Separador temático -->

<blockquote>
  "La cocina es el arte de transformar ingredientes simples en algo memorable."
</blockquote>
```

### 📝 Ejercicios

**🟢 Fácil**
1. Crea una página con un `<h1>` (título) y dos `<p>` de texto libre.

**🟡 Medio**
2. Escribe una pequeña noticia: un `<h1>` con el titular, un `<h2>` con un subtítulo, y un `<p>` con el cuerpo de la noticia usando al menos un `<strong>` y un `<em>` donde tenga sentido semántico (no solo por estética).

**🔴 Difícil**
3. Crea una página de "Consejos de estudio" con un `<h1>`, tres secciones cada una con su `<h2>`, un párrafo por sección, y usa `<hr>` para separarlas visualmente. Incluye al menos una `<blockquote>` con una cita motivacional y explica en un comentario por qué elegiste `<strong>` o `<em>` en cada caso.

---

## Tema 4: Listas

### 🎯 Qué es y para qué sirve
Las listas agrupan elementos relacionados. HTML ofrece tres tipos: **desordenadas** (sin importar el orden), **ordenadas** (donde el orden importa) y **de definición** (pares término-descripción).

### 🤔 Por qué es importante
Casi cualquier interfaz web usa listas: menús de navegación, resultados de búsqueda, pasos de un tutorial... Usar `<ul>`/`<ol>` en vez de párrafos sueltos separados por comas ayuda enormemente a la accesibilidad (un lector de pantalla anuncia "lista de 5 elementos") y permite luego dar estilo con CSS de forma sencilla.

### 🔧 Cómo se usa
- `<ul>` (unordered list): lista sin orden numérico. Cada elemento va en un `<li>` (list item).
- `<ol>` (ordered list): lista numerada automáticamente por el navegador. También usa `<li>`.
- `<dl>` (description list): lista de definiciones, compuesta por pares `<dt>` (término) y `<dd>` (su descripción).
- Las listas se pueden **anidar**: un `<li>` puede contener otra `<ul>` u `<ol>` completa dentro.

### 💻 Ejemplo práctico comentado
```html
<h2>Lista de la compra</h2>
<ul>                        <!-- El orden de estos elementos no importa -->
  <li>Manzanas</li>
  <li>Leche</li>
  <li>Pan
    <ul>                     <!-- Lista anidada: tipos de pan dentro del elemento "Pan" -->
      <li>Integral</li>
      <li>Blanco</li>
    </ul>
  </li>
</ul>

<h2>Pasos para hacer café</h2>
<ol>                         <!-- Aquí el orden SÍ importa -->
  <li>Calienta el agua</li>
  <li>Muele el café</li>
  <li>Vierte el agua sobre el café</li>
</ol>

<h2>Glosario</h2>
<dl>
  <dt>HTML</dt>                                  <!-- Término -->
  <dd>Lenguaje de marcado para estructurar webs.</dd>  <!-- Su definición -->
  <dt>CSS</dt>
  <dd>Lenguaje para dar estilo visual a documentos HTML.</dd>
</dl>
```

### 📝 Ejercicios

**🟢 Fácil**
1. Crea una lista `<ul>` con tus 5 comidas favoritas.

**🟡 Medio**
2. Crea una lista `<ol>` con los pasos (mínimo 5) para realizar una tarea cotidiana (por ejemplo, "cómo hacer la cama" o "cómo instalar un programa").

**🔴 Difícil**
3. Crea una página "Mi semana" con una lista `<ul>` de los 7 días, y dentro de cada `<li>` (día) anida una lista `<ol>` con al menos 2 tareas ordenadas para ese día. Añade al final una `<dl>` con 3 términos técnicos que hayas aprendido hasta ahora y su definición.

---

## Tema 5: Enlaces y navegación

### 🎯 Qué es y para qué sirve
La "H" de HTML es de "HyperText": texto con enlaces (hipervínculos) que conectan documentos entre sí. La etiqueta `<a>` (anchor, "ancla") es la que crea esos enlaces, y es el elemento que convierte páginas sueltas en una **web** interconectada.

### 🤔 Por qué es importante
Sin enlaces no hay navegación: no podrías pasar del menú a una sección, ni de una página a otra, ni enlazar recursos externos. Entender bien las rutas (absolutas vs. relativas) evita uno de los errores más comunes de quien empieza: enlaces que funcionan en local pero se rompen al subir la web a un servidor.

### 🔧 Cómo se usa
```html
<a href="URL_o_ruta" target="_blank_opcional">Texto visible del enlace</a>
```
- `href` (hypertext reference): la URL o ruta de destino. Es el atributo obligatorio.
- `target="_blank"`: abre el enlace en una pestaña nueva (opcional; por defecto se abre en la misma pestaña).
- **Ruta absoluta**: la dirección completa, empezando por `https://...`. Se usa para enlazar a otras webs.
- **Ruta relativa**: la ruta respecto al archivo actual, por ejemplo `contacto.html` o `paginas/sobre-mi.html`. Se usa para enlazar páginas dentro de tu propio proyecto.
- **Ancla interna**: usando `href="#id-del-elemento"` saltas a un punto concreto de la misma página (el elemento destino debe tener ese `id`).

### 💻 Ejemplo práctico comentado
```html
<!-- Enlace externo con ruta absoluta, abriéndose en pestaña nueva -->
<a href="https://es.wikipedia.org" target="_blank">Ir a Wikipedia</a>

<!-- Enlace interno con ruta relativa, a otra página de mi propio proyecto -->
<a href="contacto.html">Contacto</a>

<!-- Ancla interna: salta a la sección con id="final" en esta MISMA página -->
<a href="#final">Ir al final de la página</a>

<h2 id="final">Sección final</h2>   <!-- El id debe coincidir exactamente con el href de arriba -->
<p>Has llegado al final gracias al enlace ancla.</p>
```

### 📝 Ejercicios

**🟢 Fácil**
1. Crea un enlace que lleve a `https://www.google.com` y que se abra en una pestaña nueva.

**🟡 Medio**
2. Crea dos archivos, `index.html` y `sobre-mi.html`. Desde `index.html`, crea un enlace con ruta relativa que lleve a `sobre-mi.html`, y en `sobre-mi.html` crea un enlace de vuelta a `index.html`.

**🔴 Difícil**
3. En una sola página larga con al menos 4 secciones (cada una con su `<h2 id="...">`), crea al principio un pequeño "índice" con una lista `<ul>` de enlaces ancla que salten a cada sección. Añade también un enlace externo a una fuente que hayas usado como referencia, abriéndose en pestaña nueva.

---

## Tema 6: Imágenes y multimedia

### 🎯 Qué es y para qué sirve
HTML permite incrustar contenido visual y multimedia: imágenes, audio y vídeo, sin depender de plugins externos (como ocurría hace años con Flash).

### 🤔 Por qué es importante
Las imágenes son fundamentales en casi cualquier web, pero deben usarse correctamente: con texto alternativo (`alt`) para accesibilidad y SEO, y con dimensiones controladas para no romper el diseño ni ralentizar la carga de la página.

### 🔧 Cómo se usa
```html
<img src="ruta/imagen.jpg" alt="Descripción de la imagen" width="400" height="300">
```
- `src` (source): ruta del archivo de imagen (obligatorio).
- `alt`: texto alternativo que se muestra si la imagen no carga, y que leen los lectores de pantalla. **Nunca debe faltar**; si la imagen es puramente decorativa, se deja `alt=""` (vacío, pero presente).
- `width` / `height`: dimensiones en píxeles (ayudan al navegador a reservar el espacio antes de que la imagen cargue, evitando "saltos" en la página).

Para agrupar una imagen con su descripción, se usa `<figure>` + `<figcaption>`:
```html
<figure>
  <img src="grafico.png" alt="Gráfico de ventas del último trimestre">
  <figcaption>Ventas del último trimestre (fuente: informe interno)</figcaption>
</figure>
```

Para audio y vídeo:
```html
<video controls width="500">
  <source src="video.mp4" type="video/mp4">
  Tu navegador no soporta el elemento de vídeo.  <!-- Texto alternativo -->
</video>

<audio controls>
  <source src="cancion.mp3" type="audio/mpeg">
  Tu navegador no soporta el elemento de audio.
</audio>
```
- `controls`: muestra los controles de reproducción nativos (play, pausa, volumen).
- `<source>`: permite ofrecer varios formatos del mismo archivo; el navegador usa el primero que soporte.

### 💻 Ejemplo práctico comentado
```html
<h2>Mi mascota</h2>

<figure>
  <img src="perro.jpg" alt="Perro labrador marrón jugando en el parque" width="350">
  <!-- alt describe la imagen con detalle, para quien no pueda verla -->
  <figcaption>Rocco jugando en el parque el fin de semana.</figcaption>
</figure>

<video controls width="400">
  <source src="rocco-corriendo.mp4" type="video/mp4">
  Tu navegador no soporta vídeo HTML5.
</video>
```

### 📝 Ejercicios

**🟢 Fácil**
1. Inserta una imagen en tu página (puede ser una ruta ficticia) con su `alt` describiéndola correctamente.

**🟡 Medio**
2. Crea un `<figure>` con una imagen y su `<figcaption>` correspondiente, y añade un `<video>` con controles y un texto alternativo por si el navegador no lo soporta.

**🔴 Difícil**
3. Crea una pequeña "galería" con 3 imágenes, cada una dentro de su propio `<figure>` con `<figcaption>` descriptivo, y explica en comentarios HTML por qué elegiste ese `alt` en cada caso (piensa en cómo lo "oiría" alguien usando un lector de pantalla).

---

## Tema 7: Tablas

### 🎯 Qué es y para qué sirve
Las tablas HTML sirven para mostrar **datos tabulares** (filas y columnas), como horarios, precios o comparativas. **Importante:** las tablas NO deben usarse para maquetar el diseño general de una página (eso se hacía hace 20 años); hoy ese trabajo lo hace CSS (Flexbox/Grid, que veremos en el Bloque B).

### 🤔 Por qué es importante
Cuando los datos son realmente tabulares, una tabla bien estructurada (con `<thead>`, `<tbody>`, encabezados `<th>`) es mucho más accesible y clara que intentar simularla con `<div>` y CSS.

### 🔧 Cómo se usa
- `<table>`: contenedor de toda la tabla.
- `<thead>`: agrupa la fila (o filas) de encabezado.
- `<tbody>`: agrupa las filas con los datos.
- `<tfoot>`: agrupa una fila de resumen/pie (opcional).
- `<tr>` (table row): una fila.
- `<th>` (table header): celda de encabezado (negrita y centrada por defecto).
- `<td>` (table data): celda de datos normales.
- `colspan="n"`: hace que una celda ocupe `n` columnas.
- `rowspan="n"`: hace que una celda ocupe `n` filas.

### 💻 Ejemplo práctico comentado
```html
<table>
  <thead>
    <tr>
      <th>Día</th>          <!-- Encabezados de columna -->
      <th>Asignatura</th>
      <th>Hora</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Lunes</td>        <!-- Fila de datos -->
      <td>Matemáticas</td>
      <td>09:00</td>
    </tr>
    <tr>
      <td>Martes</td>
      <td colspan="2">Excursión (todo el día)</td>  <!-- Ocupa 2 columnas -->
    </tr>
  </tbody>
</table>
```

### 📝 Ejercicios

**🟢 Fácil**
1. Crea una tabla simple de 3 columnas y 3 filas con `<thead>` y `<tbody>` bien diferenciados.

**🟡 Medio**
2. Crea una tabla de horario semanal (columnas: día, asignatura, profesor) con al menos 5 filas de datos.

**🔴 Difícil**
3. Crea una tabla de "notas por trimestre" donde una celda use `rowspan` para agrupar dos asignaturas del mismo departamento, y otra use `colspan` para una fila de "Total" que abarque varias columnas. Añade un `<tfoot>` con la media final.

---

## Tema 8: Formularios

### 🎯 Qué es y para qué sirve
Los formularios permiten que el usuario **envíe información**: registrarse, iniciar sesión, escribir un comentario, hacer una búsqueda... Es el mecanismo principal de interacción del usuario con el servidor en HTML puro (sin JavaScript).

### 🤔 Por qué es importante
Casi cualquier aplicación web real necesita recoger datos del usuario. Además, HTML5 incluye **validación nativa** (sin necesidad de JavaScript) para requisitos básicos como "campo obligatorio" o "formato de email", lo cual ahorra trabajo y mejora la experiencia de usuario.

### 🔧 Cómo se usa
```html
<form action="/enviar" method="POST">
  <!-- action: a qué URL se envían los datos. method: GET (visible en la URL) o POST (oculto, para datos sensibles) -->

  <label for="nombre">Nombre:</label>
  <!-- for="nombre" conecta esta etiqueta con el input de id="nombre": al hacer clic en el texto, se enfoca el campo -->
  <input type="text" id="nombre" name="nombre" placeholder="Escribe tu nombre" required>
  <!-- type="text": campo de texto simple. placeholder: texto de ejemplo que desaparece al escribir.
       required: HTML5 no dejará enviar el formulario si este campo está vacío -->

  <label for="email">Correo:</label>
  <input type="email" id="email" name="email" required>
  <!-- type="email": el navegador valida automáticamente que tenga formato de correo -->

  <label for="edad">Edad:</label>
  <input type="number" id="edad" name="edad" min="0" max="120">
  <!-- type="number" con límites min/max -->

  <label for="pais">País:</label>
  <select id="pais" name="pais">
    <!-- <select> crea un desplegable; cada <option> es una opción elegible -->
    <option value="es">España</option>
    <option value="mx">México</option>
    <option value="ar">Argentina</option>
  </select>

  <label for="comentario">Comentario:</label>
  <textarea id="comentario" name="comentario" rows="4"></textarea>
  <!-- <textarea> permite texto largo de varias líneas -->

  <button type="submit">Enviar</button>
  <!-- type="submit": al hacer clic, envía el formulario -->
</form>
```

**Tipos de `<input>` más usados:** `text`, `email`, `password`, `number`, `date`, `checkbox`, `radio`, `file`, `submit`.

### 💻 Ejemplo práctico comentado
```html
<form action="/registro" method="POST">
  <label for="usuario">Usuario:</label>
  <input type="text" id="usuario" name="usuario" required>

  <label for="clave">Contraseña:</label>
  <input type="password" id="clave" name="clave" required minlength="8">
  <!-- type="password" oculta los caracteres. minlength exige mínimo 8 caracteres -->

  <input type="checkbox" id="terminos" name="terminos" required>
  <label for="terminos">Acepto los términos y condiciones</label>
  <!-- type="checkbox": casilla de verificación, aquí obligatoria -->

  <button type="submit">Registrarme</button>
</form>
```

### 📝 Ejercicios

**🟢 Fácil**
1. Crea un formulario con un campo de texto para el nombre y un botón de envío.

**🟡 Medio**
2. Crea un formulario de contacto con: nombre (obligatorio), email (obligatorio, tipo email), un `<select>` con 3 asuntos posibles, y un `<textarea>` para el mensaje.

**🔴 Difícil**
3. Crea un formulario de "encuesta" con: un campo de texto obligatorio, un grupo de `radio buttons` (usando el mismo `name` para que sean excluyentes) para elegir una única opción entre 3, al menos dos `checkbox` independientes, un campo `date`, y validación con `required`/`min`/`max` donde corresponda.

---

## Tema 9: HTML5 semántico

### 🎯 Qué es y para qué sirve
Antes de HTML5, se maquetaba todo con `<div>` genéricos (`<div id="header">`, `<div id="nav">`...). HTML5 introdujo etiquetas con **significado propio** para las partes típicas de una página: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`.

### 🤔 Por qué es importante
Usar estas etiquetas en vez de `<div>` genéricos comunica la estructura de la página tanto a otros programadores como a las máquinas (buscadores, lectores de pantalla), sin necesidad de leer nombres de clases CSS. Es la diferencia entre un documento "legible por máquinas" y uno que solo tiene sentido visualmente.

### 🔧 Cómo se usa
- `<header>`: cabecera de la página o de una sección (logo, título, a veces navegación).
- `<nav>`: bloque de enlaces de navegación principal.
- `<main>`: el contenido **principal y único** de la página (solo debe haber un `<main>` por página).
- `<section>`: una sección temática de contenido, normalmente con su propio encabezado.
- `<article>`: contenido **autocontenido** que tendría sentido por sí solo fuera de la página (una noticia, un post de blog, un comentario).
- `<aside>`: contenido relacionado pero secundario (barra lateral, anuncios, enlaces relacionados).
- `<footer>`: pie de página (contacto, copyright, enlaces legales).

### 💻 Ejemplo práctico comentado
```html
<body>
  <header>
    <h1>Mi Blog de Viajes</h1>
    <nav>
      <ul>
        <li><a href="#inicio">Inicio</a></li>
        <li><a href="#articulos">Artículos</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <section id="articulos">
      <h2>Últimos artículos</h2>

      <article>
        <h3>Mi viaje a Japón</h3>
        <p>Este artículo tiene sentido por sí mismo, aunque lo saques del blog.</p>
      </article>

      <article>
        <h3>Rutas por Escocia</h3>
        <p>Otro artículo independiente.</p>
      </article>
    </section>

    <aside>
      <h3>Sobre el autor</h3>
      <p>Contenido relacionado pero no principal.</p>
    </aside>
  </main>

  <footer>
    <p>&copy; 2026 Mi Blog de Viajes. Todos los derechos reservados.</p>
  </footer>
</body>
```

### 📝 Ejercicios

**🟢 Fácil**
1. Reestructura una página que ya tengas (por ejemplo, la del Tema 3) usando `<header>`, `<main>` y `<footer>` en vez de dejar todo directamente en `<body>`.

**🟡 Medio**
2. Crea la estructura semántica completa de una página de blog: `<header>` con `<nav>`, `<main>` con al menos dos `<article>` dentro de una `<section>`, y `<footer>`.

**🔴 Difícil**
3. Construye una página de "noticias" con `<header>`+`<nav>`, un `<main>` con una `<section>` de 3 `<article>` (cada uno con su `<h3>`, un `<p>` y una imagen), un `<aside>` con "noticias relacionadas" (lista de enlaces), y un `<footer>` con datos de contacto. Justifica en comentarios por qué cada bloque de contenido va en la etiqueta semántica elegida.

---

## Tema 10: Atributos globales y elementos embebidos

### 🎯 Qué es y para qué sirve
Existen atributos que se pueden usar en **casi cualquier** etiqueta HTML (por eso se llaman "globales"), y elementos que permiten **embeber** otro documento dentro de la página actual.

### 🤔 Por qué es importante
`id`, `class` y `data-*` son la base sobre la que luego trabajarán CSS (para aplicar estilos) y JavaScript (para seleccionar y manipular elementos). Entenderlos bien aquí ahorra muchísima confusión más adelante.

### 🔧 Cómo se usa
- `id="valor"`: identificador **único** en toda la página (no puede repetirse). Se usa para enlaces ancla, o para seleccionar un elemento concreto desde CSS/JS.
- `class="valor1 valor2"`: una o varias clases, que **sí pueden repetirse** en muchos elementos. Se usa para aplicar el mismo estilo/comportamiento a un grupo de elementos.
- `data-*`: atributos personalizados para guardar información extra que luego puede leer JavaScript, por ejemplo `data-id-producto="245"`.
- `title="valor"`: texto que aparece como "tooltip" al pasar el ratón por encima.
- `style="..."`: aplica CSS directamente sobre ese elemento (se desaconseja su uso habitual; lo correcto es usar CSS externo, como veremos en el Bloque B).
- `<iframe src="URL">`: incrusta otro documento HTML (por ejemplo, un mapa de Google Maps o un vídeo de YouTube) dentro de la página actual.

### 💻 Ejemplo práctico comentado
```html
<p id="parrafo-principal" class="destacado texto-grande" data-autor="Ana" title="Pasa el ratón aquí">
  Este párrafo tiene un id único, dos clases y un dato personalizado.
</p>

<!-- id: solo este párrafo lo tiene. class: puede repetirse en otros elementos.
     data-autor: dato invisible que JavaScript podría leer más adelante. -->

<iframe
  src="https://www.openstreetmap.org/export/embed.html"
  width="400"
  height="300"
  title="Mapa incrustado">
</iframe>
<!-- Incrusta un mapa externo. El atributo title aquí es OBLIGATORIO por accesibilidad,
     ya que describe qué contenido trae el iframe. -->
```

### 📝 Ejercicios

**🟢 Fácil**
1. Añade un `id` único a un elemento de tu página y una `class` que repitas en dos elementos distintos.

**🟡 Medio**
2. Crea tres tarjetas (`<div>`) con la misma `class="tarjeta"` pero cada una con un `id` distinto, y añade a cada una un atributo `data-categoria` con un valor diferente.

**🔴 Difícil**
3. Incrusta un `<iframe>` (por ejemplo, de un mapa) con `title` descriptivo, y crea alrededor una pequeña ficha con `id`, `class` y `data-*` usados correctamente, explicando en comentarios la diferencia práctica entre cuándo usarías `id` y cuándo `class`.

---

## Tema 11: Accesibilidad básica

### 🎯 Qué es y para qué sirve
La accesibilidad web (a11y) consiste en construir páginas que **cualquier persona pueda usar**, incluyendo quienes usan lectores de pantalla, no pueden usar el ratón, o tienen dificultades visuales.

### 🤔 Por qué es importante
No es un "extra opcional": en muchos países es un requisito legal para webs públicas, y sobre todo, es simplemente hacer bien tu trabajo como desarrollador. Además, casi todo lo que mejora la accesibilidad (buen `alt`, jerarquía de encabezados correcta, `label` en formularios) **también mejora el SEO**, así que el esfuerzo se aprovecha doblemente.

### 🔧 Cómo se usa
- `alt` descriptivo en **todas** las imágenes con contenido informativo (visto en el Tema 6).
- `<label for="id">` correctamente enlazado a su `<input>` (visto en el Tema 8) — nunca dejar un input "suelto" sin su etiqueta asociada.
- Jerarquía de encabezados sin saltos raros: no pasar de `<h1>` a `<h4>` sin usar `<h2>` y `<h3>` antes.
- `aria-label="texto"`: proporciona una descripción accesible cuando no hay texto visible suficiente (por ejemplo, un botón que solo tiene un icono).
- Contraste de color suficiente entre texto y fondo (se trabajará con CSS, pero hay que tenerlo en cuenta desde ahora).
- Orden lógico del documento: el contenido debe tener sentido leído de arriba a abajo en el propio código HTML, independientemente de cómo se reordene visualmente después con CSS.

### 💻 Ejemplo práctico comentado
```html
<!-- MAL: botón sin texto ni descripción accesible -->
<button>🔍</button>

<!-- BIEN: aria-label describe la función del botón para quien no ve el icono -->
<button aria-label="Buscar en el sitio">🔍</button>

<!-- MAL: imagen decorativa con alt describiendo cosas irrelevantes -->
<img src="linea-decorativa.png" alt="línea decorativa curva de color azul">

<!-- BIEN: si es puramente decorativa, alt vacío (el lector de pantalla la ignora) -->
<img src="linea-decorativa.png" alt="">

<!-- BIEN: input siempre con su label correctamente enlazado -->
<label for="buscar">Buscar producto:</label>
<input type="text" id="buscar" name="buscar">
```

### 📝 Ejercicios

**🟢 Fácil**
1. Revisa una página que hayas creado antes y corrige cualquier `<img>` que le falte `alt`.

**🟡 Medio**
2. Crea un pequeño menú de iconos (botones sin texto visible) y añade a cada uno un `aria-label` describiendo su función.

**🔴 Difícil**
3. Toma la página de "noticias" del Tema 9 y audítala: revisa que la jerarquía de encabezados sea correcta (sin saltos), que todos los inputs de cualquier formulario tengan `label`, que las imágenes decorativas tengan `alt=""` y las informativas tengan `alt` descriptivo, y documenta en comentarios cada corrección que hiciste y por qué.

---

## Tema 12: SEO básico y buenas prácticas de HTML

### 🎯 Qué es y para qué sirve
SEO (Search Engine Optimization) es el conjunto de técnicas para que los buscadores (Google, Bing...) entiendan bien tu contenido y lo posicionen adecuadamente en los resultados de búsqueda.

### 🤔 Por qué es importante
De nada sirve una web bien hecha si nadie la encuentra. Gran parte del SEO "técnico" (el que depende del HTML) es simplemente aplicar bien todo lo visto en este bloque: etiquetas semánticas, jerarquía de encabezados correcta, `alt` en imágenes, y metaetiquetas bien rellenadas.

### 🔧 Cómo se usa
- `<title>` único y descriptivo por página (ya visto).
- `<meta name="description" content="...">`: resumen de 150-160 caracteres que suele aparecer bajo el título en los resultados de Google (ya visto).
- Un único `<h1>` por página, que resuma el tema principal.
- Uso correcto de etiquetas semánticas (`<article>`, `<nav>`, etc.) en vez de `<div>` genéricos para todo.
- URLs de enlaces internos descriptivas (`sobre-mi.html` es mejor que `pagina2.html`).
- Validación del HTML: comprobar que el documento no tiene errores de sintaxis usando el validador oficial del W3C (`https://validator.w3.org/`), ya que un HTML mal formado puede confundir tanto a navegadores como a buscadores.

### 💻 Ejemplo práctico comentado
```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <!-- Title único, descriptivo y no genérico -->
  <title>Recetas de tarta de manzana fácil - Blog de Ana</title>
  <!-- Description resume el contenido en ~155 caracteres, sin relleno -->
  <meta name="description" content="Aprende a hacer una tarta de manzana fácil y deliciosa con esta receta paso a paso, ideal para principiantes.">
</head>
<body>
  <h1>Tarta de manzana fácil</h1>   <!-- Único h1, resume el tema central de la página -->
  <!-- ... resto del contenido semántico ... -->
</body>
```

### 📝 Ejercicios

**🟢 Fácil**
1. Escribe un `<title>` y una `<meta description>` adecuados para una hipotética página sobre "recetas veganas".

**🟡 Medio**
2. Coge cualquier página anterior tuya y revisa: ¿tiene un único `<h1>`? ¿El `<title>` es específico? Corrígelo si no.

**🔴 Difícil**
3. Copia el código completo de la página de "noticias" del Tema 9 (ya auditada en accesibilidad en el Tema 11) y pégalo en el validador oficial `https://validator.w3.org/#validate_by_input`. Corrige todos los errores y avisos que reporte, y añade un `<title>` y `<meta description>` optimizados. Documenta en un comentario final qué errores encontraste y cómo los solucionaste.

---

## ✅ Fin del Bloque A (HTML)

Con esto tienes la base completa de HTML: estructura, texto, listas, enlaces, multimedia, tablas, formularios, semántica, accesibilidad y SEO. Con estos 12 temas ya puedes construir el "esqueleto" completo de cualquier página web real.

**Próximo bloque: Bloque B — CSS** (temas 13 a 25), donde estas mismas etiquetas cobrarán vida visualmente: colores, tipografía, diseño en columnas con Flexbox y Grid, y diseño responsive para móviles.

Dime "continúa" cuando quieras que genere el Bloque B con el mismo nivel de detalle.


Bloque B: CSS — Estilos y diseño visual

Con el HTML ya dominado, ahora aprendemos a darle apariencia: colores, tipografías, espaciados, y layouts modernos con Flexbox y Grid. Recuerda: CSS nunca cambia el significado del contenido (eso lo hace HTML), solo su presentación visual.

Tema 13: Introducción a CSS y formas de enlazarlo
🎯 Qué es y para qué sirve

CSS (Cascading Style Sheets, "hojas de estilo en cascada") es el lenguaje que controla cómo se ve el HTML: colores, tamaños, tipografías, espaciados, disposición en pantalla. La palabra "cascada" es clave: cuando varias reglas CSS podrían aplicar al mismo elemento, existen normas claras (orden, especificidad, herencia) que deciden cuál gana.

🤔 Por qué es importante

Separar contenido (HTML) de presentación (CSS) permite: cambiar el aspecto completo de una web editando un solo archivo, reutilizar los mismos estilos en muchas páginas, y que el navegador cachee el CSS (más velocidad de carga).

🔧 Cómo se usa

Existen 3 formas de aplicar CSS, de peor a mejor práctica:

html
<!-- 1) INLINE: estilo directamente en el atributo style. Evitar salvo casos puntuales,
     porque mezcla contenido y presentación y es difícil de mantener. -->
<p style="color: red;">Texto en rojo</p>

<!-- 2) INTERNO: dentro de <style> en el <head>. Útil para pruebas rápidas o páginas únicas. -->
<head>
  <style>
    p { color: red; }
  </style>
</head>

<!-- 3) EXTERNO (RECOMENDADO): archivo .css aparte, enlazado con <link>.
     Permite reutilizar el mismo CSS en todas las páginas del sitio. -->
<head>
  <link rel="stylesheet" href="estilos.css">
</head>

La sintaxis básica de una regla CSS es siempre:

css
selector {
  propiedad: valor;
  otra-propiedad: otro-valor;
}
💻 Ejemplo práctico comentado

estilos.css:

css
/* Selecciona TODOS los párrafos <p> del documento */
p {
  color: #333333;       /* Color del texto: gris oscuro */
  font-size: 16px;       /* Tamaño de la letra */
}

/* Selecciona TODOS los elementos <h1> */
h1 {
  color: navy;           /* Color por nombre */
  text-align: center;    /* Centra el texto horizontalmente */
}

index.html:

html
<head>
  <link rel="stylesheet" href="estilos.css">  <!-- Conecta el CSS externo -->
</head>
📝 Ejercicios

🟢 Fácil

Crea un archivo estilos.css, enlázalo desde tu index.html, y cambia el color del <h1> a azul.

🟡 Medio 2. En tu estilos.css, define un estilo distinto para <p> (color y tamaño de letra) y otro para <h2> (color y alineación).

🔴 Difícil 3. Crea una página con al menos 5 elementos distintos (h1, h2, p, li, a) y dales estilo únicamente desde el CSS externo (sin usar style inline en ningún caso). Añade un comentario en el CSS explicando qué hace cada bloque de reglas.

Tema 14: Selectores CSS
🎯 Qué es y para qué sirve

Los selectores son la forma de "apuntar" a qué elementos HTML se aplica cada regla CSS. Cuanto más precisos sean tus selectores, más control tienes sobre el diseño sin necesidad de añadir clases extra por todas partes.

🤔 Por qué es importante

Dominar los selectores evita el error más común de quien empieza: llenar el HTML de class="..." innecesarias porque no sabe seleccionar de otra forma. Un buen selector CSS puede ahorrar decenas de clases.

🔧 Cómo se usa
css
p { }                  /* Selector de TIPO: todos los <p> */
.destacado { }         /* Selector de CLASE: todo lo que tenga class="destacado" */
#cabecera { }          /* Selector de ID: el único elemento con id="cabecera" */
[type="text"] { }      /* Selector de ATRIBUTO: elementos con ese atributo/valor */

/* Combinadores */
nav a { }              /* Descendiente: cualquier <a> dentro de un <nav>, a cualquier nivel */
nav > a { }            /* Hijo directo: solo <a> que sean hijos INMEDIATOS de <nav> */
h2 + p { }             /* Hermano adyacente: el <p> que va JUSTO después de un <h2> */
h2 ~ p { }             /* Hermano general: todos los <p> que compartan padre con un <h2> anterior */

/* Pseudoclases: estado especial de un elemento */
a:hover { }             /* Cuando el ratón está encima */
input:focus { }         /* Cuando el input está seleccionado */
li:first-child { }      /* El primer <li> de su padre */
li:nth-child(2) { }     /* El segundo <li> exactamente */

/* Pseudoelementos: una parte concreta de un elemento */
p::first-letter { }     /* La primera letra de cada párrafo */
p::before { content: "→ "; }  /* Inserta contenido ANTES del párrafo, generado por CSS */

Especificidad (quién gana si dos reglas afectan al mismo elemento): un id pesa más que una clase, y una clase pesa más que un selector de tipo. Evita usar !important salvo emergencias reales: rompe la cascada natural y dificulta el mantenimiento.

💻 Ejemplo práctico comentado
css
.tarjeta {
  border: 1px solid gray;
}

.tarjeta:hover {           /* Cambia SOLO cuando el ratón está encima de la tarjeta */
  border-color: blue;
}

.tarjeta > h3 {             /* Solo los h3 que sean hijos DIRECTOS de .tarjeta */
  margin-top: 0;
}

.tarjeta p::first-letter {  /* Primera letra de cada párrafo dentro de .tarjeta */
  font-size: 1.5em;
  font-weight: bold;
}
📝 Ejercicios

🟢 Fácil

Crea 3 párrafos y dales estilo distinto usando un selector de clase para dos de ellos y de id para el tercero.

🟡 Medio 2. Crea una lista <ul> de 5 elementos y usa :nth-child() para poner un fondo distinto en las filas pares.

🔴 Difícil 3. Crea una tarjeta de producto (<div class="producto"> con imagen, título y precio dentro) y usa combinadores (>, +) y pseudoclases (:hover) para: cambiar el color del título solo cuando el ratón está sobre la tarjeta, y aplicar un margen solo al elemento que va justo después del título.

Tema 15: El modelo de caja (Box Model)
🎯 Qué es y para qué sirve

Todo elemento HTML es, para CSS, una caja rectangular compuesta por 4 capas concéntricas: contenido, padding (relleno interno), border (borde) y margin (margen externo). Entender esto es la base para controlar espaciados y tamaños con precisión.

🤔 Por qué es importante

El error más frecuente de quien empieza con CSS es no entender por qué al añadir padding o border un elemento "se descuadra" y ocupa más espacio del esperado. La propiedad box-sizing resuelve esto de raíz.

🔧 Cómo se usa
css
.caja {
  width: 200px;           /* Ancho del CONTENIDO (por defecto) */
  padding: 20px;          /* Espacio interno, entre el contenido y el borde */
  border: 2px solid black; /* Línea que rodea el padding */
  margin: 10px;            /* Espacio externo, entre esta caja y las de alrededor */
}

Por defecto (box-sizing: content-box), el ancho TOTAL real de la caja es: width + padding*2 + border*2. Esto es confuso, así que la práctica moderna es:

css
* {
  box-sizing: border-box;
  /* Con esto, width YA INCLUYE el padding y el border.
     Si pones width: 200px, la caja SIEMPRE mide 200px de ancho total,
     sin importar cuánto padding o border le añadas. Mucho más predecible. */
}

margin puede tener valores negativos y, además, los márgenes verticales entre dos elementos adyacentes pueden "colapsar" (se queda el mayor de los dos, no la suma) — un comportamiento propio de CSS que conviene conocer.

💻 Ejemplo práctico comentado
css
*, *::before, *::after {
  box-sizing: border-box;   /* Aplica el modelo de caja predecible a TODO el documento */
}

.tarjeta {
  width: 300px;              /* Ancho total real: 300px, incluyendo padding y border */
  padding: 16px;              /* Espacio interno alrededor del contenido */
  border: 1px solid #ccc;     /* Borde fino gris */
  margin-bottom: 20px;        /* Separación respecto a la siguiente tarjeta */
}
📝 Ejercicios

🟢 Fácil

Crea una caja <div> de 200px de ancho, con padding de 20px y borde de 2px, y comprueba (con las herramientas de desarrollador del navegador) cuánto mide realmente sin box-sizing: border-box.

🟡 Medio 2. Añade box-sizing: border-box globalmente con el selector * y comprueba cómo cambia el ancho real de la caja del ejercicio anterior.

🔴 Difícil 3. Crea 3 tarjetas en fila (de momento con display: inline-block, que veremos formalmente en el Tema 18) con distinto padding y margin cada una, y ajusta los valores hasta conseguir que las 3 midan visualmente lo mismo pese a tener contenido de distinta longitud dentro.

Tema 16: Colores y unidades de medida
🎯 Qué es y para qué sirve

CSS permite definir colores de varias formas y medir tamaños con distintas unidades, cada una pensada para un caso de uso concreto.

🤔 Por qué es importante

Elegir bien entre px, %, em, rem o vh/vw es lo que hace que un diseño sea rígido o realmente adaptable a distintas pantallas. Usar solo px en todo el proyecto es uno de los motivos más comunes por los que un diseño "se rompe" en móvil.

🔧 Cómo se usa

Formas de definir un color:

css
color: red;                     /* Nombre predefinido (147 disponibles) */
color: #ff0000;                 /* Hexadecimal: rojo, verde, azul en base 16 */
color: rgb(255, 0, 0);          /* RGB: valores de 0 a 255 */
color: rgba(255, 0, 0, 0.5);    /* RGB + canal alpha (transparencia): 0 = invisible, 1 = opaco */
color: hsl(0, 100%, 50%);       /* Matiz (0-360), saturación %, luminosidad % */

Unidades de medida más usadas:

css
width: 200px;   /* PÍXEL: unidad absoluta y fija, no cambia con nada */
width: 50%;     /* PORCENTAJE: relativo al tamaño del elemento PADRE */
font-size: 1.2em;  /* EM: relativo al font-size del elemento PADRE (se puede "acumular") */
font-size: 1.2rem; /* REM: relativo al font-size de la RAÍZ (html), más predecible que em */
height: 100vh;  /* VH: 1% de la altura del VIEWPORT (ventana visible) */
width: 100vw;   /* VW: 1% del ancho del viewport */

Regla práctica: usa rem para tipografía y espaciados (escala bien y es predecible), % o unidades de viewport para layouts fluidos, y px solo para detalles que de verdad deben ser fijos (por ejemplo, un borde de 1px).

💻 Ejemplo práctico comentado
css
html {
  font-size: 16px;         /* Tamaño base: 1rem = 16px en todo el documento */
}

h1 {
  font-size: 2rem;          /* = 32px, pero si cambias el tamaño base, esto escala con él */
  color: hsl(210, 80%, 40%); /* Azul definido por matiz/saturación/luminosidad */
}

.overlay {
  background-color: rgba(0, 0, 0, 0.6);  /* Negro semitransparente, típico para overlays */
  width: 100vw;             /* Ocupa todo el ancho de la pantalla visible */
  height: 100vh;             /* Ocupa todo el alto de la pantalla visible */
}
📝 Ejercicios

🟢 Fácil

Define el color de fondo del <body> usando rgb() y el color de un <h1> usando código hexadecimal.

🟡 Medio 2. Crea 3 párrafos con font-size en rem distintos (por ejemplo, 1rem, 1.5rem, 2rem) y comprueba cómo cambian todos a la vez si modificas el font-size del html.

🔴 Difícil 3. Crea una caja de "modal" que ocupe el 100% del ancho (vw) y alto (vh) de la pantalla, con un fondo rgba semitransparente, y dentro una tarjeta blanca centrada con un ancho relativo en %. Justifica en un comentario por qué usaste cada unidad en cada caso.

Tema 17: Tipografía y texto
🎯 Qué es y para qué sirve

Controla cómo se muestra el texto: qué fuente, qué tamaño, cómo se alinea, cómo se espacia.

🤔 Por qué es importante

La tipografía es, junto al color, lo que más define la identidad visual de una web. Además, una mala elección de line-height o font-size puede hacer un texto realmente difícil de leer, afectando directamente a la experiencia de usuario.

🔧 Cómo se usa
css
p {
  font-family: "Helvetica Neue", Arial, sans-serif;
  /* Lista de fuentes por orden de preferencia: si la 1ª no está instalada,
     prueba la 2ª, y así hasta la genérica final (sans-serif), que SIEMPRE existe. */

  font-size: 1rem;           /* Tamaño de la letra */
  font-weight: 400;          /* Grosor: 400 = normal, 700 = negrita (o normal/bold) */
  font-style: italic;        /* Cursiva */
  line-height: 1.5;          /* Altura de línea: 1.5 veces el tamaño de fuente, mejora la legibilidad */
  text-align: justify;       /* Alineación: left, right, center, justify */
  text-decoration: underline; /* Subrayado (o none para quitarlo, típico en enlaces) */
  text-transform: uppercase;  /* Transforma visualmente a mayúsculas SIN cambiar el HTML */
  letter-spacing: 0.05em;     /* Espaciado entre letras */
}

Fuentes "web-safe" son las que están preinstaladas en casi todos los sistemas (Arial, Georgia, Times New Roman...). Para usar fuentes personalizadas se suelen importar servicios como Google Fonts mediante un <link> en el <head>, y luego referenciarlas igual en font-family.

💻 Ejemplo práctico comentado
css
body {
  font-family: Georgia, "Times New Roman", serif;  /* Fuente con serifa, clásica para lectura larga */
  line-height: 1.6;                                 /* Buen espaciado entre líneas para legibilidad */
}

h1 {
  font-family: Arial, sans-serif;   /* Los títulos suelen usar una fuente distinta al cuerpo */
  text-transform: uppercase;
  letter-spacing: 0.1em;
}

a {
  text-decoration: none;    /* Quita el subrayado por defecto de los enlaces */
  font-weight: 600;
}
📝 Ejercicios

🟢 Fácil

Aplica una font-family con al menos 2 alternativas y una genérica final a todo el <body>.

🟡 Medio 2. Da estilo a un artículo de blog: line-height cómodo en el <p>, text-align: justify, y un h1 con text-transform: uppercase y letter-spacing.

🔴 Difícil 3. Diseña una "cita destacada" (<blockquote>) con tipografía en cursiva, tamaño mayor al del texto normal, alineación centrada, y un color distinto, combinando al menos 5 propiedades tipográficas de forma coherente. Explica en un comentario qué transmite cada elección tipográfica.

Tema 18: Display y posicionamiento
🎯 Qué es y para qué sirve

display controla cómo se comporta un elemento en el flujo del documento (si ocupa toda la línea, o solo lo justo). position controla si un elemento se mueve respecto a su posición normal.

🤔 Por qué es importante

Antes de Flexbox y Grid (temas 19 y 20), es imprescindible entender el comportamiento "por defecto" de los elementos: por qué un <div> ocupa toda la fila y un <span> no, y cómo sacar un elemento de su posición normal cuando hace falta (por ejemplo, un menú fijo arriba de la pantalla).

🔧 Cómo se usa
css
display: block;         /* Ocupa TODO el ancho disponible y empieza en línea nueva (ej: div, p, h1) */
display: inline;        /* Ocupa SOLO el espacio de su contenido, no permite width/height (ej: span, a) */
display: inline-block;  /* Como inline pero SÍ permite width/height (híbrido) */
display: none;           /* Deja de mostrarse y NO ocupa espacio (distinto de visibility: hidden) */

position: static;    /* Por defecto: sigue el flujo normal del documento */
position: relative;  /* Se desplaza respecto a SU PROPIA posición original (con top/left/etc.),
                         pero el espacio original que ocupaba se mantiene reservado */
position: absolute;  /* Se posiciona respecto al ancestro más cercano que tenga
                         position distinto de static (si no hay ninguno, respecto al <html>) */
position: fixed;      /* Se posiciona respecto a la VENTANA del navegador, y no se mueve al hacer scroll */
position: sticky;     /* Se comporta como relative hasta cierto punto del scroll,
                         y luego se "pega" como fixed */

z-index: 10;          /* Solo funciona en elementos posicionados (no static):
                          controla qué elemento queda ENCIMA cuando se superponen */
💻 Ejemplo práctico comentado
css
.menu-fijo {
  position: fixed;      /* Se queda pegado arriba aunque el usuario haga scroll */
  top: 0;
  left: 0;
  width: 100%;
  z-index: 100;          /* Se asegura de quedar por encima de cualquier otro contenido */
}

.contenedor {
  position: relative;    /* Se convierte en el "punto de referencia" para hijos absolutos */
}

.etiqueta-nueva {
  position: absolute;    /* Se posiciona respecto a .contenedor, no respecto a toda la página */
  top: 10px;
  right: 10px;
}
📝 Ejercicios

🟢 Fácil

Crea tres <span> y tres <div> seguidos y observa (inspeccionando visualmente) la diferencia de comportamiento entre inline y block.

🟡 Medio 2. Crea un menú de navegación con position: fixed en la parte superior de la página, y añade suficiente contenido debajo para comprobar que se mantiene visible al hacer scroll.

🔴 Difícil 3. Crea una tarjeta de producto con position: relative, y dentro una "etiqueta" tipo "¡Oferta!" con position: absolute en la esquina superior derecha, con un z-index adecuado para que quede siempre visible por encima de la imagen del producto.

Tema 19: Flexbox completo
🎯 Qué es y para qué sirve

Flexbox es un sistema de layout unidimensional (una fila o una columna) pensado para distribuir espacio entre elementos y alinearlos con mucha menos complejidad que las técnicas antiguas (floats).

🤔 Por qué es importante

Flexbox es, hoy en día, la herramienta más usada para: centrar elementos (¡el eterno problema de "centrar verticalmente" se resuelve en 2 líneas!), crear barras de navegación, y distribuir tarjetas en fila con espacios uniformes.

🔧 Cómo se usa
css
.contenedor {
  display: flex;                 /* Activa Flexbox: sus hijos directos se vuelven "flex items" */
  flex-direction: row;           /* row (fila, por defecto) | column (columna) */
  justify-content: center;       /* Alineación en el EJE PRINCIPAL: flex-start, center, space-between, space-around */
  align-items: center;           /* Alineación en el EJE CRUZADO: flex-start, center, stretch */
  flex-wrap: wrap;                /* Permite que los elementos pasen a otra línea si no caben */
  gap: 16px;                      /* Espacio entre elementos (mucho más simple que márgenes manuales) */
}

.elemento {
  flex-grow: 1;      /* Cuánto "crece" este elemento respecto a los demás si sobra espacio */
  flex-shrink: 1;    /* Cuánto se "encoge" si falta espacio */
  flex-basis: 200px;  /* Tamaño de partida antes de crecer/encogerse */
  align-self: flex-end; /* Sobrescribe align-items SOLO para este elemento */
  order: 2;            /* Cambia el orden visual sin tocar el HTML */
}
💻 Ejemplo práctico comentado
css
.navbar {
  display: flex;                  /* Los enlaces se colocan en fila automáticamente */
  justify-content: space-between; /* Logo a la izquierda, enlaces a la derecha, con espacio entre medias */
  align-items: center;            /* Todo centrado verticalmente en la barra */
  gap: 20px;
}

.tarjetas {
  display: flex;
  flex-wrap: wrap;      /* Si no caben todas en una fila, pasan a la siguiente línea */
  gap: 16px;
}

.tarjeta {
  flex: 1 1 250px;
  /* Abreviatura de flex-grow: 1, flex-shrink: 1, flex-basis: 250px.
     Cada tarjeta parte de 250px pero crece/encoge según el espacio disponible. */
}
📝 Ejercicios

🟢 Fácil

Crea un <div> contenedor con 3 elementos dentro, actívale display: flex y céntralos horizontal y verticalmente con justify-content y align-items.

🟡 Medio 2. Crea una barra de navegación (<nav>) con un logo a la izquierda y 3 enlaces a la derecha usando justify-content: space-between.

🔴 Difícil 3. Crea una fila de 4 tarjetas de producto que se reorganicen automáticamente (usando flex-wrap) al reducir el ancho de la ventana, con un gap uniforme entre ellas, y usa order para que la última tarjeta del HTML aparezca visualmente la primera.

Tema 20: CSS Grid completo
🎯 Qué es y para qué sirve

CSS Grid es un sistema de layout bidimensional (filas Y columnas a la vez), ideal para maquetar la estructura general de una página completa (algo que Flexbox puede hacer, pero con más esfuerzo).

🤔 Por qué es importante

Cuando el diseño necesita controlar filas y columnas simultáneamente (por ejemplo, un layout típico de cabecera + menú lateral + contenido + pie), Grid resuelve esto de forma mucho más directa que Flexbox.

🔧 Cómo se usa
css
.contenedor {
  display: grid;
  grid-template-columns: 200px 1fr 1fr;
  /* 3 columnas: la primera fija de 200px, las otras dos se reparten el espacio restante
     a partes iguales (1fr = "1 fracción" del espacio disponible) */
  grid-template-rows: auto 1fr auto;   /* 3 filas: tamaño automático, flexible, automático */
  gap: 20px;                            /* Espacio entre celdas, tanto filas como columnas */
}

.elemento-grande {
  grid-column: 1 / 3;   /* Ocupa desde la línea de columna 1 hasta la 3 (2 columnas) */
  grid-row: span 2;      /* Ocupa 2 filas de alto */
}

También se pueden nombrar zonas del layout, lo que hace el CSS mucho más legible:

css
.pagina {
  display: grid;
  grid-template-areas:
    "cabecera cabecera"
    "menu     contenido"
    "pie      pie";
  grid-template-columns: 200px 1fr;
}
.cabecera { grid-area: cabecera; }
.menu     { grid-area: menu; }
.contenido{ grid-area: contenido; }
.pie      { grid-area: pie; }
💻 Ejemplo práctico comentado
css
.layout {
  display: grid;
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
  grid-template-columns: 250px 1fr;  /* Sidebar fijo, contenido principal flexible */
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;                  /* El layout ocupa como mínimo toda la pantalla */
  gap: 16px;
}

header  { grid-area: header; }
.sidebar{ grid-area: sidebar; }
main    { grid-area: main; }
footer  { grid-area: footer; }
📝 Ejercicios

🟢 Fácil

Crea un contenedor con display: grid y 3 columnas iguales usando 1fr 1fr 1fr, con 6 elementos dentro.

🟡 Medio 2. Usando grid-template-areas, crea el esqueleto de una página con cabecera, menú lateral, contenido principal y pie de página.

🔴 Difícil 3. Diseña una galería de imágenes tipo "mosaico" donde una imagen destacada ocupe grid-column: span 2 y grid-row: span 2, mientras el resto de imágenes ocupan una sola celda, todo dentro de un grid de al menos 4 columnas.

Tema 21: Diseño responsive y Media Queries
🎯 Qué es y para qué sirve

El diseño responsive hace que una misma web se adapte correctamente a cualquier tamaño de pantalla: móvil, tablet, escritorio. Las media queries son la herramienta que permite aplicar CSS distinto según el tamaño de pantalla (u otras características del dispositivo).

🤔 Por qué es importante

Hoy en día la mayoría del tráfico web es móvil. Una web que no se adapta se considera, directamente, una web mal hecha (y Google penaliza esto en el posicionamiento SEO).

🔧 Cómo se usa
css
/* Enfoque "mobile-first": el CSS base es para móvil, y se añaden ajustes
   para pantallas MÁS GRANDES con min-width. Es el enfoque recomendado hoy en día. */

.contenedor {
  display: flex;
  flex-direction: column;   /* En móvil, todo en columna por defecto */
}

@media (min-width: 768px) {
  /* Este bloque SOLO se aplica si la pantalla mide 768px o más (tablet/escritorio) */
  .contenedor {
    flex-direction: row;    /* En pantallas grandes, cambia a fila */
  }
}

@media (min-width: 1200px) {
  .contenedor {
    max-width: 1140px;       /* En pantallas muy grandes, limita el ancho máximo */
    margin: 0 auto;          /* y lo centra horizontalmente */
  }
}

Además de min-width/max-width, es imprescindible que las imágenes sean fluidas:

css
img {
  max-width: 100%;   /* La imagen nunca supera el ancho de su contenedor */
  height: auto;        /* Mantiene la proporción original al redimensionarse */
}
💻 Ejemplo práctico comentado
css
.tarjetas {
  display: grid;
  grid-template-columns: 1fr;         /* En móvil: 1 columna */
  gap: 16px;
}

@media (min-width: 600px) {
  .tarjetas {
    grid-template-columns: 1fr 1fr;   /* En tablet: 2 columnas */
  }
}

@media (min-width: 1000px) {
  .tarjetas {
    grid-template-columns: 1fr 1fr 1fr; /* En escritorio: 3 columnas */
  }
}
📝 Ejercicios

🟢 Fácil

Crea un <div> que cambie de color de fondo cuando la pantalla mida menos de 600px, usando una media query con max-width.

🟡 Medio 2. Convierte la fila de tarjetas del Tema 19 en un diseño que muestre 1 columna en móvil y 3 columnas a partir de 900px de ancho.

🔴 Difícil 3. Adapta la página completa de "layout" del Tema 20 (con Grid) para que en pantallas menores de 768px el menú lateral desaparezca de la vista en columna y pase a estar arriba del contenido (usando grid-template-areas distintas dentro de la media query).

Tema 22: Transiciones y animaciones CSS
🎯 Qué es y para qué sirve

Las transiciones permiten que un cambio de estado (por ejemplo, al pasar el ratón) ocurra de forma suave en vez de instantánea. Las animaciones (@keyframes) permiten secuencias más complejas y automáticas, sin necesidad de un evento del usuario.

🤔 Por qué es importante

Pequeñas animaciones bien usadas mejoran mucho la percepción de calidad de una interfaz (botones que reaccionan, menús que se despliegan suavemente), pero usadas en exceso distraen y empeoran el rendimiento — hay que usarlas con criterio.

🔧 Cómo se usa
css
.boton {
  background-color: royalblue;
  transition: background-color 0.3s ease, transform 0.2s ease;
  /* Indica QUÉ propiedades animar, CUÁNTO tarda el cambio, y la curva de aceleración */
}

.boton:hover {
  background-color: darkblue;   /* Este cambio ahora ocurrirá de forma suave, no instantánea */
  transform: scale(1.05);        /* Efecto de "crecer" ligeramente al pasar el ratón */
}

@keyframes aparecer {
  from { opacity: 0; transform: translateY(20px); }  /* Estado inicial */
  to   { opacity: 1; transform: translateY(0); }       /* Estado final */
}

.tarjeta {
  animation: aparecer 0.6s ease-out;
  /* Aplica la animación "aparecer" definida arriba, con duración 0.6s */
}

transform es la propiedad clave para animaciones: translate() (mover), scale() (escalar), rotate() (rotar). Es preferible animar transform y opacity frente a otras propiedades porque el navegador las procesa de forma mucho más eficiente (sin recalcular todo el layout).

💻 Ejemplo práctico comentado
css
.tarjeta {
  transition: box-shadow 0.3s ease, transform 0.3s ease;
}

.tarjeta:hover {
  box-shadow: 0 8px 16px rgba(0,0,0,0.2);  /* Sombra más pronunciada al pasar el ratón */
  transform: translateY(-5px);              /* La tarjeta "se eleva" ligeramente */
}
📝 Ejercicios

🟢 Fácil

Crea un botón que cambie suavemente de color de fondo al pasar el ratón, usando transition.

🟡 Medio 2. Añade a una tarjeta un efecto transform: scale() y box-shadow al hacer :hover, con una transición de 0.3s.

🔴 Difícil 3. Crea una animación con @keyframes que haga que un elemento aparezca deslizándose desde la izquierda y con opacidad de 0 a 1 al cargar la página, y aplícala a las tarjetas de tu galería del Tema 20.

Tema 23: Variables CSS (Custom Properties)
🎯 Qué es y para qué sirve

Las variables CSS permiten guardar un valor (un color, una medida...) en un nombre reutilizable, y usarlo en múltiples sitios del CSS. Si cambias la variable, cambia automáticamente en todos los lugares donde se usa.

🤔 Por qué es importante

Sin variables, cambiar el color principal de una web implica buscar y reemplazar ese color en decenas de líneas de CSS. Con variables, se cambia en un solo sitio. Además, son la base para implementar temas (como el modo oscuro).

🔧 Cómo se usa
css
:root {
  /* :root representa el elemento raíz (<html>): es donde se declaran
     las variables "globales" para que estén disponibles en TODO el CSS */
  --color-principal: #2563eb;
  --color-texto: #1f2937;
  --espaciado-base: 16px;
  --radio-borde: 8px;
}

.boton {
  background-color: var(--color-principal);
  /* var() LEE el valor guardado en la variable */
  padding: var(--espaciado-base);
  border-radius: var(--radio-borde);
}

.tarjeta {
  border-radius: var(--radio-borde);
  color: var(--color-texto);
}

Se puede dar un valor de respaldo por si la variable no existe: var(--color-inexistente, black).

💻 Ejemplo práctico comentado
css
:root {
  --color-principal: #10b981;
  --color-fondo: #ffffff;
  --color-fondo-oscuro: #111827;
}

body {
  background-color: var(--color-fondo);
}

/* Ejemplo de "modo oscuro" cambiando solo las variables */
body.oscuro {
  --color-fondo: var(--color-fondo-oscuro);
  --color-principal: #34d399;
}
📝 Ejercicios

🟢 Fácil

Declara 3 variables CSS en :root (color principal, color secundario, espaciado base) y úsalas en al menos 2 elementos distintos.

🟡 Medio 2. Reescribe los estilos de tu galería de tarjetas (Tema 20/22) para que todos los colores y radios de borde usen variables CSS en vez de valores directos.

🔴 Difícil 3. Implementa un cambio de "tema" añadiendo una clase .oscuro al <body> (puedes activarla manualmente en el HTML de momento) que redefina las variables de color, y comprueba que toda la página cambia de aspecto sin tocar ninguna otra regla CSS.

Tema 24: Introducción a frameworks CSS
🎯 Qué es y para qué sirve

Un framework CSS es una biblioteca de estilos y componentes ya hechos (botones, formularios, grids) que aceleran el desarrollo. Los dos más conocidos son Bootstrap (basado en componentes predefinidos) y Tailwind CSS (basado en clases de utilidad muy pequeñas y combinables).

🤔 Por qué es importante

No sustituyen saber CSS — al contrario, para usarlos bien (y sobre todo para personalizarlos o depurarlos) necesitas entender exactamente lo que hemos visto en este bloque. Son útiles para acelerar el desarrollo en proyectos reales, pero conviene saber cuándo tiene sentido usarlos y cuándo es mejor CSS a medida.

🔧 Cómo se usa (a nivel conceptual)
html
<!-- Ejemplo de "estilo Bootstrap": componentes ya hechos, con clases predefinidas -->
<button class="btn btn-primary">Guardar</button>

<!-- Ejemplo de "estilo Tailwind": clases de utilidad muy pequeñas, combinadas directamente -->
<button class="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700">
  Guardar
</button>

Bootstrap ya define visualmente cómo es un botón "primary"; Tailwind te da piezas sueltas (color de fondo, texto blanco, padding, borde redondeado, hover) para que tú compongas el diseño. Ninguno es "mejor" de forma absoluta: depende del proyecto y de cuánto control visual necesites.

📝 Ejercicios (reflexivos y de replicación con CSS puro)

🟢 Fácil

Busca la documentación oficial de Bootstrap (o Tailwind) y replica con tu propio CSS (sin usar el framework) el aspecto de un botón "primary" básico.

🟡 Medio 2. Escribe, en un párrafo, las ventajas e inconvenientes que ves en usar un framework CSS frente a escribir todo el CSS a mano, basándote en lo que has aprendido en los temas 13-23.

🔴 Difícil 3. Replica con tu propio CSS (usando variables CSS del Tema 23 para que sea fácil de mantener) un pequeño "sistema de diseño": 3 variantes de botón (primario, secundario, peligro) y una tarjeta reutilizable, tal y como lo ofrecería un framework, pero construido enteramente por ti.

Tema 25: Metodología BEM y organización de archivos CSS
🎯 Qué es y para qué sirve

BEM (Block, Element, Modifier) es una convención de nombres para clases CSS que evita conflictos y hace el código mucho más legible y mantenible en proyectos grandes.

🤔 Por qué es importante

Sin una convención, en proyectos con muchos archivos y muchas personas, los nombres de clases acaban chocando entre sí o siendo imposibles de entender ("¿qué hace .box2?"). BEM soluciona esto con nombres autoexplicativos.

🔧 Cómo se usa
.bloque { }                  /* Block: un componente independiente, ej: .tarjeta */
.bloque__elemento { }        /* Element: una parte DENTRO de ese bloque, ej: .tarjeta__titulo */
.bloque--modificador { }     /* Modifier: una variante del bloque, ej: .tarjeta--destacada */
html
<div class="tarjeta tarjeta--destacada">
  <h3 class="tarjeta__titulo">Oferta especial</h3>
  <p class="tarjeta__descripcion">Descripción del producto.</p>
  <button class="tarjeta__boton">Comprar</button>
</div>
css
.tarjeta { border: 1px solid #ddd; padding: 16px; }
.tarjeta--destacada { border-color: gold; background-color: #fffbea; }
.tarjeta__titulo { font-size: 1.2rem; margin: 0 0 8px; }
.tarjeta__boton { background-color: var(--color-principal); }

Organización de archivos habitual en proyectos CSS de tamaño medio: un archivo base.css (reset, variables, tipografía global), una carpeta componentes/ (un archivo por componente: boton.css, tarjeta.css), y un layout.css para la estructura general de página.

📝 Ejercicios

🟢 Fácil

Reescribe las clases de tu tarjeta de producto (Tema 19) usando la nomenclatura BEM.

🟡 Medio 2. Crea un componente "alerta" con BEM que tenga 3 modificadores (--info, --exito, --error), cada uno con un color de fondo distinto.

🔴 Difícil 3. Reorganiza todo el CSS que has escrito hasta ahora en este bloque en varios archivos separados conceptualmente (aunque los mantengas físicamente juntos si aún no usas herramientas de construcción): variables/base, tipografía, y un archivo por componente (tarjeta, botón, navbar), y renombra todas las clases siguiendo BEM de forma consistente.

✅ Fin del Bloque B (CSS)

Con este bloque ya sabes maquetar visualmente cualquier estructura HTML: colores, tipografía, layouts con Flexbox y Grid, diseño responsive, animaciones, variables y una metodología de nombrado profesional.

Próximo bloque: Bloque C — JavaScript (temas 26 a 45), donde tus páginas dejarán de ser estáticas y empezarán a reaccionar a lo que hace el usuario.







# 🗂️ SECTOR 1 — Desarrollo Web
## Bloque C: JavaScript — Comportamiento e interactividad

> Aquí es donde por fin aparece la **lógica de programación de verdad**: variables, condicionales, bucles, funciones. JavaScript es el único de los tres lenguajes de este sector que un navegador puede **ejecutar**, no solo interpretar visualmente. Con él, tus páginas dejan de ser estáticas.

---

## Tema 26: Introducción a JavaScript

### 🎯 Qué es y para qué sirve
JavaScript (JS) es un lenguaje de programación que los navegadores pueden ejecutar directamente, y es el único de los "tres pilares web" (HTML, CSS, JS) con lógica real: variables, condiciones, bucles, funciones. Permite reaccionar a eventos del usuario, modificar el HTML/CSS en tiempo real, y comunicarse con servidores.

### 🤔 Por qué es importante
Sin JavaScript, una web es un documento estático: se ve, pero no reacciona. Con JS puedes validar formularios sin recargar la página, mostrar/ocultar contenido, hacer peticiones a servidores (Fetch, tema 39) y construir aplicaciones web completas.

### 🔧 Cómo se usa
```html
<!-- 1) Script interno, dentro del HTML -->
<script>
  console.log("Hola desde JS interno");
</script>

<!-- 2) Script externo (RECOMENDADO): igual que el CSS externo -->
<script src="app.js"></script>

<!-- ¿Dónde colocar el <script>? Dos opciones habituales: -->

<!-- Opción A: justo antes de cerrar </body>, para que el HTML ya exista cuando se ejecute el JS -->
<body>
  ...
  <script src="app.js"></script>
</body>

<!-- Opción B: en el <head>, pero con el atributo defer -->
<head>
  <script src="app.js" defer></script>
  <!-- defer: descarga el script en paralelo, pero espera a que el HTML
       esté completamente cargado antes de ejecutarlo. Es la opción moderna recomendada. -->
</head>
```
`console.log()` es la herramienta más básica y más usada para "ver" lo que hace tu código: imprime un valor en la **consola del navegador** (F12 → pestaña "Console"), sin mostrarse en la página.

### 💻 Ejemplo práctico comentado
```javascript
// app.js
console.log("El archivo JavaScript se ha cargado correctamente");

// alert() muestra una ventana emergente al usuario (úsalo con moderación, es intrusivo)
alert("¡Bienvenido a la página!");
```

### 📝 Ejercicios

**🟢 Fácil**
1. Crea un archivo `app.js`, enlázalo con `defer` desde tu HTML, y haz que imprima un mensaje en la consola.

**🟡 Medio**
2. Haz que tu script muestre un `alert()` con tu nombre al cargar la página, y además imprima en consola la fecha actual usando `console.log(new Date())`.

**🔴 Difícil**
3. Investiga en la consola del navegador (F12) la diferencia entre `console.log()`, `console.warn()` y `console.error()`, y crea un script que use los tres, explicando en comentarios cuándo usarías cada uno en un proyecto real.

---

## Tema 27: Variables y tipos de datos primitivos

### 🎯 Qué es y para qué sirve
Una variable es un "contenedor" con nombre donde guardar un valor para usarlo más adelante. JavaScript tiene tres formas de declarar variables y varios tipos de datos primitivos básicos.

### 🤔 Por qué es importante
Es el concepto más fundamental de cualquier lenguaje de programación: sin variables no se puede guardar ni reutilizar ningún dato.

### 🔧 Cómo se usa
```javascript
let edad = 25;
// let: declara una variable que SÍ se puede reasignar más adelante. Es la opción por defecto.

const nombre = "Ana";
// const: declara una variable que NO se puede reasignar (constante). Úsala siempre que
// el valor no vaya a cambiar; ayuda a evitar errores y deja claro tu intención.

var ciudad = "Madrid";
// var: forma ANTIGUA de declarar variables (antes de 2015). Tiene un comportamiento de
// "scope" más confuso que let/const (lo veremos en el Tema 31). EVITAR en código nuevo.

// Tipos de datos primitivos:
let numero = 42;              // number: tanto enteros como decimales usan el mismo tipo
let decimal = 3.14;           // number
let texto = "Hola";           // string: texto entre comillas simples, dobles o backticks
let esVerdad = true;          // boolean: true o false
let sinValor = null;          // null: "ausencia de valor" asignada deliberadamente
let noDefinida;                // undefined: variable declarada pero SIN valor asignado
console.log(typeof numero);    // typeof devuelve el tipo de dato como texto: "number"
```

### 💻 Ejemplo práctico comentado
```javascript
const PI = 3.14159;          // Constante: su valor nunca cambiará en el programa
let radio = 5;                 // Variable: su valor SÍ puede cambiar
let area = PI * radio * radio; // Cálculo usando ambas variables

console.log("El área es: " + area);  // Concatena texto y número (JS convierte el número a texto)
console.log(typeof radio);            // "number"
console.log(typeof PI);               // "number"

radio = 10;                    // Esto es válido, porque radio se declaró con let
// PI = 3;                     // Esto daría ERROR: no se puede reasignar una const
```

### 📝 Ejercicios

**🟢 Fácil**
1. Declara 3 variables (`let`) con tu nombre, tu edad y tu ciudad, e imprímelas por consola.

**🟡 Medio**
2. Declara una `const` con el precio de un producto y una `let` con la cantidad comprada. Calcula el total (precio × cantidad) e imprímelo con un mensaje descriptivo.

**🔴 Difícil**
3. Declara variables de cada tipo primitivo (number, string, boolean, null, undefined) e imprime, para cada una, tanto su valor como su `typeof`. Explica en un comentario la diferencia práctica entre `null` y `undefined`.

---

## Tema 28: Operadores

### 🎯 Qué es y para qué sirve
Los operadores permiten realizar cálculos, comparar valores y combinar condiciones lógicas.

### 🤔 Por qué es importante
Son la base de cualquier cálculo o decisión que tome tu programa. Entender bien la diferencia entre `==` y `===` evita uno de los bugs más comunes en JavaScript.

### 🔧 Cómo se usa
```javascript
// Aritméticos
let suma = 5 + 3;        // 8
let resta = 5 - 3;        // 2
let mult = 5 * 3;         // 15
let div = 5 / 3;           // 1.666...
let resto = 5 % 3;         // 2 (módulo: resto de la división)
let potencia = 5 ** 2;     // 25

// Comparación
console.log(5 == "5");    // true → == compara solo el VALOR, convirtiendo tipos si hace falta
console.log(5 === "5");   // false → === compara VALOR Y TIPO, sin conversión. USAR SIEMPRE ===
console.log(5 !== "5");   // true → distinto en valor o tipo
console.log(5 > 3);         // true
console.log(5 <= 5);        // true

// Lógicos
console.log(true && false);  // AND: true solo si AMBOS son true → false
console.log(true || false);  // OR: true si AL MENOS UNO es true → true
console.log(!true);           // NOT: invierte el valor → false

// Asignación
let x = 10;
x += 5;   // equivale a: x = x + 5 → x vale 15
x -= 3;   // x = x - 3
x *= 2;   // x = x * 2
```
**Regla de oro:** usa siempre `===` y `!==` en vez de `==` y `!=`, salvo que tengas una razón muy concreta para querer la conversión automática de tipos.

### 💻 Ejemplo práctico comentado
```javascript
let edad = 20;
let tieneCarnet = true;

// Comprobamos dos condiciones a la vez con &&
let puedeConducir = edad >= 18 && tieneCarnet;
console.log(puedeConducir);  // true, porque AMBAS condiciones se cumplen

let esFinDeSemana = false;
let esFestivo = true;
let esDiaLibre = esFinDeSemana || esFestivo;  // true si CUALQUIERA de las dos es true
console.log(esDiaLibre);  // true
```

### 📝 Ejercicios

**🟢 Fácil**
1. Calcula e imprime el resultado de una suma, una resta, una multiplicación y una división entre dos variables numéricas.

**🟡 Medio**
2. Declara dos variables booleanas y muestra por consola el resultado de aplicarles `&&`, `||` y `!` sobre cada una.

**🔴 Difícil**
3. Declara una variable `precio` con valor `"20"` (como TEXTO, no número) y otra `precioNumero` con valor `20`. Compáralas con `==` y con `===`, imprime ambos resultados, y explica en un comentario por qué difieren.

---

## Tema 29: Estructuras condicionales

### 🎯 Qué es y para qué sirve
Permiten que el programa tome **decisiones**: ejecutar un bloque de código u otro según se cumpla o no una condición.

### 🤔 Por qué es importante
Es el mecanismo que da a un programa la capacidad de comportarse de forma distinta según los datos: sin condicionales, un programa siempre haría exactamente lo mismo, sin importar la entrada.

### 🔧 Cómo se usa
```javascript
let nota = 7;

if (nota >= 9) {
  console.log("Sobresaliente");
} else if (nota >= 7) {
  console.log("Notable");
} else if (nota >= 5) {
  console.log("Aprobado");
} else {
  console.log("Suspenso");
}
// Se evalúan las condiciones EN ORDEN, y se ejecuta SOLO el primer bloque cuya condición sea true.

// switch: alternativa cuando comparamos UNA misma variable contra varios valores concretos
let dia = "lunes";
switch (dia) {
  case "lunes":
    console.log("Empieza la semana");
    break;   // break es OBLIGATORIO: sin él, se seguiría ejecutando el siguiente case
  case "viernes":
    console.log("¡Casi fin de semana!");
    break;
  default:
    console.log("Día normal");
}
```

### 💻 Ejemplo práctico comentado
```javascript
let edad = 16;

if (edad < 13) {
  console.log("Eres un niño");
} else if (edad < 18) {
  console.log("Eres un adolescente");
} else {
  console.log("Eres un adulto");
}

// Operador ternario: forma corta de un if/else que devuelve un VALOR
let mensaje = edad >= 18 ? "Puedes votar" : "Aún no puedes votar";
console.log(mensaje);
```

### 📝 Ejercicios

**🟢 Fácil**
1. Escribe un `if/else` que compruebe si un número guardado en una variable es par o impar (usando el operador `%`).

**🟡 Medio**
2. Escribe un `if/else if/else` que, dado un número del 1 al 7 (día de la semana), imprima el nombre del día correspondiente.

**🔴 Difícil**
3. Crea un pequeño "clasificador de IMC": a partir de dos variables (`peso` en kg y `altura` en metros), calcula el índice de masa corporal (`peso / (altura*altura)`) y usa condicionales anidados para imprimir "bajo peso", "normal", "sobrepeso" u "obesidad" según los rangos estándar. Usa también un `switch` para, dado un número del 1 al 4, imprimir el nombre de la categoría correspondiente.

---

## Tema 30: Bucles

### 🎯 Qué es y para qué sirve
Los bucles repiten un bloque de código varias veces, evitando escribir el mismo código a mano una y otra vez.

### 🤔 Por qué es importante
Prácticamente cualquier tarea real (recorrer una lista de productos, validar cada campo de un formulario, procesar cada elemento de una respuesta del servidor) requiere repetir una acción sobre varios elementos.

### 🔧 Cómo se usa
```javascript
// for: cuando sabes cuántas veces (o el rango) quieres repetir
for (let i = 0; i < 5; i++) {
  // i = 0 (inicio); i < 5 (condición de continuar); i++ (qué cambia en cada vuelta)
  console.log("Vuelta número " + i);
}

// while: repite MIENTRAS se cumpla una condición (no sabes de antemano cuántas veces)
let contador = 0;
while (contador < 3) {
  console.log("Contador: " + contador);
  contador++;   // IMPRESCINDIBLE modificar la condición dentro del bucle, o será infinito
}

// do-while: como while, pero se ejecuta AL MENOS una vez, incluso si la condición es false desde el inicio
let intentos = 0;
do {
  console.log("Intento: " + intentos);
  intentos++;
} while (intentos < 0);  // Aunque la condición sea falsa desde el inicio, esto se ejecuta 1 vez

// for...of: recorre los VALORES de un array (lo veremos en detalle en el Tema 32)
let frutas = ["manzana", "pera", "uva"];
for (const fruta of frutas) {
  console.log(fruta);
}

// break y continue
for (let i = 0; i < 10; i++) {
  if (i === 5) break;     // Sale del bucle por completo al llegar a 5
  if (i % 2 === 0) continue;  // Salta a la siguiente vuelta sin ejecutar el resto del bloque
  console.log(i);   // Solo imprime los impares antes de llegar a 5: 1, 3
}
```

### 💻 Ejemplo práctico comentado
```javascript
// Suma de los números del 1 al 10 usando un bucle for
let suma = 0;
for (let i = 1; i <= 10; i++) {
  suma += i;   // equivale a: suma = suma + i
}
console.log("La suma es: " + suma);  // 55

// Tabla de multiplicar del 5
for (let i = 1; i <= 10; i++) {
  console.log("5 x " + i + " = " + (5 * i));
}
```

### 📝 Ejercicios

**🟢 Fácil**
1. Usa un bucle `for` para imprimir los números del 1 al 20.

**🟡 Medio**
2. Usa un bucle `while` para imprimir solo los números pares entre 1 y 30.

**🔴 Difícil**
3. Escribe un programa que calcule si un número es primo, recorriendo con un bucle `for` todos los divisores posibles y usando `break` en cuanto encuentres un divisor exacto (aparte del 1 y el propio número). Pruébalo con al menos 5 números distintos guardados en un array y recorridos con `for...of`.

---

## Tema 31: Funciones

### 🎯 Qué es y para qué sirve
Una función es un bloque de código reutilizable, al que se le puede dar un nombre, que puede recibir datos de entrada (parámetros) y devolver un resultado.

### 🤔 Por qué es importante
Las funciones son el pilar de un código organizado: evitan repetir lógica, permiten dividir un problema grande en partes pequeñas y manejables, y son la base de casi todo lo que veremos después.

### 🔧 Cómo se usa
```javascript
// 1) Declaración de función (function declaration)
function saludar(nombre) {
  return "Hola, " + nombre;
  // return DEVUELVE un valor y TERMINA la ejecución de la función en ese punto
}
console.log(saludar("Ana"));   // "Hola, Ana"

// 2) Expresión de función (function expression): se guarda en una variable
const saludar2 = function(nombre) {
  return "Hola, " + nombre;
};

// 3) Arrow function (función flecha): sintaxis moderna y más corta, MUY usada hoy en día
const saludar3 = (nombre) => {
  return "Hola, " + nombre;
};

// Si el cuerpo es una sola línea con return, se puede simplificar aún más:
const saludar4 = nombre => "Hola, " + nombre;

// Parámetros por defecto: se usan si no se pasa ese argumento al llamar la función
function saludarConDefecto(nombre = "invitado") {
  return "Hola, " + nombre;
}
console.log(saludarConDefecto());  // "Hola, invitado"

// Scope (ámbito): una variable declarada DENTRO de una función no existe fuera de ella
function ejemploScope() {
  let variableLocal = "solo existo aquí dentro";
  console.log(variableLocal);
}
// console.log(variableLocal);  // ERROR: variableLocal no está definida fuera de la función
```

### 💻 Ejemplo práctico comentado
```javascript
// Función que calcula el precio final con IVA
function calcularPrecioConIVA(precioBase, porcentajeIVA = 21) {
  const iva = precioBase * (porcentajeIVA / 100);
  return precioBase + iva;
}

console.log(calcularPrecioConIVA(100));      // Usa el IVA por defecto (21): 121
console.log(calcularPrecioConIVA(100, 10));  // Usa un IVA distinto: 110

// La misma función, como arrow function
const calcularPrecioConIVA2 = (precioBase, porcentajeIVA = 21) => {
  const iva = precioBase * (porcentajeIVA / 100);
  return precioBase + iva;
};
```

### 📝 Ejercicios

**🟢 Fácil**
1. Crea una función `esPar(numero)` que devuelva `true` o `false` según si el número es par.

**🟡 Medio**
2. Crea una función `calcularMedia(a, b, c)` que reciba 3 notas y devuelva su media, y otra función `esAprobado(media)` que use el resultado de la primera para devolver `true`/`false` si la media es igual o superior a 5.

**🔴 Difícil**
3. Crea una función `calcularDescuento(precio, porcentaje = 10)` con un parámetro por defecto, y una función `esBuenaOferta(precioOriginal, precioConDescuento)` que devuelva `true` si el ahorro supera el 20%. Combínalas en un pequeño programa que pruebe al menos 3 casos distintos, usando arrow functions en al menos una de ellas.

---

## Tema 32: Arrays y sus métodos

### 🎯 Qué es y para qué sirve
Un array es una lista ordenada de valores. Es una de las estructuras de datos más usadas en cualquier programa, y JavaScript ofrece métodos muy potentes para trabajar con ellos sin necesidad de bucles manuales en la mayoría de los casos.

### 🤔 Por qué es importante
Casi cualquier dato "real" (una lista de productos, de usuarios, de resultados de una API) llega en forma de array. Dominar `map`, `filter` y `reduce` es imprescindible para trabajar con datos de forma moderna y legible.

### 🔧 Cómo se usa
```javascript
let numeros = [10, 20, 30, 40, 50];

console.log(numeros[0]);        // 10 → acceso por índice, empezando en 0
console.log(numeros.length);     // 5 → cantidad de elementos

numeros.push(60);                // Añade un elemento AL FINAL
numeros.pop();                    // Elimina y devuelve el ÚLTIMO elemento
numeros.unshift(5);               // Añade un elemento AL PRINCIPIO
numeros.shift();                  // Elimina y devuelve el PRIMER elemento

// map: crea un NUEVO array transformando cada elemento
let dobles = numeros.map(n => n * 2);
console.log(dobles);   // [20, 40, 60, 80, 100]

// filter: crea un NUEVO array con solo los elementos que cumplen una condición
let mayoresA25 = numeros.filter(n => n > 25);
console.log(mayoresA25);  // [30, 40, 50]

// reduce: "reduce" todo el array a UN SOLO valor (acumulador)
let sumaTotal = numeros.reduce((acumulador, actual) => acumulador + actual, 0);
console.log(sumaTotal);   // suma de todos los elementos, partiendo de 0

// forEach: ejecuta una función por cada elemento, sin crear un nuevo array (solo para "hacer algo")
numeros.forEach(n => console.log("Número: " + n));

// find: devuelve el PRIMER elemento que cumple la condición (o undefined si ninguno)
let encontrado = numeros.find(n => n > 25);

// includes: comprueba si un valor existe en el array
console.log(numeros.includes(30));  // true
```

### 💻 Ejemplo práctico comentado
```javascript
const productos = [
  { nombre: "Camiseta", precio: 15 },
  { nombre: "Pantalón", precio: 35 },
  { nombre: "Zapatos", precio: 60 },
];

// Obtener solo los nombres, usando map
const nombres = productos.map(p => p.nombre);
console.log(nombres);   // ["Camiseta", "Pantalón", "Zapatos"]

// Filtrar los productos con precio superior a 20
const caros = productos.filter(p => p.precio > 20);
console.log(caros);

// Sumar el precio total de todos los productos
const total = productos.reduce((acc, p) => acc + p.precio, 0);
console.log("Total: " + total);
```

### 📝 Ejercicios

**🟢 Fácil**
1. Crea un array de 5 números y usa `map` para crear un nuevo array con cada número al cuadrado.

**🟡 Medio**
2. Dado un array de nombres, usa `filter` para quedarte solo con los que tengan más de 4 letras, y `forEach` para imprimir cada uno con un mensaje personalizado.

**🔴 Difícil**
3. Dado un array de objetos `{ nombre, edad }` con al menos 5 personas, usa `filter` para quedarte solo con los mayores de edad, `map` para transformar el resultado en un array de solo nombres, y `reduce` para calcular la edad media de TODAS las personas del array original.

---

## Tema 33: Objetos y su manipulación

### 🎯 Qué es y para qué sirve
Un objeto agrupa datos relacionados en pares clave-valor. Mientras un array ordena datos por posición (índice), un objeto los organiza por nombre (clave), lo que resulta mucho más expresivo para representar "cosas" del mundo real (una persona, un producto, un coche...).

### 🤔 Por qué es importante
Prácticamente toda la información que viaja por internet (respuestas de APIs, configuración, formularios) se representa como objetos (o listas de objetos). Además, es la base de la programación orientada a objetos en JS (Tema 42).

### 🔧 Cómo se usa
```javascript
const persona = {
  nombre: "Carlos",
  edad: 30,
  esEstudiante: false,
  saludar: function() {              // los objetos también pueden contener funciones (métodos)
    return "Hola, soy " + this.nombre;
    // this se refiere AL PROPIO OBJETO donde se define el método
  }
};

console.log(persona.nombre);          // Acceso con notación de punto
console.log(persona["edad"]);         // Acceso con notación de corchetes (útil si la clave es dinámica)
console.log(persona.saludar());       // Llama al método

persona.edad = 31;                    // Modifica una propiedad existente
persona.ciudad = "Sevilla";           // Añade una propiedad nueva
delete persona.esEstudiante;          // Elimina una propiedad

// Recorrer las claves de un objeto
for (const clave in persona) {
  console.log(clave + ": " + persona[clave]);
}

// Object.keys, Object.values, Object.entries
console.log(Object.keys(persona));     // Array con todas las claves
console.log(Object.values(persona));   // Array con todos los valores
```

### 💻 Ejemplo práctico comentado
```javascript
const producto = {
  nombre: "Portátil",
  precio: 899,
  stock: 12,
  disponible: function() {
    return this.stock > 0;   // Comprueba si hay unidades disponibles
  }
};

console.log(producto.nombre);        // "Portátil"
console.log(producto.disponible());  // true

producto.stock = 0;                   // Actualizamos el stock
console.log(producto.disponible());  // false, porque ahora this.stock ya no es > 0
```

### 📝 Ejercicios

**🟢 Fácil**
1. Crea un objeto `coche` con propiedades `marca`, `modelo` y `año`, e imprime cada una usando notación de punto.

**🟡 Medio**
2. Crea un objeto `cuentaBancaria` con `saldo` y dos métodos: `ingresar(cantidad)` que sume al saldo, y `retirar(cantidad)` que reste (comprobando que no quede negativo).

**🔴 Difícil**
3. Crea un objeto `biblioteca` que contenga un array de libros (cada libro un objeto con `titulo`, `autor`, `prestado`), y añade métodos al propio objeto biblioteca: `prestarLibro(titulo)` que marque un libro como prestado, y `librosDisponibles()` que devuelva (usando `filter`) solo los libros no prestados.

---

## Tema 34: Strings y sus métodos

### 🎯 Qué es y para qué sirve
Las cadenas de texto (strings) tienen numerosos métodos incorporados para buscar, transformar, dividir y combinar texto.

### 🤔 Por qué es importante
Validar formularios, mostrar mensajes dinámicos, o procesar texto proveniente de un usuario o una API son tareas constantes en cualquier aplicación real.

### 🔧 Cómo se usa
```javascript
let texto = "  Hola Mundo  ";

console.log(texto.length);              // longitud de la cadena, incluyendo espacios
console.log(texto.trim());               // quita espacios al principio y al final
console.log(texto.toUpperCase());        // "  HOLA MUNDO  "
console.log(texto.toLowerCase());        // "  hola mundo  "
console.log(texto.includes("Mundo"));    // true: comprueba si contiene un fragmento
console.log(texto.trim().startsWith("Hola"));  // true
console.log(texto.replace("Hola", "Adiós"));   // reemplaza la PRIMERA coincidencia

let frase = "manzana,pera,uva";
console.log(frase.split(","));            // divide el texto en un ARRAY, usando la coma como separador
// → ["manzana", "pera", "uva"]

let palabras = ["Hola", "a", "todos"];
console.log(palabras.join(" "));          // une un array en un texto, usando el separador indicado
// → "Hola a todos"

console.log("Hola".slice(0, 2));          // "Ho" → extrae desde el índice 0 hasta el 2 (sin incluir)

// Template literals (backticks): forma moderna de combinar texto y variables
let nombre = "Laura";
let edad = 28;
console.log(`Me llamo ${nombre} y tengo ${edad} años.`);
// Mucho más legible que: "Me llamo " + nombre + " y tengo " + edad + " años."
```

### 💻 Ejemplo práctico comentado
```javascript
function normalizarUsuario(textoIngresado) {
  return textoIngresado.trim().toLowerCase();
  // trim() quita espacios accidentales, toLowerCase() evita que "Ana" y "ana" se traten como distintos
}

console.log(normalizarUsuario("   Ana   "));   // "ana"

let email = "usuario@ejemplo.com";
let [usuario, dominio] = email.split("@");   // split + destructuring (lo veremos formalmente en el Tema 41)
console.log(`Usuario: ${usuario}, Dominio: ${dominio}`);
```

### 📝 Ejercicios

**🟢 Fácil**
1. Dado un string con espacios de más al principio y al final, límpialo con `trim()` y conviértelo a mayúsculas.

**🟡 Medio**
2. Dado un string `"Nombre-Apellido-Ciudad"`, sepáralo con `split("-")` en un array, y luego vuelve a unirlo con `join(" | ")`.

**🔴 Difícil**
3. Crea una función `validarEmail(texto)` que use `includes("@")` y `includes(".")` para hacer una validación básica (sin expresiones regulares todavía, eso lo veremos en Python), y una función `formatearNombreCompleto(nombre, apellido)` que use template literals para devolver `"Apellido, Nombre"` con la primera letra de cada uno en mayúscula.

---

## Tema 35: El DOM — selección y manipulación de elementos

### 🎯 Qué es y para qué sirve
El DOM (**Document Object Model**) es la representación en memoria del HTML de la página, como una estructura de objetos que JavaScript puede leer y modificar. Es el puente que conecta el JavaScript con lo que el usuario ve en pantalla.

### 🤔 Por qué es importante
Es el concepto que hace posible TODA la interactividad de una web: sin manipular el DOM, JavaScript no podría cambiar ni un solo píxel de lo que el usuario ve.

### 🔧 Cómo se usa
```javascript
// SELECCIONAR elementos
const titulo = document.querySelector("h1");          // El PRIMER elemento que coincida con el selector CSS
const parrafos = document.querySelectorAll("p");        // TODOS los elementos que coincidan (NodeList)
const porId = document.getElementById("miId");           // Por id (más rápido, pero menos flexible)

// LEER y MODIFICAR contenido
console.log(titulo.textContent);      // Lee el texto (sin HTML) dentro del elemento
titulo.textContent = "Nuevo título";  // Cambia el texto
titulo.innerHTML = "<em>Título</em>"; // Cambia el contenido INTERPRETANDO HTML (cuidado con datos de usuarios: riesgo de seguridad)

// MODIFICAR estilos y clases
titulo.style.color = "blue";           // Aplica un estilo directamente (equivalente a inline CSS)
titulo.classList.add("destacado");     // Añade una clase CSS
titulo.classList.remove("oculto");     // Quita una clase
titulo.classList.toggle("activo");     // La añade si no está, la quita si ya está

// MODIFICAR atributos
const imagen = document.querySelector("img");
imagen.setAttribute("src", "nueva-imagen.jpg");
console.log(imagen.getAttribute("alt"));

// CREAR y AÑADIR elementos nuevos
const nuevoParrafo = document.createElement("p");   // Crea el elemento (todavía no está en la página)
nuevoParrafo.textContent = "Soy un párrafo nuevo";
document.body.appendChild(nuevoParrafo);              // Lo añade al final del <body>

// ELIMINAR elementos
nuevoParrafo.remove();
```

### 💻 Ejemplo práctico comentado
```javascript
// Selecciona el elemento con id="contador" y actualiza su contenido
const contador = document.getElementById("contador");
let valor = 0;

function incrementar() {
  valor++;                             // Aumenta la variable en memoria
  contador.textContent = valor;        // Refleja el cambio en la pantalla
}
```

### 📝 Ejercicios

**🟢 Fácil**
1. Selecciona el `<h1>` de tu página con `querySelector` y cambia su texto usando JavaScript.

**🟡 Medio**
2. Crea un `<p id="mensaje"></p>` vacío en tu HTML y, desde JavaScript, escribe dentro un texto dinámico usando `textContent`. Añádele también una clase CSS con `classList.add()`.

**🔴 Difícil**
3. Crea desde JavaScript (con `createElement` y `appendChild`) una lista `<ul>` completa a partir de un array de nombres, generando un `<li>` por cada nombre del array, sin escribir ningún `<li>` a mano en el HTML.

---

## Tema 36: Eventos

### 🎯 Qué es y para qué sirve
Un evento es una acción que ocurre en la página (un clic, pulsar una tecla, enviar un formulario) a la que JavaScript puede "escuchar" y reaccionar.

### 🤔 Por qué es importante
Es el mecanismo central de la interactividad: sin eventos, JavaScript solo podría ejecutarse una vez al cargar la página, sin reaccionar nunca a lo que hace el usuario.

### 🔧 Cómo se usa
```javascript
const boton = document.querySelector("#miBoton");

boton.addEventListener("click", function() {
  console.log("¡Botón pulsado!");
});
// addEventListener("evento", función): registra QUÉ función ejecutar cuando ocurra ese evento

// Con arrow function (forma moderna habitual)
boton.addEventListener("click", () => {
  console.log("¡Botón pulsado (arrow)!");
});

// El objeto "event" contiene información sobre el evento ocurrido
boton.addEventListener("click", (event) => {
  console.log(event.target);   // El elemento exacto que disparó el evento
});

// Eventos de teclado
document.addEventListener("keydown", (event) => {
  console.log("Tecla pulsada: " + event.key);
});

// Eventos de formulario
const formulario = document.querySelector("form");
formulario.addEventListener("submit", (event) => {
  event.preventDefault();  // IMPIDE que el formulario recargue la página (comportamiento por defecto)
  console.log("Formulario enviado sin recargar la página");
});
```
**Propagación de eventos:** cuando haces clic en un elemento anidado dentro de otros, el evento "burbujea" (bubbling) hacia arriba por todos sus ancestros. `event.stopPropagation()` detiene esa propagación si es necesario.

### 💻 Ejemplo práctico comentado
```javascript
const boton = document.querySelector("#incrementar");
const contador = document.querySelector("#contador");
let valor = 0;

boton.addEventListener("click", () => {
  valor++;                        // Cada clic incrementa la variable
  contador.textContent = valor;    // Y actualiza lo que se ve en pantalla
});
```

### 📝 Ejercicios

**🟢 Fácil**
1. Crea un botón que, al hacer clic, muestre un `alert()` con un mensaje.

**🟡 Medio**
2. Crea un contador con dos botones ("+1" y "-1") que sumen y resten sobre un número mostrado en pantalla, usando `addEventListener` en ambos.

**🔴 Difícil**
3. Crea un formulario con un campo de texto y un botón de envío. Usa `addEventListener("submit", ...)` con `event.preventDefault()` para evitar que la página recargue, y en su lugar, añade el texto introducido como un nuevo `<li>` a una lista `<ul>` en pantalla (combinando lo aprendido en el Tema 35).

---

## Tema 37: Formularios y validación con JavaScript

### 🎯 Qué es y para qué sirve
Aunque HTML5 ya ofrece validación básica (Tema 8, Bloque A), JavaScript permite validaciones más complejas y personalizadas, y leer/procesar los datos introducidos antes de enviarlos.

### 🤔 Por qué es importante
La validación con JavaScript permite dar feedback inmediato y específico al usuario (por ejemplo, "la contraseña debe tener al menos una mayúscula"), algo que HTML5 por sí solo no puede expresar.

### 🔧 Cómo se usa
```javascript
const formulario = document.querySelector("#formRegistro");

formulario.addEventListener("submit", (event) => {
  event.preventDefault();

  // .value lee el contenido actual de un input
  const usuario = document.querySelector("#usuario").value;
  const clave = document.querySelector("#clave").value;

  let errores = [];

  if (usuario.trim() === "") {
    errores.push("El usuario no puede estar vacío");
  }
  if (clave.length < 8) {
    errores.push("La contraseña debe tener al menos 8 caracteres");
  }

  if (errores.length > 0) {
    console.log("Errores encontrados:", errores);
    // Aquí normalmente mostraríamos los errores en el DOM, no solo en consola
  } else {
    console.log("Formulario válido, se podría enviar");
  }
});
```

### 💻 Ejemplo práctico comentado
```javascript
const inputEdad = document.querySelector("#edad");
const mensajeError = document.querySelector("#error-edad");

inputEdad.addEventListener("input", () => {
  // "input" se dispara CADA VEZ que el usuario escribe algo (más inmediato que "change")
  const valor = Number(inputEdad.value);   // Convierte el texto del input a número

  if (valor < 18) {
    mensajeError.textContent = "Debes ser mayor de edad";
  } else {
    mensajeError.textContent = "";          // Limpia el mensaje si ya es válido
  }
});
```

### 📝 Ejercicios

**🟢 Fácil**
1. Crea un formulario con un campo de email y, al enviarlo, comprueba con JavaScript (usando `includes("@")`) si parece válido, mostrando el resultado por consola.

**🟡 Medio**
2. Crea un formulario de registro con usuario y contraseña, y muestra (en un `<p>` del DOM, no solo por consola) un mensaje de error si la contraseña tiene menos de 8 caracteres.

**🔴 Difícil**
3. Crea un formulario completo (nombre, email, contraseña, confirmar contraseña) y, al enviarlo, valida con JavaScript: que ningún campo esté vacío, que el email contenga "@" y ".", que la contraseña tenga al menos 8 caracteres, y que ambas contraseñas coincidan. Muestra todos los errores encontrados en una lista dentro del DOM, sin usar `alert()`.

---

## Tema 38: JSON

### 🎯 Qué es y para qué sirve
JSON (**JavaScript Object Notation**) es un formato de texto para representar datos estructurados (objetos y arrays), y es el formato estándar en el que viaja la información entre un navegador y un servidor.

### 🤔 Por qué es importante
Prácticamente cualquier API con la que trabajarás (Tema 39 y 44) envía y recibe datos en formato JSON. Saber convertir entre JSON (texto) y objetos JavaScript (en memoria) es imprescindible.

### 🔧 Cómo se usa
```javascript
const persona = { nombre: "Marta", edad: 27, activo: true };

// De objeto JavaScript A texto JSON (para enviar datos, o guardarlos en localStorage)
const textoJSON = JSON.stringify(persona);
console.log(textoJSON);          // '{"nombre":"Marta","edad":27,"activo":true}'
console.log(typeof textoJSON);   // "string" → ¡Ojo! ahora es solo texto, no un objeto

// De texto JSON A objeto JavaScript (para poder usar sus propiedades de nuevo)
const objetoDeVuelta = JSON.parse(textoJSON);
console.log(objetoDeVuelta.nombre);   // "Marta"
console.log(typeof objetoDeVuelta);   // "object"

// JSON.stringify también acepta un array de objetos
const productos = [{ nombre: "Libro", precio: 10 }, { nombre: "Lápiz", precio: 1 }];
console.log(JSON.stringify(productos));
```
**Diferencia clave:** JSON es siempre **texto**; un objeto JavaScript es una **estructura en memoria**. `stringify` convierte objeto → texto, `parse` convierte texto → objeto.

### 💻 Ejemplo práctico comentado
```javascript
const configuracion = {
  tema: "oscuro",
  idioma: "es",
  notificaciones: true
};

// Guardamos la configuración como texto JSON (necesario para localStorage, Tema 40)
const configComoTexto = JSON.stringify(configuracion);
console.log(configComoTexto);

// La recuperamos y la convertimos de nuevo en un objeto usable
const configRecuperada = JSON.parse(configComoTexto);
console.log(configRecuperada.tema);  // "oscuro"
```

### 📝 Ejercicios

**🟢 Fácil**
1. Crea un objeto con 3 propiedades, conviértelo a JSON con `JSON.stringify()` e imprime el resultado.

**🟡 Medio**
2. Convierte de vuelta el JSON del ejercicio anterior a objeto con `JSON.parse()`, y accede a una de sus propiedades para comprobar que funciona.

**🔴 Difícil**
3. Crea un array de 3 objetos "tarea" (cada una con `titulo` y `completada`), conviértelo a JSON, imprime el texto resultante, y luego "recupéralo" con `JSON.parse()` y usa `filter` (Tema 32) sobre el resultado para mostrar solo las tareas NO completadas.

---

## Tema 39: Asincronía — callbacks, promesas, async/await y Fetch API

### 🎯 Qué es y para qué sirve
Muchas operaciones (pedir datos a un servidor, esperar una respuesta) tardan tiempo y no deben "bloquear" el resto del programa mientras se completan. JavaScript resuelve esto con código **asíncrono**: el programa sigue funcionando mientras espera el resultado, y "reacciona" cuando ese resultado llega.

### 🤔 Por qué es importante
Es uno de los conceptos más importantes (y más confusos al principio) de JavaScript. Es imprescindible para consumir cualquier API real (Tema 44), y entender bien `async/await` evita gran parte de los errores típicos de principiante.

### 🔧 Cómo se usa
```javascript
// PROMESA: representa un valor que estará disponible en el FUTURO (éxito o error)
function esperar(segundos) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve("¡Han pasado " + segundos + " segundos!");
      // resolve(valor): la promesa se cumple con éxito, con ese valor
      // reject(error): la promesa falla, con ese motivo de error
    }, segundos * 1000);
  });
}

// Consumir una promesa con .then()/.catch() (forma "clásica")
esperar(2).then((mensaje) => {
  console.log(mensaje);
}).catch((error) => {
  console.log("Hubo un error: " + error);
});

// Consumir una promesa con async/await (forma MODERNA, más legible, recomendada)
async function ejemploAsync() {
  // await "pausa" la función (sin bloquear el resto del programa) hasta que la promesa se resuelva
  const mensaje = await esperar(2);
  console.log(mensaje);
}
ejemploAsync();

// FETCH API: hace peticiones HTTP a servidores/APIs, y devuelve una promesa
async function obtenerDatos() {
  try {
    const respuesta = await fetch("https://api.ejemplo.com/datos");
    // fetch() devuelve la respuesta "cruda"; hay que convertirla explícitamente a JSON
    const datos = await respuesta.json();
    console.log(datos);
  } catch (error) {
    console.log("Error en la petición: " + error);
    // try/catch (Tema 43) captura cualquier error que ocurra durante el await
  }
}
```

### 💻 Ejemplo práctico comentado
```javascript
async function cargarUsuario(id) {
  try {
    const respuesta = await fetch(`https://jsonplaceholder.typicode.com/users/${id}`);
    if (!respuesta.ok) {
      // respuesta.ok es false si el servidor devolvió un error (404, 500...)
      throw new Error("Usuario no encontrado");
    }
    const usuario = await respuesta.json();
    console.log(usuario.name);
  } catch (error) {
    console.log("Ocurrió un problema: " + error.message);
  }
}

cargarUsuario(1);
```

### 📝 Ejercicios

**🟢 Fácil**
1. Crea una función `async` que use `await` sobre una promesa creada con `setTimeout` (como en el ejemplo `esperar`), y muestre un mensaje tras 2 segundos.

**🟡 Medio**
2. Usa `fetch()` para pedir datos a `https://jsonplaceholder.typicode.com/users/1` (una API pública de pruebas) y muestra por consola el nombre del usuario recibido, usando `async/await` y `try/catch`.

**🔴 Difícil**
3. Crea una función `async` que pida a `https://jsonplaceholder.typicode.com/posts` (una lista de publicaciones), y usa lo aprendido en el Tema 32 (`filter`, `map`) sobre el array de resultados para mostrar solo los títulos de las primeras 5 publicaciones cuyo `userId` sea igual a 1. Maneja correctamente los errores con `try/catch`.

---

## Tema 40: LocalStorage y SessionStorage

### 🎯 Qué es y para qué sirve
Son dos mecanismos del navegador para **guardar datos de forma persistente** en el propio dispositivo del usuario, sin necesidad de un servidor.

### 🤔 Por qué es importante
Permiten que una aplicación web "recuerde" cosas entre visitas (preferencias, contenido de un carrito, una lista de tareas) sin necesidad todavía de una base de datos ni backend.

### 🔧 Cómo se usa
```javascript
// localStorage: persiste INDEFINIDAMENTE, incluso si se cierra el navegador
localStorage.setItem("tema", "oscuro");         // Guarda un valor (SIEMPRE como texto)
console.log(localStorage.getItem("tema"));        // Recupera el valor: "oscuro"
localStorage.removeItem("tema");                   // Elimina esa clave concreta
localStorage.clear();                               // Elimina TODO lo guardado

// sessionStorage: funciona IGUAL, pero se borra al cerrar la pestaña/navegador
sessionStorage.setItem("sesionActiva", "true");

// Como localStorage solo guarda TEXTO, para guardar objetos hay que combinarlo con JSON (Tema 38)
const tarea = { titulo: "Comprar pan", completada: false };
localStorage.setItem("tarea1", JSON.stringify(tarea));       // Objeto → texto JSON → localStorage

const tareaRecuperada = JSON.parse(localStorage.getItem("tarea1"));  // localStorage → texto → objeto de nuevo
console.log(tareaRecuperada.titulo);   // "Comprar pan"
```

### 💻 Ejemplo práctico comentado
```javascript
function guardarTareas(listaDeTareas) {
  // Guarda un array completo de tareas como JSON
  localStorage.setItem("tareas", JSON.stringify(listaDeTareas));
}

function cargarTareas() {
  const datos = localStorage.getItem("tareas");
  // Si no hay nada guardado todavía, devolvemos un array vacío en vez de null
  return datos ? JSON.parse(datos) : [];
}

let tareas = cargarTareas();
tareas.push({ titulo: "Estudiar JavaScript", completada: false });
guardarTareas(tareas);
```

### 📝 Ejercicios

**🟢 Fácil**
1. Guarda tu nombre en `localStorage`, recupéralo con `getItem` e imprímelo por consola.

**🟡 Medio**
2. Guarda un objeto (por ejemplo, tus preferencias de usuario) en `localStorage` usando `JSON.stringify`, y recupéralo con `JSON.parse`, comprobando que sus propiedades siguen accesibles.

**🔴 Difícil**
3. Combina esto con el Tema 36 (eventos) y el Tema 35 (DOM): crea una pequeña lista de tareas donde, al añadir una tarea desde un formulario, se guarde automáticamente en `localStorage` (como array de objetos), y al recargar la página, la lista se recupere y se muestre de nuevo en el DOM sin que el usuario tenga que volver a escribirla.

---

## Tema 41: ES6+ — características modernas de JavaScript

### 🎯 Qué es y para qué sirve
Desde 2015 (ES6), JavaScript incorpora características que hacen el código más corto, claro y expresivo. Ya hemos usado algunas (`let/const`, arrow functions, template literals); aquí las repasamos junto a otras igual de importantes.

### 🤔 Por qué es importante
El JavaScript moderno (el que verás en cualquier proyecto o tutorial actual) usa estas características constantemente. Sin conocerlas, mucho código real resulta indescifrable.

### 🔧 Cómo se usa
```javascript
// DESTRUCTURING: extraer valores de arrays/objetos en variables individuales, de un solo golpe
const persona = { nombre: "Iván", edad: 40, ciudad: "Bilbao" };
const { nombre, edad } = persona;      // Crea variables nombre y edad directamente
console.log(nombre, edad);              // "Iván" 40

const numeros = [1, 2, 3];
const [primero, segundo] = numeros;     // Igual, pero para arrays, por posición
console.log(primero, segundo);          // 1 2

// SPREAD (...): "expande" los elementos de un array/objeto
const numeros2 = [...numeros, 4, 5];    // Copia numeros y añade 4 y 5: [1,2,3,4,5]
const personaCopia = { ...persona, edad: 41 };  // Copia persona pero sobrescribe edad

// REST (...): agrupa argumentos "sueltos" en un array, dentro de una función
function sumarTodos(...nums) {
  return nums.reduce((acc, n) => acc + n, 0);
}
console.log(sumarTodos(1, 2, 3, 4));    // 10, sin importar cuántos argumentos se pasen

// MÓDULOS: dividir el código en varios archivos
// archivo utilidades.js:
//   export function sumar(a, b) { return a + b; }
//   export const PI = 3.14;
// archivo app.js:
//   import { sumar, PI } from "./utilidades.js";
```

### 💻 Ejemplo práctico comentado
```javascript
function crearResumenProducto({ nombre, precio, stock }) {
  // Destructuring DIRECTAMENTE en los parámetros de la función
  return `${nombre}: ${precio}€ (${stock} unidades disponibles)`;
}

const producto = { nombre: "Teclado", precio: 45, stock: 8 };
console.log(crearResumenProducto(producto));

const productoConDescuento = { ...producto, precio: producto.precio * 0.9 };
console.log(productoConDescuento);
```

### 📝 Ejercicios

**🟢 Fácil**
1. Dado un objeto `persona` con `nombre`, `edad` y `ciudad`, usa destructuring para crear variables individuales para cada propiedad.

**🟡 Medio**
2. Usa el operador spread para combinar dos arrays de números en uno solo, y crea una copia de un objeto modificando solo una de sus propiedades sin alterar el original.

**🔴 Difícil**
3. Crea una función `resumenCompra(...productos)` que use rest parameters para aceptar cualquier cantidad de objetos `{nombre, precio}`, y usando `reduce` (Tema 32) devuelva el precio total. Después, separa esa función en un archivo `utilidades.js` usando `export`, e impórtala desde tu `app.js` con `import`.

---

## Tema 42: Programación orientada a objetos en JavaScript

### 🎯 Qué es y para qué sirve
JavaScript permite definir "plantillas" (clases) para crear objetos con la misma estructura y comportamiento, siguiendo el paradigma de la Programación Orientada a Objetos (POO), que profundizaremos mucho más en Python, Kotlin y Java.

### 🤔 Por qué es importante
Es el primer contacto con POO en este temario, y sienta las bases conceptuales (clases, constructores, herencia) que se repetirán —con más profundidad— en los siguientes tres lenguajes.

### 🔧 Cómo se usa
```javascript
class Animal {
  constructor(nombre, sonido) {
    // El constructor se ejecuta automáticamente al crear el objeto con "new"
    this.nombre = nombre;    // this.propiedad guarda datos EN ESTE objeto concreto
    this.sonido = sonido;
  }

  hacerSonido() {
    // Método: una función asociada a la clase
    console.log(`${this.nombre} dice ${this.sonido}`);
  }
}

const perro = new Animal("Rex", "Guau");   // Crea una INSTANCIA de la clase
perro.hacerSonido();                        // "Rex dice Guau"

// HERENCIA: una clase puede extender otra, heredando sus propiedades y métodos
class Perro extends Animal {
  constructor(nombre, raza) {
    super(nombre, "Guau");   // super() llama al constructor de la clase PADRE (Animal)
    this.raza = raza;         // y añadimos una propiedad EXTRA propia de Perro
  }

  buscarPelota() {
    console.log(`${this.nombre} va a buscar la pelota`);
  }
}

const miPerro = new Perro("Toby", "Labrador");
miPerro.hacerSonido();      // Heredado de Animal: "Toby dice Guau"
miPerro.buscarPelota();      // Propio de Perro
console.log(miPerro instanceof Animal);   // true → Perro también ES un Animal
```

### 💻 Ejemplo práctico comentado
```javascript
class CuentaBancaria {
  constructor(titular, saldoInicial = 0) {
    this.titular = titular;
    this.saldo = saldoInicial;
  }

  ingresar(cantidad) {
    this.saldo += cantidad;
  }

  retirar(cantidad) {
    if (cantidad > this.saldo) {
      console.log("Fondos insuficientes");
      return;
    }
    this.saldo -= cantidad;
  }

  mostrarSaldo() {
    console.log(`${this.titular} tiene ${this.saldo}€`);
  }
}

const cuenta = new CuentaBancaria("Elena", 100);
cuenta.ingresar(50);
cuenta.retirar(30);
cuenta.mostrarSaldo();   // "Elena tiene 120€"
```

### 📝 Ejercicios

**🟢 Fácil**
1. Crea una clase `Persona` con `nombre` y `edad` en el constructor, y un método `presentarse()` que imprima una frase usando ambos datos.

**🟡 Medio**
2. Crea una clase `Vehiculo` con `marca` y `velocidadMaxima`, y una clase `Coche` que herede de `Vehiculo` (usando `extends` y `super`) añadiendo una propiedad extra `numeroPuertas`.

**🔴 Difícil**
3. Crea una clase `Empleado` con `nombre` y `salarioBase`, con un método `calcularSalario()` que devuelva el salario base. Crea una clase `Gerente` que herede de `Empleado`, añada una propiedad `bono`, y **sobrescriba** el método `calcularSalario()` para que devuelva `salarioBase + bono` (usando `super.calcularSalario()` dentro del método sobrescrito). Crea instancias de ambas clases y compara sus salarios.

---

## Tema 43: Manejo de errores

### 🎯 Qué es y para qué sirve
`try/catch` permite "intentar" ejecutar un bloque de código que podría fallar, y capturar el error para manejarlo de forma controlada en vez de que el programa se detenga bruscamente.

### 🤔 Por qué es importante
En el mundo real, las cosas fallan constantemente: una API no responde, un dato tiene un formato inesperado, el usuario introduce algo inválido. Un programa robusto anticipa estos fallos en vez de "romperse" sin más.

### 🔧 Cómo se usa
```javascript
try {
  // Código que PODRÍA lanzar un error
  const resultado = JSON.parse("esto no es JSON válido");
} catch (error) {
  // Se ejecuta SOLO si algo dentro del try falla
  console.log("Ocurrió un error: " + error.message);
} finally {
  // Se ejecuta SIEMPRE, haya habido error o no (útil para "limpieza" de recursos)
  console.log("Esto se ejecuta pase lo que pase");
}

// Lanzar tus propios errores con throw
function dividir(a, b) {
  if (b === 0) {
    throw new Error("No se puede dividir entre cero");
    // throw DETIENE la ejecución de la función inmediatamente
  }
  return a / b;
}

try {
  console.log(dividir(10, 0));
} catch (error) {
  console.log("Error capturado: " + error.message);
}
```

### 💻 Ejemplo práctico comentado
```javascript
function procesarEdad(textoEdad) {
  const edad = Number(textoEdad);

  if (isNaN(edad)) {
    // isNaN comprueba si el resultado de convertir a número NO es un número válido
    throw new Error("La edad introducida no es un número válido");
  }
  if (edad < 0 || edad > 120) {
    throw new Error("La edad debe estar entre 0 y 120");
  }
  return edad;
}

try {
  const edadValida = procesarEdad("abc");
  console.log(edadValida);
} catch (error) {
  console.log("No se pudo procesar la edad: " + error.message);
}
```

### 📝 Ejercicios

**🟢 Fácil**
1. Usa `try/catch` alrededor de un `JSON.parse()` con texto inválido, y muestra un mensaje de error controlado en vez de dejar que el programa falle.

**🟡 Medio**
2. Crea una función `dividir(a, b)` que lance un error personalizado con `throw` si `b` es 0, y captúralo con `try/catch` al llamarla con distintos valores.

**🔴 Difícil**
3. Combina esto con el Tema 39: crea una función `async` que use `fetch` sobre una URL que sabes que va a fallar (por ejemplo, mal escrita a propósito), y maneja el error con `try/catch` mostrando un mensaje amigable al usuario en el DOM, en vez de dejar el error "en crudo" en la consola.

---

## Tema 44: Consumo de APIs REST públicas

### 🎯 Qué es y para qué sirve
Una API REST es un servicio al que puedes hacer peticiones HTTP (normalmente devolviendo JSON) para obtener o enviar datos. Este tema junta TODO lo aprendido en el bloque: fetch, async/await, JSON, DOM, manejo de errores.

### 🤔 Por qué es importante
Es la habilidad que conecta tus páginas con datos reales del mundo exterior: clima, noticias, información de productos, etc. Es una de las tareas más comunes en cualquier proyecto web real.

### 🔧 Cómo se usa
```javascript
async function buscarPokemon(nombre) {
  try {
    const respuesta = await fetch(`https://pokeapi.co/api/v2/pokemon/${nombre}`);
    if (!respuesta.ok) {
      throw new Error("Pokémon no encontrado");
    }
    const datos = await respuesta.json();
    return datos;
  } catch (error) {
    console.log("Error: " + error.message);
    return null;
  }
}

async function mostrarPokemon(nombre) {
  const pokemon = await buscarPokemon(nombre);
  if (pokemon) {
    console.log(`Nombre: ${pokemon.name}, Peso: ${pokemon.weight}`);
  }
}

mostrarPokemon("pikachu");
```

### 💻 Ejemplo práctico comentado (integrando con el DOM)
```javascript
async function mostrarUsuarios() {
  const contenedor = document.querySelector("#lista-usuarios");
  try {
    const respuesta = await fetch("https://jsonplaceholder.typicode.com/users");
    const usuarios = await respuesta.json();

    // Por cada usuario recibido, creamos un elemento en el DOM (Tema 35)
    usuarios.forEach(usuario => {
      const item = document.createElement("li");
      item.textContent = `${usuario.name} - ${usuario.email}`;
      contenedor.appendChild(item);
    });
  } catch (error) {
    contenedor.textContent = "No se pudieron cargar los usuarios";
  }
}
```

### 📝 Ejercicios

**🟢 Fácil**
1. Usa `fetch` para pedir datos de `https://api.escuelajs.co/api/v1/products/1` (API pública de pruebas) y muestra el nombre del producto por consola.

**🟡 Medio**
2. Crea un buscador simple: un input y un botón que, al pulsarlo, pida datos de un Pokémon (usando la PokéAPI) por el nombre escrito, y muestre en el DOM su nombre y su peso.

**🔴 Difícil**
3. Crea una pequeña "galería de productos": al cargar la página, pide la lista completa de `https://api.escuelajs.co/api/v1/products` y muestra en el DOM (generando elementos dinámicamente) el nombre, precio e imagen de los primeros 10 productos, manejando correctamente los posibles errores de red con `try/catch`.

---

## Tema 45: Depuración y buenas prácticas

### 🎯 Qué es y para qué sirve
Depurar (debug) es el proceso de encontrar y corregir errores en el código. Las herramientas de desarrollador del navegador son la herramienta principal para esto.

### 🤔 Por qué es importante
Todo programador, sin excepción, pasa gran parte de su tiempo depurando. Saber usar bien la consola y el depurador ahorra horas de frustración frente a intentar adivinar el error solo leyendo el código.

### 🔧 Cómo se usa
```javascript
// console.log / warn / error: para distintos niveles de importancia
console.log("Información general");
console.warn("Algo podría no estar bien");
console.error("Esto es un error");

// console.table: muestra arrays de objetos en formato tabla, muy útil para depurar datos
console.table([{ nombre: "Ana", edad: 25 }, { nombre: "Luis", edad: 30 }]);

// debugger: pausa la ejecución del código en ese punto EXACTO si las herramientas
// de desarrollador están abiertas, permitiendo inspeccionar variables paso a paso
function calcular(a, b) {
  debugger;
  return a + b;
}
```
**Buenas prácticas generales del bloque JavaScript:**
- Usa siempre `const` por defecto, y `let` solo si de verdad vas a reasignar la variable. Nunca `var`.
- Usa siempre `===`/`!==` en vez de `==`/`!=`.
- Nombra las funciones y variables de forma descriptiva (`calcularTotalConIVA`, no `calc`).
- Evita el "código espagueti": divide la lógica en funciones pequeñas con una única responsabilidad.
- Comenta el "por qué", no el "qué" (el código ya dice qué hace; el comentario debería explicar la razón cuando no sea obvia).

### 📝 Ejercicios

**🟢 Fácil**
1. Añade un `debugger` dentro de una función tuya, ábrela con las herramientas de desarrollador (F12) y observa cómo se pausa la ejecución.

**🟡 Medio**
2. Usa `console.table()` para mostrar un array de al menos 4 objetos con la misma estructura, y compáralo visualmente con usar `console.log()` normal.

**🔴 Difícil**
3. Revisa TODO el código JavaScript que hayas escrito a lo largo de este bloque (temas 26-44) y refactorízalo aplicando las buenas prácticas de este tema: sustituye cualquier `var` por `let`/`const`, cualquier `==`/`!=` por `===`/`!==`, y mejora los nombres de al menos 5 variables o funciones que consideres poco descriptivas.

---

## ✅ Fin del Bloque C (JavaScript) — Fin del Sector 1 completo

Con esto tienes el Sector 1 (HTML + CSS + JavaScript) totalmente cubierto: 45 temas, desde la primera etiqueta HTML hasta el consumo de APIs REST reales con manejo de errores.

## 🏁 Proyecto final del Sector 1

Ahora toca **integrar todo lo aprendido en los tres bloques** en un único proyecto: una aplicación web interactiva completa. Elige uno (o propón el tuyo, adaptado a tu nivel):

- **Nivel sencillo:** una lista de tareas (to-do list) con HTML+CSS bien maquetados, que permita añadir, marcar como completadas y eliminar tareas, guardando el estado en `localStorage` para que persista al recargar.
- **Nivel medio:** un juego de memoria (parejas de cartas) con Flexbox/Grid para el tablero, lógica de comparación en JavaScript, y un contador de intentos/aciertos.
- **Nivel difícil:** un buscador de películas o de recetas que consuma una API pública real (por ejemplo, la API de OMDb o TheMealDB), con un formulario de búsqueda, resultados generados dinámicamente en el DOM, diseño responsive con media queries, y manejo de errores si la API no responde.

Cualquiera que elijas, debe usar: HTML semántico, CSS con Flexbox y/o Grid además de diseño responsive, y JavaScript con manipulación del DOM, eventos, y al menos una función `async` (si el proyecto lo permite).

---

**Próximo sector: Sector 2 — Python** (temas 1 a 29), donde retomamos la lógica de programación en un lenguaje de propósito general, sin las particularidades del navegador.
