---
layout: post
title: IARAI traffic4casting competition 2019 - Análisis de resultados y datos.
image: /images/articles/defaultbk.png
resume: post NO PUBLICADO sobre the traffic4casting challenge 2019 de IARAI
---

![IARAI Logo](/images/articles/IARAI_Logo.jpg)

Mientras buscaba información para iniciar mi trabajo de tesis, encontré (gracias a la recomendación de mi director de tesis) la página del IARAI - Institute of advantage research in artificial intelligence quienes lanzaron para el año 2019 una competencia de Traffic4casting, este documento registra el análisis que hice sobre los datos y algunas de las soluciones con mejores puntajes. Al final de esta investigación espero obtener información suficiente para determinar si conviene usar este mismo conjunto de datos para evaluar el rendimiento de diferentes técnicas para predecir los estados futuros del tráfico en ciudades como Berlín, Estambul y Moskow.

toda la información y datos del concurso se pueden encontrar en [traffic4cast - IARAI](https://www.iarai.ac.at/traffic4cast/).

Durante la competencia se creo un [repositorio de github](https://github.com/iarai/NeurIPS2019-traffic4cast) con código útil para leer el formato de los archivos, lo primero que me interesa hacer es ver que formato tienen los archivos, asi que lo primero que quiero hacer es leer uno de los archivos que descargué, lo primero que veo en la página con la información del conjunto de datos es que se encuentran en [formato HDF5](https://en.wikipedia.org/wiki/Hierarchical_Data_Format), el cual parece ser muy bueno para manejar grandes volúmenes de información. Acá tenemos el primer tropezón (al menos para mí), el formato del archivo no lo entiendo muy bien y esto me dificulta entender el problema.

## Problema 1: Definición del problema.
Por lo que entiendo hasta ahora, disponemos de 3 conjuntos de datos de 3 ciudades distintas (Berlin, Estambul y Mocow), cada ciudad fue dividida en cuadriculas de rectangulos iguales, para dividir la información generada durante el día se contabilizaron los registros de ubicaciones de gps dentro de cada rectangulo en rangos de 5 minutos, tambien se registraron en ese rango valores de velocidad promedio y la dirección(no estoy muy seguro de esto todavia).

Para cada ciudad tenemos 3 carpetas:
* **training:** 285 archivos
* **validation:** 7 archivos
* **test:** 72 archivos

*Los archivos tienen formato HDF5*

Cada archivo representa un día y la fecha correspondiente está en formato ISO como el nombre del archivo:

![filesnames](/images/articles/test_files_names.png)

Por lo que entiendo, cada archivo debe contener información de los cuadros del mapa con formato (t,h,w,c):
* **t:** es la cantidad de marcas registradas en la celda en el periodo de 5 minutos medido.
* **h:** Altura de la celda.
* **w:** Ancho de la celda.
* **c:** Canal de color.

Esto me da a entender que cada archivo almacena un volumen de datos importante, es decir que cada archivo debería contener información de cada celda del mapa, con una medicion cada 5 minutos, la cantidad de tensores deben ser: 1440 minutos / 5 minutos =~ 288 archivos.
esto multiplicado por la cantidad de celdas generadas en cada mapa.
Resulta un poco extraño que se parezca tanto la cantidad de archivos que espero por día (288) a la cantidad de archivos en la carpeta de **training** de cada ciudad, pero eso es lo que estamos resolviendo en este momento precisamente. Por ahora voy a revisar la información porpia de cada archivo para ver que pruebas recolectamos para resolver este problema.

![training](/images/articles/training_berlin_4casting.png)

Todos los archivos tienen gran tamaño, la mayoría por arriba de los 10 MB, por lo que parece que la teoría de que almacenen muchos datos parece tener sentido (eso y que el formato HDF5 esta especialmente diseñado para almacenr grandes volumenes de datos), el tamaño de los conjuntos de datos de cada ciudad varía significativamente:

![training](/images/articles/zipfiles_size.png)

Hasta ahora concluí que Moskow es la ciudad más grande, un mapa más grande genera un mayor cantidad de celdas por lo que se generan más datosi, simplemente los archivos de cada día van a tener mayor tamaño. En cierta medida valida mi teoría de que cada archivo .h5 contiene toda la información de todas las celdas durante todo el día.

El objetivo de la competencia es predecir las 3 siguientes imagenes del trafico, entiendo que cada registro de 5 minutos contiene información de cada celda, esos 5 minutos se van a ver grid de arreglos de la forma (t,h,w,c) uno por cada celda y esto representará una imagen:

![hdf5 descripcion1](/images/articles/hdf5_5mins_explained_v1.png)

Si agregamos el canal del color seguramente vamos a tener una imagen con algunos punto mas luminosos que otros, aunque el canal de color sigue siendo un misterio esto nos da una pista de como puede ser que lo estan usando. por tanto el objetivo de la competencia debe ser encontrar las siguientes 3 imagenes o arreglos de tensores en un momento particular del día, esto para cada ciudad.

## Problema 2: ¿Como ver el contenido de los archivos?
Todo lo anterior parece muy convincente pero es necesario validarlo, para esto hay que ver que contiene un archivo en formato HDF5, por ahora voy a ver archivos de Berlin uqe que parece ser la ciudad más pequeña basandome en los datos.

En el contenido que compartieron en github hay varios archivos que manipulan los archivos, voy a buscar más información de este formato y ver que contienen. La primera exploración la hago siguiendo la [documentación oficial](http://docs.h5py.org/en/stable/quick.html#quick).

```python
>>>import h5py
>>>f = h5py.File(<file_path>, 'r')
```
Con esto se carga el archivo tipo hdf5 a python, h5py.File es como un diccionario que puede contener varias llaves, en este caso:

```python
>>> list(f.keys())
['array'] 
```
Parece que el archivo contiene un un conjunto de datos llamado 'array'.

```python
>>> dset = f['array']
```

Ahora podemos acceder a las propiedades del conjunto de datos.

```python
>>> dset.shape
(288, 495, 436, 3)
>>> dset.dtype
dtype('uint8')
```
Como menciona la documentación, el contenido es un entero de 8 bits unsigned (todavia no se que quiere decir esto), para los archivos de test esta misma prueba deberia entregar un entero de 16 bits signed.

El archivo *h5shape.py* en la carpeta *utils* manipula el archivo h5 para obtener la forma que tiene el conjunto de datos:

```
(1, 288, 495, 436, 3)
```
Aunque ahora tengo un resultado, no entiendo muy bien de que se trata, pero el valor es el mismo para diferentes archivos en el mismo directorio.
Para la ciudad Istambul en los directorios de training y validation generó el mismo resultado.
Incluso con archivos de otro directorio el resultado es el mismo, el código es:

```python
    
    
    file_path = '../..your_path../'
    fr = h5py.File(file_path, 'r')
    a_group_key = list(fr.keys())[0]
    data = list(fr[a_group_key])

    # get relevant test cases
    data = [data[0:]]
    data = numpy.stack(data,axis=0)
    
    data.shape
```

Es decir todos los archivos tienen esta forma, pero ¿que significa eso?, eso es lo que vamos a averiguar.
Revisando un poco el contenido del código, veo en los comentarios que dice *"This script takes as an input a zipped h5 file and spits out the shape of the tensor it contains."*, así que esos valores representan la forma que tiene el tensor (whaaat?).

Segú la documentación de h5py un archivo h5 cuando se carga con la funcion *File* genera una estructura similar a un diccionario, lo que se obtienen en la variable *a_group_key* es el listado de "llaves" de ese diccionario, en este caso solo tenemos un solo elemento y su llave es "array". Ese elemento es de tipo [HDF5 Dataset](http://docs.h5py.org/en/stable/high/dataset.html#dataset), la documentación dice que son muy parecidos a los datasets de numpy y las operaciones más basicas son *shape*,*size* y *dtype*.

Parece que el shape describe la cantidad de registros por cada "dimensión" del tensor, por lo que 288 debería corresponder a la cantidad de bloques de 5 minutos por un dia, el 3 debería equivaler a los 3 posibles canales de color, los otros dos valores 495 y 436 deberían corresponder a la altura y el ancho de las celdas, pero antes se mencionó que las celdas eran de 100m x 100m, esto es lo que me hace ruido, parece esa es la cantidad de mediciones, en ese caso los valores deberían ser iguales, ademas si todas las ciudades tienen la misma cantidad de mediciones implica que los lugares medidos son todos iguales y las variaciones se dan por la cantidad de marcas en cada celda (Lo cual resulta bastante improbable, el aumento de ese valor no afecta tanto el crecimiento del archivo.

Los ganadores de la competencia de IARAI traffic4casting 2019, publicaron las soluciones y algunos de ellos publicaron el código fuente de la solución que generaron, el siguiente post resume el proceso de research analizando esos papers y código fuente para buscar una manera de leer y manipular los datos de los archivos .h5:


