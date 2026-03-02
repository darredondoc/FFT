import librosa
import librosa.display
import matplotlib.pyplot as plt
import numpy as np

# 1. Cargar el archivo
path = "D:\\Unal\\2026-1\\Oh Qué Será_.mp3" 
#"D:\\Unal\\2026-1\\Oh Qué Será_.mp3" 
#"D:\\Descargas\\Tono de referencia del LA 440HZ - Diapasón para Afinar tu Instrumento.mp3"
y, sr = librosa.load(path)

# 2. Elegir un "pedacito" (ejemplo: del segundo 5 al 7)
inicio_seg = 20
fin_seg = 25
y_slice = y[inicio_seg * sr : fin_seg * sr]

plt.figure(figsize=(10, 4))
librosa.display.waveshow(y_slice, sr=sr)
plt.title('Segmento de la Canción: Amplitud vs Tiempo')
plt.xlabel('Tiempo (s)')
plt.ylabel('Amplitud')
plt.show()

# Calcular la FFT
fft = np.fft.fft(y_slice)
magnitude = np.abs(fft) # Obtenemos la magnitud (fuerza de cada frecuencia)
frequency = np.linspace(0, sr, len(magnitude)) # Creamos el eje de frecuencias

# Solo nos interesa la primera mitad (frecuencias positivas)
left_frequency = frequency[:len(frequency)//2]
left_magnitude = magnitude[:len(magnitude)//2]

plt.figure(figsize=(10, 4))
plt.plot(left_frequency, left_magnitude)
plt.title('Espectro de Frecuencias (FFT)')
plt.xlabel('Frecuencia (Hz)')
plt.ylabel('Magnitud')
plt.show()
