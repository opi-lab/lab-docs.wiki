# Códigos para Adquisición desde una Cámara GigE Vision

**[1. Software de Adquisición.](#software_acquisition)**
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.1. MATLAB.](#matlab)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.2. Visual C++.](#c++)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.3. LabVIEW.](#labview)

## 1. Software de Adquisición. <a name = "software_acquisition">

<p align="center"> <img src="https://i.imgur.com/8IUu13b.png" class = "img-responsive" height = "222" width = "666"> </p>

### 1.1. MATLAB. <a name = "matlab"></a>

El algoritmo desarrollado en MATLAB corresponde a una transmisión en tiempo real de los datos capturados por la cámara GigE, con un formato por defecto Mono8 (monocromático), configurada con unas propiedades específicas (tiempo de exposición, tamaño para envio de paquetes, entre otras). 

El usuario puede controlar la adquisición de imágenes a través del teclado, la tecla de la flecha derecha se presiona si se desea capturar una imagen y guardarla en formato PNG con la función *imwrite(frame,path)*, que incluye en el nombre del archivo un codigo único generado mediante el método *rand(x)*; por otro lado, se puede pulsar la tecla de la flecha izquierda para detener el flujo de fotogramas.

El código para la adquisición simple de imágenes en MATLAB se encuentra en: [Adquisición de Imágenes - Cámara GigE | MATLAB][1].

### 1.2. Visual C++. <a name = "c++"></a>

El algoritmo desarrollado en C++ a través del IDE Visual Studio corresponde a un proceso de adquisición de un determinado número de imágenes de forma secuencial y continua. Se deben cargar previamente las librerías para Pylon, junto al *namespace* que contiene el conjunto de métodos a implementar.

Se debe establecer la cantidad de imágenes a adquirir, así como la máxima extensión del archivo de salida (PNG), para posteriormente llevar acabo una serie de procedimientos de configuración de la instancia del objeto para la cámara, y proceder a capturar los fotogramas que serán guardados cronológicamente en la carpeta de la solución, todo esto con el debido manejo de excepciones en caso de errores antes o durante la ejecución del programa.

El código para la adquisición programada de imágenes en C++ se encuentra en: [Adquisición de Imágenes - Cámara GigE | C++][2]

### 1.3. LabVIEW. <a name = "labview"></a>

El código desarrollado en LabVIEW permite al usuario adquirir una imagen desde una cámara GigE seleccionada. Además, incluye algunos controles donde se puede modificar el valor de tiempo de exposición, elegir una ruta de guardado para la imagen, y seleccionar el formato de la imagen (.png, .jpg, .bmp).

El código para la adquisición simple de imágenes en LabView se encuentra en: [Adquisición de Imágenes - Cámara GigE | LabView][3].

<!--- REFERENCIAS BIBLIOGRÁFICAS & WEBGRÁFICAS (PRODUCTOS, DEFINICIONES, ETC). -->

[1]: https://github.com/opi-lab/image_acquisition/blob/master/image_acquisition_camera_gige.m "Image Acquisition - GigE MATLAB"

[2]: https://github.com/opi-lab/image_acquisition/blob/master/image_acquisition_cameras_gige_usb3.cpp "Image Acquisition - GigE C++"

[3]: https://github.com/opi-lab/image_acquisition/blob/master/simple_acquisition.vi "Image Acquisition - GigE LabVIEW"