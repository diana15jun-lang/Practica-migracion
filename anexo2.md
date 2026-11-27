# Anexo: Investigación de términos y herramientas de migración en MariaDB

## 1. Conceptos fundamentales

### Migración de bases de datos
Proceso de mover una base de datos (esquema, registros, índices, vistas y lógica almacenada) de una ubicación, nombre, versión o servidor a otro, asegurando su disponibilidad e integridad tras el traslado.

### Integridad referencial y Clave foránea (`FOREIGN KEY`)
Regla que garantiza que las relaciones entre tablas permanezcan consistentes: no permite insertar en una tabla hija (`libros`) una referencia a un registro que no existe en la tabla padre (`autores`). En MariaDB, intentar violar esta regla devuelve el error `ERROR 1452 (23000)`.

### Vista (`VIEW`)
Tabla virtual definida a partir de una consulta `SELECT` almacenada en el SGBD (por ejemplo `v_libros_autor`). No almacena datos físicos propios, sino que simplifica consultas complejas con `JOIN` y restringe la exposición directa de tablas base.

### Suma de comprobación (`CHECKSUM TABLE`)
Instrucción de MariaDB que calcula un valor numérico basado en la estructura y contenido de todas las filas de una tabla. Si el checksum del origen y del destino coinciden exactamente, se confirma que no hubo alteraciones ni pérdidas durante la migración.

### Consistencia transaccional 
Capacidad de exportar el estado completo de una base de datos correspondiente a un único instante en el tiempo, evitando inconsistencias cuando hay transacciones concurrentes.

## 2. Herramientas y opciones utilizadas

| Herramienta / Opción | Descripción |
| :--- | :--- |
| `mariadb-dump` | Utilidad de línea de comandos para exportar bases de datos MariaDB a archivos `.sql`. |
| `--single-transaction` | Toma una instantánea consistente en tablas InnoDB sin bloquear el servicio durante la exportación. |
| `--routines` | Incluye procedimientos almacenados y funciones en el respaldo o migración. |
| `--triggers` | Incluye disparadores (*triggers*) asociados a las tablas exportadas. |
| `--events` | Incluye eventos programados del planificador de MariaDB. |
| `--databases` | Añade `CREATE DATABASE` y `USE` en el archivo `.sql`; se omite cuando se desea importar en una base con otro nombre. |
| `CHECKSUM TABLE` | Genera el identificador numérico de verificación para comparar tablas entre origen y destino. |
| `SHOW CREATE TABLE ... \G` | Muestra la sentencia SQL exacta con la que fue creada una tabla (columnas, tipos, llaves foráneas, motor y codificación) en formato vertical (`\G`). |
| `scp` *(Secure Copy)* | Herramienta de terminal sobre SSH utilizada para copiar archivos `.sql` de forma segura entre dos servidores distintos cuando la migración es remota. |
