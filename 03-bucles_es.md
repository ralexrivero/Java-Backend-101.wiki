# Bucles

## Bucle for

El bucle for se utiliza para repetir un bloque de código un número específico de veces. La sintaxis es la siguiente:

```javascript
for (inicialización; condición; incremento) {
  // bloque de código a repetir
}
```

```javascript
for (let i = 0; i < 5; i++) {
  console.log("El valor de i es: " + i);
}
```

En este ejemplo, el bucle for se ejecutará 5 veces, ya que la condición es `i < 5`. La variable i se inicializa en 0 y se incrementa en 1 en cada iteración del bucle.

## Bucle for in

El bucle for in se utiliza para iterar sobre las propiedades de un objeto. La sintaxis es la siguiente:

```javascript
for (variable in objeto) {
  // bloque de código a repetir
}
```

```javascript
const persona = {nombre: "Juan", apellido: "Pérez", edad: 30};

for (let propiedad in persona) {
  console.log(propiedad + ": " + persona[propiedad]);
}
```

En este ejemplo, el bucle `for in` se utiliza para iterar sobre las propiedades del objeto persona e imprimir su valor en la consola.

## Bucle foreach

El bucle `foreach` se utiliza para iterar sobre los elementos de un array. La sintaxis es la siguiente:

```javascript
array.forEach(function(elemento) {
  // bloque de código a repetir
});
```

```javascript
const numeros = [1, 2, 3, 4, 5];

numeros.forEach(function(numero) {
  console.log("El número es: " + numero);
});
```

En este ejemplo, el bucle `foreach` se utiliza para imprimir cada uno de los elementos del array numeros.

## Bucle while

El bucle while se utiliza para repetir un bloque de código mientras se cumpla una condición. La sintaxis es la siguiente:

```javascript
while (condición) {
  // bloque de código a repetir
}
```

```javascript
let i = 0;

while (i < 5) {
  console.log("El valor de i es: " + i);
  i++;
}
```

En este ejemplo, el bucle `while` se ejecutará mientras que la variable i sea menor que 5. En cada iteración del bucle, se imprimirá en la consola el valor de i.

## Bucle do while

El bucle do while se utiliza para repetir un bloque de código mientras se cumpla una condición, el codigo se ejecutara almenos una vez. La sintaxis es la siguiente:

```javascript
do {
  // bloque de código a repetir
} while (condición);
```

```javascript
let i = 0;

do {
  console.log("El valor de i es: " + i);
  i++;
} while (i < 5);
```
