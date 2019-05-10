# Redirect inicial
     <c:redirect url="usuario/login"/>
# Mensajes localizados
	<spring:message code="juego.analisis" />
# Comentarios
     <!-- Comentario HTML (Este comentario si se pasa al cliente) -->
     <%-- Comentario en JSP --%>
     <% // Comentario en Java de una línea %>
     <% /* Comentario en Java de una línea y otra linea, o muchas lineas */ %>
# Ruta para las llamadas
     <c:set var = "raiz" value = "${pageContext.request.contextPath}"/>
## Ejemplo de uso con enlace
	<a class="nav-link" href="${raiz}/inicio"><spring:message code="accion.inicio" /></a>
## Enlace con @PathVariable
	<a href="${raiz}/juego/list/${item.categoria.idCategoria}/categoria"> ${item.categoria.nombre}</a>
## Enlace con @RequestParam
	<a href="${raiz}/listarPorCategoria?idCategoria=${juego.categoria.idCategoria}">${juego.categoria.nombre}</a>
# Mensaje de información personalizado
	<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
	<c:if test="${not empty msg}">
		<div class="info">
			<span class="closebtn" onclick="this.parentElement.style.display='none';">&times;</span>
			${msg}
		</div>
	</c:if>
## Ejemplo de uso con include
	<jsp:include page="${raiz}/tiles/mensaje.jsp" />
# Botones
## Llamada a funciones (scripts)
	<input type="submit" class="btn btn-default"
		value="<spring:message code="accion.filtrar"/>" />

	<input type="button" class="btn btn-default"
		onclick="listar()"
		value="<spring:message code="accion.limpiar"/>" />
## Llamada a controladores
	<input type="submit" class="btn btn-default"
		value="<spring:message code="accion.filtrar"/>" />

	<input type="button" class="btn btn-default"
		onclick="window.location='${raiz}/juego/list'"
		value="<spring:message code="accion.limpiar"/>" />