---
layout: post
title:  "Guía de bifurcación de PCI-Express en ASRock Fatal1ty X99X Killer"
description: "Tomando al X99 de ASRock, se puede aprender a bifurcar cualquier motherboard X99. Aunque es una función oculta en la UEFI, si es soportada por los procesadores Intel."
date:   2026-12-26 23:42:00 -0300
categories: [hardware]
tags: pcie, bifurcation, bifurcacion, x99, asrock, x99x killer, nvme, setup_var.efi, uefi shell, hwinfo64, homelab
image: "/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/placa-bifurcadora-y-placa-nvme.webp"
---

## Preámbulo

Este artículo es un tutorial con tintes de story-telling. Se va a enseñar cómo activar la bifurcación PCI-E de la forma más general posible, para que el lector aprenda algunos fundamentos y pueda adaptar este trabajo específicamente a su placa base. **Absolutamente todos los motherboards con chipset X99 incluyen el módulo privativo de Intel (IntelRCSetup) que admite bifurcación, a pesar de que la interfaz de la BIOS UEFI no lo muestre**. En esta guía se enseña cómo habilitar la bifurcación del PCI-Express, cómo se puede saber el ID del conector en el que se debe trabajar y como alterar la variable del firmware que lo hace posible **sin necesidad de modificar la BIOS**. 

<video autoplay loop muted playsinline aria-label="Fusión Dragon Ball"><source src="{{ base.url }}/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/dbz-fusion.webm" type="video/webm"></video>

> Cada vez que le decía a un amigo "pude bifurcar! ahora tengo los dos NVME en un mismo slot, por fin!" no paraba de pensar en las fusiones de Dragon Ball 😂

## Plataforma de pruebas

- Intel Xeon 2699 V4 (Broadwell-EP) (40 líneas PCI-E 👉 Muy importante)
- ASRock X99X Killer Fatality (BIOS **P3.40**)
   - Sistema dual BIOS, conformado por 2 x Winbond 25Q128FVAIQ.
- Adaptador 4 x M.2 NVME 4M2-X16 REV:1.5 / JEYI iHyper-Pro
- [Windows 11 PE Sergei Strelec](https://sergeistrelec.name/winpe-10-8-sergei-strelec-english/288-winpe-11-10-sergei-strelec-x64-20260908-english-version.html) (SO que bootea desde un pendrive)

El tercer slot largo (**PCIE5**, x8 pero en formato x16) bifurcó sin problemas a **x4x4**, mientras que el segundo slot **x16** (**PCIE3**) mostró un bloqueo de *firmware* que impide dividirlo de forma útil a **x4x4x4x4**.

Para mayor entendimiento, en esta foto se ven los tres slots PCI-Express en formato X16. Este artículo **no hablará en ningún momento de los slots PCI-E x1, que son generación 2 y provienen del chipset**. El tutorial viene por la necesidad de lograr un mejor aprovechamiento de las líneas provenientes del procesador.

![Zócalos PCI-Express del motherboard]({{ base.url }}/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/x99x-killer-fatality-pcie-slots.webp)

## Interfaz gráfica de la BIOS UEFI

Para el caso de este motherboard ASRock, se intentó modificar el firmware para que aparezcan opciones de bifurcación con el programa **AMIBCP**, pero en la práctica esto **no surtió efecto alguno en la interfaz**. Esto es porque el diseño de ASRock está "por encima".

> Como la interfaz de ASRock es la que define qué opciones se muestran, cambiar la visibilidad de "Default" a "USER" en las opciones de bifurcación que muestra el software **AMIBCP** no surte ningún efecto en la BIOS UEFI. Las opciones seguirán ocultas.

En el caso de las placas base chinas que carecen de interfaces visuales personalizadas y se ven como una "BIOS legacy", casi todas poseen la pestaña **IntelRCSetup** y pueden bifurcar sin necesidad de editar nada (o modificando el firmware directamente). Ejemplo:

![Pestaña de opciones "IntelRCSetup" en motherboards Chinos]({{ base.url }}/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/intelrcsetup-en-placas-chinas.webp)

## ¿En qué consiste la bifurcación del PCI Express?

La idea de bifurcar es poder conectar varios dispositivos en un mismo slot físico, que generalmente se reparten 4 líneas cada uno.

Después de muchas pruebas, **concluí en que lo más limpio es editar el valor IntelRCSetup de la NVRAM**, una parte del chip que contiene la configuración de la BIOS UEFI. Esto deja el firmware de ASRock intacto, por ende **no es necesario realizar un flasheo con un programador**.

Para los curiosos, dejo ejemplos de los valores que contiene la NVRAM y que no están en la CMOS (a pesar de la creencia popular):

1) Estado de la virtualización

