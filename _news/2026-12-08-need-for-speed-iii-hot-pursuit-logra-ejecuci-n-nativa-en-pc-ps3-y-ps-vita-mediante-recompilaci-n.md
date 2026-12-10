---
layout: post
title: "Need for Speed III: Hot Pursuit logra ejecución nativa en PC, PS3 y PS Vita mediante recompilación"
description: "Un innovador proyecto de recompilación permite ejecutar Need for Speed III: Hot Pursuit de forma nativa en PC, PS3 y PS Vita."
image: assets/news/2026-12-08-need-for-speed-iii-hot-pursuit-logra-ejecuci-n-nativa-en-pc-ps3-y-ps-vita-mediante-recompilaci-n/HLBIIk1R1erh1EKP.webp
date: 2026-12-08 22:01:35 -0300
categories: [gaming, programacion]
tags: need for speed, recompilación, ps3, ps vita, pc, gaming, retrocomputing
---

![Need for Speed III: Hot Pursuit]({{ base.url }}/assets/news/2026-12-08-need-for-speed-iii-hot-pursuit-logra-ejecuci-n-nativa-en-pc-ps3-y-ps-vita-mediante-recompilaci-n/HLBIIk1R1erh1EKP.webp)

Tras los recientes avances en la recompilación del [Need for Speed original](https://www.techpowerup.com/355399/the-need-for-speed-se-now-runs-natively-on-windows-macos-and-linux), un nuevo proyecto independiente ha logrado portar *Need for Speed III: Hot Pursuit* a entornos de Windows modernos, así como a las consolas PS3 y PS Vita.

El desarrollador Onur Buyukcaglar ha diseñado este [port](https://github.com/Buyukcaglar/NFS3) utilizando un recompilador estático propio. Esta herramienta analiza el archivo `nfs3.exe` proveniente del parche comunitario Modern Patch v1.6.1 y convierte cada función x86 en lenguaje C. Para asegurar la compatibilidad, se implementó un entorno de ejecución (*runtime*) personalizado que sustituye las 207 llamadas a la API de Windows en las que se apoya el juego, además de integrar renderizadores nativos para cada plataforma para evitar la necesidad de emulación.

## Avances tecnológicos y rendimiento

Este proyecto se suma a la creciente lista de [recompilaciones realizadas por fans](https://www.techpowerup.com/353854/ps4-exclusive-driveclub-now-runs-natively-on-pc-through-new-recomp), una tendencia impulsada en gran medida por el auge de la inteligencia artificial. Buyukcaglar ha señalado el uso de la IA Claude de Anthropic como apoyo en el proceso de desarrollo.

![Imagen 2]({{ base.url }}/assets/news/2026-12-08-need-for-speed-iii-hot-pursuit-logra-ejecuci-n-nativa-en-pc-ps3-y-ps-vita-mediante-recompilaci-n/hsnGFhoZLK18DeRM.webp)

Las versiones más recientes (1.2 y 1.3) han introducido mejoras significativas, tales como el soporte para resolución nativa en Windows (incluyendo 4K) y la implementación de *force feedback* para volantes Logitech USB tanto en PC como en PS3. En cuanto al rendimiento, la versión de Windows opera a plena velocidad, la de PS3 alcanza aproximadamente 43 FPS a 1080p, y la de PS Vita mantiene entre 24 y 28 FPS a una resolución de 960x544.

## Conectividad y requisitos

El proyecto permite realizar carreras por LAN entre las tres plataformas sin necesidad de configuraciones adicionales, mientras que las partidas en línea se gestionan a través del lobby `nfs3.xyz`. Para utilizar esta versión, los usuarios deben contar con sus propias copias del juego y, en el caso de las consolas, disponer de un firmware con soporte para *homebrew*.

![Imagen 3]({{ base.url }}/assets/news/2026-12-08-need-for-speed-iii-hot-pursuit-logra-ejecuci-n-nativa-en-pc-ps3-y-ps-vita-mediante-recompilaci-n/H0ydZvy1b9z6Sj6w.webp)