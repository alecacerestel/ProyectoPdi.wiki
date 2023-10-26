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
Utilizamos el grupo de redes neuronales convolucionales Yolov8, el cual contaba con un dataset que contaba con mas de 25.000 imágenes de balones de voleibol, con las cuales se hizo un modelo de entrenamiento para hacer el seguimiento del balón. Este modelo nos entrega las coordenadas en 2D de enq ue parte de encuentra el balón.

# Geometría Proyectiva
