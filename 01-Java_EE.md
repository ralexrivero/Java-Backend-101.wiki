## 3. Java EE API

Java EE proporciona una amplia variedad de APIs (Interfaces de Programación de Aplicaciones) que permiten a los desarrolladores crear aplicaciones empresariales robustas y escalables. Estas APIs simplifican la interacción con componentes y servicios clave en el entorno empresarial. A continuación, se describen algunas de las APIs más importantes incluidas en Java EE:

### - JDBC Core API

**JDBC (Java Database Connectivity)** Core API es una API fundamental que permite a las aplicaciones Java interactuar con bases de datos relacionales. Proporciona métodos para establecer conexiones con bases de datos, ejecutar consultas SQL, recuperar y modificar datos. JDBC es esencial para el acceso a bases de datos y el mapeo objeto-relacional (ORM) en aplicaciones Java EE.

### - RMI-IIOP API

**RMI-IIOP (Remote Method Invocation over Internet Inter-Orb Protocol)** API permite la comunicación remota entre objetos en aplicaciones distribuidas. Utiliza el protocolo IIOP para la comunicación, lo que lo hace compatible con CORBA (Common Object Request Broker Architecture). Esta API facilita la creación de aplicaciones distribuidas y la invocación de métodos en objetos remotos.

### - JNDI API

**JNDI (Java Naming and Directory Interface)** API proporciona un mecanismo para buscar y acceder a recursos y servicios en un entorno Java EE. Se utiliza comúnmente para la búsqueda de recursos de base de datos, objetos EJB y otros componentes empresariales. JNDI facilita la configuración y el acceso dinámico a recursos en aplicaciones empresariales.

### - JDBC Extensions 2.0

La extensión JDBC 2.0 mejora las capacidades de JDBC Core API al proporcionar características adicionales, como manipulación de blobs (objetos binarios grandes), soporte para tipos de datos avanzados y más. Esta extensión hace que sea más eficiente interactuar con bases de datos complejas y avanzadas.

### - EJB (Enterprise JavaBeans)

**EJB (Enterprise JavaBeans)** es una API fundamental en Java EE que permite a los desarrolladores crear componentes empresariales reutilizables y administrados por el servidor. Los EJBs encapsulan la lógica empresarial y proporcionan servicios como transacciones, seguridad y administración. Hay tres tipos de EJBs: Session Beans, Entity Beans y Message-Driven Beans.

### - Servlet API

**Servlet API** es una API que simplifica el desarrollo de aplicaciones web en Java EE. Los servlets son componentes Java utilizados para crear aplicaciones web dinámicas. Esta API permite la creación de servlets que gestionan solicitudes web y generan respuestas dinámicas, como páginas web y servicios RESTful.

### - JSP (Java Server Pages)

**JSP (Java Server Pages)** es una tecnología que permite la creación de páginas web dinámicas utilizando código Java incrustado en documentos HTML. JSP simplifica la creación de interfaces de usuario web interactivas y permite la separación de la lógica de presentación y la lógica de negocios.

### - JMS (Java Message Service)

**JMS (Java Message Service)** API es esencial para la mensajería asíncrona en aplicaciones empresariales. Permite la comunicación entre componentes empresariales a través de mensajes, lo que facilita la integración de sistemas y la gestión de colas de mensajes.

### - JTA (Java Transaction API)

**JTA (Java Transaction API)** es una API que facilita la gestión de transacciones en aplicaciones empresariales. Permite la definición y el control de transacciones distribuidas, garantizando la integridad de los datos en entornos empresariales complejos.

### - JavaMail

**JavaMail** API es utilizada para enviar y recibir correos electrónicos desde aplicaciones empresariales. Proporciona una interfaz para interactuar con servidores de correo y manipular mensajes de correo electrónico.

### - Java Action Framework (JAF)

**Java Action Framework (JAF)** se enfoca en el manejo de tipos MIME (Multipurpose Internet Mail Extensions) en aplicaciones Java. Permite la manipulación y gestión de archivos MIME, incluidos archivos adjuntos y contenido multimedia en correos electrónicos y otros tipos de datos.

### - JAXP (Java API for XML Parsing)

**JAXP (Java API for XML Parsing)** es una API utilizada para analizar y procesar documentos XML en aplicaciones Java. Facilita la lectura y escritura de datos XML, lo que es fundamental para la integración de sistemas y el intercambio de datos.

### - Java Connector Architecture (JCA)

**Java Connector Architecture (JCA)** es una especificación que define cómo se deben gestionar las conexiones a sistemas empresariales externos, como bases de datos y sistemas de mensajería. Proporciona una forma estandarizada de interactuar con recursos externos desde aplicaciones Java EE.

### - JAAS (Java Authentication and Authorization Service)

**JAAS (Java Authentication and Authorization Service)** es una API que se utiliza para autenticar y autorizar usuarios en aplicaciones empresariales. Permite definir políticas de seguridad y controlar el acceso a recursos protegidos.

Estas APIs son componentes fundamentales de Java EE y permiten a los desarrolladores crear aplicaciones empresariales completas y altamente funcionales. Cada API aborda aspectos específicos del desarrollo empresarial, desde el acceso a bases de datos hasta la seguridad y la comunicación remota. Java EE proporciona un conjunto completo de herramientas para abordar los desafíos del mundo empresarial.