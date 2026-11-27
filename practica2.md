|<div align="center"><img src="./img2/tec2.png" width="130"/></div>|<div align="center"><img src="./img2/itma2.png" width="110"/></div>|

# Práctica 2: Migración de una base de datos en MariaDB

**Institución:** Tecnológico Nacional de Milpa Alta II  
**Materia:** Administración de Bases de Datos  
**Práctica:** Migración de una base de datos 
**Estudiante:** Diana Yareli Perez Martinez  
**Profesor:** Diego Alberto Bollas  
**Fecha:** 26 de noviembre de 2026  

## Introducción

La migración de bases de datos consiste en trasladar de forma íntegra la estructura, los registros, las restricciones y los objetos dependientes (como vistas, rutinas, disparadores y eventos) desde una base de origen hacia una base o servidor de destino. Para garantizar que no haya pérdida ni corrupción de información durante el proceso, es indispensable realizar un respaldo previo, exportar con consistencia transaccional y validar posteriormente los conteos, sumas de comprobación (`CHECKSUM`) y reglas de integridad referencial.

En esta práctica se migra la base de datos `biblioteca` hacia `biblioteca_nueva` en MariaDB sobre Ubuntu (WSL), verificando paso a paso que todos sus elementos se conserven idénticos.

## Desarrollo

### Paso 1. Creación de la base de datos de origen (`biblioteca`)

Se ingresó al cliente de MariaDB y se creó la base de datos `biblioteca` con las tablas `autores` y `libros` (relacionadas mediante llave foránea), sus registros iniciales y la vista `v_libros_autor`:

```bash
mariadb -u root -p
```

```sql
CREATE DATABASE biblioteca;
USE biblioteca;

CREATE TABLE autores (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    pais VARCHAR(50)
);

CREATE TABLE libros (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(150) NOT NULL,
    anio INT,
    autor_id INT NOT NULL,
    FOREIGN KEY (autor_id) REFERENCES autores(id)
);

INSERT INTO autores (nombre, pais) VALUES
('Gabriel Garcia Marquez', 'Colombia'),
('Julio Cortazar', 'Argentina'),
('Octavio Paz', 'Mexico');

INSERT INTO libros (titulo, anio, autor_id) VALUES
('Cien anos de soledad', 1967, 1),
('El amor en los tiempos del colera', 1985, 1),
('Rayuela', 1963, 2),
('El laberinto de la soledad', 1950, 3);

CREATE VIEW v_libros_autor AS
SELECT l.titulo, l.anio, a.nombre AS autor
FROM libros l
JOIN autores a ON a.id = l.autor_id;

SELECT * FROM v_libros_autor;
EXIT;
```
|<div align="center"><img src="./img2/2..2.1.png" /></div>
**Resultado obtenido:** se insertaron 3 autores y 4 libros, y la vista `v_libros_autor` mostró los 4 títulos junto con su autor correspondiente.



### Paso 2. Registro de conteos y Checksum del origen

Antes de migrar, se registraron los valores de referencia de la base de datos `biblioteca` para compararlos al finalizar:

```bash
mariadb -u root -p1234 -e "SELECT COUNT(*) AS autores FROM biblioteca.autores; SELECT COUNT(*) AS libros FROM biblioteca.libros; CHECKSUM TABLE biblioteca.autores, biblioteca.libros;"
```
|<div align="center"><img src="./img2/pso2.2.png" /></div>
**Resultado obtenido:**
- `autores`: `3`
- `libros`: `4`
- `Checksum biblioteca.autores`: `4192191419`
- `Checksum biblioteca.libros`: `1759993422`



### Paso 3. Respaldo previo de seguridad

Como buena práctica previa a cualquier migración, se generó un respaldo completo de `biblioteca` incluyendo la instrucción `CREATE DATABASE`:

```bash
mariadb-dump -u root -p1234 --databases biblioteca > respaldo_previo.sql && ls -lh respaldo_previo.sql
```
|<div align="center"><img src="./img2/paso3.png" /></div>

**Resultado obtenido:** se creó `respaldo_previo.sql` con un tamaño de `4.9K`.

### Paso 4. Exportación de la base de datos para migración

