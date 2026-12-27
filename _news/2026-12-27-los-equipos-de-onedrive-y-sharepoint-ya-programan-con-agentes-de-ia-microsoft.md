---
layout: post
title: "Los equipos de *OneDrive* y *SharePoint* ya programan con agentes de IA • Microsoft"
date:   2026-12-27 00:59:34 -0300
categories: [noticias, sistemas]
tags: microsoft, onedrive, sharepoint, github copilot, ai, inteligencia artificial, desarrollo, software
folder: "assets/news/2026-12-27-los-equipos-de-onedrive-y-sharepoint-ya-programan-con-agentes-de-ia-microsoft"
image: assets/news/2026-12-27-los-equipos-de-onedrive-y-sharepoint-ya-programan-con-agentes-de-ia-microsoft/R1cmTsSrEDVThHze.webp
---

Jeff Teper, el ejecutivo a cargo de ***OneDrive*** y ***SharePoint***, confirmó recientemente que sus equipos de desarrollo están implementando lo que denominó "desarrollo de software humano-agente". En términos prácticos, esto significa que los desarrolladores de Microsoft ya están integrando agentes de inteligencia artificial directamente en su flujo de trabajo para escribir código.

# El precedente de *Windows 11 Photos*

Esta no es una práctica aislada dentro de la compañía. Hace poco se supo que la nueva aplicación de ***Fotos*** de ***Windows 11*** fue construida mayoritariamente con ayuda de IA. Según los datos compartidos, el equipo logró reescribir la aplicación desde cero realizando **1.021 commits** en un periodo de tan solo **cinco semanas**.

{% include galery.html folder=page.folder %}

# Confiabilidad y el rol del desarrollador

Si bien el uso de agentes acelera los tiempos, la precisión técnica todavía depende fuertemente del criterio humano. Microsoft compartió datos de una prueba de rendimiento donde se utilizó ***GitHub Copilot*** (impulsado por ***Claude Sonnet 4.6***) para actualizar un proyecto de ***SharePoint Framework***.

Los resultados muestran una brecha importante entre la funcionalidad y la calidad de la configuración:

| Métrica de la prueba | Resultado |
| :--- | :--- |
| Intentos de actualización realizados | **5** |
| Proyectos que lograron ejecutar correctamente | **5** |
| Checks de configuración superados (solo IA) | **30 de 80** |
| Checks de configuración superados (con revisión humana) | **75 de 80** |

> **Ojo con la letra chica:** Aunque los cinco intentos produjeron proyectos que funcionaban, la IA pasó apenas un **37,5%** de las verificaciones de configuración. Muchas dependencias y ajustes quedaron obsoletos, algo que podría pasar desapercibido si no se hace una auditoría manual. En el momento en que un desarrollador intervino para indicarle a ***Copilot*** el uso de una herramienta de línea de comandos existente, el puntaje saltó a **75 de 80**.

# Señales mixtas de Microsoft

Resulta curioso observar la estrategia ambivalente que está siguiendo la empresa. Mientras por un lado potencia el uso de agentes de IA para la creación de sus servicios de infraestructura en la nube, por otro lado ha decidido frenar la integración de ***Copilot*** en el sistema operativo. A principios de este año, Microsoft redujo la presencia de la IA en ***Windows 11***, eliminando varias acciones directas de ***File Explorer***.

---

La adopción de agentes de IA en el desarrollo de software parece ser una realidad inevitable para los grandes equipos, pero los benchmarks de Microsoft dejan claro que la IA todavía necesita de un profesional que valide que lo que se está construyendo es, además de funcional, correcto y mantenible.

¿Ya estás usando agentes de IA para automatizar tareas de código o preferís mantener el control manual de cada línea?

¡Gracias por leer! Nos vemos en la próxima noticia.