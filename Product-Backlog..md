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

**Nombre del producto:** BandCamp

**Resumen:** BandCamp es una plataforma web que permite a artistas independientes subir, vender y promocionar su contenido musical y merchandising. Los usuarios pueden adquirir productos digitales y físicos, seguir a sus artistas favoritos y recibir recomendaciones personalizadas.

**Tecnologías previstas:**

- **Frontend:** Angular + TailwindCSS  
- **Backend:** Spring Boot + REST API  
- **Base de datos:** MySQL  
- **Infraestructura:** Docker + AWS  
- **CI/CD:** GitHub Actions

---

# 📋 Definición de los requisitos

## ⚙️ Requisitos funcionales

| Requisito | Descripción |
|-----------|------------|
| Registro de usuarios | Permitir al usuario crear una cuenta única en la plataforma con identificación segura. |
| Baja de usuarios | Permitir al usuario darse de baja cuando lo desee, asegurando que sus datos se conserven según LGPD. |
| Acceso seguro | Implementar login y logout seguros mediante contraseñas cifradas y autenticación JWT. |
| Perfil de artista | Permitir a los usuarios registrarse como artistas y gestionar su perfil (biografía y foto). |
| Perfil de usuario | Permitir a los usuarios gestionar su perfil (biografía y foto). |
| Subida de contenido | Los artistas pueden subir canciones, álbumes y productos físicos con descripción y precio. |
| Reproducción previa | Los usuarios pueden escuchar un fragmento del contenido antes de adquirirlo. |
| Compra de contenido digital | Los usuarios pueden comprar canciones, álbumes o paquetes digitales mediante pasarela de pago segura. |
| Compra de productos físicos | Permitir a los usuarios adquirir merchandising (vinilos, camisetas, etc.) y gestionar envíos. |
| Permitir devoluciones | Facilitar un formulario al usuario dentro de 14 días desde la compra para devolución de productos físicos. |
| Búsqueda de contenido | Permitir a usuarios buscar artistas, canciones o álbumes por palabras clave. |
| Compartir contenido | Permitir a usuarios compartir un enlace con el contenido o producto deseado. |
| Información adicional | Los usuarios pueden ver información relevante sobre el contenido o producto. |
| Filtrar género musical | Los usuarios pueden filtrar contenido por género musical. |
| Histórico de compras | Mantener un registro detallado de las compras de cada usuario. |
| Favoritos y listas | Permitir que los usuarios guarden productos o canciones en listas personalizadas. |
| Función de carrito | Permitir guardar productos en un carrito para un pago único. |
| Gestión de ingresos del artista | Los artistas pueden consultar estadísticas de ventas y recibir pagos automáticamente. |
| Gestión de discográfica | Permitir que los artistas sean gestionados por discográficas que aprueben el contenido. |
| Seguimiento de artistas | Los usuarios pueden seguir artistas y recibir notificaciones de publicaciones o eventos. |
| Publicidad de eventos | Los artistas pueden publicar eventos y promociones para sus seguidores. |
| Retroalimentación | Los usuarios pueden valorar y comentar los productos adquiridos. |
| Experiencia personalizada | Recomendaciones de contenido basadas en preferencias del usuario e historial de compras. |
| Verificación de edad | Garantizar que los usuarios cumplan la edad mínima según la legislación del país. |
| Derechos de autor | Verificar que el contenido subido pertenece al artista o discográfica autorizada. |
| Visualización de términos de uso | Usuarios y artistas tendrán acceso a los términos y condiciones y sus actualizaciones. |
| Control de pagos | Validar pagos en monedas permitidas según la ubicación del usuario. |
| Domicilio válido | Comprobar que el usuario posee un domicilio válido según la moneda utilizada. |
| Notificaciones vía email | Implementar notificaciones para eventos importantes como lanzamientos o compras. |
| Sistema de suscripción | Permitir suscripciones premium para reproducir contenido completo vía online. |
| Sistema de patrocinio | Permitir que artistas o discográficas paguen para figurar en posiciones destacadas. |
| API externa | Permitir a usuarios suscritos usar la API con recursos limitados según privilegios. |
| Preguntas frecuentes | Apartado con soluciones a problemas frecuentes de los usuarios. |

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

# 🧩 Modelo de proceso de desarrollo

**Metodología:** SCRUM, por su adaptabilidad, iteraciones cortas y trazabilidad del proceso para evaluación académica.

---

# 🚀 Proceso de desarrollo

