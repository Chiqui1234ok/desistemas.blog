---
layout: post
title: "Primeros benchmarks de *Geekbench 6*: Intel Nova Lake-S vs Arrow Lake-S y AMD Zen 6 • Intel"
date:   2026-12-24 01:54:51 -0300
categories: [hardware, noticias, analisis]
tags: intel, amd, nova lake, zen 6, arrow lake, geekbench, benchmark, cpu, procesadores
folder: "assets/news/2026-12-24-primeros-benchmarks-de-geekbench-6-intel-nova-lake-s-vs-arrow-lake-s-y-amd-zen-6-intel"
image: assets/news/2026-12-24-primeros-benchmarks-de-geekbench-6-intel-nova-lake-s-vs-arrow-lake-s-y-amd-zen-6-intel/SxufXoEBivAmRCrL.webp
---

Los primeros resultados de ***Geekbench 6*** están empezando a dar pistas sobre lo que podemos esperar de la arquitectura ***Nova Lake-S*** de ***Intel***. Según las filtraciones de rendimiento, la nueva generación busca superar a la actual ***Arrow Lake-S***, aunque la ventaja en tareas de multinúcleo no parece ser tan abismal como se esperaba. Además, ya se empiezan a trazar comparativas preliminares contra la futura arquitectura ***Zen 6*** de ***AMD***.

# Rendimiento de *Intel Nova Lake-S* frente a *Arrow Lake-S*

Un ejemplar del ***Core Ultra 9 4950K*** (perteneciente a la familia ***Nova Lake***) registró puntajes de **3.695** en single-core y **23.804** en multi-core en ***Geekbench 6***. 

Si comparamos estos datos con los resultados del ***Core Ultra 7 270K Plus*** (arquitectura ***Arrow Lake***) obtenidos en revisiones previas, la diferencia es la siguiente:

* **Single-core:** El 4950K lidera por un **12%**.
* **Multi-core:** La ventaja cae a apenas un **2%**.

> ¡Ojo con esto! Aunque el 4950K cuenta con **28 núcleos** frente a los **24** del 270K Plus, gran parte de esa diferencia se debe a los núcleos ***LPE*** (Low Power Efficiency), que probablemente no aporten mucho en tareas de alto rendimiento.

Si probás usar la herramienta ***Binary Optimization Tool (BOT)*** de ***Intel*** en el 270K Plus, los puntajes suben a **3.513** (single) y **24.233** (multi), lo que dejaría al modelo actual ligeramente por encima en rendimiento multinúcleo.

{% include galery.html folder=page.folder %}

# La competencia con *AMD Zen 6*

Aunque todavía faltan meses para ver un duelo real en escritorio —ya que se rumorea que la llegada de ***AMD Zen 6*** podría postergarse hasta el ***Computex 2027***—, los datos de ***Geekbench 6*** nos permiten hacer una aproximación.

Un procesador de 10 núcleos basado en ***Zen 6*** (identificado como *"Medusa Point"*) alcanzó los **3.407** puntos en single-core y **16.826** en multi-core. Bajo esta comparativa, el procesador de ***Intel*** se posiciona de la siguiente manera:

| Métrica | Ventaja Intel (vs Zen 6) |
| :--- | :--- |
| **Single-core** | **~8%** |
| **Multi-core** | **~41%** |

Es importante tomar estos números con cautela. Se menciona que ambos procesadores operan a una frecuencia de **5.4 GHz**, pero esa información no está confirmada, ya que el registro de *"Medusa Point"* podría tener un error en la velocidad de reloj reportada.

---

Si bien los números de ***Intel*** parecen sólidos, la competencia con ***AMD*** sigue siendo una incógnita hasta que veamos los chips finales en el mercado. Por ahora, parece que la pelea se va a centrar más en la eficiencia de la arquitectura que en la cantidad bruta de núcleos.

¿Qué te importa más al elegir un procesador: el rendimiento por núcleo o la potencia bruta en multinúcleo? ¡Contanos en los comentarios!