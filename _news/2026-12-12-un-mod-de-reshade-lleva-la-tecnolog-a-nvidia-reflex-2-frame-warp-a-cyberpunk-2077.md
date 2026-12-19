---
layout: post
title: "Un mod de ReShade lleva la tecnología NVIDIA Reflex 2 Frame Warp a Cyberpunk 2077"
description: "Un mod de código abierto permite implementar Frame Warp en Cyberpunk 2077, reduciendo drásticamente la latencia en los giros de cámara."
image: assets/news/2026-12-12-un-mod-de-reshade-lleva-la-tecnolog-a-nvidia-reflex-2-frame-warp-a-cyberpunk-2077/b5QDmi4poCwxZ1Qe.webp
date: 2026-12-12 22:55:35 -0300
categories: [gaming, hardware]
tags: nvidia, reflex 2, cyberpunk 2077, reshade, framewarp, rtx
---

Apenas un día después de que [NVIDIA lanzara Reflex 2](https://www.techpowerup.com/355646/nvidia-launches-reflex-2-with-frame-warp-for-up-to-74-lower-latency), un desarrollador de mods conocido como chasmlol ha publicado un [complemento de código abierto para ReShade](https://github.com/chasmlol/reflex2-framewarp-reshade) en GitHub que habilita la función Frame Warp en Cyberpunk 2077. El creador, también responsable del mod SkyCraft para Skyrim, permite que los usuarios de tarjetas gráficas GeForce RTX experimenten la tecnología [NVIDIA Reflex 2 Frame Warp](https://www.techpowerup.com/330822/nvidia-reflex-2-with-new-frame-warp-technology-reduces-latency-in-games-by-up-to-75-coming-to-the-finals-and-valorant) sin necesidad de esperar un parche oficial por parte de los desarrolladores del juego.

El complemento funciona invocando el entorno de ejecución de Frame Warp que se incluye en el juego *The Finals*, el cual los usuarios deben extraer de su propia copia de dicho título. Según las pruebas realizadas por el desarrollador utilizando una RTX 5090 a una resolución de 1440p, los giros de cámara en pantalla presentaron una latencia de entre 1 y 2 ms con 110 FPS, en comparación con los 22 a 28 ms registrados sin la activación de esta tecnología.

## Innovación técnica y compatibilidad experimental

Resulta destacable que el mod parece ir un paso más allá de la implementación oficial de NVIDIA. Mientras que la compañía indica que Frame Warp no es compatible con la generación de fotogramas de DLSS (DLSS Frame Generation), este complemento incluye una opción experimental que permite ejecutar ambas funciones simultáneamente. Esto posibilita que la tecnología pueda procesar también los fotogramas generados, alcanzando tasas de hasta 6x. Bajo esta configuración, el autor reporta cifras de entre 420 y 475 FPS en pantalla.

No obstante, se debe tener en cuenta que Frame Warp solo optimiza los giros de cámara; los clics y el movimiento del personaje siguen manteniendo el retardo habitual de la generación de fotogramas.

## Advertencias de seguridad y disponibilidad

El desarrollador advierte a los usuarios que no deben utilizar este mod en juegos en línea o cualquier título que cuente con sistemas anti-trampas (anti-cheat), dado que el complemento actúa mediante la inyección de código en la memoria del juego. Actualmente, Reflex 2 solo está disponible de forma oficial en *The Finals* y NVIDIA aún no ha anunciado una fecha para el lanzamiento del SDK destinado a desarrolladores.

![Imagen 1]({{ base.url }}/assets/news/2026-12-12-un-mod-de-reshade-lleva-la-tecnolog-a-nvidia-reflex-2-frame-warp-a-cyberpunk-2077/b5QDmi4poCwxZ1Qe.webp)

![Imagen 2]({{ base.url }}/assets/news/2026-12-12-un-mod-de-reshade-lleva-la-tecnolog-a-nvidia-reflex-2-frame-warp-a-cyberpunk-2077/DRE217EsX9RYl5BH.webp)

![Imagen 3]({{ base.url }}/assets/news/2026-12-12-un-mod-de-reshade-lleva-la-tecnolog-a-nvidia-reflex-2-frame-warp-a-cyberpunk-2077/e6qGMGfm9XxiB7IS.webp)
