# Cabecera
	@Controller  
	@SessionAttributes({ LoginInterceptor.ATT_USER }) //Si es necesario
## Ejemplo usando atributo de sesión
	@RequestMapping(value = "{idJuego}/juego/usuario/save", method = RequestMethod.GET)
	public String view(
		@ModelAttribute(LoginInterceptor.ATT_USER) Usuario usuario,
		@PathVariable int idJuego, Model model, Locale locale) {
		try {
			// Juego juego = new Juego();
			// juego.setIdJuego(idJuego);

			// Necesito el juego para mostrar el título en el mensaje
			Juego juego = juegoSvc.buscar(idJuego, false);
			
			JuegoUsuario juegoUsuario = new JuegoUsuario();
			juegoUsuario.setJuego(juego);
			juegoUsuario.setUsuario( usuario );
			svc.guardar(juegoUsuario);
			model.addAttribute(ATT_EXITO,messages.getMessage("mensaje.exito.agregar",
				new Object[] { juego.getTitulo() }, locale));
			return SUCCESS;
		} catch (Exception e) {
			model.addAttribute(ATT_ERROR, e);
			return ERROR;
		}
	}