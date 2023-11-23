# Java-Backend-101 wiki

```java
     ██  █████  ██    ██  █████ 
     ██ ██   ██ ██    ██ ██   ██ 
     ██ ███████ ██    ██ ███████ 
██   ██ ██   ██  ██  ██  ██   ██ 
 █████  ██   ██   ████   ██   ██ 
```

## Introducción a Java

### ¿Qué es Java?

Java es un lenguaje de programación de alto nivel ampliamente utilizado en el desarrollo de aplicaciones de software. Fue creado por Sun Microsystems en 1995 y desde entonces ha ganado popularidad debido a su portabilidad y versatilidad. Java es conocido por su capacidad para funcionar en una variedad de plataformas, lo que significa que el código Java puede ejecutarse en diferentes sistemas operativos sin cambios significativos.

### Beneficios de Java

Algunos de los principales beneficios de Java son:

- **Escribir una vez, ejecutar en cualquier lugar:** Java permite escribir código una vez y ejecutarlo en múltiples plataformas, lo que facilita la portabilidad de las aplicaciones. Esto es conocido como el principio *"Write Once, Run Anywhere"* (WORA).

- **Desarrollo de soluciones orientadas a objetos:** Java es un lenguaje orientado a objetos que fomenta la creación de software modular y reutilizable.

- **Sintaxis basada en C y C++:** Java adopta una sintaxis familiar para aquellos que tienen experiencia en lenguajes como `C` y `C++`, lo que facilita la transición.

- **Amplia biblioteca estándar:** Java ofrece una amplia gama de bibliotecas incorporadas que simplifican el desarrollo de aplicaciones y mejoran la productividad.

- **Seguridad:** Java se destaca por sus características de seguridad, lo que lo convierte en una opción sólida para aplicaciones críticas.

- **Soporte para internacionalización:** Java ofrece soporte para el desarrollo de aplicaciones internacionales, lo que facilita la creación de software para audiencias globales.

- **Alto rendimiento:** A pesar de su portabilidad, Java ofrece un alto rendimiento, lo que lo hace adecuado para una amplia variedad de aplicaciones.

- **Uso gratuito:** Java se puede utilizar de forma gratuita, lo que lo hace accesible para desarrolladores y organizaciones de todos los tamaños.

- **Comunidad activa:** Java cuenta con una comunidad activa de desarrolladores que contribuyen al continuo crecimiento y enriquecimiento del ecosistema Java.

#### WORA

[[WORA | 00-WORA]]

### Características Clave de Java

**Orientado a Objetos**: Java es un lenguaje de programación orientado a objetos, lo que significa que se basa en la idea de objetos y clases. Los objetos son instancias de clases y se utilizan para modelar conceptos del mundo real.

**Portabilidad**: El lema de Java es "Escribe una vez, ejecuta en cualquier lugar". Esto significa que el código Java puede compilarse en bytecode y luego ejecutarse en cualquier plataforma que tenga una máquina virtual Java (JVM) disponible.

**Seguro**: Java incorpora características de seguridad para protegerse de vulnerabilidades comunes, como desbordamientos de búfer y acceso no autorizado a la memoria.

**Robusto**: Java está diseñado para ser robusto y manejar automáticamente la gestión de memoria y la recolección de basura, lo que reduce la posibilidad de errores graves.

**Multihebrado**: Java admite la programación multihilo, lo que permite la ejecución simultánea de varias partes de un programa. Esto es útil para aplicaciones que deben manejar tareas concurrentes.

## Configuración del Entorno de Desarrollo

**Paso 1**: Instalación del Kit de Desarrollo de Java (JDK)

Para comenzar a programar en Java, primero debes instalar el Kit de Desarrollo de Java (JDK). El JDK contiene las herramientas necesarias, como el compilador, para escribir y ejecutar programas Java.

Puedes descargar el JDK desde el sitio web oficial de Oracle o utilizar alternativas como OpenJDK, que es una implementación de código abierto del JDK.

**Paso 2**: Configuración de las Variables de Entorno

Después de instalar el JDK, debes configurar las variables de entorno en tu sistema operativo. Esto permitirá que el sistema sepa dónde encontrar las herramientas de desarrollo de Java.

