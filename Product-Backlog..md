# 🏢 Definición de la empresa de desarrollo software

**Nombre:** GC03

**Tipo de empresa:** Startup Académica de desarrollo de software, especializada en soluciones web y móviles.

**Misión:** Crear plataformas digitales innovadoras y escalables, centradas en mejorar la experiencia de los usuarios y el alcance de los artistas independientes.

**Visión:** Ser un referente nacional e internacional en soluciones tecnológicas para la industria musical.

**Valores:** Innovación, accesibilidad, transparencia, compromiso con los artistas y calidad en el desarrollo de software.

---

# 👥 Definición del equipo de trabajo

El equipo de trabajo está compuesto por cinco miembros con roles definidos según la metodología SCRUM:

- **Pablo (SCRUM Master):** Organiza reuniones, gestiona bloqueos y asegura que el equipo siga los procesos acordados.
- **Samuel (Product Owner):** Prioriza las tareas, define criterios de aceptación y asegura que las funcionalidades cumplan con los objetivos del proyecto.
- **Iván (Tech Lead):** Guía las decisiones técnicas, establece estándares de desarrollo y revisa el código.
- **Jose Manuel (DevOps):** Gestiona entornos, despliegues, integración continua y la publicación de versiones.
- **Víctor (Developer):** Desarrolla funcionalidades, implementa pruebas y asegura la calidad del software.

---

## 🔄 Flujo de trabajo interno

- Sprint de 1 semana (iteración cada miércoles).  
- Daily meetings de 15 minutos para seguimiento del trabajo (o actualizaciones de estado por aplicaciones de mensajería si no es posible).  
- Revisión de cada sprint con demo de funcionalidades implementadas.  
- Documentación de decisiones técnicas y actas de reuniones en un repositorio compartido.  
- No habrá reuniones sin agenda y objetivos definidos ni avances visibles.

---

# 🎵 Definición del producto a desarrollar

**Nombre del producto:** MusicFly

**Resumen:** MusicFly es una plataforma web basada en BandCamp, que permite a artistas independientes subir, vender y promocionar su contenido musical y merchandising. Los usuarios pueden adquirir productos digitales y físicos, seguir a sus artistas favoritos y recibir recomendaciones personalizadas.

**Tecnologías previstas:**

- **Frontend:** React + Vite + TailwindCSS  
- **Backend:** Spring Boot + REST API  
- **Base de datos:** MySQL  
- **Infraestructura:** Docker + AWS  
- **CI/CD:** GitHub Actions

---

# 📋 Definición de los requisitos

## ⚙️ Requisitos funcionales

