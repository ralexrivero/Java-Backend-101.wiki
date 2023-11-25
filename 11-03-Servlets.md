# Introducción a Servlets en Java

---

## Fundamentos

### ¿Qué es un Servlet?

Un Servlet es un componente de Java que se ejecuta en el servidor para manejar solicitudes y respuestas en aplicaciones web. Funciona como un intermediario entre el cliente (usualmente un navegador web) y el servidor, procesando las solicitudes entrantes, generando respuestas y enviándolas de vuelta al cliente.

### Analogía del Mundo Real

Imagina que un Servlet es como un mesero en un restaurante. El cliente (navegador web) realiza un pedido (solicitud HTTP), el mesero (Servlet) toma el pedido, lo procesa (ejecuta lógica de negocios), y luego entrega el plato (respuesta HTTP) al cliente.

---

## Ejemplos de Código y Sintaxis

### Creación de un Servlet Básico

Para crear un Servlet, debes extender la clase `HttpServlet` y sobrescribir los métodos `doGet` o `doPost`, dependiendo del tipo de solicitud HTTP que desees manejar.

```java
import javax.servlet.*;
import javax.servlet.http.*;
import java.io.*;

public class MiPrimerServlet extends HttpServlet {
    public void doGet(HttpServletRequest request, HttpServletResponse response)
    throws ServletException, IOException {
        response.setContentType("text/html");
        PrintWriter out = response.getWriter();
        out.println("<h1>Hola, este es mi primer Servlet!</h1>");
    }
}
```

### Explicación Detallada

- `import javax.servlet.*;` y `import javax.servlet.http.*;`: Importan las bibliotecas necesarias para trabajar con Servlets.
- `public class MiPrimerServlet extends HttpServlet`: Define una clase que extiende `HttpServlet`.
- `doGet(HttpServletRequest request, HttpServletResponse response)`: Método para manejar solicitudes GET. Recibe dos objetos: `request` (la solicitud) y `response` (la respuesta).
- `response.setContentType("text/html")`: Establece el tipo de contenido de la respuesta, en este caso, HTML.
- `PrintWriter out = response.getWriter()`: Obtiene un escritor para enviar la respuesta.
- `out.println("<h1>Hola, este es mi primer Servlet!</h1>")`: Escribe un mensaje HTML en la respuesta.

---

## Aplicación Práctica

### Paso a Paso para Desplegar un Servlet

1. **Configuración del Entorno:**
   - Instala un servidor web compatible con Servlets, como Apache Tomcat.
   - Configura IntelliJ IDEA

2. **Creación del Proyecto y el Servlet:**
   - Crea un nuevo proyecto Java Web en tu IDE.
   - Añade un nuevo Servlet como se mostró en el ejemplo anterior.

3. **Despliegue y Prueba:**
   - Compila y despliega tu proyecto en el servidor Tomcat.
   - Abre un navegador y navega a la URL del Servlet para ver el resultado.

---

## Notas

Los Servlets son una parte fundamental del desarrollo de aplicaciones web en Java. Proporcionan una manera poderosa y flexible de manejar solicitudes y respuestas HTTP.

---
