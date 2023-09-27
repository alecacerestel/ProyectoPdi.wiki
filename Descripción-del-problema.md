En la mayoría de los deportes, es esencial mantener un área de juego bien definida para garantizar que las reglas se cumplan adecuadamente. La determinación de si una pelota o balón está dentro o fuera de esta área recae en los árbitros, lo que puede dar lugar a controversias y decisiones subjetivas. Sin embargo, ya existen soluciones tecnológicas exitosas en otros deportes que podrían aplicarse al voleibol para mejorar la precisión y la justicia en las decisiones arbitrales. 

En un esfuerzo constante por mejorar la justicia y la precisión en las decisiones arbitrales en el voleibol, se han explorado diversas soluciones tecnológicas que han demostrado su eficacia en otros deportes. En este contexto destacan algunas soluciones tecnologicas: 

* Ojo de Halcón: 
Este sistema se basa en un conjunto de cámaras de alta velocidad que rastrean la trayectoria de la pelota con gran precisión. 

* Sistema Cairos: 
Similar al VAR del fútbol, este sistema utiliza cámaras y software para determinar si un balón ha cruzado la línea de gol. En el voleibol, podría adaptarse para verificar si la pelota ha tocado el suelo dentro o fuera de la cancha.


## Propuesta de solución
Desarrollar un sistema basado en procesamiento de imágenes en donde se haga un seguimiento al balon con una cámara para determinar por cual lado de la cancha hace contacto con el suelo y utilizar la cámara que se encuentra apuntando hacia ese sector de la cancha, luego hacer una selección del frame de este momento mediante el cual podremos extraer el momento de contacto entre el balón y la superficie para así determinar si es una jugada válida.

## Estado del arte/técnica y sus referencias
* Filtrado de Imágenes: Utilizar filtros para realzar características específicas. Por ejemplo, se pueden aplicar filtros para resaltar bordes, como los filtros Sobel, Canny o Laplacian, o para detectar cambios en la intensidad de los colores, como, por ejemplo, la función inRange de openCV que ayuda a la segmentación del balón por su color. Cabe mencionar que también se hará uso del filtrado de ruido, y para esto se usará el filtro Gaussiano o filtro de mediana , pues de momento no se prevé un exceso de sal y pimienta en los fotogramas. 

* Segmentación de Objetos: Si segmentamos una imagen del video en la cual está nuestro punto de interés, estaremos aislando la pelota del fondo de la cancha en el video. Esto simplifica la tarea de identificar cuándo la pelota está en contacto con la línea. Para lograr esto podemos emplear la segmentación de los contornos del balón, usando la función findContours de openCV.

* Cambio de posición: Si un objeto, como una pelota, se mueve de manera notable, generará grandes cambios en los píxeles de la imagen entre un frame y el siguiente. Por lo que, sabiendo esto, podríamos usar un algoritmo ya existente para identificar estos cambios, es posible usar el algoritmo de Kalman o el seguimiento de puntos clave.

* Seguimiento del balón: Para nuestro proyecto en especifico, las trayectorias que toma el balon son muy marcadas (parabolicas, principalmente) por lo que podemos adaptar algoritmos de detección de balon usados en otros deportes y aplicar la lógica que posee el movimiento de balon en el voleibol. Actulmente existe un repositorio de libre acceso en gitHub en el cual se hace la detección de balon desde un video de un partido de voleibol a tráves de openCV y Tensorflow, en el cual se entrenó una red neuronal y se aplicó cierta lógica respecto a las trayectorías para detectar el movimiento del balón. 

## Referencias y links usados para la investigación
[Ball tracking with opencv and tensorflow](https://towardsdatascience.com/ball-tracking-in-volleyball-with-opencv-and-tensorflow-3d6e857bd2e7)
