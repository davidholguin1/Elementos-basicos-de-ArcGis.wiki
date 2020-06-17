## ENTRENAMIENTO DEL MODELO DE ESTRUCTURA URBANA 
**Contenido**
1. `Conceptos Básicos.`
2. `Geo procesos Básicos.`
3. `Tabla de contenido (BDF)  de un shapefile.`

### 1. Conceptos Básicos.


**¿Qué es ArcGis?**
Programa informático producido y comercializado por ESRI, que agrupa varias aplicaciones para la captura, edición, análisis, tratamiento, diseño, publicación e impresión de información geográfica.

**¿Qué es ArcMap?**
ArcMap, es el componente primario del software y es utilizado para todas las tareas que involucren cartografía digital en forma directa, su análisis y edición. Se utiliza para desplegar mapas y efectuar consultas sobre ellos, crear mapas imprimibles de alta calidad, desarrollar aplicaciones personalizadas, y desarrollar una gran variedad de operaciones basadas en álgebra de mapas [1].  

**¿Qué es ArcCatalog?**
Es la aplicación que se utiliza para gestionar los archivos a utilizar: mapas, bases de datos etc. Ayuda a organizar la información geográfica y es imprescindible para mantener nuestros datos en orden.

**¿Qué es ArcToolBox?**
Sirve para realizar operaciones de procesamiento de información geográfica: análisis de datos espaciales, conversión de formatos, gestión de datos y muchas más operaciones.

**¿Qué es un SIG?**
(SIG: Sistema de Información Geográfica/GIS: Geographic Information System) Es cualquier sistema de información capaz de integrar, almacenar, editar, analizar, compartir y mostrar la información geográficamente referenciada. En un sentido más genérico, los SIG son herramientas que permiten a los usuarios crear consultas interactivas, analizar la información espacial, editar datos, mapas y presentar los resultados de todas estas operaciones [2].

**¿Qué es un shapefile?**
En ArcGIS el formato de archivo vectorial más usado es el .SHP (Shapefile). Un Shapefile es un formato vectorial de almacenamiento digital donde se guarda la localización de los elementos geográficos y los atributos asociados a ellos. Los ficheros que componen un shapefile pueden ser de 3 tipos:
* Puntos
* Líneas
* Polígonos 


**¿Qué es una proyección?**


La proyección intenta representar geométricamente la superficie de la Tierra, la cual es curva, sobre una superficie plana. Pero al realizar este proceso inevitablemente se producen deformaciones y cada proyección genera un tipo diferente de distorsión. [2]



**¿Qué es un raster?**


Capa de información que contiene datos en formato ráster. Son matrices de datos de dimensión nxmxk donde n es el número de filas, m el número de columnas, y k el número de bandas. Es el modelo de datos usado por las imágenes digitales. En general, cualquier variable puede ser representada en formato ráster

**Ventana principal de ArcMap**



ArcGIS contiene un conjunto de aplicaciones para resolver problemas geográficos del mundo real a través de una secuencia de operaciones espaciales. ArcMap es la aplicación central que permite ejecutar las tareas habituales y de análisis avanzado, así como mostrar los resultados por medio de atractivos mapas impresos o digitales.


La estructura de la ventana principal de ArcMap (Figura 1) proporciona una Barra de menús, y debajo de la misma se encuentran las Barras de herramientas que pueden personalizarse desde el menú “Customize”. En la parte izquierda se localiza la Tabla de contenidos, lugar donde se encuentran todas las capas participantes. A la derecha y en sentido vertical se localizan los Paneles Results, ArcToolbox, Catalog, Search, etc., que se pueden activar independientemente. Para explorar la información geográfica existe la Vista de datos (Data View), y para diseñar el mapa antes de su publicación la vista de composición del mapa (Layout View).