| **Requisito** | **Descripción** | **Criterios de aceptación** |
|----------------|----------------|-----------------------------|
| **Registro de usuarios** | Permitir al usuario crear una cuenta única en la plataforma con identificación segura. | El usuario puede registrarse proporcionando nombre, correo y contraseña válidos. Recibe un correo de confirmación y puede iniciar sesión tras verificar su cuenta. |
| **Baja de usuarios** | Permitir al usuario darse de baja cuando lo desee, asegurando que sus datos solo se conservarán durante lo establecido por la LGPD. | El usuario puede eliminar su cuenta desde el perfil. El sistema confirma la baja y elimina o anonimiza datos conforme a la LGPD. |
| **Acceso seguro** | Implementar login y logout seguros mediante contraseñas cifradas y autenticación JWT. | El sistema valida credenciales, genera un token JWT válido y expira la sesión tras logout. No se permite acceso con credenciales inválidas. |
| **Perfil de artista** | Permitir que cualquier usuario se registre como artista y gestione su perfil, incluyendo biografía y foto. | El usuario puede activar el rol de artista y editar su perfil con foto y biografía. Los cambios se guardan correctamente y se muestran en la plataforma. |
| **Perfil de usuario** | Permitir que cualquier usuario gestione su perfil, incluyendo biografía y foto. | El usuario puede editar su perfil, actualizar foto y biografía, y guardar cambios. Los datos actualizados son visibles en su cuenta. |
| **Subida de contenido** | Los artistas pueden subir canciones, álbumes y productos físicos con descripción y precio. | El artista puede subir archivos con metadatos obligatorios. El sistema valida formatos y muestra confirmación de subida exitosa. |
| **Reproducción previa** | Los usuarios pueden escuchar un fragmento del contenido antes de adquirirlo. | El usuario puede reproducir fragmentos de canciones o álbumes sin necesidad de compra. La reproducción se inicia en menos de 3 segundos y dura el tiempo establecido. |
| **Compra de contenido digital** | Los usuarios pueden comprar canciones, álbumes o paquetes digitales mediante pasarela de pago segura. | El usuario puede seleccionar contenido, realizar pago seguro y recibir confirmación. El contenido comprado queda disponible para descarga o streaming inmediato. |
| **Compra de productos físicos** | Permitir a los usuarios adquirir merchandising (vinilos, camisetas, etc.) y gestionar envíos. | El usuario puede agregar productos al carrito, pagar y recibir confirmación de compra. Se generan datos para envío y seguimiento del pedido. |
| **Permitir devoluciones** | Facilitar un formulario al usuario dentro de un plazo de 14 días desde la compra para la devolución de productos físicos, excluyendo el contenido digital. | El usuario puede solicitar devolución vía formulario dentro de 14 días. El sistema valida fechas y procesa la solicitud, enviando confirmación. |
| **Búsqueda de contenido** | Permitir a usuarios buscar artistas, canciones o álbumes por palabras clave. | El sistema devuelve resultados relevantes para las palabras clave introducidas. La búsqueda se completa en menos de 2 segundos y los resultados son ordenados por relevancia. |
| **Compartir contenido** | Permitir a usuarios poder compartir un enlace con el contenido o producto deseado. | El usuario puede generar un enlace para compartir contenido. El enlace es accesible y redirige correctamente al contenido compartido. |
| **Información adicional de contenidos o productos** | Los usuarios pueden ver información relevante sobre el contenido o producto deseado. | Al acceder a un contenido, se muestra descripción, duración, artista, precio y otros datos relevantes. |
| **Filtrar género musical** | Los usuarios pueden filtrar contenido por género musical. | El sistema permite seleccionar uno o varios géneros y muestra solo contenido correspondiente. |
| **Histórico de compras** | Mantener un registro detallado de las compras de cada usuario. | El usuario puede acceder a un historial con fecha, producto, importe y estado de cada compra. |
| **Favoritos y listas** | Permitir que los usuarios guarden productos o canciones en listas personalizadas. | El usuario puede crear, editar y eliminar listas de favoritos. Puede añadir o quitar productos fácilmente. |
| **Función de carrito** | Permitir que los usuarios guarden productos o canciones en un carrito para proceder a la compra de todos los productos con un único pago. | El usuario puede agregar múltiples productos al carrito, modificar cantidades y realizar pago único. |
| **Gestión de ingresos del artista** | Los artistas pueden consultar estadísticas de ventas y recibir pagos automáticamente. | El artista accede a un panel con estadísticas actualizadas. El sistema realiza pagos automáticos conforme a ventas y contratos. |
| **Gestión de discográfica** | Permitir que los artistas sean gestionados por discográficas que aprueben la publicación de contenido. | La discográfica puede aprobar o rechazar contenido subido por artistas vinculados. Se registra el estado de aprobación visible para el artista. |
| **Seguimiento de artistas** | Los usuarios pueden seguir artistas y recibir notificaciones sobre nuevas publicaciones o eventos. | El usuario puede activar/desactivar seguimiento. Recibe notificaciones push o email cuando el artista publica nuevo contenido o eventos. |
| **Publicidad de eventos** | Los artistas pueden publicar eventos y promociones que lleguen a sus seguidores. | El artista crea eventos con fecha, descripción y promoción. Los seguidores reciben información y pueden acceder a eventos desde la plataforma. |
| **Retroalimentación** | Los usuarios pueden valorar y comentar los productos adquiridos. | Tras compra, el usuario puede dejar puntuación y comentario visible para otros usuarios. |
| **Experiencia personalizada** | Recomendaciones de contenido basadas en preferencias del usuario y su historial de compras. | El sistema muestra recomendaciones personalizadas en la página principal y notificaciones. |
| **Verificación de edad** | Garantizar que los usuarios cumplan la edad mínima según la legislación del país. | Al registrarse, el usuario debe validar edad mínima mediante fecha de nacimiento. No se permite registro si no cumple la edad legal. |
| **Derechos de autor** | Verificar que el contenido subido pertenece al artista o discográfica autorizada. | El sistema requiere comprobación o autorización previa para contenido subido. Se rechaza contenido sin validación. |
| **Visualización del acuerdo de términos de uso de la plataforma** | Los usuarios, artistas y discográficas tendrán siempre acceso a los términos y condiciones aceptados en el momento de su ingreso en la plataforma, así como cualquier actualización de los mismos. | El sistema muestra términos antes de registro y en sección accesible. El usuario debe aceptar términos para usar la plataforma. |
| **Control de pagos** | Validar que los pagos sean en monedas permitidas y ajustadas según la economía del país del usuario. | Los pagos solo se aceptan en monedas definidas por país. El sistema bloquea transacciones en monedas no autorizadas. |
| **Domicilio válido** | Comprobar que el usuario posee un domicilio en el país correspondiente a la moneda utilizada. | Al registrarse, el usuario debe ingresar dirección válida. El sistema verifica la correspondencia con la moneda y país. |
| **Notificaciones vía email** | Implementar notificaciones para eventos importantes como lanzamientos o compras. | El usuario recibe email tras eventos clave (compras, nuevos lanzamientos, promociones). Las notificaciones llegan en menos de 5 minutos tras el evento. |
| **Sistema de suscripción** | Permitir suscripciones premium cuya principal ventaja para el usuario es reproducir el contenido completo vía online. | El usuario puede contratar suscripción premium, acceder a contenido completo online y gestionar su plan. |
| **Sistema de patrocinio** | Permitir que los artistas o discográficas que abonen un precio determinado puedan figurar en las posiciones iniciales de las sugerencias de la aplicación. | Los artistas patrocinados aparecen destacados en la lista de sugerencias según el pago realizado. |
| **API externa** | Permitir que los usuarios suscritos a la plataforma tengan una llave a la API y puedan utilizar recursos limitados a sus privilegios. | El usuario suscrito puede generar clave API y consumir recursos según límites definidos. |
| **Preguntas frecuentes** | Los usuarios podrán acceder a un apartado en el que la plataforma ponga solución a problemas frecuentes comunicados a la misma. | Los usuarios pueden consultar preguntas frecuentes organizadas por categorías. Las FAQ están actualizadas y accesibles en todo momento. |

