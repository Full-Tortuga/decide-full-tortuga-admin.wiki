# decide-full-tortuga-1
- Grupo Teórico: 3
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
| Miembro |	Horas |		Commits | 	[LoC](https://github.com/Full-Tortuga/decide-full-tortuga-admin/graphs/contributors?from=2021-09-17&to=2022-01-10&type=a) | 	Tests | Issues | Incremento |
| --- | --- |--- |--- |--- |--- | --- |
| Alonso Martín, Fernando        |	79 | 17 | 500 aprox. | 6 | 11 | Ha implementado junto con sus compañeros José Montiel y Fernando Rabasco, el frontend de las vistas de Usuarios y Votaciones, además junto con Fernando Rabasco y Beatriz Beltrán se han encargado de la redacción de los documentos a entregar (Wiki). También ha realizado tests de Selenium para los Usuarios y las Votaciones de la aplicación |
| Alonso Pontiga, Pedro          |	102 | [73](https://github.com/Full-Tortuga/decide-full-tortuga-admin/commits?author=pedalopon) | 70K | 8 | [16](https://github.com/Full-Tortuga/decide-full-tortuga-admin/issues?q=assignee%3Apedalopon+)| Ha trabajado mayormente en el backend implementando permisions para los endpoints, las operaciones CRUD de los endpoints de user, login y logout y ayudando a la completitud y mejora de los demás endpoints. Además ha implementado junto a sus compañeros de backend José Luis y Beatriz María el endpoint de votacion. También ha implementado hooks de git para facilitar el uso de plantillas de commit y ha configurado el despliegue en heroku de forma dual a traves de workflows de github teniéndose desplegados por un lado la rama develop y por otro la rama main. Por ultimo tambien ha realizado los tets de la api de auth y además los test de la api de voting junto a José Montiel. |
| Alonso Rocha, José Luis        |	83 | 25| 650 aprox. | 12 | 7 | Se ha centrado en construir la parte del backend junto a Pedro Alonso Pontiga y Beatriz María. Ha implementado las operaciones CRUD de Key, Auth, Question, Census y parte de Votings, además de realizar pequeños arreglos mínimos. Finalmente, ha implementado junto Beatriz María las pruebas necesarias para cada uno de los endpoints de Census y Question.  Respecto al despliegue, se estuvo trabajando junto a Pedro Alonso y Beatriz María en Heroku. |
| Beltrán Álvarez, Beatriz María |	76 | 12| 300 aprox | 12 | 7 | En un inicio comenzó a trabajar en la API utilizada para conectar el frontend de la aplicación con el backend. Posteriormente, se ha centrado en trabajar en la parte del backend junto a José Luis Alonso Rocha y Pedro Alonso Pontiga. Ha implementado junto a José Luis Alonso Rocha las pruebas para cada uno de los endpoints de Census y Question. Respecto al despliegue, estuvo trabajando en desplegar la aplicación tanto en Heroku (junto a Pedro Alonso Pontiga y José Luis Alonso Rocha) como en Docker. Respecto a la redacción de documentos, se encargó de parte de la redacción de los documentos a entregar para la Wiki, así como de la creación de mockups que definieron el estilo a seguir en el diseño de la aplicación.  |
| Montiel Nieves, José           |	115 | [106](https://github.com/Full-Tortuga/decide-full-tortuga-admin/commits?author=JSnow11)| 70K |  21 | [22](https://github.com/Full-Tortuga/decide-full-tortuga-admin/issues?q=assignee%3AJSnow11+) | 1. Dirección y gestión del proyecto a nivel interno; 2. Diseño de la arquitectura del proyecto, especialmente del frontend y en colaboración con Pedro del backend; 3. Dirección, diseño, configuración y desarrollo del frontend (app react); 4. Participación en el backend, elaborando el controlador de dashboard, reorganizando imports y ayudando con los serializers; 5. Dirección de la integración del frontend con el backend, construcción de la aplicación y servir la app como un template de django; 6. Realización de tests de controlador y revisión y pequeñas correcciones en los tests de selenium; 7. Implementación de github workflows desde el inicio del proyecto para realizar comprobaciones sobre django y react; 8. Lanzamiento, versionado e integración con los cambios procedentes de otros grupos (mongo, ldap, vistas ...)  |
| Rabasco Ledesma, Fernando      |	81 | 24| 600 aprox. | 6 | 7 | Ha estado centrado en la parte de frontend, comenzando con los API Utils, usado en la conexión entre el backend y el frontend. Las vistas de Usuarios y Votaciones han sido creadas junto a los compañeros José Montiel y Fernando Alonso. También se ha desarrollado los documentos del proyecto, definidos en la wiki, junto a los compañeros Fernando Alonso y Beatriz Beltrán. Finalmente también se ha realizado los tests automáticos de frontend mediante Selenium, comprobando las funcionalidades añadidas con React. |
| TOTAL                          |	536 | 257| 142K | 51 | 51 | XX |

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

En el trabajo del equipo se destaca:
- Desarrollo de la API Rest
    - Controladores para servir los recursos de decide mediante REST
    - Serializers para parsear los datos a json y de json a objetos
    - Validación en los serializers
- Desarrollo del frontend
    - Api calls
    - Componentes de React custom
    - Utilización de componentes de libreria
    - Enrutado dinamico
    - Elaboración de tipos para los objetos json tratados
    - Formularios de user y voting
- Integración
    - Integración entre django y react sirviendo el build de react como un django template
    - Adaptación a cambios entrantes
    - Corrección de errores asociados en configuraciones
- Automatización CI/CD
    - Despliegue automatico a Heroku de Develop y Main
    - Comprobación de la construcción y el linting de la app react
    - Comprobación del correcto funcionamiento de django y ejecución de tests
    - Reportes de Codacy
- Testing
    - Elaboración de tests unitarios de vistas
    - Elaboración de tests selenium

## Descripción del sistema
En esta sección se describirá el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

### Diseño del sistema
#### Arquitectura
El nuevo subsistema esta compuesto por:
- Mongo DB (Djongo)
   - Base de datos no relacional integrada con django
- Modelos de decide
   - Voting
   - User
   - Question
   - Census
   - ...
- API REST basada en django-rest-framework
    - uso de los modelos base de django
    - servicios REST: se cubre la funcionalidad base de decide mediante controladores REST
- React frontend
    - se comunica con el backend mediante http
    - debe ser construido para que django pueda servirlo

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

El nuevo subsistema `administration` incluye:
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

#### Comunicaciones 
En cuanto a la comunicación del grupo, se han utilizado tres medios de comunicación: Whatsapp, Discord y las PR e issues de github. 

En Whatsapp normalmente se acordaban las horas para las reuniones grupales y se avisaba de que se habían terminado funcionalidades o preguntar dudas.

En discord se realizan sesiones de pair-programming o revisiones y reuniones virtuales conjuntas. Además en Discord hemos creado un canal para GitHub, donde se ha conseguido integrar un bot que cada vez que se realizaba un cambio en el repositorio remoto (commits, pull request, push, los checks de las workflow, movimientos de las incidencias en el tablero KanBan, asignación de incidecias, etc.) 

En github se realizan code-reviews y se solicitan cambios o se notifican defectos en la implementacion de ciertas tareas.

#### Desarrollo
La elección de las herramientas adecuadas es fundamental, ya que estas son el núcleo del proceso de desarrollo, el uso de unas u otras herramientas va a determinar qué protocolos se van a seguir para la gestión de cambios, así como para la gestión de incidencias y la gestión de código fuente.

Para el desarrollo de código en el frontend se ha utilizado Visual Studio Code IDE (VS Code). La motivación para el uso de esta herramienta es que VS Code es uno de los entornos de desarrollo integrado más utilizado en la actualidad y versátil permitiendo escribir tanto código python como código javascript.

Ademas también para el desarrollo de código python en el backend se ha utilizado el ide de python, pycharm. Su uso se encuentra justificado por la multitud de herramientas que cuenta para el desarrollo de código python, debug intuitivo, asistente inteligente etc.

En nuestro caso el proyecto decide consta principalmente de código Python, para el backend y para la parte del frontend se utiliza principalmente JavaScript y TypeScript, y librerías de frontend como React junto a JSX que añade el lenguaje de marcado integrado en el código.

VS Code proporciona una funcionalidad de autocompletado para cualquier extensión de fichero de manera instantánea, además mediante la instalación de extensiones gratuitas desde el market place podemos dotarnos de funcionalidades desarrolladas por la comunidad. VS Code viene con múltiples terminales integradas, lo que facilita la ejecución de comandos de manera paralela de manera sencilla. Por último y más importante, es gratuito. Además se ha hecho uso de numerosas extensiones para facilitar el flujo de desarrollo.

#### Gestión del código
En primer lugar, para la estrategia de gestión de ramas, se ha seguido GitFlow. Se ha seguido una nomenclatura específica para nombrar a las ramas, dependiendo de la incidencia con la que esté relacionada. 

> tipoRama/#nºincidencia-nombre-rama

Se ha establecido una plantilla para realizar los Commits:

> #nºincidencia – tipoCommit : descripción del commit <cuerpo del commit>

Hay multitud de tipos de commit para definir específicamente en qué se ha trabajado: feat, wip, fix, ci, refactor…
Al acabar de realizar el trabajo en una rama, cada miembro crea una pull request para mergear los cambios con la rama “develop” (siguiendo el flujo de GitFlow). 

En dicha pull request se solicita la revisión de los cambios por otro miembro del trabajo. Tras obtener la aprobación, se mergeará la pull request.

Finalmente, cuando se considere necesario, se realizará una release pasando todos los cambios de cada incremento de la rama develop a main.

### Ciclo de vida del desarrollo
#### Desarrollo de funcionalidad
Para empezar a desarrollar esta funcionalidad lo primero será crear una "Issue", lo podremos hacer desde GitHub con la opción Issues en el menú superior y posteriormente clickando en la opción "New issue",en el que nos aparecerán las diferentes plantillas predeterminadas según el tipo de issue que son Bug Report, Document y Task. Tras ello siguiendo la plantilla, añadiéremos el título, la descripción de la issue y el miembro del grupo al que asignaremos la tarea(opcional), además de adjuntarla a una Milestone del proyecto y finalmente añadirle las etiquetas correspondientes a la funcionalidad a desarrollar, junto con la prioridad que tendrá. 

Ademas estas tareas serán gestionadas en nuestro tablero kamban de github donde al principio las tareas creadas que no estén asignadas a nadie se encontraran en el backlog y tras ser asignadas pasaran a la columna toDo. Cuando se inicie el desarrollo se deberá cambiar la tarea en el tablero a la columna inProgress y crear una rama a partir de develop para el desarrollo de la nueva funcionalidad siguiendo la nomenclatura feature/#{idIssue}-descripción permitiéndonos así a través del numero de issue mantener un seguimiento de la tarea a realizar.

Una vez finalizado los cambios de la nueva funcionalidad descrita, pasaríamos la issue en el tablero kamban a la columna InReview y realizaramiamos una pull request a la rama develop. Esta pull request debera ser aprobada por un tercero que revise los cambios para ser mergueada ademas deberá pasar los checks de los worflows Djiango y React asegurando que el nuevo código desarrollado compila.

Para finalizar tras aceptarse la pull request los cambios se mergearian a develop y la tarea se encontraría finalizada pasando a la columna Done en el tablero y cerrando la issue posteriormente.
#### Incidencias
En el caso de que un miembro del equipo detecte un bug en la aplicación se creara una issue siguiendo la plantilla de incidencias y se seguirá lo descrito a continuación según el tipo de incidencia:

| Incidencia | Resolución |
| --- | --- |
| PR - Discrepancias con el código a mergear | Se realizará una review solicitando cambios pertinentes |
| BUG - Alguna funcionalidad no funciona como debería o no cumple sus criterios | Se creará una issue de BUG con el [template](https://github.com/Full-Tortuga/decide-full-tortuga-admin/issues/new?assignees=&labels=bug&template=bug_report.md&title=BUG%3A+) facilitado y se asignará al responsable de la tarea |

## Entorno de desarrollo

### Sistemas operativos
Principalmente se ha hecho uso de linux (Debian y Ubuntu) o WSL.

### IDE
Se ha utilizado VS Code en su versión 1.60 o superior para desarrollar el código. 
Para el backend se ha utilizado la IDE PyCharm Profesional Edition

## Peticiones REST
Para llevar a cabo peticiones REST se ha usado Insomnia que nos ha permitido testear las llamadas de la API del módulo de administración

## Gestión de código
Para llevar a cabo la gestión del código hemos utilizado la herramienta Git. Para Git se ha desarrollado un Git Hook, que nos ha proporcionado una forma interactiva de generar mensajes de commits permitiendo que al usar el comando git commit nos pregunte por la ID de la tarea, nos pida seleccionar el tipo de tarea y nos pida un breve descripción, con toda esta información genera un mensaje de commit que sigue el estandar de commits definido en el repositorio.

[Enlace a la carpeta del Git Hook](https://github.com/Full-Tortuga/decide-full-tortuga-admin/tree/main/hooks)

Para la gestión de repositorio también se ha usado aplicaciones interactivas de Git, como GitHub Desktop o Git Kraken.

### Instalación
Los pasos a seguir para poder instalar el sistema quedan indicados en el `Readme.md`.

Se deben seguir los procesos de instalación de todas las nuevas funcionalidades implementadas por los distintos grupos.
- Setup inicial de decide (ya existente)
- Configuración de MongoDB
- Configuración de LDAP
- Construcción y uso del nuevo panel de administración

#### Panel de administración
Para instalar y hacer uso del panel de administración:

- `cd /decide/administration/frontend`
- `npm install && npm run build`
- abrir `http://localhost:8000/administration` en el navegador
- hacer login con un superusuario

#### Servidor de desarrollo de react
Para el desarrollo de la aplicación react se puede hacer uso del modulo de construcción en caliente HMR:

- `cd /decide/administration/frontend`
- `npm install && npm run start`

Los cambios podrán visualizarse en vivo lo que facilitará el desarrollo.

## Ejercicio de propuesta de cambio
Se nos presenta el siguiente cambio:

> “Una vez se registre una votación, quiero que la tabla de votaciones muestre una columna donde diga cuantos personas han votado en total”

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

- Las mejoras para cursos siguientes son:
  - implementar que se puedan realizar más tipos de votaciones (implementadas por el grupo decide-full-tortuga-X) como las binarias, las múltiples o las de preferencia.
  - mejorar el dashboard ofreciendo mas estadísticas e información útil.