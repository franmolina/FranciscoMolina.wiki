## Tipos de consultas
1. HQL
2. Criteria
3. SQL
## Ejemplos HQL
	sessionFactory.getCurrentSession().save(juego);
	sessionFactory.getCurrentSession().delete(juego);
	sessionFactory.getCurrentSession().update(juego);
	sessionFactory.getCurrentSession().saveOrUpdate(usuario);
	res = (Juego) sessionFactory.getCurrentSession().get(Juego.class,idJuego);

***

	String hql = "FROM Juego j ORDER BY j.titulo";
	res = sessionFactory.getCurrentSession().createQuery(hql).list();

***

	String hql = "FROM Juego j WHERE j.titulo LIKE concat('%',:titulo,'%')";
	if (juego.getCategoria().getIdCategoria() != null) {
		hql += " AND j.categoria.idCategoria = "
			+ juego.getCategoria().getIdCategoria();			
			}
	if (juego.getPlataforma().getIdPlataforma() != null) {
		hql += " AND j.plataforma.idPlataforma = "
			+ juego.getPlataforma().getIdPlataforma();		
			}
	hql += " ORDER BY j.titulo";
	res = sessionFactory.getCurrentSession().createQuery(hql)
		.setParameter("titulo", juego.getTitulo()).getResultList();
	
***
	String hql = "FROM Usuario u "
		+ "WHERE u.nombreUsuario =:nombreUsuario "
		+ "AND u.contrasena =:contrasena ";
	res = (Usuario) sessionFactory.getCurrentSession().createQuery(hql)
		.setParameter("nombreUsuario", nombreUsuario)
		.setParameter("contrasena", contrasena).uniqueResult();

***
	String hql = "SELECT CEILING(AVG(a.nota)) FROM Analisis a WHERE a.juego.idJuego = "
		+ idJuego;
	res = (Integer) sessionFactory.getCurrentSession().createQuery(hql)
		.uniqueResult();