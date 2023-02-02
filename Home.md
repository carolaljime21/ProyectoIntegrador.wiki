**PROYECTO INTEGRADOR**

Integrantes: 
- Carolina Alvarado Jimenez
- Kevin Barrazueta
- Victor Mendoza

Materia: Programacion funcional y reactiva

Tema: MoviesDB

1. TABLA DE DATOS

| NOMBRE | TIPO DATO| REFERENCIA DATO | PROPÓSITO | OBSERVACIONES | 
| -- | -- | -- | -- | -- |
| index | String | Int |Posición de la película en la tabla | Podemos ubicar de mejor manera la posición de la película dentro de nuestra tabla|
| budget | String| Double | Presupuesto de la película | Podemos conocer el presuesto que se ocupó en el desarrollo de la película |
| genres | String| String | Genero de la película | Nos informa sobre el genero o tipo de cada película|
| homepage | String| String | Página web de la pelicula | Link que nos dirige a una página web con información sobre la película|
| id | String| Int | Identificación de la película | Código que le dan a la película para poder identificarla|
| keywords | String| String | Palabras claves de la película | Palabras que nos ayudan a estar mas dentro del contexto de la película|
| original_lenguage | String| String | Lenguaje original de la película| Lenguaje en el que la película fue creada originalmente|
| original_title | String| String |Título de la película | Título con el que se desarrolló desde un inicio la película|
| overview | String| String | Descripción previa de la película| Nos da un pequeño contexto de lo que va a tratar la película|
| popularity | String| Double |Popularidad de la película | Tenemos informacion de que tanta popularidad tuvo la película|
| production_companies | String| JSON |Compañias que colaboraron en la película | Gracias a un formato JSON obtenemos información de cada compañía|
| production_countries | String| JSON |Países en donde se fue desarrollando la película | Gracias a un formato JSON obtenemos información de cada país|
| release_date | String| String | Fecha | Fecha de lanzamiento de la película |
| revenue | String| Double | Ingresos de la película| Conocemos una gran cantidad de cifras que nos dan a conocer los ingresos que tuvo cada película|
| runtime | String| Double | Tiempo de duración| Duración de la película dada en minutos|
| spoken_languages | String| String | Lenguajes de los que dispone la película| Lenguajes en los que está narrada y traducida la película|
| status | String| String |Estado en la que se encuentra la película | Podemos conocer cual es el estado de la película (Publicada, en proceso, etc)|
| tagline | String| String | Eslogan basada en la película| Frase que define a la película|
| title | String| String |Título de la película | - |
| vote_average | String| Double |Votos en promedio de la película | - |
| vote_count | String| Double |Conteo de votos de la película | - |
| cast | String| String | Actores y actrices de la película| Gracias a un formato JSON obtenemos informacion concreta como el nombre, edad, genero, etc. De los actores y actrices de cada película |
| crew | String| JSON | Equipo de producción de la película | Gracias a un formato JSON obtenemos informacion concreta como el nombre, edad, genero, funcion, etc. De los miembros del equipo de porducción de cada película |
| director | String| String | Director de la película| Nombre y apellido del director de cada película|

2. ANALISIS DE DATOS DE TABLAS NUMÉRICAS

| NOMBRE | ANÁLISIS | 
| -- | -- |
| index |  Enumera las películas y junto con sus características que se tratan en el documento |
| budget | Cantidad que nos permite conocer el presupuesto que se ha invertido en la película| 
| id | Cifra numérica que nos ayudará a identifcar a cada película sin necesidad del título ya que este id es único en cada película |
| popularity | Nos da un aproximado del impacto que ha tenido esta película en su momento|
| revenue | Cantidad que nos permite conocer las ganancias de cada película| 
| runtime | Tiempo de duración de la película expresanda en segundos|
| vote_average | Cantidad en promedio de la cantidad de votos que recibió cada película |
| vote_count | Aproximado del conteo de votos que obtuvo la película|


3. ANALISIS DE DATOS DE TABLAS DE TEXTO

| NOMBRE | ANALISIS |
| -- | -- | 
| genres | Esta tabla nos permite conocer el tipo o género de cada película como fantaía, crimen, acción, aventura, drama, etc.| 
| homepage | Es una cadena en la cual está escrito un link, el mismo que al buscarlo en algún navegador web nos dirige hacia la página de la película, en la cual nos brinda informacion de la misma y un poco de multimedia | 
| keywords | Unas cuantas palabras claves que nos ayudan a tener un poco del contexto de la película| 
| original_lenguage | Lenguaje en el que la película se creo originalmente, en su mayoria en "en/ingles/english"|
| original_title | Título el cual el director de la película decidicó crear originalmente la película |
| overview | Previa reseña de la película para entrar un poco mas en contexto de la misma, un pequeño resumen de lo que pasará a lo largo de la misma|
| release_date | Fecha en la cual se plublicó la película| 
| spoken_languages | Lenguajes en los que se logró traducir la película, tomando en cuenta el lenguaje original de la misma| 
| status | Estado en el que se encuentra la película, en su maypría todos publicados|
| tagline | Nos hace referencia a una pequeña frase o un pequeño eslogan que identifica a la película|
| title | El título con el cual fue publicada la película|
| director | Aquí unicamente encontramos el nombre y el apellido del productor de cada película| 
