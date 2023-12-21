# JDBC en Java

| Categoría           | Componente        | Descripción                                                                                                                                                          |
|---------------------|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Configuración**   | `Class.forName()` | Carga y registra el driver JDBC. Ejemplo: `Class.forName("com.mysql.cj.jdbc.Driver");`                                                                                |
|                     | `DriverManager`   | Gestiona una lista de drivers de base de datos. Se utiliza para obtener una conexión a la base de datos.                                                              |
| **Conexión**        | `Connection`      | Interfaz que proporciona métodos para interactuar con la base de datos. Para obtener una conexión: `Connection con = DriverManager.getConnection(url, user, password);` |
| **Ejecución**       | `Statement`       | Interfaz utilizada para ejecutar sentencias SQL estáticas. Para crear: `Statement stmt = con.createStatement();`                                                      |
|                     | `PreparedStatement` | Subinterfaz de Statement para ejecutar sentencias SQL precompiladas. Útil para consultas con parámetros.                                                              |
|                     | `ResultSet`       | Representa el resultado de una consulta SQL. Se obtiene a través de `Statement` o `PreparedStatement`.                                                               |
| **Operaciones SQL** | `executeQuery`    | Ejecuta sentencias SELECT y retorna un objeto ResultSet. Ejemplo: `ResultSet rs = stmt.executeQuery("SELECT * FROM table");`                                          |
|                     | `executeUpdate`   | Ejecuta sentencias INSERT, UPDATE, DELETE o DDL y retorna un entero que representa el número de filas afectadas.                                                      |
| **Manejo de Resultados** | `next()`        | Mueve el cursor de ResultSet a la siguiente fila. Retorna `false` si no hay más filas. Ejemplo: `while(rs.next()){...}`                                                |
|                     | `getString`, `getInt`, etc. | Recupera el valor del campo especificado en el actual registro de ResultSet. Ejemplo: `rs.getString("columna")`                                                       |
| **Transacciones**   | `setAutoCommit(false)` | Deshabilita el commit automático de transacciones, permitiendo al desarrollador controlar cuándo se hacen efectivas las modificaciones.                              |
|                     | `commit()`        | Hace efectivas todas las modificaciones realizadas desde el último commit/rollback.                                                                                   |
|                     | `rollback()`      | Deshace todas las modificaciones realizadas desde el último commit/rollback.                                                                                          |
| **Cierre**          | `close()`         | Método para cerrar `ResultSet`, `Statement`, y `Connection` cuando ya no sean necesarios, liberando recursos.                                                         |

### Notas Importantes:
- **Manejo de Excepciones**: Siempre utiliza bloques `try-catch` para manejar `SQLException`.
- **Seguridad**: Utiliza `PreparedStatement` en lugar de `Statement` para proteger contra inyecciones SQL.
- **Recursos**: Asegúrate de cerrar siempre tus recursos (conexiones, declaraciones, conjuntos de resultados) en un bloque `finally` o usando bloques `try-with-resources` para evitar fugas de recursos.
