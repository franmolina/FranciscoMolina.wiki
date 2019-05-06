## ModeloImpl
 * Clave @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
 * @ManyToOne obligatorio + nombre columna en la tabla @JoinColumn(name = "idCategoria", nullable = false)
 * @OneToMany(fetch = FetchType.LAZY, mappedBy = "juego") nombre atributo en la otra clase + private Set<Analisis> analisis;
 * @Transient columna que no esta en la BBDD
 * @Formula campos calculados
## DaoImpl
### Cabecera
	@Repository
	public class JuegoDaoImpl implements JuegoDao {...}
### Cuerpo
	@Autowired
	private SessionFactory sessionFactory;
## ServiceImpl
### Cabecera
	@Service  
	@Transactional
	public class JuegoSvcImpl implements JuegoSvc {...}
### Cuerpo
	@Autowired
	private JuegoDao dao;

	//@Transactional para operaciones que modifiquen la base de datos
	@Transactional(propagation = Propagation.REQUIRED, rollbackFor = Exception.class)
	@Override
	public void modificar(Juego juego) throws ServiceException {
		try {
			dao.update(juego);
		} catch (DaoException e) {
			throw new ServiceException(e);
		}
	}