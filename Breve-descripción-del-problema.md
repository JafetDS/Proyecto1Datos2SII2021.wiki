Breakout es un videojuego desarrollado por Steve Wozniak en el año 1976 y consiste en una barra ubicada en la parte inferior de la pantalla, la cual es controlada por el jugador, esta puede moverse de izquierda a derecha para intentar no dejar que un balón de color caiga por el límite inferior de la pantalla de juego. Cuando el balón colisiona con una de las barras, éste es rebotado en diferente ángulo y velocidad con la que llega.

La finalidad del juego es que la bola logre hacer contacto y destruir los bloques que se encuentran en la parte superior de la pantalla. Conforme se destruyen más bloques se suman más puntos. Se utiliza color en los bloques para determinar la puntuación que este otorgará.

Este proyecto deberá contar con las siguientes condiciones:
- # Instancia: Ésta está conformada por el jugador (cliente) y los bloques que se encuentran en la mitad superior del área de juego.
- # Bloques: Los bloques tendrán una forma cuadrada, donde existirán diferentes tipos de bloques mencionados a continuación:
   ### ◆ Comunes: aportan 10 puntos, estos se rompen con un toque del balón. 
   ### ◆ Dobles: aporta 15 puntos pero necesitan 2 golpes 
   ### ◆ Triples: aporta 20 puntos pero necesitan 3 golpes  
   ### ◆ Internos: aportan 30 puntos siempre y cuando se destruya con la bola blanca en modo profundidad.   
   ### ◆ Profundos: los bloques profundos no aportan puntos y no se destruyen. Cuando se golpea la bola blanca con estos se obtiene un nivel de profundidad, sí se golpean con un nivel de profundidad se obtienen 2 niveles de profundidad y así sucesivamente. Cuando se activa el modo profundidad en la bola blanca, esta se salta bloques, de manera que si la bola blanca se encuentra en profundidad 2 está no destruye el primer, ni el segundo bloque que toca, si no el tercero. Los bloques profundos aparecen en lugares y cantidades aleatorias. 
   ###◆ Sorpresa: Los estudiantes pueden implementar cualquier funcionalidad adicional a lo especificado en este documento. Las sorpresas obligatorias son: 
      ####● Aumentar la velocidad de la bola. 
      ● Disminuir la velocidad de la bola.  
      ● Aumentar el tamaño de la barra de jugador.  
      ● Disminuir el tamaño de la barra de jugador. 