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



