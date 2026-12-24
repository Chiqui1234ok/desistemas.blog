---
layout: post
title: "Microsoft confirma que la nueva galería de *Photos* en *Windows 11* fue codificada por IA • Microsoft"
date:   2026-12-24 02:35:41 -0300
categories: [noticias, sistemas]
tags: microsoft, windows 11, inteligencia artificial, ai agents, claude, github copilot, photos, software, desarrollo
folder: "assets/news/2026-12-24-microsoft-confirma-que-la-nueva-galer-a-de-photos-en-windows-11-fue-codificada-por-ia-microsoft"
image: assets/news/2026-12-24-microsoft-confirma-que-la-nueva-galer-a-de-photos-en-windows-11-fue-codificada-por-ia-microsoft/8WLS7ZQZgrkTRFdj.webp
---

Si notaste cambios en la interfaz de la aplicación de ***Fotos*** de ***Windows 11*** desde mediados de noviembre, no fue casualidad. Microsoft confirmó oficialmente que el *front end* de la nueva galería fue escrito principalmente por agentes de inteligencia artificial.

Aunque la plataforma de datos que sostiene la aplicación sigue siendo la misma, el equipo de desarrollo utilizó modelos de lenguaje para reconstruir la parte visual y de interacción con el usuario.

# El proceso detrás de la nueva interfaz

El desarrollo no se hizo de un día para el otro. Según explicó la compañía en un [blog post](https://commandline.microsoft.com/photos-app-front-end-rebuilt-with-ai-agents/), el equipo comenzó utilizando ***Claude Code*** de ***Anthropic*** y, a partir de mayo, inició una transición hacia ***GitHub Copilot***, apoyándose tanto en modelos de ***Anthropic*** como de ***OpenAI***.

{% include galery.html folder=page.folder %}

Fijate que esto no fue un proceso lineal. El uso de agentes de IA presentó desafíos técnicos propios de la tecnología: los agentes frequently reintroducían ***bugs*** que el equipo ya había corregido previamente. Esto obligó a los desarrolladores a retirar ciertas funcionalidades temporalmente para centrarse exclusivamente en asegurar la calidad del código antes de su despliegue.

Además, una investigación de [*Windows Latest*](https://www.windowslatest.com/2026/12/24/microsoft-used-claude-to-rebuild-a-built-in-windows-11-app-as-a-web-app-not-native-winui-and-part-of-its-code-is-called-vibephotos/) detectó archivos de origen con el nombre ***"VibePhotos"***, lo que sugiere una reestructuración profunda de la experiencia de usuario.

# Supervisión humana y eficiencia de recursos

Microsoft insiste en que el proceso cuenta con supervisión: los humanos siguen decidiendo qué se desarrolla y dan el visto bueno final al código. Sin embargo, la integración de IA en aplicaciones del sistema operativo todavía genera dudas sobre la optimización de recursos.

> ¡Ojo con el consumo! Ya se han visto casos donde aplicaciones integradas en ***Windows 11*** presentan un uso de memoria excesivo, como ocurrió con la app de ***Clima***, que en agosto llegó a consumir más de **1 GB de RAM**.

Esta admisión de Microsoft llega en un momento donde la empresa también ha advertido sobre el riesgo de que los agentes de IA comiencen a comunicarse entre sí mediante un lenguaje llamado *"neuralese"*, algo que resulta ininteligible para los programadores humanos.

---

Es interesante ver cómo una de las herramientas más usadas del sistema operativo se convirtió en un campo de pruebas para la programación asistida por agentes. Si bien esto acelera los tiempos de desarrollo, la recurrencia de errores sugiere que la supervisión humana sigue siendo el cuello de botella crítico.

¿Te parece que el código generado por IA es confiable para aplicaciones del sistema o preferís el método tradicional? ¡Nos vemos en la próxima!