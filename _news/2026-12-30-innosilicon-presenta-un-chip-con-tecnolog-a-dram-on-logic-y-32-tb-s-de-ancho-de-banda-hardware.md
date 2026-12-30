---
layout: post
title: "Innosilicon presenta un chip con tecnología DRAM-on-Logic y 32 TB/s de ancho de banda • Hardware"
date:   2026-12-30 13:20:00 -0300
categories: [hardware, sistemas]
tags: innosilicon, dram, hbm4, semiconductor, memoria, tecnologia, china
folder: "assets/news/2026-12-30-innosilicon-presenta-un-chip-con-tecnolog-a-dram-on-logic-y-32-tb-s-de-ancho-de-banda-hardware"
image: assets/news/2026-12-30-innosilicon-presenta-un-chip-con-tecnolog-a-dram-on-logic-y-32-tb-s-de-ancho-de-banda-hardware/LLrbtJ3HRqtj2TP9eHXs3o-1920-80.webp
---

La empresa china ***Innosilicon*** sorprendió en el reciente *OIP Ecosystem Workshop* en Múnich al presentar lo que parece ser una de las primeras implementaciones comerciales de la tecnología ***DRAM-on-Logic (DoL)***. El procesador mostrado cuenta con un ancho de banda de memoria que alcanza los **32 TB/s**, una cifra astronómica que equivaldría al rendimiento de **16 pilas de memoria HBM4** operando a 8 GT/s.

Aunque la empresa aclaró que no se trata de una simple demostración tecnológica, sino de un producto real ya en fase de envío, mantuvieron bajo estricto secreto tanto el cliente final como la aplicación específica para la cual fue diseñado.

{% include galery.html folder=page.folder %}

# El desafío técnico de los 32 TB/s

Si la cifra de **32 TB/s** es correcta (y no un error de tipografía, ya que incluso 3.2 TB/s sería un rendimiento altísimo), nos enfrentamos a una arquitectura de memoria masiva. Para alcanzar tal velocidad, el diseño debe manejar interfaces de datos extremadamente anchas. 

Para que te des una idea de la magnitud:
- Si usaran dispositivos ***DRAM*** con una tasa de transferencia de **2 GT/s**, necesitarían una interfaz de memoria de **131.072 bits**.
- Incluso duplicando la velocidad a **4 GT/s**, la interfaz seguiría siendo de **65.536 bits**.

Lograr tal cantidad de conexiones entre los dies es posible gracias a las modernas tecnologías de ***hybrid bonding***, que permiten miles de conexiones en un interposer de silicio, aunque la configuración exacta (si es un subsistema ancho y lento, o estrecho y rápido) sigue siendo desconocida.

# ¿Qué es la tecnología *DRAM-on-Logic*?

La arquitectura ***DRAM-on-Logic*** consiste en apilar dispositivos de memoria directamente sobre el die de cómputo. Esto ofrece ventajas que van mucho más allá de solo aumentar el ancho de banda:

* **Menor latencia:** Según datos de la industria (como los compartidos por *GUC*), esta tecnología puede reducir la latencia de acceso a unos **30 ns**, comparado con los **200 ns** típicos de la ***HBM4***.
* **Eficiencia energética:** Se estima un consumo de apenas **0.5 pJ** por bit transferido, frente a los **3 pJ** de la ***HBM4***.
* **Optimización de espacio:** Al no necesitar los complejos ***PHYs*** de memoria de alta velocidad tradicionales, los diseñadores pueden usar ese espacio en el die para añadir más unidades de cómputo.

> ¡Ojo con la temperatura! Uno de los mayores riesgos es térmico. Al tener la memoria apilada sobre un procesador que consume mucha energía, el calor puede ser un problema crítico, ya que la ***DRAM*** es muy sensible a las altas temperaturas.

# Desafíos de fabricación y costos

No todo es color de rosa en este nuevo paradigma. Implementar ***DoL*** conlleva retos de ingeniería significativos:

1. **Procesos distintos:** Los dies de ***DRAM*** y los de lógica se fabrican con tecnologías de proceso muy diferentes. Lograr que los pads de conexión de ambos coincidan perfectamente es complejo y encarece la producción.
2. **Control de calidad:** Si un solo die de ***DRAM*** (que probablemente sea personalizado) resulta defectuoso, puede dejar inservible toda la unidad de procesamiento.
3. **Gestión térmica:** Mientras que el estándar ***JEDEC*** marca límites de **85°C** para ***DDR5*** y **95°C** para ***HBM4***, las soluciones de ***DoL*** deberán demostrar que pueden operar de forma estable en entornos de alto calor sin degradar los datos.

---

Si la cifra de ***Innosilicon*** se confirma, estamos ante un salto cualitativo en la arquitectura de procesadores para IA o supercomputación, donde el cuello de botella siempre ha sido la velocidad de la memoria. Habrá que seguir de cerca quién es ese cliente misterioso para entender el alcance real de este hardware.

¿Creés que el apilamiento directo de memoria es el futuro o el calor terminará limitando su adopción masiva? ¡Contanos qué te parece!

¡Gracias por leer! Nos vemos en la próxima noticia.