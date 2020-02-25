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

En la siguiente guía se explica de manera detallada la configuración inicial para una cámara USB 3.0. Se incluye una explicación del montaje mecánico, las conexiones eléctricas, y software de adquisición en Pylon Viewer, Visual Studio C++, MATLAB, LabVIEW.

## 2. Configuración de la Cámara. <a name = "setting"></a>

<p align="center"> <img src="https://imgur.com/BJkqJGX.png"> </p>

<!--- SINTAXIS UTILIZADA PARA HACER COMENTARIOS! (NO APARECEN EN EL RESULTADO). -->
<!--- ![Three Perspective - Camera GigE Vision](https://i.imgur.com/AZcZ5DM.png) -->

### 2.1. Partes y Características. <a name = "parts_features"></a>

#### 2.1.1. Cuerpo de la cámara. <a name = "body_camera"></a>
La cámara utilizada para el desarrollo de la presente guía es la Basler [acA1300-200um][1], integrada con un sensor CMOS PYTHON 1300, con una resolución de 1280x1024 px, que entrega 203 fps (frames per second) y es monocromática. Esta cámara cuenta con estándar de interfaz USB 3.0, por lo que requiere una conexión tipo USB. 

#### 2.1.2. Objetivo de la cámara. <a name = "lens_camera"></a>

La cámara implementada por defecto no viene con objetivo incorporado, por lo que se debe adquirir por separado y acoplarse. Se acopló un objetivo desarrollado por Computar [(M0814-MP2)][2], compatible con sensor ⅔”, distancia focal de 8 mm, campo de visión de 67.1°, apertura f1.4, y una montura de tipo C. 

#### 2.1.3. Montaje para trípode. <a name = "tripod_mount"></a>

La placa adaptadora [Tripod Mount ace][3] viene incorporada con 4 tornillos que permite fijar la cámara Basler a un trípode o a una superficie. Este accesorio se adquiere por separado.

### 2.2. Montaje Mecánico. <a name = "mechanical_assembly"></a>

Al momento de colocar cualquier cámara en el sistema de visión armado, se deben apretar los tornillos en un determinado orden, y así garantizar la alineación óptima del dispositivo. El orden de ejecución depende del tipo de tornillos (M2 o M3) empleados en el esquema.

El diseño de la base de la cámara está compuesto por 4 tornillos M2 y 3 tornillos M3 (ver figura debajo), que pueden ser seleccionados (solamente una clase de tornillo) para adherir el dispositivo a uno de los soportes estándar, en éste caso al Tripod Mount ace descrito previamente. [El esquema de dimensiones y clasificación de tornillos][4]  es el siguiente:

<p align="center"> <img src="https://imgur.com/GEiumZh.png"> </p> 

Es posible si los requerimientos del usuario lo exigen, diseñar un soporte personalizado que se adapte a las condiciones descritas en la figura superior, contemplando la idea de que el modelo que se obtendrá debe ser similar al mostrado a continuación:

<p align="center"> <img src="https://imgur.com/obbaRwi.png" class = "img-responsive" height = "320" width = "600" alt = ""> </p> 

### 2.3. Conexiones Eléctricas. <a name = "electrical_connections"></a>

La tecnología implementada corresponde a USB3 Vision, por lo que el suministro de corriente y voltaje se hace a través de un cable USB. Pero, la entrada de alimentación de la cámara no es la entrada convencional, por lo que será requerido utilizar un cable especial. 

El cable de alimentación utilizado es el Cable USB 3.0, Micro B. Se denomina así por el tipo de conectores que maneja, el primero se trata del conector USB 3.0 en el lado del PC que brinda una mayor velocidad de procesamiento, mientras que, el segundo corresponde a un conector Micro B con tornillos de bloqueo en el lado de la cámara.

Hay conectores localizados en la paste posterior de la carcasa, aparte del puerto Micro B, se ubica un conector de 6 pines para acceder a las líneas de entrada y salida a la cámara, y en medio, un indicador LED de color verde que se activa cuando el dispositivo se enciende. 

<!--- <a href="https://www.tp-link.com/us/business-networking/accessory/tl-poe150s/" title="TL-POE150S | PoE Injector | TP-Link">PoE Injector</a> -->

El [PoE Injector TL-POE150S][5] se encarga de inyectar la corriente eléctrica al cable Ethernet, quien transmitirá la información de datos y la señal de alimentación hasta el dispositivo final. Si la IP de la cámara no soporta tecnología PoE, se requerirá el uso de un splitter PoE externo.

El proceso de adquisición de imágenes controlado por el usuario solo requiere energizar a través del cable de red precedido por el PoE Injector, quien a su vez es alimentado por un adaptador a través de la terminal DC. No obstante, si se desea sincronizar el disparo con un trigger externo, como sería el caso de un proyector u otra cámara, es necesario transmitir la señal de activación por el pin trigger-in y el pin tierra (GND) ubicados en la zona posterior.

Un esquema con las conexiones eléctricas descritas previamente (sincronización de señal de activación) para la cámara es el siguiente:

<p align="center"> <img src="https://imgur.com/Bd6bLHv.png" class = "img-responsive" height = "170" width = "600" alt = ""> </p> 

## 3. Software de Adquisición. <a name = "acquisition"></a>
En este apartado de la guía se explica de manera detallada las configuraciones iniciales para la adquisición utilizando la cámara GigE, en los entornos de desarrollo de Pylon Viewer, Visual Studio C++, MATLAB, y LabVIEW.
> Este apartado de la guía fue diseñado utilizando un sistema operativo Windows.

### 3.1. Recomendaciones iniciales. <a name = "recommendations"></a>
A continuación, se muestran algunas recomendaciones iniciales antes de realizar la adquisición con la cámara GigE:
* Desactivar el Firewall para la conexión de red dedicada a la cámara. (Panel de control → Sistema y seguridad → Firewall de Windows → Desactivar Firewall de Windows.)
* Actualizar el controlador de red a su última versión.
* Disponibilidad del adaptador de red Gigabit Ethernet dedicado a la cámara y que admita jumbo frames, por lo menos debe tener la capacidad de transmitir 1500 bytes de carga útil (usualmente comprenden valores máximos entre 4000 y 9000 bytes).

### 3.2. Pylon Viewer. <a name = "pylon"></a>
Pylon Viewer es una plataforma compuesta por un SDK y un conjunto de controladores y herramientas que permiten la utilización de las cámaras Basler (GigE o USB). Pylon Viewer se puede descargar de manera gratuita en la página de Basler. Es importante instalarlo en modo desarrollador y seleccionar la interfaz GigE.

#### 3.2.1. Configuración inicial. <a name = "pylon_config"></a>
Para que el computador pueda detectar y trabajar correctamente con la cámara GigE, se debe configurar la dirección IP del adaptador de red y de la cámara. La configuración recomendada se detalla a continuación paso por paso:
1. Conecte la cámara al computador como se indica en el apartado de conexiones eléctricas. Luego, abra Pylon Viewer y en la ventana de herramientas seleccione el apartado de configuración IP como se muestra a continuación.
<p align="center"> <img src="https://i.imgur.com/208Nh4g.png"> </p>
2. En la ventana de configuración IP, seleccione la cámara GigE para revisar su dirección IP y la máscara de subred como se muestra a continuación.
<p align="center"> <img src="https://i.imgur.com/382UQVb.png"</p>

> Se puede observar que para la cámara Basler acA 1300-6 la dirección IP es **169.254.115.94** y su máscara de subred es **255.255.0.0**.

3. Abra la ventana de conexiones de red en el panel de control. Para entrar rápidamente, presione las teclas **Windows + R**, escriba el comando *ncpa.cpl* y presione aceptar.

4. Encuentre la conexión para su adaptador de red que se utiliza con la cámara.

5. Haga clic derecho en el nombre de la conexión y seleccione propiedades en el menú contextual como se muestra a continuación.

<p align="center"> <img src="https://i.imgur.com/QUWivgZ.png"> </p>

6. En la ventana de propiedades de Ethernet, asegúrese que el controlador de Pylon GigE y el protocolo de internet versión 4 (IPv4), están marcados/habilitados como se muestra en la siguiente imagen.

<p align="center"> <img src="https://i.imgur.com/TbpWRnJ.png"> </p>

7. Abra el panel de propiedades del protocolo de Internet IPv4, seleccione la casilla que dice “Usar la siguiente dirección IP” y copie la misma dirección IP y máscara de subred de la cámara GigE que se muestra en el paso 2, y presione aceptar.

<p align="center"> <img src="https://i.imgur.com/qeYV2mX.png"> </p>

8. Abra Pylon Viewer, en el apartado de dispositivos seleccione la cámara a utilizar (en este caso es la Basler acA1300-6) y seleccione el botón “Open device” al lado del botón “Save”, como se muestra a continuación.

<p align="center"> <img src="https://i.imgur.com/Yz6Smdg.png"> </p>

9. Presione el botón “Single Shot” para capturar una imagen con la cámara.

### 3.3. C++ (Visual Studio). <a name = "c++"></a>

Microsoft Visual Studio es un entorno de desarrollo integrado (IDE) capaz de integrarse a sistemas operativos Windows, Linux y Mac OS. Es compatible con múltiples lenguajes de programación, tales como C++, C#, Visual Basic, Java, Python, Ruby, PHP, entre otros.

Visual C++ se encarga del desarrollo de aplicaciones creadas en C y C++ específicamente en Windows OS. Incluye una serie de bibliotecas, un compilador propio y una gama de herramientas, con la posibilidad de extenderse a través de las configuraciones apropiadas. 

#### 3.3.1. Configuración inicial. <a name = "c++_config"></a>

Implementar la sintaxis del lenguaje C++ en el IDE de Visual Studio requiere una serie de configuraciones previas de modo que se enlacen las nuevas librerías y paquetes de Pylon que permiten controlar las acciones a ejecutar por la cámara Basler GigE. Las instrucciones que se deben seguir para la creación de una solución funcional son las siguientes:

1. Inicialmente, se debe dirigir a la plataforma oficial web de [Microsoft Visual Studio][6] y seleccionar la etiqueta Descargar Visual Studio Community 2019, dependiendo del año será la versión disponible, así que el usuario tiene la libertad de elegir el de su preferencia. Para el desarrollo del proyecto descrito aquí se utilizó la versión 2017.

2. Una vez se ha descargado, se debe hacer doble click sobre el archivo ejecutable (abrir como administrador), donde empezará a cargar una barra de proceso verde, que al finalizar pide autorización para ingresar al asistente *Visual Studio Installer*, diríjase a la pestaña de disponibles y escoja la versión definitiva (en la imagen de abajo se puede ver que la versión 2019 no está disponible por restricciones del sistema operativo, por lo que se escoge la 2017.)

<p align="center"> <img src="https://i.imgur.com/plMR3QB.png" class = "img-responsive" height = "358" width = "570" </p> 

3. Luego de presionar el botón de iniciar, se visualiza la página de inicio, en donde se dirige a la pestaña de *Nuevo*, y se selecciona la opción de *Proyecto (Ctrl + Shift + N)* para configurar nuestra primera solución, así:

<p align="center"> <img src="https://i.imgur.com/GgxryVO.png" class = "img-responsive" height = "332" width = "633"> </p> 

4. Al seleccionar un nuevo proyecto, una nueva ventana desplegable aparecerá, en ella se debe establecer etiquetas como el nombre de la solución, el tipo de aplicación, y la ubicación dentro del ordenador. La casilla para la creación del nuevo directorio se marca para evitar desorden a la hora de insertar los nuevos ficheros en la carpeta de destino, y es importante recordar que debe estar posicionado sobre la pestaña de Visual C++.

<p align="center"> <img src="https://i.imgur.com/PlcP8um.png" class = "img-responsive" height = "414" width = "677"> </p>

5. Después de pulsar el botón *Aceptar*, el programa se encarga de generar una nueva solución para un proyecto vacío, dentro de la cuál no habrá archivos añadidos, por lo que se procederá a crear un fichero *“main.cpp (Ctrl + Shift + A)”*, dónde se asignará el método principal, posteriormente, seleccionará la pestaña *Proyecto* en la cinta de herramientas, y dirigirse hasta *Propiedades* y hacer click.

<p align="center"> <img src="https://i.imgur.com/y8EREtW.png" class = "img-responsive" height = "339" width = "778"> </p>

6. Al salir el menú desplegable con las propiedades del proyecto, se deben seguir las instrucciones establecidas por la guía de programación de Pylon, que sirven para compilar correctamente una aplicación de 32 bits, aunque a través de modificaciones avanzadas puede variarse la configuración predeterminada. 

a) Para configurar proyectos de lanzamiento (release) y depuración (debug) agregue los siguientes directorios de inclusión: (Propiedades de configuración → C++ → General → Directorios de inclusión adicionales). Edite el recuadro y coloque: ***$(PYLON_DEV_DIR)\include***;

