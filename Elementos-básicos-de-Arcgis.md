## ENTRENAMIENTO DEL MODELO DE ESTRUCTURA URBANA 
**Contenido**
1. `Conceptos Básicos.`
2. `Geo procesos Básicos.`
3. `Tabla de contenido (BDF)  de un shapefile.`

### 1. Conceptos Básicos.


**¿Qué es ArcGis?**
Programa informático producido y comercializado por ESRI, que agrupa varias aplicaciones para la captura, edición, análisis, tratamiento, diseño, publicación e impresión de información geográfica.

**¿Qué es ArcMap?**
Es la aplicación central para visualización y manipulación de datos geográficos

**¿Qué es ArcCatalog?**
Es la aplicación que se utiliza para gestionar los archivos a utilizar: mapas, bases de datos etc. Ayuda a organizar la información geográfica y es imprescindible para mantener nuestros datos en orden.

**¿Qué es ArcToolBox?**
Sirve para realizar operaciones de procesamiento de información geográfica: análisis de datos espaciales, conversión de formatos, gestión de datos y muchas más operaciones.

**¿Qué es un SIG?**
Sistema de Información Geográfica: Es cualquier sistema de información capaz de integrar, almacenar, editar, analizar, compartir y mostrar la información geográficamente referenciada.

**¿Qué es un shapefile?**
En ArcGIS el formato de archivo vectorial más usado es el .SHP (Shapefile). Un Shapefile es un formato vectorial de almacenamiento digital donde se guarda la localización de los elementos geográficos y los atributos asociados a ellos. Los ficheros que componen un shapefile pueden ser de 3 tipos:
* Puntos
* Líneas
* Polígonos 



**Ventana principal de ArcMap**



ArcGIS contiene un conjunto de aplicaciones para resolver problemas geográficos del mundo real a través de una secuencia de operaciones espaciales. ArcMap es la aplicación central que permite ejecutar las tareas habituales y de análisis avanzado, así como mostrar los resultados por medio de atractivos mapas impresos o digitales.


La estructura de la ventana principal de ArcMap (Figura 1) proporciona una Barra de menús, y debajo de la misma se encuentran las Barras de herramientas que pueden personalizarse desde el menú “Customize”. En la parte izquierda se localiza la Tabla de contenidos, lugar donde se encuentran todas las capas participantes. A la derecha y en sentido vertical se localizan los Paneles Results, ArcToolbox, Catalog, Search, etc., que se pueden activar independientemente. Para explorar la información geográfica existe la Vista de datos (Data View), y para diseñar el mapa antes de su publicación la vista de composición del mapa (Layout View).


![Visor ArcMap](https://github.com/davidholguin1/Elementos-basicos-de-ArcGis/blob/master/visor%20arcmap.png)

### 2. Geo procesos Básicos.
**¿Qué es una proyección?**
La proyección intenta representar geométricamente la superficie de la Tierra, la cual es curva, sobre una superficie plana. 

**Especificar un sistema de coordenadas**
Para visualizar los datos correctamente, cada marco de datos utiliza un sistema de coordenadas. Determina la proyección cartográfica de la visualización del mapa en el marco de datos. El sistema de coordenadas del marco de datos no necesita ser igual a los datos que esté utilizando.



**¿Qué es un centroide?**
O  baricentro  es el punto de una superficie contenida en una figura geométrica plana tal que cualquier recta que pasa por él divide a dicho segmento en dos partes de igual momento respecto a dicha recta. En física, el baricentro de un cuerpo material coincide con el centro de masas del mismo cuando el cuerpo es homogéneo (densidad uniforme) o cuando la distribución de materia en el cuerpo tiene ciertas propiedades, tales como la simetría

**Intersect:**
Por medio de esta herramienta se genera una capa que contiene los limites comunes que comparten las entidades geográficas de las capas seleccionadas. 

**Dissolve:** 
Esta herramienta unifica la información geográfica en base a un atributo, es decir realiza una fusión contigua de la información que comparte un valor idéntico dentro de la tabla de atributos. 



**Buffer:**
O zonas de influencia son polígonos creados a partir de una entidad a una distancia establecida. Este análisis espacial permite conocer la superficie afectada (p.ej. establecimiento de una fábrica), las zonas de influencia (p.ej. apertura de una vía dentro de un área protegida)


**Unión:**
Los elementos no tienen que ser adyacentes para hacer el union. Los input layers deben tener ambos el mismo tipo de geometría. 



### 3. Tabla de contenido (BDF)  de un shapefile.

Cada shapefile contiene una tabla asociada en formato DBF. Para ver la tabla de un archivo vectorial en ArcMap hacer clic derecho sobre una capa y seleccionar Open Attribute Table. Una tabla está estructurada en filas y columnas. Cada fila se puede considerar como un objeto que contiene valores en diferentes campos. Una columna se restringe a un solo tipo de datos y se considera como un campo. En una tabla se pueden añadir tantos campos como se requieran.



**Cálculos de Geométricos**
Los procesos geométricos dependerán del tipo de información con la que estemos trabajando, ya sean puntos, líneas o polígonos. Para realizar cálculos sobre la geometría de los elementos debemos hacer click con el botón derecho sobre el campo de almacenará los resultados de los cálculos y seleccionar la opción Calculate Geometry.



Si la información de la capa se encuentra en puntos es posible calcular las coordenadas x (latitud) y (longitud), si la capa contiene líneas es posible calcular el largo de cada tramo de línea y si la información se encuentra contenida en polígonos es posible calcular tanto el área como el perímetro de las unidades espaciales.


**Video sobre donde descargar los mapas**



https://youtu.be/rS6LXBKDI1E


**Video sobre como generar una capa de centroides**



https://youtu.be/OyrIYcw6OIk


**videos sobre como exportar objetos seleccionados**





https://youtu.be/5J4hDGNE-fg



https://youtu.be/VKGyIqV8pII


**Videos sobre como Disolver e intersectar poligonos en ArcGis**




https://youtu.be/Gl1RTDPJ_WA



https://youtu.be/Day7UNtv1dU


