# Introducción

Este informe documenta las correcciones de calidad y seguridad aplicadas al microservicio de usuarios, utilizando SonarCloud para el análisis estático del código.

Para implementar las mejoras de forma controlada y visualizar las métricas mediante GitHub Actions, se ha trabajado sobre una derivación (_fork_) del proyecto. A continuación, se detallan los repositorios vinculados:

* **Repositorio Original (Base):**
  **https://github.com/UniExtremadura/proyecto-gps-25-26-gc03-microservice-users**

* **Fork de Trabajo (Donde se aplicaron los cambios):**
  **https://github.com/PepeePB/proyecto-gps-25-26-gc03-microservice-users**

* **Proyecto en SonarCloud (Métricas de Calidad):**
  **https://sonarcloud.io/project/overview?id=PepeePB_proyecto-gps-25-26-gc03-microservice-users**

Tras el análisis inicial, obtendremos una vista similar a la siguiente, donde se indican las incidencias detectadas que requieren solución:

<img width="950" height="500" alt="incidencias_inicial" src="https://github.com/user-attachments/assets/50e356f5-59cc-4237-9627-124243800623" />

---

# Resolución de las incidencias
## Primera incidencia

<img width="870" height="300" alt="incidenci11" src="https://github.com/user-attachments/assets/94b45994-99c6-42df-be56-01cf38b61d31" />

* **Regla**: Eliminación de asignaciones de variables locales no utilizadas (_Unused Local Variable Assignment_).

* **Descripción del problema**: Se declara y asigna valor a la variable local `User user` (resultado de `deleteArtistByUsername` y `revertArtistToUser`), pero el método termina retornando un `noContent()` sin haber leído ni utilizado nunca esa variable. Es código innecesario ("código muerto").

* **Ubicación**: `src/main/java/com/musicfly/backend/controllers/ArtistController.java`

<img width="751" height="207" alt="1error" src="https://github.com/user-attachments/assets/9000f979-c81c-4f18-8edd-13114919d619" />

**Solución realizada:**

<img width="751" height="207" alt="1solucion" src="https://github.com/user-attachments/assets/3d335887-88c0-445d-bfee-badbfacfda0d" />


## Segunda incidencia

<img width="870" height="160" alt="incidencia2" src="https://github.com/user-attachments/assets/237b2fe9-ec3d-4330-99fe-2d02f62a4981" />

* **Regla**: _String literals should not be duplicated_ (Las cadenas literales no deben duplicarse).

