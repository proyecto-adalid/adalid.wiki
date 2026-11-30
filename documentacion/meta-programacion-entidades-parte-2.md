## Definición de propiedades

> Cada una de las propiedades de la entidad se debe definir como un
> campo de la meta‑entidad. A los campos de la meta‑entidad que definen
> propiedades se les conoce como **meta‑propiedades**.

Las meta‑propiedades se deben definir mediante una clase Java que
implemente, directa o indirectamente, la interfaz **Property**.

> En función del tipo de dato de la propiedad que definen, las
> meta‑propiedades se dividen en dos grupos:

- **Primitivas**: si la propiedad es de un tipo primitivo o elemental,
  es decir, Boolean, Character, String, BigDecimal, BigInteger, Byte,
  Double, Float, Integer, Long, Short, Date, Time o Timestamp.

- **Referencias**: si la propiedad es una referencia a una entidad.

Para definir primitivas se utilizan las siguientes clases:

- **BigDecimalProperty**: para definir números decimales, con signo,
  precisión y escala variable.

- **BigIntegerProperty**: para definir números enteros, con signo y
  precisión variable.

- **BinaryProperty**: para definir “objetos binarios” (imágenes, vídeos,
  etc.).

- **BooleanProperty**: para definir booleanos (TRUE o FALSE).

- **ByteProperty**: para definir números enteros, con signo, entre -128
  y 127.

- **CharacterProperty**: para definir un solo carácter (letra, dígito o
  carácter especial).

- **DateProperty**: para definir fechas.

- **DoubleProperty**: para definir una representación de coma flotante
  de números reales (floating point) en formato (precisión) doble.

- **FloatProperty**: para definir una representación de coma flotante de
  números reales (floating point) en formato (precisión) simple.

- **IntegerProperty**: para definir números enteros, con signo, entre
  -2.147.483.648 y 2.147.483.647.

- **LongProperty**: para definir números enteros, con signo, entre
  -9.223.372.036.854.775.808 y 9.223.372.036.854.775.807.

- **ShortProperty**: para definir números enteros, con signo, entre
  -32.768 y 32.767.

- **StringProperty**: para definir cadenas de caracteres de longitud
  variable.

- **TimeProperty**: para definir horas.

- **TimestampProperty**: para definir “sellos de tiempo” (timestamps),

A partir de la versión 5.0, también están disponibles las siguientes
extensiones de **StringProperty**:

- **EmailAddressProperty**: cadenas de máximo 254 caracteres, que
  incluyen descripciones, validaciones y mensajes de error propios de
  direcciones de correo electrónico.

