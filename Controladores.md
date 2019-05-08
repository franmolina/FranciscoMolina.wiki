# Cabecera
	@Controller  
	@SessionAttributes({ LoginInterceptor.ATT_USER }) //Si es necesario
# Tips
## Redirecciones
	private static final String LIST = "redirect:/juego/list";
	private static final String SUCCESS = "forward:/";
Redirect no guarda parámetros, pero se pueden pasar en la dirección
## RequestParam opcional
	@RequestParam(required = false) String juegoModificado
## Paso de parametros
	@RequestMapping(value = "/guardarAnalisis")
	@RequestMapping(value = "/analisis/save")

	href="${raiz}/borrarAnalisis?idAnalisis=${item.idAnalisis}"

	href="${raiz}/${item.idAnalisis}/analisis/delete"

# Ejemplos
## Uso de atributo de sesión para guardar un juego de un usuario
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
## Listar juegos
	@RequestMapping(value = "/juego/list")
	public String execute(
			@RequestParam(required = false) String juegoModificado, Model model,
			Locale locale) {
		try {
			if (juegoModificado != null) {
				model.addAttribute(ATT_EXITO,
						messages.getMessage("mensaje.exito",
								new Object[] { juegoModificado }, locale));
			}
			model.addAttribute(ATT_LISTA, svc.listar());
			return CARGAR_TIPOS;
		} catch (Exception e) {

			model.addAttribute(ATT_ERROR, e);
			return ERROR;
		}
	}
## Filtrado por categoria con @PathVariable
	@RequestMapping(value = "/juego/list/{idCategoria}/categoria", method = RequestMethod.GET)
	public String listarPorCategoria(@PathVariable int idCategoria,
			Model model) {
		try {
			Categoria categoria = catSvc.buscarPorId(idCategoria);
			model.addAttribute(ATT_LISTA, categoria.getJuegos());

			return CARGAR_TIPOS;
		} catch (Exception e) {
			model.addAttribute(ATT_ERROR, e);
			return ERROR;
		}
	}