- Sprint de 1 semana con planificación, reuniones diarias (si es posible, sustituibles por conversaciones mediante plataformas de mensajería consensuadas), revisión y retrospectiva.  
- Documentación de actas previas y decisiones técnicas.  
- Gestión de tareas mediante tablero Kanban.  
- Integración continua y despliegues automáticos.

---

# 🎯 Priorización de los requisitos

**Método MoSCoW:**  

- **MUST:** Registro, login, subida de contenido, compra digital.  
- **SHOULD:** Compra física, reproducción previa, seguimiento de artistas.  
- **COULD:** Recomendaciones personalizadas, suscripciones premium.  
- **WON'T:** Integración con redes sociales externas.

---

# ⏱️ Estimación del esfuerzo del equipo

Para estimar el número de sprints necesarios para completar el proyecto, utilizamos la siguiente información:

- **Total de puntos de historia (SP):** 127  
- **Velocidad media del equipo:** 25 SP por sprint (para un equipo de 5 personas)  

La fórmula general para calcular el número de sprints es:

```math
Número de sprints = \left\lceil \frac{\text{Total de puntos de historia (SP)}}{\text{Velocidad del equipo (SP por sprint)}} \right\rceil
```
# 📆 Estimación del número de sprints

Es decir, el número total de sprints sería de **6 sprints**, algo que no es compatible con el tiempo propuesto estimado por contrato.  
Esto conllevará a que el equipo requiera aproximadamente el **doble de esfuerzo** para reducir el proyecto a 3 sprints sin alterar la valoración de cada historia de usuario.  
Al final, cada sprint deberá ser de aproximadamente **42 puntos**.

```math
Número de sprints = \left\lceil \frac{127}{x} \right\rceil
\approx 3 \xrightarrow{\text{Si x es 42 }} \left\lceil \frac{127}{42} \right\rceil \approx 3
```

# 💰 Estimación del proyecto

- **Esfuerzo total:** 225 horas (3 semanas × 15 h × 5 personas)
- **Coste medio por hora:** 40 € × persona
- **Dietas y costes de desplazamiento:** 1.500 € (visita a Data Centers)
- **Coste total estimado:** 16.500 € \(225 horas × 40 € + 1.500 €\)

---

# 🗓️ Planificación del proyecto

| HU | Descripción | Sprint | Épica / Objetivo |
|----|--------------|---------|-----------|
| HU1 | Registro y gestión de perfil de usuario | 1 | **Módulos base del sistema (usuarios y artistas)** |
| HU2 | Registro y gestión de perfil de artista | 1 | **Módulos base del sistema (usuarios y artistas)** |
| HU3 | Subida y gestión de contenido digital | 1 | **Módulos base del sistema (usuarios y artistas)** |
| HU17 | Visualización de términos y FAQ | 1 | **Módulos base del sistema (usuarios y artistas)** |
| HU16 (parte básica) | Verificación de edad y control básico de pagos | 1 | **Módulos base del sistema (usuarios y artistas)** |
| HU4 | Compra de contenido digital | 2 | **Módulos de interacción y compra** |
| HU5 | Compra de productos físicos y devoluciones | 2 | **Módulos de interacción y compra** |
| HU6 | Reproducción previa y vista de información | 2 | **Módulos de interacción y compra** |
| HU7 | Carrito de compras y favoritos | 2 | **Módulos de interacción y compra** |
| HU8 | Búsqueda y filtrado de contenido | 2 | **Módulos de interacción y compra** |
| HU9 | Seguimiento y notificaciones | 2 | **Módulos de interacción y compra** |
| HU10 | Sistema de retroalimentación | 2 | **Módulos de interacción y compra** |
| HU11 | Experiencia personalizada | 3 | **Módulos avanzados y administrativos** |
| HU12 | Sistema de suscripción premium | 3 | **Módulos avanzados y administrativos** |
| HU13 | Gestión de ingresos y discográfica | 3 | **Módulos avanzados y administrativos** |
| HU14 | Publicidad, patrocinio y eventos | 3 | **Módulos avanzados y administrativos** |
| HU15 | API externa para usuarios avanzados | 3 | **Módulos avanzados y administrativos** |
| HU16 (parte final) | Control de pagos y verificación avanzada | 3 | **Módulos avanzados y administrativos** |


---

# 📊 Cálculo del coste del proyecto

| Rol | % del tiempo | Coste estimado |
|------|---------------|----------------|
| SCRUM Master | 10% | 900 € |
| Product Owner | 15% | 1.350 € |
| Tech Lead | 25% | 2.250 € |
| DevOps | 20% | 1.800 € |
| Developer | 30% | 2.700 € |
| **Total** | **100%** | **9.000 €** |

