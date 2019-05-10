# Ejemplos SPRING form
	<form:hidden path="juego.idJuego" value="${juego.idJuego}" />

	<form:input path="nota" type="number" min="0" max="100"
	step="1" required="required" placeholder="${labNota}" class="form-control"/>

	<form:textarea path="comentario" required="required" rows="8" 
	placeholder="${labComentario}" class="form-control"/>

	<form:select path="categoria.idCategoria"
		items="${listaCategorias}" itemLabel="nombre"
		itemValue="idCategoria" required="required" class="form-control"/>

	<form:input path="fechaLanzamiento"
		value="${fechaLanzamiento}" type="date" required="required" class="form-control" />
# Ejemplos tablas dinámicas
	<c:choose>
		<c:when test="${empty listaJuegos}">
			<spring:message code="mensaje.juego.usuario.vacio" />
			<a href="${raiz}/juego/list"><spring:message
					code="accion.listar.juegos" /></a>
		</c:when>
		<c:otherwise>
			<table class="table table-bordered">
				<thead class="thead-dark">
					<tr>
						<th><spring:message code="juego.titulo" /></th>
						<th><spring:message code="juego.categoria" /></th>
						<th><spring:message code="juego.plataforma" /></th>
						<th><spring:message code="juego.fechaLanzamiento" /></th>
						<th><spring:message code="juego.descripcion" /></th>
						<th><spring:message code="accion.borrar" /></th>
					</tr>
				</thead>
				</tbody>
				<c:forEach items="${listaJuegos}" var="item">
					<tr>
						<td><a
							href="${raiz}/${item.juego.idJuego}/juego/view">${item.juego.titulo}</a></td>
						<td><a
							href="${raiz}/juego/list/${item.juego.categoria.idCategoria}/categoria">${item.juego.categoria.nombre}</a></td>
						<td><a
							href="${raiz}/juego/list/${item.juego.plataforma.idPlataforma}/plataforma">${item.juego.plataforma.nombre}</a></td>
						<td><fmt:formatDate value="${item.juego.fechaLanzamiento}"
								pattern="dd-MM-yyyy" /></td>
						<td align="center"><div class="iffyTip hideText">${item.juego.descripcion}</div></td>
						<td><a href="${raiz}/${item.idJuegoUsuario}/juego/usuario/delete"
							onclick="return window.confirm('<spring:message code="accion.confirmar.borrar"/>')">
								<i class="material-icons">delete_forever</i>
						</a></td>
					</tr>
				</c:forEach>
				</tbody>
			</table>
		</c:otherwise>
	</c:choose>