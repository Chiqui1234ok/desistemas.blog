---
layout: post
title: "Soporte de código abierto para HDMI 2.1 llega a los drivers de AMD en Linux 7.4 • AMD"
date:   2026-12-21 17:55:54 -0300
categories: [noticias, sistemas, hardware]
tags: amd, linux, hdmi 2.1, amdgpu, kernel, driver, hardware, valve
image: assets/news/2026-12-21-soporte-de-c-digo-abierto-para-hdmi-2-1-llega-a-los-drivers-de-amd-en-linux-7-4-amd/f5gMt9DyicsIWC4v.webp
---

Después de varios años de espera, la versión **7.4** del ***kernel Linux*** finalmente incorpora el soporte de código abierto para ***HDMI 2.1*** en los drivers ***AMDGPU***. Esta actualización es clave para los usuarios que buscan aprovechar al máximo el ancho de banda de sus monitores y pantallas de alta resolución.

Hasta ahora, la salida de video estándar en los drivers de ***AMD*** estaba limitada por la implementación de ***HDMI 2.0***. Con este nuevo release, se desbloquean funciones críticas que antes no estaban disponibles en entornos ***Linux***.

# Qué cambia con el soporte de *HDMI 2.1*

La principal novedad técnica es la llegada de ***Fixed Rate Link (FRL)***, una característica exclusiva del estándar ***HDMI 2.1***. Esta tecnología permite un salto significativo en el ancho de banda disponible a través del puerto.

Si tenés una GPU ***AMD Radeon*** corriendo un sistema operativo basado en ***Linux***, ahora podés alcanzar configuraciones de alto rendimiento como:

* **4K a 120 Hz**
* **5K a 120 Hz**

![Soporte de HDMI 2.1 en Linux]({{ base.url }}/assets/news/2026-12-21-soporte-de-c-digo-abierto-para-hdmi-2-1-llega-a-los-drivers-de-amd-en-linux-7-4-amd/f5gMt9DyicsIWC4v.webp)

# Un conflicto de intereses y el rol de *Valve*

El camino para llegar hasta acá no fue sencillo. ***AMD*** ya había invertido una cantidad considerable de recursos de ingeniería para desarrollar el código necesario a principios de **2024**, pero se encontró con la férrea oposición del ***HDMI Forum***. El organismo alegaba que una implementación de código abierto podría entrar en conflicto con sus requisitos de uso justo.

La situación se destrabó gracias a la mediación de ***Valve***. Dado que su sistema ***SteamOS*** utiliza componentes de código abierto de los drivers ***AMDGPU*** para funcionar con hardware ***RDNA 3***, la empresa se involucró en las negociaciones con el ***HDMI Forum*** para permitir que este tipo de implementaciones fueran posibles sin violar normativas.

---

La llegada de esta mejora es un triunfo para el ecosistema de código abierto, ya que elimina una barrera técnica que mantenía a los usuarios de ***Linux*** en desventaja frente a ***Windows*** en cuanto a capacidades de salida de video de alta gama. 

¿Ya tenés un monitor de alta tasa de refresco para sacarle provecho a esto? ¡Contanos en los comentarios!

¡Gracias por leer! Nos vemos en la próxima noticia.