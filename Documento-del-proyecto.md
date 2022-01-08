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
| PR - Discrepacias con el código a mergear | Se realizará una review solicitando cambios pertinentes |
| BUG - Alguna funcionalidad no funciona como debería o no cumple sus criterios | Se creará un issue de BUG con el [template](https://github.com/Full-Tortuga/decide-full-tortuga-admin/issues/new?assignees=&labels=bug&template=bug_report.md&title=BUG%3A+) facilitado y se asignará al responsable de la tarea |

En cuanto a la comunicación del grupo, se han utilizado dos medios de comunicación: Whatsapp y Discord. En Whatsapp normalmente se acordaban las horas para las reuniones grupales y se avisaba de que se habían terminado funcionalidades o preguntar dudas. En Discord se revisaban las Pull Request, se realizaban documentos y se realizaban las reuniones.

## Resumen ejecutivo