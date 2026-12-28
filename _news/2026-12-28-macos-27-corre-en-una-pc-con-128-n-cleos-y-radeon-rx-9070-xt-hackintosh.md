---
layout: post
title: "macOS 27 corre en una PC con 128 núcleos y Radeon RX 9070 XT • Hackintosh"
date: 2026-12-28 01:26:33 -0300
categories: [noticias, hardware, sistemas]
tags: macos, hackintosh, ampere, amd, radeon, jeff geerling, arm, hardware, tecnologia
image: assets/news/2026-12-28-macos-27-corre-en-una-pc-con-128-n-cleos-y-radeon-rx-9070-xt-hackintosh/q2xD1aemRHtsIrby.webp
---

Parecía que ***macOS 27*** había liquidado definitivamente la era de los "Hackintosh" al dejar de dar soporte a las computadoras con procesadores ***Intel***. Sin embargo, el YouTuber ***Jeff Geerling*** acaba de demostrar que la arquitectura ***Arm*** ofrece un camino totalmente distinto, logrando ejecutar el sistema de forma nativa en una workstation de **128 núcleos**.

# Un monstruo de hardware con arquitectura *Arm*

La máquina utilizada para este experimento es una ***System76 Thelio Astra*** que integra un procesador ***Ampere Altra Max*** y una placa de video ***Radeon RX 9070 XT***. 

Lograr que todo el hardware funcionara no fue una tarea sencilla. El mayor desafío técnico fue que el kernel de ***macOS*** tiene un límite de **32 núcleos**, por lo que Geerling tuvo que aplicar **tres parches** diferentes para que el sistema pudiera reconocer y utilizar la totalidad de los **128 núcleos** de la CPU.

![Setup de la workstation]({{ base.url }}/assets/news/2026-12-28-macos-27-corre-en-una-pc-con-128-n-cleos-y-radeon-rx-9070-xt-hackintosh/q2xD1aemRHtsIrby.webp)

# Rendimiento en benchmarks y el rol de *Windfall*

Los resultados obtenidos, según reporta [TechPowerUp](https://www.techpowerup.com/356178/modder-runs-macos-27-on-a-128-core-arm-pc-with-a-radeon-rx-9070-xt), son sorprendentes. En ***Cinebench 2026***, el sistema de **128 núcleos** rindió un **58%** más que una configuración de **64 núcleos**. Por su parte, en ***Geekbench 7*** (multi-core), el puntaje fue un **22%** superior.

Para la gestión de gráficos, el proyecto se apoya en ***Windfall***, un driver de ***Metal*** de código abierto desarrollado por el propio Geerling para tarjetas ***AMD***. Un dato interesante es que ***Windfall*** también es capaz de funcionar en el hardware propio de ***Apple***.

## El rendimiento gráfico: potencia vs. práctica

Si bien el salto en potencia de cálculo es masivo, la experiencia en juegos todavía tiene tela para cortar. Al conectar la ***Radeon RX 9070 XT*** mediante un dock externo, el sistema alcanzó los **225.756 puntos** en el test de ***Metal*** de ***Geekbench 7***, lo que representa casi **cuatro veces** más rendimiento que el GPU integrado de un ***M4 Mac mini***.

Sin embargo, esto no se traduce directamente en una mejor experiencia de juego:
- En la prueba ***vkQuake*** a **1080p**, la ***Radeon*** alcanzó apenas **95 FPS**.
- El GPU integrado del ***M4***, en la misma prueba, llegó a los **211 FPS**.

![Pruebas de rendimiento]({{ base.url }}/assets/news/2026-12-28-macos-27-corre-en-una-pc-con-128-n-cleos-y-radeon-rx-9070-xt-hackintosh/DHRf2nJYB170oh05.webp)

> ¡Ojo! Este es un proyecto experimental y todavía está en desarrollo; el soporte 3D no está terminado. Además, para que funcione tenés que desactivar el ***System Integrity Protection (SIP)***, una medida de seguridad clave de ***macOS***, por lo que no te recomendamos probarlo en tu máquina de uso diario.

![Detalles del sistema]({{ base.url }}/assets/news/2026-12-28-macos-27-corre-en-una-pc-con-128-n-cleos-y-radeon-rx-9070-xt-hackintosh/B9AZ7jk3cvoELCmh.webp)

---

El proyecto sigue en marcha y todavía falta que la placa pueda renderizar el escritorio de forma convencional en un Mac estándar. Es un avance técnico enorme, pero todavía está lejos de ser algo listo para el usuario común.

¿Crees que el fin de Intel en Mac realmente mató al Hackintosh o simplemente lo obligó a evolucionar hacia el mundo *Arm*? ¡Nos vemos en la próxima!