2) SR-IOV

3) Bifurcaciones del PCI-E

> Editar el firmware AMIBIOS del motherboard no fue una opción, porque luego de varios flasheos con el programador **CH341A** + **AMIBCP 5** + **AsProgrammer**, es evidente que AMIBCP está rompiendo el firmware a pesar de cambiar cosas de la BIOS (ej: sólo cambiar a x4x4 el PCIE5) que sí funcionaron después editando valores de la NVRAM. El resultado de editar la BIOS para bifurcar un slot, era perder dicho slot o colgar el boot (el display Dr. Debug mostraba el valor "91" y el POST no pasaba de ahí, en algunos casos).

### ¿Qué es un VarStore?

Es un grupo de configuraciones que se guardan en la NVRAM de los chips SPI (que contienen la UEFI). 

![Sistema dual bios de ASRock, conformado por dos chips SPI Winbond 25Q128FVIQ]({{ base.url }}/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/chips-spi-dual-bios.webp)

> En la foto de arriba se pueden ver los dos chips que almacenan la bios (BIOS A y BIOS B).

En este caso, el *VarStore* **IntelRCSetup** controla (pero no se limita a) la bifurcación de todos los PCI-Express ofrecidos por el procesador.

## Riesgos a tomar en cuenta si no seguís mi método

Si querés flashear una ROM personalizada por vos mismo en el chip SPI que almacena la BIOS y la NVRAM, se introduce el riesgo del propio programador USB "CH341A". Por ejemplo, el chip del ASRock mostrado en esta guía es el Winbond 25Q128FVAIQ. Esta memoria según datasheet soporta entre 2,7v y 3,6v. Bien, **el programador CH341A estaba suministrandole 5v estables, lo que podría quemar los chips** (yo tuve suerte).

Si bien en este tutorial no se va a usar para nada este programador (sólo necesitamos investigar el motherboard y un pendrive USB), dejo un video para arreglar este defecto tan importante (por si alguien lo requiere):

{% include youtube.html videoUrl="https://www.youtube.com/embed/3xqOMD6KDpY?si=hKW2JN5wknYpY0jQ" %}

## La placa bifurcadora 4M2-X16 (4 x M.2 NVME)

En este tutorial se utiliza un adaptador pasivo cuádruple **4M2-X16 REV:1.5** (clon OEM de la **JEYI iHyper-Pro**).

![Adaptador bifurcador y placa x4 a nvme]({{ base.url }}/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/placa-bifurcadora-y-placa-nvme.webp)

### Considero que es una placa interesante

Dentro de las placas baratas, ofrece un PCB por encima de "lo mínimo" para que funcione. Tiene estas dos particularidades, que aseguran un producto sin complicaciones.

- **Alimentación estable:** toma energía de los rieles de **12 V** y **3,3 V** y la trata con reguladores dedicados en el PCB.
- **Sin *clock buffer*:** al ser 100% pasiva, reparte la única señal de reloj (**REFCLK**) del slot entre los zócalos M.2. En placas X99 de gama baja, ésto puede generar inestabilidad cuándo se utiliza PCI-E Gen 3, o directamente impedir que se entrene el enlace durante el POST, evitando que inicie la placa base.

> Los vínculos en Gen 1 y 2 son muy sencillos. A partir de PCI-E Gen 3 (8 GT/s) ocurre la parte más pesada del entrenamiento: el Link Equalization (EQ). Transmisor y receptor prueban distintos presets de voltaje, pre-énfasis (pre-shoot / de-emphasis) y filtros adaptativos para compensar la atenuación del PCB, la capacitancia del slot y las interferencias (crosstalk), buscando limpiar el camino de la señal lo máximo posible.

![Adaptador pasivo cuádruple 4M2-X16 REV 1.5]({{ base.url }}/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/adaptador-pcie-4m2-x16-rev15.webp)

## Investigación sobre nombres de los 3 zócalos PCI-E