* **Descripción del problema**: La cadena de texto "`email/password-reset-form`" aparece escrita exactamente igual 4 veces en tu código. Esto viola el principio DRY (_Don't Repeat Yourself_). Si en el futuro se cambia el nombre de esa vista, tendría que editar 4 líneas distintas, lo cual aumenta el riesgo de errores humanos. Este problema se tiene en el método `mostrarFormulario` y `procesarFormulario`.

* **Ubicación**: `src/main/java/com/musicfly/backend/controllers/CoreViewsController.java`

<img width="900" height="300" alt="2error" src="https://github.com/user-attachments/assets/7a761af3-3ab9-45a6-8e77-250bae24c92a" />

**Solución realizada**: Se añade una constante privada estática

<img width="750" height="25" alt="2solucion1" src="https://github.com/user-attachments/assets/7d3f1200-2d5a-48cb-8909-41865e1bfb3c" />
<br><br>
<img width="900" height="300" alt="2solucion" src="https://github.com/user-attachments/assets/1b95d56c-6cd5-442d-b3d0-e46e3dc92ec9" />


## Tercera incidencia

<img width="870" height="300" alt="incidencia3" src="https://github.com/user-attachments/assets/c8757271-88a6-4115-a18b-17985d7ada2f" />

* **Regla**: _Redundant Imports / Duplicated Blocks_

* **Descripción del problema**: Se encontró una línea de importación repetida consecutivamente. Esto no afecta la compilación ni la ejecución del programa, pero se considera "code smell" (mala práctica). Mantener importaciones duplicadas ensucia el código, reduce la legibilidad y puede llevar a confusión sobre las dependencias reales de la clase.

* **Ubicación**: `src/main/java/com/musicfly/backend/exceptions/GlobalExceptionHandler.java`

<img width="518" height="57" alt="3error" src="https://github.com/user-attachments/assets/aad2481c-40ec-4e69-87c7-7b51830edac3" />

Se elimina ese `import` duplicado.

<br>

* **Regla**: Reemplazar literales de cadena duplicados por constantes. (SonarQube/PMD: _String literals should not be duplicated_).

* **Descripción del problema**: El texto "`bad_request`" aparecía escrito explícitamente ("hardcoded") en tres lugares diferentes. Esto viola el principio DRY (_Don't Repeat Yourself_), lo que hace que el código sea más difícil de mantener y aumenta el riesgo de errores tipográficos si se decide cambiar ese valor en el futuro. Este problema se tiene en los métodos `handleNullValueException`, `handleBadContentException` y `handleIllegalArgumentException`.

* **Ubicación**: `src/main/java/com/musicfly/backend/exceptions/GlobalExceptionHandler.java`

<img width="800" height="270" alt="3-3error" src="https://github.com/user-attachments/assets/cc2aaa11-02e8-4c40-8ea2-b58931b3c22a" />

**Solución realizada**: Se añade una constante privada estática

<img width="750" height="25" alt="3-3solucion1" src="https://github.com/user-attachments/assets/b6fb6bc8-17ff-48bb-94b6-915f41ad20b3" />
<br><br>
<img width="800" height="270" alt="3-3solucion" src="https://github.com/user-attachments/assets/a9883a1d-b904-4fc7-b0c5-bde02a239d56" />


## Cuarta incidencia

<img width="870" height="160" alt="incidencia4" src="https://github.com/user-attachments/assets/a20a025c-9c7b-43ad-bc0c-8d7fca3d0fa1" />

* **Regla**: _`Stream.toList()` should be used instead of `Collectors.toList()`_. (Se debe usar `Stream.toList()` en lugar de `collect(Collectors.toList()`)

* **Descripción del problema**: El código está utilizando la sintaxis antigua `collect(Collectors.toList())`, la cual es más verbosa y genera listas modificables. Para optimizarlo en Java 16 o superior, se debe reemplazar por `Stream.toList()`, ya que este método es más conciso y retorna una lista inmutable, garantizando así una mayor limpieza en el código y protegiendo la integridad de los datos devueltos por el servicio. Este problema se tiene en los métodos `getAllArtists`, `getTopTrendingArtists` y `getArtistsByName`.

* **Ubicación**: `src/main/java/com/musicfly/backend/services/ArtistService.java`

<img width="450" height="125" alt="4error" src="https://github.com/user-attachments/assets/67dc2627-7427-4304-bcc7-41a46525d847" />

**Solución realizada**:

<img width="450" height="125" alt="4solucion" src="https://github.com/user-attachments/assets/7169fe27-641f-4515-bbe8-86bdcdb7242d" />

---

# Resultado tras la resolución de las incidencias

Tras la sincronización con el repositorio remoto, el análisis automatizado de SonarCloud sobre el proyecto **Users-Microservice** ha concluido con el estado **Passed**.

El desglose de la "Latest Activity" valida la calidad de la entrega con las siguientes métricas:

* **Corrección de Errores**: Se han subsanado exitosamente **10 incidencias**(Fixed Issues) que existían previamente en la rama principal.

* **Estabilidad del Código**: El reporte confirma que no se ha inyectado nueva deuda técnica, marcando **0 New Issues** tras la refactorización.

* **Variación de Código**: El resultado da un aumento neto de solo **+1 línea de código**, lo que ha sido suficiente para mejorar la salud general del proyecto sin inflar su tamaño.

<img width="720" height="631" alt="incidencias_resultado" src="https://github.com/user-attachments/assets/35e3e45f-a55c-412b-b2d6-6522e20bf752" />