---

## 🔗 Relación entre requisitos funcionales

A continuación se muestran las relaciones más relevantes entre los requisitos funcionales definidos:

- **Registro de usuarios** es requisito previo para:  
  - Acceso seguro (login/logout)  
  - Perfil de usuario  
  - Sistema de suscripción  
  - Histórico de compras  
  - Favoritos y listas  
  - Función de carrito  
  - Notificaciones vía email  

- **Perfil de artista** depende de:  
  - Registro de usuarios  
  - Acceso seguro (login/logout)  
  y permite:  
  - Subida de contenido  
  - Gestión de ingresos del artista  
  - Gestión de discográfica  
  - Publicidad de eventos  
  - Sistema de patrocinio  

- **Subida de contenido** requiere:  
  - Perfil de artista  
  - Verificación de derechos de autor  
  y se relaciona con:  
  - Reproducción previa  
  - Compra de contenido digital  
  - Experiencia personalizada (recomendaciones)  
  - Sistema de suscripción  

- **Compra de contenido digital** y **Compra de productos físicos** dependen de:  
  - Registro de usuarios  
  - Función de carrito  
  - Control de pagos  
  - Domicilio válido (para productos físicos)  
  y permiten:  
  - Histórico de compras  
  - Retroalimentación (valoraciones y comentarios)  
  - Sistema de suscripción (contenido digital)  

- **Reproducción previa** se apoya en:  
  - Subida de contenido  

- **Favoritos y listas** se apoyan en:  
  - Registro de usuarios  

- **Búsqueda y filtrado de contenido** se relaciona con:  
  - Subida de contenido  
  - Experiencia personalizada  

- **Seguimiento de artistas** depende de:  
  - Registro de usuarios  
  y se integra con:  
  - Notificaciones vía email  
  - Publicidad de eventos  

- **Sistema de suscripción** requiere:  
  - Registro de usuarios  
  - Acceso seguro (login/logout)  
  - Subida de contenido  
  y se relaciona con:  
  - Experiencia personalizada (recomendaciones)  

- **API externa** depende de:  
  - Registro de usuarios  
  - Sistema de suscripción  

- **Verificación de edad**, **Control de pagos** y **Domicilio válido** se aplican a todas las operaciones de compra, suscripción y envío físico.

- **Preguntas frecuentes** y **Visualización de términos de uso** son transversales a todos los usuarios y no dependen de otros requisitos.


---

## 🧱 Requisitos no funcionales

- **Rendimiento:** Soportar número alto de usuarios concurrentes sin degradar la experiencia.  
- **Seguridad:** Todas las comunicaciones cifradas (HTTPS), contraseñas y datos almacenados según LGPD.  
- **Escalabilidad:** Posibilidad de aumentar capacidad del servidor y base de datos sin interrupciones.  
- **Disponibilidad:** Entorno activo 99.9% del tiempo, considerando margen de error por carga.  
- **Compatibilidad:** Funcionar en navegadores modernos (Chrome, Firefox, Edge, Safari).  
- **Mantenibilidad:** Código documentado y estructurado según buenas prácticas.  
- **Accesibilidad y usabilidad:** Interfaz sencilla compatible con ayudas externas, sin curva de aprendizaje elevada.

---

# ⏱️ Estimación de la duración de los requisitos

Para planificar el desarrollo en 3 sprints de aproximadamente 3 semanas, se han estimado las duraciones considerando complejidad, dependencias y capacidad del equipo. Algunas tareas se agrupan para optimizar tiempo.

