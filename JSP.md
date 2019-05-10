# Redirect inicial
     <c:redirect url="usuario/login"/>
# Comentarios
     <!-- Comentario HTML (Este comentario si se pasa al cliente) -->
     <%-- Comentario en JSP --%>
     <% // Comentario en Java de una línea %>
     <% /* Comentario en Java de una línea y otra linea, o muchas lineas */ %>
# Ruta para las llamadas
     <c:set var = "raiz" value = "${pageContext.request.contextPath}"/>
# Mensaje de información personalizado
	<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
	<c:if test="${not empty msg}">
		<div class="info">
			<span class="closebtn" onclick="this.parentElement.style.display='none';">&times;</span>
			${msg}
		</div>
	</c:if>
