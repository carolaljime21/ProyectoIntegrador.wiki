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

![image](https://user-images.githubusercontent.com/92696939/217856547-4c7cb474-c62d-4576-bfab-1bf6d9367405.png)

### Popularidad / Popularity

|Pelicula con mayor popularidad | Minions | 875.581305 |
| -- | -- | -- |
|Pelicula con menor popularidad |America Is Still the Place|0.0|
|Pelicula con menor popularidad (sin 0)| Alien Zone|3.7200000000000004E-4|


|Promedio popularidad con ceros| 21,492301|
|--|--|
|Promedio popularidad sin ceros| 429898 |

![image](https://user-images.githubusercontent.com/92696939/217857530-d49e9625-84a8-4f45-8fdb-aa695dca1c9c.png)

### Ingresos / Revenue

|Pelicula con mayores ingresos| Avatar | 2.787965087E9|
|--|--|--|
|Pelicula con menores ingresos| The Lovers | 0.0 |
|Pelicula con menores ingresos (sin 0)| Split Second|5.0|

|Promedio ingresos con ceros| 82260638|651676|
|--|--|--|
|Promedio ingresos sin ceros| 117031352|915877 |

![image](https://user-images.githubusercontent.com/92696939/217857109-0ee68c37-9c78-43a4-b2a4-9c4e80d1bb6a.png)

### Tiempo Duración / Run Time 

|Pelicula con mayor duración| Carlos | 338.0 |
|--|--|--|
|Pelicula con menor duración| The Tooth Fairy | 0.0 |
|Pelicula con menor duración sin 0| Død snø | 14.0 |


|Promedio duración con ceros| 106 | 875859 |
|--|--|--|
|Promedio duración sin ceros| 107 | 660722 |

![image](https://user-images.githubusercontent.com/92696939/217857221-a63a0485-26db-4ba1-8a40-7364d36ef409.png)

### Votos en Promedio / Vote Average

|Pelicula con mayor promedio de votos| Stiff Upper Lips|10.0|
|--|--|--|
|Pelicula con menor promedio de votos| Black Water Transit|0.0|
|Pelicula con menor promedio de votos sin 0| Dwegons|0.5|

|Promedio de votos en promedio con ceros| 6|092172|
|--|--|--|
|Promedio de votos en promedio sin ceros| 6|173143 |

![image](https://user-images.githubusercontent.com/92696939/217857363-2b1018cb-709e-4336-b31d-b33c7acebd28.png)

### Conteo de Votos / Vote Count

|Pelicula con mayor conteo de votos|Inception|13752.0|
|--|--|--|
|Pelicula con menor conteo de votos| Black Water Transit|0.0|
|Pelicula con menor conteo de votos sin 0| Déjà Vu|1.0|

|Promedio de conteo de votos con ceros| 690 |217989|
|--|--|--|
|Promedio de conteo de votos sin ceros| 699|244252|

![image](https://user-images.githubusercontent.com/92696939/217858108-2e01c2c4-711a-46b4-8651-d49960a2b499.png)


## *3. ANALISIS DE COLUMNAS DE TEXTO*

### Genero / Genere

|El genero menos utilizado es | Adventure Action Thriller Mystery | 1 |
|--|--|--|
|El genero mas utilizado es| Drama|370|

![image](https://user-images.githubusercontent.com/92696939/217858713-79616c25-b7d3-45b5-92d8-6079486c32f0.png)

### Lenguaje Original / Original Language

|El codigo menos utilizado es| is |1| 
|--|--|--|
|El codigo mas utilizado es| en |4505|

![image](https://user-images.githubusercontent.com/92696939/217859122-e0e3fd09-4fa5-42f8-93a1-99890394b2ee.png)

### Titulo Original / Original Title

|El titulo menos utilizado es | Skyfall |1| 
|--|--|--|
|El titulo mas utilizado es | Batman |2|

### Fecha de Lanzamiento / Release Date

|La fecha menos lanzamientos fue| 1996-07-24|1|
|--|--|--|
|La fecha con mas lanzamientos fue| 2006-01-01|10|

![image](https://user-images.githubusercontent.com/92696939/217859701-0419fe9e-af3a-424e-a214-e7775e42f7e0.png)

### Estado / Status

|El estado menos utilizado fue| Post Production |3|
|--|--|--|
|El estado mas utilizado fue| Released |4795|

![image](https://user-images.githubusercontent.com/92696939/217860201-483e3b68-a0fa-4e28-9a62-772ca05c438c.png)

### Titulo / Title

|El titulo con menos apariciones fue| Down & Out With The Dolls |1| 
|--|--|--|
|El titulo con mas apariciones fue| Batman |2| 

### Director / Director

|El director con menos apariciones fue| Greg Coolidge |1| 
|--|--|--|
|El director con mas apariciones fue| Steven Spielberg |27| 

![image](https://user-images.githubusercontent.com/92696939/217860909-9936f7c5-494a-419d-96fe-d8ddb98b6c3c.png)

## 3. CREW

### Director / Director 

![image](https://user-images.githubusercontent.com/92696939/217960230-b8d68a59-f161-4a74-a017-23033e1643e8.png)

### Pagina de inicio / Home Page

![image](https://user-images.githubusercontent.com/92696939/217960325-b59adc7b-0ad2-4e91-a751-5d79c99f77dd.png)

### Palabras Clave / Keywords

![image](https://user-images.githubusercontent.com/92696939/217960392-9d4e5b93-6d5e-44c6-9383-a0237e752e13.png)

### Peliculas / Movies

![image](https://user-images.githubusercontent.com/92696939/217960495-051f8e35-cbd6-4419-ab7f-e8308050fc18.png)

### Compañías de Producción / Production Companies

![image](https://user-images.githubusercontent.com/92696939/217960630-b5093394-a76f-4501-8d63-161ba6c3b39b.png)

### Paises / Countres 

![image](https://user-images.githubusercontent.com/92696939/217960700-8f5fc27b-6935-4882-8e4f-f7bc9f3e2b8d.png)




 




