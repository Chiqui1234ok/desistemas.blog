---
layout: post
title: "Discord lanza acceso anticipado a su nuevo cliente 'Phoenix' desarrollado en Rust"
description: "El nuevo cliente de Discord, basado en Rust, llega en acceso anticipado para mejorar el rendimiento y reducir el consumo de recursos."
image: assets/news/2026-12-11-discord-lanza-acceso-anticipado-a-su-nuevo-cliente-phoenix-desarrollado-en-rust/TuGyXPa2348a7KTE.webp
date: 2026-12-11 21:43:00 -0300
categories: [programacion, gaming]
tags: discord, rust, phoenix, rendimiento, nitro, software
---

Discord Phoenix, el cliente de la compañía reconstruido íntegramente con el lenguaje de programación Rust, ya se encuentra disponible en fase de acceso anticipado para suscriptores de Nitro. El despliegue comenzó el pasado 10 de diciembre y se prevé que alcance a los miembros elegibles en las plataformas Windows, macOS, Linux, iOS y Android durante el transcurso de esta semana. Aunque los usuarios de Nitro Basic y aquellos que acceden mediante navegadores web no pueden utilizarlo por el momento, [Discord señala](https://support.discord.com/hc/en-us/articles/45653406599575-How-to-Try-Discord-Phoenix-with-Nitro-Early-Access) que un pequeño grupo de usuarios sin suscripción también podrá probar la nueva versión mediante pruebas A/B.

![Discord Phoenix]({{ base.url }}/assets/news/2026-12-11-discord-lanza-acceso-anticipado-a-su-nuevo-cliente-phoenix-desarrollado-en-rust/TuGyXPa2348a7KTE.webp)

La transición a Phoenix puede realizarse de manera individual por dispositivo a través de la ruta *Ajustes > Phoenix* dentro de la configuración del sistema. Al activar esta opción, los servidores, mensajes y configuraciones personales se transfieren de forma automática. Asimismo, la aplicación incluye un botón de retroceso para regresar a la versión anterior en caso de experimentar fallos técnicos.

## Optimización de recursos y rendimiento

Según la información proporcionada por la empresa, la aplicación Phoenix ofrece una apertura más rápida y consume una fracción de la memoria RAM y la capacidad de procesamiento (CPU) en comparación con la versión actual basada en Electron. Teóricamente, esta mejora de eficiencia permitiría liberar recursos para el funcionamiento de otros programas y videojuegos. Aunque la página de soporte no especifica cifras exactas, hace pocas semanas se posteó en X el dato de que consumía aproximadamente solo 300 MB de RAM.

![El uso de memoria de Discord es muy inferior]({{ base.url }}/assets/news/2026-12-11-discord-lanza-acceso-anticipado-a-su-nuevo-cliente-phoenix-desarrollado-en-rust/uso-memoria-discord-rust.webp)

A nivel técnico, la versión de escritorio utiliza GPUI, el marco de interfaz de usuario desarrollado por el equipo de edición de Zed. Por su parte, las aplicaciones móviles mantienen sus interfaces nativas, pero comparten la lógica subyacente con la versión de escritorio mediante Rust.

Por el momento, la compañía ha admitido que existen algunos detalles técnicos por pulir y aún no se ha anunciado una fecha para el lanzamiento gratuito para todos los usuarios. Se advierte además que la herramienta de reporte de errores integrada en la aplicación adjunta registros de forma predeterminada, los cuales podrían contener información sobre los servidores y canales visitados recientemente.