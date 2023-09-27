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

*Seguimiento del balón: Hacer seguimiento de un balón es un tópico que es de interes es la mayoría de deportes y podemos encontrar múltiples técnicas para este proposito, como por ejemplo, a tráves de openCV y Tensorflow se puede entrenar una red neuronal y aplicar cierta lógica respecto a las trrayectorías para detectar el movimiento del balón, tambien,

* Deep learning (Opcional, lo estamos conversando):
Encontramos un proyecto bastante similar, el cual enseñaba a una computadora a seguir una imagen. Nos parece algo muy útil, pero no entendemos muy bien esta tecnología ni cómo debemos entrenarla.

## Referencias y links usados para la investigación
