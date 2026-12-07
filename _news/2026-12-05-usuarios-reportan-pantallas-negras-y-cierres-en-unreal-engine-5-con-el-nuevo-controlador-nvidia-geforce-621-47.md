---
layout: post
title: "Usuarios reportan pantallas negras y cierres en Unreal Engine 5 con el nuevo controlador NVIDIA GeForce 621.47"
description: "El lanzamiento del driver GeForce 621.47 no logra resolver problemas de estabilidad, provocando fallos en juegos con Unreal Engine 5."
image: assets/news/2026-12-05-usuarios-reportan-pantallas-negras-y-cierres-en-unreal-engine-5-con-el-nuevo-controlador-nvidia-geforce-621-47/Hli4RuR1e66EkEwu.webp
date: 2026-12-05 20:59:38 -0300
categories: [hardware, gaming]
tags: nvidia, geforce, drivers, rtx, unreal engine 5, errores
---

El lanzamiento del driver NVIDIA GeForce 621.47 WHQL buscaba estabilizar el rendimiento tras un mes de noviembre complicado para los drivers de la compañía; sin embargo, la nueva versión ha comenzado a acumular una serie de quejas por parte de la comunidad. Las notas de la versión no detallan una lista extensa de correcciones, limitándose a resolver pocos errores específicos de juegos. El cambio más significativo aborda un problema de visualización que impedía que ciertos ordenadores portátiles despertaran del modo de suspensión en modo exclusivo de GPU, un fallo que ya ha sido confirmado por usuarios de dispositivos MSI Titan 18 HX en el [hilo oficial de comentarios de NVIDIA](https://www.nvidia.com/en-us/geforce/forums/game-ready-drivers/13/593486/geforce-grd-62147-feedback-thread-released-12126/).

![RTX 5090]({{ base.url }}/assets/news/2026-12-05-usuarios-reportan-pantallas-negras-y-cierres-en-unreal-engine-5-con-el-nuevo-controlador-nvidia-geforce-621-47/Hli4RuR1e66EkEwu.webp)

## Problemas de estabilidad y pantallas negras

A pesar de las expectativas, diversos usuarios informan que los errores de [pantallas negras](https://www.techpowerup.com/355247/nvidia-geforce-621-40-stops-the-ssd-writes-but-now-users-report-black-screens) y problemas de visualización presentes en la versión 621.40 persisten en la actual 621.47. En el foro de comentarios oficial, se han registrado casos críticos, como un usuario de una RTX 4090 que experimenta la pérdida de señal en ambos monitores durante la ejecución de Cyberpunk 2077, lo que obliga a un reinicio forzado del sistema. Asimismo, propietarios de una RTX 5090 Founders Edition reportan la persistencia de pantallas negras en títulos que utilizan DLSS, mientras que otros usuarios señalan cierres inesperados relacionados con el trazado de rayos (ray tracing) en juegos como Control y Phantom Blade Zero.

## Conflictos con Unreal Engine 5

La inestabilidad también se extiende a los títulos desarrollados bajo el motor Unreal Engine 5. Se han reportado cierres inesperados en juegos como Gears of War: E-Day, Hellblade 2 y The Sinking City 2. 

Ante la presencia de estos inconvenientes, se sugiere a los usuarios afectados considerar el retorno a la versión [617.42](https://www.techpowerup.com/353425/nvidia-releases-geforce-617-42-whql-game-ready-drivers) mediante el uso de Display Driver Uninstaller (DDU), manteniendo precaución respecto al conocido [error de escritura excesiva en SSD](https://www.techpowerup.com/354996/latest-nvidia-drivers-might-cause-excessive-ssd-writing).