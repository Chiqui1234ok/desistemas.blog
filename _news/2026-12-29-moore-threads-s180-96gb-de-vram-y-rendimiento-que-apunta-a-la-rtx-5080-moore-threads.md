---
layout: post
title: "Moore Threads S180: 96GB de VRAM y rendimiento que apunta a la RTX 5080 • Moore Threads"
date:   2026-12-29 19:59:46 -0300
categories: [hardware, noticias]
tags: moore threads, s180, gpu, vram, ai, inteligencia artificial, hardware, nvidia, rtx 5080, gaming
folder: "assets/news/2026-12-29-moore-threads-s180-96gb-de-vram-y-rendimiento-que-apunta-a-la-rtx-5080-moore-threads"
image: assets/news/2026-12-29-moore-threads-s180-96gb-de-vram-y-rendimiento-que-apunta-a-la-rtx-5080-moore-threads/8SCUbCfxhZjEsAooCBW2SV-1920-80.webp
---

La empresa china ***Moore Threads*** presentó su nueva GPU de gama alta, la ***S180***, durante la conferencia MUSA Developer. El objetivo de la compañía es claro: ofrecer una placa capaz de mover tanto juegos modernos como modelos masivos de inteligencia artificial local, apostando por una cantidad de memoria que hoy es difícil de encontrar en el mercado de consumo.

{% include galery.html folder=page.folder %}

# Memoria masiva y arquitectura multi-die

Lo que más salta a la vista de la ***S180*** es su capacidad de **96GB de VRAM**. Esta memoria está compuesta por **16 chips** montados sobre un bus de **768 bits**, lo que le permite alcanzar un ancho de banda de **920 GB/s**. Para que tengas una referencia, ese ancho de banda sitúa a la placa en un rango de rendimiento similar al de la ***Nvidia GeForce RTX 5080***, pero con una capacidad de memoria significativamente superior.

Técnicamente, la ***S180*** utiliza una arquitectura multi-die basada en la tecnología ***Huagang***, lo que significa que el procesador gráfico está formado por dos núcleos más pequeños integrados en un mismo paquete. Si bien la empresa no dio detalles profundos sobre la interconexión entre estos dies, este diseño es clave para lograr el rendimiento que prometen.

Para la alimentación y refrigeración, la placa utiliza un conector ***12V-2x6*** y viene equipada con un disipador de triple ventilador con base de cámara de vapor.

# Potencia de cómputo para IA y Gaming

En el papel, las cifras de la ***S180*** son ambiciosas. La compañía reportó los siguientes valores teóricos:

*   **Rendimiento FP32:** **57.6 TFLOPS**.
*   **Rendimiento FP4 (específico para IA):** **920 TFLOPS**.

Para los que laburan con ***IA***, la placa incluye los ***MTAGR Generative Rendering Acceleration Engines***, una unidad de aceleración de matrices similar a los ***Tensor Cores*** de ***Nvidia*** o los ***XMX*** de ***Intel***. Además, cuenta con el ***Space Acceleration Core***, diseñado para acelerar el trazado de rayos (*ray tracing*), simulaciones físicas y generación de datos sintéticos.

> **Ojo con los números:** Como siempre, hay que tomar estos datos con cautela. El rendimiento teórico suele ser muy distinto al rendimiento real en benchmarks independientes.

En cuanto al gaming, la ***S180*** soporta APIs fundamentales como ***DirectX 12 Ultimate***, ***Vulkan 1.4***, ***DXR 1.1*** y ***OpenGL 4.6***. Durante la presentación, se mostraron títulos como ***Black Myth Wukong***, ***Microsoft Flight Simulator*** y ***Cyberpunk 2077*** funcionando en la placa.

# El factor VRAM en la Inteligencia Artificial

La gran ventaja competitiva de esta placa es, sin dudas, su memoria. ***Moore Threads*** afirma que, al ejecutar el modelo ***DeepSeek V4 Flash*** mediante ***llama.cpp***, la ***S180*** puede lograr un rendimiento de *prefill* **2.5 veces mayor** y un *decode* **2.9 veces superior** al de una ***RTX 5080***. 

Esta diferencia no se debe necesariamente a que el chip sea más rápido, sino a que una ***RTX 5080*** (con supuestos **16GB** de memoria) se ve obligada a recurrir a la memoria del sistema para cargar modelos grandes, mientras que la ***S180*** puede mantener casi todo el modelo directamente en su propia VRAM.

Para quienes buscan algo todavía más pesado, la empresa también mostró la ***X500***, una versión profesional que escala la memoria hasta los **192GB**.

---

Todavía falta ver cuándo llega al mercado y, sobre todo, a qué precio. Si los benchmarks reales confirman lo que dice la ficha técnica, la ***S180*** podría ser una opción muy interesante para entusiastas de la IA local que hoy están limitados por la poca memoria de las placas comerciales.

¿Te comprarías una GPU china si te garantiza el doble de VRAM por el mismo precio? ¡Contanos qué te parece! Nos vemos en la próxima.