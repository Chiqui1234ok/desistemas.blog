---
layout: post
title: "macOS 27 corre de forma nativa en una Raspberry Pi 5 • Raspberry Pi"
date:   2026-12-26 14:30:00 -0300
categories: [sistemas, hardware]
tags: macos, raspberry pi 5, project malum, pectin, hackintosh, apple silicon, raspberry pi, open source
image: assets/news/2026-12-26-macos-27-corre-de-forma-nativa-en-una-raspberry-pi-5-raspberry-pi/FStqSpBaECihHvHVYQqdaW-1920-80.webp
---

![cover]({{ base.url }}/assets/news/2026-12-26-macos-27-corre-de-forma-nativa-en-una-raspberry-pi-5-raspberry-pi/FStqSpBaECihHvHVYQqdaW-1920-80.webp)

La era de los ***Hackintoshes*** tradicionales basados en procesadores Intel parece estar llegando a su fin, pero el desarrollo de software está buscando caminos alternativos. Dos nuevos proyectos de código abierto, ***Project Malum*** y ***Pectin***, han logrado instalar y ejecutar ***macOS 27.2.1*** (versión *Golden Gate*) de forma nativa en una ***Raspberry Pi 5***.

A diferencia de otros intentos previos, estos proyectos no utilizan virtualización ni emulación. En su lugar, emplean drivers ***Metal*** personalizados y un sistema de traducción de ***kernelcache*** para que el sistema operativo de Apple corra directamente sobre el hardware de la placa de desarrollo.

# Cómo funciona la ejecución nativa

Lo que hace especial a este avance es la eficiencia. Al evitar la capa de emulación, el escritorio de ***macOS*** obtiene aceleración por GPU, lo que permite configuraciones de monitores duales de hasta **4K a 60 Hz** o **1440p a 144 Hz**.

Sin embargo, hay una letra chica importante que tenés que tener en cuenta para el proceso de instalación:

> ¡Ojo! Por el momento, para preparar el instalador (ya sea en un USB, tarjeta SD o unidad NVMe), necesitás tener una ***Mac*** con ***Apple Silicon*** y contar con al menos **100 GB** de espacio libre en disco.

# *Project Malum* vs *Pectin*: ¿Cuál elegir?

Aunque ambos proyectos cumplen el mismo objetivo, están orientados a distintos tipos de usuarios. Además, cuentan con la colaboración de referentes de la comunidad como ***Jeff Geerling***.

*   ***Project Malum***: Desarrollado por Cameron Payne, es la opción ideal si sos un usuario avanzado y querés tener el control total sobre la configuración y los detalles técnicos.
*   ***Pectin***: Creado por Devran Cosmo Uenal, funciona como una herramienta "lista para usar". Está preconfigurado para que los entusiastas puedan instalar el sistema con un solo comando de terminal, sin tener que lidiar con decisiones complejas.

Actualmente, podés realizar la instalación en una ***Raspberry Pi 5*** de **8GB**, un ***Compute Module 5*** de **4GB** o una ***Pi 500+*** de **16GB**.

## Rendimiento y limitaciones actuales

Si bien el sistema es sorprendentemente funcional, todavía no es una experiencia perfecta. Para alguien que busque un reemplazo diario de su computadora, hay aspectos que todavía fallan:

*   **Hardware compatible:** Los puertos USB, el lector de tarjetas microSD, el Wi-Fi y el Bluetooth funcionan correctamente.
*   **Desarrollo:** Es posible ejecutar ***Xcode***, con soporte para el depurador de ***SwiftUI*** y la simulación de dispositivos ***iPhone***.
*   **Puntos débiles:** El navegador ***Safari*** presenta errores, el driver ***Metal*** no es compatible con todas las aplicaciones y las funciones que dependen de hardware específico de Apple, como el ***Neural Engine*** o el ***Secure Enclave***, no están disponibles.

---

Este avance es una excelente noticia para desarrolladores que necesitan probar apps de ecosistema Apple sin necesidad de invertir en hardware de alto costo, aunque para un uso general todavía queda camino por recorrer.

¿Te animarías a probar ***macOS*** en una placa de apenas unos pocos dólares? ¡Contanos en los comentarios!

¡Gracias por leer! Nos vemos en la próxima noticia.