---
layout: post
title:  "Bifurcación de PCI-E en ASRock Fatal1ty X99X Killer Fatality"
date:   2026-12-19 11:02:00 -0300
categories: [hardware]
tags: pcie, bifurcation, bifurcacion, x99, asrock, x99x killer, nvme, setup_var.efi, uefi shell, hwinfo64, homelab
---

## Preámbulo

Habilitar la bifurcación PCI-E en un motherboard **ASRock Fatal1ty X99X Killer** (con BIOS **P3.40**) para instalar varios NVME en un único slot PCI-E, aunque no en todos los slots ni sin tropezar con varios límites del *firmware*. Tras una serie de pruebas en hardware real, el tercer slot largo (**PCIE5**, eléctrico **x8**) bifurcó sin problemas a **x4x4**, mientras que el segundo slot **x16** (**PCIE3**) mostró un bloqueo de *firmware* que impide dividirlo de forma útil a **x4x4x4x4**.

Esta guía documenta el proceso completo, los errores que conviene evitar (como un bug de lectura en **RU.EFI**) y la configuración exacta con ***setup_var.efi*** para que puedas replicar el procedimiento si tenés esta misma placa.

### Interfaz gráfica de ASRock

Modificar el firmware para que aparezcan opciones de bifurcación (como en los motherboards chinos) con el programa **AMIBCP**, además de que rompe el motherboard de alguna forma u otra, no surte efecto porque la interfaz diseñada por ASRock está "por encima".

> Como la interfaz de ASRock es la que define qué opciones se muestran, cambiar la visibilidad de "Default" a "USER" en las opciones de bifurcación no surte ningún efecto en la BIOS UEFI. Las opciones seguirán ocultas.

En el caso de las placas base chinas que carecen de interfaces personalizadas y tienen la interfaz UEFI al estilo "BIOS legacy", casi todas ya poseen la pestaña **IntelRCSetup** y pueden bifurcar.

![Pestaña de opciones "IntelRCSetup" en motherboards Chinos]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/intelrcsetup-en-placas-chinas.png)

### ¿En qué consiste la bifurcación?

Editar el firmware AMIBIOS del motherboard no fue una opción, porque luego de varios flasheos con el programador **CH341A** + **AMIBCP 5** + **AsProgrammer**, es evidente que AMIBCP está rompiendo el firmware a pesar de cambiar cosas mínimas de la BIOS (ej: sólo cambiar a x4x4 el PCIE5). El resultado de editar la BIOS para bifurcar un slot, era perder dicho slot o colgar el boot con Dr. Debug mostrando el valor "91".

Después de muchas pruebas, **concluí en que lo más limpio es editar el valor IntelRCSetup de la NVRAM**, una parte del chip que contiene la configuración de la BIOS UEFI. Esto deja el firmware de ASRock intacto.
Para los curiosos, dejo ejemplos de los valores que contiene la NVRAM y que no están en la CMOS (a pesar de la creencia popular):
1) Estado de la virtualización
2) SR-IOV
3) Bifurcaciones del PCI-E

Es importante aclarar que el *VarStore* **IntelRCSetup** está presente en todos los firmware de chipset X99 y C612.

### Más riesgos a tomar en cuenta si NO seguís mi método

Si querés flashear una ROM personalizada por vos mismo en el chip SPI que almacena la BIOS y la NVRAM, se introduce el riesgo del propio programador USB "CH341A". Por ejemplo, el chip del ASRock mostrado en esta guía es el Winbond 25Q128FVAIQ. Esta memoria según datasheet soporta entre 2,7v y 3,6v. Bien, **el programador CH341A estaba suministrandole 5v estables, lo que supone un riesgo para chips que funcionan con voltaje mucho menor**.

## El hardware de prueba y la placa bifurcadora *4M2-X16*

Las pruebas se realizaron sobre una **ASRock Fatal1ty X99X Killer** con un procesador Intel Xeon E5-2699 V4 (Broadwell-EP) de **40 líneas PCI-E**, una GPU AMD en el primer slot (**PCIE1**) y un adaptador pasivo cuádruple **4M2-X16 REV:1.5** (clon OEM de la **JEYI iHyper-Pro**).

![Adaptador bifurcador y placa x4 a nvme]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/placa-bifurcadora-y-placa-nvme.jpeg)

