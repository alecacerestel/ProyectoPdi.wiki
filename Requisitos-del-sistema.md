# Requisitos del sistema
## Requisitos funcionales
* Captura de video: 
El sistema debe procesar video desde grabaciones de partidos.
* Detección de la pelota:
El sistema debe ser capaz de detectar la pelota.
* Segmentación de la pelota: 
El sistema debe aislar la pelota de los otros objetos.
* Detección de contacto con la línea: 
EL sistema debe ser capaz de identificar el momento de contacto con el suelo.
* Entrenamiento del modelo:
Si decidimos usar deep-learning, el sistema debe ser capaz de permitir el entrenamiento del modelo.
* Escalabilidad:
Como todo buen software este debe ser capaz de ser actualizado y mantenido en el tiempo para poder incorporar mejoras y corregir errores. 
 
## Requisitos No funcionales
Los requisitos no funcionales describen características y restricciones del sistema que no hacen referencia a funciones del mismo, pero que son igualmente importantes para el éxito.
* Tiempo de procesamiento:
El sistema debe entregar los resultados en un tiempo razonable (idealmente menos de 2 minutos para no detener el partido por mucho tiempo).
* Escalabilidad:
Si se aumentan la cantidad de cámaras, esperamos el sistema pueda llegar a ser capaz de manejar el volumen de datos recibido.
* Robustez:
El sistema debe ser capaz de funcionar correctamente en condiciones adversas como lo puede la luz variable, calidad del video y la configuración de la cámara (los fps por ejemplos).
* Costo:
El costo de implementar el sistema no debe ser muy grande, planteamos como objetivo que se pueda implementar con una cámara de teléfono y un computador para procesar los videos.

## Requisitos de interfaces
Interfaces externas que el sistema debe satisfacer
1. Interfaz de cámara:
  * Evento: Captura de video desde la cámara
  * Respuesta: El sistema debe recibir y procesar el video, logrando identificar momentos claves, tales como el contacto con la superficie del suelo.

2. Interfaz de usuario:
  * Evento: Interacción de los usuarios, tales como iniciar la revisión de un momento en específico.
  * Respuesta: El sistema recibe comandos del usuario a través de la interfaz de usuario y responde de acuerdo a las solicitudes, como mostrar la repetición de un punto.
 
3. Interfaz de configuración:
  * Evento: Configuración y calibración del sistema.
  * Respuesta: El sistema debe permitir la configuración y adaptación de nuevos parámetros, esto con el objetivo de que no sea susceptible a los cambios de luz o algún otro parámetro externo. 


# Requisitos de ambiente
## Hardware de desarrollo
Hardware mínimo necesario para el desarrollo del proyecto. 
1. Cámaras: 
Planeamos usar cámaras de teléfonos celulares, pero ya que la calidad de imágenes varias mucho entre dispositivo, decidimos grabar a 1080p a 60 fps, con iso min,max = [100,400], haciendo uso de filtros de densidad neutra dependiendo de la luz, buscamos que la imagen sea lo más similar independiente las condiciones de luz o el espacio. 
2. Computador:
El sistema estará pensado para funcionar en una computadora

## Software de desarrollo
En base a lo visto en clases esperamos utilizar como lenguaje de programación python, ya que, hay gran variedad de bibliotecas que nos ayudaran a resolver la problemática. Asimismo, no nos cerramos a la posibilidad de usar otro lenguaje de programación como c++.

Asimismo, planeamos usar un jupyter notebook que contenga el proyecto (puede cambiar a futuro debido a la complejidad). 
## Datasets e Imágenes/Videos de Prueba

Aquí se encontrarán los links a distintos repositorios o información que nos pueda ser relevante para el proyecto.
 
[Dataset usado para entrenamiento del modelo YOLOv8](https://universe.roboflow.com/shukur-sabzaliev-bh7pq/volleyball-tracking/dataset/13)
## Perfiles de usuario

Ya que nuestro proyecto se enfoca en el voleibol, los usuarios esperados serán participes de este deporte. 

* Árbitros:
Los árbitros son el usuario final principal, ya que, utilizarían el sistema para tomar decisiones precisas en situaciones que lo ameriten.

* Entrenadores y personal técnico: 
Todo el personal de un equipo debería poder acceder a este sistema, con el objetivo de revisar y analizar el rendimiento del equipo, asimismo identificar momentos claves. 

Consideramos que nuestros usuarios son personas que participan activamente del deporte.