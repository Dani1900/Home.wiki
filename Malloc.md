# Procesamiento de Imágenes.

Como ya se menciono en la introducción, se irán presentando diferentes prácticas en este espacio y la primera sobre la que nos enfocaremos es en el procesamiento de imágenes, lo cual hace referencia a un conjunto de técnicas aplicadas a una imagen original con el fin de obtener como resultado otra imagen cuyo resultado sea más adecuado para alguna función en especifico, en este caso lo que se hará es convertir una imagen _BGR_ a _Escala de Grises_. 

Para esto, se harán dos pruebas, la primera de ellas sin paralelizar y la segunda con el código paralelizado utilizando **OpenMP**. Antes de comenzar con la explicación de cada uno de los códigos aclarar que ambos programas están escritos en lenguaje C.

## Conversión a Escala de Grises sin paralelizar.
`#include <stdio.h>`
`#include <stdlib.h>`




