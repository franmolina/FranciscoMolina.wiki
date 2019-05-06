# ModeloImpl
## Cabecera
	@Entity
	@Table(name = "juego")
	public class Juego {...}
## Cuerpo
### Clave primaria  
	@Id  
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	//Getters y Setters
### Relación muchos a uno  
 	@ManyToOne  
	@JoinColumn(name = "idCategoria", nullable = false)  
	//Getters y Setters 
Anotación obligatoria + nombre columna en la tabla 
 ### Relación uno a muchos
	private Set<Analisis> analisis;
	@OneToMany(fetch = FetchType.LAZY, mappedBy = "juego")
Anotación opcional + nombre atributo en la otra clase.  
El Fetch puede ser LAZY o EAGER. Cuando es LAZY y se quiere obtener la lista de objetos, se debe inicializar desde el servicio:  

	@Override
	public Juego buscar(Integer idJuego, boolean fetch)
			throws ServiceException {
		Juego res = null;
		try {
			res = dao.findById(idJuego);
			if (fetch) {
				Hibernate.initialize(res.getAnalisis());
			}
		} catch (DaoException e) {
			throw new ServiceException(e);
		}
		return res;
	}  
> By default, the JPA @ManyToOne and @OneToOne annotations are fetched EAGERly, while the @OneToMany and @ManyToMany relationships are considered LAZY. This is the default strategy, and Hibernate doesn't magically optimize your object retrieval, it only does what is instructed to do.  
### Otras anotaciones 
	@Column(nullable = false, unique = true, length = 45)  
  
	@Transient //variable que no esta en la BBDD
	@Formula //campos calculados (avg)
  
	@NotEmpty
	@NotNull
  
	@Size(min = 3, max = 45) //String,collections,...
	@Range(min = 0, max = 100) //Integer,...
  	@Min(2) //Integer,...
	@Max(10) //Integer,...
  
	@Email(regexp = ".+@.+\\..+")
  
	@Temporal(TemporalType.TIME)
	@Temporal(TemporalType.DATE)
	@Temporal(TemporalType.TIMESTAMP)
  
	@OrderBy("fechaAlta DESC")  
[Java Bean Validation Basics](https://www.baeldung.com/javax-validation)  
[Bean Validation Specification](https://beanvalidation.org/2.0/spec/#builtinconstraints)
# DaoImpl
## Cabecera
	@Repository
	public class JuegoDaoImpl implements JuegoDao {...}
## Cuerpo
	@Autowired
	private SessionFactory sessionFactory;
# ServiceImpl
## Cabecera
	@Service  
	@Transactional
	public class JuegoSvcImpl implements JuegoSvc {...}
## Cuerpo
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