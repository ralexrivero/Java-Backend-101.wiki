# Tutorial: Incrustación de Código Java en JSP

## Introducción a JSP (JavaServer Pages)

JavaServer Pages (JSP) es una tecnología que permite a los desarrolladores web crear páginas web dinámicas basadas en HTML, XML o otros tipos de documentos, utilizando código Java. JSP es similar a PHP, pero utiliza Java como lenguaje de programación.

## Incrustación de Código Java en JSP

En JSP, puedes incrustar código Java directamente en tu página web utilizando varias sintaxis especiales. Estas son conocidas como "scriptlets", "expresiones" y "declaraciones". Cada una tiene un propósito específico y se utiliza de manera diferente.

### 1. Scriptlets

#### Sintaxis: `<% código Java %>`

Los scriptlets son bloques de código Java incrustados en una página JSP. Se utilizan para ejecutar cualquier código Java necesario para generar contenido dinámico.

**Ejemplo:**

```jsp
<%
    String name = "Visitante";
    if (request.getParameter("name") != null) {
        name = request.getParameter("name");
    }
%>
Bienvenido, <%= name %>!
```

En este ejemplo, el scriptlet define una variable `name` y luego la modifica basándose en los parámetros de la solicitud. El valor de `name` se muestra luego utilizando una expresión JSP.

### 2. Expresiones JSP

#### Sintaxis: `<%= expresión Java %>`

Las expresiones JSP se utilizan para incrustar valores que se evalúan y se convierten automáticamente en una cadena y se insertan en la salida de la página.

**Ejemplo:**

```jsp
La fecha actual es: <%= new java.util.Date() %>
```

Aquí, la expresión JSP imprime la fecha y hora actual directamente en la página.

### 3. Declaraciones JSP

#### Sintaxis: `<%! código Java %>`

Las declaraciones JSP se utilizan para definir métodos o variables que son parte de la clase servlet que se genera a partir de la página JSP.

**Ejemplo:**

```jsp
<%!
    public int sumar(int a, int b) {
        return a + b;
    }
%>
```

En este ejemplo, se define un método `sumar` que luego puede ser utilizado en otras partes de la misma página JSP.

## Alternativas para Incrustar Código Java

Además de los métodos tradicionales de incrustación de código Java, existen alternativas modernas que facilitan la escritura y el mantenimiento del código:

### 1. JSP Expression Language (EL)

La Expression Language (EL) permite acceder a objetos y propiedades de manera sencilla, sin necesidad de scriptlets. Se utiliza principalmente para leer datos del modelo.

**Ejemplo:**

```jsp
El nombre del usuario es: ${usuario.nombre}
```

### 2. JSP Standard Tag Library (JSTL)

JSTL es una colección de etiquetas JSP que proporciona funcionalidades comunes como iteraciones, condicionales, internacionalización y acceso a bases de datos, sin necesidad de escribir scriptlets.

**Ejemplo:**

```jsp
<c:if test="${usuario.edad >= 18}">
    El usuario es mayor de edad.
</c:if>
```

## Conclusión

La incrustación de código Java en JSP ofrece flexibilidad para generar contenido dinámico en páginas web. Sin embargo, es recomendable limitar el uso de scriptlets y preferir EL y JSTL para un código más limpio y mantenible. Con estas herramientas, los desarrolladores pueden crear aplicaciones web robustas y eficientes con Java y JSP.
