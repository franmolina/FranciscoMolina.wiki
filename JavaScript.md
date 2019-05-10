# Importación de scripts desde JSP
	<script src="${raiz}/js/misFunciones/tooltip.js"></script>
# Confirmación de acción
	<a 	href="${raiz}/${item.idJuego}/juego/delete"
		onclick="return window.confirm('<spring:message code="accion.confirmar.borrar"/>')">
		<i class="material-icons">delete_forever</i>
	</a>
# Tooltip para textos con ellipsis
	/*
	 * Si se ha aplicado truncado (ellipsis) en una cadena de texto se muestra 
	 * una ventana emergente con el texto completo.
	 */
	$(document).on('mouseenter', ".iffyTip", function() {
		var $this = $(this);
		if (this.offsetWidth < this.scrollWidth && !$this.attr('title')) {
			$this.tooltip({
				title : $this.text(),
				placement : "top"
			});
			$this.tooltip('show');
		}
	});
	$('.hideText').css('width', $('.hideText').parent().width());
[Código CSS](https://github.com/franmolina/FranciscoMolina/wiki/CSS#truncar-textos-por-ellipsis)
