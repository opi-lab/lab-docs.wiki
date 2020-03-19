<h1 align="center">Sistema Básico de Reconstrucción 3D por Proyección de Franjas</h1> 

***

**[1. Introducción.](#introduction)**
<br/>**[2. Estructura General](#structure)**
<br/>**[3. Fundamentación Teórica](#theorical)**
<br/>&nbsp;&nbsp;&nbsp;&nbsp;[3.1. Técnicas de Extracción de Fase.](#phase_extraction)
*<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.1.1. Transformada de Fourier.](#fourier_transform)*
*<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.1.2. Corrimiento de Fase.](#phase_shifting)*
<br/>&nbsp;&nbsp;&nbsp;&nbsp;[3.2. Técnicas de Desenvolvimiento de Fase.](#phase_unwrapping)
<br/>**[4. Generación de Patrones de Franjas](#pattern_generation)**

***

<h2 align="center"> 1. Introducción.</h2> <a name = "introduction"></a>

<p align="justify">
La reconstrucción 3D mediante franjas, consiste en proyectar patrones sinusoidales sobre un objeto o superficie con el fin de recuperar la profundidad {Z}. Su naturaleza no invasiva y sin contacto le brinda un plus a la hora de implementarlo en diferentes campos de aplicación (<a href = "https://www.ingenieriaindustrialonline.com/gestion-de-calidad/gestion-y-control-de-la-calidad/" style = "text-decoration: none;" title = "Gestión & Control de Calidad">control de calidad</a>, inspección industrial, etc.) puesto que cuenta con elevada <a href = "http://www.teledet.com.uy/tutorial-imagenes-satelitales/satelites-resolucion-espacial.htm" style = "text-decoration: none;" title = "Resolución Espacial">resolución espacial</a> (precisión), velocidad (procesamiento), versatilidad y flexibilidad. El desarrollo del presente instructivo para sistemas de reconstrucción 3D fue realizado en C++.</p>

***

<h2 align="center"> 2. Estructura General.</h2> <a name = "structure"></a>

<p align="justify">
La implementación de sistemas de reconstrucción 3D por proyección de franjas sigue una estructura general, que puede tener ciertas variaciones dependiendo de la aplicación, y para efectos prácticos se dividirá en 5 etapas principales:</p>

<OL><LI><p align="justify"><em><strong>
Configuración del montaje experimental.</strong></em> Se seleccionan los elementos de proyección (proyector) y adquisición (cámara) necesarios según los requerimientos metrológicos.</p>

<LI><p align="justify"><em><strong>
Calibración del sistema.</strong></em> Búsqueda del modelo matemático que describa el sistema de reconstrucción 3D para obtener la mayor precisión posible.</p>

<LI><p align="justify"><em><strong>
Proyección y captura de patrones de franjas.</strong></em> Se proyectan los patrones sinusoidales de franjas generados previamente sobre el objeto a medir y se capturan las imágenes.</p> 

<LI><p align="justify"><em><strong>
Algoritmos de extracción de fase y desenvolvimiento de fase.</strong></em> Se debe realizar debido a que la fase extraída presenta discontinuidades que impiden efectuar la reconstrucción.</p>

<LI><p align="justify"><em><strong>
Conversión de la fase continua a unidades métricas.</strong></em> Proceso final en el cual se obtiene la correspondiente coordenada Z desconocida para cada región analizada.</p></OL>

<p align="justify">
Un diagrama con los bloques y la secuencia que se debe seguir para el desarrollo del sistema de reconstrucción 3D por proyección de franjas es el siguiente:</p> 

<p align="center"> <img src="https://imgur.com/ofcsuWK.png"> </p> 

***

<h2 align="center">3. Fundamentación Teórica</h2> <a name = "theorical"></a>

<p align="justify">
Todo sistema de reconstrucción 3D por proyección de franjas está compuesto por 3 etapas fundamentales: una etapa de proyección (generación de patrones de franjas), una etapa de observación (captación de imágenes de franjas) y una etapa de procesamiento (calibración del sistema y desenvolvimiento de fase). Una breve descripción de las etapas sería:</p>

<p align="justify"><strong><em>
A. Etapa de Proyección.</em></strong> Cuenta con un dispositivo capaz de proyectar patrones de franjas sinusoidales analógicos o digitales, considerando las bondades que ofrece cada uno, en el caso del proyector analógico permite una mayor resolución y simplicidad de hardware; mientras que, el proyector digital brinda la posibilidad de modificar los parámetros de los patrones de franjas proyectados para ajustarse a los requerimientos de la aplicación.</p>

<p align="justify"><strong><em>
B. Etapa de Observación.</em></strong> El montaje de adquisición generalmente se compone a través de una cámara, por simplicidad, sin embargo, para aplicaciones específicas puede ser que requiera utilizarse dos elementos captores.</p>

<p align="justify"><strong><em>
C. Etapa de Procesamiento.</em></strong> Está compuesto normalmente por un computador con acceso a software de codificación, a través del cual se desarrollan los algoritmos e interfaces para el control de las etapas previamente descritas, se considera la central de mando.</p>

<p align="justify"> El montaje experimental que implementa cualquier sistema de reconstrucción 3D por proyección de franjas es el siguiente: </p>

<p align = "center"> <img src = "https://imgur.com/kLruhaU.png"> </p>

### 3.1. Técnicas de Extracción de Fase. <a name = "phase_extraction"> </a>

<p align = "justify">
Al momento de proyectar los patrones de franjas sobre la superficie del objeto de estudio seleccionado para la reconstrucción tridimensional se generan curvaturas que se les conoce como la modulación de la fase introducida a través de la función sinusoidal descrita en la ecuación 4.1 (Zhang, 2016). Debido a que la información de profundidad requerida ha sido codificada, se hace necesario la implementación de algoritmos para la extracción de la fase envuelta, de modo que se pueda recuperar la coordenada Z desconocida.</p>

<p align = "justify">
En la literatura existen una variedad de algoritmos para la extracción de fase, sin embargo, aquí solo se describiran en detalle los 2 más implementados y generan mejores resultados: los métodos basados en la transformada de Fourier y el corrimiento de fase.</p>

#### 3.1.1. Transformada de Fourier. <a name = "fourier_transform"> </a>
<p align = "justify">
Este tipo de técnica de extracción de fase utiliza el espectro de frecuencias. El algoritmo a desarrollar para obtener la fase del patrón de franjas proyectado es el siguiente:</p>

1. Aplicar la transformada de Fourier al patrón de franjas de interés.
2. Implementar una etapa con filtros para el espectro de frecuencias.
3. Aplicar la transformada inversa de Fourier al espectro post-filtrado.
4. Realizar la recuperación de la fase envuelta en unidades de radian.

#### 3.1.2. Corrimiento de Fase. <a name = "phase_shifting"> </a>

A través de esta técnica se logra la extracción de la fase para un conjunto de N imágenes de patrones de franjas sinusoidales que se encuentran desfasadas en forma constante cada ![2 * pi / N](http://latex.codecogs.com/gif.latex?2%5Cpi/N) entre ellas. Por lo que, la expresión para calcular la modulación de intensidad de los patrones de franjas estaría descrita por la siguiente relación matemática:

![equation 3.1](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20I_%7Bk%7D%5Cleft%20%28x%2Cy%29%20%3D%20a%28x%2Cy%29&plus;b%28x%2Cy%29%5Ccdot%20cos%5B2%5Cpi%20f_%7B0%7D%20x&plus;%5Cvarphi%20%28x%2Cy%29&plus;%5Cpsi_%7Bk%7D%5D%5Cqquad%5Cqquad%5Cqquad%20%5Cleft%20%5C%7B%203.1%20%5C%7D)

Donde ![f_0](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20f_%7B0%7D) es la frecuencia inicial (conocido) y es igual para todos los N patrones de franjas proyectados; mientras que, ![a(x,y)](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20a%28x%2Cy%29) representa la intensidad constante, ![b(x,y)](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20b%28x%2Cy%29) corresponde al contraste de los patrones y ![phi(x,y)](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20%5Cvarphi%20%28x%2Cy%29) (x,y)es la fase introducida al objeto (atributos desconocidos).

<p align = "justify">
El desplazamiento de fase que se le debe aplicar a cada patrón de franjas se calcula como:
</p>

![equation 3.2](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20%5Cpsi_%7Bk%7D%3D%5Cfrac%7B2%5Cpi%7D%7BN%7D%5Ccdot%28k-1%29%5Cqquad%5Cqquad%20%3B%20%5Cqquad%5Cqquad%20k%20%3D%201%2C2%2C3%2C...%2CN%20%5Cqquad%5Cqquad%5Cqquad%20%5Cleft%20%5C%7B%203.2%20%5Cright%20%5C%7D)

<p align = "justify">
Consideremos un caso particular en el cual se utilizan 3 imágenes de franjas para extraer la fase, implementando la ecuación 3.1, tomando a k = 1, 2, 3 se puede obtener lo siguiente:
</p>

![equation 3.3](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20I_%7B1%7D%28x%2Cy%29%3Da%28x%2Cy%29&plus;b%28x%2Cy%29%5Ccdot%20%5Ccos%28%5Cphi%28x%2Cy%29-%5Cfrac%7B2%5Cpi%7D%7B3%7D%29%5Cqquad%5Cqquad%5Cqquad%5Cqquad%20%5Cleft%20%5C%7B%203.3%5Cright%20%5C%7D)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![equation 3.4](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20I_%7B2%7D%28x%2Cy%29%3Da%28x%2Cy%29&plus;b%28x%2Cy%29%5Ccdot%20%5Ccos%28%5Cphi%28x%2Cy%29%29%5Cqquad%5Cqquad%5Cqquad%5Cqquad%20%5Cleft%20%5C%7B%203.4%5Cright%20%5C%7D)

![equation 3.5](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20I_%7B3%7D%28x%2Cy%29%3Da%28x%2Cy%29&plus;b%28x%2Cy%29%5Ccdot%20%5Ccos%28%5Cphi%28x%2Cy%29&plus;%5Cfrac%7B2%5Cpi%7D%7B3%7D%29%5Cqquad%5Cqquad%5Cqquad%5Cqquad%20%5Cleft%20%5C%7B%203.5%5Cright%20%5C%7D)

Donde ya conocemos el significado de la notación utilizada, y cabe recordar que son iguales para las imágenes de franjas. Resolviendo simultáneamente las ecuaciones (3.3) - (3.5) se obtiene la siguiente expresión para recuperar la fase envuelta desconocida ![phi(x,y)](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20%5Cphi%28x%2Cy%29) :

![equation 3.6](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20%5Cphi%28x%2Cy%29%3D%5Carctan%5Cleft%20%28%20%5Csqrt%7B3%7D%5Ccdot%20%5Cfrac%7BI_%7B1%7D-I_%7B3%7D%7D%7B2I_%7B2%7D-I_%7B1%7D-I_%7B3%7D%7D%20%5Cright%20%29%5Cqquad%5Cqquad%5Cqquad%5Cqquad%5Cqquad%20%5Cleft%20%5C%7B%203.6%20%5Cright%20%5C%7D)

### 3.2. Técnicas de Desenvolvimiento de Fase. <a name = "phase_unwrapping"> </a>

Las técnicas de extracción de fase estudiadas en el apartado 3.1. solamente recuperan una fase discontinua ![phi(x,y)](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20%5Cphi%28x%2Cy%29) envuelta en un rango de valores de ![-pi|pi](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20%5Cleft%20%5C%7B%20-%5Cpi%2C%5Cpi%20%5Cright%20%5C%7D) con discontinuidades de ![2pi](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%202%5Cpi). Para realizar una reconstrucción 3D, la fase recuperada no debe tener ambigüedades en los valores que la comprenden, por lo que es necesario obtener una fase continua.

El procedimiento llevado a cabo para desenvolver una fase empieza por la identificación de las discontinuidades sobre ![phi(x,y)](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20%5Cphi%28x%2Cy%29) y adicionar valores de ![2pi](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%202%5Cpi)  a la fase discontinua con el fin de eliminarlas y obtener una fase continua ![Phi(x,y)](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20%5CPhi%20%28x%2Cy%29), matemáticamente puede expresarse así:

![equation 3.7](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20%5CPhi%20%28x%2Cy%29%3D%5Cphi%20%28x%2Cy%29&plus;2%5Cpi%20K%28x%2Cy%29%5Cqquad%5Cqquad%5Cqquad%5Cqquad%5Cqquad%20%5Cleft%20%5C%7B%203.7%20%5Cright%20%5C%7D)

Donde ![K(x,y)](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20K%28x%2Cy%29) es una función escalón apropiada que permite eliminar las discontinuidades.

***

<h2 align="center">4. Generación de Patrones de Franjas</h2> <a name = "pattern_generation"></a>

<p align = "justify">
Los patrones de franjas sinusoidales pueden ser generados mediante la siguiente expresión matemática (Zhang, 2016):
</p>

![equation 4.1](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20I%28u_%7Bp%7D%2Cv_%7Bp%7D%29%3D%5Cfrac%7B255%7D%7B2%7D&plus;%5Cfrac%7B255%7D%7B2%7D%5Ccdot%20%5Ccos%5Cleft%20%5C%7B%202%5Cpi%20f_%7B0%7D%20u_%7Bp%7D%20&plus;%20%5Cvarphi%20%5Cright%20%5C%7D%5Cqquad%5Cqquad%5Cqquad%5Cqquad%20%5Cleft%20%5C%7B%204.1%20%5Cright%20%5C%7D)

<p align = "justify">
De la anterior ecuación, vemos que es necesario establecer una serie de parámetros para la generación de patrones franjas sinusoidales, cuya notación y definición es la siguiente:
</p>

![u_p,v_p](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20u_%7Bp%7D%2Cv_%7Bp%7D) son las coordenadas píxel del sistema de proyección, ![f_0](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20f_%7B0%7D) es la frecuencia inicial del patrón de franjas proyectado, y ![varphi](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20%5Cvarphi) corresponde al corrimiento de fase. La generación de patrones de franjas sinusoidales puede hacerse desde cualquier lenguaje de programación (Matlab, C++, Python) siempre y cuando se lleven a cabo los procedimientos adecuados de parametrización, cómputo y graficación de las imágenes de franjas resultantes. 

***A continuación se detalla una serie de pasos para construir un algoritmo básico de generación de proyección de patrones de franjas en Visual Studio C++:***

1. Se crea un vector ![u_p](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20%5Cleft%20%28%20u_%7Bp%7D%20%5Cright%20%29) que va desde cero a un valor deseado. Por lo general, este valor es la resolución horizontal del proyector a utilizar. Este procedimiento se puede realizar utilizando la función *`iota()`* de la librería *`numeric`*.

2. Se crea la función de modulación de intensidad ![I(u_p,v_p)](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20I%5Cleft%20%28%20u_%7Bp%7D%2Cv_%7Bp%7D%20%5Cright%20%29) mostrada anteriormente, definiendo un valor de frecuencia ![f_0](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20f_%7B0%7D) y un corrimiento de fase ![varphi](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20%5Cvarphi). En este caso utilizaremos el vector ![u_p](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20%5Cleft%20%28%20u_%7Bp%7D%20%5Cright%20%29) creado en el paso anterior. Para realizar este paso, se recomienda utilizar la clase *`Mat`* de *`OpenCV`* la cual permite trabajar con matrices fácilmente.

3. Se crea una matriz a partir del vector de intensidad ![I(u_p,v_p)](http://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20I%5Cleft%20%28%20u_%7Bp%7D%2Cv_%7Bp%7D%20%5Cright%20%29) descrito en el paso anterior. Básicamente, se copia el vector en un determinado número de filas. Por lo general, este valor es la resolución vertical del proyector a utilizar. Este procedimiento se puede realizar utilizando la función *`repeat()`*.

4. Se normaliza la matriz creada en valores de entre 0 y 1 para poder graficarla en escala de grises con la función *`imshow()`* de *`OpenCV`*.

5. Por último, se construye una ventana para graficar la imagen, la cual se mueve a una segunda pantalla (proyector) y se visualiza utilizando la función *`imshow()`* anteriormente mencionada. Para mover la ventana, se recomienda utilizar la función *`movedwindow()`* de la libreria *`Windows.h`*.

***