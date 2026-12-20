---
layout: post
title:  "Recuperan 50 TB de archivos históricos tras quiebra de proveedor cloud • Nine PBS"
date:   2026-12-19 09:40:00 -0300
categories: [noticias, sistemas]
tags: cloud storage, backup, recuperacion de datos, iron mountain, pbs, almacenamiento
image: assets/news/2026-12-19-recuperan-50-tb-de-archivos-hist-ricos-tras-quiebra-de-proveedor-cloud-nine-pbs/WVMd7mn5YGPzvTTh9MpPa7-1920-80.webp
---

Nine PBS, la emisora de televisión pública de St. Louis, logró recuperar **50 terabytes** de material audiovisual histórico después de una prolongada batalla legal contra la empresa de gestión de información ***Iron Mountain***. El acceso a los datos, que abarcan **70 años** de historia de la ciudad, se perdió a principios de año cuando su proveedor de almacenamiento en la nube, ***Open Source Storage (OSS)***, dejó de operar.

![cover]({{ base.url }}/assets/news/2026-12-19-recuperan-50-tb-de-archivos-hist-ricos-tras-quiebra-de-proveedor-cloud-nine-pbs/WVMd7mn5YGPzvTTh9MpPa7-1920-80.webp)

# El fallo del esquema de almacenamiento con *Open Source Storage*

Desde 2019, Nine PBS utilizaba los servicios de ***OSS*** bajo un contrato de renovación anual. El esquema técnico consistía en un servidor local con una capacidad de aproximadamente **100 TB**; a medida que este se llenaba, los archivos menos utilizados se migraban automáticamente hacia la nube de ***OSS***.

El problema surgió en marzo, cuando el contrato expiró. Aunque la emisora tenía un plazo de **30 días** para retirar su información, ***OSS*** cortó el acceso y desapareció. Más tarde se descubrió que el proveedor había dejado de operar y presentaba irregularidades administrativas ante la Secretaría de Estado de Colorado.

# El conflicto legal con *Iron Mountain*

La situación se complicó porque el hardware de ***OSS*** estaba físicamente alojado en un centro de datos de ***Iron Mountain*** en Denver. A pesar de que la estación demandó para recuperar sus archivos, ***Iron Mountain*** se negó inicialmente a entregar los datos, argumentando que ellos eran solo el "locador" del espacio y que el hardware pertenecía a sus clientes, no a ellos.

Tras una nueva demanda presentada en julio, un juez ordenó a la empresa cooperar en agosto, aunque bajo condiciones estrictas:

- Nine PBS debía contratar a un tercero para realizar la extracción de los datos.
- Se debía garantizar que no se accediera a información de otros clientes de ***OSS***.
- La emisora debía cubrir a ***Iron Mountain*** legalmente en caso de que se corrompieran datos de terceros durante el proceso.

Además, la estación fue obligada a pagar las tarifas de almacenamiento adeudadas a ***Iron Mountain*** que ***OSS*** había dejado sin cancelar.

# Lecciones sobre el backup y la regla 3-2-1

La recuperación incluyó más de **11.000 archivos**, entre ellos coberturas de eventos críticos como la Gran Inundación de 1993. Si bien los datos están a salvo, el caso deja en evidencia un error común en la gestión de IT: confundir el almacenamiento en la nube con un respaldo.

> ¡Ojo! Una copia en la nube por sí sola no es un backup. Si el proveedor desaparece o el acceso es revocado, la información queda inaccesible.

Para evitar estos puntos únicos de falla, en el rubro se recomienda seguir la **regla 3-2-1**: mantener **tres** copias de los datos, en **dos** tipos de soportes diferentes y **una** de ellas fuera de la ubicación física (*off-site*). En este caso, una solución de ***NAS*** local complementaria podría haber evitado meses de litigios judiciales.

---

Este caso es un recordatorio pragmático de que, sin importar cuánta confianza tengas en un proveedor de servicios, el control físico o la redundancia independiente de los datos es lo único que garantiza la disponibilidad a largo plazo. Si tenés archivos críticos solo en un servicio cloud, fijate de armar un espejo local hoy mismo.

¡Gracias por leer! Nos vemos en la próxima noticia.