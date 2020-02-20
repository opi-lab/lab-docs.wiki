# Guía de Instalación - Cámara GigE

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
<br/>&nbsp;&nbsp;&nbsp;[3.4. MATLAB.](#matlab)
<br/>&nbsp;&nbsp;&nbsp;[3.5. LabVIEW.](#labview)

## 1. Introducción. <a name = "introduction"></a>

En la siguiente guía se explica de manera detallada la configuración inicial para una cámara GigE Vision. Se incluye una explicación del montaje mecánico, las conexiones eléctricas, y software de adquisición en Pylon Viewer, Visual Studio C++, MATLAB, LabVIEW.

## 2. Configuración de la Cámara. <a name = "setting"></a>

<p align="center"> <img src="https://i.imgur.com/B6qqhCr.png"> </p>

<!--- SINTAXIS UTILIZADA PARA HACER COMENTARIOS! (NO APARECEN EN EL RESULTADO). -->
<!--- ![Three Perspective - Camera GigE Vision](https://i.imgur.com/AZcZ5DM.png) -->

### 2.1. Partes y Características. <a name = "parts_features"></a>

#### 2.1.1. Cuerpo de la cámara. <a name = "body_camera"></a>
La cámara utilizada para el desarrollo de la presente guía es la [Basler acA1300-60gm][1], integrada con un sensor CMOS e2v EV76C560, con una resolución de 1282 px X 1026 px, que entrega 60 fps (frames per second) y es monocromática. Esta cámara cuenta con estándar de interfaz GigE Vision, por lo que requiere una conexión tipo Ethernet.

#### 2.1.2. Objetivo de la cámara. <a name = "lens_camera"></a>

La cámara implementada por defecto no trae un objetivo incorporado, por lo que se debe adquirir por separado y acoplarse. Se acopló un objetivo fabricado por [Edmund Optics][2], modelo # 58001, distancia focal de 12 mm, campo de visión con formato de sensor máximo de 41.4°, apertura f1.8, y está conformado por una serie de lentes de distancia focal fija. 

#### 2.1.3. Montaje para trípode. <a name = "tripod_mount"></a>

La placa adaptadora [Tripod Mount ace][3] viene incorporada con 4 tornillos que permite fijar la cámara Basler a un trípode o a una superficie. Este accesorio se adquiere por separado.

### 2.2. Montaje Mecánico. <a name = "mechanical_assembly"></a>

Al momento de colocar cualquier cámara en el sistema de visión armado, se deben apretar los tornillos en un determinado orden, y así garantizar la alineación óptima del dispositivo. El orden de ejecución depende del tipo de tornillos (M2 o M3) empleados en el esquema.

El diseño de la base de la cámara está compuesto por 4 tornillos M2 y 3 tornillos M3 (ver figura debajo), que pueden ser seleccionados (solamente una clase de tornillo) para adherir el dispositivo a uno de los soportes estandar, en éste caso al Tripod Mount ace descrito previamente. [El esquema de dimensiones y clasificación de tornillos][4] es el siguiente:

<p align="center"> <img src="https://i.imgur.com/fYJv0Lf.png"> </p> 

Es posible si los requerimientos del usuario lo exigen, diseñar un soporte personalizado que se adapte a las condiciones descritas en la figura superior, contemplando la idea de que el módelo que se obtendrá debe ser similar al mostrado a continuación:

<p align="center"> <img src="https://i.imgur.com/barAG6T.png" class = "img-responsive" height = "300" width = "550" alt = ""> </p> 

### 2.3. Conexiones Eléctricas. <a name = "electrical_connections"></a>

Al implementar la tecnología Gigabit Ethernet, el suministro de corriente y voltaje para una cámara GigE debe hacerse a través de este tipo de cable, sin embargo, se debe cumplir con unos requerimientos eléctricos específicos, que se pueden suplir a través de un [PoE Injector][5] (Power over Ethernet), que es capaz de entregar la alimentación necesaria para operar correctamente. 

<!--- <a href="https://www.tp-link.com/us/business-networking/accessory/tl-poe150s/" title="TL-POE150S | PoE Injector | TP-Link">PoE Injector</a> -->

El PoE Injector TL-POE150S se encarga de inyectar la corriente eléctrica al cable Ethernet, quien transmitira la información de datos y la corriente eléctrica hasta el dispositivo final. Si la IP de la cámara no soporta tecnología PoE, se requerira el uso de un splitter PoE externo.

El proceso de adquisición de imagenes controlado por el usuario solo requiere energizar a través del cable de red precedido por el PoE Injector, quien a su vez es alimentado por un adaptador a través de la terminal DC. No obstante, si se desea sincronizar el disparo con un trigger externo, como sería el caso de un proyector u otra cámara, es necesario transmitir la señal de activación por el pin trigger-in y el pin tierra (GND) ubicados en la zona posterior.

Un esquema con las conexiones eléctricas descritas previamente (sincronización de señal de activación) para la cámara es el siguiente:

<p align="center"> <img src="https://i.imgur.com/bIlSl9a.png" class = "img-responsive" height = "180" width = "600" alt = ""> </p> 


## 3. Software de Adquisición. <a name = "acquisition"></a>
En este apartado de la guía se explica de manera detallada las configuraciones iniciales para la adquisición utilizando la cámara GigE, en los entornos de desarrollo de Pylon Viewer, Visual Studio C++, MATLAB, y LabVIEW.
> Este apartado de la guía fue diseñado utilizando un sistema operativo Windows.

### 3.1. Recomendaciones iniciales. <a name = "recommendations"></a>
A continuación, se muestran algunas recomendaciones iniciales antes de realizar la adquisición con la cámara GigE:
* Desactivar el Firewall para la conexión de red dedicada a la cámara. (Panel de control → Sistema y seguridad → Firewall de Windows → Desactivar Firewall de Windows.)
* Actualizar el controlador de red a su última versión.
* Disponibilidad del adaptador de red Gigabit Ethernet dedicado a la cámara que admita jumbo frames, por lo menos debe tener la capacidad de transmitir 1500 bytes de carga útil (usualmente comprenden valores máximos entre 4000 y 9000 bytes).

### 3.2. Pylon Viewer. <a name = "pylon"></a>
Pylon Viewer es una plataforma compuesta por un SDK y un conjunto de controladores y herramientas que permiten la utilización de las cámaras Basler (GigE o USB). Pylon Viewer se puede descargar de manera gratuita en la página de Basler. Es importante instalarlo en modo desarrollador y seleccionar la interfaz GigE.

#### 3.2.1. Configuración inicial. <a name = "pylon_config"></a>
Para que el computador pueda detectar y trabajar correctamente con la cámara GigE, se debe configurar la dirección IP del adaptador de red y de la cámara. La configuración recomendada se detalla a continuación paso por paso:
1. Conecte la cámara al computador como se indica en el apartado de conexiones eléctricas. Luego, abra Pylon Viewer y en la ventana de herramientas seleccione el apartado de configuración IP como se muestra a continuación.
<p align="center"> <img src="https://i.imgur.com/208Nh4g.png"> </p>
2. En la ventana de configuración IP, seleccione la cámara GigE para revisar su dirección IP y la máscara de subred como se muestra a continuación.
<p align="center"> <img src="https://i.imgur.com/382UQVb.png" class = "img-responsive" height = "340" width = "620" alt = ""> </p>

> Se puede observar que para la cámara Basler acA 1300-6 la dirección IP es **169.254.115.94** y su marcara de subred es **255.255.0.0**.

3. Abra la ventana de conexiones de red en el panel de control. Para entrar rápidamente, presione las teclas **Windows + R**, copie el comando *ncpa.cpl* y presiona aceptar.

4. Encuentre la conexión para su adaptador de red que se usa con la cámara.

5. Haga clic derecho en el nombre de la conexión y seleccione propiedades en el menú contextual como se muestra a continuación.

<p align="center"> <img src="https://i.imgur.com/QUWivgZ.png"> </p>

6. En la ventana de propiedades de Ethernet, asegúrese que el controlador de Pylon GigE y el protocolo de internet versión 4 (IPv4), están marcados/habilitados como se muestra en la siguiente imagen.

<p align="center"> <img src="https://i.imgur.com/TbpWRnJ.png"> </p>

7. Abra el panel de propiedades del protocolo de Internet IPv4, seleccione la casilla que dice “Usar la siguiente dirección IP” y copie la misma dirección IP y máscara de red de la cámara GigE que se muestra en el paso 2, y presione aceptar.

<p align="center"> <img src="https://i.imgur.com/qeYV2mX.png"> </p>

8. Abra Pylon Viewer, en el apartado de dispositivos seleccione la cámara a utilizar (en este caso es la Basler acA1300-6) y seleccione el botón “Open device” al lado del botón “Save”, como se muestra a continuación.

<p align="center"> <img src="https://i.imgur.com/Yz6Smdg.png"> </p>

9. Presione el botón “Single Shot” para capturar una imagen con la cámara.

### 3.3. C++ (Visual Studio). <a name = "c++"></a>

### 3.4. MATLAB. <a name = "matlab"></a>

### 3.5. LabVIEW. <a name = "labview"></a>
LabView es una plataforma o entorno que permite realizar programación gráfica a través de bloques, y diseñar interfaces gráficas para el usuario de manera sencilla. Además, permite desarrollar software con aplicaciones en visión artificial a través del módulo “Vision Development”. A continuación se detallan las configuraciones para utilizar la cámara GigE con LabView:

1. Entre a la aplicación de  LabView “NI MAX” y en la sección de dispositivos e interfaces seleccione la cámara GigE, luego seleccione “Atributos de adquisición” como se muestra a continuación.
2. Modifique el valor de “Packet Size” a un valor menor que el Jumbo Packet.

> Se recomienda un valor de 1500.



<!--- REFERENCIAS BIBLIOGRÁFICAS & WEBGRÁFICAS (PRODUCTOS, DEFINICIONES, ETC). -->

[1]: https://www.baslerweb.com/en/products/cameras/area-scan-cameras/ace/aca1300-60gm/ "Basler ace acA1300-60gm - Area Scan Camera"

[2]: https://www.edmundoptics.com/p/12mm-c-series-fixed-focal-length-lens/14949/ "12mm C Series Fixed Focal Length Lens | Edmund Optics"

[3]: https://www.baslerweb.com/en/products/vision-components/additional-accessories/tripod-mount-ace/ "Tripod Mount ace - Camera Mount Adapter"

[4]: https://www.baslerweb.com/en/sales-support/downloads/document-downloads/basler-ace-gige-cs-mount-cad-technical-drawing/ "Basler ace GigE, CS-Mount - CAD / Technical Drawing | Basler"

[5]: https://www.tp-link.com/us/business-networking/accessory/tl-poe150s/ "TL-POE150S | PoE Injector | TP-Link"