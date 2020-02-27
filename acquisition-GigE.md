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

### 1.3. LabVIEW. <a name = "labview"></a>
El código desarrollado en LabView permite al usuario adquirir una imagen desde una cámara GigE seleccionada. Además, incluye algunos controles donde se puede modificar el valor de tiempo de exposición, elegir una ruta de guardado para la imagen, y seleccionar el formato de la imagen(.png, .jpg, .bmp).

El código para la adquisición simple de imágenes en LabView se encuentra en: [Adquisición de Imágenes - Cámara GigE | LabView][2].

<!--- REFERENCIAS BIBLIOGRÁFICAS & WEBGRÁFICAS (PRODUCTOS, DEFINICIONES, ETC). -->

[1]: https://github.com/opi-lab/image_acquisition/blob/master/image_acquisition_camera_gige.m "Image Acquisition - GigE MATLAB"

[2]: https://github.com/opi-lab/image_acquisition/blob/master/image_acquisition_camera_gige.m "Image Acquisition - GigE MATLAB"