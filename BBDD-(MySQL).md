# Bases de Datos
## Tipos de Datos
* **INT** 
* **CHAR** > Datos con la misma longitud siempre vs **VARCHAR** > Datos Dinámicos
* **TEXT** > Descripciones o textos largos y url de ficheros
* **TIMESTAMPS**> fecha y hora actual
## SQL
* Paginación > **LIMIT** 5,3 (fila 5, cantidad 3)
## Java
* Insertar fechas en BBDD > java.**mysql**.date (java.**util**.date en otro caso)
## Claves primarias 
* Clave > Id. autonumérico
## Claves foráneas
**[JUEGO]>-----[CATEGORIA]**  
La tabla juego contiene el atributo **idCategoria** de tipo INT(11).  
Se añade la clave foránea **FK_juego_idCategoria** que referencia a la tabla **CATEGORIA**.  
La columna **idCategoria** de **JUEGO** se referencia con la columna **idCategoria** de la tabla **CATEGORIA**.  
La relación puede ser **RESTRICT** (no se permtien eliminar valores referenciados) o **CASCADE** (se eliminan todos los valores referenciados).
## Otros








# MySQL
## Instalación
Workbench Community:
1. Custom > MySQLServers
2. App > WorkBench
1. Config. en eclipse > dependencies 5.1.47