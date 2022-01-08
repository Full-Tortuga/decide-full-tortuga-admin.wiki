# decide-full-tortuga-1
- Grupo: 3
- Curso escolar: 2021/2022
- Asignatura: Evolución y gestión de la configuración

# Miembros del equipo 

| Miembro |	Implicación |
| --- | --- |
|  Alonso Martín, Fernando       |	10 |
| Alonso Pontiga, Pedro          |	10 |
| Alonso Rocha, José Luis        |	10 |
| Beltrán Álvarez, Beatriz María |	10 |
| Montiel Nieves, José           |	10 |
| Rabasco Ledesma, Fernando      |	10 |

# Enlaces de interés:
- [Repositorio general](https://github.com/Full-Tortuga/decide-full-tortuga)
- [Repositorio decide-full-tortuga-1](https://github.com/Full-Tortuga/decide-full-tortuga-admin)
- [Acta fundacional](https://github.com/Full-Tortuga/decide-full-tortuga-admin/wiki/Acta-Fundacional)
- [Diario del equipo](https://github.com/Full-Tortuga/decide-full-tortuga-admin/wiki/Diario-del-equipo)

# Apartados del documento
## Indicadores del proyecto
| Miembro |	Horas |		Commits | 	Loc | 	Issues | 	Incremento |
| --- | --- |--- |--- |--- |--- |
|  Alonso Martín, Fernando       |	10 | XX| XX | XX | XX |
| Alonso Pontiga, Pedro          |	10 | XX| XX | XX | XX |
| Alonso Rocha, José Luis        |	10 | XX| XX | XX | XX |
| Beltrán Álvarez, Beatriz María |	10 | XX| XX | XX | XX |
| Montiel Nieves, José           |	10 | XX| XX | XX | XX |
| Rabasco Ledesma, Fernando      |	10 | XX| XX | XX | XX |
| TOTAL                          |	10 | XX| XX | XX | XX |

## Integración con otros equipos 
- [decide-full-tortuga-2](): --
- [decide-full-tortuga-3](): --
- [decide-full-tortuga-4](https://github.com/Full-Tortuga/decide-full-tortuga-almacenamiento): el grupo 4 decidió cambiar la base de datos de Decide a MongoDB, por ello para lograr una mejor cohesión entre los trabajos decidimos integrar dicho cambio, esto se puede encontrar en los ficheros principales de nuestro repositorio donde vemos que hemos incluido MongoDB, además de en el backend de la aplicación donde realizamos todo tipo de operaciones CRUD con la nueva base de datos MongoDB.

## Resumen ejecutivo
Nuestro trabajo se ha centrado en mejorar la parte de administración de votos del sistema de votación creado en Decide, hemos mejorado este sistema de la siguiente forma:

    1. En primer lugar hemos rediseñado el panel de administración utilizando la tecnología de React, haciéndolo más agradable e intuitivo, cambiando así el XXX para registrar una votación. 
    2. También se ha implementado una API REST, donde se realizan las llamadas desde el frontend al backend para obtener, guardar, editar o eliminar los distintos objetos.
    3. En el panel de administración se han habilitado las opciones de gestionar usuarios (crear, editar, eliminar, hacer staff, etc.) y votaciones simples (crear, editar, eliminar, comenzar, pausar y recuento de votos).

Para llevar a cabo el seguimiento y control del proyecto se ha usado la herramienta Github donde en el tablero Kanban se definían las tareas y se podía seguir el flujo de trabajo de cada tarea en 5 estados distintos: Backlog, To do, In progress, Review y Done. Estas tareas deben tener asignadas unas etiquetas que se definieron al principio del proyecto, también deben tener asignados uno o varios miembros del grupo de proyecto que se encargarían de realizar dicha tarea. Para las tareas que se encontraban en Review se realizaba una Pull Request que era comprobada por uno o varios miembros del grupo y se mergeaba a la rama develop. Para el desarrollo del código se ha utilizado la herramienta de Visual Studio Code. 

Además, siguiendo la plantilla acordada para los commits, se acordaron diferentes tipo de commits que detallamos a continuación:

- fix: un commit del tipo fix parchea un bug en el código
- feat: un commmit del tipo feat introduce una nueva funcionalidad al código
- wip: un commit del tipo wip significa que está todavia en proceso, ya que puede ser parte de una tarea o arreglo más grande
- test: un commit del tipo tests introduce una nueava suite de tests o casos al código
- ci: un commit de tipo ci es para añadir configuraciones o funcionalidades intregadas
- style: un commit de tipo style es para añadir estilos a alguna parte del frontend
- refactor: un commit de tipo refactor es para refactorización de código

Para la gestión de cambios o incidencias, dependiendo del tipo se manejaba de una forma u otra.

| Incidencia | Resolución |
| --- | --- |
| PR - Discrepancias con el código a mergear | Se realizará una review solicitando cambios pertinentes |
| BUG - Alguna funcionalidad no funciona como debería o no cumple sus criterios | Se creará una issue de BUG con el [template](https://github.com/Full-Tortuga/decide-full-tortuga-admin/issues/new?assignees=&labels=bug&template=bug_report.md&title=BUG%3A+) facilitado y se asignará al responsable de la tarea |

En cuanto a la comunicación del grupo, se han utilizado dos medios de comunicación: Whatsapp y Discord. En Whatsapp normalmente se acordaban las horas para las reuniones grupales y se avisaba de que se habían terminado funcionalidades o preguntar dudas. En Discord se revisaban las Pull Request, se realizaban documentos y se realizaban las reuniones.

## Descripción del sistema
## Visión global del proceso de desarrollo
## Entorno de desarrollo
Para llevar a cabo este proyecto se ha utilizado el mismo entorno de desarrollo por todos los miembros del equipo, salvo por uno de ellos que uso Debian. En primer lugar se ha usado un Sistema Operativo Linux, Ubuntu en la versión 20.04 LTS o Debian 11, instalado bien en un disco duro externo o bien en una partición del disco de la máquina. Por otro lado, se ha utilizado VS Code en su versión 1.60 o superior para desarrollar el código. En cuanto al despliegue es importante tener instalado una distro de Linux y cumplir una serie de requisitos para que funcione el sistema al completo.

Los pasos a seguir apra poder instalar el sistema son:

1. En primer lugar se deberán instalar las dependencias necesarias para ejecutar el proyecto sin problemas. Esto se hará con el comando:

`sudo apt-get install build-essential python3-dev python2.7-dev libldap2-dev libsasl2-dev tox lcov valgrind chromium-browser chromium-chromedriver`

Además, se deberá instalar y tener activo un entorno virtual python.

`python3 -m venv nombreDirectorio`

`source python3EnvDec/bin/activate`

Además se instalará el paquete wheel para que las diversas herramientas que se usan sean interoperables:

`pip install wheel`

Además, se ha usado la base de datos MongoDB desarrollada por el grupo decide-full-tortuga-4 en el proyecto. Por lo tanto, será indispensable la instalación de esta base de datos siguiendo las instrucciones de la documentación oficial para el SO Ubuntu.

Clonaremos el repositorio remoto en nuestra máquina local con:

`git clone https://github.com/Full-Tortuga/decide-full-tortuga.git`

Habrá que cambiar los ficheros de configuración local_settings.py y settings.py para el correcto funcionamiento del proyecto. Hay un ejemplo de local_settings.py llamado local_settings.example.py.

Una vez realizado lo anterior, y encendida la base de datos, es necesario instalar las dependencias del proyecto que están en el fichero requirements.txt.

`pip install -r requirements.txt` 

***
Para poder desplegar el sistema en local (opción utilizada durante el desarrollo), tenemos que seguir todos los pasos anteriores y, además, los siguientes pasos:
***

- Con la base de datos y el entorno virtual iniciados, realizamos las siguientes instrucciones:
`python ./manage.py makemigrations`

`python ./mange.py migrate`

`python ./manage.py runserver`

- Paralelamente se deberá acceder a la carpeta decide/administration e instalaremos Node mediante el siguiente comando:
`npm install`

- Una vez instalado se deberá arrancar mediante los siguiente comando:
`npm run build`
`npm start`

Accedemos a la URL que hemos configurado en local_setting y settings y podremos acceder al sistema, concretamente para visualizar lo desarrollado por nuestro equipo, deberá acceder a la dirección `localhost:XXXX/administration`.

También podemos desplegar el sistema mediante una imagen Docker, para ello dejaremos un documenta adjuntado para no saturar la Wiki.
## Ejercicio de propuesta de cambio
Se nos presenta el siguiente cambio:

“Una vez se registre una votación, quiero que la tabla de votaciones muestre una columna donde diga cuantos personas han votado”

Actualmente, cuando una votación es registrada, iniciada y votada en nuestro sistema la tabla de votaciones muestra únicamente XXXX.

Para la propuesta del cambio se debería crear una issue con un título y la descripción correspondiente a la modificación.

Para ello nos dirigimos al menú superior de nuestro repositorio en www.github.com y clicamos en la opción “Issues”.

Ahora debemos pulsar el botón “New issue”. Este nos abre un formulario a rellenar con el título y la descripción.

En el menú de la derecha podremos asignar la issue a miembros del equipo, etiquetar la issue según prioridad o tipo (bug, feat, document, etc.), ligarla a nuestro proyecto y tras originarla en “Submit new issue”.

Una vez abierta la issue, se trataría de cerrarla. Para ello, antes de todo, abrimos la terminal y nos situamos en la carpeta de nuestro proyecto (suponemos que lo tenemos correctamente funcionando en nuestro equipo local). Comprobaremos que estamos “al día” y que los cambios que realicemos se harán en la última versión existente del proyecto.

Tras esto, para no comprometer el funcionamiento de la rama principal, se creará una rama nueva en la que se harán todos los cambios oportunos y los commits que se consideren necesarios.


Con el comando git checkout -b cambio generaremos una nueva rama llamada “cambio” y al mismo tiempo estamos moviéndonos a esta (para enviar nuestra rama local al servidor, deberemos hacer git push origin task).

Una vez en la rama, generaremos todos los cambios pertinentes y cuando queramos subirlos a la rama en remoto tendremos que hacer lo siguiente.

2.1. Tras hacer los cambios, los comprobamos git status esto nos dirá los archivos modificados, nuevos y borrados.

2.2. Podremos añadir archivos al commit con git add <file> o descartar los cambios realizados en el directorio de trabajo con git restore <file>.

2.3. Una vez que hayamos añadido todos los archivos que queremos en el commit, escribimos git commit -m “Mensaje del commit” y ya solo quedaría hacer git push para que la rama en remoto esté actualizada.

Cuando se crea terminada la tarea se procederá a mergear la rama master en la creada para resolver posibles conflictos entre ellas antes de hacer la pull request.

3.1. La rama master ha podido seguir actualizándose mientras se realizaba la tarea, por lo que tendremos que repetir los pasos ya mencionados (git checkout master → git pull).

3.2. Una vez actualizada volveremos a nuestra rama (git checkout task) y efectuaremos el merge con git merge master.

3.3. Esta última operación puede dar lugar a conflictos como ya se ha dicho, si eso sucede, la operación se abortará y se le dirá que debe resolverlos.

 3.3.1. Si hay conflictos, podemos resolverlos en nuestro entorno de desarrollo como podría ser VS Code. Al abrir el proyecto, nos mostrará los archivos con conflictos y nos dará la opción de conservar los cambios de nuestra rama, los de master o una combinación de ambos.

 3.3.2. Tras resolver los conflictos se tendrá que hacer de nuevo un commit con los nuevos cambios y un push de la misma forma que se explicó anteriormente.
3.4. Si no hubiera conflictos simplemente se haría git push tras el merge.

Ya tenemos nuestra rama actualizada con los cambios de master, ¿cómo hacemos ahora para que esté en la rama principal y todo el mundo tenga acceso al cambio propuesto?

Para ello se crea una pull request de la siguiente forma:

En el menú superior de nuestro repositorio de Github, a la derecha de “Issues”, se encuentra “Pull requests”, ahí dentro podremos pulsar en “New pull request”.

En esa ventana le daremos a “Create pull request” con la rama que nos interesa y podremos rellenar datos como los anteriores mencionados en la creación de la issue y asignar la tarea de tal manera que cuando se mergee la pull request, se cerrará su correspondiente issue automáticamente.

Una vez creada, se ejecutarán las actions especificadas en el proyecto y si se ejecutan bien y un miembro del equipo la aprueba, el mergeo se desbloqueará.

Puede darse el caso de que antes de mergearse, algún miembro del equipo pida que se realicen más cambios en la rama o bien que no pase los checks de las actions. En esos casos se deberán solucionar los asuntos en la rama de nuevo y volver a repetir el proceso de mergeo.
## Conclusiones y trabajo futuro
- Durante la realización de este trabajo hemos aprendido a adaptarnos a un entorno de trabajo nuevo formando un proyecto grupal amplio subdividido en 4 equipos de 6 personas con un framework nuevo, Django. Debido a que nos encontramos en un trabajo grupal con más miembros, hemos aprendido a subdividirnos mejor las tareas y a mejorar la comunicación.

- Las mejoras para cursos siguientes son: implementar que se puedan realizar más tipos de votaciones (implementadas por el grupo decide-full-tortuga-X) como las binarias, las múltiples o las de preferencia.