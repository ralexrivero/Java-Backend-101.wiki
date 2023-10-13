# Media queries

## Viewport

El viewport es la parte visible de la pagina web. Para poder ajustar el contenido de la pagina web a diferentes tamaños de pantalla, es necesario definir el viewport.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

`width=device-width` Esta linea le dice al navegador que el ancho del viewport debe ser igual al ancho de la pantalla del dispositivo.

`initial-scale=1.0` Esta linea le dice al navegador que el zoom inicial debe ser 100%.

## Evaluación de media queries

Las media queries permiten entregar diseños basados en el tipo de medio. Los tipos de medios son `print`, `speech`, `screen`, `tv`, `projection`, `handheld`, `braille` y `tty`. Con la palabra clave `all` se indica que el estilo aplica a todos los tipo de  medios.
Las media queries también pueden ser usadas para detectar características del dispositivo, como la orientación, resolución y ancho de la pantalla.

Actualmente los valores de media son `screen`, `print`, `speech` y `all`. 

```css
@media all and (min-width: 480px) {
  /* Estilos para pantallas con un ancho mayor a 480px */
}
```

### Tabla de evaluación de características a evaluar

| Característica | Descripción |
| --- | --- |
| `width` | Ancho del viewport |
| `height` | Alto del viewport |
| `device-width` | Ancho del dispositivo |
| `device-height` | Alto del dispositivo |
| `orientation` | Orientación del dispositivo. Valores posibles: `landscape` y `portrait` |
| `aspect-ratio` | Relación de aspecto del viewport. Ejemplo: `16/9` |
| `device-aspect-ratio` | Relación de aspecto del dispositivo. Ejemplo: `16/9` |
| `color` | Número de bits por color. Ejemplo: `8` |
| `color-index` | Número de colores en la paleta. Ejemplo: `256` |
| `monochrome` | El numero de bits por pixel en un dispositivo monocromo. Ejemplo: `0` |
| `resolution` | Resolución del dispositivo. Ejemplo: `300dpi` |
| `scan` | Tipo de escaneo del dispositivo. Valores posibles: `progressive` y `interlace` |
| `grid` | Si el dispositivo es una grilla. Valores posibles: `0` y `1` |

```css
@media screen and (min-width: 480px) and (orientation: landscape) {
  /* Estilos para pantallas con un ancho mayor a 480px y orientación horizontal */
}
```

Media query para pantallas de alta densidad como los iPhone Retina.

```css
@media screen and (-webkit-min-device-pixel-ratio: 2),
       screen and (-moz-min-device-pixel-ratio: 2),
       screen and (-o-min-device-pixel-ratio: 2),
       screen and (-ms-min-device-pixel-ratio: 2),
       screen and (min-device-pixel-ratio: 2) {
  /* Estilos para pantallas con una resolución de 2x */
}
```

## Estrategia mobile first

La estrategia *mobile first* es una mentalidad que consiste en diseñar la pagina web primero para dispositivos móviles, creando los estilos para las pantallas más pequeñas, haciendo lo más simple primero y mediante *media queries* sobrescribir los estilos para adaptarlos a pantallas más grandes.

Es una estrategia progresiva de mejora que comienza por lo fundamental de crear un sitio que responde a dispositivos móviles primero.

Las *media queries* *mobile first* comienzan con el prefijo `min-`, lo que significa que el estilo se aplica a pantallas con un ancho mayor o igual al especificado.

> Los estilos más abajo en el archivo sobrescriben los estilos anteriores.

## Breakpoints

Los breakpoints son los puntos (puntos de quiebre), donde cambia el diseño de la pagina web. Los breakpoints se definen con *media queries*.

Los puntos de quiebre

Tabla de breakpoints y dispositivos:

| Orientación | Breakpoint | Descripción | Dispositivos |
| --- | --- | --- | --- |
| Portrait | `240px` | Teléfonos móviles | Nokia S40, S60 |
| Portrait | `320px` | Teléfonos móviles | iPhone, Android, Blackberries |
| Landscape | `320px` | Teléfonos móviles | Nokia S60 |
| Portrait | `480px` | Teléfonos móviles | Teléfonos Android |
| Landscape | `480px` | Teléfonos móviles | iPhone, Android, tablets |
| Portrait | `540px` | Tablets | iPad, HTC |
| Portrait | `600px` | Tablets | Samsung Galaxy Tab, Kindle Fire |
| Portrait | `768px` | Tablets | iPad |
| Portrait | `800px` | Tablets | Samsung Galaxy, Tablets Android |
| Landscape | `800px` | Teléfonos móviles | Dispositivos Android |
| Landscape | `960px` | Tablets | Tablets Android |
| Landscape | `1024px` | Tablets  y escritorio| iPad, Kindle, tablets, escritorio, notebooks |
| Landscape | `1280px` | Teléfonos móviles | Samsung Galaxy, Tablets Android |
| Landscape | `1366px` | Tablets  y escritorio| Escritorios, notebooks |
| Landscape | `1440px` | Tablets  y escritorio| Escritorios, notebooks |

Para aplicar breakpoints en media queries, se utiliza la sintaxis `@media` seguida de una o varias condiciones que se deben cumplir para que se apliquen los estilos correspondientes. Estas condiciones suelen estar basadas en el ancho de la pantalla, y se pueden establecer en `px`, `em`, `rem`, `vw` (viewport width) o `%` (porcentaje).

Ejemplo de brakpoints comunes en una estrategia *mobile first*:

|Dispositivo | Ancho mínimo | Media query
| --- | --- | --- |
| Teléfono móvil en orientación horizontal | 480px | @media screen and (min-width: 480px) |
| Tableta en orientación vertical | 768px | @media screen and (min-width: 768px) |
| Tableta en orientación horizontal | 992px | @media screen and (min-width: 992px) |
| Pantalla de escritorio | 1200px | @media screen and (min-width: 1200px) |

Consejos para establecer breakpoints:

**Contenido**: Al establecer breakpoints, es importante considerar la cantidad y el tipo de contenido que se mostrará en cada tamaño de pantalla. Por ejemplo, en un dispositivo móvil es posible que se quieran ocultar ciertos elementos para que la página sea más legible y fácil de navegar.

**Usabilidad**: Asegúrate de que los breakpoints no solo sean visuales, sino que también mejoren la usabilidad del sitio web en diferentes tamaños de pantalla. Esto incluye cosas como la navegación, los botones y la legibilidad del texto.

**Pruebas** realiza pruebas en diferentes dispositivos: Es importante probar los breakpoints en diferentes dispositivos y tamaños de pantalla para asegurarse de que funcionen correctamente y se vean bien en todas partes.
