# Horóscopo Chino

Aplicación web Java con servlets y páginas JSP para gestionar usuarios y consultar información de horóscopo chino. El código incluye flujos de inicio y cierre de sesión, registro, consulta y modificación/eliminación de usuarios.

## Tecnologías

- Java 16.
- Jakarta EE 9 (Servlets) y JSP.
- MySQL Connector/J y Maven; el proyecto se empaqueta como WAR.

## Construcción y configuración

Se requiere Maven, JDK compatible con la versión configurada y una base MySQL. La conexión JDBC está implementada en `src/main/java/com/rggt/edutecno/procesaconexion/DataConect.java`; revisa y configura los parámetros para tu entorno antes de ejecutar. No reutilices ni publiques valores de credenciales.

```bash
mvn clean package
```

El artefacto WAR resultante debe ejecutarse en un contenedor compatible con Jakarta EE 9/Servlets. El repositorio no contiene pruebas automatizadas.

## Estructura

- `src/main/java/.../servlets/`: controladores HTTP.
- `src/main/java/.../modelo/` y `dao/`: entidades y persistencia.
- `src/main/webapp/`: vistas JSP.
