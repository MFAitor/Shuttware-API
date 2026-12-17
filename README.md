# Shuttware-API

API REST desarrollada con **Spring Boot** para el sistema **Shuttware**, orientada a la gestión de un estudio fotográfico. Proporciona los endpoints necesarios para la aplicación cliente Android (autenticación, sesiones, huecos, previews y perfil de cliente).

## Tecnologías

- **Java 21**
- **Spring Boot 4.1.1**
- **Spring WebMVC**
- **Spring JDBC** (JdbcTemplate)
- **MySQL**
- Maven

## Requisitos

- Java 21 o superior
- Maven 3.6+
- MySQL 8.x con una base de datos llamada `shuttware`
- Puerto 8080 disponible

## Configuración

1. Clona el repositorio:
   ```bash
   git clone https://github.com/MFAitor/Shuttware-API.git
   cd Shuttware-API
   ```

2. Crea la base de datos MySQL `shuttware` y las tablas necesarias (usuario, sesion, hueco, preview, etc.).

3. Edita `src/main/resources/application.properties` con tus credenciales:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/shuttware
   spring.datasource.username=root
   spring.datasource.password=tu_password
   server.port=8080
   ```

4. Ejecuta la aplicación:
   ```bash
   ./mvnw spring-boot:run
   ```
   O genera el JAR:
   ```bash
   ./mvnw clean package
   java -jar target/shuttware-api-0.0.1-SNAPSHOT.jar
   ```

La API estará disponible en `http://localhost:8080`.

## Endpoints principales

### Autenticación
| Método | Ruta               | Descripción                    |
|---------|--------------------|-------------------------------|
| POST    | `/auth/registro`   | Registro de nuevo cliente     |
| POST    | `/auth/login`      | Inicio de sesión              |

### Clientes
| Método | Ruta                       | Descripción                          |
|---------|----------------------------|--------------------------------------|
| GET     | `/clientes/{id}`           | Obtener datos del cliente            |
| PUT     | `/clientes/{id}`           | Actualizar datos del cliente         |
| PUT     | `/clientes/{id}/contrasena`| Cambiar contraseña                   |

### Sesiones
| Método | Ruta                     | Descripción                                      |
|---------|--------------------------|--------------------------------------------------|
| GET     | `/sesiones`              | Listar sesiones de un cliente (`?idUsuario=`)   |
| GET     | `/sesiones/{id}`         | Detalle de una sesión                              |
| POST    | `/sesiones`              | Solicitar sesión en un hueco libre               |
| PUT     | `/sesiones/{id}`         | Actualizar tipo de entrega / nota               |
| GET     | `/sesiones/con-previews` | Sesiones que tienen previews                    |

### Huecos
| Método | Ruta               | Descripción                                        |
|---------|--------------------|-----------------------------------------------------|
| GET     | `/huecos/libres`   | Huecos libres (`?desdeId=` opcional para polling)  |

### Previews
| Método | Ruta                        | Descripción                                      |
|---------|-----------------------------|--------------------------------------------------|
| GET     | `/sesiones/{id}/previews`   | Listar previews de una sesión                     |
| GET     | `/previews/imagen/{id}`     | Obtener la imagen de una preview                |
| GET     | `/previews/nuevas`          | Previews nuevas de un cliente (`?idUsuario=&desdeId=`) |

## Estructura del proyecto

```
src/main/java/gal/accesoadatos/shuttware_api/
├── ShuttwareApiApplication.java   → Clase principal
└── controlador/
    ├── ControladorAuth.java
    ├── ControladorCliente.java
    ├── ControladorHueco.java
    ├── ControladorPreview.java
    └── ControladorSesion.java
```

## Autor

**Aitor Maceiras Franco**  
Técnico Superior en Desarrollo de Aplicaciones Multiplataforma (DAM)

---

*API backend del proyecto Shuttware (gestión de estudio fotográfico).*
