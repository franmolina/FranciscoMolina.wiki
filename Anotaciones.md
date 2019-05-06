## Anotaciones
### DaoImpl
 * Cabecera > @Repository
 * Cuerpo > @AutoWired SessionFactory
### ModeloImpl
 * Clave @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
 * @ManyToOne obligatorio + nombre columna en la tabla @JoinColumn(name = "idCategoria", nullable = false)
 * @OneToMany(fetch = FetchType.LAZY, mappedBy = "juego") nombre atributo en la otra clase + private Set<Analisis> analisis;
 * @Transient columna que no esta en la BBDD
 * @Formula campos calculados
### ServiceImpl
 * Cabecera > @Service , @Transactional
 * Cuerpo > @AutoWired dao , BBDD update > @Transactional(...)