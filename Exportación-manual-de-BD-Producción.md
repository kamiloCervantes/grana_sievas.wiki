
1. Exportar tablas de mayor tamaño via SSH

`mysqldump --single-transaction --opt --skip-quick --max-allowed-packet=128M --no-tablespaces -u dbuser -p dbname tablename > dump.sql `

Tablas:
- Momento resultado
- Detalle de Momento resultado
- Anexos de Momento resultado


2. Exportar las demás tablas via phpMyAdmin

Nota: Se presenta un error de llave foranea en algunos registros. No afecta el funcionamiento del ambiente dev.

3. Limpiar tablas

`SET FOREIGN_KEY_CHECKS = 0;
SET GROUP_CONCAT_MAX_LEN=32768;
SET @tables = NULL;
SELECT GROUP_CONCAT('`', table_name, '`') INTO @tables
  FROM information_schema.tables
  WHERE table_schema = (SELECT DATABASE());
SELECT IFNULL(@tables,'dummy') INTO @tables;
SET @tables = CONCAT('DROP TABLE IF EXISTS ', @tables);
PREPARE stmt FROM @tables;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
SET FOREIGN_KEY_CHECKS = 1;`

4. Cargar dumps via CLI.

`$ sudo mysql`

`mysql> use dbname;`

`mysql> source path_to_file/file.sql`