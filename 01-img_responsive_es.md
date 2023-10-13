# imágenes flexibles y responsivas

## Imágenes flexibles

Es fácil hacer que las imágenes se reduzcan al tamaño de su contenedor con la siguiente regla de **CSS**:

```css
img {
  max-width: 100%;
}
```

Aunque la solución es simple de aplicar el problema principal con las imágenes en dispositivos móviles es si estamos sirviendo una imagen de un tamaño mayor al que el dispositivo necesita, lo que significa transferir datos innecesarios.

## Imágenes responsivas

El objetivo es descargar solo la imagen del tamaño apropiado para las dimensiones del dispositivo. Evitando así descargar datos innecesarios. Además no siempre queremos que la imagen se reduzca proporcionalmente para un dispositivo de pantalla más pequeña, en algunos casos puede ser preferible usar una imagen diferente que ha sido recortada para mostrar los detalles más importantes en dimensiones menores.

Para lograr esto podemos usar la etiqueta `<picture>` y la etiqueta `<source>` para especificar diferentes imágenes para diferentes tamaños de pantalla.

```html
<picture>
  <source media="(min-width: 650px)" srcset="img_pink_flowers.jpg">
  <source media="(min-width: 465px)" srcset="img_white_flower.jpg">
  <img src="img_orange_flowers.jpg" alt="Flowers">
</picture>
```
