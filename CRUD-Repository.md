## Ejemplos
`boolean existsByUsuarioAndJuego(Usuario usuario, Juego juego);`

	@Query("SELECT CEILING(AVG(a.nota)) FROM Analisis a WHERE a.juego.idJuego = ?1")
	Integer avg(int idJuego);