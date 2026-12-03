---
layout: post
title: "AMD Zen 6 podría permitir el undervolt independiente por chiplet"
description: "Nuevas filtraciones sobre la arquitectura Zen 6 sugieren un control granular de voltaje mediante múltiples mallas de Curve Shaper."
image: assets/news/2026-12-02-amd-zen-6-podr-a-permitir-el-undervolt-independiente-por-chiplet/X14x2O9SZk1ubhSY.webp
date: 2026-12-02 17:02:07 -0300
categories: [hardware, analisis]
tags: amd, zen 6, ryzen, overclocking, chiplet, hardware
---

Yuri Bubliy, desarrollador de la herramienta de optimización HYDRA y de la calculadora de DRAM para Ryzen, ha publicado la [primera parte](https://www.patreon.com/1usmus/posts/zen-6-leak-part-177027487) de sus hallazgos sobre el firmware de la arquitectura Zen 6. Entre las novedades más destacadas se encuentra la implementación de "PBO Nitro", un nuevo nivel de ajuste que se situaría por encima de los modos Basic y Advanced. Aunque AMD aún no ha documentado esta función oficialmente, Bubliy sugiere que podría permitir offsets de boost más amplios y ajustes de potencia adicionales, aunque es posible que esta característica no esté disponible en todos los procesadores Zen 6.

![AMD Zen 6 Concept]({{ base.url }}/assets/news/2026-12-02-amd-zen-6-podr-a-permitir-el-undervolt-independiente-por-chiplet/X14x2O9SZk1ubhSY.webp)

## Mayor control con Curve Shaper

Otra novedad relevante es la evolución de Curve Shaper, la herramienta de ajuste de curvas de voltaje introducida previamente con la serie Ryzen 9000. Mientras que en la generación actual se utiliza una única malla para todo el chip, los informes indican que Zen 6 dispondrá de cinco mallas distintas: CCD0, CCD1, Classic, Dense y LP.

![Diapositiva de Curve Shaper]({{ base.url }}/assets/news/2026-12-02-amd-zen-6-podr-a-permitir-el-undervolt-independiente-por-chiplet/BG1G45suNnt4uXS3.webp)

**Esta mejora técnica permitiría que, en procesadores con doble CCD, cada chiplet pueda recibir un undervolt de manera independiente**. Esta capacidad resulta fundamental para optimizar el rendimiento, dado que la calidad del silicio suele variar entre los distintos chiplets de un mismo paquete. Las otras tres mallas parecen estar vinculadas a los diferentes tipos de núcleos de Zen 6, aunque este detalle aún requiere confirmación oficial.

> Hay fuertes rumores de que AMD está fabricando núcleos Zen 6 "LP" de bajo consumo. Un procesador Zen 6 tendrá núcleos de rendimiento, funcionando conjuntamente con los de bajo consumo mediante un nuevo scheduler que se está programando para Windows y Linux.

![Watts. Curve Shaper]({{ base.url }}/assets/news/2026-12-02-amd-zen-6-podr-a-permitir-el-undervolt-independiente-por-chiplet/pMEmHZu8DembVDQq.webp)

## Prioridad de rendimiento por núcleo

Por último, se ha detectado la presencia de límites de frecuencia por núcleo a través de [CPPC Performance Priority](https://www.techpowerup.com/351297/amd-zen-6-to-improve-1-lows-and-in-game-stuttering). Esta tecnología permitiría que un juego ejecutándose en primer plano mantenga sus frecuencias de reloj estables, mientras que las tareas de fondo sean las primeras en reducir su velocidad una vez que el procesador alcance sus límites térmicos o de consumo energético.