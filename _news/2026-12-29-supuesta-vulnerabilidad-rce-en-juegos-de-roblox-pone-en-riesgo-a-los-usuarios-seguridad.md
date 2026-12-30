---
layout: post
title: "Supuesta vulnerabilidad RCE en juegos de *Roblox* pone en riesgo a los usuarios • Seguridad"
date:   2026-12-29 16:12:47 -0300
categories: [seguridad, noticias]
tags: roblox, rce, vulnerabilidad, seguridad, exploit, gaming, malware, hacking
image: assets/news/2026-12-29-supuesta-vulnerabilidad-rce-en-juegos-de-roblox-pone-en-riesgo-a-los-usuarios-seguridad/vmQoHVJFrJDHU37g.webp
---

***Roblox*** vuelve a estar en el ojo de la tormenta. Tras las recientes acusaciones de la FTC por la falta de protección hacia menores, ahora emergen reportes sobre una presunta vulnerabilidad de ejecución remota de código (RCE) que podría permitir a atacantes comprometer tanto las cuentas como los dispositivos de los jugadores al simplemente unirse a una partida.

# El origen del reporte

La información comenzó a circular a través de publicaciones en los foros de ***Roblox*** que fueron eliminadas rápidamente, pero que quedaron registradas en ***Archive.org***. Según el reporte, un usuario fue invitado por otra persona para probar una "experiencia nueva" y, apenas se unió, el cliente de ***Roblox*** sufrió un crash inmediato.

Al reiniciar el juego, el usuario notó que varios de sus ítems internos habían desaparecido y, lo que es más grave, detectó accesos no autorizados tanto en su cuenta de la plataforma como en su propia computadora personal.

# Detalles técnicos de los exploits

La cuenta de ***X*** (anteriormente Twitter) ***RoUtility*** corroboró la existencia de dos exploits distintos que están circulando. Según lo informado, ambos tienen un disparador común: el usuario debe entrar a un juego o experiencia específica para que el ataque se ejecute.

Existen diferencias fundamentales en el alcance de cada falla:

* **Robo de cookies:** El primer exploit logra capturar la cookie de sesión de ***Roblox***, lo que permite el secuestro de la cuenta, pero el atacante no logra salir del entorno controlado (*sandbox*) del juego.
* **Ejecución de código (RCE):** El segundo exploit es mucho más crítico, ya que permite escapar del *sandbox* y lograr la ejecución de comandos directamente en el sistema operativo del usuario.

![Captura de pantalla relacionada con el reporte de vulnerabilidad]({{ base.url }}/assets/news/2026-12-29-supuesta-vulnerabilidad-rce-en-juegos-de-roblox-pone-en-riesgo-a-los-usuarios-seguridad/vmQoHVJFrJDHU37g.webp)

> **¡Ojo!** Si recibís invitaciones de desconocidos para probar "experiencias nuevas" o juegos que parecen sospechosos, lo más prudente es no unirte hasta que haya una confirmación oficial de que el cliente está parcheado.

---

Por el momento, la gravedad de un ataque que permita la ejecución de código a nivel de sistema operativo es máxima, ya que pone en riesgo no solo la cuenta de juego, sino la integridad de toda la computadora. Si sos usuario de la plataforma, te recomendamos mantener el cliente siempre actualizado y desconfiar de enlaces o invitaciones de cuentas sospechosas.

¿Te pasó alguna vez que un crash repentino en un juego te dejó con la sensación de que algo raro estaba pasando en tu sistema?

¡Gracias por leer! Nos vemos en la próxima noticia.