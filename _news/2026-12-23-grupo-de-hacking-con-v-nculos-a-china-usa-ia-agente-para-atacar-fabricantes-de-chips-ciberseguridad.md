---
layout: post
title: "Grupo de hacking con vínculos a China usa IA agente para atacar fabricantes de chips • Ciberseguridad"
date:   2026-12-23 13:30:00 -0300
categories: [seguridad, sistemas]
tags: ciberseguridad, ia, inteligencia artificial, china, hacking, semiconductor, artex, okta, ataques
image: assets/news/2026-12-23-grupo-de-hacking-con-v-nculos-a-china-usa-ia-agente-para-atacar-fabricantes-de-chips-ciberseguridad/iiBPT3tVuXkSdD4xCKSR9m-1920-80.webp
---

Un nuevo reporte de la división de inteligencia de amenazas de ***Okta*** reveló una campaña de ataques sofisticados dirigidos contra la industria de semiconductores y agencias gubernamentales en Estados Unidos y el Reino Unido. El grupo atacante, identificado como ***O-UNC-103***, está utilizando frameworks de ***IA agente*** (agentic AI) para automatizar y adaptar sus técnicas de intrusión.

Aunque ***Okta*** no reveló los nombres de las instituciones afectadas ni la magnitud de los datos robados, el *modus operandi* del grupo guarda similitudes con actores de amenazas chinos conocidos como ***Vapor Panda***, lo que refuerza la sospecha de que operan bajo intereses de China.

![cover]({{ base.url }}/assets/news/2026-12-23-grupo-de-hacking-con-v-nculos-a-china-usa-ia-agente-para-atacar-fabricantes-de-chips-ciberseguridad/iiBPT3tVuXkSdD4xCKSR9m-1920-80.webp)

## El uso de *ARTEX* y la automatización de ataques

La pieza central de estos ataques es ***ARTEX***, un framework de código abierto para *pentesting* basado en ***IA agente*** que debutó en julio de 2026. A diferencia de un script tradicional, este tipo de herramienta puede conectar múltiples ***LLM*** (modelos de lenguaje extensos), tanto comerciales como de código abierto, para:

* Ejecutar y probar diversos *exploits*.
* Interpretar los resultados de sus propios tests.
* Adaptar sus técnicas de ataque en tiempo real según la respuesta del objetivo.

> ¡Ojo con esto! Aunque el desarrollador de ***ARTEX*** dejó de actualizar el proyecto y lo pasó a código cerrado en octubre, es muy probable que los atacantes ya tengan versiones funcionales circulando por la red.

## Fases de la campaña y objetivos

El ataque se ejecutó en dos etapas claramente diferenciadas según el perfil de las víctimas:

1.  **Fase de infraestructura y hardware (Noviembre):** Se enfocó en diseñadores de semiconductores, fundiciones, proveedores de hardware y software relacionado, proveedores de tierras raras y fondos de inversión en ***IA*** y computación cuántica.
2.  **Fase institucional y gubernamental (14 de noviembre al 11 de diciembre):** El objetivo pasó a ser reguladores del gobierno de EE. UU., *think tanks*, organizaciones políticas, carriers de telecomunicaciones, instituciones de investigación y medios de comunicación.

## Fallas de seguridad y vectores de acceso

Lo más alarmante del reporte es que la mayoría de los incidentes no se debieron a vulnerabilidades desconocidas (*zero-days*), sino a políticas de acceso deficientes. ***Okta*** detectó que los agentes de la ***IA*** lograron acceso principalmente mediante el uso de credenciales comprometidas con privilegios elevados, como ***tokens de API*** y ***tokens de sesión***.

Un punto crítico es que, en varios casos, las instituciones afectadas ni siquiera exigían ***MFA*** (autenticación de múltiples factores) en cuentas donde se utilizaron contraseñas robadas. Además, los atacantes utilizaron la ***IA*** para:

* Resetear contraseñas y ***MFA*** en cuentas de alto nivel.
* Crear nuevas cuentas para bloquear el acceso a los administradores legítimos.
* Acceder a servicios de ***Microsoft 365***, herramientas de desarrollo, consolas de nube, bases de datos de sistemas y ***VPNs***.

---

Si trabajás en administración de sistemas o seguridad, la lección acá es clara: la automatización de los ataques mediante ***IA*** hace que las configuraciones laxas sean mucho más peligrosas. No basta con tener una contraseña fuerte; si no implementás ***MFA*** robusto (como llaves de seguridad físicas o apps de autenticación) y mantenés las políticas de acceso al día, la ***IA*** va a encontrar el camino de entrada casi sin esfuerzo.

¿Ya revisaste si tus políticas de acceso exigen ***MFA*** en todos los servicios críticos? ¡Nos vemos en la próxima!