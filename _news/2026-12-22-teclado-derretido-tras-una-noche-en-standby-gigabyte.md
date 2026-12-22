---
layout: post
title: "Teclado derretido tras una noche en standby • Gigabyte"
date:   2026-12-22 13:47:40 -0300
categories: [noticias, hardware, sistemas]
tags: gigabyte, aorus, laptop, modern standby, overheating, hardware, problemas técnicos
image: assets/news/2026-12-22-teclado-derretido-tras-una-noche-en-standby-gigabyte/HaS8NufK2QE7vwmuzPDmBR-1920-80.webp
---

Un usuario de una ***Gigabyte Aorus 15 XE4*** pasó un mal rato al despertar y encontrarse con que las teclas de su notebook estaban deformadas y derretidas. El incidente ocurrió después de dejar el equipo en modo de suspensión durante la noche, lo que resultó en un aumento de temperatura suficiente para dañar el plástico del teclado, aunque afortunadamente no se produjo un incendio.

![cover]({{ base.url }}/assets/news/2026-12-22-teclado-derretido-tras-una-noche-en-standby-gigabyte/HaS8NufK2QE7vwmuzPDmBR-1920-80.webp)

# El problema del *Modern Standby*

Según relató el propietario en un hilo de ***Reddit***, el calor se concentró en la parte superior del teclado, justo sobre los tubos de calor (*heat pipes*) de la CPU y la GPU. Un detalle crítico es que, durante este proceso, los ventiladores no se activaron, lo que impidió la disipación del calor acumulado.

El problema parece estar relacionado con el modo ***Modern Standby*** (o *S0 Low Power Idle*) de ***Windows 11***. A diferencia del modo de suspensión tradicional, este estado mantiene el hardware en niveles de bajo consumo pero no corta la energía por completo, permitiendo que sigan ejecutándose procesos en segundo plano. 

> ¡Ojo con esto! En este modo, si el equipo realiza tareas pesadas mientras está cerrado, el calor puede irradiarse hacia arriba sin que los ventiladores entren en acción para proteger el chasis.

## ¿Por qué se derritieron las teclas?

Aunque las placas base pueden alcanzar temperaturas de hasta **99 °C** sin apagarse, el daño aquí fue estético y estructural debido al material del teclado. Se sospecha que las teclas son de ***PBT***, un material cuyas propiedades de transición pueden verse afectadas a temperaturas relativamente bajas (entre **40 °C y 60 °C**), lo que explica por qué el sistema no detectó una anomalía térmica crítica, pero el plástico sí sufrió daños.

Los puntos clave del incidente reportado son:
- El daño se localizó sobre los componentes de calor, no en la zona de la batería.
- El LED de encendido de la placa madre seguía brillando al día siguiente, lo que indica que el sistema no detectó un error térmico para forzar un apagado de emergencia.
- La batería no sufrió daños visibles.

# Recomendación para evitar riesgos

Si sos usuario de una notebook con ***Windows 11*** y querés evitar situaciones similares, los expertos sugieren no confiar ciegamente en el modo de suspensión rápida. 

Si necesitás dejar de usar la máquina pero querés mantener tus sesiones abiertas, lo más seguro es usar el modo ***Hibernar*** (*Hibernate*). A diferencia del *Standby*, la hibernación guarda el estado de la RAM en el disco y corta la energía por completo, eliminando cualquier posibilidad de que un proceso en segundo plano genere calor mientras la tapa está cerrada.

---

Este caso pone de manifiesto que las protecciones térmicas de hardware a veces no son suficientes para prevenir daños en componentes periféricos como el teclado si el software mantiene el equipo en un estado de semi-actividad.

¿Sos de los que dejan la notebook en suspensión o preferís apagarla o hibernarla siempre? ¡Contanos!