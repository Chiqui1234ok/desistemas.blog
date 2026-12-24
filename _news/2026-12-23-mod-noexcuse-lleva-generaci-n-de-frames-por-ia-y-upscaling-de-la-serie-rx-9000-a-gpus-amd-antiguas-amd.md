---
layout: post
title: "Mod NoExcuse lleva generación de frames por IA y upscaling de la serie RX 9000 a GPUs AMD antiguas • AMD"
date:   2026-12-23 14:30:00 -0300
categories: [noticias, hardware, gaming]
tags: amd, rx 6000, rx 7000, rx 9000, fsr, frame generation, mod, noexcuse, upscaling, gpu
image: assets/news/2026-12-23-mod-noexcuse-lleva-generaci-n-de-frames-por-ia-y-upscaling-de-la-serie-rx-9000-a-gpus-amd-antiguas-amd/6nta6BCLU36WmP2YccZKB5-1920-80.webp
---

Un desarrollador independiente ha logrado algo que la propia AMD todavía no ofrece de forma nativa para todas sus tarjetas: llevar las capacidades de inteligencia artificial de la nueva serie ***RX 9000*** a las generaciones anteriores. Se trata de ***NoExcuse***, un mod desarrollado por Umut Can Çil que busca nivelar la cancha entre los usuarios de ***AMD*** y la tecnología de generación de cuadros de la competencia.

El proyecto no es una solución única, sino que se divide en dos variantes principales diseñadas para atacar distintos puntos de la experiencia de juego: la fluidez mediante frames generados y la calidad de imagen mediante upscaling.

# El poder de la IA en series RX 6000 y 7000

La primera pieza del rompecabezas es ***NoExcuse-FG***, enfocada en la generación de cuadros (*Frame Generation*). Mientras que la implementación oficial de AMD para las series ***RX 6000*** y ***7000*** está limitada a un ratio de 2x (un cuadro generado por cada cuadro real), este mod utiliza algoritmos de aprendizaje automático (*ML*) inspirados en la arquitectura ***RX 9000***.

Esto permite alcanzar un multiplicador de hasta **6x** (generando hasta cinco cuadros adicionales), construyendo paquetes de *shaders* que buscan una calidad de imagen superior. Incluso los usuarios que ya tienen una tarjeta de la serie ***RX 9000*** se benefician, ya que el mod mejora su implementación estándar de ***FSR-FG*** para permitir este modo multi-frame.

# Mejoras en upscaling con *NoExcuse-SR*

La segunda variante, ***NoExcuse-SR***, se centra en mejorar el upscaling de ***FSR*** a través de tres modos distintos que se pueden cambiar directamente en el juego:

*   ***FSR4+:*** Adapta el upscaler de la serie ***RX 9000*** a las tarjetas más viejas. Utiliza un formato híbrido de cuantización (***FP16+INT8***) para mantener la calidad sin sacrificar rendimiento. Según pruebas del autor, el tiempo de procesamiento es incluso menor que el software original.
*   ***FSR-:*** Un modo que sacrifica algo de nitidez visual a cambio de mayor estabilidad en los tiempos de cuadro (*frame times*) y reducción del parpadeo (*anti-shimmer*).
*   ***FSR4- Lite:*** Diseñado específicamente para quienes buscan el máximo rendimiento posible.

Además, el mod ya cuenta con soporte para ***Optiscaler***, lo que amplía las posibilidades de personalización para el usuario avanzado.

> [!WARNING]
> **Atención con el Anti-Cheat:** El mod funciona mediante inyección de DLLs. Esto significa que los sistemas de seguridad de muchos juegos online podrían detectarlo como una trampa. Por ahora, **solo se recomienda su uso en títulos para un solo jugador**.

![cover]({{ base.url }}/assets/news/2026-12-23-mod-noexcuse-lleva-generaci-n-de-frames-por-ia-y-upscaling-de-la-serie-rx-9000-a-gpus-amd-antiguas-amd/6nta6BCLU36WmP2YccZKB5-1920-80.webp)

Si querés probarlo, tené en cuenta que el proyecto es muy reciente y no incluye las librerías DLL de ***AMD***, por lo que vas a tener que proveer las tuyas propias. El desarrollador ya está en contacto con el equipo de ***AMDNR*** para intentar que estas mejoras se integren de forma oficial en el futuro.

---

Es una noticia excelente para quienes no quieren saltar a la última generación de hardware para disfrutar de las tecnologías más modernas de IA. Sin embargo, la advertencia sobre los juegos con *anti-cheat* es crucial; no te arriesgues en partidas competitivas.

¿Ya probaste usar mods para mejorar el rendimiento en tus juegos? ¡Contanos en los comentarios!

¡Gracias por leer! Nos vemos en la próxima noticia.