| **Requisito** | **Justificación de la estimación** | **Duración estimada (días)** |
|----------------|------------------------------------|------------------------------|
| **Registro de usuarios** | Funcionalidad básica para creación y gestión de cuentas con validación. | 2 |
| **Baja de usuarios** | Gestión para baja y cumplimiento legal de conservación de datos (LGPD). | 1 |
| **Acceso seguro** | Implementación de login/logout con cifrado y JWT para autenticación segura. | 3 |
| **Perfil de artista y perfil de usuario** | Gestión y edición de perfiles con biografía y foto. | 3 |
| **Subida de contenido (canciones, álbumes, productos físicos)** | Gestión de subida, almacenamiento y descripción de multimedia y productos. | 4 |
| **Reproducción previa** | Streaming parcial para pre-escucha de contenido. | 2 |
| **Compra de contenido digital y productos físicos** | Pasarela de pago, carrito y gestión de transacciones para ambos tipos de productos. | 5 |
| **Permitir devoluciones** | Formulario y proceso para devoluciones en plazo de 14 días, exclusivo para productos físicos. | 2 |
| **Búsqueda de contenido** | Implementación de buscador por palabras clave (artistas, canciones, álbumes). | 2 |
| **Compartir contenido** | Funcionalidad para compartir enlaces directos a productos o contenido. | 1 |
| **Información adicional de contenido o productos** | Visualización de detalles relevantes de cada ítem. | 1 |
| **Filtrar género musical** | Filtrado de contenido según género musical seleccionado. | 2 |
| **Histórico de compras** | Registro y visualización de compras realizadas por usuario. | 2 |
| **Favoritos y listas personalizadas** | Permitir guardar productos y canciones en listas propias. | 2 |
| **Función de carrito** | Almacenar productos y canciones para compra conjunta. | 2 |
| **Gestión de ingresos del artista** | Estadísticas de ventas y pagos automáticos a artistas. | 3 |
| **Gestión de discográfica** | Control y autorización de contenido mediante discográficas. | 3 |
| **Seguimiento de artistas** | Permitir seguir artistas y recibir notificaciones. | 2 |
| **Publicidad de eventos** | Publicación y gestión de eventos y promociones por artistas. | 2 |
| **Retroalimentación** | Valoraciones y comentarios en productos adquiridos. | 2 |
| **Experiencia personalizada** | Recomendaciones basadas en preferencias y compras del usuario. | 3 |
| **Verificación de edad** | Control de edad mínima según legislación local. | 1 |
| **Derechos de autor** | Validación de propiedad del contenido subido por artistas o discográficas. | 2 |
| **Visualización del acuerdo de términos de uso** | Acceso permanente a términos y condiciones con actualizaciones. | 1 |
| **Control de pagos** | Validación de monedas y ajuste según economía del país. | 2 |
| **Domicilio válido** | Validación de domicilio acorde al país y moneda usada. | 1 |
| **Notificaciones vía email** | Envío de emails para eventos importantes como lanzamientos o compras. | 2 |
| **Sistema de suscripción** | Implementación de suscripciones premium con ventajas especiales. | 3 |
| **Sistema de patrocinio** | Posicionamiento preferente para artistas o discográficas que paguen. | 2 |
| **API externa** | Provisión de acceso API con llave y privilegios limitados para usuarios suscritos. | 3 |
| **Preguntas frecuentes** | Apartado con soluciones a problemas frecuentes. | 1 |


---

# 🧩 Modelo de proceso de desarrollo

## Metodología: SCRUM

Se ha seleccionado la metodología **SCRUM** para la gestión del *Product Backlog* debido a sus múltiples ventajas en proyectos académicos y de desarrollo de software. A continuación, se presenta un desglose de sus características y beneficios:

### 1. Adaptabilidad
- SCRUM permite ajustar el desarrollo del producto de manera continua según los cambios en los requerimientos o prioridades.
- Esta flexibilidad es ideal para entornos académicos, donde los objetivos pueden evolucionar durante el proyecto.

### 2. Iteraciones cortas (*Sprints*)
- El trabajo se organiza en ciclos temporales breves, llamados *sprints*.
- Cada sprint entrega incrementos funcionales del producto, lo que facilita:
  - Evaluación constante del progreso.
  - Identificación temprana de problemas.
  - Ajustes rápidos en la planificación.

### 3. Trazabilidad del proceso
- SCRUM proporciona un seguimiento detallado de todas las actividades a través de:
  - **Daily Stand-ups**: reuniones cortas diarias para reportar avances y obstáculos.
  - **Sprint Reviews**: revisión de los entregables al final de cada sprint.
  - **Sprint Retrospectives**: análisis de lo que funcionó y lo que se puede mejorar.
- Esta trazabilidad permite documentar y evaluar cada etapa del proyecto de manera sistemática, un factor clave para la evaluación académica.

### 4. Gestión eficiente del Product Backlog
- Cada elemento del backlog se prioriza y planifica dentro de los sprints.
- SCRUM asegura que los elementos más importantes se desarrollen primero y que el equipo mantenga un enfoque claro y organizado.

### Conclusión
SCRUM combina **flexibilidad, transparencia y control**, proporcionando un marco de trabajo robusto para el desarrollo de productos, la gestión del backlog y la evaluación académica. Esta metodología facilita tanto la entrega incremental de funcionalidades como la mejora continua del proceso.

---

# 🚀 Proceso de desarrollo

- Sprint de 1 semana con planificación, reuniones diarias (si es posible, sustituibles por conversaciones mediante plataformas de mensajería consensuadas), revisión y retrospectiva.  
- Documentación de actas previas y decisiones técnicas.  
- Gestión de tareas mediante tablero Kanban.  
- Integración continua y despliegues automáticos.

---

## 🔄 Diagrama de flujo del proceso

<img width="400" height="485" alt="image" src="https://github.com/user-attachments/assets/2ee1ddff-6180-43cb-9bcc-97c21501d8f6" />

### 🧭 Actividades dentro de cada Sprint

