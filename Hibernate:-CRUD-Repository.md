## Crud Repository
[Interface CrudRepository<T,ID>](https://docs.spring.io/spring-data/commons/docs/current/api/org/springframework/data/repository/CrudRepository.html)  
[Documentación JPA](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)  
Nota: se pueden crear consultas personalizadas como las HQL.
## Ejemplos
### Cabecera
	public interface JuegoDao extends CrudRepository<Juego, Integer> {...}
### Cuerpo
	Usuario findByNombreUsuarioAndContrasena(String nombreUsuario, String contrasena);
	boolean existsByUsuarioAndJuego(Usuario usuario, Juego juego);

***

	@Query("SELECT CEILING(AVG(a.nota)) FROM Analisis a WHERE a.juego.idJuego = ?1")
	Integer avg(int idJuego);

[Más ejemplos con @Query](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#jpa.query-methods.at-query)
***

	/*
	 * Nota: Necesito diferentes métodos de búsqueda ya que por ahora no se
	 * permiten parametros nulos
	 */
	Iterable<Juego> findAllByOrderByTitulo();
	Iterable<Juego> findByTituloContainingOrderByTitulo(String titulo);
	Iterable<Juego> findByTituloContainingAndPlataformaOrderByTitulo(
			String titulo, Plataforma plataforma);
	Iterable<Juego> findByTituloContainingAndCategoriaOrderByTitulo(
			String titulo, Categoria categoria);
	Iterable<Juego> findByTituloContainingAndPlataformaAndCategoriaOrderByTitulo(
			String titulo, Plataforma plataforma, Categoria categoria);

***

	List<JuegoUsuario> findByUsuarioOrderByJuegoTitulo(Usuario usuario);