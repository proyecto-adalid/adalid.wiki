# Meta‑programación de entidades

Cada entidad de su aplicación se debe definir mediante una clase Java
que implemente, directa o indirectamente, la interfaz **Entity**.

Cada entidad persistente de su aplicación se debe definir mediante una
clase Java que extienda, directa o indirectamente, la clase
**AbstractPersistentEntity**, la cual implementa la interfaz **Entity**.
Por ejemplo, se puede definir extendiendo **PersistentEntityBase**, que
a su vez extiende **AbstractPersistentEntity**, e incluye las
propiedades **id** y **version**, correspondientes a la clave primaria y
a la propiedad versión de la entidad, respectivamente.

Si la entidad representa una enumeración, se debe definir mediante una
clase Java que extienda, directa o indirectamente, la clase
**AbstractPersistentEnumerationEntity**, la cual a su vez extiende
**AbstractPersistentEntity** y, por lo tanto, también implementa la
interfaz **Entity**. Por ejemplo, se puede definir extendiendo
**PersistentEnumerationEntityBase**, que a su vez extiende
**AbstractPersistentEnumerationEntity** e incluye las propiedades
**numero, version** y **codigo**, correspondientes a la clave primaria,
a la propiedad versión y a la clave de negocio de la entidad,
respectivamente.

**Nota**: en esta versión del generador **jee2**, solo se toman en
cuenta las entidades persistentes. Futuras versiones podrían tomar en
cuenta entidades no persistentes.

A las clases Java que definen las entidades de su aplicación se les
conoce como **meta‑entidades**. Si, en un mismo proyecto, dos o más
paquetes contienen meta‑entidades con el mismo nombre, estas deben
formar una *jerarquía de clases lineal*, es decir, una jerarquía de
clases en la que ninguna clase es extendida por más de una subclase. Por
ejemplo, `paquete1.EntidadX` extiende `paquete2.EntidadX`, que a su vez
extiende `paquete3.EntidadX`, y así sucesivamente.

Toda meta‑entidad debe tener dos constructores, tal como se ilustra a
continuación, utilizando como ejemplo una meta‑entidad de nombre
Persona:

``` java
public class Persona extends PersistentEntityBase {

    public Persona(Artifact declaringArtifact, Field declaringField) {
        super(declaringArtifact, declaringField);
    }

}
```

