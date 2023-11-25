# Instalación y configuración de Tomcat

Para instalar y configurar Apache Tomcat en un entorno Windows y utilizarlo con IntelliJ IDEA para el desarrollo de servlets, sigue estos pasos:

## Paso 1: Descargar Apache Tomcat

1. **Visita el Sitio Web Oficial de Tomcat:**
   - Ve a [Apache Tomcat](https://tomcat.apache.org/) y elige la versión que deseas descargar. Para propósitos de aprendizaje, una versión reciente como Tomcat 10 será adecuada.

2. **Descargar el Archivo Zip:**
   - En la sección de descargas, selecciona la versión correspondiente a tu sistema operativo Windows, que generalmente será un archivo `.zip`.

3. **Extracción del Archivo:**
   - Una vez descargado, extrae el contenido del archivo `.zip` en una ubicación de tu elección en tu computadora, como `C:\Apache\Tomcat`.

### Paso 2: Configuración de Tomcat en Windows

1. **Verificar Java:**
   - Asegúrate de que Java esté instalado en tu sistema. Puedes verificarlo abriendo la línea de comandos y escribiendo `java -version`.

2. **Configurar Variables de Entorno (Opcional):**
   - Puede ser útil configurar la variable de entorno `CATALINA_HOME` para apuntar al directorio donde extrajiste Tomcat.
   - Ve a "Configuración del sistema" → "Variables de entorno" y crea una nueva variable de entorno llamada `CATALINA_HOME` con la ruta del directorio de Tomcat.

### Paso 3: Configuración de Tomcat en IntelliJ IDEA

1. **Abrir IntelliJ IDEA:**
   - Inicia IntelliJ IDEA y abre tu proyecto.

2. **Configurar el Servidor Tomcat:**
   - Ve a "Run" → "Edit Configurations".
   - Haz clic en el signo "+" y selecciona "Tomcat Server" → "Local".
   - En la pestaña "Server", configura la ruta de Tomcat en el campo "Tomcat Home".

3. **Configurar el Artefacto de Despliegue:**
   - En la misma ventana de configuración, ve a la pestaña "Deployment".
   - Haz clic en el signo "+" y selecciona "Artifact...".
   - Elige el artefacto de tu proyecto que deseas desplegar, como un archivo `.war`.

4. **Aplicar y Guardar Configuraciones:**
   - Haz clic en "Apply" y luego en "OK" para guardar la configuración.

### Paso 4: Ejecutar y Probar

1. **Iniciar Tomcat:**
   - Haz clic en el botón "Run" (icono de play) en la configuración de Tomcat que acabas de crear.
   - Esto iniciará el servidor Tomcat y desplegará tu aplicación.

2. **Probar la Aplicación:**
   - Abre un navegador y ve a `http://localhost:8080` (o el puerto configurado).
   - Navega a tu aplicación o servlet para probar su funcionamiento.

### Consejos Adicionales

- **Verificar Puertos:** Asegúrate de que el puerto configurado para Tomcat (usualmente 8080) no esté siendo utilizado por otra aplicación.
- **Logs de Tomcat:** Si encuentras problemas, revisa los logs de Tomcat ubicados en el directorio `logs` dentro de la carpeta de Tomcat para obtener más información.
- **Documentación de Tomcat:** Para configuraciones más avanzadas o específicas, consulta la documentación oficial de Tomcat en el mismo sitio web de donde lo descargaste.

### Nota

Con estos pasos seria suficiente para poder desplegar tus servlets y probarlos