> Este procedimiento es necesario para poder saber sobre qué slot PCI Express se debe trabajar a la hora de modificar el dato correspondiente en la NVRAM. [Más abajo se enseña como vincularlo con la salida de IFR Extractor](#3-analizar-el-firmware-con-uefitool-e-ifrextractor).

Tuve que ocupar los puertos PCIE3 y 5 para que el motherboard no los oculte al querer listarlos en HWInfo, y ver con claridad qué número/ID tenían esos dos zócalos PCI-E. Para esto, coloqué un NVME (adaptador mediante) en el segundo conector PCI-E x16 y una placa WiFi en el último zócalo x8. Sin modificar la NVRAM aún, HWInfo lista los puertos así:

![Baseline en HWInfo con el firmware y NVRAM sin tocar]({{ base.url }}/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/hwinfo64-linea-base-pcie3-x16-pcie5-x8.webp)

A partir del análisis del firmware **P3.40**, los *offsets* de bifurcación en **IntelSetup** se mapean de esta forma:

| Slot físico | Bloque IIO | Dispositivo conectado |
| :--- | :--- | :--- |
| **PCIE3** (2.º x16) | IOU0 (Root Port 2a) | NVME Adata Falcon |
| **PCIE5** (3.º x8) | IOU2 (Root Port 1) | Placa WiFi Intel |

En este baseline que realicé antes de modificar la NVRAM, ***HWiNFO64*** mostraba **PCIE3** (Root Port 2a) con un ancho máximo de x16 y **PCIE5** (Root Port 1) en modo x8, lo máximo a lo que llega.

---

[En este apartado ya se está manos a la obra investigando el offset en NVRAM del PCIE5](#3-analizar-el-firmware-con-uefitool-e-ifrextractor).

## Se descartó RU.EFI por un bug con la memoria

En un primer intento se probó editar la variable **IntelSetup** (tamaño **0x17C7**) usando **RU.EFI**, pero esa herramienta presentó un *bug* grave al leer variables UEFI desde el Shell: en lugar de mostrar la NVRAM real, mostraba basura residual del propio UEFI Shell (texto como **NVALUES** y **SHELL_SUCCESS**).

![Bug de lectura en RU.EFI mostrando memoria residual del UEFI Shell]({{ base.url }}/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/ru-efi-bug-memoria-intelsetup.webp)

> Guardar ese *buffer* corrupto puede dañar la configuración en NVRAM y vas a tener que borrarla con un Clear CMOS. Si estás experimentando lo mismo con RU.EFI, se debe salir con el atajo ALT + Q. Este tutorial presenta una [mejor solución](#cómo-preparar-el-pendrive-con-setup_varefi-y-configurar-la-bios).

La alternativa limpia y segura es usar **setup_var.efi** por línea de comandos.

## Cómo preparar el pendrive con *setup_var.efi* y configurar la BIOS

Vamos a crear un pendrive booteable con una herramienta que va a permitir aplicar la bifurcación de forma fija, por lo menos hasta que se haga un clear cmos (y en ese caso, se vuelve a escribir la variable y listo). 

Es un buen momento para colocar una pila CR2032 nueva al motherboard 😁 Así, evitamos que se haga un clear cmos un día que cortemos la corriente. Se está tratando con un motherboard producido alrededor del 2015, así que ya tocaría el cambio...

![Pila nueva marca Philips]({{ base.url }}/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/pila-x99x-killer.webp)

> A tener en cuenta: en esta guía, se utiliza la letra de unidad **E:** para referirse al pendrive 2.0 de 32GB utilizado en este proceso.

### 1. Descarga y armado del pendrive booteable

1. Se debe formatear un pendrive en **FAT32**. Yo usé uno versión 2.0 de 32GB.

> Un pendrive mayor a 32GB no debería dar problemas en UEFI, pero es seguro que uno de igual o menor capacidad **no causará ningún problema de booteo y será efectivo en su tarea**.

2. Se procede a descargar **setup_var.efi** desde el [repositorio oficial de datasone/setup_var.efi en GitHub](https://github.com/datasone/setup_var.efi/releases).

![Explicación de qué archivo bajar en GitHub]({{ base.url }}/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/descargar-setup-var-efi.webp)

3. Copiar **setup_var.efi** en la raíz del pendrive (E:\setup_var.efi).

4. Se descarga el binario **shellx64.efi** de [pbatard/UEFI-Shell](https://github.com/pbatard/UEFI-Shell/releases).

5. Es vital renombrar **shellx64.efi** a **BOOTX64.EFI**, y guardarlo en la ruta **E:\EFI\BOOT\BOOTX64.EFI**.

> Repito: Es importante que la ruta de carpetas **EFI\BOOT\BOOTX64.EFI** se cumpla dentro de tu pendrive, porque es dónde tu UEFI va a buscar un ejecutable por defecto. Con ésto, ya es posible lanzar el script **shellx64.efi** y editar las variables de la NVRAM.

### 2. Ajustes previos en la UEFI de la motherboard

Antes de probar los NVME, hay que entrar a la UEFI y aplicar estos cambios:

- En **Advanced 👉 Chipset Configuration**, se debe configurar **Above 4G Decoding** en **Enabled**. Esto es para que la placa base pueda enumerar los dispositivos en el zócalo bifurcado sin ningún inconveniente.
- Dentro del mismo menú debe setearse **PCIE5 Link Speed** en **Gen3**.
- En la pestaña **Boot 👉 CSM** se desactiva **CSM** para trabajar en modo UEFI puro.
- El zócalo **Ultra M.2** integrado de la motherboard debe estar vacío. Esto es porque instalar un M.2 PCI-E ahí deshabilita por completo el slot **PCIE5**.

### 3. Analizar el *firmware* con *UEFITool* e *IFRExtractor*

Como las BIOS comerciales de ASRock X99 no exponen los menús de bifurcación en pantalla, el primer paso es extraer la estructura interna de la ROM oficial para encontrar qué variable UEFI y qué *offsets* exactos controlan los carriles PCI-E del procesador.

1. **Descargar la BIOS oficial sin modificar:** bajar y descomprimir la BIOS versión P3.40, que se encuentra en la primer opción "Instant Flash". [Link oficial](https://www.asrock.com/mb/intel/Fatal1ty%20X99X%20Killer/index.es.asp#BIOS).

2. **Extraer el módulo Setup con *UEFITool*:**
   - Abrí la ROM X99XK3.40 con ***UEFITool*** ([Descargar UEFITool NE](https://github.com/LongSoft/UEFITool/releases))
   - Presionar **Ctrl + F**. En la ventana que se abre, elegir la pestaña **Text** y buscar cadenas como IOU0 o IIO PCI-E Port:

![Búsqueda de "IOU0" en cadenas de texto. UefiTool]({{ base.url }}/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/uefitool-busqueda.webp)

3. Se deben seguir estos pasos tal cuál en la imágen. Luego del paso dos que se muestra en la imágen de debajo, toca pulsar clic derecho del mouse sobre ese nodo (32 Image Section) y elegir **Extract body...**, para luego guardarlo con el nombre por default.

![Selección de clave para extraer sus datos]({{ base.url }}/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/uefitool-extract-body.webp)

> En el caso del tutorial, el archivo generado a partir de la extracción tiene el nombre **Section_PE32_image_Platform_Platform_body.efi**.

4. **Descargar [IFRExtractor-RS desde GitHub](https://github.com/LongSoft/IFRExtractor-RS/releases/tag/v1.6.1):**

5. Se debe ejecutar **Universal IFR Extractor**, pasándole el archivo **.efi** que exportó UEFITool desde una terminal:

```bat
.\ifrextractor.exe "Section_PE32_image_Platform_Platform_body.efi" verbose
```

Este comando responderá exitosamente con "Extracting all UEFI HII form packages using en-US UEFI HII string packages in verbose mode", y dejará un nuevo archivo con formato TXT.

Dentro de este archivo se debe buscar una cadena como "IOU0" ó "IIO0", siendo el cero el número del primer socket.

> En algunos motherboards el conteo comienza en uno y no en cero, así que si no se encuentra nada con las dos palabras de arriba, se puede optar por buscar "IOU1" ó "IIO1". Recordemos que estamos buscando el primer socket, porque las líneas PCI-E que estamos queriendo bifurcar dependen enteramente del procesador Intel Xeon.

Al inspeccionar el volcado IFR de la **X99X Killer P3.40**, se comprueban tres datos críticos antes de tocar la NVRAM:

- **Variable y tamaño:** todas las opciones pertenecen al *VarStore* **IntelSetup** (GUID EC87D643-EBA4-4BB5-A1E5-3F3E36B20DA9) con un tamaño de **0x17C7** bytes.
- **Offset a prestar atención:**
   - El *VarOffset* "0x535" corresponde al primer puerto x16
   - El *VarOffset* "0x531" corresponde al segundo puerto x16
   - El *VarOffset* "0x539" corresponde al tercer puerto x16 (x8 real) 👉 Este es el que se pudo bifurcar exitosamente, y el que tratará el tutorial.
- **Controladores por socket (Socket 0):** en los bloques de 4 *sockets* de Intel, el primer elemento del grupo corresponde al procesador instalado (Socket 0). Así, **IOU0 (IIO PCI-E Port 2)** controla el segundo slot x16 (**PCIE3**) en el offset **0x531**, mientras que **IOU2 (IIO PCI-E Port 1)** controla el slot x8 (**PCIE5**) en el offset **0x539**.

#### Primer puerto PCI-E x16 (PCIE1)

- VarOffset: 0x535
- Valores posibles según IOU1: x4x4x4x4, x4x4x8, x8x4x4, x8x8, x16
- Valores estables y probados: x16 (no se probó otro)

Este es el puerto dónde está la placa de video, y no voy a realizar bifurcación en este slot.

##### Volcado de IFRExtractor

```text
0x1B710: 			OneOf Prompt: "IOU1 (IIO PCIe Port 3)", Help: "Selects PCIe port Bifurcation for selected slot(s)", QuestionFlags: 0x10, QuestionId: 0x258, VarStoreId: 0x1, VarOffset: 0x535, Flags: 0x10, Size: 8, Min: 0x0, Max: 0xFF, Step: 0x0 { 05 91 C1 04 C5 04 58 02 01 00 35 05 10 10 00 FF 00 }
0x1B721: 				Default DefaultId: 0x0 Value: 255 { 5B 06 00 00 00 FF }
0x1B727: 				OneOfOption Option: "x4x4x4x4" Value: 0 { 09 07 C6 04 00 00 00 }
0x1B72E: 				OneOfOption Option: "x4x4x8" Value: 1 { 09 07 C7 04 00 00 01 }
0x1B735: 				OneOfOption Option: "x8x4x4" Value: 2 { 09 07 C8 04 00 00 02 }
0x1B73C: 				OneOfOption Option: "x8x8" Value: 3 { 09 07 C9 04 00 00 03 }
0x1B743: 				OneOfOption Option: "x16" Value: 4 { 09 07 4E 0A 00 00 04 }
0x1B74A: 				OneOfOption Option: "Auto" Value: 255, MfgDefault { 09 07 75 03 20 00 FF }
0x1B751: 			End  { 29 02 }
```

#### Segundo puerto PCI-E x16 (PCIE3)

- VarOffset: 0x531
- Valores posibles según IOU0: x4x4x4x4, x4x4x8, x8x4x4, x8x8, x16
- Valores estables y probados: x16 (no soporta bifurcación)

Este slot tuvo problemas para bifurcar en x4x4x4x4, incluso probando x8x4x4 y x8x8. Este problema ya está documentado en el foro [Win-Raid](https://winraid.level1techs.com/t/bifurcate-asrock-x99-extreme6-3-1/36465) con la hermana del X99X Killer: X99 Extreme 6 (comparten PCB y componentes, es prácticamente el mismo motherboard en otro color).

##### Volcado de IFRExtractor

```text
0x1B6CD: 			OneOf Prompt: "IOU0 (IIO PCIe Port 2)", Help: "Selects PCIe port Bifurcation for selected slot(s)", QuestionFlags: 0x10, QuestionId: 0x257, VarStoreId: 0x1, VarOffset: 0x531, Flags: 0x10, Size: 8, Min: 0x0, Max: 0xFF, Step: 0x0 { 05 91 BD 04 C5 04 57 02 01 00 31 05 10 10 00 FF 00 }
0x1B6DE: 				Default DefaultId: 0x0 Value: 255 { 5B 06 00 00 00 FF }
0x1B6E4: 				OneOfOption Option: "x4x4x4x4" Value: 0 { 09 07 C6 04 00 00 00 }
0x1B6EB: 				OneOfOption Option: "x4x4x8" Value: 1 { 09 07 C7 04 00 00 01 }
0x1B6F2: 				OneOfOption Option: "x8x4x4" Value: 2 { 09 07 C8 04 00 00 02 }
0x1B6F9: 				OneOfOption Option: "x8x8" Value: 3 { 09 07 C9 04 00 00 03 }
0x1B700: 				OneOfOption Option: "x16" Value: 4 { 09 07 4E 0A 00 00 04 }
0x1B707: 				OneOfOption Option: "Auto" Value: 255, MfgDefault { 09 07 75 03 20 00 FF }
0x1B70E: 			End  { 29 02 }
```

#### Último puerto PCI-E x16 (PCIE5) (con sólo 8 líneas reales)

- VarOffset: 0x539
- Valores posibles según IOU2: x8, x4x4
- Valores estables y probados: x8, x4x4

IFR Extractor informa que soporta el modo x4x4, además del x8 nativo. Es el slot que pude bifurcar con éxito y de forma estable.

##### Volcado de IFRExtractor

```text
0x1B69F: 			OneOf Prompt: "IOU2 (IIO PCIe Port 1)", Help: "Selects PCIe port Bifurcation for selected slot(s)", QuestionFlags: 0x10, QuestionId: 0x256, VarStoreId: 0x1, VarOffset: 0x539, Flags: 0x10, Size: 8, Min: 0x0, Max: 0xFF, Step: 0x0 { 05 91 B9 04 C5 04 56 02 01 00 39 05 10 10 00 FF 00 }
0x1B6B0: 				Default DefaultId: 0x0 Value: 255 { 5B 06 00 00 00 FF }
0x1B6B6: 				OneOfOption Option: "x4x4" Value: 0 { 09 07 CA 04 00 00 00 }
0x1B6BD: 				OneOfOption Option: "x8" Value: 1 { 09 07 4D 0A 00 00 01 }
0x1B6C4: 				OneOfOption Option: "Auto" Value: 255, MfgDefault { 09 07 75 03 20 00 FF }
0x1B6CB: 			End  { 29 02 }
```

Esto revela que el valor 0 equivale a x4x4. En hexadecimal, el valor numérico "0" es el equivalente a configurar el *VarStore* 0x539 en 0x00, y esto [es exactamente lo que se hará](#4-comandos-en-el-uefi-shell-para-bifurcar-pcie5).

> Los *offsets* de NVRAM detallados en este artículo (**0x531** (2do PCI-E x16) y **0x539** (último slot PCI-E x16, en modo x8) del valor **IntelRCSetup**) corresponden específicamente a la **ASRock Fatal1ty X99X Killer** con BIOS **P3.40**. Si usás otra motherboard o una versión distinta de BIOS, nunca escribas estos valores sin extraer primero tu propia tabla con ***UEFITool*** e ***IFRExtractor***, tal cuál se mostró arriba.

### 4. Comandos en el UEFI Shell para bifurcar PCIE5

Se debe encender el equipo con el pendrive conectado. Apenas muestra el logo de ASRock, se presiona repetidamente **F11** para entrar al menú de selección de booteo, y se elije la entrada **UEFI:** correspondiente al pendrive que se configuró en [el punto #1](#1-descarga-y-armado-del-pendrive-booteable).

![Selección de almacenamiento a bootear]({{ base.url }}/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/seleccion-de-pendrive-uefi-armado.webp)

> En el caso del tutorial, es la unidad Kingston DataTraveler 32 GB.

Una vez dentro del ***UEFI Shell***, se debe ubicar la terminal en la unidad **fs0:** (si no funciona, probá con **fs1:** o **fs2:**), simplemente tipeando `fs0:`.

Se debe ejecutar lo siguiente para modificar el offset del **PCIE5** (en el caso de este motherboard y tutorial):

```text
fs0:
setup_var.efi IntelSetup:0x539=0x00
reset -s
```

Es clave usar `reset -s` para apagar el equipo por completo (es decir, un *cold boot*): el controlador IIO del procesador necesita un encendido en frío para reconfigurar los *Root Ports*.

## Problemas del PCIE3

Al aplicar el valor **0x00** en el offset **0x531** (PCIE3), el comportamiento reveló el techo del firmware de ASRock: en lugar de bajar a x4, Root Port 2a quedó clavado en x8. Al intentar forzar **0x02** (equivalente a x8x4x4), el slot directamente dejó de detectar el SSD; y al probar **0x03** (x8x8) con dos NVMe en la tarjeta **4M2-X16**, nunca apareció Root Port 2c a pesar de agotar todas las posibilidades de slots en la placa bifurcadora.

![HWiNFO64 mostrando PCIE5 bifurcado en dos buses x4 y PCIE3 recortado a x8]({{ base.url }}/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/hwinfo64-pcie3-prueba-x8x8-un-solo-nvme.webp)

Este mismo bloqueo ya había sido documentado en la placa hermana **ASRock X99 Extreme6/3.1** (que comparte exactamente los mismos offsets *0x531*, *0x535* y *0x539*). En un [hilo técnico de Win-Raid](https://winraid.level1techs.com/t/bifurcate-asrock-x99-extreme6-3-1/36465), varios usuarios confirmaron que, incluso con una tarjeta **ASUS Hyper M.2**, los slots **x16** nunca lograban ver más de un disco, mientras que el slot **PCIE5** (x8) levantaba ambos NVMe sin problemas. Algo similar se discutió en los [foros oficiales de ASRock](https://forum.asrock.com/x99-bifurcation_topic19897.html), donde quedó claro que las BIOS de escritorio de esa generación omitieron el soporte completo en IOU0 e IOU1.

La explicación técnica es que en estas X99, **IOU2** (PCIE5) ya estaba contemplado en el firmware para conmutar y dividir sus líneas con el puerto **Ultra M.2** (y U.2 en la Extreme6), por lo que sus subpuertos *1a* y *1b* inicializan sin trabas. En cambio, **IOU0** (PCIE3) se pensó para multi-GPU y su rutina temprana (PEI) recorta o ignora los subpuertos secundarios.

## ¡Éxito! PCIE5 funcionando en x4x4

Dejando el *VarStore* **0x531** (PCIE3) en *0xFF* (Auto, que ya es por default así) y **0x539** (PCIE5) en *0x00* (x4x4), la bifurcación en **PCIE5** trabaja de forma estable: HWiNFO64 muestra dos puertos independientes (PCI Express x4 Bus #1 y Bus #2), permitiendo montar hasta 2 NVMe en **PCIE5** con la bifurcadora **4M2-X16** y sumar un **3.º NVMe en PCIE3** con un adaptador simple x4-a-M.2.

<video src="{{ '/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/victoria-con-los-dos-nvme-en-pcie5-bifurcado.webm' | relative_url }}" width="100%" controls></video>

Para validar que no haya degradación de enlace ni errores de lectura/escritura al exigir los discos en simultáneo, se corrieron pruebas de velocidad y diagnóstico con **Victoria 5.37**, **HDDScan** y **CrystalDiskMark**.

![Pruebas con HDDScan de ambos NVMEs]({{ base.url }}/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/pruebas-hddscan-nvmes.webp)

Vale aclarar que esta limitación en el segundo slot x16 (PCIE3) es propia de las BIOS comerciales de **ASRock X99** de aquella época. 

> Si estás armando un homelab desde cero y buscás bifurcar un slot **x16** completo a **x4x4x4x4**, el panorama es mucho más favorable en varias motherboards chinas X99 más recientes (como modelos de **Huananzhi** o **Machinist**). En comunidades como [r/homelab en Reddit](https://www.reddit.com/r/homelab/comments/1iqcxh1/do_the_huananzhi_x99_motherboards_support_pcie/) hay reportes de usuarios que lograron habilitar la bifurcación en placas como la **Huananzhi X99-QD4** mediante BIOS modificadas.

---

Sacarle el jugo a estos motherboards ASRock implica aceptar algunas mañas del firmware original, pero lograr **x4x4** estable en **PCIE5** con **setup_var.efi** resuelve el problema sin tener que flashear una BIOS modificada ni arriesgar la placa. 

![Puerto USB 2.0 en el PCB]({{ base.url }}/assets/posts/2026-12-26-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/puerto-usb-2-en-el-pcb.webp)

> Para colmo, esta placa base tiene un USB 2.0, el cuál voy a usar seguramente para dejar un pendrive listo con las herramientas UEFI para volver a parchear la NVRAM, en caso de que tenga que hacerle un clear CMOS.

¿Ya probaste bifurcar algún slot en tu X99 o te encontraste con otro límite distinto en tu motherboard? ¡Contame en los comentarios y nos vemos en la próxima!