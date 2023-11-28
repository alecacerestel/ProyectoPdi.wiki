
## Objetivo general
Desarrollar un sistema basado en procesamiento de imágenes para poder hacer una selección de frames en videos mediante el cual podremos extraer el momento de contacto entre el balón y la superficie de juego. Esto lo haremos mediante diferentes herramientas ofrecidas por la librería openCV y de técnicas aprendidas en el curso.
## Hitos
| Objetivos      | Hito 1          | Hito 2          | Hito 3          |
| -------------- | -------------- | -------------- | -------------- |
| Objetivo General | Analisis de cancha y balon con filtros | Entrenamiento modelo YoloV8 e interfaz de usuario | Crear sistema que ayude a definir salidas de balon  |

## Objetivos Específicos
* Objetivo 1: Investigación de las funciones y herramientas para diferenciación de objetos de interés
* Objetivo 2: Detección de objetos de interes
* Objetivo 3: Determinación del frame de interés 
* Objetivo 4: Funciones a utilizar para el frame de interés
* Objetivo 5: Evaluar rendimiento del procesamiento
* Objetivo 6: Evaluar mejoras o posibles cambios para el siguiente Hito
* Objetivo 7: Creación de la interfaz de usuario



## Actividades y logros para Hito 1
|       Actividad | responsable | Participación equipo | Fecha comienzo | Fecha termino | % de avance |link|
|--------------|--------------|--------------|--------------|--------------|--------------|--------------|
| O1 investigación de diferentes funciones y herramientas para la diferenciación de los objetos de interés | Aguilera-Cáceres-Cáceres-Machuca-Zamora | 100% | 25-09-2023 | 05-12-2023 | 15% |
| O1.1 Investigar métodos asociados a análisis de videos | Aguilera-Cáceres-Cáceres-Machuca-Zamora | 100% | 14-09-2023 | 01-10-2023 | 80% |
| 01.2 Búsqueda de videos o pruebas de cámaras para la obtención de videos sobre la línea de fondo de la cancha de voleibol|Zamora-Machuca-C.Cáceres |50-50|15-09-2023|25-09-2023 | 100% |
| 01.3 Elección de filtros para la eliminación de ruido, resaltado de bordes del balón y cambios de intensidad|machuca-C.caceres|100%|28-09-2023|01-10-2023| 100% |
| 01.4 Investigación de plataformas de machine learning y redes neuronales para seguimiento de balón|machuca-C.caceres|100%|14/10/2023|26/10/2023| 80% |
| 01.5 Investigación de Geometría Proyectiva|machuca-C.caceres-Zamora|100%|11/10/2023|11/2023| 100% |
| 02 Detección de objetos de interes| C.Cáceres-Machuca-Zamora | 100% | 25-09-2023 | 15-10-2023 | 100% |https://github.com/alecacerestel/ProyectoPdi/tree/main/Yolov8%2Binterrfaz
| O2.1Pruebas de los filtros elegidos sobre videos seleccionados en la actividad anterior para poder diferenciar el balón| C.Cáceres-Machuca-Zamora | 100% | 01-10-2023 | 25-10-2023 | 100% |
| 02.2 Prueba de los filtros elegidos sobre los videos elegidos para poder diferenciar la línea de fondo| C.Cáceres-Machuca |100%| 31-09-2023 | 15-10-2023 |100%
| 02.3 O2.3 Pruebas de modelos de machine learning para seguimiento de balón| C.Cáceres-Zamora|100%| 19-10-2023 | 05-12-2023 |80%
| 03 Determinación del frame de interés|  |  | | |
| 03.1 Encontrar el frame en el que ocurre el contacto del balón con la superficie del suelo cercana a la línea de fondo de la cancha | Cáceres-Aguilera-Zamora| Cáceres 30% Aguilera 30% Zamora 40% | 31-09-2023 | 14-10-2023 | 80% |
| 03.2 Separar el frame del video original generando un nuevo archivo| A. Cáceres |40%|13-10-2023|18-10-2023|50%|
| 03.3 Generar una repetición del frame de interés| Aguilera-A. Cáceres |40%|30-10-2023|04-11-2023|0%
| 04 Funciones a utilizar para el frame de interés|  |  |  |  |  |
| 04.1 Investigación de librerías de Opencv para determinar si el balón está dentro o fuera de la cancha de juego| C. Cáceres |100%|10-09-2023|10-10-2023|90%|
| 04.2 Implementar función de pausado del frame para determinar si está en contacto con la línea de fondo o no | Aguilera-A. Cáceres | 100% | 22-09-2023 | 15-10-2023 | 100% |
|O5 Evaluar rendimiento del procesamiento|Aguilera-Caceres-Caceres-Machuca-Zamora|100%| 27-09-2023 | 05-12-2023 | 40% |
|O6 Evaluar mejoras o posibles cambios|Machuca-Zamora|40%| 27-09-2023 | 05-12-2023 | 40% |
|O7 Desarrollo de la interfaz de usuario ||||||
|O7.1 Diseño de la interfaz de usuario | C. Cáceres-A. Caceres-Machuca-Zamora|100%| 13/10/2023 | 26/10/2023 | 85% |
|O7.2 Realizar un prototipo de la interfaz de usuario | A. Cáceres|100%| 13-10-2023 | 24-10-2023 | 40% |
|O7.3 Interfaz funcional para el usuario | Aguilera-A. Caceres - Machuca|100%| 26-10-2023 | 05-12-2023 | 100% |https://github.com/alecacerestel/ProyectoPdi/tree/main/Yolov8%2Binterrfaz|
## Carta Gantt.
| Objetivo/Logro | Inicio | Final | 25-09-2023 | 02-10-2023 | 09-10-2023 | 16-10-2023 | 23-10-2023 | 30-10-2023 | 06-11-2023 | 13-11-2023 | 20-11-2023 | 27-11-2023 | 04-11-2023 | responsable |
|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|
| Objetivo 1 |  |  |  |  |  |  |  |  |  |  |  |  |  | Aguilera-Cáceres-Cáceres-Machuca-Zamora |
| O1.1 | 25/09/2023 | 5/12/2023 |  |  |  |  |  |  |  |  |  |  |  | Aguilera-Cáceres-Cáceres-Machuca-Zamora |
| O1.2 | 14/09/2023 | 25-09-2023 |  | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | Cáceres-Cáceres |
| O1.3 | 15/09/2023 | 25/09/2023 |  | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | Cáceres-Machuca |
| O1.4 | 14/10/2023 | 31/10/2023 |  |  |  |  |  |  |  |  |  |  |  | C. Cáceres-Machuca-Zamora |
| O1.5 | 11/10/2023 | 20/11/2023 |  |  |  |  |  |  |  |  |  |  |  | C. Cáceres-Machuca |
| O2.1 | 01-10-2023 | 25-10-2023 |  |  |  |  |  | FINALIZADO | FINALIZADO |  | FINALIZADO | FINALIZADO | FINALIZADO | C. Cáceres-Machuca-Zamora |
| O2.2 | 1/10/2023 | 25/10/2023 |  |  |  |  |  | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | C. Cáceres-Machuca |
| O2.3 | 19/10/2023 | 5/12/2023 |  |  |  |  |  |  |  |  |  |  |  | C. Cáceres-Zamora |
| Objetivo 3 | 25-09-2023 | 20-10-2023 |  |  |  |  |  |  |  |  |  |  |  | Aguilera-A. Cáceres |
| O3.1 | 31/09/2023 | 31/10/2023 |  |  |  |  |  |  |  |  |  |  |  | A. Cáceres-Aguilera |
| O3.2 | 13/10/2023 | 31-10-2023 |  |  |  |  |  |  |  |  |  |  || A. Cáceres-Zamora |
| O3.3 | 30/10/2023 | 4/11/2023 |  |  |  |  |  |  |  |  |  |  |  | Aguilera-A. Cáceres |
| Objetivo 4 |  |  |  |  |  |  |  |  |  |  |  |  |  | Aguilera-Cáceres-Cáceres |
| O4.1 | 25-09-2023 | 10-10-2023 |  |  |  | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | Aguilera-Cáceres-Machuca |
| O4.2 | 22-09-2023 | 15-10-2023 |  |  |  | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | FINALIZADO | Aguilera-Machuca |
| Objetivo 5 | 27/09/2023 | 5/12/2023 |  |  |  |  |  |  |  |  |  |  |  | A. Cáceres-Zamora |
| Objetivo 6 | 27/09/2023 | 5/12/2023 |  |  |  |  |  |  |  |  |  |  |  | Aguilera-Cáceres-Cáceres-Machuca-Machuca |
| Objetivo 7 | 13/10/2023 | 26/10/2023 |  |  |  |  |  |  |  |  |  |  |  | A. Cáceres-Zamora |
| O7.1 | 13/10/2023 | 31/10/2023 |  |  |  |  |  |  |  |  |  |  |  | A. Caceres-Cáceres-Machuca-Zamora |
| O7.2 | 13/10/2023 | 24/10/2023 |  |  |  |  |  | FINALIZADO | FINALIZADO |  | FINALIZADO | FINALIZADO | FINALIZADO | A. Cáceres |
| O7.3 | 13/10/2023 | 31/10/2023 |  |  |  |  |  |  |  |  |  |  |  | Aguilera-A. Caceres |
## Acerca de los archivos
Carpeta interfaz: incluye archivo de jupyter para prototipo inicial de la interfaz y un video de prueba