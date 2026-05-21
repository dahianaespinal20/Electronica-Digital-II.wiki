## PROYECTO ACTUAL

### Monitoreo de temperatura-humedad-ACC
En este laboratorio se desarrolló un sistema de monitoreo biomédico utilizando una ESP32 programada en MicroPython el sistema permite supervisar variables ambientales y de movimiento en tiempo real mediante sensores conectados al microcontrolador, además de generar alertas locales y remotas cuando se detectan condiciones fuera de los límites establecidos, el programa incorpora sensores como el DHT11 para la medición de temperatura y humedad, y el MPU6050 para la detección de movimiento y aceleraciones bruscas adicionalmente, se implementó un buzzer controlado mediante PWM para generar alarmas sonoras y un botón de pánico para activar alertas manuales de emergencia.
El sistema también incluye comunicación WIFI para permitir la conexión a un servidor web y a un bot de Telegram, posibilitando el monitoreo remoto de las variables del sistema desde cualquier navegador o dispositivo móvil, mediante la página web se visualizan en tiempo real los valores medidos por los sensores y el estado general del sistema, mientras que el bot de Telegram permite recibir alertas automáticas y responder consultas realizadas por el usuario.

### Caracteristicas
- Medición de temperatura y humedad mediante sensor DHT11.
- Detección de movimiento utilizando sensor MPU6050.
- Generación de alarmas sonoras mediante buzzer y señales PWM.
- Implementación de botón de pánico para alertas de emergencia.
- Comunicación WIFI para monitoreo remoto.
- Implementación de servidor web para visualización de variables en tiempo real.
- Comunicación mediante bot de Telegram para envío de alertas y consultas remotas.
