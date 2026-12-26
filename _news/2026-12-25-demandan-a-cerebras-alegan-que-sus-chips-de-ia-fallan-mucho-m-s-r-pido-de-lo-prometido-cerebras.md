---
layout: post
title: "Demandan a Cerebras: alegan que sus chips de IA fallan mucho más rápido de lo prometido"
date:   2026-12-25 12:30:00 -0300
categories: [noticias, sistemas, inteligencia artificial]
tags: cerebras, ia, hardware, lawsuit, cs-3, chips, semicondutores, tecnologia
image: assets/news/2026-12-25-demandan-a-cerebras-alegan-que-sus-chips-de-ia-fallan-mucho-m-s-r-pido-de-lo-prometido-cerebras/3iuLGs9QCCixcCXDEwQHMM-1920-80.webp
---

Una demanda colectiva presentada en una corte federal de California pone en duda la durabilidad de los procesadores de ***Cerebras***. Los demandantes alegan que el sistema ***CS-3***, comercializado como el procesador de IA más grande y rápido del mundo, tiene una vida útil significativamente menor a la que la empresa comunicó a sus inversores durante su salida a bolsa.

Mientras que ***Cerebras*** proyectaba una vida operativa de entre **3 y 5 años** para amortizar sus equipos, la demanda sostiene que el desgaste real es mucho más acelerado. Según estimaciones de firmas de investigación, la vida útil podría reducirse a un rango de entre **1,5 y 2,5 años**.

# El problema del tamaño y el estrés térmico

La arquitectura de ***Cerebras*** es única: en lugar de cortar varios chips de una oblea de silicio, utilizan la oblea entera como un único procesador masivo que cuenta con hasta **900.000 núcleos**. Si bien esto ofrece un rendimiento bruto impresionante, conlleva desafíos físicos extremos.

El núcleo del conflicto técnico radica en la expansión térmica. Al calentarse, el silicio y la placa de circuito impreso se expanden a ritmos diferentes. En un componente de este tamaño, esa diferencia de expansión puede provocar que el chip se doble o incluso se agriete.

## "Operaciones fantasma" para evitar daños
La demanda incluye una acusación bastante seria: para evitar que el chip se enfríe de forma desigual y se fracture, ***Cerebras*** ejecutaría constantemente "operaciones dummy" (tareas de relleno sin utilidad real). 

> Esto explicaría por qué el sistema consume una cantidad de energía desproporcionada incluso cuando no está procesando tareas reales.

De confirmarse esto, el consumo de energía se mantendría cerca de los niveles máximos de forma permanente, lo que aceleraría el desgaste del hardware.

![Bar chart of idle power as a share of rated power: Cerebras CS-3 80%, SambaNova SN-30 40%, Intel Gaudi 1 30%, Nvidia A100 and H100 20%, AMD MI300 20%]({{ base.url }}/assets/news/2026-12-25-demandan-a-cerebras-alegan-que-sus-chips-de-ia-fallan-mucho-m-s-r-pido-de-lo-prometido-cerebras/3iuLGs9QCCixcCXDEwQHMM-1920-80.webp)

# Consumo de energía y comparativas de mercado

Un estudio realizado de forma independiente por investigadores de ***Harvard*** y ***Meta*** respaldó la sospecha sobre el consumo de energía. Los datos muestran una diferencia notable entre la tecnología de ***Cerebras*** y la de sus competidores:

| Sistema / GPU | Consumo en reposo (idle) |
| :--- | :--- |
| ***Cerebras CS-3*** | **80%** de su potencia nominal |
| ***SambaNova SN-30*** | **40%** |
| ***Intel Gaudi 1*** | **30%** |
| ***Nvidia A100 / H100*** | **20%** |
| ***AMD MI300*** | **20%** |

Es importante notar que, en el caso de ***Nvidia*** y ***AMD***, los datos se refieren a la GPU, mientras que en el ***CS-3*** el porcentaje incluye todo el sistema. Sin embargo, la brecha es lo suficientemente amplia como para alimentar las teorías sobre el uso de procesos de mantenimiento térmico constantes.

# Controversias sobre materiales y defensa de la empresa

La demanda también cuestiona el uso de materiales "únicos" para la interfaz entre el silicio y la placa, que supuestamente permiten la flexibilidad necesaria ante la expansión térmica. Los demandantes afirman que ***Cerebras*** utiliza componentes estándar de terceros (específicamente el ***PariPoser*** de ***Paricon Technologies***), mientras que el CEO de la compañía, ***Andrew Feldman***, ha negado haber enviado sistemas que utilicen dicho conector en sus modelos actuales.

Por su parte, ***Cerebras*** sostiene que sus estimaciones de vida útil son correctas y que menos del **0,5%** de sus chips ***CS-3*** han sido retirados de servicio desde su lanzamiento en 2024.

---

Si las acusaciones de la demanda prosperan, esto podría cambiar la percepción de la viabilidad económica de los procesadores de escala de oblea (*wafer-scale*) en los centros de datos. Para los administradores de sistemas e inversores, la letra chica del desgaste físico es tan importante como los teraflops teóricos.

¿Creés que el rendimiento extremo justifica un hardware con una vida útil más corta? ¡Contanos qué te parece! Nos vemos en la próxima.

![Imagen 2]({{ base.url }}/assets/news/2026-12-25-demandan-a-cerebras-alegan-que-sus-chips-de-ia-fallan-mucho-m-s-r-pido-de-lo-prometido-cerebras/TYHar4cKk6op3UJSMcj3Qn-1920-80.webp)
