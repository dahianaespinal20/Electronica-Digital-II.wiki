## PROYECTO ACTUAL

### Cuna Inteligente para Monitoreo Ambiental y Movimiento

En este proyecto se desarrolló una cuna inteligente utilizando una ESP32 programada en MicroPython. El sistema permite supervisar variables ambientales y de movimiento en tiempo real con el fin de proporcionar condiciones adecuadas para el bienestar del bebé. Para ello, se emplean sensores encargados de medir temperatura, humedad, iluminación y movimiento, cuyos datos son procesados por la ESP32 para tomar decisiones automáticas.
El sistema incorpora un sensor DHT11 para la medición de temperatura y humedad, un sensor de luz para monitorear las condiciones de iluminación del entorno y un sensor MPU6050 para detectar movimientos o vibraciones en la cuna. Además, se utiliza un pulsador para simular la detección de la presencia del bebé dentro de la cuna.
Como elementos de actuación, el sistema cuenta con un ventilador y una celda Peltier para el control térmico, un servomotor para generar movimientos de balanceo, LEDs indicadores para señalar estados de funcionamiento y un buzzer para emitir alertas sonoras cuando se detectan condiciones fuera de los rangos establecidos.

### Caracteristicas

- Medición de temperatura y humedad mediante sensor DHT11.
- Monitoreo de iluminación mediante sensor de luz.
- Detección de movimiento utilizando sensor MPU6050.
- Simulación de presencia del bebé mediante pulsador.
- Activación automática de ventilador y celda Peltier para control de temperatura.
- Generación de movimiento de balanceo mediante servomotor.
- Indicadores visuales mediante LED verde y LED rojo.
- Generación de alarmas sonoras mediante buzzer controlado por PWM.
- Procesamiento y control automático utilizando una ESP32 programada en MicroPython.
- Monitoreo continuo de las variables ambientales y de movimiento en tiempo real.




