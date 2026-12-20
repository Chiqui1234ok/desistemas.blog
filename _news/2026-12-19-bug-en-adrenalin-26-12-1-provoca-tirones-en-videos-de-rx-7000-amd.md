---
layout: post
title:  "Bug en Adrenalin 26.12.1 provoca tirones en videos de RX 7000 • AMD"
date:   2026-12-19 19:53:05 -0300
categories: [noticias, hardware]
tags: amd, radeon, adrenalin, drivers, rx 7000, bug, video playback
image: assets/news/2026-12-19-bug-en-adrenalin-26-12-1-provoca-tirones-en-videos-de-rx-7000-amd/1jteq360UFJGK8KC.webp
---

Desde el lanzamiento de ***Adrenalin 26.12.1*** el pasado 10 de diciembre, varios usuarios reportaron que los videos de YouTube comenzaron a presentar tirones (*stuttering*). El problema se debe a un fallo en la reproducción de video acelerada por hardware provocado por un bug en los nuevos drivers de ***AMD***.

Usuarios de tarjetas ***Radeon RX 7900 XTX*** describieron en comunidades como r/AMDHelp que el video sufre tirones aleatorios y bucles cortos donde unos pocos frames se repiten constantemente, mientras que el audio continúa reproduciéndose con normalidad. 

# El impacto de *Adrenalin 26.12.1*

El problema parece activarse con facilidad al reproducir varios videos simultáneamente. Hasta el momento, los reportes indican que el bug afecta a una amplia gama de software, incluyendo:

- Navegadores: ***Google Chrome***, ***Microsoft Edge***, ***Firefox*** y ***Brave***.
- Reproductores locales: ***VLC*** y ***PotPlayer***.

Según los afectados, limpiar la caché de shaders o realizar una reinstalación limpia de la misma versión del driver no soluciona el inconveniente.

## Detalles técnicos y compatibilidad

De acuerdo con reportes en los foros de Guru3D, el problema está localizado en tres archivos del decodificador de video **VCN 4** dentro del paquete del driver. Dado que el **VCN 4** es el motor multimedia específico de la serie ***RX 7000***, el error afecta exclusivamente a las GPUs ***RDNA 3***; en teoría, las tarjetas ***RDNA 4*** no deberían presentar este comportamiento.

> Hasta el momento, ***AMD*** no ha reconocido oficialmente el bug ni lo ha incluido en la lista de problemas conocidos (*known issues*) de la versión.

![Problema de reproducción en GPUs Radeon]({{ base.url }}/assets/news/2026-12-19-bug-en-adrenalin-26-12-1-provoca-tirones-en-videos-de-rx-7000-amd/1jteq360UFJGK8KC.webp)

## Cómo solucionarlo

Si estás experimentando estos fallos, la solución más efectiva por ahora es volver a la versión anterior. Podés hacer un rollback a ***Adrenalin 26.11.2***, preferentemente realizando una instalación limpia utilizando ***DDU*** (*Display Driver Uninstaller*).

Algunos usuarios mencionaron que desactivar el Programador de GPU acelerado por hardware (***HAGS***) de ***Windows*** mitiga el problema, aunque se reporta que esta solución es poco confiable.

---

Es frustrante que un driver WHQL llegue con errores en funciones tan básicas como la decodificación de video. Si no necesitás alguna optimización específica de la última versión para un juego puntual, te conviene quedarte en la **26.11.2** hasta que salga un parche oficial.

¿Te pasó esto con tu placa o pudiste evitarlo? ¡Gracias por leer! Nos vemos en la próxima noticia.