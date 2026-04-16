## PROYECTO ACTUAL

### SISTEMA DE ADQUISICIÓN DE SEÑAL ANALOGICA EN TIEMPO REAL
El sistema implementa la adquisición y procesamiento en tiempo real de una señal ECG utilizando un microcontrolador ESP32. La señal analógica es leída mediante el ADC de 12 bits, verificada en cuanto a conexión de electrodos y posteriormente procesada mediante filtros digitales seleccionados por el usuario (promedio, mediana y exponencial) la señal resultante se visualiza en el monitor serial y se almacena en un archivo .txt. Además, se realiza la detección de latidos mediante un umbral con histéresis, mientras que un temporizador hardware garantiza una frecuencia de muestreo constante de 200 Hz.

### Caracteristicas
Adquisición de señal ECG mediante ADC de 12 bits.

Control de la frecuencia de muestreo usando temporizador hardware.

Implementación de filtros digitales:
     * Promedio móvil.
     * Mediana.
     * Exponencial.

Selección de filtros por el usuario (uno, varios, todos o ninguno).

Visualización de la señal en tiempo real por monitor serial.

Almacenamiento de datos en archivo .txt.

Uso de LED indicador de adquisición.