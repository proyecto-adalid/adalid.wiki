## Definición de colecciones

> Cada una de las colecciones de la entidad se debe definir como un
> campo de la meta‑entidad. A los campos de la meta‑entidad que definen
> colecciones se les conoce como **meta‑colecciones**.

Para definir meta‑colecciones se utiliza la clase **EntityCollection** o
una clase Java que extienda, directa o indirectamente, la clase
**EntityCollection**.

> Las meta‑colecciones generan tablas en las vistas (páginas) de
> consulta y/o registro detallado de la entidad. Tales tablas permiten
> visualizar, agregar, editar y eliminar instancias de la entidad
> relacionada.

Toda meta‑colección se debe definir sin modificador de acceso (access
modifier), con el modificador public o con el modificador protected.

> Por ejemplo, para definir la colección de roles que tiene el usuario,
> en la entidad Usuario se incluye:

``` java
@EntityCollectionField()
@OneToMany(targetEntity = RolUsuario.class, mappedBy = "usuario")
public EntityCollection roles;
```

### Definición de atributos de colecciones mediante anotaciones

Una parte de los atributos de una colección se establece decorando la
meta‑colección con anotaciones, tal como se describe a continuación.
Otra parte de los atributos se establece incluyendo el *setter*
correspondiente en el método apropiado de la meta‑entidad, tal como se
describe en la sección [Definición de atributos de colecciones mediante
métodos](#definición-de-atributos-de-colecciones-mediante-métodos) de
este mismo documento.

El valor de algunos atributos se puede establecer mediante una anotación
y también mediante un setter; en esos casos, cuando el valor es
especificado con la anotación y con el setter, el valor del atributo
será el especificado con la anotación.

#### Anotación EntityCollectionField

La anotación **EntityCollectionField** se utiliza para establecer
atributos de la colección. Los elementos de la anotación son:

- **access** {<u>UNSPECIFIED</u>, UNRESTRICTED, RESTRICTED_WRITING,
  RESTRICTED_READING}: especifica el tipo de control de acceso de la
  colección. Su valor es uno de los elementos de la enumeración
  **PropertyAccess**. Seleccione RESTRICTED_WRITING o RESTRICTED_READING
  para especificar acceso restringido de escritura o lectura,
  respectivamente. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED o UNRESTRICTED para especificar acceso no restringido.

- **format** {<u>UNSPECIFIED</u>, DETAIL_OR_TABLE, TABLE_OR_DETAIL}:
  especifica el orden de búsqueda de la vista (página) para entrada de
  datos de la colección. Su valor es uno de los elementos de la
  enumeración **DataEntryFormat**. Seleccione DETAIL_OR_TABLE o
  TABLE_OR_DETAIL para buscar primero la vista de formato detallado o
  tabular, respectivamente. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es DETAIL_OR_TABLE.

- **create** {<u>UNSPECIFIED</u>, TRUE, FALSE}: especifica si la
  colección es, o no, requerida por la operación insert de las vistas
  (páginas) de registro. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento cascade de la anotación
  **OneToMany** de la colección es ALL o incluye PERSIST. Su valor es
  uno de los elementos de la enumeración **Kleenean**. Seleccione TRUE
  si la colección es requerida por la operación insert; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE si el elemento
  cascade de la anotación **OneToMany** de la colección incluye PERSIST;
  de lo contrario, FALSE.

- **update** {<u>UNSPECIFIED</u>, TRUE, FALSE}: especifica si la
  colección es, o no, requerida por la operación update de las vistas
  (páginas) de registro. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento cascade de la anotación
  **OneToMany** de la colección es ALL o incluye MERGE. Su valor es uno
  de los elementos de la enumeración **Kleenean**. Seleccione TRUE si la
  colección es requerida por la operación update; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es TRUE si el elemento cascade de la
  anotación **OneToMany** de la colección incluye MERGE; de lo
  contrario, FALSE.

- **detail** {<u>UNSPECIFIED</u>, TRUE, FALSE}: especifica si la
  colección es, o no, visible en las vistas (páginas) de consulta y
  registro detallado. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento cascade de la anotación
  **OneToMany** de la colección es ALL o incluye REFRESH. Su valor es
  uno de los elementos de la enumeración **Kleenean**. Seleccione TRUE
  si la colección es requerida por la operación update; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE si el elemento
  cascade de la anotación **OneToMany** de la colección incluye REFRESH;
  de lo contrario, FALSE.

- **inlineHelp** {<u>UNSPECIFIED</u>, SHORT_DESCRIPTION, DESCRIPTION,
  NONE}: especifica el atributo de la colección que se debe utilizar
  como ayuda en línea. Su valor es uno de los elementos de la
  enumeración **InlineHelpType**. Seleccione SHORT_DESCRIPTION para
  utilizar la descripción corta de la colección, establecida con el
  método **setDefaultShortDescription** o con el método
  **setLocalizedShortDescription**. Seleccione DESCRIPTION para utilizar
  la descripción corta de la colección, si ésta fue establecida; o, de
  lo contrario, la descripción de la colección, establecida con el
  método **setDefaultDescription** o con el método
  **setLocalizedDescription**. Seleccione NONE si desea que la colección
  no tenga ayuda en línea. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es DESCRIPTION.

- **afterReadingSnippet**: especifica la ruta y el nombre del snippet
  que se encuentra después de la colección de lectura en vistas
  (páginas) de consulta y registro. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **afterReadingSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **afterReadingSnippet** no termina con `.xhtml`, ese sufijo
  se le agrega automáticamente.

- **afterWritingSnippet**: especifica la ruta y el nombre del snippet
  que se encuentra después de la colección de escritura en vistas
  (páginas) de registro. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **afterWritingSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **afterWritingSnippet** no termina con `.xhtml`, ese sufijo
  se le agrega automáticamente.

- **beforeReadingSnippet**: especifica la ruta y el nombre del snippet
  que se encuentra antes de la colección de lectura en vistas (páginas)
  de consulta y registro. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **beforeReadingSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **beforeReadingSnippet** no termina con `.xhtml`, ese sufijo
  se le agrega automáticamente.

- **beforeWritingSnippet**: especifica la ruta y el nombre del snippet
  que se encuentra antes de la colección de escritura en vistas
  (páginas) de registro. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **beforeWritingSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **beforeWritingSnippet** no termina con `.xhtml`, ese sufijo
  se le agrega automáticamente.

- **readingViewRowActionSnippet**: especifica la ruta y el nombre del
  snippet de la columna de botones de acción de las filas de la
  colección en vistas (páginas) de consulta. Los snippets se deben
  agregar en el subdirectorio `resources/snippets/custom-made` del
  directorio `src/main/webapp` del módulo Web, o en algún subdirectorio
  de `resources/snippets/custom-made`; si el valor de
  **readingViewRowActionSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewRowActionSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente.

- **readingViewRowStatusSnippet**: especifica la ruta y el nombre del
  snippet de la columna de iconos de estado de las filas de la colección
  en vistas (páginas) de consulta. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingViewRowStatusSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewRowStatusSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente.

- **readingViewRowNumberSnippet**: especifica la ruta y el nombre del
  snippet de la columna de números de secuencia de las filas de la
  colección en vistas (páginas) de consulta. Los snippets se deben
  agregar en el subdirectorio `resources/snippets/custom-made` del
  directorio `src/main/webapp` del módulo Web, o en algún subdirectorio
  de `resources/snippets/custom-made`; si el valor de
  **readingViewRowNumberSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewRowNumberSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente.

- **writingViewRowActionSnippet**: especifica la ruta y el nombre del
  snippet de la columna de botones de acción de las filas de la
  colección en vistas (páginas) de registro. Los snippets se deben
  agregar en el subdirectorio `resources/snippets/custom-made` del
  directorio `src/main/webapp` del módulo Web, o en algún subdirectorio
  de `resources/snippets/custom-made`; si el valor de
  **writingViewRowActionSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewRowActionSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente.

- **writingViewRowStatusSnippet**: especifica la ruta y el nombre del
  snippet de la columna de iconos de estado de las filas de la colección
  en vistas (páginas) de registro. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingViewRowStatusSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewRowStatusSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente.

- **writingViewRowNumberSnippet**: especifica la ruta y el nombre del
  snippet de la columna de números de secuencia de las filas de la
  colección en vistas (páginas) de registro. Los snippets se deben
  agregar en el subdirectorio `resources/snippets/custom-made` del
  directorio `src/main/webapp` del módulo Web, o en algún subdirectorio
  de `resources/snippets/custom-made`; si el valor de
  **writingViewRowNumberSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewRowNumberSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente.

#### Anotación OneToMany

La anotación **OneToMany** se utiliza para establecer atributos de la
relación con cardinalidad *uno-a-varios* inherente a la colección. Los
elementos de la anotación son:

- **targetEntity**: especifica la clase de entidad que es el objetivo de
  la asociación. La clase debe tener una relación bidireccional de
  *varios-a-uno* con la entidad que define la colección.

- **mappedBy**: especifica el nombre del campo que posee la relación.
  Ese campo es la referencia (propiedad que hace referencia a otra
  entidad) definida en **targetEntity** que establece la relación
  bidireccional de *varios-a-uno* con la entidad que define la
  colección.

- **fetch** {<u>UNSPECIFIED</u>, EAGER, LAZY}: especifica si la
  operación fetch obtiene la colección simultáneamente con la entidad
  (EAGER) o posteriormente, por demanda (LAZY). Su valor es uno de los
  elementos de la enumeración **FetchType**. Seleccione EAGER o LAZY o,
  alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es EAGER si los elementos de la colección son
  actualizables; de lo contrario, LAZY.

- **cascade**<!-- -->`[]` {<u>UNSPECIFIED</u>, ALL, PERSIST, MERGE,
  REMOVE, REFRESH, DETACH}: especifica una o más operaciones que deben
  ser propagadas en cascada. Su valor es uno de los elementos de la
  enumeración **CascadeType**. Seleccione ALL para propagar todas las
  operaciones. Seleccione PERSIST, MERGE, REMOVE, REFRESH y/o DETACH
  para propagar la operación persist, merge, remove, refresh y/o detach,
  respectivamente. Alternativamente, omita el elemento para utilizar el
  valor predeterminado del atributo. El valor predeterminado del
  atributo es {PERSIST, REFRESH}.

- **orphanRemoval** {<u>UNSPECIFIED</u>, TRUE, FALSE}: especifica si se
  aplica la operación de eliminación a las entidades que se han
  eliminado de la relación y si se conecta en cascada la operación de
  eliminación a esas entidades. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para generar vistas
  detalladas; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE si los elementos de la colección son actualizables; de lo
  contrario, FALSE.

### Definición de atributos de colecciones mediante métodos

Una parte de los atributos de una colección se establece decorando la
meta‑colección con anotaciones, tal como se describe en la sección
[Definición de atributos de colecciones mediante
anotaciones](#definición-de-atributos-de-colecciones-mediante-anotaciones)
de este mismo documento. Otra parte de los atributos se establece
incluyendo el *setter* correspondiente en el método apropiado de la
meta‑entidad, tal como se describe a continuación.

#### Método setCascadeType

El método **setCascadeType** de la meta‑colección se utiliza para
establecer el conjunto de operaciones que se propagan a la entidad
relacionada. Especifique ALL para propagar todas las operaciones.
Incluya PERSIST, MERGE, REMOVE, REFRESH y/o DETACH para propagar la
operación persist, merge, remove, refresh y/o detach, respectivamente.
El valor predeterminado del atributo es {PERSIST, REFRESH}.

El método **setCascadeType** debe ejecutarse en el método
**settleCollections** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setCascadeType(CascadeType... cascadeType)

Establece el conjunto de operaciones que se propagan a la entidad
relacionada. Su único parámetro es:

- **cascadeType**: conjunto de operaciones que se propagan a la entidad
  relacionada. Especifique uno o más elementos de la enumeración
  **CascadeType**. Especifique ALL para propagar todas las operaciones.
  Incluya PERSIST, MERGE, REMOVE, REFRESH y/o DETACH para propagar la
  operación persist, merge, remove, refresh y/o detach, respectivamente.
  Puede especificar UNSPECIFIED para utilizar el valor predeterminado
  del atributo. El valor predeterminado del atributo es {PERSIST,
  REFRESH}.

#### Método setCreateField

El método **setCreateField** de la meta‑colección se utiliza para
establecer si la colección es, o no, requerida por la operación insert
de las vistas (páginas) de registro. Este atributo solo se utiliza si el
valor especificado, o determinado, para el atributo cascade de la
colección es ALL o incluye PERSIST. El valor predeterminado del atributo
es `true` si el atributo cascade de la colección incluye PERSIST; en
caso contrario es `false`.

El método **setCreateField** debe ejecutarse en el método
**settleCollections** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setCreateField(boolean create)

Establece si la colección es, o no, requerida por la operación insert de
las vistas (páginas) de registro. Su único parámetro es:

- **create**: `true` si la colección es requerida por la operación
  insert de las vistas (páginas) de registro; de lo contrario, `false`.

#### Método setDataEntryFormat

El método **setDataEntryFormat** de la meta‑colección se utiliza para
establecer el orden de búsqueda de la vista (página) para entrada de
datos de la colección.

El método **setDataEntryFormat** debe ejecutarse en el método
**settleCollections** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDataEntryFormat(DataEntryFormat format)

Establece el orden de búsqueda de la vista (página) para entrada de
datos de la colección. Su único parámetro es:

- **format**: orden de búsqueda de la vista (página) para entrada de
  datos de la colección. Especifique uno de los elementos de la
  enumeración **DataEntryFormat**. Especifique DETAIL_OR_TABLE o
  TABLE_OR_DETAIL para buscar primero la vista de formato detallado o
  tabular, respectivamente. Puede especificar UNSPECIFIED para utilizar
  el valor predeterminado del atributo. El valor predeterminado del
  atributo es DETAIL_OR_TABLE.

#### Método setDetailField

El método **setDetailField** de la meta‑colección se utiliza para
establecer si la colección es, o no, visible en las vistas (páginas) de
consulta y registro detallado. Este atributo solo se utiliza si el valor
especificado, o determinado, para el atributo cascade de la colección es
ALL o incluye REFRESH. El valor predeterminado del atributo es `true` si
el atributo cascade de la colección incluye REFRESH; en caso contrario
es `false`.

El método **setDetailField** debe ejecutarse en el método
**settleCollections** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDetailField(boolean detail)

Establece si la colección es, o no, visible en las vistas (páginas) de
consulta y registro detallado. Su único parámetro es:

- **detail**: `true` si la colección es visible en las vistas (páginas)
  de consulta y registro detallado; de lo contrario, `false`.

#### Método setFetchType

El método **setFetchType** de la meta‑colección se utiliza para
establecer la estrategia para obtener datos de la base de datos. Con la
estrategia EAGER los datos de la colección deben obtenerse
simultáneamente con la entidad. Con la estrategia LAZY los datos de la
colección pueden obtenerse posteriormente, cuando se accede a ella por
primera vez. El valor predeterminado del atributo es EAGER si los
elementos de la colección son actualizables; de lo contrario, LAZY.

El método **setFetchType** debe ejecutarse en el método
**settleCollections** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setFetchType(FetchType fetchType)

Establece la estrategia para obtener datos de la base de datos. Su único
parámetro es:

- **fetchType**: estrategia para obtener datos de la base de datos.
  Especifique uno de los elementos de la enumeración **FetchType**. Con
  la estrategia EAGER los datos de la colección deben obtenerse
  simultáneamente con la entidad. Con la estrategia LAZY los datos de la
  colección pueden obtenerse posteriormente, cuando se accede a ella por
  primera vez. Puede especificar UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  EAGER si los elementos de la colección son actualizables; de lo
  contrario, LAZY.

#### Método setLocalizedNullifyingFilterTag

El método **setLocalizedNullifyingFilterTag** de la meta‑colección se
utiliza para establecer la descripción del filtro de anulación de la
colección que se almacena en el archivo de recursos por defecto. En caso
de que el archivo de recursos para el idioma seleccionado por el usuario
no esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedNullifyingFilterTag** debe ejecutarse en el
método **settleFilters** de la meta‑entidad y tiene una sola firma, la
cual se describe a continuación.

setLocalizedNullifyingFilterTag(Locale locale, String tag)

Establece la descripción del filtro de anulación de la colección. Sus
parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  anulación.

#### Método setLocalizedRenderingFilterTag

El método **setLocalizedRenderingFilterTag** de la meta‑colección se
utiliza para establecer la descripción del filtro de presentación de la
colección que se almacena en el archivo de recursos por defecto. En caso
de que el archivo de recursos para el idioma seleccionado por el usuario
no esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedRenderingFilterTag** debe ejecutarse en el
método **settleFilters** de la meta‑entidad y tiene una sola firma, la
cual se describe a continuación.

setLocalizedRenderingFilterTag(Locale locale, String tag)

Establece la descripción del filtro de presentación de la colección. Sus
parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  presentación.

#### Método setNullifyingFilter

El método **setNullifyingFilter** de la meta‑colección se utiliza para
establecer el filtro de anulación de la colección en las vistas
(páginas) de registro de la entidad. En las instancias de la entidad que
cumplen con los criterios del filtro, la colección será anulada.

El método **setNullifyingFilter** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setNullifyingFilter(BooleanExpression filter)

Establece el filtro anulación de la colección. Su único parámetro es:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](meta-programacion-operaciones#definición-de-expresiones) de
  este mismo documento.

#### Método setNullifyingFilterTag

El método **setNullifyingFilterTag** de la meta‑colección se utiliza
para establecer la descripción del filtro de anulación de la colección
que se almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setNullifyingFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setNullifyingFilterTag(Locale locale, String tag)

Establece la descripción del filtro de anulación de la colección. Su
único parámetro es:

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  anulación.

#### Método setOrphanRemoval

El método **setOrphanRemoval** de la meta‑colección se utiliza para
establecer si se aplica la operación de eliminación a las entidades que
se han eliminado de la relación y si se conecta en cascada la operación
de eliminación a esas entidades. El valor predeterminado del atributo es
`true` si los elementos de la colección son actualizables; de lo
contrario, `false`.

El método **setOrphanRemoval** debe ejecutarse en el método
**settleCollections** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setOrphanRemoval(boolean remove)

Establece si se aplica la operación de eliminación a las entidades que
se han eliminado de la relación y si se conecta en cascada la operación
de eliminación a esas entidades. Su único parámetro es:

- **remove**: `true` si se aplica la operación de eliminación; de lo
  contrario, `false`.

#### Método setPropertyAccess

El método **setPropertyAccess** de la meta‑colección se utiliza para
establecer el tipo de control de acceso de la colección.

El método **setPropertyAccess** debe ejecutarse en el método
**settleCollections** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setPropertyAccess(PropertyAccess access)

Establece el tipo de control de acceso de la colección. Su único
parámetro es:

- **access**: tipo de control de acceso de la colección. Especifique uno
  de los elementos de la enumeración **PropertyAccess**. Especifique
  RESTRICTED_WRITING o RESTRICTED_READING para acceso restringido de
  escritura o lectura, respectivamente. Alternativamente, especifique
  UNSPECIFIED para acceso no restringido.

#### Método setRenderingFilter

El método **setRenderingFilter** de la meta‑colección se utiliza para
establecer el filtro de presentación de la colección en las vistas
(páginas) de consulta y/o registro de la entidad. En las instancias de
la entidad que no cumplen con los criterios del filtro, la colección
será invisible.

El método **setRenderingFilter** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene varias firmas, las cuales
se describen a continuación.

setRenderingFilter(BooleanExpression filter)

Establece el filtro presentación de la colección. Su único parámetro es:

- **filter**: expresión booleana que se utiliza como filtro para lectura
  y escritura. Para más información sobre la definición de expresiones
  en la meta‑entidad, vea la sección [Definición de
  expresiones](meta-programacion-operaciones#definición-de-expresiones) de este mismo documento.

setRenderingFilter(BooleanExpression filter, boolean readOnly)

Establece el filtro presentación de la colección. Sus parámetros son:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](meta-programacion-operaciones#definición-de-expresiones) de
  este mismo documento.

- **readOnly**: true, si el filtro solo aplica para lectura; false, si
  también aplica para escritura (al agregar o editar).

#### Método setRenderingFilterTag

El método **setRenderingFilterTag** de la meta‑colección se utiliza para
establecer la descripción del filtro de presentación de la colección que
se almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setRenderingFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setRenderingFilterTag(Locale locale, String tag)

Establece la descripción del filtro de presentación de la colección. Su
único parámetro es:

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  presentación.

#### Método setUpdateField

El método **setUpdateField** de la meta‑colección se utiliza para
establecer si la colección es, o no, requerida por la operación update
de las vistas (páginas) de registro. Este atributo solo se utiliza si el
valor especificado, o determinado, para el atributo cascade de la
colección es ALL o incluye MERGE. El valor predeterminado del atributo
es `true` si el atributo cascade de la colección incluye MERGE; en caso
contrario es `false`.

El método **setUpdateField** debe ejecutarse en el método
**settleCollections** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setUpdateField(boolean update)

Establece si la colección es, o no, requerida por la operación update de
las vistas (páginas) de registro. Su único parámetro es:

- **update**: `true` si la colección es requerida por la operación
  update de las vistas (páginas) de registro; de lo contrario, `false`.

### Definición de agregaciones de colecciones

Para cada colección se pueden definir las siguientes agregaciones:

- Cuenta de los elementos de la colección.

- Cuenta de los valores no nulos de alguna propiedad de los elementos de
  la colección.

- Suma de los valores no nulos de alguna propiedad de los elementos de
  la colección.

- Promedio de los valores no nulos de alguna propiedad de los elementos
  de la colección.

Para cada agregación se debe definir su valor mínimo y/o máximo
permitido. Salvo para la cuenta de elementos de la colección, también se
debe definir la propiedad cuyos valores se cuentan, suman o promedian.

#### Cuenta de los elementos de la colección

Para definir la cuenta de los elementos de la colección se utiliza
alguna de las siguientes firmas del método **addCount** de la
meta‑colección:

``` java
addCount(int minimum)
addCount(int minimum, int maximum)
addCount(NumericExpression minimum)
addCount(NumericExpression minimum, NumericExpression maximum)
addCount(int minimum, NumericExpression maximum)
addCount(NumericExpression minimum, int maximum)
```

El método **addCount** debe ejecutarse en el método
**settleCollections** de la meta‑entidad. Los parámetros minimum y
maximum definen el valor mínimo y máximo permitido, respectivamente.

#### Cuenta de los valores no nulos de alguna propiedad de los elementos de la colección

Para definir la cuenta de los valores no nulos de alguna propiedad de
los elementos de la colección se utiliza alguna de las siguientes firmas
del método **addCount** de la meta‑colección:

``` java
addCount(String fieldName, int minimum)
addCount(String fieldName, int minimum, int maximum)
addCount(String fieldName, NumericExpression minimum)
addCount(String fieldName, NumericExpression minimum, NumericExpression maximum)
addCount(String fieldName, int minimum, NumericExpression maximum)
addCount(String fieldName, NumericExpression minimum, int maximum)
```

El método **addCount** debe ejecutarse en el método
**settleCollections** de la meta‑entidad. El parámetro **fieldName**
define la propiedad cuyos valores se cuentan. Los parámetros minimum y
maximum definen el valor mínimo y máximo permitido, respectivamente.

#### Suma de los valores no nulos de alguna propiedad de los elementos de la colección

Para definir la suma de los valores no nulos de alguna propiedad de los
elementos de la colección se utiliza alguna de las siguientes firmas del
método **addSum** de la meta‑colección:

``` java
addSum(String fieldName, int minimum)
addSum(String fieldName, int minimum, int maximum)
addSum(String fieldName, NumericExpression minimum)
addSum(String fieldName, NumericExpression minimum, NumericExpression maximum)
addSum(String fieldName, int minimum, NumericExpression maximum)
addSum(String fieldName, NumericExpression minimum, int maximum)
```

El método **addSum** debe ejecutarse en el método **settleCollections**
de la meta‑entidad. El parámetro **fieldName** define la propiedad cuyos
valores se suman. Los parámetros minimum y maximum definen el valor
mínimo y máximo permitido, respectivamente.

#### Promedio de los valores no nulos de alguna propiedad de los elementos de la colección

Para definir el promedio de los valores no nulos de alguna propiedad de
los elementos de la colección se utiliza alguna de las siguientes firmas
del método **addAverage** de la meta‑colección:

``` java
addAverage(String fieldName, int minimum)
addAverage(String fieldName, int minimum, int maximum)
addAverage(String fieldName, NumericExpression minimum)
addAverage(String fieldName, NumericExpression minimum, NumericExpression maximum)
addAverage(String fieldName, int minimum, NumericExpression maximum)
addAverage(String fieldName, NumericExpression minimum, int maximum)
```

El método **addAverage** debe ejecutarse en el método
**settleCollections** de la meta‑entidad. El parámetro **fieldName**
define la propiedad cuyos valores se promedian. Los parámetros minimum y
maximum definen el valor mínimo y máximo permitido, respectivamente.

#### Método setLocalizedMaximumValueTag

El método **setLocalizedMaximumValueTag** de la meta‑agregación se
utiliza para establecer la descripción del valor máximo de la agregación
que se almacena en el archivo de recursos de configuración regional. En
caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedMaximumValueTag** debe ejecutarse en el método
**settleCollections** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedMaximumValueTag(Locale locale, String tag)

Establece la descripción del valor máximo de la agregación. Sus
parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el valor
  máximo de la agregación.

#### Método setLocalizedMinimumValueTag

El método **setLocalizedMinimumValueTag** de la meta‑agregación se
utiliza para establecer la descripción del valor mínimo de la agregación
que se almacena en el archivo de recursos de configuración regional. En
caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedMinimumValueTag** debe ejecutarse en el método
**settleCollections** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedMinimumValueTag(Locale locale, String tag)

Establece la descripción del valor mínimo de la agregación. Sus
parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el valor
  mínimo de la agregación.

#### Método setMaximumValueTag

El método **setMaximumValueTag** de la meta‑agregación se utiliza para
establecer la descripción del valor máximo de la agregación que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setMaximumValueTag** debe ejecutarse en el método
**settleCollections** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setMaximumValueTag(String maximumValueTag)

Establece la descripción del valor máximo de la agregación. Su único
parámetro es:

- **maximumValueTag**: una o más oraciones que describen muy brevemente
  el valor máximo de la agregación.

#### Método setMinimumValueTag

El método **setMinimumValueTag** de la meta‑agregación se utiliza para
establecer la descripción del valor mínimo de la agregación que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setMinimumValueTag** debe ejecutarse en el método
**settleCollections** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setMinimumValueTag(String minimumValueTag)

Establece la descripción del valor mínimo de la agregación. Su único
parámetro es:

- **minimumValueTag**: una o más oraciones que describen muy brevemente
  el valor mínimo de la agregación.

## Definición de grupos de propiedades

> Se pueden definir dos tipos distintos de grupos de propiedades:

- Grupos de escritura, para generar un formulario de entrada de datos
  *paso‑a‑paso* (step-by-step data-entry form) en las vistas (páginas)
  de registro detallado de la entidad.

- Grupos de lectura, para generar pestañas (tabs) en las vistas
  (páginas) de consulta y/o registro detallado de la entidad.

> Cada uno de los grupos de propiedades de la entidad se debe definir
> como un campo de la meta‑entidad. A los campos de la meta‑entidad que
> definen grupos de propiedades se les conoce como **meta‑grupos**.

Para definir meta‑grupos de escritura se utiliza la clase **Step** o una
clase Java que extienda, directa o indirectamente, la clase **Step**.
Para definir meta‑grupos de lectura se utiliza la clase **Tab** o una
clase Java que extienda, directa o indirectamente, la clase **Tab**.

Todo meta‑grupo se debe definir sin modificador de acceso (access
modifier), con el modificador public o con el modificador protected.

Los grupos de propiedades pueden contener una o más meta‑propiedades y/o
meta‑colecciones de la meta‑entidad.

Continuando con el ejemplo de la meta‑entidad Persona, a continuación,
se ilustra la definición de meta‑grupos de lectura.

``` java
public class Persona extends PersistentEntityBase {

    constructores

    propiedades

    Tab tab1, tab2;

    @Override
    protected void settleTabs() {
        super.settleTabs();
        tab1.setDefaultLabel("datos básicos");
        tab1.newTabField(cedula, nombre, fechaNacimiento, fechaDefuncion,
            sexo, limiteCredito);
        tab2.setDefaultLabel("información de contacto");
        tab2.setDefaultShortLabel("contacto");
        tab2.newTabField(telefono, direccion, estado, pais);
    }

}
```

La definición de atributos y de las propiedades que integran el grupo se
explica en las siguientes secciones:

- [Definición de atributos de grupos de
  escritura](#definición-de-atributos-de-grupos-de-escritura)

- [Definición de propiedades de grupos de
  escritura](#definición-de-propiedades-de-grupos-de-escritura)

- [Definición de atributos de grupos de
  lectura](#definición-de-atributos-de-grupos-de-lectura)

- [Definición de propiedades de grupos de
  lectura](#definición-de-propiedades-de-grupos-de-lectura)

- [Definición de grupos de lectura a partir de grupos de
  escritura](#definición-de-grupos-de-lectura-a-partir-de-grupos-de-escritura)

### Definición de atributos de grupos de escritura

Los atributos de un grupo de escritura se establecen incluyendo el
*setter* correspondiente en el método apropiado de la meta‑entidad, tal
como se describe a continuación.

#### Método setDefaultDescription

El método **setDefaultDescription** del meta‑grupo se utiliza para
establecer la descripción del grupo que se almacena en el archivo de
recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultDescription** debe ejecutarse en el método
**settleSteps** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultDescription(String defaultDescription)

Establece la descripción del grupo. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen el grupo.

#### Método setDefaultShortDescription

El método **setDefaultShortDescription** del meta‑grupo se utiliza para
establecer la descripción corta del grupo que se almacena en el archivo
de recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultShortDescription** debe ejecutarse en el método
**settleSteps** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultShortDescription(String defaultDescription)

Establece la descripción corta del grupo. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen brevemente
  el grupo.

#### Método setDefaultLabel

El método **setDefaultLabel** del meta‑grupo se utiliza para establecer
la etiqueta del grupo que se almacena en el archivo de recursos por
defecto. En caso de que el archivo de recursos para el idioma
seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setDefaultLabel** debe ejecutarse en el método
**settleSteps** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultLabel(String defaultLabel)

Establece la etiqueta del grupo. Su único parámetro es:

- **defaultLabel**: sustantivo singular que se usa como etiqueta del
  grupo.

#### Método setDefaultShortLabel

El método **setDefaultShortLabel** del meta‑grupo se utiliza para
establecer la etiqueta corta del grupo que se almacena en el archivo de
recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setDefaultShortLabel** debe ejecutarse en el método
**settleSteps** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultShortLabel(String defaultLabel)

Establece la etiqueta corta del grupo. Su único parámetro es:

- **defaultLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta del grupo.

#### Método setDefaultTooltip

El método **setDefaultTooltip** del meta‑grupo se utiliza para
establecer la descripción emergente (tooltip) del grupo que se almacena
en el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setDefaultTooltip** debe ejecutarse en el método
**settleSteps** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultTooltip(String defaultTooltip)

Establece la descripción emergente del grupo. Su único parámetro es:

- **defaultTooltip**: una o más oraciones que describen muy brevemente
  el grupo.

#### Método setLocalizedDescription

El método **setLocalizedDescription** del meta‑grupo se utiliza para
establecer la descripción del grupo que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setLocalizedDescription** debe ejecutarse en el método
**settleSteps** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedDescription(Locale locale, String localizedDescription)

Establece la descripción del grupo. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen el grupo.

#### Método setLocalizedShortDescription

El método **setLocalizedShortDescription** del meta‑grupo se utiliza
para establecer la descripción corta del grupo que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedShortDescription** debe ejecutarse en el método
**settleSteps** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedShortDescription(Locale locale, String localizedDescription)

Establece la descripción corta del grupo. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen brevemente
  el grupo.

#### Método setLocalizedLabel

El método **setLocalizedLabel** del meta‑grupo se utiliza para
establecer la etiqueta del grupo que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setLocalizedLabel** debe ejecutarse en el método
**settleSteps** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedLabel(Locale locale, String localizedLabel)

Establece la etiqueta del grupo. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular que se usa como etiqueta del
  grupo.

#### Método setLocalizedShortLabel

El método **setLocalizedShortLabel** del meta‑grupo se utiliza para
establecer la etiqueta corta del grupo que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setLocalizedShortLabel** debe ejecutarse en el método
**settleSteps** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedShortLabel(Locale locale, String localizedLabel)

Establece la etiqueta corta del grupo. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta del grupo.

#### Método setLocalizedTooltip

El método **setLocalizedTooltip** del meta‑grupo se utiliza para
establecer la descripción emergente (tooltip) del grupo que se almacena
en el archivo de recursos de configuración regional. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedTooltip** debe ejecutarse en el método
**settleSteps** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedTooltip(Locale locale, String localizedTooltip)

Establece la descripción emergente del grupo. Sus parámetros son:

- **locale**: configuración regional.

- **localizedTooltip**: una o más oraciones que describen muy brevemente
  el grupo.

#### Método setSequenceNumber

El método **setSequenceNumber** se utiliza para establecer el número de
secuencia o posición relativa del paso (step) correspondiente al grupo
de propiedades, en el formulario de entrada de datos *paso-a-paso* de
las vistas (páginas) de registro detallado de la entidad. El valor
predeterminado del atributo es 0. Si todos los grupos tienen el mismo
número de secuencia (0 o cualquier otro), entonces las vistas muestran
los pasos en el orden en el que los meta‑grupos están definidos en la
meta‑entidad.

El método **setSequenceNumber** debe ejecutarse en el método
**settleSteps** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setSequenceNumber(int sequenceNumber)

Establece el número de secuencia o posición relativa en la que se
muestra el paso correspondiente al grupo. Su único parámetro es:

- **sequenceNumber**: número de secuencia o posición relativa en la que
  se muestra el paso. Su valor debe ser un número entero entre 0 y
  1.000.000. Especificar un valor menor que 0 equivale a especificar 0.
  Especificar un valor mayor que 1.000.000 equivale a especificar
  1.000.000.

### Definición de propiedades de grupos de escritura

Las propiedades que integran un grupo de escritura se establecen
mediante el método **newStepField**, tal como se describe a
continuación.

#### Método newStepField

El método **newStepField** del meta‑grupo se utiliza para agregar
propiedades al grupo. Los grupos pueden estar integrados por una o más
propiedades. Una misma propiedad no puede estar en más de un grupo.

El método **newStepField** debe ejecutarse en el método **settleSteps**
de la meta‑entidad y tiene varias firmas, las cuales se describen a
continuación.

newStepField(EntityCollection collection)

Agrega una colección al grupo. Su único parámetro es:

- **collection**: una colección de la entidad.

newStepField(Property... property)

Agrega una o más propiedades al grupo. Su único parámetro es:

- **property**: una o más propiedades (separadas por una coma) de la
  entidad.

### Definición de atributos de grupos de lectura

Los atributos de un grupo de lectura se establecen incluyendo el
*setter* correspondiente en el método apropiado de la meta‑entidad, tal
como se describe a continuación.

#### Método setDefaultDescription

El método **setDefaultDescription** del meta‑grupo se utiliza para
establecer la descripción del grupo que se almacena en el archivo de
recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultDescription** debe ejecutarse en el método
**settleTabs** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultDescription(String defaultDescription)

Establece la descripción del grupo. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen el grupo.

#### Método setDefaultShortDescription

El método **setDefaultShortDescription** del meta‑grupo se utiliza para
establecer la descripción corta del grupo que se almacena en el archivo
de recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultShortDescription** debe ejecutarse en el método
**settleTabs** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultShortDescription(String defaultDescription)

Establece la descripción corta del grupo. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen brevemente
  el grupo.

#### Método setDefaultLabel

El método **setDefaultLabel** del meta‑grupo se utiliza para establecer
la etiqueta del grupo que se almacena en el archivo de recursos por
defecto. En caso de que el archivo de recursos para el idioma
seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setDefaultLabel** debe ejecutarse en el método
**settleTabs** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultLabel(String defaultLabel)

Establece la etiqueta del grupo. Su único parámetro es:

- **defaultLabel**: sustantivo singular que se usa como etiqueta del
  grupo.

#### Método setDefaultShortLabel

El método **setDefaultShortLabel** del meta‑grupo se utiliza para
establecer la etiqueta corta del grupo que se almacena en el archivo de
recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setDefaultShortLabel** debe ejecutarse en el método
**settleTabs** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultShortLabel(String defaultLabel)

Establece la etiqueta corta del grupo. Su único parámetro es:

- **defaultLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta del grupo.

#### Método setDefaultTooltip

El método **setDefaultTooltip** del meta‑grupo se utiliza para
establecer la descripción emergente (tooltip) del grupo que se almacena
en el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setDefaultTooltip** debe ejecutarse en el método
**settleTabs** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultTooltip(String defaultTooltip)

Establece la descripción emergente del grupo. Su único parámetro es:

- **defaultTooltip**: una o más oraciones que describen muy brevemente
  el grupo.

#### Método setLocalizedDescription

El método **setLocalizedDescription** del meta‑grupo se utiliza para
establecer la descripción del grupo que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setLocalizedDescription** debe ejecutarse en el método
**settleTabs** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedDescription(Locale locale, String localizedDescription)

Establece la descripción del grupo. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen el grupo.

#### Método setLocalizedShortDescription

El método **setLocalizedShortDescription** del meta‑grupo se utiliza
para establecer la descripción corta del grupo que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedShortDescription** debe ejecutarse en el método
**settleTabs** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedShortDescription(Locale locale, String localizedDescription)

Establece la descripción corta del grupo. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen brevemente
  el grupo.

#### Método setLocalizedLabel

El método **setLocalizedLabel** del meta‑grupo se utiliza para
establecer la etiqueta del grupo que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setLocalizedLabel** debe ejecutarse en el método
**settleTabs** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedLabel(Locale locale, String localizedLabel)

Establece la etiqueta del grupo. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular que se usa como etiqueta del
  grupo.

#### Método setLocalizedShortLabel

El método **setLocalizedShortLabel** del meta‑grupo se utiliza para
establecer la etiqueta corta del grupo que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setLocalizedShortLabel** debe ejecutarse en el método
**settleTabs** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedShortLabel(Locale locale, String localizedLabel)

Establece la etiqueta corta del grupo. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta del grupo.

#### Método setLocalizedTooltip

El método **setLocalizedTooltip** del meta‑grupo se utiliza para
establecer la descripción emergente (tooltip) del grupo que se almacena
en el archivo de recursos de configuración regional. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedTooltip** debe ejecutarse en el método
**settleTabs** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedTooltip(Locale locale, String localizedTooltip)

Establece la descripción emergente del grupo. Sus parámetros son:

- **locale**: configuración regional.

- **localizedTooltip**: una o más oraciones que describen muy brevemente
  el grupo.

#### Método setRenderingFilter

El método **setRenderingFilter** del meta‑grupo se utiliza para
establecer el filtro de presentación del grupo en las vistas (páginas)
de consulta y/o registro de la entidad. En las instancias de la entidad
que no cumplen con los criterios del filtro, el grupo será invisible.

El método **setRenderingFilter** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setRenderingFilter(BooleanExpression filter)

Establece el filtro presentación del grupo. Su único parámetro es:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](meta-programacion-operaciones#definición-de-expresiones) de
  este mismo documento.

#### Método setSequenceNumber

El método **setSequenceNumber** se utiliza para establecer el número de
secuencia o posición relativa en la que se muestra la pestaña (tab)
correspondiente al grupo de propiedades, en las vistas (páginas) de
consulta y/o registro detallado de la entidad. El valor predeterminado
del atributo es 0. Si todos los grupos tienen el mismo número de
secuencia (0 o cualquier otro), entonces las vistas muestran las
pestañas en el orden en el que los meta‑grupos están definidos en la
meta‑entidad.

El método **setSequenceNumber** debe ejecutarse en el método
**settleTabs** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setSequenceNumber(int sequenceNumber)

Establece el número de secuencia o posición relativa en la que se
muestra la pestaña correspondiente al grupo. Su único parámetro es:

- **sequenceNumber**: número de secuencia o posición relativa en la que
  se muestra la pestaña. Su valor debe ser un número entero entre 0 y
  1.000.000. Especificar un valor menor que 0 equivale a especificar 0.
  Especificar un valor mayor que 1.000.000 equivale a especificar
  1.000.000.

### Definición de propiedades de grupos de lectura

Las propiedades que integran un grupo de lectura se establecen mediante
el método **newTabField**, tal como se describe a continuación.

#### Método newTabField

El método **newTabField** del meta‑grupo se utiliza para agregar
propiedades al grupo. Los grupos pueden estar integrados por una o más
propiedades. Una misma propiedad puede estar en más de un grupo.

El método **newTabField** debe ejecutarse en el método **settleTabs** de
la meta‑entidad y tiene varias firmas, las cuales se describen a
continuación.

newTabField(EntityCollection collection)

Agrega una colección al grupo. Su único parámetro es:

- **collection**: una colección de la entidad.

newTabField(Property... property)

Agrega una o más propiedades al grupo. Su único parámetro es:

- **property**: una o más propiedades (separadas por una coma) de la
  entidad.

### Definición de grupos de lectura a partir de grupos de escritura

La definición de atributos y de las propiedades que integran un grupo de
lectura se puede hacer a partir de la definición de un grupo de
escritura, utilizando el método **copy** del meta‑grupo de lectura, el
cual se describe a continuación.

#### Método copy

El método **copy** del meta‑grupo de lectura se utiliza para copiar los
atributos de un meta‑grupo de escritura.

El método **copy** debe ejecutarse en el método **settleTabs** de la
meta‑entidad y tiene dos firmas, las cuales se describen a continuación.

copy(Step step)

Produce una copia profunda de un meta‑grupo de escritura. Las copias
profundas duplican tanto como sea posible, incluyendo la lista de
propiedades del meta‑grupo. Su único parámetro es:

- **step**: meta‑grupo de escritura a copiar.

copy(Step step, boolean deep)

Produce una copia de un meta‑grupo de escritura. La copia puede ser
profunda o superficial, según el valor del parámetro deep. Sus
parámetros son:

- **step**: meta‑grupo de escritura a copiar.

- deep: `true` para una copia profunda, `false` para una copia
  superficial. Las copias profundas duplican tanto como sea posible,
  incluyendo la lista de propiedades del meta‑grupo. Las copias
  superficiales duplican lo menos posible, excluyendo la lista de
  propiedades del meta‑grupo.

## Definición de vistas

> Cada una de las vistas de la entidad se debe definir como un campo de
> la meta‑entidad. A los campos de la meta‑entidad que definen vistas se
> les conoce como **meta‑vistas**.

Para definir meta‑vistas se utiliza la clase **View** o una clase Java
que extienda, directa o indirectamente, la clase **View**.

> Las meta‑vistas se utilizan en la definición de operaciones de negocio
> para generar archivos e informes, tal como se explica en las
> anotaciones [ExportOperationClass](meta-programacion-operaciones#anotación-exportoperationclass) y
> [ReportOperationClass](meta-programacion-operaciones#anotación-reportoperationclass),
> respectivamente.

Toda meta‑vista se debe definir sin modificador de acceso (access
modifier), con el modificador public o con el modificador protected.

Continuando con el ejemplo de la meta‑entidad Persona, a continuación,
se ilustra la definición de meta‑vistas.

``` java
public class Persona extends PersistentEntityBase {

    constructores

    propiedades

    View v1;

    @Override
    protected void settleViews() {
        super.settleViews();
        v1.newControlField(pais.codigo, SortOption.ASC);
        v1.newHeadingField(pais.nombre, pais.codigo);
        v1.newControlField(estado.codigo, SortOption.ASC);
        v1.newHeadingField(estado.nombre, estado.codigo);
        v1.newDetailField(cedula, SortOption.ASC);
        v1.newDetailField(nombre);
        v1.newDetailField(fechaNacimiento);
        v1.newDetailField(limiteCredito,
            ViewFieldAggregation.AVERAGE_DEVIATION_MINIMUM_MAXIMUM);
    }
}
```

La definición de atributos y de los campos que integran la vista se
explica en las siguientes secciones:

1.  [Definición de atributos de
    vistas](#definición-de-atributos-de-vistas)

2.  [Definición de campos de vistas](#definición-de-campos-de-vistas)

3.  [Definición de atributos de campos de
    vistas](#definición-de-atributos-de-campos-de-vistas)

### Definición de atributos de vistas

Los atributos de una vista se establecen incluyendo el *setter*
correspondiente en el método apropiado de la meta‑entidad, tal como se
describe a continuación.

#### Método setDefaultDescription

El método **setDefaultDescription** de la meta‑vista se utiliza para
establecer la descripción de la vista que se almacena en el archivo de
recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultDescription** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultDescription(String defaultDescription)

Establece la descripción de la vista. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen la vista.

#### Método setDefaultShortDescription

El método **setDefaultShortDescription** de la meta‑vista se utiliza
para establecer la descripción corta de la vista que se almacena en el
archivo de recursos por defecto. En caso de que el archivo de recursos
para el idioma seleccionado por el usuario no esté disponible, la
interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setDefaultShortDescription** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultShortDescription(String defaultDescription)

Establece la descripción corta de la vista. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen brevemente
  la vista.

#### Método setDefaultLabel

El método **setDefaultLabel** de la meta‑vista se utiliza para
establecer la etiqueta de la vista que se almacena en el archivo de
recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setDefaultLabel** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultLabel(String defaultLabel)

Establece la etiqueta de la vista. Su único parámetro es:

- **defaultLabel**: sustantivo singular que se usa como etiqueta de la
  vista.

#### Método setDefaultShortLabel

El método **setDefaultShortLabel** de la meta‑vista se utiliza para
establecer la etiqueta corta de la vista que se almacena en el archivo
de recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setDefaultShortLabel** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultShortLabel(String defaultLabel)

Establece la etiqueta corta de la vista. Su único parámetro es:

- **defaultLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta de la vista.

#### Método setDefaultTooltip

El método **setDefaultTooltip** de la meta‑vista se utiliza para
establecer la descripción emergente (tooltip) de la vista que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setDefaultTooltip** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultTooltip(String defaultTooltip)

Establece la descripción emergente de la vista. Su único parámetro es:

- **defaultTooltip**: una o más oraciones que describen muy brevemente
  la vista.

#### Método setLocalizedDescription

El método **setLocalizedDescription** de la meta‑vista se utiliza para
establecer la descripción de la vista que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setLocalizedDescription** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedDescription(Locale locale, String localizedDescription)

Establece la descripción de la vista. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen la vista.

#### Método setLocalizedShortDescription

El método **setLocalizedShortDescription** de la meta‑vista se utiliza
para establecer la descripción corta de la vista que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedShortDescription** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedShortDescription(Locale locale, String localizedDescription)

Establece la descripción corta de la vista. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen brevemente
  la vista.

#### Método setLocalizedLabel

El método **setLocalizedLabel** de la meta‑vista se utiliza para
establecer la etiqueta de la vista que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setLocalizedLabel** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedLabel(Locale locale, String localizedLabel)

Establece la etiqueta de la vista. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular que se usa como etiqueta de la
  vista.

#### Método setLocalizedShortLabel

El método **setLocalizedShortLabel** de la meta‑vista se utiliza para
establecer la etiqueta corta de la vista que se almacena en el archivo
de recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setLocalizedShortLabel** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedShortLabel(Locale locale, String localizedLabel)

Establece la etiqueta corta de la vista. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta de la vista.

#### Método setLocalizedTooltip

El método **setLocalizedTooltip** de la meta‑vista se utiliza para
establecer la descripción emergente (tooltip) de la vista que se
almacena en el archivo de recursos de configuración regional. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedTooltip** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedTooltip(Locale locale, String localizedTooltip)

Establece la descripción emergente de la vista. Sus parámetros son:

- **locale**: configuración regional.

- **localizedTooltip**: una o más oraciones que describen muy brevemente
  la vista.

#### Método setPageFormatClass

El método **setPageFormatClass** de la meta‑vista se utiliza para
especificar la clase que define el formato de página de los informes
generados para la vista. El formato de página define el tamaño del
papel, la orientación (horizontal o vertical) y los márgenes del
informe. La clase debe ser una extensión de
`adalid.core.page.format.AbstractPageFormat`, no puede ser una clase
abstracta, y su constructor predeterminado (sin argumentos) debe
ejecutar el constructor protegido de `AbstractPageFormat` que da valor a
todos los campos requeridos del formato. Por ejemplo:

``` java
public class DefaultPageFormat extends AbstractPageFormat {
    public DefaultPageFormat() {
        super("EDP", 1008, 774, 24, 24, 24, 24);
    }
}
```

El valor predeterminado del atributo es
`adalid.core.page.format.DefaultPageFormat.class`. Este es un formato de
página personalizado, para papel tamaño EDP americano (Eastern Daily
Press), con orientación horizontal. Además de la clase
`DefaultPageFormat`, el paquete `adalid.core.page.format` también
contiene clases para los formatos de uso más común:

- `Con` orientación horizontal

  - `LandscapeA4`: papel tamaño A4.

  - `LandscapeB5`: papel tamaño B5.

  - `LandscapeLegal`: papel tamaño Legal.

  - `LandscapeLetter`: papel tamaño Carta.

  - `Ledger`: papel tamaño Doble Carta.

- Con orientación vertical

  - `PortraitA4`: papel tamaño A4.

  - `PortraitB5`: papel tamaño B5.

  - `PortraitLegal`: papel tamaño Legal.

  - `PortraitLetter`: papel tamaño Carta.

  - `Tabloid`: papel tamaño Doble Carta.

El método **setPageFormatClass** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setPageFormatClass(Class\<? extends PageFormat\> pageFormatClass)

Establece la clase que define el formato de página de los informes
generados para la vista. Su único parámetro es:

- **pageFormatClass**: clase que define el formato de página.

#### Método setShareable

El método **setShareable** de la meta‑vista se utiliza para especificar
si la vista se puede compartir, o no. Las vistas compartibles se definen
como vistas públicas en la aplicación generada, de modo que todos los
usuarios autorizados a hacer consultas sobre la entidad puedan
utilizarla. De manera predeterminada, todas las vistas del modelo son
compartibles. Este método se puede utilizar para dejar de compartir
algunas de ellas.

El método **setShareable** debe ejecutarse en el método **settleViews**
de la meta‑entidad y tiene una sola firma, la cual se describe a
continuación.

setShareable(boolean shareable)

Establece si la vista se puede compartir, o no. Su único parámetro es:

- **shareable**: `true`, si la vista se puede compartir; de lo contrario
  `false`.

### Definición de campos de vistas

Los campos que integran una vista se establecen mediante los métodos que
se describen a continuación.

#### Método newControlField

El método **newControlField** de la meta‑vista se utiliza para agregar
campos de control a la vista. Los campos de control definen los grupos
de agregación de la vista. Las vistas pueden o no tener campos de
control.

El método **newControlField** retorna el campo de la vista (objeto de la
clase **ViewField**) correspondiente a una propiedad. Los atributos de
los meta‑campos se establecen mediante los métodos descritos en la
sección [Definición de atributos de campos de
vistas](#definición-de-atributos-de-campos-de-vistas).

El método **newControlField** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene varias firmas, las cuales se
describen a continuación.

ViewField newControlField(Property column)

Agrega un campo de control a la vista. Su único parámetro es:

- **column**: una de las propiedades de la entidad; el orden será
  ascendente.

ViewField newControlField(Property column, SortOption sort)

Agrega un campo de control a la vista. Sus parámetros son:

- **column**: una de las propiedades de la entidad.

- **sort** {ASC, DESC}: especifica el orden del campo en la vista. Su
  valor es uno de los elementos de la enumeración **SortOption**.
  Seleccione ASC o DESC para establecer el orden como ascendente o
  descendente, respectivamente.

#### Método newHeadingField

Inicialmente, los encabezados de los grupos de agregación de los
informes generados a partir de la vista tienen un solo campo; este es el
campo de control que se utilizó para definir el grupo. El método
**newHeadingField** de la meta‑vista se utiliza para agregar campos a
los encabezados de los grupos de agregación.

El método **newHeadingField** retorna el campo de la vista (objeto de la
clase **ViewField**) correspondiente a una propiedad. Los atributos de
los meta‑campos se establecen mediante los métodos descritos en la
sección [Definición de atributos de campos de
vistas](#definición-de-atributos-de-campos-de-vistas).

El método **newHeadingField** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

ViewField newHeadingField(Property column, Property group)

Agrega un campo a un encabezado de grupo de la vista. Sus parámetros
son:

- **column**: una de las propiedades de la entidad.

- **group**: propiedad que se utilizó para definir el campo de control
  del grupo al que se desea agregar la propiedad.

#### Método newDetailField

El método **newDetailField** de la meta‑vista se utiliza para agregar
campos de detalle a la vista. Las vistas pueden o no tener campos de
detalle.

El método **newDetailField** retorna el campo de la vista (objeto de la
clase **ViewField**) correspondiente a una propiedad. Los atributos de
los meta‑campos se establecen mediante los métodos descritos en la
sección [Definición de atributos de campos de
vistas](#definición-de-atributos-de-campos-de-vistas).

El método **newDetailField** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene varias firmas, las cuales se
describen a continuación.

ViewField newDetailField(Property column)

Agrega un campo de detalle a la vista. Su único parámetro es:

- **column**: una de las propiedades de la entidad.

ViewField newDetailField(Property column, SortOption sort)

Agrega un campo de detalle a la vista. Sus parámetros son:

- **column**: una de las propiedades de la entidad.

- **sort** {ASC, DESC}: especifica el orden del campo en la vista. Su
  valor es uno de los elementos de la enumeración **SortOption**.
  Seleccione ASC o DESC para establecer el orden como ascendente o
  descendente, respectivamente.

ViewField newDetailField(Property column, ViewFieldAggregation
aggregation)

Agrega un campo de detalle a la vista. Sus parámetros son:

- **column**: una de las propiedades de la entidad.

- **aggregation**: especifica las funciones de agregación del campo en
  la vista. Su valor es uno de los elementos de la enumeración
  **ViewFieldAggregation**. Estos son:

| **Elemento** | **Funciones de agregación** |
|:---|:---|
| COUNT | Cuenta |
| MINIMUM | Mínimo |
| MAXIMUM | Máximo |
| SUM | Suma |
| AVERAGE | Promedio |
| DEVIATION | Desviación Estándar |
| COUNT_MINIMUM_MAXIMUM | Cuenta, Mínimo, Máximo |
| MINIMUM_MAXIMUM | Mínimo, Máximo |
| SUM_COUNT_AVERAGE | Suma, Cuenta, Promedio |
| SUM_COUNT_AVERAGE_DEVIATION_MINIMUM_MAXIMUM | Suma, Cuenta, Promedio, Desviación Estándar, Mínimo, Máximo |
| AVERAGE_DEVIATION | Promedio, Desviación Estándar |
| AVERAGE_DEVIATION_MINIMUM_MAXIMUM | Promedio, Desviación Estándar, Mínimo, Máximo |

ViewField newDetailField(Property column, ViewFieldAggregation
aggregation, SortOption sort)

Agrega un campo de detalle a la vista. Sus parámetros son:

- **column**: una de las propiedades de la entidad.

- **aggregation**: especifica las funciones de agregación del campo en
  la vista. Su valor es uno de los elementos de la enumeración
  **ViewFieldAggregation**, indicados en la firma anterior.

- **sort** {ASC, DESC}: especifica el orden del campo en la vista. Su
  valor es uno de los elementos de la enumeración **SortOption**.
  Seleccione ASC o DESC para establecer el orden como ascendente o
  descendente, respectivamente.

### Definición de atributos de campos de vistas

Los métodos **newControlField**, **newHeadingField** y
**newDetailField** de la meta‑vista definen los campos que integran la
vista y retornan el campo de la vista (objeto de la clase **ViewField**)
correspondiente a una propiedad. Los atributos de un campo de una vista
se establecen incluyendo el *setter* correspondiente en el método
apropiado de la meta‑entidad, tal como se describe a continuación.

#### Método setDefaultDescription

El método **setDefaultDescription** del meta‑campo se utiliza para
establecer la descripción del campo que se almacena en el archivo de
recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultDescription** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultDescription(String defaultDescription)

Establece la descripción del campo. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen el campo.

#### Método setDefaultShortDescription

El método **setDefaultShortDescription** del meta‑campo se utiliza para
establecer la descripción corta del campo que se almacena en el archivo
de recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultShortDescription** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultShortDescription(String defaultDescription)

Establece la descripción corta del campo. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen brevemente
  el campo.

#### Método setDefaultLabel

El método **setDefaultLabel** del meta‑campo se utiliza para establecer
la etiqueta del campo que se almacena en el archivo de recursos por
defecto. En caso de que el archivo de recursos para el idioma
seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setDefaultLabel** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultLabel(String defaultLabel)

Establece la etiqueta del campo. Su único parámetro es:

- **defaultLabel**: sustantivo singular que se usa como etiqueta del
  campo.

#### Método setDefaultShortLabel

El método **setDefaultShortLabel** del meta‑campo se utiliza para
establecer la etiqueta corta del campo que se almacena en el archivo de
recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setDefaultShortLabel** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultShortLabel(String defaultLabel)

Establece la etiqueta corta del campo. Su único parámetro es:

- **defaultLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta del campo.

#### Método setDefaultTooltip

El método **setDefaultTooltip** del meta‑campo se utiliza para
establecer la descripción emergente (tooltip) del campo que se almacena
en el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setDefaultTooltip** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultTooltip(String defaultTooltip)

Establece la descripción emergente del campo. Su único parámetro es:

- **defaultTooltip**: una o más oraciones que describen muy brevemente
  el campo.

#### Método setLocalizedDescription

El método **setLocalizedDescription** del meta‑campo se utiliza para
establecer la descripción del campo que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setLocalizedDescription** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedDescription(Locale locale, String localizedDescription)

Establece la descripción del campo. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen el campo.

#### Método setLocalizedShortDescription

El método **setLocalizedShortDescription** del meta‑campo se utiliza
para establecer la descripción corta del campo que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedShortDescription** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedShortDescription(Locale locale, String localizedDescription)

Establece la descripción corta del campo. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen brevemente
  el campo.

#### Método setLocalizedLabel

El método **setLocalizedLabel** del meta‑campo se utiliza para
establecer la etiqueta del campo que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setLocalizedLabel** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedLabel(Locale locale, String localizedLabel)

Establece la etiqueta del campo. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular que se usa como etiqueta del
  campo.

#### Método setLocalizedShortLabel

El método **setLocalizedShortLabel** del meta‑campo se utiliza para
establecer la etiqueta corta del campo que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setLocalizedShortLabel** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedShortLabel(Locale locale, String localizedLabel)

Establece la etiqueta corta del campo. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta del campo.

#### Método setLocalizedTooltip

El método **setLocalizedTooltip** del meta‑campo se utiliza para
establecer la descripción emergente (tooltip) del campo que se almacena
en el archivo de recursos de configuración regional. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedTooltip** debe ejecutarse en el método
**settleViews** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedTooltip(Locale locale, String localizedTooltip)

Establece la descripción emergente del campo. Sus parámetros son:

- **locale**: configuración regional.

- **localizedTooltip**: una o más oraciones que describen muy brevemente
  el campo.

#### Método setPixels

El método **setPixels** del meta‑campo se utiliza para establecer el
tamaño del campo en los informes, expresado en pixeles.

El método **setPixels** debe ejecutarse en el método **settleViews** de
la meta‑entidad y tiene una sola firma, la cual se describe a
continuación.

setPixels(Integer pixels)

Establece el tamaño del campo en los informes, expresado en pixeles. Su
único parámetro es:

- **pixels** \[0:960\]: número entero entre 0 y 960. Si el valor es 0
  entonces el campo no se muestra en los informes. Si el valor es nulo,
  menor que 0 o mayor que 960, entonces se utiliza el tamaño
  predeterminado.

##### Tamaño predeterminado de los campos en los informes

Si no se especifica el tamaño de algún campo, o si se especifica un
valor fuera del rango permitido por el método **setPixels**, el tamaño
del campo en el informe se determina en función la clase de la
correspondiente meta‑propiedad, como se ilustra en la siguiente tabla.

<table style="width:79%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 31%" />
<col style="width: 12%" />
<col style="width: 34%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase de la
meta‑propiedad</strong></th>
<th style="text-align: center;"><strong>Longitud</strong></th>
<th style="text-align: center;"><strong>Tamaño del campo en
pixeles</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">BinaryProperty</td>
<td>No aplica</td>
<td style="text-align: center;">0</td>
</tr>
<tr>
<td style="text-align: left;">BooleanProperty</td>
<td>No aplica</td>
<td style="text-align: center;">48</td>
</tr>
<tr>
<td style="text-align: left;">CharacterProperty</td>
<td style="text-align: center;">No aplica</td>
<td style="text-align: center;">48</td>
</tr>
<tr>
<td rowspan="6" style="text-align: left;">StringProperty</td>
<td style="text-align: center;">&lt;= 10</td>
<td style="text-align: center;">72</td>
</tr>
<tr>
<td style="text-align: center;">&lt;= 20</td>
<td style="text-align: center;">120</td>
</tr>
<tr>
<td style="text-align: center;">&lt;= 50</td>
<td style="text-align: center;">144</td>
</tr>
<tr>
<td style="text-align: center;">&lt;= 100</td>
<td style="text-align: center;">192</td>
</tr>
<tr>
<td style="text-align: center;">&gt; 100</td>
<td style="text-align: center;">240</td>
</tr>
<tr>
<td>Indefinida</td>
<td style="text-align: center;">384</td>
</tr>
<tr>
<td style="text-align: left;">BigDecimalProperty</td>
<td style="text-align: center;">No aplica</td>
<td style="text-align: center;">120</td>
</tr>
<tr>
<td style="text-align: left;">BigIntegerProperty</td>
<td style="text-align: center;">No aplica</td>
<td style="text-align: center;">120</td>
</tr>
<tr>
<td style="text-align: left;">ByteProperty</td>
<td style="text-align: center;">No aplica</td>
<td style="text-align: center;">72</td>
</tr>
<tr>
<td style="text-align: left;">DoubleProperty</td>
<td style="text-align: center;">No aplica</td>
<td style="text-align: center;">120</td>
</tr>
<tr>
<td style="text-align: left;">FloatProperty</td>
<td style="text-align: center;">No aplica</td>
<td style="text-align: center;">120</td>
</tr>
<tr>
<td style="text-align: left;">IntegerProperty</td>
<td style="text-align: center;">No aplica</td>
<td style="text-align: center;">72</td>
</tr>
<tr>
<td style="text-align: left;">LongProperty</td>
<td style="text-align: center;">No aplica</td>
<td style="text-align: center;">128</td>
</tr>
<tr>
<td style="text-align: left;">ShortProperty</td>
<td style="text-align: center;">No aplica</td>
<td style="text-align: center;">72</td>
</tr>
<tr>
<td style="text-align: left;">DateProperty</td>
<td style="text-align: center;">No aplica</td>
<td style="text-align: center;">72</td>
</tr>
<tr>
<td style="text-align: left;">TimeProperty</td>
<td style="text-align: center;">No aplica</td>
<td style="text-align: center;">72</td>
</tr>
<tr>
<td style="text-align: left;">TimestampProperty</td>
<td style="text-align: center;">No aplica</td>
<td style="text-align: center;">120</td>
</tr>
</tbody>
</table>

##### Casos especiales

El tamaño predeterminado de claves primarias de entidades que
representan enumeraciones es de 48 pixeles; y el de propiedades que son
referencia (a alguna entidad), están ocultas o son una contraseña (vea
los elementos **hidden** y **password** de la [Anotación
PropertyField](meta-programacion-entidades-parte-2#anotación-propertyfield)) es 0.

## Definición de claves de acceso

> Cada una de las claves de acceso de la entidad se debe definir como un
> campo de la meta‑entidad. A los campos de la meta‑entidad que definen
> las claves de acceso se les conoce como **meta‑claves**.

Para definir meta‑claves se utiliza la clase **Key** o una clase Java
que extienda, directa o indirectamente, la clase **Key**.

> Las meta‑claves generan índices en la base de datos para agilizar la
> búsqueda por las propiedades que la integran (las columnas indexadas).

Toda meta‑clave se debe definir sin modificador de acceso (access
modifier), con el modificador public o con el modificador protected.

Continuando con el ejemplo de la meta‑entidad Persona, a continuación,
se ilustra la definición de meta‑claves.

``` java
public class Persona extends PersistentEntityBase {

    constructores

    propiedades

    Key claveCedula, claveNombre, clavePaisEstado;

    @Override
    protected void settleKeys() {
        super.settleKeys();
        claveCedula.setUnique(true);
        claveCedula.newKeyField(cedula);
        claveNombre.setUnique(false);
        claveNombre.newKeyField(nombre, SortOption.ASC);
        clavePaisEstado.setUnique(false);
        clavePaisEstado.newKeyField(pais, estado);
    }

}
```

La definición de atributos y de las propiedades que integran la clave se
explica en las siguientes secciones:

4.  [Definición de atributos de claves de
    acceso](#definición-de-atributos-de-claves-de-acceso)

5.  [Definición de propiedades de claves de
    acceso](#definición-de-propiedades-de-claves-de-acceso)

### Definición de atributos de claves de acceso

Los atributos de una clave de acceso se establecen incluyendo el
*setter* correspondiente en el método apropiado de la meta‑entidad, tal
como se describe a continuación.

#### Método setDefaultDescription

El método **setDefaultDescription** de la meta‑clave se utiliza para
establecer la descripción de la clave que se almacena en el archivo de
recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultDescription** debe ejecutarse en el método
**settleKeys** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultDescription(String defaultDescription)

Establece la descripción de la clave. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen la clave.

#### Método setDefaultShortDescription

El método **setDefaultShortDescription** de la meta‑clave se utiliza
para establecer la descripción corta de la clave que se almacena en el
archivo de recursos por defecto. En caso de que el archivo de recursos
para el idioma seleccionado por el usuario no esté disponible, la
interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setDefaultShortDescription** debe ejecutarse en el método
**settleKeys** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultShortDescription(String defaultDescription)

Establece la descripción corta de la clave. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen brevemente
  la clave.

#### Método setLocalizedDescription

El método **setLocalizedDescription** de la meta‑clave se utiliza para
establecer la descripción de la clave que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setLocalizedDescription** debe ejecutarse en el método
**settleKeys** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedDescription(Locale locale, String localizedDescription)

Establece la descripción de la clave. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen la clave.

#### Método setLocalizedShortDescription

El método **setLocalizedShortDescription** de la meta‑clave se utiliza
para establecer la descripción corta de la clave que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedShortDescription** debe ejecutarse en el método
**settleKeys** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedShortDescription(Locale locale, String localizedDescription)

Establece la descripción corta de la clave. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen brevemente
  la clave.

#### Método setUnique

El método **setUnique** de la meta‑clave se utiliza para establecer la
unicidad de la clave. Las claves únicas no permiten valores duplicados
en las propiedades que las integran.

El método **setUnique** debe ejecutarse en el método **settleKeys** de
la meta‑entidad y tiene una sola firma, la cual se describe a
continuación.

setUnique(boolean unique)

Establece la unicidad de la clave. Su único parámetro es:

- **unique**: `true`, si la clave es única; de lo contrario `false`.

#### Método setNullsNotDistinct

El método **setNullsNotDistinct** de la meta‑clave se utiliza para
definir la forma en la que se deben manejar los valores nulos en
restricciones e índices únicos. Si el manejador de base de datos de su
aplicación es PostgreSQL, de manera predeterminada los valores nulos en
una columna única no se consideran iguales, lo que permite múltiples
valores nulos en la columna. A partir de la versión 15 de PostgreSQL,
**setNullsNotDistinct(true)** permite modificar esto, haciendo que el
índice trate los nulos como iguales. Un índice único de varias columnas
solo rechazará los casos en los que todas las columnas indexadas sean
iguales en varias filas.

El método **setNullsNotDistinct** debe ejecutarse en el método
**settleKeys** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setNullsNotDistinct(boolean nullsNotDistinct)

Establece la forma en la que se deben manejar los valores nulos en
restricciones e índices únicos. Su único parámetro es:

- **nullsNotDistinct**: `true`, si los valores nulos se deben tratar
  como iguales; de lo contrario `false`.

#### Método setDubiousKeyFieldsWarningEnabled

El método **setDubiousKeyFieldsWarningEnabled** de la meta‑clave se
utiliza para definir si se debe, o no, emitir un mensaje de advertencia
cuando la clave tiene campos considerados dudosos.

El método **setDubiousKeyFieldsWarningEnabled** debe ejecutarse en el
método **settleKeys** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDubiousKeyFieldsWarningEnabled(boolean enabled)

Establece si se debe, o no, emitir un mensaje de advertencia si existen
campos considerados dudosos. Su único parámetro es:

- enabled: `true`, si se debe emitir un mensaje de advertencia cuando la
  clave tiene campos considerados dudosos; de lo contrario `false`.

### Definición de propiedades de claves de acceso

Las propiedades que integran una clave de acceso se establecen mediante
el método **newKeyField**, tal como se describe a continuación.

#### Método newKeyField

El método **newKeyField** de la meta‑clave se utiliza para agregar
propiedades a la clave. Las claves pueden estar integradas por una o más
propiedades, y para cada propiedad se puede establecer el orden en el
índice correspondiente. La posición relativa de cada propiedad en el
índice está determinada por la secuencia en la que se agregan a la
clave.

El método **newKeyField** debe ejecutarse en el método **settleKeys** de
la meta‑entidad y tiene varias firmas, las cuales se describen a
continuación.

newKeyField(Property... property)

Agrega una o más propiedades a la clave. Su único parámetro es:

- **property**: una o más propiedades (separadas por una coma) de la
  entidad; el orden en el índice será ascendente.

newKeyField(Property property, SortOption sortOption)

Agrega una propiedad a la clave. Sus parámetros son:

- **property**: propiedad de la entidad.

- **sortOption** {ASC, DESC}: especifica el orden de la propiedad en el
  índice. Su valor es uno de los elementos de la enumeración
  **SortOption**. Seleccione ASC o DESC para establecer el orden como
  ascendente o descendente, respectivamente.

## Definición de instancias

> Normalmente solo las entidades que representan una enumeración tienen
> instancias definidas; más aún, <u>toda enumeración debe tener al menos
> una instancia</u>, ya que las instancias corresponden a los elementos
> de la enumeración.
>
> Cada una de las instancias de la entidad se debe definir como un campo
> de la meta‑entidad. A los campos de la meta‑entidad que definen las
> instancias se les conoce como **meta‑instancias**.

Para definir meta‑instancias se utiliza la clase **Instance** o una
clase Java que extienda, directa o indirectamente, la clase
**Instance**.

> Las meta‑instancias generan filas en la tabla de la base de datos que
> corresponde a la entidad.

Toda meta‑instancia se debe definir sin modificador de acceso (access
modifier), con el modificador public o con el modificador protected.

A continuación, se ilustra la definición de instancias, utilizando como
ejemplo una meta‑entidad de nombre Sexo.

``` java
public class Sexo extends PersistentEnumerationEntityBase {

    constructores

    @ColumnField(nullable = Kleenean.FALSE)
    @ForeignKey(onDelete = OnDeleteAction.NONE)
    @OneToOne(navigability = Navigability.BIDIRECTIONAL)
    public Sexo opuesto;

    public Instance MASCULINO;

    public Instance FEMENINO;

    @Override
    protected void settleInstances() {
        super.settleInstances();
        MASCULINO.newInstanceField(opuesto, FEMENINO);
        FEMENINO.newInstanceField(opuesto, MASCULINO);
    }

}
```

La definición de atributos y de los valores de las propiedades que
integran la instancia se explica en las siguientes secciones:

[Definición de atributos de
instancias](#definición-de-atributos-de-instancias)

[Definición de valores de propiedades de
instancias](#definición-de-valores-de-propiedades-de-instancias)

### Definición de atributos de instancias

Los atributos de una instancia se establecen incluyendo el *setter*
correspondiente en el método apropiado de la meta‑entidad, tal como se
describe a continuación.

#### Método setCustomTag

El método **setCustomTag** de la meta‑instancia se utiliza para
establecer la etiqueta personalizada de la instancia. La etiqueta
determina el color del fondo, el color del texto y el tipo de conversión
del texto que se utiliza al mostrar el valor de la instancia en las
vistas (páginas) de consulta y registro.

En esta versión, las vistas solo utilizan las etiquetas personalizadas
de instancias de entidades que representan una enumeración; y para que
las utilicen, <u>es necesario definir las etiquetas de todas las
instancias de la enumeración</u>.

El método **setCustomTag** debe ejecutarse en el método
**settleInstances** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setCustomTag(InstanceTag tag)

Establece la etiqueta personalizada de la instancia. Su único parámetro
es:

- **tag**: un objeto de la clase **InstanceTag**. Utilice cualquiera de
  las etiquetas predefinidas como campos estáticos de **InstanceTag** o
  construya su propia etiqueta con el método estático
  **InstanceTag.of**.

##### *Etiquetas predefinidas*

La clase **InstanceTag** contiene campos estáticos que definen etiquetas
personalizadas que pueden ser utilizadas por el método **setCustomTag**.
Por ejemplo:

``` java
public Instance RECIBIDO, PROCESADO, COBRADO, ENVIADO, CANCELADO;

@Override
protected void settleInstances() {
    super.settleInstances();
    RECIBIDO.setCustomTag(InstanceTag.PURPLISH);
    PROCESADO.setCustomTag(InstanceTag.BLUISH);
    COBRADO.setCustomTag(InstanceTag.GREENISH);
    ENVIADO.setCustomTag(InstanceTag.YELLOWISH);
    CANCELADO.setCustomTag(InstanceTag.REDISH);
}
```

La siguiente tabla muestra las etiquetas predefinidas como campos
estáticos de **InstanceTag**.

| **Campo** | **Descripción** |
|----|----|
| PLAIN_TEXT | Etiqueta sin colores y sin conversión de texto |
| COLORLESS | Etiqueta sin colores y todas las letras mayúsculas |
| BLUE | Etiqueta de color azul con letras blancas, todas mayúsculas |
| BLUISH | Etiqueta de colores azulados y todas las letras mayúsculas |
| GREEN | Etiqueta de color verde con letras blancas, todas mayúsculas |
| GREENISH | Etiqueta de colores verdosos y todas las letras mayúsculas |
| LIGHT_GREEN | Etiqueta de color verde claro con letras color carbón, todas mayúsculas |
| ORANGE | Etiqueta de color naranja con letras color carbón, todas mayúsculas |
| ORANGISH | Etiqueta de color anaranjado con letras color carbón, todas mayúsculas |
| SANDY_BEACH | Etiqueta de color arena con letras color carbón, todas mayúsculas |
| PURPLE | Etiqueta de color púrpura con letras blancas, todas mayúsculas |
| PURPLISH | Etiqueta de colores púrpura y todas las letras mayúsculas |
| RED | Etiqueta de color rojo con letras blancas, todas mayúsculas |
| REDISH | Etiqueta de colores rojizos y todas las letras mayúsculas |
| YELLOW | Etiqueta de color amarillo con letras color carbón, todas mayúsculas |
| YELLOWISH | Etiqueta de colores amarillentos y todas las letras mayúsculas |

Con excepción de PLAIN_TEXT, todas las etiquetas predefinidas convierten
el texto a letras mayúsculas. Si en algún caso desea utilizar una
etiqueta predefinida, con otro tipo de conversión, utilice el método
**copy** para obtener una copia de la etiqueta predefinida, y luego el
método **setLetterCase** de la copia para cambiar su tipo de conversión.
Por ejemplo:

``` java
RECIBIDO.setCustomTag(
    InstanceTag.PURPLISH.copy().setLetterCase(LetterCase.CAPITALIZED)
);
```

El único parámetro del método **setLetterCase** es un elemento de la
enumeración **LetterCase**. Especifique LOWER, UPPER o CAPITALIZED para
convertir todos los caracteres a minúsculas, todos a mayúsculas, o para
capitalizar (convertir el primer carácter de cada palabra a mayúscula y
el resto a minúsculas), respectivamente. Especifique UNSPECIFIED para no
ejecutar conversión alguna.

Análogamente, puede utilizar los métodos **setPillShaped**,
**setBackgroundColor** y **setTextColor** de la etiqueta copiada para
cambiar la forma, el color de fondo y el color del texto,
respectivamente. El único parámetro del método **setPillShaped** es un
valor lógico (*boolean*) que determina si la etiqueta tiene, o no,
esquinas redondeadas en forma de píldora. Los métodos
**setBackgroundColor** y **setTextColor** tienen como único parámetro un
objeto de la clase **Color** del paquete **java.awt**. Utilice
cualquiera de los colores predefinidos como campos estáticos de
**Color**, o construya otros colores utilizando sus métodos.

Los métodos **setLetterCase**, **setPillShaped**, **setBackgroundColor**
y **setTextColor** retornan la etiqueta modificada, para que puedan ser
ejecutados en una *serie lineal*. Por ejemplo:

RECIBIDO.setCustomTag(

InstanceTag.PURPLISH.copy()

.setLetterCase(LetterCase.CAPITALIZED)

.setPillShaped(true)

.setTextColor(Color.decode("#212529"))

);

La siguiente imagen muestra posibles combinaciones de letras y formas de
las etiquetas predefinidas.

![](./meta-programacion/media/image2.png)

Finalmente, dado que las etiquetas predefinidas son campos estáticos de
la clase **InstanceTag**, es muy sencillo modificar sus atributos
globalmente (para todas las enumeraciones del proyecto), utilizando el
método **setStaticAttributes** del proyecto maestro. Por ejemplo:

``` java
@Override
protected void setStaticAttributes() {
    super.setStaticAttributes();
    InstanceTag.BLUE.setPillShaped(true);
    InstanceTag.BLUISH.setPillShaped(true);
    InstanceTag.GREEN.setPillShaped(true);
    InstanceTag.GREENISH.setPillShaped(true);
    InstanceTag.LIGHT_GREEN
        .setBackgroundColor(Color.decode("#00FF00"))
        .setLetterCase(LetterCase.CAPITALIZED)
        .setPillShaped(true);
    InstanceTag.SANDY_BEACH.setPillShaped(true);
    InstanceTag.PURPLE.setPillShaped(true);
    InstanceTag.PURPLISH.setPillShaped(true);
    InstanceTag.RED.setPillShaped(true);
    InstanceTag.REDISH.setPillShaped(true);
    InstanceTag.YELLOW.setPillShaped(true);
    InstanceTag.YELLOWISH.setPillShaped(true);
}
```

##### *Método InstanceTag.of*

Para construir una etiqueta propia utilice el método estático
**InstanceTag.of**. El método tiene las siguientes firmas:

InstanceTag of(Color backgroundColor, Color textColor)

Construye una etiqueta con los colores especificados y letras
mayúsculas, sin forma de píldora. Por ejemplo:

``` java
RECIBIDO.setCustomTag(InstanceTag.of(Color.LIGHT_GRAY, Color.ORANGE));
```

InstanceTag of(Color backgroundColor, Color textColor, LetterCase lc)

Construye una etiqueta con los colores especificados y la conversión de
texto especificada, sin forma de píldora. Por ejemplo:

``` java
RECIBIDO.setCustomTag(
    InstanceTag.of(Color.LIGHT_GRAY, Color.ORANGE, LetterCase.LOWER)
);
```

InstanceTag of(Color backgroundColor, Color textColor, LetterCase lc,
boolean pillShaped)

Construye una etiqueta con los colores especificados, la conversión de
texto especificada, con o sin forma de píldora. Por ejemplo:

``` java
RECIBIDO.setCustomTag(
    InstanceTag.of(Color.LIGHT_GRAY, Color.ORANGE, LetterCase.LOWER, true)
);
```

#### Método setDefaultDescription

El método **setDefaultDescription** de la meta‑instancia se utiliza para
establecer la descripción de la instancia que se almacena en el archivo
de recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultDescription** debe ejecutarse en el método
**settleInstances** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultDescription(String defaultDescription)

Establece la descripción de la instancia. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen la
  instancia.

#### Método setDefaultShortDescription

El método **setDefaultShortDescription** de la meta‑instancia se utiliza
para establecer la descripción corta de la instancia que se almacena en
el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setDefaultShortDescription** debe ejecutarse en el método
**settleInstances** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultShortDescription(String defaultDescription)

Establece la descripción corta de la instancia. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen brevemente
  la instancia.

#### Método setLocalizedDescription

El método **setLocalizedDescription** de la meta‑instancia se utiliza
para establecer la descripción de la instancia que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedDescription** debe ejecutarse en el método
**settleInstances** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedDescription(Locale locale, String localizedDescription)

Establece la descripción de la instancia. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen la
  instancia.

#### Método setLocalizedShortDescription

El método **setLocalizedShortDescription** de la meta‑instancia se
utiliza para establecer la descripción corta de la instancia que se
almacena en el archivo de recursos de configuración regional. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedShortDescription** debe ejecutarse en el método
**settleInstances** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedShortDescription(Locale locale, String localizedDescription)

Establece la descripción corta de la instancia. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen brevemente
  la instancia.

### Definición de valores de propiedades de instancias

Los valores de las propiedades de cada instancia se establecen mediante
el método **newInstanceField**, tal como se describe a continuación.

Normalmente no es necesario especificar los valores de la clave primaria
y de la clave de negocio. Por omisión, a la clave primaria se le asigna
un número secuencial en el orden en el que se definen las instancias en
la entidad, comenzando a partir del número especificado en el elemento
**startWith** de la anotación [EntityClass](meta-programacion-entidades-parte-1#anotación-entityclass); y a
la clave de negocio se le asigna el nombre capitalizado (en minúsculas,
con la primera letra en mayúscula) de la meta‑instancia.

#### Método newInstanceField

El método **newInstanceField** de la meta‑instancia se utiliza para
especificar el valor de las propiedades de la instancia.

El método **newInstanceField** debe ejecutarse en el método
**settleInstances** de la meta‑entidad y tiene varias firmas, una para
cada clase de meta‑propiedad (y tipo de dato del parámetro **value**),
como se muestra en la siguiente tabla.

| **Clase de la meta‑propiedad** | **Tipo de dato del parámetro value (\<T\>)** |
|:---|:---|
| BooleanProperty | Boolean |
| CharacterProperty | Character |
| StringProperty | String |
| BigDecimalProperty | BigDecimal |
| BigIntegerProperty | BigInteger |
| ByteProperty | Byte |
| DoubleProperty | Double |
| FloatProperty | Float |
| IntegerProperty | Integer |
| LongProperty | Long |
| ShortProperty | Short |
| DateProperty | Date |
| TimeProperty | Time |
| TimestampProperty | Timestamp |
| Entity (meta‑entidad) | Instance |

newInstanceField(Property property, \<T\> value)

Establece el valor de la propiedad. Sus parámetros son:

- **property**: propiedad de la entidad.

- **value**: valor de la propiedad.

## Definición de expresiones

> Una expresión es una construcción compuesta de variables, operadores y
> llamadas a métodos, que se construye de acuerdo a la sintaxis del
> lenguaje Java y que, al evaluarla, produce un solo valor.
>
> Cada una de las expresiones de la entidad se puede definir como un
> campo de la meta‑entidad. A los campos de la meta‑entidad que definen
> expresiones se les conoce como **meta‑expresiones**.

Las meta‑expresiones se deben definir mediante una clase Java que
implemente, directa o indirectamente, la interfaz **Expression**.

> La expresión de la meta‑expresión, y el valor de sus atributos, se
> debe establecer en el método **settleExpressiones** de la
> meta‑entidad. No todas las expresiones deben ser definidas como
> meta‑expresiones; si la expresión solo es utilizada como parámetro de
> un método entonces no es necesario definirla como meta‑expresión.
>
> El tipo de dato de una expresión es el tipo de dato del valor que
> produce. En función del tipo de dato de la expresión que definen, las
> meta‑expresiones se dividen en dos grupos:

- **Primitivas**: si la expresión es de un tipo primitivo o elemental,
  es decir, Boolean, Character, String, BigDecimal, BigInteger, Byte,
  Double, Float, Integer, Long, Short, Date, Time o Timestamp.

- **Referencias**: si la expresión es una referencia a una entidad. Las
  meta‑expresiones de este grupo implementan la interfaz
  **EntityExpression**, la cual extiende la interfaz **Expression**.

A su vez, las meta‑expresiones primitivas se dividen en:

- **Booleanas**: si la expresión es de tipo Boolean. Las
  meta‑expresiones booleanas se deben definir mediante una clase Java
  que implemente, directa o indirectamente, la interfaz
  **BooleanExpression** (la cual extiende la interfaz **Expression**) o
  alguna de sus subinterfaces: Check, Segment o State.

- **Alfanuméricas**: si la expresión es de tipo Character o String. Las
  meta‑expresiones alfanuméricas se deben definir mediante una clase
  Java que implemente, directa o indirectamente, la interfaz
  **CharacterExpression**, la cual extiende la interfaz **Expression**.

- **Numéricas**: si la expresión es de tipo BigDecimal, BigInteger,
  Byte, Double, Float, Integer, Long o Short. Las meta‑expresiones
  numéricas se deben definir mediante una clase Java que implemente,
  directa o indirectamente, la interfaz **NumericExpression**, la cual
  extiende la interfaz **Expression**.

- **Temporales**: si la expresión es de tipo Date, Time o Timestamp. Las
  meta‑expresiones temporales se deben definir mediante una clase Java
  que implemente, directa o indirectamente, la interfaz
  **TemporalExpression**, la cual extiende la interfaz **Expression**.

A las interfaces BooleanExpression, CharacterExpression,
NumericExpression, TemporalExpression y EntityExpression se les conoce
colectivamente como **interfaces de expresión por tipo**.

Toda meta‑expresión, primitiva o referencia, se debe definir sin
modificador de acceso (access modifier), con el modificador public o con
el modificador protected.

> Las meta‑expresiones proveen un mecanismo sofisticado para definir
> valores y reglas de negocio. Específicamente, las expresiones se
> utilizan en métodos para definir valores de propiedades, filtros y
> límites:

- Métodos para definir valores de propiedades:

  - [setCalculableValueExpression](meta-programacion-entidades-parte-2#método-setcalculablevalueexpression)

  - [setGraphicImageNameExpression](meta-programacion-entidades-parte-2#método-setgraphicimagenameexpression)

  - [setGraphicImageFontAwesomeClassNameExpression](meta-programacion-entidades-parte-2#método-setgraphicimagefontawesomeclassnameexpression)

  - [setDefaultValue](meta-programacion-operaciones#método-setdefaultvalue)

  - [setInitialValue](meta-programacion-operaciones#método-setinitialvalue)

  - [setMaxValue](meta-programacion-operaciones#método-setmaxvalue)

  - [setMinValue](meta-programacion-operaciones#método-setminvalue)

- Métodos para definir valores de parámetros:

  - [setCurrentValue](meta-programacion-operaciones#método-setcurrentvalue)

  - [setDefaultValue](#método-setdefaultvalue-1)

  - [setInitialValue](#método-setinitialvalue-1)

  - [setMaxValue](#método-setmaxvalue-1)

  - [setMinValue](#método-setminvalue-1)

- Métodos para definir filtros de operaciones:

  - [setSelectFilter](meta-programacion-entidades-parte-1#método-setselectfilter)

  - [setUpdateFilter](meta-programacion-entidades-parte-1#método-setupdatefilter)

  - [setDeleteFilter](meta-programacion-entidades-parte-1#método-setdeletefilter)

  - [setInsertFilter](meta-programacion-entidades-parte-1#método-setinsertfilter)

  - [setMasterDetailFilter](meta-programacion-entidades-parte-1#método-setmasterdetailfilter)

- Métodos para definir filtros de propiedades:

  - [setModifyingFilter](meta-programacion-operaciones#método-setmodifyingfilter)

  - [setNullifyingFilter](meta-programacion-operaciones#método-setnullifyingfilter)

  - [setRenderingFilter](meta-programacion-operaciones#método-setrenderingfilter)

  - [setRequiringFilter](meta-programacion-operaciones#método-setrequiringfilter)

  - [setSearchQueryFilter](meta-programacion-operaciones#método-setsearchqueryfilter)

  - [setSearchValueFilterFromSearchQueryFilter](meta-programacion-operaciones#método-setsearchvaluefilterfromsearchqueryfilter)

  - [addSearchValueFilterProperty](meta-programacion-operaciones#método-addsearchvaluefilterproperty)

- Métodos para definir filtros de parámetros:

  - [setModifyingFilter](#método-setmodifyingfilter-1)

  - [setNullifyingFilter](#método-setnullifyingfilter-2)

  - [setRenderingFilter](#método-setrenderingfilter-3)

  - [setRequiringFilter](#método-setrequiringfilter-1)

  - [setSearchQueryFilter](#método-setsearchqueryfilter-1)

  - [setSearchValueFilterFromSearchQueryFilter](#método-setsearchvaluefilterfromsearchqueryfilter-1)

  - [addSearchValueFilterProperty](meta-programacion-operaciones#método-addsearchvaluefilterproperty)

- Métodos para definir filtros de grupos de propiedades:

  - [setRenderingFilter](#método-setrenderingfilter-2)

Además, las meta‑expresiones booleanas se utilizan para definir
restricciones, segmentos y estados de la entidad. Las restricciones son
expresiones que deben ser verdaderas en todas las instancias de la
entidad; por lo tanto, usualmente se utilizan para generar validaciones
en las vistas (páginas) de registro y en la base de datos. Los segmentos
son expresiones que son verdaderas sólo en algunos casos; por lo tanto,
usualmente se utilizan como parámetro de métodos para definir filtros y
como productos intermedios en la construcción de expresiones complejas.
Los estados son un tipo especial de segmentos, el tipo que le permite
definir transiciones, que son caminos válidos entre dos estados; luego,
al definir las operaciones de la entidad, se pueden especificar las
transiciones realizadas por cada operación, y así se define una máquina
de estados. Para definir restricciones se utilizan clases que
implementen la interfaz Check; para definir segmentos, clases que
implementen la interfaz Segment; y para definir estados, clases que
implementen la interfaz State.

Continuando con el ejemplo de la meta‑entidad Persona, a continuación,
se ilustra la definición de meta‑expresiones.

``` java
public class Persona extends PersistentEntityBase {

    constructores

    propiedades

    Check ck1, ck2, ck3;

    Segment varones, hembras;

    State soltero, casado, viudo;

    @Override
    protected void settleProperties() {
        super.settleProperties();
        limiteCredito.setDefaultValue(conyuge.isNull().then(10000).otherwise(15000));
        limiteCredito.setMaxValue(conyuge.isNull().then(200000).otherwise(300000));
    }

    @Override
    protected void settleExpressions() {
        super.settleExpressions();
        ck1 = fechaNacimiento.isLessOrEqualTo(SpecialTemporalValue.CURRENT_DATE);
        ck1.setDefaultErrorMessage("la fecha de nacimiento es una fecha futura");
        ck2 = fechaDefuncion.isNullOrLessOrEqualTo(SpecialTemporalValue.CURRENT_DATE);
        ck2.setDefaultErrorMessage("la fecha de defunción es una fecha futura");
        ck3 = fechaDefuncion.isNullOrGreaterOrEqualTo(fechaNacimiento);
        ck3.setDefaultErrorMessage("la fecha de defunción es menor que "
            + "la fecha de nacimiento");
        varones = sexo.isEqualTo(sexo.MASCULINO);
        varones.setDefaultErrorMessage("la persona no es de sexo masculino");
        hembras = sexo.isEqualTo(sexo.FEMENINO);
        hembras.setDefaultErrorMessage("la persona no es de sexo femenino");
        soltero = conyuge.isNull();
        soltero.setDefaultErrorMessage("la persona no está soltera");
        casado = conyuge.isNotNull();
        casado.setDefaultErrorMessage("la persona no está casada");
        viudo = casado.and(conyuge.fechaDefuncion.isNotNull());
        viudo.setDefaultErrorMessage("la persona no está viuda");
    }

}
```

### Construcción de expresiones

La construcción de expresiones comienza invariablemente por la ejecución
de un método de una meta‑propiedad que produce una expresión; en caso de
ser necesario, continúa con la ejecución de un método de la expresión
obtenida, lo que produce una expresión más compleja; esto último se
repite hasta construir la expresión completa.

En el ejemplo anterior, se establece el valor por omisión y el límite
máximo de la meta‑propiedad **limiteCredito** de tipo
**BigDecimalProperty**, utilizando expresiones en las siguientes
instrucciones:

``` java
limiteCredito.setDefaultValue(conyuge.isNull().then(10000).otherwise(15000));
limiteCredito.setMaxValue(conyuge.isNull().then(200000).otherwise(300000));
```

En ambas, primero se ejecuta el método **isNull** de la meta‑propiedad
**conyuge**, el cual produce una expresión de tipo
**BooleanExpression**; luego se ejecuta el método then de esa
**BooleanExpression**, el cual produce una primera expresión de tipo
**NumericExpression**; finalmente, se ejecuta el método otherwise de esa
primera **NumericExpression**, el cual produce una segunda expresión de
tipo **NumericExpression**, que se pasa como parámetro a los métodos
**setDefaultValue** y **setMaxValue** de la meta‑propiedad
**limiteCredito**.

Para facilitar la construcción de expresiones, las clases que se
utilizan para definir meta‑entidades y meta‑propiedades implementan una
de las interfaces de expresión por tipo, como se muestra en la siguiente
tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase</strong></th>
<th style="text-align: left;"><strong>Interfaz de expresión por
tipo</strong></th>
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
<td style="text-align: left;">Entity (meta‑entidad)</td>
<td style="text-align: left;">EntityExpression</td>
</tr>
</tbody>
</table>

Además de las clases que se utilizan para definir meta‑entidades y
meta‑propiedades, existen otras clases que implementan las interfaces de
expresión por tipo; las más relevantes se muestran en la siguiente
tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Interfaz</strong></th>
<th style="text-align: left;"><strong>Clase</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">BooleanExpression</td>
<td><p>BooleanComparisonX</p>
<p>BooleanConditionalX</p>
<p>BooleanOrderedPairX</p>
<p>BooleanScalarX</p></td>
</tr>
<tr>
<td style="text-align: left;">CharacterExpression</td>
<td><p>CharacterConditionalX</p>
<p>CharacterOrderedPairX</p>
<p>CharacterScalarX</p></td>
</tr>
<tr>
<td style="text-align: left;">NumericExpression</td>
<td><p>NumericConditionalX</p>
<p>NumericOrderedPairX</p>
<p>NumericScalarX</p></td>
</tr>
<tr>
<td style="text-align: left;">TemporalExpression</td>
<td><p>TemporalConditionalX</p>
<p>TemporalOrderedPairX</p>
<p>TemporalScalarX</p></td>
</tr>
<tr>
<td style="text-align: left;">EntityExpression</td>
<td><p>EntityConditionalX</p>
<p>EntityOrderedPairX</p></td>
</tr>
</tbody>
</table>

Si en lugar de agruparlas por la clase de valor que producen lo hacemos
por sus características funcionales, las expresiones se dividen en:

- **Expresiones de Comparación** (clases que implementan la interfaz
  **ComparisonX**)

- **Expresiones Condicionales** (clases que implementan la interfaz
  **ConditionalX**)

- **Expresiones Escalares** (clases que implementan la interfaz
  **ScalarX**)

- **Expresiones de Pares Ordenados** (clases que implementan la interfaz
  **OrderedPairX**)

La siguiente tabla muestra las clases de expresiones agrupadas por sus
características funcionales.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Interfaz</strong></th>
<th style="text-align: left;"><strong>Clase</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">ComaparisonX</td>
<td>BooleanComparisonX</td>
</tr>
<tr>
<td style="text-align: left;">ConditionalX</td>
<td><p>BooleanConditionalX</p>
<p>CharacterConditionalX</p>
<p>NumericConditionalX</p>
<p>TemporalConditionalX</p>
<p>EntityConditionalX</p></td>
</tr>
<tr>
<td style="text-align: left;">OrderedPairX</td>
<td><p>BooleanOrderedPairX</p>
<p>CharacterOrderedPairX</p>
<p>NumericOrderedPairX</p>
<p>TemporalOrderedPairX</p>
<p>EntityOrderedPairX</p></td>
</tr>
<tr>
<td style="text-align: left;">ScalarX</td>
<td><p>BooleanScalarX</p>
<p>CharacterScalarX</p>
<p>NumericScalarX</p>
<p>TemporalScalarX</p></td>
</tr>
</tbody>
</table>

#### Expresiones de Comparación

Las expresiones de comparación son expresiones booleanas (implementan la
interfaz BooleanExpression) que se utilizan para definir operaciones de
comparación, es decir, operaciones que comparan dos valores, mediante un
operador de comparación, y producen un valor booleano `true`, si la
comparación se cumple, o un valor booleano `false`, si la comparación no
se cumple. Salvo en el caso de los operadores que contemplan el valor
nulo, estas operaciones producen un valor nulo si alguno de los
operandos es nulo. Los operadores de comparación varían en función del
tipo de dato de los valores comparados y, por lo tanto, las interfaces
de expresión por tipo tienen diferentes métodos para producir
expresiones de comparación. La enumeración **ComparisonOp** tiene un
elemento por cada operador de comparación; los operadores utilizados por
expresiones de comparación son:

- **IS_NULL**: compara el operando contra el valor nulo; la comparación
  se cumple si son iguales. Este operador funciona con un solo operando,
  ya que el segundo es siempre el valor nulo. Este es el operador
  utilizado por las expresiones producidas por los métodos **isNull** de
  las clases que implementan las interfaces de expresión por tipo.

- **IS_NOT_NULL**: compara el operando contra el valor nulo; la
  comparación se cumple si no son iguales. Este operador funciona con un
  solo operando, ya que el segundo es siempre el valor nulo. Este es el
  operador utilizado por las expresiones producidas por los métodos
  **isNotNull** de las clases que implementan las interfaces de
  expresión por tipo.

- **IS_TRUE**: compara el operando contra el valor booleano `true`; la
  comparación se cumple si son iguales. Este operador funciona con un
  solo operando, ya que el segundo es siempre el valor booleano `true`.
  Este es el operador utilizado por las expresiones producidas por los
  métodos **isTrue** de las clases que implementan la interfaz
  BooleanExpression.

- **IS_FALSE**: compara el operando contra el valor booleano `false`; la
  comparación se cumple si son iguales. Este operador funciona con un
  solo operando, ya que el segundo es siempre el valor booleano `false`.
  Este es el operador utilizado por las expresiones producidas por los
  métodos **isFalse** de las clases que implementan la interfaz
  BooleanExpression.

- **IS_NULL_OR_TRUE**: compara el operando contra el valor booleano
  `true`; la comparación se cumple si son iguales o si el primer valor
  es nulo. Este operador funciona con un solo operando, ya que el
  segundo es siempre el valor booleano `true`. Este es el operador
  utilizado por las expresiones producidas por los métodos
  **isNullOrTrue** de las clases que implementan la interfaz
  BooleanExpression.

- **IS_NULL_OR_FALSE**: compara el operando contra el valor booleano
  `false`; la comparación se cumple si son iguales o si el primer valor
  es nulo. Este operador funciona con un solo operando, ya que el
  segundo es siempre el valor booleano `false`. Este es el operador
  utilizado por las expresiones producidas por los métodos
  **isNullOrFalse** de las clases que implementan la interfaz
  BooleanExpression.

- **EQ**: compara los dos operandos; la comparación se cumple si son
  iguales. Este es el operador utilizado por las expresiones producidas
  por los métodos **isEqualTo** de las clases que implementan las
  interfaces de expresión por tipo.

- **NEQ**: compara los dos operandos; la comparación se cumple si no son
  iguales. Este es el operador utilizado por las expresiones producidas
  por los métodos **isNotEqualTo** de las clases que implementan las
  interfaces de expresión por tipo.

- **GT**: compara los dos operandos; la comparación se cumple si el
  primer valor es mayor que el segundo. Este es el operador utilizado
  por las expresiones producidas por los métodos **isGreaterThan** de
  las clases que implementan las interfaces CharacterExpression,
  NumericExpression y TemporalExpression.

- **GTEQ**: compara los dos operandos; la comparación se cumple si el
  primer valor es mayor o igual al segundo. Este es el operador
  utilizado por las expresiones producidas por los métodos
  **isGreaterOrEqualTo** de las clases que implementan las interfaces
  CharacterExpression, NumericExpression y TemporalExpression.

- **LT**: compara los dos operandos; la comparación se cumple si el
  primer valor es menor que el segundo. Este es el operador utilizado
  por las expresiones producidas por los métodos **isLessThan** de las
  clases que implementan las interfaces CharacterExpression,
  NumericExpression y TemporalExpression.

- **LTEQ**: compara los dos operandos; la comparación se cumple si el
  primer valor es menor o igual al segundo. Este es el operador
  utilizado por las expresiones producidas por los métodos
  **isLessOrEqualTo** de las clases que implementan las interfaces
  CharacterExpression, NumericExpression y TemporalExpression.

- **IS_NULL_OR_EQ**: compara los dos operandos; la comparación se cumple
  si son iguales o si el primer valor es nulo. Este es el operador
  utilizado por las expresiones producidas por los métodos
  **isNullOrEqualTo** de las clases que implementan las interfaces de
  expresión por tipo.

- **IS_NULL_OR_NEQ**: compara los dos operandos; la comparación se
  cumple si no son iguales o si el primer valor es nulo. Este es el
  operador utilizado por las expresiones producidas por los métodos
  **isNullOrNotEqualTo** de las clases que implementan las interfaces de
  expresión por tipo.

- **IS_NULL_OR_GT**: compara los dos operandos; la comparación se cumple
  si el primer valor es mayor que el segundo, o si el primer valor es
  nulo. Este es el operador utilizado por las expresiones producidas por
  los métodos **isNullOrGreaterThan** de las clases que implementan las
  interfaces CharacterExpression, NumericExpression y
  TemporalExpression.

- **IS_NULL_OR_GTEQ**: compara los dos operandos; la comparación se
  cumple si el primer valor es mayor o igual al segundo, o si el primer
  valor es nulo. Este es el operador utilizado por las expresiones
  producidas por los métodos **isNullOrGreaterOrEqualTo** de las clases
  que implementan las interfaces CharacterExpression, NumericExpression
  y TemporalExpression.

- **IS_NULL_OR_LT**: compara los dos operandos; la comparación se cumple
  si el primer valor es menor que el segundo, o si el primer valor es
  nulo. Este es el operador utilizado por las expresiones producidas por
  los métodos **isNullOrLessThan** de las clases que implementan las
  interfaces CharacterExpression, NumericExpression y
  TemporalExpression.

- **IS_NULL_OR_LTEQ**: compara los dos operandos; la comparación se
  cumple si el primer valor es menor o igual al segundo, o si el primer
  valor es nulo. Este es el operador utilizado por las expresiones
  producidas por los métodos **isNullOrLessOrEqualTo** de las clases que
  implementan las interfaces CharacterExpression, NumericExpression y
  TemporalExpression.

- **EXISTS**: evalúa el resultado del query nativo que recibe como
  argumento (operando X). La evaluación resulta en verdadero si el
  resultado de X es verdadero. Este es el operador utilizado por los
  segmentos de selección producidos por los métodos **exists** de las
  meta‑entidades.

- **NOT_EXISTS**: evalúa el resultado del query nativo que recibe como
  argumento (operando X). La evaluación resulta en verdadero si el
  resultado de X es falso. Este es el operador utilizado por los
  segmentos de selección producidos por los métodos **notExists** de las
  meta‑entidades.

- **IS_IN**: compara la expresión correspondiente al primer argumento
  (operando X) con el conjunto de expresiones que recibe como segundo
  argumento (operando Y). La comparación resulta en verdadero si X es
  igual a algún elemento de Y. Este es el operador utilizado por las
  expresiones producidas por los métodos **isIn** de las clases que
  implementan las interfaces EntityReference, CharacterExpression,
  NumericExpression y TemporalExpression.

- **IS_NOT_IN**: compara la expresión correspondiente al primer
  argumento (operando X) con el conjunto de expresiones que recibe como
  segundo argumento (operando Y). La comparación resulta en verdadero si
  X no es igual a algún elemento de Y. Este es el operador utilizado por
  las expresiones producidas por los métodos **isNotIn** de las clases
  que implementan las interfaces EntityReference, CharacterExpression,
  NumericExpression y TemporalExpression.

- **IS_BETWEEN**: compara la expresión correspondiente al primer
  argumento (operando X) con las otras dos expresiones que recibe como
  argumentos (operandos *mínimo* y *máximo*). La comparación resulta en
  verdadero si X es mayor o igual que *mínimo* y menor o igual que
  *máximo*. Este es el operador utilizado por las expresiones producidas
  por los métodos **isBetween** de las clases que implementan las
  interfaces CharacterExpression, NumericExpression y
  TemporalExpression.

- **IS_NOT_BETWEEN**: compara la expresión correspondiente al primer
  argumento (operando X) con las otras dos expresiones que recibe como
  argumentos (operandos *mínimo* y *máximo*). La comparación resulta en
  verdadero si X es menor que *mínimo* o mayor que *máximo*. Este es el
  operador utilizado por las expresiones producidas por los métodos
  **isNotBetween** de las clases que implementan las interfaces
  CharacterExpression, NumericExpression y TemporalExpression.

- **IS_NULL_OR_IN**: compara la expresión correspondiente al primer
  argumento (operando X) con el conjunto de expresiones que recibe como
  segundo argumento (operando Y). La comparación resulta en verdadero si
  X es nulo o si X es igual a algún elemento de Y. Este es el operador
  utilizado por las expresiones producidas por los métodos
  **isNullOrIn** de las clases que implementan las interfaces
  EntityReference, CharacterExpression, NumericExpression y
  TemporalExpression.

- **IS_NULL_OR_NOT_IN**: compara la expresión correspondiente al primer
  argumento (operando X) con el conjunto de expresiones que recibe como
  segundo argumento (operando Y). La comparación resulta en verdadero si
  X es nulo o si X no es igual a algún elemento de Y. Este es el
  operador utilizado por las expresiones producidas por los métodos
  **isNullOrNotIn** de las clases que implementan las interfaces
  EntityReference, CharacterExpression, NumericExpression y
  TemporalExpression.

- **IS_NULL_OR_BETWEEN**: compara la expresión correspondiente al primer
  argumento (operando X) con las otras dos expresiones que recibe como
  argumentos (operandos *mínimo* y *máximo*). La comparación resulta en
  verdadero si X es nulo o si X es mayor o igual que *mínimo* y menor o
  igual que *máximo*. Este es el operador utilizado por las expresiones
  producidas por los métodos **isNullOrBetween** de las clases que
  implementan las interfaces CharacterExpression, NumericExpression y
  TemporalExpression.

- **IS_NULL_OR_NOT_BETWEEN**: compara la expresión correspondiente al
  primer argumento (operando X) con las otras dos expresiones que recibe
  como argumentos (operandos *mínimo* y *máximo*). La comparación
  resulta en verdadero si X es nulo o si X es menor que *mínimo* o mayor
  que *máximo*. Este es el operador utilizado por las expresiones
  producidas por los métodos **isNullOrNotBetween** de las clases que
  implementan las interfaces CharacterExpression, NumericExpression y
  TemporalExpression.

- **STARTS_WITH**: compara los dos operandos; la comparación se cumple
  si el primer valor comienza con una secuencia de caracteres igual al
  segundo valor. La comparación hace diferencia entre mayúsculas y
  minúsculas (es case-sensitive). Este es el operador utilizado por las
  expresiones producidas por los métodos **startsWith** de las clases
  que implementan la interfaz CharacterExpression.

- **NOT_STARTS_WITH**: compara los dos operandos; la comparación se
  cumple si el primer valor no comienza con una secuencia de caracteres
  igual al segundo valor. La comparación hace diferencia entre
  mayúsculas y minúsculas (es case-sensitive). Este es el operador
  utilizado por las expresiones producidas por los métodos
  **notStartsWith** de las clases que implementan la interfaz
  CharacterExpression.

- **CONTAINS**: compara los dos operandos; la comparación se cumple si
  el primer valor contiene una secuencia de caracteres igual al segundo
  valor. La comparación hace diferencia entre mayúsculas y minúsculas
  (es case-sensitive). Este es el operador utilizado por las expresiones
  producidas por los métodos **contains** de las clases que implementan
  la interfaz CharacterExpression.

- **NOT_CONTAINS**: compara los dos operandos; la comparación se cumple
  si el primer valor no contiene una secuencia de caracteres igual al
  segundo valor. La comparación hace diferencia entre mayúsculas y
  minúsculas (es case-sensitive). Este es el operador utilizado por las
  expresiones producidas por los métodos **notContains** de las clases
  que implementan la interfaz CharacterExpression.

- **ENDS_WITH**: compara los dos operandos; la comparación se cumple si
  el primer valor termina con una secuencia de caracteres igual al
  segundo valor. La comparación hace diferencia entre mayúsculas y
  minúsculas (es case-sensitive). Este es el operador utilizado por las
  expresiones producidas por los métodos **endsWith** de las clases que
  implementan la interfaz CharacterExpression.

- **NOT_ENDS_WITH**: compara los dos operandos; la comparación se cumple
  si el primer valor no termina con una secuencia de caracteres igual al
  segundo valor. La comparación hace diferencia entre mayúsculas y
  minúsculas (es case-sensitive). Este es el operador utilizado por las
  expresiones producidas por los métodos **notEndsWith** de las clases
  que implementan la interfaz CharacterExpression.

- **IS_NULL_OR_STARTS_WITH**: compara los dos operandos; la comparación
  se cumple si el primer valor comienza con una secuencia de caracteres
  igual al segundo valor, o si el primer valor es nulo. La comparación
  hace diferencia entre mayúsculas y minúsculas (es case-sensitive).
  Este es el operador utilizado por las expresiones producidas por los
  métodos **isNullOrStartsWith** de las clases que implementan la
  interfaz CharacterExpression.

- **IS_NULL_OR_NOT_STARTS_WITH**: compara los dos operandos; la
  comparación se cumple si el primer valor no comienza con una secuencia
  de caracteres igual al segundo valor, o si el primer valor es nulo. La
  comparación hace diferencia entre mayúsculas y minúsculas (es
  case-sensitive). Este es el operador utilizado por las expresiones
  producidas por los métodos **isNullOrNotStartsWith** de las clases que
  implementan la interfaz CharacterExpression.

- **IS_NULL_OR_CONTAINS**: compara los dos operandos; la comparación se
  cumple si el primer valor contiene una secuencia de caracteres igual
  al segundo valor, o si el primer valor es nulo. La comparación hace
  diferencia entre mayúsculas y minúsculas (es case-sensitive). Este es
  el operador utilizado por las expresiones producidas por los métodos
  **isNullOrContains** de las clases que implementan la interfaz
  CharacterExpression.

- **IS_NULL_OR_NOT_CONTAINS**: compara los dos operandos; la comparación
  se cumple si el primer valor no contiene con una secuencia de
  caracteres igual al segundo valor, o si el primer valor es nulo. La
  comparación hace diferencia entre mayúsculas y minúsculas (es
  case-sensitive). Este es el operador utilizado por las expresiones
  producidas por los métodos **isNullOrNotContains** de las clases que
  implementan la interfaz CharacterExpression.

- **IS_NULL_OR_ENDS_WITH**: compara los dos operandos; la comparación se
  cumple si el primer valor termina con una secuencia de caracteres
  igual al segundo valor, o si el primer valor es nulo. La comparación
  hace diferencia entre mayúsculas y minúsculas (es case-sensitive).
  Este es el operador utilizado por las expresiones producidas por los
  métodos **isNullOrEndsWith** de las clases que implementan la interfaz
  CharacterExpression.

- **IS_NULL_OR_NOT_ENDS_WITH**: compara los dos operandos; la
  comparación se cumple si el primer valor no termina con una secuencia
  de caracteres igual al segundo valor, o si el primer valor es nulo. La
  comparación hace diferencia entre mayúsculas y minúsculas (es
  case-sensitive). Este es el operador utilizado por las expresiones
  producidas por los métodos **isNullOrNotEndsWith** de las clases que
  implementan la interfaz CharacterExpression.

#### Expresiones Condicionales

Las Expresiones Condicionales son expresiones que se utilizan para
definir operaciones condicionales, es decir, operaciones que, mediante
un operador condicional, evalúan una expresión booleana y producen uno
de dos valores dependiendo de si esa expresión booleana se cumple o no.
Las operaciones condicionales son muy similares a las operaciones que se
construyen con el operador ternario **“?”** de Java, tales como
(`x?v1:v2`), donde `x` representa una expresión booleana, `v1` el
resultado que se produce si `x` es verdadera, y `v2` el resultado que se
produce si `x` no es verdadera. A diferencia del operador ternario de
Java, si el valor de `x` es nulo, las operaciones de expresiones
condicionales aún producen un valor, el valor `v2`, en lugar de arrojar
una excepción. En otras palabras, en las operaciones de expresiones
condicionales la expresión booleana no es verdadera si es falsa o es
nula. Para producir expresiones condicionales, la interfaz
BooleanExpression tiene varias firmas del método then. El método then
produce una expresión condicional con una operación de la forma
(`x?v1:null`), es decir, una operación condicional que produce `v1` si
la expresión booleana `x` es verdadera, o `null` en caso contrario. Para
completar la expresión condicional, las clases que implementan la
interfaz ConditionalX (BooleanConditionalX, CharacterConditionalX,
NumericConditionalX, TemporalConditionalX y EntityConditionalX) tienen
varias firmas del método otherwise. El método otherwise toma una
expresión condicional producida por el método then y la convierte en
otra, con una operación de la forma (`x?v1:v2`). La enumeración
**ConditionalOp** tiene un elemento por cada operador condicional; los
operadores utilizados por expresiones condicionales son:

- **IF_THEN**: corresponde a una operación condicional de la forma
  (`x?v1:null`). Este es el operador utilizado por las expresiones
  producidas por los métodos then de las clases que implementan la
  interfaz BooleanExpression.

- **IF_THEN_ELSE**: corresponde a una operación condicional de la forma
  (`x?v1:v2`). Este es el operador utilizado por las expresiones
  producidas por los métodos otherwise de las clases que implementan la
  interfaz ConditionalX**.**

#### Expresiones Escalares

Las expresiones escalares son expresiones que se utilizan para definir
operaciones escalares, es decir, operaciones que, mediante un operador
escalar y un valor, producen otro valor. Salvo en el caso de los
operadores que contemplan el valor nulo, estas operaciones producen un
valor nulo si el operando es nulo. Los operadores escalares varían en
función del tipo de dato del operando y, por lo tanto, las interfaces de
expresión por tipo tienen diferentes métodos para producir expresiones
escalares. La enumeración **ScalarOp** tiene un elemento por cada
operador escalar; los operadores utilizados por expresiones escalares
son:

- **DEFAULT_WHEN_NULL**: compara el valor de una propiedad contra el
  valor nulo; si son iguales, la operación produce el valor por omisión
  de la propiedad; en caso contrario, el valor de la propiedad. Este es
  el operador utilizado por las expresiones producidas por los métodos
  **defaultWhenNull** de las clases que implementan las interfaces
  CharacterExpression, NumericExpression y TemporalExpression.

- **NULL_WHEN_DEFAULT**: compara el valor de una propiedad contra el
  valor por omisión de esa misma propiedad; si son iguales, la operación
  produce un valor nulo; en caso contrario, el valor de la propiedad.
  Este es el operador utilizado por las expresiones producidas por los
  métodos **nullWhenDefault** de las clases que implementan las
  interfaces CharacterExpression, NumericExpression y
  TemporalExpression.

- **NOT**: produce la negación lógica de un valor booleano. Este es el
  operador utilizado por las expresiones producidas por los métodos
  **not** de las clases que implementan la interfaz BooleanExpression.

- **ASCII**: convierte un valor alfanumérico en otro, sustituyendo los
  caracteres que no están incluidos en el código de caracteres ASCII con
  un guion bajo. Este es el operador utilizado por las expresiones
  producidas por los métodos **ascii** de las clases que implementan la
  interfaz CharacterExpression.

- **DIACRITICLESS**: convierte un valor alfanumérico en otro,
  sustituyendo los caracteres con acento, diéresis o tilde con el
  correspondiente carácter sin acento, diéresis o tilde. Este es el
  operador utilizado por las expresiones producidas por los métodos
  **diacriticless** de las clases que implementan la interfaz
  CharacterExpression.

- **DIACRITICLESS**<!-- -->**\_ASCII**: convierte un valor alfanumérico
  en otro, sustituyendo primero los caracteres con acento, diéresis o
  tilde con el correspondiente carácter sin acento, diéresis o tilde; y
  luego sustituyendo el resto de los caracteres que no están incluidos
  en el código de caracteres ASCII con un guion bajo. Este es el
  operador utilizado por las expresiones producidas por los métodos
  **diacriticlessAscii** de las clases que implementan la interfaz
  CharacterExpression.

- **LOWER**: convierte un valor alfanumérico a otro que tiene los mismos
  caracteres, pero todos en letra minúscula. Este es el operador
  utilizado por las expresiones producidas por los métodos **lower** de
  las clases que implementan la interfaz CharacterExpression.

- **UPPER**: convierte un valor alfanumérico a otro que tiene los mismos
  caracteres, pero todos en letra mayúscula. Este es el operador
  utilizado por las expresiones producidas por los métodos **upper** de
  las clases que implementan la interfaz CharacterExpression.

- **CAPITALIZE**: convierte un valor alfanumérico a otro que tiene los
  mismos caracteres, pero con el primer carácter en letra mayúscula.
  Este es el operador utilizado por las expresiones producidas por los
  métodos **capitalize** de las clases que implementan la interfaz
  CharacterExpression.

- **UNCAPITALIZE**: convierte un valor alfanumérico a otro que tiene los
  mismos caracteres, pero con el primer carácter en letra minúscula.
  Este es el operador utilizado por las expresiones producidas por los
  métodos **uncapitalize** de las clases que implementan la interfaz
  CharacterExpression.

- **TRIM**: convierte un valor alfanumérico a otro, eliminando todos
  caracteres de control al comienzo y al final del valor. Este es el
  operador utilizado por las expresiones producidas por los métodos
  **trim** de las clases que implementan la interfaz
  CharacterExpression.

- **LTRIM**: convierte un valor alfanumérico a otro, eliminando todos
  caracteres de control al comienzo del valor. Este es el operador
  utilizado por las expresiones producidas por los métodos **ltrim** de
  las clases que implementan la interfaz CharacterExpression.

- **RTRIM**: convierte un valor alfanumérico a otro, eliminando todos
  caracteres de control al final del valor. Este es el operador
  utilizado por las expresiones producidas por los métodos **rtrim** de
  las clases que implementan la interfaz CharacterExpression.

- **MODULUS**: produce el valor absoluto de un valor numérico. Este es
  el operador utilizado por las expresiones producidas por los métodos
  **abs** de las clases que implementan la interfaz NumericExpression.

- **OPPOSITE**: produce el valor opuesto (inverso aditivo) de un valor
  numérico. Este es el operador utilizado por las expresiones producidas
  por los métodos **chs** de las clases que implementan la interfaz
  NumericExpression.

- **RECIPROCAL**: produce el valor recíproco (inverso multiplicativo) de
  un valor numérico. Este es el operador utilizado por las expresiones
  producidas por los métodos **inv** de las clases que implementan la
  interfaz NumericExpression.

- **YEAR**: produce el número de años de un valor temporal. Este es el
  operador utilizado por las expresiones producidas por los métodos
  **extractYear** de las clases que implementan la interfaz
  TemporalExpression.

- **MONTH**: produce el número de meses de un valor temporal. Este es el
  operador utilizado por las expresiones producidas por los métodos
  **extractMonth** de las clases que implementan la interfaz
  TemporalExpression.

- **DAY**: produce el número de días de un valor temporal. Este es el
  operador utilizado por las expresiones producidas por los métodos
  **extractDay** de las clases que implementan la interfaz
  TemporalExpression.

- **HOUR**: produce el número de horas de un valor temporal. Este es el
  operador utilizado por las expresiones producidas por los métodos
  **extractHour** de las clases que implementan la interfaz
  TemporalExpression.

- **MINUTE**: produce el número de minutos de un valor temporal. Este es
  el operador utilizado por las expresiones producidas por los métodos
  **extractMinute** de las clases que implementan la interfaz
  TemporalExpression.

- **SECOND**: produce el número de segundos de un valor temporal. Este
  es el operador utilizado por las expresiones producidas por los
  métodos **extractSecond** de las clases que implementan la interfaz
  TemporalExpression.

- **FIRST_DATE_OF_MONTH**: produce la fecha del primer día del mes de un
  valor temporal. Este es el operador utilizado por las expresiones
  producidas por los métodos **firstDateOfMonth** de las clases que
  implementan la interfaz TemporalExpression.

- **FIRST_DATE_OF_QUARTER**: produce la fecha del primer día del
  trimestre de un valor temporal. Este es el operador utilizado por las
  expresiones producidas por los métodos **firstDateOfQuarter** de las
  clases que implementan la interfaz TemporalExpression.

- **FIRST_DATE_OF_SEMESTER**: produce la fecha del primer día del
  semestre de un valor temporal. Este es el operador utilizado por las
  expresiones producidas por los métodos **firstDateOfSemester** de las
  clases que implementan la interfaz TemporalExpression.

- **FIRST_DATE_OF_YEAR**: produce la fecha del primer día del año de un
  valor temporal. Este es el operador utilizado por las expresiones
  producidas por los métodos **firstDateOfYear** de las clases que
  implementan la interfaz TemporalExpression.

- **LAST_DATE_OF_MONTH**: produce la fecha del último día del mes de un
  valor temporal. Este es el operador utilizado por las expresiones
  producidas por los métodos **lastDateOfMonth** de las clases que
  implementan la interfaz TemporalExpression.

- **LAST_DATE_OF_QUARTER**: produce la fecha del último día del
  trimestre de un valor temporal. Este es el operador utilizado por las
  expresiones producidas por los métodos **lastDateOfQuarter** de las
  clases que implementan la interfaz TemporalExpression.

- **LAST_DATE_OF_SEMESTER**: produce la fecha del último día del
  semestre de un valor temporal. Este es el operador utilizado por las
  expresiones producidas por los métodos **lastDateOfSemester** de las
  clases que implementan la interfaz TemporalExpression.

- **LAST_DATE_OF_YEAR**: produce la fecha del último día del año de un
  valor temporal. Este es el operador utilizado por las expresiones
  producidas por los métodos **lastDateOfYear** de las clases que
  implementan la interfaz TemporalExpression.

- **TO_CHARACTER**: produce el primer carácter de un valor alfanumérico.
  Este es el operador utilizado por las expresiones producidas por los
  métodos **toChar** de las clases que implementan la interfaz
  CharacterExpression.

- **TO_STRING**: produce una cadena de caracteres a partir de un valor
  alfanumérico. Este es el operador utilizado por las expresiones
  producidas por los métodos **toCharString** de las clases que
  implementan las interfaces BooleanExpression, CharacterExpression,
  NumericExpression y TemporalExpression.

- **TO_LOCALE_STRING**: produce una cadena de caracteres, según el
  formato establecido por la configuración regional, a partir de un
  valor numérico o temporal. Este es el operador utilizado por las
  expresiones producidas por los métodos **toLocaleString** de las
  clases que implementan las interfaces NumericExpression y
  TemporalExpression.

- **TO_BYTE**: produce un valor de tipo Byte a partir de un valor
  numérico. Este es el operador utilizado por las expresiones producidas
  por los métodos **toByte** de las clases que implementan la interfaz
  NumericExpression.

- **TO_SHORT**: produce un valor de tipo Short a partir de un valor
  numérico. Este es el operador utilizado por las expresiones producidas
  por los métodos **toShort** de las clases que implementan la interfaz
  NumericExpression.

- **TO_INTEGER**: produce un valor de tipo Integer a partir de un valor
  numérico. Este es el operador utilizado por las expresiones producidas
  por los métodos **toInteger** de las clases que implementan la
  interfaz NumericExpression.

- **TO_LONG**: produce un valor de tipo Long a partir de un valor
  numérico. Este es el operador utilizado por las expresiones producidas
  por los métodos **toLong** de las clases que implementan la interfaz
  NumericExpression.

- **TO_FLOAT**: produce un valor de tipo Float a partir de un valor
  numérico. Este es el operador utilizado por las expresiones producidas
  por los métodos **toFloat** de las clases que implementan la interfaz
  NumericExpression.

- **TO_DOUBLE**: produce un valor de tipo Double a partir de un valor
  numérico. Este es el operador utilizado por las expresiones producidas
  por los métodos **toDouble** de las clases que implementan la interfaz
  NumericExpression.

- **TO_BIG_INTEGER**: produce un valor de tipo BigInteger a partir de un
  valor numérico. Este es el operador utilizado por las expresiones
  producidas por los métodos **toBigInteger** de las clases que
  implementan la interfaz NumericExpression.

- **TO_BIG_DECIMAL**: produce un valor de tipo BigDecimal a partir de un
  valor numérico. Este es el operador utilizado por las expresiones
  producidas por los métodos **toBigDecimal** de las clases que
  implementan la interfaz NumericExpression.

- **TO_BYTE**: produce un valor de tipo Byte a partir de un valor
  numérico. Este es el operador utilizado por las expresiones producidas
  por los métodos **toByte** de las clases que implementan la interfaz
  NumericExpression.

- **TO_DATE**: produce un valor de tipo Date a partir de un valor de
  fecha-y-hora. Este es el operador utilizado por las expresiones
  producidas por los métodos **toDate** de las clases que implementan la
  interfaz NumericExpression.

- **TO_TIME**: produce un valor de tipo Time a partir de un valor de
  fecha-y-hora. Este es el operador utilizado por las expresiones
  producidas por los métodos **toTime** de las clases que implementan la
  interfaz NumericExpression.

- **TO_TIMESTAMP**: produce un valor de tipo Timestamp a partir de un
  valor de fecha-y-hora. Este es el operador utilizado por las
  expresiones producidas por los métodos **toTimestamp** de las clases
  que implementan la interfaz NumericExpression.

#### Expresiones de Pares Ordenados

Las expresiones de pares ordenados son expresiones que se utilizan para
definir operaciones sobre pares ordenados, es decir, operaciones que,
mediante un operador y dos operandos en un orden determinado (ya que del
orden puede depender el resultado), producen un valor. Salvo en el caso
de los operadores que contemplan el valor nulo, estas operaciones
producen un valor nulo si alguno de los operandos es nulo. Los
operadores varían en función del tipo de dato de los operandos y, por lo
tanto, las interfaces de expresión por tipo tienen diferentes métodos
para producir expresiones de pares ordenados. La enumeración
**OrderedPairOp** tiene un elemento por cada operador de este tipo; los
operadores utilizados por expresiones de pares ordenados son:

- **COALESCE**: produce el primero de los operandos cuyo valor no sea
  nulo. Este es el operador utilizado por las expresiones producidas por
  los métodos **coalesce** de las clases que implementan las interfaces
  CharacterExpression, NumericExpression, TemporalExpression y
  EntityExpression.

- **NULLIF**: compara los dos operandos; si son iguales, la operación
  produce un valor nulo; en caso contrario, el valor del primer
  operando. Este es el operador utilizado por las expresiones producidas
  por los métodos **nullIf** de las clases que implementan las
  interfaces CharacterExpression, NumericExpression y
  TemporalExpression.

- **MAXIMUM**: produce el valor mayor entre los dos operandos. Este es
  el operador utilizado por las expresiones producidas por los métodos
  **max** de las clases que implementan las interfaces
  CharacterExpression, NumericExpression y TemporalExpression.

- **MINIMUM**: produce el valor mayor entre los dos operandos. Este es
  el operador utilizado por las expresiones producidas por los métodos
  **min** de las clases que implementan las interfaces
  CharacterExpression, NumericExpression y TemporalExpression.

- **AND**: produce la conjunción de dos valores booleanos. Este es el
  operador utilizado por las expresiones producidas por los métodos
  **and** de las clases que implementan la interfaz BooleanExpression.

- **NAND**: produce la negación alternativa de dos valores booleanos. Es
  equivalente a la negación (NOT) de la conjunción (AND). Este es el
  operador utilizado por las expresiones producidas por los métodos
  **nand** de las clases que implementan la interfaz BooleanExpression.

- **OR**: produce la disyunción de dos valores booleanos. Este es el
  operador utilizado por las expresiones producidas por los métodos
  **or** de las clases que implementan la interfaz BooleanExpression.

- **NOR**: produce la negación conjunta de dos valores booleanos. Es
  equivalente a la negación (NOT) de la disyunción (OR). Este es el
  operador utilizado por las expresiones producidas por los métodos
  **nor** de las clases que implementan la interfaz BooleanExpression.

- **XOR**: produce la disyunción exclusiva de dos valores booleanos.
  Este es el operador utilizado por las expresiones producidas por los
  métodos **xor** de las clases que implementan la interfaz
  BooleanExpression.

- **XNOR**: produce la equivalencia de dos valores booleanos. Es
  equivalente a la negación (NOT) de la disyunción exclusiva (XOR). Este
  es el operador utilizado por las expresiones producidas por los
  métodos **xnor** de las clases que implementan la interfaz
  BooleanExpression.

- **X_IMPLIES_Y**: produce el condicional material de dos valores
  booleanos (resulta en falso solo si el primer operando es verdadero y
  el segundo es falso). Este es el operador utilizado por las
  expresiones producidas por los métodos **implies** de las clases que
  implementan la interfaz BooleanExpression.

- **ASCII**: produce un valor alfanumérico sustituyendo los caracteres
  del primer operando que no están incluidos en el código de caracteres
  ASCII con el valor del segundo operando. Este es el operador utilizado
  por las expresiones producidas por los métodos **ascii** de las clases
  que implementan la interfaz CharacterExpression.

- **DIACRITICLESS**<!-- -->**\_ASCII**: produce un valor alfanumérico
  sustituyendo primero los caracteres del primer operando con acento,
  diéresis o tilde con el correspondiente carácter sin acento, diéresis
  o tilde; y luego sustituyendo el resto de los caracteres del primer
  operando que no están incluidos en el código de caracteres ASCII con
  el valor del segundo operando. Este es el operador utilizado por las
  expresiones producidas por los métodos **diacriticlessAscii** de las
  clases que implementan la interfaz CharacterExpression.

- **CONCAT**: produce un valor alfanumérico concatenado los dos
  operandos. Este es el operador utilizado por las expresiones
  producidas por los métodos **concat** de las clases que implementan la
  interfaz CharacterExpression. A diferencia de los métodos
  **concatenate**, los métodos **concat** ignoran los argumentos nulos,
  y solo devuelven nulo si todos los argumentos son nulos.

- **CONCATENATE**: produce un valor alfanumérico concatenado los dos
  operandos. Este es el operador utilizado por las expresiones
  producidas por los métodos **concatenate** de las clases que
  implementan la interfaz CharacterExpression. A diferencia de los
  métodos **concat**, los métodos **concatenate** devuelven nulo si
  alguno de los argumentos es nulo.

- **FORMAT**: produce un valor alfanumérico dando formato al primer
  operando usando el segundo operando como plantilla. Este es el
  operador utilizado por las expresiones producidas por los métodos
  **format** de las clases que implementan la interfaz
  CharacterExpression. Todas las letras **X** de la plantilla son
  sustituidas por caracteres del valor del primer operando; los demás
  caracteres de la plantilla son copiados al resultado. Para evitar la
  sustitución de una letra **X**, ésta debe estar precedida por una
  barra oblicua inversa (\\. Cuando un carácter es precedido por una
  barra oblicua inversa se omite la barra y se copia el carácter al
  resultado; por lo tanto, para copiar una barra oblicua inversa debe
  escribirla dos veces seguidas (**\\**). Si la plantilla comienza por
  **(LTR)** o **(RTL)**, la sustitución procede de izquierda a derecha,
  o de derecha a izquierda, respectivamente. Si la plantilla no comienza
  por **(LTR)** ni **(RTL)**, la sustitución procede de izquierda a
  derecha, si el valor del primer operando contiene al menos un carácter
  no numérico; y de derecha a izquierda, si solo contiene caracteres
  numéricos. La sustitución se detiene cuando todos los caracteres de la
  plantilla o del primer operando han sido utilizados, lo que ocurra
  primero. Los últimos o los primeros caracteres de la plantilla podrían
  no ser parte del resultado, dependiendo de la cantidad de caracteres
  del primer operando y del sentido en el que procede la sustitución; en
  otras palabras, si la plantilla contiene un prefijo y un sufijo (sin
  letras **X**), y la sustitución procede de izquierda a derecha, el
  sufijo podría no aparecer en el resultado; y si la sustitución procede
  de derecha a izquierda, el prefijo podría no aparecer en el resultado.

- **LEFT**: produce un valor alfanumérico con los primeros ***n***
  caracteres del primer operando, donde ***n*** viene dado por el
  segundo operando. Este es el operador utilizado por las expresiones
  producidas por los métodos **left** de las clases que implementan la
  interfaz CharacterExpression.

- **RIGHT**: produce un valor alfanumérico con los últimos ***n***
  caracteres del primer operando, donde ***n*** viene dado por el
  segundo operando. Este es el operador utilizado por las expresiones
  producidas por los métodos **right** de las clases que implementan la
  interfaz CharacterExpression.

- **SUBSTR**: produce un valor alfanumérico con todos los caracteres del
  primer operando a partir del carácter en la posición ***p***, donde
  ***p*** viene dado por el segundo operando. La posición del primer
  carácter es 1. Este es el operador utilizado por las expresiones
  producidas por los métodos **substr** de las clases que implementan la
  interfaz CharacterExpression.

- **TO_ZERO_PADDED_STRING**: produce una cadena de caracteres a partir
  de un valor alfanumérico. Este es el operador utilizado por las
  expresiones producidas por los métodos **toZeroPaddedString** de las
  clases que implementan las interfaces CharacterExpression y
  NumericExpression. El resultado es el valor del primer operando con
  ceros a la izquierda hasta alcanzar la longitud especificada por el
  segundo operando.

- **X_PLUS_Y**: produce el valor de la suma de los dos operandos. Este
  es el operador utilizado por las expresiones producidas por los
  métodos **plus** de las clases que implementan la interfaz
  NumericExpression.

- **X_MINUS_Y**: produce el valor de la diferencia entre los dos
  operandos, restando el segundo del primero. Este es el operador
  utilizado por las expresiones producidas por los métodos **minus** de
  las clases que implementan la interfaz NumericExpression.

- **X_MULTIPLIED_BY_Y**: produce el valor del producto de los dos
  operandos. Este es el operador utilizado por las expresiones
  producidas por los métodos **times** de las clases que implementan la
  interfaz NumericExpression.

- **X_DIVIDED_INTO_Y**: produce el valor de la división de los dos
  operandos, dividiendo el primero entre el segundo. Este es el operador
  utilizado por las expresiones producidas por los métodos **over** de
  las clases que implementan la interfaz NumericExpression.

- **X_RAISED_TO_THE_Y**: produce el valor del primer operando elevado a
  la potencia determinada por el valor del segundo. Este es el operador
  utilizado por las expresiones producidas por los métodos **toThe** de
  las clases que implementan la interfaz NumericExpression.

- **ADD_YEARS**: produce el valor del primer operando más la cantidad de
  años determinada por el valor del segundo. Este es el operador
  utilizado por las expresiones producidas por los métodos **addYears**
  de las clases que implementan la interfaz TemporalExpression.

- **ADD_MONTHS**: produce el valor del primer operando más la cantidad
  de meses determinada por el valor del segundo. Este es el operador
  utilizado por las expresiones producidas por los métodos **addMonths**
  de las clases que implementan la interfaz TemporalExpression.

- **ADD_WEEKS**: produce el valor del primer operando más la cantidad de
  semanas determinada por el valor del segundo. Este es el operador
  utilizado por las expresiones producidas por los métodos **addWeeks**
  de las clases que implementan la interfaz TemporalExpression.

- **ADD_DAYS**: produce el valor del primer operando más la cantidad de
  días determinada por el valor del segundo. Este es el operador
  utilizado por las expresiones producidas por los métodos **addDays**
  de las clases que implementan la interfaz TemporalExpression.

- **ADD_HOURS**: produce el valor del primer operando más la cantidad de
  horas determinada por el valor del segundo. Este es el operador
  utilizado por las expresiones producidas por los métodos **addHours**
  de las clases que implementan la interfaz TemporalExpression.

- **ADD_MINUTES**: produce el valor del primer operando más la cantidad
  de minutos determinada por el valor del segundo. Este es el operador
  utilizado por las expresiones producidas por los métodos
  **addMinutes** de las clases que implementan la interfaz
  TemporalExpression.

- **ADD_SECONDS**: produce el valor del primer operando más la cantidad
  de segundos determinada por el valor del segundo. Este es el operador
  utilizado por las expresiones producidas por los métodos
  **addSeconds** de las clases que implementan la interfaz
  TemporalExpression.

- **DIFF_IN_YEARS**: produce la diferencia, en años, entre los valores
  del primero y el segundo operando. Este es el operador utilizado por
  las expresiones producidas por los métodos **diffInYears** de las
  clases que implementan la interfaz TemporalExpression.

- **DIFF_IN_MONTHS**: produce la diferencia, en meses, entre los valores
  del primero y el segundo operando. Este es el operador utilizado por
  las expresiones producidas por los métodos **diffInMonths** de las
  clases que implementan la interfaz TemporalExpression.

- **DIFF_IN_WEEKS**: produce la diferencia, en semanas, entre los
  valores del primero y el segundo operando. Este es el operador
  utilizado por las expresiones producidas por los métodos
  **diffInWeeks** de las clases que implementan la interfaz
  TemporalExpression.

- **DIFF_IN_DAYS**: produce la diferencia, en días, entre los valores
  del primero y el segundo operando. Este es el operador utilizado por
  las expresiones producidas por los métodos **diffInDays** de las
  clases que implementan la interfaz TemporalExpression.

- **DIFF_IN_HOURS**: produce la diferencia, en horas, entre los valores
  del primero y el segundo operando. Este es el operador utilizado por
  las expresiones producidas por los métodos **diffInHours** de las
  clases que implementan la interfaz TemporalExpression.

- **DIFF_IN_MINUTES**: produce la diferencia, en minutos, entre los
  valores del primero y el segundo operando. Este es el operador
  utilizado por las expresiones producidas por los métodos
  **diffInMinutes** de las clases que implementan la interfaz
  TemporalExpression.

- **DIFF_IN_SECONDS**: produce la diferencia, en segundos, entre los
  valores del primero y el segundo operando. Este es el operador
  utilizado por las expresiones producidas por los métodos
  **diffInSeconds** de las clases que implementan la interfaz
  TemporalExpression.

- **EVALUATE_PREDICATE**: produce una valor lógico (verdadero o falso)
  evaluando la instancia de la entidad que recibe como primer operando,
  utilizando el predicado implementado por la clase Java cuyo nombre
  recibe como segundo operando. Para más información, consulte la
  sección [Implementación de predicados mediante clases
  EJB](meta-programacion-apendices#implementación-de-predicados-mediante-clases-ejb) del [apéndice
  5](meta-programacion-apendices#apéndice-5-refinación-de-aplicaciones-jee2).

#### Expresiones con más de dos operandos

Éstas son expresiones que se utilizan para definir operaciones que,
mediante un operador y más de dos operandos en un orden determinado (ya
que del orden puede depender el resultado), producen un valor. Salvo en
el caso de los operadores que contemplan el valor nulo, estas
operaciones producen un valor nulo si alguno de los operandos es nulo.
Los operadores varían en función del tipo de dato de los operandos y,
por lo tanto, las interfaces de expresión por tipo tienen diferentes
métodos para producir estas expresiones. La enumeración **NaryVectorOp**
tiene un elemento por cada operador de este tipo; los operadores
utilizados por estas expresiones son:

- **SUBSTR**: produce un valor alfanumérico con ***n*** caracteres del
  primer operando a partir del carácter en la posición ***p***, donde
  ***p*** viene dado por el segundo operando y ***n*** viene dado por el
  tercero. La posición del primer carácter es 1. Este es el operador
  utilizado por las expresiones producidas por los métodos **substr** de
  las clases que implementan la interfaz CharacterExpression.

### Definición de atributos de expresiones

Los atributos de una expresión se establecen incluyendo el *setter*
correspondiente en el método apropiado de la meta‑entidad, tal como se
describe a continuación.

#### Método setCheckEvent

El método **setCheckEvent** de la meta‑expresión se utiliza para
establecer en que evento o eventos se debe evaluar la expresión.

El método **setCheckEvent** debe ejecutarse en el método
**settleExpressions** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setCheckEvent(CheckEvent checkEvent)

Establece en que evento o eventos se debe evaluar la expresión. Su único
parámetro es:

- **checkEvent** {INSERT, UPDATE, INSERT_AND_UPDATE}: especifica en que
  evento o eventos se debe evaluar la expresión. Su valor es uno de los
  elementos de la enumeración **CheckEvent**. Seleccione INSERT o UPDATE
  si la expresión se debe evaluar solamente al agregar o al actualizar,
  respectivamente. Seleccione INSERT_AND_UPDATE para evaluar la
  expresión en ambos eventos; esta es la opción predeterminada.

#### Método setCheckpoint

El método **setCheckpoint** de la meta‑expresión se utiliza para
establecer en que componente o componentes se debe evaluar la expresión.

El método **setCheckpoint** debe ejecutarse en el método
**settleExpressions** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setCheckpoint(Checkpoint checkpoint)

Establece en que componente o componentes se debe evaluar la expresión.
Su único parámetro es:

- **checkpoint** {DATABASE_TRIGGER, USER_INTERFACE, WHEREVER_POSSIBLE}:
  especifica en que componente o componentes se debe evaluar la
  expresión. Su valor es uno de los elementos de la enumeración
  **Checkpoint**. Seleccione DATABASE_TRIGGER o USER_INTERFACE si la
  expresión se debe evaluar solamente en un disparador (trigger) de la
  base de datos o en la interfaz de usuario, respectivamente. Seleccione
  WHEREVER_POSSIBLE para evaluar la expresión en ambos componentes,
  siempre que sea posible; esta es la opción predeterminada.

#### Método setDefaultDescription

El método **setDefaultDescription** de la meta‑expresión se utiliza para
establecer la descripción de la expresión que se almacena en el archivo
de recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultDescription** debe ejecutarse en el método
**settleExpressions** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultDescription(String defaultDescription)

Establece la descripción de la expresión. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen la
  expresión.

#### Método setDefaultShortDescription

El método **setDefaultShortDescription** de la meta‑expresión se utiliza
para establecer la descripción corta de la expresión que se almacena en
el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setDefaultShortDescription** debe ejecutarse en el método
**settleExpressions** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultShortDescription(String defaultDescription)

Establece la descripción corta de la expresión. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen brevemente
  la expresión.

#### Método setDefaultErrorMessage

El método **setDefaultErrorMessage** de la meta‑expresión se utiliza
para establecer el mensaje de error asociado a la expresión que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor del mensaje.

El método **setDefaultErrorMessage** debe ejecutarse en el método
**settleExpressions** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultErrorMessage(String defaultErrorMessage)

Establece el mensaje de error asociado a la expresión. Su único
parámetro es:

- **defaultErrorMessage**: mensaje de error asociado a la expresión.

#### Método setLocalizedDescription

El método **setLocalizedDescription** de la meta‑expresión se utiliza
para establecer la descripción de la expresión que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedDescription** debe ejecutarse en el método
**settleExpressions** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedDescription(Locale locale, String localizedDescription)

Establece la descripción de la expresión. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen la
  expresión.

#### Método setLocalizedShortDescription

El método **setLocalizedShortDescription** de la meta‑expresión se
utiliza para establecer la descripción corta de la expresión que se
almacena en el archivo de recursos de configuración regional. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedShortDescription** debe ejecutarse en el método
**settleExpressions** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedShortDescription(Locale locale, String localizedDescription)

Establece la descripción corta de la expresión. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen brevemente
  la expresión.

#### Método setLocalizedErrorMessage

El método **setLocalizedErrorMessage** de la meta‑expresión se utiliza
para establecer el mensaje de error asociado a la expresión que se
almacena en el archivo de recursos de configuración regional. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor del mensaje.

El método **setLocalizedErrorMessage** debe ejecutarse en el método
**settleExpressions** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedErrorMessage(Locale locale, String localizedErrorMessage)

Establece el mensaje de error asociado a la expresión. Sus parámetros
son:

- **locale**: configuración regional.

- **localizedErrorMessage**: mensaje de error asociado a la expresión.

#### Método setTransitionDate

El método **setTransitionDate** de la meta‑expresión se utiliza para
establecer la propiedad que contiene la fecha de la transición para
llegar al estado y, por lo tanto, solo aplica a expresiones que definen
un estado de la entidad. El valor de la propiedad se muestra en línea de
tiempo correspondiente a la [propiedad estado](meta-programacion-entidades-parte-2#anotación-stateproperty)
de la entidad en las vistas (páginas) de consulta detallada de la
entidad. La línea de tiempo muestra solo los estados que están en el
*camino feliz* de la entidad, los cuales se definen mediante el método
[setHappyPath](meta-programacion-entidades-parte-1#método-sethappypath).

El método **setTransitionDate** debe ejecutarse en el método
**settleExpressions** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setTransitionDate(DateProperty date)

Establece la propiedad que contiene la fecha de la transición para
llegar al estado. Su único parámetro es:

- **date**: propiedad de la entidad que contiene la fecha de transición.

#### Método setTransitionTimestamp

El método **setTransitionTimestamp** de la meta‑expresión se utiliza
para establecer la propiedad que contiene la fecha y hora de la
transición para llegar al estado y, por lo tanto, solo aplica a
expresiones que definen un estado de la entidad. El valor de la
propiedad se muestra en línea de tiempo correspondiente a la [propiedad
estado](meta-programacion-entidades-parte-2#anotación-stateproperty) de la entidad en sus vistas (páginas)
de consulta detallada. La línea de tiempo muestra solo los estados que
están en el *camino feliz* de la entidad, los cuales se definen mediante
el método [setHappyPath](meta-programacion-entidades-parte-1#método-sethappypath).

El método **setTransitionTimestamp** debe ejecutarse en el método
**settleExpressions** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setTransitionTimestamp(TimestampProperty timestamp)

Establece la propiedad que contiene la fecha y hora de la transición
para llegar al estado. Su único parámetro es:

- timestamp: propiedad de la entidad que contiene la fecha y hora de
  transición.

## Definición de transiciones

Las transiciones son caminos válidos entre dos estados. Cada una de las
transiciones de la entidad se puede definir como un campo de la
meta‑entidad. A los campos de la meta‑entidad que definen las
transiciones se les conoce como **meta‑transiciones**. Alternativamente,
al definir las operaciones de la entidad se pueden especificar las
transiciones realizadas por cada operación sin tener que definir
meta‑transiciones, tal como se describe en la sección [Definición de
transiciones de
operaciones](#definición-de-transiciones-de-operaciones).

Para definir meta‑transiciones se utiliza la clase **Transition** o una
clase Java que extienda, directa o indirectamente, la clase
**Transition**.

Toda meta‑transición se debe definir sin modificador de acceso (access
modifier), con el modificador public o con el modificador protected.

Continuando con el ejemplo de la meta‑entidad Persona, a continuación,
se ilustra la definición de meta‑transiciones.

``` java
public class Persona extends PersistentEntityBase {

    constructores

    propiedades

    expresiones (restricciones, segmentos y estados)

    Transition soltero_casado, casado_viudo;

    @Override
    protected void settleTransitions() {
        super.settleTransitions();
        soltero_casado.settle(soltero, casado);
        casado_viudo.settle(casado, viudo);
    }

}
```

### Definición de atributos de transiciones

Los atributos de una transición se establecen incluyendo el *setter*
correspondiente en el método apropiado de la meta‑entidad, tal como se
describe a continuación.

#### Método setDefaultDescription

El método **setDefaultDescription** de la meta‑transición se utiliza
para establecer la descripción de la transición que se almacena en el
archivo de recursos por defecto. En caso de que el archivo de recursos
para el idioma seleccionado por el usuario no esté disponible, la
interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setDefaultDescription** debe ejecutarse en el método
**settleTransitions** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultDescription(String defaultDescription)

Establece la descripción de la transición. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen la
  transición.

#### Método setDefaultShortDescription

El método **setDefaultShortDescription** de la meta‑transición se
utiliza para establecer la descripción corta de la transición que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setDefaultShortDescription** debe ejecutarse en el método
**settleTransitions** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultShortDescription(String defaultDescription)

Establece la descripción corta de la transición. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen brevemente
  la transición.

#### Método setLocalizedDescription

El método **setLocalizedDescription** de la meta‑transición se utiliza
para establecer la descripción de la transición que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedDescription** debe ejecutarse en el método
**settleTransitions** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedDescription(Locale locale, String localizedDescription)

Establece la descripción de la transición. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen la
  transición.

#### Método setLocalizedShortDescription

El método **setLocalizedShortDescription** de la meta‑transición se
utiliza para establecer la descripción corta de la transición que se
almacena en el archivo de recursos de configuración regional. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedShortDescription** debe ejecutarse en el método
**settleTransitions** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedShortDescription(Locale locale, String localizedDescription)

Establece la descripción corta de la transición. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen brevemente
  la transición.

#### Método settle

El método **settle** de la meta‑transición se utiliza para especificar
el estado inicial y el estado final de la transición.

El método **settle** debe ejecutarse en el método **settleTransitions**
de la meta‑entidad y tiene una sola firma, la cual se describe a
continuación.

settle(State x, State y)

Establece el estado inicial y el estado final de la transición. Sus
parámetros son:

- **x**: estado inicial.

- **y**: estado final.

## Definición de operaciones de negocio

Cada operación de negocio de cada entidad de su aplicación se debe
definir mediante una clase Java que extienda, directa o indirectamente,
la clase **Operation**. A las clases Java que definen las operaciones de
negocio se les conoce como **meta‑operaciones**.

Una meta‑operación puede ser una clase anidada (nested class) en la
entidad a la que pertenece o una clase de nivel superior (top level
class). En cualquiera de los dos casos debe definirse con el modificador
de acceso public.

Para más información sobre la definición de meta‑operaciones, vea
[Meta‑programación de operaciones de
negocio](meta-programacion-operaciones#metaprogramación-de-operaciones-de-negocio) en este mismo
documento.

Además, en la meta‑entidad se debe definir un campo para cada
meta‑operación de la entidad. Tales campos se deben definir sin
modificador de acceso (access modifier), con el modificador public o con
el modificador protected.

Continuando con el ejemplo de la meta‑entidad Persona, a continuación,
se ilustra la definición de meta‑operaciones.

``` java
public class Persona extends PersistentEntityBase {

    constructores

    propiedades

    expresiones (restricciones, segmentos y estados)

    RegistrarMatrimonio registrarMatrimonio;

    @OperationClass(access = OperationAccess.RESTRICTED)
    public class RegistrarMatrimonio extends ProcessOperation {
    }

    EnviarFelicitacion enviarFelicitacion;

    @OperationClass(access = OperationAccess.RESTRICTED)
    public class EnviarFelicitacion extends ProcessOperation {
    }

    @Override
    protected void settleOperations() {
        super.settleOperations();
        registrarMatrimonio.addTransition(soltero, casado);
    }

}
```

### Definición de transiciones de operaciones

Las transiciones que lleva a cabo de cada operación se establecen
mediante el método **addTransition**, tal como se describe a
continuación. Alternativamente, se pueden establecer mediante
**meta‑transiciones**, tal como se indica en la sección [Definición de
transiciones](#definición-de-transiciones).

#### Método addTransition

El método **addTransition** de la meta‑operación se utiliza para agregar
una transición a la lista de transiciones que lleva a cabo la operación.

El método **addTransition** debe ejecutarse en el método
**settleOperations** de la meta‑entidad y tiene dos firmas, las cuales
se describen a continuación.

addTransition(Transition transition)

Agrega una transición a la lista de transiciones de la operación. Su
único parámetro es:

- **transition**: transición de la meta‑entidad.

addTransition(State x, State y)

Define una transición y la agrega a la lista de transiciones de la
operación. Sus parámetros son:

- **x**: estado inicial.

- **y**: estado final.

### Definición de disparadores de operaciones

Los disparadores que ejecutan una operación se pueden establecer
mediante el método **addTriggerOn**, tal como se describe a
continuación. Alternativamente, se pueden establecer mediante
**meta‑disparadores**, tal como se indica en la sección [Definición de
disparadores](#definición-de-disparadores-triggers).

#### Método addTriggerOn

El método **addTriggerOn** de la meta‑operación se utiliza para agregar
uno o más estados a la lista de estados en los cuales se debe disparar
la operación.

El método **addTriggerOn** debe ejecutarse en el método
**settleOperations** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

addTriggerOn(State… states)

Agrega uno o más estados a la lista de estados en los cuales se debe
disparar la operación. Su único parámetro es:

- **states**: uno o más estados de la entidad.

## Definición de disparadores (triggers)

Los disparadores son artefactos que permiten especificar las acciones
que se deben tomar cuando una instancia de una entidad alcanza un estado
determinado. Cada uno de los disparadores de la entidad se puede definir
como un campo de la meta‑entidad. A los campos de la meta‑entidad que
definen los disparadores se les conoce como **meta‑disparadores**.
Alternativamente, al definir las operaciones de la entidad se pueden
especificar los disparadores que ejecutan cada operación sin tener que
definir meta‑disparadores, tal como se describe en la sección
[Definición de disparadores de
operaciones](#definición-de-disparadores-de-operaciones).

Para definir meta‑disparadores se utiliza la clase **Trigger** o una
clase Java que extienda, directa o indirectamente, la clase **Trigger**.

Toda meta‑disparador se debe definir sin modificador de acceso (access
modifier), con el modificador public o con el modificador protected.

Continuando con el ejemplo de la meta‑entidad Persona, a continuación,
se ilustra la definición de meta‑disparadores.

``` java
public class Persona extends PersistentEntityBase {

    constructores

    propiedades

    expresiones (restricciones, segmentos y estados)

    operaciones

    Trigger casado_enviarFelicitacion;

    @Override
    protected void settleTriggers() {
        super.settleTriggers();
        casado_enviarFelicitacion.settle(casado, enviarFelicitacion);
    }

}
```

### Definición de atributos de disparadores

Los atributos de un disparador se establecen incluyendo el *setter*
correspondiente en el método apropiado de la meta‑entidad, tal como se
describe a continuación.

#### Método setDefaultDescription

El método **setDefaultDescription** del meta‑disparador se utiliza para
establecer la descripción del disparador que se almacena en el archivo
de recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultDescription** debe ejecutarse en el método
**settleTriggers** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultDescription(String defaultDescription)

Establece la descripción del disparador. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen el
  disparador.

#### Método setDefaultShortDescription

El método **setDefaultShortDescription** del meta‑disparador se utiliza
para establecer la descripción corta del disparador que se almacena en
el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setDefaultShortDescription** debe ejecutarse en el método
**settleTriggers** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDefaultShortDescription(String defaultDescription)

Establece la descripción corta del disparador. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen brevemente
  el disparador.

#### Método setLocalizedDescription

El método **setLocalizedDescription** del meta‑disparador se utiliza
para establecer la descripción del disparador que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedDescription** debe ejecutarse en el método
**settleTriggers** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedDescription(Locale locale, String localizedDescription)

Establece la descripción del disparador. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen el
  disparador.

#### Método setLocalizedShortDescription

El método **setLocalizedShortDescription** del meta‑disparador se
utiliza para establecer la descripción corta del disparador que se
almacena en el archivo de recursos de configuración regional. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedShortDescription** debe ejecutarse en el método
**settleTriggers** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedShortDescription(Locale locale, String localizedDescription)

Establece la descripción corta del disparador. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen brevemente
  el disparador.

#### Método settle

El método **settle** del meta‑disparador se utiliza para especificar las
acciones que se deben tomar cuando una instancia de una entidad alcanza
un estado determinado.

El método **settle** debe ejecutarse en el método **settleTriggers** de
la meta‑entidad y tiene una sola firma, la cual se describe a
continuación.

settle(State state, ProcessOperation operation)

Establece el estado y la operación del disparador. Sus parámetros son:

- **state**: estado de la entidad.

- **operation**: operación de negocio de la entidad.

