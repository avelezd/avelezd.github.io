---
layout: post
image: /images/articles/defaultbk.png
title: Transformando HDF5 files en series de tiempo
resume: Continuando con el análisis del flujo de tráfico registrado en archivos HDF5, este post describe como manipular estos archivos para obtener información en formato de series de tiempo con el propósito de ajustar un método ARIMA que permita predecir valores futuros de la misma serie.
---

En post anteriores habia mencionado que el HDF5 permiten almacenar arreglos multidimensionales de gran tamaño de manera eficiente, en este caso voy a utilizar un conjunto de datos que contiene información del flujo de tráfico de una ciudad similar al utilizado durante el post [Ciudades en píxeles de tráfico](https://avelezd.github.io/maps_from_hdf5/).

Un proceso de  serie de tiempo es un proceso estocástico o una colección de variables aleatorias $ Y_{t} $


## Preparación de datos
Antes de aplicar cualquier método predicitivo es necesario transformar el conjunto de datos para ajustarlo a las necesidades de cada técnica, cada archivo HDF5 contiene 288 *frames* por canal, donde:
* Un *frame* representa una imagen en pixeles del mapa de la ciudad y se define como una matriz de 496 filas por 435 filas.
* Un *pixel* o celda de la matriz representa un rectangulo de apróximadamente 100mt X 100mt y contiene un valor entre 0 y 255 que representa la actividad del tráfico durante 5 minutos.
* Cada *canal* separa el tipo de información que describe el comportamiento del flujo de tráfico en términos de volúmen, velocidad y dirección.
Por lo tanto cada archivo contiene una *película* de 288 frames por canal que describe el flujo de tráfico en cada ciudad.

 
