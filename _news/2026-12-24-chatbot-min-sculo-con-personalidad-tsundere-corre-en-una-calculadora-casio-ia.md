---
layout: post
title: "Chatbot minúsculo con personalidad 'tsundere' corre en una calculadora Casio • IA"
date:   2026-12-24 13:20:00 -0300
categories: [noticias, inteligencia-artificial, sistemas]
tags: ustm-1, casio, ia, chatbot, hardware, embedded, machine learning, software
image: assets/news/2026-12-24-chatbot-min-sculo-con-personalidad-tsundere-corre-en-una-calculadora-casio-ia/cpXat9TxUH68FfW6Rp2pXH-1920-80.webp
---

![cover]({{ base.url }}/assets/news/2026-12-24-chatbot-min-sculo-con-personalidad-tsundere-corre-en-una-calculadora-casio-ia/cpXat9TxUH68FfW6Rp2pXH-1920-80.webp)

Correr un chatbot local en una PC de escritorio suele ser una tarea sencilla, pero llevarlo al extremo de las restricciones de hardware es otro cantar. El desarrollador Mingaycat acaba de presentar ***USTM-1*** (Ultra Small Tsundere Model v1), un chatbot personalizado de apenas **155.472 parámetros** capaz de ejecutarse de forma nativa en una calculadora gráfica ***Casio fx-9750GIII***.

Aunque no es una herramienta útil para resolver problemas académicos, este experimento demuestra que es posible desplegar inteligencia artificial en dispositivos con recursos extremadamente limitados.

# Detalles técnicos del *USTM-1*

El modelo fue entrenado desde cero utilizando una precisión nativa de **4 bits** (***MXFP4***) sobre una ***AMD Radeon 760M APU***, empleando un corpus de **300 millones de tokens**. La clave de su funcionamiento radica en su tamaño ínfimo, diseñado específicamente para encajar en las limitaciones de la serie de calculadoras ***Casio fx-GIII***.

Estas son sus especificaciones de ocupación de recursos:

* **Almacenamiento Flash:** **98,25 KiB**.
* **Memoria RAM:** Aproximadamente **67,8 KiB**.
* **Rendimiento:** Alrededor de **1 token por segundo**.

> ¡Ojo! Debido a la escasa memoria disponible, el contexto del chatbot se resetea cada pocos mensajes, por lo que no podés mantener una conversación larga sin que el modelo "olvide" lo que venían hablando.

# Más que una utilidad: una prueba de concepto

Es importante aclarar que ***USTM-1*** no es una herramienta de productividad. De hecho, el desarrollador le dio una personalidad de tipo "tsundere" (un arquetipo de anime que es hostil pero con matices afectuosos) para disfrazar su falta de capacidad cognitiva. 

El modelo no fue entrenado en áreas de conocimiento general, programación o matemáticas. Si intentás usarlo para resolver una multiplicación, es probable que te responda con frases como "¿Por qué me preguntás eso?" o simplemente te diga "¡Cerrá la boca!".

A pesar de su comportamiento errático, el proyecto es una señal de hacia dónde podrían ir los modelos altamente cuantizados. La capacidad de ejecutar modelos locales en hardware económico, como microcontroladores ***ESP32*** o teléfonos antiguos, podría transformar la interacción con la IA en entornos casuales donde no se requiera la potencia de un modelo de frontera en la nube.

# Cómo instalarlo en tu calculadora

Si tenés una calculadora de la serie ***Casio fx-GIII*** y querés probar este experimento, podés seguir estos pasos:

1. Descargá la aplicación desde el repositorio oficial en ***GitHub***.
2. Conectá tu calculadora a la PC.
3. Copiá el archivo de ejecución **TSUNCHAT.g1a** directamente a la raíz del dispositivo.

Si no tenés el hardware a mano, el desarrollador también habilitó una versión para probar el chatbot directamente en la PC.

---

Este experimento es un recordatorio de que, con la cuantización adecuada, el software puede adaptarse a hardware que antes considerábamos obsoleto o insuficiente. ¿Te imaginás tener un asistente personal integrado en una calculadora o un reloj inteligente básico?

¡Gracias por leer! Nos vemos en la próxima noticia.