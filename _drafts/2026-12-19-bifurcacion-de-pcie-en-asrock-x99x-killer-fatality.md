---
layout: post
title:  "Bifurcación de PCIe en ASRock Fatal1ty X99X Killer Fatality"
date:   2026-12-19 11:02:00 -0300
categories: [hardware]
tags: pcie, bifurcation, bifurcacion, x99, asrock, x99x killer, nvme, setup_var.efi, uefi shell, hwinfo64, homelab
---

## Preámbulo

Habilitar la bifurcación PCIe en una motherboard **ASRock Fatal1ty X99X Killer** (con BIOS **P3.40**) para aprovechar adaptadores pasivos de múltiples discos M.2 NVMe es posible, aunque no en todos los slots ni sin tropezar con varios límites del *firmware*. Tras una serie de pruebas en hardware real, el tercer slot largo (**PCIE5**, eléctrico **x8**) bifurcó sin problemas a **x4x4**, mientras que el segundo slot **x16** (**PCIE3**) mostró un bloqueo de *firmware* que impide dividirlo de forma útil a **x4x4x4x4**.

Esta guía documenta el proceso completo, los errores que conviene evitar (como un *bug* de lectura en ***RU.EFI***) y la configuración exacta con ***setup_var.efi*** para que puedas replicar el procedimiento si tenés esta misma placa.

> ¡Ojo! Los *offsets* de NVRAM detallados en este artículo (**0x531** y **0x539** dentro de **IntelSetup**) corresponden específicamente a la **ASRock Fatal1ty X99X Killer** con BIOS **P3.40**. Si usás otra motherboard o una versión distinta de BIOS, nunca escribas estos valores sin extraer primero tu propia tabla con ***UEFITool*** e ***IFRExtractor***.

## El hardware de prueba y la placa bifurcadora *4M2-X16*

Las pruebas se realizaron sobre una **ASRock Fatal1ty X99X Killer** con un procesador Intel Xeon E5-2699 V4 (Broadwell-EP) de **40 líneas PCIe**, una GPU AMD en el primer slot (**PCIE1**) y un adaptador pasivo cuádruple **4M2-X16 REV:1.5** (clon OEM de la **JEYI iHyper-Pro**).

![Adaptador bifurcador y placa x4 a nvme]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/placa-bifurcadora-y-placa-nvme.jpeg)

Esta tarjeta tiene un punto a favor y una limitación importante en plataformas X99:
- **Alimentación propia:** toma energía de los rieles de **12 V** y **3,3 V** con reguladores dedicados en el PCB, evitando sobrecargar el riel de 3,3 V del slot.
- **Sin *clock buffer*:** al ser 100 % pasiva, reparte la única señal de reloj (**REFCLK**) del slot entre los zócalos M.2. En placas X99 de escritorio sin soporte nativo de bifurcación, esto puede generar inestabilidad en **Gen3** o impedir que entrenen discos secundarios.

![Adaptador pasivo cuádruple 4M2-X16 REV 1.5]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/adaptador-pcie-4m2-x16-rev15.webp)

## Cómo preparar el pendrive con *setup_var.efi* y configurar la BIOS

> A tener en cuenta: en esta guía, se utiliza la letra de unidad **E:** para referirse al pendrive 2.0 de 32GB utilizado en este proceso.

En un primer intento se probó editar la variable **IntelSetup** (tamaño **0x17C7**) usando **RU.EFI**, pero esa herramienta presentó un *bug* grave al leer variables UEFI grandes desde el Shell: en lugar de mostrar la NVRAM real, mostraba basura residual de la RAM del propio UEFI Shell (texto Unicode como **NVALUES** y **SHELL_SUCCESS**).

![Bug de lectura en RU.EFI mostrando memoria residual del UEFI Shell]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/ru-efi-bug-intelsetup.webp)

> Si abrís **IntelSetup** en **RU.EFI** y ves texto legible en la columna ASCII a la altura de los *offsets* de bifurcación, salí sin guardar (`Alt + Q`). Guardar ese *buffer* corrupto puede dañar la configuración en NVRAM y vas a tener que borrarla con un Clear CMOS.

