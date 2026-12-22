---
layout: post
title: "Phison integra criptografía post-cuántica en sus controladores SSD • Phison"
date:   2026-12-22 14:40:00 -0300
categories: [noticias, hardware, seguridad]
tags: phison, ssd, pcie 5.0, pcie 6.0, criptografía, post-quantum, seguridad, hardware, almacenamiento
image: assets/news/2026-12-22-phison-integra-criptograf-a-post-cu-ntica-en-sus-controladores-ssd-phison/ZYF2Gt5WfvgaL7Y85G3dUS-1920-80.webp
---

La empresa ***Phison*** anunció la integración de criptografía post-cuántica (***PQC***) en varios de sus controladores de SSD. La novedad alcanza tanto a sus controladores de consumo ***PCIe 5.0***, como los ***E28*** y ***E37T*** (que ya están en producción masiva), como a su próximo controlador empresarial ***X3*** para ***PCIe 6.0***, que vendrá con esta tecnología de fábrica.

El objetivo de implementar ***PQC*** es preparar el hardware para un futuro donde las computadoras cuánticas potentes puedan romper los métodos de cifrado actuales, como ***RSA*** y la criptografía de curva elíptica, que son la base de la seguridad digital hoy en día.

# El desafío de la computación cuántica

Actualmente, los controladores de SSD utilizan criptografía de clave pública principalmente para dos tareas: verificar la firma de cada actualización de ***firmware*** (para asegurar que solo corra código del fabricante) y demostrar la identidad del hardware ante el servidor host.

El problema es que un ordenador cuántico lo suficientemente potente podría romper estos sistemas en poco tiempo. Investigadores estiman que incluso una máquina con un millón de qubits ruidosos podría vulnerar una clave ***RSA*** de **2048 bits** en menos de una semana. Por eso, la industria está acelerando sus cronogramas para adoptar estándares más robustos.

> ¡Ojo! Aunque el almacenamiento de datos sigue usando ***AES*** (que es bastante resistente a ataques cuánticos), lo que realmente está en riesgo es la infraestructura de firmas y el intercambio de claves que gestiona el controlador.

# Detalles técnicos de los nuevos controladores

***Phison*** ha implementado algoritmos que cumplen con los estándares del ***NIST*** (Instituto Nacional de Estándares y Tecnología de EE. UU.), específicamente los modelos ***ML-KEM*** para el acuerdo de claves y ***ML-DSA*** para firmas digitales.

A continuación, un resumen de lo que ofrece cada controlador:

| Controlador | Interfaz | Soporte PQC | Validación NIST (hasta la fecha) |
| :--- | :--- | :--- | :--- |
| ***E28*** | ***PCIe 5.0 x4*** | ***LMS, ML-DSA-87, ML-KEM-1024*** | ***LMS, ML-DSA, ML-KEM*** |
| ***E37T*** (DRAM-less) | ***PCIe 5.0 x4*** | ***ML-DSA-87, ML-KEM-1024*** | ***ML-DSA*** |
| ***X3*** (Enterprise) | ***PCIe 6.0 x4*** | ***LMS, ML-DSA-87, ML-KEM-1024*** | Ninguna aún |

### Implementación en el mercado
El controlador ***E28*** ya se encuentra en unidades comerciales, como el ***Corsair MP700 Pro XT***. Sin embargo, es importante notar que, aunque el controlador soporte estas funciones, depende de que el fabricante del SSD implemente el ***firmware*** de auto-cifrado con ***PQC*** para que la protección sea efectiva.

Por otro lado, el controlador ***X3*** para el sector empresarial está diseñado para cumplir con la suite ***CNSA 2.0*** de la ***NSA***, orientada a sistemas de seguridad nacional. Se espera que las primeras muestras del ***X3*** salgan este trimestre, con una producción masiva prevista para mediados de **2027**.

---

La llegada de la criptografía post-cuántica a los controladores de consumo es un movimiento preventivo necesario. Si bien todavía no vemos computadoras cuánticas capaces de romper el cifrado actual en uso real, la arquitectura de los dispositivos suele quedar fija durante años, y es mucho más fácil (y barato) integrar esta seguridad en la fábrica que intentar parchearla después.

¿Te preocupa la seguridad de tus datos ante el avance de la computación cuántica o te parece un tema demasiado lejano? ¡Contanos en los comentarios!

¡Gracias por leer! Nos vemos en la próxima noticia.

![Imagen 1]({{ base.url }}/assets/news/2026-12-22-phison-integra-criptograf-a-post-cu-ntica-en-sus-controladores-ssd-phison/ZYF2Gt5WfvgaL7Y85G3dUS-1920-80.webp)
