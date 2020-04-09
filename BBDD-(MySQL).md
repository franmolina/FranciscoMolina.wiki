# Bases de Datos
## Tipos de Datos comunes
* **INT** 
* **CHAR** > Datos con la misma longitud siempre vs **VARCHAR** > Datos Dinámicos
* **TEXT** > Descripciones o textos largos y url de ficheros
* **DATE**
* **TIME**
* **DATETIME**>  considera valores de fecha y hora en formato:'YYYY-MM-DD HH:MM:SS', el rango soportado: '1000-01-01 00:00:00' a '9999-12-31 23:59:59'
* **TIMESTAMPS**>  También considera valores fecha y hora pero tiene un rango de '1970-01-01 00:00:01' UTC a '2038-01-19 03:14:07' UTC.
* Por defecto se pueden inicializar como **CURRENT_TIMESTAMP**

## SQL
* Paginación > **LIMIT** 5,3 (fila 5, cantidad 3)
## Java
* **JDBC**(sólo): Insertar fechas en BBDD > java.**mysql**.date (java.**util**.date en otro caso)
### Insertando una fecha desde un formulario
	@InitBinder  
	private void initBinder(WebDataBinder binder) {  
		SimpleDateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd");  
		binder.registerCustomEditor(Date.class,  
				new CustomDateEditor(dateFormat, false));  
	}
El formulario devuelve un String cuyo formato de fecha es yyyy-MM-dd.  
`<form:input path="fechaLanzamiento" value="${fechaLanzamiento}" **type="date"** />`  
### Mostrar una fecha
	<fmt:formatDate value="${juego.fechaLanzamiento}" pattern="dd-MM-yyyy" />
	<fmt:formatDate value="${item.fechaAlta}" pattern="dd-MM-yyyy HH:mm:ss" />
### Uso de SimpleDateFormat (De Date a String)
	java.util.Date dt = new java.util.Date();
	java.text.SimpleDateFormat sdf = new java.text.SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
	String currentTime = sdf.format(dt);
### Uso de SimpleDateFormat (De String a Date)
	String string = "January 2, 2010";
	DateFormat format = new SimpleDateFormat("MMMM d, yyyy", Locale.ENGLISH);
	Date date = format.parse(string);
	System.out.println(date); // Sat Jan 02 00:00:00 GMT 2010			


## Claves primarias 
* Clave PK> Id. autonumérico AI,Not Null NN
## Claves foráneas
**[JUEGO]>-----[CATEGORIA]**  
La tabla juego contiene el atributo **idCategoria** de tipo INT(11).  
Se añade la clave foránea **FK_juego_idCategoria** que referencia a la tabla **CATEGORIA**.  
La columna **idCategoria** de **JUEGO** se referencia con la columna **idCategoria** de la tabla **CATEGORIA**.  
La relación puede ser **RESTRICT** (no se permtien eliminar valores referenciados) o **CASCADE** (se eliminan todos los valores referenciados).
## Otros








# MySQL
## Instalación
Instalar el servidor mysql y el workbench https://dev.mysql.com/downloads/installer/
Workbench Community:
1. Custom > MySQLServers
2. App > WorkBench
1. Config. en eclipse > dependencies 5.1.47