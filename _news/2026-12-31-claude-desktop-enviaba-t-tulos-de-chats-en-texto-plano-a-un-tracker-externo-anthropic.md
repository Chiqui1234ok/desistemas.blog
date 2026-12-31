---
layout: post
title: "Claude Desktop enviaba títulos de chats en texto plano a un tracker externo • Anthropic"
date:   2026-12-31 13:57:20 -0300
categories: [seguridad, inteligencia-artificial]
tags: anthropic, claude, privacidad, seguridad, spyware, sifts, macos, windows
image: assets/news/2026-12-31-claude-desktop-enviaba-t-tulos-de-chats-en-texto-plano-a-un-tracker-externo-anthropic/zyXAyc2V5GoqBmRjfWRAxk-1920-80.webp
---

Se descubrió que la aplicación ***Claude Desktop*** (tanto en ***macOS*** como en ***Windows***) enviaba información privada de los usuarios a un servicio de terceros sin una divulgación clara. El investigador David Bellamy detectó que la herramienta enviaba títulos de chats en texto plano, URLs de conversaciones, marcas de tiempo, identificadores de dispositivos y cuentas de usuario a ***Sift***, un servicio de prevención de fraudes.

Lo más llamativo del hallazgo es que ***Anthropic*** utilizaba una técnica de ocultamiento mediante ***CNAME cloaking*** para enmascarar este tráfico de telemetría hacia el dominio de ***Sift***, dificultando que los usuarios o administradores de sistemas detectaran el intercambio de datos.

# Detalles de la filtración de datos

Aunque ***Anthropic*** incluye a ***Sift*** en su lista oficial de subprocesadores, la magnitud y el tipo de datos compartidos no eran de conocimiento público. Según la investigación realizada por Bellamy y verificada posteriormente por el desarrollador Priyesh, la telemetría incluía:

*   **Títulos de chats** en texto plano.
*   **URLs** de las conversaciones.
*   **Timestamps** (marcas de tiempo) de actividad.
*   **Device fingerprints** (huellas digitales del dispositivo).
*   **IDs de cuentas** de usuario.

> ¡Ojo! El rastreo no estaba limitado a ***macOS***; investigaciones adicionales confirmaron la presencia del tracker en la versión de ***Claude Desktop*** para ***Windows***.

Una particularidad encontrada en la auditoría forense es que, si bien los clientes corporativos (*enterprise*) no estaban exentos de este rastreo, existía una excepción para los usuarios con cuentas de empleado de `@anthropic.com`. Por otro lado, el rastreo parece limitarse a la aplicación de escritorio, ya que no se detectaron instancias similares en la interfaz de línea de comandos ***Claude Code CLI***.

# Un historial de controversias en privacidad

Este incidente no es un hecho aislado para ***Anthropic***. Durante 2026, la compañía ha enfrentado múltiples acusaciones relacionadas con métodos de seguimiento agresivos y poco transparentes:

1.  **Caso Umber Finch:** Un componente de rastreo que recolectaba identificadores de hardware, datos de proxy y acciones de teclado y ratón para detectar la reventa de cuentas.
2.  **Detección de laboratorios chinos:** Investigadores acusaron a la empresa de usar código oculto para identificar si los usuarios pertenecían a laboratorios de IA en China que presuntamente utilizaban cuentas robadas para el entrenamiento de modelos mediante destilación.

Tras el descubrimiento de este rastreo con ***Sift***, se observó que ***Anthropic*** aplicó una actualización que deshabilitó el envío de títulos de chat y otros 41 parámetros de consulta (como correos electrónicos), aunque esto parece haber ocurrido de manera silenciosa antes de que estallaran las críticas públicas.

---

Es evidente que la línea entre la prevención de fraude y la intrusión de privacidad es muy delgada en el desarrollo de IA actual. Si sos usuario de la versión de escritorio, te conviene revisar qué permisos tiene la aplicación y considerar si el uso de la versión web te resulta más seguro para temas sensibles.

¿Ya habías notado comportamientos extraños en las apps de escritorio de IA? ¡Nos vemos en la próxima!

![Imagen 1]({{ base.url }}/assets/news/2026-12-31-claude-desktop-enviaba-t-tulos-de-chats-en-texto-plano-a-un-tracker-externo-anthropic/zyXAyc2V5GoqBmRjfWRAxk-1920-80.webp)