Esta tarjeta tiene un punto a favor y una limitación importante en plataformas X99:
- **Alimentación propia:** toma energía de los rieles de **12 V** y **3,3 V** con reguladores dedicados en el PCB, evitando sobrecargar el riel de 3,3 V del slot.
- **Sin *clock buffer*:** al ser 100 % pasiva, reparte la única señal de reloj (**REFCLK**) del slot entre los zócalos M.2. En placas X99 de escritorio sin soporte nativo de bifurcación, esto puede generar inestabilidad en **Gen3** o impedir que entrenen discos secundarios.

![Adaptador pasivo cuádruple 4M2-X16 REV 1.5]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/adaptador-pcie-4m2-x16-rev15.webp)

## Cómo preparar el pendrive con *setup_var.efi* y configurar la BIOS

> A tener en cuenta: en esta guía, se utiliza la letra de unidad **E:** para referirse al pendrive 2.0 de 32GB utilizado en este proceso.

En un primer intento se probó editar la variable **IntelSetup** (tamaño **0x17C7**) usando **RU.EFI**, pero esa herramienta presentó un *bug* grave al leer variables UEFI grandes desde el Shell: en lugar de mostrar la NVRAM real, mostraba basura residual de la RAM del propio UEFI Shell (texto Unicode como **NVALUES** y **SHELL_SUCCESS**).

![Bug de lectura en RU.EFI mostrando memoria residual del UEFI Shell]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/ru-efi-bug-memoria-intelsetup.png)

> Si abrís la variable IntelSetup en RU.EFI **y ves texto legible** en la columna ASCII de la derecha cómo en la foto, salí sin guardar (Alt + Q). Guardar ese *buffer* corrupto puede dañar la configuración en NVRAM y vas a tener que borrarla con un Clear CMOS.

La alternativa limpia y segura es usar **setup_var.efi** por línea de comandos.

### 1. Descarga y armado del pendrive booteable