Cada *sprint* sigue una serie de actividades estructuradas que garantizan la correcta planificación, desarrollo y revisión del producto, permitiendo mantener un flujo de trabajo ágil, transparente y orientado a la mejora continua. Estas actividades son las siguientes:

- **Sprint Grooming (Refinamiento del Backlog):** se revisan y priorizan las historias de usuario pendientes para asegurar que estén bien definidas, comprendidas y estimadas correctamente. Esta actividad facilita que el equipo llegue preparado al siguiente *Sprint Planning* y evita bloqueos durante la ejecución.

- **Planificación del Sprint:** se seleccionan las historias de usuario que se desarrollarán en la iteración según la capacidad del equipo y las dependencias entre tareas. El objetivo es definir metas claras y alcanzables que alineen el trabajo del equipo con los objetivos del proyecto.

- **Daily Stand-ups:** reuniones breves diarias (máximo 15 minutos) donde cada miembro comunica qué hizo, qué hará y si tiene algún impedimento. Esto mejora la coordinación, la transparencia y permite detectar y resolver problemas de manera temprana.

- **Desarrollo de funcionalidades:** implementación de las historias de usuario seleccionadas siguiendo los criterios de aceptación y asegurando que cada tarea cumpla con la *Definition of Done (DoD)*. Esta fase representa la ejecución central del sprint.

- **Sprint Review:** al finalizar el sprint, se presentan las funcionalidades desarrolladas a los *stakeholders* para validar los resultados, obtener retroalimentación y ajustar las prioridades del *Product Backlog*.

- **Sprint Retrospectiva:** se analizan los aspectos positivos y negativos del sprint, identificando oportunidades de mejora tanto en los procesos como en la colaboración del equipo. Su objetivo es optimizar el desempeño en las próximas iteraciones.


---

## 🧩 Priorización de los requisitos

Para organizar y priorizar los requisitos del proyecto, que está planificado para desarrollarse en 3 *sprints* (aproximadamente 3 semanas), se ha utilizado el método **MoSCoW** y el **modelo Kano**.

### Priorización según método MoSCoW

- **MUST (Debe tener):** Requisitos esenciales para la funcionalidad básica y despliegue.
  - Registro de usuarios
  - Baja de usuarios
  - Acceso seguro (login/logout)
  - Perfil de artista
  - Perfil de usuario
  - Subida de contenido (canciones, álbumes, productos)
  - Compra de contenido digital
  - Función de carrito
  - Verificación de edad
  - Derechos de autor
  - Control de pagos
  - Domicilio válido
  - Visualización del acuerdo de términos de uso

- **SHOULD (Debería tener):** Mejoran la experiencia y fidelización.
  - Reproducción previa
  - Compra de productos físicos
  - Permitir devoluciones
  - Búsqueda de contenido
  - Compartir contenido
  - Información adicional de contenidos o productos
  - Filtrar género musical
  - Histórico de compras
  - Favoritos y listas
  - Seguimiento de artistas
  - Publicidad de eventos
  - Notificaciones vía email
  - Gestión de ingresos del artista
  - Gestión de discográfica
  - Retroalimentación (valoraciones y comentarios)

- **COULD (Podría tener):** Funcionalidades deseables, valor añadido.
  - Experiencia personalizada (recomendaciones)
  - Sistema de suscripción premium
  - Sistema de patrocinio
  - API externa para usuarios suscritos
  - Preguntas frecuentes

- **WON’T (No tendrá en esta versión):**
  - Integración con redes sociales externas


### Clasificación según el modelo Kano

| **Requisito (Kano)** | **Esperado** | **Deseado** | **Encantador** | **Indiferente** |
|-----------------------|--------------|--------------|----------------|-----------------|
| Registro de usuarios | X |  |  |  |
| Baja de usuarios | X |  |  |  |
| Acceso seguro (login/logout) | X |  |  |  |
| Perfil de artista | X |  |  |  |
| Perfil de usuario | X |  |  |  |
| Subida de contenido | X |  |  |  |
| Compra de contenido digital | X |  |  |  |
| Función de carrito | X |  |  |  |
| Verificación de edad | X |  |  |  |
| Derechos de autor | X |  |  |  |
| Control de pagos | X |  |  |  |
| Domicilio válido | X |  |  |  |
| Visualización del acuerdo de términos de uso | X |  |  |  |
| Reproducción previa |  | X |  |  |
| Compra de productos físicos |  | X |  |  |
| Permitir devoluciones |  | X |  |  |
| Búsqueda de contenido |  | X |  |  |
| Compartir contenido |  | X |  |  |
| Información adicional de contenidos o productos |  | X |  |  |
| Filtrar género musical |  | X |  |  |
| Histórico de compras |  | X |  |  |
| Favoritos y listas |  | X |  |  |
| Seguimiento de artistas |  | X |  |  |
| Publicidad de eventos |  | X |  |  |
| Notificaciones vía email |  | X |  |  |
| Gestión de ingresos del artista |  | X |  |  |
| Gestión de discográfica |  | X |  |  |
| Retroalimentación (valoraciones y comentarios) |  |  | X |  |
| Experiencia personalizada (recomendaciones) |  |  | X |  |
| Sistema de suscripción premium |  |  | X |  |
| Sistema de patrocinio |  |  | X |  |
| API externa para usuarios suscritos |  |  | X |  |
| Preguntas frecuentes |  |  | X |  |
| Integración con redes sociales externas |  |  |  | X |

