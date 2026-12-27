---
layout: post
title: "Una web estima tu ubicación usando la latencia de red y la velocidad de la luz • Software"
date:   2026-12-27 14:35:00 -0300
categories: [noticias, seguridad]
tags: latencia, velocidad de la luz, redes, privacidad, web, geolocalización, software
image: assets/news/2026-12-27-una-web-estima-tu-ubicaci-n-usando-la-latencia-de-red-y-la-velocidad-de-la-luz-software/MeFmiq44a7fmBb2yAo6WiA-1920-80.webp
---

¿Alguna vez te preguntaste qué tan precisa es tu ubicación en internet si no usás ***GPS***? Un nuevo proyecto web llamado ***Roughly Here*** propone un enfoque distinto: calcular dónde estás basándose puramente en la latencia de red y la velocidad de la luz en los cables de fibra óptica.

El sitio, desarrollado por el ingeniero de software ***Gage Berghoff***, no necesita acceder a tu dirección ***IP*** ni a tus datos de ***GPS*** para darte una idea de dónde te encontrás. En lugar de eso, mide cuánto tarda tu navegador en recibir respuesta de distintos servidores públicos alrededor del mundo.

![cover]({{ base.url }}/assets/news/2026-12-27-una-web-estima-tu-ubicaci-n-usando-la-latencia-de-red-y-la-velocidad-de-la-luz-software/MeFmiq44a7fmBb2yAo6WiA-1920-80.webp)

## El principio físico detrás del proyecto

La lógica es física pura. El internet global depende de cables de fibra óptica submarinos y terrestres por donde viaja la luz. Si bien la luz se desplaza más lento dentro de la fibra (aproximadamente entre el **60% y el 68%** de su velocidad en el vacío), ese tiempo de tránsito es constante y predecible.

***Roughly Here*** contacta a más de **50 servidores públicos** y combina los resultados de la latencia de cada uno para triangular una zona aproximada. 

> **Nota:** El nombre del sitio es bastante honesto; no te va a dar la calle y el número exacto. Lo más probable es que veas un mapa de calor que indica un área amplia donde "probablemente" estés.

## Funcionalidades y visualización

Más allá de la simple estimación, la herramienta ofrece varias capas de información interesantes para quienes disfrutan de la visualización de datos:

* **Globo interactivo:** Permite visualizar los cables de fibra óptica submarinos, incluyendo sus nombres y operadores.
* **Comparación con ***GPS***:** Si querés comprobar la precisión, podés elegir comparar el resultado de la latencia con tu ubicación real por ***GPS***.
* **Mapa de calor:** El área estimada aparece como una mancha de calor, con un anillo sólido que indica hasta dónde llegaría la luz según los resultados de latencia más rápidos detectados.

Si sos de los que usan ***VPN*** para navegar de forma privada, este sitio te puede servir como una prueba rápida para verificar si tu ubicación virtual es coherente con la latencia que estás experimentando.

## Privacidad y seguridad

Un punto clave para los usuarios preocupados por la privacidad es que el desarrollador asegura que el sitio **no utiliza cookies** ni almacena tus resultados en un servidor. Para las métricas de visitas, se utiliza ***Cloudflare Web Analytics***, que solo recolecta información sin cookies (como el número de visitas o el referente).

Incluso si decidís usar la opción de "Comparar con ***GPS***", el sitio aclara que no guarda esa información de ubicación. Es, esencialmente, un ejercicio de curiosidad técnica sobre cómo la infraestructura física de internet puede revelar datos sobre nosotros sin necesidad de permisos explícitos.

---

Es un recordatorio fascinante de que, aunque intentemos ocultar nuestra identidad digital, las leyes de la física y la infraestructura de red siempre dejan una huella. Si tenés curiosidad, podés probarlo en [roughlyhere.com](https://roughlyhere.com/).

¿Ya probaste qué tan cerca (o lejos) te sitúa la latencia de tu conexión? ¡Contanos en los comentarios!

¡Gracias por leer! Nos vemos en la próxima noticia.