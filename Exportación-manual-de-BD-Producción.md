
1. Exportar tablas de mayor tamaño via SSH

`mysqldump --single-transaction --opt --skip-quick --max-allowed-packet=128M --no-tablespaces -u dbuser -p dbname tablename > dump.sql `

Tablas:
- Momento resultado
- Detalle de Momento resultado
- Anexos de Momento resultado


2. Exportar las demás tablas via phpMyAdmin

Nota: Se presenta un error de llave foranea en algunos registros. No afecta el funcionamiento del ambiente dev.

3. Cargar dumps via CLI.

`$ sudo mysql`

`mysql> use dbname;`

`mysql> source path_to_file/file.sql`