b) Agregue los siguientes directorios de bibliotecas para los proyectos de lanzamiento y depuración: (Propiedades de configuración → Vinculador → General → Directorios de bibliotecas adicionales). Edite el recuadro y coloque: ***$(PYLON_DEV_DIR)\lib\Win32;***

> *PYLON_DEV_DIR* es un comando que almacena la ruta de instalación del modo desarrollador de Pylon (Pylon Development).

c) Habilite la información del tipo en tiempo de ejecución para configurar proyectos de lanzamiento y depuración: (Propiedades de configuración → Idioma → Habilitar información de tipo en tiempo de ejecución). Despliegue la lista y seleccione la opción: ***SI(/GR)***.

d) Habilite las excepciones de C++ para proyectos de lanzamiento y depuración: (Propiedades de configuración → C++ → Generación de código → Habilitar excepciones de C++). Por defecto el parámetro está configurado: ***SI(/EHsc)***.

> Debe realizar estos procedimientos para todas las configuraciones y plataformas.

7. Después de aplicar y aceptar todos los cambios realizados, se procede a comprobar la existencia de las librerías dentro del entorno de la solución diseñada, a través de la directiva de preprocesador C++ *“#include”* y escribir *“pylon”* dentro de paréntesis angulares. El IDE nos brindará una lista desplegable con los métodos disponibles.

