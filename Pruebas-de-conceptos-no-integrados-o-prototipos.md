# Desarrollo de Interfaz

## Interfaz para cortar video
Este código utiliza la biblioteca OpenCV y tkinter. Permite al usuario abrir un archivo de video, el usuario especifica un rango de tiempo (en segundos) y luego recorta el video en ese rango. El video resultante se guarda como “video_recortado.mp4”. 

## Interfaz Funcional para el usuario
Aplicación de interfaz gráfica (GUI) que permite al usuario cargar y visualizar un archivo de video, independiente el formato (mp4, avi o mov). Aquí se pueden aplicar los filtros y controlar la reproducción de video. Nos permite adelantar y retroceder el video un fotograma. Está pensando para el usuario final, alguien no especializado en procesamiento de imágenes, por lo que a futuro se espera se puede ver el resultado esperado de inmediato.
El codigo ocupado para esto se encuentra en la carpeta de interfaz

# Segmentación de la línea
Para poder segmentar la línea, ocupamos dos métodos el primero fue la detección por color, donde consiste en elegir una gama de colores para que se capaz de distinguir la línea. Esta gama dependera de la cancha ya que el color de las lineas dependerán de ella.
El código utilizado para esto se adjunta en la carpeta de ...

# Detección y seguimiento del balón
Utilizamos el grupo de redes neuronales convolucionales Yolov8, el cual fue entrenado con un dataset que cuenta con más de 25.000 imágenes etiquetadas con balones de voleibol, con sus respectivas imagenes para el entrenamiento, validación y testing. Para darnos una idea de si este modelo nos podría ser de utilidad, fue entrenado con 5 épocas y probado con imagenes/videos de internet asi como tambien algunos de nuestra autoría:

https://github.com/alecacerestel/ProyectoPdi/assets/102261903/3efcc212-baa4-42f3-a9d6-a5ccd5eb890a

Este video fue grabado en el gimnasio de la universidad y el modelo no presenta mayores problemas para detectar el balon, sin embargo, cuando lo probamos en videos en donde se observa la cancha completa con público de fondo, detecta falsos positivos, como por ejemplo en este video obtenido desde Youtube:

https://github.com/alecacerestel/ProyectoPdi/assets/102261903/a8af189d-7f7c-4360-98c0-8b7a429ab65e

Como resultado de esta prueba de concepto, el modelo funciona relativamente bien pero hay que probar entrenandolo con más épocas y aplicar una lógica para diferenciar el balon "real" de los falsos positivos, y de momento la posible solución a este problema es detectar el balon en base a su trayectoría que suele ser casi siempre recta o parabolica.

# Geometría Proyectiva

Para llevar a cabo el uso de esta herramienta es necesario realizar un proceso de calibración de la cámara para obtener así la matriz de calibración y a su vez el coeficiente de distorsión asociado. Posterior a esto contamos con dos alternativas para proceder: La primera consiste en realizar una proyección de la línea de interés. En cambio la segunda opción es emplear una transformación de perspectiva, lo que nos permitirá mapear las coordenadas del balón en el plano de la cancha.
 