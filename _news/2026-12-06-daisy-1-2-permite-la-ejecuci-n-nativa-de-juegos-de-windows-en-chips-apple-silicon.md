---
layout: post
title: "DAISY 1.2 permite la ejecución nativa de juegos de Windows en chips Apple Silicon"
description: "La herramienta DAISY 1.2 convierte ejecutables de Windows en aplicaciones nativas de macOS, optimizando el rendimiento en Apple Silicon."
image: assets/news/2026-12-06-daisy-1-2-permite-la-ejecuci-n-nativa-de-juegos-de-windows-en-chips-apple-silicon/J7IZXJ9gzKOekTai.webp
date: 2026-12-06 16:37:50 -0300
categories: [gaming, hardware]
tags: apple silicon, daisy, windows, macos, gaming, optimización
---

Tradicionalmente, la ejecución de juegos de Windows en sistemas Mac ha dependido de Wine o de la capa de traducción [Rosetta 2](https://www.techpowerup.com/268875/apple-announces-mac-transition-to-apple-silicon) de Apple. No obstante, NullMoth Systems ha implementado un enfoque distinto a través de [DAISY](https://github.com/nullmoth/daisy), una herramienta gratuita diseñada para reescribir el ejecutable de Windows de un juego y transformarlo en una aplicación estándar de macOS.

![Página web de Daisy]({{ base.url }}/assets/news/2026-12-06-daisy-1-2-permite-la-ejecuci-n-nativa-de-juegos-de-windows-en-chips-apple-silicon/J7IZXJ9gzKOekTai.webp)

## Innovaciones técnicas en la versión 1.2

La actualización 1.2, lanzada esta semana, permite la conversión de programas de Windows, tanto de 32 como de 64 bits, en código nativo arm64 para macOS. En su funcionamiento interno, la herramienta actúa como una capa de traducción que realiza la conversión del código de forma anticipada. 

Las llamadas a Direct3D se procesan mediante la API Metal de Apple, mientras que DAISY suministra su propio entorno de ejecución para las funciones de Windows. Entre las novedades de esta versión se incluyen:

- Soporte para OpenGL y diversas versiones de DirectDraw.
- Conversión de sombreadores (shaders) de Direct3D 12 durante su primer uso.
- Compatibilidad con las instrucciones AVX y AVX2 en procesadores Apple Silicon.

## Pruebas de rendimiento y limitaciones

![Doom en Apple Silicon]({{ base.url }}/assets/news/2026-12-06-daisy-1-2-permite-la-ejecuci-n-nativa-de-juegos-de-windows-en-chips-apple-silicon/zElKM239tXzNznbD.webp)

Según las pruebas realizadas por [Notebookcheck](https://www.techpowerup.com/342089/microsoft-readies-windows-on-arm-for-gaming-with-avx-avx2-support) en una MacBook Pro equipada con un chip M1 Pro, la conversión de la versión de 64 bits de Chocolate Doom 3.1.1 se completó en aproximadamente 10 minutos. Asimismo, la ejecución de Freedoom: Phase 2 se realizó sin interrupciones perceptibles, aunque se advierte que estos resultados corresponden a cargas de trabajo ligeras y no garantizan el mismo desempeño en títulos más exigentes.

Es importante señalar que los juegos con anti-cheat a nivel de kernel o la protección DRM de Steam no pueden ser convertidos por DAISY. Para su uso, se requiere macOS 12 o una versión superior, y el usuario debe autorizar manualmente la aplicación en los ajustes de Privacidad y Seguridad del sistema.