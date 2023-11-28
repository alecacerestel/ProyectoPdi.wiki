# Trabajo Futuro para un posible hito 4. 
## Consolidación de funciones en una única interfaz
Queremos consolidar todas las funciones del sistema en una sola interfaz unificada para simplificar la experiencia del usuario y facilitar el manejo de las capacidades del sistema. Aunque hemos avanzado significativamente en este aspecto desde la presentación final, permitiendo la reproducción automática del video después del procesamiento, aún enfrentamos desafíos al intentar aplicar geometría proyectiva en la misma interfaz. Creemos que esta dificultad puede estar relacionada con el hecho de que trabajamos con un video y queremos analizar una imagen.
 
## Mejorar rendimiento
En el transcurso del proyecto, nos encontramos con un desafío recurrente relacionado con la necesidad de acelerar el procesamiento de YOLO al analizar videos. Este problema surge debido a que YOLO aborda el análisis frame por frame. En situaciones en las que nuestro video tiene una duración de 20 segundos y fue grabado a 30 fotogramas por segundo (fps), YOLO se enfrenta a la tarea de analizar 600 imágenes, lo cual resulta ser una carga considerable. En respuesta a esta problemática, surgió la idea, inspirada en las presentaciones de otros equipos (específicamente la piscina), de mostrar el video conforme YOLO realiza el procesamiento, pero con un retraso deliberado de entre 4 a 6 segundos. Esta estrategia permitiría que YOLO continúe su trabajo de manera efectiva.

Otra consideración que hemos planteado es la posibilidad de reducir el tamaño de la red. Sin embargo, esta opción conlleva la pérdida de precisión, un sacrificio que no consideramos adecuado dado que nuestra prioridad recae en la precisión más que en la velocidad.

Hemos explorado también otros factores que podrían influir positivamente, como la paralelización. Implementar técnicas de paralelización, como el procesamiento en lotes o dividir la imagen en partes y procesarlas simultáneamente, podría proporcionar resultados más rápidos.

En cuanto al aspecto del hardware, varios miembros del equipo experimentaron dificultades al ejecutar algunas versiones del código, desde bloqueos del ordenador hasta demoras significativas de hasta 10 minutos o más para procesar un video de tan solo 10 segundos. Consideramos que la utilización de hardware de GPU más potente podría tener un impacto significativo en la mejora del rendimiento de YOLO.

Es fundamental mantener un equilibrio entre la velocidad y la precisión, ya que algunas optimizaciones pueden afectar la calidad de las detecciones. Planeamos llevar a cabo pruebas exhaustivas para evaluar cómo cada ajuste afecta el rendimiento y la calidad de nuestro modelo, asegurándonos de tomar decisiones informadas basadas en resultados concretos.

## Mayor entrenamiento
Aunque con el entrenamiento actual del modelo ya no enfrentamos problemas con las cabezas, creemos que aún le falta un poco de entrenamiento. Por ejemplo, si hay un balón de otro deporte (digamos, baloncesto) en el fondo, también es detectado. Queremos evitar esto y acotar nuestra solución. Considerando que esperamos que este programa se utilice en partidos de vóley, no debería haber ningún elemento externo que pueda complicar este proceso. Creemos que una capa adicional de entrenamiento sería solo para asegurar la fiabilidad del modelo.

## Trayectoria y parábola de la pelota
En base a la retro-alimentación de la presentación, planeamos implementar funcionalidades que analicen y muestren la trayectoria de la pelota, proporcionando información visual sobre su movimiento en la cancha. Esto se hace con el objetivo de determinar si la pelota está dentro o fuera de la cancha, complementando así la homografía. Para lograrlo, debemos:
* desarrollar un algoritmo que trace la trayectoria y la parábola de la pelota basándose en su movimiento
* Integrar la representación gráfica de la trayectoria en la interfaz de usuario para su visualización