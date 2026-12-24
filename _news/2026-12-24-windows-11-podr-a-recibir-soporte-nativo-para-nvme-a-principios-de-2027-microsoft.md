---
layout: post
title: "Windows 11 podría recibir soporte nativo para NVMe a principios de 2027 • Microsoft"
date:   2026-12-24 15:16:34 -0300
categories: [noticias, sistemas]
tags: windows 11, nvme, ssd, microsoft, almacenamiento, rendimiento, driver, hardware
folder: "assets/news/2026-12-24-windows-11-podr-a-recibir-soporte-nativo-para-nvme-a-principios-de-2027-microsoft"
image: assets/news/2026-12-24-windows-11-podr-a-recibir-soporte-nativo-para-nvme-a-principios-de-2027-microsoft/3321x53LH5CciY0V.webp
---

Parece que la espera va a ser larga para quienes buscan exprimir al máximo sus unidades de estado sólido. Aunque el soporte nativo para ***NVMe*** ya comenzó a implementarse en ***Windows Server 2025***, su llegada a las versiones de consumo de ***Windows 11*** todavía no es inminente.

Según estimaciones recientes, la implementación de esta característica en el sistema operativo para usuarios finales podría verse concretada recién a principios de **2027**.

# El fin de la traducción a comandos SCSI

El problema técnico que Microsoft busca resolver es una deuda de hace más de una década. Durante los últimos 12 años, el sistema operativo ha estado convirtiendo los comandos de los discos ***NVMe*** en comandos ***SCSI*** para poder procesarlos. 

Este proceso de "traducción" no es gratuito: genera una latencia adicional y una sobrecarga de procesamiento que termina limitando las velocidades de lectura y escritura, especialmente en configuraciones de almacenamiento de alto rendimiento.

Con la llegada del soporte nativo, el driver ***nvmedisk.sys*** rediseñará todo el stack de procesamiento de ***I/O***. De acuerdo con las pruebas de la propia Microsoft, este cambio estructural podría entregar hasta un **78%** más de rendimiento en comparación con el método actual.

{% include galery.html folder=page.folder %}

# Estado del desarrollo y disponibilidad

La confirmación de que esta funcionalidad está en camino surgió de una presentación de Greg Garbern, ingeniero de almacenamiento en Microsoft, durante la conferencia *Future of Memory and Storage* (FMS). 

Si bien la hoja de ruta inicialmente apuntaba a los usuarios del canal *Canary* (con builds superiores a la **29500**), no se han registrado lanzamientos oficiales desde agosto. La demora se debería a que Microsoft priorizó la resolución de diversos problemas de estabilidad en las builds de consumo antes de introducir un cambio tan profundo en la gestión del almacenamiento.

> ¡Ojo! Si bien el salto de rendimiento parece masivo, su impacto real dependerá de qué tan cerca esté tu hardware de las especificaciones de última generación que el nuevo driver busca optimizar.

---

Si tenés un SSD de gama alta, es probable que sientas que tu hardware está trabajando con un "freno de mano" puesto hasta que llegue esta actualización. Por ahora, solo queda esperar a que el despliegue comience a filtrarse en los canales de prueba de ***Windows Insider***.

¿Sentís que el rendimiento de tu disco es el óptimo hoy en día o notás algún cuello de botella? ¡Contanos!

¡Gracias por leer! Nos vemos en la próxima noticia.