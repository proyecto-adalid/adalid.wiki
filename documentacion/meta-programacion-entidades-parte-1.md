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
1](meta-programacion-apendices#apéndice-1-meta-entidades-predefinidas-de-jee2) de este documento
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

  - [EntityClass](#anotación-entityclass)

  - [EntityCodeGen](#anotación-entitycodegen)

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

  - [EntityReferenceConversionValidation](meta-programacion-operaciones#anotación-entityreferenceconversionvalidation)

  - [EntityReferenceDisplay](meta-programacion-operaciones#anotación-entityreferencedisplay)

  - [EntityReferenceSearch](meta-programacion-operaciones#anotación-entityreferencesearch)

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
DiscriminatorColumn](meta-programacion-entidades-parte-2#anotación-discriminatorcolumn)) que identifica la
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
  [addAttribute](meta-programacion-proyectos#método-addattribute)). Cada vista (página) de la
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
  [setHelpFileName](meta-programacion-proyectos#método-sethelpfilename) de la meta‑entidad.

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
  [ProjectModule](meta-programacion-proyectos#anotación-projectmodule) del módulo al que pertenece
  la entidad. El valor de este elemento también se puede especificar
  mediante el método protegido
  [setHelpFileAutoName](meta-programacion-proyectos#método-sethelpfileautoname) de la meta‑entidad.

- **helpFileAutoType**: especifica el tipo (la extensión sin el punto)
  de los nombres de archivo de ayuda generados automáticamente. Este
  elemento solo se utiliza si el valor especificado, o determinado, para
  el elemento **helpFileAutoName** es DISPLAY o ENTITY. Su valor puede
  ser **html**, **xhtml**, **pdf**, **gif**, **jpg**, **jpeg** o
  **png**. Especifique **xhtml** para utilizar los archivos de ayuda
  generados por la clase utilitaria **WebAppHelp**. El valor
  predeterminado del atributo es el valor del elemento
  **helpFileAutoType** de la anotación
  [ProjectModule](meta-programacion-proyectos#anotación-projectmodule) del módulo al que pertenece
  la entidad. El valor de este elemento también se puede especificar
  mediante el método protegido
  [setHelpFileAutoType](meta-programacion-proyectos#método-sethelpfileautotype) de la meta‑entidad.

- **startWith** \[**0:2.147.483.647**\]: específica el valor de la clave
  primaria de la primera instancia definida en la meta‑entidad. Su valor
  debe ser un número entero entre 0 y 2.147.483.647. El valor
  predeterminado es 1. Para más información sobre la definición de
  instancias en la meta‑entidad, vea la sección [Definición de
  instancias](meta-programacion-entidades-parte-3#definición-de-instancias) de este mismo documento.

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
  [setDefaultEntityCodeGenBPL](meta-programacion-proyectos#método-setdefaultentitycodegenbpl) del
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
  [setDefaultEntityCodeGenBWS](meta-programacion-proyectos#método-setdefaultentitycodegenbws) del
  proyecto maestro. El valor de este elemento también se puede
  especificar mediante los métodos **setBwsCodeGenEnabled** de la
  meta‑entidad y del proyecto maestro. La generación del código BWS
  también depende del valor especificado mediante los métodos
  [setInternetAccessAllowed](meta-programacion-proyectos#método-setwebservicesenabled) y
  [setWebServicesEnabled](meta-programacion-proyectos#método-setwebservicesenabled) del proyecto
  maestro, y del elemento serviceable de la anotación
  [ProcessOperationClass](meta-programacion-operaciones#anotación-processoperationclass) de cada
  operación de la entidad. Las aplicaciones generadas con **jee2**
  implementan los Business Web Services mediante servicios web RESTful.

- ~~**csv** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o no,
  generar código de importación de archivos CSV para la entidad. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para generar código para importar; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es FALSE, pero se puede cambiar
  utilizando el método **setCsvCodeGenEnabled** de la meta‑entidad~~.
  **ADVERTENCIA**: este elemento ha sido marcado como obsoleto. A partir
  de la versión 7.0, cada entidad puede tener varias operaciones de
  importación, no solo de archivos CSV, también de archivos JSON; el
  código de importación se genera para las operaciones de clase que
  extiendan **ProcessOperation** e implementen **CsvImportOperation** o
  **JsonImportOperation**. Por ahora no se elimina, para mantener la
  compatibilidad con versiones anteriores, pero será eliminado en una
  próxima versión.

- **daf** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o no,
  generar una fachada de acceso a datos (código DAF, por las siglas en
  inglés de Data Access Façade) para la entidad. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE para generar
  una fachada; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE, pero se puede cambiar utilizando el método
  [setDefaultEntityCodeGenDAF](meta-programacion-proyectos#método-setdefaultentitycodegendaf) del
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
  [setDefaultEntityCodeGenFWS](meta-programacion-proyectos#método-setdefaultentitycodegenfws) del
  proyecto maestro. El valor de este elemento también se puede
  especificar mediante los métodos **setFwsCodeGenEnabled** de la
  meta‑entidad y del proyecto maestro. La generación del código FWS
  también depende del valor especificado mediante los métodos
  [setInternetAccessAllowed](meta-programacion-proyectos#método-setwebservicesenabled) y
  [setWebServicesEnabled](meta-programacion-proyectos#método-setwebservicesenabled) del proyecto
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
  [setDefaultEntityCodeGenGUI](meta-programacion-proyectos#método-setdefaultentitycodegengui) del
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
  [setDefaultEntityCodeGenSQL](meta-programacion-proyectos#método-setdefaultentitycodegensql) del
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
  [setDefaultEntityCodeGenSMC](meta-programacion-proyectos#método-setdefaultentitycodegensmc) del
  proyecto maestro.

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
  negocio](meta-programacion-entidades-parte-3#definición-de-operaciones-de-negocio) de este mismo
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
  aplicación (vea el método [addAttribute](meta-programacion-proyectos#método-addattribute)). Cada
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
  [setDatabaseOperationConfirmationRequired](meta-programacion-proyectos#método-setdatabaseoperationconfirmationrequired)
  del proyecto maestro.

- **proofOfPresence** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la
  operación requiere una prueba de presencia (verificación de usuario)
  usando una passkey para poder ejecutarla. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE para
  solicitar el passkey; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE. Opcionalmente, para definir el periodo de
  validez de las pruebas de presencia, se pueden agregar al archivo de
  configuración del servidor de aplicaciones las propiedades del sistema
  ***alias*.project.pop.absolute.timeout** y
  ***alias*.project.pop.idle.timeout**, donde ***alias*** corresponde al
  alias del proyecto. También se pueden agregar omitiendo el prefijo
  ***alias.*** para que sean comunes a todos los proyectos. Estas
  propiedades determinan conjuntamente por cuánto tiempo sigue siendo
  válida una prueba de presencia. La propiedad
  **project.pop.absolute.timeout** establece el límite de validez
  absoluto: una vez transcurrido este tiempo, la prueba caduca
  indefectiblemente. Por su parte, la propiedad
  **project.pop.idle.timeout** actúa como un límite por inactividad:
  determina el tiempo máximo entre ejecuciones de operaciones que
  requieren prueba de presencia antes de que la prueba caduque
  prematuramente. El valor de ambas propiedades se expresa en minutos.
  El rango válido de **project.pop.idle.timeout** es de 0 a 15, y su
  valor por omisión es 5. El rango válido de
  **project.pop.absolute.timeout** es de **project.pop.idle.timeout** a
  60, y su valor por omisión es 4 veces el valor de
  **project.pop.idle.timeout**.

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

- **mode** {READING, WRITING, <u>BOTH</u>}: especifica el tipo de vistas
  (páginas) de presentación detallada que se generan para la entidad.
  Este elemento es relevante solo si el valor especificado, o
  determinado, para el elemento **enabled** es TRUE. Su valor es uno de
  los elementos de la enumeración **EntityViewMode**. Seleccione READING
  o WRITING para generar solo vistas de consulta o de registro,
  respectivamente. Seleccione BOTH u omita el elemento para generar
  vistas de consulta y de registro. El valor predeterminado del atributo
  es BOTH.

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
  [addAttribute](meta-programacion-proyectos#método-addattribute)). Cada vista de la entidad podría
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
  [setDatabaseOperationConfirmationRequired](meta-programacion-proyectos#método-setdatabaseoperationconfirmationrequired)
  del proyecto maestro.

- **proofOfPresence** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la
  operación requiere una prueba de presencia (verificación de usuario)
  usando una passkey para poder ejecutarla. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE para
  solicitar el passkey; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE. Opcionalmente, para definir el periodo de
  validez de las pruebas de presencia, se pueden agregar al archivo de
  configuración del servidor de aplicaciones las propiedades del sistema
  ***alias*.project.pop.absolute.timeout** y
  ***alias*.project.pop.idle.timeout**, donde ***alias*** corresponde al
  alias del proyecto. También se pueden agregar omitiendo el prefijo
  ***alias.*** para que sean comunes a todos los proyectos. Estas
  propiedades determinan conjuntamente por cuánto tiempo sigue siendo
  válida una prueba de presencia. La propiedad
  **project.pop.absolute.timeout** establece el límite de validez
  absoluto: una vez transcurrido este tiempo, la prueba caduca
  indefectiblemente. Por su parte, la propiedad
  **project.pop.idle.timeout** actúa como un límite por inactividad:
  determina el tiempo máximo entre ejecuciones de operaciones que
  requieren prueba de presencia antes de que la prueba caduque
  prematuramente. El valor de ambas propiedades se expresa en minutos.
  El rango válido de **project.pop.idle.timeout** es de 0 a 15, y su
  valor por omisión es 5. El rango válido de
  **project.pop.absolute.timeout** es de **project.pop.idle.timeout** a
  60, y su valor por omisión es 4 veces el valor de
  **project.pop.idle.timeout**.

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
[ManyToOne](meta-programacion-entidades-parte-2#anotación-manytoone) de propiedades que hacen referencia a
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
  [setProjectFilterSnippetPath](meta-programacion-proyectos#método-setprojectfiltersnippetpath) o
  si la entidad tiene una clave de negocio (vea la anotación
  [BusinessKey](meta-programacion-entidades-parte-2#anotación-businesskey)) y/o una propiedad nombre (vea
  la anotación [NameProperty](meta-programacion-entidades-parte-2#anotación-nameproperty)), en cuyo caso se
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

- **mode** {READING, WRITING, <u>BOTH</u>}: especifica el tipo de vistas
  (páginas) de presentación tabular que se generan para la entidad. Este
  elemento es relevante solo si el valor especificado, o determinado,
  para el elemento **enabled** es TRUE. Su valor es uno de los elementos
  de la enumeración **EntityViewMode**. Seleccione READING o WRITING
  para generar solo vistas de consulta o de registro, respectivamente.
  Seleccione BOTH u omita el elemento para generar vistas de consulta y
  de registro. El valor predeterminado del atributo es BOTH.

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
  [addAttribute](meta-programacion-proyectos#método-addattribute)). Cada vista de la entidad podría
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
  [BusinessKey](meta-programacion-entidades-parte-2#anotación-businesskey)) y/o una propiedad nombre (vea
  la anotación [NameProperty](meta-programacion-entidades-parte-2#anotación-nameproperty)), entonces se
  utiliza el snippet predeterminado para suministrar criterios de
  búsqueda en las vistas de las entidades del proyecto maestro (vea el
  método
  [setProjectFilterSnippetPath](meta-programacion-proyectos#método-setprojectfiltersnippetpath)).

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
  [BusinessKey](meta-programacion-entidades-parte-2#anotación-businesskey)) y/o una propiedad nombre (vea
  la anotación [NameProperty](meta-programacion-entidades-parte-2#anotación-nameproperty)), entonces se
  utiliza el snippet predeterminado para suministrar criterios de
  búsqueda en las vistas de las entidades del proyecto maestro (vea el
  método
  [setProjectFilterSnippetPath](meta-programacion-proyectos#método-setprojectfiltersnippetpath)).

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
[Anotación ParentProperty](meta-programacion-entidades-parte-2#anotación-parentproperty)**)**. Los
elementos de la anotación son:

- **enabled** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o
  no, generar las vistas. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para generar las vistas; en
  caso contrario, seleccione FALSE. Alternativamente, omita el elemento
  o seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es FALSE.

- **mode** {READING, WRITING, <u>BOTH</u>}: especifica el tipo de vistas
  (páginas) de presentación jerárquica que se generan para la entidad.
  Este elemento es relevante solo si el valor especificado, o
  determinado, para el elemento **enabled** es TRUE. Su valor es uno de
  los elementos de la enumeración **EntityViewMode**. Seleccione READING
  o WRITING para generar solo vistas de consulta o de registro,
  respectivamente. Seleccione BOTH u omita el elemento para generar
  vistas de consulta y de registro. El valor predeterminado del atributo
  es BOTH.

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
  [addAttribute](meta-programacion-proyectos#método-addattribute)). Cada vista de la entidad podría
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
  [setDatabaseOperationConfirmationRequired](meta-programacion-proyectos#método-setdatabaseoperationconfirmationrequired)
  del proyecto maestro.

- **proofOfPresence** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la
  operación requiere una prueba de presencia (verificación de usuario)
  usando una passkey para poder ejecutarla. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE para
  solicitar el passkey; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE. Opcionalmente, para definir el periodo de
  validez de las pruebas de presencia, se pueden agregar al archivo de
  configuración del servidor de aplicaciones las propiedades del sistema
  ***alias*.project.pop.absolute.timeout** y
  ***alias*.project.pop.idle.timeout**, donde ***alias*** corresponde al
  alias del proyecto. También se pueden agregar omitiendo el prefijo
  ***alias.*** para que sean comunes a todos los proyectos. Estas
  propiedades determinan conjuntamente por cuánto tiempo sigue siendo
  válida una prueba de presencia. La propiedad
  **project.pop.absolute.timeout** establece el límite de validez
  absoluto: una vez transcurrido este tiempo, la prueba caduca
  indefectiblemente. Por su parte, la propiedad
  **project.pop.idle.timeout** actúa como un límite por inactividad:
  determina el tiempo máximo entre ejecuciones de operaciones que
  requieren prueba de presencia antes de que la prueba caduque
  prematuramente. El valor de ambas propiedades se expresa en minutos.
  El rango válido de **project.pop.idle.timeout** es de 0 a 15, y su
  valor por omisión es 5. El rango válido de
  **project.pop.absolute.timeout** es de **project.pop.idle.timeout** a
  60, y su valor por omisión es 4 veces el valor de
  **project.pop.idle.timeout**.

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
> [setMultiApplication](meta-programacion-proyectos#método-setmultiapplication) del proyecto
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
> [setMultiApplication](meta-programacion-proyectos#método-setmultiapplication) del proyecto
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
  BaseField](meta-programacion-entidades-parte-2#anotación-basefield)), las tablas generadas no tienen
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

  - [addAllocationStrings](meta-programacion-operaciones#método-addallocationstrings)

- Métodos relacionados con la interfaz de la aplicación:

  - [setDefaultLabel](meta-programacion-proyectos#método-setdefaultlabel)

  - [setDefaultShortLabel](meta-programacion-proyectos#método-setdefaultshortlabel)

  - [setDefaultCollectionLabel](meta-programacion-operaciones#método-setdefaultcollectionlabel)

  - [setDefaultCollectionShortLabel](meta-programacion-operaciones#método-setdefaultcollectionshortlabel)

  - [setDefaultMenuOptionLabel](#método-setdefaultmenuoptionlabel)

  - [setDefaultDescription](meta-programacion-proyectos#método-setdefaultdescription)

  - [setDefaultShortDescription](meta-programacion-proyectos#método-setdefaultshortdescription)

  - [setDefaultTooltip](meta-programacion-operaciones#método-setdefaulttooltip)

  - [setDefaultTab](#método-setdefaulttab)

  - [setDeleteFilterTag](#método-setdeletefiltertag)

  - [setSelectFilterTag](#método-setselectfiltertag)

  - [setUpdateFilterTag](#método-setupdatefiltertag)

  - [setLocalizedLabel](meta-programacion-proyectos#método-setlocalizedlabel)

  - [setLocalizedShortLabel](meta-programacion-proyectos#método-setlocalizedshortlabel)

  - [setLocalizedCollectionLabel](meta-programacion-operaciones#método-setlocalizedcollectionlabel)

  - [setLocalizedCollectionShortLabel](meta-programacion-operaciones#método-setlocalizedcollectionshortlabel)

  - [setLocalizedMenuOptionLabel](#método-setlocalizedmenuoptionlabel)

  - [setLocalizedDescription](meta-programacion-proyectos#método-setlocalizeddescription)

  - [setLocalizedShortDescription](meta-programacion-proyectos#método-setlocalizedshortdescription)

  - [setLocalizedTooltip](meta-programacion-operaciones#método-setlocalizedtooltip)

  - [setLocalizedDeleteFilterTag](meta-programacion-proyectos#método-setlocalizeddescription)

  - [setLocalizedSelectFilterTag](meta-programacion-operaciones#método-setlocalizedtooltip)

  - [setLocalizedUpdateFilterTag](#método-setlocalizedupdatefiltertag)

  - [setHappyPath](#método-sethappypath)

  - [setHappyPathDisplaySpots](#método-sethappypathdisplayspots)

  - [setHelpDocument](meta-programacion-proyectos#método-sethelpdocument)

  - [setHelpFileAutoName](meta-programacion-proyectos#método-sethelpfileautoname)

  - [setHelpFileAutoType](meta-programacion-proyectos#método-sethelpfileautotype)

  - [setHelpFileName](meta-programacion-proyectos#método-sethelpfilename)

  - [setLinkOuterChildren](#método-setlinkouterchildren)

  - [setLinkOuterCollaterals](#método-setlinkoutercollaterals)

  - [setLinkOuterSiblings](#método-setlinkoutersiblings)

  - [setApplicationOrigin](meta-programacion-proyectos#método-setapplicationorigin)

  - [setApplicationContextRoot](meta-programacion-proyectos#método-setapplicationcontextroot)

  - [setApplicationConsolePath](meta-programacion-proyectos#método-setapplicationconsolepath)

  - [setApplicationReadingPath](meta-programacion-proyectos#método-setapplicationreadingpath)

  - [setApplicationWritingPath](meta-programacion-proyectos#método-setapplicationwritingpath)

  - [setGuiCodeGenEnabled](#método-setguicodegenenabled)

  - [setPrivateEntityClass](meta-programacion-proyectos#método-setprivateentityclass)

  - [setRemoveHeadingPropertyArray](#método-setremoveheadingpropertyarray)

  - [setRemoveHeadingPropertyNotInArray](#método-setremoveheadingpropertynotinarray)

  - [setTableResponsiveMode](#método-settableresponsivemode)

- Métodos relacionados con las operaciones:

  - [addSelectSegment](#método-addselectsegment)

  - [setSelectFilter](#método-setselectfilter)

  - [setUpdateFilter](#método-setupdatefilter)

  - [setDeleteFilter](#método-setdeletefilter)

  - [setInsertFilter](#método-setinsertfilter)

  - [setMasterDetailFilter](#método-setmasterdetailfilter)

  - [setOrderBy](#método-setorderby)

  - [setBplCodeGenEnabled](meta-programacion-proyectos#método-setbplcodegenenabled)

  - [setBwsCodeGenEnabled](meta-programacion-proyectos#método-setbwscodegenenabled)

  - [setFacadeServiceLenientCriteriaAllowed](#método-setfacadeservicelenientcriteriaallowed)

  - [setGeoJsonCoordinates](#método-setgeojsoncoordinates)

- Métodos relacionados con la base de datos:

  - [setAddOrderByToEntityViews](meta-programacion-proyectos#método-setaddorderbytoentityviews)

  - [setDatabaseConnection](#método-setdatabaseconnection)

  - [setSchema](#método-setschema)

  - [setSqlName](meta-programacion-entidades-parte-2#método-setsqlname)

  - [setDafCodeGenEnabled](meta-programacion-proyectos#método-setdafcodegenenabled)

  - [setFwsCodeGenEnabled](meta-programacion-proyectos#método-setfwscodegenenabled)

  - [setSqlCodeGenEnabled](meta-programacion-operaciones#método-setsqlcodegenenabled)

  - [setForeignEntityClass](meta-programacion-proyectos#método-setforeignentityclass)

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
  expresiones](meta-programacion-operaciones#definición-de-expresiones) de este mismo documento.

addSelectSegment(Segment segment, boolean initial)

Agrega un segmento de selección para las operaciones select, export y
report. Sus parámetros son:

- **segment**: expresión booleana que define un segmento de la entidad.
  Para más información sobre la definición de expresiones en la
  meta‑entidad, vea la sección [Definición de
  expresiones](meta-programacion-operaciones#definición-de-expresiones) de este mismo documento.

- **initial**: parámetro que define si el segmento será seleccionado al
  abrir las vistas (páginas) de consulta y/o registro de la entidad.

addSelectSegment(Segment... segments)

Agrega uno o más segmentos de selección para las operaciones select,
export y report. Su único parámetro es:

- **segments**: una o más expresiones booleanas que definen segmentos de
  la entidad. Para más información sobre la definición de expresiones en
  la meta‑entidad, vea la sección [Definición de
  expresiones](meta-programacion-operaciones#definición-de-expresiones) de este mismo documento.

**Nota**: la etiqueta corta de colección y la etiqueta de colección de
los segmentos agregados se utilizan en la interfaz de la aplicación como
etiqueta y descripción de los segmentos, respectivamente. Esos atributos
se establecen con los métodos
[setDefaultCollectionShortLabel](meta-programacion-operaciones#método-setdefaultcollectionshortlabel)
y [setDefaultCollectionLabel](meta-programacion-operaciones#método-setdefaultcollectionlabel),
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
[setMultiApplication](meta-programacion-proyectos#método-setmultiapplication) del proyecto maestro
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
[setMultiApplication](meta-programacion-proyectos#método-setmultiapplication) del proyecto maestro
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

#### Método setGeoJsonCoordinates

El método **setGeoJsonCoordinates** de la meta‑entidad se utiliza para
especificar las propiedades que representan las coordenadas geográficas
de esta entidad. Estos valores se utilizan típicamente para mapear la
ubicación del punto de la instancia, obtenida usualmente mediante la
importación de un archivo GeoJSON.

El método **setGeoJsonCoordinates** debe ejecutarse en el método
**settleProperties** de la meta‑entidad y tiene una sola firma, la cual
se describe a continuación.

setGeoJsonCoordinates(LongitudeProperty longitude, LatitudeProperty
latitude, ElevationProperty elevation)

Establece las propiedades que representan las coordenadas geográficas de
esta entidad. Sus parámetros son:

- **longitude**: propiedad de la entidad que almacena la longitud
  geográfica.

- **latitude**: propiedad de la entidad que almacena la latitud
  geográfica.

- **elevation**: propiedad de la entidad que almacena la elevación
  geográfica.

#### Método setFacadeServiceLenientCriteriaAllowed

El método **setFacadeServiceLenientCriteriaAllowed** se utiliza para
especificar si el servicio web de fachada (FWS, por las siglas en inglés
de Façade Web Service) generado para la entidad permite, o no, que los
criterios de búsqueda (el parámetro **criteria**) hagan referencia a
columnas cuyo acceso esté restringido para el usuario.

El valor predeterminado de este atributo es `false` (modo estricto):
cuando la función select de la entidad tiene parámetros con acceso
restringido, cualquier criterio de búsqueda que mencione una columna no
autorizada para el usuario es rechazado por el analizador SQL (HTTP
400), evitando que se puedan inferir valores ocultos mediante consultas
de sondeo.

Establezca este atributo en `true` (modo permisivo) únicamente cuando
necesite mantener compatibilidad hacia atrás con clientes existentes
(por ejemplo, aplicaciones móviles desplegadas) cuyos criterios de
búsqueda filtren por columnas ocultas al rol del usuario. Aun en modo
permisivo, las columnas no autorizadas continúan enmascarándose como
`NULL` en la cláusula `SELECT` de la consulta y el control de acceso a
nivel de filas (propietario y segmentos) sigue aplicándose normalmente.

El método **setFacadeServiceLenientCriteriaAllowed** debe ejecutarse en
el método **settleAttributes** de la meta‑entidad y tiene una sola
firma, la cual se describe a continuación.

setFacadeServiceLenientCriteriaAllowed(boolean allowed)

Establece si el servicio web de fachada generado para la entidad
permite, o no, que los criterios de búsqueda hagan referencia a columnas
cuyo acceso esté restringido para el usuario. Su único parámetro es:

- allowed: `true` o `false` para permitir, o no, criterios de búsqueda
  con columnas restringidas en el servicio web de fachada de la entidad.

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
  [Anotación ProjectModule](meta-programacion-proyectos#anotación-projectmodule)).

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
  [Anotación ProjectModule](meta-programacion-proyectos#anotación-projectmodule)).

#### Método setDatabaseConnection

El método **setDatabaseConnection** de la meta‑entidad permite
establecer el objeto para conexión a la base de datos en la que se
encuentra la tabla correspondiente a la entidad, lo cual solo es
necesario si la tabla no está definida en la base de datos del proyecto
(vea el método [setDatabaseName](meta-programacion-proyectos#método-setdatabasename) del proyecto).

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
  la sección [Definición de expresiones](meta-programacion-operaciones#definición-de-expresiones) de
  este mismo documento.

setDeleteFilter(BooleanExpression filter, boolean whereverPossible)

Establece el filtro de selección de la operación delete. Sus parámetros
son:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](meta-programacion-operaciones#definición-de-expresiones) de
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
  expresiones](meta-programacion-operaciones#definición-de-expresiones) de este mismo documento.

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
  expresiones](meta-programacion-operaciones#definición-de-expresiones) de este mismo documento.

#### Método setHappyPath

El método **setHappyPath** de la meta‑entidad se utiliza para establecer
la secuencia de estados que están en el *camino feliz* de la entidad. En
el contexto del modelado de información, el *camino feliz* (a veces
llamado *flujo feliz*) es un escenario predeterminado que no presenta
condiciones excepcionales o de error. La interfaz de usuario muestra el
*camino feliz* mediante una línea de tiempo en el campo que corresponde
a la [propiedad estado](meta-programacion-entidades-parte-2#anotación-stateproperty) de la entidad, en las
vistas (páginas) de consulta detallada y en el encabezado de vistas
Maestro/Detalle, en las que la entidad es el Maestro, dependiendo de lo
establecido con el método
[setHappyPathDisplaySpots](#método-sethappypathdisplayspots). La línea
de tiempo podría incluir la fecha, o fecha y hora, de la transición para
llegar a cada estado; para incluirla se utilizan los métodos
[setTransitionDate](meta-programacion-entidades-parte-3#método-settransitiondate) y
[setTransitionTimestamp](meta-programacion-entidades-parte-3#método-settransitiontimestamp) de la expresión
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
  la [propiedad estado](meta-programacion-entidades-parte-2#anotación-stateproperty) de la entidad.

#### Método setHappyPathDisplaySpots

El método **setHappyPathDisplaySpots** de la meta‑entidad se utiliza
para establecer los puntos donde la interfaz de usuario muestra el
*camino feliz* de la entidad. De forma predeterminada, el *camino feliz*
se muestra mediante una línea de tiempo en el campo que corresponde a la
[propiedad estado](meta-programacion-entidades-parte-2#anotación-stateproperty) de la entidad, en vistas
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
  [ProjectModule](meta-programacion-proyectos#anotación-projectmodule) del módulo al que pertenece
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
  [ProjectModule](meta-programacion-proyectos#anotación-projectmodule) del módulo al que pertenece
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
  aplicación (vea el método [addAttribute](meta-programacion-proyectos#método-addattribute)).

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
  acceso](meta-programacion-entidades-parte-3#definición-de-claves-de-acceso) de este mismo documento.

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
**heading** de la [Anotación PropertyField](meta-programacion-entidades-parte-2#anotación-propertyfield) de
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
**heading** de la [Anotación PropertyField](meta-programacion-entidades-parte-2#anotación-propertyfield) de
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
  la sección [Definición de expresiones](meta-programacion-operaciones#definición-de-expresiones) de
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
  la sección [Definición de expresiones](meta-programacion-operaciones#definición-de-expresiones) de
  este mismo documento.

setUpdateFilter(BooleanExpression filter, boolean whereverPossible)

Establece el filtro de selección de la operación update. Sus parámetros
son:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](meta-programacion-operaciones#definición-de-expresiones) de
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

