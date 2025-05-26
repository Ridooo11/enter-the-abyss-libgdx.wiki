# 1. Introducción

## 1.1 Objetivo
El objetivo del trabajo es desarrollar un videojuego en red de supervivencia en 2D para PC, inspirado en el estilo y las mecánicas del juego Enter the Gungeon, un roguelike de acción en el que los jugadores exploran mazmorras, enfrentan oleadas de enemigos y recolectan armas y objetos únicos en su lucha por sobrevivir. 
Este videojuego será programado en Java, utilizando la versión 8 update 441, e integrará el framework LibGDX en su versión 1.13.1.
El propósito principal del proyecto es fortalecer las habilidades de investigación y el aprendizaje autónomo, aplicando los conocimientos adquiridos durante la materia Programación sobre Redes, para llevar a cabo el desarrollo completo de un videojuego. A través de esta experiencia, se busca profundizar en el uso de LibGDX, explorando sus capacidades como una herramienta clave para el desarrollo de videojuegos en Java.
Al concluir el proyecto, se pretende haber cumplido con los objetivos propuestos. Este trabajo permitirá consolidar conocimientos en programación, redes y diseño de videojuegos, brindando una experiencia integral que combine la resolución de problemas, el pensamiento creativo y el desarrollo técnico en un entorno práctico.

![enter the gungeon](https://drive.google.com/uc?export=view&id=1m2gtspDznwsBfqA5G8GHCM3bYzgGcii6) 
###### Figura 1. Imagen del juego Enter The Gungeon

### [Resumen del juego Enter the Gungeon](https://www.youtube.com/watch?v=Y-ZDy8fqeEk)

# 1.2 Alcance
El alcance del proyecto **"Enter The Abyss"** involucra la creación del juego utilizando las tecnologías mencionadas, incluyendo tanto la versión de un jugador como la versión multijugador (en red). En términos de contenido y funcionalidades, el alcance se define de la siguiente manera:
## Alcance Deseable:
El proyecto incluirá la creación de distintos personajes para ir cambiando a lo largo de todo el juego, esto significa que antes de ingresar a una mazmorra podrá cambiar de personaje. También tendrá una variedad de armas como lanzacohetes, explosivos, etc.
Implementar un inventario para que el jugador pueda cambiar su armadura, armas, etc.
También incluirá cuatro mazmorras distintas con sus respectivos enemigos y jefes diferenciales de cada uno.
Se hará un lobby que funcionará como base principal y donde el jugador podrá seleccionar el personaje que desea utilizar en la partida.

## Alcance Mínimo:
En caso de no alcanzar el alcance deseable completo, se implementarán como mínimo dos mazmorras, con algunas salas que la incluyan. Esta proporcionará un entorno básico pero completo para la experiencia de juego, incluyendo peleas ante enemigos y el recorrido hasta el final de la misma.
El juego mínimo incluirá al menos dos personajes jugables con habilidades básicas y su arma principal. También se incluirán distintos enemigos y bosses que irán variando según las salas y las mazmorras con distintas dificultades donde se tendrá que mejorar al personaje para que no haya tanta dificultad para vencerlo.
En términos de equipamiento, el alcance mínimo contempla un arma básica, tres corazones de vida y una armadura ligera. Luego a medida que vayas eliminando enemigos podrás mejorar tu arma o tus habilidades mediante una interfaz de mejora del jugador donde allí podrás incrementar tu cadencia de disparo, velocidad de movimiento, subir daño, etc. Por otro lado habrá una sala en cada mazmorra donde se encontrará una tienda donde el usuario podrá comprar distintos objetos, como por ejemplo: corazones faltantes.
Este alcance mínimo garantiza que los jugadores tengan una experiencia básica pero completa de supervivencia, mientras que el alcance deseable proporciona una experiencia rica y variada con múltiples salas y mazmorras y diversos elementos de juego.

# 2. Temas a investigar

## Bibliotecas y Frameworks Específicos para Desarrollo de Juegos
- **LibGdx:** Investigar cómo utilizar el framework LibGdx para desarrollar el juego. Esto incluye entender su arquitectura, las herramientas que proporciona para la creación de gráficos 2D, manejo de eventos y más.]


## Herramientas de Desarrollo y Plataformas de Despliegue
- **Software Tiled:** Explorar el uso del software Tiled para construir las salas individuales de la mazmorra, utilizando tiles y elementos interactivos del juego. Esto incluye cómo integrar estos diseños con LibGdx.
- **Dungeon Map Doodler:** Aprender a usar este software nos va a permitir planificar la estructura general de la mazmorra, definiendo la distribución de las salas y su interconexión dentro del nivel.

