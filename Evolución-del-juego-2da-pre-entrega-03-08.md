# 1. Elección de diseño 
- En nuestro juego decidimos implementar la carga y renderizado de los mapas mediante la tecnología Tiled con un Viewport adaptable a distintas resoluciones de tamaño. Se utilizo esta tecnología para agilizar el proceso de creación de mapas jugables.
- Para la creación del personaje y sus respectivas animaciones decidimos utilizar Sprite sheets, para mas control de los distintos Frames que contiene dentro.
- En este juego se implementa una cámara centrada en el jugador que ajusta su posición automáticamente para mantener al personaje principal en el centro de la pantalla.
- Dentro del proyecto se utilizan distintas interfaces las cuales permiten distintas interacciones del usuario con el juego, como el menú de pausa, de inicio, y una interfaz de mejora.
# 2. Mecánicas implementadas
- En la estructura de los mapas la tecnología Tiled nos permitió implementar de una forma sencilla las colisiones entre personajes y objetos.
- Se implementa una interfaz de mejora (árbol de habilidades), donde el usuario podrá mejorar sus características dentro del juego.
- Movimientos del personaje, tanto hacia todas las direcciones, como para realizar ataques.
- se agregaron Sprite Sheets e iconos para las distintas animaciones y objetos dentro del juego.
# 3. Desafíos
- Entender LibGDX. Comprender la estructura de como funciona para poder tirar código que corra.
- Hubo inconvenientes al momento de renderizar las texturas del mapa. Se busco investigar sobre como funciona LibGDX para lograr el objetivo.
- Se encontró muchos problemas para lograr un funcionamiento correcto de las colisiones de los personajes con los bordes u objetos del mapa. Se busco entender como funcionan los atributos que se le puede asignar a las capas de objetos en Tiled.