1. Formateá un pendrive en **FAT32**. Yo usé uno versión 2.0 de 32GB
2. Descargá **setup_var.efi** (versión **0.3.1** o superior) desde el [repositorio oficial de datasone/setup_var.efi en GitHub](https://github.com/datasone/setup_var.efi/releases) y copialo en la raíz del pendrive (E:\setup_var.efi).
3. Descargá el binario **shellx64.efi** de [pbatard/UEFI-Shell](https://github.com/pbatard/UEFI-Shell/releases), renombralo a **BOOTX64.EFI** y guardalo dentro de la ruta E:\EFI\BOOT\BOOTX64.EFI.

### 2. Ajustes previos en la UEFI de la motherboard

Antes de probar los discos, entrá a la UEFI (**F2** o **Supr**) y aplicá estos cambios (si tu placa tiene Dual BIOS como la X99X Killer, te conviene hacer todas las pruebas en **BIOS B** para mantener **BIOS A** intacta como respaldo):

- En **Advanced → Chipset Configuration**, activá **Above 4G Decoding** en **Enabled** (dejando **Above 4G Decoding Patch** en **Disabled**). Sin esto, al sumar varios NVMe junto a una GPU moderna la placa se queda sin espacio MMIO para enumerar los dispositivos.
- Fijá **PCIE5 Link Speed** en **Gen3** (o **Gen2** si más adelante notás errores WHEA bajo carga simultánea).
- En **Boot → CSM**, desactivá **CSM** (**Disabled**) para trabajar en modo UEFI puro.
- Verificá físicamente que el zócalo **Ultra M.2** integrado de la motherboard esté vacío: según el manual de ASRock, instalar un M.2 PCI-E ahí deshabilita por completo el slot **PCIE5**.

### 3. Analizar el *firmware* con *UEFITool* e *IFRExtractor*

Como las BIOS comerciales de ASRock X99 no exponen los menús de bifurcación en pantalla, el primer paso es extraer la estructura interna de la ROM oficial para encontrar qué variable UEFI y qué *offsets* exactos controlan los carriles PCI-E del procesador.

1. **Descargar la BIOS oficial sin modificar:** bajar y descomprimir el archivo correspondiente a tu versión de BIOS desde la web de soporte de ASRock (en este caso, se trabaja sobre el archivo X99XK3.40).
2. **Extraer el módulo Setup con *UEFITool*:**
   * Abrí la ROM X99XK3.40 con ***UEFITool*** ([Descargar UEFITool NE](https://github.com/LongSoft/UEFITool/releases))
   * Presionar **Ctrl + F**. En la ventana que se abre, elegir la pestaña **Text** y buscar cadenas como IOU0 o IIO PCI-E Port:

![Búsqueda de "IOU0" en cadenas de texto. UefiTool]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/uefitool-busqueda.png)

   * Hacé doble clic sobre el resultado dentro de la sección **PE32 image section** del módulo **Setup**, hacé clic derecho sobre ese nodo y elegí **Extract body...** para guardarlo con el nombre tal cuál exportó UEFITool.

![Selección de clave para extraer sus datos]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/uefitool-extract-body.png)

> En el caso del tutorial, el archivo generado a partir de la extracción tiene el nombre **Section_PE32_image_Platform_Platform_body.efi**.

3. **Descargar [IFRExtractor-RS (descargar)](https://github.com/LongSoft/IFRExtractor-RS/releases/tag/v1.6.1):**
   * Ejecutá **Universal IFR Extractor**, indicando el archivo **.efi** para convertir sus datos en formato TXT:

```bat
.\ifrextractor.exe "Section_PE32_image_Platform_Platform_body.efi" verbose
```

Este comando responderá exitosamente con "Extracting all UEFI HII form packages using en-US UEFI HII string packages in verbose mode".

   * Se debe leer el txt generado por *ifrextractor*. El texto a buscar es "IOU0" ó "IIO0", siendo el cero el número del primer socket.

> En algunos motherboards el conteo comienza en uno y no en cero, así que si no se encuentra nada con las dos palabras de arriba, se puede optar por buscar "IOU1" ó "IIO1".

Al inspeccionar el volcado IFR de la **X99X Killer P3.40**, se comprueban tres datos críticos antes de tocar la NVRAM:

* **Variable y tamaño:** todas las opciones pertenecen al *VarStore* **IntelSetup** (GUID EC87D643-EBA4-4BB5-A1E5-3F3E36B20DA9) con un tamaño de **0x17C7** bytes.
* **Controladores por socket (Socket 0):** en los bloques de 4 *sockets* de Intel, el primer elemento del grupo corresponde al procesador instalado (Socket 0). Así, **IOU0 (IIO PCI-E Port 2)** controla el segundo slot x16 (**PCIE3**) en el offset **0x531**, mientras que **IOU2 (IIO PCI-E Port 1)** controla el slot x8 (**PCIE5**) en el offset **0x539**.
* **Tabla de valores posibles:** Es importante entender que el último par que se encuentra entre las llaves, en la línea... TODO.

```text
0x1B69F: 			OneOf Prompt: "IOU2 (IIO PCIe Port 1)", Help: "Selects PCIe port Bifurcation for selected slot(s)", QuestionFlags: 0x10, QuestionId: 0x256, VarStoreId: 0x1, VarOffset: 0x539, Flags: 0x10, Size: 8, Min: 0x0, Max: 0xFF, Step: 0x0 { 05 91 B9 04 C5 04 56 02 01 00 39 05 10 10 00 FF 00 }
0x1B6B0: 				Default DefaultId: 0x0 Value: 255 { 5B 06 00 00 00 FF }
0x1B6B6: 				OneOfOption Option: "x4x4" Value: 0 { 09 07 CA 04 00 00 00 }
0x1B6BD: 				OneOfOption Option: "x8" Value: 1 { 09 07 4D 0A 00 00 01 }
0x1B6C4: 				OneOfOption Option: "Auto" Value: 255, MfgDefault { 09 07 75 03 20 00 FF }
0x1B6CB: 			End  { 29 02 }
0x1B6CD: 			OneOf Prompt: "IOU0 (IIO PCIe Port 2)", Help: "Selects PCIe port Bifurcation for selected slot(s)", QuestionFlags: 0x10, QuestionId: 0x257, VarStoreId: 0x1, VarOffset: 0x531, Flags: 0x10, Size: 8, Min: 0x0, Max: 0xFF, Step: 0x0 { 05 91 BD 04 C5 04 57 02 01 00 31 05 10 10 00 FF 00 }
0x1B6DE: 				Default DefaultId: 0x0 Value: 255 { 5B 06 00 00 00 FF }
0x1B6E4: 				OneOfOption Option: "x4x4x4x4" Value: 0 { 09 07 C6 04 00 00 00 }
0x1B6EB: 				OneOfOption Option: "x4x4x8" Value: 1 { 09 07 C7 04 00 00 01 }
0x1B6F2: 				OneOfOption Option: "x8x4x4" Value: 2 { 09 07 C8 04 00 00 02 }
0x1B6F9: 				OneOfOption Option: "x8x8" Value: 3 { 09 07 C9 04 00 00 03 }
0x1B700: 				OneOfOption Option: "x16" Value: 4 { 09 07 4E 0A 00 00 04 }
0x1B707: 				OneOfOption Option: "Auto" Value: 255, MfgDefault { 09 07 75 03 20 00 FF }
0x1B70E: 			End  { 29 02 }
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

> Los *offsets* de NVRAM detallados en este artículo (**0x531** (2do PCI-E x16) y **0x539** (último slot PCI-E x16, en modo x8) del valor **IntelRCSetup**) corresponden específicamente a la **ASRock Fatal1ty X99X Killer** con BIOS **P3.40**. Si usás otra motherboard o una versión distinta de BIOS, nunca escribas estos valores sin extraer primero tu propia tabla con ***UEFITool*** e ***IFRExtractor***, tal cuál se mostró arriba.

### 4. Comandos en el *UEFI Shell* para bifurcar *PCIE5*

Se debe encender el equipo con el pendrive instalado. Apenas muestra el logo de ASRock, se presiona repetidamente **F11** para entrar al menú de selección de booteo, y se elije la entrada **UEFI:** correspondiente al pendrive que tiene las herramientas UEFI.

![Selección de almacenamiento a bootear]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/seleccion-de-pendrive-uefi-armado.png)

> En el caso del tutorial, es esta unidad Kingston DataTraveler 32 GB.

Una vez dentro del ***UEFI Shell***, ubicate en tu unidad **fs0:** (si no funciona, probá con **fs1:** o **fs2:**) y ejecutá lo siguiente para modificar el offset que se encarga de comandar la configuración de bifurcación del *PCIE5*:

```text
fs0:
setup_var.efi IntelSetup:0x539=0x00
setup_var.efi IntelSetup:0x539
reset -s
```

Es clave usar `reset -s` para apagar el equipo por completo (es decir, un *cold boot*): el controlador IIO del procesador necesita un encendido en frío para reconfigurar el ancho de los *Root Ports*.

## Aciertos y problemas: PCIE3 vs. PCIE5

Tuve que ocupar los puertos PCIE3 y 5 para que el motherboard no los oculte al querer listarlos, y ver con claridad qué número/ID tenían esos dos zócalos PCI-E. Para esto, coloqué un NVME (adaptador mediante) en el segundo conector PCI-E x16 y una placa WiFi en el último zócalo x8:

![Baseline en HWInfo con el firmware y NVRAM sin tocar]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/hwinfo64-linea-base-pcie3-x16-pcie5-x8.webp)

A partir del análisis del firmware **P3.40**, los *offsets* de bifurcación en **IntelSetup** se mapean de esta forma:

| Slot físico | Bloque IIO | Offset | Valor Auto | Valor x4x4x4x4 <span style="color: red">*</span> | Resultado real en pruebas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PCIE3** (2.º x16) | IOU0 (Root Port 2a) | **0x531** | 0xFF | 0x00 | Bloqueado: recorta a **x8** y solo detecta 1 NVMe |
| **PCIE5** (3.º x8) | IOU2 (Root Port 1) | **0x539** | 0xFF | 0x00 | Funciona: divide en dos puertos **x4** independientes |

<span style="color: red">*</span> Con este valor debería bifurcar en x4x4x4x4 al slot PCIE3 (no lo hace por limitaciones de la BIOS, hasta dónde sé), y bifurca en x4x4 al PCIE5 que originalmente es x8.

En este baseline que realicé antes de modificar la NVRAM, ***HWiNFO64*** mostraba **PCIE3** (Root Port 2a) con un ancho máximo de x16 y **PCIE5** (Root Port 1) en modo x8, lo máximo a lo que llega.

---

Al aplicar el valor **0x00** en el offset **0x531** (PCIE3), el comportamiento reveló el techo del firmware de ASRock: en lugar de bajar a x4, Root Port 2a quedó clavado en x8. Al intentar forzar **0x02** (equivalente a x8x4x4), el slot directamente dejó de detectar el SSD; y al probar **0x03** (x8x8) con dos NVMe en la tarjeta **4M2-X16**, nunca apareció Root Port 2c a pesar de probar todos los puertos en la placa bifurcadora.

![HWiNFO64 mostrando PCIE5 bifurcado en dos buses x4 y PCIE3 recortado a x8]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/hwinfo64-pcie3-prueba-x8x8-un-solo-nvme.webp)

Este mismo bloqueo ya había sido documentado en la placa hermana **ASRock X99 Extreme6/3.1** (que comparte exactamente los mismos offsets *0x531*, *0x535* y *0x539*). En un [hilo técnico de Win-Raid](https://winraid.level1techs.com/t/bifurcate-asrock-x99-extreme6-3-1/36465), varios usuarios confirmaron que, incluso con una tarjeta **ASUS Hyper M.2**, los slots **x16** nunca lograban ver más de un disco, mientras que el slot **PCIE5** (x8) levantaba ambos NVMe sin problemas. Algo similar se discutió en los [foros oficiales de ASRock](https://forum.asrock.com/x99-bifurcation_topic19897.html), donde quedó claro que las BIOS de escritorio de esa generación omitieron el soporte completo en IOU0 e IOU1.

La explicación técnica es que en estas X99, **IOU2** (PCIE5) ya estaba contemplado en el firmware para conmutar y dividir sus líneas con el puerto **Ultra M.2** (y U.2 en la Extreme6), por lo que sus subpuertos *1a* y *1b* inicializan sin trabas. En cambio, **IOU0** (PCIE3) se pensó para multi-GPU y su rutina temprana (PEI) recorta o ignora los subpuertos secundarios.

## PCIE5 funcionando en x4x4

Dejando **0x531** (PCIE3) en *0xFF* (Auto, que ya es por default así) y **0x539** (PCIE5) en *0x00* (x4x4), la bifurcación en **PCIE5** trabaja de forma estable: HWiNFO64 muestra dos puertos independientes (PCI Express x4 Bus #1 y Bus #2), permitiendo montar hasta 2 NVMe en **PCIE5** con la bifurcadora **4M2-X16** y sumar un **3.º NVMe en PCIE3** con un adaptador simple x4-a-M.2.

<video src="{{ '/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/victoria-con-los-dos-nvme-en-pcie5-bifurcado.mp4' | relative_url }}" width="100%" controls></video>

Para validar que no haya degradación de enlace ni errores de lectura/escritura al exigir los discos en simultáneo, se corrieron pruebas de superficie y diagnóstico con **Victoria 5.37**, **HDDScan** y **CrystalDiskMark**.

![Pruebas con HDDScan de ambos NVMEs]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/pruebas-hddscan-nvmes.png)

Vale aclarar que esta limitación en el segundo slot x16 (PCIE3) es propia de las BIOS comerciales de **ASRock X99** de aquella época. Si estás armando un homelab desde cero y buscás bifurcar un slot **x16** completo a **x4x4x4x4**, el panorama es mucho más favorable en varias motherboards chinas X99 más recientes (como modelos de **Huananzhi** o **Machinist**). En comunidades como [r/homelab en Reddit](https://www.reddit.com/r/homelab/comments/1iqcxh1/do_the_huananzhi_x99_motherboards_support_pcie/) hay reportes de usuarios que lograron habilitar la bifurcación en placas como la **Huananzhi X99-QD4** o **X99-BD4** mediante BIOS modificadas (aunque siempre conviene revisar si las líneas de red comparten recursos con los slots PCI-E antes de comprar).

---

Sacarle el jugo a estos motherboards ASRock implica aceptar algunas mañas del firmware original, pero lograr **x4x4** estable en **PCIE5** con **setup_var.efi** resuelve el problema sin tener que flashear una BIOS modificada ni arriesgar la placa. 

![Puerto USB 2.0 en el PCB]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/puerto-usb-2-en-el-pcb.png)

> Para colmo, esta placa base tiene un USB 2.0, el cuál voy a usar seguramente usando para dejar un pendrive listo con las herramientas UEFI para volver a parchear la NVRAM, en caso de que tenga que hacerle un clear CMOS.

¿Ya probaste bifurcar algún slot en tu X99 o te encontraste con otro límite distinto en tu motherboard? ¡Contanos en los comentarios y nos vemos en la próxima!