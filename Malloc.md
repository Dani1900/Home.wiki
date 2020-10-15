# Procesamiento de Imágenes.

Como ya se menciono en la introducción, se irán presentando diferentes prácticas en este espacio y la primera sobre la que nos enfocaremos es en el procesamiento de imágenes, lo cual hace referencia a un conjunto de técnicas aplicadas a una imagen original con el fin de obtener como resultado otra imagen cuyo resultado sea más adecuado para alguna función en especifico, en este caso lo que se hará es convertir una imagen _BGR_ a _Escala de Grises_. 

Para esto, se harán dos pruebas, la primera de ellas sin paralelizar y la segunda con el código paralelizado utilizando **OpenMP**. Antes de comenzar con la explicación de cada uno de los códigos aclarar que ambos programas están escritos en lenguaje C.

## Conversión a Escala de Grises sin paralelizar.

**IMAGEN 1**
Lo primero que hay que hacer es colocar las librerías estándar del lenguaje C, esto podría parecer algo irrelevante pero es importante para el funcionamiento como tal del programa.

-IMAGEN 2-
En la imagen previa se puede apreciar las líneas de código con las que "abriremos" el archivo de la imagen con la que se estará trabajando así como el nombre que recibirá el archivo con la imagen ya en escala de grises. De igual forma se puede apreciar que declaramos las variables _**r,g,b**_ las cuales se estarán utilizando durante el código para hacer la conversión a escala de grises.

-IMAGEN 3-