---

# 🟢 Definition of Ready (DoR) y Definition of Done (DoD)

## Definition of Ready (DoR)

La *Definition of Ready (DoR)* establece los criterios que debe cumplir una historia de usuario antes de ser incluida en un *sprint*. Su propósito es asegurar que el equipo disponga de toda la información necesaria para comenzar su desarrollo sin ambigüedades ni bloqueos. De esta forma, se garantiza una planificación más precisa y un flujo de trabajo más eficiente.  
En el contexto de este proyecto, una historia de usuario se considera *Ready* cuando cumple con los siguientes puntos:

- Historia de usuario clara y comprensible.
- Criterios de aceptación definidos.
- Prioridad asignada.
- Estimación inicial de puntos de historia realizada.
- Dependencias identificadas.

## Definition of Done (DoD)

La *Definition of Done (DoD)* define los criterios que debe cumplir una historia de usuario para considerarse completamente finalizada. Permite asegurar que el incremento de producto entregado en cada *sprint* cumple con los estándares de calidad establecidos y está listo para su entrega o integración.  
En este proyecto, una historia de usuario se considera *Done* cuando cumple con los siguientes criterios:

- Código revisado y funcional.
- Pruebas unitarias completadas y aprobadas.
- Integración correcta en el entorno de prueba.
- Documentación actualizada.
- Validación de criterios de aceptación cumplida.

---

# 📊 Estimación del esfuerzo del equipo

Aplicando **Planning Poker** como método de estimación cooperativa, se valoraron todas las historias de usuario definidas por el Product Owner.  

| Nº  | Historia de Usuario                 | Descripción                                                                                      | Horas |
|------|-----------------------------------|------------------------------------------------------------------------------------------------|-------|
| 1    | Registro de usuario                | Como usuario, quiero registrarme y darme de baja, para gestionar mi cuenta y cumplir la legislación | 4     |
| 2    | Inicio de Sesión de usuario       | Como usuario, quiero poder iniciar sesión en mi perfil para poder hacer uso de la plataforma.   | 3     |
| 3    | Edición de datos de usuario       | Como usuario, quiero poder editar mi perfil.                                                   | 3     |
| 4    | Eliminación de cuenta de usuario  | Como usuario, quiero poder eliminar mi cuenta cuando quiera.                                   | 2,5   |
| 5    | Paso de usuario a artista         | Como usuario, quiero poder pasar mi perfil a artista en el momento que quiera subir contenido. | 3,5   |
| 6    | Venta de productos                | Como artista, quiero poder vender mis productos en la plataforma.                              | 2,875 |
| 7    | Estadísticas de artista           | Como artista, quiero comprobar mis estadísticas, como ventas, reproducciones, etc...           | 4,25  |
| 8    | Exposición de productos           | Como artista, quiero poder exponer mis productos en la plataforma para su posterior venta.    | 6     |
| 9    | Buscador de productos             | Como usuario, quiero seguir artistas y recibir alertas sobre nuevas publicaciones o eventos.  | 4,25  |
| 10   | Carrito de la compra              | Se quiere poder acceder al carrito de la compra para comprobar que se van a comprar los productos correctos. | 3,875 |
| 11   | Preview y reproductor             | Como usuario, quiero poder hacer preview de las canciones y poder hacer uso del reproductor.  | 3,75  |
| 12   | Soporte de pago                  | Como usuario, quiero poder acceder al pago de mis productos elegidos.                          | 3,875 |
| 13   | Comprobante de compra             | Como usuario, quiero poder comprobar la compra que he realizado.                              | 4,25  |
| 14   | Crear verificación para usuarios premium | Se quiere tener una insignia especial para los usuarios premium.                         | 4     |
| 15   | Gestión de mensualidades          | Como usuario, quiero poder gestionar mis mensualidades para poder realizar posibles cambios si se precisa. | 6     |
| 16   | Crear vista de usuario            | Se quiere crear una vista de usuario para poder ver la información del usuario.               | 2,5   |
| 17   | Publicidad de productos           | Como artista, quiero poder realizar publicidad para los productos que se encuentren en la tienda. | 4     |
| 18   | Crear Términos                   | Se requiere crear términos para cumplir con todas las leyes.                                  | 2,5   |
| 19   | Crear FAQ                       | Se requiere crear un apartado de preguntas frecuentes.                                        | 2     |
| 20   | Pasarela de pago                | Se requiere de una pasarela de pago para poder acceder a toda la información posible del pedido. | 2     |

El total de horas de las (**HU**) es de 80,375 que serán distribuidas entre los diferentes sprints sin sobrecargar al equipo.

### Distribución realista por sprint

Para no sobrecargar al equipo, se deben seleccionar las historias de usuario priorizando los requisitos **MUST** primero, luego **SHOULD** y **COULD**. Esta distribución asegura que el equipo pueda trabajar eficientemente y cumplir los objetivos sin riesgos de sobrecarga.


