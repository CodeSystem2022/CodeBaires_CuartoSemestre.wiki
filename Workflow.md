<h2>Metodología de trabajo</h2>

Utilizamos la metodología de trabajo mixta entre Scrum y Kanban, nos manejaremos con un tablero de trabajo que tendrá distintas columnas por estado.
Trabajaremos con Milestones en los que se cargarán los distintos issues.

👉 No tenemos Dailys pero si una charla durante el día en el grupo de Whatsapp para saber en qué estado está el issue asignado, si hay algún bloqueante y qué actividades tomará cada uno durante el día.

👉 Solemos tener una Weekly (una reunión semanal) en la que nos ponemos de acuerdo en cómo vamos a organizarnos durante la semana y quién va a ser el Scrum Master designado para el siguiente Sprint. Nuestra idea fue que el Sprint (Milestone) dure una semana para que cada integrante del grupo pueda participar del rol de Scrum Master.

👉 Nos manejamos con un tablero de trabajo que tendrá distintas columnas por estado. Las columnas tendrán los siguientes estados:

--------

📚 BACKLOG: Todas las tareas pendientes de refinamiento (aquellas tareas que aún no están asignadas para el Sprint)

❗ TO DO: Todas las tareas que se realizarán en el Sprint activo

⏩ IN PROGRESS: Aquellas tareas que se están realizando por cada uno de los integrantes del grupo en el correspondiente Sprint

🛑 BLOCKED: Aquellas tareas que están bloqueadas

👍 DONE: Las tareas finalizadas

--------

👉 A cada Sprint se le asigna un Milestone. Dentro de la descripción del mismo se encuentra la fecha que abarca, el nombre de Scrum Master asignado, la cantidad de issues y el progreso. 

👉 Creamos los issues:
- Asignamos un título al issue (se compone del nombre del lenguaje, el número de lección y el nombre de la parte de la lección a realizar)
- Le agregamos las labels (etiquetas) con el nombre del lenguaje y la materia a la que corresponde. Esto hace que sea más fácil identificarlo
- Le asignamos el Milestone correspondiente. 
- Le asignamos el repositorio en el que vamos a subir nuestro código
- Le definimos el status, el primer status cuando se crea será "Backlog"
- En asignee le asignamos a la persona encargada de resolverlo.
- El issue nos muestra el nombre del integrante del equipo que lo generó (En nuestro caso quien genera y asigna los issues es el Scrum Master designado).
- Cuando comienza el Sprint el Scrum Master pasa los issues al status “To Do”


<h2>Workflow</h2>

👉 Como equipo decidimos trabajar con una rama para cada issue. Es decir que cada developer asignado a un issue debe crear una rama partiendo de main para cargar el código correspondiente a su issue.

👉 Cuando el developer asignado comienza a trabajar en su issue debe pasarlo al status “In Progress”:

👉 Una vez que termina de realizar la subida de su código a la rama correspondiente debe realizar un “Pull Request” (nosotros lo llamamos PR) para que su código sea revisado y aprobado por el Scrum Master o por alguien del equipo. Este PR se va a agregar al issue para que esté linkeado y tenga trazabilidad. Cuando este PR se linkea nos dice que al mergear esta rama exitosamente a main nuestro issue pasará a cerrarse y automáticamente GitHub lo pasará al status “Done”

👉 Verificamos que el PR no tenga ningún inconveniente y lo mergeamos a main

👉 Cuando se terminan de completar todos los issues con el procedimiento anterior podemos notar que nuestro Milestone está completo. Es decir que podemos cerrarlo. En nuestro equipo somos muy responsables con esto. El Milestone debe estar completo en el tiempo asignado correspondiente. Si alguno de los asignados a los issues no pudiera cumplir su tarea, el issue se reasigna para poder completarse. 

👉 Luego de cerrar el Milestone procedemos a generar un nuevo release que corresponderá al Sprint finalizado. Cada release tiene su etiqueta correspondiente.

👉 Como paso final antes de comenzar un nuevo Sprint lo que hacemos es actualizar nuestro readme agregando el nuevo release al sprint correspondiente.