Se exportó la base `biblioteca` **sin** la opción `--databases` para evitar que el archivo `.sql` incluya `CREATE DATABASE biblioteca` y `USE biblioteca`, permitiendo así importarlo en una base con distinto nombre. Además, se incluyeron rutinas, triggers y eventos con consistencia transaccional:

```bash
mariadb-dump -u root -p1234 --single-transaction --routines --triggers --events biblioteca > biblioteca_migracion.sql
```
|<div align="center"><img src="./img2/pas4.png" /></div>

### Paso 5 y Paso 6. Creación de la base de destino e importación

Se creó la base de datos `biblioteca_nueva` y se importó en ella el archivo generado en el paso anterior:

```bash
mariadb -u root -p1234 -e "CREATE DATABASE biblioteca_nueva;"
mariadb -u root -p1234 biblioteca_nueva < biblioteca_migracion.sql
```
|<div align="center"><img src="./img2/pas5.png" /></div>

**Resultado obtenido:** ambos comandos finalizaron sin errores.



### Paso 7. Validación de la migración

#### 7.1 Comparación de conteos y Checksum

```bash
mariadb -u root -p1234 -e "SELECT COUNT(*) AS autores FROM biblioteca_nueva.autores; SELECT COUNT(*) AS libros FROM biblioteca_nueva.libros; CHECKSUM TABLE biblioteca_nueva.autores, biblioteca_nueva.libros;"
```

**Resultado obtenido:**
- `autores`: `3`
- `libros`: `4`
- `Checksum biblioteca_nueva.autores`: `4192191419`
- `Checksum biblioteca_nueva.libros`: `1759993422`

#### 7.2 Verificación de la vista `v_libros_autor`

```bash
mariadb -u root -p1234 -e "SELECT * FROM biblioteca_nueva.v_libros_autor;"
```

**Resultado obtenido:** la vista devolvió exactamente los mismos 4 libros con sus autores.



#### 7.3 Verificación de integridad referencial (clave foránea)

Se intentó insertar un libro con un `autor_id` inexistente para comprobar que la restricción `FOREIGN KEY` se migró correctamente:

```bash
mariadb -u root -p1234 -e "INSERT INTO biblioteca_nueva.libros (titulo, anio, autor_id) VALUES ('Prueba', 2020, 999);"
```

**Resultado obtenido:** `ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (\`biblioteca_nueva\`.\`libros\`, CONSTRAINT \`libros_ibfk_1\` FOREIGN KEY (\`autor_id\`) REFERENCES \`autores\` (\`id\`))`, confirmando que la clave foránea está activa.



#### 7.4 Verificación de estructura (`SHOW CREATE TABLE`)

```bash
mariadb -u root -p1234 -e "SHOW CREATE TABLE biblioteca_nueva.libros\G"
```

**Resultado obtenido:** se confirmó el motor `InnoDB`, la llave primaria (`id`), el índice y la restricción `FOREIGN KEY` (`libros_ibfk_1`) con codificación `utf8mb4`.
|<div align="center"><img src="./img2/pas6.png" /></div>


### Paso 8. Tabla comparativa de resultados

| Comprobación | Origen (`biblioteca`) | Destino (`biblioteca_nueva`) | ¿Coincide? |
| :--- | :---: | :---: | :---: |
| Filas en `autores` | 3 | 3 | Sí |
| Filas en `libros` | 4 | 4 | Sí |
| Checksum `autores` | `4192191419` | `4192191419` | Sí |
| Checksum `libros` | `1759993422` | `1759993422` | Sí |
| Vista `v_libros_autor` funciona | Sí | Sí | Sí |
| Clave foránea activa | Sí | Sí | Sí |

## Conclusiones

1. Exportar sin `--databases` y con las opciones `--single-transaction --routines --triggers --events` permite migrar una base de datos completa hacia otro nombre o servidor manteniendo la consistencia de los datos y todos sus objetos asociados.
2. El uso de `CHECKSUM TABLE` junto con el conteo de registros proporciona una validación matemática rápida y confiable de que los datos en destino son idénticos byte a byte a los del origen.
3. Probar la vista y forzar un error controlado de llave foránea (`ERROR 1452`) garantiza que no solo se migraron los datos, sino también las reglas de negocio e integridad referencial del SGBD.
