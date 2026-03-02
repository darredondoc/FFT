# Análisis de Espectro de Frecuencias (FFT) con Python

Aplicación en Python para el procesamiento de señales de audio. Este proyecto permite cargar archivos sonoros, realizar segmentación temporal (**slicing**) y visualizar tanto la forma de onda como el espectro de frecuencias mediante la **Transformada Rápida de Fourier (FFT)**.

## 🚀 Funcionalidades
* **Carga de Audio:** Uso de `Librosa` para obtener la serie temporal ($y$) y el *Sample Rate* ($sr$).
* **Procesamiento:** Cálculo de la FFT para descomponer la señal en sus componentes de frecuencia.
* **Visualización:** Gráficos detallados de Amplitud vs. Tiempo y Magnitud vs. Frecuencia (Hz).

## 📊 Resultados
Aquí puedes ver la relación entre la señal original y su espectro:
![Amplitud](Amplitud.png)
![Espectro](FFT_example.png)