### 3.4. MATLAB. <a name = "matlab"></a>
Matlab es un entorno de desarrollo numérico que permite la programación a través de un lenguaje propio, el cual permite desarrollar aplicaciones de adquisición y procesamiento de imágenes. A continuación se detallan las configuraciones iniciales y la instalación de los paquetes requeridos para utilizar la cámara GigE.

1. Abra Matlab y diríjase a la sección de Home, luego seleccione “Get Add-Ons”.
<p align="center"> <img src="https://imgur.com/d7wReTW.png"> </p>

2. En la ventana de Add-Ons Explorer busque el toolbox de adquisición con hardware GigE Vision *(Installed Image Acquisition Toolbox Support Package for GigE Vision Hardware)*, luego haga clic en descargar e instalar.

3. En la ventana de comandos de Matlab escriba el comando *imaqtool*, para abrir la herramienta de adquisición de imágenes.

4. En la herramienta de adquisición de imágenes, seleccione la cámara GigE y elija un formato de adquisición.

<p align="center"> <img src="https://imgur.com/Rhl0hZv.png"> </p>

5. En el panel *preview* seleccione “Start Preview” para visualizar la imagen de la cámara, y “Start Acquisition” para adquirir una imagen.

<p align="center"> <img src="https://imgur.com/RbwwDYw.png"> </p>

