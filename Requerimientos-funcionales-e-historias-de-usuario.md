<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Aplicación educativa de lectoescritura para niños</h1>
<h2>Contenido</h2>
<ol>
<li><a href="https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#1-requerimientos-funcionales-e-historias-de-usuario">Requerimientos funcionales e historias de usuario</a></li>
<li><a href="https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#2-dise%C3%B1o-y-creaci%C3%B3n-de-los-mundos">Diseño y creación de los mundos</a></li>
<li><a href="https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#3-arquitectura-del-sistema">Arquitectura del sistema</a></li>
</ol>
<hr>
<h2>1. Requerimientos funcionales e historias de usuario</h2>
<p>A continuación se presentan los 12 requerimientos funcionales (RF) del sistema, cada uno redactado como una historia de usuario completa: se indica el actor involucrado, la historia en formato "Como... quiero... para...", una breve explicación de por qué el requerimiento es necesario dentro del producto, y los criterios de aceptación detallados en formato Dado/Cuando/Entonces (Given-When-Then) que permiten verificar objetivamente su cumplimiento.</p>

RF | Nombre | Actor
-- | -- | --
RF1 | Creación de perfiles de usuario | Padre o tutor
RF2 | Mapa visual de los 5 mundos | Niño
RF3 | Retroalimentación inmediata visual y auditiva | Niño
RF4 | Adaptación automática de dificultad (IA) | Sistema (módulo de IA)
RF5 | Narración por voz de instrucciones | Niño
RF6 | Sistema de logros y recompensas | Niño
RF7 | Mundo 1: Reconocimiento de letras | Niño
RF8 | Mundo 2: Asociación fonema-grafema | Niño
RF9 | Mundo 3: Formación de palabras | Niño
RF10 | Mundo 4: Comprensión lectora | Niño
RF11 | Mundo 5: Escritura y ortografía | Niño
RF12 | Repetición de ejercicio sin penalización | Niño


