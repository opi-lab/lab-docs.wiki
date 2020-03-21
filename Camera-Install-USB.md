<h1 align = "center"> Guía de Instalación - Cámara USB 3.0 </h1>

**[1. Introducción.](#introduction)**
<br/>**[2. Configuración de la Cámara.](#setting)**
<br/>&nbsp;&nbsp;&nbsp;[2.1. Partes y Características.](#parts_features)
*<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.1.1. Cuerpo de la cámara.](#body_camera)*
*<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.1.2. Objetivo de la cámara.](#lens_camera)*
*<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.1.3. Montaje para trípode.](#tripod_mount)*
<br/>&nbsp;&nbsp;&nbsp;[2.2. Montaje Mecánico.](#mechanical_assembly)
<br/>&nbsp;&nbsp;&nbsp;[2.3. Conexiones Eléctricas.](#electrical_connections)
<br/>**[3. Software de Adquisición.](#acquisition)**
<br/>&nbsp;&nbsp;&nbsp;[3.1. Pylon Viewer.](#pylon)
*<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.2.1. Configuración inicial.](#pylon_config)*
<br/>&nbsp;&nbsp;&nbsp;[3.2. C++ (Visual Studio).](#c++)
*<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.2.1. Configuración inicial.](#c++_config)*
<br/>&nbsp;&nbsp;&nbsp;[3.3. MATLAB.](#matlab)
<br/>&nbsp;&nbsp;&nbsp;[3.4. LabVIEW.](#labview)

<h2 align = "center"> 1. Introducción. </h2> <a name = "introduction"></a>

<p align = "justify"> En la siguiente guía se explica de manera detallada la configuración inicial para una cámara USB 3.0 Vision. Se incluye una explicación del montaje mecánico, las conexiones eléctricas, y software de adquisición en Pylon Viewer, Visual Studio C++, MATLAB, LabVIEW. </p>

<h2 align = "center"> 2. Configuración de la Cámara. </h2> <a name = "setting"></a>

<p align="center"> <img src="https://imgur.com/BJkqJGX.png"> </p>

<!--- SINTAXIS UTILIZADA PARA HACER COMENTARIOS! (NO APARECEN EN EL RESULTADO). -->
<!--- ![Five Perspective - Camera GigE Vision](https://i.imgur.com/AZcZ5DM.png) -->

### 2.1. Partes y Características. <a name = "parts_features"></a>

#### 2.1.1. Cuerpo de la cámara. <a name = "body_camera"></a>
<p align = "justify"> La cámara utilizada para el desarrollo de la presente guía es la Basler <a href = "https://www.baslerweb.com/en/products/cameras/area-scan-cameras/ace/aca1300-200um/" title = "Basler ace acA1300-200um | Area Scan Cameras">acA1300-200um<a/>, integrada con un sensor CMOS PYTHON 1300, con una resolución de 1280x1024 px, que entrega 203 fps (frames per second) y es monocromática. Esta cámara cuenta con estándar de interfaz USB 3.0, por lo que requiere una conexión tipo USB. </p>

#### 2.1.2. Objetivo de la cámara. <a name = "lens_camera"></a>

<p align = "justify"> La cámara implementada por defecto no viene con objetivo incorporado, por lo que se debe adquirir por separado y acoplarse. Se acopló un objetivo desarrollado por Computar <a href = "https://computar.com/product/552/M0814-MP2" title = "M0814-MP2: Manual Iris: Megapixel Monofocal Lenses: Products: Computar">(M0814-MP2)<a/>, compatible con sensor ⅔”, distancia focal de 8 mm, campo de visión de 67.1°, apertura f1.4, y montura de tipo C. </p>

#### 2.1.3. Montaje para trípode. <a name = "tripod_mount"></a>

<p align = "justify"> La placa adaptadora <a href = "https://www.baslerweb.com/en/products/vision-components/additional-accessories/tripod-mount-ace/" title = "Tripod Mount Ace - Camera Mount Adapter">Tripod Mount Ace<a/> viene incorporada con 4 tornillos que permite fijar la cámara Basler a un trípode o a una superficie. Este accesorio se adquiere por separado. </p>

### 2.2. Montaje Mecánico. <a name = "mechanical_assembly"></a>

<p align = "justify"> Al momento de colocar cualquier cámara en el sistema de visión armado, se deben apretar los tornillos en un determinado orden, y así garantizar la alineación óptima del dispositivo. El orden de ejecución depende del tipo de tornillos (M2 o M3) empleados en el esquema. </p>

<p align = "justify"> El diseño de la base de la cámara está compuesto por 4 tornillos M2 y 3 tornillos M3 (ver figura debajo), que pueden ser seleccionados (solamente una clase de tornillo) para adherir el dispositivo a uno de los soportes estándar, en éste caso al Tripod Mount ace descrito previamente. El <a href = "https://www.baslerweb.com/en/sales-support/downloads/document-downloads/basler-ace-usb3-c-mount-cad-technical-drawing/" title = "Basler ace USB3, C-Mount - CAD / Technical Drawing | Basler">esquema de dimensiones y clasificación de tornillos</a> es el siguiente: </p>

<p align="center"> <img src="https://imgur.com/GEiumZh.png"> </p> 

<p align = "justify"> Es posible si los requerimientos del usuario lo exigen, diseñar un soporte personalizado que se adapte a las condiciones descritas en la figura superior, contemplando la idea de que el modelo que se obtendrá debe ser similar al mostrado a continuación: </p>

<p align="center"> <img src="https://imgur.com/obbaRwi.png" class = "img-responsive" height = "320" width = "600" alt = ""> </p> 

### 2.3. Conexiones Eléctricas. <a name = "electrical_connections"></a>

<p align = "justify"> La tecnología implementada corresponde a USB3 Vision, por lo que el suministro de corriente y voltaje se hace a través de un cable USB. Pero, la entrada de alimentación de la cámara no es la entrada convencional, por lo que será requerido utilizar un cable especial. </p>

<p align = "justify"> El cable de alimentación utilizado es el <a href = "https://www.baslerweb.com/en/products/vision-components/cable/cable-usb-3-0-micro-b-screw-lock-a-3-m/" title = "Cable USB 3.0, Micro B screw lock/A, 3 m - Data Cable">Cable USB 3.0, Micro B</a>. Se denomina así por el tipo de conectores que maneja, el primero se trata del conector USB 3.0 en el lado del PC que brinda una mayor velocidad de procesamiento, mientras que, el segundo corresponde a un conector Micro B con tornillos de bloqueo en el lado de la cámara. </p>

<p align = "justify"> Hay conectores localizados en la paste posterior de la carcasa, aparte del puerto *Micro B*, se ubica un conector de *6 pines* para acceder a las líneas de entrada y salida a la cámara, y en medio, un *indicador LED* de color verde que se activa cuando el dispositivo se enciende. </p> 

<p align="center"> <img src="https://imgur.com/mrdz8Aq.png"> </p> 

<p align = "justify"> El proceso de adquisición de imágenes controlado por el usuario solo requiere energizar a través de la conexión al computador. No obstante, si se desea sincronizar el disparo con un trigger externo, como sería el caso de un proyector u otra cámara, es necesario transmitir la señal de activación por el pin trigger-in y el pin tierra (GND) ubicados en la zona posterior. </p>

<p align = "justify"> Un esquema con las conexiones eléctricas descritas previamente (sincronización de señal de activación) para la cámara USB 3.0 es el siguiente: </p>

<p align="center"> <img src="https://imgur.com/yzgrbAH.png" class = "img-responsive" height = "180" width = "600" alt = ""> </p> 

## 3. Software de Adquisición. <a name = "acquisition"></a>

<p align = "justify"> En este apartado de la guía se explica de manera detallada las configuraciones iniciales para la adquisición utilizando la cámara GigE, en los entornos de desarrollo de Pylon Viewer, Visual Studio C++, MATLAB, y LabVIEW. </p>

> Este apartado de la guía fue diseñado utilizando un sistema operativo `Windows`.

### 3.1. Pylon Viewer. <a name = "pylon"></a>

<p align = "justify"> <em>Pylon Viewer</em> es una plataforma compuesta por un SDK y un conjunto de controladores y herramientas que permiten la utilización de las cámaras Basler (GigE o USB). <a href = "https://www.baslerweb.com/en/products/software/pylon-windows/" title = "Pylon Viewer For Windows | Basler">Pylon Viewer</a> se puede descargar de manera gratuita en la página de Basler. Es importante instalarlo en modo desarrollador y seleccionar la interfaz USB.

#### 3.1.1. Configuración inicial. <a name = "pylon_config"></a>

<p align = "justify"> La tecnología USB 3.0 debido a su sencillez de conexión no requiere de ajustes previos, por lo que solamente se necesita asegurarse de contar con puertos USB  3.0 de alta velocidad, para tener una mejor experiencia a la hora de la transmisión de datos desde la cámara. Las instrucciones que se deben seguir para la prueba en Pylon Viewer se listan a continuación: </p>

<OL><LI><p align = "justify"> Conecte la cámara al computador tal como se indica en el apartado de conexiones eléctricas. Luego, verifique a través del panel de dispositivos que aparezca en la sección de USB el ID de la cámara, tal como se observa a continuación: </p>

<p align="center"> <img src="https://i.imgur.com/208Nh4g.png"> </p>

<LI><p align = "justify"> Ahora se debe seleccionar el botón de Open Device se habilita una ventana en el área de adquisición para imágenes, donde puede optar por tomar una fotografía, o grabar una secuencia de frames (video); es una elección que queda a su preferencia y necesidad de acuerdo a los requerimientos que tenga. </p></OL>

<p align="center"> <img src="https://imgur.com/vAZ8KHF.png"</p>

### 3.2. C++ (Visual Studio). <a name = "c++"></a>

<em>Microsoft Visual Studio</em> es un entorno de desarrollo integrado (IDE) capaz de integrarse a sistemas operativos `Windows`, `Linux` y `Mac OS`. Es compatible con múltiples lenguajes de programación, tales como C++, C#, Visual Basic, Java, Python, Ruby, PHP, entre otros.

<p align = "justify"> <em>Visual C++</em> se encarga del desarrollo de aplicaciones creadas en C y C++ específicamente en Windows OS. Incluye una serie de bibliotecas, un compilador propio y una gama de herramientas, con la posibilidad de extenderse a través de las configuraciones apropiadas. </p>

#### 3.2.1. Configuración inicial. <a name = "c++_config"></a>

<p align = "justify"> Implementar la sintaxis del lenguaje C++ en el IDE de Visual Studio requiere una serie de configuraciones previas de modo que se enlacen las nuevas librerías y paquetes de Pylon que permiten controlar las acciones a ejecutar por la cámara Basler USB. Las instrucciones que se deben seguir para la creación de una solución funcional son las siguientes: </p>

<OL><LI><p align = "justify"> Inicialmente, se debe dirigir a la plataforma oficial web de <a href = "https://visualstudio.microsoft.com/es" title = "IDE de Visual Studio, editor de código, Azure DevOps y App Center - Visual Studio">Microsoft Visual Studio</a> y seleccionar la etiqueta <em>Descargar Visual Studio Community 2019</em>, dependiendo del año será la versión disponible, así que el usuario tiene la libertad de elegir el de su preferencia. Para el desarrollo del proyecto descrito aquí se utilizó la versión 2017. </p>

<LI><p align = "justify"> Una vez se ha descargado, se debe hacer doble click sobre el archivo ejecutable (abrir como administrador), donde empezará a cargar una barra de proceso verde, que al finalizar pide autorización para ingresar al asistente <em>Visual Studio Installer</em>, diríjase a la pestaña de disponibles y escoja la versión definitiva (en la imagen de abajo se puede ver que la versión 2019 no está disponible por restricciones del sistema operativo, por lo que se escoge la 2017.) </p>

<p align="center"> <img src="https://i.imgur.com/plMR3QB.png" class = "img-responsive" height = "358" width = "570" </p> 

<LI><p align = "justify"> Luego de presionar el botón de iniciar, se visualiza la página de inicio, en donde se dirige a la pestaña de <em>Nuevo</em>, y se selecciona la opción de <em>Proyecto (Ctrl + Shift + N)</em> para configurar nuestra primera solución, así: </p>

<p align="center"> <img src="https://i.imgur.com/GgxryVO.png" class = "img-responsive" height = "332" width = "633"> </p> 

<LI><p align = "justify"> Al seleccionar un nuevo proyecto, una nueva ventana desplegable aparecerá, en ella se debe establecer etiquetas como el nombre de la solución, el tipo de aplicación, y la ubicación dentro del ordenador. La casilla para la creación del nuevo directorio se marca para evitar desorden a la hora de insertar los nuevos ficheros en la carpeta de destino, y es importante recordar que debe estar posicionado sobre la pestaña de Visual C++. </p>

<p align="center"> <img src="https://i.imgur.com/PlcP8um.png" class = "img-responsive" height = "414" width = "677"> </p>

<LI><p align = "justify"> Después de pulsar el botón <em>Aceptar</em>, el programa se encarga de generar una nueva solución para un proyecto vacío, dentro de la cuál no habrá archivos añadidos, por lo que se procederá a crear un fichero <em>main.cpp (Ctrl + Shift + A)</em>, dónde se asignará el método principal, posteriormente, seleccionará la pestaña <em>Proyecto</em> en la cinta de herramientas, y dirigirse hasta <em>Propiedades</em> y hacer click. </p>

<p align="center"> <img src="https://i.imgur.com/y8EREtW.png" class = "img-responsive" height = "339" width = "778"> </p>

<LI><p align = "justify"> Al salir el menú desplegable con las propiedades del proyecto, se deben seguir las instrucciones establecidas por la guía de programación de Pylon, que sirven para compilar correctamente una aplicación de 32 bits, aunque a través de modificaciones avanzadas puede variarse la configuración predeterminada. </p></OL>

<UL><LI><p align = "justify"> a) Para configurar proyectos de lanzamiento (release) y depuración (debug) agregue los siguientes directorios de inclusión: (Propiedades de configuración → C++ → General → Directorios de inclusión adicionales). Edite el recuadro y coloque: <strong><em>$(PYLON_DEV_DIR)\include;</em></strong></p>

<LI><p align = "justify"> b) Agregue los siguientes directorios de bibliotecas para los proyectos de lanzamiento y depuración: (Propiedades de configuración → Vinculador → General → Directorios de bibliotecas adicionales). Edite el recuadro y coloque: <strong><em>$(PYLON_DEV_DIR)\lib\Win32;</em></strong></p>

> `PYLON_DEV_DIR` es un comando que almacena la ruta de instalación del modo desarrollador de Pylon (Pylon Development).

<LI><p align = "justify"> c) Habilite la información del tipo en tiempo de ejecución para configurar proyectos de lanzamiento y depuración: (Propiedades de configuración → Idioma → Habilitar información de tipo en tiempo de ejecución). Despliegue la lista y seleccione la opción: <strong><em>SI(/GR).</em></strong></p>

<LI><p align = "justify"> d) Habilite las excepciones de C++ para proyectos de lanzamiento y depuración: (Propiedades de configuración → C++ → Generación de código → Habilitar excepciones de C++). Por defecto el parámetro está configurado: <strong><em>SI(/EHsc).</em></strong></p></UL>

> Debe realizar estos procedimientos para todas las configuraciones y plataformas.

<p align = "justify"> Después de aplicar y aceptar todos los cambios realizados, se procede a comprobar la existencia de las librerías dentro del entorno de la solución diseñada, a través de la directiva de preprocesador C++ <em>#include</em> y escribir <em>pylon</em> dentro de paréntesis angulares. El IDE nos brindará una lista desplegable con los métodos disponibles. </p>

### 3.3. MATLAB. <a name = "matlab"></a>

<p align = "justify"> MATLAB es un entorno de desarrollo numérico que permite la programación a través de un lenguaje propio, el cual permite desarrollar aplicaciones de adquisición y procesamiento de imágenes. A continuación se detallan las configuraciones iniciales y la instalación de los paquetes requeridos para utilizar la cámara USB 3.0. </p>

<OL><LI><p align = "justify"> Abra MATLAB y diríjase a la sección de Home, luego seleccione “Get Add-Ons”. </p>

<p align="center"> <img src="https://imgur.com/d7wReTW.png"> </p>

<LI><p align = "justify"> En la ventana de Add-Ons Explorer busque el toolbox de adquisición con hardware USB 3.0 Vision <em>(Image Acquisition Toolbox Support Package for GenICam Interface)</em>, luego haga clic en descargar e instalar. </p>

<p align="center"> <img src="https://imgur.com/qyQI1J6.png"> </p>

<LI><p align = "justify"> En la ventana de comandos de MATLAB escriba el comando <em>imaqtool</em>, para abrir la herramienta de adquisición de imágenes. </p>

<LI><p align = "justify"> En la herramienta de adquisición de imágenes, seleccione la cámara USB 3.0 y elija un formato de adquisición. </p>

<p align="center"> <img src="https://imgur.com/hQLHFh2.png"> </p>

<LI><p align = "justify"> Seleccione el formato por defecto (Mono8), y en el panel de Preview presione <em>Start Preview</em> para visualizar la imagen de la cámara, y en el panel de Acquire presione <em>Start Acquisition</em> para adquirir una imagen. </p>

<p align="center"> <img src="https://imgur.com/diDfRWd.png"> </p>

<LI><p align = "justify"> Al presionar Start Acquisition, se tomará una foto como la señalada previamente, con la posibilidad de transferirla a otro entorno presionando el botón de <em>Export Data</em>. </p></OL>

### 3.4. LabVIEW. <a name = "labview"></a>

<p align = "justify"> LabVIEW es una plataforma o entorno que permite realizar programación gráfica a través de bloques, y diseñar interfaces gráficas para el usuario de manera sencilla. Además, permite desarrollar software con aplicaciones en visión artificial a través del módulo <em>Vision Development</em>. A continuación se detallan las configuraciones para utilizar la cámara USB con LabVIEW: </p>

<OL><LI><p align = "justify"> Con previa instalación de los módulos de <em>Vision Development</em> & <em>Vision Acquisition</em>, se debe dirigir hacia el ejecutable de LabVIEW que haya instalado y abrirlo. Ahora, seleccione un nuevo proyecto VI, utilice el acceso directo desde el teclado <em>Ctrl + T</em> para separar el <em>Block Diagram</em> & el <em>Front Panel</em> y brindarle un mejor aspecto visual. Haga click derecho en cualquier parte del Block Diagram y siga las instrucciones en la imagen debajo: </p>

<p align="center"> <img src="https://i.imgur.com/9iopooJ.png"> </p>

<LI><p align = "justify"> Seleccione el bloque de <em>Vision Assistant</em> y haga doble click sobre ella para abrirla y acceder a una ventana emergente donde se puede visualizar el asistente, ahora, en la esquina superior derecha modifique la selección de <em>Process Images</em> hacia <em>Acquire Images</em>, tal y como se muestra a continuación: </p>

<p align="center"> <img src="https://i.imgur.com/quP58xJ.png"> </p>

<LI><p align = "justify"> Se desplegará en la parte inferior izquierda un pequeño panel con 4 opciones disponibles dependiendo de las condiciones de adquisición que requiera, para el caso de la cámara GigE o USB se escoge la opción señalada a continuación </p>

<p align="center"> <img src="https://i.imgur.com/o5t404g.png"> </p>

<LI><p align = "justify"> Se le abrirá un nuevo panel que contiene 2 pestañas <em>Main</em> & <em>Attributes</em>, en la primera le apareceran los dispositivos de adquisición conectados y disponibles. Seleccionará la referencia para la cámara USB3 Vision utilizada como se observa en la imagen: </p>

<p align="center"> <img src="https://i.imgur.com/Y0XheHJ.png"> </p>

<LI><p align = "justify"> Se podría empezar ahora la adquisición, sin embargo, para mayor eficacia a la hora de adquirir nuestras imágenes es posible ingresar a la segunda etiqueta nombrada por <em>CameraAtrributes</em>, desplegar ahora la pestaña de <em>AcquisitionControl</em>, diríjase a el parámetro llamado <em>ExposureTime</em> y modificar su valor para permitir una mayor entrada de luz hacia la cámara por medio de la apertura del obturador (ajustar de acuerdo a las condiciones luminosas del sitio), tal y como se observa en la imagen: </p>

<p align="center"> <img src="https://i.imgur.com/vVIfr7x.png"> </p>

<LI><p align = "justify"> Coloque cualquier objeto debajo de la cámara y presione el boton de <em>Acquire Continuos Image</em> para visualizar los fotogramas en tiempo real, o directamente tomar una sola foto a través del boton ubicado a su izquierda. El resultado de una prueba desarrollada se puede ver en la imagen superior. </p></OL>

<!--- REFERENCIAS BIBLIOGRÁFICAS & WEBGRÁFICAS (PRODUCTOS, DEFINICIONES, ETC). -->

[1]: https://www.baslerweb.com/en/products/cameras/area-scan-cameras/ace/aca1300-200um/ "Basler ace acA1300-200um | Area Scan Cameras"

[2]: https://computar.com/product/552/M0814-MP2 "M0814-MP2: Manual Iris: Megapixel Monofocal Lenses: Products: Computar"

[3]: https://www.baslerweb.com/en/products/vision-components/additional-accessories/tripod-mount-ace/ "Tripod Mount Ace - Camera Mount Adapter"

[4]: https://www.baslerweb.com/en/sales-support/downloads/document-downloads/basler-ace-usb3-c-mount-cad-technical-drawing/ "Basler ace USB3, C-Mount - CAD / Technical Drawing | Basler"

[5]: https://www.baslerweb.com/en/products/vision-components/cable/cable-usb-3-0-micro-b-screw-lock-a-3-m/ "Cable USB 3.0, Micro B screw lock/A, 3 m - Data Cable"

[6]: https://www.baslerweb.com/en/products/software/pylon-windows/. "Pylon Viewer For Windows | Basler"

[7]: https://visualstudio.microsoft.com/es "IDE de Visual Studio, editor de código, Azure DevOps y App Center - Visual Studio"