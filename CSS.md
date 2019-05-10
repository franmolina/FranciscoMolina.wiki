# starter-template.css
## Error
	.error {
		display: block;
		color: red;
		padding-top: 2px;
		padding-bottom: 5px;
	}
## Tablas
	/* Tamaño para formulario de añadir juego */
	.custom-container {
		width: 60%;
	}
	/* Zebra table */
	tr:nth-child(even) {
		background-color: #f2f2f2
	}
## Truncar textos por ellipsis
	/* Trunca textos muy largos */
	.iffyTip {
   	 overflow:hidden;
   	 white-space:nowrap;
    	text-overflow:ellipsis;
	}
	.hideText{
 	 max-width:200px;
	}
### Ejemplo de uso
	<td align="center"><div class="iffyTip hideText">${item.comentario}</div></td>
[Código JavaScript para el tooltip](https://github.com/franmolina/FranciscoMolina/wiki/JavaScript#tooltip-para-textos-con-ellipsis)

## Mensaje de información
	/* Mensaje de información */
	.info {
  	padding: 20px;
  	background-color: #46a3ff;
 	 color: white;
	}
	/* Botón para cerrar mensajes */
	.closebtn {
	  margin-left: 15px;
 	 color: white;
 	 font-weight: bold;
  	float: right;
  	font-size: 22px;
 	 line-height: 20px;
 	 cursor: pointer;
 	 transition: 0.3s;
	}

	.closebtn:hover {
 	 color: black;
	}