<h3>2.2 Ficha de diseño por mundo</h3>
<h4>Mundo 1: El Bosque de las Letras</h4>
<ul>
<li><strong>Habilidad que refuerza:</strong> Reconocimiento de letras · <strong>Requerimiento base:</strong> RF7</li>
<li><strong>Guía / mascota:</strong> Leo, un búho joven que recién está aprendiendo el abecedario junto con el niño.</li>
<li><strong>Paleta de color:</strong> Verde hoja (<code>#6AAF3C</code>) con acentos amarillo sol.</li>
<li><strong>Concepto narrativo y visual:</strong> Un bosque luminoso y ordenado, con árboles cuyas copas tienen forma de letras y animales pequeños que "hablan" con el sonido de cada letra. La ambientación evita elementos oscuros o amenazantes: es de día, con colores cálidos y saturados pero no estridentes.</li>
<li><strong>Mecánica principal:</strong> El niño escucha el sonido de una letra que emite un animal del bosque y toca, entre varias hojas u opciones, la que tiene la letra correcta dibujada en gran tamaño.</li>
<li><strong>Estructura de niveles:</strong> Se organiza en bloques cortos (por ejemplo, vocales, luego consonantes frecuentes, luego letras con sonido similar como b/d o p/q), de 6 a 8 ejercicios por bloque para no cansar al niño.</li>
<li><strong>Progresión y desbloqueo:</strong> Cada bloque superado ilumina una nueva zona del bosque en el mapa del mundo; al completar todos los bloques, el bosque queda completamente iluminado y se otorga la insignia de "Mundo 1 completado" (RF6), desbloqueando el Mundo 2.</li>
</ul>
<h4>Mundo 2: La Cueva de los Ecos</h4>
<ul>
<li><strong>Habilidad que refuerza:</strong> Asociación fonema-grafema · <strong>Requerimiento base:</strong> RF8</li>
<li><strong>Guía / mascota:</strong> Leo el búho ahora lleva una linterna: guía al niño entre los ecos de la cueva, donde cada sonido "rebota" hasta encontrar su letra.</li>
<li><strong>Paleta de color:</strong> Azul profundo (<code>#2E5395</code>) con destellos turquesa que simulan ondas de sonido.</li>
<li><strong>Concepto narrativo y visual:</strong> Una cueva cálida y segura (no oscura ni tenebrosa), decorada con formaciones de cristal que vibran al ritmo de cada sonido reproducido, representando visualmente la idea de "ondas sonoras" que el niño debe atrapar y llevar a su letra correspondiente.</li>
<li><strong>Mecánica principal:</strong> El niño escucha un sonido (fonema) y debe arrastrar una "burbuja de sonido" hacia la letra o combinación de letras (grafema) que lo representa, entre varias opciones dispuestas como cristales en la pared de la cueva.</li>
<li><strong>Estructura de niveles:</strong> Empieza con fonemas simples de una sola letra y avanza hacia combinaciones como "ch", "ll" o "rr", incrementando la cantidad de opciones distractoras conforme sube la dificultad (RF4).</li>
<li><strong>Progresión y desbloqueo:</strong> Cada acierto enciende un cristal de la cueva; al completar el mundo, todos los cristales brillan a la vez, se entrega la insignia correspondiente (RF6) y se abre el camino hacia el Mundo 3.</li>
</ul>
<h4>Mundo 3: El Taller de Palabras</h4>
<ul>
<li><strong>Habilidad que refuerza:</strong> Formación de palabras · <strong>Requerimiento base:</strong> RF9</li>
<li><strong>Guía / mascota:</strong> Leo se pone un delantal de "constructor" y ayuda al niño a "ensamblar" palabras como si fueran piezas de un juego de bloques.</li>
<li><strong>Paleta de color:</strong> Naranja cálido (<code>#E08E3E</code>) con detalles de madera, como un taller de carpintería para niños.</li>
<li><strong>Concepto narrativo y visual:</strong> Un taller acogedor lleno de piezas de letras de madera de colores, mesas de trabajo y estanterías con imágenes de objetos cotidianos (una casa, un gato, el sol). Refuerza la idea de que las palabras se "construyen" a partir de piezas más pequeñas ya conocidas (letras y sonidos de los mundos 1 y 2).</li>
<li><strong>Mecánica principal:</strong> El niño ve la imagen de un objeto y debe arrastrar las letras desordenadas (piezas de madera) hasta la mesa de trabajo, en el orden correcto, para formar la palabra; al completarla, Leo la lee en voz alta celebrando el resultado.</li>
<li><strong>Estructura de niveles:</strong> Comienza con palabras de 3 a 4 letras sin distractores y avanza hacia palabras más largas o con letras "sobrantes" que no pertenecen a la palabra, según la dificultad ajustada por RF4.</li>
<li><strong>Progresión y desbloqueo:</strong> Cada palabra construida se cuelga como un "cartel terminado" en el taller; al llenar el taller de carteles, se obtiene la insignia del Mundo 3 (RF6) y se habilita el Mundo 4.</li>
</ul>
<h4>Mundo 4: La Biblioteca Mágica</h4>
<ul>
<li><strong>Habilidad que refuerza:</strong> Comprensión lectora · <strong>Requerimiento base:</strong> RF10</li>
<li><strong>Guía / mascota:</strong> Leo se convierte en "bibliotecario" y saca libros pequeños y coloridos de estanterías flotantes para leerlos junto al niño.</li>
<li><strong>Paleta de color:</strong> Púrpura suave (<code>#8A6FB0</code>) con toques dorados, evocando libros antiguos pero acogedores.</li>
<li><strong>Concepto narrativo y visual:</strong> Una biblioteca amigable y luminosa, sin pasillos largos ni espacios intimidantes: libros flotantes de portadas ilustradas se abren al tocarlos, mostrando un texto breve acompañado de imágenes y la opción de narración en audio (RF5).</li>
<li><strong>Mecánica principal:</strong> El niño lee (o escucha) un texto corto y luego responde 2 o 3 preguntas de selección múltiple sobre lo que acaba de leer, eligiendo entre opciones ilustradas o de texto simple.</li>
<li><strong>Estructura de niveles:</strong> Los textos iniciales son de 1 a 2 oraciones con preguntas literales ("¿de qué color era el gato?"); en niveles más avanzados incluyen inferencias sencillas ("¿por qué el gato tenía frío?"), según la dificultad definida por RF4.</li>
<li><strong>Progresión y desbloqueo:</strong> Cada libro leído y respondido correctamente se suma a una "colección personal" visible en la estantería del niño; al completar la colección del mundo se otorga la insignia (RF6) y se abre el Mundo 5.</li>
</ul>
<h4>Mundo 5: El Castillo de la Escritura</h4>
<ul>
<li><strong>Habilidad que refuerza:</strong> Escritura y ortografía · <strong>Requerimiento base:</strong> RF11</li>
<li><strong>Guía / mascota:</strong> Leo aparece con una capa de "escriba real": ayuda al niño a inscribir palabras en pergaminos usando el teclado simplificado en pantalla.</li>
<li><strong>Paleta de color:</strong> Rojo vino (<code>#A6444A</code>) combinado con dorado, transmitiendo un logro final, sin resultar intimidante.</li>
<li><strong>Concepto narrativo y visual:</strong> Un castillo cálido, más una sala de escritura que una fortaleza, con pergaminos, plumas y sellos como elementos decorativos. Representa el cierre del recorrido: aquí el niño ya no solo reconoce ni construye, sino que produce escritura de forma autónoma.</li>
<li><strong>Mecánica principal:</strong> El niño escucha una palabra narrada y la escribe en un pergamino usando un teclado simplificado; si comete un error ortográfico, la letra incorrecta se resalta (por ejemplo, con un sello de tinta) sin revelar la palabra completa.</li>
<li><strong>Estructura de niveles:</strong> Inicia con palabras cortas y de ortografía regular, y avanza hacia palabras con reglas ortográficas especiales (uso de "h", "b/v", acentos), en línea con la dificultad ajustada por RF4.</li>
<li><strong>Progresión y desbloqueo:</strong> Cada pergamino escrito correctamente se sella y se guarda en el "libro real" del niño; al completar el mundo se entrega la insignia final de escritura (RF6), cerrando el recorrido completo de los 5 mundos.</li>
</ul>
<h3>2.3 Criterios de diseño comunes a los 5 mundos</h3>
<ul>
<li>Todos los mundos usan un mismo personaje guía (Leo) para dar continuidad emocional, evitando que el niño deba aprender una nueva mecánica de navegación en cada mundo.</li>
<li>La paleta de color de cada mundo es distinta y consistente, para que el niño identifique en qué mundo está incluso sin leer el nombre (refuerza RF2).</li>
<li>Ningún mundo utiliza elementos visuales que puedan generar miedo o ansiedad (oscuridad excesiva, criaturas amenazantes, sonidos estridentes), en línea con el enfoque de accesibilidad cognitiva y emocional del proyecto.</li>
<li>La dificultad visual y narrativa de cada mundo escala de forma coherente con el módulo de IA adaptativa (RF4): más opciones, palabras más largas o reglas ortográficas más complejas conforme el niño avanza.</li>
<li>Cada mundo culmina con un cierre visual claro (bosque iluminado, cueva brillante, taller lleno de carteles, biblioteca completa, libro real sellado) que sirve de disparador natural para la insignia de mundo completado (RF6).</li>
</ul>
<hr>
<h2>3. Arquitectura del sistema</h2>
<h3>3.1 Arquitectura que se plantea</h3>
<p>La arquitectura de software define cómo interactúan los componentes de un sistema, permitiendo que el código sea más sencillo de entender, mantener y escalar. Se busca evitar el llamado "código espagueti" en el videojuego: una forma desorganizada de escribir código, con falta de estructura y dificultad para el mantenimiento, lo que puede afectar significativamente la escalabilidad del juego a medida que este crece, especialmente al agregar nuevos mundos o mecánicas en el futuro.</p>
<h3>3.2 Arquitectura por capas</h3>
<p>La arquitectura por capas organiza el código en niveles independientes, separando la responsabilidad de la interfaz, la lógica de negocio y la parte de los datos. Esto permite la separación de responsabilidades sin mezclar código de base de datos ni de interfaz, de modo que los cambios realizados en una capa no afecten en gran medida al resto. Asimismo, este tipo de arquitectura favorece la escalabilidad del proyecto gracias a la separación en módulos independientes, permitiendo orden en el proyecto y delimitación clara de responsabilidades por capa.</p>
<ol>
<li><strong>Mantenibilidad.</strong> Al separar la interfaz, la lógica de negocio, el acceso a datos y la base de datos, si se necesitara modificar algo de la interfaz no sería necesario tocar directamente la lógica de negocio; de igual forma, si se cambiara la base de datos, esto no afectaría en gran medida al motor del juego.</li>
<li><strong>Modificabilidad.</strong> Con respecto a las recomendaciones planteadas, se busca asociar mundos que trabajen una debilidad específica del niño. Gracias a la separación de la capa lógica, agregar un nuevo mundo no implica reescribir el módulo de IA adaptativa ni la capa de persistencia de datos.</li>
</ol>
<h3>3.3 Trade-offs</h3>
<p>El atributo de calidad que se buscó priorizar fue la <strong>accesibilidad</strong>, con el fin de favorecer las adaptaciones necesarias para los niños, permitiendo implementar ajustes de forma independiente en cada capa sin comprometer al sistema completo.</p>
<p>En la <strong>capa lógica</strong>, el módulo de IA adaptativa (RF4), que también constituye un requerimiento funcional del sistema, es en sí mismo una forma de priorizar la accesibilidad: el objetivo no es que el niño se adapte al sistema, sino que el sistema se adapte al niño, favoreciendo la accesibilidad cognitiva y no solo la visual.</p>
<p>En la <strong>capa de datos</strong>, se busca guardar el progreso de los niños mediante un registro de usuario, de modo que el niño no tenga que empezar de cero cada vez que ingresa al juego. Esto se asocia con una accesibilidad longitudinal: el sistema se vuelve más accesible para el usuario mientras más lo utiliza.</p>
<h3>3.4 Diagrama de arquitectura por capas</h3>
<p><a href="https://claude.ai/chat/images/arquitectura-capas.png">Diagrama de arquitectura por capas</a></p>
<h3>3.5 Diagrama de secuencia</h3>
<p>Permite representar el comportamiento que tiene el sistema; es un diagrama no estructural de UML, mientras que el diagrama de casos de uso responde a qué puede hacer un actor con el sistema, el diagrama de secuencia responde a cómo lo hace el sistema. Se especifica en este caso al niño como actor principal y se le sitúa en el escenario donde se usan los requerimientos funcionales y las historias de usuario para traducir cada criterio de aceptación como mensajes concretos entre las capas de arquitectura, analizando las interacciones: cada flecha del diagrama tiene un justificante, ya sea una historia de usuario o un requerimiento funcional; no es una secuencia inventada.</p>
<p><a href="https://claude.ai/chat/images/diagrama-secuencia.png">Diagrama de secuencia</a></p>
<h3>3.6 Diagrama de caso de uso</h3>
<p>El diagrama de casos de uso es una representación visual en UML que describe las interacciones entre los usuarios y el sistema. Permite visualizar de forma clara las funciones que el sistema debe cumplir y la comunicación que se establece entre el sistema y cada actor. Además, sirve como herramienta de validación: al presentarlo, se puede verificar que el diseño efectivamente cubre las necesidades identificadas para el usuario, antes de invertir tiempo en su implementación.</p>
<p>En este caso, las relaciones asociadas al actor Niño son las siguientes:</p>
<ul>
<li>Seleccionar mundo</li>
<li>Consultar mis logros</li>
<li>Jugar minijuego</li>
</ul>
<p>No se trazó una flecha directa entre el Niño y cada uno de los cinco minijuegos (Mundo 1 a Mundo 5) de forma individual. Esto se debe a que dichos minijuegos están relacionados con "Jugar minijuego" mediante una relación de generalización: cada mundo es una especialización de ese caso de uso general, y por lo tanto hereda automáticamente sus asociaciones con los actores, de la misma manera en que una clase hija hereda los métodos de su clase padre en la Programación Orientada a Objetos. Por eso no fue necesario repetir la asociación del Niño hacia cada mundo.</p>
<p><a href="https://claude.ai/chat/images/diagrama-caso-de-uso.png">Diagrama de caso de uso</a></p></body></html><!--EndFragment-->
</body>
</html># Aplicación educativa de lectoescritura para niños

## Contenido

1. [[Requerimientos funcionales e historias de usuario](https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#1-requerimientos-funcionales-e-historias-de-usuario)](#1-requerimientos-funcionales-e-historias-de-usuario)
2. [[Diseño y creación de los mundos](https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#2-dise%C3%B1o-y-creaci%C3%B3n-de-los-mundos)](#2-diseño-y-creación-de-los-mundos)
3. [[Arquitectura del sistema](https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#3-arquitectura-del-sistema)](#3-arquitectura-del-sistema)

---

## 1. Requerimientos funcionales e historias de usuario

A continuación se presentan los 12 requerimientos funcionales (RF) del sistema, cada uno redactado como una historia de usuario completa: se indica el actor involucrado, la historia en formato "Como... quiero... para...", una breve explicación de por qué el requerimiento es necesario dentro del producto, y los criterios de aceptación detallados en formato Dado/Cuando/Entonces (Given-When-Then) que permiten verificar objetivamente su cumplimiento.

| RF | Nombre | Actor |
|----|--------|-------|
| [[RF1](https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#rf1--creaci%C3%B3n-de-perfiles-de-usuario)](#rf1--creación-de-perfiles-de-usuario) | Creación de perfiles de usuario | Padre o tutor |
| [[RF2](https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#rf2--mapa-visual-de-los-5-mundos)](#rf2--mapa-visual-de-los-5-mundos) | Mapa visual de los 5 mundos | Niño |
| [[RF3](https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#rf3--retroalimentaci%C3%B3n-inmediata-visual-y-auditiva)](#rf3--retroalimentación-inmediata-visual-y-auditiva) | Retroalimentación inmediata visual y auditiva | Niño |
| [[RF4](https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#rf4--adaptaci%C3%B3n-autom%C3%A1tica-de-dificultad-ia)](#rf4--adaptación-automática-de-dificultad-ia) | Adaptación automática de dificultad (IA) | Sistema (módulo de IA) |
| [[RF5](https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#rf5--narraci%C3%B3n-por-voz-de-instrucciones)](#rf5--narración-por-voz-de-instrucciones) | Narración por voz de instrucciones | Niño |
| [[RF6](https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#rf6--sistema-de-logros-y-recompensas)](#rf6--sistema-de-logros-y-recompensas) | Sistema de logros y recompensas | Niño |
| [[RF7](https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#rf7--mundo-1-reconocimiento-de-letras)](#rf7--mundo-1-reconocimiento-de-letras) | Mundo 1: Reconocimiento de letras | Niño |
| [[RF8](https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#rf8--mundo-2-asociaci%C3%B3n-fonema-grafema)](#rf8--mundo-2-asociación-fonema-grafema) | Mundo 2: Asociación fonema-grafema | Niño |
| [[RF9](https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#rf9--mundo-3-formaci%C3%B3n-de-palabras)](#rf9--mundo-3-formación-de-palabras) | Mundo 3: Formación de palabras | Niño |
| [[RF10](https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#rf10--mundo-4-comprensi%C3%B3n-lectora)](#rf10--mundo-4-comprensión-lectora) | Mundo 4: Comprensión lectora | Niño |
| [[RF11](https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#rf11--mundo-5-escritura-y-ortograf%C3%ADa)](#rf11--mundo-5-escritura-y-ortografía) | Mundo 5: Escritura y ortografía | Niño |
| [[RF12](https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#rf12--repetici%C3%B3n-de-ejercicio-sin-penalizaci%C3%B3n)](#rf12--repetición-de-ejercicio-sin-penalización) | Repetición de ejercicio sin penalización | Niño |

---

### RF1 — Creación de perfiles de usuario

El sistema debe permitir al padre o tutor crear uno o varios perfiles infantiles dentro de su cuenta, mediante un formulario que capture nombre y edad, validando que no exista ya un perfil con el mismo nombre asociado a esa misma cuenta. Esto permite que varios hermanos usen la misma cuenta familiar sin mezclar su progreso, sus recompensas ni su nivel de dificultad.

**Actor:** Padre o tutor (con cuenta ya registrada en el sistema).

**Historia de usuario:** Como padre o tutor, quiero crear un perfil asociado a mi cuenta para cada uno de mis hijos, indicando su nombre y edad, para gestionar el progreso, las recompensas y la dificultad de cada niño de forma individual, incluso cuando varios hermanos comparten la misma cuenta familiar.

**¿Por qué es importante?:** Sin perfiles separados, el avance de un niño se mezclaría con el de sus hermanos y la dificultad no podría adaptarse correctamente a cada uno (ver RF4). Este requerimiento es la base sobre la que se construyen todos los demás, ya que cada mundo, insignia e intento queda asociado a un perfil específico.

**Criterios de aceptación:**

- Dado que el padre o tutor inició sesión y completa el formulario con un nombre y una edad válidos, cuando confirma el registro, entonces el sistema guarda el perfil y lo asocia a su cuenta.
- Dado que el nombre ingresado ya existe en otro perfil de la misma cuenta, cuando el padre intenta guardar, entonces el sistema muestra un aviso y solicita un nombre distinto, sin crear el perfil duplicado.
- El sistema no debe permitir registrar dos perfiles con el mismo nombre dentro de una misma cuenta; sin embargo, dos cuentas distintas sí pueden tener perfiles con nombres iguales, ya que la validación de unicidad es por cuenta, no global.
- La edad debe ingresarse como un valor numérico dentro de un rango permitido (por ejemplo, de 3 a 12 años); si se ingresa texto no numérico o un valor fuera de rango, el sistema rechaza el envío y resalta el campo con el error.
- Una misma cuenta puede tener varios perfiles infantiles asociados, cada uno con su propio progreso, insignias y nivel de dificultad, independientes entre sí.
- El padre o tutor puede seleccionar, desde la pantalla de inicio, con cuál de los perfiles de sus hijos desea ingresar antes de ver el mapa de mundos (RF2).

---

### RF2 — Mapa visual de los 5 mundos

El sistema debe permitir la visualización de los 5 mundos de forma clara para el niño, sin distracciones visuales innecesarias, evitando el uso excesivo de palabras complejas, de modo que la pantalla sea simple de entender sin necesidad de saber leer con fluidez.

**Actor:** Niño (usuario final del sistema, con perfil creado previamente).

**Historia de usuario:** Como niño, quiero ver los 5 mundos representados como un mapa con íconos grandes y colores claros, para saber de un vistazo en qué habilidad puedo practicar y cuáles mundos ya puedo jugar, sin depender de leer descripciones largas.

**¿Por qué es importante?:** El usuario final todavía está desarrollando su lectoescritura, por lo que la navegación principal del juego debe apoyarse en iconografía, color y forma, y no en bloques de texto. Este mapa es el punto de entrada a los cinco mundos definidos en RF7 a RF11.

**Criterios de aceptación:**

- Cada uno de los 5 mundos se representa con un ícono distintivo y un color asociado a la habilidad que trabaja (letras, fonemas, palabras, comprensión lectora, escritura).
- Dado que un mundo no está desbloqueado, cuando el niño lo observa o lo toca, entonces el sistema muestra visualmente (por ejemplo, un candado, una silueta atenuada o una barra de progreso) qué le falta para desbloquearlo, sin depender de texto extenso.
- Dado que un mundo está desbloqueado, cuando el niño lo toca, entonces el sistema lo lleva directamente a la pantalla de selección de nivel de ese mundo.
- El diseño del mapa evita animaciones o adornos que no aporten información funcional, para no generar sobrecarga sensorial en el niño.
- El orden visual de los mundos en el mapa sigue una progresión lógica de dificultad creciente (letras → fonemas → palabras → comprensión → escritura), coherente con la sección de [[Diseño y creación de los mundos](https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#2-dise%C3%B1o-y-creaci%C3%B3n-de-los-mundos)](#2-diseño-y-creación-de-los-mundos).
- El mapa debe ser accesible también para niños con dificultades visuales leves mediante contraste alto entre íconos y fondo.

---

### RF3 — Retroalimentación inmediata visual y auditiva

El sistema debe brindar retroalimentación inmediata, visual y auditiva, ante cada respuesta del niño durante los niveles del juego, de forma que pueda identificar su desempeño sin necesidad de leer texto.

**Actor:** Niño (usuario final del juego).

**Historia de usuario:** Como niño, quiero recibir una señal visual y sonora justo después de responder, para saber de inmediato si lo hice bien o si debo intentarlo de nuevo, sin tener que leer ningún mensaje.

**¿Por qué es importante?:** La retroalimentación es el mecanismo que conecta la acción del niño con el aprendizaje: si tarda demasiado o requiere lectura, pierde valor pedagógico. Este requerimiento es transversal: lo usan todos los mundos (RF7 a RF11).

**Criterios de aceptación:**

- Dado que el niño da una respuesta correcta, cuando el sistema la evalúa, entonces reproduce una animación de acierto junto con un sonido positivo en menos de 500 ms.
- Dado que el niño da una respuesta incorrecta, cuando el sistema la evalúa, entonces no se limita a marcar el error, sino que ofrece una pista visual o auditiva que lo oriente hacia la respuesta correcta.
- El sistema prioriza pistas incrementales (por ejemplo, resaltar la opción correcta parcialmente) antes de simplemente repetir el ejercicio, para reducir la frustración del niño y evitar bloqueos emocionales.
- Dado que el niño acumula varios errores del mismo tipo, cuando se supera el umbral definido en RF4 (tres fallos consecutivos), entonces el sistema ajusta la dificultad en lugar de seguir mostrando el mismo tipo de pista.
- Toda retroalimentación debe poder percibirse sin leer texto, combinando color, forma, animación y sonido de manera consistente en todos los mundos.
- El sistema no debe usar sonidos o imágenes que generen ansiedad (por ejemplo, alarmas fuertes o íconos de "X" agresivos) ante una respuesta incorrecta.

---

### RF4 — Adaptación automática de dificultad (IA)

El sistema debe ajustar automáticamente el nivel de dificultad de las actividades según el desempeño del niño, registrando sus aciertos y errores en la tabla `Intento`, para mantener un nivel de reto adecuado sin generar frustración ni aburrimiento.

**Actor:** Sistema (módulo de IA / motor de adaptación).

**Historia de usuario:** Como niño, quiero que el juego ajuste la dificultad según mis aciertos y errores recientes, para mantenerme en un nivel de reto adecuado, sin sentirme frustrado si algo es muy difícil ni aburrido si es demasiado fácil.

**¿Por qué es importante?:** Cada niño avanza a un ritmo distinto; un mismo nivel fijo para todos generaría abandono en unos casos y desmotivación en otros. Este módulo es el que hace que el sistema "se adapte al niño" y no al revés (ver [[Trade-offs](https://claude.ai/chat/b765cc86-6f8f-4120-ac48-7b8564147af6#33-trade-offs)](#33-trade-offs) de la arquitectura).

**Criterios de aceptación:**

- Dado que el niño falla 3 veces consecutivas el mismo tipo de ejercicio, cuando el sistema registra el tercer fallo consecutivo en la tabla `Intento`, entonces reduce automáticamente el nivel de dificultad de ese tipo de ejercicio.
- Dado que el niño acierta 5 veces consecutivas, cuando el sistema registra el quinto acierto consecutivo, entonces incrementa gradualmente la dificultad, un nivel a la vez, evitando saltos abruptos.
- El ajuste de dificultad se basa exclusivamente en datos objetivos almacenados en la tabla `Intento` (aciertos, errores y tiempo de respuesta), nunca en suposiciones o estimaciones subjetivas.
- El cambio de dificultad debe sentirse natural para el niño: se refleja en el tipo y cantidad de opciones mostradas, no en mensajes explícitos de "subiste/bajaste de nivel" que puedan generar presión.
- El módulo de IA se implementa como un componente independiente dentro de la capa lógica de negocio (Python), de modo que pueda mejorarse o reemplazarse sin modificar la interfaz (GDScript) ni la capa de persistencia.
- El historial de dificultad por perfil y por mundo se conserva entre sesiones, para que el niño retome el nivel adecuado la próxima vez que ingrese.

---

### RF5 — Narración por voz de instrucciones

El sistema debe narrar por voz las instrucciones de cada actividad al niño, de forma automática al iniciar la actividad, evitando depender de texto extenso en pantalla para que el niño comprenda qué debe hacer.

**Actor:** Niño (usuario final del juego).

**Historia de usuario:** Como niño, quiero escuchar las instrucciones de cada actividad en voz alta apenas entro a ella, y poder repetirlas cuando quiera, para entender qué hacer sin depender por completo de mi capacidad de lectura.

**¿Por qué es importante?:** Muchos usuarios del sistema todavía no leen con fluidez (ese es precisamente el problema que el juego busca resolver), por lo que depender de texto para explicar las reglas del juego sería contradictorio con el objetivo pedagógico.

**Criterios de aceptación:**

- Dado que el niño entra a un minijuego, cuando la pantalla termina de cargar, entonces el sistema reproduce automáticamente la narración de la instrucción en un lapso de 1 a 2 segundos.
- Dado que el niño quiere volver a escuchar la instrucción, cuando toca el ícono de sonido/altavoz, entonces el sistema la reproduce nuevamente sin penalización de tiempo ni de puntaje.
- La narración utiliza un lenguaje simple, frases cortas y un tono cálido, adecuado para niños de 3 a 12 años.
- El audio de instrucciones puede interrumpirse en cuanto el niño comienza a interactuar con el ejercicio, para no bloquear su acción ni obligarlo a esperar.
- El comportamiento de narración por voz es consistente en los cinco mundos y en todos los tipos de ejercicio, no solo en algunos.
- Si el dispositivo no tiene audio disponible o el niño lo desactiva, el sistema debe reforzar la instrucción con un apoyo visual equivalente (iconografía o animación demostrativa).

---

### RF6 — Sistema de logros y recompensas

El sistema debe otorgar insignias visuales al niño al completar un nivel o un mundo, y permitirle visualizarlas en su perfil dentro de una sección de logros, con el fin de reforzar su motivación para continuar jugando.

**Actor:** Niño (usuario final del juego).

**Historia de usuario:** Como niño, quiero recibir insignias o recompensas visuales al completar niveles o mundos, y poder verlas todas juntas en mi perfil, para sentirme motivado a seguir practicando y notar el resultado de mi esfuerzo.

**¿Por qué es importante?:** El refuerzo positivo es clave para sostener el interés de niños pequeños en una actividad de práctica repetitiva; las insignias convierten el avance (a veces invisible) en algo tangible y coleccionable.

**Criterios de aceptación:**

- Dado que el niño completa un nivel, cuando el sistema confirma la finalización, entonces desbloquea una insignia visible en su perfil.
- Dado que el niño completa todos los niveles de un mundo, cuando termina el último nivel, entonces el sistema otorga además una insignia especial de "mundo completado".
- Dado que el niño consulta su perfil, cuando entra a la sección "Mis logros", entonces ve todas las insignias obtenidas organizadas y agrupadas por mundo.
- Las insignias aún no obtenidas se muestran en silueta o atenuadas dentro de "Mis logros", para generar curiosidad sin revelar contenido que todavía no se ha desbloqueado.
- El sistema de logros se apoya en la capa de datos (tabla de progreso e insignias) y no duplica esa lógica en la interfaz, respetando la separación de responsabilidades de la arquitectura por capas.
- Cada insignia queda asociada de forma permanente al perfil que la obtuvo, incluso si posteriormente cambia el nivel de dificultad del niño en ese mundo.

---

### RF7 — Mundo 1: Reconocimiento de letras

El sistema debe presentar al niño el sonido de una letra junto con varias opciones visuales, permitiéndole seleccionar la opción correcta para avanzar al siguiente ejercicio dentro del Mundo 1 (Reconocimiento de letras).

**Actor:** Niño (usuario final del juego).

**Historia de usuario:** Como niño, quiero escuchar el sonido de una letra y elegir la opción visual correcta entre varias alternativas, para practicar el reconocimiento de las letras del abecedario de forma auditiva y visual.

**¿Por qué es importante?:** El reconocimiento de letras es la habilidad más básica de la lectoescritura; por eso el Mundo 1 es el primer mundo del mapa (RF2) y la puerta de entrada al resto del recorrido.

**Criterios de aceptación:**

- Dado que el niño entra a un ejercicio del Mundo 1, cuando la pantalla carga, entonces el sistema reproduce el sonido de una letra y muestra varias opciones visuales, incluyendo la correcta.
- Dado que el niño selecciona la letra correcta, cuando confirma su elección, entonces el sistema aplica la retroalimentación positiva definida en RF3 y avanza al siguiente ejercicio.
- Dado que el niño selecciona una letra incorrecta, cuando confirma su elección, entonces el sistema aplica el comportamiento de pista definido en RF3, sin marcarlo como un error grave, y permite intentarlo de nuevo (RF12).
- La cantidad de opciones mostradas y su parecido visual o sonoro entre sí (por ejemplo, "b" y "d") aumenta según el nivel de dificultad definido por RF4.
- El progreso dentro del Mundo 1 se registra ejercicio por ejercicio en la tabla `Intento`, alimentando al módulo de IA adaptativa.
- Al completar todos los ejercicios del Mundo 1, el niño desbloquea la insignia correspondiente (RF6) y el acceso al Mundo 2 (RF2).

---

### RF8 — Mundo 2: Asociación fonema-grafema

El sistema debe presentar al niño un sonido junto con varias opciones de letras o combinaciones de letras (grafemas), permitiéndole asociar el sonido con la grafía correcta mediante arrastre (drag & drop), para reforzar la relación fonema-grafema.

**Actor:** Niño (usuario final del juego).

**Historia de usuario:** Como niño, quiero unir un sonido con su letra o combinación de letras correspondiente arrastrándolo con el dedo, para aprender la relación entre cómo suena una palabra y cómo se escribe.

**¿Por qué es importante?:** Después de reconocer letras aisladas (Mundo 1), el siguiente paso natural es relacionar sonidos con su representación escrita, incluyendo combinaciones (como "ch" o "rr"), antes de pasar a palabras completas (Mundo 3).

**Criterios de aceptación:**

- El sistema presenta un sonido y varias letras o combinaciones de letras como opciones.
- Al arrastrar el sonido hacia la letra o grafema correcto, el sistema confirma el acierto y aplica la retroalimentación de RF3.
- Dado que el niño entra a un ejercicio, el sistema reproduce un sonido y muestra 3 opciones de letras o grafemas, incluyendo la correcta.
- Dado que el niño arrastra el sonido hacia una letra incorrecta, el sistema aplica el comportamiento definido en RF3 (pista, no error) y permite intentar de nuevo, sin límite de intentos dentro del mismo ejercicio (RF12).
- La cantidad y la complejidad de los grafemas ofrecidos como distractores escala según el nivel de dificultad definido por RF4 (por ejemplo, de sonidos muy distintos entre sí a sonidos parecidos).
- Los aciertos y errores de cada intento de arrastre se registran en la tabla `Intento`, igual que en el resto de los mundos.

---

### RF9 — Mundo 3: Formación de palabras

El sistema debe presentar al niño una imagen junto con las letras desordenadas de la palabra correspondiente, permitiéndole ordenarlas mediante arrastre (drag & drop) para formar la palabra correcta, reproduciéndola en voz alta al completarse.

**Actor:** Niño (usuario final del juego).

**Historia de usuario:** Como niño, quiero ordenar letras sueltas para formar una palabra a partir de una imagen, para practicar cómo se construyen las palabras a partir de letras y sonidos que ya conozco.

**¿Por qué es importante?:** Este mundo conecta lo trabajado en los Mundos 1 y 2 (letras y fonemas) con la construcción de unidades con significado propio: la palabra, un paso intermedio antes de leer oraciones completas (Mundo 4).

**Criterios de aceptación:**

- El sistema muestra una imagen y las letras desordenadas de la palabra correspondiente debajo de ella.
- Al arrastrar las letras en el orden correcto, el sistema forma la palabra completa, la lee en voz alta y avanza al siguiente ejercicio.
- Dado que el niño coloca una letra en la posición incorrecta, el sistema la regresa a su ubicación inicial y le permite intentarlo de nuevo, aplicando el principio de repetición sin penalización de RF12.
- Dado que el niño arrastra las letras en el orden correcto, el sistema forma la palabra, la lee en voz alta y avanza automáticamente al siguiente ejercicio.
- La longitud de las palabras y la cantidad de letras "extra" o distractoras aumenta según el nivel de dificultad definido por RF4.
- Cada palabra completada correctamente se registra en la tabla `Intento`, y contribuye al progreso general del Mundo 3 mostrado en el mapa (RF2).

---

### RF10 — Mundo 4: Comprensión lectora

El sistema debe presentar al niño un texto breve, con opción de narración en audio, seguido de 2 a 3 preguntas de selección múltiple, indicando si sus respuestas fueron correctas y explicando brevemente por qué, para reforzar su comprensión lectora.

**Actor:** Niño (usuario final del juego).

**Historia de usuario:** Como niño, quiero leer o escuchar un texto corto y responder preguntas sencillas sobre él, para practicar que entiendo lo que leo y no solo que reconozco palabras sueltas.

**¿Por qué es importante?:** Reconocer letras y palabras no garantiza comprender lo que se lee; este mundo evalúa y refuerza específicamente la comprensión, apoyándose en la narración por voz (RF5) para no excluir a quien aún lee con dificultad.

**Criterios de aceptación:**

- El sistema presenta un texto breve, adecuado a la edad y al nivel de dificultad del niño, con opción de narración en audio (RF5), seguido de 2 a 3 preguntas de selección múltiple.
- Dado que el niño responde correctamente una pregunta, el sistema lo indica mediante la retroalimentación de RF3 y explica brevemente por qué esa era la respuesta correcta, con lenguaje simple.
- Dado que el niño responde incorrectamente, el sistema lo indica sin generar frustración, explica brevemente por qué, y le permite intentar de nuevo antes de continuar.
- La longitud del texto y la complejidad de las preguntas aumentan gradualmente según el nivel de dificultad definido por RF4.
- El sistema registra en la tabla `Intento` tanto el resultado de cada pregunta como si el niño usó o no la narración en audio, para retroalimentar al módulo de IA adaptativa.
- Al responder correctamente todas las preguntas de un texto, el niño avanza al siguiente ejercicio del Mundo 4 y suma progreso hacia la insignia de mundo completado (RF6).

---

### RF11 — Mundo 5: Escritura y ortografía

El sistema debe reproducir en audio una palabra y permitir al niño escribirla usando un teclado simplificado en pantalla, resaltando la letra incorrecta en caso de error ortográfico sin revelar la respuesta completa, para practicar su ortografía con retroalimentación inmediata.

**Actor:** Niño (usuario final del juego).

**Historia de usuario:** Como niño, quiero escuchar una palabra y escribirla usando un teclado simple en pantalla, para practicar mi ortografía recibiendo ayuda inmediata si me equivoco, sin que me den la respuesta completa de una vez.

**¿Por qué es importante?:** Este es el mundo de mayor exigencia de la lectoescritura (producir, no solo reconocer), por lo que se ubica al final de la progresión y reutiliza las habilidades desarrolladas en los cuatro mundos anteriores.

**Criterios de aceptación:**

- El sistema reproduce una palabra en audio y el niño la escribe utilizando un teclado simplificado adaptado a su edad (por ejemplo, sin símbolos ni letras poco frecuentes al inicio).
- Si la palabra escrita tiene errores ortográficos, el sistema resalta específicamente la letra incorrecta, sin mostrar directamente la respuesta completa, para que el niño siga intentando con esa pista puntual.
- El niño puede volver a escuchar la palabra tantas veces como lo necesite, sin penalización de tiempo ni de puntaje, igual que en RF5.
- El sistema permite repetir el intento tras un error ortográfico dentro del mismo ejercicio, aplicando el principio de RF12 (sin afectar el puntaje total del mundo).
- La dificultad de las palabras seleccionadas (longitud, presencia de dígrafos, reglas ortográficas especiales) aumenta según el nivel definido por RF4.
- Al escribir la palabra correctamente, el sistema aplica la retroalimentación de RF3 y registra el intento en la tabla `Intento` para el seguimiento de progreso.

---

### RF12 — Repetición de ejercicio sin penalización

El sistema debe permitir al niño repetir un ejercicio fallido dentro del mismo mundo antes de continuar, sin que dicha repetición afecte negativamente su puntaje total en ese mundo.

**Actor:** Niño (usuario final del juego).

**Historia de usuario:** Como niño, quiero poder repetir un ejercicio que fallé dentro del mismo mundo, para intentarlo de nuevo cuantas veces lo necesite sin sentir que retrocedo ni que pierdo puntos por equivocarme.

**¿Por qué es importante?:** Este requerimiento es transversal a los cinco mundos (RF7 a RF11) y sostiene el enfoque de "pista, no error" definido en RF3: un niño no debería evitar intentar por miedo a perder puntaje.

**Criterios de aceptación:**

- Dado que el niño falla un ejercicio, el sistema le ofrece la opción de intentarlo de nuevo antes de continuar al siguiente.
- Dado que el niño repite un ejercicio fallido, el sistema no reduce su puntaje total en ese mundo, sin importar cuántas veces lo repita.
- El número de repeticiones permitidas por ejercicio no tiene límite, salvo lo definido en RF4 (ajuste de dificultad tras fallos consecutivos), que puede modificar el tipo de ejercicio, no impedir su repetición.
- Cada repetición se registra igualmente en la tabla `Intento`, ya que estos datos alimentan al módulo de IA adaptativa (RF4), aunque no afecten el puntaje visible del niño.
- Este comportamiento es idéntico en los cinco mundos, garantizando una experiencia consistente para el niño sin importar en qué mundo se encuentre.

---

## 2. Diseño y creación de los mundos

Los cinco mundos del juego traducen visual y narrativamente los cinco requerimientos funcionales centrales del producto (RF7 a RF11). Cada mundo tiene una identidad temática propia, una paleta de color diferenciada y un mismo personaje guía (**Leo, el búho**) que cambia de "disfraz" según el mundo, para darle continuidad emocional al recorrido del niño sin perder la variedad visual que mantiene su interés. El orden de los mundos sigue una progresión pedagógica: de la unidad más simple (la letra) hasta la más compleja (la palabra escrita correctamente), coherente con el mapa visual definido en RF2.

### 2.1 Resumen general de los mundos

| Mundo | Nombre temático | Habilidad | Color principal | Mecánica clave |
|-------|-----------------|-----------|-----------------|----------------|
| Mundo 1 | El Bosque de las Letras | Reconocimiento de letras | Verde hoja | El niño escucha el sonido de una letra que emite un animal del bosque y toca, entre varias hojas u opciones, la que tiene la letra correcta dibujada en gran tamaño. |
| Mundo 2 | La Cueva de los Ecos | Asociación fonema-grafema | Azul profundo | El niño escucha un sonido (fonema) y debe arrastrar una "burbuja de sonido" hacia la letra o combinación de letras (grafema) que lo representa, entre varias opciones dispuestas como cristales en la pared de la cueva. |
| Mundo 3 | El Taller de Palabras | Formación de palabras | Naranja cálido | El niño ve la imagen de un objeto y debe arrastrar las letras desordenadas (piezas de madera) hasta la mesa de trabajo, en el orden correcto, para formar la palabra; al completarla, Leo la lee en voz alta celebrando el resultado. |
| Mundo 4 | La Biblioteca Mágica | Comprensión lectora | Púrpura suave | El niño lee (o escucha) un texto corto y luego responde 2 o 3 preguntas de selección múltiple sobre lo que acaba de leer, eligiendo entre opciones ilustradas o de texto simple. |
| Mundo 5 | El Castillo de la Escritura | Escritura y ortografía | Rojo vino | El niño escucha una palabra narrada y la escribe en un pergamino usando un teclado simplificado; si comete un error ortográfico, la letra incorrecta se resalta (por ejemplo, con un sello de tinta) sin revelar la palabra completa. |

### 2.2 Ficha de diseño por mundo

#### Mundo 1: El Bosque de las Letras

- **Habilidad que refuerza:** Reconocimiento de letras · **Requerimiento base:** RF7
- **Guía / mascota:** Leo, un búho joven que recién está aprendiendo el abecedario junto con el niño.
- **Paleta de color:** Verde hoja (`#6AAF3C`) con acentos amarillo sol.
- **Concepto narrativo y visual:** Un bosque luminoso y ordenado, con árboles cuyas copas tienen forma de letras y animales pequeños que "hablan" con el sonido de cada letra. La ambientación evita elementos oscuros o amenazantes: es de día, con colores cálidos y saturados pero no estridentes.
- **Mecánica principal:** El niño escucha el sonido de una letra que emite un animal del bosque y toca, entre varias hojas u opciones, la que tiene la letra correcta dibujada en gran tamaño.
- **Estructura de niveles:** Se organiza en bloques cortos (por ejemplo, vocales, luego consonantes frecuentes, luego letras con sonido similar como b/d o p/q), de 6 a 8 ejercicios por bloque para no cansar al niño.
- **Progresión y desbloqueo:** Cada bloque superado ilumina una nueva zona del bosque en el mapa del mundo; al completar todos los bloques, el bosque queda completamente iluminado y se otorga la insignia de "Mundo 1 completado" (RF6), desbloqueando el Mundo 2.

#### Mundo 2: La Cueva de los Ecos

- **Habilidad que refuerza:** Asociación fonema-grafema · **Requerimiento base:** RF8
- **Guía / mascota:** Leo el búho ahora lleva una linterna: guía al niño entre los ecos de la cueva, donde cada sonido "rebota" hasta encontrar su letra.
- **Paleta de color:** Azul profundo (`#2E5395`) con destellos turquesa que simulan ondas de sonido.
- **Concepto narrativo y visual:** Una cueva cálida y segura (no oscura ni tenebrosa), decorada con formaciones de cristal que vibran al ritmo de cada sonido reproducido, representando visualmente la idea de "ondas sonoras" que el niño debe atrapar y llevar a su letra correspondiente.
- **Mecánica principal:** El niño escucha un sonido (fonema) y debe arrastrar una "burbuja de sonido" hacia la letra o combinación de letras (grafema) que lo representa, entre varias opciones dispuestas como cristales en la pared de la cueva.
- **Estructura de niveles:** Empieza con fonemas simples de una sola letra y avanza hacia combinaciones como "ch", "ll" o "rr", incrementando la cantidad de opciones distractoras conforme sube la dificultad (RF4).
- **Progresión y desbloqueo:** Cada acierto enciende un cristal de la cueva; al completar el mundo, todos los cristales brillan a la vez, se entrega la insignia correspondiente (RF6) y se abre el camino hacia el Mundo 3.

#### Mundo 3: El Taller de Palabras

- **Habilidad que refuerza:** Formación de palabras · **Requerimiento base:** RF9
- **Guía / mascota:** Leo se pone un delantal de "constructor" y ayuda al niño a "ensamblar" palabras como si fueran piezas de un juego de bloques.
- **Paleta de color:** Naranja cálido (`#E08E3E`) con detalles de madera, como un taller de carpintería para niños.
- **Concepto narrativo y visual:** Un taller acogedor lleno de piezas de letras de madera de colores, mesas de trabajo y estanterías con imágenes de objetos cotidianos (una casa, un gato, el sol). Refuerza la idea de que las palabras se "construyen" a partir de piezas más pequeñas ya conocidas (letras y sonidos de los mundos 1 y 2).
- **Mecánica principal:** El niño ve la imagen de un objeto y debe arrastrar las letras desordenadas (piezas de madera) hasta la mesa de trabajo, en el orden correcto, para formar la palabra; al completarla, Leo la lee en voz alta celebrando el resultado.
- **Estructura de niveles:** Comienza con palabras de 3 a 4 letras sin distractores y avanza hacia palabras más largas o con letras "sobrantes" que no pertenecen a la palabra, según la dificultad ajustada por RF4.
- **Progresión y desbloqueo:** Cada palabra construida se cuelga como un "cartel terminado" en el taller; al llenar el taller de carteles, se obtiene la insignia del Mundo 3 (RF6) y se habilita el Mundo 4.

#### Mundo 4: La Biblioteca Mágica

- **Habilidad que refuerza:** Comprensión lectora · **Requerimiento base:** RF10
- **Guía / mascota:** Leo se convierte en "bibliotecario" y saca libros pequeños y coloridos de estanterías flotantes para leerlos junto al niño.
- **Paleta de color:** Púrpura suave (`#8A6FB0`) con toques dorados, evocando libros antiguos pero acogedores.
- **Concepto narrativo y visual:** Una biblioteca amigable y luminosa, sin pasillos largos ni espacios intimidantes: libros flotantes de portadas ilustradas se abren al tocarlos, mostrando un texto breve acompañado de imágenes y la opción de narración en audio (RF5).
- **Mecánica principal:** El niño lee (o escucha) un texto corto y luego responde 2 o 3 preguntas de selección múltiple sobre lo que acaba de leer, eligiendo entre opciones ilustradas o de texto simple.
- **Estructura de niveles:** Los textos iniciales son de 1 a 2 oraciones con preguntas literales ("¿de qué color era el gato?"); en niveles más avanzados incluyen inferencias sencillas ("¿por qué el gato tenía frío?"), según la dificultad definida por RF4.
- **Progresión y desbloqueo:** Cada libro leído y respondido correctamente se suma a una "colección personal" visible en la estantería del niño; al completar la colección del mundo se otorga la insignia (RF6) y se abre el Mundo 5.

#### Mundo 5: El Castillo de la Escritura

- **Habilidad que refuerza:** Escritura y ortografía · **Requerimiento base:** RF11
- **Guía / mascota:** Leo aparece con una capa de "escriba real": ayuda al niño a inscribir palabras en pergaminos usando el teclado simplificado en pantalla.
- **Paleta de color:** Rojo vino (`#A6444A`) combinado con dorado, transmitiendo un logro final, sin resultar intimidante.
- **Concepto narrativo y visual:** Un castillo cálido, más una sala de escritura que una fortaleza, con pergaminos, plumas y sellos como elementos decorativos. Representa el cierre del recorrido: aquí el niño ya no solo reconoce ni construye, sino que produce escritura de forma autónoma.
- **Mecánica principal:** El niño escucha una palabra narrada y la escribe en un pergamino usando un teclado simplificado; si comete un error ortográfico, la letra incorrecta se resalta (por ejemplo, con un sello de tinta) sin revelar la palabra completa.
- **Estructura de niveles:** Inicia con palabras cortas y de ortografía regular, y avanza hacia palabras con reglas ortográficas especiales (uso de "h", "b/v", acentos), en línea con la dificultad ajustada por RF4.
- **Progresión y desbloqueo:** Cada pergamino escrito correctamente se sella y se guarda en el "libro real" del niño; al completar el mundo se entrega la insignia final de escritura (RF6), cerrando el recorrido completo de los 5 mundos.

### 2.3 Criterios de diseño comunes a los 5 mundos

- Todos los mundos usan un mismo personaje guía (Leo) para dar continuidad emocional, evitando que el niño deba aprender una nueva mecánica de navegación en cada mundo.
- La paleta de color de cada mundo es distinta y consistente, para que el niño identifique en qué mundo está incluso sin leer el nombre (refuerza RF2).
- Ningún mundo utiliza elementos visuales que puedan generar miedo o ansiedad (oscuridad excesiva, criaturas amenazantes, sonidos estridentes), en línea con el enfoque de accesibilidad cognitiva y emocional del proyecto.
- La dificultad visual y narrativa de cada mundo escala de forma coherente con el módulo de IA adaptativa (RF4): más opciones, palabras más largas o reglas ortográficas más complejas conforme el niño avanza.
- Cada mundo culmina con un cierre visual claro (bosque iluminado, cueva brillante, taller lleno de carteles, biblioteca completa, libro real sellado) que sirve de disparador natural para la insignia de mundo completado (RF6).

---

## 3. Arquitectura del sistema

### 3.1 Arquitectura que se plantea

La arquitectura de software define cómo interactúan los componentes de un sistema, permitiendo que el código sea más sencillo de entender, mantener y escalar. Se busca evitar el llamado "código espagueti" en el videojuego: una forma desorganizada de escribir código, con falta de estructura y dificultad para el mantenimiento, lo que puede afectar significativamente la escalabilidad del juego a medida que este crece, especialmente al agregar nuevos mundos o mecánicas en el futuro.

### 3.2 Arquitectura por capas

La arquitectura por capas organiza el código en niveles independientes, separando la responsabilidad de la interfaz, la lógica de negocio y la parte de los datos. Esto permite la separación de responsabilidades sin mezclar código de base de datos ni de interfaz, de modo que los cambios realizados en una capa no afecten en gran medida al resto. Asimismo, este tipo de arquitectura favorece la escalabilidad del proyecto gracias a la separación en módulos independientes, permitiendo orden en el proyecto y delimitación clara de responsabilidades por capa.

1. **Mantenibilidad.** Al separar la interfaz, la lógica de negocio, el acceso a datos y la base de datos, si se necesitara modificar algo de la interfaz no sería necesario tocar directamente la lógica de negocio; de igual forma, si se cambiara la base de datos, esto no afectaría en gran medida al motor del juego.
2. **Modificabilidad.** Con respecto a las recomendaciones planteadas, se busca asociar mundos que trabajen una debilidad específica del niño. Gracias a la separación de la capa lógica, agregar un nuevo mundo no implica reescribir el módulo de IA adaptativa ni la capa de persistencia de datos.

### 3.3 Trade-offs

El atributo de calidad que se buscó priorizar fue la **accesibilidad**, con el fin de favorecer las adaptaciones necesarias para los niños, permitiendo implementar ajustes de forma independiente en cada capa sin comprometer al sistema completo.

En la **capa lógica**, el módulo de IA adaptativa (RF4), que también constituye un requerimiento funcional del sistema, es en sí mismo una forma de priorizar la accesibilidad: el objetivo no es que el niño se adapte al sistema, sino que el sistema se adapte al niño, favoreciendo la accesibilidad cognitiva y no solo la visual.

En la **capa de datos**, se busca guardar el progreso de los niños mediante un registro de usuario, de modo que el niño no tenga que empezar de cero cada vez que ingresa al juego. Esto se asocia con una accesibilidad longitudinal: el sistema se vuelve más accesible para el usuario mientras más lo utiliza.

### 3.4 [Diagrama de arquitectura por capas](https://claude.ai/chat/images/arquitectura-capas.png)

![Diagrama de arquitectura por capas](images/arquitectura-capas.png)

### 3.5 Diagrama de secuencia

Permite representar el comportamiento que tiene el sistema; es un diagrama no estructural de UML, mientras que el diagrama de casos de uso responde a qué puede hacer un actor con el sistema, el diagrama de secuencia responde a cómo lo hace el sistema. Se especifica en este caso al niño como actor principal y se le sitúa en el escenario donde se usan los requerimientos funcionales y las historias de usuario para traducir cada criterio de aceptación como mensajes concretos entre las capas de arquitectura, analizando las interacciones: cada flecha del diagrama tiene un justificante, ya sea una historia de usuario o un requerimiento funcional; no es una secuencia inventada.

![[Diagrama de secuencia](https://claude.ai/chat/images/diagrama-secuencia.png)](images/diagrama-secuencia.png)

### 3.6 Diagrama de caso de uso

El diagrama de casos de uso es una representación visual en UML que describe las interacciones entre los usuarios y el sistema. Permite visualizar de forma clara las funciones que el sistema debe cumplir y la comunicación que se establece entre el sistema y cada actor. Además, sirve como herramienta de validación: al presentarlo, se puede verificar que el diseño efectivamente cubre las necesidades identificadas para el usuario, antes de invertir tiempo en su implementación.

En este caso, las relaciones asociadas al actor Niño son las siguientes:

- Seleccionar mundo
- Consultar mis logros
- Jugar minijuego

No se trazó una flecha directa entre el Niño y cada uno de los cinco minijuegos (Mundo 1 a Mundo 5) de forma individual. Esto se debe a que dichos minijuegos están relacionados con "Jugar minijuego" mediante una relación de generalización: cada mundo es una especialización de ese caso de uso general, y por lo tanto hereda automáticamente sus asociaciones con los actores, de la misma manera en que una clase hija hereda los métodos de su clase padre en la Programación Orientada a Objetos. Por eso no fue necesario repetir la asociación del Niño hacia cada mundo.

![[Diagrama de caso de uso](https://claude.ai/chat/images/diagrama-caso-de-uso.png)](images/diagrama-caso-de-uso.png)