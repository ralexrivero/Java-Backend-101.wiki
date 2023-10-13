# Responsive

## ¿Que es un sitio web responsive?

Un sitio **web responsivo** (también conocido como "**responsive design**") es un sitio web diseñado para adaptarse automáticamente a diferentes tamaños de pantalla, desde pantallas pequeñas de dispositivos móviles hasta pantallas más grandes de escritorio y portátiles. En otras palabras, el diseño del sitio web responde a las características y dimensiones de la pantalla del dispositivo en el que se está visualizando, permitiendo una experiencia de usuario óptima y fácil de usar sin importar el dispositivo utilizado.

Un sitio **web responsivo** se logra mediante el uso de técnicas de diseño y programación que permiten que los elementos de la página, como texto, imágenes y menús, se ajusten automáticamente a la resolución de la pantalla del dispositivo. Esto significa que el contenido del sitio web se presenta de una manera clara y fácil de navegar, sin tener que hacer zoom o desplazarse horizontalmente para ver todo el contenido.

> Responsive web design es una técnica que usa **CSS** para adaptar el diseño de la pagina basado en el tamaño de la pantalla.

## ¿Por qué es importante un sitio web responsive?

En la actualidad, la mayoría de las personas navegan por Internet utilizando dispositivos móviles, como teléfonos inteligentes y tabletas. De hecho, la mayor parte de las búsquedas en *Google* se realizan desde un dispositivo móvil. Por lo tanto, es esencial que los sitios web se adapten a los diferentes tamaños de pantalla y dispositivos para garantizar una experiencia de usuario óptima.

## ¿Cómo se hace un sitio web responsive?

Existen varias técnicas de diseño y programación que se pueden utilizar para crear un sitio web responsivo. En este curso, nos enfocaremos principalmente en aprender a utilizar la metodología de diseño y programación "*mobile first*", que consiste en diseñar y programar el sitio web para dispositivos móviles primero, y luego agregar estilos y funcionalidades adicionales para pantallas más grandes.

## ¿Qué es el diseño "mobile first"?

El diseño "mobile first" es una metodología de diseño y programación que consiste en diseñar y programar el sitio web para dispositivos móviles primero, y luego agregar estilos y funcionalidades adicionales para pantallas más grandes. Esto significa que el sitio web se diseñará y programará para dispositivos móviles, y luego se agregará código **CSS** para pantallas más grandes.

## Media queries

Las media queries son una técnica de **CSS** que nos permiten aplicar estilos **CSS** diferentes dependiendo de las características de la pantalla del dispositivo. Por ejemplo, podemos aplicar estilos **CSS** diferentes para pantallas más pequeñas, como pantallas de teléfonos inteligentes, y pantallas más grandes, como pantallas de computadoras de escritorio.
Las media queries comienzan con una pregunta, ¿El sitio va a imprimirse? ¿Va a mostrarse en una pantalla? ¿Esa pantalla es de almenos de `1024px`? Entones despliega el contenido aplicando los estilos que se encuentran dentro de la media query que cumpla con la condición.

## ¿Qué es un breakpoint?

Un breakpoint es un punto de interrupción en el que los estilos **CSS** cambian. Por ejemplo, podemos definir un breakpoint en `768px`, lo que significa que los estilos **CSS** cambiarán cuando la pantalla del dispositivo sea de `768px` o más grande.

## ¿Qué es un grid system?

Un grid system es un sistema de rejilla que nos permite organizar los elementos de la página en filas y columnas. Los grid systems nos permiten organizar los elementos de la página de una manera ordenada y fácil de navegar, sin importar el tamaño de la pantalla del dispositivo.

## ¿Qué es un framework **CSS**?

Un framework **CSS** es un conjunto de estilos **CSS** predefinidos que nos permiten crear sitios web responsivos de manera rápida y sencilla. Los frameworks **CSS** nos permiten crear sitios web responsivos sin tener que escribir código **CSS** desde cero.

## ¿Qué es Bootstrap?

Bootstrap es un framework **CSS** que nos permite crear sitios web responsivos de manera rápida y sencilla. Bootstrap es uno de los frameworks **CSS** más populares y se utiliza en la mayoría de los sitios web modernos.

## ¿Qué es un icon font?

Un icon font es un conjunto de iconos que se pueden utilizar en un sitio web. Los icon fonts nos permiten agregar iconos a un sitio web sin tener que utilizar imágenes. Los icon fonts como *FontAwesome*, *Bootstrap icons*, *Google Font Icons*, *Icons8* son fuentes populares para agregar iconos a un sitio web de manera rápida y sencilla.

## Media queries en **CSS**

Primero, crea una clase **CSS** básica para los estilos que deseas aplicar en pantallas grandes. En este ejemplo, utilizaremos la clase `.mi-clase` y le aplicaremos un fondo verde y un tamaño de fuente de `20px`:

```css
.mi-clase {
    background-color: green;
    font-size: 20px;
}
```

Luego, utilizando media queries, aplicaremos estilos diferentes para pantallas más pequeñas.

Por ejemplo, supongamos que deseamos cambiar el tamaño de fuente a `16px` y el color de fondo a azul en pantallas con un ancho máximo de 768 píxeles. Podemos agregar la siguiente media query:

```css
@media screen and (max-width: 768px) {
    .mi-clase {
        background-color: blue;
        font-size: 16px;
    }
}
```

Lo que hemos hecho aquí es especificar que estos estilos solo se aplicarán a pantallas con un ancho máximo de 768 píxeles. Cuando se cumple esta condición, los estilos dentro de la media query se aplican en lugar de los estilos predeterminados de la clase `.mi-clase`.

Puedes agregar cualquier otro estilo adicional dentro de esta media query, lo que te permitirá crear diseños diferentes y adaptados a las diferentes resoluciones de pantalla.

Es importante recordar que los media queries deben ir al final de tu archivo **CSS**, después de todas las reglas de estilo, para que puedan anular las reglas anteriores en caso de que sea necesario.

## Los tres componentes principales de un sitio web responsivo

- Un layout fluido
- Un grid system
- Media queries

Un **layout fluido** es un diseño de página que se adapta automáticamente al tamaño de la pantalla del dispositivo. Un layout fluido se logra mediante el uso de porcentajes en lugar de píxeles para definir el ancho de los elementos de la página.

Un **grid system** es un sistema de rejilla que nos permite organizar los elementos de la página en filas y columnas. Los grid systems nos permiten organizar los elementos de la página de una manera ordenada y fácil de navegar, sin importar el tamaño de la pantalla del dispositivo.

Las **media queries** son una técnica de **CSS** que nos permiten aplicar estilos **CSS** diferentes dependiendo de las características de la pantalla del dispositivo. Por ejemplo, podemos aplicar estilos **CSS** diferentes para pantallas más pequeñas, como pantallas de teléfonos inteligentes, y pantallas más grandes, como pantallas de computadoras de escritorio.