## Assets para su Utilización en el Proyecto
- **Gráficos y Sprites:** Investigar recursos y técnicas para crear o adquirir sprites y tilesets que se adapten al estilo visual del juego.
- **Animaciones:** Aprender a crear y gestionar animaciones de personajes y elementos dentro del juego.


## Música y Efectos Sonoros
- **Bancos de Sonido:** Identificar recursos donde se puedan obtener música y efectos sonoros libres de derechos o con las licencias adecuadas.
- **Integración de Sonido en LibGdx:** Investigar cómo incorporar y manejar música y efectos sonoros dentro del juego usando LibGdx.	


## Gestión del Proyecto
- **Control de versiones:** Aprender a usar sistemas de control de versiones como Git para gestionar el código fuente del proyecto.

# 3. Descripción de la propuesta
## Concepto y Trama del Juego
**Enter the Abyss** es un juego de acción y supervivencia con elementos roguelike, ambientado en un mundo post-apocalíptico donde ha colapsado tras un evento conocido como El Gran Silencio. Los jugadores asumen el papel de sobrevivientes que se adentran en El Abismo, una mazmorra  misteriosa, cambiante y llena de secretos, con el objetivo de reconstruir lo que queda de la humanidad.
A lo largo de la aventura, los jugadores deberán explorar zonas peligrosas, recolectar recursos, mejorar sus habilidades, y vencer a todo lo que se les oponga para sobrevivir. Pero no estarán solos: criaturas mutadas, especies desconocidas y otros formidables jefes hostiles acechan en cada rincón de la mazmorra.
Cada expedición al Abismo es única, con entornos desafiantes que evolucionan según las decisiones del jugador. A medida que avanzan, descubrirán tecnologías olvidadas y fragmentos de la historia del viejo mundo, los cuales pueden marcar la diferencia entre la extinción... o un nuevo comienzo.

