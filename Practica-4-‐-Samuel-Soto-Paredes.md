# Introducción

En este documento se resumirá brevemente los arreglos realizados con ayuda de la herramienta Sonar, sobre el repositorio:  
**https://github.com/UniExtremadura/proyecto-gps-25-26-gc03-microservice-users**

En concreto para poder realizar la conexión (y los posteriores cambios) se ha creado el siguiente fork:  
**https://github.com/samuelstx/proyecto-gps-25-26-gc03-microservice-users.git**

Una vez conectado con nuestro repo mediante las GitHub Actions veremos esto:

<img width="960" height="480" alt="imagen" src="https://github.com/user-attachments/assets/74ad10db-efbd-47e9-a88b-9d0587f14832" />

---

# Objetivos

Como objetivo, tenemos que arreglar cuatro problemas detectados por Sonar.  
La aplicación evalúa y cataloga los errores permitiendo priorizar.  
Los cambios se aplicarán únicamente sobre el **fork** creado.

- [Resolución del Primer Conflicto](#resolucionprimerconflicto)
- [Resolución del Segundo Conflicto](#resolucionsegundoconflicto)
- [Resolución del Tercer Conflicto](#resoluciontercerconflicto)
- [Resolución del Cuarto Conflicto](#resolucioncuartoconflicto)

---

# ResolucionPrimerConflicto

El primer conflicto que solucionaremos será el siguiente:

<img width="1136" height="175" alt="imagen (1)" src="https://github.com/user-attachments/assets/35b6ae27-1ffb-42a7-b9f9-786c472b7f10" />

Este conflicto se encuentra en las siguientes líneas del código:

```
@PostConstruct
public void initGenres() {
    for (GenreType genreType : GenreType.values()) {
        genreRepository.findByType(genreType)
                .orElseGet(() -> genreRepository.save(new Genre(genreType)));
    }
}
```

El problema está en:

```
orElseGet(() -> genreRepository.save(new Genre(genreType)));
```

La solución aplicada es:

```
@PostConstruct
public void initGenres() {
    for (GenreType genreType : GenreType.values()) {
        genreRepository.findByType(genreType)
                .ifPresentOrElse(
                        g -> {},
                        () -> genreRepository.save(new Genre(genreType))
                );
    }
}
```

---

# ResolucionSegundoConflicto

El segundo conflicto es simple:

<img width="1133" height="177" alt="imagen (2)" src="https://github.com/user-attachments/assets/e0c495ea-b88d-4385-a4e7-468dfe990aee" />

Se debe eliminar este import no usado:

```
import org.springframework.web.servlet.config.annotation.ViewControllerRegistry;
```

Y también los demás imports no utilizados.

---

# ResolucionTercerConflicto

Se solucionan dos conflictos en el mismo fichero:

<img width="1138" height="325" alt="imagen (3)" src="https://github.com/user-attachments/assets/a0109453-94fb-49fc-9f63-ed6d81defef0" />

Se crea una constante:

```
private final static String ERROR_MSG = "error";
```

Y se elimina una línea de debug:

```
System.err.println("Usuario no encontrado");
```

---

# ResolucionCuartoConflicto

Para este conflicto:

<img width="1132" height="174" alt="imagen (4)" src="https://github.com/user-attachments/assets/f5f00d42-3c75-4e4d-bae9-4f6209b09cc9" />

Se crea la constante:

```
private final static String APPLICATION_TYPE = "application/json";
```

---

# Resultado

<img width="1161" height="200" alt="imagen (5)" src="https://github.com/user-attachments/assets/a63f5566-d40f-48d0-b07b-04b0eb3eaf3d" />

Se han resuelto **ocho conflictos**, apareciendo tres nuevos.  
Esto da un balance positivo de **cinco arreglos**, que era el objetivo de la práctica.

# Descargar informe

Puedes descargar el informe desde el siguiente enlace: [Documentacion-Sonar-Practica4.pdf](https://github.com/user-attachments/files/23939777/Documentacion-Sonar-1.pdf)
