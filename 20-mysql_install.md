# Lección Consolidada: Instalación y Configuración de MySQL en Windows

Esta lección te guiará a través de la instalación de MySQL en Windows usando la línea de comandos y un archivo ZIP, configuración de las variables de entorno para facilitar su uso, y la recuperación y configuración de la contraseña del usuario root.

## Parte 1: Instalación de MySQL

### Paso 1: Descarga e Instalación

1. **Descarga MySQL**:
   - Ve a [https://dev.mysql.com/downloads/mysql/](https://dev.mysql.com/downloads/mysql/).
   - Elige la versión para Windows: "Windows (x86, 64-bit), ZIP Archive".
   - Descarga el archivo y crea una carpeta en `C:\mysql`.
   - Descomprime el archivo en `C:\mysql`.

2. **Inicializa la Base de Datos**:
   - Abre la línea de comandos y navega a `C:\mysql`.
   - Ejecuta `C:\mysql\mysql-8.0\bin\mysqld --initialize-insecure` (ajusta la ruta según tu versión).

3. **Instala MySQL como Servicio**:
   - En la misma ventana de comandos, ejecuta `C:\mysql\mysql-8.0\bin\mysqld --install`.

4. **Inicia el Servicio de MySQL**:
   - Escribe `net start mysql`.

### Paso 2: Configuración del Usuario y Contraseña

1. **Conéctate a MySQL**:
   - Ejecuta `C:\mysql\mysql-8.0\bin\mysql -u root`.

2. **Establece una Nueva Contraseña**:
   - Dentro de MySQL, ejecuta `ALTER USER 'root'@'localhost' IDENTIFIED BY 'TuNuevaContraseña';`.

3. **Actualiza los Privilegios**:
   - Ejecuta `FLUSH PRIVILEGES;`.

## Parte 2: Configurar Variables de Entorno

1. **Edita las Variables de Entorno**:
   - Haz clic derecho en 'Este PC' > 'Propiedades' > 'Configuración avanzada del sistema' > 'Variables de entorno'.
   - Bajo 'Variables del sistema', encuentra y edita `Path`.
   - Agrega la ruta `C:\mysql\mysql-8.0\bin` a la lista.

2. **Verifica la Configuración**:
   - Abre una nueva ventana de comandos.
   - Prueba acceder a MySQL con `mysql -u root -p`.

## Parte 3: Recuperar la Contraseña desde el Archivo de Registro

Si inicializaste MySQL con la opción `--initialize`, sigue estos pasos para recuperar la contraseña temporal:

1. **Encuentra el Archivo de Registro**:
   - Ubicado en `C:\mysql\mysql-8.0\data`, busca un archivo que termina en `.err`.

2. **Abre el Archivo de Registro**:
   - Usa un editor de texto para abrir el archivo y busca una línea con la contraseña temporal para 'root@localhost'.

3. **Cambia la Contraseña**:
   - Conéctate a MySQL con la contraseña temporal.
   - Ejecuta `ALTER USER 'root'@'localhost' IDENTIFIED BY 'TuNuevaContraseña';`.
   - Ejecuta `FLUSH PRIVILEGES;`.
