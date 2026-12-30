---
layout: post
title: "El software de telemetría de Intel escribiría hasta 11.5 GB diarios en el SSD • Intel"
date:   2026-12-29 22:59:35 -0300
categories: [noticias, sistemas, hardware]
tags: intel, ssd, telemetría, almacenamiento, nand, esrv_svc.exe, hardware, rendimiento
image: assets/news/2026-12-29-el-software-de-telemetr-a-de-intel-escribir-a-hasta-11-5-gb-diarios-en-el-ssd-intel/iR8sTWAhCFrt4NNW.webp
---

Un reporte reciente de un usuario en ***Reddit*** ha puesto el foco sobre el ***Computing Improvement Program (CIP)*** de ***Intel***, una herramienta de telemetría opcional que parece estar causando un desgaste innecesario en las unidades de almacenamiento. Según la información compartida, este servicio estaría escribiendo una cantidad excesiva de datos en el ***SSD***, lo que podría reducir la vida útil de las memorias ***NAND Flash***.

# El problema del exceso de escritura

El usuario ***u/R8Z3RX*** reportó que el proceso ***esrv_svc.exe***, encargado del servicio de telemetría, escribió aproximadamente **11.5 GB** de datos en tan solo **24 horas**. Lo más preocupante de este hallazgo es que esos datos se volcaron en un archivo de apenas **96.9 MB**, lo que significa que el sistema sobrescribió el mismo archivo más de **82 veces** durante el día.

Para quienes trabajan con almacenamiento de alto rendimiento o unidades con capacidad de escritura limitada, este comportamiento es una señal de alerta, ya que las escrituras constantes y repetitivas aceleran el agotamiento de los ciclos de vida del disco.

# ¿Qué es el programa CIP?

El ***Computing Improvement Program*** es una herramienta opcional que ***Intel*** ofrece para que los usuarios envíen datos voluntariamente sobre el rendimiento de su sistema en diversas aplicaciones. El objetivo declarado por la compañía es utilizar esta información para mejorar futuros productos y corregir errores en los ***drivers***.

Si un controlador no funciona como debería, el ***CIP*** registra la telemetría y la envía a los laboratorios de ***Intel*** para identificar la causa raíz. Si bien es un proceso útil para el desarrollo de software, la magnitud de la escritura reportada parece desproporcionada para una tarea de recolección de datos de este tipo.

> ¡Ojo! Este programa suele ofrecerse como una opción de instalación junto con el ***Intel Driver & Support Assistant***. Si no recordás haberlo instalado, es muy probable que esté corriendo en segundo plano.

# Cómo verificar el impacto en tu sistema

Si querés saber si este servicio está afectando tu hardware, podés seguir estos pasos desde el ***Administrador de tareas*** de ***Windows***:

1. Abrí el ***Administrador de tareas***.
2. Andá a la pestaña ***Detalles***.
3. Hacé clic derecho en cualquier encabezado de columna y seleccioná **"Seleccionar columnas"**.
4. Buscá y marcá la opción ***"Bytes de escritura de E/S"*** (I/O write bytes).
5. Buscá el proceso ***esrv_svc.exe*** y fijate en el contador de bytes desde que inició el programa.

![Captura de pantalla del reporte de escritura]({{ base.url }}/assets/news/2026-12-29-el-software-de-telemetr-a-de-intel-escribir-a-hasta-11-5-gb-diarios-en-el-ssd-intel/iR8sTWAhCFrt4NNW.webp)

---

Si detectás que los valores son anormalmente altos, lo más recomendable es desinstalar el componente de telemetría si no considerás indispensable colaborar con los datos de rendimiento de ***Intel***. Por ahora, no hay una respuesta oficial de la marca sobre este comportamiento errático.

¿Te fijaste alguna vez cuántos datos escribe un proceso de segundo plano en tu disco? ¡Contanos en los comentarios!

¡Gracias por leer! Nos vemos en la próxima noticia.