Si utiliza el generador **jee2**, debe tener cuidado de no dar a las
meta‑entidades propias de su aplicación el nombre de alguna de las
meta‑entidades predefinidas de **jee2**. El [apéndice
1](#apéndice-1-meta-entidades-predefinidas-de-jee2) de este documento
contiene la lista completa de meta‑entidades predefinidas de **jee2**.

Si utiliza NetBeans entonces dispone de las siguientes plantillas de
archivo: **PersistentEntity.java** y
**PersistentEnumerationEntity.java**; además dispone de casi 100
plantillas de código para ayudarle a definir sus entidades persistentes.
Las plantillas de archivo se deberían encontrar en la carpeta **Adalid**
del Template Manager de NetBeans. Ambas incluyen una guía de referencia
rápida de las plantillas de código en el editor-fold denominado code
templates.

![](./meta-programacion/media/image1.png)

Para obtener información detallada sobre la instalación de estas
plantillas, consulte la sección **Instalación de complementos para
NetBeans** de la Guía de Instalación y Configuración, disponible para
ambientes [Linux](#GuiaInstalacionLinux) y
[Windows](#GuiaInstalacionWindows).

## Definición de atributos de entidades

Los atributos de entidades se pueden establecer:

- [Mediante
  anotaciones](#definición-de-atributos-de-entidades-mediante-anotaciones)

- [Mediante
  métodos](#definición-de-atributos-de-entidades-mediante-métodos)

### Definición de atributos de entidades mediante anotaciones

Una parte de los atributos de una entidad se establece decorando la
meta‑entidad con anotaciones, tal como se describe a continuación. Otra
parte de los atributos se establece incluyendo el *setter*
correspondiente en el método apropiado de la meta‑entidad, tal como se
describe en la sección [Definición de atributos mediante
métodos](#definición-de-atributos-de-entidades-mediante-métodos) de este
mismo documento.

El valor de algunos atributos se puede establecer mediante una anotación
y también mediante un setter; en esos casos, cuando el valor es
especificado con la anotación y con el setter, el valor del atributo
será el especificado con la anotación.

Las anotaciones para establecer atributos de meta‑entidades se dividen
en los siguientes grupos:

- Anotaciones básicas:

  - 

  - [EntityClass](#anotación-entityclass)[EntityCodeGen](#anotación-entitycodegen)

  - [EntityDocGen](#anotación-entitydocgen)

  - [EntityWarnings](#anotación-entitywarnings)

- Anotaciones relacionadas con las vistas (páginas):

  - [EntityTableView](#anotación-entitytableview)

  - [EntityDetailView](#anotación-entitydetailview)

  - [EntityTreeView](#anotación-entitytreeview)

  - [EntityConsoleView](#anotación-entityconsoleview)

  - [EntityMasterView](#anotación-entitymasterview)

  - [EntityViewLocation](#anotación-entityviewlocation)

  - [BooleanEnumerationReference](#anotación-booleanenumerationreference)

  - [EntityReferenceConversionValidation](#anotación-entityreferenceconversionvalidation)

  - [EntityReferenceDisplay](#anotación-entityreferencedisplay)

  - [EntityReferenceSearch](#anotación-entityreferencesearch)

- Anotaciones relacionadas con las operaciones:

  - [EntitySelectOperation](#anotación-entityselectoperation)

  - [EntityExportOperation](#anotación-entityexportoperation)

  - [EntityReportOperation](#anotación-entityreportoperation)

  - [EntityInsertOperation](#anotación-entityinsertoperation)

  - [EntityUpdateOperation](#anotación-entityupdateoperation)

  - [EntityDeleteOperation](#anotación-entitydeleteoperation)

  - [EntityHooks](#anotación-entityhooks)

- Anotaciones relacionadas con la base de datos:

  - [AbstractClass](#anotación-abstractclass)

  - [DiscriminatorValue](#anotación-discriminatorvalue)

  - [InheritanceMapping](#anotación-inheritancemapping)

  - [EntityTriggers](#anotación-entitytriggers)

#### Anotación AbstractClass

La anotación **AbstractClass** se utiliza para designar una entidad como
abstracta. Una entidad abstracta debe generar una clase abstracta. A
diferencia de las clases concretas, las clases abstractas no se pueden
instanciar. Para obtener una instancia de esta clase hay que instanciar
una clase concreta que la extienda. Esta anotación no tiene
elementos**.**

#### Anotación BooleanEnumerationReference

La anotación **BooleanEnumerationReference** se utiliza para establecer
atributos de propiedades y parámetros **BooleanEnumeration** que hacen
referencia a la entidad El único elemento de la anotación es:

- **displayType** {<u>UNSPECIFIED</u>, DROPDOWN, CHECKBOX, TOGGLE}:
  especifica el tipo de componente que se utiliza para mostrar el valor
  de la propiedad en las vistas (páginas) de consulta y registro, o del
  parámetro en las vistas (páginas) de ejecución de operaciones de
  negocio. Su valor es uno de los elementos de la enumeración
  **BooleanDisplayType**. Seleccione DROPDOWN, CHECKBOX o TOGGLE para
  utilizar una lista desplegable, una casilla de verificación o un
  interruptor de palanca, respectivamente. Las opciones CHECKBOX y
  TOGGLE solo aplican si la columna de la base de datos que corresponde
  a la propiedad no permite valores nulos (vea el elemento **nullable**
  de la Anotación **ColumnField**), o si el parámetro es requerido (vea
  el elemento **required** de la Anotación **ParameterField**).
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es DROPDOWN si la columna de la base de datos que
  corresponde a la propiedad permite valores nulos, o si el parámetro no
  es requerido; en caso contrario, el valor establecido mediante el
  método **setDefaultBooleanDisplayType** del proyecto Maestro.

#### Anotación EntityReferenceConversionValidation

La anotación **EntityReferenceConversionValidation** se utiliza para
configurar la forma en que las vistas (páginas) convierten y validan las
referencias a la entidad. Los elementos de la anotación son:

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

#### Anotación DiscriminatorValue

La anotación **DiscriminatorValue** se utiliza para especificar el valor
de la columna discriminadora (vea [Anotación
DiscriminatorColumn](#anotación-discriminatorcolumn)) que identifica la
subclase a la que pertenecen las instancias de la entidad**.** Esta
anotación tiene un único elemento, el cual se describe a continuación:

- **value**: específica el valor de la columna discriminadora que
  identifica la subclase a la que pertenecen las instancias de la
  entidad. Si la columna discriminadora es una referencia a una entidad
  que corresponde a una enumeración, entonces este valor debe ser alguna
  de las instancias definidas en la entidad referenciada.

Para información complementaria sobre la discriminación de las
instancias en una jerarquía de clases, consulte la documentación de Java
(la sección [Entity
Inheritance](https://javaee.github.io/tutorial/persistence-intro003.html#BNBQN)
del capítulo [Introduction to the Java Persistence
API](https://javaee.github.io/tutorial/persistence-intro.html#BNBPZ) de
[The Java EE Tutorial](https://javaee.github.io/tutorial/toc.html) es un
buen punto de partida).

#### Anotación EntityClass

La anotación **EntityClass** se utiliza para establecer atributos
básicos de la entidad. Los elementos de la anotación son**:**

- **catalog** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la entidad
  es, o no, parte del catálogo de **jee2**. El catálogo es un conjunto
  de tablas de la base de datos generada que contienen meta‑data de la
  aplicación. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE si la entidad es parte del catálogo; en
  caso contrario, seleccione FALSE. Alternativamente, omita el elemento
  o seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es FALSE.

- **independent** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la
  entidad es, o no, existencialmente independiente. Su valor es uno de
  los elementos de la enumeración **Kleenean**. Seleccione TRUE si la
  entidad es existencialmente independiente; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es TRUE.

- **viewType** {<u>UNSPECIFIED</u>, INDEPENDENT, MASTER_DETAIL, BOTH}:
  especifica el tipo de vistas permitido para la entidad. Su valor es
  uno de los elementos de la enumeración **EntityViewType**. Seleccione
  INDEPENDENT, MASTER_DETAIL o BOTH para permitir la generación de
  vistas independientes, maestro/detalle o ambas, respectivamente.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es INDEPENDENT si la entidad es una enumeración; de lo
  contrario, BOTH.

- **variant** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la entidad
  es, o no, una entidad variante. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE si la entidad es variante;
  en caso contrario, seleccione FALSE. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE.

- **resourceType** {<u>UNSPECIFIED</u>, CONFIGURATION, TESTING,
  OPERATION}: especifica el tipo de recurso de la entidad. Su valor es
  uno de los elementos de la enumeración **ResourceType**. Seleccione
  CONFIGURATION, TESTING u OPERATION si la entidad es de configuración,
  prueba u operación, respectivamente. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED si el tipo de recurso es
  indeterminado.

- **resourceGender** {<u>UNSPECIFIED</u>, MASCULINE, FEMININE, COMMON,
  NEUTER}: especifica el género gramatical de la entidad. Su valor es
  uno de los elementos de la enumeración **ResourceGender**. Seleccione
  MASCULINE, FEMININE, COMMON o NEUTER si la entidad es de género
  masculino, femenino, común o neutro, respectivamente.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  es NEUTER.

- **hierarchicalKey**: especifica la posición relativa de la entidad
  dentro de la jerarquía de clases a la que pertenece. Se utiliza en
  contextos donde se requiere una presentación o procesamiento ordenado.
  Cuando no se especifica, su valor será el valor del discriminador de
  la entidad (establecido mediante la anotación
  [DiscriminatorValue](#anotación-discriminatorvalue)); por lo tanto,
  este elemento necesita establecerse solo en entidades abstractas, ya
  que éstas no tienen un valor de discriminador propio.

- **helpDocument**: específica el documento incrustado de ayuda de la
  entidad. Si utiliza el generador **jee2**, puede ser una URL o un
  **iframe** que incluya la URL del documento. También se puede
  especificar un documento incrustado diferente para cada formato de
  vista de la entidad, mediante las anotaciones
  [EntityTableView](#anotación-entitytableview),
  [EntityDetailView](#anotación-entitydetailview),
  [EntityTreeView](#anotación-entitytreeview) y
  [EntityConsoleView](#anotación-entityconsoleview). Las vistas
  utilizarán el documento incrustado definido para el correspondiente
  formato de vista de la entidad, la entidad de la vista, el módulo al
  que pertenece la entidad de la vista o el proyecto maestro, buscando
  en ese orden; si ninguno de ellos está definido, no habrá un documento
  incrustado disponible para la vista. Alternativamente, el documento
  incrustado de ayuda se puede especificar mediante el método
  [setHelpDocument](#_Método_setHelpDocument_1) de la meta‑entidad.

- **helpFile**: específica la ruta y el nombre del archivo de ayuda de
  la entidad. Si utiliza el generador **jee2**, la ruta del archivo debe
  ser relativa al subdirectorio especificado mediante el atributo
  extraordinario HELP_RESOURCES_FOLDER del proyecto maestro, y cuyo
  valor por omisión es el subdirectorio `resources/help/custom-made` del
  módulo Web de la aplicación (vea el método
  [addAttribute](#método-addattribute)). Cada vista (página) de la
  entidad podría tener su propio archivo de ayuda, según lo establecido
  mediante el elemento **helpFileAutoName**. También se puede
  especificar un archivo diferente para cada formato de vista de la
  entidad, mediante las anotaciones
  [EntityTableView](#anotación-entitytableview),
  [EntityDetailView](#anotación-entitydetailview),
  [EntityTreeView](#anotación-entitytreeview) y
  [EntityConsoleView](#anotación-entityconsoleview). La vista que no
  tenga su propio archivo de ayuda utilizará el definido para el
  correspondiente formato de vista de la entidad, la entidad de la
  vista, el módulo al que pertenece la entidad de la vista o el proyecto
  maestro, buscando en ese orden; si ninguno de ellos está definido, la
  página de ayuda no estará disponible para la vista. Alternativamente,
  el nombre del archivo de ayuda se puede especificar mediante el método
  [setHelpFileName](#método-sethelpfilename) de la meta‑entidad.

- **helpFileAutoName**: especifica el método de generación automática
  del nombre del archivo de ayuda de las vistas (páginas) de la entidad.
  Su valor es uno de los elementos de la enumeración
  **HelpFileAutoName**. Seleccione DISPLAY o ENTITY para generar
  automáticamente el nombre del archivo de ayuda de las vistas con el
  nombre de la vista o con el de la entidad de la vista,
  respectivamente; alternativamente, omita el elemento o seleccione NONE
  para utilizar el valor predeterminado del atributo. Seleccione ENTITY
  para utilizar los archivos de ayuda generados por la clase utilitaria
  **WebAppHelp**. El valor predeterminado del atributo es el valor del
  elemento **helpFileAutoName** de la anotación
  [ProjectModule](#anotación-projectmodule) del módulo al que pertenece
  la entidad. El valor de este elemento también se puede especificar
  mediante el método protegido
  [setHelpFileAutoName](#método-sethelpfileautoname) de la meta‑entidad.

- **helpFileAutoType**: especifica el tipo (la extensión sin el punto)
  de los nombres de archivo de ayuda generados automáticamente. Este
  elemento solo se utiliza si el valor especificado, o determinado, para
  el elemento **helpFileAutoName** es DISPLAY o ENTITY. Su valor puede
  ser **html**, **xhtml**, **pdf**, **gif**, **jpg**, **jpeg** o
  **png**. Especifique **xhtml** para utilizar los archivos de ayuda
  generados por la clase utilitaria **WebAppHelp**. El valor
  predeterminado del atributo es el valor del elemento
  **helpFileAutoType** de la anotación
  [ProjectModule](#anotación-projectmodule) del módulo al que pertenece
  la entidad. El valor de este elemento también se puede especificar
  mediante el método protegido
  [setHelpFileAutoType](#método-sethelpfileautotype) de la meta‑entidad.

- **startWith** \[**0:2.147.483.647**\]: específica el valor de la clave
  primaria de la primera instancia definida en la meta‑entidad. Su valor
  debe ser un número entero entre 0 y 2.147.483.647. El valor
  predeterminado es 1. Para más información sobre la definición de
  instancias en la meta‑entidad, vea la sección [Definición de
  instancias](#definición-de-instancias) de este mismo documento.

#### Anotación EntityCodeGen

La anotación **EntityCodeGen** se utiliza para especificar los
generadores de código opcionales que se utilizarán para la entidad. Los
elementos de la anotación son:

- **bpi** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o no,
  generar una implementación personalizable del código BPL (Business
  Process Logic) para la entidad. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para generar una
  implementación personalizable del código BPL; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es FALSE, pero se puede cambiar
  utilizando el método **setBplImplGenEnabled** de la meta‑entidad.

- **bpl** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o no,
  generar código BPL (Business Process Logic) para la entidad. Su valor
  es uno de los elementos de la enumeración **Kleenean**. Seleccione
  TRUE para generar código BPL; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es TRUE, pero se puede cambiar utilizando el método
  [setDefaultEntityCodeGenBPL](#método-setdefaultentitycodegenbpl) del
  proyecto maestro. El valor de este elemento también se puede
  especificar mediante los métodos **setBplCodeGenEnabled** de la
  meta‑entidad y del proyecto maestro.

- **bws** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o no,
  generar código BWS (Business Web Service) para la entidad. Su valor es
  uno de los elementos de la enumeración **Kleenean**. Seleccione TRUE
  para generar código BWS; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE, pero se puede cambiar utilizando el método
  [setDefaultEntityCodeGenBWS](#método-setdefaultentitycodegenbws) del
  proyecto maestro. El valor de este elemento también se puede
  especificar mediante los métodos **setBwsCodeGenEnabled** de la
  meta‑entidad y del proyecto maestro. La generación del código BWS
  también depende del valor especificado mediante el método
  [setInternetAccessAllowed](#método-setwebservicesenabled) del proyecto
  maestro, y del elemento serviceable de la anotación
  [ProcessOperationClass](#anotación-processoperationclass) de cada
  operación de la entidad. Las aplicaciones generadas con **jee2**
  implementan los Business Web Services mediante servicios web RESTful.

- **csv** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o no,
  generar código de importación de archivos CSV para la entidad. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para generar código para importar; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es FALSE, pero se puede cambiar
  utilizando el método **setCsvCodeGenEnabled** de la meta‑entidad.

- **daf** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o no,
  generar una fachada de acceso a datos (código DAF, por las siglas en
  inglés de Data Access Façade) para la entidad. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE para generar
  una fachada; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE, pero se puede cambiar utilizando el método
  [setDefaultEntityCodeGenDAF](#método-setdefaultentitycodegendaf) del
  proyecto maestro. El valor de este elemento también se puede
  especificar mediante los métodos **setDafCodeGenEnabled** de la
  meta‑entidad y del proyecto maestro.

- **fws** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o no,
  generar código FWS (Façade Web Service) para la entidad. Su valor es
  uno de los elementos de la enumeración **Kleenean**. Seleccione TRUE
  para generar código FWS; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE, pero se puede cambiar utilizando el método
  [setDefaultEntityCodeGenFWS](#método-setdefaultentitycodegenfws) del
  proyecto maestro. El valor de este elemento también se puede
  especificar mediante los métodos **setFwsCodeGenEnabled** de la
  meta‑entidad y del proyecto maestro. La generación del código FWS
  también depende del valor especificado mediante el método
  [setInternetAccessAllowed](#método-setwebservicesenabled) del proyecto
  maestro. Las aplicaciones generadas con **jee2** implementan los
  Façade Web Services mediante servicios web RESTful.

- **gui** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o no,
  generar código GUI (Graphical User Interface) para la entidad. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para generar código GUI; en caso contrario, seleccione
  FALSE. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es TRUE, pero se puede cambiar utilizando
  el método
  [setDefaultEntityCodeGenGUI](#método-setdefaultentitycodegengui) del
  proyecto maestro. El valor de este elemento también se puede
  especificar mediante el método **setGuiCodeGenEnabled** de la
  meta‑entidad.

- **sql** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o no,
  generar código SQL para la entidad. Su valor es uno de los elementos
  de la enumeración **Kleenean**. Seleccione TRUE para generar código
  SQL; en caso contrario, seleccione FALSE. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE, pero se puede cambiar utilizando el método
  [setDefaultEntityCodeGenSQL](#método-setdefaultentitycodegensql) del
  proyecto maestro. El valor de este elemento también se puede
  especificar mediante el método **setSqlCodeGenEnabled** de la
  meta‑entidad.

- **state** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o no,
  generar código SMC (State Machine Code) para la entidad. Su valor es
  uno de los elementos de la enumeración **Kleenean**. Seleccione TRUE
  para generar código SMC; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es TRUE, pero se puede cambiar utilizando el método
  [setDefaultEntityCodeGenSMC](#método-setdefaultentitycodegensmc) del
  proyecto maestro.

- **importer:** especifica el nombre de la operación de importación de
  archivos CSV de la entidad. El valor predeterminado del atributo es
  "importar".

- **assistants:** especifica una o más clases de página para las que se
  debe generar el asistente. Su valor es una lista de elementos de la
  enumeración **DisplayClass**. Omita el elemento para no generar
  asistentes.

#### Anotación EntityDocGen

La anotación **EntityDocGen** se utiliza para especificar los
generadores de documentación opcionales que se utilizarán para la
entidad. Los elementos de la anotación son:

- **classDiagram** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe,
  o no, el diagrama de clases de la entidad. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE para generar
  el diagrama; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE.

- **customMadeClassDiagram** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica
  si el diagrama de clases de la entidad es, o no, un diagrama
  personalizado (custom-made). Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE si el diagrama es
  personalizado; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE.

- **stateDiagram** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe,
  o no, el diagrama de estados de la entidad. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE para generar
  el diagrama; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE.

- **customMadeStateDiagram** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica
  si el diagrama de estados de la entidad es, o no, un diagrama
  personalizado (custom-made). Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE si el diagrama es
  personalizado; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE.

- **insertActivityDiagram** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si
  se debe, o no, el diagrama de actividad de la operación **insert** de
  la entidad. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE para generar el diagrama; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE.

- **customMadeInsertActivityDiagram** {<u>UNSPECIFIED</u>, TRUE, FALSE}:
  indica si el diagrama de actividad de la operación **insert** de la
  entidad es, o no, un diagrama personalizado (custom-made). Su valor es
  uno de los elementos de la enumeración **Kleenean**. Seleccione TRUE
  si el diagrama es personalizado; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE.

- **updateActivityDiagram** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si
  se debe, o no, el diagrama de actividad de la operación **update** de
  la entidad. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE para generar el diagrama; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE.

- **customMadeUpdateActivityDiagram** {<u>UNSPECIFIED</u>, TRUE, FALSE}:
  indica si el diagrama de actividad de la operación **update** de la
  entidad es, o no, un diagrama personalizado (custom-made). Su valor es
  uno de los elementos de la enumeración **Kleenean**. Seleccione TRUE
  si el diagrama es personalizado; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE.

#### Anotación EntityConsoleView

La anotación **EntityConsoleView** se utiliza para controlar la
generación de las vistas (páginas) de ejecución de operaciones de
negocio de la entidad, conocidas como vistas o consolas de
procesamiento. Los elementos de la anotación son:

- **enabled** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o
  no, generar las vistas. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para generar las vistas; en
  caso contrario, seleccione FALSE. Alternativamente, omita el elemento
  o seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE si la entidad
  no es una enumeración y tiene al menos una operación de negocio
  definida; en caso contrario es FALSE. Para más información sobre la
  definición de operaciones de negocio en la meta‑entidad, vea la
  sección [Definición de operaciones de
  negocio](#definición-de-operaciones-de-negocio) de este mismo
  documento.

- **menu** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las vistas
  (páginas) generadas deben ser, o no, accesibles desde el menú
  principal de la aplicación. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE si las vistas deben ser
  accesibles desde el menú; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es TRUE si la entidad no es una enumeración; en caso
  contrario es FALSE.

- **helpDocument**: específica el documento incrustado de ayuda de las
  vistas (páginas) de procesamiento de la entidad. Si utiliza el
  generador **jee2**, puede ser una URL o un **iframe** que incluya la
  URL del documento. Las vistas utilizarán el documento incrustado
  definido para el correspondiente formato de vista de la entidad, la
  entidad de la vista, el módulo al que pertenece la entidad de la vista
  o el proyecto maestro, buscando en ese orden; si ninguno de ellos está
  definido, no habrá un documento incrustado disponible para la vista.
  El valor de este elemento también se puede especificar mediante el
  método protegido **setConsoleViewHelpDocument** de la meta‑entidad.

- **helpFile**: específica la ruta y el nombre del archivo de ayuda de
  las vistas (páginas) de procesamiento de la entidad. Si utiliza el
  generador **jee2**, la ruta del archivo debe ser relativa al
  subdirectorio especificado mediante el atributo extraordinario
  HELP_RESOURCES_FOLDER del proyecto maestro, y cuyo valor por omisión
  es el subdirectorio `resources/help/custom-made` del módulo Web de la
  aplicación (vea el método [addAttribute](#método-addattribute)). Cada
  vista de la entidad podría tener su propio archivo de ayuda, según lo
  establecido mediante el elemento **helpFileAutoName** de la anotación
  [EntityClass](#anotación-entityclass). La vista que no tenga su propio
  archivo de ayuda utilizará el definido para el correspondiente formato
  de vista de la entidad, la entidad de la vista, el módulo al que
  pertenece la entidad de la vista o el proyecto maestro, buscando en
  ese orden; si ninguno de ellos está definido, la página de ayuda no
  estará disponible para la vista. El valor de este elemento también se
  puede especificar mediante el método protegido
  **setConsoleViewHelpFileName** de la meta‑entidad.

- **headSnippet**: especifica la ruta y el nombre del snippet del
  encabezado en las vistas (páginas) de ejecución de operaciones de
  negocio de la entidad. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de **headSnippet** no
  comienza por `/resources/snippets/custom-made/`, ese prefijo se le
  agrega automáticamente. Además, los snippets deben ser archivos xhtml;
  si el valor de **headSnippet** no termina con `.xhtml`, ese sufijo se
  le agrega automáticamente. El valor de este elemento también se puede
  especificar mediante el método protegido
  **setConsoleViewHeadSnippetFileName** de la meta‑entidad.

- **easternToolbarSnippet**: especifica la ruta y el nombre del snippet
  de la barra de botones de acción *oriental* (justificada a la derecha)
  en las vistas (páginas) de ejecución de operaciones de negocio de la
  entidad. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **easternToolbarSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **easternToolbarSnippet** no termina con `.xhtml`, ese sufijo
  se le agrega automáticamente. El valor de este elemento también se
  puede especificar mediante el método protegido
  **setConsoleViewEasternToolbarSnippetFileName** de la meta‑entidad.

- **westernToolbarSnippet**: especifica la ruta y el nombre del snippet
  de la barra de botones de acción *occidental* (justificada a la
  izquierda) en las vistas (páginas) de ejecución de operaciones de
  negocio de la entidad. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **westernToolbarSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **westernToolbarSnippet** no termina con `.xhtml`, ese sufijo
  se le agrega automáticamente. El valor de este elemento también se
  puede especificar mediante el método protegido
  **setConsoleViewWesternToolbarSnippetFileName** de la meta‑entidad.

#### Anotación EntityDeleteOperation

La anotación **EntityDeleteOperation** se utiliza para establecer
atributos de la operación delete de la entidad. Los elementos de la
anotación son**:**

- **enabled** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las vistas
  (páginas) de registro deben permitir, o no, eliminar instancias de la
  entidad, es decir, eliminar filas de la tabla de la base de datos
  correspondiente a la entidad. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para permitir eliminar; en
  caso contrario, seleccione FALSE. Alternativamente, omita el elemento
  o seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE.

- **confirmation** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las
  vistas (páginas) de registro deben solicitar, o no, confirmación al
  eliminar instancias de la entidad, es decir, eliminar filas de la
  tabla de la base de datos correspondiente a la entidad. Su valor es
  uno de los elementos de la enumeración **Kleenean**. Seleccione TRUE
  para solicitar confirmación; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es el establecido con el método
  [setDatabaseOperationConfirmationRequired](#método-setdatabaseoperationconfirmationrequired)
  del proyecto maestro.

- **access** {<u>UNSPECIFIED</u>, PRIVATE, PUBLIC, PROTECTED,
  RESTRICTED}: especifica el tipo de control de acceso de la operación.
  Este elemento solo se utiliza si el valor especificado, o determinado,
  para el elemento **enabled** es TRUE. Su valor es uno de los elementos
  de la enumeración **OperationAccess**. Seleccione PRIVATE, PUBLIC,
  PROTECTED o RESTRICTED si la operación es de acceso privado, público,
  protegido o restringido, respectivamente. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  RESTRICTED. Las operaciones con <u>acceso privado</u> no pueden ser
  ejecutadas directamente por los usuarios del sistema. Son ejecutadas
  solo por otras operaciones, a través de la Interfaz de Programación
  (API). Las operaciones con <u>acceso público</u>, <u>protegido</u> y
  <u>restringido</u> si pueden ser ejecutadas directamente por los
  usuarios del sistema, a través de la Interfaz de Usuario (UI). Las
  operaciones con <u>acceso público</u> pueden ser ejecutadas por todos
  los usuarios del sistema, aun cuando no tengan autorización explícita
  para ello. Las operaciones con <u>acceso protegido</u> pueden ser
  ejecutadas por usuarios designados como súper-usuario o por usuarios
  explícitamente autorizados. Al igual que las operaciones con acceso
  protegido, las operaciones con <u>acceso restringido</u> pueden ser
  ejecutadas por usuarios designados como súper-usuario o por usuarios
  explícitamente autorizados. Además, a diferencia de las operaciones
  con acceso protegido, las operaciones personalizables con acceso
  restringido, también pueden ser ejecutadas por usuarios que no tengan
  autorización explícita, pero solo sobre las instancias de la entidad
  que sean propiedad del usuario.

- **logging** {<u>UNSPECIFIED</u>, SUCCESS, FAILURE, BOTH}: especifica
  cuando se deben registrar pistas de auditoría de la ejecución de la
  operación. Este elemento solo se utiliza si el valor especificado, o
  determinado, para el elemento **enabled** es TRUE. Su valor es uno de
  los elementos de la enumeración **OperationLogging**. Seleccione
  SUCCESS, FAILURE o BOTH si las pistas se deben registrar cuando la
  operación se ejecute exitosamente, cuando se produzca un error al
  ejecutar la operación, o en ambos casos, respectivamente.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es SUCCESS. Este elemento no se utiliza si el tipo de
  control de acceso de la operación es PRIVATE, ya que nunca se
  registran pistas de auditoría para tales operaciones.

#### Anotación EntityDetailView

La anotación **EntityDetailView** se utiliza para controlar la
generación de las vistas (páginas) de consulta y/o registro detallado de
la entidad, conocidas como **Detalles de Consulta** y/o **Detalles de
Registro**, respectivamente. Los elementos de la anotación son:

- **enabled** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o
  no, generar las vistas. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para generar las vistas; en
  caso contrario, seleccione FALSE. Alternativamente, omita el elemento
  o seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE.

- **heading** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las vistas
  Maestro/Detalle, donde la entidad es el detalle, muestran, o no, un
  encabezado con propiedades del maestro. Este elemento solo se utiliza
  si el valor especificado, o determinado, para el elemento **enabled**
  es TRUE. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE para mostrar el encabezado; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE.

- **menu** {NONE, READING, WRITING, <u>ALL</u>}: especifica el tipo de
  vistas (páginas) generadas que deben ser accesibles desde el menú
  principal de la aplicación. Su valor es uno de los elementos de la
  enumeración **ViewMenuOption**. Seleccione ALL para agregar una opción
  de menú para todas las vistas generadas, sin importar su tipo.
  Seleccione READING o WRITING para agregar una opción solo para las
  vistas de consulta o las de registro, respectivamente. Seleccione NONE
  para no agregar opciones de menú para las vistas generadas. El valor
  predeterminado del atributo es NONE.

- **inserting** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la opción
  de menú generada para la vista de registro debe, o no, abrir la página
  en modo de inserción. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Este elemento solo se utiliza si el valor
  del elemento **menu** es ALL o WRITING. Seleccione TRUE para abrir la
  página en modo de inserción; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE.

- **helpDocument**: específica el documento incrustado de ayuda de las
  vistas (páginas) de consulta y/o registro detallado de la entidad. Si
  utiliza el generador **jee2**, puede ser una URL o un **iframe** que
  incluya la URL del documento. Las vistas utilizarán el documento
  incrustado definido para el correspondiente formato de vista de la
  entidad, la entidad de la vista, el módulo al que pertenece la entidad
  de la vista o el proyecto maestro, buscando en ese orden; si ninguno
  de ellos está definido, no habrá un documento incrustado disponible
  para la vista. El valor de este elemento también se puede especificar
  mediante el método protegido **setDetailViewHelpDocument** de la
  meta‑entidad.

- **helpFile**: específica la ruta y el nombre del archivo de ayuda de
  las vistas (páginas) de consulta y/o registro detallado de la entidad.
  Si utiliza el generador **jee2**, la ruta del archivo debe ser
  relativa al subdirectorio especificado mediante el atributo
  extraordinario HELP_RESOURCES_FOLDER del proyecto maestro, y cuyo
  valor por omisión es el subdirectorio `resources/help/custom-made` del
  módulo Web de la aplicación (vea el método
  [addAttribute](#método-addattribute)). Cada vista de la entidad podría
  tener su propio archivo de ayuda, según lo establecido mediante el
  elemento **helpFileAutoName** de la anotación EntityClass. La vista
  que no tenga su propio archivo de ayuda utilizará el definido para el
  correspondiente formato de vista de la entidad, la entidad de la
  vista, el módulo al que pertenece la entidad de la vista o el proyecto
  maestro, buscando en ese orden; si ninguno de ellos está definido, la
  página de ayuda no estará disponible para la vista. El valor de este
  elemento también se puede especificar mediante el método protegido
  **setDetailViewHelpFileName** de la meta‑entidad.

- **readingViewHeadSnippet**: especifica la ruta y el nombre del snippet
  del encabezado en las vistas (páginas) de consulta detallada de la
  entidad. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingViewHeadSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewHeadSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setReadingDetailViewHeadSnippetFileName** de la meta‑entidad.

- **readingViewEasternToolbarSnippet**: especifica la ruta y el nombre
  del snippet de la barra de botones de acción *oriental* (justificada a
  la derecha) en las vistas (páginas) de consulta detallada de la
  entidad. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingViewEasternToolbarSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewEasternToolbarSnippet** no termina con `.xhtml`,
  ese sufijo se le agrega automáticamente. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setReadingDetailViewEasternToolbarSnippetFileName** de la
  meta‑entidad.

- **readingViewWesternToolbarSnippet**: especifica la ruta y el nombre
  del snippet de la barra de botones de acción *occidental* (justificada
  a la izquierda) en las vistas (páginas) de consulta detallada de la
  entidad. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingViewWesternToolbarSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewWesternToolbarSnippet** no termina con `.xhtml`,
  ese sufijo se le agrega automáticamente. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setReadingDetailViewWesternToolbarSnippetFileName** de la
  meta‑entidad.

- **writingViewHeadSnippet**: especifica la ruta y el nombre del snippet
  del encabezado en las vistas (páginas) de registro detallado de la
  entidad. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingViewHeadSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewHeadSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setWritingDetailViewHeadSnippetFileName** de la meta‑entidad.

- **writingViewEasternToolbarSnippet**: especifica la ruta y el nombre
  del snippet de la barra de botones de acción *oriental* (justificada a
  la derecha) en las vistas (páginas) de registro detallado de la
  entidad. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingViewEasternToolbarSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewEasternToolbarSnippet** no termina con `.xhtml`,
  ese sufijo se le agrega automáticamente. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setWritingDetailViewEasternToolbarSnippetFileName** de la
  meta‑entidad.

- **writingViewWesternToolbarSnippet**: especifica la ruta y el nombre
  del snippet de la barra de botones de acción *occidental* (justificada
  a la izquierda) en las vistas (páginas) de registro detallado de la
  entidad. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingViewWesternToolbarSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewWesternToolbarSnippet** no termina con `.xhtml`,
  ese sufijo se le agrega automáticamente. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setWritingDetailViewWesternToolbarSnippetFileName** de la
  meta‑entidad.

- **readingViewAboveDetailSnippet**: especifica la ruta y el nombre del
  snippet ubicado encima del detalle en las vistas (páginas) de consulta
  detallada de la entidad. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingViewAboveDetailSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewAboveDetailSnippet** no termina con `.xhtml`,
  ese sufijo se le agrega automáticamente. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setReadingDetailViewAboveDetailSnippetFileName** de la meta‑entidad.

- **readingViewBelowDetailSnippet**: especifica la ruta y el nombre del
  snippet ubicado debajo del detalle en las vistas (páginas) de consulta
  detallada de la entidad. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingViewBelowDetailSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewBelowDetailSnippet** no termina con `.xhtml`,
  ese sufijo se le agrega automáticamente. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setReadingDetailViewBelowDetailSnippetFileName** de la meta‑entidad

- **writingViewAboveDetailSnippet**: especifica la ruta y el nombre del
  snippet ubicado encima del detalle en las vistas (páginas) de registro
  detallado de la entidad. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingViewAboveDetailSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewAboveDetailSnippet** no termina con `.xhtml`,
  ese sufijo se le agrega automáticamente. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setWritingDetailViewAboveDetailSnippetFileName** de la meta‑entidad.

- **writingViewBelowDetailSnippet**: especifica la ruta y el nombre del
  snippet ubicado debajo del detalle en las vistas (páginas) de registro
  detallado de la entidad. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingViewBelowDetailSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewBelowDetailSnippet** no termina con `.xhtml`,
  ese sufijo se le agrega automáticamente. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setWritingDetailViewBelowDetailSnippetFileName** de la meta‑entidad.

#### Anotación EntityExportOperation

La anotación **EntityExportOperation** se utiliza para establecer
atributos de la operación export de la entidad. Los elementos de la
anotación son**:**

- **enabled** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las vistas
  (páginas) de consulta y/o registro deben permitir, o no, exportar el
  resultado de la consulta. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para permitir exportar; en
  caso contrario, seleccione FALSE. Alternativamente, omita el elemento
  o seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE.

- **rowsLimit** \[0:1.000.000\]: específica el número de máximo de filas
  que se deben exportar. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento **enabled** es TRUE. Su
  valor debe ser un número entero entre 0 y 1.000.000. Utilice 0 cuando
  no exista límite. El valor predeterminado es 10.000.

- **sortOption** {<u>ASC</u>, DESC}: especifica el criterio de
  ordenamiento por omisión de las filas exportadas. Este elemento solo
  se utiliza si el valor especificado, o determinado, para el elemento
  **enabled** es TRUE. Su valor es uno de los elementos de la
  enumeración **SortOption**. Seleccione ASC o DESC para exportar las
  filas ordenadas por el valor de su clave primaria, de manera
  ascendente o descendente, respectivamente. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  ASC. Este criterio de ordenamiento se utiliza solo si no se establece
  otro criterio mediante el método [setOrderBy](#método-setorderby).

#### Anotación EntityHooks

La anotación **EntityHooks** se utiliza para configurar la generación de
métodos de intercepción (hooks) en los componentes de la capa de
persistencia (Facades) de la entidad. Estos métodos permiten la
ejecución de lógica técnica o de preparación mediante interceptores de
Jakarta EE antes de las operaciones de base de datos. Los elementos de
la anotación son**:**

- **beforePersist** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe
  generar el método hook **beforePersist** en el Facade de la entidad.
  Este método se ejecuta inmediatamente antes de la operación de
  inserción (persist). Seleccione TRUE para habilitar la generación del
  hook; en caso contrario, seleccione FALSE. El valor predeterminado es
  UNSPECIFIED (equivalente a FALSE).

- **beforeMerge** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe
  generar el método hook **beforeMerge** en el Facade de la entidad.
  Este método se ejecuta inmediatamente antes de la operación de
  actualización (merge). Seleccione TRUE para habilitar la generación
  del hook; en caso contrario, seleccione FALSE. El valor predeterminado
  es UNSPECIFIED (equivalente a FALSE).

- **beforeRemove** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe
  generar el método hook **beforeRemove** en el Facade de la entidad.
  Este método se ejecuta inmediatamente antes de la operación de
  eliminación (remove). Seleccione TRUE para habilitar la generación del
  hook; en caso contrario, seleccione FALSE. El valor predeterminado es
  UNSPECIFIED (equivalente a FALSE).

#### Anotación EntityInsertOperation

La anotación **EntityInsertOperation** se utiliza para establecer
atributos de la operación insert de la entidad. Los elementos de la
anotación son**:**

- **enabled** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las vistas
  (páginas) de registro deben permitir, o no, agregar nuevas instancias
  de la entidad, es decir, insertar nuevas filas de la tabla de la base
  de datos correspondiente a la entidad. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE para
  permitir agregar; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es TRUE.

- **confirmation** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las
  vistas (páginas) de registro deben solicitar, o no, confirmación al
  agregar nuevas instancias de la entidad, es decir, insertar nuevas
  filas de la tabla de la base de datos correspondiente a la entidad. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para solicitar confirmación; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es el establecido con el método
  [setDatabaseOperationConfirmationRequired](#método-setdatabaseoperationconfirmationrequired)
  del proyecto maestro.

- **access** {<u>UNSPECIFIED</u>, PRIVATE, PUBLIC, PROTECTED,
  RESTRICTED}: especifica el tipo de control de acceso de la operación.
  Este elemento solo se utiliza si el valor especificado, o determinado,
  para el elemento **enabled** es TRUE. Su valor es uno de los elementos
  de la enumeración **OperationAccess**. Seleccione PRIVATE, PUBLIC,
  PROTECTED o RESTRICTED si la operación es de acceso privado, público,
  protegido o restringido, respectivamente. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  RESTRICTED. Las operaciones con <u>acceso privado</u> no pueden ser
  ejecutadas directamente por los usuarios del sistema. Son ejecutadas
  solo por otras operaciones, a través de la Interfaz de Programación
  (API). Las operaciones con <u>acceso público</u>, <u>protegido</u> y
  <u>restringido</u> si pueden ser ejecutadas directamente por los
  usuarios del sistema, a través de la Interfaz de Usuario (UI). Las
  operaciones con <u>acceso público</u> pueden ser ejecutadas por todos
  los usuarios del sistema, aun cuando no tengan autorización explícita
  para ello. Las operaciones con <u>acceso protegido</u> pueden ser
  ejecutadas por usuarios designados como súper-usuario o por usuarios
  explícitamente autorizados. Al igual que las operaciones con acceso
  protegido, las operaciones con <u>acceso restringido</u> pueden ser
  ejecutadas por usuarios designados como súper-usuario o por usuarios
  explícitamente autorizados. Además, a diferencia de las operaciones
  con acceso protegido, las operaciones personalizables con acceso
  restringido, también pueden ser ejecutadas por usuarios que no tengan
  autorización explícita, pero solo sobre las instancias de la entidad
  que sean propiedad del usuario.

- **logging** {<u>UNSPECIFIED</u>, SUCCESS, FAILURE, BOTH}: especifica
  cuando se deben registrar pistas de auditoría de la ejecución de la
  operación. Este elemento solo se utiliza si el valor especificado, o
  determinado, para el elemento **enabled** es TRUE. Su valor es uno de
  los elementos de la enumeración **OperationLogging**. Seleccione
  SUCCESS, FAILURE o BOTH si las pistas se deben registrar cuando la
  operación se ejecute exitosamente, cuando se produzca un error al
  ejecutar la operación, o en ambos casos, respectivamente.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es SUCCESS. Este elemento no se utiliza si el tipo de
  control de acceso de la operación es PRIVATE, ya que nunca se
  registran pistas de auditoría para tales operaciones.

#### Anotación EntityMasterView

La anotación **EntityMasterView** se utiliza para configurar la
generación de las vistas (páginas) de consulta y registro
Maestro/Detalle, en las que la entidad es el Maestro. Los elementos de
la anotación son:

- **aboveHeadingSnippet**: especifica la ruta y el nombre del snippet
  ubicado encima del encabezado del Maestro. Los snippets se deben
  agregar en el subdirectorio `resources/snippets/custom-made` del
  directorio `src/main/webapp` del módulo Web, o en algún subdirectorio
  de `resources/snippets/custom-made`; si el valor de
  **aboveHeadingSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **aboveHeadingSnippet** no termina con `.xhtml`, ese sufijo
  se le agrega automáticamente. El valor de este elemento también se
  puede especificar mediante el método protegido
  **setAboveMasterHeadingSnippetFileName** de la meta‑entidad.

- **belowHeadingSnippet**: especifica la ruta y el nombre del snippet
  ubicado debajo del encabezado del Maestro. Los snippets se deben
  agregar en el subdirectorio `resources/snippets/custom-made` del
  directorio `src/main/webapp` del módulo Web, o en algún subdirectorio
  de `resources/snippets/custom-made`; si el valor de
  **belowHeadingSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **belowHeadingSnippet** no termina con `.xhtml`, ese sufijo
  se le agrega automáticamente. El valor de este elemento también se
  puede especificar mediante el método protegido
  **setBelowMasterHeadingSnippetFileName** de la meta‑entidad.

- **insideHeadingSnippet**: especifica la ruta y el nombre del snippet
  ubicado dentro del encabezado del Maestro. Los snippets se deben
  agregar en el subdirectorio `resources/snippets/custom-made` del
  directorio `src/main/webapp` del módulo Web, o en algún subdirectorio
  de `resources/snippets/custom-made`; si el valor de
  **insideHeadingSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **insideHeadingSnippet** no termina con `.xhtml`, ese sufijo
  se le agrega automáticamente. El valor de este elemento también se
  puede especificar mediante el método protegido
  **setInsideMasterHeadingSnippetFileName** de la meta‑entidad.

Los snippets especificados mediante elementos de anotaciones
[ManyToOne](#anotación-manytoone) de propiedades que hacen referencia a
la entidad tienen precedencia sobre los especificados con esta
anotación.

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

#### Anotación EntityReportOperation

La anotación **EntityReportOperation** se utiliza para establecer
atributos de la operación report de la entidad. Los elementos de la
anotación son**:**

- **enabled** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las vistas
  (páginas) de consulta y/o registro deben permitir, o no, reportar el
  resultado de la consulta. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para permitir reportar; en
  caso contrario, seleccione FALSE. Alternativamente, omita el elemento
  o seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE.

- **rowsLimit** \[0:1.000.000\]: específica el número de máximo de filas
  que se deben reportar. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento **enabled** es TRUE. Su
  valor debe ser un número entero entre 0 y 1.000.000. Utilice 0 cuando
  no exista límite. El valor predeterminado es 10.000.

- **sortOption** {<u>ASC</u>, DESC}: especifica el criterio de
  ordenamiento por omisión de las filas reportadas. Este elemento solo
  se utiliza si el valor especificado, o determinado, para el elemento
  **enabled** es TRUE. Su valor es uno de los elementos de la
  enumeración **SortOption**. Seleccione ASC o DESC para exportar las
  filas ordenadas por el valor de su clave primaria, de manera
  ascendente o descendente, respectivamente. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  ASC. Este criterio de ordenamiento se utiliza solo si no se establece
  otro criterio mediante el método [setOrderBy](#método-setorderby).

#### Anotación EntitySelectOperation

La anotación **EntitySelectOperation** se utiliza para establecer
atributos de la operación select de la entidad. Los elementos de la
anotación son**:**

- **enabled** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si, además de
  vistas (páginas) de registro, se deben generar, o no, vistas de
  consulta de la entidad. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para generar vistas de
  consulta; en caso contrario, seleccione FALSE. Alternativamente, omita
  el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE.

- **access** {<u>UNSPECIFIED</u>, PRIVATE, PUBLIC, PROTECTED,
  RESTRICTED}: especifica el tipo de control de acceso de la operación.
  Su valor es uno de los elementos de la enumeración
  **OperationAccess**. Seleccione PRIVATE, PUBLIC, PROTECTED o
  RESTRICTED si la operación es de acceso privado, público, protegido o
  restringido, respectivamente. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es RESTRICTED. Las
  operaciones con <u>acceso privado</u> no pueden ser ejecutadas
  directamente por los usuarios del sistema. Son ejecutadas solo por
  otras operaciones, a través de la Interfaz de Programación (API). Las
  operaciones con <u>acceso público</u>, <u>protegido</u> y
  <u>restringido</u> si pueden ser ejecutadas directamente por los
  usuarios del sistema, a través de la Interfaz de Usuario (UI). Las
  operaciones con <u>acceso público</u> pueden ser ejecutadas por todos
  los usuarios del sistema, aun cuando no tengan autorización explícita
  para ello. Las operaciones con <u>acceso protegido</u> pueden ser
  ejecutadas por usuarios designados como súper-usuario o por usuarios
  explícitamente autorizados. Al igual que las operaciones con acceso
  protegido, las operaciones con <u>acceso restringido</u> pueden ser
  ejecutadas por usuarios designados como súper-usuario o por usuarios
  explícitamente autorizados. Además, a diferencia de las operaciones
  con acceso protegido, las operaciones personalizables con acceso
  restringido, también pueden ser ejecutadas por usuarios que no tengan
  autorización explícita, pero solo sobre las instancias de la entidad
  que sean propiedad del usuario.

- **onload** {<u>DEFAULT</u>, EXECUTE, PROMPT, NO_ACTION}: especifica la
  acción que las vistas de consulta y registro deben ejecutar al
  comenzar. Su valor es uno de los elementos de la enumeración
  **SelectOnloadOption**. Seleccione EXECUTE para que las vistas
  ejecuten la operación select al comenzar; seleccione PROMPT para que
  las vistas soliciten criterios de búsqueda al comenzar; seleccione
  NO_ACTION para no ejecutar ninguna de las acciones anteriores (la
  opción NO_ACTION suele utilizarse si la vista incluye un snippet para
  suministrar criterios de búsqueda para la consulta como, por ejemplo,
  el snippet genérico `Constants.QUICK_FILTER_SNIPPET`).
  Alternativamente, omita el elemento o seleccione DEFAULT para utilizar
  el valor predeterminado del atributo. Si la entidad representa una
  enumeración, entonces el valor predeterminado del atributo es EXECUTE;
  de lo contrario, si la vista incluye un snippet para suministrar
  criterios de búsqueda (vea el elemento **quickFilter** de la anotación
  [EntityTableView](#anotación-entitytableview)), el valor
  predeterminado del atributo es NO_ACTION; en los demás casos, el valor
  predeterminado del atributo es PROMPT.

- **rowsLimit** \[0:10.000\]: específica el número de máximo de filas
  que se deben seleccionar. Su valor debe ser un número entero entre 0 y
  10.000. Utilice 0 cuando no exista límite. El valor predeterminado es
  100.

- **sortOption** {<u>ASC</u>, DESC}: especifica el criterio de
  ordenamiento por omisión de las filas que muestra la vista. Su valor
  es uno de los elementos de la enumeración **SortOption**. Seleccione
  ASC o DESC para mostrar las filas ordenadas por el valor de su clave
  primaria, de manera ascendente o descendente, respectivamente.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es ASC. Este criterio de ordenamiento se utiliza solo si
  no se establece otro criterio mediante el método
  [setOrderBy](#método-setorderby).

#### Anotación EntityTableView

La anotación **EntityTableView** se utiliza para controlar la generación
de las vistas (páginas) de consulta y/o registro tabular de la entidad,
conocidas como **Tablas de Consulta** y/o **Tablas de Registro**,
respectivamente. Los elementos de la anotación son**:**

- **enabled** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o
  no, generar las vistas. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para generar las vistas; en
  caso contrario, seleccione FALSE. Alternativamente, omita el elemento
  o seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE.

- **inserts** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las vistas
  deben permitir, o no, agregar nuevas instancias de la entidad, es
  decir, insertar nuevas filas a la tabla de la base de datos
  correspondiente a la entidad. Este elemento solo se utiliza si el
  valor especificado, o determinado, para el elemento **enabled** es
  TRUE. Su valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para permitir agregar; en caso contrario, seleccione
  FALSE. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es TRUE.

- **updates** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las vistas
  deben permitir, o no, modificar instancias de la entidad, es decir,
  actualizar filas de la tabla de la base de datos correspondiente a la
  entidad. Este elemento solo se utiliza si el valor especificado, o
  determinado, para el elemento **enabled** es TRUE. Su valor es uno de
  los elementos de la enumeración **Kleenean**. Seleccione TRUE para
  permitir modificar; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es TRUE.

- **deletes** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las vistas
  deben permitir, o no, eliminar instancias de la entidad, es decir,
  eliminar filas de la tabla de la base de datos correspondiente a la
  entidad. Este elemento solo se utiliza si el valor especificado, o
  determinado, para el elemento **enabled** es TRUE. Su valor es uno de
  los elementos de la enumeración **Kleenean**. Seleccione TRUE para
  permitir eliminar; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es TRUE.

- **heading** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las vistas
  Maestro/Detalle, donde la entidad es el detalle, muestran, o no, un
  encabezado con propiedades del maestro. Este elemento solo se utiliza
  si el valor especificado, o determinado, para el elemento **enabled**
  es TRUE. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE para mostrar el encabezado; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE.

- **quickFilter** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las
  vistas generadas incluyen, o no, un snippet para suministrar criterios
  de búsqueda. Este elemento solo se utiliza si se especificó la ruta
  del snippet mediante el método
  [setProjectFilterSnippetPath](#método-setprojectfiltersnippetpath) o
  si la entidad tiene una clave de negocio (vea la anotación
  [BusinessKey](#anotación-businesskey)) y/o una propiedad nombre (vea
  la anotación [NameProperty](#anotación-nameproperty)), en cuyo caso se
  incluye el snippet predeterminado `Constants.QUICK_FILTER_SNIPPET`. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para incluir el snippet; en caso contrario, seleccione
  FALSE. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es FALSE.

- **rowsLimit** \[5:1000\]: específica el máximo número de filas por
  página que muestra la vista. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento **enabled** es TRUE. Su
  valor debe ser un número entero entre 5 y 1000. El valor
  predeterminado es 100.

- **rows** \[5:**rowsLimit**\]: específica el número inicial de filas
  por página que muestra la vista. Este elemento solo se utiliza si el
  valor especificado, o determinado, para el elemento **enabled** es
  TRUE. Su valor debe ser un número entero entre 5 y el valor del
  elemento **rowsLimit**. El valor predeterminado es 10.

- **responsiveMode** {<u>UNSPECIFIED</u>, AUTO, NONE, PRIORITY, REFLOW}:
  especifica el modo responsive de la tabla. Su valor es uno de los
  elementos de la enumeración **TableResponsiveMode**. Seleccione AUTO o
  PRIORITY para mostrar las columnas de la tabla dependiendo de su
  prioridad, según el tamaño de la pantalla; la diferencia entre estas
  opciones es que, especificando AUTO, la prioridad de las columnas se
  determina de manera automática. Seleccione REFLOW para mostrar todas
  las columnas, apiladas o no, según el tamaño de la pantalla.
  Seleccione NONE para que la tabla no sea responsive. Omita el elemento
  o seleccione UNSPECIFIED para que se utilice el valor establecido
  mediante el método **setDefaultEntityTableViewResponsiveMode** del
  meta-proyecto, cuyo valor inicial es AUTO.

- **menu** {NONE, READING, WRITING, <u>ALL</u>}: especifica el tipo de
  vistas (páginas) generadas que deben ser accesibles desde el menú
  principal de la aplicación. Su valor es uno de los elementos de la
  enumeración **ViewMenuOption**. Seleccione ALL para agregar una opción
  de menú para todas las vistas generadas, sin importar su tipo.
  Seleccione READING o WRITING para agregar una opción solo para las
  vistas de consulta o las de registro, respectivamente. Seleccione NONE
  para no agregar opciones de menú para las vistas generadas. El valor
  predeterminado del atributo es ALL.

- **helpDocument**: específica el documento incrustado de ayuda de las
  vistas (páginas) de consulta y/o registro tabular de la entidad. Si
  utiliza el generador **jee2**, puede ser una URL o un **iframe** que
  incluya la URL del documento. Las vistas utilizarán el documento
  incrustado definido para el correspondiente formato de vista de la
  entidad, la entidad de la vista, el módulo al que pertenece la entidad
  de la vista o el proyecto maestro, buscando en ese orden; si ninguno
  de ellos está definido, no habrá un documento incrustado disponible
  para la vista. El valor de este elemento también se puede especificar
  mediante el método protegido **setTableViewHelpDocument** de la
  meta‑entidad.

- **helpFile**: específica la ruta y el nombre del archivo de ayuda de
  las vistas (páginas) de consulta y/o registro tabular de la entidad.
  Si utiliza el generador **jee2**, la ruta del archivo debe ser
  relativa al subdirectorio especificado mediante el atributo
  extraordinario HELP_RESOURCES_FOLDER del proyecto maestro, y cuyo
  valor por omisión es el subdirectorio `resources/help/custom-made` del
  módulo Web de la aplicación (vea el método
  [addAttribute](#método-addattribute)). Cada vista de la entidad podría
  tener su propio archivo de ayuda, según lo establecido mediante el
  elemento **helpFileAutoName** de la anotación
  [EntityClass](#anotación-entityclass). La vista que no tenga su propio
  archivo de ayuda utilizará el definido para el correspondiente formato
  de vista de la entidad, la entidad de la vista, el módulo al que
  pertenece la entidad de la vista o el proyecto maestro, buscando en
  ese orden; si ninguno de ellos está definido, la página de ayuda no
  estará disponible para la vista. El valor de este elemento también se
  puede especificar mediante el método protegido
  **setTableViewHelpFileName** de la meta‑entidad.

- **readingViewHeadSnippet**: especifica la ruta y el nombre del snippet
  del encabezado en las vistas (páginas) de consulta tabular de la
  entidad. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingViewHeadSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewHeadSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setReadingTableViewHeadSnippetFileName** de la meta‑entidad.

- **readingViewEasternToolbarSnippet**: especifica la ruta y el nombre
  del snippet de la barra de botones de acción *oriental* (justificada a
  la derecha) en las vistas (páginas) de consulta tabular de la entidad.
  Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingViewEasternToolbarSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewEasternToolbarSnippet** no termina con `.xhtml`,
  ese sufijo se le agrega automáticamente. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setReadingTableViewEasternToolbarSnippetFileName** de la
  meta‑entidad.

- **readingViewWesternToolbarSnippet**: especifica la ruta y el nombre
  del snippet de la barra de botones de acción *occidental* (justificada
  a la izquierda) en las vistas (páginas) de consulta tabular de la
  entidad. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingViewWesternToolbarSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewWesternToolbarSnippet** no termina con `.xhtml`,
  ese sufijo se le agrega automáticamente. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setReadingTableViewWesternToolbarSnippetFileName** de la
  meta‑entidad.

- **writingViewHeadSnippet**: especifica la ruta y el nombre del snippet
  del encabezado en las vistas (páginas) de registro tabular de la
  entidad. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingViewHeadSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewHeadSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setWritingTableViewHeadSnippetFileName** de la meta‑entidad.

- **writingViewEasternToolbarSnippet**: especifica la ruta y el nombre
  del snippet de la barra de botones de acción *oriental* (justificada a
  la derecha) en las vistas (páginas) de registro tabular de la entidad.
  Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingViewEasternToolbarSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewEasternToolbarSnippet** no termina con `.xhtml`,
  ese sufijo se le agrega automáticamente. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setWritingTableViewEasternToolbarSnippetFileName** de la
  meta‑entidad.

- **writingViewWesternToolbarSnippet**: especifica la ruta y el nombre
  del snippet de la barra de botones de acción *occidental* (justificada
  a la izquierda) en las vistas (páginas) de registro tabular de la
  entidad. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingViewWesternToolbarSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewWesternToolbarSnippet** no termina con `.xhtml`,
  ese sufijo se le agrega automáticamente. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setWritingTableViewWesternToolbarSnippetFileName** de la
  meta‑entidad.

- **readingViewAboveTableSnippet**: especifica la ruta y el nombre del
  snippet ubicado encima de la tabla en las vistas (páginas) de consulta
  tabular de la entidad. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingViewAboveTableSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewAboveTableSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setReadingTableViewAboveTableSnippetFileName** de la meta‑entidad.
  Si no se especifica el valor de este elemento ni el de
  **writingViewAboveTableSnippet**, y si la entidad no representa una
  enumeración y tiene una clave de negocio (vea la anotación
  [BusinessKey](#anotación-businesskey)) y/o una propiedad nombre (vea
  la anotación [NameProperty](#anotación-nameproperty)), entonces se
  utiliza el snippet predeterminado para suministrar criterios de
  búsqueda en las vistas de las entidades del proyecto maestro (vea el
  método
  [setProjectFilterSnippetPath](#método-setprojectfiltersnippetpath)).

- **readingViewBelowTableSnippet**: especifica la ruta y el nombre del
  snippet ubicado debajo de la tabla en las vistas (páginas) de consulta
  tabular de la entidad. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingViewBelowTableSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewBelowTableSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setReadingTableViewBelowTableSnippetFileName** de la meta‑entidad.

- **readingViewRowActionSnippet**: especifica la ruta y el nombre del
  snippet de la columna de botones de acción de las filas de la tabla en
  las vistas (páginas) de consulta tabular de la entidad. Los snippets
  se deben agregar en el subdirectorio `resources/snippets/custom-made`
  del directorio `src/main/webapp` del módulo Web, o en algún
  subdirectorio de `resources/snippets/custom-made`; si el valor de
  **readingViewRowActionSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewRowActionSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setReadingTableViewRowActionSnippetFileName** de la meta‑entidad.

- **readingViewRowStatusSnippet**: especifica la ruta y el nombre del
  snippet de la columna de iconos de estado de las filas de la tabla en
  las vistas (páginas) de consulta tabular de la entidad. Los snippets
  se deben agregar en el subdirectorio `resources/snippets/custom-made`
  del directorio `src/main/webapp` del módulo Web, o en algún
  subdirectorio de `resources/snippets/custom-made`; si el valor de
  **readingViewRowStatusSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewRowStatusSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setReadingTableViewRowStatusSnippetFileName** de la meta‑entidad.

- **readingViewRowNumberSnippet**: especifica la ruta y el nombre del
  snippet de la columna de números de secuencia de las filas de la tabla
  en las vistas (páginas) de consulta tabular de la entidad. Los
  snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingViewRowNumberSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewRowNumberSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setReadingTableViewRowNumberSnippetFileName** de la meta‑entidad.

- **writingViewAboveTableSnippet**: especifica la ruta y el nombre del
  snippet ubicado encima de la tabla en las vistas (páginas) de registro
  tabular de la entidad. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingViewAboveTableSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewAboveTableSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setWritingTableViewAboveTableSnippetFileName** de la meta‑entidad.
  Si no se especifica el valor de este elemento ni el de
  **readingViewAboveTableSnippet**, y si la entidad no representa una
  enumeración y tiene una clave de negocio (vea la anotación
  [BusinessKey](#anotación-businesskey)) y/o una propiedad nombre (vea
  la anotación [NameProperty](#anotación-nameproperty)), entonces se
  utiliza el snippet predeterminado para suministrar criterios de
  búsqueda en las vistas de las entidades del proyecto maestro (vea el
  método
  [setProjectFilterSnippetPath](#método-setprojectfiltersnippetpath)).

- **writingViewBelowTableSnippet**: especifica la ruta y el nombre del
  snippet ubicado debajo de la tabla en las vistas (páginas) de registro
  tabular de la entidad. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingViewBelowTableSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewBelowTableSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setWritingTableViewBelowTableSnippetFileName** de la meta‑entidad.

- **writingViewRowActionSnippet**: especifica la ruta y el nombre del
  snippet de la columna de botones de acción de las filas de la tabla en
  las vistas (páginas) de registro tabular de la entidad. Los snippets
  se deben agregar en el subdirectorio `resources/snippets/custom-made`
  del directorio `src/main/webapp` del módulo Web, o en algún
  subdirectorio de `resources/snippets/custom-made`; si el valor de
  **writingViewRowActionSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewRowActionSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setWritingTableViewRowActionSnippetFileName** de la meta‑entidad.

- **writingViewRowStatusSnippet**: especifica la ruta y el nombre del
  snippet de la columna de iconos de estado de las filas de la tabla en
  las vistas (páginas) de registro tabular de la entidad. Los snippets
  se deben agregar en el subdirectorio `resources/snippets/custom-made`
  del directorio `src/main/webapp` del módulo Web, o en algún
  subdirectorio de `resources/snippets/custom-made`; si el valor de
  **writingViewRowStatusSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewRowStatusSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setWritingTableViewRowStatusSnippetFileName** de la meta‑entidad.

- **writingViewRowNumberSnippet**: especifica la ruta y el nombre del
  snippet de la columna de números de secuencia de las filas de la tabla
  en las vistas (páginas) de registro tabular de la entidad. Los
  snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingViewRowNumberSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewRowNumberSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setWritingTableViewRowNumberSnippetFileName** de la meta‑entidad.

#### Anotación EntityTreeView

La anotación **EntityTreeView** se utiliza para controlar la generación
de las vistas (páginas) de consulta y/o registro jerárquico de la
entidad, conocidas como **Árboles de Consulta** y/o **Árboles de
Registro**, respectivamente. Solo aplica si la entidad es jerárquica, es
decir, tiene una relación de varios-a-uno con ella misma y la propiedad
que establece tal relación ha sido designada como propiedad padre (vea
[Anotación ParentProperty](#anotación-parentproperty)**)**. Los
elementos de la anotación son:

- **enabled** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o
  no, generar las vistas. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para generar las vistas; en
  caso contrario, seleccione FALSE. Alternativamente, omita el elemento
  o seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es FALSE.

- **menu** {<u>NONE</u>, READING, WRITING, ALL}: especifica el tipo de
  vistas (páginas) generadas que deben ser accesibles desde el menú
  principal de la aplicación. Su valor es uno de los elementos de la
  enumeración **ViewMenuOption**. Seleccione ALL para agregar una opción
  de menú para todas las vistas generadas, sin importar su tipo.
  Seleccione READING o WRITING para agregar una opción solo para las
  vistas de consulta o las de registro, respectivamente. Seleccione NONE
  para no agregar opciones de menú para las vistas generadas. El valor
  predeterminado del atributo es NONE.

- **rootLimit** \[5:1000\]: específica el máximo número de nodos raíz
  (sin nodo superior) que muestra la vista. Este elemento solo se
  utiliza si el valor especificado, o determinado, para el elemento
  **enabled** es TRUE. Su valor debe ser un número entero entre 5
  y 1000. El valor predeterminado es 100.

- **branchLimit** \[5:1000\]: específica el máximo número de nodos por
  rama que muestra la vista. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento **enabled** es TRUE. Su
  valor debe ser un número entero entre 5 y 1000. El valor
  predeterminado es 100.

- **helpDocument**: específica el documento incrustado de ayuda de las
  vistas (páginas) de consulta y/o registro jerárquico de la entidad. Si
  utiliza el generador **jee2**, puede ser una URL o un **iframe** que
  incluya la URL del documento. Las vistas utilizarán el documento
  incrustado definido para el correspondiente formato de vista de la
  entidad, la entidad de la vista, el módulo al que pertenece la entidad
  de la vista o el proyecto maestro, buscando en ese orden; si ninguno
  de ellos está definido, no habrá un documento incrustado disponible
  para la vista. El valor de este elemento también se puede especificar
  mediante el método protegido **setTreeViewHelpDocument** de la
  meta‑entidad.

- **helpFile**: específica la ruta y el nombre del archivo de ayuda de
  las vistas (páginas) de consulta y/o registro jerárquico de la
  entidad. Si utiliza el generador **jee2**, la ruta del archivo debe
  ser relativa al subdirectorio especificado mediante el atributo
  extraordinario HELP_RESOURCES_FOLDER del proyecto maestro, y cuyo
  valor por omisión es el subdirectorio `resources/help/custom-made` del
  módulo Web de la aplicación (vea el método
  [addAttribute](#método-addattribute)). Cada vista de la entidad podría
  tener su propio archivo de ayuda, según lo establecido mediante el
  elemento **helpFileAutoName** de la anotación
  [EntityClass](#anotación-entityclass). La vista que no tenga su propio
  archivo de ayuda utilizará el definido para el correspondiente formato
  de vista de la entidad, la entidad de la vista, el módulo al que
  pertenece la entidad de la vista o el proyecto maestro, buscando en
  ese orden; si ninguno de ellos está definido, la página de ayuda no
  estará disponible para la vista. El valor de este elemento también se
  puede especificar mediante el método protegido
  **setTreeViewHelpFileName** de la meta‑entidad.

- **readingViewHeadSnippet**: especifica la ruta y el nombre del snippet
  del encabezado en las vistas (páginas) de consulta jerárquica de la
  entidad. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingViewHeadSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewHeadSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setReadingTreeViewHeadSnippetFileName** de la meta‑entidad.

- **readingViewEasternToolbarSnippet**: especifica la ruta y el nombre
  del snippet de la barra de botones de acción *oriental* (justificada a
  la derecha) en las vistas (páginas) de consulta jerárquica de la
  entidad. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingViewEasternToolbarSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewEasternToolbarSnippet** no termina con `.xhtml`,
  ese sufijo se le agrega automáticamente. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setReadingTreeViewEasternToolbarSnippetFileName** de la
  meta‑entidad.

- **readingViewWesternToolbarSnippet**: especifica la ruta y el nombre
  del snippet de la barra de botones de acción *occidental* (justificada
  a la izquierda) en las vistas (páginas) de consulta jerárquica de la
  entidad. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingViewWesternToolbarSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewWesternToolbarSnippet** no termina con `.xhtml`,
  ese sufijo se le agrega automáticamente. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setReadingTreeViewWesternToolbarSnippetFileName** de la
  meta‑entidad.

- **writingViewHeadSnippet**: especifica la ruta y el nombre del snippet
  del encabezado en las vistas (páginas) de registro jerárquico de la
  entidad. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingViewHeadSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewHeadSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setWritingTreeViewHeadSnippetFileName** de la meta‑entidad.

- **writingViewEasternToolbarSnippet**: especifica la ruta y el nombre
  del snippet de la barra de botones de acción *oriental* (justificada a
  la derecha) en las vistas (páginas) de registro jerárquico de la
  entidad. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingViewEasternToolbarSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewEasternToolbarSnippet** no termina con `.xhtml`,
  ese sufijo se le agrega automáticamente. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setWritingTreeViewEasternToolbarSnippetFileName** de la
  meta‑entidad.

- **writingViewWesternToolbarSnippet**: especifica la ruta y el nombre
  del snippet de la barra de botones de acción *occidental* (justificada
  a la izquierda) en las vistas (páginas) de registro jerárquico de la
  entidad. Los snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingViewWesternToolbarSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewWesternToolbarSnippet** no termina con `.xhtml`,
  ese sufijo se le agrega automáticamente. El valor de este elemento
  también se puede especificar mediante el método protegido
  **setWritingTreeViewWesternToolbarSnippetFileName** de la
  meta‑entidad.

- **readingViewAboveTreeSnippet**: especifica la ruta y el nombre del
  snippet ubicado encima del árbol en las vistas (páginas) de consulta
  jerárquica de la entidad. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingViewAboveTreeSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewAboveTreeSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setReadingTreeViewAboveTreeSnippetFileName** de la meta‑entidad.

- **readingViewBelowTreeSnippet**: especifica la ruta y el nombre del
  snippet ubicado debajo del árbol en las vistas (páginas) de consulta
  jerárquica de la entidad. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **readingViewBelowTreeSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **readingViewBelowTreeSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setReadingTreeViewBelowTreeSnippetFileName** de la meta‑entidad

- **writingViewAboveTreeSnippet**: especifica la ruta y el nombre del
  snippet ubicado encima del árbol en las vistas (páginas) de registro
  jerárquico de la entidad. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingViewAboveTreeSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewAboveTreeSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setWritingTreeViewAboveTreeSnippetFileName** de la meta‑entidad.

- **writingViewBelowTreeSnippet**: especifica la ruta y el nombre del
  snippet ubicado debajo del árbol en las vistas (páginas) de registro
  jerárquico de la entidad. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de
  **writingViewBelowTreeSnippet** no comienza por
  `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **writingViewBelowTreeSnippet** no termina con `.xhtml`, ese
  sufijo se le agrega automáticamente. El valor de este elemento también
  se puede especificar mediante el método protegido
  **setWritingTreeViewBelowTreeSnippetFileName** de la meta‑entidad.

#### Anotación EntityTriggers

La anotación **EntityTriggers** se utiliza para configurar la generación
de disparadores (triggers) de la tabla de la base de datos
correspondiente a la entidad. Los elementos de la anotación son**:**

- **beforeValue** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si los
  triggers before insert row y before update row deben, o no, ejecutar
  la función **before_value** antes de asignar el valor por omisión a
  las columnas de la tabla. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para ejecutar la función; en
  caso contrario, seleccione FALSE. Alternativamente, omita el elemento
  o seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es FALSE.

- **afterValue** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si los
  triggers before insert row y before update row deben, o no, ejecutar
  la función **after_value** después de asignar el valor por omisión a
  las columnas de la tabla. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para ejecutar la función; en
  caso contrario, seleccione FALSE. Alternativamente, omita el elemento
  o seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es FALSE.

- **beforeCheck** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si los
  triggers before insert row y before update row deben, o no, ejecutar
  la función **before_check** antes de comprobar las restricciones
  (check constraints) de la tabla. Su valor es uno de los elementos de
  la enumeración **Kleenean**. Seleccione TRUE para ejecutar la función;
  en caso contrario, seleccione FALSE. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE.

- **afterCheck** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si los
  triggers before insert row y before update row deben, o no, ejecutar
  la función **after_check** después de comprobar las restricciones
  (check constraints) de la tabla. Su valor es uno de los elementos de
  la enumeración **Kleenean**. Seleccione TRUE para ejecutar la función;
  en caso contrario, seleccione FALSE. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE.

#### Anotación EntityUpdateOperation

La anotación **EntityUpdateOperation** se utiliza para establecer
atributos de la operación update de la entidad. Los elementos de la
anotación son**:**

- **enabled** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las vistas
  (páginas) de registro deben permitir, o no, modificar instancias de la
  entidad, es decir, actualizar filas de la tabla de la base de datos
  correspondiente a la entidad. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para permitir modificar; en
  caso contrario, seleccione FALSE. Alternativamente, omita el elemento
  o seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE.

- **confirmation** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las
  vistas (páginas) de registro deben solicitar, o no, confirmación al
  modificar instancias de la entidad, es decir, actualizar filas de la
  tabla de la base de datos correspondiente a la entidad. Su valor es
  uno de los elementos de la enumeración **Kleenean**. Seleccione TRUE
  para solicitar confirmación; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es el establecido con el método
  [setDatabaseOperationConfirmationRequired](#método-setdatabaseoperationconfirmationrequired)
  del proyecto maestro.

- **access** {<u>UNSPECIFIED</u>, PRIVATE, PUBLIC, PROTECTED,
  RESTRICTED}: especifica el tipo de control de acceso de la operación.
  Este elemento solo se utiliza si el valor especificado, o determinado,
  para el elemento **enabled** es TRUE. Su valor es uno de los elementos
  de la enumeración **OperationAccess**. Seleccione PRIVATE, PUBLIC,
  PROTECTED o RESTRICTED si la operación es de acceso privado, público,
  protegido o restringido, respectivamente. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  RESTRICTED. Las operaciones con <u>acceso privado</u> no pueden ser
  ejecutadas directamente por los usuarios del sistema. Son ejecutadas
  solo por otras operaciones, a través de la Interfaz de Programación
  (API). Las operaciones con <u>acceso público</u>, <u>protegido</u> y
  <u>restringido</u> si pueden ser ejecutadas directamente por los
  usuarios del sistema, a través de la Interfaz de Usuario (UI). Las
  operaciones con <u>acceso público</u> pueden ser ejecutadas por todos
  los usuarios del sistema, aun cuando no tengan autorización explícita
  para ello. Las operaciones con <u>acceso protegido</u> pueden ser
  ejecutadas por usuarios designados como súper-usuario o por usuarios
  explícitamente autorizados. Al igual que las operaciones con acceso
  protegido, las operaciones con <u>acceso restringido</u> pueden ser
  ejecutadas por usuarios designados como súper-usuario o por usuarios
  explícitamente autorizados. Además, a diferencia de las operaciones
  con acceso protegido, las operaciones personalizables con acceso
  restringido, también pueden ser ejecutadas por usuarios que no tengan
  autorización explícita, pero solo sobre las instancias de la entidad
  que sean propiedad del usuario.

- **logging** {<u>UNSPECIFIED</u>, SUCCESS, FAILURE, BOTH}: especifica
  cuando se deben registrar pistas de auditoría de la ejecución de la
  operación. Este elemento solo se utiliza si el valor especificado, o
  determinado, para el elemento **enabled** es TRUE. Su valor es uno de
  los elementos de la enumeración **OperationLogging**. Seleccione
  SUCCESS, FAILURE o BOTH si las pistas se deben registrar cuando la
  operación se ejecute exitosamente, cuando se produzca un error al
  ejecutar la operación, o en ambos casos, respectivamente.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es SUCCESS. Este elemento no se utiliza si el tipo de
  control de acceso de la operación es PRIVATE, ya que nunca se
  registran pistas de auditoría para tales operaciones.

#### Anotación EntityViewLocation

La anotación **EntityViewLocation** se utiliza para configurar la URL de
las vistas (páginas) de la entidad. Los elementos de la anotación son:

- **origin**: consta del protocolo, el nombre o dirección IP del
  servidor y el número de puerto.

> Por ejemplo, **http://86.48.31.84:8080**.
>
> Este elemento solo tiene efecto si el proyecto generado puede utilizar
> vistas (páginas) de otros proyectos. Utilice el método
> [setMultiApplication](#método-setmultiapplication) del proyecto
> maestro para permitir el uso de vistas de otros proyectos.
>
> Si este elemento se omite o está en blanco, que es su valor por
> omisión, entonces se utiliza el origen de la aplicación generada. El
> valor de este elemento también se puede especificar mediante los
> métodos **setApplicationOrigin** de la meta‑entidad y del proyecto
> maestro.

- **application**: corresponde a la raíz de contexto de la aplicación
  que contiene las vistas (páginas).

> Por ejemplo, en la URL,
> **http://86.48.31.84:8080/showcase102-web/faces/views/base/crop/
> procesamiento/recursos/control/acceso/Usuario34.xhtml**, su valor
> sería **showcase102-web**.
>
> Este elemento solo tiene efecto si el proyecto generado puede utilizar
> vistas (páginas) de otros proyectos. Utilice el método
> [setMultiApplication](#método-setmultiapplication) del proyecto
> maestro para permitir el uso de vistas de otros proyectos.
>
> Si este elemento se omite o está en blanco, que es su valor por
> omisión, entonces se utiliza la raíz de contexto de la aplicación
> generada. El valor de este elemento también se puede especificar
> mediante los métodos **setApplicationContextRoot** de la meta‑entidad
> y del proyecto maestro.

- **consolePath**: corresponde a la parte intermedia del path de las
  vistas (páginas) de procesamiento.

> Por ejemplo, en la URL,
> **http://86.48.31.84:8080/showcase102-web/faces/views/base/crop/
> procesamiento/recursos/control/acceso/Usuario34.xhtml**, su valor
> sería **faces/views/base/
> crop/procesamiento/recursos/control/acceso**.
>
> Si este elemento se omite o está en blanco, que es su valor por
> omisión, entonces se utiliza el path del subdirectorio correspondiente
> al paquete que contiene la vista, cuyo valor predeterminado es
> **faces/views/base/crop/procesamiento**. El valor de este elemento
> también se puede especificar mediante los métodos
> **setApplicationConsolePath** de la meta‑entidad y del proyecto
> maestro.

- **readingPath**: corresponde a la parte intermedia del path de las
  vistas (páginas) de consulta.

> Por ejemplo, en la URL,
> **http://86.48.31.84:8080/showcase102-web/faces/views/base/crop/
> consulta/recursos/control/acceso/Usuario11.xhtml**, su valor sería
> **faces/views/base/crop/**
> **consulta**<!-- -->**/recursos/control/acceso**.
>
> Si este elemento se omite o está en blanco, que es su valor por
> omisión, entonces se utiliza el path del subdirectorio correspondiente
> al paquete que contiene la vista, cuyo valor predeterminado es
> **faces/views/base/crop/consulta**. El valor de este elemento también
> se puede especificar mediante los métodos
> **setApplicationReadingPath** de la meta‑entidad y del proyecto
> maestro.

- **writingPath**: corresponde a la parte intermedia del path de las
  vistas (páginas) de registro.

> Por ejemplo, en la URL,
> **http://86.48.31.84:8080/showcase102-web/faces/views/base/crop/
> registro/recursos/control/acceso/Usuario34.xhtml**, su valor sería
> **faces/views/base/crop/** **registro/recursos/control/acceso**.
>
> Si este elemento se omite o está en blanco, que es su valor por
> omisión, entonces se utiliza el path del subdirectorio correspondiente
> al paquete que contiene la vista, cuyo valor predeterminado es
> **faces/views/base/crop/registro**. El valor de este elemento también
> se puede especificar mediante los métodos
> **setApplicationWritingPath** de la meta‑entidad y del proyecto
> maestro.

#### Anotación EntityWarnings

La anotación **EntityWarnings** se utiliza para controlar la emisión de
mensajes de advertencia al construir y generar la aplicación. Los
elementos de la anotación son:

- **enabled** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o
  no, emitir mensajes de advertencia. Su valor es uno de los elementos
  de la enumeración **Kleenean**. Seleccione TRUE para emitir los
  mensajes; en caso contrario, seleccione FALSE. Alternativamente, omita
  el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE.

- **aboutBusinessKey** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se
  debe, o no, emitir mensajes de advertencia acerca de la clave de
  negocio de la entidad. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento enabled es TRUE. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para emitir los mensajes; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es TRUE.

- **aboutDiscriminatorProperty** {<u>UNSPECIFIED</u>, TRUE, FALSE}:
  indica si se debe, o no, emitir mensajes de advertencia acerca de la
  columna discriminadora de la entidad. Este elemento solo se utiliza si
  el valor especificado, o determinado, para el elemento enabled es
  TRUE. Su valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para emitir los mensajes; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es TRUE.

- **aboutPropertiesWithoutSection** {<u>UNSPECIFIED</u>, TRUE, FALSE}:
  indica si se debe, o no, emitir mensajes de advertencia acerca de
  propiedades de la entidad que no pertenecen a alguna sección. Este
  elemento solo se utiliza si el valor especificado, o determinado, para
  el elemento enabled es TRUE. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para emitir los mensajes; en
  caso contrario, seleccione FALSE. Alternativamente, omita el elemento
  o seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE.

- **aboutTreeView** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se
  debe, o no, emitir mensajes de advertencia acerca de las vistas
  (páginas) de consulta y/o registro jerárquico de la entidad. Este
  elemento solo se utiliza si el valor especificado, o determinado, para
  el elemento enabled es TRUE. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para emitir los mensajes; en
  caso contrario, seleccione FALSE. Alternativamente, omita el elemento
  o seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE.

- **aboutTriggers** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se
  debe, o no, emitir mensajes de advertencia acerca de los disparadores
  de la entidad. Este elemento solo se utiliza si el valor especificado,
  o determinado, para el elemento enabled es TRUE. Su valor es uno de
  los elementos de la enumeración **Kleenean**. Seleccione TRUE para
  emitir los mensajes; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es TRUE.

- **aboutVersionProperty** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si
  se debe, o no, emitir mensajes de advertencia acerca de la propiedad
  versión de la entidad. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento enabled es TRUE. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para emitir los mensajes; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es TRUE.

- **aboutVisibleFields** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se
  debe, o no, emitir mensajes de advertencia acerca de los campos
  visibles de la entidad. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento enabled es TRUE. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para emitir los mensajes; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es TRUE.

- **aboutStepCreatableFields** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica
  si se debe, o no, emitir mensajes de advertencia acerca pasos del
  asistente (wizard) de la entidad sin campos habilitados al agregar.
  Este elemento solo se utiliza si el valor especificado, o determinado,
  para el elemento enabled es TRUE. Su valor es uno de los elementos de
  la enumeración **Kleenean**. Seleccione TRUE para emitir los mensajes;
  en caso contrario, seleccione FALSE. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE.

- **aboutStepUpdatableFields** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica
  si se debe, o no, emitir mensajes de advertencia acerca pasos del
  asistente (wizard) de la entidad sin campos habilitados al modificar.
  Este elemento solo se utiliza si el valor especificado, o determinado,
  para el elemento enabled es TRUE. Su valor es uno de los elementos de
  la enumeración **Kleenean**. Seleccione TRUE para emitir los mensajes;
  en caso contrario, seleccione FALSE. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE.

- **aboutSpecialExpressions** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica
  si se debe, o no, emitir mensajes de advertencia acerca de las
  expresiones especiales de la entidad. Este elemento solo se utiliza si
  el valor especificado, o determinado, para el elemento enabled es
  TRUE. Su valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para emitir los mensajes; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es TRUE.

- **aboutUnusualExpressions** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica
  si se debe, o no, emitir mensajes de advertencia acerca de las
  expresiones inusuales de la entidad. Este elemento solo se utiliza si
  el valor especificado, o determinado, para el elemento enabled es
  TRUE. Su valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para emitir los mensajes; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es TRUE.

#### Anotación InheritanceMapping

La anotación **InheritanceMapping** se utiliza para especificar la
estrategia que se debe utilizar para generar las tablas de la base de
datos que corresponden a la entidad y a las entidades que la extienden;
por lo tanto, esta anotación solo se utiliza si la entidad es extendida
por otras entidades**.** Esta anotación tiene un único elemento, el cual
se describe a continuación:

- **strategy** {<u>UNSPECIFIED</u>, SINGLE_TABLE, JOINED,
  TABLE_PER_CLASS}: especifica la estrategia que se debe utilizar para
  generar las tablas de la base de datos. Su valor es uno de los
  elementos de la enumeración **InheritanceMappingStrategy**. Seleccione
  SINGLE_TABLE para generar una sola tabla para almacenar las filas que
  corresponden a instancias de todas las entidades de la jerarquía.
  Seleccione JOINED para generar una tabla para cada entidad, abstracta
  o concreta, de la jerarquía; salvo que correspondan a propiedades
  básicas de la entidad (vea [Anotación
  BaseField](#anotación-basefield)), las tablas generadas no tienen
  columnas para propiedades heredadas, pero tienen las relaciones
  uno-a-uno necesarias para hacer el enlace (join) entre ellas.
  Seleccione TABLE_PER_CLASS para generar una tabla para cada entidad
  concreta de la jerarquía; las tablas generadas tienen columnas para
  todas las propiedades de la entidad, incluyendo las heredadas, y no
  tienen relación unas con otras. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es SINGLE_TABLE.

Para información complementaria sobre las estrategias para generar las
tablas de la base de datos, consulte la documentación de Java (la
sección [Entity
Inheritance](https://javaee.github.io/tutorial/persistence-intro003.html#BNBQN)
del capítulo [Introduction to the Java Persistence
API](https://javaee.github.io/tutorial/persistence-intro.html#BNBPZ) de
[The Java EE Tutorial](https://javaee.github.io/tutorial/toc.html) es un
buen punto de partida).

#### Anotaciones de AbstractPersistentEntity

La clase **AbstractPersistentEntity** está decorada con las siguientes
anotaciones:

``` java
@EntityClass(resourceType = ResourceType.OPERATION)
@EntityTreeView(enabled = Kleenean.FALSE)
@EntityReferenceSearch(searchType = SearchType.DISPLAY,
    displayMode = DisplayMode.READING)
```

En una clase que extienda **AbstractPersistentEntity**, el efecto de una
cualquiera de estas anotaciones se anula al decorar la subclase con esa
misma anotación.

#### Anotaciones de AbstractPersistentEnumerationEntity

La clase **AbstractPersistentEnumerationEntity** está decorada con las
siguientes anotaciones:

``` java
@EntityClass(resourceType = ResourceType.CONFIGURATION)
@EntitySelectOperation(rowsLimit = 0)
@EntityInsertOperation(enabled = Kleenean.FALSE)
@EntityUpdateOperation(enabled = Kleenean.TRUE)
@EntityDeleteOperation(enabled = Kleenean.FALSE)
@EntityReportOperation(enabled = Kleenean.FALSE)
@EntityExportOperation(enabled = Kleenean.FALSE)
@EntityDetailView(enabled = Kleenean.FALSE)
@EntityTreeView(enabled = Kleenean.FALSE)
@EntityConsoleView(enabled = Kleenean.FALSE)
@EntityReferenceSearch(searchType = SearchType.LIST)
```

En una clase que extienda **AbstractPersistentEnumerationEntity**, el
efecto de una cualquiera de estas anotaciones se anula al decorar la
subclase con esa misma anotación.

### Definición de atributos de entidades mediante métodos

Una parte de los atributos de una entidad se establece decorando la
meta‑entidad con anotaciones, tal como se describe en la sección
[Definición de atributos mediante
anotaciones](#definición-de-atributos-de-entidades) de este mismo
documento. Otra parte de los atributos se establece incluyendo el
*setter* correspondiente en el método apropiado de la meta‑entidad, tal
como se describe a continuación.

Los métodos para establecer atributos de meta‑entidades se dividen en
los siguientes grupos:

- Métodos relacionados con la asignación de memoria:

  - [addAllocationStrings](#método-addallocationstrings)

- Métodos relacionados con la interfaz de la aplicación:

  - [setDefaultLabel](#método-setdefaultlabel)

  - [setDefaultShortLabel](#método-setdefaultshortlabel)

  - [setDefaultCollectionLabel](#método-setdefaultcollectionlabel)

  - [setDefaultCollectionShortLabel](#método-setdefaultcollectionshortlabel)

  - [setDefaultMenuOptionLabel](#método-setdefaultmenuoptionlabel)

  - [setDefaultDescription](#método-setdefaultdescription)

  - [setDefaultShortDescription](#método-setdefaultshortdescription)

  - [setDefaultTooltip](#método-setdefaulttooltip)

  - [setDefaultTab](#método-setdefaulttab)

  - [setDeleteFilterTag](#método-setdeletefiltertag)

  - [setSelectFilterTag](#método-setselectfiltertag)

  - [setUpdateFilterTag](#método-setupdatefiltertag)

  - [setLocalizedLabel](#método-setlocalizedlabel)

  - [setLocalizedShortLabel](#método-setlocalizedshortlabel)

  - [setLocalizedCollectionLabel](#método-setlocalizedcollectionlabel)

  - [setLocalizedCollectionShortLabel](#método-setlocalizedcollectionshortlabel)

  - [setLocalizedMenuOptionLabel](#método-setlocalizedmenuoptionlabel)

  - [setLocalizedDescription](#método-setlocalizeddescription)

  - [setLocalizedShortDescription](#método-setlocalizedshortdescription)

  - [setLocalizedTooltip](#método-setlocalizedtooltip)

  - [setLocalizedDeleteFilterTag](#método-setlocalizeddescription)

  - [setLocalizedSelectFilterTag](#método-setlocalizedtooltip)

  - [setLocalizedUpdateFilterTag](#método-setlocalizedupdatefiltertag)

  - [setHappyPath](#método-sethappypath)

  - [setHappyPathDisplaySpots](#método-sethappypathdisplayspots)

  - [setHelpDocument](#método-sethelpdocument)

  - [setHelpFileAutoName](#método-sethelpfileautoname)

  - [setHelpFileAutoType](#método-sethelpfileautotype)

  - [setHelpFileName](#método-sethelpfilename)

  - [setLinkOuterChildren](#método-setlinkouterchildren)

  - [setLinkOuterCollaterals](#método-setlinkoutercollaterals)

  - [setLinkOuterSiblings](#método-setlinkoutersiblings)

  - [setApplicationOrigin](#método-setapplicationorigin)

  - [setApplicationContextRoot](#método-setapplicationcontextroot)

  - [setApplicationConsolePath](#método-setapplicationconsolepath)

  - [setApplicationReadingPath](#método-setapplicationreadingpath)

  - [setApplicationWritingPath](#método-setapplicationwritingpath)

  - [setGuiCodeGenEnabled](#método-setguicodegenenabled)

  - [setPrivateEntityClass](#método-setprivateentityclass)

  - [setRemoveHeadingPropertyArray](#método-setremoveheadingpropertyarray)

  - [setRemoveHeadingPropertyNotInArray](#método-setremoveheadingpropertynotinarray)

  - [setTableResponsiveMode](#método-settableresponsivemode)

- Métodos relacionados con las operaciones:

  - 

  - [addSelectSegment](#método-addselectsegment)[setSelectFilter](#método-setselectfilter)

  - [setUpdateFilter](#método-setupdatefilter)

  - [setDeleteFilter](#método-setdeletefilter)

  - 

  - [setInsertFilter](#método-setinsertfilter)[setMasterDetailFilter](#método-setmasterdetailfilter)

  - [setOrderBy](#método-setorderby)

  - [setBplCodeGenEnabled](#método-setbplcodegenenabled)

  - [setBwsCodeGenEnabled](#método-setbwscodegenenabled)

- Métodos relacionados con la base de datos:

  - [setAddOrderByToEntityViews](#método-setaddorderbytoentityviews)

  - [setDatabaseConnection](#método-setdatabaseconnection)

  - [setSchema](#método-setschema)

  - [setSqlName](#método-setsqlname)

  - [setDafCodeGenEnabled](#método-setdafcodegenenabled)

  - [setFwsCodeGenEnabled](#método-setfwscodegenenabled)

  - [setSqlCodeGenEnabled](#método-setsqlcodegenenabled)

  - [setForeignEntityClass](#método-setforeignentityclass)

#### Método addAllocationStrings

El método **addAllocationStrings** de la meta‑entidad se utiliza para
establecer sus *cadenas de asignación* (allocation strings). Las cadenas
de asignación permiten especificar meta‑entidades referenciadas por
expresiones de la meta‑entidad, y que, por lo tanto, deben ser
construidas (*instanciadas*) al generar la aplicación.

El método **addAllocationStrings** debe ejecutarse en el método
**addAllocationStrings** (sin parámetros) de la meta‑entidad y tiene una
sola firma, la cual se describe a continuación.

addAllocationStrings(String... strings)

Establece las *cadenas de asignación* (allocation strings) de la
meta‑entidad. Su único parámetro es:

- **strings**: una o más cadenas de asignación (allocation strings).
  Cada cadena de asignación es una lista de referencias
  (meta‑propiedades que hacen referencia a otras meta‑entidades)
  separadas por puntos (siguiendo la notación de puntos de Java),
  comenzando por una de las meta‑propiedades definidas en la
  meta‑entidad.

#### Método addSelectSegment

El método **addSelectSegment** de la meta‑entidad se utiliza para
agregar segmentos de selección para las operaciones select, export y
report de las vistas (páginas) de consulta y/o registro de la entidad.
Solo las instancias de la entidad que cumplen con los criterios del
segmento son incluidas en el resultado de estas operaciones.

El método **addSelectSegment** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene dos firmas, las cuales se
describen a continuación.

addSelectSegment(Segment segment)

Agrega un segmento de selección para las operaciones select, export y
report. Sus parámetros son:

- **segment**: expresión booleana que define un segmento de la entidad.
  Para más información sobre la definición de expresiones en la
  meta‑entidad, vea la sección [Definición de
  expresiones](#definición-de-expresiones) de este mismo documento.

addSelectSegment(Segment segment, boolean initial)

Agrega un segmento de selección para las operaciones select, export y
report. Sus parámetros son:

- **segment**: expresión booleana que define un segmento de la entidad.
  Para más información sobre la definición de expresiones en la
  meta‑entidad, vea la sección [Definición de
  expresiones](#definición-de-expresiones) de este mismo documento.

- **initial**: parámetro que define si el segmento será seleccionado al
  abrir las vistas (páginas) de consulta y/o registro de la entidad.

addSelectSegment(Segment... segments)

Agrega uno o más segmentos de selección para las operaciones select,
export y report. Su único parámetro es:

- **segments**: una o más expresiones booleanas que definen segmentos de
  la entidad. Para más información sobre la definición de expresiones en
  la meta‑entidad, vea la sección [Definición de
  expresiones](#definición-de-expresiones) de este mismo documento.

**Nota**: la etiqueta corta de colección y la etiqueta de colección de
los segmentos agregados se utilizan en la interfaz de la aplicación como
etiqueta y descripción de los segmentos, respectivamente. Esos atributos
se establecen con los métodos
[setDefaultCollectionShortLabel](#método-setdefaultcollectionshortlabel)
y [setDefaultCollectionLabel](#método-setdefaultcollectionlabel),
respectivamente.

#### Método setAddOrderByToEntityViews

El método **setAddOrderByToEntityViews** de la meta‑entidad se utiliza
para establecer si el criterio de ordenamiento de las operaciones
select, export y report de las vistas (páginas) de consulta y/o registro
de la entidad debe ser, o no, agregado a la definición (DDL) de las
vistas (SQL) utilizadas por las páginas de la entidad.

El valor predeterminado de este atributo es `false`, y puede ser
establecido con el método
[setAddOrderByToEntityViews](#método-setaddorderbytoentityviews-1) del
proyecto maestro.

El método **setAddOrderByToEntityViews** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setAddOrderByToEntityViews(boolean add)

Establece el criterio de ordenamiento a la definición (DDL) de las
vistas SQL utilizadas por las páginas de la entidad. Su único parámetro
es:

- **add**: `true` para agregar el criterio de ordenamiento a la
  definición (DDL) de las vistas SQL utilizadas por las páginas de la
  entidad.

#### Método setApplicationOrigin

El método **setApplicationOrigin** de la meta‑entidad se utiliza para
establecer el origen de la aplicación empresarial que contiene las
vistas (páginas) de la entidad.

Este atributo solo tiene efecto si el proyecto generado puede utilizar
vistas (páginas) de otros proyectos. Utilice el método
[setMultiApplication](#método-setmultiapplication) del proyecto maestro
para permitir el uso de vistas de otros proyectos.

El método **setApplicationOrigin** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setApplicationOrigin(String origin)

Establece el origen de la aplicación empresarial que contiene las vistas
(páginas) de la entidad. Su único parámetro es:

- **origin**: consta del protocolo, el nombre o dirección IP del
  servidor y el número de puerto.

> Por ejemplo, **http://86.48.31.84:8080**.

#### Método setApplicationContextRoot

El método **setApplicationContextRoot** de la meta‑entidad se utiliza
para establecer la raíz de contexto del módulo Web de la aplicación
empresarial que contiene las vistas (páginas) de la entidad.

Este atributo solo tiene efecto si el proyecto generado puede utilizar
vistas (páginas) de otros proyectos. Utilice el método
[setMultiApplication](#método-setmultiapplication) del proyecto maestro
para permitir el uso de vistas de otros proyectos.

El método **setApplicationContextRoot** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setApplicationContextRoot(String contextRoot)

Establece la raíz de contexto del módulo Web de la aplicación
empresarial que contiene las vistas (páginas) de la entidad. Su único
parámetro es:

- **contextRoot**: raíz de contexto del módulo Web de la aplicación que
  contiene las vistas.

> Por ejemplo, **showcase102-web**.

#### Método setApplicationConsolePath

El método **setApplicationConsolePath** de la meta‑entidad se utiliza
para establecer la parte intermedia del path de las vistas (páginas) de
procesamiento de la entidad.

El método **setApplicationConsolePath** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setApplicationConsolePath(String consolePath)

Establece la parte intermedia del path de las vistas (páginas) de
procesamiento de la entidad. Su único parámetro es:

- **consolePath**: parte intermedia del path de las vistas (páginas) de
  procesamiento de la entidad.

> Por ejemplo, **faces/views/base/crop/procesamiento**.

#### Método setApplicationReadingPath

El método **setApplicationReadingPath** de la meta‑entidad se utiliza
para establecer la parte intermedia del path de las vistas (páginas) de
consulta de la entidad.

El método **setApplicationReadingPath** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setApplicationReadingPath(String readingPath)

Establece la parte intermedia del path de las vistas (páginas) de
consulta de la entidad. Su único parámetro es:

- **readingPath**: parte intermedia del path de las vistas (páginas) de
  consulta de la entidad.

> Por ejemplo, **faces/views/base/crop/consulta**.

#### Método setApplicationWritingPath

El método **setApplicationWritingPath** de la meta‑entidad se utiliza
para establecer la parte intermedia del path de las vistas (páginas) de
registro de la entidad.

El método **setApplicationWritingPath** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setApplicationWritingPath(String writingPath)

Establece la parte intermedia del path de las vistas (páginas) de
registro de la entidad. Su único parámetro es:

- **writingPath**: parte intermedia del path de las vistas (páginas) de
  registro de la entidad.

> Por ejemplo, **faces/views/base/crop/registro**.

#### Método setBplCodeGenEnabled

El método **setBplCodeGenEnabled** de la meta‑entidad se utiliza para
especificar si se debe, o no, generar código BPL (Business Process
Logic) para la entidad.

El método **setBplCodeGenEnabled** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setBplCodeGenEnabled(boolean enabled)

Establece si se debe, o no, generar código BPL para la entidad. Su único
parámetro es:

- **enabled**: `true` o `false` para generar, o no, código BPL para la
  entidad.

#### Método setBwsCodeGenEnabled

El método **setBwsCodeGenEnabled** de la meta‑entidad se utiliza para
especificar si se debe, o no, generar código BWS (Business Web Service)
para la entidad.

El método **setBwsCodeGenEnabled** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setBwsCodeGenEnabled(boolean enabled)

Establece si se debe, o no, generar código BWS para la entidad. Su único
parámetro es:

- **enabled**: `true` o `false` para generar, o no, código BWS para la
  entidad.

#### Método setDafCodeGenEnabled

El método **setDafCodeGenEnabled** de la meta‑entidad se utiliza para
especificar si se debe, o no, generar una fachada de acceso a datos
(código DAF, por las siglas en inglés de Data Access Façade) para la
entidad.

El método **setDafCodeGenEnabled** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDafCodeGenEnabled(boolean enabled)

Establece si se debe, o no, generar una fachada de acceso a datos para
la entidad. Su único parámetro es:

- **enabled**: `true` o `false` para generar, o no, una fachada de
  acceso a datos para la entidad.

#### Método setFwsCodeGenEnabled

El método **setFwsCodeGenEnabled** de la meta‑entidad se utiliza para
especificar si se debe, o no, generar código FWS (Façade Web Service)
para la entidad.

El método **setFwsCodeGenEnabled** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setFwsCodeGenEnabled(boolean enabled)

Establece si se debe, o no, generar código FWS para la entidad. Su único
parámetro es:

- **enabled**: `true` o `false` para generar, o no, código FWS para la
  entidad.

#### Método setGuiCodeGenEnabled

El método **setGuiCodeGenEnabled** de la meta‑entidad se utiliza para
especificar si se debe, o no, generar código GUI (Graphical User
Interface) para la entidad.

El método **setGuiCodeGenEnabled** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setGuiCodeGenEnabled(boolean enabled)

Establece si se debe, o no, generar código GUI para la entidad. Su único
parámetro es:

- **enabled**: `true` o `false` para generar, o no, código GUI para la
  entidad.

#### Método setSqlCodeGenEnabled

El método **setSqlCodeGenEnabled** de la meta‑entidad se utiliza para
especificar si se debe, o no, generar código SQL para la entidad.

El método **setSqlCodeGenEnabled** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setSqlCodeGenEnabled(boolean enabled)

Establece si se debe, o no, generar código SQL para la entidad. Su único
parámetro es:

- **enabled**: `true` o `false` para generar, o no, código SQL para la
  entidad.

#### Método setForeignEntityClass

El método **setForeignEntityClass** de la meta‑entidad se utiliza para
especificar si la entidad se debe agregar, o no, al conjunto de
entidades foráneas de la aplicación. Las entidades foráneas son
entidades cuyas correspondientes tablas no están definidas en la base de
datos de la aplicación, sino en otra que típicamente reside en un
servidor diferente.

El método **setForeignEntityClass** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setForeignEntityClass(Boolean foreignEntityClass)

Establece si la entidad se debe agregar, o no, al conjunto de entidades
foráneas de la aplicación. Su único parámetro es:

- **foreignEntityClass**: `true` o `false` para agregar o no la entidad,
  respectivamente; `null`, para agregar la entidad solo si pertenece a
  un módulo de entidades foráneas (vea el elemento foreign de la
  [Anotación ProjectModule](#anotación-projectmodule)).

#### Método setPrivateEntityClass

El método **setPrivateEntityClass** de la meta‑entidad se utiliza para
especificar si la entidad se debe agregar, o no, al conjunto de
entidades privadas de la aplicación. Las entidades privadas son
entidades para las que no se deben generar vistas.

El método **setPrivateEntityClass** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setPrivateEntityClass(Boolean privateEntityClass)

Establece si la entidad se debe agregar, o no, al conjunto de entidades
privadas de la aplicación. Su único parámetro es:

- **privateEntityClass**: `true` o `false` para agregar o no la entidad,
  respectivamente; `null`, para agregar la entidad solo si pertenece a
  un módulo de entidades privadas (vea el elemento privacy de la
  [Anotación ProjectModule](#anotación-projectmodule)).

#### Método setDatabaseConnection

El método **setDatabaseConnection** de la meta‑entidad permite
establecer el objeto para conexión a la base de datos en la que se
encuentra la tabla correspondiente a la entidad, lo cual solo es
necesario si la tabla no está definida en la base de datos del proyecto
(vea el método [setDatabaseName](#método-setdatabasename) del proyecto).

El método **setDatabaseConnection** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDatabaseConnection(DatabaseConnection connection)

Establece el nombre de la base de datos correspondiente a la entidad. Su
único parámetro es:

- **connection**: objeto para conexión a la base de datos.

#### Método setDefaultCollectionLabel

El método **setDefaultCollectionLabel** de la meta‑entidad se utiliza
para establecer la etiqueta de colección de la entidad que se almacena
en el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setDefaultCollectionLabel** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene varias firmas, las
cuales se describen a continuación.

setDefaultCollectionLabel(String defaultLabel)

Establece la etiqueta de colección de la entidad. Su único parámetro es:

- **defaultLabel**: sustantivo plural que se usa como etiqueta de
  colección de la entidad.

setDefaultCollectionLabel(EntityReference reference, String
defaultLabel)

Establece la etiqueta de colección de la entidad para las vistas
(páginas) Maestro/Detalle con el maestro identificado por el parámetro
**reference**. Sus parámetros son:

- **reference**: entidad que hace la función de maestro en la vista
  Maestro/Detalle.

- **defaultLabel**: sustantivo plural que se usa como etiqueta de
  colección de la entidad.

#### Método setDefaultCollectionShortLabel

El método **setDefaultCollectionShortLabel** de la meta‑entidad se
utiliza para establecer la etiqueta corta de colección de la entidad que
se almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la etiqueta.

El método **setDefaultCollectionShortLabel** debe ejecutarse en el
método **settleAttributes** de la meta‑entidad y tiene varias firmas,
las cuales se describen a continuación.

setDefaultCollectionShortLabel(String defaultLabel)

Establece la etiqueta corta de colección de la entidad. Su único
parámetro es:

- **defaultLabel**: sustantivo plural, preferiblemente sin complementos,
  que se usa como etiqueta corta de colección de la entidad.

setDefaultCollectionShortLabel(EntityReference reference, String
defaultLabel)

Establece la etiqueta corta de colección de la entidad para las vistas
(páginas) Maestro/Detalle con el maestro identificado por el parámetro
**reference**. Sus parámetros son:

- **reference**: entidad que hace la función de maestro en la vista
  Maestro/Detalle.

- **defaultLabel**: sustantivo plural, preferiblemente sin complementos,
  que se usa como etiqueta corta de colección de la entidad.

#### Método setDefaultMenuOptionLabel

El método **setDefaultMenuOptionLabel** de la meta‑entidad se utiliza
para establecer la etiqueta de la opción de menú de las vistas (páginas)
de la entidad que se almacena en el archivo de recursos por defecto. En
caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener el valor de la etiqueta.

El método **setDefaultMenuOptionLabel** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultMenuOptionLabel(DisplayFormat format, String
defaultMenuOptionLabel)

Establece la etiqueta de la opción de menú de las vistas (páginas) de la
entidad. Sus parámetros son:

- **format** {TABLE, DETAIL, TREE, CONSOLE}: formato de las vistas
  (páginas) al que corresponde la etiqueta. Su valor es uno de los
  elementos de la enumeración **DisplayFormat**. Seleccione TABLE,
  DETAIL, TREE o CONSOLE para vistas de presentación tabular, detallada,
  jerárquica (árbol) o consola de procesamiento, respectivamente.

- **defaultMenuOptionLabel**: texto que se usa como etiqueta de la
  opción de menú de la vista.

#### Método setDefaultDescription

El método **setDefaultDescription** de la meta‑entidad se utiliza para
establecer la descripción de la entidad que se almacena en el archivo de
recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultDescription** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultDescription(String defaultDescription)

Establece la descripción de la entidad. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen la entidad.

#### Método setDefaultShortDescription

El método **setDefaultShortDescription** de la meta‑entidad se utiliza
para establecer la descripción corta de la entidad que se almacena en el
archivo de recursos por defecto. En caso de que el archivo de recursos
para el idioma seleccionado por el usuario no esté disponible, la
interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setDefaultShortDescription** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultShortDescription(String defaultDescription)

Establece la descripción corta de la entidad. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen brevemente
  la entidad.

#### Método setDefaultLabel

El método **setDefaultLabel** de la meta‑entidad se utiliza para
establecer la etiqueta de la entidad que se almacena en el archivo de
recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setDefaultLabel** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene varias firmas, las
cuales se describen a continuación.

setDefaultLabel(String defaultLabel)

Establece la etiqueta de la entidad. Su único parámetro es:

- **defaultLabel**: sustantivo singular que se usa como etiqueta de la
  entidad.

setDefaultLabel(EntityReference reference, String defaultLabel)

Establece la etiqueta de la entidad para las vistas (páginas)
Maestro/Detalle con el maestro identificado por el parámetro
**reference**. Sus parámetros son:

- **reference**: entidad que hace la función de maestro en la vista
  Maestro/Detalle.

- **defaultLabel**: sustantivo singular que se usa como etiqueta de la
  entidad.

#### Método setDefaultShortLabel

El método **setDefaultShortLabel** de la meta‑entidad se utiliza para
establecer la etiqueta corta de la entidad que se almacena en el archivo
de recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setDefaultShortLabel** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene varias firmas, las
cuales se describen a continuación.

setDefaultShortLabel(String defaultLabel)

Establece la etiqueta corta de la entidad. Su único parámetro es:

- **defaultLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta de la entidad.

setDefaultShortLabel(EntityReference reference, String defaultLabel)

Establece la etiqueta corta de la entidad para las vistas (páginas)
Maestro/Detalle con el maestro identificado por el parámetro
**reference**. Sus parámetros son:

- **reference**: entidad que hace la función de maestro en la vista
  Maestro/Detalle.

- **defaultLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta de la entidad.

#### Método setDefaultTab

El método **setDefaultTab** de la meta‑entidad se utiliza para
establecer la pestaña (tab) por defecto, es decir, la pestaña que recibe
el enfoque al abrir una vista (página) con pestañas de la entidad.

El método **setDefaultTab** debe ejecutarse en el método **settleTabs**
de la meta‑entidad y tiene una sola firma, la cual se describe a
continuación.

setDefaultTab(Tab defaultTab)

Establece la pestaña por defecto de la entidad. Su único parámetro es:

- **defaultTab**: pestaña que recibe el enfoque al abrir una vista con
  pestañas de la entidad.

#### Método setDefaultTooltip

El método **setDefaultTooltip** de la meta‑entidad se utiliza para
establecer la descripción emergente (tooltip) de la entidad que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setDefaultTooltip** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setDefaultTooltip(String defaultTooltip)

Establece la descripción emergente de la entidad. Su único parámetro es:

- **defaultTooltip**: una o más oraciones que describen muy brevemente
  la entidad.

#### Método setLocalizedCollectionLabel

El método **setLocalizedCollectionLabel** de la meta‑entidad se utiliza
para establecer la etiqueta de colección de la entidad que se almacena
en el archivo de recursos de configuración regional. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la etiqueta.

El método **setLocalizedCollectionLabel** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene varias firmas, las
cuales se describen a continuación.

setLocalizedCollectionLabel(Locale locale, String localizedLabel)

Establece la etiqueta de colección de la entidad. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo plural que se usa como etiqueta de
  colección de la entidad.

setLocalizedCollectionLabel(Locale locale, EntityReference reference,
String localizedLabel)

Establece la etiqueta de colección de la entidad para las vistas
(páginas) Maestro/Detalle con el maestro identificado por el parámetro
**reference**. Sus parámetros son:

- **locale**: configuración regional.

- **reference**: entidad que hace la función de maestro en la vista
  Maestro/Detalle.

- **localizedLabel**: sustantivo plural que se usa como etiqueta de
  colección de la entidad.

#### Método setLocalizedCollectionShortLabel

El método **setLocalizedCollectionShortLabel** de la meta‑entidad se
utiliza para establecer la etiqueta corta de colección de la entidad que
se almacena en el archivo de recursos de configuración regional. En caso
de que el archivo de recursos para el idioma seleccionado por el usuario
no esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la etiqueta.

El método **setLocalizedCollectionShortLabel** debe ejecutarse en el
método **settleAttributes** de la meta‑entidad y tiene varias firmas,
las cuales se describen a continuación.

setLocalizedCollectionShortLabel(Locale locale, String localizedLabel)

Establece la etiqueta corta de colección de la entidad. Sus parámetros
son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo plural, preferiblemente sin
  complementos, que se usa como etiqueta corta de colección de la
  entidad.

setLocalizedCollectionShortLabel(Locale locale, EntityReference
reference, String localizedLabel)

Establece la etiqueta corta de colección de la entidad para las vistas
(páginas) Maestro/Detalle con el maestro identificado por el parámetro
**reference**. Sus parámetros son:

- **locale**: configuración regional.

- **reference**: entidad que hace la función de maestro en la vista
  Maestro/Detalle.

- **localizedLabel**: sustantivo plural, preferiblemente sin
  complementos, que se usa como etiqueta corta de colección de la
  entidad.

#### Método setLocalizedMenuOptionLabel

El método **setLocalizedMenuOptionLabel** de la meta‑entidad se utiliza
para establecer la etiqueta de la opción de menú de las vistas (páginas)
de la entidad que se almacena en el archivo de recursos de configuración
regional. En caso de que el archivo de recursos para el idioma
seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setLocalizedMenuOptionLabel** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedMenuOptionLabel(Locale locale, DisplayFormat format,\
String localizedMenuOptionLabel)

Establece la etiqueta de la opción de menú de las vistas (páginas) de la
entidad. Sus parámetros son:

- **locale**: configuración regional.

- **format** {TABLE, DETAIL, TREE, CONSOLE}: formato de las vistas
  (páginas) al que corresponde la etiqueta. Su valor es uno de los
  elementos de la enumeración **DisplayFormat**. Seleccione TABLE,
  DETAIL, TREE o CONSOLE para vistas de presentación tabular, detallada,
  jerárquica (árbol) o consola de procesamiento, respectivamente.

- **localizedMenuOptionLabel**: texto que se usa como etiqueta de la
  opción de menú de la vista.

#### Método setLocalizedDescription

El método **setLocalizedDescription** de la meta‑entidad se utiliza para
establecer la descripción de la entidad que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setLocalizedDescription** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedDescription(Locale locale, String localizedDescription)

Establece la descripción de la entidad. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen la
  entidad.

#### Método setLocalizedShortDescription

El método **setLocalizedShortDescription** de la meta‑entidad se utiliza
para establecer la descripción corta de la entidad que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedShortDescription** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedShortDescription(Locale locale, String localizedDescription)

Establece la descripción corta de la entidad. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen brevemente
  la entidad.

#### Método setLocalizedLabel

El método **setLocalizedLabel** de la meta‑entidad se utiliza para
establecer la etiqueta de la entidad que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setLocalizedLabel** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene varias firmas, las
cuales se describen a continuación.

setLocalizedLabel(Locale locale, String localizedLabel)

Establece la etiqueta de la entidad. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular que se usa como etiqueta de la
  entidad.

setLocalizedLabel(Locale locale, EntityReference reference, String
localizedLabel)

Establece la etiqueta de la entidad para las vistas (páginas)
Maestro/Detalle con el maestro identificado por el parámetro
**reference**. Sus parámetros son:

- **locale**: configuración regional.

- **reference**: entidad que hace la función de maestro en la vista
  Maestro/Detalle.

- **localizedLabel**: sustantivo singular que se usa como etiqueta de la
  entidad.

#### Método setLocalizedShortLabel

El método **setLocalizedShortLabel** de la meta‑entidad se utiliza para
establecer la etiqueta corta de la entidad que se almacena en el archivo
de recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setLocalizedShortLabel** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene varias firmas, las
cuales se describen a continuación.

setLocalizedShortLabel(Locale locale, String localizedLabel)

Establece la etiqueta corta de la entidad. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta de la entidad.

setLocalizedShortLabel(Locale locale, EntityReference reference, String
localizedLabel)

Establece la etiqueta corta de la entidad para las vistas (páginas)
Maestro/Detalle con el maestro identificado por el parámetro
**reference**. Sus parámetros son:

- **locale**: configuración regional.

- **reference**: entidad que hace la función de maestro en la vista
  Maestro/Detalle.

- **localizedLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta de la entidad.

#### Método setLocalizedTooltip

El método **setLocalizedTooltip** de la meta‑entidad se utiliza para
establecer la descripción emergente (tooltip) de la entidad que se
almacena en el archivo de recursos de configuración regional. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedTooltip** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLocalizedTooltip(Locale locale, String localizedTooltip)

Establece la descripción emergente de la entidad. Sus parámetros son:

- **locale**: configuración regional.

- **localizedTooltip**: una o más oraciones que describen muy brevemente
  la entidad.

#### Método setLocalizedDeleteFilterTag

El método **setLocalizedDeleteFilterTag** de la meta‑entidad se utiliza
para establecer la descripción del filtro de selección de la operación
delete que se almacena en el archivo de recursos por defecto. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedDeleteFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedDeleteFilterTag(Locale locale, String tag)

Establece la descripción del filtro de selección de la operación delete.
Sus parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  selección.

#### Método setLocalizedSelectFilterTag

El método **setLocalizedSelectFilterTag** de la meta‑entidad se utiliza
para establecer la descripción del filtro de selección de la operación
select, export y report que se almacena en el archivo de recursos por
defecto. En caso de que el archivo de recursos para el idioma
seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setLocalizedSelectFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedSelectFilterTag(Locale locale, String tag)

Establece la descripción del filtro de selección de la operación select.
Sus parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  selección.

#### Método setLocalizedUpdateFilterTag

El método **setLocalizedUpdateFilterTag** de la meta‑entidad se utiliza
para establecer la descripción del filtro de selección de la operación
update que se almacena en el archivo de recursos por defecto. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedUpdateFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setLocalizedUpdateFilterTag(Locale locale, String tag)

Establece la descripción del filtro de selección de la operación update.
Sus parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  selección.

#### Método setDeleteFilter

El método **setDeleteFilter** de la meta‑entidad se utiliza para
establecer el filtro de selección de la operación delete que se
implementa en las vistas (páginas) de registro de la entidad y,
opcionalmente, en el trigger before delete de la tabla de la base de
datos que corresponde a la entidad. Solo las instancias de la entidad
que cumplen con los criterios del filtro podrán ser eliminadas con la
operación delete.

El método **setDeleteFilter** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene dos firmas, las cuales se
describen a continuación.

setDeleteFilter(BooleanExpression filter)

Establece el filtro de selección de la operación delete. Su único
parámetro es:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](#definición-de-expresiones) de
  este mismo documento.

setDeleteFilter(BooleanExpression filter, boolean whereverPossible)

Establece el filtro de selección de la operación delete. Sus parámetros
son:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](#definición-de-expresiones) de
  este mismo documento.

- **whereverPossible**: `true` para implementar el filtro también en el
  trigger before delete.

#### Método setDeleteFilterTag

El método **setDeleteFilterTag** de la meta‑entidad se utiliza para
establecer la descripción del filtro de selección de la operación delete
que se almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setDeleteFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setDeleteFilterTag(String tag)

Establece la descripción del filtro de selección de la operación delete.
Su único parámetro es:

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  selección.

#### Método setInsertFilter

El método **setInsertFilter** de la meta‑entidad se utiliza para
establecer el filtro de selección de la operación insert de las vistas
(páginas) de registro, Maestro/Detalle, de la entidad. Solo las
instancias de la entidad referenciada que cumplen con los criterios del
filtro podrán ser utilizadas como maestro por la operación insert.

El método **setInsertFilter** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setInsertFilter(BooleanExpression filter)

Establece el filtro de selección de la operación insert. Su único
parámetro es:

- **filter**: expresión booleana, definida en una entidad referenciada
  (por una relación con cardinalidad *varios-a-uno*), que se utiliza
  como filtro. Para más información sobre la definición de expresiones
  en la meta‑entidad, vea la sección [Definición de
  expresiones](#definición-de-expresiones) de este mismo documento.

#### Método setMasterDetailFilter

El método **setMasterDetailFilter** de la meta‑entidad se utiliza para
establecer el filtro de selección de la operación select de las vistas
(páginas) de consulta y/o registro, Maestro/Detalle, de la entidad. Solo
las instancias de la entidad referenciada que cumplen con los criterios
del filtro podrán ser utilizadas como maestro por la operación select.

El método select debe ejecutarse en el método **settleFilters** de la
meta‑entidad y tiene una sola firma, la cual se describe a continuación.

setMasterDetailFilter(BooleanExpression filter)

Establece el filtro de selección de la operación insert. Su único
parámetro es:

- **filter**: expresión booleana, definida en una entidad referenciada
  (por una relación con cardinalidad *varios-a-uno*), que se utiliza
  como filtro. Para más información sobre la definición de expresiones
  en la meta‑entidad, vea la sección [Definición de
  expresiones](#definición-de-expresiones) de este mismo documento.

#### Método setHappyPath

El método **setHappyPath** de la meta‑entidad se utiliza para establecer
la secuencia de estados que están en el *camino feliz* de la entidad. En
el contexto del modelado de información, el *camino feliz* (a veces
llamado *flujo feliz*) es un escenario predeterminado que no presenta
condiciones excepcionales o de error. La interfaz de usuario muestra el
*camino feliz* mediante una línea de tiempo en el campo que corresponde
a la [propiedad estado](#anotación-stateproperty) de la entidad, en las
vistas (páginas) de consulta detallada y en el encabezado de vistas
Maestro/Detalle, en las que la entidad es el Maestro, dependiendo de lo
establecido con el método
[setHappyPathDisplaySpots](#método-sethappypathdisplayspots). La línea
de tiempo podría incluir la fecha, o fecha y hora, de la transición para
llegar a cada estado; para incluirla se utilizan los métodos
[setTransitionDate](#método-settransitiondate) y
[setTransitionTimestamp](#método-settransitiontimestamp) de la expresión
que define el estado.

El método **setHappyPath** debe ejecutarse en el método
**settleExpressions** de la meta‑entidad, <u>después de haber definido
las expresiones correspondientes a los estados</u>, y tiene una sola
firma, la cual se describe a continuación.

setHappyPath(State... states)

Establece la secuencia de estados que están en el *camino feliz* de la
entidad. Su único parámetro es:

- **states**: dos o más estados previamente definidos. Solo se pueden
  incluir estados definidos con el método **isEqualTo** de igualdad de
  la [propiedad estado](#anotación-stateproperty) de la entidad.

#### Método setHappyPathDisplaySpots

El método **setHappyPathDisplaySpots** de la meta‑entidad se utiliza
para establecer los puntos donde la interfaz de usuario muestra el
*camino feliz* de la entidad. De forma predeterminada, el *camino feliz*
se muestra mediante una línea de tiempo en el campo que corresponde a la
[propiedad estado](#anotación-stateproperty) de la entidad, en vistas
(páginas) de consulta detallada.

El método **setHappyPathDisplaySpots** debe ejecutarse en el método
**settleExpressions** de la meta‑entidad, conjuntamente con el método
**setHappyPath**, y tiene una sola firma, la cual se describe a
continuación.

setHappyPathDisplaySpots(HappyPathDisplaySpots spots)

Establece donde se muestra el *camino feliz* de la entidad. Su único
parámetro es:

- **spots**: puntos donde la interfaz de usuario muestra el *camino
  feliz* de la entidad. Su valor es uno de los elementos de la
  enumeración **HappyPathDisplaySpots**. Seleccione DETAIL_VIEW o
  DETAIL_VIEW_AND_MASTER_HEADING para mostrarlo solo en vistas (páginas)
  de consulta detallada de la entidad (este es su valor predeterminado),
  o en vistas de consulta detallada y en el encabezado de vistas
  Maestro/Detalle, en las que la entidad es el Maestro, respectivamente.
  Seleccione NONE para no mostrar el *camino feliz*.

#### Método setHelpDocument

El método **setHelpDocument** de la meta‑entidad se utiliza para
establecer el documento incrustado de ayuda de la entidad. También se
puede especificar un documento incrustado diferente para cada formato de
vista de cada entidad, mediante las anotaciones
[EntityTableView](#anotación-entitytableview),
[EntityDetailView](#anotación-entitydetailview),
[EntityTreeView](#anotación-entitytreeview) y
[EntityConsoleView](#anotación-entityconsoleview). Las vistas utilizarán
el documento incrustado definido para el correspondiente formato de
vista de la entidad, la entidad de la vista, el módulo al que pertenece
la entidad de la vista o el proyecto maestro, buscando en ese orden; si
ninguno de ellos está definido, no habrá un documento incrustado
disponible para la vista.

El método **setHelpDocument** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setHelpDocument(String document)

Establece la definición del documento incrustado de ayuda de la entidad.
Su único parámetro es:

- **document**: definición del documento incrustado de ayuda de la
  entidad; si utiliza el generador **jee2**, puede ser una URL o un
  **iframe** que incluya la URL del documento.

Alternativamente, el nombre del archivo de ayuda se puede especificar
mediante el elemento **helpDocument** de la anotación
[EntityClass](#anotación-entityclass).

#### Método setHelpFileAutoName

El método protegido **setHelpFileAutoName** de la meta‑entidad se
utiliza para especificar el método de generación automática del nombre
del archivo de ayuda de la entidad. Cada vista (página) de la entidad
podría tener su propio archivo de ayuda, según lo establecido utilizando
esté método o el elemento **helpFileAutoName** de la anotación
[EntityClass](#anotación-entityclass).

El método **setHelpFileAutoName** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setHelpFileAutoName(HelpFileAutoName helpFileAutoName)

Establece el método de generación automática del nombre del archivo de
ayuda de la entidad. Su único parámetro es:

- **helpFileAutoName**: método de generación automática del nombre del
  archivo de ayuda de las vistas (páginas) de la entidad. Su valor es
  uno de los elementos de la enumeración **HelpFileAutoName**.
  Seleccione DISPLAY o ENTITY para generar automáticamente el nombre del
  archivo de ayuda de las vistas con el nombre de la vista o con el de
  la entidad de la vista, respectivamente; alternativamente, omita el
  elemento o seleccione NONE para utilizar el valor predeterminado del
  atributo. Seleccione ENTITY para utilizar los archivos de ayuda
  generados por la clase utilitaria **WebAppHelp**. El valor
  predeterminado del atributo es el valor del elemento
  **helpFileAutoName** de la anotación
  [ProjectModule](#anotación-projectmodule) del módulo al que pertenece
  la entidad.

#### Método setHelpFileAutoType

El método protegido **setHelpFileAutoType** de la meta‑entidad se
utiliza para especificar el tipo (la extensión sin el punto) del archivo
de ayuda de la entidad. Cada vista (página) de la entidad podría tener
su propio tipo de archivo de ayuda, según lo establecido utilizando esté
método o el elemento **helpFileAutoType** de la anotación
[EntityClass](#anotación-entityclass). Este atributo solo se utiliza si
el valor especificado para el atributo **helpFileAutoName** es DISPLAY o
ENTITY.

El método **setHelpFileAutoType** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setHelpFileAutoType(String helpFileAutoType)

Establece el tipo del archivo de ayuda de la entidad. Su único parámetro
es:

- **helpFileAutoType**: tipo (la extensión sin el punto) de los nombres
  de archivo de ayuda generados automáticamente. Su valor puede ser
  **html**, **xhtml**, **pdf**, **gif**, **jpg**, **jpeg** o **png**.
  Especifique **xhtml** para utilizar los archivos de ayuda generados
  por la clase utilitaria **WebAppHelp**. El valor predeterminado del
  atributo es el valor del elemento **helpFileAutoType** de la anotación
  [ProjectModule](#anotación-projectmodule) del módulo al que pertenece
  la entidad.

#### Método setHelpFileName

El método **setHelpFileName** de la meta‑entidad se utiliza para
establecer el nombre del archivo de ayuda de la entidad. Cada vista
(página) de la entidad podría tener su propio archivo de ayuda, según lo
establecido mediante el elemento **helpFileAutoName** de la anotación
[EntityClass](#anotación-entityclass). También se puede especificar un
archivo diferente para cada formato de vista de cada entidad, mediante
las anotaciones [EntityTableView](#anotación-entitytableview),
[EntityDetailView](#anotación-entitydetailview),
[EntityTreeView](#anotación-entitytreeview) y
[EntityConsoleView](#anotación-entityconsoleview). La vista que no tenga
su propio archivo de ayuda utilizará el definido para el correspondiente
formato de vista de la entidad, la entidad de la vista, el módulo al que
pertenece la entidad de la vista o el proyecto maestro, buscando en ese
orden; si ninguno de ellos está definido, la página de ayuda no estará
disponible para la vista.

El método **setHelpFileName** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setHelpFileName(String fileName)

Establece el nombre del archivo de ayuda de la entidad. Su único
parámetro es:

- **fileName**: ruta y nombre del archivo de ayuda de la entidad; si
  utiliza el generador **jee2**, la ruta del archivo debe ser relativa
  al subdirectorio especificado mediante el atributo extraordinario
  HELP_RESOURCES_FOLDER del proyecto maestro, y cuyo valor por omisión
  es el subdirectorio `resources/help/custom-made` del módulo Web de la
  aplicación (vea el método [addAttribute](#método-addattribute)).

Alternativamente, el nombre del archivo de ayuda se puede especificar
mediante el elemento **helpFile** de la anotación
[EntityClass](#anotación-entityclass).

#### Método setLinkOuterChildren

El método **setLinkOuterChildren** se utiliza para permitir enlazar las
vistas de la entidad con sus “hijas” que están en otros paquetes. Las
vistas (páginas) “hijas” de una vista de Consulta o Registro son otras
vistas del mismo tipo (Consulta o Registro) y de formato
Maestro/Detalle, en las que el Maestro de la vista “hija” es la entidad
Detalle de la vista. De manera predeterminada, solo se generan enlaces
para navegar a “hijas” que se encuentran en el mismo paquete. En el
capítulo **Interfaz de Usuario** de la [Guía de
Operación](#GuiaOperacion) se encuentra la lista completa de paquetes de
las aplicaciones generadas con **jee2**.

El método **setLinkOuterChildren** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLinkOuterChildren(boolean b)

Su único parámetro es:

- **b**: `true` para generar enlaces para navegar de “padres” a “hijas”
  que se encuentren en otros paquetes.

#### Método setLinkOuterCollaterals

El método **setLinkOuterCollaterals** se utiliza para permitir enlazar
las vistas de la entidad con sus vistas “colaterales” que están en otros
paquetes. Las vistas (páginas) “colaterales” de una vista
Maestro/Detalle de Consulta o Registro son otras vistas Maestro/Detalle
del mismo tipo (Consulta o Registro), en las que el Maestro es la misma
entidad. De manera predeterminada, solo se generan enlaces para navegar
a “colaterales” que se encuentran en el mismo paquete. En el capítulo
**Interfaz de Usuario** de la [Guía de Operación](#GuiaOperacion) se
encuentra la lista completa de paquetes de las aplicaciones generadas
con **jee2**.

El método **setLinkOuterCollaterals** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLinkOuterCollaterals(boolean b)

Su único parámetro es:

- **b**: `true` para generar enlaces para navegar a vistas “colaterales”
  que se encuentren en otros paquetes.

#### Método setLinkOuterSiblings

El método **setLinkOuterSiblings** se utiliza para permitir enlazar las
vistas de la entidad con sus vistas “hermanas” que están en otros
paquetes. Las vistas (páginas) “hermanas” de una vista de Consulta o
Registro son otras vistas del mismo tipo (Consulta o Registro) del mismo
formato (Independiente o Maestro/Detalle) y diferente presentación
(Tabular, Forma o Árbol), en las que la entidad Detalle y la entidad
Maestro (si aplica) son las mismas entidades. De manera predeterminada,
solo se generan enlaces para navegar entre “hermanas” que se encuentren
en un mismo paquete. En el capítulo **Interfaz de Usuario** de la [Guía
de Operación](#GuiaOperacion) se encuentra la lista completa de paquetes
de las aplicaciones generadas con **jee2**.

El método **setLinkOuterSiblings** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setLinkOuterSiblings(boolean b)

Su único parámetro es:

- **b**: `true` para generar enlaces para navegar entre “hermanas” que
  se encuentren en otros paquetes.

#### Método setOrderBy

El método **setOrderBy** de la meta‑entidad se utiliza para establecer
el criterio de ordenamiento de las operaciones select, export y report
de las vistas (páginas) de consulta y/o registro de la entidad.

El método **setOrderBy** tiene varias firmas, las cuales se describen a
continuación.

setOrderBy(Key orderBy)

Establece el criterio de ordenamiento de las operaciones select, export
y report. Debe ejecutarse en el método **settleKeys** de la
meta‑entidad. Su único parámetro es:

- **orderBy**: clave de acceso cuyas propiedades se utilizan como
  criterio de ordenamiento, en la misma secuencia en la que aparecen en
  la clave. Para más información sobre la definición de claves de acceso
  en la meta‑entidad, vea la sección [Definición de claves de
  acceso](#definición-de-claves-de-acceso) de este mismo documento.

setOrderBy(Property... orderBy)

Establece el criterio de ordenamiento de las operaciones select, export
y report. Debe ejecutarse en el método **settleProperties** de la
meta‑entidad. Su único parámetro es:

- **orderBy**: una o más propiedades (separadas por una coma) que se
  utilizan como criterio de ordenamiento, en la misma secuencia en la
  que son escritas.

#### Método setRemoveHeadingPropertyArray

Las propiedades del encabezado en las vistas (páginas) Maestro/Detalle,
donde la entidad es el maestro, se establecen mediante el elemento
**heading** de la [Anotación PropertyField](#anotación-propertyfield) de
las propiedades de la entidad. El método
**setRemoveHeadingPropertyArray** de la meta‑entidad se utiliza para
establecer el conjunto de tales propiedades que se deben excluir del
encabezado del Maestro en las vistas (páginas) Maestro/Detalle en las
que la meta‑entidad sea el Detalle.

El método **setRemoveHeadingPropertyArray** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setRemoveHeadingPropertyArray(Property... properties)

Establece el conjunto de propiedades que se deben excluir del encabezado
del Maestro. Su único parámetro es:

- **properties**: una o más propiedades de cualquiera de las referencias
  (propiedades que hacen referencia a otra entidad) que generan vistas
  (páginas) Maestro/Detalle.

#### Método setRemoveHeadingPropertyNotInArray

Las propiedades del encabezado en las vistas (páginas) Maestro/Detalle,
donde la entidad es el maestro, se establecen mediante el elemento
**heading** de la [Anotación PropertyField](#anotación-propertyfield) de
las propiedades de la entidad. El método
**setRemoveHeadingPropertyNotInArray** de la meta‑entidad se utiliza
para establecer el conjunto de tales propiedades que no se deben excluir
del encabezado del Maestro en las vistas (páginas) Maestro/Detalle en
las que la meta‑entidad sea el Detalle.

El método **setRemoveHeadingPropertyNotInArray** debe ejecutarse en el
método **settleFilters** de la meta‑entidad y tiene una sola firma, la
cual se describe a continuación.

setRemoveHeadingPropertyNotInArray(Property... properties)

Establece el conjunto de propiedades que se deben excluir del encabezado
del Maestro. Su único parámetro es:

- **properties**: una o más propiedades de cualquiera de las referencias
  (propiedades que hacen referencia a otra entidad) que generan vistas
  (páginas) Maestro/Detalle.

#### Método setSchema

El método **setSchema** de la meta‑entidad se utiliza para establecer el
nombre del esquema de la base de datos en el que se define la tabla
correspondiente a la entidad.

El método **setSchema** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setSchema(String schema)

Establece el nombre del esquema de la tabla correspondiente a la
entidad. Su único parámetro es:

- **schema**: nombre del esquema.

#### Método setSelectFilter

El método **setSelectFilter** de la meta‑entidad se utiliza para
establecer el filtro de selección de las operaciones select, export y
report de las vistas (páginas) de consulta y/o registro de la entidad.
Solo las instancias de la entidad que cumplen con los criterios del
filtro son incluidas en el resultado de estas operaciones.

El método **setSelectFilter** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setSelectFilter(BooleanExpression filter)

Establece el filtro de selección de las operaciones select, export y
report. Su único parámetro es:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](#definición-de-expresiones) de
  este mismo documento.

#### Método setSelectFilterTag

El método **setSelectFilterTag** de la meta‑entidad se utiliza para
establecer la descripción del filtro de selección de la operación
select, export y report que se almacena en el archivo de recursos por
defecto. En caso de que el archivo de recursos para el idioma
seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setSelectFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setSelectFilterTag(String tag)

Establece la descripción del filtro de selección de la operación select.
Su único parámetro es:

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  selección.

#### Método setSqlName

El método **setSqlName** de la meta‑entidad se utiliza para establecer
el nombre de la tabla de la base de datos correspondiente a la entidad.
Si este método no es ejecutado, el nombre de la tabla se determina a
partir del nombre de la meta‑entidad, sustituyendo cada letra mayúscula
por un guion bajo (underscore) seguido de la letra convertida en
minúscula.

El método **setSqlName** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setSqlName(String sqlName)

Establece el nombre de la tabla correspondiente a la entidad. Su único
parámetro es:

- **sqlName**: nombre de la tabla.

#### Método setTableResponsiveMode

El método protegido **setTableResponsiveMode** de la meta‑entidad se
utiliza para establecer el modo responsive de las vistas (páginas) de
consulta y/o registro tabular de la entidad.

El método **setTableResponsiveMode** debe ejecutarse en el método
**settleAttributes** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setTableResponsiveMode(TableResponsiveMode responsiveMode)

Establece el modo responsive de las vistas (páginas) de consulta y/o
registro tabular de la entidad. Su único parámetro es:

- **responsiveMode**: modo responsive de las vistas (páginas) de
  consulta y/o registro tabular de la entidad. Seleccione AUTO o
  PRIORITY para mostrar las columnas de la tabla dependiendo de su
  prioridad, según el tamaño de la pantalla; la diferencia entre estas
  opciones es que, especificando AUTO, la prioridad de las columnas se
  determina de manera automática. Seleccione REFLOW para mostrar todas
  las columnas, apiladas o no, según el tamaño de la pantalla.
  Seleccione NONE para que la tabla no sea responsive. Seleccione
  UNSPECIFIED para usar el valor establecido mediante el método
  **setDefaultEntityTableViewResponsiveMode** del meta-proyecto, cuyo
  valor inicial es AUTO.

#### Método setUpdateFilter

El método **setUpdateFilter** de la meta‑entidad se utiliza para
establecer el filtro de selección de la operación update que se
implementa en las vistas (páginas) de registro de la entidad y,
opcionalmente, en el trigger before update de la tabla de la base de
datos que corresponde a la entidad. Solo las instancias de la entidad
que cumplen con los criterios del filtro podrán ser modificadas con la
operación update.

El método **setUpdateFilter** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene dos firmas, las cuales se
describen a continuación.

setUpdateFilter(BooleanExpression filter)

Establece el filtro de selección de la operación update. Su único
parámetro es:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](#definición-de-expresiones) de
  este mismo documento.

setUpdateFilter(BooleanExpression filter, boolean whereverPossible)

Establece el filtro de selección de la operación update. Sus parámetros
son:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](#definición-de-expresiones) de
  este mismo documento.

- **whereverPossible**: `true` para implementar el filtro también en el
  trigger before update.

#### Método setUpdateFilterTag

El método **setUpdateFilterTag** de la meta‑entidad se utiliza para
establecer la descripción del filtro de selección de la operación update
que se almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setUpdateFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑entidad y tiene una sola firma, la cual se
describe a continuación.

setUpdateFilterTag(String tag)

Establece la descripción del filtro de selección de la operación update.
Su único parámetro es:

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  selección.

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
  [setProjectTextingEnabled](#método-setprojecttextingenabled) y
  [setDefaultSMSProvider](#método-setdefaultsmsprovider)). Su valor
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

  - [PasswordField](#anotación-passwordfield)

  - 

  - [BigDecimalField](#anotación-bigdecimalfield)[BigIntegerField](#anotación-bigintegerfield)

  - [BinaryField](#anotación-binaryfield)

  - [BooleanField](#anotación-booleanfield)

  - [NumericField](#anotación-numericfield)

  - [StringField](#anotación-stringfield)

  - [DateField](#anotación-datefield)

  - 

  - [TimeField](#anotación-timefield)

[TimestampField](#anotación-timestampfield)

- Anotaciones para establecer el rol de la propiedad en la entidad:

  - 

  - [BusinessKey](#anotación-businesskey)[NameProperty](#anotación-nameproperty)

  - 

  - [DescriptionProperty](#anotación-descriptionproperty)[ImageProperty](#anotación-imageproperty)

  - [UserProperty](#anotación-userproperty)

  - [VersionProperty](#anotación-versionproperty)

  - [ParentProperty](#anotación-parentproperty)

  - [OwnerProperty](#anotación-ownerproperty)

  - 

  - [SegmentProperty](#anotación-segmentproperty)[SequenceProperty](#anotación-sequenceproperty)

  - 

[InactiveIndicator](#anotación-inactiveindicator)

- Anotaciones para referencias:

  - [Allocation](#_Anotación_Allocation_1)

  - [ManyToOne](#anotación-manytoone)

  - 

  - [OneToOne](#anotación-onetoone)[EntityReferenceConversionValidation](#anotación-entityreferenceconversionvalidation-1)

  - [EntityReferenceDisplay](#anotación-entityreferencedisplay)

  - [EntityReferenceSearch](#anotación-entityreferencesearch-1)

  - [QueryMapping](#anotación-querymapping)

  - 

[Filter](#anotación-filter)

- Anotaciones relacionadas con la base de datos:

  - [PrimaryKey](#anotación-primarykey)

  - 

  - [UniqueKey](#anotación-uniquekey)

  - [ForeignKey](#anotación-foreignkey)

  - [BaseField](#anotación-basefield)[ColumnField](#anotación-columnfield)

  - [DiscriminatorColumn](#anotación-discriminatorcolumn)

- Otras anotaciones:

  - [EmbeddedDocument](#anotación-filereference)

  - [FileReference](#anotación-filereference)

  - [GraphicImage](#anotación-graphicimage)

  - [MasterSequence](#anotación-mastersequence)

  - [PropertyAggregation](#anotación-propertyaggregation)

  - [UniformResourceLocator](#anotación-uniformresourcelocator)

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
módulos del proyecto](#definición-de-módulos).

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
InheritanceMapping](#anotación-inheritancemapping)). Cuando la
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
[Anotación DiscriminatorValue](#anotación-discriminatorvalue))**.** Esta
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
  [lista general](#lista-de-sitios-web-permitidos-o-no-permitidos)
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
[setSearchQueryFilter](#método-setsearchqueryfilter) para definir el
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
  EntityClass](#anotación-entityclass)); TABLE_AND_DETAIL, si la entidad
  es del mismo tipo de recurso que la entidad referenciada (maestro)
  pero no es existencialmente independiente (vea [Anotación
  EntityClass](#anotación-entityclass)); NONE en los demás casos.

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

- **start** \[<u>1</u>:100\]: especifica el primer número de la serie.
  Debe ser un número entero del 1 al 10.000. El valor predeterminado es
  1.

- **step** \[<u>1</u>:100\]: específica el operando para la regla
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
setUserEntityClass](#método-setapplicationmessageentityclass)). Al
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

- **autoComplete** {<u>UNSPECIFIED</u>, OFF, ON, NEW_PASSWORD}:
  especifica si los campos de entrada de la propiedad deben tener
  habilitado, o no, el autocompletado. Cuando el usuario comienza a
  escribir en un campo que tiene habilitado el autocompletado, el
  navegador debe mostrar y permitir seleccionar alguna de las
  contraseñas escritas anteriormente. El valor de **autoComplete** es
  uno de los elementos de la enumeración **AutoComplete**. Seleccione ON
  u OFF para habilitar o inhabilitar el autocompletado, respectivamente.
  Seleccione NEW_PASSWORD en lugar de ON para que, además de contraseñas
  escritas anteriormente, el navegador ofrezca a los usuarios
  contraseñas generadas automáticamente. Alternativamente, omita el
  atributo o seleccione UNSPECIFIED para utilizar el valor
  predeterminado. El valor predeterminado es OFF. El valor de este
  atributo también se puede especificar mediante el método
  **setAutoComplete** de la propiedad. **ADVERTENCIA**: el navegador
  podría ignorar la opción de autocompletado dada por la aplicación.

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
  (vea [Método setDefaultValue](#método-setdefaultvalue)); en caso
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
  [Anotación ParameterField](#anotación-parameterfield)); y no tiene
  valor por omisión aplicable a la operación insert (vea el [Método
  setDefaultValue](#método-setdefaultvalue) y el elemento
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
  ParameterField](#anotación-parameterfield)); y no tiene valor por
  omisión aplicable a la operación update (vea el [Método
  setDefaultValue](#método-setdefaultvalue) y el elemento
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
  FileReference](#anotación-filereference)); en caso contrario es FALSE.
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
  FileReference](#anotación-filereference)); en caso contrario es FALSE.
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
  archivo (vea [Anotación FileReference](#anotación-filereference)); en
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
  FileReference](#anotación-filereference)); en caso contrario es FALSE.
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
  FileReference](#anotación-filereference)); en caso contrario es FALSE.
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
  FileReference](#anotación-filereference)); en caso contrario es FALSE.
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
  FileReference](#anotación-filereference)); o si la propiedad tiene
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
  [setDefaultPropertyFieldSerializable](#método-setdefaultpropertyfieldserializable)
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
  [setDefaultPropertyFieldSerializableIUID](#método-setdefaultpropertyfieldserializableiuid)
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
  setUserEntityClass](#método-setapplicationmessageentityclass)).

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
      [setDefaultCharacterKeyMaxLength](#método-setdefaultcharacterkeymaxlength)

      - Valor preestablecido: 30

    - Método valor máximo:
      [setMaximumStringIndexMaxLength](#método-setmaximumstringindexmaxlength)

      - Valor preestablecido: 1.596

  - Propiedades Nombre (`@NameProperty`)

    - Método valor predeterminado:
      [setDefaultNamePropertyMaxLength](#método-setdefaultnamepropertymaxlength)

      - Valor preestablecido: 100

    - Método valor máximo:
      [setMaximumStringIndexMaxLength](#método-setmaximumstringindexmaxlength)

      - Valor preestablecido: 1.596

  - Otras propiedades indexadas (`@UniqueKey`, `@ColumnField` con
    `index` o `unique`)

    - Método valor predeterminado:
      [setDefaultStringIndexMaxLength](#método-setdefaultstringindexmaxlength)

      - Valor preestablecido: 1.596

    - Método valor máximo:
      [setMaximumStringIndexMaxLength](#método-setmaximumstringindexmaxlength)

      - Valor preestablecido: 1.596

  - Propiedades Descripción (`@DescriptionProperty`)

    - Método valor predeterminado:
      [setDefaultDescriptionPropertyMaxLength](#método-setdefaultdescriptionpropertymaxlength)

      - Valor preestablecido: 2.000

    - Método valor máximo:
      [setMaximumStringFieldMaxLength](#método-setmaximumstringfieldmaxlength)

      - Valor preestablecido: 32.767

  - Propiedades URL (`@UrlProperty`, `@UniformResourceLocator`)

    - Método valor predeterminado:
      [setDefaultUrlPropertyMaxLength](#método-setdefaulturlpropertymaxlength)

      - Valor preestablecido: 2.000

    - Método valor máximo:
      [setMaximumStringFieldMaxLength](#método-setmaximumstringfieldmaxlength)

      - Valor preestablecido: 32.767

  - Documentos incrustados (`@EmbeddedDocument`)

    - Método valor predeterminado:
      [setDefaultEmbeddedDocumentMaxLength](#método-setdefaultembeddeddocumentmaxlength)

      - Valor preestablecido: 2.000

    - Método valor máximo:
      [setMaximumStringFieldMaxLength](#método-setmaximumstringfieldmaxlength)

      - Valor preestablecido: 32.767

  - Referencias a archivos (`@FileReference`)

    - Método valor predeterminado:
      [setDefaultFileReferenceMaxLength](#método-setdefaultfilereferencemaxlength)

      - Valor preestablecido: 2.000

    - Método valor máximo:
      [setMaximumStringFieldMaxLength](#método-setmaximumstringfieldmaxlength)

      - Valor preestablecido: 32.767

  - Las demás propiedades

    - Método valor predeterminado:
      [setDefaultStringFieldMaxLength](#método-setdefaultstringfieldmaxlength)

      - Valor preestablecido: 2.000

    - Método valor máximo:
      [setMaximumStringFieldMaxLength](#método-setmaximumstringfieldmaxlength)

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

- **autoComplete** {<u>UNSPECIFIED</u>, OFF, ON}: especifica si los
  campos de entrada de la propiedad deben tener habilitado, o no, el
  autocompletado. Cuando el usuario comienza a escribir en un campo que
  tiene habilitado el autocompletado, el navegador debe mostrar y
  permitir seleccionar alguno de los valores escritos anteriormente. El
  valor de **autoComplete** es uno de los elementos de la enumeración
  **AutoComplete**. Seleccione ON u OFF para habilitar o inhabilitar el
  autocompletado, respectivamente. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  navegador. El valor de este elemento también se puede especificar
  mediante el método **setAutoComplete** de la meta‑propiedad.

- **letterCase** {<u>UNSPECIFIED</u>, LOWER, UPPER, CAPITALIZED}:
  especifica la conversión que se debe realizar al almacenar valores de
  la propiedad en la base de datos. Su valor es uno de los elementos de
  la enumeración **LetterCase**. Seleccione LOWER, UPPER o CAPITALIZED
  para convertir todos los caracteres a minúsculas, todos a mayúsculas,
  o para capitalizar (convertir el primer carácter de cada palabra a
  mayúscula y el resto a minúsculas), respectivamente. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para no ejecutar conversión
  alguna. El valor de este elemento también se puede especificar
  mediante el método **setLetterCase** de la meta‑propiedad.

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
  general](#lista-de-sitios-web-permitidos-o-no-permitidos) definida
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
  general](#lista-de-sitios-web-permitidos-o-no-permitidos) definida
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
setUserEntityClass](#método-setapplicationmessageentityclass)). La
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

  - [setDefaultAnchorLabel](#método-setdefaultanchorlabel)

  - [setDefaultAnchoredLabel](#método-setdefaultanchoredlabel)

  - [setDefaultLabel](#método-setdefaultlabel-1)

  - [setDefaultShortLabel](#método-setdefaultshortlabel-1)

  - [setDefaultColumnHeader](#método-setdefaultdefaultcolumnheader)

  - [setDefaultDescription](#método-setdefaultdescription-1)

  - [setDefaultShortDescription](#método-setdefaultshortdescription-1)

  - [setDefaultTooltip](#método-setdefaulttooltip-1)

  - [setDefaultSymbol](#método-setdefaultsymbol)

  - [setDefaultGraphicImageTooltip](#método-setdefaultgraphicimagetooltip)

  - [setDefaultRangeErrorMessage](#método-setdefaultrangeerrormessage)

  - [setDefaultRegexErrorMessage](#método-setdefaultregexerrormessage)

  - [setCalculableValueTag](#método-setcalculablevaluetag)

  - [setDefaultValueTag](#método-setdefaultvaluetag)

  - [setInitialValueTag](#método-setinitialvaluetag)

  - [setMaximumValueTag](#método-setmaximumvaluetag)

  - [setMinimumValueTag](#método-setminimumvaluetag)

  - [setModifyingFilterTag](#método-setmodifyingfiltertag)

  - [setNullifyingFilterTag](#método-setnullifyingfiltertag)

  - [setRenderingFilterTag](#método-setrenderingfiltertag)

  - [setRequiringFilterTag](#método-setrequiringfiltertag)

  - [setInsertFilterTag](#método-setinsertfiltertag)

  - [setMasterDetailFilterTag](#método-setmasterdetailfiltertag)

  - [setSearchQueryFilterTag](#método-setsearchqueryfiltertag)

  - [setLocalizedAggregateTitle](#método-setlocalizedaggregatetitle)

  - [setLocalizedAnchorLabel](#método-setlocalizedanchorlabel)

  - 

  - [setLocalizedAnchoredLabel](#método-setlocalizedanchoredlabel)[setLocalizedLabel](#método-setlocalizedlabel-1)

  - [setLocalizedShortLabel](#método-setlocalizedshortlabel-1)

  - [setDefaultColumnHeader](#método-setlocalizedlocalizedcolumnheader)

  - [setLocalizedDescription](#método-setlocalizeddescription-1)

  - [setLocalizedShortDescription](#método-setlocalizedshortdescription-1)

  - [setLocalizedTooltip](#método-setlocalizedtooltip-1)

  - [setLocalizedSymbol](#método-setlocalizedsymbol)

  - [setLocalizedGraphicImageTooltip](#método-setlocalizedgraphicimagetooltip)

  - [setLocalizedCalculableValueTag](#método-setlocalizedcalculablevaluetag)

  - [setLocalizedDefaultValueTag](#método-setlocalizeddefaultvaluetag)

  - [setLocalizedInitialValueTag](#método-setlocalizedinitialvaluetag)

  - [setLocalizedMaximumValueTag](#método-setlocalizedmaximumvaluetag)

  - [setLocalizedMinimumValueTag](#método-setlocalizedminimumvaluetag)

  - [setLocalizedRangeErrorMessage](#método-setlocalizedrangeerrormessage)

  - [setLocalizedRegexErrorMessage](#método-setlocalizedregexerrormessage)

  - [setLocalizedModifyingFilterTag](#método-setlocalizedmodifyingfiltertag)

  - [setLocalizedNullifyingFilterTag](#método-setlocalizednullifyingfiltertag)

  - [setLocalizedRenderingFilterTag](#método-setlocalizedrenderingfiltertag)

  - [setLocalizedRequiringFilterTag](#método-setlocalizedrequiringfiltertag)

  - [setLocalizedInsertFilterTag](#método-setlocalizedinsertfiltertag)

  - [setLocalizedMasterDetailFilterTag](#método-setlocalizedmasterdetailfiltertag)

  - [setLocalizedSearchQueryFilterTag](#método-setlocalizedsearchqueryfiltertag)

  - [setMasterDependentProperties](#método-setmasterdependentproperties)

  - [setMissingInstanceQuickAddingMasterOverride](#método-setmissinginstancequickaddingmasteroverride)

  - [setMissingValueGraphicImageName](#método-setmissingvaluegraphicimagename)

  - [setNullValueGraphicImageName](#método-setnullvaluegraphicimagename)

  - [setUnnecessaryValueGraphicImageName](#método-setunnecessaryvaluegraphicimagename)

- Métodos para establecer filtros:

  - [setModifyingFilter](#método-setmodifyingfilter)

  - [setNullifyingFilter](#método-setnullifyingfilter)

  - [setRenderingFilter](#método-setrenderingfilter)

  - [setRequiringFilter](#método-setrequiringfilter)

  - [setRemoveInstanceArray](#método-setremoveinstancearray)

  - [setSearchInstanceArray](#método-setsearchinstancearray)

  - [setSearchQueryFilter](#método-setsearchqueryfilter)

  - 

  - [setSearchValueFilterFromSearchQueryFilter](#método-setsearchvaluefilterfromsearchqueryfilter)[addSearchValueFilterProperty](#método-addsearchvaluefilterproperty)

- Métodos para establecer valores:

  - [addInitialValueReferencedProperties](#método-addinitialvaluereferencedproperties)

  - [keepCountOn](#método-keepcounton)

  - [keepTallyOn](#método-keeptallyon)

  - [keepSumOn](#método-keepsumon)

  - [setCalculableValueExpression](#método-setcalculablevalueexpression)

  - [setCalculableValueEntityReference](#método-setcalculablevalueentityreference)

  - [setGraphicImageNameExpression](#método-setgraphicimagenameexpression)

  - [setGraphicImageFontAwesomeClassNameExpression](#método-setgraphicimagefontawesomeclassnameexpression)

  - [setDefaultValue](#método-setdefaultvalue)

  - [setInitialValue](#método-setinitialvalue)

  - [setMaxValue](#método-setmaxvalue)

  - [setMinValue](#método-setminvalue)

  - [setPrimalDefaultValue](#método-setprimaldefaultvalue)

  - [setPrimalInitialValue](#método-setprimalinitialvalue)

  - [setPrimalMaxValue](#método-setprimalmaxvalue)

  - [setPrimalMinValue](#método-setprimalminvalue)

- Métodos relacionados con la base de datos:

  - [setSqlName](#método-setsqlname-1)

#### Método addInitialValueReferencedProperties

El método **addInitialValueReferencedProperties** se utiliza para
agregar otras propiedades de la misma entidad al mapa de propiedades
referenciadas por la expresión de valor inicial de esta propiedad. Si la
propiedad tiene valor inicial, establecido mediante el método
[setInitialValue](#método-setinitialvalue), su valor es reinicializado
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
anotación [StringField](#anotación-stringfield)) que se almacena en el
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
anotación [StringField](#anotación-stringfield)) que se almacena en el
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
[setRenderingFilter](#método-setrenderingfilter)).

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
  la sección [Definición de expresiones](#definición-de-expresiones) de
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
  la sección [Definición de expresiones](#definición-de-expresiones) de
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
  expresiones](#definición-de-expresiones) de este mismo documento.

setRenderingFilter(BooleanExpression filter, boolean readOnly)

Establece el filtro presentación de la propiedad. Sus parámetros son:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](#definición-de-expresiones) de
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
  la sección [Definición de expresiones](#definición-de-expresiones) de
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
  la sección [Definición de expresiones](#definición-de-expresiones) de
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
  la sección [Definición de expresiones](#definición-de-expresiones) de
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
  expresiones](#definición-de-expresiones) de este mismo documento.

setRenderingFilter(BooleanExpression filter, boolean readOnly)

Establece el filtro presentación de la colección. Sus parámetros son:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](#definición-de-expresiones) de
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
  la sección [Definición de expresiones](#definición-de-expresiones) de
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
> anotaciones [ExportOperationClass](#anotación-exportoperationclass) y
> [ReportOperationClass](#anotación-reportoperationclass),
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
PropertyField](#anotación-propertyfield)) es 0.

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
**startWith** de la anotación [EntityClass](#anotación-entityclass); y a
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

  - [setCalculableValueExpression](#método-setcalculablevalueexpression)

  - [setGraphicImageNameExpression](#método-setgraphicimagenameexpression)

  - [setGraphicImageFontAwesomeClassNameExpression](#método-setgraphicimagefontawesomeclassnameexpression)

  - [setDefaultValue](#método-setdefaultvalue)

  - [setInitialValue](#método-setinitialvalue)

  - [setMaxValue](#método-setmaxvalue)

  - [setMinValue](#método-setminvalue)

- Métodos para definir valores de parámetros:

  - [setCurrentValue](#método-setcurrentvalue)

  - [setDefaultValue](#método-setdefaultvalue-1)

  - [setInitialValue](#método-setinitialvalue-1)

  - [setMaxValue](#método-setmaxvalue-1)

  - [setMinValue](#método-setminvalue-1)

- Métodos para definir filtros de operaciones:

  - [setSelectFilter](#método-setselectfilter)

  - [setUpdateFilter](#método-setupdatefilter)

  - [setDeleteFilter](#método-setdeletefilter)

  - 

  - [setInsertFilter](#método-setinsertfilter)[setMasterDetailFilter](#método-setmasterdetailfilter)

- Métodos para definir filtros de propiedades:

  - [setModifyingFilter](#método-setmodifyingfilter)

  - [setNullifyingFilter](#método-setnullifyingfilter)

  - [setRenderingFilter](#método-setrenderingfilter)

  - [setRequiringFilter](#método-setrequiringfilter)

  - [setSearchQueryFilter](#método-setsearchqueryfilter)

  - 

  - [setSearchValueFilterFromSearchQueryFilter](#método-setsearchvaluefilterfromsearchqueryfilter)[addSearchValueFilterProperty](#método-addsearchvaluefilterproperty)

- Métodos para definir filtros de parámetros:

  - [setModifyingFilter](#método-setmodifyingfilter-1)

  - [setNullifyingFilter](#método-setnullifyingfilter-2)

  - [setRenderingFilter](#método-setrenderingfilter-3)

  - [setRequiringFilter](#método-setrequiringfilter-1)

  - [setSearchQueryFilter](#método-setsearchqueryfilter-1)

  - [setSearchValueFilterFromSearchQueryFilter](#método-setsearchvaluefilterfromsearchqueryfilter-1)

  - [addSearchValueFilterProperty](#método-addsearchvaluefilterproperty)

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
  EJB](#implementación-de-predicados-mediante-clases-ejb) del [apéndice
  5](#apéndice-5-refinación-de-aplicaciones-jee2).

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
tiempo correspondiente a la [propiedad estado](#anotación-stateproperty)
de la entidad en las vistas (páginas) de consulta detallada de la
entidad. La línea de tiempo muestra solo los estados que están en el
*camino feliz* de la entidad, los cuales se definen mediante el método
[setHappyPath](#método-sethappypath).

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
estado](#anotación-stateproperty) de la entidad en sus vistas (páginas)
de consulta detallada. La línea de tiempo muestra solo los estados que
están en el *camino feliz* de la entidad, los cuales se definen mediante
el método [setHappyPath](#método-sethappypath).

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
negocio](#metaprogramación-de-operaciones-de-negocio) en este mismo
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

