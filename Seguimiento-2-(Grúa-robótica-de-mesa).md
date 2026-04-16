## PROYECTO ACTUAL

### GRÚA ROBOTICA DE MESA
Este proyecto consiste en el diseño e implementación de una grúa robótica de sobremesa controlada mediante un ESP32, programado para integrar control manual y automático, el sistema permite manipular la grúa en tiempo real utilizando dos potenciómetros que regulan la rotación de la base y la elevación del brazo, simulando el funcionamiento de un operador real. Adicionalmente, el sistema incorpora pulsadores gestionados mediante interrupciones y técnicas de antirrebote por software, los cuales activan modos automáticos uno de estos modos permite que la grúa regrese de manera controlada a su posición inicial, mientras que otro ejecuta una secuencia de movimientos predefinida. Durante estos procesos, se utilizan indicadores como LEDs y un buzzer para señalar el estado del sistema.
El proyecto integra conceptos clave como conversión analógico-digital (ADC), generación de señales PWM para el control de servomotores, manejo de interrupciones y control por estados, logrando un sistema interactivo y funcional.

## Caracteristicas
- Control manual de la grúa mediante dos potenciómetros.
- Uso de dos servomotores para movimiento (base y brazo).
- Implementación de ADC con diferentes resoluciones (10 y 12 bits).
- Generación de señales PWM para posicionamiento de los servos.
- Dos modos automáticos:
  - Retorno a posición inicial.
  - Ejecución de secuencia predefinida.