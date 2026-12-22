---
layout: post
title: "El nuevo driver de AMD Radeon causa fallos en la reproducción de video • AMD"
date:   2026-12-21 14:40:00 -0300
categories: [noticias, hardware, sistemas]
tags: amd, radeon, driver, rx 7000, rx 6000, adrelarin, bug, hardware acceleration
image: assets/news/2026-12-21-el-nuevo-driver-de-amd-radeon-causa-fallos-en-la-reproducci-n-de-video-amd/StWiMSHeYQnEaMn2Ghaw5H-1920-80.webp
---

Usuarios de placas ***Radeon*** están reportando problemas graves con la versión más reciente del driver ***Adrenalin 26.12.1***. El error provoca que la reproducción de video se trabe o entre en un bucle infinito, afectando desde contenido en ***YouTube*** hasta aplicaciones de uso diario como ***Discord*** o ***Teams***.

El problema afecta principalmente a la serie ***RX 7000*** (arquitectura ***RDNA 3***), aunque también se han registrado reportes en modelos de la serie ***RX 6000***. Lo más llamativo es que la falla ya había sido detectada por usuarios en versiones de prueba días antes del lanzamiento oficial, pero no fue incluida en la lista de "problemas conocidos" de la nota de la versión.

# El impacto de la aceleración de hardware

El error parece estar directamente relacionado con la ***aceleración de hardware***, la función que permite que los navegadores y reproductores de video deleguen la decodificación a la GPU para no sobrecargar el ***CPU***. 

Según los reportes en foros como ***Reddit*** y ***Guru3D***, el fallo se manifiesta de forma inmediata al intentar reproducir dos o más videos simultáneamente o al cambiar entre pestañas de ***YouTube***. Entre las aplicaciones afectadas se encuentran:

* ***Chrome***, ***Firefox*** y ***Microsoft Edge***.
* ***VLC*** y ***PotPlayer***.
* ***Discord*** y ***Microsoft Teams***.
* ***WhatsApp Web***.
* El editor de video ***DaVinci Resolve***.

> Si notás que el video se repite o se congela pero el audio sigue normal, es muy probable que el problema sea este driver específico.

# ¿Qué GPUs están afectadas?

![RX 7900 XTX Reference]({{ base.url }}/assets/news/2026-12-21-el-nuevo-driver-de-amd-radeon-causa-fallos-en-la-reproducci-n-de-video-amd/StWiMSHeYQnEaMn2Ghaw5H-1920-80.webp)

Si bien la serie ***RX 7000*** es la más golpeada (desde la ***RX 7600*** hasta la ***RX 7900 XTX***), algunos usuarios de la generación anterior también están teniendo problemas.

| Serie de GPU | Modelos reportados | Observaciones |
| :--- | :--- | :--- |
| ***RX 7000*** | RX 7600, 7700 XT, 7800 XT, 7900 XTX | Problemas de bucle en video y congelamientos. |
| ***RX 6000*** | RX 6600, 6600 XT, 6700 XT, 6750 XT | Reportes de congelamiento de video con audio activo. |

# Soluciones temporales y workarounds

Como ***AMD*** todavía no ha lanzado un parche oficial ni ha confirmado una fecha de corrección, si ya instalaste el driver y tenés problemas, podés probar estas alternativas:

1. **Rollback de driver:** Volver a la versión ***26.11.2***. Es la opción más sólida, aunque algunos usuarios mencionan que no siempre soluciona el problema en todos los modelos.
2. **Desactivar la aceleración de hardware:** Podés hacerlo dentro de la configuración de cada navegador o aplicación de video. 
    * *Contras:* Esto obligará a tu ***CPU*** a hacer todo el trabajo de decodificación, lo que aumentará su uso y consumo de recursos.
3. **Desactivar el HAGS en Windows 11:** La función de ***Programación de GPU acelerada por hardware*** puede ayudar a mitigar el bucle en las placas ***RX 7000***.
    * *Contras:* ***AMD*** recomienda mantener esta opción activa para el uso de ***FSR Frame Generation*** en juegos.

---

Si sos usuario de una placa serie 7000, lo más prudente ahora es esperar a que ***AMD*** lance un *hotfix*. Si necesitás estabilidad para trabajar o estudiar, mantenete en la versión anterior de los drivers.

¿Te pasó algo similar con alguna actualización de drivers últimamente? ¡Contanos en los comentarios!

¡Gracias por leer! Nos vemos en la próxima noticia.