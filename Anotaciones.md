## ModeloImpl
 * Clave @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
 * @ManyToOne obligatorio + nombre columna en la tabla @JoinColumn(name = "idCategoria", nullable = false)
 * @OneToMany(fetch = FetchType.LAZY, mappedBy = "juego") nombre atributo en la otra clase + private Set<Analisis> analisis;
 * @Transient columna que no esta en la BBDD
 * @Formula campos calculados
## DaoImpl
### Cabecera
	@Repository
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

	@Transactional(propagation = Propagation.REQUIRED, rollbackFor = Exception.class)
	public void guardar(Juego juego) throws ServiceException {
		//@Transactional para operaciones que modifiquen la base de datos
	}