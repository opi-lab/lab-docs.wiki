# Guía de Instalación - Cámara USB 3.0

**[1. Introducción.](#introduction)**
<br/>**[2. Configuración de la Cámara.](#setting)**
<br/>&nbsp;&nbsp;&nbsp;[2.1. Partes y Características.](#parts_features)
*<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.1.1. Cuerpo de la cámara.](#body_camera)*
*<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.1.2. Objetivo de la cámara.](#lens_camera)*
*<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.1.3. Montaje para trípode.](#tripod_mount)*
<br/>&nbsp;&nbsp;&nbsp;[2.2. Montaje Mecánico.](#mechanical_assembly)
<br/>&nbsp;&nbsp;&nbsp;[2.3. Conexiones Eléctricas.](#electrical_connections)
<br/>**[3. Software de Adquisición.](#acquisition)**
<br/>&nbsp;&nbsp;&nbsp;[3.1. Recomendaciones Iniciales.](#recommendations)
<br/>&nbsp;&nbsp;&nbsp;[3.2. Pylon Viewer.](#pylon)
*<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.2.1. Configuración inicial.](#pylon_config)*
<br/>&nbsp;&nbsp;&nbsp;[3.3. C++ (Visual Studio).](#c++)
*<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.2.1. Configuración inicial.](#c++_config)*
<br/>&nbsp;&nbsp;&nbsp;[3.4. MATLAB.](#matlab)
<br/>&nbsp;&nbsp;&nbsp;[3.5. LabVIEW.](#labview)

## 1. Introducción. <a name = "introduction"></a>

En la siguiente guía se explica de manera detallada la configuración inicial para una cámara USB 3.0 Vision. Se incluye una explicación del montaje mecánico, las conexiones eléctricas, y software de adquisición en Pylon Viewer, Visual Studio C++, MATLAB, LabVIEW.

## 2. Configuración de la Cámara. <a name = "setting"></a>

<p align="center"> <img src="https://i.imgur.com/H3fpWIu.png"> </p>

### 2.1. Partes y Características. <a name = "parts_features"></a>

#### 2.1.1. Cuerpo de la cámara. <a name = "body_camera"></a>

La cámara utilizada para el desarrollo de la presente guía es la [Basler acA1300-200um][1], integrada con un sensor CMOS PYTHON 1300, con una resolución de 1280x1024 px, que entrega 203 fps (frames per second) y es monocromática. Esta cámara cuenta con estándar de interfaz USB 3.0, por lo que requiere una conexión tipo USB. 

#### 2.1.2. Objetivo de la cámara. <a name = "lens_camera"></a>

La cámara implementada por defecto no viene con objetivo incorporado, por lo que se debe adquirir por separado y acoplarse. Se acopló un objetivo desarrollado por [Computar (M0814-MP2)][2], compatible con sensor ⅔”, distancia focal de 8 mm, campo de visión de 67.1°, apertura f1.4, y una montura de tipo C.

#### 2.1.3. Montaje para trípode. <a name = "tripod_mount"></a>

La placa adaptadora [Tripod Mount ace][3] viene incorporada con 4 tornillos que permite fijar la cámara Basler a un trípode o a una superficie. Este accesorio se adquiere por separado.

### 2.2. Montaje Mecánico. <a name = "mechanical_assembly"></a>

Al momento de colocar cualquier cámara en el sistema de visión armado, se deben apretar los tornillos en un determinado orden, y así garantizar la alineación óptima del dispositivo. El orden de ejecución depende del tipo de tornillos (M2 o M3) empleados en el esquema.

El diseño de la base de la cámara está compuesto por 4 tornillos M2 y 3 tornillos M3 (ver figura debajo), que pueden ser seleccionados (solamente una clase de tornillo) para adherir el dispositivo a uno de los soportes estandar, en éste caso al Tripod Mount ace descrito previamente. [El esquema de dimensiones y clasificación de tornillos][4] es el siguiente:

<p align="center"> <img src="https://i.imgur.com/tojN483.png"> </p> 

Es posible si los requerimientos del usuario lo exigen, diseñar un soporte personalizado que se adapte a las condiciones descritas en la figura superior, considerando la idea de que el módelo que se obtendrá debe ser similar al mostrado a continuación:

<p align="center"> <img src="https://i.imgur.com/r5sPdmn.png"> </p> 

### 2.3. Conexiones Eléctricas. <a name = "electrical_connections"></a>

La tecnología implementada corresponde a *USB3 Vision*, por lo que el suministro de corriente y voltaje se hace a través de un cable USB. Pero, la entrada de alimentación de la cámara no es la entrada convencional, por lo que será requerido utilizar un cable especial. 

El cable de alimentación utilizado es el [Cable USB 3.0, Micro B][5]. Se denomina así por el tipo de conectores que maneja, el primero se trata del conector USB 3.0 en el lado del PC que brinda una mayor velocidad de procesamiento, mientras que, el segundo corresponde a un conector Micro B con tornillos de bloqueo en el lado de la cámara.

Hay conectores localizados en la paste posterior de la carcasa, aparte del puerto *Micro B*, se ubica un conector de *6 pines* para acceder a las líneas de entrada y salida a la cámara, y en medio, un *indicador LED* de color verde que se activa cuando el dispositivo se enciende.

<p align="center"> <img src="https://i.imgur.com/KAdlbnd.png"> </p> 

El proceso de adquisición de imágenes controlado por el usuario solo requiere energizar a través de la conexión al computador. No obstante, si se desea sincronizar el disparo con un trigger externo, como sería el caso de un proyector u otra cámara, es necesario transmitir la señal de activación por el pin trigger-in y el pin tierra (*GND*) ubicados en la zona posterior.

Un esquema con las conexiones eléctricas descritas previamente (*sincronización de señal de activación*) para la cámara USB 3.0 es el siguiente:

<p align="center"> <img src="https://i.imgur.com/ZmPRVrm.png"> </p> 

<!--- REFERENCIAS BIBLIOGRÁFICAS & WEBGRÁFICAS (PRODUCTOS, DEFINICIONES, ETC). -->

[1]: https://www.baslerweb.com/en/products/cameras/area-scan-cameras/ace/aca1300-200um/ "Basler ace acA1300-200um - Area Scan Camera"

[2]: https://computar.com/product/552/M0814-MP2 "M0814-MP2: Manual Iris - Megapixel Monofocal Lenses - Products: Computar"

[3]: https://www.baslerweb.com/en/products/vision-components/additional-accessories/tripod-mount-ace/ "Tripod Mount ace - Camera Mount Adapter"

[4]: https://www.baslerweb.com/en/sales-support/downloads/document-downloads/basler-ace-usb3-c-mount-cad-technical-drawing/ "Basler ace USB3, C-Mount - CAD / Technical Drawing | Basler"

[5]: https://www.baslerweb.com/en/products/vision-components/cable/cable-usb-3-0-micro-b-screw-lock-a-3-m/ "Cable USB 3.0, Micro B screw lock/A, 3 m - Data Cable"