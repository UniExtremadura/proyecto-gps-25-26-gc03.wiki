# Práctica 4: Análisis y Mejora de Calidad con SonarCloud

## 1. Información del Proyecto
Este documento detalla el proceso de análisis estático de código y la resolución de incidencias detectadas mediante la herramienta SonarCloud.

* **Componente analizado:** Content-microservice
* **Repositorio (Fork):** https://github.com/Vjimenoj07/proyecto-gps-25-26-gc03-content-microservice 
* **Dashboard de SonarCloud:** https://sonarcloud.io/project/overview?id=Vjimenoj07_proyecto-gps-25-26-gc03-content-microservice

---

## 2. Estado Inicial
Antes de realizar cambios, se ejecutó un primer análisis para establecer la línea base de la salud del código.

* **Fecha del primer análisis:** [3/12/2025]
* **Estado inicial:** [Not Computed]
* **Captura de pantalla:**
<img width="1326" height="261" alt="Original" src="https://github.com/user-attachments/assets/94e623bc-3f30-42d7-8c01-5a92275c2df7" />
    
---

## 3. Resolución de Incidencias
A continuación se documentan las 4 incidencias seleccionadas y resueltas siguiendo el flujo de desarrollo definido.

### Incidencia 1: Remove this call to a deprecated method, it has been marked for removal
* **Archivo afectado:** `src/main/java/es/musicfly/microserviciodecontenido/configs/SecurityConfig.java`
* **Descripción del problema:**
    SonarCloud indica que hay que eliminar la llamada a un método obsoleto.
<img width="1062" height="190" alt="Primera Incidencia" src="https://github.com/user-attachments/assets/0be8d5a8-b229-4fa9-ae9b-2c93525ca2b9" />

* **Evidencia:**

    | Código Original | Código Corregido |
    | :--- | :--- |
    | <img width="882" height="335" alt="Incidencia 1 error" src="https://github.com/user-attachments/assets/cbb9b4d6-fbc6-46d7-b062-9d30ac89b76f" /> | <img width="858" height="340" alt="Incidencia 1 correccion" src="https://github.com/user-attachments/assets/c7226be3-e840-4903-927c-5c4fa33d28ee" />|

### Incidencia 2: Remove the 'ApiResponses' wrapper from this annotation group
* **Archivo afectado:** `src/main/java/es/musicfly/microserviciodecontenido/controllers/AlbumController.java`
* **Descripción del problema:**
    No es necesario un ApiResponse dentro de otro.
<img width="1065" height="180" alt="Segunda incidencia" src="https://github.com/user-attachments/assets/7f9756d6-6e44-4fbc-9f53-c3c7f4e9f5f4" />

* **Evidencia:**

    | Código Original | Código Corregido |
    | :--- | :--- |
    | <img width="968" height="430" alt="Incidencia 2 error" src="https://github.com/user-attachments/assets/533d8865-36e5-4788-9ff6-d8d031444533" />|<img width="940" height="422" alt="Incidencia 2 correccion" src="https://github.com/user-attachments/assets/e165038e-38bc-4a5d-be34-c9b1172ad446" />|

### Incidencia 3: Define a constant instead of duplicating this literal "Song not found" 4 times.
* **Archivo afectado:** `src/main/java/es/musicfly/microserviciodecontenido/controllers/SongController.java`
* **Descripción del problema:**
    Se repite un texto 4 veces en vez de definir una variable global.
<img width="1067" height="177" alt="Tercera incidencia" src="https://github.com/user-attachments/assets/db9542c5-990c-483e-9c4c-85056d06d801" />

* **Evidencia:**

    | Código Original | Código Corregido |
    | :--- | :--- |
    |<img width="740" height="143" alt="Incidencia 3 error" src="https://github.com/user-attachments/assets/7798f7a6-ff39-4b9a-86a5-f04e33c5d555" />|<img width="763" height="191" alt="Incidencia 3 correccion" src="https://github.com/user-attachments/assets/c6e483c2-e9bd-4987-8e78-7cf4a9435855" />|

### Incidencia 4: Remove this unused import 'jakarta.ws.rs.core.UriBuilder'.
* **Archivo afectado:** `src/main/java/es/musicfly/microserviciodecontenido/models/DAO/Song.java`
* **Descripción del problema:**
    Hay que eliminar la importacion de un recurso no usado.
<img width="1152" height="163" alt="Cuarta incidencia" src="https://github.com/user-attachments/assets/52142c03-17e1-4abb-a5fe-957966ac1702" />

* **Evidencia:**

    | Código Original | Código Corregido |
    | :--- | :--- |
    |<img width="557" height="227" alt="CIncidencia 4 error" src="https://github.com/user-attachments/assets/18199589-0bf4-4dfa-9d8d-1ac083b58e43" />|<img width="537" height="200" alt="Incidencia 4 correccion" src="https://github.com/user-attachments/assets/f4a0f753-f69e-46ba-b5ec-847f4074dc01" />|

---

## 4. Evolución de la Salud del Proyecto
Tras resolver las incidencias y ejecutar el nuevo análisis, se observa la mejora en la calidad del software.
<img width="1316" height="245" alt="Final" src="https://github.com/user-attachments/assets/85bfbb9e-498f-4574-b5fc-bcbd6fae9856" />

### Gráfica de Evolución (Evolution)
<img width="384" height="359" alt="Grafica" src="https://github.com/user-attachments/assets/64a5aad3-5c07-408d-a8cf-2d288dadc566" />

* **Descripción de la mejora:**
    Como se observa en la gráfica de *Evolution* de SonarCloud, la calidad ha mejorado al reducir 6 Code Smells/Bugs.

---

## 5. Conclusiones
El uso de SonarCloud ha permitido identificar deuda técnica que no era visible únicamente con pruebas funcionales. A través de este proceso, se ha mejorado la mantenibilidad y seguridad del componente.