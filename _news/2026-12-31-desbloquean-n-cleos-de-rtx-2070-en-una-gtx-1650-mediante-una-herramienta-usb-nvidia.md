---
layout: post
title: "Desbloquean núcleos de RTX 2070 en una GTX 1650 mediante una herramienta USB • NVIDIA"
date:   2026-12-31 13:00:00 -0300
categories: [hardware, noticias]
tags: nvidia, gtx 1650, rtx 2070, cuda, hacking, hardware, tuning, tu106
image: assets/news/2026-12-31-desbloquean-n-cleos-de-rtx-2070-en-una-gtx-1650-mediante-una-herramienta-usb-nvidia/LFAr7WHXf2XkXoGHBbZ5a8-1920-80.webp
---

Un usuario de ***GitHub*** logró un hito sorprendente en el mundo del hardware modificado: desbloquear la totalidad de los núcleos de una ***GeForce GTX 1650*** utilizando la herramienta ***nv-uefi-unlocker***. Al tratarse de una revisión específica que emplea el chip ***TU106*** (el mismo que usa la ***RTX 2070***), el desbloqueo permitió pasar de 896 a **2.304 núcleos CUDA**, además de reactivar los ***Tensor Cores*** que estaban inactivos de fábrica.

El impacto en el rendimiento es masivo, especialmente en títulos exigentes. En pruebas con ***Cyberpunk 2077***, el usuario reportó un incremento de hasta **3,5 veces** el rendimiento cuando se utiliza ***DLSS***, y un **1,4x** en condiciones estándar.

![cover]({{ base.url }}/assets/news/2026-12-31-desbloquean-n-cleos-de-rtx-2070-en-una-gtx-1650-mediante-una-herramienta-usb-nvidia/LFAr7WHXf2XkXoGHBbZ5a8-1920-80.webp)

# El potencial oculto del chip *TU106*

La clave de este experimento reside en que ***NVIDIA***, en ciertas revisiones de la ***GTX 1650***, utiliza silicio más grande (como el ***TU106***) que técnicamente podría rendir como una gama más alta, pero que viene limitado por software para segmentar el mercado. En este caso particular, la tarjeta solo tenía habilitados 14 de los 36 ***Streaming Multiprocessors (SMs)*** disponibles.

Al usar la herramienta de desbloqueo, el usuario pudo activar los núcleos restantes que no estaban marcados como defectuosos. Esto no solo duplicó los núcleos de cómputo, sino que disparó el rendimiento de los ***Tensor Cores*** de un ínfimo **0,79 TFLOPS** a unos impresionantes **45 TFLOPS**.

## Rendimiento en juegos y benchmarks

Si te interesa saber qué significa esto en la práctica, los resultados en ***Cyberpunk 2077*** a **1080p** son contundentes:

| Modo | Promedio Stock | Promedio Desbloqueado | Ratio |
| :--- | :--- | :--- | :--- |
| Sin DLSS / Sin RT | 42,76 FPS | 59,28 FPS | **x1.39** |
| DLSS Balanced / Sin RT | 44,72 FPS | 85,51 FPS | **x1.91** |
| DLSS Balanced / RT Medium | 11,87 FPS | 32,41 FPS | **x2.73** |
| DLSS Balanced / RT Medium (Transf. 2) | 20,19 FPS | 71,39 FPS | **x3.54** |

> ¡Ojo con la letra chica! Aunque el número de núcleos sea equivalente al de una ***RTX 2070***, la tarjeta sigue siendo una ***GTX 1650***. Esto significa que sigue limitada por sus **4GB de VRAM**, su ancho de banda de memoria reducido y un límite de potencia de apenas **90W**.

# ¿Cómo funciona el desbloqueo?

La herramienta ***nv-uefi-unlocker*** opera desde una unidad ***USB*** antes de que cargue el sistema operativo. Aprovecha una vulnerabilidad en el ***firmware*** de ***NVIDIA*** para encender los ***SMs*** inactivos. 

Lo más importante para los que quieran probarlo es lo siguiente:
- **No es permanente:** El desbloqueo se pierde cada vez que apagás la PC. Tenés que ejecutar la herramienta en cada arranque en frío.
- **Seguridad:** No escribe nada en la ***vBIOS***, por lo que no hay riesgo de dejar la placa como un ladrillo por un flash fallido.
- **Dependencia del silicio:** El éxito depende de la "lotería del silicio". Si los núcleos que faltan están marcados como defectuosos de fábrica, no se podrán activar.

Si querés saber si tu placa es compatible, lo más sencillo es usar ***GPU-Z*** para verificar si el modelo de chip es el ***TU106***.

---

Este tipo de experimentos demuestran que todavía hay vida útil en el hardware "obsoleto", aunque requiere paciencia por la necesidad de reinicializar el proceso en cada boot. Es una excelente opción para estirar la duración de componentes viejos si no tenés presupuesto para un upgrade inmediato.

¿Te animarías a probar este tipo de modificaciones en tu setup o preferís la estabilidad de fábrica?

¡Gracias por leer! Nos vemos en la próxima noticia.