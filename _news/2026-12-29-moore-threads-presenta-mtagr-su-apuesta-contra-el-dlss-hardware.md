---
layout: post
title: "Moore Threads presenta MTAGR, su apuesta contra el DLSS • Hardware"
date:   2026-12-29 23:58:31 -0300
categories: [hardware, noticias]
tags: moore threads, mtagr, dlss, nvidia, gpu, upscaling, inteligencia artificial, hardware, tecnologia
folder: "assets/news/2026-12-29-moore-threads-presenta-mtagr-su-apuesta-contra-el-dlss-hardware"
image: assets/news/2026-12-29-moore-threads-presenta-mtagr-su-apuesta-contra-el-dlss-hardware/dt6wkWYpiZVuBQOr.webp
---

Durante su reciente conferencia para desarrolladores en Beijing, la empresa ***Moore Threads*** presentó oficialmente ***MTAGR***, una tecnología diseñada para competir directamente con el ***DLSS*** de ***NVIDIA***. La propuesta combina el escalado mediante inteligencia artificial con la generación de fotogramas (*frame generation*) y promete compatibilidad tanto con ***Windows*** como con ***Linux***.

Aunque el anuncio de la versión 1.0 se remonta a diciembre pasado junto a la arquitectura *Huagang*, la compañía aprovechó este evento para mostrar detalles técnicos sobre su implementación y alcance.

# Detalles técnicos y compatibilidad de *MTAGR*

La tecnología ***MTAGR*** no pretende ser un ecosistema cerrado. Según la información compartida, el SDK proporcionado cubre un espectro amplio de interfaces de programación, incluyendo la plataforma propia de la marca, ***MUSA***, además de ***Direct3D 12*** y ***Vulkan***. 

Para facilitar la adopción por parte de los estudios, ***Moore Threads*** indicó que existen plugins para los principales motores de juego 3D que deberían funcionar de forma inmediata. Además, mencionaron una intención de colaborar mediante código abierto con desarrolladores de juegos, aunque todavía no hay certezas sobre qué componentes específicos serán abiertos al público.

{% include galery.html folder=page.folder %}

# Comparativas y rendimiento reportado

Para demostrar la eficacia de su algoritmo, la empresa realizó una prueba en una escena de un pasillo abandonado aplicando un zoom de **3x**. El rendimiento se midió mediante la métrica **PSNR** (Peak Signal-to-Noise Ratio), que determina qué tan cerca está una imagen procesada de la referencia original.

En esta prueba, los resultados fueron los siguientes:

| Tecnología | Resultado PSNR |
| :--- | :--- |
| ***MTAGR*** | **38.33** |
| ***DLSS 4.5*** (Preset K) | **35.89** |

> **Nota importante:** Estos datos provienen de los laboratorios internos de ***Moore Threads***. Además, la comparación se realizó contra el ***DLSS 4.5*** en su modo *Preset K*, una configuración que ***NVIDIA*** ya ha empezado a reemplazar por los modelos *M* y *L*.

# Dudas sobre su implementación real

A pesar de los números presentados, todavía quedan muchas incógnitas para los usuarios finales. No se han publicado datos sobre la latencia, el incremento real de los fotogramas por segundo (*FPS*) ni una lista de juegos compatibles de forma nativa. 

Tampoco está claro si esta tecnología llegará a tarjetas más antiguas como la ***MTT S80***. Considerando que ese modelo ha tenido dificultades para competir incluso con gráficos integrados de ***AMD Radeon***, el soporte de ***MTAGR*** podría ser vital para darle una segunda vida a ese hardware.

---

Si bien los números de PSNR parecen prometedores, siempre es mejor esperar a benchmarks independientes antes de asegurar que esta tecnología puede realmente desafiar el dominio de ***NVIDIA*** en el segmento de upscaling por IA.

¿Creés que una alternativa de código abierto y multiplataforma como esta podría ayudar a romper el monopolio de ***DLSS***? ¡Contanos qué te parece!