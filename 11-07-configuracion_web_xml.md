# Anexo: Configuración del Archivo web.xml en IntelliJ IDEA Ultimate

---

## Introducción a web.xml

El archivo `web.xml` es un archivo de configuración crucial en aplicaciones Java EE. Actúa como el archivo de despliegue para aplicaciones web y es responsable de mapear URLs a Servlets, definir parámetros de inicio, y configurar otros aspectos de la aplicación.

---

## Ubicación del Archivo web.xml

En IntelliJ IDEA Ultimate, el archivo `web.xml` generalmente se encuentra en el directorio `WEB-INF` de tu proyecto. La ruta típica sería:

```bash
src/main/webapp/WEB-INF/web.xml
```

Si el archivo no existe, puedes crearlo manualmente en esta ubicación.

---

## Configuración del Archivo web.xml

Para un Servlet llamado `MiServlet`, necesitamos configurar `web.xml` para mapear una URL a este Servlet.

### Código de Ejemplo para web.xml

```xml
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee
         http://xmlns.jcp.org/xml/ns/javaee/web-app_4_0.xsd"
         version="4.0">

    <servlet>
        <servlet-name>MiServlet</servlet-name>
        <servlet-class>com.miempresa.MiServlet</servlet-class>
    </servlet>

    <servlet-mapping>
        <servlet-name>MiServlet</servlet-name>
        <url-pattern>/saludo</url-pattern>
    </servlet-mapping>

</web-app>
```

### Explicación del Código

- `<servlet>`: Define un Servlet en la aplicación.
  - `<servlet-name>`: Un nombre único para el Servlet.
  - `<servlet-class>`: La ruta completa de la clase del Servlet.
- `<servlet-mapping>`: Mapea una URL al Servlet.
  - `<url-pattern>`: El patrón de URL que activará el Servlet.

### Pasos para Configurar web.xml

1. **Abrir o Crear web.xml:**
   - En IntelliJ IDEA, navega a `src/main/webapp/WEB-INF`.
   - Si `web.xml` no existe, haz clic derecho en el directorio `WEB-INF`, selecciona `New -> XML File` y nómbralo `web.xml`.

2. **Editar web.xml:**
   - Escribe el código de ejemplo proporcionado en tu archivo `web.xml`.
   - Asegúrate de cambiar la ruta de la clase del Servlet (`<servlet-class>`) a la ruta correcta de tu clase `MiServlet`.

3. **Guardar Cambios:**
   - Guarda el archivo `web.xml` después de editar.

4. **Despliegue y Prueba:**
   - Despliega tu aplicación en el servidor y prueba accediendo a la URL mapeada (en este caso, algo como `http://localhost:8080/tuaplicacion/saludo`).

---
