# Fluid Layouts

Un layout fluido es un layout que se adapta al tamaño de la pantalla del dispositivo usando porcentajes y unidades relativas.

En los *diseños fluidos*, *fluid layouts* o *diseños líquidos* el área y las columnas de la página se hacen más anchas o más estrechas para llenar el espacio disponible en la ventana del navegador. En otras palabras todo fluye según el comportamiento por defecto del navegador. No hay un intento de controlar el ancho del contenido o los saltos de líneas y el texto fluye de manera natural.

El diseño fluido son parte de la filosofía de diseño *responsive web design* o *diseño web adaptable*.

Ventajas y desventajas de un diseño fluido

| Ventajas | Desventajas |
|----------|-------------|
| El diseño fluido es fácil de implementar. | El diseño fluido no es tan preciso como un diseño fijo. |
| Mantienen la naturaleza del medio | En monitores grandes, el largo de las líneas de texto puede ser incomodo para leer. |
| Evitar los espacios en blanco ya que el texto llena el espacio | Es menos predecible el comportamiento del texto. |
| En sitios de escritorio el usuario puede controlar el ancho de la ventana y el contenido | Es más difícil de controlar el espacio en blanco |
| No hay barras de desplazamiento horizontales | Se requieren más cálculos para las medidas |

## Cómo se crean los diseños fluidos

Un diseño fluido se crea utilizando medidas con valores porcentuales. Otra opción es omitir el valor `width` el cual tomara el valor `width: auto`.

```css
main {
  width: 70%;
  margin-right: 5%;
  float: left;
  background: lime;
}

aside {
  width: 25%;
  float: left;
  background: orange;
}
```

```html
