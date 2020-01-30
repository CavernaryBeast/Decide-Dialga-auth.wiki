# Decide-Dialga-Autenticación
* Grupo 18
* ID de opera: [158](http://opera.eii.us.es/egc/public/trabajo/ver/id/158)
* Curso escolar: 2019/2020
* Asignatura: Evolución y gestión de la configuración
* Milestone en el que se entrega la documentación: M4

## Miembros del equipo
| Miembro del equipo                                           | Desempeño                            | Ponderación |
| ------------------------------------------------------------ | ------------------------------------ | ----------- |
| [Flores Cabra, Raimundo](https://github.com/orgs/decide-dialga/people/CavernaryBeast) | Desarrollador, revisor y coordinador | 10          |
| [Guerrero Suarez, Francisco Ramón](https://github.com/orgs/decide-dialga/people/fraguerrero) | Desarrollador                        | 10           |
| [Toro Ferreira, Francisco Javier](https://github.com/orgs/decide-dialga/people/JaviToro) | Desarrollador                        | 10           |
| [Rosado Bornes, Victor](https://github.com/orgs/decide-dialga/people/SiiNerGia) | Desarrollador                        | 10           |


## Enlaces de interés:
* [Repositorio de código](https://github.com/CavernaryBeast/Decide-Dialga-auth) 
* [Sistema desplegado](https://decide-dialga-auth.herokuapp.com/) 
* [Diario del equipo Dialga-Autenticación](https://github.com/CavernaryBeast/Decide-Dialga-auth/wiki/%5Bauth%5D-Diario-del-Equipo)

# Apartados del documento
## Índice
1. [Resumen ejecutivo](http://)
2. [Indicadores del proyecto](http)
3. [Integración con otros equipos](http)
4. [Descripción del sistema](http)
5. [Visión global del proceso de desarrollo](http)
6. [Entorno de desarrollo](http)
7. [Gestión de incidencias](http)
8. [Gestión del código fuente](http)
9. [Gestión de la construcción e integración continua](http)
10. [Gestión de liberaciones, despliegue y entregas](http)
11. [Ejercicio de propuesta de cambio](http)
12. [Conclusiones y trabajo futuro](http)

## 1.- Resumen ejecutivo
Para que este apartado sea lo más explicativo posible, vamos a resumir lo hecho durante todo el proyecto en varios puntos:
1. Consolidación del equipo: Para empezar, lo primero que hicimos fue dedicar tiempo a conocernos entre nosotros. Sabemos que es mucho más fácil trabajar con alguien que conoces que con un desconocido. Por tanto ese fue nuestro primer paso durante el desarrollo del proyecto.

2. Creación de la organización y del repositorio de código: Después, ya que la asignatura le da importancia a la cooperación entre los distintos equipos de un mismo proyecto, nos pusimos en contacto con los demás equipos para ver si querrían cooperar con nosotros. Así fue. Tras esto creamos una organización para todo Decide-Dialga y un mismo repositorio para todos los equipos de trabajo.

3. Comienza el desarrollo: Una vez que todo el tema organizativo y los entornos de desarrollo estaban a punto, nos pusimos manos a la obra. Primero definimos que debía hacer cada equipo y más concretamente cada desarrollador. Una vez que las tareas estuvieron definidas, cada desarrollador se puso manos a la obra. Tambiñen se dejan claras unas pautas, que podemos ver en la Wiki. Algunas pautas son como debemos manejar el código fuente, la gestión de incidencias o como se desplegará el proyecto tras su finalización.

4. Finaliza el desarrollo: Tras la finalización del desarrollo, los coordinadores son los encargados de hacer que todo se acople correctamente y que no haya conflictos entre los trabajos de los diferentes equipos. Una vez se aseguran de esto, se ocupan de desplegar el proyecto y de ultimar los detalles que queden por terminar.

## 2.- Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento 
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- 
[Flores Cabra, Raimundo](https://github.com/orgs/decide-dialga/people/CavernaryBeast) | 60 | 20 | +170 -250 | 02 | 08 | Implementación del backend y de una interfaz de login y signup básica, Integración de GitHub con nuestro login. 
[Guerrero Suarez, Francisco Ramón](https://github.com/orgs/decide-dialga/people/fraguerrero) | 75 | 15 | +230 | 02 | 06 | Ampliación del modelo de User de Auth de Django para soportar emails usados para autenticación con redes sociales,  Adaptación del formulario de registro para incluir emails de redes sociales 
[Toro Ferreira, Francisco Javier](https://github.com/orgs/decide-dialga/people/JaviToro) | 50 | 20 | +150 | 02 | 08 | Implementación de inicio de sesión usando Google y Twitter. Creación de una página donde el usuario con sesión iniciada puede consultar los datos de su cuenta. Mejoras de visualización de datos de autenticación. 
[Rosado Bornes, Victor](https://github.com/orgs/decide-dialga/people/SiiNerGia) | 50 | 15 | +160 | 08 | 08 | Implementación de inicio de sesión usando Facebook, Reddit y GitHub. 
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

### 2.1.- Evidencias de los indicadores

A continuación se muestran enlaces de las evidencias de estos indicadores o la forma de la que se han calculado.

#### 2.1.1.- Cálculo de LoC

Para el cálculo del LoC podemos presentar la siguiente evidencia gracias a comando `git-fame`

```
git-fame
Blame: 100%|#########################################################################################| 1863/1863 [00:26<00:00, 71.64file/s]
Total commits: 130
Total ctimes: 1881
Total files: 1854
Total loc: 153614
| Author           |   loc |   coms |   fils |  distribution   |
|:-----------------|------:|-------:|-------:|:----------------|
| Raimundo         | 71602 |     11 |   1651 | 46.6/ 8.5/89.1  |
| Fernando         | 58855 |     26 |     22 | 38.3/20.0/ 1.2  |
| Sergio           | 16158 |     18 |      3 | 10.5/13.8/ 0.2  |
| fernando         |  6738 |      1 |    141 | 4.4/ 0.8/ 7.6   |
| fraguesua        |    94 |      8 |     12 | 0.1/ 6.2/ 0.6   |
| antnolang        |    47 |      7 |      6 | 0.0/ 5.4/ 0.3   |
| Alberto Guerrero |    35 |      4 |      1 | 0.0/ 3.1/ 0.1   |
| cramersito       |    30 |     10 |      7 | 0.0/ 7.7/ 0.4   |
| carletes         |    30 |      3 |      4 | 0.0/ 2.3/ 0.2   |
| Pedro Gonzalez   |    14 |      1 |      1 | 0.0/ 0.8/ 0.1   |
| Sergio Ortiz     |     4 |      2 |      1 | 0.0/ 1.5/ 0.1   |
| Fernando Ruiz    |     3 |      4 |      1 | 0.0/ 3.1/ 0.1   |
| pedroswe         |     1 |      6 |      1 | 0.0/ 4.6/ 0.1   |
| SiiNerGia        |     1 |      1 |      1 | 0.0/ 0.8/ 0.1   |
| Antonio Nol?     |     1 |     14 |      1 | 0.0/10.8/ 0.1   |
| raimundo         |     1 |      1 |      1 | 0.0/ 0.8/ 0.1   |
| Francisco Javier |     0 |      1 |      0 | 0.0/ 0.8/ 0.0   |
| Javier Garcia    |     0 |      2 |      0 | 0.0/ 1.5/ 0.0   |
| Supremmaer       |     0 |      1 |      0 | 0.0/ 0.8/ 0.0   |
| ferruipli        |     0 |      1 |      0 | 0.0/ 0.8/ 0.0   |
| fraguerrero      |     0 |      2 |      0 | 0.0/ 1.5/ 0.0   |
| ivaperpin        |     0 |      1 |      0 | 0.0/ 0.8/ 0.0   |
| pabpazjim        |     0 |      1 |      0 | 0.0/ 0.8/ 0.0   |
| supremmaer       |     0 |      4 |      0 | 0.0/ 3.1/ 0.0   |
```
Y del comando `git log --author="username" --pretty=tformat: --numstat`, el cual muestra una lista que sigue el siguiente formato:

```
AA EE Archivo
```
- AA: Líneas de código añadidas
- EE: Líneas de códigos eliminadas
- Archivo: Archivo afectado por los cambios

De la tabla anterior se han quitado líneas debido a que hay miembros del equipo que se le han atribuido más líneas de código por haber añadido librerías de terceros, entre otros..., para que el número de líneas de código solo sean aquellas líneas válidas para este indicador.

#### 2.1.2.- Cálculo por miembro

Desglose por miembro y algunos enlaces que van a ayudar 

- **Miembro del equipo:** [Ramírez Villalba, Fernando](https://github.com/orgs/decide-dialga/people/fhera)
  - **Incremento:** Crear el template base para la ruta por defecto, Nueva interfaz de login para adaptarla a la librería allauth, Integración de nuestro login con el módulo de booth.  
  - **Horas**: 52 Horas
  - **Commits**: 12 - [Historial commits](https://github.com/decide-dialga/decide/commits?author=fhera)
  - **LoC**: +339
  - **Tests**: 04
  - **Issues**: 06 - [Issues resueltas](https://github.com/decide-dialga/decide/issues?utf8=✓&q=is%3Aissue+assignee%3Afhera+)
- **Miembro del equipo:** [Flores Cabra, Raimundo](https://github.com/orgs/decide-dialga/people/CavernaryBeast)
  - **Incremento:** Implementación del backend y de una interfaz de login y signup básica, Integración de GitHub con nuestro login.
  - **Horas**: 50 horas (30+1+13+6)
  - **Commits**: 11 [Historial commits](https://github.com/decide-dialga/decide/commits?author=CavernaryBeast)
  - **LoC**: 326++ 97--
  - **Tests:**
  - **Issues**: 13 - [Issues resueltas](https://github.com/decide-dialga/decide/issues?q=is%3Aissue+is%3Aclosed+assignee%3ACavernaryBeast)
- **Miembro del equipo:** [Guerrero Suarez, Francisco Ramón](https://github.com/orgs/decide-dialga/people/fraguerrero)
  - **Incremento:** Ampliación del modelo de User de Auth de Django para soportar emails usados para autenticación con redes sociales,  Adaptación del formulario de registro para incluir emails de redes sociales, Adaptador para poder cruzar las cuentas públicas de email de redes sociales con las cuentas de email del usuario local para unificarlas en una misma persona (M4)
  - **Horas**: 71 horas
  - **Commits**: 10 [Historial commits](https://github.com/decide-dialga/decide/commits?author=fraguerrero), [Historial commits M4](https://github.com/CavernaryBeast/Decide-Dialga-auth/commits/develop?author=fraguerrero)
  - **LoC**: 226
  - **Tests:** 02
  - **Issues:** 06 [Issues resueltas](https://github.com/decide-dialga/decide/issues?utf8=✓&q=is%3Aissue+assignee%3Afraguerrero+), [Issues resueltas M4](https://github.com/CavernaryBeast/Decide-Dialga-auth/issues?utf8=%E2%9C%93&q=is%3Aissue+assignee%3Afraguerrero+)
- **Miembro del equipo:** [Toro Ferreira, Francisco Javier](https://github.com/orgs/decide-dialga/people/JaviToro)  
  - **Incremento:** Implementación de inicio de sesión usando Facebook.  
  - **Horas**: 60 horas
  - **Commits**: 3 [Historial commits](https://github.com/decide-dialga/decide/commits?author=JaviToro)
  - **LoC**: 240
  - **Tests:** 00
  - **Issues:** Resueltas 00, Asignadas 02 - [Historial de issues](https://github.com/decide-dialga/decide/issues?q=is%3Aissue+is%3Aclosed+assignee%3AJaviToro)
- **Miembro del equipo:** [Rosado Bornes, Victor](https://github.com/orgs/decide-dialga/people/SiiNerGia)
  - **Incremento:** Inicio de sesion con linkedin, github, reddit.
  - **Horas**: 60
  - **Commits**: 11
  - **LoC**:  240
  - **Tests**: 8
  - **Issues**: 8?? - [Historial de issues](https://github.com/decide-dialga/decide/issues?q=is%3Aissue+is%3Aclosed+assignee%3ASiiNerGia)



## 3.- Integración con otros equipos

Se ha decidido integrarnos conjuntamente con todos los equipos que conforman Decide-Dialga.

La integración entre los equipos se ha hecho mediante un repositorio común [enlace al repositorio](https://github.com/decide-dialga/decide). Esta integración se ha hecho posible gracias a los coordinadores de cada grupo que han tenido reuniones periódicas para establecer y coordinar correctamente el repositorio.

Dentro del repositorio cada equipo tiene su rama, cada miembro de los equipos tiene su propia rama para sus *feature*, se estableció semanalmente el *merge* hacia *develop* y a *master*. La gestión de está integración se encuentra definida paso a paso en el documento de [Gestión de la construcción e integración continua](https://github.com/decide-dialga/decide/wiki/Gestión-de-la-construcción-e-integración-continua).

Dentro del repositorio se encuentran:

- [decide-dialga-auth](https://github.com/orgs/decide-dialga/teams/decide-dialga-auth) - [Flores Cabra, Raimundo](https://github.com/cavernaryBeast) (coordinador)
- [decide-dialga-visualizer](https://github.com/orgs/decide-dialga/teams/decide-dialga-visualizer) - [Ortiz Aguilar, Sergio](https://github.com/serortagu) (coordinador)
- [decide-dialga-voting](https://github.com/orgs/decide-dialga/teams/decide-dialga-voting) - [Nolé Anguita, Antonio](https://github.com/antnolang) (coordinador)

## 4.- Descripción del sistema 
El proyecto Decide-Dialga es una aplicación de sistema de voto que responde a la necesidad de la toma de decisiones. Dicha aplicación está basada en el framework de Django. El proyecto está subdividido en distintos módulos independientes (ya que cada módulo no depende de un lenguaje especifico y esto facilita las tareas) que están conectados entre sí mediante una API.
En el siguiente esquema se puede ver los módulos que componen Decide.

![](https://i.imgur.com/PIKHBHp.png)

A continuación, describimos la función que realiza cada uno de los módulos:
-	**Auth:** Controla toda la autenticación del sistema y sus votantes, en la primera versión del sistema funcionaba con usuario/contraseña.
-	**Censo:** Controla quién puede votar y quién ha votado, está relacionado directamente con el módulo de Auth.
-	**Votación:** Controla todo lo relacionado a las votaciones: las preguntas, las opciones que puede tener estas mismas, y su tipo de voto (si puede ser simple, de elección múltiple o por peso). Además de controlar el inicio, el fin y el recuento de los resultados de cada votación.
-	**Cabina:** Controla en lugar donde entrará el votante para emitir su voto.
-	**Mixnet:** Módulo encargado de la parte criptográfica. Esté modulo seria una red de ordenadores (1 a n) que generan una clave compartida en la que sólo se podrán descifrar los votos una vez todos se pongan de acuerdo. 
-	**PostProc:** Módulo encargado del postprocesado de los votos, se encargan de desarrollar un resultado coherente al tipo de votación aplicando una serie de reglas necesarias dependiendo del tipo de votación que se ha realizado. Entre sus reglas podemos encontrar las siguientes: simple, ley de paridad o ley de d’Hont, entre otras.
-	**Visualización:** Módulo encargado principalmente del frontend de la aplicación, que se encargará de representar los resultados obtenidos mediante tablas o gráficas de manera visual. 
-	**Store:** Se encarga del almacenamiento de los datos en la base de datos.

Los cambios que hemos realizado son:
* Implementación de una interfaz de Login, SignUp, cambio de contraseña y gestión de emails
* Implementación de plantillas personalizadas para las funcionalidades arriba comentadas
* Modificación del modelo de usuario estandar. Se ha creado un modelo de usuario personalizado con varios emails.
* Integración del sistema con GitHub y con Facebook

## 5.- Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

En el equipo de decide-dialga-auth hemos seguido el way of working que ha sido acordado con el resto de equipos de los otros susbsistemas con los que nos hemos integrado.

Básicamente, cada equipo tiene cierta autonomía en el desarrollo de los incrementos funcionales pertenecientes a cada subsistema, pero considerándose unas fechas determinadas en las que se congelan las ramas para subir nuevos cambios, y en la que se inicia una fase de integración de los diferentes subsistemas.

Proceso de consolidación de incremento funcional
1. En primer lugar se crea un issue con las siguientes labels "auth" (subsistema autenticación), "feature" y la prioridad.
2. Se realiza la asignación del miembro que va a implementar la nueva funcionalidad.
3. Se hace checkout de la rama "auth" a una nueva rama local usando como nombre de la rama algún termino que sugiera la nueva feaure a desarrollar, en el siguiente formato: feature-auth/<feature_name>.
4. Se desarrolla el incremento funcional y se hace push de la rama local al repositorio de decide-dialga.
5. Nuestro coordinador, Raimundo, es notificado sobre la nueva funcionalidad para mergear en la rama develop.
6. El coordinador realiza Pull Request de la rama conteniendo la nueva funcionalidad a la rama auth.
7. El Pull Request dispara un despliegue en Travis CI, realizándose un análisis de código estático y métricas de calidad mediante Codacy, y se ejecutan los tests para validar los cambios.
8. Si no ha habido ninguna incidencia con Travis CI, se realiza el merge a auth de forma satisfactoria y se cierra el issue asociado al nuevo incremento de funcionalidad.
9. Una vez ya consolidado los cambios del nuevo incremento funcional en la rama auth, se procede a eliminar la rama inicial feature-auth/<feature_name> creada para desarrollar la nueva funcionalidad.

Todo el proceso de desarrollo está prácticamente automatizado con una pipeline de integración continua con Travis CI, Codacy, Heroku.


## 6.- Entorno de desarrollo
Se han usado maquinas con sistemas operativos basados en Unix (principalmente Ubuntu en su versión mas reciente o macOS) y Visual Studio Code como IDE. Cada maquina tiene instalada Python 3.6. Para comenzar el desarrollo del proyecto lo primero que es necesario es copiar el repositorio de GitHub del proyecto en la maquina del usuario, esto se puede hacer mediante el comando ``` git clone ```. Una vez que tenemos el repositorio en local, con Visual Studio, abrimos la carpeta del repositorio. Lo primero que deberíamos de hacer llegados a este punto es crearnos un entorno virtual de Python para poder trabajar en un entorno aislado. Esto se puede hacer mediante el comando ```python3 -m venv <myenvname> ```. Una vez creado el entorno virtual, para empezar a trabajar en él debemos de activarlo. Para ello, nos vamos a la carpeta del entorno virtual que hemos creado con ```cd <myenv> ``` y una vez ahí, ```source bin/activate``` y ya tendríamos el entorno virtual activado. Ya podríamos instalar en el sistema de Python cosas sin que afecten a la version general del sistema.

El siguiente paso seria instalarnos estas versiones. Lo primero seria hacer ```pip install wheel``` ya que esto nos sera necesario para poder instalar el resto de cosas. Una vez hecho esto,todo lo que nos tenemos que instalar en nuestro venv esta especificado en el fichero requirements.txt del repositorio, por lo que nosotros solo tenemos que hacer ```pip install -r requirements.txt``` y ya tendríamos todo lo necesario instalado.

Lo siguiente seria generar la base de datos. Para ello, tenemos que logearnos con el usuario postgres mediante el comando ```sudo su - postgres``` y una vez logeados usamos los comandos:
```
psql -c "create use decide with password 'decide'"
psql -c "create database decide owner decide"
```
Con esto ya tendríamos creada nuestra base de datos. Ahora solo debemos de crear los datos necesarios en la base de datos mediante ```./manage.py migrate```.

También vamos a necesitar un superusuario con el que logearnos a la plataforma de administración de Django, este usuario lo podemos crear mediante el comando ```./manage.py createsuperuser```.

Una vez aquí, ya podríamos lanzar la aplicación mediante el comando ```./manage.py runserver```. Podemos a acceder a ella mediante el navegador a través de la dirección ```localhost:8000``` y a la pantalla de administración mediante ```localhost:8000/admin```.


## 7.- Gestión de incidencias 

### [Gestión de incidencias](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-incidencias)

## 8.- Gestión del código fuente 

### [Gestión del código](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-del-c%C3%B3digo)

## 9.- Gestión de la construcción e integración continua 

### [Gestión de la construcción e integración continua](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua)

## 10.- Gestión de liberaciones, despliegue y entregas 

### [Gestión de liberaciones, despliegue y entregas](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-liberaciones,-despliegue-y-entregas)

## 11.- Ejercicio de propuesta de cambio

A continuación se va a describir como seria el proceso para presentar una propuesta de cambio a alguna parte del sistema.

Primero, el desarrollador con la idea hablaría con el responsable pertinente para presentarle la idea.
Si esta idea es aceptada por el responsable, pasaríamos a plasmar los datos en github.

El desarrollador que tuvo la idea inicial, abriría una nueva issue sobre la propuesta de cambio. Esta issue debería de seguir el formato establecido para las issues del proyecto. Es importante que se utilicen las etiquetas pertinentes para la issue para así poder localizarla mas fácilmente en el futuro. Vamos a suponer que la persona responsable de realizar ese cambio es el mismo desarrollador que tuvo la idea, entonces se asigna el mismo a esa issue. En el tablero de github projects, habría que añadirla a un milestone concreto en la columna de TO DO.

Una vez hecho esto, y para empezar a trabajar en la misma, en desarrollador asignado creara una rama con la estructura auth-feature/nombreDeLaIssue sobre la que trabajar en esta nueva funcionalidad o modificación.
Cuando comience a trabajar en la misma, moverá la tarjeta de la columna TO DO a la columna IN PROGRESS.

Una vez terminada la implementación de codigo, se haría un pull request desde la rama creada para el desarrollo de la issue hasta la rama develop, y se asigna como revisor del pull request al encargado/coordinador correspondiente.
Este encargado revisara el pullrequest, y si es correcto y no surge ningún inconveniente, hará el merge y cerrara la issue correspondiente.

## 12.- Conclusiones y trabajo futuro
En cuanto a tecnología, aunque anteriormente la mayoría hubiéramos trabajado con Python y GitHub, supone para nosotros una novedad el uso de tecnologías como los entornos virtuales para desarrollar o Docker para la puesta en producción.

De la misma manera, nos enfrentamos por primera vez a una gestión de código bien organizada y estructurada, siguiendo un workflow de GitHub adecuado. Añadiendo además dificultad al tratarse de un código ya existente, desconocido por los miembros del equipo, tanto en funcionamiento como en estructura.

Respecto a la organización, si bien estamos acostumbrados a trabajar en grupo dada la experiencia previa en otras asignaturas, no lo estamos tanto a tener que colaborar con otros grupos distintos, por lo que supone una dificultad y un reto extra. Es, quizás, la parte más complicada; el hecho de combinar la evolución de distintos subsistemas y que todo siga funcionando como debe y como cada grupo pretende, sin errores ni conflictos mayores.

Por suerte, la comunicación y buen ambiente tanto dentro de nuestro subsistema de Auth con el resto de subsistemas ha contribuido a que las cosas salgan bien. La implicación de los coordinadores y desarrolladores ha hecho posible que los plazos se cumplan en la mayor medida y que el trabajo propuesto quede terminado.

En conclusión, todo lo mencionado aporta experiencia, madurez y un acercamiento mucho más real a lo que nos espera en el mundo laboral que lo visto en cursos anteriores. Agradecemos que, por esta parte, se nos prepare para lo que nos espera fuera, que no está lejos.

En cuanto a los cambios futuros, por parte de Auth, pensamos que habría que integrar de forma mucho más eficiente y completa el tema de inicio de sesión con plataformas sociales, agilizando todo lo posible la participación en las votaciones. Por otro lado, también se podría aumentar, con fines totalmente lícitos, el número de datos que se recogen de cada usuario, para mejorar la experiencia y conseguir una aplicación mucho más funcional.