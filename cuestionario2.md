# Cuestionario: Migración de una base de datos en MariaDB

## 1. ¿Por qué se hace un respaldo antes de migrar?

Porque ante cualquier fallo durante el proceso (corte de energía, error de sintaxis, interrupción de red o sobrescritura accidental de la base de origen), el respaldo previo (`respaldo_previo.sql`) garantiza un punto de retorno seguro para restaurar el sistema a su estado original sin pérdida de información.

## 2. ¿Para qué sirve la opción `--single-transaction`?

Sirve para obtener una copia consistente de todas las tablas transaccionales (como **InnoDB**) iniciando una sola transacción antes de exportar, **sin bloquear** las lecturas ni las escrituras de otros usuarios mientras se genera el archivo `.sql`.

## 3. ¿Qué diferencia hay entre exportar con y sin `--databases`?

- **Con `--databases`:** incluye en el archivo `.sql` las sentencias `CREATE DATABASE <nombre>` y `USE <nombre>`, lo que obliga a restaurar la base con su nombre original (útil para respaldos).
- **Sin `--databases`:** omite `CREATE DATABASE` y `USE`, exportando únicamente las tablas, vistas y datos; esto permite importar el contenido dentro de una base nueva con un nombre diferente (como `biblioteca_nueva`).

## 4. ¿Qué dos pruebas permiten confirmar que los datos migraron sin pérdidas?

1. **Comparación de conteos (`SELECT COUNT(*)`):** verifica que el número total de filas en cada tabla del destino coincida con el origen (3 autores y 4 libros).
2. **Comparación de sumas de comprobación (`CHECKSUM TABLE`):** calcula un valor numérico único por tabla (`4192191419` para `autores` y `1759993422` para `libros`) para confirmar que el contenido exacto de los registros es idéntico en ambas bases.

## 5. Si el destino estuviera en otro servidor, ¿qué paso adicional sería necesario?

Sería necesario **transferir el archivo exportado** (`biblioteca_migracion.sql`) desde el servidor de origen hacia el servidor de destino antes de importarlo —por ejemplo mediante `scp`, `rsync` o `SFTP`— y asegurarse de tener acceso de red/usuario administrador en el servidor destino para crear la base e importar el `.sql`.
