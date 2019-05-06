## ModeloImpl
###Cabecera
	@Entity
	@Table(name = "juego")
	public class Juego {...}
###Cuerpo
 * Clave primaria
	@Id  
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	//Getters y Setters
 * Relación muchos a uno (anotación obligatoria + nombre columna en la tabla)
	@ManyToOne
	@JoinColumn(name = "idCategoria", nullable = false)
	//Getters y Setters
 * Relación uno a muchos (anotación opcional + nombre atributo en la otra clase)
	private Set<Analisis> analisis;
	@OneToMany(fetch = FetchType.LAZY, mappedBy = "juego")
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