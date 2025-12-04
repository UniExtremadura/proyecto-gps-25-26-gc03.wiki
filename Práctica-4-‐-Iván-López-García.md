# Informe de Calidad y Seguridad de Código (SonarCloud)

## Contexto del Proyecto
Este documento detalla el proceso de análisis, corrección y mejora continua realizado sobre el **Microservicio de Estadísticas**. El objetivo principal de esta intervención ha sido elevar los estándares de calidad del software, asegurando un código más limpio, seguro y mantenible utilizando **SonarCloud**.




## Objetivos de la Refactorización
Durante esta práctica, las acciones se han centrado en tres pilares fundamentales detectados por el Quality Gate:

* **Fiabilidad (Reliability):** Corrección de *Bugs* que podrían causar fallos en tiempo de ejecución.
* **Seguridad (Security):** Resolución de *Vulnerabilidades* y puntos calientes de seguridad para proteger el manejo de datos estadísticos.
* **Mantenibilidad (Maintainability):** Reducción de *Code Smells* para facilitar futuras iteraciones y la lectura del código.

---

## Resolución de Incidencias
A continuación, se documentan las incidencias específicas detectadas por el escáner de SonarCloud y las soluciones aplicadas en el código fuente.

### Primera Indicencia

<img width="1054" height="210" alt="Primera Incidencia" src="https://github.com/user-attachments/assets/368465b1-3a5d-46c1-bab9-c43a0bdfe9a1" />

**Descripción del Problema:**
SonarCloud detectó el uso de una sintaxis no correcta y antigua para convertir un *Stream* en una lista. Específicamente, el uso de `.collect(Collectors.toList())`.

**Solución Aplicada:**
Dado que el proyecto utiliza una versión de Java igual o superior a la 16, se ha sustituido el método por `.toList()`.

### Segunda Incidencia

<img width="1054" height="210" alt="Segunda Incidencia " src="https://github.com/user-attachments/assets/44e6c46c-70d2-4cad-96c1-0958db22c900" />

**Descripción del Problema:**
Se detectó nuevamente el uso del patrón antiguo `.collect(Collectors.toList())` dentro de la lógica del planificador de persistencia (*Scheduler*). Al igual que en el controlador, esto genera verbosidad innecesaria.

**Solución Aplicada:**
Se ha estandarizado el código utilizando `Stream.toList()`.

### Tercera Incidencia

<img width="1054" height="210" alt="Captura de pantalla 2025-12-03 190940" src="https://github.com/user-attachments/assets/268f1238-1c0a-4081-98ae-a4075bcdf2b8" />

**Descripción del Problema:**
Se ha identificado el uso de `System.out.println` para imprimir mensajes en la consola. 
En un entorno de microservicios profesional, esto se considera una mala práctica por varias razones:
* **Falta de Niveles:** No permite distinguir entre información (INFO), advertencias (WARN) o errores (ERROR).
* **Rendimiento:** Las llamadas a `System.out` son síncronas y bloqueantes, lo que puede afectar la latencia del servicio.
* **Gestión de Logs:** Dificulta la centralización y rotación de logs en herramientas de monitorización (como ELK o Grafana).

**Solución Aplicada:**
Se ha borrado dicha impresión por pantalla.

### Cuarta Incidencia

<img width="1054" height="210" alt="Captura de pantalla 2025-12-03 190940" src="https://github.com/user-attachments/assets/59074850-b879-4a84-981c-e7d0ed94b879" />

**Descripción del Problema:**
SonarCloud ha marcado el uso del contenedor `@ApiResponses` como innecesario. Históricamente, en versiones antiguas de Java, no se podían repetir anotaciones del mismo tipo, por lo que era necesario envolverlas en una etiqueta contenedora.

**Solución Aplicada:**
Se ha eliminado el envoltorio `@ApiResponses` y se han declarado las anotaciones `@ApiResponse` directamente. Esto reduce la indentación y el ruido visual en la definición del endpoint.



## Resolución de las Incidencias

Tras aplicar las refactorizaciones descritas anteriormente y subir los cambios al repositorio (`push`), SonarCloud ha ejecutado un nuevo análisis sobre la rama principal (`main`).

Como se puede observar en el panel de control del proyecto **musicfly-estadisticas**, el resultado ha sido exitoso:

1.  **Quality Gate Superado (Passed):** El código cumple con todos los umbrales de calidad exigidos (Fiabilidad "A", Seguridad "A", Mantenibilidad "A").
2.  **Eliminación de Deuda Técnica:** La gráfica de evolución muestra un descenso pronunciado en el número de incidencias.
    * Se han corregido un total de **7 incidencias** (Fixed Issues).
    * Se ha reducido el código en **9 líneas**, eliminando redundancia y "ruido" visual.
3.  **Clean Code:** No se han introducido nuevos *Code Smells* ni vulnerabilidades durante el proceso.

<img width="741" height="652" alt="Captura de pantalla 2025-12-04 095354" src="https://github.com/user-attachments/assets/30facec4-d26e-43a3-a7f0-9c818b4237d3" />







