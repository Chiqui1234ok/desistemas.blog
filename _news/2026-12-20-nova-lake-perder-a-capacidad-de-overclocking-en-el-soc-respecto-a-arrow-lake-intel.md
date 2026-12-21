---
layout: post
title: "Nova Lake perdería capacidad de overclocking en el SoC respecto a Arrow Lake • Intel"
date:   2026-12-20 22:35:57 -0300
categories: [hardware, noticias]
tags: intel, nova lake, arrow lake, overclocking, cpu, hardware, arquitectura, core ultra
image: assets/news/2026-12-20-nova-lake-perder-a-capacidad-de-overclocking-en-el-soc-respecto-a-arrow-lake-intel/YDWhrve8XineqU8Q.webp
---

Nuevas filtraciones sugieren que la arquitectura ***Nova Lake-S*** de ***Intel*** podría traer una gestión de frecuencias más restrictiva para los entusiastas. Según información compartida por el filtrador ***Jaykihn***, los próximos procesadores ***Core Ultra Series 4*** presentarían limitaciones en el ajuste de las velocidades del ***SoC*** en comparación con lo que hoy conocemos en la arquitectura ***Arrow Lake***.

# Limitaciones de tuning en *Nova Lake-S*

El punto crítico de esta novedad reside en el manejo del ***BCLK*** (Base Clock). De acuerdo a lo reportado, el overclocking interno de ***BCLK*** estará bloqueado en los nuevos procesadores. Si bien se utilizará un generador de reloj externo (***eCLK***), este solo tendrá alcance sobre el ***compute tile***.

Esto significa que podés ajustar las frecuencias de los núcleos, el ***ring bus*** y la ***L3 cache***, pero el resto de la arquitectura quedará atado al reloj de referencia. Específicamente, los siguientes componentes no permitirían ajustes independientes:

* ***NPU*** (Unidad de procesamiento neuronal).
* ***iGPU*** (Gráficos integrados).
* ***E-cores*** de bajo consumo.
* ***Fabrics*** de comunicación restantes.

![Arquitectura de Nova Lake]({{ base.url }}/assets/news/2026-12-20-nova-lake-perder-a-capacidad-de-overclocking-en-el-soc-respecto-a-arrow-lake-intel/YDWhrve8XineqU8Q.webp)

![Layout de tiles de Intel]({{ base.url }}/assets/news/2026-12-20-nova-lake-perder-a-capacidad-de-overclocking-en-el-soc-respecto-a-arrow-lake-intel/6sUZVLRi6021Y3QX.webp)

## Comparativa técnica: ¿Un retroceso para los entusiastas?

Si comparamos esto con ***Arrow Lake***, notamos que la capacidad de personalización se reduce. En la arquitectura actual, ***Intel*** permite ejecutar relojes base separados para los tiles de la ***CPU*** y del ***SoC***. 

Incluso en placas de gama media, como algunas con chipset ***B860*** que no soportan el overclocking tradicional de la CPU, existe la posibilidad de usar un generador de reloj externo para elevar el reloj del ***SoC*** y así optimizar el ***NGU*** y los ***D2D fabrics***. En ***Nova Lake***, ese margen de maniobra parece estar más estrecho.

> **Tené en cuenta esto:** Si sos de los que buscan exprimir el rendimiento mediante ***eCLK tuning***, fijate bien en el chipset que elijas. Las placas ***Z970*** solo ofrecen overclocking por multiplicador, por lo que es probable que necesites saltar a una ***Z990*** para acceder a estas funciones.

---

Para el usuario común, estas restricciones no van a cambiar la experiencia de uso, pero si sos de los que disfrutan de tunear cada detalle del sistema para ganar un margen extra de rendimiento, esta noticia es un golpe de realidad sobre la dirección que está tomando ***Intel*** con sus nuevas arquitecturas.

¿Te interesa el overclocking de componentes secundarios o te basta con el rendimiento bruto de los núcleos? ¡Contanos qué te parece! Nos vemos en la próxima noticia.