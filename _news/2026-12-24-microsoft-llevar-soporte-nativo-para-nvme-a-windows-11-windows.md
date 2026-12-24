---
layout: post
title: "Microsoft llevará soporte nativo para NVMe a Windows 11 • Windows"
date:   2026-12-24 16:43:48 -0300
categories: [noticias, sistemas, hardware]
tags: windows 11, nvme, ssd, microsoft, rendimiento, almacenamiento, hardware, drivers
image: assets/news/2026-12-24-microsoft-llevar-soporte-nativo-para-nvme-a-windows-11-windows/gcvqJobK3ytR69aF9RYcmQ-1920-80.webp
---

Microsoft finalmente está trabajando para integrar un driver nativo de ***NVMe*** en ***Windows 11***, una actualización que promete mejorar drásticamente el rendimiento de los ***SSD*** y reducir la carga sobre la CPU. La novedad ya se está probando en las builds más recientes del canal *Canary* para usuarios ***Windows Insider***.

Hasta ahora, el sistema operativo utilizaba un puente de software para traducir las solicitudes ***NVMe*** en bloques ***SCSI***. Este proceso no solo limitaba las capacidades de colas múltiples de los controladores modernos, sino que también generaba un uso innecesario de recursos del procesador.

# El fin de la emulación SCSI

La llegada de un driver nativo elimina la necesidad de esa traducción intermedia. Según pruebas realizadas por *StorageReview*, el impacto en el rendimiento es notable, especialmente en tareas de lectura aleatoria.

A continuación, te mostramos una comparativa de los resultados obtenidos entre el driver no nativo y el nuevo driver nativo:

| Métrica | Driver No Nativo | Driver Nativo | Mejora |
| :--- | :--- | :--- | :--- |
| **4K Random Read (GiB/s)** | 6.1 | 10.058 | **+64.89%** |
| **64K Random Read (GiB/s)** | 74.291 | 91.165 | **+22.71%** |
| **64K Sequential Read (GiB/s)** | 35.596 | 35.623 | **+0.08%** |
| **128K Sequential Read (GiB/s)** | 86.791 | 92.562 | **+6.65%** |
| **64K Sequential Write (GiB/s)** | 44.67 | 50.087 | **+12.13%** |
| **128K Sequential Write (GiB/s)** | 50.477 | 50.079 | **-0.79%** |

> ¡Ojo! Aunque los datos de lectura aleatoria saltan muchísimo, en escrituras secuenciales grandes el impacto es casi nulo o incluso ligeramente negativo, lo que demuestra que el beneficio real está en la latencia y la gestión de IOPS.

# Mejoras en la gestión de memoria y caché SLC

No es solo el driver de ***NVMe***. Greg Garbern, gerente de ingeniería de software en ***Microsoft***, adelantó que también están trabajando para que ***Windows*** sea más "consciente" del caché ***SLC*** dinámico de los ***SSD***.

El objetivo es mejorar la comunicación mediante comandos ***TRIM*** más eficientes y el uso de ***Dataset Management (DSM) hints***. Estas son etiquetas de metadatos definidas en la especificación ***NVMe*** que, si el firmware del controlador las aprovecha, podrían:
- Mejorar la respuesta general del sistema.
- Aumentar el rendimiento de escritura.
- Extender la vida útil (endurance) del ***SSD*** al reducir la amplificación de escritura durante el *garbage collection*.

![cover]({{ base.url }}/assets/news/2026-12-24-microsoft-llevar-soporte-nativo-para-nvme-a-windows-11-windows/gcvqJobK3ytR69aF9RYcmQ-1920-80.webp)

# Disponibilidad y contexto

Si sos parte del programa ***Windows Insider***, fijate si ya tenés disponible la build **29500** o superior en el canal ***Canary***. Aunque Microsoft mencionó que el despliegue era para este año, el ritmo de las actualizaciones sugiere que la implementación final en la versión estable de ***Windows 11*** podría demorar un poco más.

Es interesante notar que esto viene después de que muchos usuarios intentaran "hackear" el soporte nativo usando drivers de ***Windows Server 2025***, algo que ***Microsoft*** bloqueó mediante parches de registro en su momento. Ahora, la empresa lo trae de forma oficial y bajo estándares de la especificación ***NVMe 2.0***.

---

Después de más de 15 años desde que se lanzó la primera especificación ***NVMe***, es un alivio que el sistema operativo principal finalmente deje de usar procesos de emulación antiguos. Si tenés un ***SSD*** de gama alta, vas a notar la diferencia en la fluidez general del sistema.

¿Ya probaste usar un disco ***NVMe*** en tu equipo? ¿Notaste alguna diferencia de rendimiento con versiones anteriores de ***Windows***?

¡Gracias por leer! Nos vemos en la próxima noticia.