# decide-full-tortuga-1
- Grupo: 3
- Curso escolar: 2021/2022
- Asignatura: Evolución y gestión de la configuración

## Miembros del equipo 
| Miembro |	Implicación |
| --- | --- |
|  Alonso Martín, Fernando       |	10 |
| Alonso Pontiga, Pedro          |	10 |
| Alonso Rocha, José Luis        |	10 |
| Beltrán Álvarez, Beatriz María |	10 |
| Montiel Nieves, José           |	10 |
| Rabasco Ledesma, Fernando      |	10 |

# Enlaces de interés:
## Repos
- [Repositorio general](https://github.com/Full-Tortuga/decide-full-tortuga)
- [Repositorio decide-full-tortuga-1](https://github.com/Full-Tortuga/decide-full-tortuga-admin)
## Despliegue
- [Prod en Heroku](https://decide-full-tortuga-admin.herokuapp.com/administration/home)
- [Test en Heroku](https://decide-full-tortuga-admin-dev.herokuapp.com/administration/home)
## Documentos
- [Acta fundacional](https://github.com/Full-Tortuga/decide-full-tortuga-admin/wiki/Acta-Fundacional)
- [Diario del equipo](https://github.com/Full-Tortuga/decide-full-tortuga-admin/wiki/Diario-del-equipo)

# Documentación
## Contribuidores
| Miembro |	Horas |		Commits | 	Loc | 	Tests | Issues | Incremento |
| --- | --- |--- |--- |--- |--- | --- |
| Alonso Martín, Fernando        |	10 | XX| XX | 6 | 11 | Ha implementado junto con sus compañeros José Montiel y Fernando Rabasco, el frontend de las vistas de Usuarios y Votaciones, además junto con Feranando Rabasco y Beatriz Álvarez se han encargado de la redacción de los documentos a entregar (Wiki). También ha realizado tests de Selenium para los Usuarios y las Votaciones de la aplicación |
| Alonso Pontiga, Pedro          |	10 | 73 | 520 | 8 | 16| Ha trabajado mayormente en el backend implementando permisions para los endpoints, las operaciones CRUD de los endpoints de user, login y logout y ayudando a la completitud y mejora de los demás endpoints. Además ha implementado junto a sus compañeros de backend José Luis y Beatriz María el endpoint de votacion. También ha implementado hooks de git para facilitar el uso de plantillas de commit y ha configurado el despliegue en heroku de forma dual a traves de workflows de github teniéndose desplegados por un lado la rama develop y por otro la rama main. Por ultimo tambien ha realizado los tets de la api de auth y además los test de la api de voting junto a José Montiel. |
| Alonso Rocha, José Luis        |	10 | XX| XX | 12 | 7 | Se ha centrado en construir la parte del backend junto a Pedro Alonso Pontiga y Beatriz María. Ha implementado las operaciones CRUD de Key, Auth, Question, Census y parte de Votings, además de realizar pequeños arreglos mínimos. Finalmente, ha implementado junto Beatriz María las pruebas necesarias para cada uno de los endpoints de Census y Question. |
| Beltrán Álvarez, Beatriz María |	10 | XX| XX | 12 | 7 | En un inicio comenzó a trabajar en la API utilizada para conectar el frontend de la aplicación con el backend. Posteriormente, se ha centrado en trabajar en la parte del backend junto a José Luis Alonso Rocha y Pedro Alonso Pontiga. Ha implementado junto a José Luis Alonso Rocha las pruebas para cada uno de los endpoints de Census y Question. Respecto al despliegue, estuvo trabajando en desplegar la aplicación tanto en Heroku (junto a Pedro Alonso Pontiga y José Luis Alonso Rocha) como en Docker. Respecto a la redacción de documentos, se encargó de parte de la redacción de los documentos a entregar para la Wiki, así como de la creación de mockups que definieron el estilo a seguir en el diseño de la aplicación.  |
| Montiel Nieves, José           |	48 | [104](https://github.com/Full-Tortuga/decide-full-tortuga-admin/commits?author=JSnow11)| 67K |  21 | 20 | 1. Dirección y gestión del proyecto a nivel interno; 2. Diseño de la arquitectura del proyecto, especialmente del frontend y en colaboración con Pedro del backend; 3. Dirección, diseño, configuración y desarrollo del frontend (app react); 4. Participación en el backend, elaborando el controlador de dashboard, reorganizando imports y ayudando con los serializers; 5. Dirección de la integración del frontend con el backend, construcción de la aplicación y servir la app como un template de django; 6. Realización de tests de controlador y revisión y pequeñas correcciones en los tests de selenium; 7. Implementación de github workflows desde el inicio del proyecto para realizar comprobaciones sobre django y react; 8. Lanzamiento, versionado e integración con los cambios procedentes de otros grupos (mongo, ldap, vistas ...)  |
| Rabasco Ledesma, Fernando      |	10 | XX| XX | XX | 7 | XX |
| TOTAL                          |	10 | XX| XX | 51 | 51 | XX |

## Integración
Todos los cambios de otros grupos han sido integrados, tanto en el repo general como en el nuesto.

Sin embargo, hay ciertas "funcionalidades de integración" que podrían haber sido también incluidas si los grupos que las han desarrollado las hubieran comunicado. 

### Visualizer
- [decide-full-tortuga-visualizer (2)](https://github.com/Full-Tortuga/decide-full-tortuga-visualizacion): 

El grupo 2 se encargó del módulo de visualización, mejorando la interfaz de visualización de forma genérica. Estos cambios han sido integrados en nuestro proyecto y se han añadido enlaces directos desde las votaciones gestionadas en administración al modulo de visualización (y al de voto, booth).

Además, de forma inesperada el grupo de visualización realizó modificaciones de modelo en las votaciones añadiendo diferentes nuevos tipos de votaciones.

#### incidencia
Inposibilidad de añadir la gestión de los nuevos tipos de votaciones puesto que no han comunicado dichos cambios en ningún momento y se entendía que el ambito del incremento estaba limitado a la visualización de votaciones.

### Autenticación
- [decide-full-tortuga-3](https://github.com/Full-Tortuga/decide-full-tortuga-autenticacion): 

El grupo 3 decidió cambiar el método de registro y autenticación de usuarios. con un registro LDAP debido a la facilidad y seguridad de dicha implementación. Todo el código y funcionalidad añadida se ha incluido en nuestro repositorio.

#### incidencia
Repetición de funcionalidad con el grupo de autenticación. 

Su implementación no es integrable de forma directa con nuestro control de sesiones, debido a que hacemos uso del auth_token de django. Sin embargo ambas funcionalidades conviven y difieren en casos concretos. 

Nuestro login/logut es único para administración y hace uso de cookies para controlar la sesión mientras que el auth del modulo de autenticación es genérico. (más info aquí)

### Almacenamiento
- [decide-full-tortuga-4](https://github.com/Full-Tortuga/decide-full-tortuga-almacenamiento): 

El grupo 4 decidió cambiar la base de datos de Decide a MongoDB, por ello para lograr una mejor cohesión entre los trabajos decidimos integrar dicho cambio lo antes posible. Esto puede apreciarse en los ficheros de configuración, donde se especifica el uso de MongoDB, además de en el backend de la aplicación donde realizamos todo tipo de operaciones CRUD con la nueva base de datos MongoDB.

El principal peso de integración ha sido la adaptación a los nuevos errores que mongoDB ha ocasionado y la resolución de los mismos para asegurar un correcto funcionamiento de nuestra funcionalidad, despliegue y automatización de procesos. 

## Resumen ejecutivo
Nuestro trabajo se ha centrado en mejorar la parte de administración de votos del sistema de votación creado en Decide, hemos mejorado este sistema de la siguiente forma:

1. En primer lugar hemos rediseñado el panel de administración utilizando la tecnología de React, haciéndolo más agradable e intuitivo, cambiando así la ruta a seguir para registrar una votación o un usuario. 
2. También se ha implementado una API REST, donde se realizan las llamadas desde el frontend al backend para obtener, guardar, editar o eliminar los distintos objetos.
3. En el panel de administración se han habilitado las opciones de gestionar usuarios (crear, editar, eliminar, hacer staff, etc.) y votaciones simples (crear, editar, eliminar, comenzar, pausar y recuento de votos).
4. En el panel de administración se ha implementado un dashboard donde podremos visualizar el estado de las operaciones que hemos ido realizando como administrador, desde los usuarios creados, los que son administradores y los que no; hasta el estado de las votaciones (comenzadas, paradas y recontadas), esto mejoraría considerablemente a la anterior forma de visualizar estos datos.

Para llevar a cabo el seguimiento y control del proyecto se ha usado la herramienta Github donde en el tablero Kanban se definían las tareas y se podía seguir el flujo de trabajo de cada tarea en 5 estados distintos: Backlog, To do, In progress, Review y Done. Estas tareas deben tener asignadas unas etiquetas que se definieron al principio del proyecto, también deben tener asignados uno o varios miembros del grupo de proyecto que se encargarían de realizar dicha tarea. Para las tareas que se encontraban en Review se realizaba una Pull Request que era comprobada por uno o varios miembros del grupo y se mergeaba a la rama develop. Para el desarrollo del código se ha utilizado la herramienta de Visual Studio Code. 

Además, siguiendo la plantilla acordada para los commits, se acordaron diferentes tipo de commits que detallamos a continuación:

- fix: un commit del tipo fix parchea un bug en el código
- feat: un commmit del tipo feat introduce una nueva funcionalidad al código
- wip: un commit del tipo wip significa que está todavía en proceso, ya que puede ser parte de una tarea o arreglo más grande
- test: un commit del tipo tests introduce una nueva suite de tests o casos al código
- ci: un commit de tipo ci es para añadir configuraciones o funcionalidades integradas
- style: un commit de tipo style es para añadir estilos a alguna parte del frontend
- refactor: un commit de tipo refactor es para refactorización de código

Para la gestión de cambios o incidencias, dependiendo del tipo se manejaba de una forma u otra.

| Incidencia | Resolución |
| --- | --- |
| PR - Discrepancias con el código a mergear | Se realizará una review solicitando cambios pertinentes |
| BUG - Alguna funcionalidad no funciona como debería o no cumple sus criterios | Se creará una issue de BUG con el [template](https://github.com/Full-Tortuga/decide-full-tortuga-admin/issues/new?assignees=&labels=bug&template=bug_report.md&title=BUG%3A+) facilitado y se asignará al responsable de la tarea |

### Comunicaciones 
En cuanto a la comunicación del grupo, se han utilizado tres medios de comunicación: Whatsapp, Discord y las PR e issues de githu. 

En Whatsapp normalmente se acordaban las horas para las reuniones grupales y se avisaba de que se habían terminado funcionalidades o preguntar dudas.

En discord se realizan sesiones de pair-programming o revisiones y reuniones virtuales conjuntas.

En github se realizan code-reviews y se solicitan cambios o se notifican defectos en la implementacion de ciertas tareas.

## Descripción del sistema
En esta sección se describirá el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

### Diseño del sistema
#### Arquitectura
El nuevo subsistema esta compuesto por:
- API REST basada en django-rest-framework
    - uso de los modelos base de django
    - servicios REST: se cubre la funcionalidad base de decide mediante controladores REST
- React frontend
    - se comunica con el backend mediante http

#### Usabilidad
Se han desarrollado cinco pantallas o vistas por parte del equipo de trabajo. La primera vista, se corresponde con la página de logueo, donde si eres admin de la aplicación podrás loguearte, esta vista ha sido desarrollada mediante React y la librería de Mui. Esta vista es accesible desde el endpoint http://localhost:8000/administration. Esta vista también contiene los enlaces:

A partir de la primera vista, todas tienen una serie de componentes comunes, entre ellos la opción de desloguearse y un menú de navegabilidad entre las distintas opciones que se ofrecen al administrador, ambos realizados con React y junto con al librería de Mui.

La segunda vista, es la vista de "Home" donde una vez logueado accederemos y podremos ver un dashboard de las distintas opciones que luego podrá llevar a cabo el administrador (votaciones iniciadas, votaciones en progreso, votaciones recontadas, etc.). Esta vista ha sido desarrollada utilizando el framework de React junto con la librería de Mui.

La tercera vista, es la vista de error 404 a la cual podremos acceder si sucediese cualquier error de navegabilidad o similares. Ha sido desarrollada también con React y la librería de Mui.
 
Además la cuarta y la quinta vista comparten un componente similar, que es una barra de opciones en las que se reflejarán las distintas operaciones que se pueden realizar dependiendo del objeto que estemos tratando y de las condiciones del mismo.

La cuarta vista, es la vista de gestión de usuarios donde una vez logueados como administrador podremos acceder, aquí el admin podrá realizar todo tipo de operaciones CRUD con los usuarios, desde crear nuevos usuarios hasta editarlos, eliminarlos e incluso darle características especiales como poder ser staff  o activo en la aplicación. Esta vista ha sido desarrollada utilizando el framework de React junto con la librería de Mui.

La quinta y última vista, es la vista de gestión de votaciones donde una vez logueados como administrador podremos acceder, aquí el admin podrá realizar todo tipo de operaciones CRUD con las votaciones, desde crear nuevos votaciones hasta editarlos, eliminarlos e incluso iniciar, parar y empezar el conteo de una votación. Esta vista ha sido desarrollada utilizando el framework de React junto con la librería de Mui.

### Subsistemas
Se ha implementado un nuevo subsistema para la `administración` de decide. 

El nuevo subsistema `administración` incluye:
- la API Rest en `views.py` y `serializers.py`
- la aplicación React en la carpeta frontend
- tests de vistas y tests selenium

Además se observan las modifiaciones correspondientes al resto de grupos en los modulos:
- authentication
- almacenamiento
- visualizer

### Cambios en el proyecto

A continuación enumeraremos los cambios sustanciales efectuados en el proyecto

1. Implementación de un nuevo panel de administración: se ha diseñado y desarrollado un nuevo panel de administración utilizando react y la librería de componentes Mui, haciéndo el proceso de gestión de usuario y votaciones más agradable e intuitivo. 
- Rediseño de los procesos de gestión de una votación: se ha rediseñado el método de creación, edición y eliminación de una votación, haciéndolo más sencillo e intuitivo, ya que con un par de clicks desde la vista "Home" podríamos realizar la operación.
- Rediseño de los procesos de gestión de un usuario: se ha rediseñado el método de creación, edición y eliminación de un usuario, haciéndolo más sencillo e intuitivo, ya que con un par de clicks desde la vista "Home" podríamos realizar la operación.
- Implementación de un dashboard informativo: se ha diseñado e implementado un dashboard donde podremos visualizar el estado general de usuarios y votaciones. Se desde los usuarios activos, los que son administradores y los que no; y el estado de las votaciones (nuevas, en progreso y finalizadas).
- Bulk operations: Se han facilitado tablas con elementos seleccionables para poder ejecutar acciones sobre los usuarios y votaciones de forma conjunta.
2. Implementación de una API REST con django-rest-framework: para ofrecer servicio a la app react se ha implementado una API REST basada en controladores APIView. El frontend realiza las llamadas al backend para obtener, guardar, editar o eliminar usuarios y votaciones.
- Implementación de operaciones de creación compuestas: se ofrecen endpoints que facilitan operaciones complejas con una única petición, como por ejemplo, la creación de una votación. Esto mejora la eficiencia y velocidad de la aplicación.
- Se han adaptado las funcionalidades existentes a los requisitos de integración de la aplicación react.


## Visión global del proceso de desarrollo
En esta sección vamos a detallar el proceso de desarrollo seguido y las herramientas que se han utilizado a lo largo de dicho proceso. Se va a detallar las herramientas utilizadas y cuáles son sus ventajas en comparación con otras y luego se va a tratar el propio proceso de desarrollo, desde la concepción del cambio en el proyecto hasta su puesta en producción, finalmente se va a poner un ejemplo de un cambio concreto que se podría realizar en este módulo.

### Herramientas utilizadas en el desarrollo
La elección de las herramientas adecuadas es fundamental, ya que estas son el núcleo del proceso de desarrollo, el uso de unas u otras herramientas va a determinar qué protocolos se van a seguir para la gestión de cambios, así como para la gestión de incidencias y la gestión de código fuente.

Para el desarrollo de código se ha utilizado Visual Studio Code IDE (VS Code). La motivación para el uso de esta herramienta es que VS Code es uno de los entornos de desarrollo integrado más utilizado en la actualidad.

En nuestro caso el proyecto decide consta principalmente de código Python, para el backend y para la parte del frontend se utiliza principalmente JavaScript y TypeScript, y librerías de frontend como React junto a JSX que añade el lenguaje de marcado integrado en el código. Para el despliegue de la aplicación se han escrito ficheros en Dockerfile y en docker-compose.yml

VS Code proporciona una funcionalidad de autocompletado para cualquier extensión de fichero de manera instantánea, además mediante la instalación de extensiones gratuitas desde el market place podemos dotarnos de funcionalidades desarrolladas por la comunidad. VS Code viene con múltiples terminales integradas, lo que facilita la ejecución de comandos de manera paralela de manera sencilla. Por último y más importante, es gratuito.

La tecnología usada para la gestión de código fuente es Git.

Git es un sistema de control de versiones distribuido. Esto significa que un clon local del proyecto es un repositorio de control de versiones completo. Estos repositorios locales plenamente funcionales permiten trabajar sin conexión o de forma remota fácilmente. Los desarrolladores confirman su trabajo localmente y, a continuación, sincronizan su copia del repositorio con la copia en el servidor. Este paradigma es distinto del control de versiones centralizado, donde los clientes deben sincronizar el código con un servidor antes de crear nuevas versiones.

Para la gestión de incidencias y como repositorio central se ha utilizado la plataforma de GitHub. Github es un portal para gestionar las aplicaciones que utilizan el sistema Git. Además de permitirte mirar el código y descargarte las diferentes versiones de una aplicación, la plataforma también hace las veces de red social conectando desarrolladores con usuarios para que estos puedan colaborar mejorando la aplicación.

### Ciclo de vida del desarrollo
Como propuesta de cambio proponemos permitir que el administrador pueda visualizar cuanta gente ha realizado la votación sin tener que contar todos los votos que devuelve el tally por el mismo. Para implementar dicha funcionalidad se propone añadir una columna a la tabla de votaciones que cuando una votación reciba la orden de tally aparecerá en ella el número de votaciones realizadas. 

Una vez ejecutado el tally de la votación esta devolverá una lista con los votos emitidos por los votantes, la cual servirá para ver el número de votantes simplemente comprobando el tamaño de la lista de votos emitidos. Esto se calculará desde el fronted, el cual antes de mostrar la votación en sí realizará ese cálculo para alojarlo en la nueva columna creada.

Para llevar a cabo la implementación de dicha funcionalidad es indispensable contar con el proyecto Decide desarrollado por los grupos de trabajo y por consiguiente, las dependencias necesarias de este proyecto (mencionadas en la sección Entorno de trabajo), le proyecto de React, un editor de código (recomendamos VS Code) y las funcionalidades de Git.

Para empezar a desarrollar esta funcionalidad lo primero será crear una "Issue", lo podremos hacer desde GitHub con la opción Issues en el menú superior y posteriormente clickando en la opción "New issue", añadiendo el título y la descripción de la misma y el miembro del grupo al que asignaremos la tarea, además de adjuntarla a una Milestone del proyecto y finalmente añadirle las etiquetas correspondientes a la funcionalidad a desarrollar, junto con la prioridad que tendrá. Terminado lo anterior, se creará una rama a partir de la rama develop (según la estrategia de ramas definida por el equipo) y posteriormente se asociará la rama con la Issue creada anteriormente, tras esto ya se podrá comenzar con el desarrollo de la funcionalidad.

Una vez llevado a cabo los cambios para implementar la nueva funcionalidad descrita, procederemos a realizar la Pull Request para alojar los cambios en la rama develop, y que todos los integrantes del grupo puedan disfrutar de ella. Asignaremos a uno o varios miembros del grupo la review del nuevo cambio, y una vez realizada, se esperará a que los Actions implementados en el proyecto "den el visto bueno", y se procederá a mergear los cambios con la rama develop.

## Entorno de desarrollo
Para llevar a cabo este proyecto se ha utilizado el mismo entorno de desarrollo por todos los miembros del equipo, salvo por uno de ellos que uso Debian. En primer lugar se ha usado un Sistema Operativo Linux, Ubuntu en la versión 20.04 LTS o Debian 11, instalado bien en un disco duro externo o bien en una partición del disco de la máquina. Por otro lado, se ha utilizado VS Code en su versión 1.60 o superior para desarrollar el código. En cuanto al despliegue es importante tener instalado una distro de Linux y cumplir una serie de requisitos para que funcione el sistema al completo.

Los pasos a seguir para poder instalar el sistema son:

- En primer lugar se deberán instalar las dependencias iniciales que se adjuntaban en el video de la asignatura para ejecutar el proyecto sin problemas. 

- Además, se deberá instalar y tener activo un entorno virtual python.

`python3 -m venv nombreDirectorio`

`source python3EnvDec/bin/activate`

- Además se instalará el paquete wheel para que las diversas herramientas que se usan sean interoperables:

`pip install wheel`

- Además, se ha usado la base de datos MongoDB desarrollada por el grupo decide-full-tortuga-4 en el proyecto. Por lo tanto, será indispensable la instalación de esta base de datos siguiendo las instrucciones de la documentación oficial para el SO Ubuntu.

- Para instalar la base de datos de MongoDB hay que seguir el siguiente enlace que se encuentra en el README del proyecto: https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/.

- Clonaremos el repositorio remoto en nuestra máquina local con:

`git clone https://github.com/Full-Tortuga/decide-full-tortuga.git`

- Habrá que cambiar los ficheros de configuración local_settings.py y settings.py para el correcto funcionamiento del proyecto. Hay un ejemplo de local_settings.py llamado local_settings.example.py.

- Una vez realizado lo anterior, y encendida la base de datos, es necesario instalar las dependencias del proyecto que están en el fichero requirements.txt.

`pip install -r requirements.txt` 

- Para poder desplegar el sistema en local (opción utilizada durante el desarrollo), tenemos que seguir todos los pasos anteriores y, además, los siguientes pasos:

- Con la base de datos y el entorno virtual iniciados, realizamos las siguientes instrucciones:
`python ./manage.py makemigrations`

`python ./mange.py migrate`

`python ./manage.py runserver`

- Paralelamente se deberá acceder a la carpeta decide/administration e instalaremos Node mediante el siguiente comando:
`npm install`

- Una vez instalado se deberá arrancar mediante los siguiente comando:
`npm run build`
`npm start`

- Accedemos a la URL que hemos configurado en local_setting y settings y podremos acceder al sistema, concretamente para visualizar lo desarrollado por nuestro equipo, deberá acceder a la dirección `localhost:XXXX/administration`.

- También podemos desplegar el sistema mediante una imagen Docker, para ello dejaremos un documenta adjuntado para no saturar la Wiki.
## Ejercicio de propuesta de cambio
Se nos presenta el siguiente cambio:

“Una vez se registre una votación, quiero que la tabla de votaciones muestre una columna donde diga cuantos personas han votado”

Actualmente, cuando una votación es registrada, iniciada y votada en nuestro sistema la tabla de votaciones muestra únicamente XXXX.

Para la propuesta del cambio se debería crear una Issue con un título y la descripción correspondiente a la modificación.

Para ello nos dirigimos al menú superior de nuestro repositorio en www.github.com y clicamos en la opción “Issues”.

Ahora debemos pulsar el botón “New issue”. Este nos abre un formulario a rellenar con el título y la descripción.

En el menú de la derecha podremos asignar la issue a miembros del equipo, etiquetar laIissue según prioridad o tipo (bug, enchancement, backend, etc.), ligarla a nuestro proyecto y tras originarla en “Submit new issue”.

Una vez abierta la Issue, se trataría de cerrarla. Para ello, antes de todo, abrimos la terminal y nos situamos en la carpeta de nuestro proyecto (suponemos que lo tenemos correctamente funcionando en nuestro equipo local). Comprobaremos que estamos “al día” y que los cambios que realicemos se harán en la última versión existente del proyecto.

Tras esto, para no comprometer el funcionamiento de la rama principal, se creará una rama nueva en la que se harán todos los cambios oportunos y los commits que se consideren necesarios.

Con el comando git checkout -b cambio generaremos una nueva rama llamada “cambio” y al mismo tiempo estamos moviéndonos a esta (para enviar nuestra rama local al servidor, deberemos hacer git push origin task).

Para realizar el cambio, simeplemente tendremos que añadir una nueva columna a la tabla que se llamara "Conteo de votos", y cuando hagamos el tally de una votación, al devolvernos una lista con los votos emitidos por los votantes, simplemente tendremos que ver el tamaño de la lista y se pasará dicho dato a la columna creada anteriormente. 

Para subir los cambios realizaremos lo siguiente.

- Añadiremos los archivos modificados al commit con el comando `git add <file>`.

- Una vez añadidos los archivos que queremos en el commit, usaremos el comando `git commit -m “Mensaje del commit”` y ya solo quedaría hacer `git push` para que la rama en remoto esté actualizada.

Para que el cambio se encuentre en la rama develop se crea una Pull Request de la siguiente forma:

- En el menú superior de nuestro repositorio de Github, se encuentra “Pull requests”, ahí dentro podremos pulsar en “New pull request”.

- En esa ventana le daremos a “Create pull request” con la rama que nos interesa y asignar la review de tal manera que cuando se acepte la revisión se mergee la pull request y se cerrará su correspondiente issue automáticamente.

- Una vez creada, se ejecutarán las actions especificadas en el proyecto y si se ejecutan bien y un miembro del equipo la aprueba, el mergeo se desbloqueará.

## Conclusiones y trabajo futuro
- Durante la realización de este trabajo hemos aprendido a adaptarnos a un entorno de trabajo nuevo formando un proyecto grupal amplio subdividido en 4 equipos de 6 personas con un framework nuevo, Django. Debido a que nos encontramos en un trabajo grupal con más miembros, hemos aprendido a subdividirnos mejor las tareas y a mejorar la comunicación.

- Las mejoras para cursos siguientes son: implementar que se puedan realizar más tipos de votaciones (implementadas por el grupo decide-full-tortuga-X) como las binarias, las múltiples o las de preferencia.