# Desarrollo de Interfaz

## Interfaz para cortar video
Este código utiliza la biblioteca OpenCV y tkinter. Permite al usuario abrir un archivo de video, el usuario especifica un rango de tiempo (en segundos) y luego recorta el video en ese rango. El video resultante se guarda como “video_recortado.mp4”. 

## Interfaz Funcional para el usuario
Aplicación de interfaz gráfica (GUI) que permite al usuario cargar y visualizar un archivo de video, independiente el formato (mp4, avi o mov). Aquí se pueden aplicar los filtros y controlar la reproducción de video. Nos permite adelantar y retroceder el video un fotograma. Está pensando para el usuario final, alguien no especializado en procesamiento de imágenes, por lo que a futuro se espera se puede ver el resultado esperado de inmediato.
El código ocupado para esto se encuentra en la carpeta de interfaz

# Segmentación de la línea
Para poder segmentar la línea, ocupamos dos métodos el primero fue la detección por color, donde consiste en elegir una gama de colores para que se capaz de distinguir la línea. Esta gama dependerá de la cancha ya que el color de las líneas dependerá de ella.
El código utilizado para esto se adjunta en la carpeta de ...

# Detección y seguimiento del balón
Utilizamos el grupo de redes neuronales convolucionales Yolov8, el cual fue entrenado con un dataset que cuenta con más de 25.000 imágenes etiquetadas con balones de voleibol, con sus respectivas imágenes para el entrenamiento, validación y testing. Para darnos una idea de si este modelo nos podría ser de utilidad, fue entrenado con 5 épocas y probado con imágenes/videos de internet, así como también algunos de nuestra autoría:

https://github.com/alecacerestel/ProyectoPdi/assets/102261903/3efcc212-baa4-42f3-a9d6-a5ccd5eb890a

Este video fue grabado en el gimnasio de la universidad y el modelo no presenta mayores problemas para detectar el balón, sin embargo, cuando lo probamos en videos en donde se observa la cancha completa con público de fondo, detecta falsos positivos, como por ejemplo en este video obtenido desde Youtube:

https://github.com/alecacerestel/ProyectoPdi/assets/102261903/a8af189d-7f7c-4360-98c0-8b7a429ab65e

Como resultado de esta prueba de concepto, el modelo funciona relativamente bien, pero hay que probar entrenándolo con más épocas y aplicar una lógica para diferenciar el balón "real" de los falsos positivos, y de momento la posible solución a este problema es detectar el balón en base a su trayectoria que suele ser casi siempre recta o parabólica.

# Geometría Proyectiva

Para llevar a cabo el uso de esta herramienta es necesario realizar un proceso de calibración de la cámara para obtener así la matriz de calibración y a su vez el coeficiente de distorsión asociado. Posterior a esto contamos con dos alternativas para proceder: La primera consiste en realizar una proyección de la línea de interés. En cambio, la segunda opción es emplear una transformación de perspectiva, lo que nos permitirá mapear las coordenadas del balón en el plano de la cancha. 
Ademas para un buen funcionamiento necesitamos definir una (ROI) que es la región de interés que en nuestro caso es la linea, esta principalmente la tenemos definida con sus coordenadas manuales.

![ROI](https://github.com/alecacerestel/ProyectoPdi/assets/66189800/d57220f2-1818-4d63-95ca-009512775fea)

En la imagen presentada, se puede apreciar la Región de Interés (ROI) que ha sido definida manualmente. Esta ROI se delimita mediante la identificación manual de los puntos clave que la rodean. Posteriormente, se aplica una máscara negra, que es una imagen binaria, con el propósito de excluir el área que no es relevante para nuestro análisis.

# Videos 

Aunque trabajamos con muchos videos de internet, tambien grabamos nuestros propios videos para probar el sistema. 

[Videos Jugando en cancha con drone](https://usmcl-my.sharepoint.com/personal/alejandro_caceresz_usm_cl/_layouts/15/onedrive.aspx#csf=1&web=1&e=alc7kR&cid=913926a0-efc1-4cb1-a344-92215277bd91&id=%2fpersonal%2falejandro_caceresz_usm_cl%2fDocuments%2fPDI&FolderCTID=0x01200029AF84037E37BF4F813CB403FADC8E25&view=0)

[Videos celular](https://usmcl-my.sharepoint.com/personal/alejandro_caceresz_usm_cl/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Falejandro%5Fcaceresz%5Fusm%5Fcl%2FDocuments%2FVideos%20PDI&view=0)