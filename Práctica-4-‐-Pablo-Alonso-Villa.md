# Introducción
***
Este informe documenta las correcciones de calidad y los ajustes implementados en el repositorio de microservicio de **front-end** del proyecto, utilizando la herramienta de análisis estático **Sonar**.

---

## 🛠️ Detalles Técnicos de la Conexión y Modificación

Para gestionar la conexión con el repositorio original (perteneciente a la `UniExtremadura`) y aplicar las modificaciones de manera controlada, se procedió a la creación de un **fork personal**.

* El **repositorio original** del proyecto sirvió como base para el análisis de código: [UniExtremadura/proyecto-gps-25-26-gc03-frontend](https://github.com/UniExtremadura/proyecto-gps-25-26-gc03-frontend)
* El **fork creado** es la fuente donde se han aplicado y probado todos los cambios derivados de los hallazgos de Sonar: [pavilla13/proyecto-gps-25-26-gc03-frontend](https://github.com/pavilla13/proyecto-gps-25-26-gc03-frontend)

Una vez que este *fork* se conecte al flujo de integración continua mediante **GitHub Actions**, se mostrará el resultado del análisis y las métricas de calidad actualizadas. Inicialmente, vemos este primer resumen de la rama con la que estamos trabajando:

![captura_inicio](https://github.com/user-attachments/assets/1401870f-8b1a-4a74-a573-0f0cbafbe355)

---

## 🔍 Detalle de las Resoluciones

A continuación, se documentan las correcciones específicas aplicadas al código fuente para resolver los *Code Smells* detectados. Estas mejoras se han centrado en la estandarización del código hacia **ES2015+ (ES6)** y la mejora de la legibilidad semántica.

### 1. Estandarización de `parseInt` (Reliability & Consistency)

![captura_primer_error](https://github.com/user-attachments/assets/e8805be4-ca93-466f-88bf-2fdde08bfd1a)

SonarQube identificó el uso de la función global `parseInt`, considerada una práctica heredada. El estándar moderno recomienda invocar estas funciones a través del objeto envoltorio `Number` para evitar posibles conflictos de nombres y mejorar la modularidad.

* **Regla Sonar:** *Prefer 'Number.parseInt' over 'parseInt'.*
* **Ubicación:** Construcción del objeto `AlbumDTO` (conversión del ID de autor).

![error1-3](https://github.com/user-attachments/assets/c09b5451-d0b3-4223-b872-33c98e845e76)

**Modificación realizada:**

![error1-4](https://github.com/user-attachments/assets/b74670f1-2aef-4b43-8194-9b8aba87cedd)

### 2. Estandarización de `parseFloat` (Reliability & Consistency)

![captura_segundo_error](https://github.com/user-attachments/assets/98afeb09-6169-44b8-8298-44b2cc39499e)

Siguiendo la misma lógica de consistencia que en el caso anterior, se corrigió el uso de `parseFloat` en el ámbito global para la conversión de valores decimales. Al igual que con `parseInt`, el estándar moderno recomienda invocar estas funciones a través del objeto envoltorio `Number` para garantizar la modularidad y evitar el uso del espacio de nombres global.

* **Regla Sonar:** *Prefer 'Number.parseFloat' over 'parseFloat'.*
* **Ubicación:** Lógica de inicialización del volumen (`initialVolume`) recuperado del `localStorage`.

![error2-1](https://github.com/user-attachments/assets/8b8cb950-8f08-4e3c-8730-c5cd3f242943)

**Modificación realizada:**

![error2-2](https://github.com/user-attachments/assets/e2e3f61d-c187-43a3-8c21-17778f1a7081)

### 3. Mejora Semántica con `replaceAll` (Intentionality & Readability)

![captura_tercer_error](https://github.com/user-attachments/assets/23a5a9f9-f404-49ce-b9fa-085f40f774c4)

Se identificó el uso de `replace` combinado con una expresión regular global (`/_/g`) para formatear cadenas. Sonar sugiere el uso de `replaceAll` (introducido en ES2021) porque comunica la **intención** del desarrollador de manera inequívoca: "reemplazar todas las ocurrencias". Esto mejora la legibilidad al eliminar la necesidad de inspeccionar los *flags* de la expresión regular para entender el comportamiento.

* **Regla Sonar:** *Prefer 'String#replaceAll()' over 'String#replace()'.*
* **Ubicación:** Bucle de generación de opciones para el selector de géneros (`GENRE_TYPES`).

![error3-1](https://github.com/user-attachments/assets/a3abee9b-309a-4d50-b01d-528023c04259)

**Modificación realizada:**

![error3-2](https://github.com/user-attachments/assets/e90eadae-12ec-440f-8fc7-5134f5cded14)

### 4. Eliminación de Selectores CSS Duplicados (Maintainability)

![captura_cuarto_error](https://github.com/user-attachments/assets/d695528c-5091-43ce-9e89-3b2b7e4ef45d)

SonarQube detectó una redundancia en la hoja de estilos: el selector `.form-group input:focus, .form-group select:focus` estaba definido dos veces con las mismas propiedades. Mantener selectores duplicados aumenta innecesariamente el tamaño del archivo y complica el mantenimiento, ya que obliga a replicar cambios en múltiples lugares para evitar inconsistencias en la cascada CSS.

* **Regla Sonar:** *Unexpected duplicate selector.*
* **Ubicación:** Archivo de estilos CSS (bloque duplicado en líneas 96-102).

![error4-1](https://github.com/user-attachments/assets/7a81973b-e86a-43f0-95a3-1e1937ba67ae)

**Modificación realizada:**

Se procedió a **eliminar el bloque de código duplicado**, centralizando los estilos de foco en una única declaración para mantener el código limpio y eficiente.

# 📊 Análisis final de Issues de SonarQube

Finalmente, este informe compara las métricas de calidad antes y después de la resolución de problemas, mostrando la reducción de Issues totales.

## 📈 Comparativa de Issues

| Categoría | Issues Iniciales | Issues Actuales | Diferencia (Resueltos) |
| :--- | :---: | :---: | :---: |
| **Issues Totales** | **95** | **91** | **4** |
| --- | --- | --- | --- |
| **Software Quality** | | | |
| **Security** | 2 | 2 | 0 |
| **Reliability** | 37 | 34 | 3 |
| **Maintainability** | 86 | 82 | 4 |
| --- | --- | --- | --- |
| **Severity (Severidad)** | | | |
| **Blocker** | 0 | 0 | 0 |
| **High** | 1 | 1 | 0 |
| **Medium** | 69 | 65 | 4 |
| **Low** | 40 | 37 | 3 |
| **Info** | 0 | 0 | 0 |

---

## 📝 Resumen del Estado de la Calidad

* **Reducción Total:** Se ha logrado una reducción de **4 *issues*** en la lista general de problemas.
* **Mantenibilidad (Maintainability):** Es el tipo de calidad con mayor mejora, resolviendo **4 *issues***.
* **Severidad Media (Medium):** Los problemas de severidad media se redujeron en **4 *issues***, coincidiendo con la mejora en la Mantenibilidad.
* **Confiabilidad y Severidad Baja:** Se resolvieron **3 *issues*** en la categoría `Reliability` y **3 *issues*** en la categoría `Low`.
* **Problemas Críticos:** Los problemas de severidad `Blocker` y `High` se mantienen sin cambios (0 y 1, respectivamente).
