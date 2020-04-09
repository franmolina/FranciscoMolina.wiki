# Eclipse
## Shortcuts
* Buscar llamadas de un método: Ctrl + Shift + G
* Comprobar valor: Ctrl + I
* syso + Ctrl + SpaceBar
* Format: Ctrl + Shift + F
* Imports: Ctrl + Shift + O
* Rename: Alt + Shift + R
* Comments: Ctrl + 7
* Search: Ctrl + H (busca o reemplaza cualquier texto en el proyecto o workspace)
* Buscar ficheros: Ctrl + Shift + R
### JavaDoc 
* /** + Enter
* Ctrl + Alt + J
* {@link Class}
* {@code true}
## Config
* Eclipse Oxygen Java EE Developers + JDK8
* TomCat 64 bits 9.0.13 (si no se usa Spring Boot)
* Ancho del código permitido: Ctrl+Shift+F > Java > Formatter > LineWrapper (90)
* Nomenclatura paquetes inversa: es.empresa.nombrePaquete
* Java Editor Text Font: Hack 14
* Terminal Text Font: Hack 14
* Winaero Tweaker -> Message Font Hack 9 (Tree Explorer, Tabs,...)
## Eclipse plugins
* Darkest Dark Theme
* Eclipse Java EE Developer
## GIT
* Windows > Perspective > GIT > Clone
* Proyect > Team > Share Proyect > Commit and Push
* [Añadir credenciales GIT en Eclipse](http://www.geo.uzh.ch/microsite/reproducible_research/post/rr-eclipse-git/)
* [Usar GithubDesktop con GitLab con 2FA](https://itnext.io/how-to-use-github-desktop-with-gitlab-cd4d2de3d104)
## Debug
* Debug > Show View > Expressions
## Javadocs
* [Añadir javaDocs mediante Maven (Hibernate, etc)](https://github.com/franmolina/FranciscoMolina/wiki/Maven#a%C3%B1adir-javadocs-mediante-maven)  
* [Añadir javaDocs de otra forma (Hibernate)](http://milindapro.blogspot.com/2011/10/add-hibernate-javadoc-to-eclipse.html)
## Configurar JDK
-vm C:\Java\JDK\1.8\bin\javaw.exe
## Configurar JAVA HOME
Set the JAVA_HOME variable via the command line
    setx -m JAVA_HOME "C:\Progra~1\Java\jdk1.8.0_XX"

    If the path contains spaces, use the shortened path name.

    Restart Command Prompt to reload the environment variables then use the following command to check the it's been added correctly. 

    echo %JAVA_HOME%

    You should see the path to your JDK (or JRE) installation. 