La alternativa limpia y segura es usar **setup_var.efi** por línea de comandos.

### 1. Descarga y armado del pendrive booteable

1. Formateá un pendrive en **FAT32**. Yo usé uno versión 2.0 de 32GB
2. Descargá **setup_var.efi** (versión **0.3.1** o superior) desde el [repositorio oficial de datasone/setup_var.efi en GitHub](https://github.com/datasone/setup_var.efi/releases) y copialo en la raíz del pendrive (`E:\setup_var.efi`).
3. Descargá el binario **shellx64.efi** de [pbatard/UEFI-Shell](https://github.com/pbatard/UEFI-Shell/releases), renombralo a **BOOTX64.EFI** y guardalo dentro de la ruta `E:\EFI\BOOT\BOOTX64.EFI`.

### 2. Ajustes previos en la UEFI de la motherboard

Antes de probar los discos, entrá a la UEFI (**F2** o **Supr**) y aplicá estos cambios (si tu placa tiene Dual BIOS como la X99X Killer, te conviene hacer todas las pruebas en **BIOS B** para mantener **BIOS A** intacta como respaldo):

- En **Advanced → Chipset Configuration**, activá **Above 4G Decoding** en **Enabled** (dejando **Above 4G Decoding Patch** en **Disabled**). Sin esto, al sumar varios NVMe junto a una GPU moderna la placa se queda sin espacio MMIO para enumerar los dispositivos.
- Fijá **PCIE5 Link Speed** en **Gen3** (o **Gen2** si más adelante notás errores WHEA bajo carga simultánea).
- En **Boot → CSM**, desactivá **CSM** (**Disabled**) para trabajar en modo UEFI puro.
- Verificá físicamente que el zócalo **Ultra M.2** integrado de la motherboard esté vacío: según el manual de ASRock, instalar un M.2 PCIe ahí deshabilita por completo el slot **PCIE5**.

### 3. Analizar el *firmware* con *UEFITool* e *IFRExtractor*

Como las BIOS comerciales de ASRock X99 no exponen los menús de bifurcación en pantalla, el primer paso es extraer la estructura interna de la ROM oficial para encontrar qué variable UEFI y qué *offsets* exactos controlan los carriles PCIe del procesador.

1. **Descargar la BIOS oficial sin modificar:** bajá el archivo de tu versión exacta desde la web de soporte de ASRock (en este caso, `X99XK3.40`) y guardá una copia intacta.
2. **Extraer el módulo `Setup` con *UEFITool*:**
   * Abrí la ROM `X99XK3.40` con ***UEFITool*** (versión **0.28.0** o ***UEFITool NE***).
   * Presioná **Ctrl + F**, elegí la pestaña **Text** y buscá cadenas como `IOU0` o `IIO PCIe Port`.
   * Hacé doble clic sobre el resultado dentro de la sección **PE32 image section** del módulo **Setup**, hacé clic derecho sobre ese nodo y elegí **Extract body...** para guardarlo como `Setup.bin`.
3. **Volcar los menús ocultos con *IFRExtractor*:**
   * Abrí `Setup.bin` con ***Universal IFR Extractor*** (`ifrextractor.exe`) y generá el archivo de texto `Setup.txt`.
   * Buscá en `Setup.txt` las secciones de configuración de los puertos IIO del Xeon (`IOU0`, `IOU1` e `IOU2`).

Al inspeccionar el volcado IFR de la **X99X Killer P3.40**, se comprueban tres datos críticos antes de tocar la NVRAM:

* **Variable y tamaño:** todas las opciones pertenecen al *VarStore* **IntelSetup** (GUID `EC87D643-EBA4-4BB5-A1E5-3F3E36B20DA9`) con un tamaño de **0x17C7** bytes.
* **Controladores por socket (Socket 0):** en los bloques de 4 *sockets* de Intel, el primer elemento del grupo corresponde al procesador instalado (Socket 0). Así, **IOU0 (IIO PCIe Port 2)** controla el segundo slot x16 (**PCIE3**) en el offset **0x531**, mientras que **IOU2 (IIO PCIe Port 1)** controla el slot x8 (**PCIE5**) en el offset **0x539**.
* **Tabla de valores posibles:**

```text
One Of: IOU0 (IIO PCIe Port 2), VarStoreInfo (VarOffset/VarName): 0x531, VarStore: 0x3
  One Of Option: x4x4x4x4, Value (8 bit): 0x0
  One Of Option: x4x4x8,   Value (8 bit): 0x1
  One Of Option: x8x4x4,   Value (8 bit): 0x2
  One Of Option: x8x8,     Value (8 bit): 0x3
  One Of Option: x16,      Value (8 bit): 0x4
  One Of Option: Auto,     Value (8 bit): 0xFF (default)

One Of: IOU2 (IIO PCIe Port 1), VarStoreInfo (VarOffset/VarName): 0x539, VarStore: 0x3
  One Of Option: x4x4,     Value (8 bit): 0x0
  One Of Option: x8,       Value (8 bit): 0x1
  One Of Option: Auto,     Value (8 bit): 0xFF (default)

### 3. Comandos en el *UEFI Shell* para bifurcar *PCIE5*

Arrancá el pendrive presionando **F11** y eligiendo la entrada **UEFI:** correspondiente. Una vez dentro del ***UEFI Shell***, ubicate en tu unidad (`fs0:`, o probá `fs1:` / `fs2:` si no encuentra el archivo) y ejecutá:

```text
fs0:
setup_var.efi IntelSetup:0x539=0x00
setup_var.efi IntelSetup:0x539
reset -s
```

Es clave usar **reset -s** para apagar el equipo por completo (es decir, un *cold boot*): el controlador IIO del procesador necesita un encendido en frío para reconfigurar el ancho de los *Root Ports*.

## Aciertos y problemas: PCIE3 vs. PCIE5

Tuve que ocupar los puertos PCIE3 y 5 para que el motherboard no los oculte, y ver con claridad qué número/ID tenían esos dos zócalos PCI-E. Para esto, coloqué un NVME (adaptador mediante) y una placa WiFi x1:

![Baseline de HWInfo]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/hwinfo64-nvme-realtek-en-pcie3.webp)

A partir del análisis del firmware **P3.40**, los *offsets* de bifurcación en **IntelSetup** se mapean de esta forma:

| Slot físico | Bloque IIO | Offset | Valor `Auto` | Valor `x4x4` / `x4x4x4x4` | Resultado real en pruebas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PCIE3** (2.º x16) | `IOU0` (`Root Port 2a`) | **0x531** | `0xFF` | `0x00` | Bloqueado: recorta a **x8** y solo detecta 1 NVMe |
| **PCIE5** (3.º x8) | `IOU2` (`Root Port 1`) | **0x539** | `0xFF` | `0x00` | Funciona: divide en dos puertos **x4** independientes |

En este baseline que realicé antes de modificar la NVRAM, ***HWiNFO64*** mostraba **PCIE3** (Root Port 2a) con un ancho máximo de x16 y **PCIE5** (Root Port 1) en modo x8, lo máximo a lo que llega.

![Línea base en HWiNFO64 con PCIE3 en x16 y PCIE5 en x8]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/hwinfo64-pcie3-x16-base.webp)

Al aplicar el valor **0x00** en el offset **0x531** (PCIE3), el comportamiento reveló el techo del firmware de ASRock: en lugar de bajar a x4, Root Port 2a quedó clavado en x8. Al intentar forzar **0x02** (equivalente a x8x4x4), el slot directamente dejó de detectar el SSD; y al probar **0x03** (`x8x8`) con dos NVMe en la tarjeta **4M2-X16**, nunca apareció Root Port 2c a pesar de probar todos los puertos en la placa bifurcadora.

![HWiNFO64 mostrando PCIE5 bifurcado en dos buses x4 y PCIE3 recortado a x8]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/hwinfo64-pcie3-prueba-x8x8-un-solo-nvme.webp)

Este mismo bloqueo ya había sido documentado en la placa hermana **ASRock X99 Extreme6/3.1** (que comparte exactamente los mismos offsets *0x531*, *0x535* y *0x539*). En un [hilo técnico de Win-Raid](https://winraid.level1techs.com/t/bifurcate-asrock-x99-extreme6-3-1/36465), varios usuarios confirmaron que, incluso con una tarjeta **ASUS Hyper M.2**, los slots **x16** nunca lograban ver más de un disco, mientras que el slot **PCIE5** (`x8`) levantaba ambos NVMe sin problemas. Algo similar se discutió en los [foros oficiales de ASRock](https://forum.asrock.com/x99-bifurcation_topic19897.html), donde quedó claro que las BIOS de escritorio de esa generación omitieron el soporte completo en `IOU0` e `IOU1`.

La explicación técnica es que en estas X99, **IOU2** (PCIE5) ya estaba contemplado en el firmware para conmutar y dividir sus líneas con el puerto **Ultra M.2** (y U.2 en la Extreme6), por lo que sus subpuertos *1a* y *1b* inicializan sin trabas. En cambio, **IOU0** (PCIE3) se pensó para multi-GPU y su rutina temprana (PEI) recorta o ignora los subpuertos secundarios.

## PCIE5 funcionando en x4x4

Dejando **0x531** (PCIE3) en *0xFF* (Auto, que ya es por default así) y **0x539** (PCIE5) en *0x00* (x4x4), la bifurcación en **PCIE5** trabaja de forma estable: HWiNFO64 muestra dos puertos independientes (`PCI Express x4 Bus #1` y `Bus #2`), permitiendo montar hasta 2 NVMe en **PCIE5** con la bifurcadora **4M2-X16** y sumar un **3.º NVMe en PCIE3** con un adaptador simple x4-a-M.2.

<video src="{{ '/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/victoria-con-los-dos-nvme-en-pcie5-bifurcado.mp4' | relative_url }}" width="100%" controls></video>

Para validar que no haya degradación de enlace ni errores de lectura/escritura al exigir los discos en simultáneo (algo importante al usar adaptadores pasivos sin *clock buffer*), se corrieron pruebas de superficie y diagnóstico con **Victoria 5.37** / **HDDScan**.

![Pruebas con HDDScan de ambos NVMEs]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/pruebas-hddscan-nvmes.png)

Vale aclarar que esta limitación en el segundo slot x16 (PCIE3) es propia de las BIOS comerciales de **ASRock X99** de aquella época. Si estás armando un homelab desde cero y buscás bifurcar un slot **x16** completo a **x4x4x4x4**, el panorama es mucho más favorable en varias motherboards chinas X99 más recientes (como modelos de **Huananzhi** o **Machinist**). En comunidades como [r/homelab en Reddit](https://www.reddit.com/r/homelab/comments/1iqcxh1/do_the_huananzhi_x99_motherboards_support_pcie/) hay reportes de usuarios que lograron habilitar la bifurcación en placas como la **Huananzhi X99-QD4** o **X99-BD4** mediante BIOS modificadas (aunque siempre conviene revisar si las líneas de red comparten recursos con los slots PCIe antes de comprar).

---

Sacarle el jugo a estos motherboards ASRock implica aceptar algunas mañas del firmware original, pero lograr **x4x4** estable en **PCIE5** con **setup_var.efi** resuelve el problema sin tener que flashear una BIOS modificada ni arriesgar la placa. 

![Puerto USB 2.0 en el PCB]({{ base.url }}/assets/posts/2026-12-19-bifurcacion-de-pcie-en-asrock-x99x-killer-fatality/puerto-usb-2-en-el-pcb.png)

> Para colmo, esta placa base tiene un USB 2.0, el cuál voy a usar seguramente usando para dejar un pendrive listo con las herramientas UEFI para volver a parchear la NVRAM, en caso de que tenga que hacerle un clear CMOS.

¿Ya probaste bifurcar algún slot en tu X99 o te encontraste con otro límite distinto en tu motherboard? ¡Contanos en los comentarios y nos vemos en la próxima!