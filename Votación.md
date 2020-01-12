# Decide-Articuno-Votación
* Grupo 1
* ID de Opera: 154
* Curso escolar: 2019/2020
* Asignatura: Evolución y gestión de la configuración
* Milestone en el que se entrega la documentación: M3

# Miembros del equipo
* [de la Flor Bonilla, Álvaro (alvdebon)](https://github.com/alvar017)
* [Fernández Benjumea, Carmen (carferben)](https://github.com/carferben)
* [Sánchez Hipona, Antonio (antsanhip)](https://github.com/antonihipona)
* [Salvat Pérez, Antonio Manuel (antsalper4)](https://github.com/antoniosp7)

# Enlaces de interés:
* [Repositorio del código](https://github.com/egc-articuno/decide)
* [Sistema desplegado por todos los módulos](https://decide-articuno.herokuapp.com/)
* [Sistema desplegado por el módulo de votación](https://egc-articuno-voting.herokuapp.com/admin/login/?next=/admin/)
* [Acta fundacional](https://drive.google.com/open?id=1WxwNiAYklgDFg7DKTMrmx8F79dymL1aZ)

# Índice
1. [Resumen ejecutivo](https://github.com/egc-articuno/decide/wiki/Votaci%C3%B3n#resumen-ejecutivo)
2. [Indicadores del proyecto](https://github.com/egc-articuno/decide/wiki/Votaci%C3%B3n#indicadores-del-proyecto)
3. [Integración con otros equipos](https://github.com/egc-articuno/decide/wiki/Votaci%C3%B3n#integraci%C3%B3n-con-otros-equipos)
4. [Descripción del sistema](https://github.com/egc-articuno/decide/wiki/Votaci%C3%B3n#descripci%C3%B3n-del-sistema)
5. [Visión global del proceso de desarrollo](https://github.com/egc-articuno/decide/wiki/Votaci%C3%B3n#visi%C3%B3n-global-del-proceso-de-desarrollo)
6. [Entorno de desarrollo](https://github.com/egc-articuno/decide/wiki/Votaci%C3%B3n#entorno-de-desarrollo)
7. [Gestión de incidencias](https://github.com/egc-articuno/decide/wiki/Votaci%C3%B3n#gesti%C3%B3n-de-incidencias)
8. [Gestión del código fuente](https://github.com/egc-articuno/decide/wiki/Votaci%C3%B3n#gesti%C3%B3n-del-c%C3%B3digo-fuente)
9. [Gestión de la construcción e integración continua](https://github.com/egc-articuno/decide/wiki/Votaci%C3%B3n#gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua)
10. [Gestión de liberaciones, despliegue y entregas](https://github.com/egc-articuno/decide/wiki/Votaci%C3%B3n#gesti%C3%B3n-de-liberaciones-despliegue-y-entregas)
11. [Ejercicio de propuesta de cambio](https://github.com/egc-articuno/decide/wiki/Votaci%C3%B3n#ejercicio-de-propuesta-de-cambio)
12. [Conclusiones y trabajo futuro](https://github.com/egc-articuno/decide/wiki/Votaci%C3%B3n#conclusiones-y-trabajo-futuro)
13. [Diario de grupo](https://github.com/egc-articuno/decide/wiki/Votaci%C3%B3n#diario-de-grupo)

     13.1. [Actas de reunión de todos los módulos](https://github.com/egc-articuno/decide/wiki/Votaci%C3%B3n#actas-de-reuni%C3%B3n-de-todos-los-m%C3%B3dulos)

     13.2. [Actas de reunión del módulo de votación](https://github.com/egc-articuno/decide/wiki/Votaci%C3%B3n#actas-de-reuni%C3%B3n-del-m%C3%B3dulo-de-votaci%C3%B3n)

# Documentación del proyecto
## Resumen ejecutivo

El objetivo del proyecto que hemos desarrollado durante el curso ha sido el de poner en práctica los conceptos teóricos vistos en clase, así como hacer uso de igual forma de todos los ejercicios que desarrollamos en las prácticas de la asignatura.

En concreto, para poder ejecutar todo lo propuesto anteriormente se ha realizado un incremento de funcionalidad sobre el proyecto de plataforma de voto “_Decide_” desarrollado por Wadobo (poner hiperenlace). En concreto se ha constituido un equipo compuesto a su vez por 5 submódulos diferenciados de la aplicación (autentificación, cabina, censo, postprocesado y votación). 

En concreto nuestro grupo ha sido el encargado de realizar toda la funcionalidad referente a submódulo de votación.

El incremento que ha sido seleccionado en nuestro grupo (nombrado con la designación “_[Articuno](https://github.com/egc-articuno)_”) es el de “_Votaciones para el congreso y la presidencia_”. Como anteriormente se ha dicho este incremento ha sido elegido para nuestro grupo al completo, lo cual lleva intrínseco que afecta a los [5 submódulos](https://github.com/orgs/egc-articuno/teams) al completo, por lo que cada uno de ellos se han tenido que adaptar a la normativa de requisitos establecida en los términos que quedan detallados en el correspondiente apartado de la Wiki de la asignatura accesible a través del siguiente [enlace](https://1984.lsi.us.es/wiki-egc/index.php/Pliego_de_condiciones_del_proyecto_19-20).

Por lo que corresponde a nuestro módulo (votación) el cambio realizado ha consistido en evolucionar el tipo de formulación del formulario de preguntas que se establecía hasta el momento. El sistema actual solo permitía la construcción de una única pregunta en la que se permitía construir diversas opciones para responder a la misma pudiendo ser el siguiente ejemplo un reflejo de esta:

**1. Pregunta**
```plain
Enunciado: ¿Cuál es su equipo favorito?

Descripción: Seleccione su equipo favorito de entre las siguientes opciones.
```

**2. Opciones:**

> Opción 1: Real Betis Balompié.

> Opción 2: Sevilla Futbol Club.

Como queda mostrado en el ejemplo anterior el usuario solo podría seleccionar su opción de una única pregunta formulada en ese bloque.

Con la evolución realizada se ha modificado el modelo anterior por completo. “_Question_”, que era la entidad de pregunta en sí ha cambiado por “_Voting_” la cual generación la votación en sí, en la que los partidos políticos se podrán inscribir.

Por otro lado, la entidad “_QuestionOption_” se ha fisionado en dos nuevos modelos diferenciados pertenecientes a una misma agrupación que se le a designado como “_PoliticalParty_”.

En primer lugar, se ha creado la entidad modelo “_PartyPresidentCandidate_” la cual agrupará a todos los miembros pertenecientes a un partido político que optan a ser electos como presidentes en la convocatoria de la consulta electoral.

Por otro lado, también ha sido creada la entidad “_PartyCongressCandidate_” en la que se integraran todos aquellos candidatos a ser diputados en el congreso, también pertenecientes al mismo partido en el que el/los anterior/res candidato/s postula su candidatura a la presidencia.

Tras todo lo expresado anteriormente y en contraste con la formulación anterior. El nuevo esquema de pregunta quedaría compuesto de la siguiente manera:

En primer lugar, se creará la votación:
```plain
Enunciado: Elecciones 2021
Descripción: Selecciones a los candidatos electos
```
Posteriormente se crearán cada uno de los partidos políticos, uno a uno. Para cada uno de ellos se establecerán dos bloques a completar. Los electos a presidencia y los electos a la candidatura del congreso.

**Candidatos a presidencia**
> Álvaro de la Flor Bonilla

> Miguel Toro Bonilla

**Candidatos al congreso**
> Carmen Fernández Benjumea

> Antonio Sánchez Hipona

> Antonio Manuel Salvat Pérez

El usuario tendrá que elegir entre todos los candidatos electos que conforman una votación. Se debe recordar que una votación estará compuesta por más de un partido político. En el ejemplo anterior solo se muestra la representación de un único partido político.

Cabe destacar que el proceso de la realización de la votación en sí es realizado en la vista desarrollada por el submódulo “_Cabina_” con el cual nos hemos integrado a través de un JSON acordado de forma conjunta, así como por el uso del atributo “Código Postal” como será indicado en un apartado posterior.

De igual forma también ha sido desarrollado un JSON específicamente desarrollado para el submódulo "_Post-Procesado_" siguiendo los mismos estándares que en el anterior caso y repitiendo el atributo compartido "Código Postal".

A su vez, la votación resultante realizada en la vista anteriormente descrita pasa al modulo “**_Almacenamiento_**” el cual, **al no ser escogido por ningún otro subgrupo ha sido modificado por nuestro equipo** en cierta manera para poder **posibilitar la consistencia de los datos generados**. Siendo así un **trabajo extra realizado por nuestra parte** a pesar de no ser requerido en los estatus del proyecto.

Por otro lado han sido reformulado todos y cada uno de los test que formaban parte del proyecto tanto del submodulo “_Votación_”, por razones obvias, como del submódulo “_Almacenamiento_” (todo ello por parte exclusiva de nuestro grupo) para posibilitar así la integración continua mediante el uso de “_Travis_” a partir de la comprobación de tests.

### Indicadores del proyecto
Miembro del equipo  | Horas | Commits | Merge| LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- |  ------------- |  
[de la Flor Bonilla, Álvaro](https://github.com/alvar017) | 65 | 9 | 3 | 3004 | 5 | 10 | restricción en el número de candidatos en un partido político, modificar los test del módulo de votación, modificar el módulo de almacenamiento para poder almacenar varias opciones al votar y test con selenium. 
[Fernández Benjumea, Carmen](https://github.com/carferben) | 66 | 10 | 1 | 3607 | 6 | 12 |  restricción en el porcentaje de hombres y mujeres candidatos, modificar los test del módulo de votación, modificar el módulo de almacenamiento para poder almacenar y/o modificar un voto y test con selenium.
[Sánchez Hipona, Antonio](https://github.com/antonihipona) | 69| 12 | 8 | 409 | 4 | 11 | modificar el modelo de votación por completo, modificar el serializers de almacenamiento, modificar el html de cabina (para probar los cambios realizados en el módulo de almacenamiento), modificar los test del módulo de almacenamiento.
[Salvat Pérez, Antonio Manuel](https://github.com/antoniosp7) | 66 | 9 | 3 | 1408 | 6 | 8 | validar el código postal, incrementar automáticamente el número de candidatos, modificar el método get_Votes(), test con selenium y test de loadtest.
**TOTAL** | 266 | 40 | 15| 8428 | 22 | 41 | 

Han sido computados los test de selenium para el computo de líneas. Para este recuento ha sido usada la función git fame.
![lines](https://cdn.discordapp.com/attachments/635485178629718046/665997912467308544/unknown.png)

### Integración con otros equipos
Se ha realizado un acuerdo de integración con los equipos de Post-Procesado, Cabina y Censo. Se ha decidido usar el código postal del candidato como elemento común a integrar por todos los equipos. En el acuerdo se recogen todos los detalles técnicos sobre la integración.

* [Postprocesado](https://github.com/orgs/egc-articuno/teams/postprocesado): Grupo 2

* [Cabina](https://github.com/orgs/egc-articuno/teams/booth): Grupo 5

* [Censo](https://github.com/orgs/egc-articuno/teams/census): Grupo 11

Se ha acordado la misma integración con estos grupos.

### Descripción del sistema
Como bien se ha especificado en el apartado anterior nuestro grupo ha sido el encargado de realizar toda la funcionalidad referente a el módulo de votación, aunque también hemos tocado el módulo de almacenamiento el cual no fue escogido por ningún otro grupo.

Los cambios implementados en el desarrollo del proyecto son:
- Modificar el modelo del módulo de votación.
   - Modificar la entidad "Question" por "Voting"
   - Modificar la entidad "QuestionOption" por "PoliticalParty".
   - Añadir las entidades “PartyPresidentCandidate” y “PartyCongressCandidate”.
   - Añadir opción de voto en blanco.
   - Modificar el método get_Votes() para mantener la consistencia de los nuevos datos.
- Incrementar automáticamente el número de candidato en lugar de insertarlo manualmente. 
- Validar el código postal
- En un patido político debe haber como mínimo dos candidatos y como máximo 350 candidatos.
- Debe haber un 40% de mujeres candidatas y un 40% de hombres candidatos para poder crear un partido político.
- Modificar todos los test del módulo de votación.
- Modificar el modelo del almacenamiento para poder almacenar varias opciones al votar.
- Modificar el módulo de almacenamiento para poder guardar y/o modificar una votación.
- Modificar todos los test del módulo de almacenamiento.
- Realizar test con selenium.
- Realizar test de loadtest.

El primer cambio que tuvimos que realizar en el proyecto fue modificar por completo el modelo del módulo de votación. Sustituimos la entidad "Question" y "QuestionOption" por "Voting" y "PoliticalParty" respectivamente. Esta última estaba compuesta por dos entidades denominadas “PartyPresidentCandidate” en la que se agrupan todos los candidatos propuesto para la presidencia de ese partido político y por la entidad “PartyCongressCandidate” en la que se agrupan todos los candidatos propuesto para el congreso. En ambas entidades se almacena el nombre del candidato, género y código postal, además del partido al que pertenece. Por otro lado, también se modifico el método get_Votes() para mantener la consistencia de los nuevos datos y así no tener que tocar el módulo de mixnet, el cual no tenía ningún grupo.

      def get_votes(self, token=''):
        # gettings votes from store
        votes = mods.get('store', params={'voting_id': self.id}, HTTP_AUTHORIZATION='Token ' + token)
        # anon votes
        print(votes)
        res = []
        for vote in votes:
            for cipher in vote["ciphers"]:
                res.append([cipher["a"], cipher["b"]])
        return res

Una vez modificado se creo una issue mencionando al módulo afectado, en este caso [post-procesado](https://github.com/orgs/egc-articuno/teams/postprocesado) y [cabina](https://github.com/orgs/egc-articuno/teams/booth). En estos enlaces se podrá acceder a dichas issues y ver el Json propuesto respectivamente, [issue post-procesado](https://github.com/egc-articuno/decide/issues/22) y [issue cabina](https://github.com/egc-articuno/decide/issues/21).

Una vez envíados los Json a los módulos especificados se comenzarón a añadir las validaciones y/o restricciones indicadas en el listado anterior al modelo.

#### Método para validar el código postal.

      def valid(self):
        postal_code_2 = int(self[0:2])
        if not 1 <= postal_code_2 <= 51:
            raise ValidationError(('Invalid postal code'))

    postal_code = models.CharField(max_length=5, validators=[RegexValidator(r'^[0-9]{5}$'),valid])

#### Método para validar el número de candidatos.

            number_candidates = 0
            if all_valid(formsets):
                for formset in formsets:
                    for f in formset: 
                        cd = f.cleaned_data
                        candidate = cd.get('president_candidate') or cd.get('congress_candidate')
                        delete = cd.get('DELETE')
                        if candidate:
                            number_candidates += 1
                        if delete:
                            number_candidates -= 1

            valid_number_candidates_congress = True
            if number_candidates > 350 or number_candidates <= 0:
                valid_number_candidates_congress = False
            # Message users
            if not valid_number_candidates_congress:
                msg = 'The number of candidates must be 350 or less as well as having at least one candidate. There are now {} candidates.'.format(number_candidates)
                self.message_user(request, msg, messages.WARNING)

#### Método para comprobar el porcentaje de mujeres y de hombres de un partido.

            women_number = 0
            men_number = 0
            if all_valid(formsets):
                for formset in formsets:
                    for f in formset: 
                        cd = f.cleaned_data
                        genre = cd.get('gender')
                        delete = cd.get('DELETE')
                        if genre == 'H':
                            men_number += 1
                        elif genre == 'M':
                            women_number += 1
                        if delete:
                            if genre == 'H':
                                men_number -= 1
                            elif genre == 'M':
                                women_number -= 1

            valid_genre_balance = True
            if women_number+men_number == 0:
                women_balance = 0
                men_balance = 0
            else:
                women_balance = (women_number/(women_number+men_number))
                men_balance = (men_number/(women_number+men_number))
            if women_balance < 0.4 or men_balance < 0.4 :
                valid_genre_balance = False
            # Message users
            if not valid_genre_balance:
                msg = 'The number of women candidates and the number of men candidates must be at least a 40% of the total candidates. Women: {}%, Men:{}%'.format(women_balance*100, men_balance*100)
                self.message_user(request, msg, messages.WARNING)

Además de estas restricciones, se elimino la opción se insertar manualmente el número del candidato al crear un partido político, pues si se le asignaba a dos candidatos el mismo número creaba conflicto a la hora de votar. Cada canditato insertado en el partido político debe tener un número diferente para evitar este error del proyecto inicial. Para ello se implemento el siguiente código a la hora de guardar a un candidato.

      def save(self):
        if not self.number:
            number = 1
            president = PartyPresidentCandidate.objects.filter().order_by('-number')
            candidate = PartyCongressCandidate.objects.filter().order_by('-number')

            if len(president) > 0 and len(candidate) == 0:
                presidentBiggerNumber = president[0]
                number = presidentBiggerNumber.number
           
            elif len(candidate) > 0 and len(president) == 0:
                candidateBiggerNumber = candidate[0]
                number = candidateBiggerNumber.number
            
            elif len(candidate) > 0 and len(president) > 0:
                candidateBiggerNumber = candidate[0]
                presidentBiggerNumber = president[0]
                numberCandidate = candidateBiggerNumber.number
                numberPresident = presidentBiggerNumber.number
                bigger = numberPresident > numberCandidate
                if bigger:
                    number = numberPresident
                else:
                    number = numberCandidate
            else :
                number = number
       
            self.number = number + 1
        return super().save()

Como bien se a especifico antes al modificar el modelo de este módulo hemos tenido que modificar también el de almacenamiento debido a que ningun grupo se había echo cargo de él. Por un lado, modificamos el modelo para que dejase seleccionar varias opciones al votar, pues el modelo anterior solo dejaba marcar una y por otro lado, modificamos los archivos “views.py” y “serializers.py” para que dejase guardar y/o modificar un voto. Al tener que modificar ambos módulos (votación y almacenamiento) se han tenido que rehacer los test de ambos para posibilitar así la integración continua mediante el uso de “Travis” a partir de la comprobación de tests.

Por último, se han realizado pruebas de vistas mediante la extensión de selenium. Dichos test se encuestran dentro del módulo de votición en la carpeta de [selenium_test](https://github.com/egc-articuno/decide/tree/voting/decide/voting/selenium_test) y pruebas de carga con loadtest, se ecuentra en el módulo de votación en la carpeta [loadtest](https://github.com/egc-articuno/decide/tree/voting/loadtest).

### Visión global del proceso de desarrollo

En primer lugar, hay que destacar que los módulos que han mostrado una fuerte cohesión durante todo el desarrollo han estado conformados por Votación, Cabina, Post-Procesado y Censo. 

En el caso de Autentificación han mostrado menor interés en lo referente a la integración conjunto entre la multitud de submódulos.

En el caso de los submódulos tanto de Mixnet como de Almacenamiento, carecían de grupos de desarrollo lo cual, desde un primer momento ha dificultado en gran medida el desarrollo de los equipos tanto de Votación como de Post-Procesado debido a la fuerte interrelación que mostraban con los módulos nombrados.

En cuanto al desarrollo del proyecto en sí tenemos que diferenciar dos fases, el desarrollo y la organización que ha desarrollado el equipo internamente y el desarrollo en conjunto con el resto de equipo del proyecto al completo (es decir, todos los submódulos de la organización “Articuno”).

Comenzaremos comentando la estructura que se consensuado en cuanto al grupo en general. 

En primer lugar se ha utilizado GitHub ya que ha sido un factor de estudio en la asignatura y se nos sugiere que sea utilizado para la gestión de código. 

Como posteriormente será detallado en el apartado de [Gestión del Código](https://github.com/egc-articuno/decide/wiki/Votaci%C3%B3n#gesti%C3%B3n-del-c%C3%B3digo-fuente), se ha usado una estrategía ramas aprobada por unanimidad entre todos los miembros de la organización. Sin embargo, cada subgrupo era libre de utilizar la metodología deseada para su gestión interna.

Además de GitHub, se acordó el uso de tres herramientas más de uso obligatorio, así como de obligada revisión por cada módulo de su correcto funcionamiento. Estas tres técnologías son:

1. [Heroku](https://www.heroku.com)
2. [Travis](https://travis-ci.org/)
3. [Codacy](https://www.codacy.com/)

En el caso de Heroku todo el equipo comparte un proyecto único y el servicio es desplegado sobre la rama máster, en la que se encontrará todo el desarrollo conjunto de los diferentes submódulos.

En el caso de *Travis* será utilizado tanto internamente por cada submódulo como de forma conjunta en la organización. Por cada *push* lanzdo de forma individual se lanzará el conjunto de pruebas que indicará si pasa el test de despliegue final o no. En un posterior punto se detallará con mayor densidad todo lo referente al apartado de integración continua en el desarrollo.

Por último también será utilizado *Codacy* como elemento para el estudio de la calidad de código que es desarrollado.

A nivel global de la organización se fijaron diversas jornadas de integración entre los diferentes módulos. Cada subgrupo disponía de un día en específico cada dos semanas para permitir la subida tanto en la rama Master mediante *Pull Request* como en Develop de todo el desarrollo generado internamente, siempre y cuando todo su código hubise pasado tanto las pruebas de integración como las de calidad de Codacy.

Para toda esta comunicación entre los diferentes módulos y consensuación de acuerdos entre los mismos ha sido utilizada la aplicación Telegram. 

Fue creado un grupo en el que todos los miembros de la organización eran participes, pudiendo así mostrar tanto dudas como posibles problemas de programación y, llegado al caso, posibles errores al relacionar desarrollo de distintos módulos.

Por otro lado existió también otro grupo en el que sólo los coordinadores de los diferentes submódulos eran participes con el objetivos de consensuar reuniones presenciales para llegar a acuerdos firmados de los asuntos más importantes del desarrollo, como por ejemplo, el acuerdo de formato de commit o el integración conjunta.

A continuación, a modo resumen, será mostrado a modo ejemplo como sería el protocolo de actuación para llevar a cabo un cambio desde su formulación ideal hasta su puestra en producción en la rama master y por tanto su despliege en Heroku.

Póngase el caso de que se quiere añadir la opción voto en blanco en la votación.

En primer lugar se deberá crear una Issue con la propuesta en sí, asignarle el encargado de realizarla, el módulo al que afecta y el millestone al que pertenece.

Véase el siguiente ejemplo:

![Ejemplo de Issue](https://i.imgur.com/tFzKQHZ.png)

En la anterior imagen se muestra una [Issue](https://github.com/egc-articuno/decide/issues/14) creada por el desarrollador [Antonio S. Hipona](https://github.com/antonihipona). En ella se enuncia la funcionalidad a crear y se nombra al submódulo factible se ser afectado en la realización de este cambio. 

Durante los sucesivos commits que implementen la funcionalidad deberá hacer referencia a esta Issue así como cerrarla cuando la funcionalidad esté lista.

![Commit](https://i.imgur.com/BIv6eBP.png)

En la imagen anterior se ve reflejado como en el commit realizado se ha hecho referencia a la Issue en sí que se ve afectada por este.

Todo este desarrollo tiene que ser realizado en al rama personal del desarrollador (en este caso *voting-antonihipona*), hasta que sea comprobado que la funcionalidad esté realizando la implementación que fue enunciada.

Una vez testeada la funcionalidad habría que pasar toda esta funcionalidad a la rama principal del submódulo (en este caso *voting*) y comprobar que no se produce ningún error con alguna funcionalidad que esté en desarrollo por parte de otro compañero.

En caso de que se produzca algún error al unir diversas partes en desarrollo se deberá repetir todo el proceso descrito anteriormente (creación de Issue - asignación - desarrollo).

Cuando se garantice la consistencia de del desarrollo se procederá a cerrar la Issue en cuestión, entendiendo así que el desarrollo solicitado ha sido cumplido y testeado.

El siguiente paso consiste en realizar un merge de toda la funcionalidad realizada en la rama principal del submódulo con la rama develop. Esta *merge* sólo puede ser realizado en los días asignados por cada grupo para su integración con el resto de módulos. Si toda este desarrollo realiza toda su funcionalidad correctamente (recordemos que en esta unión posiblemente, y casi asegurado, existan más de una función perteneciente a otro desarrollador).

Si todo el sistema funciona correctamente y no se ha machacado la funcionalidad de otro subsistema se procederá a realizar una "*Pull Request*" hacia la rama master. Esta deberá ser revisada por al menos dos coordinadores de otro submódulo perteneciente a la organización.

Finalmente se comprobará que todo funciona, tanto localmente como de forma desplegada y que ha pasado todos los test de integración.

En cuanto a los test de calidad de código debería ser revisado desde su ejecución y *pusheo* en la diversas ramas principales de los distintos submódulos.

### Entorno de desarrollo

Nuestro entorno de desarrollo se ha basado en el uso de un entorno virtual en el cual hemos instalado todos los requisitos previos para el funcionamiento del proyecto.

Para comenzar necesitaremos la instalación de Python que es el lenguaje de programación en el cual se basa nuestra aplicación y a través de este lenguaje crearemos el entorno virtual.

    python3 -m venv yourvirtualenvironmentname

Ya estaría creado por lo que procedemos a activar dicho entorno. Para ello nos situamos dentro del entorno virtual creado y lanzamos:

    source bin/activate

Tras esto ya tendremos nuestro entorno virtual activado. Ahora procederemos a instalar los requisitos necesarios del proyecto, para ello se ha creado un documento txt llamado "requirements.txt" con todos ellos con sus respectivas versiones, para poder instalarlos necesitaremos usar el pip por lo que lo instalaremos con el siguiente comando:

    apt-install python3-pip

Ahora podremos proceder a instalar los requisitos, para ello iremos al directorio donde se encuenta el archivo mencionado anteriormente dentro de decide y lanzaremos el siguiente comando:

    pip install -r requirements.txt

Dentro de este documento se encontrarían los requisitos tecnológicos del proyecto con sus respectivas versiones como dije antes,dicho requisitos serian estos.

- Django==2.0
- pycryptodome==3.6.6
- djangorestframework==3.7.7
- django-cors-headers==2.1.0
- requests==2.18.4
- django-filter==1.1.0
- psycopg2==2.7.4
- django-rest-swagger==2.2.0
- coverage==4.5.2
- django-nose==1.4.6
- jsonnet==0.12.1

Estos serían los requisitos necesarios para nuestro módulo pero también son necesarios más para la integración con otros módulos, los cuales serían: 

- pgeocode
- BeautifulSoup4

Tras esto nos quedaría crear la base datos y un superusuario, para la base de datos la crearíamos según nuestro localsettings, en el que tanto el usuario como la base de datos se llama decide como a su vez la contraseña,las credenciales del superusuario serían admin/administrator.
Lanzaríamos estos comandos:

    sudo su - postgres
    psql -c "create user decide with password 'decide'"
    psql -c "create database decide owner decide"
    psql -c "ALTER ROLE decide CREATEDB"
    psql -c "ALTER USER decide CREATEDB"
    exit

Ya estaría la base de datos, ahora para crear el usuario nos iríamos a la carpeta donde se encuentra el archivo manage.py y ejecutaríamos:

    python3 manage.py createsuperuser

Ya solo quedaría realizar las migrations, para ello realizamos:

    python3 manage.py makemigrations
    python3 manage.py migrate

Ya tendríamos tanto los requisitos como la base de datos lista por lo que ya podríamos lanzar nuestra aplicación con:

        python3 manage.py runserver

Aunque con esto y con un simple editor de texto ya podríamos trabajar los miembros del equipo decidimos el uso de entornos de trabajo, todos los miembros usamos Visual Studio Code como entorno debido a su gran flexibilidad y cantidad de plugins.

Para ello nos bastó con instalarlo y una vez hecho instalar los plugins de python y django, a su vez el miembro del equipo Antonio Manuel Salvat Pérez preparó un launch.json para poder hacer uso de la herramienta debug de este programa, dicho json sería este:

    {
        // Use IntelliSense to learn about possible attributes.
        // Hover to view descriptions of existing attributes.
        // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
        "version": "0.2.0",
        "configurations": [
            {
                "name": "Python: Django",
                "type": "python",
                "request": "launch",
                "pythonPath": "/home/antonio/Documentos/EGC/decidevenv/bin/python3",
                "program": "${workspaceFolder}/decide/manage.py",
                "args": [
                    "runserver",
                    "--noreload"
                ],
                "django": true
            }
        ]
    }

Como podemos ver las rutas de este archivo dependerían del equipo en el que se ejecutase por lo que habría que modificarlas.
 
### Gestión de incidencias

- Gestión interna

El procedimiento llevado a cabo para la gestión de incidencias dentro del módulo de votación sería a través de la creación de issues, estas issues son asignadas al proyecto creado dentro del repositorio para votación con nombre "articuno-votacion". Estas issues son creadas conforme van ocurriendo estos incidentes. 

No existe una restricción respecto a quien crea las issues dentro del equipo, cualquier miembro puede crearlas y asignarlas, esta decisión fue debido a que hace que todos los miembros tengan tareas de gestión y adquieran nuevas habilidades. Por supuesto si existe un reparto de issues respecto miembros se debatirá previamente quien realiza las tareas, no se le asignará a nadie una issue sin que lo sepa para saber con antelación la disposición que tiene dicho miembro.

Para la creación de estas issues se usan unas plantillas consensuadas por el equipo de articuno entero para poder tener una mejor comprensión de todas las issues sean o no de tu módulo. Existirían tres plantillas para dichas issues las cuales se explicarán mas adelante


- Gestión externa
  
Para la creación de issues que correspondieran con el proyecto global(articuno) se realizó un project en el repositorio con el nombre decide-articuno, en este project se realizaron las issues que correspondieran con el funcionamiento de articuno de manera global.

Las plantillas para issues son exactamente iguales para nivel interno como para nivel externo, para una mayor integración por parte del equipo de articuno. 

A su vez se han realizado dos grupos de telegram por lo que los fallos se notificarán en una primera instancia por telegram para una mayor rapidez al dialogar debido a que es una herramienta que se usa mas a menudo.



- Plantillas issues

  - Bug report: Esta issue tiene el fin de que una vez conocido un error dentro de la aplicación se solvente para ello se detallará de la siguiente forma.
  

        ## Expected Behavior
        <!--- Tell us what should happen -->

        ## Current Behavior
        <!--- Tell us what happens instead of the expected behavior -->

        ## Possible Solution
        <!--- Not obligatory, but suggest a fix/reason for the bug, -->

        ## Steps to Reproduce
        <!--- Provide a link to a live example, or an unambiguous set of steps to -->
        <!--- reproduce this bug. Include code to reproduce, if relevant -->
        1.
        2.
        3.
        4.

        ## Context (Environment)
        <!--- How has this issue affected you? What are you trying to accomplish? -->
        <!--- Providing context helps us come up with a solution that is most useful in the real world -->

        <!--- Provide a general summary of the issue in the Title above -->

        ## Detailed Description
        <!--- Provide a detailed description of the change or addition you are proposing -->

        ## Possible Implementation
        <!--- Not obligatory, but suggest an idea for implementing addition or change -->

    - Expected behavior: En este campo se cuenta que es lo que debería realizar la aplicación si el funcionamiento fuera el adecuado.
   
    - Current Behavior: Aquí detallamos como se comporta la aplicación realmente.
   
    - Possible Solution: En caso de saber una posible solución se detallará en este campo.
   
    - Steps to Reproduce: Aqui detallaremos que pasos hay que seguir para producir ese bug, esto es debido a que puede que sea un error específico para el cual tengan que cumplirse ciertos hechos.
   
    - Context (Environment):Aqui hablaríamos sobre el impacto que tiene este bug en nuestro trabajo, ya sea porque lo has visto por casualidad o porque te influye especialmente. En caso de que te influya habrá que explicar que es lo que intetabas realizar en la aplicación para tenerlo en cuenta a la hora de solventarlo.
   
    - Detailed Description: Aqui se hará una explicación detallada de que cambio propones, en caso de que sepas que posible cambio se podría realizar.
   
    - Possible Implementation: Y en caso de saber como, dar una idea de como podría implementarse.


  -  Feature request: Esta issue tiene como finalidad documentar cualquier posible añadido para el proyecto

                NOTE: ISSUES ARE NOT FOR CODE HELP - Ask for Help at https://stackoverflow.com

                **In what module are you working on? Specify**
                Booth, Mixnet, Voting....

                **What is about your new feature? Please describe.**
                A clear and concise description of what the problem is. Ex. I'm always frustrated when [...]

                **Describe the solution you'd like**
                A clear and concise description of what you want to happen.

                **Describe alternatives you've considered**
                A clear and concise description of any alternative solutions or features you've considered.

                **Additional context**
                Add any other context or screenshots about the feature request here.

        - What module: Aquí se especificará en que módulo será el cambio
        
        - What is about your new feature?: Se hará una descripción de porque se quiere reealizar dicho cambio.
        
        - Describe the solution: Según la manera de pensar de quien creó la issue se detallará cual cree que es la mejor solución
        
        - Describe alternatives: A la vez que el apartado anterior en caso de conocer otras posibles soluciones se mostrarán aquí.
        
        - Additional context: Contenido adicional.

  - Pull request template

                ## Description
                <!--- Describe your changes in detail -->

                ## Related Issue
                <!--- This project only accepts pull requests related to open issues -->
                <!--- If suggesting a new feature or change, please discuss it in an issue first -->
                <!--- If fixing a bug, there should be an issue describing it with steps to reproduce -->
                <!--- Please link to the issue here: -->

                ## Motivation and Context
                <!--- Why is this change required? What problem does it solve? -->
                <!--- If it fixes an open issue, please link to the issue here. -->

                ## How Has This Been Tested?
                <!--- Please describe in detail how you tested your changes. -->
                <!--- Include details of your testing environment, and the tests you ran to -->
                <!--- see how your change affects other areas of the code, etc. -->

                ## Screenshots (if appropriate):
        
    -  Description: Describiremos cuales son los cambios realizados en dicha pull request.
    
    -  Related Issue: Como los cambios solo pueden hacerse si tienen una issue asignada habrá que relacionarlo con dichas issues, si se quisiera realizar un cambio distinto habrá que documentarlo en una issue.Si esta pull request corrigiera un fallo habrá que documentarlo. En este caso habrá que detallar como.
    
    -  Motivation and Context: Aquí explicaremos porque proponemos este cambio, si fuera por algún problema habrá que detallar dicho problema. Si ya existe una issue relacionada con esto se la mencionará.
    
    -  How Has This Been Tested?: Se procederá a documentar como hemos testeado que los cambios realizados funcionan correctamentes, tanto el proceso como los requisitos del entorno necesarios. Si este cambio afectará a muchas partes habrá que decir cuales y como lo hace.
    
    -  Screenshots: Capturas de pantalla si lo viera conveniente.

  - Etiquetas

Para una mayor comodidad a la hora de identificar las issues y a quien pertenece, a parte de crearlas en su correspondiente project se declaró una asignación de etiquetas las cuales serían estas:

  - auth: relacionada con el módulo de autenticación.

  - booth: relacionada con el módulo de cabina.

  - census: relacionada con el módulo de censo.

  - postproc: relacionada con el módulo de postprocesado.

  - voting: relacionada con el módulo de votación.

  - bug: se usa cuando esta relacionado con algo que no funciona correctamente.

  - documentation: para lo relacionado con la documentación del proyecto.

  - duplicate: esta relacionado con una issue ya abierta.

  - Enhancement: se refiere a una nueva mejora.

  - good first issue: issue para primerizos.

  - help wanted: esta etiqueta pide ayuda para la realización de la issue.

  - integration: se usa para los pull request.

  - invalid: cuando se cree que algo no esta correctamente.

  - priority: high

  - priority: medium

  - priority: low

  - question: cuando se necesita mas información

  - test: cuando esta relacionado con probar algo

  - wontfix: cuando es algo que no se debe tocar

La etiqueta por defecto para una feautere request será **enhancement**, para un bug report será **bug** y para una pull request **integration**.

- Issues realizadas

[Issue realizada para la integración con postprocesado](https://github.com/egc-articuno/decide/issues/22) En ella se referencia al módulo de postprocesado para que pueda ver el json pero no se añade la etiqueta ya que se realizó desde el módulo de votación.

[Issue realizada para un cambio con postprocesado](https://github.com/egc-articuno/decide/issues/103) 

[Issue realizada para la correción de un fallo en la aplicación](https://github.com/egc-articuno/decide/issues/64)

[Issue para creación de documentación](https://github.com/egc-articuno/decide/issues/115)










### Gestión del código fuente
La gestión del código fuente de este proyecto, se divide en dos. Pues hay partes que han sido acordadas por todos los módulos que aceptaron integrarse y partes que se dejaron a elección de cada módulo para que ellos se organizaran internamente su trabajo.

Uno de los acuerdos que se aceptaron para todos los módulos fue hacer uso de git-flow. Por ello se tuvo que crear la rama develop, donde se debía realizar todas las integraciones con cada uno de los módulos del proyecto antes de pasar el código a la rama master. En esta rama solo pode haber código que esté listo para estar en producción por lo que se decidió bloquearla para que solo los coordinadores de cada módulo pudieran modificarla. Los encargados de realizar la integración de cada módulo en la rama develop son los coordinadores de cada grupo. Por otro lado, también se estipulo un formato a seguir para realizar los commits:

    <type>(<module>): <subject>
    
    <body>

    <footer>

Algunos de los posibles valores de type son:
- feat (new feature).
- fix (bug fix).
- docs (changes to documentation).
- style (formatting, missing semi colons, etc; no code change).
- refactor (refactoring production code).
- test (adding missing tests, refactoring tests; no production -code change).
- chore (updating grunt tasks etc; no production code change).

En el valor module se deberá incluir todos los módulos a los que afecte directamente ese commit y se deberán separar por comas (auth, census, voting, booth, store, mixnet, postproc, visual). En el valor subject se escribirá un breve título informativo del commit, en el body se deberá realizar una pequeña descripción de lo realizado y, por último, en el footer se tendrá que referenciar a la issue creada en los tableros de github con la que esté relacionada el commit. Por otro lado, además de cumplir este formato se deberán redactar estos commits en inglés.

Lo anterior se explica con mayor detalle en el [readme](https://github.com/egc-articuno/decide/blob/develop/README.md) que se encuentra en la rama develop. Un ejemplo de formato de commit para una feature del módulo de votación podría ser el siguiente.

    <fear>(voting): Check the blanck voting operation.
    
    The blank voting operation has been checked, a test booth.html has been made for this purpose.

    Close #92

En la rama principal de nuestro módulo, [voting](https://github.com/egc-articuno/decide/commits/voting) se pueden ver más ejemplos de cómo se ha seguido el formato de los commits.

Además de establecer un formato de commit, se estableció una plantilla básica para crear issues. Se fijaron tres tipos: 
- bug report: Reportar algún error encontrado en código fuente.
- feature request: Especificar un cambio a realizar en el proyecto.
- pull request template: Especificar una pull request.

Al abrir uno de estos aparece una guía con algunas recomendaciones a la hora de crear la issues dependiendo el tipo escogido.

Como bien se indicó al principio de este apartado, se decidió que la gestión del código fuente de cada módulo fuera decisión interna del equipo. En nuestro caso, en el módulo de votación optamos por crear una rama denominada voting para que actuase como rama develop y ser ahí donde se irá uniendo todo el código realizado por los miembros de este módulo antes de integrarnos con develop. Por otro lado, cada miembro del equipo se creó una rama con el siguiente formato: voting-uvus. Cada miembro trabajaría en su rama correspondiente y una vez acabada una funcionalidad completa se debe integrar dicha funcionalidad a la rama principal, voting. Antes de realizar esta acción se debe de informar al resto de integrantes del equipo, para que después de realizar la integración se trajeran la rama principal a su rama individual y así evitar conflictos futuros. Por otro lado, antes de subir su funcionalidad en la rama voting deberá comprobar que la funcionalidad añadida y el resto de las funcionalidades ya integradas no hayan sido modificadas y funcionen correctamente.


#### Organización interna
Además de la integración realizada con el resto de módulos de esta organización llamada [egc-articuno-voting](https://github.com/egc-articuno-voting). La organización tiene un repositorio llamado [decide](https://github.com/egc-articuno-voting/decide).

#### Motivación
Esta organización propia del equipo se ha creado para configurar la automatización de pruebas de la aplicación en el repositorio de forma independiente al resto de módulos, con motivo informativo y no formal, ya que la intención es mantener en este repositorio una versión estable de la aplicación.

### Gestión de la construcción e integración continua
El proceso de construcción e integración continua ha sido realizado en dos repositorios diferentes, el propio de la aplicación junto al resto de módulos y el que se ha mencionado anteriormente del equipo en si.

#### Pruebas
Las pruebas que se realizan de forma automática se ejecutan en [Travis CI](https://travis-ci.org/images/logos/TravisCI-Mascot-1.png) <img src="https://travis-ci.org/images/logos/TravisCI-Mascot-1.png" width="20">. Travis se integra a la perfección con [GitHub](https://github.com/)<img src="https://github.com/favicon.ico" width="20"> y con [Codacy](https://www.codacy.com/)

##### egc-articuno/decide
En este caso se utiliza Travis.

En este repositorio se ha aplicado la ejecución automática de pruebas pero no se ha realizado integración con Codacy en ramas distintas a master.

Cuando un push falla se envia un correo advirtiendo al equipo responsable de dicho push.

Los datos que se incluyen en la cabecera del archivo README.md no son representativos de nuestra rama, por lo que surgió la necesidad de configurar la construcción e integración de la aplicación en otro repositorio.

##### egc-articuno-voting/decide
En este caso se utilizan Travis y Codacy.

Este repositorio se ha configurado para que cuando se realize un push a la rama master se ejecuten las pruebas en Travis y actualize en el archivo README.md el estado de la build, la calidad del código y la cobertura de código de la aplicación. 

El repositorio hace uso de Codacy para revisar distintas métricas sobre la aplicación, que nos dan la información necesaria para ver si se están consiguiendo los objetivos de calidad de la aplicación.

##### Indicadores de calidad
La comprobación de los indicadores de calidad se hace con la ayuda de Codacy. Este es otro de los motivos por los que decidimos realizar otro repositorio.

Las distintas métricas se pueden comprobar en [nuestro panel de codacy](https://app.codacy.com/gh/egc-articuno-voting/decide/dashboard).

###### Cobertura de tests mayor al 65%
La cobertura del proyecto original era del 86%. 

Decidimos entre todos los módulos que la cobertura final del proyecto debía ser mayor al 65%. Aunque este valor puede parecer bajo, se eligió basándonos en la falta de experiencia de los integrantes ya que nunca habíamos trabajado de forma conjunta con otros módulos.

Aun así, se puede comprobar que la cobertura ha sido mucho mayor en [nuestro repositorio](https://github.com/egc-articuno-voting/decide).

###### Complejidad ciclomática menor al 8%
El porcentaje de complejidad de los archivos original era del 1%.

Esta valor se estableció en un 8% debido a que nunca habíamos trabajado en un proyecto heredando código y no sabíamos con certeza si podíamos entenderlo y hacer uso de sus métodos y funciones.

Este porcentaje a aumentado un poco, pero no mucho, y se mantiene dentro de lo establecido.

###### Código duplicado menor al 15%
El porcentaje original de código duplicado era 7%.

Establecimos un 15% por motivos de integración. Este porcentaje ha aumentado un poco con respecto al original, pero se mantiene por debajo de lo establecido.

###### Código no usado menor al 5%
El porcentaje de código no usado original era un 0%.

Pensamos que este porcentaje aumentaría debido principalmente a la integración de los distintos módulos, pero al parecer se ha mantenido igual.

###### 100% de las pruebas pasadas
Este requisito es indispensable, ya que es el que nos dice si la aplicación funciona como se espera o no.

### Gestión de liberaciones, despliegue y entregas
- Despliegue local

Para el despliegue llevado a cabo durante el desarrollo se ha usado un entorno virtual en el cual se han instalado todos los requirimientos, como ya se explicó en el punto [Entorno de desarrollo](https://github.com/egc-articuno/decide/wiki/Votaci%C3%B3n#entorno-de-desarrollo).

- Despliegue remoto Votación

A su vez se ha realizado un despliegue en heroku de lo que al módulo de votación le concierne, por si no fuera posible un despliegue total de articuno. Para ello se ha creado una organización con los cambios necesarios para dicho despliegue. Se han modificado los siguientes archivos de configuración:

Para comenzar se añadió un archivo runtime.txt con este contenido

        python-3.6.10

También se añadiría un archivo Procfile.txt con el siguiente contenido

        % prepara el repositorio para su despliegue. 
        release: sh -c 'cd decide && python manage.py migrate --run-syncdb'
        % especifica el comando para lanzar Decide
        web: sh -c 'cd decide && gunicorn decide.wsgi --log-file -'

Y se modificaría el archivo settings.py

            """
    Django settings for decide project.
    Generated by 'django-admin startproject' using Django 2.0.
    For more information on this file, see
    https://docs.djangoproject.com/en/2.0/topics/settings/
    For the full list of settings and their values, see
    https://docs.djangoproject.com/en/2.0/ref/settings/
    """

    import os
    import django_heroku

    # Build paths inside the project like this: os.path.join(BASE_DIR, ...)
    BASE_DIR = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))


    # Quick-start development settings - unsuitable for production
    # See https://docs.djangoproject.com/en/2.0/howto/deployment/checklist/

    # SECURITY WARNING: keep the secret key used in production secret!
    SECRET_KEY = '^##ydkswfu0+=ofw0l#$kv^8n)0$i(qd&d&ol#p9!b$8*5%j1+'

    # SECURITY WARNING: don't run with debug turned on in production!
    DEBUG = True

    ALLOWED_HOSTS = []


    # Application definition

    INSTALLED_APPS = [
        'django.contrib.admin',
        'django.contrib.auth',
        'django.contrib.contenttypes',
        'django.contrib.sessions',
        'django.contrib.messages',
        'django.contrib.staticfiles',

        'corsheaders',
        'django_filters',
        'rest_framework',
        'rest_framework.authtoken',
        'rest_framework_swagger',
        'gateway',
    ]

    REST_FRAMEWORK = {
        'DEFAULT_AUTHENTICATION_CLASSES': (
            'rest_framework.authentication.BasicAuthentication',
            'rest_framework.authentication.TokenAuthentication',
        ),
        'DEFAULT_VERSIONING_CLASS': 'rest_framework.versioning.QueryParameterVersioning'
    }

    AUTHENTICATION_BACKENDS = [
        'base.backends.AuthBackend',
    ]

    MODULES = [
        'authentication',
        'base',
        'booth',
        'census',
        'mixnet',
        'postproc',
        'store',
        'visualizer',
        'voting',
    ]

    BASEURL = 'http://egc-articuno-voting.herokuapp.com'

    APIS = {
        'authentication': BASEURL,
        'base': BASEURL,
        'booth': BASEURL,
        'census': BASEURL,
        'mixnet': BASEURL,
        'postproc': BASEURL,
        'store': BASEURL,
        'visualizer': BASEURL,
        'voting': BASEURL,
    }

    MIDDLEWARE = [
        'django.middleware.security.SecurityMiddleware',
        'django.contrib.sessions.middleware.SessionMiddleware',
        'django.middleware.common.CommonMiddleware',
        'django.middleware.csrf.CsrfViewMiddleware',
        'django.contrib.auth.middleware.AuthenticationMiddleware',
        'django.contrib.messages.middleware.MessageMiddleware',
        'django.middleware.clickjacking.XFrameOptionsMiddleware',
    ]

    ROOT_URLCONF = 'decide.urls'

    TEMPLATES = [
        {
            'BACKEND': 'django.template.backends.django.DjangoTemplates',
            'DIRS': [],
            'APP_DIRS': True,
            'OPTIONS': {
                'context_processors': [
                    'django.template.context_processors.debug',
                    'django.template.context_processors.request',
                    'django.contrib.auth.context_processors.auth',
                    'django.contrib.messages.context_processors.messages',
                ],
            },
        },
    ]

    WSGI_APPLICATION = 'decide.wsgi.application'


    # Database
    # https://docs.djangoproject.com/en/2.0/ref/settings/#databases

    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql',
            'NAME': 'decide',
            'USER': 'decide',
            'PASSWORD': 'decide',
            'HOST': 'localhost',
            'PORT': '5432',
        }
    }


    # Password validation
    # https://docs.djangoproject.com/en/2.0/ref/settings/#auth-password-validators

    AUTH_PASSWORD_VALIDATORS = [
        {
            'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
        },
        {
            'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
        },
        {
            'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator',
        },
        {
            'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator',
        },
    ]


    # Internationalization
    # https://docs.djangoproject.com/en/2.0/topics/i18n/

    LANGUAGE_CODE = 'en-us'

    TIME_ZONE = 'UTC'

    USE_I18N = True

    USE_L10N = True

    USE_TZ = True


    TEST_RUNNER = 'django_nose.NoseTestSuiteRunner'

    # Static files (CSS, JavaScript, Images)
    # https://docs.djangoproject.com/en/2.0/howto/static-files/

    STATIC_URL = '/static/'

    # number of bits for the key, all auths should use the same number of bits
    KEYBITS = 256

    # Versioning
    ALLOWED_VERSIONS = ['v1', 'v2']
    DEFAULT_VERSION = 'v1'

    try:
        from local_settings import *
    except ImportError:
        print("local_settings.py not found")

    # loading jsonnet config
    if os.path.exists("config.jsonnet"):
        import json
        from _jsonnet import evaluate_file
        config = json.loads(evaluate_file("config.jsonnet"))
        for k, v in config.items():
            vars()[k] = v


    INSTALLED_APPS = INSTALLED_APPS + MODULES
    django_heroku.settings(locals())

A su vez habría que actualizar el archivo requirements.txt

        Django==2.0
        pycryptodome==3.6.6
        djangorestframework==3.7.7
        django-cors-headers==2.1.0
        requests==2.18.4
        django-filter==1.1.0
        psycopg2==2.7.4
        django-rest-swagger==2.2.0
        coverage==4.5.2
        django-nose==1.4.6
        jsonnet==0.12.1
        django-heroku
        gunicorn

-  Comandos usados para el despliegue

        heroku create "egc-articuno-voting"
        heroku git:remote -a "egc-articuno-voting"
        git push heroku master
        heroku run egc-articuno-voting python decide/manage.py createsuperuser
        

- Despliegue remoto articuno

Se acordó con los demás módulos que una vez realizada la integración de todos los módulos se procedería al despliegue en heroku

- Licencia de software

Como todo nuestro desarrollo es fruto de la realización de otro proyecto, como podemos ver al trabajar con un fork de dicho repositorio, hemos decidido usar la misma licencia que el repositorio sobre el que se hizo el fork, el repositorio sería el decice de wadobo.
La licencia software que tiene este proyecto sería **GNU Affero General Public License v3.0**, esta licencia sería una licencia copyleft que deriva de otra licencia, la cual sería  la [Licencia Pública genera de GNU](https://es.wikipedia.org/wiki/GNU_General_Public_License).

Permisos de esta licencia:

-  Commercial use: Tenemos permiso para el uso comercial de esta aplicación.
-  Modification: Podemos modificarla
-  Distribution: Disponemos de permiso para la libre distribución de dicha misma.
-  Patent use: Tenemos permiso para el uso de patentes
-  Private use: Podemos realizar un uso privado de la aplicación

Limitaciones:

-  Liability: respecto a la responsabilidad
-  Warranty: respecto a la garantía

Condiciones:

- License and copyright notice
- State changes
- Disclose source
- Network use is distribution
- Same license

Para mas información sobre la licencia pinchar [aquí](https://github.com/egc-articuno/decide/blob/master/LICENSE).


El proceso de entregas ha sido a través de los milestones, en los cuales teníamos fechas acordadas para la implementación de la aplicación, en este último milestone(Milestone 3) se ha entregado tanto el proyecto final como la documentación correspondiente a este proyecto.

Para la política de nombrado de entregables se llegó también a un acuerdo con todo el equipo de articuno.
Para ello se usará el siguiente formato:

        vX.Y.W.ZZZZ

        X -> Cambios relevantes en funcionalidad

        Y -> Cambios sustanciales

        Z -> Cambios no relevantes

        ZZZZ -> Año de la versión

        
Por lo que el nombre de nuestra versión sería v1.0.0-2020.

### Ejercicio de propuesta de cambio
El cambio propuesto para nuestro módulo es añadir tanto para los candidatos a presidente como para los candidatos al congreso el atributo DNI y validar el formato de este.

En primer lugar deberá crearse una Issue sobre la nueva feature a desarrollar y asignarla tanto a su desarrollador como al modulo encargado de realizarla, tal y como se ve en la siguiente imagen:

![Issue](https://i.imgur.com/wJdl61E.png)

Lo siguiente es realizar la modificación en sí. Para ello lo primero que debemos realizar para esta modificación es cambiar el modelo del módulo de votación como podemos ver en la imágen inferior. Por otro lado, aquí ya estamos validando el formato de este nuevo atributo comprobando que cumple el regex indicado.

![model_president](https://i.imgur.com/ggwJ9IL.pngL)

![model_congress](https://i.imgur.com/EnIVpun.png)

A continuación, modificamos el método denominado do_postproc() para pasar este nuevo atributo.

![do_postproc](https://i.imgur.com/rKpCyTS.png)

Y por último modificamos el archivo serializers.py.

![serializers](https://i.imgur.com/VpiGDyB.png)

Para comprobar que todo lo anterior funciona correctamente:
1. Debemos activar nuestro entorno virtual: 

   source nombredelentorno/bin/activate

2. Entramos en la segunda carpeta de decide: 

   cd decide 

3. Borramos la base de datos para que no cree conflicto por haber modificado el modelo.

   sudo su - postgres

   psql -c "drop database decide"

   psql -c "create database decide"

4. Migramos la base de datos: 

   python manage.py migrate --run -syncdb

5. Creamos un usuario: 

   python manage.py createsuperuser

6. Lanzamos la aplicación: 

   python manage.py runserver

![comandos_1](https://i.imgur.com/RkO5qwm.png)

![comandos_2](https://i.imgur.com/m6NeWzQ.png)

Con la aplicación ya desplegada podremos comprobar que dicha modificación funcion correstamente. Por un lado podremos ver que aparece un campo nuevo el del DNI y por otro valida el formato del atributo. Si cumple un formato válido de DNI y cumple el resto de restricciones se podrá guardar el partido político.

![f_1](https://i.imgur.com/C2tA97h.png)

![f_2](https://i.imgur.com/aBOKbdU.png)

![f_3](https://i.imgur.com/ZEyCbI4.png)

Por último, hay que subir los cambios realizados siguiendo el formato de commits. Dicho commit lo hemos realizado en una [organización externa](https://github.com/egc-articuno-voting/decide/tree/master/decide).

![comandos_3](https://i.imgur.com/EuAHFql.png)

Tras todo lo anterior pude llegar el caso de que algo se ha halla hecho mal, como en este caso. En esta ocasión el fallo ha sido que no se han modificado los test para la nueva funcionalidad.

El modo de actuación será el siguiente:

1. Identificar el error.
2. Crear la Issue correspondiente asignando tanto el módulo como la persona encargada de realizarla.

En esta ocasión, como no es un fallo en sí, sino la no modificación de los test se ha creado una Issue con la etiqueta test. Si hubiese sido un fallo de desarrollo la etiqueta usada debería haber sido *bug* .

![Image](https://i.imgur.com/Tnf2Wee.png)

Al dar un error al ejecutarse los test, pudimos darnos cuenta que había un error en el modelo cambiado antes. Habíamos utilizado la variable c cuando la variable correcta era p.

![Image](https://i.imgur.com/g0OdqAN.png)

Por otro lado, también se teniene que modificar el método de los test para crear candidatos en un partido político ya que hemos añadido un nuevo atributo.

![Image](https://i.imgur.com/rgtzywh.png)

Una vez corregido el test, hay que subir los cambios realizados siguiendo el formato de commits. Dicho commit lo hemos realizado en una [organización externa](https://github.com/egc-articuno-voting/decide/tree/master/decide).

![Image](https://i.imgur.com/7LShdA8.png)

### Conclusiones y trabajo futuro
#### Conclusiones
##### Automatización de pruebas
La automatización de pruebas con travis ha sido clave para conocer el estado del proyecto en todo momento.

##### Formato de los commits
Preestablecer un formato para los mensajes de los commits ha sido muy útil, sobre todo a la hora de integrarnos con el resto de módulos, ya que en todo momento queda claro qué añade cada commit y quién es el responsable.

##### Formato de las issues
Al igual que con los commits, ha sido de gran ayuda preestablecer un formato de issues en el repositorio de la organización. Cabe destacar que también se añadieron las etiquetas correspondientes para detectar rápidamente de qué trata el contenido de cada issue.

##### Actas de reunión
Es importante formalizar las actas de reunión y dejarlas accesibles, sobre todo las que afectan a la organización en su conjunto, porque de esta forma es más fácil recuperar la información de lo discutido en las mismas.

##### Documentación
Nos hemos percatado de que es de gran importancia hacer más incapié en establecer un equilibrio entre el tiempo dedicado a hacer funcionalidad en la aplicación y a la documentación, ya que es más fácil escribir algo cuando se tiene reciente, que cuando ha pasado algo de tiempo desde que se hizo.

#### Trabajo futuro

En lo referente a trabajo futuro, como equipo hemos pensado que, como más útil las funciones más necesarias para una futura implementación podrían dividirse en dos bloques:

1. Muestra de la localidad del candidato
   
Utilizar el atributo del código postal en la vista de votación para que aparezca automáticamente la localidad del candidato electo.

1. Comprobación de restricciones en la StoreView.

Actualmente no se restringe en la votación (papeleta del votante) tal y como queda establecido en los requisitos del sistema ([pliege de restricciones](https://1984.lsi.us.es/wiki-egc/index.php/Pliego_de_condiciones_del_proyecto_19-20)) ya que sería una funcionalidad de implentación dada bajo el módulo de Almacenado.

Para un futuro desarrollo recomendamos como prácticamente necesario que estén presentes tantos los módulos Almacenamiento como de Mixnet, ya que con el equipo actual, se han visto mermadas muchas de las implementaciones planteadas por estas restricciones.

# Diario de grupo
- Total de reuniones: 9 reuniones
- Total de reuniones presenciales: 6 reuniones
- Total de reuniones virtuales: 3 reuniones
- Total de tiempo empleado en reuniones presenciales: 8 horas y 30 min
- Total de tiempo empleado en reuniones virtuales: 7 horas

## Actas de reunión de todos los módulos
**ACTA 2019-01**

- Asistentes :
  - Un representante como mínimo de cada módulo:
    - Cabina  <img src="https://www.konfest.com/wp-content/uploads/2019/05/Konfest-PNG-JPG-Image-Pic-Photo-Free-Download-Royalty-Unlimited-clip-art-sticker-Check-Mark-Symbol-Right-Tick-Yes-Black-1.png" width="15">
    - Censo  <img src="https://www.konfest.com/wp-content/uploads/2019/05/Konfest-PNG-JPG-Image-Pic-Photo-Free-Download-Royalty-Unlimited-clip-art-sticker-Check-Mark-Symbol-Right-Tick-Yes-Black-1.png" width="15">  
    - Post-procesado  <img src="https://www.konfest.com/wp-content/uploads/2019/05/Konfest-PNG-JPG-Image-Pic-Photo-Free-Download-Royalty-Unlimited-clip-art-sticker-Check-Mark-Symbol-Right-Tick-Yes-Black-1.png" width="15">
    - Votación  <img src="https://www.konfest.com/wp-content/uploads/2019/05/Konfest-PNG-JPG-Image-Pic-Photo-Free-Download-Royalty-Unlimited-clip-art-sticker-Check-Mark-Symbol-Right-Tick-Yes-Black-1.png" width="15">

- Hora: 17:30

- Lugar: Escuela Técnica Superior de Ingeniería Informática

- Puntos del día y acuerdos:
  - Acuerdo 2019-10-14: Días de integración
  - Acuerdo 2019-10-14: Formato de los commits

**ACTA 2019-02**

  - Un representante como mínimo de cada módulo:
    - Cabina  <img src="https://www.konfest.com/wp-content/uploads/2019/05/Konfest-PNG-JPG-Image-Pic-Photo-Free-Download-Royalty-Unlimited-clip-art-sticker-Check-Mark-Symbol-Right-Tick-Yes-Black-1.png" width="15">
    - Censo  <img src="https://www.konfest.com/wp-content/uploads/2019/05/Konfest-PNG-JPG-Image-Pic-Photo-Free-Download-Royalty-Unlimited-clip-art-sticker-Check-Mark-Symbol-Right-Tick-Yes-Black-1.png" width="15">
    - Post-procesado  <img src="https://www.konfest.com/wp-content/uploads/2019/05/Konfest-PNG-JPG-Image-Pic-Photo-Free-Download-Royalty-Unlimited-clip-art-sticker-Check-Mark-Symbol-Right-Tick-Yes-Black-1.png" width="15">
    - Votación  <img src="https://www.konfest.com/wp-content/uploads/2019/05/Konfest-PNG-JPG-Image-Pic-Photo-Free-Download-Royalty-Unlimited-clip-art-sticker-Check-Mark-Symbol-Right-Tick-Yes-Black-1.png" width="15">

- Hora: 17:30

- Lugar: Escuela Técnica Superior de Ingeniería Informática

- Puntos del día y acuerdos:
  - Acuerdo 2019-10-20: Elemento con el cual nos vamos a integrar, código postal.
  - Acuerdo 2019-10-20: Uso del módulo pgcode de Python para obtener información geográfica a partir del código postal. 

## Actas de reunión del módulo de votación
**ACTA 2019-03**

- Asistentes:
  - de la flor Bonilla, Álvaro
  - Fernández Benjumea, Carmen
  - Salvat Pérez, Antonio Manuel
  - Sánchez Hipona, Antonio

- Hora: 11:30

- Lugar: Escuela Técnica Superior de Ingeniería Informática

- Puntos del día y acuerdos:
  - Comprobar que todos los miembros del equipo son capaces de desplegar decide.
  - Acuerdo 2019-10-18: Roles de cada uno de los miembros de equipo.
  - Acuerdo 2019-10-18: Como trabajaremos internamente en el equipo.
  - Acuerdo 2019-10-18: Primeras propuestas de mejoras del proyecto.
  - Acuerdo 2019-10-18: [Acta fundacional](https://drive.google.com/open?id=1WxwNiAYklgDFg7DKTMrmx8F79dymL1aZ).

**ACTA 2019-04**

- Asistentes:
  - de la flor Bonilla, Álvaro
  - Fernández Benjumea, Carmen
  - Salvat Pérez, Antonio Manuel
  - Sánchez Hipona, Antonio

- Hora: 17:00

- Lugar: Escuela Técnica Superior de Ingeniería Informática

- Puntos del día y acuerdos:
  - Investigación conjunta del código fuente del módulo de votación.
  - Acuerdo 2019-11-04: Propuestas de mejoras del projecto definitivas.

**ACTA 2019-05**

- Asistentes:
  - de la flor Bonilla, Álvaro
  - Fernández Benjumea, Carmen
  - Salvat Pérez, Antonio Manuel
  - Sánchez Hipona, Antonio

- Hora: 18:00

- Lugar: Escuela Técnica Superior de Ingeniería Informática

- Puntos del día y acuerdos:
  - Acuerdo 2019-11-26: Reparto de issues.
  - Acuerdo 2019-11-26: Día para realizar un seguimiento del proyecto.

**ACTA 2020-06**

- Asistentes:
  - de la flor Bonilla, Álvaro
  - Fernández Benjumea, Carmen
  - Salvat Pérez, Antonio Manuel
  - Sánchez Hipona, Antonio

- Hora: 12:00

- Lugar: No presencial - Discord

- Puntos del día y acuerdos:
  - Solventar dudas encontradas.
  - Examinar el estado en el que se encuentra el projecto.
  - Acuerdo 2019-12-21: Día para realizar el segundo seguimiento del proyecto.

**ACTA 2020-07**

- Asistentes:
  - de la flor Bonilla, Álvaro
  - Fernández Benjumea, Carmen
  - Salvat Pérez, Antonio Manuel
  - Sánchez Hipona, Antonio

- Hora: 10:30

- Lugar: Escuela Técnica Superior de Ingeniería Informática

- Puntos del día y acuerdos:
  - Examinar el estado en el que se encuentra el projecto.
  - Solventar dudas encontradas.

**ACTA 2020-08**

- Asistentes:
  - de la flor Bonilla, Álvaro
  - Fernández Benjumea, Carmen
  - Salvat Pérez, Antonio Manuel
  - Sánchez Hipona, Antonio

- Hora: 16:30

- Lugar: No presencial - Discord

- Puntos del día y acuerdos:
  - Acuerdo 2020-01-08: Reparto de la documentación.
  - Testear la rama develop después de la integración

**ACTA 2020-09**

- Asistentes:
  - de la flor Bonilla, Álvaro
  - Fernández Benjumea, Carmen
  - Salvat Pérez, Antonio Manuel
  - Sánchez Hipona, Antonio

- Hora: 16:30

- Lugar: No presencial - Discord

- Puntos del día y acuerdos:
  - Preparar defensa.


