# **PROYECTO INTEGRADOR**

Integrantes: 
- Carolina Alvarado Jimenez
- Kevin Barrazueta
- Victor Mendoza

Materia: Programacion funcional y reactiva

Tema: MoviesDB

## *1. TABLA DE DATOS*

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

## *2. ANALISIS DE COLUMNAS NUMERICAS*
### Presuspuesto / Budget

|Pelicula con mayor presupuesto |Pirates of the Caribbean: On Stranger Tides | 380000000   |
| -- | -- | -- |
|Pelicula con menor presupuesto| The Cat in the Hat | 0 |
|Pelicula con menor presupuesto sin 0 | Modern Times | 1 |


|Promedio presupuesto con ceros | 429809 |
|-- | -- |
|Promedio presupuesto sin ceros | 548160 |

![presupuestos](https://user-images.githubusercontent.com/92696939/216454730-8de7cb54-d355-409f-9b80-b91a4ab3a511.png)

### Popularidad / Popularity

|Pelicula con mayor popularidad | Minions | 875.581305 |
| -- | -- | -- |
|Pelicula con menor popularidad |America Is Still the Place|0.0|
|Pelicula con menor popularidad (sin 0)| Alien Zone|3.7200000000000004E-4|


|Promedio propularidad con ceros| 21,492301|
|--|--|
|Promedio popularidad sin ceros| 429898 |

![popularidad](https://user-images.githubusercontent.com/92696939/216454993-04849c68-5a30-41b2-9e55-a291eeec269e.png)

### Ingresos / Revenue

|Pelicula con mayores ingresos| Avatar | 2.787965087E9|
|--|--|--|
|Pelicula con menores ingresos| The Lovers | 0.0 |
|Pelicula con menores ingresos (sin 0)| Split Second|5.0|

|Promedio ingresos con ceros| 82260638|651676|
|--|--|--|
|Promedio ingresos sin ceros| 117031352|915877 |

![ingresos](https://user-images.githubusercontent.com/92696939/216455945-14af87c5-37d6-4f0f-acc5-5fd3d223ebaa.png)

### Tiempo Duración / Run Time 

|Pelicula con mayor duración| Carlos | 338.0 |
|--|--|--|
|Pelicula con menor duración| The Tooth Fairy | 0.0 |
|Pelicula con menor duración sin 0| Død snø | 14.0 |


|Promedio duración con ceros| 106 | 875859 |
|--|--|--|
|Promedio duración sin ceros| 107 | 660722 |

![duración](https://user-images.githubusercontent.com/92696939/216456426-d3f148e2-96bc-4191-9c8c-a3754002d9cc.png)

### Votos en Promedio / Vote Average

|Pelicula con mayor promedio de votos| Stiff Upper Lips|10.0|
|--|--|--|
|Pelicula con menor promedio de votos| Black Water Transit|0.0|
|Pelicula con menor promedio de votos sin 0| Dwegons|0.5|

|Promedio de votos en promedio con ceros| 6|092172|
|--|--|
|Promedio de votos en promedio sin ceros| 6|173143 |

![votospromedio](https://user-images.githubusercontent.com/92696939/216456983-fb334e07-1b53-4a7e-8879-544bfe0357d0.png)

### Conteo de Votos / Vote Count

|Pelicula con mayor conteo de votos|Inception|13752.0|
|--|--|--|
|Pelicula con menor conteo de votos| Black Water Transit|0.0|

Pelicula con menor conteo de votos sin 0: (Déjà Vu,1.0)

Promedio de conteo de votos con ceros: 690,217989

Promedio de conteo de votos sin ceros: 699,244252

![conteovotos](https://user-images.githubusercontent.com/92696939/216457269-39f33e5c-4772-48b8-ba74-1d25165823c1.png)

## *3. ANALISIS DE COLUMNAS DE TEXTO*

### Genero / Genere

El genero menos utilizado es: (Adventure Action Thriller Mystery,1) 

El genero mas utilizado es: (Drama,370) 

![genres](https://user-images.githubusercontent.com/92696939/216461987-4d357876-69cd-4d8e-af5a-1b72bd7bcc70.png)

### Lenguaje Original / Original Language

El codigo menos utilizado es: (is,1) 

El codigo mas utilizado es: (en,4505)

![lenguajeor](https://user-images.githubusercontent.com/92696939/216462020-37f56365-dbeb-4e07-b6e1-b69ba7cd2170.png)

### Titulo Original / Original Title

El titulo menos utilizado es: (Skyfall,1) 

El titulo mas utilizado es: (Batman,2)

### Fecha de Lanzamiento / Release Date

La fecha menos lanzamientos fue: (1996-07-24,1) 

La fecha con mas lanzamientos fue: (2006-01-01,10)

![date](https://user-images.githubusercontent.com/92696939/216462075-8c4b9f38-e7c7-4bf3-86a2-26b1b2adbd95.png)

### Estado / Status

El estado menos utilizado fue: (Post Production,3)

El estado mas utilizado fue: (Released,4795)

![status](https://user-images.githubusercontent.com/92696939/216462101-d008f03f-3a8b-44a2-ad96-7df130e9c172.png)

### Titulo / Title

El titulo con menos apariciones fue: (Down & Out With The Dolls,1) 

El titulo con mas apariciones fue: (Batman,2) 

### Director / Director

El director con menos apariciones fue: (Greg Coolidge,1) 

El director con mas apariciones fue: (Steven Spielberg,27) 

![director](https://user-images.githubusercontent.com/92696939/216462881-f8c2883b-ab0a-4d99-ba2a-0c535e940b3c.png)




 




