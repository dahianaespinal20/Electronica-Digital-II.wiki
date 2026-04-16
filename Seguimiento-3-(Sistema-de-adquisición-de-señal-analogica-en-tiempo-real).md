## PROYECTO ACTUAL

### Sistema de adquisición de señal analogica en tiempo real
El sistema implementa la adquisición y procesamiento en tiempo real de una señal ECG utilizando un microcontrolador ESP32. La señal analógica es leída mediante el ADC de 12 bits, verificada en cuanto a conexión de electrodos y posteriormente procesada mediante filtros digitales seleccionados por el usuario (promedio, mediana y exponencial) la señal resultante se visualiza en el monitor serial y se almacena en un archivo .txt. Además, se realiza la detección de latidos mediante un umbral con histéresis, mientras que un temporizador hardware garantiza una frecuencia de muestreo constante de 200 Hz.

### Caracteristicas
- Adquisición de señal ECG mediante ADC de 12 bits.
- Control de la frecuencia de muestreo usando temporizador hardware.
- Implementación de filtros digitales:
  - Promedio móvil.
  - Mediana.
  - Exponencial.
- Selección de filtros por el usuario.
- Visualización en tiempo real.
- Almacenamiento en archivo .txt.
- Uso de LED indicador.