![portada](https://drive.google.com/uc?export=view&id=1AgH9NOpO1kRrDP-w8KYfGk0G1TLRnIUQ)
###### Figura 2. Portada del juego enter the abyss

## Vista y Aspecto Gráfico
Enter the Abyss se presentará con una vista cenital (top-down view) dinámica, diseñada para ofrecer una experiencia de combate ágil y precisa, similar a la de juegos como Enter the Gungeon. Esta perspectiva permite a los jugadores tener un control total del entorno, esquivar ataques enemigos con precisión y reaccionar rápidamente a las amenazas del terreno.
El juego contará con gráficos en 2D con estilo pixel art, pero con un enfoque más fluido, oscuro y detallado, que combina la crudeza del mundo post-apocalíptico con efectos visuales impactantes como explosiones, rayos de energía y animaciones intensas. El estilo gráfico busca crear una atmósfera vibrante y tensa, donde cada rincón del Abismo se sienta vivo, misterioso y lleno de peligro.
Este enfoque visual no solo hace que el juego sea visualmente atractivo, sino que también potencia la claridad en el combate, la lectura rápida del entorno, y refuerza el tono caótico y retorcido del mundo en ruinas que rodea al jugador.

![aspecto grafico](https://drive.google.com/uc?export=view&id=1V4H3ln5vsfYsxPqwGUdlwHfSZOKyz_kz)
###### Figura 3. Aspecto gráfico del juego de Enter the Gungeon

## Controles del Juego
- **Movimiento:** Las teclas de flechas (↑, ↓, ←, →) o las teclas W, A, S, D para mover al personaje en las cuatro direcciones.
- **Rodar:** Con click derecho el personaje va a rodar, esto le permite esquivar los ataques de los enemigos. 
- **Ataque:** La tecla Espacio o clic izquierdo para atacar a enemigos con el arma.
- **Menú de Pausa:** La tecla Esc abre el menú de pausa, permitiendo acceder a opciones de configuración, guardar el juego, etc.
- **Interfaz tienda:** Se deberá estar cerca y apretar la tecla E para interactuar con el vendedor.
- **Interfaz mejora:** Se deberá tocar la tecla TAB para abrir la interfaz de las habilidades del personaje.

## Mecánicas de Juego
- **Recolección de objetos:** Los jugadores podrán recoger objetos tanto del entorno como aquellos que sean soltados por los enemigos al ser derrotados.
- **Mejoras:** Usando los recursos recolectados (objetos), los jugadores pueden mejorar sus armas y habilidades.
- **Exploración:** Los jugadores podrán recorrer libremente la mazmorra, descubriendo nuevas salas, enfrentando desafíos y recolectando recompensas a medida que avanzan en el mapa. 
- **Combate:** Los jugadores deben defenderse de enemigos y jefes finales con sus armas y respectivas habilidades.
- **Multijugador:** Los jugadores pueden colaborar o competir con otros jugadores en línea.

## Reglas y Objetivos
- **Completar mazmorra:** El principal objetivo es limpiar la mazmorra en el menor tiempo posible gestionando adecuadamente las monedas soltadas por los enemigos para así mejorar de manera efectiva las habilidades de tu personaje.
- **Exploración y mejora:** Exploración de mazmorras en busca de recursos para la mejora de habilidades y del personaje.
- **Salas principales y jefes:** Se deberán eliminar todos los enemigos de las salas anteriores para así finalmente a lo último de la mazmorra enfrentarte a un poderoso jefe donde al vencerlo te dará grandes recompensas.
- **Muerte Absoluta:** Al morir, el jugador pierde todo el progreso de la partida actual.

## Diseño de mazmorras.
Las mazmorras estarán divididas por secciones (salas), en estas salas se encontrarán los enemigos que se deberán derrotar para continuar con la siguiente sala, llegado a la última sala de la mazmorra se encontrará un jefe final. Si este se derrota se dará por superada la mazmorra, y se irá a la siguiente.

## Personajes y Elementos del Juego
### Personajes
- **Personajes Jugables:** Los jugadores van a tener un personaje asignado, uno para el jugador 1 y otro para el jugador 2.

![personaje](https://drive.google.com/uc?export=view&id=1UfYt8EgxrCsoL28UnCY09B9gEmlFAr5d)
###### Figura 4. Personaje


## PNJs (Personajes No Jugables)
- **Enemigos:** Pueden representar una amenaza para el jugador y deben ser derrotados.
- **Jefes o bosses:** Van a ser el desafío final de la mazmorra.
- **Vendedor:** Maneja la tienda, permitiendo comprar armas y mejorar al personaje.

![vendedor (orgrini tiendini)](https://drive.google.com/uc?export=view&id=1O5uGlrt23-33xJPG96wBPcD_DbMCbaLn)
###### Figura 5. Vendedor de la tienda (Ogrini Tiendini)

## Elementos del Juego
### Armas
- **Principal:** Cada personaje tendrá su arma inicial característica de cada uno.
### Recolección de objetos
- **Monedas:** Utilizadas para la mejora de habilidades del personaje. Se consiguen eliminando a los enemigos de todas las salas.

# 4. Aportes 

El desarrollo del proyecto "Enter the abyss" aportará varias características y mejoras que lo diferenciarán significativamente de juegos similares como Enter the gungeon. A continuación, se enumeran las principales aportaciones que hacen de "Enter the abyss" un juego único y especial:

## Mecánicas de Juego
- A diferencia de otros títulos del género bullet hell o roguelike dungeon crawler, como Enter the Gungeon, donde el progreso del jugador está fuertemente vinculado a la recolección de armas cada vez más poderosas y sin mejora de habilidades, nuestro juego propone una experiencia completamente diferente: la evolución del jugador estará centrada en la mejora estratégica de habilidades.

## Jugabilidad Basada en Decisiones y Habilidad
- Desde el comienzo del juego, el jugador será desafiado a tomar decisiones conscientes sobre qué aspectos de su personaje desea fortalecer, lo que crea una capa más profunda de inmersión y personalización. Las armas, aunque presentes, no serán el centro del poder, sino herramientas de apoyo. El verdadero avance provendrá de cómo el jugador elige potenciar:
- **Cadencia de disparo:** mejora en el tiempo de reacción o habilidades tipo "bullet time".
- **Agilidad:** mayor velocidad de movimiento o esquiva más precisa.
- **Recarga:** mayor velocidad de recarga.


## Un Progreso Real del Jugador
- Esta propuesta busca formar una "burbuja inmersiva" mucho más potente que en otros títulos similares, ya que el jugador sentirá que su progreso no depende de la suerte de encontrar un arma poderosa, sino de su capacidad de análisis, su estilo de juego y su ejecución en cada partida.
- Este diseño también promueve la rejugabilidad: cada run será distinto no por el loot aleatorio, sino por las decisiones estratégicas del jugador sobre cómo construir su personaje.




















 


