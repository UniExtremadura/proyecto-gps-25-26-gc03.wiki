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

---

## Árbol de commits y merge correcto 🌳

El proceso de integración de código en el proyecto *MusicFly* se realizó siguiendo un flujo controlado para evitar conflictos y mantener la integridad del repositorio.

Antes de integrar una rama de requisito con la rama principal de desarrollo `develop`, se actualizaba la rama del requisito con los últimos cambios de `develop` para garantizar que se trabajaba sobre la versión más reciente del código.

Una vez completado el desarrollo y probada la funcionalidad, se realizaba un merge de la rama del requisito hacia `develop`. Este merge se hizo utilizando la estrategia de *non fast-forward*, para preservar el historial completo de commits y mantener un árbol de commits claro y comprensible.

Finalmente, tras integrar todas las ramas de los requisitos en `develop`, esta rama se fusionaba con la rama `main` para liberar la versión estable del proyecto.

Este proceso permitió un control riguroso del historial y facilitó la gestión colaborativa del código.

---

## Uso de Smart Commits para imputación de tiempo y cambios de estado ⏱️

Para mejorar la trazabilidad y el control del progreso del proyecto, se utilizaron Smart Commits en los mensajes de commit, vinculando directamente las acciones realizadas con las issues de Jira.

Los mensajes de commit incluían etiquetas específicas para imputar el tiempo dedicado a cada tarea, añadir comentarios relevantes y actualizar el estado de las tareas, automatizando así la gestión del flujo de trabajo en Jira.

Esta integración facilitó el seguimiento detallado del avance del proyecto y permitió que los cambios de estado de las tareas se registraran de forma automática y precisa, evitando errores manuales y mejorando la coordinación del equipo.

El uso de Smart Commits resultó fundamental para mantener un control eficaz y actualizado del tiempo invertido y del estado de cada requisito dentro del proyecto *MusicFly*.

---

## Uso de pull requests y ramas protegidas 🔐

Para la realización de este punto se ha realizado la siguiente configuración en las ramas main y develop del *Frontend*:


<img width="730" height="710" alt="image" src="https://github.com/user-attachments/assets/726c71aa-ca78-4f29-a7a7-115f3182da06" />

Nuestra idea principal es hacer uso de **pull request** y **ramas protegidas** para reforzar la calidad y seguridad del desarrollo.

Los pull requests nos permiten realizar revisiones de código antes de integrar cambios importantes en la rama `develop`, fomentando buenas prácticas de colaboración y detección temprana de errores.

Asimismo, se configuran ramas protegidas para `main` y `develop`, impidiendo que se realicen commits directos sin revisión, lo que garantiza que solo código verificado y aprobado fuera fusionado.

Estas medidas opcionales contribuyen a mejorar la estabilidad del proyecto *MusicFly* y a mantener un proceso de integración continuo y controlado.

Solo hemos realizado esto en el frontend ya que para poder proteger las ramas era necesario ponerlo público y no queríamos hacerlo sobre los microservicios del backend por si surgía algún problema. El mensaje que nos daba era el siguiente:

<img width="750" height="250" alt="image" src="https://github.com/user-attachments/assets/2f85de56-ec8e-4801-a303-29d1be00688d" />

## Informes de Jira 📊

En Jira se generaron diversos informes que permitieron realizar un seguimiento exhaustivo del progreso del proyecto. Entre ellos, destaca la *gráfica de trabajo pendiente* correspondiente al **Sprint 1**.

Este informe muestra de manera visual la evolución del sprint, reflejando el avance en la realización de cada Historia de Usuario (HU) y la disminución progresiva del trabajo pendiente. Finalmente, una vez completadas todas las tareas previstas, se procedió al cierre del sprint, quedando registrado en la gráfica el objetivo alcanzado por el equipo.

<img width="1400" height="500" alt="image" src="https://github.com/user-attachments/assets/bb943c6c-3ae7-4c4d-85cc-acba4eaa9807" />

Además, también se puede observar la gráfica de tiempo esperado en el que se iba a completar el primer sprint y el tiempo en el que se ha realizado finalmente.

<img width="1400" height="500" alt="image" src="https://github.com/user-attachments/assets/3495687d-ddc4-43a4-b530-98f270bbf98f" />

Por último, cabe destacar el diagrama de flujo acumulado, donde se puede observar lo que se lleva realizado, lo que se encuentra en progreso, lo que hay en revisión y lo que queda por hacer.

<img width="1400" height="500" alt="image" src="https://github.com/user-attachments/assets/b8bf87c5-d4df-45ca-b7e3-f8577d5a610e" />





