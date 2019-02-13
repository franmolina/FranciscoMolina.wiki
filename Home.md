# Java SPRING MVC
## Eclipse Shortcuts
* Format: Ctrl + Shift + F
* Rename: Alt + Shift + R
* Imports: Ctrl + Shift + O
* Comments: Ctrl + 7
* JavaDoc: /** + Enter
* {@link Class}
* {@code true}
## Eclipse Config
* Eclipse Oxygen Java EE Developers + JDK8
* TomCat 64 bits 9.0.13 (si no se usa Spring Boot)
* Ancho del código permitido: Java > Formatter > LineWrapper (90)
* Nomenclatura paquetes inversa: es.empresa.nombrePaquete
## Maven
* [Spring Initialzr](https://start.spring.io/)
* Covertir en proyecto Maven: Configure > Covert to Maven Proyect
* Config: pom.xml >> https://mvnrepository.com/ <dependencies> maven mysql jdbc driver, maven JSTL + taglib
* Recuperar config: Maven > Update
## Plugin GIT Eclipse
* Windows > Perspective > GIT > Clone
* Proyect > Team > Share Proyect > Commit and Push
## App Web (servidor Tomcat NO incrustado)
* TomCat: Window > Preferences > Server > Runtime envir. > Add TomCat
### Dynamic Web Project
 * src > new Servlet
 * webContent > new JSP
 * Propiedades > Target Runtime > TomCat
 * Window > WebBrowser
## Tests
### jUnit (ver SpringMVCBoot)
 * new > jUnit test case
 * daoTest > BBDD en memoria (dependecia > org.hsqldb)
### Mockito (ver SpringMVCSecurity)
 * Test Mockito Controlador
 * @MockBean > configurar un DAO falso
 * mockMVC
## Spring Security
 * Dependencia en pom.xml
 * Formularios especiales "username"/"password"
 * Archivo WebSecurityConfig
 * Enviar un param ?error es no null
 * Guarda automaticamente la sesión
 * Botón desconectar > <sec:authorize+"isAuth..."
 * UsusarioDetails + sesion de usuario
## Anotaciones
### DaoImpl
 * Cabecera > @Repository
 * Cuerpo > @AutoWired SessionFactory
### ServiceImpl
 * Cabecera > @Service , @Transactional
 * Cuerpo > @AutoWired dao , BBDD update > @Transactional(...)
## Enlaces
* http://localhost:8080/
* https://www.baeldung.com
* https://spring.io/
* [Spring Initialzr](https://start.spring.io/)
* https://docs.oracle.com/javase/8/docs/api/
* https://www.w3schools.com/
* https://jqueryui.com/
* https://getbootstrap.com/docs/4.1/getting-started/introduction/
* http://google.github.io/material-design-icons/
* https://stackoverflow.com/
* https://codepen.io/#
## MVC y Validaciones
1. Vista (HTML5 y JavaScript)
2. Controlador (jpa validator > DAO)
3. Servicios
4. DAO (anotaciones @)
5. BBDD