### 3.5. LabVIEW. <a name = "labview"></a>
LabView es una plataforma o entorno que permite realizar programación gráfica a través de bloques, y diseñar interfaces gráficas para el usuario de manera sencilla. Además, permite desarrollar software con aplicaciones en visión artificial a través del módulo “Vision Development”. A continuación se detallan las configuraciones para utilizar la cámara GigE con LabView:

1. Entre a la aplicación de LabView “NI MAX” y en la sección de dispositivos e interfaces seleccione la cámara GigE.

<p align="center"> <img src="https://imgur.com/zZHRWRw.png"> </p>

2. Seleccione “Atributos de adquisición” como se muestra a continuación. Modifique el valor de “Packet Size” a un valor menor que el Jumbo Packet.

<p align="center"> <img src="https://imgur.com/Tgigm0I.png"> </p>

> Se recomienda un valor de 1500 bytes.

<!--- REFERENCIAS BIBLIOGRÁFICAS & WEBGRÁFICAS (PRODUCTOS, DEFINICIONES, ETC). -->

[1]: https://www.baslerweb.com/en/products/cameras/area-scan-cameras/ace/aca1300-200um/

[2]: https://computar.com/product/552/M0814-MP2

[3]: https://www.baslerweb.com/en/products/vision-components/additional-accessories/tripod-mount-ace/ "Tripod Mount ace - Camera Mount Adapter"

[4]: https://www.baslerweb.com/en/sales-support/downloads/document-downloads/basler-ace-usb3-c-mount-cad-technical-drawing/

[5]: https://www.tp-link.com/us/business-networking/accessory/tl-poe150s/ "TL-POE150S | PoE Injector | TP-Link"

[6]: https://visualstudio.microsoft.com/es "IDE de Visual Studio, editor de código, Azure DevOps y App Center - Visual Studio"