---
# Estimación del proyecto

- **Esfuerzo total por persona:**
  - SCRUM Master: 28,116 h
  - Product Owner: 23,877 h
  - Tech Lead: 24,879 h
  - DevOps: 28,75 h
  - Developer: 24,121 h

- **Coste medio por hora:** 40 € × persona

- **Coste por rol:**
  - SCRUM Master: 28,116 h × 40 € = 1.124,64 €
  - Product Owner: 23,877 h × 40 € = 955,08 €
  - Tech Lead: 24,879 h × 40 € = 995,16 €
  - DevOps: 28,75 h × 40 € = 1.150 €
  - Developer: 24,121 h × 40 € = 965,64 €

- **Coste total actualizado:**  
  1.124,64 + 955,08 + 995,16 + 1.150 + 965,64 = **5.190,52 €**

# Cálculo del coste del proyecto

| Rol           | Horas totales | Coste estimado (€) |
|---------------|---------------|--------------------|
| SCRUM Master  | 28,116        | 1.124,64           |
| Product Owner | 23,877        | 955,08             |
| Tech Lead     | 24,879        | 995,16             |
| DevOps        | 28,75         | 1.150              |
| Developer     | 24,121        | 965,64             |
| **Total**     | **129,743**   | **5.190,52**       |


---

# 🗓️ Planificación del proyecto

El proyecto está compuesto por diecisiete historias de usuario (HUs), organizadas en tres épicas principales. Cada épica puede abarcar varios sprints, en función de la prioridad de las funcionalidades y las dependencias entre HUs, garantizando una distribución realista del trabajo y evitando sobrecargar al equipo.

La HU16 se divide en dos partes: *básica* y *avanzada*, que se desarrollan en distintos sprints debido a su relación con varias épicas y la necesidad de integrar funcionalidades de forma incremental.

**Justificación de la planificación por sprint:**  
La asignación de HUs a los sprints se realiza considerando:

- La capacidad real del equipo, estimada en 25 puntos de historia por sprint.
- Las dependencias entre HUs, tanto dentro de la misma épica (intraépicas) como entre épicas (interépicas).
- La prioridad de cada funcionalidad, para asegurar que las HUs de mayor valor se desarrollen antes.

De esta manera, no todas las HUs de una misma épica se desarrollan en un único sprint, sino que se distribuyen de forma que se cumplan los objetivos de entrega incremental y se mantenga un ritmo de trabajo sostenible para el equipo.

---

## Épica 1: Módulos base del sistema (Sistemas de Usuarios)

**Descripción:** Esta épica agrupa las funcionalidades esenciales para el registro y gestión de cuentas de usuarios. Las HUs de esta épica se desarrollarán prioritariamente durante los primeros sprints.

| HU  | Descripción                  | Horas estimadas |
|------|-----------------------------|-----------------|
| 1    | Registro de usuario          | 4               |
| 2    | Inicio de Sesión de usuario  | 3               |
| 3    | Edición de datos de usuario  | 3               |
| 4    | Eliminación de cuenta de usuario | 2,5           |

---

## Épica 2: Sistemas de Artistas

**Descripción:** Esta épica agrupa las funcionalidades esenciales para el registro y gestión de cuentas de los artistas. Las HUs de esta épica se desarrollarán prioritariamente durante los primeros sprints.

| HU  | Descripción                | Horas estimadas |
|------|---------------------------|-----------------|
| 5    | Paso de usuario a artista | 3,5             |
| 6    | Venta de productos        | 2,875           |
| 7    | Estadísticas de artista   | 4,25            |

---

## Épica 3: Sistema de Tienda

**Descripción:** Funcionalidades que incluyen exposición y buscador de productos, carrito de la compra y preview y reproductor. Estas HUs se distribuyen entre el 2º y 3º sprint.

| HU  | Descripción              | Horas estimadas |
|------|-------------------------|-----------------|
| 8    | Exposición de productos  | 6               |
| 9    | Buscador de productos    | 4,25            |
| 10   | Carrito de la compra     | 3,875           |
| 11   | Preview y reproductor    | 3,75            |

---

## Épica 4: Sistema de Pago

**Descripción:** Funcionalidades que incluyen el pago de productos, como la pasarela de pago y el comprobante de compra. Estas HUs se distribuyen entre el 2º y 3º sprint.

| HU  | Descripción          | Horas estimadas |
|------|---------------------|-----------------|
| 12   | Soporte de pago     | 3,875           |
| 13   | Comprobante de compra | 4,25          |
| 20   | Pasarela de pago    | 2               |

---

## Épica 5: Suscripción Premium

**Descripción:** La suscripción premium incluye las funciones de crear la verificación, gestionar los meses y crear la vista del usuario. Estas HUs se realizan en el 3º sprint.

| HU  | Descripción                        | Horas estimadas |
|------|---------------------------------|-----------------|
| 14   | Crear verificación para usuarios premium | 4      |
| 15   | Gestión de mensualidades          | 6               |
| 16   | Crear vista de usuario            | 2,5             |

---

## Épica 6: Gestión de información y publicidad

