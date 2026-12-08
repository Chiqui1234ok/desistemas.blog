---
layout: post
title: "Lanzada la versión preview de DST Bench 1.0: un analizador de almacenamiento en tiempo real"
description: "El desarrollador español DBD presenta DST Bench 1.0, una herramienta avanzada para medir el rendimiento de unidades de almacenamiento."
image: assets/news/2026-12-07-lanzada-la-versi-n-preview-de-dst-bench-1-0-un-analizador-de-almacenamiento-en-tiempo-real/D4v7sZQA61F1sLHE.webp
date: 2026-12-07 17:49:14 -0300
categories: [hardware]
tags: dst bench, benchmark, almacenamiento, nvme, windows, rendimiento
---

El desarrollador español DBD ha lanzado la vista previa pública de [DST Bench 1.0](https://www.dstbench.com/dst/download/), una herramienta para Windows diseñada para realizar pruebas de rendimiento (benchmarking) en dispositivos de almacenamiento y monitorear su actividad en tiempo real. El software permite medir el ancho de banda, la latencia y los IOPS, ofreciendo gráficos en vivo de lectura y escritura tanto para el sistema completo como para unidades individuales.

![Interfaz de DST Bench 1.0]({{ base.url }}/assets/news/2026-12-07-lanzada-la-versi-n-preview-de-dst-bench-1-0-un-analizador-de-almacenamiento-en-tiempo-real/D4v7sZQA61F1sLHE.webp)

Según Alejandro Martín, el creador del proyecto, el motor desarrollado en lenguaje C se comunica con las unidades a bajo nivel. Además, ofrece la opción de omitir el búfer de RAM del disco y el caché de Windows para obtener mediciones más precisas. La compatibilidad es sumamente amplia, cubriendo desde unidades NVMe y de memoria de clase de almacenamiento (SCM) hasta unidades de cinta de respaldo, unidades ZIP, disquetes antiguos e incluso cartuchos de consolas.

## Gestión de datos y escenarios de prueba

Los resultados se envían de forma anónima a una base de datos pública o mediante una cuenta de correo electrónico. DBD ha indicado que no se guardan registros de direcciones IP para los usuarios anónimos. Las pruebas están diseñadas para diversos escenarios, tales como gaming, trabajo de oficina, edición de video, bases de datos y configuraciones RAID, permitiendo a los usuarios guardar y compartir sus resultados.

## Requisitos y disponibilidad

La aplicación tiene un tamaño aproximado de 13 MB y funciona de forma nativa en Windows 10 y 11, mientras que para Windows Vista y 7 se requiere el entorno de ejecución .NET Framework 4.6. La versión preview es gratuita para uso no comercial, presentándose como una herramienta útil para aquellos usuarios que busquen verificar el comportamiento real de sus unidades bajo cargas de trabajo específicas, más allá de las cifras secuenciales de fábrica.