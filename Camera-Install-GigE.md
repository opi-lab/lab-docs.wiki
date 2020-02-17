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
<br/>&nbsp;&nbsp;&nbsp;[3.1. Pylon Viewer.](#pylon)
<br/>&nbsp;&nbsp;&nbsp;[3.2. C++ (Visual Studio).](#c++)
<br/>&nbsp;&nbsp;&nbsp;[3.3. MATLAB.](#matlab)
<br/>&nbsp;&nbsp;&nbsp;[3.4. LabVIEW.](#labview)

## 1. Introducción. <a name = "introduction"></a>

<div style="text-align: justify">
En la siguiente guía se explica de manera detallada la configuración inicial para una cámara GigE Vision. Se incluye una explicación del montaje mecánico, las conexiones eléctricas, y software de adquisición en Pylon Viewer, Visual Studio C++, MATLAB, LabVIEW.
</div>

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

### 2.3. Conexiones Eléctricas. <a name = "electrical_connections"></a>

## 3. Software de Adquisición. <a name = "acquisition"></a>

### 3.1. Pylon Viewer. <a name = "pylon"></a>

### 3.2. C++ (Visual Studio). <a name = "c++"></a>

### 3.3. MATLAB. <a name = "matlab"></a>

### 3.4. LabVIEW. <a name = "labview"></a>

<!--- REFERENCIAS BIBLIOGRÁFICAS & WEBGRÁFICAS (PRODUCTOS, DEFINICIONES, ETC). -->

[1]: https://www.baslerweb.com/en/products/cameras/area-scan-cameras/ace/aca1300-60gm/ "Basler ace acA1300-60gm - Area Scan Camera"

[2]: https://www.edmundoptics.com/p/12mm-c-series-fixed-focal-length-lens/14949/ "12mm C Series Fixed Focal Length Lens | Edmund Optics"

[3]: https://www.baslerweb.com/en/products/vision-components/additional-accessories/tripod-mount-ace/ "Tripod Mount ace - Camera Mount Adapter"