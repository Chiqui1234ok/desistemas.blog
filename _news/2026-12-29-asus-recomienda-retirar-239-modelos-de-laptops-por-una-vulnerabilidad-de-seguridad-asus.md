---
layout: post
title: "ASUS recomienda retirar 239 modelos de laptops por una vulnerabilidad de seguridad • ASUS"
date:   2026-12-29 23:04:11 -0300
categories: [seguridad, noticias]
tags: asus, laptop, vulnerabilidad, cve, seguridad, hardware, windows
folder: "assets/news/2026-12-29-asus-recomienda-retirar-239-modelos-de-laptops-por-una-vulnerabilidad-de-seguridad-asus"
image: assets/news/2026-12-29-asus-recomienda-retirar-239-modelos-de-laptops-por-una-vulnerabilidad-de-seguridad-asus/HHkk5EBdPIgyHLUM.webp
---

ASUS ha publicado un aviso que pone en aprietos a miles de usuarios: la compañía recomienda dejar de utilizar **239 modelos** de sus laptops más antiguos. El motivo es una vulnerabilidad de seguridad en un driver de touchpad que ya no recibe soporte y, lo que es peor, que no será parcheado.

# El fallo en el driver de *ASGCoInstaller*

El problema técnico está identificado como ***CVE-2026-137719*** y tiene una puntuación de severidad de **7.3** (Alta). La falla se encuentra en un componente llamado ***ASGCoInstaller***.

Según el reporte, este instalador extrae archivos desde una carpeta que permite la escritura incluso a cuentas de usuario básicas de ***Windows***. Esto significa que, si un atacante ya tiene acceso a una cuenta con pocos privilegios en tu laptop, podría colocar una librería maliciosa en esa ruta y lograr que se ejecute con permisos de sistema.

> ¡Ojo! Aunque el riesgo de escalada de privilegios es real, la ***CISA*** informó que, hasta el momento, no se han detectado casos de explotación activa de esta vulnerabilidad.

# Modelos afectados y el fin del soporte

La lista de equipos afectados es extensa y abarca diversas líneas de la marca. Entre los modelos mencionados se encuentran:

*   Serie ***Zenbook*** (como el ***Zenbook UX305***).
*   Serie ***ROG*** (incluyendo el ***G752*** y el ***GX700*** con refrigeración líquida).
*   Serie ***StudioBook*** (como el ***S W700***, lanzado en **2019**).

Resulta preocupante que algunos modelos, como el ***StudioBook S W700***, no sean tan antiguos y todavía cuenten con hardware muy capaz, como un procesador ***Core i7-8750H***, para tareas cotidianas. Sin embargo, como el driver ha alcanzado su fin de vida útil (*end of life*), no habrá actualizaciones de seguridad para corregir este error.

{% include galery.html folder=page.folder %}

## Cómo verificar si tu equipo está en riesgo

Si no estás seguro de si tu laptop es uno de los modelos afectados, podés seguir estos pasos:

1.  Presioná la tecla `Windows + R`, escribí ***msinfo32*** y dale a Enter.
2.  Buscá el apartado que dice **"Modelo del sistema"** (*System Model*).
3.  Compará ese nombre con la lista oficial de ***CVE*** proporcionada por la compañía en su [página de soporte](https://www.asus.com/support/faq/1057861/).

ASUS ofrece una pequeña herramienta para eliminar los archivos que representan un riesgo, pero seamos realistas: es apenas un parche temporal para mitigar el síntoma, no una solución definitiva al problema de fondo.

---

Si tenés uno de estos equipos, lo ideal sería empezar a planificar un recambio, especialmente si usás la máquina para tareas que requieran un nivel de seguridad alto. Quedarse con hardware que ya no recibe parches de seguridad es jugar a la ruleta rusa con tus datos.

¿Tenés alguna laptop ASUS de hace unos años? Fijate si está en la lista y contanos si pensás seguir usándola.

¡Gracias por leer! Nos vemos en la próxima noticia.