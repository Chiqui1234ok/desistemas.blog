---
layout: post
title: "AMD extiende la solución al error de escritura en SSD a las arquitecturas Polaris y Vega con Adrenalin 26.12.1"
description: "La actualización de AMD corrige las escrituras excesivas en unidades SSD para tarjetas gráficas de arquitecturas más antiguas."
image: assets/news/2026-12-03-amd-extiende-la-soluci-n-al-error-de-escritura-en-ssd-a-las-arquitecturas-polaris-y-vega-con-adrenalin-26-12-1/sY4wrSwhlRhEecH7.webp
date: 2026-12-03 16:17:58 -0300
categories: [hardware]
tags: amd, radeon, ssd, driver, polaris, vega, actualización
---

AMD continúa expandiendo la solución para el conocido error de escritura excesiva en unidades SSD hacia un mayor número de familias de tarjetas gráficas. La nueva actualización [Adrenalin 26.12.1](https://www.amd.com/en/resources/support-articles/release-notes/RN-RAD-WIN-26-12-1-POLARIS-VEGA.html) para dispositivos basados en la arquitectura GCN incluye correcciones críticas para las series Polaris y Vega.

![Imagen 1]({{ base.url }}/assets/news/2026-12-03-amd-extiende-la-soluci-n-al-error-de-escritura-en-ssd-a-las-arquitecturas-polaris-y-vega-con-adrenalin-26-12-1/sY4wrSwhlRhEecH7.webp)

El paquete de controladores, con la versión 23.19.27.06, aborda dos problemas específicos relacionados con la escritura innecesaria de datos en la unidad del sistema. El primero de ellos corrige las escrituras que ocurren cuando el equipo se encuentra en estado de inactividad (*idle*) en las tarjetas Radeon RX 400, RX 500, Radeon RX Vega y Radeon VII. La segunda corrección mitiga las escrituras adicionales que se producen al mover o cambiar el tamaño de las ventanas de las aplicaciones. Esta mejora también se extiende a la Radeon Pro Duo, así como a los procesadores Ryzen y Athlon que integran gráficos Radeon. El software es compatible con Windows 10 y Windows 11 (versión 21H2 o superior).

## Antecedentes del error de escritura

AMD había [confirmado la existencia del error](https://www.techpowerup.com/354605/amd-confirms-excessive-ssd-writes-in-radeon-drivers-fix-coming-with-adrenalin-26-11-1) a principios de noviembre. Los usuarios de Radeon detectaron que el controlador defectuoso escribía decenas de gigabytes de datos de forma constante en sus unidades, una práctica que resulta sumamente perjudicial para la vida útil de los SSD.

La compañía implementó la primera solución mediante [Adrenalin 26.11.1](https://www.techpowerup.com/354756/amd-patches-radeon-ssd-write-bug-in-adrenalin-26-11-1-optional-driver), aunque inicialmente solo para las tarjetas de la serie RX 7000 y modelos más recientes. Posteriormente, el lanzamiento de [Adrenalin 26.11.2](https://www.techpowerup.com/355010/amd-software-adrenalin-26-11-2-whql-drivers-released) permitió extender la corrección a las GPUs de las series RX 5000 y RX 6000.

![Imagen 3]({{ base.url }}/assets/news/2026-12-03-amd-extiende-la-soluci-n-al-error-de-escritura-en-ssd-a-las-arquitecturas-polaris-y-vega-con-adrenalin-26-12-1/21iOOArBGoL3eiOl.webp)

Con este nuevo lanzamiento, la solución llega finalmente a las arquitecturas Polaris y Vega. Dado que estas tarjetas se encuentran en un [ciclo de actualización de controladores más lento](https://www.techpowerup.com/315547/amd-puts-radeon-vega-and-polaris-gpus-on-a-slower-driver-update-track) desde 2023, la llegada de este parche responde al cronograma de soporte establecido por el fabricante. Se recomienda a los usuarios de estas arquitecturas actualizar sus controladores a la versión más reciente para proteger la integridad de sus unidades de almacenamiento.