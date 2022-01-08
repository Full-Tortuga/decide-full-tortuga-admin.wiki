# Workflow

## Issue templates
- [tarea](https://github.com/Full-Tortuga/decide-full-tortuga-admin/issues/new?assignees=&labels=bug&template=bug_report.md&title=BUG%3A+)
- [bug](https://github.com/Full-Tortuga/decide-full-tortuga-admin/issues/new?assignees=&labels=bug&template=bug_report.md&title=BUG%3A+)
- [doc](https://github.com/Full-Tortuga/decide-full-tortuga-admin/issues/new?assignees=&labels=documentation&template=document.md&title=DOC%3A+)

## Commit standard
```md
#task - <type>: <description>

[optional body]

[optional footer(s)]
```

### Type
- fix: a commit of the type fix patches a bug in your codebase
- feat: a commit of the type feat introduces a new feature to the codebase
- wip: a commit of the type wip is still in progress, which means that is a part of a bigger fix or feat
- test: a commit of type test introduces a new test suite o test case to the codebase
- ci: a commit of type ci is adding configuration or integration functionality
- style: a commit of type style is adding styles to some part of the frontend
- refactor: a commit of type refactor is refactoring code

## Kanban
 Se usara Kanban para la gestión de los sprints, se dividirá en 5 columnas:
- Backlog: Tareas sin milestone asignadas, sin realizar 
- ToDo: Tareas asignadas a la milestone en curso y normalmente a un desarrolador
- InProgress: Tareas en progreso de ser finalizadas por un desarrollador
- Review: Tareas finalizadas esperando a ser validadas por otro desarrollador mediante peer review (deben incluir un comentario con una guía para testear y los criterios de aceptación)
- Done: Tareas finalizadas, revisidas y mergueadas a develop.

## Branching strategy

![gitflow](https://wac-cdn.atlassian.com/dam/jcr:cc0b526e-adb7-4d45-874e-9bcea9898b4a/04%20Hotfix%20branches.svg?cdnVersion=62)

# Resolución de incidencias
Todos los conflictos serán tratados democráticamente y se expondrán y debatirán entre todos los miembros del equipo.
A la hora de presentar un conflicto se definirán:
- afectado
- problema
- posible responsable del problema

## Conflictos
| Conflicto | Resolución |
| --- | --- |
| grupo - falta de implicación - integrante x | conversación amistosa, si persiste se votará democrática-mente cuanto debe bajar su factor de implicación |
| grupo - discusiones personales | reunión de mediación por parte de un tercero, si el problema persiste y afecta al correcto desarrollo del proyecto se comunicara al coordinador|
| grupo - discrepancias sobre resoluciones | se reunirán los miembros del grupo para exponer y votar por mayoría la mejor solución |

## Incidencias de desarrollo
| Incidencia | Resolución |
| --- | --- |
| PR - Discrepacias con el código a mergear | se realizará una review solicitando cambios pertinentes |
| BUG - Alguna funcionalidad no funciona como debería o no cumple sus criterios | se creará un issue de BUG con el [teamplate](https://github.com/Full-Tortuga/decide-full-tortuga-admin/issues/new?assignees=&labels=bug&template=bug_report.md&title=BUG%3A+) facilitado y se asignará al responsable de la tarea |
