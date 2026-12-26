---
layout: post
title: "Modelo de razonamiento de 26B comprimido en solo 4.8GB • Inteligencia Artificial"
date:   2026-12-26 14:00:00 -0300
categories: [noticias, inteligencia-artificial]
tags: neutrino-2, fermion research, llm, machine learning, macbook air, nvidia, rtx, inteligencia artificial, ai, hardware
image: assets/news/2026-12-26-modelo-de-razonamiento-de-26b-comprimido-en-solo-4-8gb-inteligencia-artificial/W56GEgM7rNEJuGFghffLiX-1920-80.webp
---

La startup de IA ***Fermion Research*** acaba de lanzar ***Neutrino-2***, un modelo de razonamiento con 26.4 mil millones de parámetros que logra algo sorprendente: ocupar apenas **4.8GB**. Esta compresión extrema permite que el modelo corra de forma local en hardware doméstico, como una ***MacBook Air*** sin ventilador con 16GB de RAM o tarjetas gráficas ***Nvidia*** con **8GB** de VRAM.

Aunque las métricas de velocidad son impresionantes, los primeros usuarios están reportando algunos problemas técnicos, específicamente bucles de repetición infinitos durante la generación de texto.

# Un salto en la eficiencia de modelos locales

***Neutrino-2*** no es un modelo creado desde cero, sino una versión altamente comprimida de ***Inkling 2 Mini*** (lanzado el mes pasado por ***Thinking Machines Lab***). Mientras que la versión base comprimida del modelo original requiere unos **19.5GB** de espacio y se recomienda tener **32GB** de memoria, ***Neutrino-2*** reduce ese tamaño a una cuarta parte.

Para lograr este tamaño, la startup aplicó técnicas de reducción de precisión. Si bien los modelos estándar suelen usar **16 bits** por parámetro, en este caso la media debe rondar los **1.5 bits**.

## Rendimiento y precisión
En las pruebas de la propia startup, el modelo mantiene un **98.8%** de la precisión del original en la mayoría de las tareas. Sin embargo, hay detalles importantes a tener en cuenta:

*   **Fortalezas:** El rendimiento en matemáticas y programación se mantiene sólido.
*   **Debilidades:** Se observa una caída en pruebas de ciencia de nivel de posgrado (*GPQA-Diamond*), bajando del **85.6%** al **78.8%**. Los hechos y datos específicos siguen siendo el talón de Aquiles de los modelos pequeños.
*   **Velocidad:** En una ***MacBook Air M5***, el modelo alcanza los **102 tokens por segundo** (usando un modelo de asistencia o "*drafter*" de **131MB**). Sin este asistente, la velocidad baja a unos **44.4 tokens por segundo**, lo cual sigue siendo muy fluido para un chat normal.

> ¡Ojo! Si vas a usarlo en una placa ***Nvidia*** de **8GB**, vas a estar limitado a un contexto de **32K** tokens. Para proyectos más largos o prompts masivos, vas a necesitar más VRAM.

# El problema de los "bucles infinitos"

A pesar de la velocidad, la experiencia de usuario no es perfecta. Mientras que en las pruebas controladas de ***Fermion*** no hubo repeticiones, en comunidades como ***Reddit*** o ***Hugging Face***, los usuarios reportan que el modelo se queda "trabado" repitiendo la misma instrucción o comando una y otra vez.

Es posible que este comportamiento sea una herencia del modelo padre, ***Inkling 2 Mini***, que ya presentaba dificultades para salir de bucles de razonamiento al depurar código. La buena noticia es que ***Fermion*** ya lanzó actualizaciones para intentar mitigar este problema.

# Especificaciones de rendimiento según el hardware

La velocidad de respuesta varía drásticamente según el dispositivo. Acá te dejamos un resumen de lo reportado por distintos testers:

| Dispositivo | Velocidad (Tokens/s) | Observaciones |
| :--- | :--- | :--- |
| ***M5 MacBook Air*** (16GB) | **102.1** | Salida estructurada (JSON, tablas) |
| ***M4 Pro MacBook Pro*** (24GB) | **48.6** | - |
| ***M3 MacBook Pro*** | **56** | - |
| ***GeForce RTX 4070*** | **75** | Usuario de Reddit |
| ***GeForce RTX 3080*** (12GB) | **70** | Usuario de Reddit |
| ***Radeon 8060S*** | **93 - 102** | Puerto no oficial (AMD) |
| ***M1 Pro Mac*** | **15** | - |

# Licencia y disponibilidad

Si te interesa probarlo, tené en cuenta que el uso de la licencia tiene sus vueltas. Es **gratis para uso personal, investigación y educación**. No obstante, si sos una empresa, podés evaluarlo gratis por **30 días**, pero para uso comercial deberías registrarte y cumplir con el requisito de tener menos de **1 millón de dólares** en ingresos y financiamiento.

A diferencia de su base (*Inkling 2 Mini*), que es ***Apache 2.0*** y compatible con herramientas como ***llama.cpp***, ***Neutrino-2*** corre oficialmente solo a través del software propietario de ***Fermion*** con un núcleo de código precompilado.

---

La capacidad de meter modelos de razonamiento potentes en hardware tan limitado como una ***MacBook Air*** es un avance enorme para la privacidad y la computación local. Si logran solucionar el tema de los bucles de repetición, esto podría cambiar la forma en que usamos la IA en el día a día sin depender de la nube.

¿Ya probaste correr modelos de lenguaje localmente o preferís la potencia de la nube? ¡Contanos en los comentarios!

¡Gracias por leer! Nos vemos en la próxima noticia.

![Imagen 1]({{ base.url }}/assets/news/2026-12-26-modelo-de-razonamiento-de-26b-comprimido-en-solo-4-8gb-inteligencia-artificial/W56GEgM7rNEJuGFghffLiX-1920-80.webp)
