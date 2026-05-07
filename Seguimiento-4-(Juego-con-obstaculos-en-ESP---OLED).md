## PROYECTO ACTUAL

### Juego con obstáculos en ESP + OLED
En este seguimiento se realizó un minijuego utilizando una ESP32 programada en MicroPython y una pantalla OLED SSD1306; este consiste en un juego de esquivar obstáculos en tiempo real mediante el uso de pulsadores físicos, donde el jugador debe evitar chocar con diferentes obstáculos presentados en cada uno de los niveles; el programa incorpora una máquina de estados que permite gestionar diferentes estapas del juego incluyendo menú principal donde se encuentran los tres modos de juego con características distintas: clásico, contrarreloj y hardcore, cada uno con variaciones en velocidad, aspecto de los obstáculos y formas de jugar; además de estados como juego activo, pausa, victoria y final de partida.

### Caracteristicas
- Implementación de un minijuego utilizando ESP32 y pantalla OLED SSD1306.
- Navegación mediante pulsadores físicos.
- Sistema de menú con modos clásico, time y hardcore.
- Generación aleatoria de obstáculos.
- Detección de colisiones en tiempo real.
- Reproducción de efectos sonoros mediante buzzer y señales PWM.
- Visualización de puntaje, temporizador y estados del juego en pantalla OLED.