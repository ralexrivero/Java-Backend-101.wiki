# Gestión de Dependencias en Java con Maven y el Archivo pom.xml

---

## Introducción

En el desarrollo de Java, a menudo necesitamos usar bibliotecas externas. Maven es una herramienta de gestión de proyectos que simplifica el proceso de agregar y administrar estas bibliotecas (dependencias). El archivo `pom.xml` en un proyecto Maven es clave para esta gestión.

---

## Objetivos de Aprendizaje

1. Comprender la importancia de Maven y el archivo `pom.xml` en la gestión de dependencias.
2. Aprender a agregar dependencias en `pom.xml`.
3. Resolver problemas comunes relacionados con dependencias no resueltas.

---

## Conceptos Básicos

### ¿Qué es Maven?

Maven es una herramienta de automatización de construcción utilizada principalmente para proyectos Java. Facilita la gestión de dependencias, el ciclo de vida del proyecto, y la construcción y despliegue del mismo.

### El Archivo pom.xml

`pom.xml` es el corazón de un proyecto Maven. Define la estructura del proyecto, dependencias, plugins, y otras configuraciones.

---

## Agregando Dependencias en pom.xml

### Paso 1: Encontrar la Dependencia

Supongamos que necesitas agregar la biblioteca `JUnit` para pruebas unitarias. Primero, busca la dependencia en [Maven Repository](https://mvnrepository.com/).

### Paso 2: Copiar la Dependencia

En Maven Repository, selecciona la versión deseada de `JUnit` y copia las etiquetas `<dependency>` proporcionadas.

### Paso 3: Editar pom.xml

Abre tu archivo `pom.xml` y encuentra la sección `<dependencies>`. Si no existe, créala dentro de la etiqueta `<project>`.

### Paso 4: Pegar la Dependencia

Pega la etiqueta `<dependency>` de `JUnit` dentro de `<dependencies>`.

### Ejemplo de Código

```xml
<project>
  <!-- ... otras configuraciones ... -->

  <dependencies>
    <!-- Dependencia de JUnit -->
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>4.13.1</version>
      <scope>test</scope>
    </dependency>
  </dependencies>
</project>
```

---

## Resolución de Problemas Comunes

### Dependencia No Resuelta

Si encuentras un error de "dependencia no resuelta", sigue estos pasos:

1. **Verifica la Versión:**
   Asegúrate de que la versión de la dependencia en `pom.xml` sea correcta y esté disponible en Maven Repository.

2. **Actualizar Maven Project:**
   En IntelliJ IDEA usca una opción para "Actualizar Proyecto Maven" o "Reimportar todas las dependencias Maven".

3. **Revisar Conexión a Internet:**
   Maven necesita una conexión a Internet para descargar dependencias. Asegúrate de que tu conexión esté activa.

4. **Revisar Configuración del Repositorio:**
   En algunos casos, es posible que necesites configurar un repositorio específico en `pom.xml`.

### Ejemplo de Configuración de Repositorio

```xml
<project>
  <!-- ... otras configuraciones ... -->

  <repositories>
    <repository>
      <id>central</id>
      <url>https://repo.maven.apache.org/maven2</url>
    </repository>
  </repositories>

  <!-- Dependencias -->
</project>
```

---
