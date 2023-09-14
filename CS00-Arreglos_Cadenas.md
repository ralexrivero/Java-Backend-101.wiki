# Cheat Sheet: Arreglos y Cadenas en Java

| **Concepto/Tema**               | **Descripción**                                                                                     | **Ejemplo en Java**                             |
|---------------------------------|-----------------------------------------------------------------------------------------------------|------------------------------------------------|
| **Arreglos**                    |                                                                                                     |                                                |
| Declaración de Arreglos         | Define un arreglo sin asignarle valores.                                                            | `int[] numeros;`                               |
| Inicialización de Arreglos      | Asigna valores a un arreglo ya declarado o declara e inicializa al mismo tiempo.                    | `numeros = new int[5];`<br>`int[] otrosNumeros = {1, 2, 3, 4, 5};`|
| Acceso a Elementos              | Accede a un elemento específico del arreglo mediante su índice.                                     | `int primerNumero = numeros[0];`               |
| **Cadenas (clase String)**      |                                                                                                     |                                                |
| Creación de Cadenas             | Declara e inicializa una cadena.                                                                    | `String saludo = "¡Hola, estudiantes!";`       |
| Longitud de una Cadena          | Obtiene el número de caracteres en una cadena.                                                      | `int longitud = saludo.length();`              |
| Conversión a Mayúsculas         | Convierte todos los caracteres de una cadena a mayúsculas.                                         | `String enMayusculas = saludo.toUpperCase();`  |
| Reemplazo en una Cadena         | Reemplaza una palabra o caracter en una cadena.                                                     | `String nuevoSaludo = saludo.replace("Mundo", "Java");`|
| Subcadena                       | Extrae una parte de la cadena basada en índices.                                                    | `String sub = saludo.substring(0, 4);  // "Hola"`|
| Concatenación de Cadenas        | Une dos o más cadenas.                                                                              | `String completo = saludo + " a todos!";`      |

---
