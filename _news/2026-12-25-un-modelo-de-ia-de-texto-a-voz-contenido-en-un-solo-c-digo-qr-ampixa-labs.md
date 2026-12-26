---
layout: post
title: "Un modelo de IA de texto a voz contenido en un solo código QR • Ampixa Labs"
date:   2026-12-25 13:00:00 -0300
categories: [noticias, inteligencia-artificial]
tags: ai, tts, qrcode, ampixa, hardware, empo, tecnologia, machine-learning
folder: "assets/news/2026-12-25-un-modelo-de-ia-de-texto-a-voz-contenido-en-un-solo-c-digo-qr-ampixa-labs"
image: assets/news/2026-12-25-un-modelo-de-ia-de-texto-a-voz-contenido-en-un-solo-c-digo-qr-ampixa-labs/mqvfhvfjCPxMrnSopyQXVd-1920-80.webp
---

El equipo de ***Ampixa Labs***, un pequeño laboratorio de inteligencia artificial con sede en Nepal, ha logrado algo que parece un truco de magia: comprimir un modelo completo de texto a voz (***TTS***) dentro de un único código QR de apenas **2.795 bytes**. 

Al escanear el código, se abre una página web capaz de convertir texto en audio sin necesidad de descargar modelos pesados. El modelo, bautizado como ***sanoTTS*** ("sano" significa pequeño en nepalí), utiliza solo **8.979 parámetros** en su versión más reducida. Si bien el desarrollador admite que el uso del código QR es más un "gimmick" (un truco publicitario) que una solución práctica de uso diario, el avance técnico abre la puerta a llevar síntesis de voz a dispositivos extremadamente limitados.

{% include galery.html folder=page.folder %}

# La técnica detrás de la compresión extrema

Para lograr este tamaño ridículo, ***Ampixa*** aplicó técnicas de compresión agresivas. En lugar de usar el estándar de 16 bits para cada número, lograron comprimir cada parámetro a un promedio de **2,5 bits**. Esto permitió que la voz pasara de ocupar **18,3 KB** a menos de **2,8 KB**, lo que la hace lo suficientemente pequeña para encajar en un código QR estándar.

Es importante entender cómo funciona: el modelo no genera ondas de sonido directamente. En su lugar, calcula la duración, el tono y la frecuencia de cada sonido, y un código de audio se encarga de la traducción final.

> ¡Ojo! El modelo por sí solo no sabe leer ortografía. Para que funcione, necesita un "traductor" que convierta las palabras (como "through") en fonemas. En la versión web, esto se delega a ***eSpeak NG***, un software de código abierto que pesa unos **11,6 MB**, lo que significa que la mayor parte de la carga de datos sigue viniendo de afuera, aunque el "cerebro" de la voz esté en el QR.

# Rendimiento y calidad: ¿Es usable?

Como era de esperarse, la compresión extrema tiene un costo en la calidad del audio. Al reducir tanto los parámetros, la naturalidad de la voz se ve afectada. Según las pruebas realizadas por el laboratorio, la tasa de error y la percepción humana varían drásticamente según el tamaño del modelo.

| Versión de *sanoTTS* | Tamaño | Error de palabra (WER) | Naturalidad (1–5) |
| :--- | :--- | :--- | :--- |
| **110K voice** | **203 KB** | **3,89%** | **4,19** |
| **26K voice** | **53,3 KB** | **4,23%** | **3,69** |
| **9K voice (16-bit)** | **18,3 KB** | **6,09%** | **2,92** |
| **9K (un código QR)** | **2.795 bytes** | **11,04%** | **2,46** |
| **9K (dos códigos QR)** | **5.590 bytes** | **19,26%** | **2,36** |

Fijate que, aunque la versión de un solo QR es impresionante por su tamaño, la naturalidad cae por debajo de la media. Algunos usuarios en ***Reddit*** compararon el resultado con la voz robótica de ***Microsoft Sam*** de las viejas versiones de ***Windows*** debido a los artefactos y la distorsión.

# El objetivo real: Hardware de ultra bajo consumo

Si bien usar un QR para llevar una voz parece innecesario, el verdadero interés de ***Ampixa Labs*** no es el formato, sino la capacidad de ejecutar estos modelos en chips diminutos. El objetivo es llevar síntesis de voz a microcontroladores como el ***Arduino Uno*** o el ***ESP32-S3***.

De hecho, ya demostraron que su modelo de unos **295.000 parámetros** puede correr 2,6 veces más rápido que el tiempo real en un ***ESP32-S3***, un chip que cuesta apenas unos **3 USD**. Para aplicaciones reales en hardware embebido, el laboratorio sugiere que la versión de **53 KB** es el punto de equilibrio ideal entre peso y calidad.

---

Este experimento demuestra que la optimización de modelos de IA puede ser tan importante como el aumento de su tamaño. Aunque hoy la calidad sea limitada, la capacidad de meter "inteligencia" en pocos kilobytes es la clave para el futuro del ***Internet de las Cosas (IoT)***.

¿Te imaginás un dispositivo doméstico ultra barato que te hable sin depender de la nube? ¡Nos vemos en la próxima noticia!