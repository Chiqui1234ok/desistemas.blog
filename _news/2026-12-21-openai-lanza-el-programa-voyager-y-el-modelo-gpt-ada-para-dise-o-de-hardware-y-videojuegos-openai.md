---
layout: post
title: "OpenAI lanza el programa Voyager y el modelo GPT-Ada para diseño de hardware y videojuegos • OpenAI"
date:   2026-12-21 20:00:00 -0300
categories: [noticias, inteligencia-artificial, sistemas]
tags: openai, gpt-ada, voyager, hardware, chip design, game development, amd, epic games, riscv, tecnología
image: assets/news/2026-12-21-openai-lanza-el-programa-voyager-y-el-modelo-gpt-ada-para-dise-o-de-hardware-y-videojuegos-openai/tg3zsRRq9zFK6XjJo5zU6g-1920-80.webp
---

OpenAI presentó oficialmente su nuevo programa ***Voyager***, una iniciativa diseñada para dar acceso a capacidades de IA de vanguardia a socios seleccionados. El núcleo de este lanzamiento es el modelo ***GPT-Ada***, una herramienta con un alcance técnico inusual que no solo se limita al procesamiento de lenguaje, sino que está capacitada para tareas críticas como el diseño de chips, la optimización de kernels, la robótica y el desarrollo de videojuegos de alta complejidad.

Empresas de la talla de ***AMD***, ***Epic Games***, ***Shopify*** y ***Diode Computers*** ya forman parte de los primeros partners que están utilizando estas nuevas capacidades.

![cover]({{ base.url }}/assets/news/2026-12-21-openai-lanza-el-programa-voyager-y-el-modelo-gpt-ada-para-dise-o-de-hardware-y-videojuegos-openai/tg3zsRRq9zFK6XjJo5zU6g-1920-80.webp)

# Diseño de hardware: de especificaciones escritas a código RTL

Uno de los puntos más disruptivos de la presentación fue la demostración de ***GPT-Ada*** diseñando un núcleo de CPU ***RISC-V*** de 64 bits desde cero. A diferencia de otras herramientas que solo asisten al diseñador, el modelo recibió una especificación técnica escrita y fue capaz de diseñar la microarquitectura y escribir el código ***RTL*** correspondiente.

Tras validar el diseño mediante un flujo de trabajo ***EDA*** estándar y utilizar el simulador de referencia ***Spike***, los resultados fueron contundentes:

*   **Rendimiento:** El **90%** de los diseños creados por el modelo superaron a un núcleo de referencia de 64 bits.
*   **Eficiencia:** Los diseños cumplieron con criterios estrictos de área de chip limitada y reglas de almacenamiento de datos.
*   **Impacto económico:** Según benchmarks de ***SemiAnalysis***, el uso de ***GPT-Ada*** podría reducir facturas de hardware de **100 millones de dólares** a tan solo **28 millones de dólares** para el mismo tráfico, dependiendo de la velocidad de generación.

> ¡Ojo! Aunque los resultados son impresionantes, todavía se trata de un programa para socios seleccionados. La disponibilidad para el público general o para desarrolladores independientes todavía no tiene una fecha confirmada, aunque OpenAI indicó que planea llevar estas capacidades a sus modelos masivos en el futuro.

# La nueva frontera en el desarrollo de videojuegos

Más allá del silicio, OpenAI puso un foco especial en la creación de entornos 3D. El modelo ***GPT-Ada*** tiene la capacidad de transformar arte conceptual 2D en modelos 3D, generar animaciones y crear efectos visuales complejos.

Para demostrarlo, la compañía desarrolló dos proyectos en apenas dos semanas:

1.  ***Bite Size Town***: Un juego construido íntegramente en ***Unreal Engine*** donde controlás a una engrapadora que crece al "morder" objetos.
2.  ***Critterz***: Un juego basado en una próxima película animada, construido a partir de su concepto artístico y metraje original. Este ya se puede descargar para ***Windows*** y ***Mac***.

Si bien la promesa de crear un juego completo en semanas suena ambiciosa, en la práctica lo más probable es que estas herramientas funcionen como aceleradores dentro de un pipeline de producción real, ayudando a los artistas y programadores a iterar más rápido en lugar de reemplazar la creatividad humana por completo.

# Robótica y otras aplicaciones técnicas

La versatilidad de ***GPT-Ada*** (nombrado en honor a ***Ada Lovelace***) se extendió a otros campos técnicos durante la demostración:

*   **Robótica:** Se mostró al modelo pilotando sistemas robóticos, como un robot operando una impresora 3D ***Creality H2D*** o aprendiendo a tocar el piano.
*   **Ingeniería mecánica:** El modelo diseñó desde cero el chasis de una laptop, calculando el espacio necesario para los componentes.
*   **Software de bajo nivel:** También demostró su capacidad para diseñar un motor de ***JavaScript*** utilizando el lenguaje ***Rust***.

---

La llegada de ***Voyager*** marca un cambio de paradigma: la IA ya no es solo un chat o un generador de imágenes, sino una herramienta de ingeniería capaz de entender la arquitectura de un procesador o la física de un motor de juegos. Si estas capacidades llegan pronto al ecosistema de código abierto o a los modelos comerciales estándar, el ritmo de innovación en hardware y software podría acelerarse de forma exponencial.

¿Creés que la IA llegará a reemplazar por completo a los arquitectos de hardware en el futuro cercano? ¡Contanos qué te parece!

¡Gracias por leer! Nos vemos en la próxima noticia.