- **InternationalPhoneNumberProperty**: cadenas de máximo 20 caracteres,
  que incluyen descripciones, validaciones y mensajes de error propios
  de números telefónicos, en formato internacional. Las propiedades de
  esta clase contienen el campo booleano `smsNumber`, y sus
  correspondientes métodos get y set, para definir si la interfaz de la
  aplicación generada permite, o no, usar el valor de las propiedades de
  esta clase para enviar mensajes de texto, siempre y cuando el proyecto
  generado tenga acceso a un servidor de mensajería de texto (SMS), como
  Twilio o Telemo SMS (vea los métodos
  [setProjectTextingEnabled](meta-programacion-proyectos#método-setprojecttextingenabled) y
  [setDefaultSMSProvider](meta-programacion-proyectos#método-setdefaultsmsprovider)). Su valor
  predeterminado es `true` (permite enviar mensajes de texto).

- **InternationalSmartphoneNumberProperty**: cadenas de máximo 20
  caracteres, que incluyen descripciones, validaciones y mensajes de
  error propios de números telefónicos inteligentes, en formato
  internacional. Esta clase extiende
  **InternationalPhoneNumberProperty** y, por lo tanto, las propiedades
  de esta clase contienen el campo booleano `smsNumber`, y sus
  correspondientes métodos get y set; adicionalmente contienen el campo
  booleano `whatsAppNumber`, y sus correspondientes métodos get y set,
  para definir si la interfaz de la aplicación generada permite, o no,
  usar este número para iniciar un chat con WhatsApp. Su valor
  predeterminado es `true` (permite iniciar un chat).

- **LocalPhoneNumberProperty**: cadenas de máximo 20 caracteres, que
  incluyen descripciones, validaciones y mensajes de error propios de
  números telefónicos, en formato local (sin código de país).

- **LocalSmartphoneNumberProperty**: cadenas de máximo 20 caracteres,
  que incluyen descripciones, validaciones y mensajes de error propios
  de números telefónicos inteligentes, en formato local (sin código de
  país).

Para definir referencias se utiliza cualquier meta‑entidad. Tanto la
clase **AbstractPersistentEntity** como la clase
**AbstractPersistentEnumerationEntity**, utilizadas para definir
meta‑entidades, implementan la interfaz **Property**.

Toda meta‑propiedad, primitiva o referencia, se debe definir sin
modificador de acceso (access modifier), con el modificador public o con
el modificador protected.

Continuando con el ejemplo de la meta‑entidad Persona, a continuación,
se ilustra la definición de meta‑propiedades.

``` java
public class Persona extends PersistentEntityBase {

    constructores

    @BusinessKey
    @StringField(regex = "[veVE][-][0-9]{8}", letterCase = LetterCase.UPPER)
    public StringProperty cedula;

    @NameProperty
    @StringField(maxLength = 30)
    public StringProperty nombre;

    @ColumnField(nullable = Kleenean.FALSE)
    public DateProperty fechaNacimiento;

    @PropertyField(create = Kleenean.FALSE, update = Kleenean.FALSE)
    public DateProperty fechaDefuncion;

    @ColumnField(nullable = Kleenean.FALSE)
    @ManyToOne(view = MasterDetailView.NONE)
    @PropertyField(create = Kleenean.TRUE)
    public Sexo sexo;

    @ManyToOne(view = MasterDetailView.NONE)
    @PropertyField(create = Kleenean.FALSE, update = Kleenean.FALSE)
    public Persona conyuge;

    public BigDecimalProperty limiteCredito;

    @StringField(regex = "[0-9]{3}[-][0-9]{7}")
    @PropertyField(create = Kleenean.TRUE)
    public StringProperty telefono;

    @PropertyField(create = Kleenean.TRUE)
    public StringProperty direccion;

    @ManyToOne(view = MasterDetailView.NONE)
    public Estado estado;

    @ManyToOne(view = MasterDetailView.NONE)
    public Pais pais;

    @Override
    protected void settleProperties() {
        super.settleProperties();
        cedula.setDefaultDescription("número de cédula de identidad; "
            + "debe comenzar por la letra V ó E "
            + "seguida de un guión y 8 dígitos");
        telefono.setDefaultDescription("número de teléfono; "
            + "debe contener 2 grupos de dígitos, separados por guión; "
            + "el primer grupo es de 3 digitos y el segundo de 7; "
            + "el primer grupo corresponde al código de área");
        limiteCredito.setDefaultValue(10000);
    }

}
```

Note que las propiedades sexo, cónyuge, estado y país no son primitivas
sino referencias a otras entidades, de nombre Sexo, Persona, Estado y
País, respectivamente.

Los atributos de propiedades se pueden establecer:

- [Mediante
  anotaciones](#definición-de-atributos-de-propiedades-mediante-anotaciones)

- [Mediante
  métodos](#definición-de-atributos-de-propiedades-mediante-métodos)

Además de las propiedades propias de la entidad, en la meta‑entidad se
pueden definir [propiedades
enlazadas](#definición-de-propiedades-enlazadas) (propias de entidades
relacionadas).

Por otra parte, toda entidad persistente debe tener algunas propiedades,
como se explica en las siguientes secciones:

1.  [Propiedades requeridas en entidades persistentes
    estándar](#propiedades-requeridas-en-entidades-persistentes-estándar)

2.  [Propiedades requeridas en entidades persistentes para
    enumeraciones](#propiedades-requeridas-en-entidades-persistentes-para-enumeraciones)

### Definición de atributos de propiedades mediante anotaciones

Una parte de los atributos de una propiedad se establece decorando la
meta‑propiedad con anotaciones, tal como se describe a continuación.
Otra parte de los atributos se establece incluyendo el *setter*
correspondiente en el método apropiado de la meta‑entidad, tal como se
describe en la sección [Definición de atributos de propiedades mediante
métodos](#definición-de-atributos-de-propiedades-mediante-métodos) de
este mismo documento.

El valor de algunos atributos se puede establecer mediante una anotación
y también mediante un setter, en este orden:

- Métodos ejecutados en el método **settleProperties** de la
  meta‑entidad. Los valores establecidos de esta manera pueden ser
  reemplazados por elementos de anotaciones o por métodos ejecutados en
  el método **finaliseProperties** de la meta‑entidad.

- Elementos de anotaciones de la propiedad; los valores establecidos
  mediante métodos ejecutados en el método **settleProperties** de la
  meta‑entidad reemplazan el valor predeterminado del correspondiente
  elemento en la anotación. Los valores establecidos de esta manera
  pueden ser reemplazados por métodos ejecutados en el método
  **finaliseProperties** de la meta‑entidad.

- Métodos ejecutados en el método **finaliseProperties** de la
  meta‑entidad.

Las anotaciones para establecer atributos de meta‑propiedades se dividen
en los siguientes grupos:

- Anotaciones básicas:

  - [PropertyField](#anotación-propertyfield)

  - [PasswordField](meta-programacion-operaciones#anotación-passwordfield)

  - [BigDecimalField](meta-programacion-operaciones#anotación-bigdecimalfield)

  - [BigIntegerField](meta-programacion-operaciones#anotación-bigintegerfield)

  - [BinaryField](#anotación-binaryfield)

  - [BooleanField](meta-programacion-operaciones#anotación-booleanfield)

  - [NumericField](meta-programacion-operaciones#anotación-numericfield)

  - [StringField](meta-programacion-operaciones#anotación-stringfield)

  - [DateField](meta-programacion-operaciones#anotación-datefield)

  - [TimeField](meta-programacion-operaciones#anotación-timefield)

  - [TimestampField](meta-programacion-operaciones#anotación-timestampfield)

- Anotaciones para establecer el rol de la propiedad en la entidad:

  - [BusinessKey](#anotación-businesskey)

  - [NameProperty](#anotación-nameproperty)

  - [DescriptionProperty](#anotación-descriptionproperty)

  - [ImageProperty](#anotación-imageproperty)

  - [UserProperty](#anotación-userproperty)

  - [VersionProperty](#anotación-versionproperty)

  - [ParentProperty](#anotación-parentproperty)

  - [OwnerProperty](#anotación-ownerproperty)

  - [SegmentProperty](#anotación-segmentproperty)

  - [SequenceProperty](#anotación-sequenceproperty)

  - [InactiveIndicator](#anotación-inactiveindicator)

- Anotaciones para referencias:

  - [Allocation](#_Anotación_Allocation_1)

  - [ManyToOne](#anotación-manytoone)

  - [OneToOne](#anotación-onetoone)

  - [EntityReferenceConversionValidation](#anotación-entityreferenceconversionvalidation-1)

  - [EntityReferenceDisplay](meta-programacion-operaciones#anotación-entityreferencedisplay)

  - [EntityReferenceSearch](#anotación-entityreferencesearch-1)

  - [QueryMapping](#anotación-querymapping)

  - [Filter](meta-programacion-operaciones#anotación-filter)

- Anotaciones relacionadas con la base de datos:

  - [PrimaryKey](#anotación-primarykey)

  - [UniqueKey](#anotación-uniquekey)

  - [ForeignKey](#anotación-foreignkey)

  - [BaseField](#anotación-basefield)

  - [ColumnField](#anotación-columnfield)

  - [DiscriminatorColumn](#anotación-discriminatorcolumn)

- Otras anotaciones:

  - [EmbeddedDocument](meta-programacion-operaciones#anotación-filereference)

  - [FileReference](meta-programacion-operaciones#anotación-filereference)

  - [GraphicImage](#anotación-graphicimage)

  - [MasterSequence](#anotación-mastersequence)

  - [PropertyAggregation](#anotación-propertyaggregation)

  - [UniformResourceLocator](meta-programacion-operaciones#anotación-uniformresourcelocator)

#### Anotación Allocation

La anotación **Allocation** se utiliza para establecer límites a la
instanciación de las referencias de la entidad. Estos límites se deben
ajustar en función de las expresiones programadas en la meta‑entidad, ya
que éstas pueden utilizar propiedades de entidades referenciadas. Si una
expresión utiliza una propiedad de una entidad referenciada que está
fuera de alcance (out-of-scope) entonces, al generar la aplicación, se
produce un **NullPointerException** en la instrucción correspondiente a
la expresión. La solución a este problema es aumentar los límites
establecidos (explícitamente o por omisión) para la instanciación de la
referencia que está fuera de alcance.

El primero de los límites determina la profundidad máxima que se puede
alcanzar al instanciar la referencia. Las propiedades de la entidad
tienen profundidad 1. Las propiedades de las entidades referenciadas en
la entidad tienen profundidad 2. Las propiedades de las entidades
referenciadas por las entidades referenciadas en la entidad tienen
profundidad 3, y así sucesivamente, ad-infinitum.

El segundo de los límites determina la cantidad máxima de referencias
circulares que se puede alcanzar al instanciar una referencia. Una
referencia circular es una referencia a la misma entidad, hecha de forma
directa o indirecta (en otras palabras, hecha a cualquier profundidad).

Los elementos de la anotación son**:**

- **maxDepth**: específica la profundidad máxima de la referencia. Su
  valor debe ser un número entero mayor o igual a 1. El valor
  predeterminado es 1.

- **maxRound**: específica la cantidad máxima de referencias circulares
  de la referencia. Su valor debe ser un número entero mayor o igual
  a 0. El valor predeterminado es 1 para las propiedades padre y 0 para
  las demás referencias.

##### *Uso de Entidades Superficiales*

Una *entidad superficial* es una entidad que no hace referencia a otra
entidad; en otras palabras, todas sus propiedades son primitivas. En
contraposición, una *entidad profunda* es una entidad que si hace
referencia a otras entidades.

El uso de entidades superficiales permite reducir la memoria necesaria
para generar la aplicación. Si una entidad, `E1`, hace referencia a otra
entidad, `E2`, y ninguna de las expresiones de `E1` utiliza las
referencias definidas en `E2`, la meta‑propiedad de `E1` que hace
referencia a `E2` se puede definir utilizando la meta‑entidad
superficial de `E2`. Para ello, habría que definir una *jerarquía de
clases lineal* (una jerarquía de clases en la que ninguna clase es
extendida por más de una subclase) de al menos dos meta‑entidades de
`E2`: una meta‑entidad superficial, `meta.entidad.superficial.E2`, que
sea extendida por una meta‑entidad profunda, `meta.entidad.profunda.E2`.
Además, si ninguna referencia a `E2` se define utilizando
`meta.entidad.profunda.E2`, para que la aplicación generada la incluya
se debe hacer referencia a ella en la [definición de alguno de los
módulos del proyecto](meta-programacion-proyectos#definición-de-módulos).

Si utiliza el generador **jee2**, la meta‑entidad
**meta.entidad.comun.control.acceso.ext.Usuario** extiende la
meta‑entidad superficial **meta.entidad.comun.control.acceso.Usuario**,
y casi todas las referencias a **Usuario** se definen utilizando la
meta‑entidad superficial.

**ADVERTENCIA**: de acuerdo a lo explicado anteriormente, si desea
extender **Usuario**, su meta‑entidad debe extender
**meta.entidad.comun.control.acceso.ext.Usuario**, para que la jerarquía
de clases siga siendo lineal. En consecuencia, podrá definir referencias
a **Usuario** usando cualquiera de las tres meta‑entidades, según lo
requieran las expresiones de la entidad que hace la referencia.

#### Anotación BaseField

La anotación **BaseField** se utiliza para designar las propiedades
básicas de la entidad. Esta anotación solo se utiliza cuando la entidad
es extendida y la estrategia para generar las tablas de la base de datos
de la jerarquía es JOINED (vea [Anotación
InheritanceMapping](meta-programacion-entidades-parte-1#anotación-inheritancemapping)). Cuando la
estrategia es JOINED, las tablas generadas no tienen columnas para
propiedades heredadas a menos que la propiedad heredada sea una
propiedad básica. Las claves primarias y las propiedades versión son
implícitamente básicas y, por lo tanto, no es necesario decorarlas con
la anotación **BaseField**. Esta anotación no tiene elementos**.**

#### Anotación BigDecimalField

La anotación **BigDecimalField** se utiliza para establecer atributos de
propiedades **BigDecimalProperty**. Los elementos de la anotación
son**:**

- **precision** \[1:60\]: específica la precisión o cantidad de dígitos
  significativos de la propiedad. Su valor debe ser un número entero
  entre 1 y 60. El valor predeterminado es 16. El valor de este elemento
  también se puede especificar mediante el método **setPrecision** de la
  meta‑propiedad.

- **scale**: \[0:60\]: específica la escala o cantidad de decimales de
  la propiedad. Su valor debe ser un número entero entre 0 y 60 y debe
  ser menor o igual a **precision**. El valor predeterminado es 2 si
  **precision** es mayor o igual a 2; de lo contrario, es el valor de
  **precision**, lo cual define números sin parte entera. El valor de
  este elemento también se puede especificar mediante el método
  **setScale** de la meta‑propiedad.

#### Anotación BigIntegerField

La anotación **BigIntegerField** se utiliza para establecer atributos de
propiedades **BigIntegerProperty**. El único elemento de la anotación
es**:**

- **precision** \[1:60\]: específica la precisión o cantidad de dígitos
  significativos de la propiedad. Su valor debe ser un número entero
  entre 1 y 60. El valor predeterminado es 16. El valor de este elemento
  también se puede especificar mediante el método **setPrecision** de la
  meta‑propiedad.

#### Anotación BinaryField

La anotación **BinaryField** se utiliza para establecer atributos de
propiedades **BinaryProperty**. Esta anotación tiene un único elemento,
el cual se describe a continuación**:**

- **fetch** {<u>UNSPECIFIED</u>, EAGER, LAZY}: especifica si la
  operación de consulta obtiene el valor de la propiedad simultáneamente
  con el resto de las propiedades de la entidad o posteriormente, por
  demanda. Su valor es uno de los elementos de la enumeración
  **FetchType**. Seleccione EAGER para obtener el valor de la propiedad
  simultáneamente con el resto de las propiedades de la entidad;
  seleccione LAZY para obtenerlo posteriormente, por demanda;
  alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es EAGER.

**ADVERTENCIA**: en algunos casos, la opción LAZY podría ocasionar que,
al ejecutar la aplicación, se produzca la excepción EclipseLink-6004.

#### Anotación BooleanField

La anotación **BooleanField** se utiliza para establecer atributos de
propiedades **BooleanProperty**. Esta anotación tiene un único elemento,
el cual se describe a continuación**:**

- **displayType** {<u>UNSPECIFIED</u>, DROPDOWN, CHECKBOX, TOGGLE}:
  indica el tipo de componente que se utiliza para mostrar el valor de
  la propiedad en las vistas (páginas) de consulta y/o registro. Su
  valor es uno de los elementos de la enumeración
  **BooleanDisplayType**. Seleccione DROPDOWN, CHECKBOX o TOGGLE para
  utilizar una lista desplegable, una casilla de verificación o un
  interruptor de palanca, respectivamente. Las opciones CHECKBOX y
  TOGGLE solo aplican si la columna de la base de datos que corresponde
  a la propiedad no permite valores nulos (vea el elemento **nullable**
  de la [Anotación ColumnField](#anotación-columnfield)).
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es DROPDOWN si la columna de la base de datos que
  corresponde a la propiedad permite valores nulos; y el valor
  establecido mediante el método **setDefaultBooleanDisplayType** del
  proyecto Maestro, si no los permite. El valor de este elemento también
  se puede especificar mediante el método **setBooleanDisplayType** de
  la meta‑propiedad.

#### Anotación BusinessKey

La anotación **BusinessKey** se utiliza para designar una propiedad como
clave de negocio de la entidad. Cada entidad puede tener una sola clave
de negocio. Las claves de negocio, también llamadas claves naturales,
son claves candidatas (por lo tanto, no admiten valores duplicados) que
representan atributos del mundo real con los que los usuarios de la
aplicación están familiarizados y, por lo tanto, permiten identificar
fácilmente las entidades. Solo se puede designar como clave de negocio a
propiedades de la clase **StringProperty**. Esta anotación no tiene
elementos.

#### Anotación ColumnField

La anotación **ColumnField** se utiliza para establecer atributos de la
columna de la base de datos que corresponde a la propiedad. Los
elementos de la anotación son**:**

- **calculable** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la columna
  es, o no, calculable. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE si la columna es calculable;
  en caso contrario, seleccione FALSE. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE. El valor de las columnas calculables no se almacena en la base
  de datos; su valor es calculado cuando es necesario. La expresión de
  valor de una columna calculable se especifica mediante el método
  [setCalculableValueExpression](#método-setcalculablevalueexpression)
  de la propiedad en el método **settleProperties** de la entidad. Si la
  columna es una referencia a otra entidad, el valor también se puede
  especificar mediante el método
  [setCalculableValueEntityReference](#método-setcalculablevalueentityreference).
  Toda columna calculable admite valores nulos y duplicados, y no es
  insertable ni actualizable; por lo tanto, si la columna es calculable
  no se deben especificar los elementos **nullable**, **insertable**,
  **updateable**, **unique** e **indexed**, descritos a continuación. El
  valor de este elemento también se puede especificar mediante el método
  protegido **setCalculable** de la meta‑propiedad.

- **nullable** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la columna
  admite, o no, valores nulos. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE si la columna admite valores
  nulos; en caso contrario, seleccione FALSE. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE. El valor de este elemento también se puede especificar mediante
  el método protegido **setNullable** de la meta‑propiedad.

- **insertable** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la columna
  es, o no, insertable; es decir, si los componentes para el manejo de
  la persistencia incluyen, o no, la columna en las operaciones insert.
  Su valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE si la columna es insertable; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es TRUE. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setInsertable** de la meta‑propiedad.

- **updateable** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la columna
  es, o no, actualizable; es decir, si los componentes para el manejo de
  la persistencia incluyen, o no, la columna en las operaciones update.
  Su valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE si la columna es actualizable; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es TRUE. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setUpdateable** de la meta‑propiedad.

- **unique** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la columna
  admite, o no, valores duplicados. Su valor es uno de los elementos de
  la enumeración **Kleenean**. Seleccione FALSE si la columna admite
  valores duplicados; en caso contrario, seleccione TRUE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE. Las columnas que corresponden a claves
  primarias (vea [Anotación PrimaryKey](#anotación-primarykey)),
  secuencias (vea [Anotación
  SequenceProperty](#anotación-sequenceproperty)), claves de negocio
  (vea [Anotación BusinessKey](#anotación-businesskey)) y claves únicas
  (vea [Anotación UniqueKey](#anotación-uniquekey)), no admiten valores
  duplicados, independientemente del valor de este elemento. El valor de
  este elemento también se puede especificar mediante el método
  protegido **setUnique** de la meta‑propiedad.

- **indexed** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la columna
  debe tener, o no, un índice. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione FALSE si la columna no necesita
  índice; en caso contrario, seleccione TRUE. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE. Las columnas que corresponden a claves primarias (vea
  [Anotación PrimaryKey](#anotación-primarykey)), secuencias (vea
  [Anotación SequenceProperty](#anotación-sequenceproperty)), claves de
  negocio (vea [Anotación BusinessKey](#anotación-businesskey)), claves
  únicas (vea [Anotación UniqueKey](#anotación-uniquekey)), nombres (vea
  [Anotación NameProperty](#anotación-nameproperty)), las columnas que
  hacen referencia a alguna entidad y las que no admiten duplicados (vea
  el elemento **unique** de esta misma anotación), tendrán índice,
  independientemente del valor de este elemento. El valor de este
  elemento también se puede especificar mediante el método protegido
  **setIndexed** de la meta‑propiedad.

#### Anotación DateField

La anotación **DateField** se utiliza para establecer atributos de
propiedades **DateProperty**. Los elementos de la anotación son:

- **disabledWeekends** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  valor de la propiedad puede ser, o no, un día de fin de semana (sábado
  o domingo). Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione FALSE si el valor de la propiedad puede ser
  un día de fin de semana; en caso contrario, seleccione TRUE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE. El valor de este elemento también se puede
  especificar mediante el método **setDisabledWeekends** de la
  meta‑propiedad.

- **disabledWeekdays** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  valor de la propiedad puede ser, o no, un día de semana (lunes a
  viernes). Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione FALSE si el valor de la propiedad puede ser
  un día de semana; en caso contrario, seleccione TRUE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE. El valor de este elemento también se puede
  especificar mediante el método **setDisabledWeekdays** de la
  meta‑propiedad.

- **disabledHolidays** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  valor de la propiedad puede ser, o no, un día feriado. Su valor es uno
  de los elementos de la enumeración **Kleenean**. Seleccione FALSE si
  el valor de la propiedad puede ser un día feriado; en caso contrario,
  seleccione TRUE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es FALSE. El valor de este elemento
  también se puede especificar mediante el método
  **setDisabledHolidays** de la meta‑propiedad.

- **disabledDays** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el valor
  de la propiedad puede ser, o no, cualquier día de la semana que no sea
  excluido por otro elemento de esta anotación. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione FALSE si el valor
  de la propiedad puede ser cualquier día de la semana; en caso
  contrario, seleccione TRUE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es FALSE. Este elemento
  es relevante solo si también se específica el valor del elemento
  **validator**, ya que los componentes de validación generados no lo
  utilizan.

- **disabledDates** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  valor de la propiedad puede ser, o no, cualquier fecha que no sea
  excluida por otro elemento de esta anotación. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione FALSE si el valor
  de la propiedad puede ser cualquier fecha; en caso contrario,
  seleccione TRUE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es FALSE. Este elemento es relevante
  solo si también se específica el valor del elemento **validator**, ya
  que los componentes de validación generados no lo utilizan.

- **yearRange** \[<u>5</u>:100\]: específica el intervalo predeterminado
  del año para esta propiedad. Su valor debe ser un número entero entre
  5 y 100. El valor predeterminado es 5. El valor de este elemento
  también se puede especificar mediante el método **setYearRange** de la
  meta‑propiedad.

- **converter:** específica el nombre de un componente personalizado que
  permite convertir el valor de la propiedad. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialConverterName** de la meta‑propiedad.

- **validator:** específica el nombre de un componente personalizado que
  permite validar el valor de la propiedad. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialValidatorName** de la meta‑propiedad.

#### Anotación DescriptionProperty

La anotación **DescriptionProperty** se utiliza para designar una
propiedad como propiedad descripción de la entidad. Cada entidad puede
tener una sola propiedad descripción. Solo se puede designar como
propiedad descripción a propiedades de la clase **StringProperty**. Esta
anotación no tiene elementos.

#### Anotación DiscriminatorColumn

La anotación **DiscriminatorColumn** se utiliza para designar una
propiedad como la columna discriminadora cuyo valor identifica la
subclase a la que pertenecen las instancias de la entidad (vea
[Anotación DiscriminatorValue](meta-programacion-entidades-parte-1#anotación-discriminatorvalue))**.** Esta
anotación no tiene elementos.

Para información complementaria sobre la discriminación de las
instancias en una jerarquía de clases, consulte la documentación de Java
(la sección [Entity
Inheritance](https://javaee.github.io/tutorial/persistence-intro003.html#BNBQN)
del capítulo [Introduction to the Java Persistence
API](https://javaee.github.io/tutorial/persistence-intro.html#BNBPZ) de
[The Java EE Tutorial](https://javaee.github.io/tutorial/toc.html) es un
buen punto de partida).

#### Anotación EmbeddedDocument

La anotación **EmbeddedDocument** se utiliza para especificar atributos
de una propiedad **StringProperty** que contiene la definición de un
documento incrustado. Los elementos de la anotación son:

- **sourceType** {<u>UNSPECIFIED</u>, IFRAME, URL, BOTH}: indica el tipo
  de definición de documento incrustado que puede almacenar la
  propiedad. Su valor es uno de los elementos de la enumeración
  **EmbeddedDocumentType**. Seleccione IFRAME para permitir la
  definición completa del componente **iframe**. Seleccione URL para
  permitir solo la URL del documento (atributo **src** del componente
  **iframe**); en este caso, los demás atributos del componente
  **iframe** generado se especifican mediante otros elementos de esta
  anotación. Seleccione BOTH para permitir cualquiera de las opciones
  anteriores. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es BOTH. El valor de este elemento
  también se puede especificar mediante el método
  **setEmbeddedDocumentType** de la meta‑propiedad.

- **style** {<u>UNSPECIFIED</u>, FIELD, POPUP}: indica el tipo de
  presentación del documento incrustado. Su valor es uno de los
  elementos de la enumeración **EmbeddedDocumentStyle**. Seleccione
  FIELD para presentar el documento en el campo de la vista (página)
  correspondiente a la propiedad. Seleccione POPUP para presentar el
  documento en una ventana emergente. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FIELD. El valor de este elemento también se puede especificar mediante
  el método **setEmbeddedDocumentStyle** de la meta‑propiedad.

- **displayWidth** \[**<u>0</u>:1920**\]: específica un trío de números
  de pixeles de ancho del documento en la vista, correspondientes a
  tamaño grande, mediano y pequeño, respectivamente. Especifique números
  enteros entre 144 y 1.920. Alternativamente, omita el elemento para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es el trío (640, 480, 320}. Si alguno de los valores
  especificados es mayor que 1.920, su valor será 1.920; si es menor o
  igual a 0, será el valor del correspondiente tamaño en el trío
  **displayHeight**; pero si ese valor es menor o igual a 0, será el
  valor del correspondiente tamaño en el trío predeterminado. La
  plataforma **jee2** utiliza el tamaño grande en campos de diálogos
  para visualización de documentos; el mediano, en campos de vistas
  (páginas) de presentación detallada; y el pequeño, en campos de vistas
  de presentación tabular, de encabezados Maestro/Detalle y de paneles
  de vista rápida.

- **displayHeight** \[**<u>0</u>:1080**\]: específica un trío de números
  de pixeles de alto del documento en la vista, correspondientes a
  tamaño grande, mediano y pequeño, respectivamente. Especifique números
  enteros entre 144 y 1.080. Alternativamente, omita el elemento para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es el trío (360, 270, 180}. Si alguno de los valores
  especificados es mayor que 1.080, su valor será 1.080; si es menor o
  igual a 0, será el valor del correspondiente tamaño en el trío
  **displayWidth**; pero si ese valor es mayor que 1.080, será 1.080, y
  si es menor o igual a 0, será el valor del correspondiente tamaño en
  el trío predeterminado. La plataforma **jee2** utiliza el tamaño
  grande en campos de diálogos para visualización de documentos; el
  mediano, en campos de vistas (páginas) de presentación detallada; y el
  pequeño, en campos de vistas de presentación tabular, de encabezados
  Maestro/Detalle y de paneles de vista rápida.

- **resizable** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el tamaño
  del documento se debe ajustar de manera dinámica y proporcional en
  función de las dimensiones reales del documento y de los valores
  especificados para los elementos **displayWidth** y **displayHeight**.
  Su valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para ajustar el tamaño; en caso contrario, seleccione
  FALSE. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es TRUE. El valor de este elemento también
  se puede especificar mediante el método **setResizable** de la
  meta‑propiedad.

- **frameBorder** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe
  mostrar o no un borde alrededor del documento en la vista. Este
  elemento solo se utiliza si el valor especificado, o determinado, para
  el elemento **sourceType** es URL o BOTH; si es BOTH, solo se utiliza
  cuando el valor de la propiedad sea una URL. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE para mostrar
  el borde; en caso contrario, seleccione FALSE. Alternativamente, omita
  el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo
  depende de la plataforma. El valor de este elemento también se puede
  especificar mediante el método **setFrameBorder** de la
  meta‑propiedad.

- **encryptedMedia** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se
  permite mostrar, o no, documentos encriptados. Este elemento solo se
  utiliza si el valor especificado, o determinado, para el elemento
  **sourceType** es URL o BOTH; si es BOTH, solo se utiliza cuando el
  valor de la propiedad sea una URL. Su valor es uno de los elementos de
  la enumeración **Kleenean**. Seleccione TRUE para permitir mostrar
  documentos encriptados; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo depende de la plataforma. El valor de este elemento
  también se puede especificar mediante el método **setEncryptedMedia**
  de la meta‑propiedad.

- **accelerometer** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se
  permite utilizar, o no, el acelerómetro del dispositivo al mostrar los
  documentos. Este elemento solo se utiliza si el valor especificado, o
  determinado, para el elemento **sourceType** es URL o BOTH; si es
  BOTH, solo se utiliza cuando el valor de la propiedad sea una URL. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para permitir el uso del acelerómetro; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo depende de la
  plataforma. El valor de este elemento también se puede especificar
  mediante el método **setAccelerometer** de la meta‑propiedad.

- **autoplay** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se permite
  utilizar, o no, la función de reproducción automática para mostrar los
  documentos. Este elemento solo se utiliza si el valor especificado, o
  determinado, para el elemento **sourceType** es URL o BOTH; si es
  BOTH, solo se utiliza cuando el valor de la propiedad sea una URL. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para permitir el uso de la función; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo depende de la plataforma. El valor
  de este elemento también se puede especificar mediante el método
  **setAutoplay** de la meta‑propiedad.

- **gyroscope** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se permite
  utilizar, o no, el giroscopio del dispositivo al mostrar los
  documentos. Este elemento solo se utiliza si el valor especificado, o
  determinado, para el elemento **sourceType** es URL o BOTH; si es
  BOTH, solo se utiliza cuando el valor de la propiedad sea una URL. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para permitir el uso del giroscopio; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo depende de la
  plataforma. El valor de este elemento también se puede especificar
  mediante el método **setGyroscope** de la meta‑propiedad.

- **pictureInPicture** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se
  permite utilizar, o no, la función de imagen-en-imagen
  (picture-in-picture o PiP) para mostrar los documentos. Este elemento
  solo se utiliza si el valor especificado, o determinado, para el
  elemento **sourceType** es URL o BOTH; si es BOTH, solo se utiliza
  cuando el valor de la propiedad sea una URL. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE para
  permitir el uso de la función; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo depende de la plataforma. El valor de este elemento
  también se puede especificar mediante el método
  **setPictureInPicture** de la meta‑propiedad.

- **fullScreen** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se permite
  mostrar, o no, los documentos en pantalla completa. Este elemento solo
  se utiliza si el valor especificado, o determinado, para el elemento
  **sourceType** es URL o BOTH; si es BOTH, solo se utiliza cuando el
  valor de la propiedad sea una URL. Su valor es uno de los elementos de
  la enumeración **Kleenean**. Seleccione TRUE para permitir mostrar los
  documentos en pantalla completa; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo depende de la plataforma. El valor de este elemento
  también se puede especificar mediante el método **setFullScreen** de
  la meta‑propiedad.

- **sourceURLs**<!-- -->`[]`: especifica una o más
  [URL](https://es.wikipedia.org/wiki/Localizador_de_recursos_uniforme)
  de sitios válidos para definir el valor de la propiedad. Para cada URL
  debe especificar al menos el
  [protocolo](https://es.wikipedia.org/wiki/Protocolo_de_red) y el
  [servidor o host](https://es.wikipedia.org/wiki/Host); opcionalmente
  puede especificar el [puerto de
  red](https://es.wikipedia.org/wiki/Puerto_de_red) y la
  [ruta](https://es.wikipedia.org/wiki/Ruta_(inform%C3%A1tica)). Si este
  elemento no se especifica, entonces la propiedad podrá contener una
  definición de documentos incrustados de cualquiera de los sitios en la
  [lista general](meta-programacion-apendices#lista-de-sitios-web-permitidos-o-no-permitidos)
  definida para la aplicación. El valor de este elemento también se
  puede especificar mediante el método **setEmbeddedDocumentURLs** de la
  meta‑propiedad.

- **searchURL**: especifica la URL de un sitio Web donde buscar el valor
  de la propiedad. Por ejemplo: <https://calendar.google.com/calendar>,
  <https://www.google.com/maps>, <https://www.youtube.com>. Si se
  especifica el elemento **sourceURLs**, el valor predeterminado de
  **searchURL** se deriva de la primera de las URL de **sourceURLs**; y
  si no se especifica, el valor predeterminado es
  <https://www.google.com>. El valor de este elemento también se puede
  especificar mediante el método **setSearchURL**.

**Nota**: el componente Web de las aplicaciones generadas con **jee2**
incluye el jar de [OWASP HTML
Sanitizer](https://github.com/OWASP/java-html-sanitizer/blob/master/docs/getting_started.md)
entre sus dependencias. OWASP HTML Sanitizer es un Sanitizer HTML de
fácil configuración que permite prevenir ataques del tipo [Cross-Site
Scripting (XSS)](https://es.wikipedia.org/wiki/Cross-site_scripting),
que podrían ocurrir por incluir HTML creado por terceros en su
aplicación web. Como parte de la refinación de la aplicación, se podrían
definir e implementar políticas de saneamiento de los documentos
incrustados utilizando OWASP HTML Sanitizer.

##### *Calendarios de Google Calendar*

La forma más sencilla de definir propiedades para que contengan la
definición de un calendario de Google Calendar es usando
**GoogleCalendarProperty**; esa clase extiende **StringProperty** e
inicializa el valor de los atributos propios de la definición de un
calendario de Google Calendar. Alternativamente, se pueden definir
utilizando la clase **StringProperty**, configurándola como se explica a
continuación:

- En la anotación **EmbeddedDocument** se debe especificar IFRAME en el
  elemento **sourceType**, GOOGLE_CALENDAR en el elemento **searchURL**,
  y EMBED_CALENDAR como única URL válida en el elemento **sourceURLs**;
  y en la anotación **StringField**, se debe especificar el convertidor
  especial GOOGLE_CALENDAR_EMBED_CONVERTER, como se muestra en el
  siguiente ejemplo.

``` java
@EmbeddedDocument(sourceType = EmbeddedDocumentType.IFRAME,
    searchURL = GOOGLE_CALENDAR, sourceURLs = EMBED_CALENDAR)
@StringField(converter = GOOGLE_CALENDAR_EMBED_CONVERTER)
public StringProperty calendario;
```

- Opcionalmente, se pueden utilizar constantes predefinidas en la
  entidad para establecer la descripción, la descripción corta y la
  descripción emergente de la propiedad, como se muestra en el siguiente
  ejemplo:

``` java
calendario.setDefaultDescription(
GOOGLE_CALENDAR_EMBED_SPANISH_DESCRIPTION
);
calendario.setDefaultShortDescription(
GOOGLE_CALENDAR_EMBED_SPANISH_SHORT_DESCRIPTION
);
calendario.setDefaultTooltip(
GOOGLE_CALENDAR_EMBED_SPANISH_TOOLTIP
);
```

##### *Mapas de Google Maps*

Utilizando el API de [Google Maps
Embed](https://developers.google.com/maps/documentation/embed/get-started),
el usuario de la aplicación puede fácilmente insertar mapas de Google
Maps, suministrando el nombre de un lugar, su dirección o sus
coordenadas geográficas.

Para utilizar el API en una aplicación generada con la plataforma
**jee2** de Adalid, es necesario obtener una clave del API y configurar
el servidor de aplicaciones en el que se ejecuta la aplicación, como se
explica en el capítulo **Uso de Google Maps Embed API** del documento
[Uso de Servicios en la Nube](#UsoServiciosNube).

La forma más sencilla de definir propiedades para que contengan la
definición de un mapa de Google Maps es usando **GoogleMapProperty**;
esa clase extiende **StringProperty** e inicializa el valor de los
atributos propios de la definición de un mapa de Google Maps. Por
ejemplo:

``` java
@EmbeddedDocument
public GoogleMapProperty mapa;
```

Adicionalmente se puede utilizar el método **setCoordinatesOnly** de
**GoogleMapProperty** para restringir el formato de entrada a
coordenadas latitud y longitud (en grados decimales) separadas por coma.

Alternativamente, se pueden definir utilizando la clase
**StringProperty**, configurándola como se explica a continuación:

- En la anotación **EmbeddedDocument** se debe especificar IFRAME en el
  elemento **sourceType**, GOOGLE_MAPS en el elemento **searchURL**, y
  EMBED_MAPS como única URL válida en el elemento **sourceURLs**; y en
  la anotación **StringField**, se debe especificar el convertidor
  especial GOOGLE_MAPS_EMBED_CONVERTER, como se muestra en el siguiente
  ejemplo.

``` java
@EmbeddedDocument(sourceType = EmbeddedDocumentType.IFRAME,
    searchURL = GOOGLE_MAPS, sourceURLs = EMBED_MAPS)
@StringField(converter = GOOGLE_MAPS_EMBED_CONVERTER)
public StringProperty mapa;
```

- Opcionalmente, se pueden utilizar constantes predefinidas en la
  entidad para establecer la descripción, la descripción corta y la
  descripción emergente de la propiedad, como se muestra en el siguiente
  ejemplo:

``` java
mapa.setDefaultDescription(
GOOGLE_MAPS_EMBED_SPANISH_DESCRIPTION
);
mapa.setDefaultShortDescription(
GOOGLE_MAPS_EMBED_SPANISH_SHORT_DESCRIPTION
);
mapa.setDefaultTooltip(
GOOGLE_MAPS_EMBED_SPANISH_TOOLTIP
);
```

##### *Vídeos de YouTube*

La forma más sencilla de definir propiedades para que contengan la
definición de un vídeo de YouTube es usando **YouTubeProperty**; esa
clase extiende **StringProperty** e inicializa el valor de los atributos
propios de la definición de un vídeo de YouTube. Alternativamente, se
pueden definir utilizando la clase **StringProperty**, configurándola
como se explica a continuación:

- En la anotación **EmbeddedDocument** se debe especificar IFRAME en el
  elemento **sourceType**, YOUTUBE en el elemento **searchURL**, y
  EMBED_YOUTUBE como única URL válida en el elemento **sourceURLs**; y
  en la anotación **StringField**, se debe especificar el convertidor
  especial YOUTUBE_EMBED_CONVERTER, como se muestra en el siguiente
  ejemplo.

``` java
@EmbeddedDocument(sourceType = EmbeddedDocumentType.IFRAME,
    searchURL = YOUTUBE, sourceURLs = EMBED_YOUTUBE)
@StringField(converter = YOUTUBE_EMBED_CONVERTER)
public StringProperty video;
```

- Opcionalmente, se pueden utilizar constantes predefinidas en la
  entidad para establecer la descripción, la descripción corta y la
  descripción emergente de la propiedad, como se muestra en el siguiente
  ejemplo:

``` java
vídeo.setDefaultDescription(
YOUTUBE_EMBED_SPANISH_DESCRIPTION
);
vídeo.setDefaultShortDescription(
YOUTUBE_EMBED_SPANISH_SHORT_DESCRIPTION
);
vídeo.setDefaultTooltip(
YOUTUBE_EMBED_SPANISH_TOOLTIP
);
```

#### Anotación EntityReferenceConversionValidation

La anotación **EntityReferenceConversionValidation** se utiliza para
configurar la forma en que las vistas (páginas) convierten y validan la
referencia (propiedad que hace referencia a otra entidad). Los elementos
de la anotación son:

- **customConverter** {<u>UNSPECIFIED</u>, TRUE, FALSE}: específica si
  existe un componente personalizado que permite convertir el valor de
  la propiedad. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE si la aplicación tiene un componente
  personalizado para la conversión de la referencia. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE, en cuyo caso se utilizará el componente generado para la
  conversión. El valor de este elemento también se puede especificar
  mediante el método **setCustomConverterEntityReference** de la
  meta‑propiedad.

- **restrictedAccess** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si es
  una referencia con o sin acceso restringido por las reglas de control
  de acceso. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE para que sea una referencia con acceso
  restringido; o FALSE, para que sea una referencia sin acceso
  restringido. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es TRUE. El valor de este elemento
  también se puede especificar mediante el método
  **setRestrictedAccessEntityReference** de la meta‑propiedad.

#### Anotación EntityReferenceDisplay

La anotación **EntityReferenceDisplay** se utiliza para configurar la
forma en que las vistas (páginas) muestran el valor de la referencia
(propiedad que hace referencia a otra entidad) y otros atributos
relacionados. Los elementos de la anotación son:

- **style** {<u>UNSPECIFIED</u>, CHARACTER_KEY, NAME,
  CHARACTER_KEY_AND_NAME, NAME_AND_CHARACTER_KEY}: especifica la forma
  en que las vistas (páginas) muestran el valor de la referencia. Su
  valor es uno de los elementos de la enumeración
  **EntityReferenceStyle**. Seleccione CHARACTER_KEY, NAME,
  CHARACTER_KEY_AND_NAME o NAME_AND_CHARACTER_KEY para que la vista
  muestre la clave alfanumérica (o de negocio), el nombre, la clave
  alfanumérica y el nombre, o el nombre y la clave alfanumérica,
  respectivamente. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es NAME. Si el valor es alguna de
  las opciones que incluyen NAME, y la entidad referenciada no tiene
  nombre, la página mostrará la clave alfanumérica en su lugar. Si el
  valor es alguna de las opciones que incluyen CHARACTER_KEY, y la
  entidad referenciada no tiene clave alfanumérica, la página mostrará
  la clave primaria en su lugar.

- **filter** {<u>UNSPECIFIED</u>, CHARACTER_KEY, NAME}: especifica la
  propiedad de la entidad referenciada que será utilizada por la función
  de filtro rápido de las vistas (páginas) de presentación tabular. Su
  valor es uno de los elementos de la enumeración
  **EntityReferenceProperty**. Seleccione CHARACTER_KEY o NAME para que
  la vista utilice la clave alfanumérica (o de negocio) o el nombre,
  respectivamente. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es CHARACTER_KEY. Si se selecciona
  NAME, y la entidad referenciada no tiene nombre, la página utilizará
  la clave alfanumérica en su lugar. Si se selecciona CHARACTER_KEY, y
  la entidad referenciada no tiene clave alfanumérica, la página
  utilizará la clave primaria en su lugar.

- **filterType** {<u>UNSPECIFIED</u>, LIST, TEXTBOX}: especifica el tipo
  de componente que será utilizado para filtrar las filas visibles en
  las vistas (páginas) de presentación tabular. Su valor es uno de los
  elementos de la enumeración **EntityReferenceFilterType**. Seleccione
  LIST para que la vista utilice una lista desplegable (drop-down list);
  esta opción solo es válida si la entidad referenciada es una
  enumeración. Seleccione TEXTBOX para que la vista utilice un cuadro de
  texto. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es TEXTBOX.

- **sort** {<u>UNSPECIFIED</u>, CHARACTER_KEY, NAME}: especifica la
  propiedad de la entidad referenciada que será utilizada por la función
  de ordenado rápido de las vistas (páginas) de presentación tabular. Su
  valor es uno de los elementos de la enumeración
  **EntityReferenceProperty**. Seleccione CHARACTER_KEY o NAME para que
  la vista utilice la clave alfanumérica (o de negocio) o el nombre,
  respectivamente. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es CHARACTER_KEY. Si se selecciona
  NAME, y la entidad referenciada no tiene nombre, la página utilizará
  la clave alfanumérica en su lugar. Si se selecciona CHARACTER_KEY, y
  la entidad referenciada no tiene clave alfanumérica, la página
  utilizará la clave primaria en su lugar.

#### Anotación EntityReferenceSearch

La anotación **EntityReferenceSearch** se utiliza para configurar la
forma en que las vistas (páginas) implementan la búsqueda del valor de
la referencia (propiedad que hace referencia a otra entidad) y,
adicionalmente, las vistas para mostrar el detalle y agregar una nueva
instancia de la entidad referenciada. Los elementos de la anotación son:

- **searchType** {<u>UNSPECIFIED</u>, LIST, RADIO, DISPLAY, NONE}:
  especifica el tipo de búsqueda. Su valor es uno de los elementos de la
  enumeración **SearchType**. Seleccione LIST, RADIO, DISPLAY o NONE
  para buscar mediante una lista desplegable (drop-down list), un grupo
  de botones de radio (radio buttons), una vista (página), o para no
  implementar ningún mecanismo de búsqueda, respectivamente.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es LIST, si la entidad corresponde a una enumeración; y
  DISPLAY, en los demás casos.

- **listStyle** {<u>UNSPECIFIED</u>, CHARACTER_KEY, NAME,
  CHARACTER_KEY_AND_NAME, PRIMARY_KEY_AND_CHARACTER_KEY,
  PRIMARY_KEY_AND_NAME}: especifica el tipo de lista desplegable que se
  utiliza para la búsqueda. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento **searchType** es LIST.
  Su valor es uno de los elementos de la enumeración **ListStyle**.
  Seleccione CHARACTER_KEY, NAME, CHARACTER_KEY_AND_NAME,
  PRIMARY_KEY_AND_CHARACTER_KEY o PRIMARY_KEY_AND_NAME para que la lista
  desplegable muestre la clave alfanumérica (o de negocio), el nombre,
  la clave alfanumérica y el nombre, la clave primaria y la clave
  alfanumérica, o la clave primaria y el nombre, respectivamente.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es CHARACTER_KEY.

- **radioColumns** \[<u>0</u>:10\] especifica el número de botones por
  línea en el grupo de botones de radio que se utiliza para la
  selección. Este elemento solo se utiliza cuando se selecciona mediante
  un grupo de botones de radio (radio buttons). Debe ser un número del 0
  al 10. Si su valor es 0, entonces todas las opciones se muestran en
  una sola línea. El valor predeterminado del atributo es 0.

- **sortField** {<u>UNSPECIFIED</u>, LABEL, VALUE}: especifica el campo
  que se utiliza para ordenar las opciones de la lista. Este elemento
  solo se utiliza cuando se selecciona mediante una lista desplegable
  (drop-down list) o un grupo de botones de radio (radio buttons). Su
  valor es uno de los elementos de la enumeración
  **ListOptionsSortField**. Seleccione LABEL o VALUE para ordenar por la
  etiqueta o por el valor, respectivamente. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo.

- **descending** {<u>UNSPECIFIED</u>, TRUE, FALSE}: específica si las
  opciones se muestran ordenadas de forma descendente. Este elemento
  solo se utiliza cuando se selecciona mediante una lista desplegable
  (drop-down list) o un grupo de botones de radio (radio buttons). Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para mostrar las opciones ordenadas de forma
  descendente; seleccione FALSE para mostrar las opciones ordenadas de
  forma ascendente. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es FALSE (orden ascendente).

- **displayFormat** {<u>UNSPECIFIED</u>, TABLE, TREE}: especifica el
  formato de la vista (página) que se utiliza para buscar y seleccionar
  instancias de la entidad referenciada. Este elemento solo se utiliza
  si el valor especificado, o determinado, para el elemento
  **searchType** es DISPLAY. Su valor es uno de los elementos de la
  enumeración **SearchDisplayFormat**. Seleccione TABLE o TREE para
  utilizar una vista (página) de presentación tabular o jerárquica
  (árbol), respectivamente. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TABLE.

- **displayMode** {<u>UNSPECIFIED</u>, READING, WRITING}: especifica el
  tipo de vista (página) que se utiliza para buscar, mostrar el detalle
  y agregar una nueva instancia de la entidad referenciada. Su valor es
  uno de los elementos de la enumeración **DisplayMode**. Seleccione
  READING o WRITING para utilizar una vista (página) de solo consulta o
  una vista de registro, respectivamente. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  READING.

- **returnUponCommit** {<u>UNSPECIFIED</u>, TRUE, FALSE}: específica si
  la vista (página) que se utiliza para la búsqueda y selección debe
  retornar automáticamente después de confirmar los cambios. Este
  elemento solo se utiliza cuando se selecciona mediante una página de
  lectura y escritura. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para retornar
  automáticamente después de confirmar; seleccione FALSE para permitir
  al usuario retornar manualmente. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es FALSE (retornar
  manualmente).

#### Anotación FileReference

La anotación **FileReference** se utiliza para designar propiedades
**StringProperty** como referencias a archivos cargados en el servidor.
Los elementos de la anotación son**:**

- **autoStart** {<u>UNSPECIFIED</u>, TRUE, FALSE}: específica si la
  operación de carga debe, o no, comenzar automáticamente al seleccionar
  los archivos. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE para que la operación de carga comience
  automáticamente; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE. El valor de este elemento también se puede
  especificar mediante el método **setFileUploadAutoStart** de la
  meta‑propiedad.

- **virusScan** {<u>UNSPECIFIED</u>, TRUE, FALSE}: específica si la
  operación de carga debe, o no, escanear los archivos cargados. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para escanear los archivos cargados; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es FALSE. El valor de
  este elemento también se puede especificar mediante el método
  **setFileUploadVirusScan** de la meta‑propiedad.

- **fileLimit** \[<u>1</u>:100\]: específica el número máximo de
  archivos que se pueden cargar en una misma operación. Su valor debe
  ser un número entero, mayor o igual a 1 y menor o igual que 100.
  Alternativamente, omita el elemento para utilizar el valor
  predeterminado del atributo. El valor predeterminado es 1. El valor de
  este elemento también se puede especificar mediante el método
  **setFileUploadFileLimit** de la meta‑propiedad.

- **undoLimit** \[0:4\]: específica el número máximo de veces que se
  puede eliminar y volver a cargar los archivos en una misma operación.
  Su valor debe ser un número entero, mayor o igual a 0 y menor o igual
  que 4. Alternativamente, omita el elemento para utilizar el valor
  predeterminado del atributo. El valor predeterminado es 2. El valor de
  este elemento también se puede especificar mediante el método
  **setFileUploadUndoLimit** de la meta‑propiedad.

- **max**: específica el tamaño máximo (en bytes). Su valor debe ser un
  número entero, mayor o igual a 0. Utilice 0 para permitir la carga de
  archivos hasta el tamaño máximo permitido por la plataforma (1 GiB).
  Alternativamente, omita el elemento para utilizar el valor
  predeterminado del atributo. El valor predeterminado es 131.072 (128
  KiB). El valor de este elemento también se puede especificar mediante
  el método **setMaxInputFileSize** de la meta‑propiedad.

- **types**<!-- -->`[]` {APPLICATION, AUDIO, DRAWING, IMAGE, MUSIC,
  TEXT, VIDEO}: especifica una o más extensiones MIME ([*Multipurpose
  Internet Mail
  Extensions*](http://es.wikipedia.org/wiki/Multipurpose_Internet_Mail_Extensions))
  que puede cargar la operación. Su valor es una lista de elementos de
  la enumeración **MimeType**. Omita el elemento para permitir la carga
  de archivos con cualquier extensión. El valor de este elemento también
  se puede especificar mediante el método **setValidInputFileTypes** de
  la meta‑propiedad.

- **regex**: especifica la expresión regular que deben satisfacer los
  nombres de los archivos que se pueden cargar. Para más información
  sobre expresiones regulares consulte la documentación de Java (la
  página [*Regular
  Expressions*](http://docs.oracle.com/javase/tutorial/essential/regex)
  es un buen punto de partida). **ADVERTENCIA**: la expresión debe ser
  válida tanto en Java como en JavaScript y, por lo tanto, no debe
  contener características específicas de ninguno de los dos lenguajes.
  El valor de este elemento también se puede especificar mediante el
  método **setValidInputFilePattern** de la meta‑propiedad.

- **storage** {<u>UNSPECIFIED</u>, FILE, ROW, ROW_AND_FILE}: especifica
  el tipo de almacenamiento de los archivos. Su valor es uno de los
  elementos de la enumeración **UploadStorageOption**. Seleccione FILE,
  ROW o ROW_AND_FILE para almacenar el archivo en el servidor de
  aplicaciones (web), en la base de datos, o en ambos, respectivamente.
  Alternativamente, omita el elemento para utilizar el valor
  predeterminado del atributo. El valor predeterminado es ROW_AND_FILE.
  El valor de este elemento también se puede especificar mediante el
  método **setUploadStorageOption** de la meta‑propiedad.

- **pathTemplate**: especifica la plantilla de ruta de los archivos
  cargados en el servidor de aplicaciones. Este elemento solo se utiliza
  si el valor especificado, o determinado, para el elemento **storage**
  es FILE o ROW_AND_FILE. El valor de este elemento también se puede
  especificar mediante el método **setPathTemplate** de la
  meta‑propiedad. La ruta del archivo se personaliza mediante esta
  plantilla, la cual puede contener secuencias de letras, números,
  guiones y guiones bajos (underscores), y una o más claves de elementos
  de datos. <u>Las claves se deben encerrar entre llaves</u>. La
  plantilla también puede contener nombres de propiedades de la entidad,
  <u>encerrados entre corchetes</u>; estos nombres son reemplazados por
  el valor que tiene la propiedad en la instancia de la entidad que
  corresponde al archivo cargado. Los elementos de la plantilla se
  pueden separar con puntos; esos puntos son reemplazados por el
  carácter de separación de rutas propio del sistema operativo: barra
  diagonal para Linux y barra diagonal invertida para Windows. La
  plantilla predeterminada es `{EntityName}.{References}.{UploadDate}`.
  Las claves de elementos de datos válidas son:

  - `EntityName`: nombre de la entidad que corresponde al archivo
    cargado.

  - `References`: nombre de la propiedad, o de la operación y el
    parámetro, que corresponde al archivo cargado.

  - `InstancePK`: clave primaria (id) de la instancia que corresponde al
    archivo cargado.

  - `InstanceBK`: clave de negocio (código) de la instancia que
    corresponde al archivo cargado.

  - `UploadDate`: fecha (yyyyMMdd) de carga del archivo.

  - `UploadYear`: año (yyyy) de carga del archivo.

  - `UploadMonth`: mes (MM) de carga del archivo.

  - `UploadDay`: día del mes (dd) de carga del archivo.

  - `UploadTime`: hora (HHmm) de carga del archivo.

  - `UploadUserPK`: clave primaria (id) del usuario que ejecuta la carga
    del archivo.

  - `UploadUserBK`: clave de negocio (código) del usuario que ejecuta la
    carga del archivo.

- **blobField**: especifica el nombre de la propiedad (de la misma
  entidad) donde se almacena el contenido del archivo. Este elemento
  solo se utiliza si el valor especificado, o determinado, para el
  elemento **storage** es ROW o ROW_AND_FILE. El valor de este elemento
  también se puede especificar mediante el método **setBlobFieldName**
  de la meta‑propiedad.

- **joinField**: especifica el nombre de la propiedad (de la misma
  entidad) que hace referencia a la tabla de la base de datos donde se
  almacena el contenido del archivo. Este elemento solo se utiliza si el
  valor especificado, o determinado, para el elemento **storage** es ROW
  o ROW_AND_FILE. El valor de este elemento también se puede especificar
  mediante el método **setJoinFieldName** de la meta‑propiedad.

- **loadField**: especifica el nombre de la propiedad (de la misma
  entidad) donde se almacena la fecha y la hora en que se cargó el
  archivo. La clase de la propiedad especificada debe ser
  **DateProperty** o **TimestampProperty**. El valor de este elemento
  también se puede especificar mediante el método **setLoadFieldName**
  de la meta‑propiedad.

- **textField**: especifica el nombre de la propiedad (de la misma
  entidad) donde se almacena la descripción del archivo. La clase de la
  propiedad especificada debe ser **StringProperty**. El valor de este
  elemento también se puede especificar mediante el método
  **setTextFieldName** de la meta‑propiedad.

#### Anotación Filter

**ADVERTENCIA**: a partir de la versión 4.5 la anotación **Filter** está
etiquetada como obsoleta (Deprecated) y ya no tiene efecto en la
generación de código. Por ahora no se elimina, para mantener la
compatibilidad con versiones anteriores; pero podría eliminarse en una
futura versión.

En lugar de esta anotación, para filtrar las instancias de la entidad
referenciada que se encuentran inactivas, utilice el método
[setSearchQueryFilter](meta-programacion-operaciones#método-setsearchqueryfilter) para definir el
filtro de búsqueda equivalente. Para filtrar con o sin acceso
restringido por las reglas de control de acceso, utilice el elemento
**restrictedAccess** de la anotación
[EntityReferenceConversionValidation](#anotación-entityreferenceconversionvalidation-1).

~~La anotación **Filter** se utiliza para especificar los filtros
automáticos que las vistas (páginas) implementan en la búsqueda del
valor de la referencia (propiedad que hace referencia a otra entidad).
Los elementos de la anotación son**:**~~

- ~~**inactive** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se deben
  filtrar (ignorar), o no, las instancias de la entidad referenciada que
  se encuentran inactivas (eliminadas lógicamente). Su valor es uno de
  los elementos de la enumeración **Kleenean**. Seleccione TRUE para
  filtrar; en caso contrario, seleccione FALSE. Alternativamente, omita
  el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE~~.

- ~~**owner** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se deben
  filtrar (ignorar), o no, las instancias de la entidad referenciada que
  son propiedad de un usuario diferente al que realiza la búsqueda (vea
  [Anotación OwnerProperty](#anotación-ownerproperty)). Su valor es uno
  de los elementos de la enumeración **Kleenean**. Seleccione TRUE para
  filtrar; en caso contrario, seleccione FALSE. Alternativamente, omita
  el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE~~.

- ~~**segment** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se deben
  filtrar (ignorar), o no, las instancias de la entidad referenciada que
  no pertenecen a uno de los segmentos autorizados al usuario que
  realiza la búsqueda (vea [Anotación
  SegmentProperty](#anotación-segmentproperty)). Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE para
  filtrar; en caso contrario, seleccione FALSE. Alternativamente, omita
  el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE~~.

#### Anotación ForeignKey

La anotación **ForeignKey** se utiliza para generar una clave foránea en
la base de datos para la referencia (propiedad que hace referencia a
otra entidad). Los elementos de la anotación son**:**

- **onDelete** {<u>UNSPECIFIED</u>, NONE, CASCADE, NULLIFY}: especifica
  la acción del gestor de base de datos al eliminar filas de la tabla de
  la base de datos correspondiente a la entidad referenciada. Su valor
  es uno de los elementos de la enumeración **OnDeleteAction**.
  Seleccione NONE, CASCADE o NULLIFY para impedir la eliminación cuando
  existan referencias a la instancia eliminada; eliminar las filas que
  contienen referencias a la instancia eliminada; o actualizar las filas
  que contienen referencias a la instancia eliminada, colocando valor
  nulo en la columna correspondiente a la referencia, respectivamente.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es NONE.

- **onUpdate** {<u>UNSPECIFIED</u>, NONE, CASCADE, NULLIFY}: especifica
  la acción del gestor de base de datos al modificar la clave primaria
  de filas de la tabla de la base de datos correspondiente a la entidad
  referenciada. Su valor es uno de los elementos de la enumeración
  **OnUpdateAction**. Seleccione NONE, CASCADE o NULLIFY para impedir la
  actualización cuando existan referencias a la instancia modificada;
  actualizar las filas que contienen referencias a la instancia
  modificada, colocando el nuevo valor de la clave primaria en la
  columna correspondiente a la referencia; o actualizar las filas que
  contienen referencias a la instancia modificada, colocando valor nulo
  en la columna correspondiente a la referencia, respectivamente.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es NONE.

#### Anotación GraphicImage

La anotación **GraphicImage** se utiliza para especificar atributos de
una propiedad **BinaryProperty** que contiene una imagen, pero no es la
propiedad imagen de la entidad (vea la anotación **ImageProperty**). Los
elementos de la anotación son:

- **displayWidth** \[**<u>0</u>:1920**\]: específica un trío de números
  de pixeles de ancho de la imagen en la vista, correspondientes a
  tamaño grande, mediano y pequeño, respectivamente. Especifique números
  enteros entre 24 y 1.920. Alternativamente, omita el elemento para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es el trío (288, 192, 96}. Si alguno de los valores
  especificados es mayor que 1.920, su valor será 1.920; si es menor o
  igual a 0, será el valor del correspondiente tamaño en el trío
  **displayHeight**; pero si ese valor es menor o igual a 0, será el
  valor del correspondiente tamaño en el trío predeterminado. La
  plataforma **jee2** utiliza el tamaño real o el tamaño grande de la
  imagen (cuando no sea posible determinar el real) en campos de
  diálogos para visualización de imágenes; el mediano, en campos de
  vistas (páginas) de presentación detallada; y el pequeño, en campos de
  vistas de presentación tabular, de encabezados Maestro/Detalle y de
  paneles de vista rápida.

- **displayHeight** \[**<u>0</u>:1080**\]: específica un trío de números
  de pixeles de alto de la imagen en la vista, correspondientes a tamaño
  grande, mediano y pequeño, respectivamente. Especifique un número
  entero entre 24 y 1.080. Alternativamente, omita el elemento para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es el trío (288, 192, 96}. Si alguno de los valores
  especificados es mayor que 1.080, su valor será 1.080; si es menor o
  igual a 0, será el valor del correspondiente tamaño en el trío
  **displayWidth**; pero si ese valor es mayor que 1.080, será 1.080, y
  si es menor o igual a 0, será el valor del correspondiente tamaño en
  el trío predeterminado. La plataforma **jee2** utiliza el tamaño real
  o el tamaño grande de la imagen (cuando no sea posible determinar el
  real) en campos de diálogos para visualización de imágenes; el
  mediano, en campos de vistas (páginas) de presentación detallada; y el
  pequeño, en campos de vistas de presentación tabular, de encabezados
  Maestro/Detalle y de paneles de vista rápida.

- **resizable** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el tamaño
  de la imagen se debe ajustar de manera dinámica y proporcional en
  función de las dimensiones reales de la imagen y de los valores
  especificados para los elementos **displayWidth** y **displayHeight**.
  Su valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para ajustar el tamaño; en caso contrario, seleccione
  FALSE. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es TRUE. El valor de este elemento también
  se puede especificar mediante el método **setResizable** de la
  meta‑propiedad.

#### Anotación ImageProperty

La anotación **ImageProperty** se utiliza para designar una propiedad
como propiedad imagen de la entidad. Cada entidad puede tener una sola
propiedad imagen. Para especificar los atributos de otras propiedades de
la entidad que contengan una imagen se utiliza la anotación
**GraphicImage**. Solo se puede designar como propiedad imagen a
propiedades de la clase **BinaryProperty**.

La plataforma **jee2** puede mostrar la propiedad imagen como avatar de
la entidad y como parte del panel de vista rápida (vea el elemento
overlay de la anotación **PropertyField**); por lo tanto, la propiedad
imagen no puede ser una propiedad de lectura restringida (vea el
elemento access de la anotación **PropertyField**).

Los elementos de la anotación son**:**

- **avatarShape** {<u>NONE</u>, CIRCLE, RECTANGLE}: especifica la forma
  de la imagen cuando se utiliza como avatar (representación gráfica de
  la identidad virtual de una entidad). Su valor es uno de los elementos
  de la enumeración **AvatarShape**. Seleccione CIRCLE o RECTANGLE para
  mostrar una imagen circular o rectangular, respectivamente.
  Alternativamente, omita el elemento o seleccione NONE para no utilizar
  la imagen como avatar. El valor predeterminado del atributo es NONE.

- **avatarDefault** {<u>NONE</u>, COMPANY, PERSON, UNKNOWN, UNSEEN,
  USER}: especifica el avatar de las instancias que no tienen imagen.
  Este elemento solo se utiliza si el valor especificado, o determinado,
  para el elemento **avatarShape** es distinto de NONE. Su valor es uno
  de los elementos de la enumeración **AvatarDefault**. Seleccione
  COMPANY, PERSON, USER o UNKNOWN para mostrar el avatar predeterminado
  de compañía, persona, usuario o desconocido, respectivamente.
  Seleccione UNSEEN para mostrar una imagen invisible, que ocupe el
  mismo espacio que ocuparía un avatar. Alternativamente, omita el
  elemento o seleccione NONE para no mostrar el avatar en las instancias
  que no tienen imagen. El valor predeterminado del atributo es NONE.

- **avatarWidth** \[**<u>0</u>:96**\]: específica el número de pixeles
  de ancho de la imagen en la vista, cuando se utiliza como avatar. Este
  elemento solo se utiliza si el valor especificado, o determinado, para
  el elemento **avatarShape** es distinto de NONE. Especifique un número
  entero entre 24 y 96. Alternativamente, omita el elemento para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es 36.

- **avatarHeight** \[**<u>0</u>:96**\]: específica el número de pixeles
  de alto de la imagen en la vista, cuando se utiliza como avatar. Este
  elemento solo se utiliza si el valor especificado, o determinado, para
  el elemento **avatarShape** es distinto de NONE. Especifique un número
  entero entre 24 y 96. Alternativamente, omita el elemento para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es 36.

- **displayWidth** \[**<u>0</u>:1920**\]: específica un trío de números
  de pixeles de ancho de la imagen en la vista, correspondientes a
  tamaño grande, mediano y pequeño, respectivamente. Especifique números
  enteros entre 24 y 1.920. Alternativamente, omita el elemento para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es el trío (288, 192, 96}. Si alguno de los valores
  especificados es mayor que 1.920, su valor será 1.920; si es menor o
  igual a 0, será el valor del correspondiente tamaño en el trío
  **displayHeight**; pero si ese valor es menor o igual a 0, será el
  valor del correspondiente tamaño en el trío predeterminado. La
  plataforma **jee2** utiliza el tamaño real o el tamaño grande de la
  imagen (cuando no sea posible determinar el real) en campos de
  diálogos para visualización de imágenes; el mediano, en campos de
  vistas (páginas) de presentación detallada; y el pequeño, en campos de
  vistas de presentación tabular, de encabezados Maestro/Detalle y de
  paneles de vista rápida.

- **displayHeight** \[**<u>0</u>:1080**\]: específica un trío de números
  de pixeles de alto de la imagen en la vista, correspondientes a tamaño
  grande, mediano y pequeño, respectivamente. Especifique un número
  entero entre 24 y 1.080. Alternativamente, omita el elemento para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es el trío (288, 192, 96}. Si alguno de los valores
  especificados es mayor que 1.080, su valor será 1.080; si es menor o
  igual a 0, será el valor del correspondiente tamaño en el trío
  **displayWidth**; pero si ese valor es mayor que 1.080, será 1.080, y
  si es menor o igual a 0, será el valor del correspondiente tamaño en
  el trío predeterminado. La plataforma **jee2** utiliza el tamaño real
  o el tamaño grande de la imagen (cuando no sea posible determinar el
  real) en campos de diálogos para visualización de imágenes; el
  mediano, en campos de vistas (páginas) de presentación detallada; y el
  pequeño, en campos de vistas de presentación tabular, de encabezados
  Maestro/Detalle y de paneles de vista rápida.

- **resizable** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el tamaño
  de la imagen se debe ajustar de manera dinámica y proporcional en
  función de las dimensiones reales de la imagen y de los valores
  especificados para los elementos **displayWidth** y **displayHeight**.
  Su valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para ajustar el tamaño; en caso contrario, seleccione
  FALSE. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es TRUE. El valor de este elemento también
  se puede especificar mediante el método **setResizable** de la
  meta‑propiedad.

#### Anotación InactiveIndicator

La anotación **InactiveIndicator** se utiliza para designar una
propiedad como indicador de inactividad (eliminación lógica) de la
entidad. Cada entidad puede tener un solo indicador de inactividad. Solo
se puede designar como indicador de inactividad a propiedades de la
clase **BooleanProperty**. Esta anotación no tiene elementos.

#### Anotación ManyToOne

La anotación **ManyToOne** se utiliza para establecer atributos de una
referencia (propiedad que hace referencia a otra entidad) para
relaciones con cardinalidad *varios-a-uno*. Los elementos de la
anotación son**:**

- **main** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la relación con
  la entidad referenciada corresponde, o no, a la relación principal con
  esa entidad. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE si la relación es la principal; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es FALSE. El elemento
  main, junto con el elemento **displayMode** de la anotación
  [EntityReferenceSearch](#anotación-entityreferencesearch-1), se usa
  para determinar las vistas (páginas) para buscar, mostrar el detalle y
  agregar una nueva instancia de la entidad referenciada por la
  meta‑propiedad.

- **menu** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las vistas
  (páginas) Maestro/Detalle generadas deben ser accesibles desde el menú
  de contexto de la entidad. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE si las vistas deben ser
  accesibles; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE para vistas de *Lectura y Escritura*, si la referencia posee una
  colección con agregaciones; en los demás casos, TRUE.

- **navigability** {<u>UNSPECIFIED</u>, BIDIRECTIONAL, UNIDIRECTIONAL}:
  especifica la navegabilidad entre las entidades relacionadas. Su valor
  es uno de los elementos de la enumeración **Navigability**. Seleccione
  BIDIRECTIONAL o UNIDIRECTIONAL para especificar navegabilidad
  bidireccional o unidireccional, respectivamente. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  BIDIRECTIONAL si se define una colección en la entidad referenciada;
  de lo contrario, UNIDIRECTIONAL. La navegabilidad bidireccional
  utiliza apuntadores en ambas entidades relacionadas para permitir ir
  de una a otra, en ambos sentidos. La navegabilidad unidireccional solo
  utiliza apuntadores en la entidad que contiene la referencia (el
  extremo *varios* de la relación) hacia la entidad referenciada (el
  extremo *uno* de la relación).

- **view** {<u>UNSPECIFIED</u>, TABLE, TABLE_AND_DETAIL, NONE}:
  especifica la disponibilidad de vistas (páginas) Maestro/Detalle de la
  entidad que tengan a la entidad referenciada como maestro. Su valor es
  uno de los elementos de la enumeración **MasterDetailView**.
  Seleccione TABLE, TABLE_AND_DETAIL o NONE para especificar solo vistas
  tabulares, vistas tabulares y detalladas, o ninguna vista,
  respectivamente. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es TABLE, si la entidad es del mismo
  tipo de recurso que la entidad referenciada (maestro) y además es
  existencialmente independiente (vea [Anotación
  EntityClass](meta-programacion-entidades-parte-1#anotación-entityclass)); TABLE_AND_DETAIL, si la entidad
  es del mismo tipo de recurso que la entidad referenciada (maestro)
  pero no es existencialmente independiente (vea [Anotación
  EntityClass](meta-programacion-entidades-parte-1#anotación-entityclass)); NONE en los demás casos.

- **viewSequence** \[**0:2.147.483.647**\]: específica el número de
  secuencia o posición relativa en la que se muestran las vistas
  (páginas) Maestro/Detalle de la entidad. Su valor debe ser un número
  entero entre 0 y 2.147.483.647. Alternativamente, omita el elemento
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es 0. Si todas las vistas tienen el mismo
  número de secuencia (0 o cualquier otro), entonces las vistas las
  muestran ordenadas por el nombre de la vista.

- **aboveMasterHeadingSnippet**: especifica la ruta y el nombre del
  snippet ubicado encima del encabezado del Maestro. Los snippets se
  deben agregar en el subdirectorio `resources/snippets/custom-made` del
  directorio `src/main/webapp` del módulo Web, o en algún subdirectorio
  de `resources/snippets/custom-made`; si el valor de
  **aboveMasterHeadingSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **aboveMasterHeadingSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente.

- **belowMasterHeadingSnippet**: especifica la ruta y el nombre del
  snippet ubicado debajo del encabezado del Maestro. Los snippets se
  deben agregar en el subdirectorio `resources/snippets/custom-made` del
  directorio `src/main/webapp` del módulo Web, o en algún subdirectorio
  de `resources/snippets/custom-made`; si el valor de
  **belowMasterHeadingSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **belowMasterHeadingSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente.

- **insideMasterHeadingSnippet**: especifica la ruta y el nombre del
  snippet ubicado dentro del encabezado del Maestro. Los snippets se
  deben agregar en el subdirectorio `resources/snippets/custom-made` del
  directorio `src/main/webapp` del módulo Web, o en algún subdirectorio
  de `resources/snippets/custom-made`; si el valor de
  **insideMasterHeadingSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **insideMasterHeadingSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente.

- **cascade**<!-- -->`[]` {<u>UNSPECIFIED</u>, ALL, PERSIST, MERGE,
  REMOVE, REFRESH, DETACH}: especifica una o más operaciones que deben
  ser propagadas en cascada. Su valor es uno de los elementos de la
  enumeración **CascadeType**. Omita el elemento o seleccione
  UNSPECIFIED para no propagar operaciones. Seleccione ALL para propagar
  todas las operaciones. Seleccione PERSIST, MERGE, REMOVE, REFRESH y/o
  DETACH para propagar la operación persist, merge, remove, refresh y/o
  detach, respectivamente.

- **fetch** {<u>UNSPECIFIED</u>, EAGER, LAZY}: especifica si la
  operación fetch obtiene la entidad relacionada simultáneamente con la
  entidad (EAGER) o posteriormente, por demanda (LAZY). Su valor es uno
  de los elementos de la enumeración **FetchType**. Seleccione EAGER o
  LAZY o, alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es EAGER si se define una colección
  actualizable en la entidad referenciada; de lo contrario, LAZY.

- **quickAdding** {<u>NONE</u>, ANY, MISSING}: especifica el filtro de
  la función Adición Rápida para esta relación. Su valor es uno de los
  elementos de la enumeración **QuickAddingFilter**. Seleccione ANY o
  MISSING para incluir todas las instancias o solo las instancias aún no
  agregadas, respectivamente. Seleccione NONE para inhabilitar la
  función Adición Rápida para esta relación. El valor predeterminado del
  atributo es NONE.

#### Anotación MasterSequence

La anotación **MasterSequence** se utiliza para establecer atributos
para calcular el siguiente valor de propiedades numéricas. Solo aplica a
propiedades de la clase **IntegerProperty** y solo se calcula en las
vistas (páginas) Maestro/Detalle de la entidad. Los elementos de la
anotación son**:**

- **masterField**: especifica el nombre de la propiedad que define el
  maestro de las vistas (páginas) Maestro/Detalle de la entidad en las
  que se debe calcular el siguiente valor de la propiedad.
  **ADVERTENCIA**: <u>la propiedad que define el maestro debe estar
  definida antes que la propiedad con la anotación **MasterSequence**
  que la especifica en este elemento</u>.

- **start** \[<u>1</u>:10.000\]: especifica el primer número de la
  serie. Debe ser un número entero del 1 al 10.000. El valor
  predeterminado es 1.

- **step** \[<u>1</u>:10.000\]: específica el operando para la regla
  **nextValueRule**. Su valor debe ser un número entero entre 1 y
  10.000. El valor predeterminado es 1.

- **nextValueRule** {<u>UNSPECIFIED</u>, ADD, CEILING}: especifica la
  regla para calcular el siguiente valor de la propiedad. Su valor es
  uno de los elementos de la enumeración **NextValueRule**. Seleccione
  ADD para calcular el siguiente valor de la propiedad sumando el valor
  de step al último valor calculado, Seleccione CEILING para que el
  siguiente valor de la propiedad sea el menor múltiplo de step que sea
  mayor al último valor calculado. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar la regla predeterminada. La regla
  predeterminada es ADD. En cualquier caso, la primera instancia de un
  maestro tendrá el valor especificado en el elemento start.

#### Anotación NameProperty

La anotación **NameProperty** se utiliza para designar una propiedad
como propiedad nombre de la entidad. Cada entidad puede tener una sola
propiedad nombre. Solo se puede designar como propiedad nombre a
propiedades de la clase **StringProperty**. Esta anotación no tiene
elementos.

#### Anotación NumericField

La anotación **NumericField** se utiliza para establecer atributos de
propiedades numéricas. Los elementos de la anotación son**:**

- **type** {<u>UNSPECIFIED</u>, CURRENCY, KNOB, NUMBER, PERCENT}:
  especifica el patrón de análisis que se utilizará al formatear y
  analizar el valor de la propiedad. Su valor es uno de los elementos de
  la enumeración **NumericFieldType**. Seleccione CURRENCY para monedas,
  PERCENT para porcentajes o NUMBER para los demás tipos de números.
  Adicionalmente, para números enteros (propiedades ByteProperty,
  ShortProperty e IntegerProperty o parámetros ByteParameter,
  ShortParameter e IntegerParameter), puede seleccionar KNOB, para
  utilizar un botón giratorio en lugar de un componente de texto. El
  valor de este elemento también se puede especificar mediante el método
  **setConverterType** de la meta‑propiedad.

- **step** \[1:N\]: especifica el incremento del botón giratorio. Solo
  aplica para números enteros, si el valor del elemento **type** es
  KNOB. Debe ser un número entero mayor o igual a 1. El valor
  predeterminado es 1.

- **divisor** \[1:N\]: específica el divisor para la regla
  **divisorRule**. Su valor debe ser un número entero entre 1 y otro
  número que depende de la clase de propiedad: 100, para
  **ByteProperty**; 10.000, para **ShortProperty**; y 1.000.000, para
  las demás clases. El valor predeterminado es 100. El valor de este
  elemento también se puede especificar mediante el método
  **setDivisor** de la meta‑propiedad.

- **divisorRule** {<u>UNSPECIFIED</u>, CHECK, CEILING, FLOOR, ROUND}:
  especifica la regla que se debe aplicar al almacenar valores de la
  propiedad en la base de datos. Su valor es uno de los elementos de la
  enumeración **DivisorRule**. Seleccione CHECK para comprobar que el
  valor de la propiedad sea múltiplo de **divisor**, Seleccione CEILING
  para ajustar el valor de la propiedad al menor múltiplo de **divisor**
  que sea mayor o igual al valor suministrado. Seleccione FLOOR para
  ajustar el valor de la propiedad al mayor múltiplo de **divisor** que
  sea menor o igual al valor suministrado. Seleccione ROUND para ajustar
  el valor de la propiedad al múltiplo de **divisor** más cercano al
  valor suministrado. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para no ejecutar acción alguna. El valor de este elemento
  también se puede especificar mediante el método **setDivisorRule** de
  la meta‑propiedad.

- **symbol**: específica el símbolo o unidad en la que se expresa el
  valor de la propiedad. Si se necesita un valor que varíe dependiendo
  de la configuración regional, adicionalmente especifique los valores
  regionales mediante los métodos **setDefaultSymbol** o
  **setLocalizedSymbol**. El valor predeterminado del atributo es **\$**
  o **%** si el patrón de análisis especificado en el elemento type es
  CURRENCY o PERCENT, respectivamente. El valor de este elemento también
  se puede especificar mediante el método **setSymbol** de la
  meta‑propiedad.

- **symbolPosition** {<u>UNSPECIFIED</u>, PREFIX, SUFFIX}: específica la
  posición del símbolo o unidad en la que se expresa el valor de la
  propiedad. Su valor es uno de los elementos de la enumeración
  **SymbolPosition**. Seleccione PREFIX para mostrar el símbolo antes
  del valor. Seleccione SUFFIX para mostrar el símbolo después del
  valor. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es SUFFIX. El valor de este elemento
  también se puede especificar mediante el método **setSymbolPosition**
  de la meta‑propiedad.

- **symbolSeparator:** específica si se debe incluir, o no, un espacio
  de separación entre el símbolo o unidad y el valor de la propiedad. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para incluir un espacio de separación; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE si el símbolo
  comienza o termina por una letra o un número, dependiendo del valor
  del elemento **symbolPosition**; de lo contrario, FALSE. El valor de
  este elemento también se puede especificar mediante el método
  **setSymbolSeparator** de la meta‑propiedad.

- **converter:** específica el nombre de un componente personalizado que
  permite convertir el valor de la propiedad. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialConverterName** de la meta‑propiedad.

- **validator:** específica el nombre de un componente personalizado que
  permite validar el valor de la propiedad. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialValidatorName** de la meta‑propiedad.

#### Anotación OneToOne

La anotación **OneToOne** se utiliza para establecer atributos de una
referencia (propiedad que hace referencia a otra entidad) para
relaciones con cardinalidad *uno-a-uno*. Los elementos de la anotación
son:

- **main** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la relación con
  la entidad referenciada corresponde, o no, a la relación principal con
  esa entidad. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE si la relación es la principal; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es FALSE. El elemento
  main, junto con el elemento **displayMode** de la anotación
  [EntityReferenceSearch](#anotación-entityreferencesearch-1), se usa
  para determinar las vistas (páginas) para buscar, mostrar el detalle y
  agregar una nueva instancia de la entidad referenciada por la
  meta‑propiedad.

- **navigability** {<u>UNSPECIFIED</u>, BIDIRECTIONAL, UNIDIRECTIONAL}:
  especifica la navegabilidad entre las entidades relacionadas. Su valor
  es uno de los elementos de la enumeración **Navigability**. Seleccione
  BIDIRECTIONAL o UNIDIRECTIONAL para especificar navegabilidad
  bidireccional o unidireccional, respectivamente. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  UNIDIRECTIONAL. La navegabilidad bidireccional utiliza apuntadores en
  ambas entidades relacionadas para permitir ir de una a otra, en ambos
  sentidos. La navegabilidad unidireccional solo utiliza apuntadores en
  la entidad que contiene la referencia hacia la entidad referenciada.

- **cascade**<!-- -->`[]` {<u>UNSPECIFIED</u>, ALL, PERSIST, MERGE,
  REMOVE, REFRESH, DETACH}: especifica una o más operaciones que deben
  ser propagadas en cascada. Su valor es uno de los elementos de la
  enumeración **CascadeType**. Omita el elemento o seleccione
  UNSPECIFIED para no propagar operaciones. Seleccione ALL para propagar
  todas las operaciones. Seleccione PERSIST, MERGE, REMOVE, REFRESH y/o
  DETACH para propagar la operación persist, merge, remove, refresh y/o
  detach, respectivamente.

- **fetch** {<u>UNSPECIFIED</u>, EAGER, LAZY}: especifica si la
  operación fetch obtiene la entidad relacionada simultáneamente con la
  entidad (EAGER) o posteriormente, por demanda (LAZY). Su valor es uno
  de los elementos de la enumeración **FetchType**. Seleccione EAGER o
  LAZY o, alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es LAZY.

- **detailView** {<u>UNSPECIFIED</u>, TRUE, FALSE}: especifica la
  disponibilidad de vistas (páginas) Maestro/Detalle de la entidad que
  tengan a la entidad referenciada como maestro. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE para generar
  vistas detalladas; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE.

- **menu** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las vistas
  (páginas) Maestro/Detalle generadas deben ser accesibles desde el menú
  de contexto de la entidad. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE si las vistas deben ser
  accesibles; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE.

- **viewSequence** \[**0:2.147.483.647**\]: específica el número de
  secuencia o posición relativa en la que se muestran las vistas
  (páginas) Maestro/Detalle de la entidad. Su valor debe ser un número
  entero entre 0 y 2.147.483.647. Alternativamente, omita el elemento
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es 0. Si todas las vistas tienen el mismo
  número de secuencia (0 o cualquier otro), entonces las vistas las
  muestran ordenadas por el nombre de la vista.

#### Anotación OwnerProperty

La anotación **OwnerProperty** se utiliza para designar una referencia
(propiedad que hace referencia a otra entidad) como propiedad
propietario de la entidad. Cada entidad puede tener una sola propiedad
propietario. Solo se puede designar como propiedad propietario a
referencias a la entidad **Usuario** del proyecto (vea [Método
setUserEntityClass](meta-programacion-proyectos#método-setapplicationmessageentityclass)). Al
establecer la propiedad propietario, la entidad se convierte en
*personalizable*, es decir, en una entidad que permite implementar
*control de acceso* *personalizado* (por usuario) a las instancias de la
entidad. Esta anotación no tiene elementos.

#### Anotación ParentProperty

La anotación **ParentProperty** se utiliza para designar una referencia
(propiedad que hace referencia a otra entidad) como propiedad padre de
la entidad. Cada entidad puede tener una sola propiedad padre. Solo se
puede designar como propiedad padre a referencias de varios-a-uno de la
entidad a sí misma. Al establecer la propiedad padre, la entidad se
convierte en *jerárquica*. Esta anotación no tiene elementos.

#### Anotación PasswordField

La anotación **PasswordField** se utiliza para especificar atributos de
una propiedad **StringProperty** que contiene una contraseña. Los
elementos de la anotación son**:**

- **autoComplete** {<u>UNSPECIFIED</u>, OFF, ON, CURRENT_PASSWORD,
  NEW_PASSWORD, ONE_TIME_CODE}: especifica si los campos de entrada de
  la propiedad deben tener habilitado, o no, el autocompletado. Cuando
  el usuario comienza a escribir en un campo que tiene habilitado el
  autocompletado, el navegador puede mostrar y/o permitir seleccionar
  alguna de las contraseñas escritas anteriormente. El valor de
  **autoComplete** es uno de los elementos de la enumeración
  **AutoComplete**. Seleccione ON u OFF para habilitar o inhabilitar el
  autocompletado, respectivamente. También puede seleccionar:
  CURRENT_PASSWORD, NEW_PASSWORD o ONE_TIME_CODE. Alternativamente,
  omita el atributo o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del navegador. El valor de este atributo también se
  puede especificar mediante el método **setAutoComplete** de la
  propiedad. **ADVERTENCIA**: el navegador podría ignorar la opción de
  autocompletado dada por la aplicación.

- **feedback** {<u>UNSPECIFIED</u>, TRUE, FALSE}: especifica si los
  campos de entrada de la propiedad deben mostrar, o no, el grado de
  *fortaleza* (débil, aceptable o fuerte) de la contraseña. Su valor es
  uno de los elementos de la enumeración **Kleenean**. Seleccione TRUE
  para mostrar el grado de fortaleza de la contraseña; en caso
  contrario, seleccione FALSE. Alternativamente, omita el atributo o
  seleccione UNSPECIFIED para utilizar el valor predeterminado. El valor
  predeterminado es TRUE si la propiedad no utiliza un componente
  personalizado para la validación y el valor del atributo
  **autoComplete** es ON o NEW_PASSWORD; y FALSE en caso contrario. El
  valor de este atributo también se puede especificar mediante el método
  **setPasswordFeedback** de la propiedad.

- **ignoreLastPass** {<u>UNSPECIFIED</u>, TRUE, FALSE}: especifica si
  los campos de entrada de la propiedad deben tener inhabilitado, o no,
  el [autocompletado de
  LastPass](https://www.lastpass.com/features/autofill). Su valor es uno
  de los elementos de la enumeración **Kleenean**. Seleccione TRUE para
  inhabilitar el autocompletado de LastPass; en caso contrario,
  seleccione FALSE. Alternativamente, omita el atributo o seleccione
  UNSPECIFIED para utilizar el valor predeterminado. El valor
  predeterminado es TRUE si el valor del atributo **autoComplete** es
  OFF o UNSPECIFIED; y FALSE en caso contrario. El valor de este
  atributo también se puede especificar mediante el método
  **setPasswordIgnoreLastPass** de la propiedad. **ADVERTENCIA**: el
  navegador podría ignorar la opción de autofill dada por la aplicación.

- **redisplay** {<u>UNSPECIFIED</u>, TRUE, FALSE}: especifica si los
  campos de entrada de la propiedad deben mostrar, o no, la última
  contraseña ingresada. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para mostrar la última
  contraseña ingresada; en caso contrario, seleccione FALSE.
  Alternativamente, omita el atributo o seleccione UNSPECIFIED para
  utilizar el valor predeterminado. El valor predeterminado es FALSE. El
  valor de este atributo también se puede especificar mediante el método
  **setPasswordRedisplay** de la propiedad.

- **toggleMask** {<u>UNSPECIFIED</u>, TRUE, FALSE}: especifica si los
  campos de entrada de la propiedad deben incluir, o no, el icono para
  mostrar y ocultar la contraseña. Su valor es uno de los elementos de
  la enumeración **Kleenean**. Seleccione TRUE para incluir el icono
  para mostrar y ocultar la contraseña; en caso contrario, seleccione
  FALSE. Alternativamente, omita el atributo o seleccione UNSPECIFIED
  para utilizar el valor predeterminado. El valor predeterminado es
  FALSE. El valor de este atributo también se puede especificar mediante
  el método **setPasswordToggleMask** de la propiedad.

#### Anotación PrimaryKey

La anotación **PrimaryKey** se utiliza para designar una propiedad como
clave primaria de la entidad. Cada entidad puede tener una sola clave
primaria. Solo se puede designar como clave primaria a propiedades de
dos clases: **IntegerProperty** y **LongProperty**. Si la entidad
representa una enumeración, es decir, su correspondiente meta‑entidad
extiende, directa o indirectamente, la clase
**AbstractPersistentEnumerationEntity**, entonces debe tener como clave
primaria una propiedad de la clase **IntegerProperty**; las demás
entidades deben tener como clave primaria una propiedad de la clase
**LongProperty**. Esta anotación no tiene elementos.

#### Anotación PropertyAggregation

La anotación **PropertyAggregation** se utiliza para establecer la
función de agregación de la propiedad. Los elementos de la anotación
son**:**

- **function** {<u>COUNT</u>, MINIMUM, MAXIMUM, SUM, AVERAGE,
  CUSTOM_MADE}: específica la función de agregación de la propiedad. Su
  valor es uno de los elementos de la enumeración **AggregateFunction**.
  Seleccione COUNT, MINIMUM, MAXIMUM, SUM, AVERAGE o CUSTOM_MADE para
  especificar cuenta, mínimo, máximo, suma, promedio o agregación
  programada por el usuario, respectivamente. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  COUNT. El valor de este elemento también se puede especificar mediante
  el método protegido **setAggregateFunction** de la meta‑propiedad.

- **title**: especifica el título de la función de agregación. Este
  elemento solo es necesario si la función es CUSTOM_MADE, pero puede
  usarse para especificar un título diferente al predeterminado de las
  demás funciones. El valor de este elemento también se puede
  especificar mediante el método protegido **setAggregateTitle** de la
  meta‑propiedad. Adicionalmente, para especificar el título en una
  configuración regional diferente a la predeterminada, debe utilizarse
  el método público **setLocalizedAggregateTitle** de la meta‑propiedad.

#### Anotación PropertyField

La anotación **PropertyField** se utiliza para establecer atributos
básicos de la propiedad. Los elementos de la anotación son**:**

- **access** {<u>UNSPECIFIED</u>, UNRESTRICTED, RESTRICTED_WRITING,
  RESTRICTED_READING}: especifica el tipo de control de acceso de la
  propiedad. Su valor es uno de los elementos de la enumeración
  **PropertyAccess**. Seleccione RESTRICTED_WRITING o RESTRICTED_READING
  para especificar acceso restringido de escritura o lectura,
  respectivamente. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED o UNRESTRICTED para especificar acceso no restringido.
  Este elemento no se utiliza si la propiedad es una contraseña (vea el
  elemento **password** de esta misma anotación); el acceso de las
  contraseñas siempre es RESTRICTED_READING. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setPropertyAccess** de la meta‑propiedad.

- **auditable** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la
  propiedad se debe incluir, o no, en las pistas de auditoría de las
  funciones de insert y update de la tabla de la base de datos que
  corresponde a la entidad. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para incluir la propiedad;
  en caso contrario, seleccione FALSE. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE. Este elemento no se utiliza si la clase de la propiedad es
  **BinaryProperty**, o si la propiedad es una contraseña (vea el
  elemento **password** de esta misma anotación); tales propiedades
  nunca son auditables. El valor de este elemento también se puede
  especificar mediante el método protegido **setAuditable** de la
  meta‑propiedad.

- ~~**password** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la
  propiedad es, o no, una contraseña. Solo aplica a propiedades
  StringProperty. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE si la propiedad es una contraseña; en
  caso contrario, seleccione FALSE. Alternativamente, omita el elemento
  o seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es FALSE. El valor de
  este elemento también se puede especificar mediante el método
  protegido **setPassword** de la meta‑propiedad.~~ **ADVERTENCIA**: a
  partir de la versión 6.3 este atributo está etiquetado como obsoleto
  (Deprecated) y ya no debe utilizarse; en su lugar, utilice la
  anotación **PasswordField**. Por ahora no se elimina, para mantener la
  compatibilidad con versiones anteriores, pero será eliminado en una
  próxima versión.

- **hidden** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la propiedad
  permanece, o no, oculta en las vistas (páginas) e informes. Su valor
  es uno de los elementos de la enumeración **Kleenean**. Seleccione
  TRUE si la propiedad permanece oculta; en caso contrario, seleccione
  FALSE. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es FALSE. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setHiddenField** de la meta‑propiedad.

- **hiddenWhenNull** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la
  propiedad se oculta, o no, al mostrar el resultado de la consulta en
  las vistas (páginas) de consulta y registro, cuando su valor es nulo.
  Su valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE si la propiedad se oculta; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es FALSE. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setHiddenWhenNullField** de la meta‑propiedad.

- **required** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la propiedad
  es, o no, obligatoriamente requerida por las vistas (páginas) de
  registro. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE si la propiedad es obligatoriamente
  requerida; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE si la propiedad no es la columna discriminadora (vea [Anotación
  DiscriminatorColumn](#anotación-discriminatorcolumn)); no es
  calculable ni admite nulos (vea [Anotación
  ColumnField](#anotación-columnfield)); y no tiene valor por omisión
  (vea [Método setDefaultValue](meta-programacion-operaciones#método-setdefaultvalue)); en caso
  contrario es FALSE. Este elemento no se utiliza si la clase de la
  propiedad es **BinaryProperty**, o si la propiedad permanece oculta
  (vea el elemento **hidden** de esta misma anotación); tales
  propiedades nunca son obligatoriamente requeridas. El valor de este
  elemento también se puede especificar mediante el método protegido
  **setRequired** de la meta‑propiedad.

- **create** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la propiedad
  es, o no, requerida por la operación insert de las vistas (páginas) de
  registro. Este elemento solo se utiliza si la propiedad es insertable
  (vea [Anotación ColumnField](#anotación-columnfield)). Su valor es uno
  de los elementos de la enumeración **Kleenean**. Seleccione TRUE si la
  propiedad es requerida por la operación insert; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es TRUE si la propiedad es requerida
  (vea el elemento **required** de esta misma anotación); y es
  insertable (vea [Anotación ColumnField](#anotación-columnfield)); y no
  está enlazada a un parámetro de un proceso de instancia (vea
  [Anotación ParameterField](meta-programacion-operaciones#anotación-parameterfield)); y no tiene
  valor por omisión aplicable a la operación insert (vea el [Método
  setDefaultValue](meta-programacion-operaciones#método-setdefaultvalue) y el elemento
  **defaultCondition** de esta misma anotación); en caso contrario es
  FALSE . Este elemento no se utiliza si la clase de la propiedad es
  **BinaryProperty**; o si la propiedad permanece oculta (vea el
  elemento **hidden** de esta misma anotación); o si la propiedad no es
  insertable ni tampoco calculable (vea [Anotación
  ColumnField](#anotación-columnfield)); tales propiedades nunca son
  requeridas por la operación insert. El valor de este elemento también
  se puede especificar mediante el método protegido **setCreateField**
  de la meta‑propiedad.

- **update** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la propiedad
  es, o no, requerida por la operación update de las vistas (páginas) de
  registro. Este elemento solo se utiliza si la propiedad es
  actualizable (vea [Anotación ColumnField](#anotación-columnfield)). Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE si la propiedad es requerida por la operación update;
  en caso contrario, seleccione FALSE. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE si la propiedad es actualizable (vea [Anotación
  ColumnField](#anotación-columnfield)); y no está enlazada a un
  parámetro de un proceso de instancia (vea [Anotación
  ParameterField](meta-programacion-operaciones#anotación-parameterfield)); y no tiene valor por
  omisión aplicable a la operación update (vea el [Método
  setDefaultValue](meta-programacion-operaciones#método-setdefaultvalue) y el elemento
  **defaultCondition** de esta misma anotación); en caso contrario es
  FALSE . Este elemento no se utiliza si la clase de la propiedad es
  **BinaryProperty**; o si la propiedad permanece oculta (vea el
  elemento **hidden** de esta misma anotación); o si la propiedad no es
  actualizable ni tampoco calculable (vea [Anotación
  ColumnField](#anotación-columnfield)); tales propiedades nunca son
  requeridas por la operación update. El valor de este elemento también
  se puede especificar mediante el método protegido **setUpdateField**
  de la meta‑propiedad.

- **createViaAPI** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la
  propiedad es, o no, requerida por la operación insert del API. Este
  elemento no se utiliza si la propiedad está designada como clave
  primaria, columna discriminadora, secuencia, o versión de la entidad;
  si es la clave primaria, entonces es requerida; si es la columna
  discriminadora, la secuencia o la versión, entonces no es requerida.
  Tampoco se utiliza si la propiedad no es insertable, es calculable o
  tiene valor por omisión incondicional en la operación insert; tales
  propiedades no son requeridas. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE si la propiedad es requerida
  por la operación insert del API; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE si la propiedad está enlazada a un parámetro de
  un proceso de instancia; en caso contrario es TRUE.

- **updateViaAPI** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la
  propiedad es, o no, requerida por la operación update del API. Este
  elemento no se utiliza si la propiedad está designada como clave
  primaria, columna discriminadora, secuencia, o versión de la entidad;
  si es la versión, entonces es requerida; si es la clave primaria, la
  columna discriminadora o la secuencia, entonces no es requerida.
  Tampoco se utiliza si la propiedad no es actualizable, es calculable o
  tiene valor por omisión incondicional en la operación update; tales
  propiedades no son requeridas. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE si la propiedad es requerida
  por la operación update del API; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE si la entidad es una enumeración o si la
  propiedad está enlazada a un parámetro de un proceso de instancia; en
  caso contrario es TRUE.

- **search** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la propiedad
  es, o no, un criterio de búsqueda básica en las vistas (páginas) de
  consulta y/o registro. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE si la propiedad es un
  criterio de búsqueda básica; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es TRUE si la propiedad no admite valores duplicados (vea
  [Anotación ColumnField](#anotación-columnfield)); o es una clave única
  (vea [Anotación UniqueKey](#anotación-uniquekey)); o es la clave de
  negocio (vea [Anotación BusinessKey](#anotación-businesskey)); o es la
  propiedad nombre (vea [Anotación
  NameProperty](#anotación-nameproperty)); o es la columna
  discriminadora (vea [Anotación
  DiscriminatorColumn](#anotación-discriminatorcolumn)); o es el
  indicador de inactividad (vea [Anotación
  InactiveIndicator](#anotación-inactiveindicator)); o es visible en las
  vistas (páginas) de consulta y/o registro tabular (vea el elemento
  **table** de esta misma anotación); y, además, no tiene acceso
  restringido de lectura (vea el elemento **access** de esta misma
  anotación) ni es una referencia a archivo (vea [Anotación
  FileReference](meta-programacion-operaciones#anotación-filereference)); en caso contrario es FALSE.
  Este elemento no se utiliza si la clase de la propiedad es
  **BinaryProperty**, o si la propiedad es una contraseña, permanece
  oculta o es calculable (vea los elementos **password** y **hidden** de
  esta misma anotación y el elemento **calculable** de la [Anotación
  ColumnField](#anotación-columnfield)); tales propiedades nunca son
  criterios de búsqueda básica. El valor de este elemento también se
  puede especificar mediante el método protegido **setSearchField** de
  la meta‑propiedad.

- **filter** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la propiedad
  es, o no, un criterio de búsqueda avanzada en las vistas (páginas) de
  consulta y/o registro. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE si la propiedad es un
  criterio de búsqueda avanzada; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es TRUE si la propiedad es un criterio de búsqueda básica
  (vea el elemento **search** de esta misma anotación); o si no tiene
  acceso restringido de lectura (vea el elemento **access** de esta
  misma anotación) ni es una referencia a archivo (vea [Anotación
  FileReference](meta-programacion-operaciones#anotación-filereference)); en caso contrario es FALSE.
  Este elemento no se utiliza si la clase de la propiedad es
  **BinaryProperty**, o si la propiedad es una contraseña, permanece
  oculta o es calculable (vea los elementos **password** y **hidden** de
  esta misma anotación y el elemento **calculable** de la [Anotación
  ColumnField](#anotación-columnfield)); tales propiedades nunca son
  criterios de búsqueda avanzada. El valor de este elemento también se
  puede especificar mediante el método protegido **setFilterField** de
  la meta‑propiedad.

- **columnFilter** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la
  propiedad debe tener, o no, el componente para filtrar en la barra de
  títulos de la tabla en las vistas (páginas) de consulta y/o registro.
  Este elemento solo se utiliza si el valor especificado, o determinado,
  para el elemento **filter** es TRUE. Seleccione TRUE si la propiedad
  debe tener el componente de filtro; en caso contrario, seleccione
  FALSE. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es el valor del elemento **filter**.

- **sort** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la propiedad es,
  o no, un criterio de ordenamiento en las vistas (páginas) de consulta
  y/o registro. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE si la propiedad es un criterio de
  ordenamiento; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE si la propiedad no tiene acceso restringido de lectura (vea el
  elemento **access** de esta misma anotación) ni es una referencia a
  archivo (vea [Anotación FileReference](meta-programacion-operaciones#anotación-filereference)); en
  caso contrario es FALSE. Este elemento no se utiliza si la clase de la
  propiedad es **BinaryProperty**, o si la propiedad es una contraseña o
  permanece oculta (vea los elementos **password** y **hidden** de esta
  misma anotación); tales propiedades nunca son criterios de
  ordenamiento. El valor de este elemento también se puede especificar
  mediante el método protegido **setSortField** de la meta‑propiedad.

- **table** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la propiedad
  es, o no, visible en las vistas (páginas) de consulta y/o registro
  tabular. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE si la propiedad es visible; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE si la propiedad
  no admite valores duplicados (vea [Anotación
  ColumnField](#anotación-columnfield)); o es una clave única (vea
  [Anotación UniqueKey](#anotación-uniquekey)); o es la clave de negocio
  (vea [Anotación BusinessKey](#anotación-businesskey)); o es la
  propiedad nombre (vea [Anotación
  NameProperty](#anotación-nameproperty)); o es la columna
  discriminadora (vea [Anotación
  DiscriminatorColumn](#anotación-discriminatorcolumn)); o es el
  indicador de inactividad (vea [Anotación
  InactiveIndicator](#anotación-inactiveindicator)); o es requerida (vea
  el elemento **required** de esta misma anotación); en caso contrario
  es FALSE. Este elemento no se utiliza si la clase de la propiedad es
  **BinaryProperty** y la propiedad no contiene una imagen (vea las
  anotaciones [GraphicImage](#anotación-graphicimage) e
  [ImageProperty](#anotación-imageproperty)); o si la propiedad es una
  contraseña o permanece oculta (vea los elementos **password** y
  **hidden** de esta misma anotación); tales propiedades nunca son
  visibles en las vistas (páginas) de consulta y/o registro tabular. El
  valor de este elemento también se puede especificar mediante el método
  protegido **setTableField** de la meta‑propiedad.

- **detail** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la propiedad
  es, o no, visible en las vistas (páginas) de consulta y/o registro
  detallado. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE si la propiedad es visible; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE. Este elemento
  no se utiliza si la clase de la propiedad es **BinaryProperty** y la
  propiedad no contiene una imagen (vea las anotaciones
  [GraphicImage](#anotación-graphicimage) e
  [ImageProperty](#anotación-imageproperty)); o si la propiedad
  permanece oculta (vea el elemento **hidden** de esta misma anotación);
  tales propiedades nunca son visibles en las vistas (páginas) de
  consulta y/o registro detallado. El valor de este elemento también se
  puede especificar mediante el método protegido **setDetailField** de
  la meta‑propiedad.

- **column** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la propiedad
  puede ser, o no, una columna de vistas definidas por el usuario final.
  Su valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE si la propiedad puede ser una columna; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE si la propiedad
  no tiene acceso restringido de lectura (vea el elemento **access** de
  esta misma anotación) ni es una referencia a archivo (vea [Anotación
  FileReference](meta-programacion-operaciones#anotación-filereference)); en caso contrario es FALSE.
  Este elemento no se utiliza si la clase de la propiedad es
  **BinaryProperty**, o si la propiedad es una contraseña o permanece
  oculta (vea los elementos **password** y **hidden** de esta misma
  anotación); tales propiedades nunca son una columna de vistas
  definidas por el usuario final. El valor de este elemento también se
  puede especificar mediante el método protegido **setColumnField** de
  la meta‑propiedad.

- **report** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la propiedad
  es, o no, incluida en el informe producido por la operación report de
  las vistas (páginas) de consulta y/o registro. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE si la
  propiedad es incluida; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es TRUE si la propiedad no admite valores duplicados (vea
  [Anotación ColumnField](#anotación-columnfield)); o es una clave única
  (vea [Anotación UniqueKey](#anotación-uniquekey)); o es la clave de
  negocio (vea [Anotación BusinessKey](#anotación-businesskey)); o es la
  propiedad nombre (vea [Anotación
  NameProperty](#anotación-nameproperty)); o es la columna
  discriminadora (vea [Anotación
  DiscriminatorColumn](#anotación-discriminatorcolumn)); o es el
  indicador de inactividad (vea [Anotación
  InactiveIndicator](#anotación-inactiveindicator)); o es requerida (vea
  el elemento **required** de esta misma anotación); y, además, no tiene
  acceso restringido de lectura (vea el elemento **access** de esta
  misma anotación) ni es una referencia a archivo (vea [Anotación
  FileReference](meta-programacion-operaciones#anotación-filereference)); en caso contrario es FALSE.
  Este elemento no se utiliza si la clase de la propiedad es
  **BinaryProperty**, o si la propiedad es una contraseña o permanece
  oculta (vea los elementos **password** y **hidden** de esta misma
  anotación); tales propiedades nunca son incluidas en los informes. El
  valor de este elemento también se puede especificar mediante el método
  protegido **setReportField** de la meta‑propiedad.

- **export** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la propiedad
  es, o no, incluida en el archivo producido por la operación export de
  las vistas (páginas) de consulta y/o registro. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE si la
  propiedad es incluida; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es TRUE si la propiedad no tiene acceso restringido de
  lectura (vea el elemento **access** de esta misma anotación) ni es una
  referencia a archivo (vea [Anotación
  FileReference](meta-programacion-operaciones#anotación-filereference)); en caso contrario es FALSE.
  Este elemento no se utiliza si la clase de la propiedad es
  **BinaryProperty**, o si la propiedad es una contraseña o permanece
  oculta (vea los elementos **password** y **hidden** de esta misma
  anotación); tales propiedades nunca son incluidas en los archivos. El
  valor de este elemento también se puede especificar mediante el método
  protegido **setExportField** de la meta‑propiedad.

- **<u>headertextless</u>** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si
  la propiedad es, o no, una propiedad sin título en las vistas
  (páginas) de consulta y/o registro tabular. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE si la
  propiedad es una propiedad sin título; en caso contrario, seleccione
  FALSE. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es FALSE.

- **heading** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la propiedad
  es, o no, parte del encabezado en las vistas (páginas)
  Maestro/Detalle, donde la entidad es el maestro. Su valor es uno de
  los elementos de la enumeración **Kleenean**. Seleccione TRUE si la
  propiedad es una propiedad del encabezado; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es TRUE si la propiedad no admite
  valores duplicados (vea [Anotación
  ColumnField](#anotación-columnfield)) y la entidad no tiene clave de
  negocio ni propiedad nombre; o es una clave única (vea [Anotación
  UniqueKey](#anotación-uniquekey)); o es la clave de negocio (vea
  [Anotación BusinessKey](#anotación-businesskey)); o es la propiedad
  nombre (vea [Anotación NameProperty](#anotación-nameproperty)); o es
  la propiedad estado (vea [Anotación
  StateProperty](#anotación-stateproperty)); o es la columna
  discriminadora (vea [Anotación
  DiscriminatorColumn](#anotación-discriminatorcolumn)); o es el
  indicador de inactividad (vea [Anotación
  InactiveIndicator](#anotación-inactiveindicator)); en caso contrario
  es FALSE. Este elemento no se utiliza si la clase de la propiedad es
  **BinaryProperty** y la propiedad no contiene una imagen (vea las
  anotaciones [GraphicImage](#anotación-graphicimage) e
  [ImageProperty](#anotación-imageproperty)); o si la propiedad tiene
  acceso restringido de lectura o permanece oculta (vea los elementos
  access y **hidden** de esta misma anotación); tales propiedades nunca
  son parte del encabezado en las vistas (páginas) Maestro/Detalle. El
  valor de este elemento también se puede especificar mediante el método
  protegido **setHeadingField** de la meta‑propiedad.

- **overlay** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la propiedad
  es, o no, parte del panel de vista rápida en las vistas (páginas)
  donde la entidad es referenciada. Su valor es uno de los elementos de
  la enumeración **Kleenean**. Seleccione TRUE si la propiedad es una
  propiedad del panel de vista rápida; en caso contrario, seleccione
  FALSE. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es TRUE si la propiedad no admite valores
  duplicados (vea [Anotación ColumnField](#anotación-columnfield)) y la
  entidad no tiene clave de negocio ni propiedad nombre; o es una clave
  única (vea [Anotación UniqueKey](#anotación-uniquekey)); o es la
  propiedad estado (vea [Anotación
  StateProperty](#anotación-stateproperty)); o es la columna
  discriminadora (vea [Anotación
  DiscriminatorColumn](#anotación-discriminatorcolumn)); o es el
  indicador de inactividad (vea [Anotación
  InactiveIndicator](#anotación-inactiveindicator)); en caso contrario
  es FALSE. Este elemento no se utiliza si la clase de la propiedad es
  **BinaryProperty** y la propiedad no contiene una imagen (vea las
  anotaciones [GraphicImage](#anotación-graphicimage) e
  [ImageProperty](#anotación-imageproperty)); o si la propiedad es una
  referencia a archivo (vea [Anotación
  FileReference](meta-programacion-operaciones#anotación-filereference)); o si la propiedad tiene
  acceso restringido de lectura o permanece oculta (vea los elementos
  access y **hidden** de esta misma anotación); tales propiedades nunca
  son parte del panel de vista rápida. El valor de este elemento también
  se puede especificar mediante el método protegido **setOverlayField**
  de la meta‑propiedad.

- **prominent** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la
  propiedad es, o no, prominente. Una propiedad prominente debería ser
  visible aun cuando no sea actualizable. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE si la
  propiedad es prominente; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE. El valor de este elemento también se puede
  especificar mediante el método protegido **setProminentField** de la
  meta‑propiedad.

- **immutable** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la
  propiedad es, o no, inmutable. Solo aplica a propiedades de una
  enumeración. El valor de las propiedades inmutables se almacena en el
  bundle de recursos básicos de la aplicación generada, de modo que el
  valor puede ser obtenido sin acceder a la base de datos. Su valor es
  uno de los elementos de la enumeración **Kleenean**. Seleccione TRUE
  si la propiedad es inmutable; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE. El valor de este elemento también se puede
  especificar mediante el método protegido **setImmutableField** de la
  meta‑propiedad.

- **serializable** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la
  propiedad es, o no, serializable. Su valor es uno de los elementos de
  la enumeración **Kleenean**. Seleccione TRUE si la propiedad es
  serializable; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE si la propiedad es calculable, o es un password, o es de tipo
  binario; de lo contrario, TRUE, pero se puede cambiar utilizando el
  método
  [setDefaultPropertyFieldSerializable](meta-programacion-proyectos#método-setdefaultpropertyfieldserializable)
  del proyecto maestro. El valor de este elemento también se puede
  especificar mediante el método protegido **setSerializableField** de
  la meta‑propiedad.

- **serializableIUID** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la
  propiedad se debe serializar, o no, como un IUID (Item Unique
  Identification). No aplica a propiedades primitivas solo a referencias
  a entidades). Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE si la propiedad se debe serializar como
  un IUID; en caso contrario, seleccione FALSE. Alternativamente, omita
  el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE si la propiedad es serializable; de lo contrario, TRUE, pero se
  puede cambiar utilizando el método
  [setDefaultPropertyFieldSerializableIUID](meta-programacion-proyectos#método-setdefaultpropertyfieldserializableiuid)
  del proyecto maestro. El valor de este elemento también se puede
  especificar mediante el método protegido **setSerializableIUID** de la
  meta‑propiedad.

- **defaultCondition** {IF_NULL_ON_INSERT, IF_NULL_ON_UPDATE, IF_NULL,
  UNCONDITIONALLY_ON_INSERT, UNCONDITIONALLY_ON_UPDATE,
  UNCONDITIONALLY}: especifica en qué circunstancias aplicar el valor
  por omisión de la propiedad. Su valor es uno de los elementos de la
  enumeración **DefaultCondition**. Seleccione IF_NULL_ON_INSERT,
  IF_NULL_ON_UPDATE, IF_NULL, UNCONDITIONALLY_ON_INSERT,
  UNCONDITIONALLY_ON_UPDATE o UNCONDITIONALLY para aplicar el valor por
  omisión si el valor es nulo en la operación insert; o si el valor es
  nulo en la operación update; o si el valor es nulo, tanto en insert
  como en update; o incondicionalmente en la operación insert; o
  incondicionalmente en la operación update; o incondicionalmente tanto
  en insert como en update, respectivamente. Alternativamente, omita el
  elemento para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es IF_NULL. El valor de este elemento
  también se puede especificar mediante el método protegido **set
  DefaultCondition** de la meta‑propiedad.

- **defaultCheckpoint** {DATABASE_TRIGGER, USER_INTERFACE,
  WHEREVER_POSSIBLE}: especifica en qué componente o componentes se debe
  aplicar el valor por omisión de la propiedad. Su valor es uno de los
  elementos de la enumeración **Checkpoint**. Seleccione
  DATABASE_TRIGGER o USER_INTERFACE si el valor por omisión se debe
  aplicar solamente en un disparador (trigger) de la base de datos o en
  la interfaz de usuario, respectivamente. Seleccione WHEREVER_POSSIBLE
  para aplicar el valor por omisión en ambos componentes (primero en la
  interfaz de usuario y luego en el disparador), siempre que sea
  posible; esta es la opción predeterminada. Cuando se especifica
  WHEREVER_POSSIBLE, si el valor especificado para el elemento
  **defaultCondition** es UNCONDITIONALLY, UNCONDITIONALLY_ON_INSERT o
  UNCONDITIONALLY_ON_UPDATE, el valor aplicado en el disparador se
  sobrepone al valor aplicado en la interfaz de usuario. El valor de
  este elemento también se puede especificar mediante el método
  protegido **set DefaultCheckpoint** de la meta‑propiedad.

- **defaultFunction** especifica el nombre de la función definida por el
  usuario que se utilizará para obtener el valor por omisión de la
  propiedad. La función solo se ejecutará en los disparadores (triggers)
  de la base de datos; por lo tanto, este elemento se utiliza solo si el
  valor especificado para el elemento **defaultCheckpoint** es
  DATABASE_TRIGGER; también si el elemento **defaultCheckpoint** es
  WHEREVER_POSSIBLE, pero solo si el valor del elemento
  **defaultCondition** es UNCONDITIONALLY, UNCONDITIONALLY_ON_INSERT o
  UNCONDITIONALLY_ON_UPDATE, ya que el valor se aplica en el disparador
  sin importar el valor aplicado en la interfaz de usuario. La función
  puede recibir como parámetros valores constantes o referencias a otras
  columnas de la misma tabla, calificadas con el seudo registro new; y
  si el valor especificado para el elemento **defaultCondition** es
  IF_NULL_ON_UPDATE o UNCONDITIONALLY_ON_UPDATE, entonces tales
  referencias también podrían ser calificadas con el seudo registro old.
  El valor de este elemento también se puede especificar mediante el
  método protegido **set DefaultFunction** de la meta‑propiedad.

- **defaultFunction** especifica el JSON Pointer (RFC 6901)
  predeterminado de la propiedad, utilizado para generar la operación de
  importación de archivos JSON de la entidad.

- **defaultJsonPointerType** {<u>PRIMARY</u>, HEADER, FOOTER}:
  especifica el tipo de JSON Pointer de la propiedad. Su valor es uno de
  los elementos de la enumeración **JsonPointerType**. Seleccione
  PRIMARY si el pointer es relativo a la raíz de los objetos JSON del
  Nodo Primario. Seleccione HEADER si el pointer es relativo a la raíz
  del archivo y corresponde a un elemento anterior al Nodo Primario.
  Seleccione FOOTER si el pointer es relativo a la raíz del archivo y
  corresponde a un elemento posterior al Nodo Primario.
  Alternativamente, omita el elemento para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  PRIMARY.

- **masterHeadingSnippet**: especifica la ruta y el nombre del snippet
  de la propiedad en el encabezado del Maestro en las vistas (páginas)
  Maestro/Detalle. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **masterHeadingSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **masterHeadingSnippet** no termina con `.xhtml`, ese sufijo
  se le agrega automáticamente. El valor de este elemento también se
  puede especificar mediante el método protegido
  **setMasterHeadingSnippetFileName** de la meta‑propiedad.

- **readingTableSnippet**: especifica la ruta y el nombre del snippet de
  la propiedad en las vistas (páginas) de consulta de presentación
  tabular. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingTableSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingTableSnippet** no termina con `.xhtml`, ese sufijo
  se le agrega automáticamente. El valor de este elemento también se
  puede especificar mediante el método protegido
  **setReadingTableSnippetFileName** de la meta‑propiedad.

- **writingTableSnippet**: especifica la ruta y el nombre del snippet de
  la propiedad en las vistas (páginas) de registro de presentación
  tabular. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingTableSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingTableSnippet** no termina con `.xhtml`, ese sufijo
  se le agrega automáticamente. El valor de este elemento también se
  puede especificar mediante el método protegido
  **setWritingTableSnippetFileName** de la meta‑propiedad.

- **readingDetailSnippet**: especifica la ruta y el nombre del snippet
  de la propiedad en las vistas (páginas) de consulta de presentación
  detallada. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingDetailSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingDetailSnippet** no termina con `.xhtml`, ese sufijo
  se le agrega automáticamente. El valor de este elemento también se
  puede especificar mediante el método protegido
  **setReadingDetailSnippetFileName** de la meta‑propiedad.

- **writingDetailSnippet**: especifica la ruta y el nombre del snippet
  de la propiedad en las vistas (páginas) de registro de presentación
  detallada. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingDetailSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingDetailSnippet** no termina con `.xhtml`, ese sufijo
  se le agrega automáticamente. El valor de este elemento también se
  puede especificar mediante el método protegido
  **setWritingDetailSnippetFileName** de la meta‑propiedad.

- **anchor**: especifica el nombre de otra propiedad a continuación de
  la cual se muestra esta propiedad en las vistas (páginas) de consulta
  y/o registro.

- **anchorType**: especifica el tipo de anclaje de la propiedad; el tipo
  de anclaje determina si la propiedad es mostrada de manera
  independiente o conjunta con su propiedad ancla en las vistas
  (páginas) de presentación detallada. Este elemento solo se utiliza si
  la propiedad está anclada a otra propiedad, usando el elemento
  **anchor**. Su valor es uno de los elementos de la enumeración
  **AnchorType**. Seleccione UNLINKED para mostrar la propiedad como un
  elemento contiguo pero independiente de su propiedad ancla. Seleccione
  BLOCK para mostrar la propiedad conjuntamente con su propiedad ancla,
  como un elemento de bloque, comenzando en una nueva línea y ocupando
  todo el ancho disponible. Seleccione INLINE para mostrar la propiedad
  conjuntamente con su propiedad ancla, como un elemento en línea.
  Seleccione INLINE_BLOCK para mostrar la propiedad como un elemento en
  línea, para la lectura; y como un elemento de bloque, para la
  escritura. Alternativamente, omita el elemento para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  UNLINKED.

- **responsivePriority** \[**0:6**\]: específica la prioridad de la
  columna correspondiente a la propiedad en las vistas (páginas) de
  consulta y registro tabular. La prioridad solo se utiliza si el
  elemento table es TRUE y el modo responsive de la tabla es PRIORITY.
  Su valor debe ser un número entero entre 0 y 6. Un valor más bajo
  significa una prioridad más alta. Alternativamente, omita el elemento
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es 0. Las columnas con valor 0 siempre se
  mostrarán. Las columnas con valores de prioridad más bajos se
  mostrarán en pantallas más pequeñas. A medida que aumenta el tamaño de
  la pantalla, se mostrarán las columnas con valores de prioridad más
  altos. La documentación de la versión actual (13) de PrimeFaces no
  ofrece mayores detalles sobre la implementación de
  **responsivePriority**. Experimentalmente se pudo establecer una
  relación directa entre el valor de **responsivePriority**, el ancho
  interno de la ventana (window.innerWidth) y el tamaño de fuente del
  elemento raíz (root em). El ancho mínimo para mostrar las columnas con
  prioridad ***p*** se puede calcular con la siguiente fórmula:
  **(*p* + 1) \* 10rem**, donde **1rem** corresponde al tamaño de fuente
  del elemento raíz. Por ejemplo, el tamaño de fuente predeterminado de
  Chrome Mobile es 16px. Tenga en cuenta que esta relación podría
  cambiar en próximas versiones de PrimeFaces. La siguiente tabla
  muestra el resultado de la fórmula para cada valor válido de
  **responsivePriority**.

| **responsivePriority** | **Ancho mínimo para mostrar la columna** | **Ancho con el tamaño de fuente predeterminado de Chrome Mobile** |
|:--:|:--:|:--:|
| 1 | 20rem | 320px |
| 2 | 30rem | 480px |
| 3 | 40rem | 640px |
| 4 | 50rem | 800px |
| 5 | 60rem | 960px |
| 6 | 70rem | 1120px |

- **sequence** \[**0:2.147.483.647**\]: específica el número de
  secuencia o posición relativa en la que se muestra la propiedad en las
  vistas (páginas) de consulta y/o registro. Su valor debe ser un número
  entero entre 0 y 2.147.483.647. Alternativamente, omita el elemento
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es 0. El valor 0 representa la posición de
  la definición de la propiedad en la entidad; por lo tanto, si ninguna
  propiedad tiene número de secuencia, las vistas muestran las
  propiedades en el orden en el que están definidas en la entidad.

- **inlineHelp** {<u>UNSPECIFIED</u>, SHORT_DESCRIPTION, DESCRIPTION,
  NONE}: especifica el atributo de la propiedad que se debe utilizar
  como ayuda en línea. Su valor es uno de los elementos de la
  enumeración **InlineHelpType**. Seleccione SHORT_DESCRIPTION para
  utilizar la descripción corta de la propiedad, establecida con el
  método **setDefaultShortDescription** o con el método
  **setLocalizedShortDescription**. Seleccione DESCRIPTION para utilizar
  la descripción corta de la propiedad, si ésta fue establecida; o, de
  lo contrario, la descripción de la propiedad, establecida con el
  método **setDefaultDescription** o con el método
  **setLocalizedDescription**. Seleccione NONE si desea que la propiedad
  no tenga ayuda en línea. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es DESCRIPTION.

#### Anotación QueryMapping

La anotación QueryMapping se utiliza para configurar las propiedades de
la referencia (propiedad que hace referencia a otra entidad) que se
incluyen en la vista (SQL) de la entidad. Esta anotación tiene un único
elemento, el cual se describe a continuación:

- **mapKeyProperties** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se
  incluyen, o no, propiedades clave (código, nombre, etc.) de la entidad
  referenciada en la vista (SQL) de la entidad. Su valor es uno de los
  elementos de la enumeración Kleenean. Seleccione TRUE para incluir
  propiedades clave; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es TRUE.

#### Anotación SegmentProperty

La anotación **SegmentProperty** se utiliza para designar una propiedad
como propiedad segmento de la entidad. Cada entidad puede tener una sola
propiedad segmento. Se puede designar como propiedad segmento a
referencias a cualquier entidad del proyecto. Alternativamente, es
posible definir segmentos con propiedades **LongProperty**. Al
establecer la propiedad segmento, la entidad se convierte en
*segmentable*, es decir, en una entidad que permite implementar *control
de acceso segmentado* (por segmento o conjunto de segmentos) a las
instancias de la entidad. Esta anotación tiene un único elemento, el
cual se describe a continuación:

- **entityClass**: clase de la meta‑entidad que contiene los segmentos.
  Este elemento opcional, y solo se utiliza solo si la propiedad es
  **LongProperty**. El valor predeterminado del atributo es
  `Entity.class`.

#### Anotación SequenceProperty

La anotación **SequenceProperty** se utiliza para designar una propiedad
como propiedad secuencia de la entidad. Cada entidad puede tener una
sola propiedad secuencia. Las secuencias son claves candidatas (por lo
tanto, no admiten valores duplicados) que permiten solo valores
numéricos. Solo se puede designar como propiedad secuencia a propiedades
de la clase **LongProperty**. Los elementos de la anotación son**:**

- **start** \[<u>1</u>:9.223.372.036.854.775.807\]: especifica el primer
  número de la secuencia. Debe ser un número entero del 1 al
  9.223.372.036.854.775.807, y tiene que ser menor que el valor
  especificado, o determinado, para el elemento stop. El valor
  predeterminado es 1.

- **stop** \[1:<u>9.223.372.036.854.775.807</u>\]: especifica el último
  número de la secuencia. Debe ser un número entero del 1 al
  9.223.372.036.854.775.807, y tiene que ser mayor que el valor
  especificado, o determinado, para el elemento start. El valor
  predeterminado es 9.223.372.036.854.775.807.

- **step** \[<u>1</u>:9.223.372.036.854.775.807\]: especifica el
  intervalo entre los números de la secuencia. Debe ser un número entero
  del 1 al 9.223.372.036.854.775.807, y tiene que ser menor o igual que
  la diferencia entre stop y start. El valor predeterminado es 1.

#### Anotación StateProperty

La anotación **StateProperty** se utiliza para designar una referencia
(propiedad que hace referencia a otra entidad) como propiedad estado de
la entidad. Cada entidad puede tener una sola propiedad estado. Se puede
designar como propiedad estado a referencias a una entidad que
represente una enumeración. Los elementos de la anotación son:

- **transitionUser**: nombre de la propiedad donde se almacena la
  referencia al usuario que ejecutó la operación de negocio que produjo
  la última transición. La clase de la propiedad especificada debe ser
  la clase de la entidad **Usuario** del proyecto (vea [Método
  setUserEntityClass](meta-programacion-proyectos#método-setapplicationmessageentityclass)).

- **transitionDateTime**: nombre de la propiedad donde se almacena la
  fecha, o fecha y hora, de la última transición. La clase de la
  propiedad especificada debe ser **DateProperty** o
  **TimestampProperty**.

#### Anotación StringField

La anotación **StringField** se utiliza para establecer atributos de
propiedades **StringProperty**. Los elementos de la anotación son**:**

- **minLength** \[0:maxLength\]: específica la cantidad mínima de
  caracteres que deben tener los valores de la propiedad. Su valor debe
  ser un número entero entre 0 y el valor del elemento **maxLength**. El
  valor predeterminado es 0. El valor de este elemento también se puede
  especificar mediante el método **setMinLength** de la meta‑propiedad.

- **maxLength**: \[0:32.767\]: específica la cantidad máxima de
  caracteres que pueden tener los valores de la propiedad. El valor
  mínimo para claves de negocio, propiedades nombre y otras propiedades
  indexadas es 1. Para el resto de las propiedades puede especificar 0,
  y así definir propiedades con longitud *ilimitada*, es decir,
  propiedades cuya longitud máxima es muy grande, usualmente mayor que 1
  GB, dependiendo de la plataforma destino de la aplicación. El valor
  predeterminado y el máximo valor permitido para este elemento es
  establecido mediante el método del proyecto Maestro correspondiente a
  la propiedad, según se indica a continuación:

  - Claves de negocio (`@BusinessKey`)

    - Método valor predeterminado:
      [setDefaultCharacterKeyMaxLength](meta-programacion-proyectos#método-setdefaultcharacterkeymaxlength)

      - Valor preestablecido: 30

    - Método valor máximo:
      [setMaximumStringIndexMaxLength](meta-programacion-proyectos#método-setmaximumstringindexmaxlength)

      - Valor preestablecido: 1.596

  - Propiedades Nombre (`@NameProperty`)

    - Método valor predeterminado:
      [setDefaultNamePropertyMaxLength](meta-programacion-proyectos#método-setdefaultnamepropertymaxlength)

      - Valor preestablecido: 100

    - Método valor máximo:
      [setMaximumStringIndexMaxLength](meta-programacion-proyectos#método-setmaximumstringindexmaxlength)

      - Valor preestablecido: 1.596

  - Otras propiedades indexadas (`@UniqueKey`, `@ColumnField` con
    `index` o `unique`)

    - Método valor predeterminado:
      [setDefaultStringIndexMaxLength](meta-programacion-proyectos#método-setdefaultstringindexmaxlength)

      - Valor preestablecido: 1.596

    - Método valor máximo:
      [setMaximumStringIndexMaxLength](meta-programacion-proyectos#método-setmaximumstringindexmaxlength)

      - Valor preestablecido: 1.596

  - Propiedades Descripción (`@DescriptionProperty`)

    - Método valor predeterminado:
      [setDefaultDescriptionPropertyMaxLength](meta-programacion-proyectos#método-setdefaultdescriptionpropertymaxlength)

      - Valor preestablecido: 2.000

    - Método valor máximo:
      [setMaximumStringFieldMaxLength](meta-programacion-proyectos#método-setmaximumstringfieldmaxlength)

      - Valor preestablecido: 32.767

  - Propiedades URL (`@UrlProperty`, `@UniformResourceLocator`)

    - Método valor predeterminado:
      [setDefaultUrlPropertyMaxLength](meta-programacion-proyectos#método-setdefaulturlpropertymaxlength)

      - Valor preestablecido: 2.000

    - Método valor máximo:
      [setMaximumStringFieldMaxLength](meta-programacion-proyectos#método-setmaximumstringfieldmaxlength)

      - Valor preestablecido: 32.767

  - Documentos incrustados (`@EmbeddedDocument`)

    - Método valor predeterminado:
      [setDefaultEmbeddedDocumentMaxLength](meta-programacion-proyectos#método-setdefaultembeddeddocumentmaxlength)

      - Valor preestablecido: 2.000

    - Método valor máximo:
      [setMaximumStringFieldMaxLength](meta-programacion-proyectos#método-setmaximumstringfieldmaxlength)

      - Valor preestablecido: 32.767

  - Referencias a archivos (`@FileReference`)

    - Método valor predeterminado:
      [setDefaultFileReferenceMaxLength](meta-programacion-proyectos#método-setdefaultfilereferencemaxlength)

      - Valor preestablecido: 2.000

    - Método valor máximo:
      [setMaximumStringFieldMaxLength](meta-programacion-proyectos#método-setmaximumstringfieldmaxlength)

      - Valor preestablecido: 32.767

  - Las demás propiedades

    - Método valor predeterminado:
      [setDefaultStringFieldMaxLength](meta-programacion-proyectos#método-setdefaultstringfieldmaxlength)

      - Valor preestablecido: 2.000

    - Método valor máximo:
      [setMaximumStringFieldMaxLength](meta-programacion-proyectos#método-setmaximumstringfieldmaxlength)

      - Valor preestablecido: 32.767

> El valor del elemento **maxLength** también se puede especificar
> mediante el método **setMaxLength** de la meta‑propiedad.
>
> **ADVERTENCIA**: a partir de la versión 4.7, si la propiedad permite
> el uso del formato de texto enriquecido (vea el elemento
> **richTextFormat** de esta misma anotación), entonces se ignora el
> valor de **maxLength** y la propiedad tendrá longitud *ilimitada*.

- **displayLength**: \[0:32.767\]: específica la cantidad de caracteres
  que se utiliza para calcular el tamaño del componente correspondiente
  a la propiedad o parámetro en las vistas (páginas) de la aplicación.
  Su valor debe ser un número entero entre 0 y 32.767. El valor
  predeterminado es el valor, especificado o determinado, del elemento
  **maxLength**. Especifique 0 para utilizar el máximo permitido por la
  plataforma.

- **mask**: especifica la plantilla de la máscara para capturar los
  valores de la propiedad. El valor de este elemento también se puede
  especificar mediante el método **setInputMask** de la meta‑propiedad.
  La plantilla puede tener una parte opcional; esa parte se debe colocar
  entre corchetes. Por ejemplo, la plantilla "(999) 999-9999\[ x9999\]"
  serviría para capturar números telefónicos, con un número opcional de
  extensión. Los caracteres que tienen un significado especial en la
  plantilla son:

  - El número **9** representa un solo dígito, de **0** a **9**.

  - La letra **a** minúscula representa un solo carácter alfabético, de
    **A** a **Z** o de **a** a **z**.

  - El asterisco **\*** representa un solo carácter alfanumérico, de
    **0** a **9**, de **A** a **Z** o de **a** a **z**.

- **slotChar**: especifica el carácter que se muestra al capturar los
  valores de la propiedad con una máscara, para resaltar donde el
  usuario debe escribir una letra o número. Este elemento solo se
  utiliza si se especifica un valor para el elemento mask. No puede ser
  un carácter de control. Su valor predeterminado es el guion bajo
  (underscore). El valor de este elemento también se puede especificar
  mediante el método **setSlotChar** de la meta‑propiedad.

- **regex**: especifica la expresión regular que deben satisfacer los
  valores de la propiedad. Para más información sobre expresiones
  regulares consulte la documentación de Java (la página [*Regular
  Expressions*](http://docs.oracle.com/javase/tutorial/essential/regex)
  es un buen punto de partida). El valor de este elemento también se
  puede especificar mediante el método **setPattern** de la
  meta‑propiedad.

- **fetch** {<u>UNSPECIFIED</u>, EAGER, LAZY}: especifica si la
  operación de consulta obtiene el valor de la propiedad simultáneamente
  con el resto de las propiedades de la entidad o posteriormente, por
  demanda. Este elemento solo aplica si la longitud de la propiedad es
  *ilimitada*, es decir, su **maxLength** es 0. Su valor es uno de los
  elementos de la enumeración **FetchType**. Seleccione EAGER para
  obtener el valor de la propiedad simultáneamente con el resto de las
  propiedades de la entidad; seleccione LAZY para obtenerlo
  posteriormente, por demanda; alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es EAGER.

- **autoComplete** {<u>UNSPECIFIED</u>, OFF, ON, NAME, GIVEN_NAME,
  FAMILY_NAME, USERNAME, EMAIL, TEL, ORGANIZATION, STREET_ADDRESS,
  POSTAL_CODE o COUNTRY}: especifica si los campos de entrada de la
  propiedad deben tener habilitado, o no, el autocompletado. Cuando el
  usuario comienza a escribir en un campo que tiene habilitado el
  autocompletado, el navegador puede mostrar y/o permitir seleccionar
  alguno de los valores escritos anteriormente. El valor de
  **autoComplete** es uno de los elementos de la enumeración
  **AutoComplete**. Seleccione ON u OFF para habilitar o inhabilitar el
  autocompletado, respectivamente. También puede seleccionar: NAME,
  GIVEN_NAME, FAMILY_NAME, USERNAME, EMAIL, TEL, ORGANIZATION,
  STREET_ADDRESS, POSTAL_CODE o COUNTRY. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del navegador. El valor de este elemento también se
  puede especificar mediante el método **setAutoComplete** de la
  propiedad. **ADVERTENCIA**: el navegador podría ignorar la opción de
  autocompletado dada por la aplicación.

- **repeatable**: especifica si el proceso puede ser ejecutado
  repetidamente sobre el mismo recurso o contexto. Especifique `true`
  para permitir su repetición (por ejemplo, en operaciones idempotentes,
  recálculos, propagaciones o pasos de rutinas de usuario ya
  completados); en caso contrario, especifique `false`. El valor
  predeterminado de este atributo es `false`.

- **speakable** {<u>UNSPECIFIED</u>, TRUE, FALSE}: especifica si la
  propiedad permite, o no, el dictado de su valor mediante
  reconocimiento de voz en las vistas (páginas) de la aplicación. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para habilitar el reconocimiento de voz (requiere una
  longitud máxima superior a 15 caracteres); en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado habilita el reconocimiento de voz si la propiedad
  utiliza formato de texto enriquecido, es un objeto grande (CLOB) o
  tiene una longitud máxima superior a 30 caracteres. Si la propiedad
  utiliza una máscara, o es la clave de negocio, una contraseña, un
  texto variante, un documento incrustado, una referencia a un archivo
  cargado o una URL, este elemento no es relevante ya que tales campos
  no admiten dictado por voz.

- **letterCase** {<u>UNSPECIFIED</u>, LOWER, UPPER, CAPITALIZED,
  CAPITALIZED_NAME}: especifica la conversión que se debe realizar al
  almacenar valores de la propiedad en la base de datos. Su valor es uno
  de los elementos de la enumeración **LetterCase**. Seleccione LOWER,
  UPPER, CAPITALIZED o CAPITALIZED_NAME para convertir todos los
  caracteres a minúsculas, todos a mayúsculas, el primer carácter de
  cada palabra a mayúscula y el resto a minúsculas, o el primer carácter
  de cada palabra a mayúscula, exceptuando las partículas
  preposicionales o nobiliarias (de, del, de la, d’, l’, o’, etc.),
  respectivamente. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para no ejecutar conversión alguna. El valor de este
  elemento también se puede especificar mediante el método
  **setLetterCase** de la meta‑propiedad.

- **allowDiacritics** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se
  permiten, o no, signos diacríticos al almacenar valores de la
  propiedad en la base de datos. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para permitir signos
  diacríticos; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE. El valor de este elemento también se puede especificar mediante
  el método **setAllowDiacritics** de la meta‑propiedad.

- **richTextFormat** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la
  propiedad permite, o no, el uso del formato de texto enriquecido
  (RTF). Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE para permitir utilizar formato de texto
  enriquecido; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE. El valor de este elemento también se puede especificar mediante
  el método **setRichTextFormat** de la meta‑propiedad.

- **converter:** específica el nombre de un componente personalizado que
  permite convertir el valor de la propiedad. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialConverterName** de la meta‑propiedad.

- **validator:** específica el nombre de un componente personalizado que
  permite validar el valor de la propiedad. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialValidatorName** de la meta‑propiedad.

#### Anotación TimeField

La anotación **TimeField** se utiliza para establecer atributos de
propiedades **TimeProperty**. Los elementos de la anotación son:

- **precision** \[0:6\]: específica la precisión o cantidad de decimales
  (en los segundos) de la propiedad. Su valor debe ser un número entero
  entre 0 y 6. El valor predeterminado dependerá de cada plataforma. El
  valor de este elemento también se puede especificar mediante el método
  **setPrecision** de la meta‑propiedad.

- **minHour** \[0:23\]: específica el menor valor que puede tomar la
  hora en esta propiedad. Su valor debe ser un número entero entre 0
  y 23. El valor predeterminado es 0. El valor predeterminado dependerá
  de cada plataforma. El valor de este elemento también se puede
  especificar mediante el método **setMinHour** de la meta‑propiedad.

- **maxHour** \[0:23\]: específica el mayor valor que puede tomar la
  hora en esta propiedad. Su valor debe ser un número entero entre 0
  y 23. El valor predeterminado es 23. El valor de este elemento también
  se puede especificar mediante el método **setMaxHour** de la
  meta‑propiedad.

- **stepHour** \[0:23\]: específica el valor del incremento de la hora
  de esta propiedad. Su valor debe ser un número entero entre 0 y 23. El
  valor predeterminado es 1. El valor de este elemento también se puede
  especificar mediante el método **setStepHour** de la meta‑propiedad.

- **minMinute** \[0:59\]: específica el menor valor que pueden tomar los
  minutos en esta propiedad. Su valor debe ser un número entero entre 0
  y 59. El valor predeterminado es 0. El valor de este elemento también
  se puede especificar mediante el método **setMinMinute** de la
  meta‑propiedad.

- **maxMinute** \[0:59\]: específica el mayor valor que pueden tomar los
  minutos en esta propiedad. Su valor debe ser un número entero entre 0
  y 59. El valor predeterminado es 59. El valor de este elemento también
  se puede especificar mediante el método **setMaxMinute** de la
  meta‑propiedad.

- **stepMinute** \[0:59\]: específica el valor del incremento de los
  minutos hora de esta propiedad. Su valor debe ser un número entero
  entre 0 y 59. El valor predeterminado es 1. El valor de este elemento
  también se puede especificar mediante el método **setStepMinute** de
  la meta‑propiedad.

- **minSecond** \[0:59\]: específica el menor valor que pueden tomar los
  segundos en esta propiedad. Su valor debe ser un número entero entre 0
  y 59. El valor predeterminado es 0. El valor de este elemento también
  se puede especificar mediante el método **setMinSecond** de la
  meta‑propiedad.

- **maxSecond** \[0:59\]: específica el mayor valor que pueden tomar los
  segundos en esta propiedad. Su valor debe ser un número entero entre 0
  y 59. El valor predeterminado es 59. El valor de este elemento también
  se puede especificar mediante el método **setMaxSecond** de la
  meta‑propiedad.

- **stepSecond** \[0:59\]: específica el valor del incremento de los
  segundos hora de esta propiedad. Su valor debe ser un número entero
  entre 0 y 59. El valor predeterminado es 1. El valor de este elemento
  también se puede especificar mediante el método **setStepSecond** de
  la meta‑propiedad.

- **converter:** específica el nombre de un componente personalizado que
  permite convertir el valor de la propiedad. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialConverterName** de la meta‑propiedad.

- **validator:** específica el nombre de un componente personalizado que
  permite validar el valor de la propiedad. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialValidatorName** de la meta‑propiedad.

#### Anotación TimestampField

La anotación **TimestampField** se utiliza para establecer atributos de
propiedades **TimestampProperty**. Los elementos de la anotación son:

- **precision** \[0:6\]: específica la precisión o cantidad de decimales
  (en los segundos) de la propiedad. Su valor debe ser un número entero
  entre 0 y 6. El valor predeterminado dependerá de cada plataforma. El
  valor de este elemento también se puede especificar mediante el método
  **setPrecision** de la meta‑propiedad.

- **disabledWeekends** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  valor de la propiedad puede ser, o no, un día de fin de semana (sábado
  o domingo). Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione FALSE si el valor de la propiedad puede ser
  un día de fin de semana; en caso contrario, seleccione TRUE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE. El valor de este elemento también se puede
  especificar mediante el método **setDisabledWeekends** de la
  meta‑propiedad

- **disabledWeekdays** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  valor de la propiedad puede ser, o no, un día de semana (lunes a
  viernes). Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione FALSE si el valor de la propiedad puede ser
  un día de semana; en caso contrario, seleccione TRUE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE. El valor de este elemento también se puede
  especificar mediante el método **setDisabledWeekdays** de la
  meta‑propiedad

- **disabledHolidays** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  valor de la propiedad puede ser, o no, un día feriado. Su valor es uno
  de los elementos de la enumeración **Kleenean**. Seleccione FALSE si
  el valor de la propiedad puede ser un día feriado; en caso contrario,
  seleccione TRUE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es FALSE. El valor de este elemento
  también se puede especificar mediante el método
  **setDisabledHolidays** de la meta‑propiedad

- **disabledDays** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el valor
  de la propiedad puede ser, o no, cualquier día de la semana que no sea
  excluido por otro elemento de esta anotación. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione FALSE si el valor
  de la propiedad puede ser cualquier día de la semana; en caso
  contrario, seleccione TRUE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es FALSE. Este elemento
  es relevante solo si también se específica el valor del elemento
  **validator**, ya que los componentes de validación generados no lo
  utilizan.

- **disabledDates** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  valor de la propiedad puede ser, o no, cualquier fecha que no sea
  excluida por otro elemento de esta anotación. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione FALSE si el valor
  de la propiedad puede ser cualquier fecha; en caso contrario,
  seleccione TRUE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es FALSE. Este elemento es relevante
  solo si también se específica el valor del elemento **validator**, ya
  que los componentes de validación generados no lo utilizan.

- **yearRange** \[<u>5</u>:100\]: específica el intervalo predeterminado
  del año para esta propiedad. Su valor debe ser un número entero entre
  5 y 100. El valor predeterminado es 5. El valor de este elemento
  también se puede especificar mediante el método **setYearRange** de la
  meta‑propiedad

- **minHour** \[0:23\]: específica el menor valor que puede tomar la
  hora en esta propiedad. Su valor debe ser un número entero entre 0
  y 23. El valor predeterminado es 0. El valor predeterminado dependerá
  de cada plataforma. El valor de este elemento también se puede
  especificar mediante el método **setMinHour** de la meta‑propiedad.

- **maxHour** \[0:23\]: específica el mayor valor que puede tomar la
  hora en esta propiedad. Su valor debe ser un número entero entre 0
  y 23. El valor predeterminado es 23. El valor de este elemento también
  se puede especificar mediante el método **setMaxHour** de la
  meta‑propiedad.

- **stepHour** \[0:23\]: específica el valor del incremento de la hora
  de esta propiedad. Su valor debe ser un número entero entre 0 y 23. El
  valor predeterminado es 1. El valor de este elemento también se puede
  especificar mediante el método **setStepHour** de la meta‑propiedad.

- **minMinute** \[0:59\]: específica el menor valor que pueden tomar los
  minutos en esta propiedad. Su valor debe ser un número entero entre 0
  y 59. El valor predeterminado es 0. El valor de este elemento también
  se puede especificar mediante el método **setMinMinute** de la
  meta‑propiedad.

- **maxMinute** \[0:59\]: específica el mayor valor que pueden tomar los
  minutos en esta propiedad. Su valor debe ser un número entero entre 0
  y 59. El valor predeterminado es 59. El valor de este elemento también
  se puede especificar mediante el método **setMaxMinute** de la
  meta‑propiedad.

- **stepMinute** \[0:59\]: específica el valor del incremento de los
  minutos hora de esta propiedad. Su valor debe ser un número entero
  entre 0 y 59. El valor predeterminado es 1. El valor de este elemento
  también se puede especificar mediante el método **setStepMinute** de
  la meta‑propiedad.

- **minSecond** \[0:59\]: específica el menor valor que pueden tomar los
  segundos en esta propiedad. Su valor debe ser un número entero entre 0
  y 59. El valor predeterminado es 0. El valor de este elemento también
  se puede especificar mediante el método **setMinSecond** de la
  meta‑propiedad.

- **maxSecond** \[0:59\]: específica el mayor valor que pueden tomar los
  segundos en esta propiedad. Su valor debe ser un número entero entre 0
  y 59. El valor predeterminado es 59. El valor de este elemento también
  se puede especificar mediante el método **setMaxSecond** de la
  meta‑propiedad.

- **stepSecond** \[0:59\]: específica el valor del incremento de los
  segundos hora de esta propiedad. Su valor debe ser un número entero
  entre 0 y 59. El valor predeterminado es 1. El valor de este elemento
  también se puede especificar mediante el método **setStepSecond** de
  la meta‑propiedad.

- **converter:** específica el nombre de un componente personalizado que
  permite convertir el valor de la propiedad. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialConverterName** de la meta‑propiedad.

- **validator:** específica el nombre de un componente personalizado que
  permite validar el valor de la propiedad. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialValidatorName** de la meta‑propiedad.

#### Anotación UniqueKey

La anotación **UniqueKey** se utiliza para designar una propiedad como
clave única de la entidad. Una entidad puede tener varias claves únicas.
Se puede designar como clave única a propiedades de cualquier clase.
Esta anotación no tiene elementos.

#### Anotación UrlProperty

La anotación **UrlProperty** se utiliza para designar una propiedad como
propiedad URL de la entidad. Cada entidad puede tener una sola propiedad
URL (para especificar los atributos de otras propiedades de la entidad
que contengan una URL se utiliza la anotación
**UniformResourceLocator**). Solo se puede designar como propiedad URL a
propiedades de la clase **StringProperty**. Los elementos de la
anotación son:

- **urlType** {<u>UNSPECIFIED</u>, INTERNAL, EXTERNAL}: indica el tipo
  de URL. Su valor es uno de los elementos de la enumeración
  **UrlType**. Seleccione INTERNAL si la URL corresponde a una vista
  (página) de la aplicación generada; en caso contrario seleccione
  EXTERNAL. El valor de este elemento también se puede especificar
  mediante el método **setUrlType** de la meta‑propiedad.

- **urlDisplayMode** {<u>UNSPECIFIED</u>, READING, WRITING, PROCESSING}:
  indica el tipo de vista (página) correspondiente a la URL. Este
  elemento solo se utiliza cuando la URL sea de una vista de la
  aplicación generada (el elemento **urlType** es INTERNAL). Su valor es
  uno de los elementos de la enumeración **UrlDisplayMode**. Seleccione
  READING o WRITING para vista de consulta o de registro,
  respectivamente. Seleccione PROCESSING para consola de procesamiento.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED cuando la
  URL pueda ser de varios tipos de página. El valor de este elemento
  también se puede especificar mediante el método **setUrlDisplayMode**
  de la meta‑propiedad.

- **urlDisplayType** {<u>UNSPECIFIED</u>, TEXT, HYPERLINK, BUTTON}:
  indica el tipo de componente que se utiliza para mostrar el valor de
  la propiedad en las vistas (páginas) de consulta y/o registro. Su
  valor es uno de los elementos de la enumeración **UrlDisplayType**.
  Seleccione TEXT para utilizar un cuadro de texto. Seleccione HYPERLINK
  para utilizar un hipervínculo. Seleccione BUTTON para utilizar botón
  de acción. El valor de este elemento también se puede especificar
  mediante el método **setUrlDisplayType** de la meta‑propiedad.

- **sourceURLs**<!-- -->`[]`: especifica una o más
  [URL](https://es.wikipedia.org/wiki/Localizador_de_recursos_uniforme)
  de sitios válidos para definir el valor de la propiedad. Este elemento
  solo se utiliza si el valor especificado, o determinado, para el
  elemento **urlType** es EXTERNAL. Para cada URL debe especificar al
  menos el [protocolo](https://es.wikipedia.org/wiki/Protocolo_de_red) y
  el [servidor o host](https://es.wikipedia.org/wiki/Host);
  opcionalmente puede especificar el [puerto de
  red](https://es.wikipedia.org/wiki/Puerto_de_red) y la
  [ruta](https://es.wikipedia.org/wiki/Ruta_(inform%C3%A1tica)). Si este
  elemento no se especifica, entonces la propiedad podrá contener una
  URL de cualquiera de los sitios en la [lista
  general](meta-programacion-apendices#lista-de-sitios-web-permitidos-o-no-permitidos) definida
  para la aplicación. El valor de este elemento también se puede
  especificar mediante el método **setSourceURLs** de la meta‑propiedad.

- **searchURL**: especifica la URL de un sitio Web donde buscar el valor
  de la propiedad. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento **urlType** es EXTERNAL.
  El valor predeterminado es <https://www.google.com>. El valor de este
  elemento también se puede especificar mediante el método
  **setSearchURL**.

#### Anotación UniformResourceLocator 

La anotación **UniformResourceLocator** se utiliza para especificar
atributos de una propiedad **StringProperty** que contiene una URL, pero
no es la propiedad URL de la entidad (ver la anotación **UrlProperty**).
Los elementos de la anotación son:

- **urlType** {<u>UNSPECIFIED</u>, INTERNAL, EXTERNAL}: indica el tipo
  de URL. Su valor es uno de los elementos de la enumeración
  **UrlType**. Seleccione INTERNAL si la URL corresponde a una vista
  (página) de la aplicación generada; en caso contrario seleccione
  EXTERNAL. El valor de este elemento también se puede especificar
  mediante el método **setUrlType** de la meta‑propiedad.

- **urlDisplayMode** {<u>UNSPECIFIED</u>, READING, WRITING, PROCESSING}:
  indica el tipo de vista (página) correspondiente a la URL. Este
  elemento solo se utiliza cuando la URL sea de una vista de la
  aplicación generada (el elemento **urlType** es INTERNAL). Su valor es
  uno de los elementos de la enumeración **UrlDisplayMode**. Seleccione
  READING o WRITING para vista de consulta o de registro,
  respectivamente. Seleccione PROCESSING para consola de procesamiento.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED cuando la
  URL pueda ser de varios tipos de página. El valor de este elemento
  también se puede especificar mediante el método **setUrlDisplayMode**
  de la meta‑propiedad.

- **urlDisplayType** {<u>UNSPECIFIED</u>, TEXT, HYPERLINK, BUTTON}:
  indica el tipo de componente que se utiliza para mostrar el valor de
  la propiedad en las vistas (páginas) de consulta y/o registro. Su
  valor es uno de los elementos de la enumeración **UrlDisplayType**.
  Seleccione TEXT para utilizar un cuadro de texto. Seleccione HYPERLINK
  para utilizar un hipervínculo. Seleccione BUTTON para utilizar botón
  de acción. El valor de este elemento también se puede especificar
  mediante el método **setUrlDisplayType** de la meta‑propiedad.

- **sourceURLs**<!-- -->`[]`: especifica una o más
  [URL](https://es.wikipedia.org/wiki/Localizador_de_recursos_uniforme)
  de sitios válidos para definir el valor de la propiedad. Este elemento
  solo se utiliza si el valor especificado, o determinado, para el
  elemento **urlType** es EXTERNAL. Para cada URL debe especificar al
  menos el [protocolo](https://es.wikipedia.org/wiki/Protocolo_de_red) y
  el [servidor o host](https://es.wikipedia.org/wiki/Host);
  opcionalmente puede especificar el [puerto de
  red](https://es.wikipedia.org/wiki/Puerto_de_red) y la
  [ruta](https://es.wikipedia.org/wiki/Ruta_(inform%C3%A1tica)). Si este
  elemento no se especifica, entonces la propiedad podrá contener una
  URL de cualquiera de los sitios en la [lista
  general](meta-programacion-apendices#lista-de-sitios-web-permitidos-o-no-permitidos) definida
  para la aplicación. El valor de este elemento también se puede
  especificar mediante el método **setSourceURLs** de la meta‑propiedad.

- **searchURL**: especifica la URL de un sitio Web donde buscar el valor
  de la propiedad. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento **urlType** es EXTERNAL.
  El valor predeterminado es <https://www.google.com>. El valor de este
  elemento también se puede especificar mediante el método
  **setSearchURL** de la meta‑propiedad.

#### Anotación UserProperty

La anotación **UserProperty** se utiliza para designar una referencia
(propiedad que hace referencia a otra entidad) como propiedad usuario de
la entidad. Cada entidad puede tener una sola propiedad usuario. Solo se
puede designar como propiedad usuario a referencias a la entidad
**Usuario** del proyecto (vea [Método
setUserEntityClass](meta-programacion-proyectos#método-setapplicationmessageentityclass)). La
propiedad usuario sirve para obtener el valor del usuario que inserta o
modifica cada fila en los disparadores (triggers) de base de datos de la
tabla que corresponde a la entidad. Esta anotación no tiene elementos.

#### Anotación VersionProperty

La anotación **VersionProperty** se utiliza para designar una propiedad
como propiedad versión de la entidad. Cada entidad puede tener una sola
propiedad versión. Solo se puede designar como propiedad versión a
propiedades de la clase **LongProperty**. Esta anotación no tiene
elementos.

### Definición de atributos de propiedades mediante métodos

Una parte de los atributos de una propiedad se establece decorando la
meta‑propiedad con anotaciones, tal como se describe en la sección
[Definición de atributos de propiedades mediante
anotaciones](#definición-de-atributos-de-propiedades-mediante-anotaciones)
de este mismo documento. Otra parte de los atributos se establece
incluyendo el *setter* correspondiente en el método apropiado de la
meta‑entidad, tal como se describe a continuación.

El valor de algunos atributos se puede establecer mediante una anotación
y también mediante un setter, en este orden:

- Métodos ejecutados en el método **settleProperties** de la
  meta‑entidad. Los valores establecidos de esta manera pueden ser
  reemplazados por elementos de anotaciones o por métodos ejecutados en
  el método **finaliseProperties** de la meta‑entidad.

- Elementos de anotaciones de la propiedad; los valores establecidos
  mediante métodos ejecutados en el método **settleProperties** de la
  meta‑entidad reemplazan el valor predeterminado del correspondiente
  elemento en la anotación. Los valores establecidos de esta manera
  pueden ser reemplazados por métodos ejecutados en el método
  **finaliseProperties** de la meta‑entidad.

- Métodos ejecutados en el método **finaliseProperties** de la
  meta‑entidad.

Los métodos para establecer atributos de meta‑propiedades se dividen en
los siguientes grupos:

- Métodos relacionados con la interfaz de la aplicación:

  - [setDefaultAnchorLabel](meta-programacion-operaciones#método-setdefaultanchorlabel)

  - [setDefaultAnchoredLabel](meta-programacion-operaciones#método-setdefaultanchoredlabel)

  - [setDefaultLabel](#método-setdefaultlabel-1)

  - [setDefaultShortLabel](#método-setdefaultshortlabel-1)

  - [setDefaultColumnHeader](#método-setdefaultdefaultcolumnheader)

  - [setDefaultDescription](#método-setdefaultdescription-1)

  - [setDefaultShortDescription](#método-setdefaultshortdescription-1)

  - [setDefaultTooltip](#método-setdefaulttooltip-1)

  - [setDefaultSymbol](meta-programacion-operaciones#método-setdefaultsymbol)

  - [setDefaultGraphicImageTooltip](#método-setdefaultgraphicimagetooltip)

  - [setDefaultRangeErrorMessage](meta-programacion-operaciones#método-setdefaultrangeerrormessage)

  - [setDefaultRegexErrorMessage](meta-programacion-operaciones#método-setdefaultregexerrormessage)

  - [setCalculableValueTag](#método-setcalculablevaluetag)

  - [setDefaultValueTag](meta-programacion-operaciones#método-setdefaultvaluetag)

  - [setInitialValueTag](meta-programacion-operaciones#método-setinitialvaluetag)

  - [setMaximumValueTag](meta-programacion-operaciones#método-setmaximumvaluetag)

  - [setMinimumValueTag](meta-programacion-operaciones#método-setminimumvaluetag)

  - [setModifyingFilterTag](meta-programacion-operaciones#método-setmodifyingfiltertag)

  - [setNullifyingFilterTag](meta-programacion-operaciones#método-setnullifyingfiltertag)

  - [setRenderingFilterTag](meta-programacion-operaciones#método-setrenderingfiltertag)

  - [setRequiringFilterTag](meta-programacion-operaciones#método-setrequiringfiltertag)

  - [setInsertFilterTag](#método-setinsertfiltertag)

  - [setMasterDetailFilterTag](#método-setmasterdetailfiltertag)

  - [setSearchQueryFilterTag](meta-programacion-operaciones#método-setsearchqueryfiltertag)

  - [setLocalizedAggregateTitle](#método-setlocalizedaggregatetitle)

  - [setLocalizedAnchorLabel](meta-programacion-operaciones#método-setlocalizedanchorlabel)

  - [setLocalizedAnchoredLabel](meta-programacion-operaciones#método-setlocalizedanchoredlabel)

  - [setLocalizedLabel](#método-setlocalizedlabel-1)

  - [setLocalizedShortLabel](#método-setlocalizedshortlabel-1)

  - [setDefaultColumnHeader](#método-setlocalizedlocalizedcolumnheader)

  - [setLocalizedDescription](#método-setlocalizeddescription-1)

  - [setLocalizedShortDescription](#método-setlocalizedshortdescription-1)

  - [setLocalizedTooltip](#método-setlocalizedtooltip-1)

  - [setLocalizedSymbol](meta-programacion-operaciones#método-setlocalizedsymbol)

  - [setLocalizedGraphicImageTooltip](#método-setlocalizedgraphicimagetooltip)

  - [setLocalizedCalculableValueTag](#método-setlocalizedcalculablevaluetag)

  - [setLocalizedDefaultValueTag](meta-programacion-operaciones#método-setlocalizeddefaultvaluetag)

  - [setLocalizedInitialValueTag](meta-programacion-operaciones#método-setlocalizedinitialvaluetag)

  - [setLocalizedMaximumValueTag](meta-programacion-operaciones#método-setlocalizedmaximumvaluetag)

  - [setLocalizedMinimumValueTag](meta-programacion-operaciones#método-setlocalizedminimumvaluetag)

  - [setLocalizedRangeErrorMessage](meta-programacion-operaciones#método-setlocalizedrangeerrormessage)

  - [setLocalizedRegexErrorMessage](meta-programacion-operaciones#método-setlocalizedregexerrormessage)

  - [setLocalizedModifyingFilterTag](meta-programacion-operaciones#método-setlocalizedmodifyingfiltertag)

  - [setLocalizedNullifyingFilterTag](meta-programacion-operaciones#método-setlocalizednullifyingfiltertag)

  - [setLocalizedRenderingFilterTag](meta-programacion-operaciones#método-setlocalizedrenderingfiltertag)

  - [setLocalizedRequiringFilterTag](meta-programacion-operaciones#método-setlocalizedrequiringfiltertag)

  - [setLocalizedInsertFilterTag](#método-setlocalizedinsertfiltertag)

  - [setLocalizedMasterDetailFilterTag](#método-setlocalizedmasterdetailfiltertag)

  - [setLocalizedSearchQueryFilterTag](meta-programacion-operaciones#método-setlocalizedsearchqueryfiltertag)

  - [setMasterDependentProperties](#método-setmasterdependentproperties)

  - [setMissingInstanceQuickAddingMasterOverride](#método-setmissinginstancequickaddingmasteroverride)

  - [setMissingValueGraphicImageName](meta-programacion-proyectos#método-setmissingvaluegraphicimagename)

  - [setNullValueGraphicImageName](meta-programacion-proyectos#método-setnullvaluegraphicimagename)

  - [setUnnecessaryValueGraphicImageName](meta-programacion-proyectos#método-setunnecessaryvaluegraphicimagename)

- Métodos para establecer filtros:

  - [setModifyingFilter](meta-programacion-operaciones#método-setmodifyingfilter)

  - [setNullifyingFilter](meta-programacion-operaciones#método-setnullifyingfilter)

  - [setRenderingFilter](meta-programacion-operaciones#método-setrenderingfilter)

  - [setRequiringFilter](meta-programacion-operaciones#método-setrequiringfilter)

  - [setRemoveInstanceArray](meta-programacion-operaciones#método-setremoveinstancearray)

  - [setSearchInstanceArray](meta-programacion-operaciones#método-setsearchinstancearray)

  - [setSearchQueryFilter](meta-programacion-operaciones#método-setsearchqueryfilter)

  - [setSearchValueFilterFromSearchQueryFilter](meta-programacion-operaciones#método-setsearchvaluefilterfromsearchqueryfilter)

  - [addSearchValueFilterProperty](meta-programacion-operaciones#método-addsearchvaluefilterproperty)

- Métodos para establecer valores:

  - [addInitialValueReferencedProperties](#método-addinitialvaluereferencedproperties)

  - [keepCountOn](#método-keepcounton)

  - [keepTallyOn](#método-keeptallyon)

  - [keepSumOn](#método-keepsumon)

  - [setCalculableValueExpression](#método-setcalculablevalueexpression)

  - [setCalculableValueEntityReference](#método-setcalculablevalueentityreference)

  - [setGraphicImageNameExpression](#método-setgraphicimagenameexpression)

  - [setGraphicImageFontAwesomeClassNameExpression](#método-setgraphicimagefontawesomeclassnameexpression)

  - [setDefaultValue](meta-programacion-operaciones#método-setdefaultvalue)

  - [setInitialValue](meta-programacion-operaciones#método-setinitialvalue)

  - [setMaxValue](meta-programacion-operaciones#método-setmaxvalue)

  - [setMinValue](meta-programacion-operaciones#método-setminvalue)

  - [setPrimalDefaultValue](meta-programacion-operaciones#método-setprimaldefaultvalue)

  - [setPrimalInitialValue](meta-programacion-operaciones#método-setprimalinitialvalue)

  - [setPrimalMaxValue](meta-programacion-operaciones#método-setprimalmaxvalue)

  - [setPrimalMinValue](meta-programacion-operaciones#método-setprimalminvalue)

- Métodos relacionados con la base de datos:

  - [setSqlName](#método-setsqlname-1)

#### Método addInitialValueReferencedProperties

El método **addInitialValueReferencedProperties** se utiliza para
agregar otras propiedades de la misma entidad al mapa de propiedades
referenciadas por la expresión de valor inicial de esta propiedad. Si la
propiedad tiene valor inicial, establecido mediante el método
[setInitialValue](meta-programacion-operaciones#método-setinitialvalue), su valor es reinicializado
al cambiar el valor de cualquiera de las propiedades referenciadas al
agregar o editar en las vistas (páginas) de registro.

El método **addInitialValueReferencedProperties** debe ejecutarse en el
método **settleProperties** de la meta‑entidad y tiene una sola firma,
la cual se describe a continuación.

addInitialValueReferencedProperties(Property... properties)

Agrega otras propiedades de la misma entidad al mapa de propiedades
referenciadas por la expresión de valor inicial de esta propiedad. Su
único parámetro es:

- **properties**: una o más propiedades de la misma entidad.

#### Método addSearchValueFilterProperty

El método **addSearchValueFilterProperty** de la meta‑propiedad se
utiliza para agregar una propiedad al filtro de valores para la búsqueda
del valor de la referencia (propiedad que hace referencia a otra
entidad) en vistas (páginas) de registro de la entidad.

El filtro de valores para la búsqueda del valor de la referencia
establece valores de propiedades de instancias agregadas durante la
búsqueda de la referencia, cuando las vistas (páginas) de búsqueda sean
vistas de registro. Los campos de las vistas que correspondan a
propiedades del filtro serán protegidos, de modo que el usuario no pueda
darles un valor diferente al especificado en el filtro.

El método **addSearchValueFilterProperty** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene firmas para las diferentes
combinaciones de clase de meta‑propiedad y clase de valor, es decir, de
los tipos de dato de los parámetros **property** y **value**,
respectivamente. Las firmas disponibles son:

- addSearchValueFilterProperty(BigDecimalProperty property,
  BigDecimalProperty value)

- addSearchValueFilterProperty(BigDecimalProperty property, Number
  value)

- addSearchValueFilterProperty(BigDecimalProperty property, String
  value)

- addSearchValueFilterProperty(BigIntegerProperty property,
  BigIntegerProperty value)

- addSearchValueFilterProperty(BigIntegerProperty property, Number
  value)

- addSearchValueFilterProperty(BigIntegerProperty property, String
  value)

- addSearchValueFilterProperty(BooleanProperty property, BooleanProperty
  value)

- addSearchValueFilterProperty(BooleanProperty property, boolean value)

- addSearchValueFilterProperty(ByteProperty property, ByteProperty
  value)

- addSearchValueFilterProperty(ByteProperty property, byte value)

- addSearchValueFilterProperty(CharacterProperty property,
  CharacterProperty value)

- addSearchValueFilterProperty(CharacterProperty property, char value)

- addSearchValueFilterProperty(DateProperty property, DateProperty
  value)

- addSearchValueFilterProperty(DateProperty property,
  SpecialTemporalValue value)

- addSearchValueFilterProperty(DateProperty property, java.util.Date
  value)

- addSearchValueFilterProperty(DoubleProperty property, DoubleProperty
  value)

- addSearchValueFilterProperty(DoubleProperty property, double value)

- addSearchValueFilterProperty(EntityReference property, EntityReference
  value)

- addSearchValueFilterProperty(EntityReference property, Instance value)

- addSearchValueFilterProperty(EntityReference property,
  SpecialEntityValue value)

- addSearchValueFilterProperty(FloatProperty property, FloatProperty
  value)

- addSearchValueFilterProperty(FloatProperty property, float value)

- addSearchValueFilterProperty(IntegerProperty property, IntegerProperty
  value)

- addSearchValueFilterProperty(IntegerProperty property, int value)

- addSearchValueFilterProperty(LongProperty property, LongProperty
  value)

- addSearchValueFilterProperty(LongProperty property, long value)

- addSearchValueFilterProperty(ShortProperty property, ShortProperty
  value)

- addSearchValueFilterProperty(ShortProperty property, short value)

- addSearchValueFilterProperty(StringProperty property, String value)

- addSearchValueFilterProperty(StringProperty property, StringProperty
  value)

- addSearchValueFilterProperty(TimeProperty property,
  SpecialTemporalValue value)

- addSearchValueFilterProperty(TimeProperty property, TimeProperty
  value)

- addSearchValueFilterProperty(TimeProperty property, java.util.Date
  value)

- addSearchValueFilterProperty(TimestampProperty property,
  SpecialTemporalValue value)

- addSearchValueFilterProperty(TimestampProperty property,
  TimestampProperty value)

- addSearchValueFilterProperty(TimestampProperty property,
  java.util.Date value)

Todas estas firmas se pueden resumir en una sola, que se describe a
continuación.

addSearchValueFilterProperty(Property property, Object value)

Agrega una propiedad al filtro de valores para la búsqueda del valor de
la referencia. Sus parámetros son:

- **property**: propiedad de la referencia a la que se agrega el filtro.

- **value**: valor que tomará la propiedad al agregar nuevas instancias
  durante la búsqueda.

#### Método keepCountOn

El método **keepCountOn** de la meta‑propiedad se utiliza para
establecer las propiedades donde se almacena la cuenta de los valores no
nulos de esta propiedad.

El método **keepCountOn** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

keepCountOn(Property... properties)

Establece las propiedades donde se almacena la cuenta de los valores no
nulos de esta propiedad. Su único parámetro es:

- **properties**: una o más propiedades donde se lleva la cuenta de los
  valores no nulos de esta propiedad; deben ser propiedades numéricas,
  no calculables, de una entidad directamente referenciada.

#### Método keepTallyOn

El método **keepTallyOn** de la meta‑propiedad se utiliza para
establecer las propiedades donde se almacena la cuenta de los valores de
esta propiedad. <u>Solo aplica a propiedades booleanas y numéricas</u>.
Para propiedades booleanas, cuenta los valores no nulos <u>y no
falsos</u> (verdaderos); y para propiedades numéricas, los valores no
nulos <u>y diferentes de cero</u>.

El método **keepTallyOn** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

keepTallyOn(Property... properties)

Establece las propiedades donde se almacena la cuenta de los valores de
esta propiedad. Su único parámetro es:

- **properties**: una o más propiedades donde se lleva la cuenta de los
  valores de esta propiedad; deben ser propiedades numéricas, no
  calculables, de una entidad directamente referenciada.

#### Método keepSumOn

El método **keepSumOn** de la meta‑propiedad se utiliza para establecer
las propiedades donde se almacena la suma de los valores no nulos de
esta propiedad. Este método solo aplica a meta‑propiedades numéricas.

El método **keepSumOn** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

keepSumOn(Property... properties)

Establece las propiedades donde se almacena la suma de los valores no
nulos de esta propiedad. Su único parámetro es:

- **properties**: una o más propiedades donde se lleva la suma de los
  valores no nulos de esta propiedad; deben ser propiedades numéricas,
  no calculables, de una entidad directamente referenciada.

#### Método setCalculableValueExpression

El método **setCalculableValueExpression** de la meta‑propiedad se
utiliza para establecer la expresión para el cálculo del valor de las
propiedades definidas como *columnas calculables* (mediante el elemento
**calculable** de la anotación [ColumnField](#anotación-columnfield)).

El método **setCalculableValueExpression** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene varias firmas para cada
clase de meta‑propiedad (una para cada tipo de dato del parámetro
**expression**), como se muestra en la siguiente tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase de la
meta‑propiedad</strong></th>
<th style="text-align: left;"><strong>Tipo de dato del parámetro
expression (&lt;T&gt;)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">BooleanProperty</td>
<td style="text-align: left;">BooleanExpression</td>
</tr>
<tr>
<td style="text-align: left;">CharacterProperty<br />
StringProperty</td>
<td style="text-align: left;">CharacterExpression</td>
</tr>
<tr>
<td style="text-align: left;">BigDecimalProperty<br />
BigIntegerProperty<br />
ByteProperty<br />
DoubleProperty<br />
FloatProperty<br />
IntegerProperty<br />
LongProperty<br />
ShortProperty</td>
<td style="text-align: left;">NumericExpression</td>
</tr>
<tr>
<td style="text-align: left;">DateProperty<br />
TimeProperty<br />
TimestampProperty</td>
<td style="text-align: left;">TemporalExpression</td>
</tr>
<tr>
<td style="text-align: left;">Entity (referencia a entidad)</td>
<td style="text-align: left;">EntityExpression</td>
</tr>
</tbody>
</table>

setCalculableValueExpression(\<T\> expression)

Establece la expresión para el cálculo del valor de la propiedad. Su
único parámetro es:

- **expression**: expresión para el cálculo del valor.

#### Método setCalculableValueEntityReference

El método **setCalculableValueEntityReference** de la meta‑propiedad se
utiliza para establecer la expresión para el cálculo del valor de
referencias a entidades definidas como *columnas calculables* (mediante
el elemento **calculable** de la anotación
[ColumnField](#anotación-columnfield)).

El método **setCalculableValueExpression** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setCalculableValueEntityReference(Entity entity)

Establece la entidad para el cálculo del valor de la propiedad. Su único
parámetro es:

- **entity**: entidad para el cálculo del valor.

#### Método setCalculableValueTag

El método **setCalculableValueTag** de la meta‑propiedad se utiliza para
establecer la descripción del valor calculable de la propiedad que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setCalculableValueTag** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setCalculableValueTag(String calculableValueTag)

Establece la descripción del valor calculable de la propiedad. Su único
parámetro es:

- **calculableValueTag**: una o más oraciones que describen muy
  brevemente el valor calculable de la propiedad.

#### Método setDefaultAnchorLabel

El método **setDefaultAnchorLabel** de la meta‑propiedad se utiliza para
establecer la etiqueta del grupo de propiedades ancladas a la propiedad
que se almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la etiqueta.

El método **setDefaultAnchorLabel** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultAnchorLabel(String defaultLabel)

Establece la etiqueta del grupo de propiedades ancladas a la propiedad.
Su único parámetro es:

- **defaultLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta del grupo de propiedades
  ancladas.

#### Método setDefaultAnchoredLabel

El método **setDefaultAnchoredLabel** de la meta‑propiedad se utiliza
para establecer la etiqueta de la propiedad dentro del grupo de
propiedades ancladas que se almacena en el archivo de recursos por
defecto. En caso de que el archivo de recursos para el idioma
seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setDefaultAnchoredLabel** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultAnchoredLabel(String defaultLabel)

Establece la etiqueta de la propiedad dentro del grupo de propiedades
ancladas. Su único parámetro es:

- **defaultLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta de la propiedad dentro del
  grupo de propiedades ancladas.

#### Método setDefaultDescription

El método **setDefaultDescription** de la meta‑propiedad se utiliza para
establecer la descripción de la propiedad que se almacena en el archivo
de recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultDescription** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultDescription(String defaultDescription)

Establece la descripción de la propiedad. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen la
  propiedad.

#### Método setDefaultShortDescription

El método **setDefaultShortDescription** de la meta‑propiedad se utiliza
para establecer la descripción corta de la propiedad que se almacena en
el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setDefaultShortDescription** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultShortDescription(String defaultDescription)

Establece la descripción corta de la propiedad. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen brevemente
  la propiedad.

#### Método setDefaultLabel

El método **setDefaultLabel** de la meta‑propiedad se utiliza para
establecer la etiqueta de la propiedad que se almacena en el archivo de
recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setDefaultLabel** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultLabel(String defaultLabel)

Establece la etiqueta de la propiedad. Su único parámetro es:

- **defaultLabel**: sustantivo singular que se usa como etiqueta de la
  propiedad.

#### Método setDefaultShortLabel

El método **setDefaultShortLabel** de la meta‑propiedad se utiliza para
establecer la etiqueta corta de la propiedad que se almacena en el
archivo de recursos por defecto. En caso de que el archivo de recursos
para el idioma seleccionado por el usuario no esté disponible, la
interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setDefaultShortLabel** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene varias firmas, las
cuales se describen a continuación.

setDefaultShortLabel(String defaultLabel)

Establece la etiqueta corta de la propiedad. Su único parámetro es:

- **defaultLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta de la propiedad.

setDefaultShortLabel(String... defaultLabel)

Establece la etiqueta corta de la propiedad. Su único parámetro es:

- **defaultLabel**: una o más cadenas de caracteres que se concatenan,
  intercalando el carácter especial de fin de línea, para formar la
  cadena de caracteres que se usa como etiqueta corta de la propiedad.

#### Método setDefaultDefaultColumnHeader

El método **setDefaultDefaultColumnHeader** de la meta‑propiedad se
utiliza para establecer el encabezado de columna de la propiedad que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la etiqueta.

El método **setDefaultDefaultColumnHeader** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene varias firmas, las
cuales se describen a continuación.

setDefaultDefaultColumnHeader(String defaultColumnHeader)

Establece el encabezado de columna de la propiedad. Su único parámetro
es:

- **defaultColumnHeader**: sustantivo singular, preferiblemente sin
  complementos, que se usa como encabezado de columna de la propiedad.

setDefaultDefaultColumnHeader(String... defaultColumnHeader)

Establece el encabezado de columna de la propiedad. Su único parámetro
es:

- **defaultColumnHeader**: una o más cadenas de caracteres que se
  concatenan, intercalando el carácter especial de fin de línea, para
  formar la cadena de caracteres que se usa como encabezado de columna
  de la propiedad.

#### Método setDefaultTooltip

El método **setDefaultTooltip** de la meta‑propiedad se utiliza para
establecer la descripción emergente (tooltip) de la propiedad que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setDefaultTooltip** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultTooltip(String defaultTooltip)

Establece la descripción emergente de la propiedad. Su único parámetro
es:

- **defaultTooltip**: una o más oraciones que describen muy brevemente
  la propiedad.

#### Método setDefaultSymbol

El método **setDefaultSymbol** de la meta‑propiedad se utiliza para
establecer el símbolo o unidad de la propiedad que se almacena en el
archivo de recursos por defecto. En caso de que el archivo de recursos
para el idioma seleccionado por el usuario no esté disponible, la
interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor del símbolo.

El método **setDefaultSymbol** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultSymbol(String defaultSymbol)

Establece el símbolo o unidad de la propiedad. Su único parámetro es:

- **defaultSymbol**: símbolo o unidad de la propiedad.

#### Método setDefaultGraphicImageTooltip

El método **setDefaultGraphicImageTooltip** de la meta‑propiedad se
utiliza para establecer la descripción emergente (tooltip) de la imagen
gráfica de la propiedad que se almacena en el archivo de recursos por
defecto. En caso de que el archivo de recursos para el idioma
seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción. La imagen de la propiedad se utiliza para
resaltar su valor en las vistas (páginas) de consulta y/o registro.

El método **setDefaultGraphicImageTooltip** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultGraphicImageTooltip(String graphicImageName, String
defaultTooltip)

Establece la descripción emergente de la imagen gráfica de la propiedad.
Sus parámetros son:

- **graphicImageName**: nombre de la imagen gráfica.

- **defaultTooltip**: una o más oraciones que describen muy brevemente
  el significado de la imagen gráfica de la propiedad.

#### Método setDefaultRangeErrorMessage

El método **setDefaultRangeErrorMessage** de la meta‑propiedad se
utiliza para establecer el mensaje de error asociado al rango de valores
de la propiedad, que se almacena en el archivo de recursos por defecto.
En caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener el valor del mensaje.

El rango de valores es definido mediante los métodos **setMinValue** y
**setMaxValue** de meta‑propiedades numéricas y temporales.

El método **setDefaultRangeErrorMessage** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultRangeErrorMessage(String message)

Establece el mensaje de error asociado al rango de valores de la
propiedad. Su único parámetro es:

- **message**: mensaje de error. El mensaje puede contener los
  marcadores de posición `{0}`, `{1}` y `{2}` para mostrar al usuario el
  valor suministrado, el valor mínimo permitido y el valor máximo
  permitido, respectivamente.

#### Método setDefaultRegexErrorMessage

El método **setDefaultRegexErrorMessage** de la meta‑propiedad se
utiliza para establecer el mensaje de error asociado a la expresión
regular de la propiedad (definida mediante el elemento **regex** de la
anotación [StringField](meta-programacion-operaciones#anotación-stringfield)) que se almacena en el
archivo de recursos por defecto. En caso de que el archivo de recursos
para el idioma seleccionado por el usuario no esté disponible, la
interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor del mensaje.

El método **setDefaultRegexErrorMessage** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultRegexErrorMessage(String message)

Establece el mensaje de error asociado a la expresión regular de la
propiedad. Su único parámetro es:

- **message**: mensaje de error asociado a la expresión regular de la
  propiedad.

#### Método setDefaultValue

El método **setDefaultValue** de la meta‑propiedad se utiliza para
establecer el valor por omisión de la propiedad. El valor por omisión se
utiliza al almacenar el valor de la propiedad en la base de datos,
dependiendo de la opción seleccionada para el elemento
**defaultCondition** de la anotación
[PropertyField](#anotación-propertyfield).

El método **setDefaultValue** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene varias firmas para cada
clase de meta‑propiedad (una para cada tipo de dato del parámetro
**value**), como se muestra en la siguiente tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase de la
meta‑propiedad</strong></th>
<th style="text-align: left;"><strong>Tipo de dato del parámetro value
(&lt;T&gt;)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">BooleanProperty</td>
<td style="text-align: left;">java.lang.Boolean<br />
SpecialBooleanValue<br />
BooleanExpression</td>
</tr>
<tr>
<td style="text-align: left;">CharacterProperty<br />
StringProperty</td>
<td style="text-align: left;">java.lang.String<br />
SpecialCharacterValue<br />
CharacterExpression</td>
</tr>
<tr>
<td style="text-align: left;">BigDecimalProperty<br />
BigIntegerProperty<br />
ByteProperty<br />
DoubleProperty<br />
FloatProperty<br />
IntegerProperty<br />
LongProperty<br />
ShortProperty</td>
<td style="text-align: left;">java.lang.Number<br />
SpecialNumericValue<br />
NumericExpression</td>
</tr>
<tr>
<td style="text-align: left;">DateProperty<br />
TimeProperty<br />
TimestampProperty</td>
<td style="text-align: left;">java.util.Date<br />
java.lang.String<br />
SpecialTemporalValue<br />
TemporalExpression</td>
</tr>
<tr>
<td style="text-align: left;">Entity (meta‑entidad)</td>
<td style="text-align: left;">Entity<br />
SpecialEntityValue<br />
EntityExpression<br />
Instance</td>
</tr>
</tbody>
</table>

setDefaultValue(\<T\> value)

Establece el valor por omisión de la propiedad. Su único parámetro es:

- **value**: valor por omisión.

#### Método setDefaultValueTag

El método **setDefaultValueTag** de la meta‑propiedad se utiliza para
establecer la descripción del valor por omisión de la propiedad que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setDefaultValueTag** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultValueTag(String defaultValueTag)

Establece la descripción del valor por omisión de la propiedad. Su único
parámetro es:

- **defaultValueTag**: una o más oraciones que describen muy brevemente
  el valor por omisión de la propiedad.

#### Método setFetchType

El método **setFetchType** de la meta‑propiedad se utiliza para
establecer la estrategia para obtener datos de la base de datos. Este
método solo aplica si la meta‑propiedad es **BinaryProperty**, o si es
**StringProperty** con longitud *ilimitada*, es decir, su **maxLength**
es 0. Con la estrategia EAGER, el valor de la propiedad se obtiene
simultáneamente con el resto de las propiedades de la entidad. Con la
estrategia LAZY, el valor se obtiene posteriormente, por demanda, cuando
se accede a la propiedad por primera vez. El valor predeterminado del
atributo es EAGER.

El método **setFetchType** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setFetchType(FetchType fetchType)

Establece la estrategia para obtener datos de la base de datos. Su único
parámetro es:

- **fetchType**: especifica si la operación de consulta obtiene el valor
  de la propiedad simultáneamente con el resto de las propiedades de la
  entidad o posteriormente, por demanda. Su valor es uno de los
  elementos de la enumeración **FetchType**. Especifique EAGER para
  obtener el valor de la propiedad simultáneamente con el resto de las
  propiedades de la entidad. Especifique LAZY para obtenerlo
  posteriormente, por demanda, cuando se accede a la propiedad por
  primera vez. Puede especificar UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  EAGER.

#### Método setGraphicImageNameExpression

El método **setGraphicImageNameExpression** de la meta‑propiedad se
utiliza para establecer la expresión que determina el nombre de la
imagen asociada a la propiedad. La imagen de la propiedad se utiliza
para resaltar su valor en las vistas (páginas) de consulta y/o registro.

El método **setGraphicImageNameExpression** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setGraphicImageNameExpression(CharacterExpression expression)

Establece expresión que determina el nombre de la imagen asociada a la
propiedad. Su único parámetro es:

- **expression**: expresión que determina el nombre de la imagen
  asociada a la propiedad.

#### Método setGraphicImageFontAwesomeClassNameExpression

El método **setGraphicImageFontAwesomeClassNameExpression** de la
meta‑propiedad se utiliza para establecer la expresión que determina el
nombre de la clase Font Awesome de la imagen asociada a la propiedad. La
imagen de la propiedad se utiliza para resaltar su valor en las vistas
(páginas) de consulta y/o registro.

El método **setGraphicImageFontAwesomeClassNameExpression** debe
ejecutarse en el método **settleProperties** de la meta‑entidad y tiene
una sola firma, la cual se describe a continuación.

setGraphicImageFontAwesomeClassNameExpression(CharacterExpression
expression)

Establece expresión que determina el nombre de la clase Font Awesome de
la imagen asociada a la propiedad. Su único parámetro es:

- **expression**: expresión que determina el nombre de la clase Font
  Awesome de la imagen asociada a la propiedad.

#### Método setInitialValue

El método **setInitialValue** de la meta‑propiedad se utiliza para
establecer el valor inicial de la propiedad. El valor inicial se utiliza
para inicializar el valor de la propiedad en la operación insert de las
vistas (páginas) de registro.

El método **setInitialValue** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene varias firmas para cada
clase de meta‑propiedad (una para cada tipo de dato del parámetro
**value**), como se muestra en la siguiente tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase de la
meta‑propiedad</strong></th>
<th style="text-align: left;"><strong>Tipo de dato del parámetro value
(&lt;T&gt;)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">BooleanProperty</td>
<td style="text-align: left;">java.lang.Boolean<br />
SpecialBooleanValue<br />
BooleanExpression</td>
</tr>
<tr>
<td style="text-align: left;">CharacterProperty<br />
StringProperty</td>
<td style="text-align: left;">java.lang.String<br />
SpecialCharacterValue<br />
CharacterExpression</td>
</tr>
<tr>
<td style="text-align: left;">BigDecimalProperty<br />
BigIntegerProperty<br />
ByteProperty<br />
DoubleProperty<br />
FloatProperty<br />
IntegerProperty<br />
LongProperty<br />
ShortProperty</td>
<td style="text-align: left;">java.lang.Number<br />
SpecialNumericValue<br />
NumericExpression</td>
</tr>
<tr>
<td style="text-align: left;">DateProperty<br />
TimeProperty<br />
TimestampProperty</td>
<td style="text-align: left;">java.util.Date<br />
java.lang.String<br />
SpecialTemporalValue<br />
TemporalExpression</td>
</tr>
<tr>
<td style="text-align: left;">Entity (meta‑entidad)</td>
<td style="text-align: left;">Entity<br />
SpecialEntityValue<br />
EntityExpression<br />
Instance<br />
ListOptionsReference</td>
</tr>
</tbody>
</table>

setInitialValue(\<T\> value)

Establece el valor inicial de la propiedad. Su único parámetro es:

- **value**: valor inicial.

#### Método setInitialValueTag

El método **setInitialValueTag** de la meta‑propiedad se utiliza para
establecer la descripción del valor inicial de la propiedad que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setInitialValueTag** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setInitialValueTag(String initialValueTag)

Establece la descripción del valor inicial de la propiedad. Su único
parámetro es:

- **initialValueTag**: una o más oraciones que describen muy brevemente
  el valor inicial de la propiedad.

#### Método setLocalizedAggregateTitle

El método **setLocalizedAggregateTitle** de la meta‑propiedad se utiliza
para establecer el título de la función de agregación de la propiedad
que se almacena en el archivo de recursos de configuración regional. En
caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener el valor del título.

Solo es necesario establecer el título si la función es CUSTOM_MADE,
pero con este método también se puede especificar un título diferente al
predeterminado de las demás funciones.

El método **setLocalizedAggregateTitle** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedAggregateTitle(Locale locale, String
localizedAggregateTitle)

Establece el título de la función de agregación de la propiedad. Sus
parámetros son:

- **locale**: configuración regional.

- **localizedAggregateTitle**: una frase que describe sucintamente la
  función de agregación.

#### Método setLocalizedAnchorLabel

El método **setLocalizedAnchorLabel** de la meta‑propiedad se utiliza
para establecer la etiqueta del grupo de propiedades ancladas a la
propiedad que se almacena en el archivo de recursos de configuración
regional. En caso de que el archivo de recursos para el idioma
seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setLocalizedAnchorLabel** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedAnchorLabel(Locale locale, String localizedLabel)

Establece la etiqueta del grupo de propiedades ancladas a la propiedad.
Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta del grupo de propiedades
  ancladas.

#### Método setLocalizedAnchoredLabel

El método **setLocalizedAnchoredLabel** de la meta‑propiedad se utiliza
para establecer la etiqueta de la propiedad dentro del grupo de
propiedades ancladas que se almacena en el archivo de recursos de
configuración regional. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setLocalizedAnchoredLabel** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedAnchoredLabel(Locale locale, String localizedLabel)

Establece la etiqueta de la propiedad dentro del grupo de propiedades
ancladas. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta de la propiedad dentro del
  grupo de propiedades ancladas.

#### Método setLocalizedDescription

El método **setLocalizedDescription** de la meta‑propiedad se utiliza
para establecer la descripción de la propiedad que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedDescription** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedDescription(Locale locale, String localizedDescription)

Establece la descripción de la propiedad. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen la
  propiedad.

#### Método setLocalizedShortDescription

El método **setLocalizedShortDescription** de la meta‑propiedad se
utiliza para establecer la descripción corta de la propiedad que se
almacena en el archivo de recursos de configuración regional. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedShortDescription** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedShortDescription(Locale locale, String localizedDescription)

Establece la descripción corta de la propiedad. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen brevemente
  la propiedad.

#### Método setLocalizedLabel

El método **setLocalizedLabel** de la meta‑propiedad se utiliza para
establecer la etiqueta de la propiedad que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setLocalizedLabel** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedLabel(Locale locale, String localizedLabel)

Establece la etiqueta de la propiedad. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular que se usa como etiqueta de la
  propiedad.

#### Método setLocalizedShortLabel

El método **setLocalizedShortLabel** de la meta‑propiedad se utiliza
para establecer la etiqueta corta de la propiedad que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la etiqueta.

El método **setLocalizedShortLabel** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene varias firmas, las
cuales se describen a continuación.

setLocalizedShortLabel(Locale locale, String localizedLabel)

Establece la etiqueta corta de la propiedad. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta de la propiedad.

setLocalizedShortLabel(Locale locale, String... localizedLabel)

Establece la etiqueta corta de la propiedad. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: una o más cadenas de caracteres que se concatenan,
  intercalando el carácter especial de fin de línea, para formar la
  cadena de caracteres que se usa como etiqueta corta de la propiedad.

#### Método setLocalizedLocalizedColumnHeader

El método **setLocalizedLocalizedColumnHeader** de la meta‑propiedad se
utiliza para establecer el encabezado de columna de la propiedad que se
almacena en el archivo de recursos de configuración regional. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la etiqueta.

El método **setLocalizedLocalizedColumnHeader** debe ejecutarse en el
método **settleProperties** de la meta‑entidad y tiene varias firmas,
las cuales se describen a continuación.

setLocalizedLocalizedColumnHeader(String localizedColumnHeader)

Establece el encabezado de columna de la propiedad. Sus parámetros son:

- **locale**: configuración regional.

- **localizedColumnHeader**: sustantivo singular, preferiblemente sin
  complementos, que se usa como encabezado de columna de la propiedad.

setLocalizedLocalizedColumnHeader(String... localizedColumnHeader)

Establece el encabezado de columna de la propiedad. Sus parámetros son:

- **locale**: configuración regional.

- **localizedColumnHeader**: una o más cadenas de caracteres que se
  concatenan, intercalando el carácter especial de fin de línea, para
  formar la cadena de caracteres que se usa como encabezado de columna
  de la propiedad.

#### Método setLocalizedTooltip

El método **setLocalizedTooltip** de la meta‑propiedad se utiliza para
establecer la descripción emergente (tooltip) de la propiedad que se
almacena en el archivo de recursos de configuración regional. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedTooltip** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedTooltip(Locale locale, String localizedTooltip)

Establece la descripción emergente de la propiedad. Sus parámetros son:

- **locale**: configuración regional.

- **localizedTooltip**: una o más oraciones que describen muy brevemente
  la propiedad.

#### Método setLocalizedSymbol

El método **setLocalizedSymbol** de la meta‑propiedad se utiliza para
establecer el símbolo o unidad de la propiedad que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor del símbolo.

El método **setLocalizedSymbol** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedSymbol(Locale locale, String localizedSymbol)

Establece el símbolo o unidad de la propiedad. Sus parámetros son:

- **locale**: configuración regional.

- **localizedSymbol**: símbolo o unidad de la propiedad.

#### Método setLocalizedGraphicImageTooltip

El método **setLocalizedGraphicImageTooltip** de la meta‑propiedad se
utiliza para establecer la descripción emergente (tooltip) de la imagen
gráfica de la propiedad que se almacena en el archivo de recursos de
configuración regional. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción. La imagen de la propiedad se utiliza para
resaltar su valor en las vistas (páginas) de consulta y/o registro.

El método **setLocalizedGraphicImageTooltip** debe ejecutarse en el
método **settleProperties** de la meta‑entidad y tiene una sola firma,
la cual se describe a continuación.

setLocalizedGraphicImageTooltip(Locale locale,String
graphicImageName,String localizedTooltip)

Establece la descripción emergente de la imagen gráfica de la propiedad.
Sus parámetros son:

- **locale**: configuración regional.

- **graphicImageName**: nombre de la imagen gráfica.

- **localizedTooltip**: una o más oraciones que describen muy brevemente
  el significado de la imagen gráfica de la propiedad.

#### Método setLocalizedCalculableValueTag

El método **setLocalizedCalculableValueTag** de la meta‑propiedad se
utiliza para establecer la descripción del valor calculable de la
propiedad que se almacena en el archivo de recursos de configuración
regional. En caso de que el archivo de recursos para el idioma
seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setLocalizedCalculableValueTag** debe ejecutarse en el
método **settleProperties** de la meta‑entidad y tiene una sola firma,
la cual se describe a continuación.

setLocalizedCalculableValueTag(Locale locale, String tag)

Establece la descripción del valor calculable de la propiedad. Sus
parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el valor
  calculable de la propiedad.

#### Método setLocalizedDefaultValueTag

El método **setLocalizedDefaultValueTag** de la meta‑propiedad se
utiliza para establecer la descripción del valor por omisión de la
propiedad que se almacena en el archivo de recursos de configuración
regional. En caso de que el archivo de recursos para el idioma
seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setLocalizedDefaultValueTag** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedDefaultValueTag(Locale locale, String tag)

Establece la descripción del valor por omisión de la propiedad. Sus
parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el valor por
  omisión de la propiedad.

#### Método setLocalizedInitialValueTag

El método **setLocalizedInitialValueTag** de la meta‑propiedad se
utiliza para establecer la descripción del valor inicial de la propiedad
que se almacena en el archivo de recursos de configuración regional. En
caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedInitialValueTag** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedInitialValueTag(Locale locale, String tag)

Establece la descripción del valor inicial de la propiedad. Sus
parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el valor
  inicial de la propiedad.

#### Método setLocalizedMaximumValueTag

El método **setLocalizedMaximumValueTag** de la meta‑propiedad se
utiliza para establecer la descripción del valor máximo de la propiedad
que se almacena en el archivo de recursos de configuración regional. En
caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedMaximumValueTag** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedMaximumValueTag(Locale locale, String tag)

Establece la descripción del valor máximo de la propiedad. Sus
parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el valor
  máximo de la propiedad.

#### Método setLocalizedMinimumValueTag

El método **setLocalizedMinimumValueTag** de la meta‑propiedad se
utiliza para establecer la descripción del valor mínimo de la propiedad
que se almacena en el archivo de recursos de configuración regional. En
caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedMinimumValueTag** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedMinimumValueTag(Locale locale, String tag)

Establece la descripción del valor mínimo de la propiedad. Sus
parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el valor
  mínimo de la propiedad.

#### Método setLocalizedModifyingFilterTag

El método **setLocalizedModifyingFilterTag** de la meta‑propiedad se
utiliza para establecer la descripción del filtro de modificación que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedModifyingFilterTag** debe ejecutarse en el
método **settleFilters** de la meta‑entidad y tiene una sola firma, la
cual se describe a continuación.

setLocalizedModifyingFilterTag(Locale locale, String tag)

Establece la descripción del filtro de modificación. Sus parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  modificación.

#### Método setLocalizedNullifyingFilterTag

El método **setLocalizedNullifyingFilterTag** de la meta‑propiedad se
utiliza para establecer la descripción del filtro de anulación que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedNullifyingFilterTag** debe ejecutarse en el
método **settleFilters** de la meta‑entidad y tiene una sola firma, la
cual se describe a continuación.

setLocalizedNullifyingFilterTag(Locale locale, String tag)

Establece la descripción del filtro de anulación. Sus parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  anulación.

#### Método setLocalizedRenderingFilterTag

El método **setLocalizedRenderingFilterTag** de la meta‑propiedad se
utiliza para establecer la descripción del filtro de presentación que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedRenderingFilterTag** debe ejecutarse en el
método **settleFilters** de la meta‑entidad y tiene una sola firma, la
cual se describe a continuación.

setLocalizedRenderingFilterTag(Locale locale, String tag)

Establece la descripción del filtro de presentación. Sus parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  presentación.

#### Método setLocalizedRequiringFilterTag

El método **setLocalizedRequiringFilterTag** de la meta‑propiedad se
utiliza para establecer la descripción del filtro de obligatoriedad que
se almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedRequiringFilterTag** debe ejecutarse en el
método **settleFilters** de la meta‑entidad y tiene una sola firma, la
cual se describe a continuación.

setLocalizedRequiringFilterTag(Locale locale, String tag)

Establece la descripción del filtro de obligatoriedad. Sus parámetros
son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  obligatoriedad.

#### Método setLocalizedInsertFilterTag

El método **setLocalizedInsertFilterTag** de la meta‑propiedad se
utiliza para establecer la descripción del filtro de selección de la
operación insert de vistas Maestro/Detalle, en las que la propiedad es
el Maestro, que se almacena en el archivo de recursos por defecto. En
caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedInsertFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedInsertFilterTag(Locale locale, String tag)

Establece la descripción del filtro de selección de la operación insert.
Sus parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  selección.

#### Método setLocalizedMasterDetailFilterTag

El método **setLocalizedMasterDetailFilterTag** de la meta‑propiedad se
utiliza para establecer la descripción del filtro de selección de la
operación select de vistas Maestro/Detalle, en las que la propiedad es
el Maestro, que se almacena en el archivo de recursos por defecto. En
caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedMasterDetailFilterTag** debe ejecutarse en el
método **settleFilters** de la meta‑entidad y tiene una sola firma, la
cual se describe a continuación.

setLocalizedMasterDetailFilterTag(Locale locale, String tag)

Establece la descripción del filtro de selección de la operación select.
Sus parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  selección.

#### Método setLocalizedSearchQueryFilterTag

El método **setLocalizedSearchQueryFilterTag** de la meta‑propiedad se
utiliza para establecer la descripción del filtro de búsqueda del valor
de la referencia que se almacena en el archivo de recursos por defecto.
En caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedSearchQueryFilterTag** debe ejecutarse en el
método **settleFilters** de la meta‑entidad y tiene una sola firma, la
cual se describe a continuación.

setLocalizedSearchQueryFilterTag(Locale locale, String tag)

Establece la descripción del filtro de búsqueda del valor de la
referencia. Sus parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  búsqueda.

#### Método setLocalizedRangeErrorMessage

El método **setLocalizedRangeErrorMessage** de la meta‑propiedad se
utiliza para establecer el mensaje de error asociado al rango de valores
de la propiedad, que se almacena en el archivo de recursos de
configuración regional. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor del mensaje.

El rango de valores es definido mediante los métodos **setMinValue** y
**setMaxValue** de meta‑propiedades numéricas y temporales.

El método **setLocalizedRangeErrorMessage** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedRangeErrorMessage(Locale locale, String message)

Establece el mensaje de error asociado al rango de valores de la
propiedad. Sus parámetros son:

- **locale**: configuración regional.

- **message**: mensaje de error. El mensaje puede contener los
  marcadores de posición `{0}`, `{1}` y `{2}` para mostrar al usuario el
  valor suministrado, el valor mínimo permitido y el valor máximo
  permitido, respectivamente.

#### Método setLocalizedRegexErrorMessage

El método **setLocalizedRegexErrorMessage** de la meta‑propiedad se
utiliza para establecer el mensaje de error asociado a la expresión
regular de la propiedad (definida mediante el elemento **regex** de la
anotación [StringField](meta-programacion-operaciones#anotación-stringfield)) que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor del mensaje.

El método **setLocalizedRegexErrorMessage** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedRegexErrorMessage(Locale locale, String message)

Establece el mensaje de error asociado a la expresión regular de la
propiedad. Sus parámetros son:

- **locale**: configuración regional.

- **message**: mensaje de error asociado a la expresión regular de la
  propiedad.

#### Método setMasterDependentProperties

El método **setMasterDependentProperties** de la meta‑propiedad se
utiliza para establecer la lista de propiedades dependientes de
referencias que identifican un maestro de vistas (páginas)
maestro/detalle. Este método no se utiliza para referencias que no
tengan vistas Maestro/Detalle disponibles; la disponibilidad de vistas
Maestro/Detalle la determina el elemento view de la [Anotación
ManyToOne](#anotación-manytoone) de la referencia. Las propiedades
dependientes del maestro se omiten en el detalle de las correspondientes
vistas Maestro/Detalle.

El método **setMasterDependentProperties** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setMasterDependentProperties(Property... properties)

Establece la lista de propiedades dependientes de la meta‑propiedad. Su
único parámetro es:

- **properties**: lista de propiedades dependientes.

#### Método setMissingInstanceQuickAddingMasterOverride

El método **setMissingInstanceQuickAddingMasterOverride** de la
meta‑propiedad se utiliza para establecer el maestro que debe utilizar,
en lugar de esta referencia, para construir el filtro de la función
Adición Rápida en las vistas (páginas) maestro/detalle. Este método no
se utiliza para referencias que no tengan vistas Maestro/Detalle
disponibles; la disponibilidad de vistas Maestro/Detalle la determina el
elemento view de la [Anotación ManyToOne](#anotación-manytoone) de la
referencia.

El método **setMissingInstanceQuickAddingMasterOverride** debe
ejecutarse en el método **settleProperties** de la meta‑entidad y tiene
una sola firma, la cual se describe a continuación.

setMissingInstanceQuickAddingMasterOverride(EntityReference reference)

Establece la lista de propiedades dependientes de la meta‑propiedad. Su
único parámetro es:

- **reference**: el maestro que debe utilizar para construir el filtro
  de la función Adición Rápida.

#### Método setMaxValue

El método **setMaxValue** de la meta‑propiedad se utiliza para
establecer el valor máximo de propiedades numéricas y temporales.

El método **setMaxValue** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene varias firmas para cada
clase de meta‑propiedad (una para cada tipo de dato del parámetro
**value**), como se muestra en la siguiente tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase de la
meta‑propiedad</strong></th>
<th style="text-align: left;"><strong>Tipo de dato del parámetro value
(&lt;T&gt;)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">BigDecimalProperty<br />
BigIntegerProperty<br />
ByteProperty<br />
DoubleProperty<br />
FloatProperty<br />
IntegerProperty<br />
LongProperty<br />
ShortProperty</td>
<td style="text-align: left;">Number<br />
SpecialNumericValue<br />
NumericExpression</td>
</tr>
<tr>
<td style="text-align: left;">DateProperty<br />
TimeProperty<br />
TimestampProperty</td>
<td style="text-align: left;">java.util.Date<br />
java.lang.String<br />
SpecialTemporalValue<br />
TemporalExpression</td>
</tr>
</tbody>
</table>

setMaxValue(\<T\> value)

Establece el valor máximo de la propiedad. Su único parámetro es:

- **value**: valor máximo.

#### Método setMaximumValueTag

El método **setMaximumValueTag** de la meta‑propiedad se utiliza para
establecer la descripción del valor máximo de la propiedad que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setMaximumValueTag** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setMaximumValueTag(String maximumValueTag)

Establece la descripción del valor máximo de la propiedad. Su único
parámetro es:

- **maximumValueTag**: una o más oraciones que describen muy brevemente
  el valor máximo de la propiedad.

#### Método setMinValue

El método **setMinValue** de la meta‑propiedad se utiliza para
establecer el valor mínimo de propiedades numéricas y temporales.

El método **setMinValue** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene varias firmas para cada
clase de meta‑propiedad (una para cada tipo de dato del parámetro
**value**), como se muestra en la siguiente tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase de la
meta‑propiedad</strong></th>
<th style="text-align: left;"><strong>Tipo de dato del parámetro value
(&lt;T&gt;)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">BigDecimalProperty<br />
BigIntegerProperty<br />
ByteProperty<br />
DoubleProperty<br />
FloatProperty<br />
IntegerProperty<br />
LongProperty<br />
ShortProperty</td>
<td style="text-align: left;">Number<br />
SpecialNumericValue<br />
NumericExpression</td>
</tr>
<tr>
<td style="text-align: left;">DateProperty<br />
TimeProperty<br />
TimestampProperty</td>
<td style="text-align: left;">java.util.Date<br />
java.lang.String<br />
SpecialTemporalValue<br />
TemporalExpression</td>
</tr>
</tbody>
</table>

setMinValue(\<T\> value)

Establece el valor mínimo de la propiedad. Su único parámetro es:

- **value**: valor mínimo.

#### Método setMinimumValueTag

El método **setMinimumValueTag** de la meta‑propiedad se utiliza para
establecer la descripción del valor mínimo de la propiedad que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setMinimumValueTag** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setMinimumValueTag(String minimumValueTag)

Establece la descripción del valor mínimo de la propiedad. Su único
parámetro es:

- **minimumValueTag**: una o más oraciones que describen muy brevemente
  el valor mínimo de la propiedad.

#### Método setMissingValueGraphicImageName

El método **setMissingValueGraphicImageName** de la meta‑propiedad se
utiliza para establecer el nombre de la imagen gráfica de valor
requerido no especificado asociada a la propiedad. La imagen se utiliza
para el valor nulo en las vistas (páginas) de consulta y/o registro.
Solo aplica a propiedades requeridas que puedan tener valor nulo,
siempre que no sean propiedades calculadas o variantes.

El método **setMissingValueGraphicImageName** debe ejecutarse en el
método **settleProperties** de la meta‑entidad y tiene una sola firma,
la cual se describe a continuación.

setMissingValueGraphicImageName(String name)

Establece el nombre de imagen gráfica de valor requerido no especificado
de la propiedad. Su único parámetro es:

- **name**: nombre de imagen gráfica de valor requerido no especificado
  asociada a la propiedad. Puede ser el nombre de un archivo de imagen
  gráfica o el de una clase Font Awesome.

#### Método setNullValueGraphicImageName

El método **setNullValueGraphicImageName** de la meta‑propiedad se
utiliza para establecer el nombre de la imagen gráfica de valor no
especificado asociada a la propiedad. La imagen de la propiedad se
utiliza para resaltar su valor en las vistas (páginas) de consulta y/o
registro. No aplica a propiedades que tengan definida una expresión
establecida con el método **setGraphicImageNameExpression**, o una
establecida con el método
**setGraphicImageFontAwesomeClassNameExpression**; en caso de ser
necesario, esas expresiones deberían especificar la imagen gráfica de
posibles valores y también de valor no especificado.

El método **setNullValueGraphicImageName** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setNullValueGraphicImageName(String name)

Establece el nombre de imagen gráfica de valor no especificado de la
propiedad. Su único parámetro es:

- **name**: nombre de imagen gráfica de valor no especificado asociada a
  la propiedad. Puede ser el nombre de un archivo de imagen gráfica o el
  de una clase Font Awesome.

#### Método setUnnecessaryValueGraphicImageName

El método **setUnnecessaryValueGraphicImageName** de la meta‑propiedad
se utiliza para establecer el nombre de la imagen gráfica de valor
innecesario (no aplicable) asociada a la propiedad. La imagen de la
propiedad se utiliza para resaltar su valor en las vistas (páginas) de
consulta y/o registro tabular. Solo aplica a propiedades que tengan un
filtro de presentación (vea el método
[setRenderingFilter](meta-programacion-operaciones#método-setrenderingfilter)).

El método **setUnnecessaryValueGraphicImageName** debe ejecutarse en el
método **settleProperties** de la meta‑entidad y tiene una sola firma,
la cual se describe a continuación.

setUnnecessaryValueGraphicImageName(String name)

Establece el nombre de imagen gráfica de valor innecesario (no
aplicable) de la propiedad. Su único parámetro es:

- **name**: nombre de imagen gráfica de valor innecesario (no aplicable)
  asociada a la propiedad. Puede ser el nombre de un archivo de imagen
  gráfica o el de una clase Font Awesome.

#### Método setModifyingFilter

El método **setModifyingFilter** de la meta‑propiedad se utiliza para
establecer el filtro de modificación de la propiedad en las vistas
(páginas) de registro de la entidad. En las instancias de la entidad que
no cumplen con los criterios del filtro, la propiedad será de
solo-lectura (read-only).

El método **setModifyingFilter** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setModifyingFilter(BooleanExpression filter)

Establece el filtro modificación de la propiedad. Su único parámetro es:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](meta-programacion-operaciones#definición-de-expresiones) de
  este mismo documento.

#### Método setModifyingFilterTag

El método **setModifyingFilterTag** de la meta‑propiedad se utiliza para
establecer la descripción del filtro de modificación que se almacena en
el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setModifyingFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setModifyingFilterTag(String tag)

Establece la descripción del filtro de modificación. Su único parámetro
es:

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  modificación.

#### Método setNullifyingFilter

El método **setNullifyingFilter** de la meta‑propiedad se utiliza para
establecer el filtro de anulación de la propiedad en las vistas
(páginas) de registro de la entidad. En las instancias de la entidad que
cumplen con los criterios del filtro, la propiedad será anulada.

El método **setNullifyingFilter** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setNullifyingFilter(BooleanExpression filter)

Establece el filtro anulación de la propiedad. Su único parámetro es:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](meta-programacion-operaciones#definición-de-expresiones) de
  este mismo documento.

#### Método setNullifyingFilterTag

El método **setNullifyingFilterTag** de la meta‑propiedad se utiliza
para establecer la descripción del filtro de anulación que se almacena
en el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setNullifyingFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setNullifyingFilterTag(String tag)

Establece la descripción del filtro de anulación. Su único parámetro es:

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  anulación.

#### Método setPrimalDefaultValue

El método **setPrimalDefaultValue** de la meta‑propiedad se utiliza para
establecer el valor por omisión primitivo de la propiedad. El valor por
omisión primitivo se utiliza cuando el valor por omisión no es primitivo
(como, por ejemplo, una expresión), y se requiere que lo sea.

El método **setPrimalDefaultValue** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene varias firmas, una para
cada clase de meta‑propiedad, como se muestra en la siguiente tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase de la
meta‑propiedad</strong></th>
<th style="text-align: left;"><strong>Tipo de dato del parámetro value
(&lt;T&gt;)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">BooleanProperty</td>
<td style="text-align: left;">boolean</td>
</tr>
<tr>
<td style="text-align: left;">CharacterProperty<br />
StringProperty</td>
<td style="text-align: left;">java.lang.String</td>
</tr>
<tr>
<td style="text-align: left;">BigDecimalProperty<br />
BigIntegerProperty<br />
ByteProperty<br />
DoubleProperty<br />
FloatProperty<br />
IntegerProperty<br />
LongProperty<br />
ShortProperty</td>
<td style="text-align: left;">java.lang.Number</td>
</tr>
<tr>
<td style="text-align: left;">DateProperty<br />
TimeProperty<br />
TimestampProperty</td>
<td style="text-align: left;">java.util.Date</td>
</tr>
</tbody>
</table>

setPrimalDefaultValue(\<T\> value)

Establece el valor por omisión primitivo de la propiedad. Su único
parámetro es:

- **value**: valor por omisión primitivo de la propiedad.

#### Método setPrimalInitialValue

El método **setPrimalInitialValue** de la meta‑propiedad se utiliza para
establecer el valor inicial primitivo de la propiedad. El valor inicial
primitivo se utiliza cuando el valor inicial no es primitivo (como, por
ejemplo, una expresión), y se requiere que lo sea.

El método **setPrimalInitialValue** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene varias firmas, una para
cada clase de meta‑propiedad, como se muestra en la siguiente tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase de la
meta‑propiedad</strong></th>
<th style="text-align: left;"><strong>Tipo de dato del parámetro value
(&lt;T&gt;)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">BooleanProperty</td>
<td style="text-align: left;">boolean</td>
</tr>
<tr>
<td style="text-align: left;">CharacterProperty<br />
StringProperty</td>
<td style="text-align: left;">java.lang.String</td>
</tr>
<tr>
<td style="text-align: left;">BigDecimalProperty<br />
BigIntegerProperty<br />
ByteProperty<br />
DoubleProperty<br />
FloatProperty<br />
IntegerProperty<br />
LongProperty<br />
ShortProperty</td>
<td style="text-align: left;">java.lang.Number</td>
</tr>
<tr>
<td style="text-align: left;">DateProperty<br />
TimeProperty<br />
TimestampProperty</td>
<td style="text-align: left;">java.util.Date</td>
</tr>
</tbody>
</table>

setPrimalInitialValue(\<T\> value)

Establece el valor inicial primitivo de la propiedad. Su único parámetro
es:

- **value**: valor inicial primitivo de la propiedad.

#### Método setPrimalMaxValue

El método **setPrimalMaxValue** de la meta‑propiedad se utiliza para
establecer el valor máximo primitivo de la propiedad. Solo aplica a
propiedades numéricas y temporales. El valor máximo primitivo se utiliza
cuando el valor máximo no es primitivo (como, por ejemplo, una
expresión), y se requiere que lo sea.

El método **setPrimalMaxValue** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene varias firmas, una para
cada clase de meta‑propiedad, como se muestra en la siguiente tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase de la
meta‑propiedad</strong></th>
<th style="text-align: left;"><strong>Tipo de dato del parámetro value
(&lt;T&gt;)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">BigDecimalProperty<br />
BigIntegerProperty<br />
ByteProperty<br />
DoubleProperty<br />
FloatProperty<br />
IntegerProperty<br />
LongProperty<br />
ShortProperty</td>
<td style="text-align: left;">java.lang.Number</td>
</tr>
<tr>
<td style="text-align: left;">DateProperty<br />
TimeProperty<br />
TimestampProperty</td>
<td style="text-align: left;">java.util.Date</td>
</tr>
</tbody>
</table>

setPrimalMaxValue(\<T\> value)

Establece el valor máximo primitivo de la propiedad. Su único parámetro
es:

- **value**: valor máximo primitivo de la propiedad.

#### Método setPrimalMinValue

El método **setPrimalMinValue** de la meta‑propiedad se utiliza para
establecer el valor mínimo primitivo de la propiedad. Solo aplica a
propiedades numéricas y temporales. El valor mínimo primitivo se utiliza
cuando el valor mínimo no es primitivo (como, por ejemplo, una
expresión), y se requiere que lo sea.

El método **setPrimalMinValue** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene varias firmas, una para
cada clase de meta‑propiedad, como se muestra en la siguiente tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase de la
meta‑propiedad</strong></th>
<th style="text-align: left;"><strong>Tipo de dato del parámetro value
(&lt;T&gt;)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">BigDecimalProperty<br />
BigIntegerProperty<br />
ByteProperty<br />
DoubleProperty<br />
FloatProperty<br />
IntegerProperty<br />
LongProperty<br />
ShortProperty</td>
<td style="text-align: left;">java.lang.Number</td>
</tr>
<tr>
<td style="text-align: left;">DateProperty<br />
TimeProperty<br />
TimestampProperty</td>
<td style="text-align: left;">java.util.Date</td>
</tr>
</tbody>
</table>

setPrimalMinValue(\<T\> value)

Establece el valor mínimo primitivo de la propiedad. Su único parámetro
es:

- **value**: valor mínimo primitivo de la propiedad.

#### Método setRenderingFilter

El método **setRenderingFilter** de la meta‑propiedad se utiliza para
establecer el filtro de presentación de la propiedad en las vistas
(páginas) de consulta y/o registro de la entidad. En las instancias de
la entidad que no cumplen con los criterios del filtro, la propiedad
será invisible.

El método **setRenderingFilter** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene varias firmas, las cuales
se describen a continuación.

setRenderingFilter(BooleanExpression filter)

Establece el filtro presentación de la propiedad. Su único parámetro es:

- **filter**: expresión booleana que se utiliza como filtro para lectura
  y escritura. Para más información sobre la definición de expresiones
  en la meta‑entidad, vea la sección [Definición de
  expresiones](meta-programacion-operaciones#definición-de-expresiones) de este mismo documento.

setRenderingFilter(BooleanExpression filter, boolean readOnly)

Establece el filtro presentación de la propiedad. Sus parámetros son:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](meta-programacion-operaciones#definición-de-expresiones) de
  este mismo documento.

- **readOnly**: true, si el filtro solo aplica para lectura; false, si
  también aplica para escritura (al agregar o editar).

#### Método setRenderingFilterTag

El método **setRenderingFilterTag** de la meta‑propiedad se utiliza para
establecer la descripción del filtro de presentación que se almacena en
el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setRenderingFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setRenderingFilterTag(String tag)

Establece la descripción del filtro de presentación. Su único parámetro
es:

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  presentación.

#### Método setRequiringFilter

El método **setRequiringFilter** de la meta‑propiedad se utiliza para
establecer el filtro de obligatoriedad de la propiedad en las vistas
(páginas) de registro de la entidad. En las instancias de la entidad que
cumplen con los criterios del filtro, la propiedad será obligatoriamente
requerida.

El método **setRequiringFilter** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setRequiringFilter(BooleanExpression filter)

Establece el filtro de obligatoriedad de la propiedad. Su único
parámetro es:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](meta-programacion-operaciones#definición-de-expresiones) de
  este mismo documento.

#### Método setRequiringFilterTag

El método **setRequiringFilterTag** de la meta‑propiedad se utiliza para
establecer la descripción del filtro de obligatoriedad que se almacena
en el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setRequiringFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setRequiringFilterTag(String tag)

Establece la descripción del filtro de obligatoriedad. Su único
parámetro es:

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  obligatoriedad.

#### Método setInsertFilterTag

El método **setInsertFilterTag** de la meta‑propiedad se utiliza para
establecer la descripción del filtro de selección de la operación insert
de vistas Maestro/Detalle, en las que la propiedad es el Maestro, que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setInsertFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setInsertFilterTag(String tag)

Establece la descripción del filtro de selección de la operación insert.
Su único parámetro es:

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  selección.

#### Método setMasterDetailFilterTag

El método **setMasterDetailFilterTag** de la meta‑propiedad se utiliza
para establecer la descripción del filtro de selección de la operación
select de vistas Maestro/Detalle, en las que la propiedad es el Maestro,
que se almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setMasterDetailFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setMasterDetailFilterTag(String tag)

Establece la descripción del filtro de selección de la operación select.
Su único parámetro es:

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  selección.

#### Método setRemoveInstanceArray

El método **setRemoveInstanceArray** de la meta‑propiedad se utiliza
para establecer el filtro de búsqueda del valor de la referencia
(propiedad que hace referencia a otra entidad) en las vistas (páginas)
de registro de la entidad, cuando la referencia representa una
enumeración (entidad que implementa la interfaz **EnumerationEntity**).

El método **setRemoveInstanceArray** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setRemoveInstanceArray(Instance... instances)

Establece el filtro de búsqueda de la propiedad. Su único parámetro es:

- **instances**: una o más instancias de la enumeración que no se pueden
  utilizar como valor de la propiedad.

#### Método setSearchInstanceArray

El método **setSearchInstanceArray** de la meta‑propiedad se utiliza
para establecer el filtro de búsqueda del valor de la referencia
(propiedad que hace referencia a otra entidad) en las vistas (páginas)
de registro de la entidad, cuando la referencia representa una
enumeración (entidad que implementa la interfaz **EnumerationEntity**).

El método **setSearchInstanceArray** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setSearchInstanceArray(Instance... instances)

Establece el filtro de búsqueda de la propiedad. Su único parámetro es:

- **instances**: una o más instancias de la enumeración que se pueden
  utilizar como valor de la propiedad.

#### Método setSearchQueryFilter

El método **setSearchQueryFilter** de la meta‑propiedad se utiliza para
establecer el filtro de búsqueda del valor de la referencia (propiedad
que hace referencia a otra entidad) en las vistas (páginas) de registro
de la entidad.

El método **setSearchQueryFilter** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setSearchQueryFilter(BooleanExpression filter)

Establece el filtro de búsqueda de la propiedad. Su único parámetro es:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](meta-programacion-operaciones#definición-de-expresiones) de
  este mismo documento.

#### Método setSearchQueryFilterTag

El método **setSearchQueryFilterTag** de la meta‑propiedad se utiliza
para establecer la descripción del filtro de búsqueda del valor de la
referencia que se almacena en el archivo de recursos por defecto. En
caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener el valor de la descripción.

El método **setSearchQueryFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setSearchQueryFilterTag(String tag)

Establece la descripción del filtro de búsqueda del valor de la
referencia. Su único parámetro es:

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  búsqueda.

#### Método setSearchValueFilterFromSearchQueryFilter

El método **setSearchValueFilterFromSearchQueryFilter** de la
meta‑propiedad se utiliza para especificar si se debe construir, o no,
el filtro de valores para la búsqueda del valor de la referencia a
partir del filtro de búsqueda del valor de la referencia.

Para poder construir el filtro, los únicos operadores de comparación que
el filtro de búsqueda del valor de la referencia puede tener son: EQ
(método `isEqualTo`), IS_TRUE (método `isTrue`), IS_FALSE (método
`isFalse`); y el único operador de agregación que puede tener es AND
(método `and`).

Si no se utiliza el método
**setSearchValueFilterFromSearchQueryFilter**, pero se estableció un
filtro de búsqueda del valor de la referencia (utilizando el método
**setSearchQueryFilter**) y no se estableció el filtro de valores para
la búsqueda (no se agregó ninguna propiedad utilizando el método
**addSearchValueFilterProperty**), entonces se intenta construir el
filtro, pero no se emiten mensajes en caso de que ocurra algún error;
utilice `setSearchValueFilterFromSearchQueryFilter(false)` si no desea
el filtro; utilice `setSearchValueFilterFromSearchQueryFilter(true)` si
desea construir el filtro, ignorando las propiedades agregadas con el
método **addSearchValueFilterProperty**, y emitiendo mensajes de error.

El filtro de valores para la búsqueda del valor de la referencia
establece valores de propiedades de instancias agregadas durante la
búsqueda de la referencia, cuando las vistas (páginas) de búsqueda sean
vistas de registro. Los campos de las vistas que correspondan a
propiedades del filtro serán protegidos, de modo que el usuario no pueda
darles un valor diferente al especificado en el filtro.

El método **setSearchValueFilterFromSearchQueryFilter** debe ejecutarse
en el método **settleFilters** de la meta‑entidad y tiene una sola
firma, la cual se describe a continuación.

setSearchValueFilterFromSearchQueryFilter(boolean build)

Establece si se debe construir el filtro de valores para la búsqueda del
valor de la referencia a partir del filtro de búsqueda del valor de la
referencia. Su único parámetro es:

- **build**: `true`, si el filtro se debe construir (ignorando las
  propiedades agregadas con el método **addSearchValueFilterProperty**,
  y emitiendo mensajes de error); de lo contrario, `false`.

#### Método setSqlName

El método **setSqlName** de la meta‑propiedad se utiliza para establecer
el nombre de la columna de la base de datos correspondiente a la
propiedad. Si este método no es ejecutado, el nombre de la columna se
determina a partir del nombre de la meta‑propiedad, sustituyendo cada
letra mayúscula por un guion bajo (underscore) seguido de la letra
convertida en minúscula.

El método **setSqlName** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setSqlName(String sqlName)

Establece el nombre de la columna correspondiente a la propiedad. Su
único parámetro es:

- **sqlName**: nombre de la columna.

### Definición de propiedades enlazadas

#### Indicador de Inactividad

El indicador de inactividad (eliminación lógica) de la entidad puede ser
el indicador de inactividad de una de sus entidades referenciadas.
Cuando este sea el caso, en lugar de utilizar la anotación
[InactiveIndicator](#anotación-inactiveindicator) se utiliza el método
**linkForeignInactiveIndicatorProperty**.

El método **linkForeignInactiveIndicatorProperty** de la meta‑entidad
debe ejecutarse en el método **settleLinks** de la meta‑entidad y tiene
una sola firma, la cual se describe a continuación.

linkForeignInactiveIndicatorProperty(BooleanProperty
foreignInactiveIndicatorProperty)

Enlaza el indicador de inactividad al indicador de inactividad de una
entidad referenciada. Su único parámetro es:

- **foreignInactiveIndicatorProperty**: indicador de inactividad de una
  entidad referenciada (vea [Anotación
  InactiveIndicator](#anotación-inactiveindicator)).

#### Propiedad Propietario

La propiedad propietario de la entidad puede ser la propiedad
propietario de una de sus entidades referenciadas. Cuando este sea el
caso, en lugar de utilizar la anotación
[OwnerProperty](#anotación-ownerproperty) se utiliza el método
**linkForeignOwnerProperty**.

El método **linkForeignOwnerProperty** de la meta‑entidad debe
ejecutarse en el método **settleLinks** de la meta‑entidad y tiene una
sola firma, la cual se describe a continuación.

linkForeignOwnerProperty(Entity foreignOwnerProperty)

Enlaza la propiedad propietario a la propiedad propietario de una
entidad referenciada. Su único parámetro es:

- **foreignOwnerProperty**: propiedad propietario de una entidad
  referenciada (vea [Anotación
  OwnerProperty](#anotación-ownerproperty)).

#### Propiedad Segmento

La propiedad segmento de la entidad puede ser la propiedad segmento de
una de sus entidades referenciadas. Cuando este sea el caso, en lugar de
utilizar la anotación [SegmentProperty](#anotación-segmentproperty) se
utiliza el método **linkForeignSegmentProperty**.

El método **linkForeignSegmentProperty** de la meta‑entidad debe
ejecutarse en el método **settleLinks** de la meta‑entidad y tiene una
sola firma, la cual se describe a continuación.

linkForeignSegmentProperty(Entity foreignSegmentProperty)

Enlaza la propiedad segmento a la propiedad segmento de una entidad
referenciada. Su único parámetro es:

- **foreignSegmentProperty**: propiedad segmento de una entidad
  referenciada (vea [Anotación
  SegmentProperty](#anotación-segmentproperty)).

#### Referencias calculables

El valor de una referencia (propiedad que hace referencia a una entidad)
definida como *columna calculable* (mediante el elemento **calculable**
de la anotación [ColumnField](#anotación-columnfield)) se puede enlazar
a otra referencia (no calculable) mediante el método
[setCalculableValueEntityReference](#método-setcalculablevalueentityreference)
de la meta‑propiedad.

#### Propiedades adicionales de la vista

La vista predeterminada de una entidad incluye, además de todas sus
propiedades, las propiedades de entidades referenciadas que sean
necesarias para la interfaz de usuario, el control de acceso y otras
funciones. Es posible agregar propiedades a la vista predeterminada de
manera explícita, mediante los métodos **linkForeignQueryProperty** y
**linkForeignQueryEntityReference**.

El método **linkForeignQueryProperty** de la meta‑propiedad debe
ejecutarse en el método **settleLinks** de la meta‑entidad y tiene
varias firmas, las cuales se describen a continuación.

linkForeignQueryProperty(Property property)

Agrega una propiedad no calculable a la vista de la entidad. Su único
parámetro es:

- **property**: propiedad no calculable de alguna entidad referenciada
  (directa o indirectamente).

linkForeignQueryProperty(Property… properties)

Agrega una o más propiedades no calculables a la vista de la entidad. Su
único parámetro es:

- **properties**: una o más propiedades no calculables de alguna entidad
  referenciada (directa o indirectamente).

linkForeignQueryProperty(List\<Property\> properties)

Agrega una lista de propiedades no calculables a la vista de la entidad.
Su único parámetro es:

- **properties**: lista de propiedades no calculables de alguna entidad
  referenciada (directa o indirectamente).

El método **linkForeignQueryEntityReference** de la meta‑propiedad
también debe ejecutarse en el método **settleLinks** de la meta‑entidad
y tiene una sola firma, la cual se describe a continuación.

linkForeignQueryEntityReference(EntityReference... references)

Agrega las propiedades no calculables de una o más referencias (no
calculables) a la vista de la entidad. Su único parámetro es:

- **references**: una o más referencias (no calculables) a entidades
  referenciadas directa o indirectamente.

### Propiedades requeridas en entidades persistentes estándar

> La meta‑entidad de una entidad persistente estándar debe incluir una
> clave primaria de tipo **LongProperty** (vea [Anotación
> PrimaryKey](#anotación-primarykey)). También debe incluir una
> propiedad versión (vea [Anotación
> VersionProperty](#anotación-versionproperty)).
>
> Por otra parte, se recomienda (no es requerido) incluir una clave de
> negocio (vea [Anotación BusinessKey](#anotación-businesskey)) y,
> además, siempre que tenga sentido, una propiedad nombre (vea
> [Anotación NameProperty](#anotación-nameproperty)).

### Propiedades requeridas en entidades persistentes para enumeraciones

> La meta‑entidad de una entidad persistente correspondiente a una
> enumeración debe incluir una clave primaria de tipo
> **IntegerProperty** (vea [Anotación
> PrimaryKey](#anotación-primarykey)). También debe incluir una clave de
> negocio (vea [Anotación BusinessKey](#anotación-businesskey)).

