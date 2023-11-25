# Introducción a **Servlets** y **JSP** para Java Web Development

## Contenido

1. **Introducción**
2. **¿Qué son los **Servlets**?**
   - Definición
   - Funcionamiento
   - Ciclo de Vida
3. **Introducción a **JSP****
   - Definición
   - Ventajas sobre **Servlets**
   - Uso de **JSP**
4. **Cómo Trabajan Juntos **Servlets** y **JSP****
5. **Conclusión**

---

## 1. Introducción

Bienvenidos a la introducción a **Servlets** y **JSP** en el desarrollo web Java. Este documento está diseñado para alumnos que tienen su primer contacto con Java y el desarrollo web. Aquí, aprenderemos los conceptos básicos de estas dos tecnologías clave en Java para el desarrollo de aplicaciones web.

---

## 2. ¿Qué son los **Servlets**?

### Definición de **Servlets**

Un Servlet es una clase en Java que maneja solicitudes y respuestas en una aplicación web. Funciona en el lado del servidor y es una parte integral del desarrollo web Java.

### Funcionamiento

- **Solicitudes y Respuestas:** Los **Servlets** procesan las solicitudes entrantes, ejecutan operaciones (como consultas a bases de datos o cálculos) y generan respuestas.
- **HTTP **Servlets**:** La mayoría de los **Servlets** extienden `HttpServlet`, una clase que maneja solicitudes HTTP y es parte de Java Servlet API.

### Ciclo de Vida

- **Cargado por el Contenedor:** Un Servlet es cargado por un contenedor de **Servlets** (como `Tomcat`) cuando se recibe una solicitud que corresponde a ese Servlet.
- **Métodos Importantes:**
  - **init():** Se llama una vez cuando el Servlet se carga por primera vez.
  - **service():** Se llama para cada solicitud. Decide si manejar la solicitud mediante `doGet()` o `doPost()`.
  - **doGet() y doPost():** Métodos para manejar solicitudes GET y POST, respectivamente.
  - **destroy():** Se llama cuando el Servlet se destruye o se apaga el servidor.

---

## 3. Introducción a **JSP**

### Definición de **JSP**

JavaServer Pages (**JSP**) es una tecnología del lado del servidor que permite a los desarrolladores escribir páginas web dinámicas utilizando `**HTML**`, `XML` y código `Java`.

### Ventajas sobre **Servlets**

- **Facilidad de Uso:** Los `**JSP**` son más fáciles de escribir y mantener que los **Servlets**, especialmente para el código relacionado con la interfaz de usuario.
- **Separación del Código:** Permiten una clara separación entre la lógica de presentación y la lógica de negocio.

### Uso de **JSP**

- **Etiquetas Especiales:** `**JSP**` utiliza varias etiquetas para incrustar código Java en **HTML**, como:
  - **Scriptlets:** `<% códigoJava %>` para ejecutar código Java.
  - **Declaraciones:** `<%! códigoJava %>` para declarar variables y métodos.
  - **Expresiones:** `<%= variable %>` para mostrar el valor de una variable.

#### Explicación Detallada de los Tipos de Código en **JSP**

Cuando trabajamos con JavaServer Pages **JSP**, hay diferentes maneras de incrustar código Java en las páginas **HTML**. Estas diferentes formas de incorporar código Java tienen usos y propósitos específicos. Vamos a explorarlas con más detalle.

---

##### 1. **Scriptlets**

**¿Qué Son?**

- Un Scriptlet es un bloque de código Java que se escribe dentro de una página **JSP** utilizando los delimitadores `<%` y `%>`.
- Ejemplo: `<% out.println("Hola Mundo"); %>`

**Uso y Funcionalidad:**

- Los **Scriptlets** se usan para escribir código Java que se ejecuta cada vez que se procesa la página **JSP**.
- Son útiles para ejecutar lógica de negocios o manipulaciones de datos y para controlar el flujo de la página.

**Consideraciones:**

- Es importante limitar el uso de **Scriptlets** para mantener la separación entre la presentación y la lógica de negocio.
- Demasiado código Java en los **Scriptlets** puede hacer que el **JSP** sea difícil de leer y mantener.

---

#### 2. Declaraciones

**¿Qué Son?**

- Las Declaraciones **JSP** permiten definir variables o métodos que se usarán en la página, y se delimitan con `<%!` y `%>`.
- Ejemplo: `<%! int contador = 0; %>`

**Uso y Funcionalidad:**

- Se utilizan para declarar variables y métodos que se necesitan en varias partes del **JSP**.
- Las declaraciones se procesan una sola vez cuando la página se carga por primera vez.

**Consideraciones:**

- Las variables o métodos declarados están disponibles a lo largo de toda la página **JSP**.
- No se recomienda definir grandes cantidades de lógica o métodos complejos en las declaraciones **JSP**, ya que esto puede dificultar el mantenimiento.

---

#### 3. Expresiones

**¿Qué Son?**

- Una Expresión **JSP** es un fragmento de código que se utiliza para imprimir algo en el cliente (navegador). Se escribe entre `<%=` y `%>`.
- Ejemplo: `<%= "Bienvenido, " + nombreUsuario %>`

**Uso y Funcionalidad:**

- Las expresiones se utilizan principalmente para mostrar valores de variables o resultados de expresiones Java.
- Se evalúan y se convierten automáticamente a String para su presentación en la página.

**Consideraciones:**

- Las expresiones son una manera eficiente y limpia de insertar valores dinámicos en el **HTML**.
- No se puede utilizar para escribir lógica de negocios; solo sirven para mostrar valores.

---

### Nota sobre los tipos de códigos en **JSP**

Es crucial entender estos diferentes tipos de código y cómo se utilizan. Mientras que los **Scriptlets** y Declaraciones ofrecen una forma de incrustar lógica de negocio y definiciones en tus páginas **JSP**, las Expresiones son más adecuadas para insertar valores dinámicos directamente en tu **HTML**. El uso apropiado de estos elementos te ayudará a crear páginas **JSP** claras, mantenibles y eficientes. Recuerda siempre aspirar a una buena separación entre la lógica de negocio y la presentación en tus aplicaciones web.

---

## 4. Cómo Trabajan Juntos **Servlets** y **JSP**

- **Flujo de Trabajo Común:** Generalmente, un Servlet procesa la solicitud, realiza la lógica de negocio y establece los datos a mostrar. Luego, redirige la respuesta a un **JSP** para presentar esos datos en formato **HTML**.
- **Ejemplo de Uso Combinado:** Un Servlet puede recuperar datos de una base de datos y luego pasar esos datos a un **JSP** para mostrarlos en una tabla **HTML**.
