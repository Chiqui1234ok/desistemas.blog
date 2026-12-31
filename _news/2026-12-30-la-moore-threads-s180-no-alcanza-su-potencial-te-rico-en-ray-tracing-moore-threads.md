---
layout: post
title: "La Moore Threads S180 no alcanza su potencial teórico en Ray Tracing • Moore Threads"
date:   2026-12-30 18:15:00 -0300
categories: [hardware, analisis]
tags: moore threads, s180, gpu, ray tracing, 3dmark, nvidia, amd, hardware
image: assets/news/2026-12-30-la-moore-threads-s180-no-alcanza-su-potencial-te-rico-en-ray-tracing-moore-threads/Zagr5bXpUJKsCMkufkGk7e-1920-80.webp
---

En el papel, la nueva ***Moore Threads S180*** parece una bestia: posee unos masivos **96GB de VRAM** y un rendimiento teórico que la situaría en la liga de la ***Nvidia GeForce RTX 5080***. Sin embargo, la realidad de los primeros benchmarks sugiere que la empresa china todavía tiene un largo camino por delante para transformar esas especificaciones en potencia real.

Un resultado reciente del benchmark ***3DMark Speed Way*** (un test de ray tracing a **2560x1440**) ha puesto en evidencia la brecha de rendimiento de la nueva arquitectura.

# Rendimiento en *3DMark Speed Way*: La brecha entre la teoría y la práctica

Según datos compartidos por el usuario *HXL* en la red social X, la ***S180*** obtuvo una puntuación de **3462** (equivalente a **34.62 FPS**) en la prueba de ***Speed Way***. Si bien este número es interesante para un producto tan nuevo, queda muy por debajo de lo que la competencia ofrece en el mismo escenario.

Para que te des una idea de la escala, acá tenés una comparativa de los resultados obtenidos en este benchmark:

| GPU | Puntuación | FPS |
| :--- | :--- | :--- |
| ***Nvidia GeForce RTX 5080*** | **9071** | **90.72** |
| ***AMD Radeon RX 9070 XT*** | **6364** | **~63.64** |
| ***Nvidia GeForce RTX 5060*** | **3525** | **35.25** |
| ***Moore Threads S180*** | **3462** | **34.62** |

Como podés ver, la flamante placa de ***Moore Threads*** rinde casi a la par de una ***RTX 5060*** de entrada, cuando sus especificaciones prometían algo mucho más agresivo.

![Moore Threads MTT S180 performance results]({{ base.url }}/assets/news/2026-12-30-la-moore-threads-s180-no-alcanza-su-potencial-te-rico-en-ray-tracing-moore-threads/Zagr5bXpUJKsCMkufkGk7e-1920-80.webp)

# ¿Por qué no está rindiendo como debería?

Es importante no sacar conclusiones definitivas todavía, pero hay varios factores técnicos que podrían estar afectando estos números. 

## El desafío del *Ray Tracing* y los drivers
El test ***Speed Way*** se enfoca fuertemente en ***Ray Tracing***. Es muy común que las GPUs nuevas tengan un rendimiento sólido en rasterización tradicional, pero sufran mucho cuando se trata de núcleos dedicados a trazado de rayos. 

> ¡Ojo! El desarrollo de drivers es una de las tareas más complejas en la industria de GPUs. No se trata solo de fabricar el silicio, sino de lograr que funcione correctamente con miles de juegos y distintas APIs.

***Moore Threads*** es un actor relativamente nuevo en el mercado; sus primeros productos salieron hace apenas cuatro años. La ***S180*** representa una renovación importante de su arquitectura, lo que significa que las optimizaciones previas podrían no ser útiles para este nuevo diseño de doble chip (*dual-die*), que depende de una interconexión interna que también puede generar cuellos de botella.

## ¿Qué esperar a futuro?
Aunque los fabricantes suelen optimizar ***3DMark*** para mejorar sus números, es poco probable que veamos saltos milagrosos solo con actualizaciones de software si el problema es de arquitectura. 

Habrá que esperar a ver cómo se comporta la ***S180*** en juegos reales y en diferentes tipos de carga de trabajo antes de saber si es una opción viable para el mercado de consumo o si se quedará como una solución de nicho para tareas específicas de IA gracias a su enorme cantidad de memoria.

---

Parece que la letra chica de la tecnología es la de siempre: los números de la ficha técnica son una cosa y la experiencia de uso es otra totalmente distinta. ¿Te animarías a probar una placa con 96GB de VRAM aunque el rendimiento en juegos sea limitado?

¡Gracias por leer! Nos vemos en la próxima noticia.

![Imagen 2]({{ base.url }}/assets/news/2026-12-30-la-moore-threads-s180-no-alcanza-su-potencial-te-rico-en-ray-tracing-moore-threads/kSbQpykndLrFG8jzCna5Ff-1920-80.webp)
