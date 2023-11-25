# Anexo: Introducción a JSON

---

## Introducción al JSON

JSON (JavaScript Object Notation) es un formato ligero de intercambio de datos. Es fácil de leer y escribir para humanos y fácil de analizar y generar para máquinas. JSON es ampliamente utilizado en aplicaciones web para el intercambio de datos entre un servidor y un cliente.

---

## Objetivos de Aprendizaje

1. Comprender qué es JSON y para qué se utiliza.
2. Aprender la sintaxis básica de JSON.
3. Crear y leer documentos JSON simples.
4. Entender cómo se aplican los JSON en situaciones del mundo real.

---

## Conceptos Básicos

### ¿Qué es JSON?

JSON es un formato de texto que es completamente independiente del lenguaje, pero utiliza convenciones que son familiares para los programadores de la familia de lenguajes C, incluyendo C, C++, C#, Java, JavaScript, Perl, Python, y muchos otros.

### Características Clave

- **Ligero:** Ideal para el intercambio de datos.
- **Basado en Texto:** Puede ser leído y escrito fácilmente.
- **Estructura Flexible:** Puede representar arrays, objetos, y tipos de datos básicos.

---

## Sintaxis Básica de JSON

### Estructura General

Un documento JSON típicamente consiste en un objeto o un array, compuesto por pares de clave-valor.

### Ejemplo de Documento JSON

```json
{
  "nombre": "Juan Pérez",
  "edad": 30,
  "esEstudiante": true,
  "habilidades": ["Java", "JavaScript", "SQL"]
}
```

### Componentes Clave

- **Objetos:** Delimitados por llaves `{}` y contienen pares de clave-valor.
- **Arrays:** Delimitados por corchetes `[]` y contienen una lista de valores.
- **Valores:** Pueden ser números, cadenas, booleanos, objetos, o arrays.

---

## Analogías del Mundo Real

Imagina JSON como un formulario que llenas. Cada sección del formulario (objeto) tiene preguntas específicas (claves) con sus respectivas respuestas (valores). Algunas preguntas permiten múltiples respuestas (arrays).

---

## Aplicaciones Prácticas

### Uso en APIs y Servicios Web

JSON es comúnmente utilizado como formato para enviar y recibir datos en APIs y servicios web.

### Ejemplo: Datos de Usuario desde una API

```json
{
  "id": 123,
  "nombre": "Ana Gómez",
  "email": "anagomez@example.com"
}
```

### Uso en Configuraciones

JSON también se utiliza para archivos de configuración en diversas aplicaciones y proyectos de desarrollo.

### Ejemplo: Configuración de un Proyecto

```json
{
  "proyecto": "MiAplicacion",
  "version": "1.0.0",
  "dependencias": {
    "express": "^4.17.1",
    "mongoose": "^5.9.10"
  }
}
```

---

## Lectura y Creación de Documentos JSON

### Herramientas Necesarias

- Editor de texto (como Visual Studio Code o Atom).
- Herramientas de validación JSON en línea para verificar la estructura.

### Pasos para Crear un JSON

1. **Abrir un Editor de Texto:** Inicia un editor de texto y crea un nuevo archivo.
2. **Escribir la Estructura JSON:** Utiliza la sintaxis de JSON para escribir tu documento.
3. **Guardar con Extensión .json:** Guarda el archivo con la extensión `.json`.
4. **Validar la Estructura:** Utiliza una herramienta de validación JSON en línea para asegurarte de que la estructura es correcta.

---
