# Posicionamiento en CSS

Funcionamiento del  posicionamiento en CSS y cómo podemos usarlo para controlar la ubicación y el flujo de los elementos en una página web.

## 1.1 ¿Qué es el posicionamiento en CSS?

El posicionamiento en CSS es la técnica que permite controlar la ubicación y el flujo de los elementos HTML en una página web. Los elementos se pueden posicionar en relación a su contenedor o a otros elementos en la página.

## 1.2 Tipos de posicionamiento

## Hay cuatro tipos de posicionamiento en CSS: estático, relativo, absoluto y fijo.

1.2.1 Posicionamiento estático

Por defecto, todos los elementos HTML tienen un posicionamiento estático. Esto significa que se colocan en el orden en que aparecen en el HTML y no se pueden mover de su posición original.

## 1.2.2 Posicionamiento relativo

El posicionamiento relativo permite mover un elemento en relación a su posición original. Se puede usar la propiedad `top`, `right`, `bottom` y `left` para ajustar la posición del elemento.

## 1.2.3 Posicionamiento absoluto

El posicionamiento absoluto permite colocar un elemento en cualquier lugar de la página. Se utiliza la propiedad `top`, `right`, `bottom` y `left` para establecer la posición del elemento en relación a su contenedor o a otros elementos en la página.

## 1.2.4 Posicionamiento fijo

El posicionamiento fijo es similar al absoluto, pero el elemento se mantiene en la misma posición incluso cuando se desplaza la página. Se puede usar para elementos como encabezados o menús de navegación que se quieren mantener siempre visibles.

## 1.3 Cómo se aplica el posicionamiento en CSS

El posicionamiento en CSS se aplica utilizando la propiedad `position`. Por ejemplo, para aplicar posicionamiento relativo a un elemento, se utiliza:

```css
.elemento {
  position: relative;
  top: 10px;
  left: 20px;
}
```

## 1.4 Ejemplos prácticos

Para practicar el posicionamiento en CSS, a continuación te presentamos algunos ejemplos:

### 1.4.1 Colocar un elemento en el centro de la pantalla

Para colocar un elemento en el centro de la pantalla, se puede utilizar el posicionamiento absoluto y las propiedades `top` y `left`. Por ejemplo:

```css
.elemento {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}
```

### 1.4.2 Crear un menú de navegación fijo en la parte superior de la página

Para crear un menú de navegación fijo en la parte superior de la página, se puede utilizar el posicionamiento fijo y la propiedad `top`. Por ejemplo:

```css
.menu {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background-color: #333;
  color: #fff;
  padding: 10px;
}
```

### 1.4.3 Crear una caja con una imagen de fondo que ocupe todo el ancho de la pantalla

Para crear una caja con una imagen de fondo que ocupe todo el ancho de la pantalla, se puede utilizar el posicionamiento relativo y la propiedad `background-size`. Por ejemplo:

```css
.caja {
position: relative;
background-image: url('imagen.jpg');
background-size: cover;
height: 500px;
}
```

En este ejemplo, la imagen de fondo se ajustará automáticamente al ancho de la pantalla sin deformarse, gracias a la propiedad `background-size` con valor `cover`. La altura de la caja se establece a `500px` para darle una altura específica.

## 2 Propiedades relacionadas con el posicionamiento de elementos en CSS:

## `top`, `right`, `bottom`, `left`

Estas propiedades especifican la distancia entre el borde superior, derecho, inferior e izquierdo del elemento y el borde superior, derecho, inferior e izquierdo del contenedor posicionado. Estas propiedades sólo tienen efecto cuando el valor de position es `absolute`, `fixed`, o `sticky`.

## z-index

Esta propiedad especifica el orden de apilamiento de los elementos posicionados. Un elemento con un valor de `z-index` mayor se superpondrá a uno con un valor menor. Sólo tiene efecto en elementos cuyo valor de position es `absolute`, `fixed`, o `sticky`.

## float

Esta propiedad especifica si un elemento debe flotar a la izquierda o a la derecha de su contenedor. A menudo se utiliza para crear diseños de varias columnas. Cuando se usa junto con position: absolute, el elemento flotante se posiciona en relación a los elementos no flotantes en el contenedor.

## clear

Esta propiedad especifica si un elemento debe estar debajo (`clear: both`) o al lado (`clear: left` o `clear: right`) de los elementos flotantes en su contenedor.

## clip

Esta propiedad especifica un recorte (clipping) rectangular para un elemento posicionado. Sólo tiene efecto cuando el valor de position es `absolute` o `fixed`.

## overflow

Esta propiedad especifica cómo manejar el contenido que desborda el área de contenido de un elemento. Puede tomar los valores `visible`, `hidden`, `scroll`, o `auto`.

## transform

Esta propiedad permite transformar un elemento en diferentes formas (por ejemplo, rotar, escalar, sesgar, etc.). Puede ser muy útil para crear efectos interesantes en el diseño.

## 3 Ejemplos de posicionamiento en CSS

### Posicionamiento relativo

Este ejemplo muestra cómo utilizar `position: relative` para desplazar un elemento desde su posición original. En este caso, se mueve el elemento 20 píxeles hacia abajo y 10 píxeles hacia la derecha.

```css
.box {
  position: relative;
  top: 20px;
  left: 10px;
}
```

### Posicionamiento absoluto

Este ejemplo muestra cómo utilizar position: absolute para colocar un elemento en una posición específica dentro de su contenedor. En este caso, se coloca el elemento en la esquina superior derecha del contenedor.

```css
.container {
  position: relative;
}

.box {
  position: absolute;
  top: 0;
  right: 0;
}
```

### Posicionamiento fijo

Este ejemplo muestra cómo utilizar position: fixed para colocar un elemento en una posición fija en la ventana del navegador. En este caso, se coloca el elemento en la esquina inferior derecha de la ventana.

```css
.box {
  position: fixed;
  bottom: 0;
  right: 0;
}
```

### Posicionamiento pegajoso

Este ejemplo muestra cómo utilizar `position: sticky` para hacer que un elemento se pegue a la parte superior o inferior de su contenedor cuando se desplaza. En este caso, se hace que el elemento se pegue a la parte superior de su contenedor cuando se desplaza hasta el límite superior del contenedor.

```css
.box {
position: sticky;
top: 0;
}
```
