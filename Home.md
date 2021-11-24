# Proyecto Final

## Institución 

Instituto Tecnológico de Estudios Superiores de Monterrey

Campus Puebla

## Profesor 
Dr. Emmanuel Torres Rios

## Integrantes

Jesus Orlando Rodriguez Ramirez A01731627

Carlos Ignacio Villalobos Sanchez A01731558

Jesús Flores Bibiano A01327143

## Objetivo 

Se probarán 3 diferentes algoritmos en la computadora virtual que ocupen en sus servicios. Deberán de encontrar el número optimo de threads para su ejecución y comparar los resultados con los tiempos obtenidos en cada uno de los equipos de los miembros del equipo.  

## Algoritmos implementados 

[* Cálculo del área bajo la curva](https://github.com/JesusBibis/Final_project_multi/wiki/Código-Calculo-del-área-bajo-la-curva)

[* Conversión de una imagen a escala de grises](https://github.com/JesusBibis/Final_project_multi/wiki/Código-Conversión-de-una-imagen-a-escala-de-grises)

[* Efecto de blurring o desenfoque](https://github.com/JesusBibis/Final_project_multi/wiki/Código-Efecto-de-blurring-o-desenfoque) 

Decidimos hacer dos versiones de los códigos de escala de grises y de blurring, unos donde sólo se paralelizara la escritura de los datos y otro en donde se paralelizara también el procesamiento de la imagen. Esto con el fin de ver como se comporta el código. Esperamos, en general, que el código trabaje mejor cuando tenga dos secciones de paralelización.

Decidimos hacerlo de esta manera ya que ambas secciones son independientes de si mismas, así que podríamos decidir si paralelizar o no una de ellas, y al poder hacer ambas pruebas no descartamos la posibilidad de hacerlo

## Imagen seleccionada 

Al tener que escoger una imagen para los últimos dos logaritmos se nos pedía que esta fuera en formato bmp y que alguno de sus lados superara la cantidad de 1000 pixeles. Gracias a esto fue que decidimos finalmente usar la imagen a continuación que cuenta con las medidas

* Alto 1048 pixeles

* Ancho 860 pixeles

<img src = "https://github.com/JesusBibis/Final_project_multi/blob/a43773a4ed1cc80162d549e538ac458e71815e57/luffy.jpg" width = "250">

El procedimiento a seguir podrá ser encontrar dando [click aqui](https://github.com/JesusBibis/Final_project_multi/wiki/Desarrollo)