![Visor ArcMap](https://github.com/davidholguin1/Elementos-basicos-de-ArcGis/blob/master/visor%20arcmap.png)

### 2. Geo procesos Básicos.

Se puede definir un geoprocesamiento como un conjunto de procedimientos destinados a establecer relaciones y análisis entre dos o más capas independientes.


Dentro de ArcMap, las herramientas de ArctoolBox, son las que confieren a la aplicación de gran número de herramientas para el análisis geográfico, relacionar la información entre capas y obtener capas secundarias fruto de nuestras capas iniciales. Las herramientas básicas que permiten analizar, de manera sencilla, nuestras capas están resumidas en la parte superior del menú en la sección Geoprocessing, dentro de ella encontraremos los siguientes geoprocesos:


**Buffer:** O zonas de influencia son polígonos creados a partir de una entidad a una distancia establecida. Este análisis espacial permite conocer la superficie afectada (p.ej. establecimiento de una fábrica), las zonas de influencia (p.ej. apertura de una vía dentro de un área protegida), la afectación por un contaminante (p.ej. fertilizantes), y el alcance de antenas (p.ej. telecomunicaciones o radares meteorológicos). Con la herramienta Buffer se pueden crear zonas de influencia para puntos, líneas y polígonos.

![buffer](https://github.com/davidholguin1/Elementos-basicos-de-ArcGis/blob/master/buffer.png) Fuente: ArcGis pro


**Dissolve:** Esta herramienta unifica la información geográfica en base a un atributo, es decir realiza una fusión contigua de la información que comparte un valor idéntico dentro de la tabla de atributos. Permite simplificar los elementos visuales de la cartografía, así como los registros de la tabla de atributos.


![dissolve](https://github.com/davidholguin1/Elementos-basicos-de-ArcGis/blob/master/dissolve.png) Fuente: ArcGis pro


**Merge:** Integra y reduce a un solo polígono los elementos seleccionados. Es necesario decidir que elemento definirá los atributos del polígono resultante. Los polígonos a integrar pueden ser espacialmente disjuntos [3].



**Intersect:** Permite crear un nuevo polígono cuando se seleccionan dos polígonos que tienen un área de intersección. El nuevo elemento se crea sólo para el área de intersección y los polígonos originales se mantienen. El nuevo polígono queda sobre el área de intersección original [1].

![intersect](https://github.com/davidholguin1/Elementos-basicos-de-ArcGis/blob/master/intersect.png) Fuente: ArcGis pro



**Centroide:** o  baricentro  es el punto de una superficie contenida en una figura geométrica plana tal que cualquier recta que pasa por él divide a dicho segmento en dos partes de igual momento respecto a dicha recta. En física, el baricentro de un cuerpo material coincide con el centro de masas del mismo cuando el cuerpo es homogéneo (densidad uniforme) o cuando la distribución de materia en el cuerpo tiene ciertas propiedades, tales como la simetría.[4]

### 3. Tabla de contenido (BDF)  de un shapefile.

**Añadir columnas a una tabla**


Cada shapefile contiene una tabla asociada en formato DBF. Para ver la tabla de un archivo vectorial en ArcMap hacer clic derecho sobre una capa y seleccionar Open Attribute Table. Una tabla está estructurada en filas y columnas. Cada fila se puede considerar como un objeto que contiene valores en diferentes campos. Una columna se restringe a un solo tipo de datos y se considera como un campo. En una tabla se pueden añadir tantos campos como se requieran.



Una vez abierta la tabla se puede crear un nuevo campo dirigiéndose a Table Options  y seleccionando Add Field . Luego aparece un cuadro de diálogo donde se debe especificar el nuevo campo Primero se puede dar un nombre al nuevo campo, teniendo en cuenta que no se pueden incluir espacios ni caracteres especiales y se limitan a una longitud de ocho caracteres en shapefiles y tablas dfb. Después se especifica el tipo delcampo para lo cual existen varias opciones para aclarar qué datos están permitidos dentro de este campo (numéricos: short integer, long integer, float o double; text = texto; date =fecha). Finalmente se especifican las propiedades de este campo (“Field Properties”) donde se limita la precisión (números) o el espacio (texto) de los caracteres.[3]

**Cálculos de Geométricos**


Los procesos geométricos dependerán del tipo de información con la que estemos trabajando, ya sean puntos, líneas o polígonos. Para realizar cálculos sobre la geometría de los elementos debemos hacer click con el botón derecho sobre el campo de almacenará los resultados de los cálculos y seleccionar la opción Calculate Geometry[1].


Si la información de la capa se encuentra en puntos es posible calcular las coordenadas x (latitud) y (longitud), si la capa contiene líneas es posible calcular el largo de cada tramo de línea y si la información se encuentra contenida en polígonos es posible calcular tanto el área como el perímetro de las unidades espaciales.


**Cálculo de área, perímetro:**
Para calcular el área, el perímetro o la longitud de las distintas entidades es necesario tomar en cuenta la geometría de cada capa. Primero sede debe asegurar que la capa participante posee un sistema de referencia definido. Es importante recordar que cuando se trabaja con shapefiles y se provocan cambios en la geometría, los campos de área, perímetro o longitud no se actualizan automáticamente. Es necesario recalcular los valores actuales después de cada cambio. Para iniciar, se hace clic derecho en la capa y se abre la tabla de atributos. Después hacer clic derecho en el encabezado del campo requerido y seleccionar la herramienta “Calculate Geometry”. Finalmente se selecciona la propiedad geométrica, el sistema de coordenadas y las unidades que desee utilizar. [3]



**Vídeo sobre donde descargar los mapas**



https://youtu.be/rS6LXBKDI1E


**Vídeo sobre como generar una capa de centroides**



https://youtu.be/OyrIYcw6OIk


**vídeos sobre como exportar objetos seleccionados**





https://youtu.be/5J4hDGNE-fg



https://youtu.be/VKGyIqV8pII


**Vídeos sobre como Disolver e intersectar poligonos en ArcGis**




https://youtu.be/Gl1RTDPJ_WA



https://youtu.be/Day7UNtv1dU


**Vídeos sobre como generar zonas de influencia (Buffer)**



https://youtu.be/Iyy-aK167Ak


https://youtu.be/q0EIg1DnQzo


**Vídeo como utilizar la calculadora geométrica**

https://youtu.be/UABS81abEnw


**Si desea conocer sobre geoprocesos utilizando el programa ArcGIS**


https://github.com/davidholguin1/An-lisis-espacial-aplicado--Bit-cora-de-geo-procesos-utilizando-el-programa-ArcGIS/wiki


**Bibliográfia**


[1]Hernandez, J. Montaner, D. (2008). Manual ArcGis9.2. disponible en : http://www.gep.uchile.cl/Publicaciones/Libro-_Tutorial_de_ArcGis_9.2.pdf


[2] Mas, C. (2011). Tutorial (nivel básico) para la elaboración de mapas con ArcGis. Universidad Autónoma de Madrid.


[3] Pucha, F. Fries, A. Canovas, F. Oñate, F. Gonzales, V. Pucha, D.  (2017). Fundamentos de SIG, aplicaciones con ArcGis. Ediloja Cia. Ltda


[4] Baricentro. (2020, Junio 2). Disponible en: https://es.wikipedia.org/wiki/Baricentro


