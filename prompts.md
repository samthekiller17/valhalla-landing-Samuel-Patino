# Prompts usados durante la prueba

Usé IA (Claude) como apoyo para la parte visual de la landing de **Valhalla**. Escribí el HTML y la base del CSS, y le pedí ayuda en puntos concretos: comparé mi página con un diseño de referencia y le pedí que me ayudara a acercar el resultado.

---

## Prompt 1: Texto con degradado en el título del hero

**Objetivo:** que el título del hero tuviera el mismo color degradado (verde lima a casi blanco) que el diseño de referencia.

**Prompt exacto:**

> Como puedo lograr este color en la letra a mi proyecto
>
> ya tengo los colores, el fondo etc.
>
> *(+ captura del título de referencia y mi CSS de `.hero`, `.hero-content` y `.hero h1 span`)*

**Técnica aplicada:**

- **Contexto:** pegué mi CSS actual y aclaré que ya tenía los colores y el fondo.
- **Ejemplo:** adjunté una captura del resultado que quería.
- **Tarea:** "lograr este color en la letra".

**Resumen de la respuesta:** explicó que el efecto es un degradado dentro del texto y me dio una regla con `background-image: linear-gradient(...)`, `background-clip: text` y `-webkit-text-fill-color: transparent`. Dejó `color` como respaldo y explicó cada propiedad. También me dio ajustes opcionales, como `box-decoration-break: clone` para cuando el texto ocupa dos líneas.

**Qué conservé o cambié y por qué:** conservé la regla completa, porque funcionó a la primera y usaba mi variable `--color-accent`. No usé los ajustes opcionales, porque no los necesité.

---

## Prompt 2: Imagen a la derecha con bordes redondeados (sección Nosotros)

**Objetivo:** poner el texto de "Nosotros" a la izquierda y la imagen a la derecha, con `border-radius`.

**Prompt exacto (con dos seguimientos):**

> Como puedo poner la imagen a la derecha y que tenga un border radius(primera imagen)
>
> que quede algo asi(segunda imagen)
>
> *(+ captura de mi página y captura de la referencia)*

> Mira todo el css y el html
>
> *(+ HTML de la sección y CSS completo)*

> Pero no quedo al lado la imagen necesito que quede como en la segunda imagen que te mande
>
> *(+ captura del resultado)*

**Técnica aplicada:**

- **Ejemplos:** dos capturas, una de cómo iba y otra de cómo quería que quedara.
- **Contexto:** en el segundo mensaje le pasé el HTML y el CSS reales.
- **Iteración:** cuando el resultado no funcionó, le mandé una captura del error.

**Resumen de la respuesta:** la primera respuesta asumió una estructura de HTML porque no la tenía. Cuando le pasé el código, encontró tres errores míos: la imagen estaba dentro de `.about-content` (el grid solo ordena a sus hijos directos), faltaba un `</div>` y `.two-columns` no tenía columnas definidas. Me dio el HTML corregido y una regla `.about-image` con `object-fit: cover` y `aspect-ratio`. Como seguía sin funcionar, me dio un CSS sin media query para probar y me enseñó a revisarlo con el inspector.

**Qué conservé o cambié y por qué:** conservé el HTML corregido y la regla `.about .two-columns` con `grid-template-columns: 1.1fr 1fr`. La primera versión del CSS no la usé, porque ponía el grid en `.about`, que en mi proyecto es la clase de la sección completa.

---

## Prompt 3: Preguntas frecuentes junto al boletín

**Objetivo:** que las preguntas quedaran a la izquierda con un icono "+" y el boletín a la derecha, como en la referencia.

**Prompt exacto:**

> Como le puedo agregar a esta seccion que quede asi (segunda imagen)
>
> *(+ captura de mi sección, captura de la referencia, CSS completo y HTML completo)*

**Técnica aplicada:**

- **Contexto completo:** esta vez le pasé todo el CSS y todo el HTML desde el principio.
- **Ejemplo:** captura de la referencia.
- **Tarea:** "que quede así".

**Resumen de la respuesta:** me dijo que las preguntas y el boletín estaban en secciones separadas y había que unirlos en una sola sección con dos columnas. Me dio el HTML nuevo, con el boletín como `<aside>`, y el CSS. El "+" se hace con `summary::after`, el triángulo por defecto se quita con `list-style: none` y `::-webkit-details-marker`, y el "+" cambia a "−" con `details[open]`, sin JavaScript.

**Qué conservé o cambié y por qué:** conservé casi todo. Con el contexto completo desde el inicio, la respuesta encajó con mis clases sin tener que adaptarla. Ya no usé la clase `.newsletter-grid`, porque el boletín pasó a estar dentro de `.faq-grid`.

---

