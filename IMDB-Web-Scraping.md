# Bienvenidos a la wiki de **IMDB Web Scraping**

este programa es una práctica realizada individual por el autor como parte del curso _Tipología y ciclo de vida de los datos_

Autor: **Luis Castro**

email: **lcastroba@uoc.edu**


* Proyecto de web scraping en python usando beautiful soup

* Extrae los datos de las 50 películas más taquilleras en USA hasta la fecha.

Para ejecutar el script son necesarias las siguientes librerías:

* import requests
* import bs4
* import pandas
* import tkinter

el archivo se ejecuta con el siguiente comando: 
> py imdb.py


el programa trae el dataset y despliega una ventana con el botón exportar a csv solicitara un lugar donde guardar el archivo y su nombre
![](https://cdn1.imggmi.com/uploads/2019/11/7/6c1e35537c3d436daa6621c452207427-full.png)




## Extrae los siguientes campos:

* Nombre
* Recaudación
* Fecha
* Calificación imdb
* Censura
* Duración
* Genero
* Resumen

## Archivos que componen el proyecto:

* imdb.py: Código fuente python que contiene el programa.
* imdb.csv: dataset en formato csv resultado del programa.
* webscraping imdb.pdf: documento PDF con las respuestas a las preguntas planteadas en la práctica.