JAVA_HOME: Debes configurar esta variable para que apunte al directorio raíz del JDK. Por ejemplo, si has instalado el JDK en `C:\Program Files\Java\jdk1.8.0_261`, entonces `JAVA_HOME` debe ser `C:\Program Files\Java\jdk1.8.0_261.`

`PATH`: Debes agregar la ruta al directorio bin del JDK a la variable PATH. Esto permitirá que puedas ejecutar comandos como javac y java desde cualquier ubicación en tu sistema.

**Paso 3**: Instalación de un Entorno de Desarrollo Integrado (IDE)
Aunque puedes escribir código Java en un editor de texto simple, es recomendable utilizar un Entorno de Desarrollo Integrado (IDE) para una experiencia de desarrollo más cómoda. Algunos IDE populares para Java incluyen `Eclipse`, `IntelliJ IDEA` y `NetBeans`.

## Secciones

- [[ Conectividad y Performance | 00-Conectividad_performance]]
- [[ Paquetes, sintaxis y librerias | 00-Paquetes_sintaxis_librerias]]
- [[ WORA | 00-WORA]]

- [[ Ediciones Java | 01-Java_Editions ]]
- [[ Java EE | 01-Java_EE ]]
- [[ Java SE | 01-Java_SE ]]

<!-- Tipos de datos  -->
<!-- Variables  -->
<!-- Operadores  -->
- [[Bucle for | 03-Bucle_for]]
<!-- - [ Estructuras de Control | 03-Estructuras-de-Control ] -->
<!-- - [1. Introducción a Java](00-Introduccion-a-Java)
- [2. Variables y Tipos de Datos](01-Variables-y-Tipos-de-Datos)
- [3. Operadores](02-Operadores)
- [4. Estructuras de Control](03-Estructuras-de-Control)
- [5. Arreglos](04-Arreglos)
- [6. Programación Orientada a Objetos](05-Programacion-Orientada-a-Objetos)
- [7. Excepciones](06-Excepciones)
- [8. Entrada y Salida](07-Entrada-y-Salida)
- [9. Colecciones](08-Colecciones)
- [10. Genéricos](09-Generics)
- [11. Anotaciones](10-Anotaciones)
- [12. Concurrencia](11-Concurrencia)
- [13. Expresiones Lambda](12-Expresiones-Lambda)
- [14. Streams](13-Streams) -->

## Cheatsheets

- [[Operadores | CS00-Operadores]]
- [[Arreglos y Cadenas | CS00-Arreglos_Cadenas]]

<!-- - [Java Cheat Sheet](https://www.javatpoint.com/java-cheat-sheet)
- [Java Quick Reference](https://www.dummies.com/programming/java/java-quick-reference/)
- [Java Quick Reference](https://www.tutorialspoint.com/java/java_quick_guide.htm)
- [Java Quick Reference](https://www.cs.cmu.edu/~pattis/15-1XX/common/handouts/ascii.html)

## Referencias

- [Java Tutorial](https://www.javatpoint.com/java-tutorial)
- [Java on Wikipedia](https://en.wikipedia.org/wiki/Java_(programming_language))
- [Java Programming Language](https://docs.oracle.com/javase/tutorial/java/index.html)
- [Java Tutorials](https://docs.oracle.com/javase/tutorial/)
- [Java Guides](https://www.javaguides.net/p/java-tutorial.html) -->

## Frontend

- [[Introduccion|00-intro_es]]
- [[HTML cheatsheet|00-HTML_CS_es]]
- [[CSS cheatsheet|00-CSS_es]]

## Proyecto final

- [[ Guia del proyecto final | 12-Proyecto_final ]]

## IDEs

- [Eclipse](https://www.eclipse.org/)
- [IntelliJ IDEA](https://www.jetbrains.com/idea/)
- [NetBeans](https://netbeans.org/)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Visual Studio](https://visualstudio.microsoft.com/)
- [Android Studio](https://developer.android.com/studio)

## Licencia

[MIT](https://choosealicense.com/licenses/mit/)
