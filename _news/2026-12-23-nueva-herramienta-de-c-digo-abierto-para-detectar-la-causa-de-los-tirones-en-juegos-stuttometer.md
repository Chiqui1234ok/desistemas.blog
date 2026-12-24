---
layout: post
title: "Nueva herramienta de código abierto para detectar la causa de los tirones en juegos • Stuttometer"
date:   2026-12-23 01:47:47 -0300
categories: [noticias, gaming, sistemas]
tags: stuttometer, stuttering, pc gaming, open source, herramientas, windows, performance, hardware, software
folder: "assets/news/2026-12-23-nueva-herramienta-de-c-digo-abierto-para-detectar-la-causa-de-los-tirones-en-juegos-stuttometer"
image: assets/news/2026-12-23-nueva-herramienta-de-c-digo-abierto-para-detectar-la-causa-de-los-tirones-en-juegos-stuttometer/iFEZ9Q0BtwiTRgpW.webp
---

Si alguna vez te pasó que el promedio de ***FPS*** en un juego es alto, pero sentís que la experiencia no es fluida debido a tirones repentinos (el famoso *stuttering*), sabés lo frustrante que es. Es difícil saber si el problema es el disco, la memoria, un proceso en segundo plano o un driver. Para resolver esto, nació ***Stuttometer***, una utilidad gratuita y de código abierto para ***Windows*** que busca identificar la raíz exacta de estos problemas de rendimiento.

# ¿Cómo funciona *Stuttometer*?

A diferencia de las herramientas tradicionales que solo te muestran el framerate o los tiempos de cuadro (*frame times*), esta herramienta mantiene un registro constante de la actividad del sistema en memoria mientras jugás. 

Cuando detecta un pico de latencia, ***Stuttometer*** guarda una ventana de aproximadamente **280 ms** alrededor del evento y analiza qué estaba pasando en el sistema para clasificar las causas probables. Entre los culpables que puede señalar se encuentran:

*   Drivers con mal comportamiento.
*   Falta de ***VRAM***.
*   Acceso lento al disco.
*   Programas en segundo plano consumiendo ***CPU***.
*   Compilación de ***shaders*** (un problema muy común en juegos con ***DirectX 12***).

{% include galery.html folder=page.folder %}

## Comparativa y requisitos de sistema

La utilidad va un paso más allá de herramientas como ***Intel PresentMon***, ya que vincula los picos en el tiempo de cuadro con las acciones específicas que ***Windows*** estaba ejecutando en ese preciso instante. De esta manera, la herramienta hace una "deducción informada" sobre el origen del problema. Cabe aclarar que la herramienta solo señala la causa; la solución sigue estando en tus manos.

En cuanto al impacto en el rendimiento de tu PC, el desarrollador indica que es una herramienta muy ligera:

| Recurso | Consumo estimado |
| :--- | :--- |
| **Memoria RAM** | ~ **50 MB** |
| **Uso de CPU** | Hasta **0.3%** |

> **¡Ojo!** La aplicación requiere permisos de administrador para funcionar. Si bien el desarrollador asegura que no inyecta código en los juegos ni lee su memoria, si solés jugar títulos online con sistemas ***anti-cheat*** muy estrictos, te sugerimos usarla con precaución.

---

***Stuttometer*** es una excelente opción para quienes buscan hacer un diagnóstico más profundo sin necesidad de herramientas de análisis profesional complejas. Si querés probarla, podés encontrar el proyecto en su repositorio de [GitHub](https://github.com/xdr0p/stuttometer).

¿Te pasó alguna vez de tener buenos FPS pero con tirones constantes sin saber por qué? ¡Contanos! Nos vemos en la próxima noticia.