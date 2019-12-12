# Decide-Articuno-Postprocesamiento
* Grupo 1
* ID de opera: 142
* Curso escolar: 2019/2020
* Asignatura: Evolución y gestión de la configuración
* Milestone en el que se entrega la documentación: M3

## Miembros del equipo
* [Ordoño Caro, Martín](https://github.com/MartinOrdonoCaro)
* [Negrón Fernández, Daniel](https://github.com/daniarcaa)
* [Hernández Domínguez, Jesus](https://github.com/jesushd103)
* [Pan Collantes, Rubén](https://github.com/rubendpan)
* [Gonzalez Gonzalez, Jose Miguel](https://github.com/josgongon9)
* [Hermoso Núñez, Roberto](https://github.com/RobertoHermoso)

## Enlaces de interes
* Repositorio de código
* Sistema desplegado
* Otros enlaces de interes...

# Diario del equipo
* Total de reuniones: TR
* Total de reuniones presenciales: TRP
* Total de reuniones virtuales: TRV
* Total de tiempo empleado en reuniones presenciales: TTRP
* Total de tiempo empleado en reuniones virtuales: TTRP

## Actas de reuniones importantes
### ACTA 2019-10
* Asistentes:
  * Ordoño Caro, Martín
  * Negrón Fernández, Daniel
  * Hernández Domínguez, Jesus
  * Pan Collantes, Rubén
  * Gonzalez Gonzalez, Jose Miguel
  * Hermoso Núñez, Roberto

* Acuerdos tomados:
  * Acuerdo 2019-10-02: Fundación del equipo

### ACTA 2019-11
* Asistentes:
  * Ordoño Caro, Martín
  * Negrón Fernández, Daniel
  * Hernández Domínguez, Jesus
  * Pan Collantes, Rubén
  * Gonzalez Gonzalez, Jose Miguel
  * Hermoso Núñez, Roberto

* Acuerdos tomados:
  * Acuerdo 2019-11-26:

### ACTA 2019-12
* Asistentes:
  * Ordoño Caro, Martín
  * Negrón Fernández, Daniel
  * Hernández Domínguez, Jesus
  * Pan Collantes, Rubén
  * Gonzalez Gonzalez, Jose Miguel
  * Hermoso Núñez, Roberto

* Acuerdos tomados:
  * Acuerdo 2019-12-12: Issues, distribucción de funcionalidades, tests, 
 
# Documento del proyecto
## Resumen ejecutivo

### Indicadores del proyecto
### Integración con otros equipos
## Descripción del sistema
Lo primero que se ha realizado es un estudio previo de los datos que recibimos. En concreto se hace la llamada al post procesamiento en la clase [models.py](https://github.com/egc-articuno/decide/blob/master/decide/voting/models.py) del modulo de Voting, en un primer momento recibimos unos datos que siguen la siguen la siguiente estructura:

```json
{
    "type":"identity",
    "options":[
        {
            "option": "option1",
            "number": 1,
            "votes": 100,
        },
        {
            "option": "option2",
            "number": 2,
            "votes": 14,
        }]
}
```
Donde _type_ es el tipo de post procesamiento, _options_ son las diferentes opciones de la votación. Cada opción tiene los siguientes campos:
* option: Nombre de la opción
* number: El número de la opción (Independiente del número de votos, se trata de una especie de ID)
* votes: El número de votos

Dado que entre todos quedamos en integrarnos con el código postal, decidimos diseñar algún tipo de post procesamiento al rededor del código postal. Lo primero que se nos ocurrió fue mapear el número de votos, de tal forma que la clave fuera el código postal y el valor fuera el número de votos de ese código postal. Pero dado que no disponemos de nadie en el modulo de Mixnet, que es el modulo que se encarga de contar los votos, sería complicar mucho la situación dado que alguien tendría que meterse alguien de lleno en ese modulo. Por lo tanto hemos considerado tener en cuenta, no el CP del votante, si no del candidato y el género, de esta forma el JSON que recibimos tendría una forma parecida a esta:
```json
{
    "type":"parity",
    "options":[
        {
            "option": "Hermione",
            "number": 1,
            "votes": 100,
            "gender": true,
            "cp": "11170"
        },
    ]
```
Igualmente, vamos a simular mediante un mock unos datos concretos para poder desarrollar otras funcionalidades, el mock contiene el mapa antes mencionado y algunos campos mas:
```json
{
    "tpye":"paridad",
    "options":[
        {
            "option": "Hermione",
            "number": 1,
            "votes": {
               "41950": 30,
               "21002": 20,
               "06005": 10,
               "41930": 30
            },
            "gender": true,
            "votesFemale": 40,
            "votesMale": 60,
            "cp": "41059",
            "age": 40
        }
```
## Visión global del proceso de desarrollo

## Entorno de desarrollo

## Gestión de incidencias

## Gestión del código fuente

## Gestión de la construcción e integración continua

## Gestión de liberaciones, despliegue y entregas

## Ejercicio de propuesta de cambio

## Conclusiones y trabajo futuro