**Descripción:** Incluye funciones para publicidad de productos, creación de términos y FAQ. Estas HUs se realizan en el 3º sprint.

| HU  | Descripción           | Horas estimadas |
|------|----------------------|-----------------|
| 17   | Publicidad de productos | 4              |
| 18   | Crear Términos         | 2,5             |
| 19   | Crear FAQ              | 2               |


---

# 🚀 Distribución de Historias de Usuario por sprint

- **Sprint 1:** HU1, HU2, HU3, HU4, HU5, HU18, HU12, HU19.
- **Sprint 2:** HU8, HU9, HU6, HU10, HU11, HU13.
- **Sprint 3:** HU7, HU14, HU15, HU16, HU17, HU20

---

# 🔗 Relaciones entre Historias de Usuario

- HU2 (Inicio de sesión de usuario) depende de HU1 (Registro de usuario).
- HU3 (Edición de datos de usuario) depende de HU1 (Registro de usuario) y HU2 (Inicio de sesión).
- HU4 (Eliminación de cuenta de usuario) depende de HU1 (Registro de usuario) y HU2 (Inicio de sesión).
- HU5 (Paso de usuario a artista) depende de HU1 (Registro de usuario) y HU2 (Inicio de sesión).

- HU6 (Venta de productos) depende de HU5 (Paso de usuario a artista) y HU8 (Exposición de productos).
- HU7 (Estadísticas de artista) depende de HU6 (Venta de productos) y HU11 (Preview y reproductor), ya que requiere datos de ventas y reproducciones.
- HU8 (Exposición de productos) depende de HU5 (Paso de usuario a artista), ya que el usuario debe ser artista para exponer contenido.

- HU9 (Buscador de productos y seguimiento de artistas) depende de HU1 (Registro de usuario) y HU8 (Exposición de productos).
- HU10 (Carrito de la compra) depende de HU8 (Exposición de productos) y HU9 (Buscador de productos).
- HU11 (Preview y reproductor) depende de HU8 (Exposición de productos), ya que requiere contenido disponible.

- HU20 (Pasarela de pago) depende de HU10 (Carrito de la compra).
- HU13 (Comprobante de compra) depende de HU12 (Soporte de pago) y de HU20 (Pasarela de pago).

- HU14 (Crear verificación para usuarios premium) depende de HU1 (Registro de usuario) y HU12 (Pasarela de pago).
- HU15 (Gestión de mensualidades) depende de HU12 (Soporte de pago) y HU14 (Verificación premium).

- HU16 (Crear vista de usuario) depende de HU1 (Registro de usuario) y HU3 (Edición de datos de usuario).

- HU17 (Publicidad de productos) depende de HU6 (Venta de productos) y HU8 (Exposición de productos).

- HU18 (Crear términos) y HU19 (Crear FAQ) son transversales al sistema y no dependen de otras historias, aunque deben estar accesibles desde la vista de usuario (HU16).


---

# ✅ Viabilidad
## ⚙️ Viabilidad General

### Capacidad por rol y sprint

| **Rol**         | **Sprint (h)** |
|-----------------|----------------|
| SCRUM Master    | 28,116         |
| Product Owner   | 23,877         |
| Tech Lead       | 24,879         |
| DevOps          | 28,75          |
| Developer       | 24,121         |

Tras realizar un estudio sobre la duración que tiene cada sprint y las horas que va a trabajar cada persona, se ha podido llegar al resultado que se puede observar a continuación:


<img width="647" height="381" alt="image" src="https://github.com/user-attachments/assets/20f433d9-e67d-480d-86f4-27e993d5ffff" />

En esta gráfica se pueden observar las horas que van a trabajar cada una de las personas en los 3 **Sprints **que se van a realizar.


## 👥 Viabilidad por rol

También cabe destacar la viabilidad por rol, para ello se ha utilizado **ProjectLibre**.  
Las líneas negras representan el periodo de disponibilidad del recurso, mientras que el área verde muestra la carga de trabajo prevista para el rol en esas fechas. Cuando el área verde se mantiene por debajo de la línea negra, significa que la asignación es adecuada y que el trabajo planificado es realizable.


**Pablo - Scrum Master:**

<img width="1000" height="400" alt="Pablo" src="https://github.com/user-attachments/assets/f0ebfe27-364f-4128-a5ee-56b31fe7e946" />

**Samuel - Product Owner:**

<img width="1000" height="400" alt="Samuel" src="https://github.com/user-attachments/assets/f82da153-1d21-44a5-ad32-13609165d4ea" />

**Iván - Teach Lead:**

<img width="1000" height="400" alt="ivan" src="https://github.com/user-attachments/assets/fe9d752c-d6f4-487f-830b-274e561d3753" />

**José Manuel - DevOps:**

<img width="1000" height="400" alt="josemanuel" src="https://github.com/user-attachments/assets/0b55a4dd-d726-4e35-b581-6268bbfc3a63" />

**Víctor - Developer:**

<img width="1000" height="400" alt="victor" src="https://github.com/user-attachments/assets/c35da154-ab3d-48db-a21e-e33b89fe8023" />