## Prompt 4: Carrusel de testimonios solo con HTML y CSS

**Objetivo:** convertir la lista vertical de testimonios en un carrusel horizontal, sin JavaScript.

**Prompt exacto:**

> Quiero que mi seccion que es asi (primer imagen) se vea asi (segunda imagen)y es como un carrusel pero es hecho en html y css y ya
>
> aqui tienes los codigos
>
> *(+ capturas y el CSS y HTML completos)*

**Técnica aplicada:**

- **Restricción:** "hecho en html y css y ya", es decir, sin JavaScript.
- **Ejemplos:** captura actual y captura de la referencia.
- **Contexto:** CSS y HTML completos.

**Resumen de la respuesta:** propuso un carrusel con `display: flex`, `overflow-x: auto` y `scroll-snap`. Reorganizó el HTML para poner el avatar al lado del nombre y movió la navegación 1, 2, 3 junto al título. Además, me advirtió que las flechas "anterior/siguiente" de la referencia no se pueden hacer solo con CSS, y que los enlaces internos también desplazan la página.

**Qué conservé o cambié y por qué:** conservé el carrusel y la nueva estructura. Me quedé con los botones numerados en vez de flechas, porque respetaba la restricción de no usar JavaScript.

---

## Prompt 5: Mejorar el responsive de toda la página

**Objetivo:** que la página se viera bien en móvil, tablet y escritorio.

**Prompt exacto:**

> puedes ayudarme a poner mejor el responsive a la pagina porfavor
>
> *(+ CSS y HTML completos)*

Y un seguimiento:

> sin comentarios porfavor

**Técnica aplicada:**

- **Contexto:** archivos completos.
- **Tarea** general, sin detalles.
- **Formato de salida** en el seguimiento: el archivo sin comentarios.

**Resumen de la respuesta:** me devolvió un `styles.css` completo con enfoque mobile-first. Las dos columnas pasaron a una media query de 800px y había puntos de corte en 700px y 900px. El menú quedaba debajo del logo en móvil, los botones tenían `white-space: nowrap` y se respetaba `prefers-reduced-motion`. También explicó que una media query antigua de mi archivo chocaba con las reglas nuevas, y eliminó reglas que no se usaban.

**Qué conservé o cambié y por qué:** conservé el archivo completo. Le pedí que quitara los comentarios, porque prefería entregar un CSS más limpio.

---

## Reflexión: ¿cuándo me dio algo incorrecto la IA y cómo lo detecté?

La IA se equivocó varias veces, casi siempre cuando le faltaba contexto:

1. **Grid en la clase equivocada.** En el prompt 2 no le había pasado mi HTML y supuso que `.about` era el contenedor de las columnas. En mi proyecto, `.about` es la sección completa. Si lo hubiera copiado tal cual, toda la sección se habría convertido en grid. La propia IA lo corrigió cuando vio mi HTML real.

2. **La imagen no quedaba al lado.** Apliqué la solución y la imagen seguía debajo del texto. Lo detecté **mirando el resultado en el navegador** y le mandé una captura. Me explicó que, como el `border-radius` sí se aplicaba, el CSS cargaba bien y el problema eran las columnas.

3. **Un selector que no coincidía con mi HTML.** En la sección de Servicios me dio el selector `.services-content p`, pero mi `div` no tenía esa clase y el párrafo seguía saliendo blanco en vez de gris. Se corrigió en la revisión del responsive, al comparar el CSS con el HTML completo.

4. **Reglas antiguas que chocaban.** Mi CSS tenía una media query vieja con columnas distintas para las mismas clases. Las respuestas sueltas de cada sección no la tenían en cuenta. Solo apareció cuando le pedí revisar el archivo completo.

**Lo que aprendí:** las respuestas fueron mejores cuando le di **todo el código desde el principio** (prompts 3, 4 y 5). Cuando solo pegaba una parte, la IA tenía que suponer la estructura y se equivocaba. También aprendí a no confiar solo en el código: **siempre hay que comprobarlo en el navegador** y usar el inspector para ver qué regla se aplica y cuál está tachada.

Si lo hiciera otra vez, usaría más técnicas en el prompt. Por ejemplo, para el carrusel:

> Actúa como desarrollador frontend. Tengo una landing en HTML y CSS puro (te paso los dos archivos). Quiero convertir la sección `#testimonials` en un carrusel horizontal como el de la imagen adjunta. Restricciones: sin JavaScript, que funcione con teclado y que en móvil se vea una tarjeta y parte de la siguiente. Devuélveme el HTML de la sección y solo el CSS nuevo, con una explicación corta de cada propiedad importante.

Este prompt incluye **rol, contexto, tarea, restricciones, ejemplo y formato de salida**.
