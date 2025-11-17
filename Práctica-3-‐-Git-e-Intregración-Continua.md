## Gestión de ramas en Git 🚀

En el desarrollo del proyecto *MusicFly* se aplicó un proceso estructurado para la gestión de ramas en Git, alineado con las prácticas recomendadas en la asignatura y diseñado para mantener un control eficiente del código fuente y su integración.

Se estableció una rama principal llamada `develop`, que centralizaba todos los cambios antes de su liberación final en la rama `main`. Para cada requisito o historia de usuario se creó una rama específica, nombrada con el código identificativo del requisito.

El proceso de desarrollo y gestión de ramas siguió las siguientes normas:

- Antes de comenzar el trabajo en una tarea, esta se movía en Jira del estado **To Do** a **In Progress** para reflejar el inicio de su desarrollo.
- Durante la implementación, solo un desarrollador realizaba un único commit-push asociado a la tarea, enlazando el commit con la issue de Jira correspondiente.
- La rama del requisito se mantenía actualizada con los últimos cambios de la rama **`develop`** antes de finalizar el desarrollo para evitar conflictos.
- Finalizado el desarrollo y tras realizar las pruebas correspondientes, se fusionaba la rama del requisito de vuelta a `develop` mediante un **merge controlado**.
- Una vez integrados todos los requisitos en `develop`, esta rama se fusionaba con la rama `main` para liberar la versión final del código.

Este proceso asegura una gestión clara y ordenada del código, facilitando el trabajo colaborativo, la trazabilidad de las tareas y la integración continua del proyecto.

---

## Configuración de la conexión con GitHub 🔗

Para garantizar una integración adecuada entre Jira y el repositorio de código, se llevó a cabo la configuración de la conexión con GitHub siguiendo las directrices establecidas en la práctica.

En primer lugar, se enlazó el repositorio del proyecto *MusicFly* con Jira mediante la configuración de la integración nativa disponible en Jira Cloud, lo que permitió sincronizar automáticamente las ramas, commits y pull requests con las issues del tablero del equipo.

Una vez establecida la conexión, Jira fue capaz de detectar de forma automática:

- Las ramas creadas en GitHub que incluían el ID de una issue.
- Los commits vinculados a tareas mediante Smart Commits.
- Los merges realizados sobre las ramas principales.

Gracias a esta configuración, se garantizó una trazabilidad completa entre el trabajo realizado en GitHub y la gestión del proyecto en Jira, mejorando la coordinación del equipo y permitiendo un seguimiento más preciso del desarrollo del proyecto *MusicFly*.

A continuación se puede observar una imagen que verifica cómo se ha conectado con Git correctamente y cómo se han llevado a cabo las tareas.


<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/759e155f-5af9-4294-876e-b343e1fdc59a" />

---

## Identificación de ramas y commits con las issues de Jira 🧩

Para mantener la trazabilidad entre el código y la gestión de tareas, se utilizó el identificador único de cada issue de Jira en el nombre de las ramas y en los mensajes de commit.

Cada rama creada para desarrollar una historia de usuario o requisito llevaba en su nombre el código de la issue correspondiente. Esto permitió identificar de forma rápida a qué tarea se vinculaba el trabajo realizado en dicha rama.

Asimismo, todos los commits realizados incluían en su mensaje el ID de la issue de Jira correspondiente, facilitando el seguimiento y la relación directa entre los cambios en el código y las tareas definidas en Jira.

Esta práctica también permitió automatizar la imputación de tiempos y el cambio de estados en Jira mediante el uso de *Smart Commits*, garantizando una correcta gestión y control del avance del proyecto.

De este modo, se aseguraba una integración eficiente entre el repositorio Git y el sistema de gestión de tareas Jira, facilitando la coordinación del equipo y el seguimiento detallado del progreso.

---

## Uso de un único commit por tarea ✔️

Durante el desarrollo del proyecto *MusicFly*, se estableció la regla de realizar un único commit por cada tarea o requisito asignado.

Esta práctica permitió mantener un historial de commits claro y conciso, facilitando la revisión de cambios y la asociación directa entre cada commit y la tarea correspondiente en Jira.

Además, se vinculó cada commit con la issue correspondiente mediante el identificador de Jira, asegurando trazabilidad y control sobre el progreso de cada tarea.

El compromiso de realizar un solo commit-push por tarea también fomentó una mayor responsabilidad individual por parte de los desarrolladores, asegurando que cada cambio estuviera correctamente probado y documentado antes de su integración en el repositorio compartido.


