# Trabajo Futuro para un posible hito 4. 
## Creación de una sola interfaz
* Captura de video: 
El sistema debe procesar video desde grabaciones de partidos.
* Detección de la pelota:
El sistema debe ser capaz de detectar la pelota.
* Segmentación de la pelota: 
El sistema debe aislar la pelota de los otros objetos.
 
## Mejorar rendimiento
En el transcurso del proyecto, nos encontramos con un desafío recurrente relacionado con la necesidad de acelerar el procesamiento de YOLO al analizar videos. Este problema surge debido a que YOLO aborda el análisis frame por frame. En situaciones en las que nuestro video tiene una duración de 20 segundos y fue grabado a 30 fotogramas por segundo (fps), YOLO se enfrenta a la tarea de analizar 600 imágenes, lo cual resulta ser una carga considerable. En respuesta a esta problemática, surgió la idea, inspirada en las presentaciones de otros equipos (específicamente la piscina), de mostrar el video conforme YOLO realiza el procesamiento, pero con un retraso deliberado de entre 4 a 6 segundos. Esta estrategia permitiría que YOLO continúe su trabajo de manera efectiva.

Otra consideración que hemos planteado es la posibilidad de reducir el tamaño de la red. Sin embargo, esta opción conlleva la pérdida de precisión, un sacrificio que no consideramos adecuado dado que nuestra prioridad recae en la precisión más que en la velocidad.

Hemos explorado también otros factores que podrían influir positivamente, como la paralelización. Implementar técnicas de paralelización, como el procesamiento en lotes o dividir la imagen en partes y procesarlas simultáneamente, podría proporcionar resultados más rápidos.

En cuanto al aspecto del hardware, varios miembros del equipo experimentaron dificultades al ejecutar algunas versiones del código, desde bloqueos del ordenador hasta demoras significativas de hasta 10 minutos o más para procesar un video de tan solo 10 segundos. Consideramos que la utilización de hardware de GPU más potente podría tener un impacto significativo en la mejora del rendimiento de YOLO.

Es fundamental mantener un equilibrio entre la velocidad y la precisión, ya que algunas optimizaciones pueden afectar la calidad de las detecciones. Planeamos llevar a cabo pruebas exhaustivas para evaluar cómo cada ajuste afecta el rendimiento y la calidad de nuestro modelo, asegurándonos de tomar decisiones informadas basadas en resultados concretos.





## Mayor entrenamiento

## Trayectoria y parábola de la pelota