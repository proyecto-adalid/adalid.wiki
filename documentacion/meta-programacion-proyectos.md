# Meta‑programación de proyectos

Cada proyecto de su aplicación se debe definir mediante una clase Java
que extienda, directa o indirectamente, la clase **Project**. A las
clases Java que definen los proyectos de su aplicación se les conoce
como **meta‑proyectos**.

Los meta‑proyectos se dividen en:

- **Módulos**: proyectos que sirven para agrupar entidades
  funcionalmente relacionadas.

- **Maestros**: proyectos que sirven para generar la aplicación. Si
  utiliza el generador **jee2**, se debe definir extendiendo
  **ProyectoBase**, que a su vez extiende **Project**.

## Definición de módulos

Un módulo es un meta‑proyecto que sirve para agrupar entidades
funcionalmente relacionadas. El proyecto maestro contiene una lista de
módulos; y cada módulo contiene una lista de entidades. El proyecto
generado contendrá todas las entidades de todos los módulos del proyecto
maestro. Una misma entidad puede estar en varios módulos del proyecto.
Las entidades que no se encuentran en al menos uno de los módulos del
proyecto, no forman parte del proyecto generado.

En los módulos se debe definir un campo por cada entidad que integra el
módulo, como se muestra en el siguiente ejemplo.

``` java
public class Modulo1 extends Project {

    @Override
    protected void settleAttributes() {
        super.settleAttributes();
        setDefaultLabel("Personal");
        setDefaultDescription("Gestión de Personal");
    }

    Persona persona;
    Jurisdiccion jurisdiccion;

}
```

Un módulo también puede estar integrado otros módulos; se debe definir
un campo para cada submódulo que integra el módulo.

## Definición de proyectos maestros

Un proyecto maestro es un meta‑proyecto que sirve para generar la
aplicación.

En los proyectos maestros se debe definir un campo por cada módulo que
integra la aplicación. Si utiliza **jee2**, puede incluir los módulos
predefinidos de ese generador. Los módulos predefinidos de **jee2** son:

- **Auditoria**: módulo de auditoría; este módulo mantiene un registro
  de la ejecución de todas las funciones, procesos e informes de la
  aplicación y de todos los archivos cargados (uploaded) al servidor.

- **ControlAcceso**: módulo de control de acceso; este módulo está
  basado en el modelo de control de acceso por roles, donde se asignan
  funciones (operaciones) y usuarios a roles, y los permisos de un
  usuario son la suma de los permisos de los roles a los que se ha
  asignado el usuario.

- **ControlImportacion**: módulo de control de importación de archivos;
  este módulo mantiene un registro de los archivos importados por los
  procesos de importación de la aplicación. Este módulo es opcional;
  para la importación de archivos basta con incluir las entidades de
  este módulo en cualquier otro módulo y seguir las instrucciones de las
  secciones [Implementación de operaciones de importación de archivos
  CSV](meta-programacion-apendices#implementación-de-operaciones-de-importación-de-archivos-csv) e
  [Implementación de operaciones de importación de archivos
  JSON](meta-programacion-apendices#implementación-de-operaciones-de-importación-de-archivos-json)
  del apéndice 5.

- **ControlProcesos**: módulo de control de procesos; este módulo
  permite consultar los grupos de procesamiento y cancelar procesos que
  se encuentran en ejecución.

- **ControlServicios**: módulo de control de los servicios
  complementarios de la plataforma: gestión de vistas y de filtros de
  búsqueda. Este módulo solo es necesario para generar los roles
  predefinidos de esos servicios.

- **ControlPruebas**: módulo de control de pruebas; este módulo permite
  registrar casos, escenarios, programas y paquetes de prueba, y llevar
  control sobre la ejecución de las pruebas y sus resultados. Este
  módulo es opcional y solo es conveniente incluirlo en las fases de
  desarrollo y pruebas.

- **ControlTareas**: módulo de control de tareas; este módulo permite
  consultar y llevar el control de las tareas que cada usuario debe
  realizar.

- **ConfiguracionAvanzada**: módulo de configuración avanzada; este
  módulo permite la definición de textos dinámicos para los informes de
  la aplicación. Este módulo es opcional. Solo es necesario si la
  aplicación incluye informes con textos definidos por el usuario final.

Para generar la aplicación, el proyecto maestro debe incluir un método
main (público, estático, de tipo void y con un arreglo de tipo String
como único parámetro), en el cual se ejecuten los métodos build y
generate, como se muestra en el siguiente ejemplo.

``` java
@MasterProject(alias = "xyz2ap101")
public class Maestro extends ProyectoPrime {
    public static void main(String[] args) {
        setLocale(Locale.forLanguageTag("es"));
        Maestro.class.getDeclaredConstructor().newInstance().build(
            PLATAFORMA_MAVEN_POSTGRESQL_GLASSFISH
        );
    }
    @Override
    public void configureGenerator() {
        super.configureGenerator();
        loadEnvironmentVariables(LoggingLevel.INFO);
    }
    @Override
    protected void settleAttributes() {
        super.settleAttributes();
        setDefaultLabel("Gestión de Recursos Empresariales");
        setDefaultDescription("Gestión de Recursos Empresariales");
    }
    @ProjectModule(menu = Kleenean.TRUE, role = Kleenean.TRUE)
    ModuloClientes mod1;
    @ProjectModule(menu = Kleenean.TRUE, role = Kleenean.TRUE)
    ModuloDocumentos mod2;
    @ProjectModule(menu = Kleenean.TRUE, role = Kleenean.TRUE)
    ModuloPedidos mod3;
    @ProjectModule(menu = Kleenean.TRUE, role = Kleenean.TRUE,
        roleTypes = {RoleType.PROCESSOR, RoleType.READER})
    protected Auditoria modx10;
    @ProjectModule(menu = Kleenean.TRUE, role = Kleenean.TRUE)
    protected ControlAcceso modx20;
    @ProjectModule(menu = Kleenean.TRUE, menuType = MenuType.INQUIRY,
        role = Kleenean.TRUE, roleTypes = RoleType.READER)
    protected ControlImportacion modx30;
    @ProjectModule(role = Kleenean.TRUE, roleTypes = RoleType.PROCESSOR)
    protected ControlProcesos modx40;
    @ProjectModule(role = Kleenean.TRUE,
        roleTypes = {RoleType.PROCESSOR, RoleType.READER})
    protected ControlServicios modx50;
    @ProjectModule(role = Kleenean.TRUE,
        roleTypes = {RoleType.PROCESSOR, RoleType.READER})
    protected ControlTareas modx60;
    @ProjectModule(menu = Kleenean.TRUE, menuType = MenuType.REGISTRATION,
        role = Kleenean.TRUE,
        roleTypes = {RoleType.CONFIGURATOR, RoleType.READER})
    protected ConfiguracionAvanzada mody10;
}
```

El método build analiza los componentes del proyecto y de sus módulos, y
construye el PIM (Platform Independent Model) de la aplicación. El
método generate, que recibe como parámetro el nombre de la plataforma
para la cual generar la aplicación, transforma el modelo PIM, producido
por el método build, en PSM (Platform Specific Model) y finalmente
genera los archivos de la aplicación.

Si utiliza el generador **jee2**, el alias del proyecto maestro es el
nombre del directorio raíz de los archivos generados; por lo tanto, se
debe establecer un alias diferente antes de cada ejecución del método
generate, utilizando el método [setAlias](#método-setalias) o el
elemento alias de la anotación
[MasterProject](#anotación-masterproject).

El generador **jee2** ofrece cuatro variantes. Sus respectivos nombres
indican sus principales componentes. Las variantes de **jee2** son:

- PLATAFORMA_MAVEN_POSTGRESQL_GLASSFISH

- PLATAFORMA_MAVEN_POSTGRESQL_WILDFLY

- PLATAFORMA_MAVEN_ORACLE_GLASSFISH

- PLATAFORMA_MAVEN_ORACLE_WILDFLY

El siguiente ejemplo muestra el método main de un proyecto maestro que
genera la aplicación para cada una de las variantes de **jee2**.

``` java
    public static void main(String[] args) {
        setLocale(Locale.forLanguageTag("es"));
        Maestro maestro = new Maestro();
        maestro.build();
        maestro.setAlias("xyz1ap101");
        maestro.generate(PLATAFORMA_MAVEN_POSTGRESQL_GLASSFISH);
        maestro.setAlias("xyz1ap102");
        maestro.generate(PLATAFORMA_MAVEN_POSTGRESQL_WILDFLY);
        maestro.setAlias("xyz1ap111");
        maestro.generate(PLATAFORMA_MAVEN_ORACLE_GLASSFISH);
        maestro.setAlias("xyz1ap112");
        maestro.generate(PLATAFORMA_MAVEN_ORACLE_WILDFLY);
    }
```

### AutoPreserve

Al ejecutar el proyecto maestro, se genera una gran cantidad de
archivos. El contenido de muchos de estos archivos será equivalente
(aunque no sea exactamente igual) al contenido generado en una ejecución
anterior. Sobrescribir archivos innecesariamente penaliza el
rendimiento. Cada modificación en el disco desencadena procesos en
segundo plano, tales como el análisis del antivirus, la indexación del
sistema operativo (como Windows Search) y el escaneo de archivos por
parte del IDE (como el *background scanning of projects* de NetBeans).
El propósito de la función **AutoPreserve** es evitar la sobreescritura
de los archivos cuando el contenido generado sea equivalente al del
archivo existente, para así mitigar el impacto negativo de tales
procesos.

Para utilizar la función **AutoPreserve**, es necesario habilitarla;
opcionalmente, se pueden configurar las reglas de comportamiento de la
comparación de archivos. Para esto, el proyecto maestro incluye el campo
**autoPreserve**, el cual corresponde a una instancia de la clase
**AutoPreserve**.

Para habilitar la función, basta agregar la siguiente instrucción dentro
del método **configureGenerator** del proyecto maestro:

``` java
        autoPreserve.enabled(true);
```

Opcionalmente, el comportamiento de la comparación de archivos también
se puede configurar en el método **configureGenerator**. Las reglas
pueden definirse a nivel global, es decir, para todos los archivos; y
también de manera particular, por tipo de archivo. Cuando se compara un
archivo para el que no existen reglas específicas, la comparación
obedece las reglas globales.

Para definir las reglas globales, la clase **AutoPreserve** incluye el
campo **globalOptions**, el cual es una instancia de la clase
**AutoPreserve.Options**; y para definir reglas por tipo de archivo, la
clase incluye una colección de instancias de **AutoPreserve.Options**,
donde cada instancia corresponde a un tipo de archivo diferente.

Para agregar reglas en la colección se utiliza el método
**addFileTypeOptions** de la clase **AutoPreserve**. Ese método agrega o
reemplaza las opciones correspondientes al tipo (la extensión sin el
punto) de archivo especificado. El método **addFileTypeOptions** retorna
una nueva instancia de **AutoPreserve.Options**. Los *setters* de
**AutoPreserve.Options** pueden ser encadenados consecutivamente
conforme al patrón de interfaz fluida (fluent interface).

Por ejemplo:

autoPreserve.globalOptions.normalizeLineEndings(true);

autoPreserve.addFileTypeOptions("java")

.ignoreLeadingAndTrailingWhitespace(true)

``` java
            .ignoreBlankLines(true);
```

La siguiente tabla muestra los *setters* de los campos de la clase
**AutoPreserve.Options**.

<table style="width:100%;" data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 45%" />
<col style="width: 44%" />
<col style="width: 9%" />
</colgroup>
<thead>
<tr>
<th><strong>Nombre</strong></th>
<th><strong>Descripción</strong></th>
<th><strong>Default</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a>normalizeLineEndings</span></code></pre></div></td>
<td><code>true</code> si se deben normalizar los saltos de línea al
comparar el contenido, de lo contrario <code>false</code>.</td>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a><span class="kw">true</span></span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a>ignoreCase</span></code></pre></div></td>
<td><code>true</code> si se deben ignorar las diferencias entre
mayúsculas y minúsculas, de lo contrario <code>false</code>.</td>
<td><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a><span class="kw">false</span></span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb5"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true" tabindex="-1"></a>ignoreLeadingAndTrailingWhitespace</span></code></pre></div></td>
<td><code>true</code> si se deben ignorar los espacios en blanco al
principio y al final de las líneas, de lo contrario
<code>false</code>.</td>
<td><div class="sourceCode" id="cb6"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true" tabindex="-1"></a><span class="kw">false</span></span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb7"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb7-1"><a href="#cb7-1" aria-hidden="true" tabindex="-1"></a>ignoreInnerWhitespace</span></code></pre></div></td>
<td><code>true</code> si se deben ignorar los espacios en blanco
internos (entre palabras o caracteres), de lo contrario
<code>false</code>.</td>
<td><div class="sourceCode" id="cb8"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb8-1"><a href="#cb8-1" aria-hidden="true" tabindex="-1"></a><span class="kw">false</span></span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb9"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb9-1"><a href="#cb9-1" aria-hidden="true" tabindex="-1"></a>ignoreBlankLines</span></code></pre></div></td>
<td><code>true</code> si se deben ignorar las líneas en blanco durante
la comparación, de lo contrario <code>false</code>.</td>
<td><div class="sourceCode" id="cb10"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb10-1"><a href="#cb10-1" aria-hidden="true" tabindex="-1"></a><span class="kw">false</span></span></code></pre></div></td>
</tr>
</tbody>
</table>

## Definición de atributos de proyectos

### Definición de atributos de proyectos mediante anotaciones

Una parte de los atributos de un proyecto se establece decorando el
meta‑proyecto con anotaciones, tal como se describe a continuación. Otra
parte de los atributos se establece incluyendo el *setter*
correspondiente en el método apropiado del meta‑proyecto, tal como se
describe en la sección [Definición de atributos de proyectos mediante
métodos](#definición-de-atributos-de-proyectos-mediante-métodos) de este
mismo documento.

#### Anotación MasterProject

La anotación **MasterProject** se utiliza para establecer atributos del
proyecto maestro. Los elementos de la anotación son**:**

- **alias**: especifica el código alterno del proyecto. El alias solo
  puede contener letras minúsculas y números, debe comenzar por una
  letra, y no puede ser **meta** o workspace. Se recomienda utilizar un
  alias que tenga el nombre de su proyecto como prefijo.
  Alternativamente, el alias se puede especificar mediante el método
  [setAlias](#método-setalias) del proyecto maestro.

- **suite**: especifica el código de la suite de proyectos a la que
  pertenece el proyecto. Este código solo puede contener letras
  minúsculas y números, debe comenzar por una letra, y no puede ser
  **meta** o workspace. El valor predeterminado del atributo es el alias
  del proyecto.

- **acronym**: especifica el acrónimo del proyecto. El acrónimo solo
  puede contener letras y números, debe comenzar por una letra, y no
  puede ser **meta** o workspace. El valor predeterminado del atributo
  es el alias del proyecto en letras mayúsculas.

- **helpDocument**: especifica el documento incrustado de ayuda del
  proyecto. Si utiliza el generador **jee2**, puede ser una URL o un
  **iframe** que incluya la URL del documento. Cada módulo y cada
  entidad del proyecto podrían tener su propio documento incrustado de
  ayuda, según lo establecido mediante los elementos de sus anotaciones
  [ProjectModule](#anotación-projectmodule) y
  [EntityClass](meta-programacion-entidades-parte-1#anotación-entityclass). También se puede especificar un
  documento incrustado diferente para cada formato de vista de cada
  entidad, mediante las anotaciones
  [EntityTableView](meta-programacion-entidades-parte-1#anotación-entitytableview),
  [EntityDetailView](meta-programacion-entidades-parte-1#anotación-entitydetailview),
  [EntityTreeView](meta-programacion-entidades-parte-1#anotación-entitytreeview) y
  [EntityConsoleView](meta-programacion-entidades-parte-1#anotación-entityconsoleview). Las vistas
  utilizarán el documento incrustado definido para el correspondiente
  formato de vista de la entidad, la entidad de la vista, el módulo al
  que pertenece la entidad de la vista o el proyecto maestro, buscando
  en ese orden; si ninguno de ellos está definido, no habrá un documento
  incrustado disponible para la vista. Alternativamente, el documento
  incrustado de ayuda se puede especificar mediante el método
  [setHelpDocument](#método-setgooglecloudstorageenabled) del proyecto
  maestro.

- **helpFile**: específica la ruta y el nombre del archivo de ayuda del
  proyecto. Si utiliza el generador **jee2**, la ruta del archivo debe
  ser relativa al subdirectorio especificado mediante el atributo
  extraordinario HELP_RESOURCES_FOLDER del proyecto maestro, y cuyo
  valor por omisión es el subdirectorio `resources/help/custom-made` del
  módulo Web de la aplicación (vea el método
  [addAttribute](#método-addattribute)). Cada módulo, cada entidad y
  cada vista (página) de cada entidad del proyecto podrían tener su
  propio archivo de ayuda, según lo establecido mediante los elementos
  de las anotaciones [ProjectModule](#anotación-projectmodule) y
  [EntityClass](meta-programacion-entidades-parte-1#anotación-entityclass) de cada módulo y cada entidad.
  También se puede especificar un archivo diferente para cada formato de
  vista de cada entidad, mediante las anotaciones
  [EntityTableView](meta-programacion-entidades-parte-1#anotación-entitytableview),
  [EntityDetailView](meta-programacion-entidades-parte-1#anotación-entitydetailview),
  [EntityTreeView](meta-programacion-entidades-parte-1#anotación-entitytreeview) y
  [EntityConsoleView](meta-programacion-entidades-parte-1#anotación-entityconsoleview). La vista que no
  tenga su propio archivo de ayuda utilizará el definido para el
  correspondiente formato de vista de la entidad, la entidad de la
  vista, el módulo al que pertenece la entidad de la vista o el proyecto
  maestro, buscando en ese orden; si ninguno de ellos está definido, la
  página de ayuda no estará disponible para la vista. Alternativamente,
  el nombre del archivo de ayuda se puede especificar mediante el método
  [setHelpFileName](#método-sethelpfilename-1) del proyecto maestro.

- **helpFileAutoName**: especifica el método de generación automática
  del nombre del archivo de ayuda de las vistas (páginas) del proyecto.
  Su valor es uno de los elementos de la enumeración
  **HelpFileAutoName**. Seleccione DISPLAY o ENTITY para que generar
  automáticamente el nombre del archivo de ayuda de las vistas con el
  mismo nombre de la vista o con el de la entidad de la vista,
  respectivamente; alternativamente, omita el elemento o seleccione NONE
  para no generar nombres de archivos de ayuda de vistas
  automáticamente. Seleccione ENTITY para utilizar los archivos de ayuda
  generados por la clase utilitaria **WebAppHelp**. El valor
  predeterminado del atributo es NONE. El valor de este elemento también
  se puede especificar mediante el método protegido
  [setHelpFileAutoName](#método-sethelpfileautoname-1) del proyecto
  maestro.

- **helpFileAutoType**: especifica el tipo (la extensión sin el punto)
  de los nombres de archivo de ayuda generados automáticamente. Este
  elemento solo se utiliza si el valor especificado para el elemento
  **helpFileAutoName** es DISPLAY o ENTITY. Su valor puede ser **html**,
  **xhtml**, **pdf**, **gif**, **jpg**, **jpeg** o **png**. Especifique
  **xhtml** para utilizar los archivos de ayuda generados por la clase
  utilitaria **WebAppHelp**. El valor predeterminado del atributo es
  **html**. El valor de este elemento también se puede especificar
  mediante el método protegido
  [setHelpFileAutoType](#método-sethelpfileautotype-1) del proyecto
  maestro.

#### Anotación ProjectModule

La anotación **ProjectModule** se utiliza para establecer atributos de
módulos en un proyecto maestro. Los elementos de la anotación son**:**

- **menu** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las vistas
  (páginas) generadas para las entidades que integran el módulo deben
  ser, o no, accesibles desde el menú principal de la aplicación. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE si las vistas (páginas) deben ser accesibles desde el
  menú; en caso contrario, seleccione FALSE. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE.

- **role** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se deben
  generar, o no, roles específicos para las operaciones de las entidades
  que integran el módulo. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para generar roles
  específicos; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE.

- **foreign** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las entidades
  que integran el módulo se deben agregar, o no, al conjunto de
  entidades foráneas de la aplicación. Las entidades foráneas son
  entidades cuyas correspondientes tablas no están definidas en la base
  de datos de la aplicación, sino en otra que típicamente reside en un
  servidor diferente. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE si las entidades se deben agregar al
  conjunto de entidades foráneas; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE.

- **privacy** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las entidades
  que integran el módulo se deben agregar, o no, al conjunto de
  entidades privadas de la aplicación. Las entidades privadas son
  entidades para las que no se deben generar vistas. Su valor es uno de
  los elementos de la enumeración **Kleenean**. Seleccione TRUE si las
  entidades se deben agregar al conjunto de entidades privadas; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es FALSE.

- **menuType**: especifica el tipo de vistas (páginas) que se deben
  incluir en el menú del módulo. Este elemento solo se utiliza si el
  valor especificado, o determinado, para el elemento **menu** es TRUE.
  Su valor es uno de los elementos de la enumeración **MenuType**.
  Especifique INQUIRY, PROCESSING o REGISTRATION para incluir solamente
  vistas de Consulta, Procesamiento o Registro, respectivamente.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  incluir vistas de cualquier tipo.

- **roleTypes**: especifica los tipos de rol que se deben generar para
  el módulo. Este elemento solo se utiliza si el valor especificado, o
  determinado, para el elemento **role** es TRUE. Su valor es una lista
  de elementos de la enumeración **RoleType**. Incluya REGISTRAR,
  PROCESSOR, READER, CONFIGURATOR y/o MANAGER para generar roles de tipo
  REGISTRADOR, PROCESADOR, LECTOR, CONFIGURADOR y/o GESTOR,
  respectivamente. Alternativamente, omita el elemento para utilizar el
  valor predeterminado del atributo. El valor predeterminado del
  atributo es generar todos los tipos de rol, es decir: {REGISTRAR,
  PROCESSOR, READER, CONFIGURATOR, MANAGER}.

- **helpDocument**: especifica el documento incrustado de ayuda del
  módulo. Si utiliza el generador **jee2**, puede ser una URL o un
  **iframe** que incluya la URL del documento. Cada entidad del módulo
  podría tener su propio documento incrustado de ayuda, según lo
  establecido mediante los elementos de su anotación
  [EntityClass](meta-programacion-entidades-parte-1#anotación-entityclass). También se puede especificar un
  documento incrustado diferente para cada formato de vista de cada
  entidad, mediante las anotaciones
  [EntityTableView](meta-programacion-entidades-parte-1#anotación-entitytableview),
  [EntityDetailView](meta-programacion-entidades-parte-1#anotación-entitydetailview),
  [EntityTreeView](meta-programacion-entidades-parte-1#anotación-entitytreeview) y
  [EntityConsoleView](meta-programacion-entidades-parte-1#anotación-entityconsoleview). Las vistas
  utilizarán el documento incrustado definido para el correspondiente
  formato de vista de la entidad, la entidad de la vista, el módulo al
  que pertenece la entidad de la vista o el proyecto maestro, buscando
  en ese orden; si ninguno de ellos está definido, no habrá un documento
  incrustado disponible para la vista. Alternativamente, el documento
  incrustado de ayuda se puede especificar mediante el método
  [setHelpDocument](#_Método_setHelpDocument) del módulo.

- **helpFile**: específica la ruta y el nombre del archivo de ayuda del
  módulo. Si utiliza el generador **jee2**, la ruta del archivo debe ser
  relativa al subdirectorio especificado mediante el atributo
  extraordinario HELP_RESOURCES_FOLDER del proyecto maestro, y cuyo
  valor por omisión es el subdirectorio `resources/help/custom-made` del
  módulo Web de la aplicación (vea el método
  [addAttribute](#método-addattribute)). Cada entidad y cada vista
  (página) de cada entidad del módulo podrían tener su propio archivo de
  ayuda, según lo establecido mediante los elementos de la anotación
  [EntityClass](meta-programacion-entidades-parte-1#anotación-entityclass) de cada entidad. También se
  puede especificar un archivo diferente para cada formato de vista de
  cada entidad, mediante las anotaciones
  [EntityTableView](meta-programacion-entidades-parte-1#anotación-entitytableview),
  [EntityDetailView](meta-programacion-entidades-parte-1#anotación-entitydetailview),
  [EntityTreeView](meta-programacion-entidades-parte-1#anotación-entitytreeview) y
  [EntityConsoleView](meta-programacion-entidades-parte-1#anotación-entityconsoleview). La vista que no
  tenga su propio archivo de ayuda utilizará el definido para el
  correspondiente formato de vista de la entidad, la entidad de la
  vista, el módulo al que pertenece la entidad de la vista o el proyecto
  maestro, buscando en ese orden; si ninguno de ellos está definido, la
  página de ayuda no estará disponible para la vista. Alternativamente,
  el nombre del archivo de ayuda se puede especificar mediante el método
  [setHelpFileName](#método-sethelpfilename-1) del módulo.

- **helpFileAutoName**: especifica el método de generación automática
  del nombre del archivo de ayuda de las vistas (páginas) del módulo. Su
  valor es uno de los elementos de la enumeración **HelpFileAutoName**.
  Seleccione DISPLAY o ENTITY para que generar automáticamente el nombre
  del archivo de ayuda de las vistas con el mismo nombre de la vista o
  con el de la entidad de la vista, respectivamente; alternativamente,
  omita el elemento o seleccione NONE para utilizar el valor
  predeterminado del atributo. Seleccione ENTITY para utilizar los
  archivos de ayuda generados por la clase utilitaria **WebAppHelp**. El
  valor predeterminado del atributo es el valor del elemento
  **helpFileAutoName** de la anotación
  [MasterProject](#anotación-masterproject) del proyecto maestro. El
  valor de este elemento también se puede especificar mediante el método
  protegido [setHelpFileAutoName](#método-sethelpfileautoname-1) del
  módulo.

- **helpFileAutoType**: especifica el tipo (la extensión sin el punto)
  de los nombres de archivo de ayuda generados automáticamente. Este
  elemento solo se utiliza si el valor especificado, o determinado, para
  el elemento **helpFileAutoName** es DISPLAY o ENTITY. Su valor puede
  ser **html**, **xhtml**, **pdf**, **gif**, **jpg**, **jpeg** o
  **png**. Especifique **xhtml** para utilizar los archivos de ayuda
  generados por la clase utilitaria **WebAppHelp**. El valor
  predeterminado del atributo es **html**. El valor de este elemento
  también se puede especificar mediante el método protegido
  [setHelpFileAutoType](#método-sethelpfileautotype-1) del módulo.

### Definición de atributos de proyectos mediante métodos

Una parte de los atributos de un proyecto se establece decorando el
meta‑proyecto con anotaciones, tal como se describe en la sección
[Definición de atributos de proyectos mediante
anotaciones](#definición-de-atributos-de-proyectos) de este mismo
documento. Otra parte de los atributos se establece incluyendo el
*setter* correspondiente en el método apropiado del meta‑proyecto, tal
como se describe a continuación. Los métodos para establecer atributos
de meta‑proyectos son:

- [addAttribute](#método-addattribute)

- [addFileExclusionPattern](#método-addfileexclusionpattern)

- [addFilePreservationPattern](#método-addfilepreservationpattern)

- [setAddOrderByToEntityViews](#método-setaddorderbytoentityviews-1)

- [addProjectDependency](#método-addprojectdependency)

- [addSpecialPage](#método-addspecialpage)

- [addWebApplication](#método-addwebapplication)

- [addWebContextParameter](#método-addwebcontextparameter)

- [addWebApiContextParameter](#método-addwebapicontextparameter)

- [attachAddAttributesMethods](#método-attachaddattributesmethods)

- [clearAddAttributesMethods](#método-clearaddattributesmethods)

- [clearDirectives](#método-cleardirectives)

- [enableDictionary](#método-enabledictionary)

- [loadEnvironmentVariables](#método-loadenvironmentvariables)

- [loadPrivateProperties](#método-loadprivateproperties)

- [putEnvironmentVariable](#método-putenvironmentvariable)

- [removeProjectDependency](#método-removeprojectdependency)

- [setAlertLoggingLevel](#método-setalertlogginglevel)

- [setAlias](#método-setalias)

- [setAnomalousAccessMonitoringEnabled](#método-setanomalousaccessmonitoringenabled)

- [setApplicationContextRoot](#método-setapplicationcontextroot-1)

- [setApplicationConsolePath](#método-setapplicationconsolepath-1)

- [setApplicationOrigin](#método-setapplicationorigin-1)

- [setApplicationReadingPath](#método-setapplicationreadingpath-1)

- [setApplicationWritingPath](#método-setapplicationwritingpath-1)

- [setAuthenticatedUserAutomaticRegistrationEnabled](#método-setauthenticateduserautomaticregistrationenabled)

- [setAuthenticatedUserAutomaticSynchronizationEnabled](#método-setauthenticateduserautomaticsynchronizationenabled)

- [setBootstrappingFileName](#método-setbootstrappingfilename)

- [setBplCodeGenEnabled](#método-setbplcodegenenabled-2)

- [setBusinessOperationConfirmationRequired](#método-setbusinessoperationconfirmationrequired)

- [setBwsCodeGenEnabled](#método-setbwscodegenenabled-1)

- [setClientCertificateLoggingEnabled](#método-setclientcertificateloggingenabled)

- [setCSVEscape](#método-setcsvescape)

- [setCSVLineEnd](#método-setcsvlineend)

- [setCSVNullValue](#método-setcsvnullvalue)

- [setCSVQuote](#método-setcsvquote)

- [setCSVSeparator](#método-setcsvseparator)

- [setDafCodeGenEnabled](#método-setdafcodegenenabled-1)

- [setDatabaseOperationConfirmationRequired](#método-setdatabaseoperationconfirmationrequired)

- [setDatabaseName](#método-setdatabasename)

- [setDatabaseFormerSchemaName](#método-setdatabaseformerschemaname)

- [setDateFormat](#método-setdateformat)

- [setDecimalSeparator](#método-setdecimalseparator)

- [setDefaultEntityCodeGenBPL](#método-setdefaultentitycodegenbpl)

- [setDefaultEntityCodeGenBWS](#método-setdefaultentitycodegenbws)

- [setDefaultEntityCodeGenDAF](#método-setdefaultentitycodegendaf)

- [setDefaultEntityCodeGenFWS](#método-setdefaultentitycodegenfws)

- [setDefaultEntityCodeGenGUI](#método-setdefaultentitycodegengui)

- [setDefaultEntityCodeGenSMC](#método-setdefaultentitycodegensmc)

- [setDefaultEntityCodeGenSQL](#método-setdefaultentitycodegensql)

- [setDefaultDescription](#método-setdefaultdescription-14)

- [setDefaultShortDescription](#método-setdefaultshortdescription-14)

- [setDefaultLabel](#método-setdefaultlabel-8)

- [setDefaultShortLabel](#método-setdefaultshortlabel-8)

- [setDefaultBooleanDisplayType](#método-setdefaultbooleandisplaytype)

- [setDefaultPropertyFieldSerializable](#método-setdefaultpropertyfieldserializable)

- [setDefaultPropertyFieldSerializableIUID](#método-setdefaultpropertyfieldserializableiuid)

- [setDefaultSMSProvider](#método-setdefaultsmsprovider)

- [setDefaultStringFieldMaxLength](#método-setdefaultstringfieldmaxlength)

- [setDefaultStringIndexMaxLength](#método-setdefaultstringindexmaxlength)

- [setDefaultCharacterKeyMaxLength](#método-setdefaultcharacterkeymaxlength)

- [setDefaultNamePropertyMaxLength](#método-setdefaultnamepropertymaxlength)

- [setDefaultDescriptionPropertyMaxLength](#método-setdefaultdescriptionpropertymaxlength)

- [setDefaultUrlPropertyMaxLength](#método-setdefaulturlpropertymaxlength)

- [setDefaultEmbeddedDocumentMaxLength](#método-setdefaultembeddeddocumentmaxlength)

- [setDefaultFileReferenceMaxLength](#método-setdefaultfilereferencemaxlength)

- [setDefaultInlineHelpType](#método-setdefaultinlinehelptype)

- [setMaximumStringFieldMaxLength](#método-setmaximumstringfieldmaxlength)

- [setMaximumStringIndexMaxLength](#método-setmaximumstringindexmaxlength)

- [setDetailLoggingLevel](#método-setdetaillogginglevel)

- [setDictionaryLoggingLevel](#método-setdictionarylogginglevel)

- [setDisablePrivateAndOtherContextEntitiesBplCodeGen](#método-setdisableprivateandothercontextentitiesbplcodegen)

- [setDisablePrivateAndOtherContextEntitiesBwsCodeGen](#método-setdisableprivateandothercontextentitiesbwscodegen)

- [setDisablePrivateAndOtherContextEntitiesDafCodeGen](#método-setdisableprivateandothercontextentitiesdafcodegen)

- [setDisablePrivateAndOtherContextEntitiesFwsCodeGen](#método-setdisableprivateandothercontextentitiesfwscodegen)

- [setE164RegionCode](#método-sete164regioncode)

- [setExporterShellEnabled](#método-setexportershellenabled)

- [setForeignEntityClass](#método-setforeignentityclass-1)

- [setFwsCodeGenEnabled](#_Método_setFwsCodeGenEnabled_1)

- [setGoogleAuthenticatorEnabled](#método-setgoogleauthenticatorenabled)

- [setGoogleRecaptchaSecretKey](#método-setgooglerecaptchasecretkey)

- [setGoogleRecaptchaSiteKey](#método-setgooglerecaptchasitekey)

- [setGoogleSignInEnabled](#método-setgooglesigninenabled)

- [setGoogleCloudStorageEnabled](#método-setgooglecloudstorageenabled)

- [setGoogleCloudStorageBucket](#método-setgooglecloudstoragebucket)

- [setHelpDocument](#_Método_setHelpDocument)

- [setHelpFileAutoName](#método-sethelpfileautoname-1)

- [setHelpFileAutoType](#método-sethelpfileautotype-1)

- [setHelpFileName](#método-sethelpfilename-1)

- [setInternetAccessAllowed](#método-setinternetaccessallowed)

- [setLocale](#método-setlocale)

- [setLocalizedDescription](#método-setlocalizeddescription-14)

- [setLocalizedShortDescription](#método-setlocalizedshortdescription-14)

- [setLocalizedLabel](#método-setlocalizedlabel-8)

- [setLocalizedShortLabel](#método-setlocalizedshortlabel-8)

- [setMessageDigestAlgorithm](#método-setmessagedigestalgorithm)

- [setMissingValueGraphicImageName](#método-setmissingvaluegraphicimagename-1)

- [setMultiApplication](#método-setmultiapplication)

- [setNullValueGraphicImageName](#método-setnullvaluegraphicimagename-1)

- [setUnnecessaryValueGraphicImageName](#método-setunnecessaryvaluegraphicimagename-1)

- [setOperatingSystemShellKeepTempFiles](#método-setoperatingsystemshellkeeptempfiles)

- [setPdfElectronicSignatureEnabled](#método-setpdfelectronicsignatureenabledenabled)

- [setPlantUMLEnabled](#método-setplantumlenabled)

- [setPrivateEntityClass](#método-setprivateentityclass-1)

- [setProjectAssignNewPasswordEnabled](#método-setprojectassignnewpasswordenabled)

- [setProjectChangeForgottenPasswordEnabled](#método-setprojectchangeforgottenpasswordenabled)

- [setProjectChangeForgottenPasswordTimeout](#método-setprojectchangeforgottenpasswordtimeout)

- [setProjectChangeOwnPasswordEnabled](#método-setprojectchangeownpasswordenabled)

- [setProjectChangeOwnEmailEnabled](#método-setprojectchangeownemailenabled)

- [setProjectChangeOwnPhoneEnabled](#método-setprojectchangeownphoneenabled)

- [setProjectChangeOwnCalendarEnabled](#método-setprojectchangeowncalendarenabled)

- [setProjectChangeOwnPasskeyEnabled](#método-setprojectchangeownpasskeyenabled)

- [setProjectChangeOwn2FAMethodEnabled](#método-setprojectchangeown2famethodenabled)

- [setProjectPasskeyLoginEnabled](#método-setprojectpasskeyloginenabled)

- [setProjectFilterSnippetPath](#método-setprojectfiltersnippetpath)

- [setProjectMailingEnabled](#método-setprojectmailingenabled)

- [setProjectTextingEnabled](#método-setprojecttextingenabled)

- [setProjectStage](#método-setprojectstage)

- [setProjectRecaptchaEnabled](#método-setprojectrecaptchaenabled)

- [setProjectRecaptchaSiteVerificationEnabled](#método-setprojectrecaptchasiteverificationenabled)

- [setReporterShellEnabled](#método-setreportershellenabled)

- [setRequestClientCertificateEnabled](#método-setrequestclientcertificateenabled)

- [setRequireClientCertificateEnabled](#método-setrequireclientcertificateenabled)

- [setRoleBasedAccessControllerName](#método-setrolebasedaccesscontrollername)

- [setRoleCodePrefix](#método-setrolecodeprefix)

- [setRoleWebAppDissociationAllowed](#método-setrolewebappdissociationallowed)

- [setSecurityRealmType](#método-setsecurityrealmtype)

- [setSpecialExpressionLoggingLevel](#método-setspecialexpressionlogginglevel)

- [setSqlAgentShellEnabled](#método-setsqlagentshellenabled)

- [setSupportedLocales](#método-setsupportedlocales)

- [setTheme](#método-settheme)

- [setThemeArtifactId](#método-setthemeartifactid)

- [setThemeGroupId](#método-setthemegroupid)

- [setThemeVersion](#método-setthemeversion)

- [setThemeSwitchingEnabled](#método-setthemeswitchingenabled)

- [setThemeDialogWidthSubtrahend](#método-setthemedialogwidthsubtrahend)

- [setThemeDialogHeightSubtrahend](#método-setthemedialogheightsubtrahend)

- [setThemeDialogPosition](#método-setthemedialogposition)

- [setThousandSeparator](#método-setthousandseparator)

- [setTimeFormat](#método-settimeformat)

- [setTimestampFormat](#método-settimestampformat)

- [setTwoFactorVerificationTimeout](#método-settwofactorverificationtimeout)

- [setTrackingLoggingLevel](#método-settrackinglogginglevel)

- [setTransitionLoggingLevel](#método-settransitionlogginglevel)

- [setTwoFactorAuthenticationEnabled](#método-settwofactorauthenticationenabled)

- [setUnusualExpressionLoggingLevel](#método-setunusualexpressionlogginglevel)

- [setApplicationMessageEntityClass](#método-setapplicationmessageentityclass)

- [setSegmentSetFactoryEntityClass](#método-setsegmentsetfactoryentityclass)

- [setTaskNotificationEntityClass](#método-settasknotificationentityclass)

- [setUploadedFileEntityClass](#método-setuploadedfileentityclass)

- [setUrlHmacSignatureEnabled](#método-seturlhmacsignatureenabled)

- [setUserEntityClass](#método-setuserentityclass)

- [setValidClientCertificateSubFor2FAEnabled](#método-setvalidclientcertificatesubfor2faenabled)

- [setVersionEntityClass](#método-setversionentityclass)

- [setVersion](#método-setversion)

- [setWarnose](#método-setwarnose)

- [setWebApiAuthMethod](#método-setwebapiauthmethod)

- [setWebApiGoogleSignIn](#método-setwebapigooglesignin)

- [setWebApiTokenAuthMethod](#método-getwebapitokenauthmethod)

- [setWebApiTransportGuarantee](#método-setwebapitransportguarantee)

- [setWebAuthMethod](#método-setwebauthmethod)

- [setWebGoogleSignIn](#método-setwebgooglesignin)

- [setWebTokenAuthMethod](#método-getwebtokenauthmethod)

- [setWebServicesEnabled](#método-setwebservicesenabled)

- [setWebTransportGuarantee](#método-setwebtransportguarantee)

#### Método addAttribute

El método **addAttribute** del proyecto maestro se utiliza para agregar
un atributo a la lista de atributos extraordinarios del proyecto.

Los atributos extraordinarios son parejas clave/valor, de modo que, si
se agregan varios atributos con la misma clave a un artefacto, el valor
de tal atributo será el último valor agregado.

Para agregar atributos extraordinarios a un proyecto maestro, el método
**addAttribute** debe ejecutarse en su método **addAttributes**. El
método **addAttribute** tiene las siguientes firmas:

##### Object addAttribute(String name, Object value)

Agrega un atributo a la lista de atributos extraordinarios del proyecto
maestro. Sus parámetros son:

- **name**: clave del atributo.

- **value**: valor del atributo.

##### Object addAttribute(String name, Object... value)

Agrega un atributo a la lista de atributos extraordinarios del proyecto
maestro. Sus parámetros son:

- **name**: clave del atributo.

- **value**: valor del atributo. A diferencia de la firma anterior, el
  valor es una lista de valores.

##### Atributos extraordinarios predefinidos para los proyectos maestros

Existe una constante en la clase **ProjectAttributeKeys** para cada
atributo extraordinario predefinido para los proyectos maestros. La
siguiente tabla muestra la constante y la descripción del valor que
puede tomar cada uno de ellos.

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 45%" />
<col style="width: 54%" />
</colgroup>
<thead>
<tr>
<th><strong>Constante (parámetro</strong> name<strong>)</strong></th>
<th><strong>Valor (parámetro</strong> value<strong>)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>ALTERNATE_DOCUMENT_ROOT_SECURED</td>
<td>Especifique <code>true</code> sí se define un directorio de
contenido estático seguro para la aplicación; de lo contrario
<code>false</code>. El directorio es seguro si no se configura como raíz
de documentos alternativa de la aplicación o del servidor de
aplicaciones; de esta manera, aún se podrá acceder a su contenido a
través de la interfaz gráfica de la aplicación, sujeto al control de
acceso provisto por la aplicación. El valor predeterminado es el
especificado para el atributo MEDIA_FILE_EXPOSURE_RISK_ACCEPTABLE; si
ese atributo también fue omitido, entonces el valor predeterminado es
<code>false</code>. El valor de este atributo se usa para dar valor a la
variable de ambiente del mismo nombre, la cual a su vez se usa al
configurar el servidor de aplicaciones para dar valor a la propiedad de
sistema <em><strong>alias</strong></em>.alternate.document.root.secured,
donde <em><strong>alias</strong></em> corresponde al alias del proyecto
generado.</td>
</tr>
<tr>
<td>ALLOW_OPEN_PROCESSING_CONSOLE_AS_DIALOG</td>
<td>Especifique <code>true</code> si la interfaz gráfica de la
aplicación generada puede abrir las consolas de procesamiento como un
diálogo cuando sea oportuno; de lo contrario especifique
<code>false</code>. El valor predeterminado es <code>true</code>.</td>
</tr>
<tr>
<td>ALWAYS_OPEN_CONTENT_VIEWER_AS_DIALOG</td>
<td>Especifique <code>true</code> si la interfaz gráfica de la
aplicación generada siempre debe abrir los visores de contenido de
archivos como un diálogo; de lo contrario especifique
<code>false</code>. El valor predeterminado es <code>true</code>.</td>
</tr>
<tr>
<td>CHECK_BOXES_ALLOWED</td>
<td><p>Especifique <code>true</code> si la interfaz gráfica de la
aplicación puede utilizar casillas de verificación en lugar de listas
desplegables para propiedades y parámetros de tipo Boolean que no
permiten valores nulos; de lo contrario especifique <code>false</code>.
El valor predeterminado es <code>true</code>.</p></td>
</tr>
<tr>
<td>NUMERIC_BOXES_ALLOWED</td>
<td><p>Especifique <code>true</code> si la interfaz gráfica de la
aplicación puede utilizar componentes de entrada especializados en lugar
de cuadros de texto para propiedades y parámetros de tipos numéricos; de
lo contrario especifique <code>false</code>. El valor predeterminado es
<code>true</code>.</p></td>
</tr>
<tr>
<td>TOGGLE_PASSWORD_ALLOWED</td>
<td><p>Especifique <code>true</code> si la interfaz gráfica puede
utilizar íconos para mostrar u ocultar el valor de los campos de
contraseña en texto plano (toggle mask); de lo contrario especifique
<code>false</code>. El valor predeterminado es
<code>true</code>.</p></td>
</tr>
<tr>
<td>TOGGLE_SWITCHES_ALLOWED</td>
<td><p>Especifique <code>true</code> si la interfaz gráfica de la
aplicación puede utilizar interruptores de palanca en lugar de listas
desplegables para propiedades y parámetros de tipo Boolean que no
permiten valores nulos; de lo contrario especifique <code>false</code>.
El valor predeterminado es <code>true</code>.</p></td>
</tr>
<tr>
<td>CURRENT_SESSION_VALIDATION_ENABLED</td>
<td><p>Especifique <code>true</code> si las páginas web de la aplicación
generada deben abortar si ya existe otra ventana abierta para la sesión
actual; de lo contrario especifique <code>false</code>. El valor
predeterminado es <code>true</code>.</p></td>
</tr>
<tr>
<td>BIG_SCREEN_DEVICE_ZOOM</td>
<td>Especifique el nivel de zoom predeterminado de las páginas de la
aplicación en dispositivos fijos y portátiles con pantalla grande
(desktops, laptops, etc.). El valor debe ser un número entre 0.5 y 2. Si
el valor es 1, el contenido se muestra en su tamaño original, ya que 1
equivale a 100%. Si el valor es menor que 1, se reduce el tamaño del
contenido; por ejemplo, con 0.5 se reduce el tamaño a la mitad, ya que
0.5 equivale a 50%. Si el valor es mayor que 1, se aumenta el tamaño del
contenido; por ejemplo, con 2 se aumenta el tamaño al doble, ya que
equivale a 200%. El valor predeterminado es 1.</td>
</tr>
<tr>
<td>SMALL_SCREEN_DEVICE_ZOOM</td>
<td>Especifique el nivel de zoom predeterminado de las páginas de la
aplicación en dispositivos móviles con pantalla pequeña (tablets,
smartphones, etc.). El valor debe ser un número entre 0.5 y 1. Si el
valor es 1, el contenido se muestra en su tamaño original, ya que 1
equivale a 100%. Si el valor es menor que 1, se reduce el tamaño del
contenido; por ejemplo, con 0.5 se reduce el tamaño a la mitad, ya que
0.5 equivale a 50%. El valor predeterminado es 0.75.</td>
</tr>
<tr>
<td>CUSTOM_LAYOUT</td>
<td><p>Especifique <code>true</code> si la interfaz gráfica de la
aplicación generada tiene un layout personalizado que se debe utilizar
en lugar del layout generado; de lo contrario especifique
<code>false</code>. El valor predeterminado es <code>false</code>. El
nombre del archivo de layout generado es
<strong>fullPageLayout.xhtml</strong> y se almacena en el subdirectorio
<code>templates/base</code> del directorio <code>src/main/webapp</code>
del módulo <em><strong>alias‑</strong></em>web de la aplicación, donde
<em><strong>alias</strong></em> es el alias del proyecto generado; el
archivo de layout personalizado debe tener el mismo nombre y se debe
almacenar en el subdirectorio
<code>templates/custom-made</code>.</p></td>
</tr>
<tr>
<td>DATA_TABLE_SHOW_GRID_LINES</td>
<td><p>Especifique <code>true</code> si las páginas de presentación
tabular de la interfaz gráfica de la aplicación generada deben mostrar
los bordes de las celdas de la tabla; de lo contrario especifique
<code>false</code>. El valor predeterminado es
<code>false</code>.</p></td>
</tr>
<tr>
<td>DATA_TABLE_SHOW_STRIPED_ROWS</td>
<td><p>Especifique <code>true</code> si las páginas de presentación
tabular de la interfaz gráfica de la aplicación generada deben alternar
el color de fondo de las filas de la tabla para separar visualmente el
contenido; de lo contrario especifique <code>false</code>. El valor
predeterminado es <code>false</code>.</p></td>
</tr>
<tr>
<td>DATA_TABLE_SIZE</td>
<td><p>Especifique el tamaño de las filas de la tabla en las páginas de
presentación tabular de la interfaz gráfica de la aplicación generada.
Su valor es uno de los elementos de la enumeración
<strong>DataTableSize</strong>. Especifique SMALL, MEDIUM o LARGE, para
obtener filas pequeñas, medianas o grandes, respectivamente. El valor
predeterminado es MEDIUM.</p></td>
</tr>
<tr>
<td>DISABLE_BPL_IMPL_GENERATION</td>
<td>Especifique <code>true</code> si no desea generar plantillas de
implementación de componentes de lógica de procesos de negocio; de lo
contrario <code>false</code>. El valor predeterminado es
<code>false</code>. Las plantillas se almacenan en subdirectorios del
directorio <strong>src/main</strong> del módulo EJB del proyecto
generado; las plantillas que ya existen no son regeneradas.</td>
</tr>
<tr>
<td>DISABLE_CSV_IMPORTER_GENERATION</td>
<td>Especifique <code>true</code> si no desea generar plantillas de
implementación de componentes de importación de archivos CSV; de lo
contrario <code>false</code>. El valor predeterminado es
<code>false</code>. Las plantillas se almacenan en subdirectorios del
directorio <strong>src/main</strong> del módulo EJB del proyecto
generado; las plantillas que ya existen no son regeneradas.</td>
</tr>
<tr>
<td>DISABLE_JSON_IMPORTER_GENERATION</td>
<td>Especifique <code>true</code> si no desea generar plantillas de
implementación de componentes de importación de archivos JSON; de lo
contrario <code>false</code>. El valor predeterminado es
<code>false</code>. Las plantillas se almacenan en subdirectorios del
directorio <strong>src/main</strong> del módulo EJB del proyecto
generado; las plantillas que ya existen no son regeneradas.</td>
</tr>
<tr>
<td>DISABLE_PAGE_ASSISTANT_GENERATION</td>
<td>Especifique <code>true</code> si no desea generar plantillas de
asistentes de página; de lo contrario <code>false</code>. El valor
predeterminado es <code>false</code>. Las plantillas se almacenan en
subdirectorios del directorio <strong>src/main</strong> del módulo Web
del proyecto generado; las plantillas que ya existen no son
regeneradas.</td>
</tr>
<tr>
<td>FACELETS_REFRESH_PERIOD</td>
<td>Parámetro <code>javax.faces.FACELETS_REFRESH_PERIOD</code>. Define
el período utilizado para actualizar el árbol de sintaxis abstracta de
facelet desde el archivo de definición de vista. El valor predeterminado
para proyectos en etapas de Aceptación y Producción es -1. En las demás
etapas el valor predeterminado depende del servidor de
aplicaciones.</td>
</tr>
<tr>
<td>HLB_RENDERING</td>
<td>Especifique <code>true</code> si el layout de la interfaz gráfica de
la aplicación generada debe incluir el archivo de imagen index_hlb.png
en el bloque izquierdo del encabezado de página; de lo contrario
especifique <code>false</code>. El valor predeterminado es
<code>false</code>. El archivo index_hlb.png se almacena en el
subdirectorio <code>src/main/webapp/ resources/images/base</code> del
módulo <em><strong>alias‑</strong></em>web de la aplicación, donde
<em><strong>alias</strong></em> es el alias del proyecto.</td>
</tr>
<tr>
<td>HCB_RENDERING</td>
<td>Especifique <code>true</code> si el layout de la interfaz gráfica de
la aplicación generada debe incluir el nombre de la aplicación en el
bloque central del encabezado de página; de lo contrario especifique
<code>false</code>. El valor predeterminado es <code>false</code>.</td>
</tr>
<tr>
<td>HRB_RENDERING</td>
<td>Especifique <code>true</code> si el layout de la interfaz gráfica de
la aplicación generada debe incluir el archivo de imagen index_hrb.png
en el bloque derecho del encabezado de página; de lo contrario
especifique <code>false</code>. El valor predeterminado es
<code>false</code>. El archivo index_hrb.png se almacena en el
subdirectorio <code>src/main/webapp/ resources/images/base</code> del
módulo <em><strong>alias‑</strong></em>web de la aplicación, donde
<em><strong>alias</strong></em> es el alias del proyecto.</td>
</tr>
<tr>
<td>HELP_DOCUMENT_URL</td>
<td>Especifique la URL del documento de ayuda o de la página externa que
contiene la documentación de la aplicación generada.</td>
</tr>
<tr>
<td>HELP_RESOURCES_FOLDER</td>
<td>Especifique la ruta del subdirectorio del módulo Web de la
aplicación generada en donde se deben almacenar los archivos de ayuda
para que la interfaz gráfica los pueda presentar al usuario. La ruta
debe ser relativa al directorio <code>src/main/webapp</code> del módulo
Web de la aplicación. El valor predeterminado de este atributo es
<code>resources/help/custom-made</code>.</td>
</tr>
<tr>
<td><del>HELP_WINDOW_WIDTH_KEY<br />
</del>Obsoleto. A partir de la versión 7, la ventana de ayuda es
<em>responsive</em>.</td>
<td><del>Especifique el número de ancho de la ventana de ayuda de la
interfaz gráfica de la aplicación generada. El valor mínimo es 0. El
valor máximo es 6. El valor predeterminado es 3. El ancho de la ventana
de ayuda será el ancho disponible de la pantalla multiplicado por
2/(2+n), donde n es el valor de este atributo. Por ejemplo, si es 0, el
ancho será igual al ancho disponible de la pantalla; si es 3, será 2/5
del ancho disponible de la pantalla; y si es 6, será la cuarta parte del
ancho disponible de la pantalla.</del></td>
</tr>
<tr>
<td>HTML_SANITIZER_VERSION</td>
<td>Especifique la versión del Sanitizer HTML. El componente Web de las
aplicaciones generadas con <strong>jee2</strong> incluye el jar de OWASP
HTML Sanitizer entre sus dependencias. OWASP HTML Sanitizer es un
Sanitizer HTML de fácil configuración que permite prevenir ataques del
tipo Cross-Site Scripting (XSS), que podrían ocurrir por incluir HTML
creado por terceros en su aplicación web. Como parte de la refinación de
la aplicación, se podrían definir e implementar políticas de saneamiento
de los documentos incrustados utilizando OWASP HTML Sanitizer.</td>
</tr>
<tr>
<td><del>HTTP_BASIC_AUTHENTICATION<br />
</del>Obsoleto. Utilice el método <a
href="#método-setwebauthmethod">setWebAuthMethod</a></td>
<td><del>Especifique <code>true</code> si la interfaz gráfica de la
aplicación generada debe utilizar el método básico de autenticación de
HTTP; de lo contrario especifique <code>false</code>. El valor
predeterminado es <code>false</code>.</del></td>
</tr>
<tr>
<td><del>HTTP_BASIC_AUTHENTICATION_FOR_WEB_API<br />
</del>Obsoleto. Utilice el método <a
href="#método-setwebapiauthmethod">setWebApiAuthMethod</a></td>
<td><del>Especifique <code>true</code> si los servicios web de la
aplicación generada deben utilizar el método básico de autenticación de
HTTP; de lo contrario especifique <code>false</code>. El valor
predeterminado es <code>true</code>.</del></td>
</tr>
<tr>
<td>INITIAL_PAGE_NAME</td>
<td>Especifique el nombre de la página inicial predeterminada de la
interfaz gráfica de la aplicación generada. El valor predeterminado de
este atributo es <code>Menu</code>.</td>
</tr>
<tr>
<td>INITIAL_PAGE_LOCATION</td>
<td>Especifique la ruta relativa de la página inicial predeterminada de
la interfaz gráfica de la aplicación generada. El valor predeterminado
de este atributo es <code>/faces/views/base/code/Menu.xhtml</code>. Ese
valor se obtiene agregando <code>/faces/views/base/code/</code> y el
valor de los atributos INITIAL_PAGE_NAME y WEB_PAGES_FILE_EXTENSION,
separados por un punto.</td>
</tr>
<tr>
<td>INITIAL_WINDOW_TARGET</td>
<td>Especifique el nombre de la ventana inicial de la interfaz gráfica
de la aplicación generada. El valor predeterminado es el alias del
proyecto generado.</td>
</tr>
<tr>
<td>INLINE_HELP_RENDERING</td>
<td>Especifique <code>true</code> si la interfaz gráfica de la
aplicación generada debe mostrar componentes de ayuda-en-línea; de lo
contrario especifique <code>false</code>. El valor predeterminado es
<code>true</code>.</td>
</tr>
<tr>
<td>INVALID_LOGIN_LOGGING</td>
<td>Especifique <code>true</code> si desea que la aplicación grabe una
pista de auditoría cada vez que se detecta un intento fallido de inicio
de sesión de trabajo; de lo contrario especifique <code>false</code>. El
valor predeterminado es <code>false</code>.</td>
</tr>
<tr>
<td>LOGIN_LOGGING</td>
<td>Especifique <code>true</code> si desea que la aplicación grabe una
pista de auditoría cada vez que se da inicio a una sesión de trabajo; de
lo contrario especifique <code>false</code>. El valor predeterminado es
<code>false</code>.</td>
</tr>
<tr>
<td>INVALID_LOGIN_NOTIFICATION</td>
<td>Especifique <code>"MAIL"</code>, <code>"TEXT"</code> o
<code>true</code>, si desea que la aplicación envíe una notificación al
usuario, por correo electrónico, SMS o ambos, cada vez que se detecta un
intento fallido de inicio de sesión de trabajo con su código de usuario;
de lo contrario especifique <code>false</code>. El valor predeterminado
es <code>false</code>.</td>
</tr>
<tr>
<td>LOGIN_NOTIFICATION</td>
<td>Especifique <code>"MAIL"</code>, <code>"TEXT"</code> o
<code>true</code>, si desea que la aplicación envíe una notificación al
usuario, por correo electrónico, SMS o ambos, cada vez que se da inicio
a una sesión de trabajo con su código de usuario; de lo contrario
especifique <code>false</code>. El valor predeterminado es
<code>false</code>.</td>
</tr>
<tr>
<td>MEDIA_FILE_EXPOSURE_RISK_ACCEPTABLE</td>
<td>Especifique <code>true</code> sí se define un directorio de
contenido estático seguro para la aplicación, y la aplicación puede
copiar archivos al directorio de contenido estático principal; de lo
contrario <code>false</code>. Para el correcto funcionamiento de los
componentes utilizados para recortar imágenes y para la reproducción de
archivos de audio y video, es necesario copiar temporalmente los
archivos al directorio de contenido estático principal, por lo que
habría riesgo de exposición mientras se recorta o lleva a cabo su
reproducción. Para mitigar ese riesgo, la aplicación genera la URL de la
copia de manera aleatoria, y la interfaz gráfica no la muestra al
usuario. El valor predeterminado es <code>false</code>. El valor de este
atributo se usa para dar valor a la variable de ambiente del mismo
nombre, la cual a su vez se usa al configurar el servidor de
aplicaciones para dar valor a la propiedad
<em><strong>alias</strong></em>.media.file.exposure.risk.acceptable,
donde <em><strong>alias</strong></em> corresponde al alias del proyecto
generado.</td>
</tr>
<tr>
<td>PARTIAL_STATE_SAVING</td>
<td>Especifique <code>true</code> si la interfaz gráfica de la
aplicación generada debe salvar parcialmente el estado de las páginas;
de lo contrario especifique <code>false</code>. El valor predeterminado
es <code>true</code>. El estado de las páginas es salvado cuando la
interfaz abre una nueva página y sirve para reponer el estado de la
página salvada en el caso de que el usuario deba regresar a ella.</td>
</tr>
<tr>
<td>PERSISTENCE_UNIT_ECLIPSELINK_LOGGER</td>
<td style="text-align: left;"><p>Especifique el logger de <a
href="https://wiki.eclipse.org/EclipseLink/Examples/JPA/Logging">EclipseLink</a>:</p>
<p><strong>JavaLogger</strong> para utilizar java.util.
logging.Logger.</p>
<p><strong>ServerLogger</strong> para integrarse con el logger del
servidor de aplicaciones.</p>
<p><strong>DefaultLogger</strong> para utilizar el logger predeterminado
(interno) de EclipseLink.</p>
<p>El valor predeterminado es <strong>JavaLogger</strong>.</p></td>
</tr>
<tr>
<td>PERSISTENCE_UNIT_HIBERNATE_STATISTICS</td>
<td>Especifique enabled para habilitar la generación de estadísticas de
Hibernate. El valor predeterminado es disabled.</td>
</tr>
<tr>
<td>RPH_DOUBLE_HEIGHT</td>
<td>Especifique <code>true</code> si el encabezado de página de los
informes debe ser de doble altura; de lo contrario especifique
<code>false</code>. El valor predeterminado es <code>false</code>.</td>
</tr>
<tr>
<td>RPH_LEFT_IMAGE_WIDTH</td>
<td>Especifique el número de pixeles de ancho de la imagen incluida en
el bloque izquierdo del encabezado de página de los informes generados.
El valor máximo es 160. El valor predeterminado es 56.</td>
</tr>
<tr>
<td>RPH_LEFT_IMAGE_HEIGHT</td>
<td>Especifique el número de pixeles de alto de la imagen incluida en el
bloque izquierdo del encabezado de página de los informes generados. El
valor máximo es 64 o 32, dependiendo de si el encabezado es o no es de
doble altura, respectivamente. El valor predeterminado es 32.</td>
</tr>
<tr>
<td>RPH_NO_LEFT_IMAGE</td>
<td>Especifique <code>true</code> si el encabezado de página de los
informes generados no debe incluir el archivo de imagen
<em><strong>alias</strong></em>1.png (donde
<em><strong>alias</strong></em> es el alias del proyecto) en el bloque
izquierdo del encabezado; de lo contrario especifique
<code>false</code>. El valor predeterminado es <code>false</code>. Cada
directorio de informes contiene un subdirectorio resources donde se
encuentra un archivo <em><strong>alias</strong></em>1.png.</td>
</tr>
<tr>
<td>RPH_RIGHT_IMAGE_WIDTH</td>
<td>Especifique el número de pixeles de ancho de la imagen incluida en
el bloque derecho del encabezado de página de los informes generados. El
valor máximo es 160. El valor predeterminado es 56.</td>
</tr>
<tr>
<td>RPH_RIGHT_IMAGE_HEIGHT</td>
<td>Especifique el número de pixeles de alto de la imagen incluida en el
bloque derecho del encabezado de página de los informes generados. El
valor máximo es 64 o 32, dependiendo de si el encabezado es o no es de
doble altura, respectivamente. El valor predeterminado es 32.</td>
</tr>
<tr>
<td>RPH_NO_RIGHT_IMAGE</td>
<td>Especifique <code>true</code> si el encabezado de página de los
informes generados no debe incluir el archivo de imagen
<em><strong>alias</strong></em>2.png (donde
<em><strong>alias</strong></em> es el alias del proyecto) en el bloque
derecho del encabezado; de lo contrario especifique <code>false</code>.
El valor predeterminado es <code>false</code>. Cada directorio de
informes contiene un subdirectorio resources donde se encuentra un
archivo <em><strong>alias</strong></em>2.png.</td>
</tr>
<tr>
<td>SESSION_TIMEOUT</td>
<td>Especifique el número de minutos que se debe especificar como tiempo
de espera (valor del elemento session-timeout) al generar el descriptor
de despliegue (web.xml) del módulo <em><strong>alias‑</strong></em>web
de la aplicación, donde <em><strong>alias</strong></em> es el alias del
proyecto generado. El valor predeterminado es 30.</td>
</tr>
<tr>
<td>TASK_MAIL_ADDRESS</td>
<td>Especifique la dirección de correo electrónico a la que el gestor de
tareas debe enviar los mensajes cuando no sea posible determinar una
dirección de correo válida para los mensajes de una tarea.</td>
</tr>
<tr>
<td>TASK_MAIL_BEFORE_COMMIT</td>
<td>Especifique <code>true</code> si desea que el gestor de tareas envíe
todos los correos, que deban ser enviados en cada revisión, antes de
confirmar sus cambios a la base de datos. Especifique <code>false</code>
si desea que el gestor de tareas confirme sus cambios a la base de datos
a medida que envía los correos. El valor predeterminado es
<code>false</code>.</td>
</tr>
<tr>
<td>TASK_MAIL_PER_TASK</td>
<td>Especifique <code>true</code> si desea que el gestor de tareas envíe
correos por cada tarea; de lo contrario especifique <code>false</code>.
El valor predeterminado es <code>true</code>.</td>
</tr>
<tr>
<td>TASK_MAIL_PER_TYPE</td>
<td>Especifique <code>true</code> si desea que el gestor de tareas envíe
correos por cada tipo de tarea; de lo contrario especifique
<code>false</code>. El valor predeterminado es <code>false</code>. Este
atributo solo se utiliza si el valor del atributo
TASK_MAIL_BEFORE_COMMIT es <code>false</code>.</td>
</tr>
<tr>
<td>TASK_MAIL_SINGLE_THREADED</td>
<td>Especifique <code>true</code> si desea que el gestor de tareas envíe
los correos a través de un solo hilo de ejecución. Especifique
<code>false</code> si desea que el gestor de tareas envíe los correos a
través de múltiples hilos de ejecución. El valor predeterminado es
<code>false</code>. Este atributo solo se utiliza si
TASK_MAIL_BEFORE_COMMIT es <code>false</code>.</td>
</tr>
<tr>
<td>TASK_TEXT_PER_TYPE</td>
<td>Especifique <code>true</code> si desea que el gestor de tareas envíe
mensajes de texto por cada tipo de tarea; de lo contrario especifique
<code>false</code>. El valor predeterminado es <code>true</code>.</td>
</tr>
<tr>
<td>TIERED_MENU_MAX_ITEMS_PER_TIER</td>
<td>Especifique el número máximo de elementos por nivel de menús
escalonados. El valor mínimo es 5. El valor máximo es 20. El valor por
omisión es 20.</td>
</tr>
<tr>
<td>URI_SCHEME</td>
<td>Especifique el protocolo que se usa para comunicarse con la
aplicación (normalmente http o https). El valor predeterminado es
<code>http</code>.</td>
</tr>
<tr>
<td>URI_AUTHORITY</td>
<td>Especifique el servidor (host) y el puerto de red en el servidor
para comunicarse con la aplicación, separados por dos puntos. El valor
predeterminado de este atributo es <code>localhost:8080</code>.</td>
</tr>
<tr>
<td>WEB_PAGES_FILE_EXTENSION</td>
<td>Especifique la extensión predeterminada de los archivos de páginas
Web de la aplicación. El valor predeterminado es
<code>xhtml</code>.</td>
</tr>
</tbody>
</table>

#### Método addFileExclusionPattern

El método **addFileExclusionPattern** del meta‑proyecto se utiliza para
agregar una directriz de exclusión de archivos a la lista de directrices
del proyecto. El método puede utilizarse repetidamente para agregar
varias directrices.

Al ejecutar el meta‑proyecto Maestro, no se generarán aquellos archivos
cuyos nombres satisfacen alguna de las directrices de exclusión del
proyecto; más aún, se eliminarán los archivos previamente generados
cuyos nombres satisfacen alguna de tales directrices.

El método **addFileExclusionPattern** debe ejecutarse en el método
**addDirectives** del proyecto maestro y tiene una sola firma, la cual
se describe a continuación.

addFileExclusionPattern(String regex)

Agrega una directriz de exclusión a la lista de directrices del
proyecto. Su único parámetro es:

- **regex**: expresión regular para evaluar el nombre de los archivos
  que se deben excluir.

#### Método addFilePreservationPattern

El método **addFilePreservationPattern** del meta‑proyecto se utiliza
para agregar una directriz de preservación de archivos a la lista de
directrices del proyecto. El método puede utilizarse repetidamente para
agregar varias directrices.

Al ejecutar el meta‑proyecto Maestro, no se generarán aquellos archivos
que ya existen y cuyos nombres satisfacen alguna de las directrices de
preservación del proyecto.

El método **addFilePreservationPattern** debe ejecutarse en el método
**addDirectives** del proyecto maestro y tiene una sola firma, la cual
se describe a continuación.

addFilePreservationPattern(String regex)

Agrega una directriz de preservación a la lista de directrices del
proyecto. Su único parámetro es:

- **regex**: expresión regular para evaluar el nombre de los archivos
  que se deben preservar.

#### Método setAddOrderByToEntityViews

El método **setAddOrderByToEntityViews** del meta‑proyecto se utiliza
para establecer el valor predeterminado del atributo
**addOrderByToEntityViews** de las meta-entidades.

El valor predeterminado de este atributo es `false`.

El método **setAddOrderByToEntityViews** debe ejecutarse en el método
**addAttributes** del meta‑proyecto y tiene una sola firma, la cual se
describe a continuación.

setAddOrderByToEntityViews(boolean add)

- **add**: valor predeterminado del atributo **addOrderByToEntityViews**
  de las meta-entidades.

#### Método addPageAbstractAttribute

El método **addPageAbstractAttribute** del meta‑proyecto se utiliza para
agregar el atributo extraordinario ABSTRACT a una página, de modo que la
clase generada para esa página sea abstracta y pueda ser extendida, como
se describe en la sección [Extensión de páginas Web
generadas](meta-programacion-apendices#extensión-de-páginas-web-generadas).

El método **addPageAbstractAttribute** debe ejecutarse en el método
**addAttributes** del proyecto maestro y tiene una sola firma, la cual
se describe a continuación.

addPageAbstractAttribute(String pageName)

Agrega el atributo extraordinario ABSTRACT a una página. Su único
parámetro es:

- **pageName**: nombre de la página.

#### Método addPageHelpEmbeddedDocumentAttribute

El método **addPageHelpEmbeddedDocumentAttribute** del meta‑proyecto se
utiliza para agregar el atributo extraordinario HELP_EMBEDDED_DOCUMENT a
una página, el cual define el documento incrustado de ayuda de esa
página, como se describe en la sección [Especificar el archivo y el
documento incrustado de ayuda de páginas
Web](meta-programacion-apendices#especificar-el-archivo-y-el-documento-incrustado-de-ayuda-de-páginas-web).

El método **addPageHelpEmbeddedDocumentAttribute** debe ejecutarse en el
método **addAttributes** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

addPageHelpEmbeddedDocumentAttribute(String pageName, String document)

Agrega el atributo extraordinario HELP_EMBEDDED_DOCUMENT a una página.
Sus parámetros son:

- **pageName**: nombre de la página.

- **document**: URL del documento incrustado de ayuda.

#### Método addPageHelpFileNameAttribute

El método **addPageHelpFileNameAttribute** del meta‑proyecto se utiliza
para agregar el atributo extraordinario HELP_FILE_NAME a una página, el
cual define el archivo de ayuda de esa página, como se describe en la
sección [Especificar el archivo y el documento incrustado de ayuda de
páginas
Web](meta-programacion-apendices#especificar-el-archivo-y-el-documento-incrustado-de-ayuda-de-páginas-web).

El método **addPageHelpEmbeddedDocumentAttribute** debe ejecutarse en el
método **addAttributes** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

addPageHelpEmbeddedDocumentAttribute(String pageName, String fileName)

Agrega el atributo extraordinario HELP_FILE_NAME a una página. Sus
parámetros son:

- **pageName**: nombre de la página.

- **fileName**: ruta de la página de ayuda.

#### Método addProjectDependency

El método **addProjectDependency** del meta‑proyecto se utiliza para
agregar una dependencia Maven a la lista de dependencias de los módulos
o librerías del proyecto. Solo se agregan dependencias válidas, es
decir, dependencias cuyos identificadores de grupo, artefacto y versión
sean válidos.

El método **addProjectDependency** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene varias firmas, las
cuales se describen a continuación.

addProjectDependency(ProjectDependency dependency)

Agrega una dependencia Maven a la lista de dependencias de todos los
módulos y librerías del proyecto. Su único parámetro es:

- **dependency**: la dependencia a agregar. Para construir una
  dependencia se utiliza el método estático of de la clase
  **ProjectDependency**, que se describe más adelante.

addProjectDependency(ProjectDependency dependency, ProjectModuleType
moduleType)

Agrega una dependencia Maven a la lista de dependencias del módulo (o
librería) del proyecto identificado por el parámetro **moduleType**. Sus
parámetros son:

- **dependency**: la dependencia a agregar. Para construir una
  dependencia se utiliza el método estático of de la clase
  **ProjectDependency**, que se describe más adelante.

- **moduleType** {EAR, EJB, LIB, LIB_DIR, WEB, WEB_API}: elemento de la
  enumeración **ProjectModuleType** que identifica el módulo (o
  librería) al que se debe agregar la dependencia.

**Nota**: Las dependencias agregadas a la librería LIB, automáticamente
se agregan también a LIB_DIR, con excepción de aquellas con alcance
(scope) TEST, ya que LIB_DIR no necesita tales dependencias.

##### Método ProjectDependency.of

El método estático of de la clase **ProjectDependency** se utiliza para
construir una dependencia Maven. El método retorna una dependencia que
puede ser agregada a cualquiera de los módulos o librerías del proyecto
generado, utilizando el método **addProjectDependency**.

El método **ProjectDependency.of** tiene una sola firma, la cual se
describe a continuación.

ProjectDependency of(String groupId, String artifactId, String version)

Construye y retorna una instancia de la clase **ProjectDependency** que
representa una dependencia Maven. Sus parámetros son:

- **groupId**: nombre del grupo del artefacto Maven.

- **artifactId**: nombre del artefacto Maven.

- **version**: versión del artefacto Maven.

El valor del resto de los elementos de la dependencia (classifier, scope
y type) se puede establecer utilizando los setters de la dependencia
retornada por el método.

Por ejemplo:

``` java
pd = ProjectDependency.of("org.primefaces.themes", "omega", "5.0.0");
pd.setScope(ProjectDependencyScope.RUNTIME);
addProjectDependency(pd, ProjectModuleType.WEB);
```

El ejemplo anterior generaría la siguiente dependencia en el archivo
**pom.xml** del módulo Web:

``` java
<dependency>
    <groupId>org.primefaces.themes</groupId>
    <artifactId>omega</artifactId>
    <version>5.0.0</version>
    <scope>runtime</scope>
</dependency>
```

Para obtener más información acerca de las dependencias Maven, vea
[Introduction to the Dependency
Mechanism](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#introduction-to-the-dependency-mechanism).

#### Método removeProjectDependency

El método **removeProjectDependency** del meta‑proyecto se utiliza para
eliminar una dependencia Maven de la lista de dependencias de los
módulos o librerías del proyecto.

El método **removeProjectDependency** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene varias firmas, las
cuales se describen a continuación.

removeProjectDependency(ProjectDependency dependency)

Elimina una dependencia Maven de la lista de dependencias de todos los
módulos y librerías del proyecto. Su único parámetro es:

- **dependency**: la dependencia a eliminar. Para construir una
  dependencia se utiliza el método estático of de la clase
  **ProjectDependency**, que se describió anteriormente.

removeProjectDependency(ProjectDependency dependency, ProjectModuleType
moduleType)

Elimina una dependencia Maven de la lista de dependencias del módulo (o
librería) del proyecto identificado por el parámetro **moduleType**. Sus
parámetros son:

- **dependency**: la dependencia a eliminar. Para construir una
  dependencia se utiliza el método estático of de la clase
  **ProjectDependency**, que se describió anteriormente.

- **moduleType** {EAR, EJB, LIB, LIB_DIR, WEB, WEB_API}: elemento de la
  enumeración **ProjectModuleType** que identifica el módulo (o
  librería) del que se debe eliminar la dependencia.

#### Método addSpecialPage

El método **addSpecialPage** del meta‑proyecto se utiliza para agregar
una página especial a la lista de páginas especiales del módulo Web del
proyecto.

El método **addSpecialPage** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

addSpecialPage(SpecialPage specialPage)

Agrega una página especial a la lista de páginas especiales del módulo
Web del proyecto. Su único parámetro es:

- **specialPage**: la página especial a agregar. Para construir una
  página especial se utiliza el método estático of de la clase
  **SpecialPage**, que se describe más adelante.

##### Método SpecialPage.of

El método estático of de la clase **SpecialPage** se utiliza para
construir una página especial. El método retorna una página especial que
puede ser agregada al módulo Web del proyecto generado, utilizando el
método **addSpecialPage**.

El método **SpecialPage.of** tiene varias firmas, las cuales se
describen a continuación.

SpecialPage of(String code)

Construye y retorna una instancia de la clase **SpecialPage** que
representa una página especial. Su único parámetro es:

- **code**: código de la página especial.

Para construir la página especial, esta firma ejecuta la siguiente
firma, utilizando el valor nulo como argumento del parámetro **view**.

SpecialPage of(String code, String view)

Construye y retorna una instancia de la clase **SpecialPage** que
representa una página especial. Sus parámetros son:

- **code**: código de la página especial.

- **view**: porción de la URI de solicitud (*request*) correspondiente a
  la página especial en el módulo Web, a partir de, pero sin incluir, la
  ruta de contexto (*request context path*). La ruta de contexto es la
  parte del URI de solicitud que se utiliza para seleccionar el contexto
  de la solicitud. La ruta de contexto siempre viene primero en una URI
  de solicitud. El valor de este parámetro puede ser nulo, y ese sería
  el caso al utilizar la firma anterior. Si el valor es nulo, equivale a
  `/faces/views/custom-made/code.xhtml,` donde `code` es el valor del
  parámetro **code**. Este valor se construye utilizando el método
  estático view de la clase **SpecialPage**, utilizando **code** como
  argumento para el único parámetro del método view.

El valor del resto de los atributos de la página especial se puede
establecer utilizando los métodos de la página especial retornada por el
método **of**. Por ejemplo:

``` java
SpecialPage dashboard = SpecialPage.of("Dashboard",
    SpecialPage.view("dashboards/Dashboard")
);
dashboard.setIconClass("fa fa-dashboard");
dashboard.setLocalizedShortDescription(Bundle.ENGLISH,
    "Dashboard of the company key performance indicators (KPIs)"
);
dashboard.setLocalizedShortDescription(Bundle.SPANISH,
    "Tablero de indicadores clave de rendimiento (KPIs) de la empresa"
);
```

El ejemplo anterior generaría la página especial para la vista cuyo URI
de solicitud (*request*) es
`request.contextPath/faces/views/custom-made/dashboards/Dashboard.xhtml`,
en donde `request.contextPath` es la ruta de contexto de la aplicación.

Los métodos de la página especial son:

addToModuleMenu(Project... modules)

Este método se utiliza para agregar la página especial al menú de uno o
más módulos de la aplicación.

setDefaultBreadcrumbLabel(String defaultBreadcrumbLabel)

Este método se utiliza para establecer la etiqueta de la miga de pan de
la página que se almacena en el archivo de recursos por defecto. En caso
de que el archivo de recursos para el idioma seleccionado por el usuario
no esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la etiqueta.

setDefaultDetailLabel(String defaultDetailLabel)

Este método se utiliza para establecer la etiqueta del detalle de la
página que se almacena en el archivo de recursos por defecto. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la etiqueta.

setDefaultLabel(String defaultLabel)

Este método se utiliza para establecer la etiqueta de la página que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

setDefaultMasterLabel(String defaultMasterLabel)

Este método se utiliza para establecer la etiqueta del maestro de la
página que se almacena en el archivo de recursos por defecto. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la etiqueta.

setDefaultShortDescription(String defaultShortDescription)

Este método se utiliza para establecer la descripción corta de la página
que se almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

setHelpDocument(String document)

Este método se utiliza para establecer el documento incrustado de ayuda
de la página; esto puede ser una URL o un `iframe` que incluya la URL
del documento.

setHelpFileName(String fileName)

Este método se utiliza para establecer la ruta y el nombre del archivo
de ayuda de la página. La ruta del archivo debe ser relativa al
subdirectorio especificado mediante el atributo extraordinario
HELP_RESOURCES_FOLDER del proyecto maestro, y cuyo valor por omisión es
el subdirectorio `resources/help/custom-made` del directorio
`src/main/webapp` del módulo Web de la aplicación.

setHelpFileBookmark(String bookmark)

Este método se utiliza para establecer el marcador en el archivo de
ayuda de la página.

setIconClass(String iconClass)

Este método se utiliza para establecer la clase CSS del icono de la
página.

setId(Long id)

Este método se utiliza para establecer el ID de la página; solo es
necesario cuando el ID generado coincida con el de otra página.

setInactiveOption(boolean b)

Este método se utiliza para establecer el estado inicial de la página
especial como inactivo. Su valor predeterminado es `false`.

setLocalizedBreadcrumbLabel(Locale locale, String
localizedBreadcrumbLabel)

Este método se utiliza para establecer la etiqueta de la miga de pan de
la página que se almacena en el archivo de recursos por defecto. En caso
de que el archivo de recursos para el idioma seleccionado por el usuario
no esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la etiqueta.

setLocalizedDetailLabel(Locale locale, String localizedDetailLabel)

Este método se utiliza para establecer la etiqueta del detalle de la
página que se almacena en el archivo de recursos por defecto. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la etiqueta.

setLocalizedLabel(Locale locale, String localizedLabel)

Este método se utiliza para establecer la etiqueta de la página que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

setLocalizedMasterLabel(Locale locale, String localizedMasterLabel)

Este método se utiliza para establecer la etiqueta del maestro de la
página que se almacena en el archivo de recursos por defecto. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la etiqueta.

setLocalizedShortDescription(Locale locale, String
localizedShortDescription)

Este método se utiliza para establecer la descripción corta de la página
que se almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

setPublicView(boolean b)

Este método se utiliza para establecer si la página especial es, o no,
pública; es decir, si la página puede, o no, ser utilizada por todos los
usuarios del sistema, aun cuando no tengan autorización explícita para
hacerlo. Su valor predeterminado es `false`.

setStartOption(boolean b)

Este método se utiliza para establecer si la página especial puede, o
no, ser utilizada por los usuarios como página de inicio. Su valor
predeterminado es `true`, si la página es interna, es decir, si `view`
comienza con `/faces/views/`; y `false`, si es externa.

#### Método addWebApplication

El método **addWebApplication** del meta‑proyecto se utiliza para
agregar una aplicación a la lista de aplicaciones Web del proyecto. Por
lo general, en todo proyecto se genera automáticamente una sola
aplicación Web; esté método permite agregar aplicaciones adicionales y,
por lo tanto, suele utilizarse solamente en proyectos maestros que
generan una base de datos compartida por múltiples aplicaciones.

El método **addWebApplication** debe ejecutarse en el método
**configureBuilder** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

addWebApplication(WebApplication webapp)

Agrega una aplicación a la lista de aplicaciones Web del proyecto. Su
único parámetro es:

- **webapp**: la aplicación Web a agregar. Para construir una aplicación
  Web se utiliza el método estático of de la clase **WebApplication**,
  que se describe más adelante.

##### Método WebApplication.of

El método estático of de la clase **WebApplication** se utiliza para
construir una aplicación Web. El método retorna una aplicación Web que
puede ser agregada la lista de aplicaciones Web del proyecto generado,
utilizando el método **addWebApplication**.

El método **WebApplication.of** tiene varias firmas, las cuales se
describen a continuación.

WebApplication of(String code)

Construye y retorna una instancia de la clase **WebApplication** que
representa una aplicación Web. Su único parámetro es:

- **code**: código de la aplicación Web; no puede ser nulo.

Para construir la aplicación Web, esta firma ejecuta la siguiente firma,
utilizando el valor nulo como argumento del parámetro **name**.

WebApplication of(String code, String name)

Construye y retorna una instancia de la clase **WebApplication** que
representa una aplicación Web. Sus parámetros son:

- **code**: código de la aplicación Web; no puede ser nulo.

- **name**: nombre de la aplicación Web; puede ser nulo; si es nulo se
  utiliza el código como nombre.

Para construir la aplicación Web, esta firma ejecuta la siguiente firma,
utilizando el valor nulo como argumento del parámetro **description**.

WebApplication of(String code, String name, String description)

Construye y retorna una instancia de la clase **WebApplication** que
representa una aplicación Web. Sus parámetros son:

- **code**: código de la aplicación Web; no puede ser nulo.

- **name**: nombre de la aplicación Web; puede ser nulo; si es nulo se
  utiliza el código como nombre.

- **description**: descripción de la aplicación Web; puede ser nulo.

Para construir la aplicación Web, esta firma ejecuta la siguiente firma,
utilizando el valor `false` como argumento del parámetro
**publicAccess**.

WebApplication of(String code, String name, String description, boolean
publicAccess)

Construye y retorna una instancia de la clase **WebApplication** que
representa una aplicación Web. Sus parámetros son:

- **code**: código de la aplicación Web; no puede ser nulo.

- **name**: nombre de la aplicación Web; puede ser nulo; si es nulo se
  utiliza el código como nombre.

- **description**: descripción de la aplicación Web; puede ser nulo.

- **publicAccess**: `true` si la aplicación es pública (no requiere
  autenticación); de lo contrario, `false`.

Para construir la aplicación Web, esta firma ejecuta la siguiente firma,
utilizando el valor nulo como argumento del parámetro **id**.

WebApplication of(String code, String name, String description, boolean
publicAccess, Long id)

Construye y retorna una instancia de la clase **WebApplication** que
representa una aplicación Web. Sus parámetros son:

- **code**: código de la aplicación Web; no puede ser nulo.

- **name**: nombre de la aplicación Web; puede ser nulo; si es nulo se
  utiliza el código como nombre.

- **description**: descripción de la aplicación Web; puede ser nulo.

- **publicAccess**: `true` si la aplicación es pública (no requiere
  autenticación); de lo contrario, `false`.

- **id**: número que identifica de manera única a la aplicación en la
  tabla de aplicaciones del proyecto; puede ser nulo; si es nulo, se
  genera automáticamente a partir del código.

#### Método addWebContextParameter

El método **addWebContextParameter** del meta‑proyecto se utiliza para
agregar un parámetro de contexto al descriptor de implementación del
módulo web (archivo web.xml).

El método **addWebContextParameter** debe ejecutarse en el método
**addAttributes** del proyecto maestro y tiene una sola firma, la cual
se describe a continuación.

addWebContextParameter(String key, String value)

Agrega un parámetro de contexto al descriptor de implementación del
módulo web. Sus parámetros son:

- **key**: nombre del parámetro.

- **value**: valor del parámetro.

#### Método addWebApiContextParameter

El método **addWebApiContextParameter** del meta‑proyecto se utiliza
para agregar un parámetro de contexto al descriptor de implementación
del módulo web-api (archivo web.xml).

El método **addWebApiContextParameter** debe ejecutarse en el método
**addAttributes** del proyecto maestro y tiene una sola firma, la cual
se describe a continuación.

addWebApiContextParameter(String key, String value)

Agrega un parámetro de contexto al descriptor de implementación del
módulo web-api. Sus parámetros son:

- **key**: nombre del parámetro.

- **value**: valor del parámetro.

#### Método attachAddAttributesMethods

El método **attachAddAttributesMethods** del meta‑proyecto se utiliza
para agregar una clase a la lista de clases que contienen métodos **Add
Attributes**. El método puede utilizarse repetidamente para agregar
varias clases. Para posteriormente borrar la lista se utiliza el [método
clearAddAttributesMethods](#método-clearaddattributesmethods).

El meta‑proyecto incluye las clases `PostgreSQLAttributes` y
`OracleAttributes` en el paquete `root‑package.meta.psm`, donde
`root‑package` corresponde al nombre del paquete raíz especificado al
crear el meta‑proyecto con el arquetipo. Ambas clases sirven de ejemplo
de cómo configurar objetos de la base de datos, PostgreSQL y Oracle,
respectivamente.

Todo método **Add Attributes** debe ser público, estático y sin valor de
retorno; con un único parámetro que implemente, directa o
indirectamente, la interfaz Artifact; y decorado con la anotación
**AddAttributesMethod**. El nombre del método puede ser cualquiera que
cumpla con las reglas de Java. Por ejemplo:

``` java
    @AddAttributesMethod(110)
    public static void addAttributes(PersistentEntity entity) {
        entity.addAttribute("TABLESPACE", "TS01");
        entity.addAttribute("WITH",
            KVP.join("fillfactor", 80),
            KVP.join("autovacuum_enabled", true)
        );
    }
    @AddAttributesMethod(120)
    public static void addAttributes(TareaUsuario entity) {
        entity.addAttribute("TABLESPACE", "TS02");
    }
    @AddAttributesMethod
    public static void addAttributes(Key key) {
        key.addAttribute("WITH", KVP.join("fillfactor", 85));
    }
```

Típicamente, un método **Add Attributes** agrega uno o más **atributos
extraordinarios**, es decir, atributos propios del PSM (Platform
Specific Model), al artefacto que recibe como parámetro, y/o a sus
artefactos relacionados, ejecutando repetidamente el método
[addAttribute](#método-addattribute-1), el cual se describe más
adelante.

Al generar la aplicación, los métodos **Add Attributes** de las clases
agregadas son ejecutados automáticamente, para cada uno de los
artefactos del proyecto, que sean asignables a partir de la clase o
interfaz del parámetro, antes de ejecutar el método **addAttributes**
propio del artefacto. En el ejemplo anterior, el primer método se
ejecutará para cada una de las entidades persistentes del proyecto; el
segundo, para la entidad TareaUsuario y las entidades que extienden
TareaUsuario; y el tercero, para cada una de las claves de acceso (de
cada una de las entidades del proyecto). El orden de ejecución de los
métodos está determinado, en primer lugar, por el orden en el que se
agregan las clases a la lista y, en segundo lugar, por el valor
especificado en la anotación **AddAttributesMethod**. Si el orden de
ejecución dentro de la clase no es relevante, tal valor puede ser
omitido. En el ejemplo anterior, el orden es relevante para los dos
primeros métodos porque TareaUsuario implementa PersistentEntity y, por
lo tanto, para la entidad TareaUsuario y las entidades que extienden
TareaUsuario, aplican ambos métodos. El valor del atributo TABLESPACE de
tales entidades será el último valor asignado, es decir, “TS02”. Nótese
que valor del atributo WITH (especificado en el primer método) será el
mismo para todas las entidades persistentes, incluyendo TareaUsuario y
las entidades que extienden TareaUsuario. Nótese también que, dado que
el método **addAttributes** propio de cada artefacto se ejecuta después
de todos los métodos **Add Attributes** de las clases agregadas, tal
método es apropiado para agregar atributos específicos del artefacto.

El método **attachAddAttributesMethods** debe ejecutarse en el método
**attachAddAttributesMethods** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

attachAddAttributesMethods(Class\<?\> clazz)

Agrega una clase a la lista de clases del proyecto que contienen métodos
**Add Attributes**. Su único parámetro es:

- **clazz**: clase que contiene métodos **Add Attributes**.

##### Método addAttribute

El método **addAttribute** es un método de todo artefacto (objeto que
implementa la interfaz Artifact), que permite agregar un atributo a la
lista de atributos extraordinarios del artefacto.

Los atributos extraordinarios son parejas clave/valor, de modo que, si
se agregan varios atributos con la misma clave a un artefacto, el valor
de tal atributo será el último valor agregado.

El método **addAttribute** tiene las siguientes firmas:

###### Object addAttribute(String name, Object value)

Agrega un atributo a la lista de atributos extraordinarios del
artefacto. Sus parámetros son:

- **name**: clave del atributo.

- **value**: valor del atributo.

###### Object addAttribute(String name, Object... value)

Agrega un atributo a la lista de atributos extraordinarios del
artefacto. Sus parámetros son:

- **name**: clave del atributo.

- **value**: valor del atributo. A diferencia de la firma anterior, el
  valor es una lista de valores.

###### Object addAttribute(Class\<?\> clazz, String name, Object value)

Agrega un atributo a la lista de atributos extraordinarios del
artefacto. Sus parámetros son:

- **clazz:** clase a la que corresponde el atributo.

- **name**: clave del atributo.

- **value**: valor del atributo.

###### Object addAttribute(Class\<?\> clazz, String name, Object... value)

Agrega un atributo a la lista de atributos extraordinarios del
artefacto. Sus parámetros son:

- **clazz:** clase a la que corresponde el atributo.

- **name**: clave del atributo.

- **value**: valor del atributo. A diferencia de la firma anterior, el
  valor es una lista de valores.

###### Object addAttribute(Property property, String name, Object value)

Agrega un atributo a la lista de atributos extraordinarios del
artefacto. Esta firma solo aplica a meta‑entidades (artefactos que
implementan la interfaz Entity). Sus parámetros son:

- **property**: meta‑propiedad (de la meta‑entidad) a la que corresponde
  el atributo.

- **name**: clave del atributo.

- **value**: valor del atributo.

#### Método clearAddAttributesMethods

El método **clearAddAttributesMethods** del meta‑proyecto se utiliza
para borrar la lista de clases que contienen métodos **Add Attributes**.

El método **clearAddAttributesMethods** tiene una sola firma, la cual se
describe a continuación.

clearAddAttributesMethods()

Borra la lista de clases que contienen métodos **Add Attributes**.

#### Método clearDirectives

El método **clearDirectives** del meta‑proyecto se utiliza para borrar
la lista de directrices del proyecto.

El método **clearDirectives** tiene una sola firma, la cual se describe
a continuación.

clearDirectives()

Borra la lista de directrices del proyecto.

#### Método enableDictionary

El método **enableDictionary** del meta‑proyecto se utiliza para
habilitar el uso del diccionario del catálogo. El catálogo es un
conjunto de tablas de la base de datos generada que contienen meta‑data
de la aplicación. El diccionario es un conjunto de archivos de
propiedades (extensión `.properties`), uno para una de las siguientes
entidades:

- ``` java
  ClaseRecurso
  ```

- ``` java
  DominioParametro
  ```

- ``` java
  Funcion
  ```

- ``` java
  FuncionParametro
  ```

- ``` java
  Pagina
  ```

- ``` java
  Parametro
  ```

Estos archivos contienen el identificador de cada instancia de la
entidad y el valor de su clave primaria en la correspondiente tabla del
catálogo. Adalid genera las claves primarias de las tablas del catálogo
a partir de los identificadores especificados en el modelo de la
aplicación, convirtiendo los identificadores a números enteros
*grandes*, de tipo `bigint` de PostgreSQL y `NUMBER(19)` de Oracle. La
propiedad `sql.identifier.hash.pkey.value` del archivo
**bootstrapping.properties**, determina la función que se utiliza para
la generación de las claves primarias; y la propiedad
`sql.dictionary.path` determina el subdirectorio donde se almacenan las
tablas del diccionario. Consulte el [Manual de
Referencia](#ManualReferencia) para obtener más información acerca del
archivo **bootstrapping.properties**.

<u>Normalmente no es necesario habilitar el uso del diccionario</u>;
solo se necesita cuando la función que genera las claves primarias
produce la misma clave para los identificadores de dos (o más)
instancias de una misma entidad. En esos casos, la generación de la
aplicación no es exitosa y emite los correspondientes mensajes de error.
Para resolver el problema, se debe habilitar el uso del diccionario y,
manualmente, se debe dar un valor diferente a alguna de las claves
duplicadas, cuidando que no coincida con ninguna de las demás claves del
archivo. Cuando el uso del diccionario está habilitado, las funciones
que generan claves primarias buscan el identificador en el
correspondiente archivo de propiedades y retornan el valor de la clave
previamente almacenada; y, solo si el identificador no está en el
archivo, se genera una clave y se agrega al archivo.

El método **enableDictionary** debe ejecutarse en el método
**configureBuilder** del proyecto maestro y tiene varias firmas, las
cuales se describen a continuación.

enableDictionary()

Habilita el diccionario de meta‑data. Los archivos del diccionario son
almacenados en el subdirectorio dictionary**/*alias*** del subdirectorio
especificado mediante la propiedad `sql.dictionary.path` del archivo
**bootstrapping.properties**, donde ***alias*** es el alias del proyecto
generado.

enableDictionary(String subdir)

Habilita el diccionario de meta‑data. Los archivos del diccionario son
almacenados en el subdirectorio **dictionary/*subdir*** del
subdirectorio especificado mediante la propiedad `sql.dictionary.path`
del archivo **bootstrapping.properties**. Su único parámetro es:

- **subdir**: nombre del subdirectorio donde son almacenados los
  archivos del diccionario. El nombre del subdirectorio solo puede
  contener letras, números y guiones bajos (underscores). Si el nombre
  no es válido, se utiliza el alias del proyecto generado en su lugar.

#### Método loadEnvironmentVariables

El método **loadEnvironmentVariables** del meta‑proyecto se utiliza para
obtener el valor de las variables de ambiente del proyecto definidas en
el archivo **private.properties**.

Las variables de ambiente son parejas clave/valor, de modo que, si se
agregan varias variables con la misma clave, el valor de tal variable
será el último valor agregado.

El método **loadEnvironmentVariables** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene dos firmas, las
cuales se describen a continuación.

loadEnvironmentVariables()

Obtiene el valor de las variables de ambiente del proyecto definidas en
el archivo **private.properties**. El nivel de severidad de los mensajes
que se emiten es TRACE:

loadEnvironmentVariables(LoggingLevel loggingLevel)

Obtiene el valor de las variables de ambiente del proyecto definidas en
el archivo **private.properties**. Su único parámetro es:

- **loggingLevel** {TRACE, DEBUG, INFO, WARN, ERROR, FATAL, OFF}:
  elemento de la enumeración **LoggingLevel** que determina el nivel de
  severidad de los mensajes que se emiten al obtener el valor de las
  variables de ambiente del proyecto. Especifique TRACE, DEBUG, INFO,
  WARN, ERROR o FATAL para emitir los mensajes con ese nivel de
  severidad. Especifique OFF para no emitir ningún mensaje.

##### *Propiedades correspondientes a variables de ambiente*

Las propiedades del archivo **private.properties** que corresponden a
variables de ambiente se describen más adelante, en la sección [Campos
predefinidos](#campos-predefinidos) del método
[putEnvironmentVariable](#método-putenvironmentvariable).

Con el método **putEnvironmentVariable** se agregan variables solamente
al proyecto que lo ejecuta; por su parte, las variables definidas en el
archivo **private.properties** son agregadas a todos los proyectos que
ejecuten el método **loadEnvironmentVariables**. Por lo general, se debe
ejecutar primero el método **loadEnvironmentVariables** y luego el
método **putEnvironmentVariable**, tantas veces como sea necesario; de
esta manera, las variables definidas en el archivo pueden ser
modificadas en cada proyecto.

#### Método loadPrivateProperties

El método **loadPrivateProperties** del meta‑proyecto se utiliza para
obtener el valor de las variables del proyecto (sin incluir las
variables de ambiente, las cuales se obtienen con el método
[loadEnvironmentVariables](#método-loadenvironmentvariables)) definidas
en el archivo **private.properties**.

Las variables del proyecto son parejas clave/valor, de modo que, si se
agregan varias variables con la misma clave, el valor de tal variable
será el último valor agregado.

El método **loadPrivateProperties** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene dos firmas, las
cuales se describen a continuación.

loadPrivateProperties()

Obtiene el valor de las variables del proyecto definidas en el archivo
**private.properties**. El nivel de severidad de los mensajes que se
emiten es TRACE:

loadPrivateProperties(LoggingLevel loggingLevel)

Obtiene el valor de las variables del proyecto definidas en el archivo
**private.properties**. Su único parámetro es:

- **loggingLevel** {TRACE, DEBUG, INFO, WARN, ERROR, FATAL, OFF}:
  elemento de la enumeración **LoggingLevel** que determina el nivel de
  severidad de los mensajes que se emiten al obtener el valor de las
  variables del proyecto. Especifique TRACE, DEBUG, INFO, WARN, ERROR o
  FATAL para emitir los mensajes con ese nivel de severidad. Especifique
  OFF para no emitir ningún mensaje.

#### Método putEnvironmentVariable

El método **putEnvironmentVariable** del meta‑proyecto se utiliza para
agregar una variable a la lista de variables de ambiente del proyecto.
El método puede utilizarse repetidamente para agregar varias variables.
Alternativamente, las variables de ambiente se pueden obtener del
archivo **private.properties** mediante el método
[loadEnvironmentVariables](#método-loadenvironmentvariables). Las
variables de ambiente son parejas clave/valor, de modo que, si se
agregan varias variables con la misma clave, el valor de tal variable
será el último valor agregado. El método **putEnvironmentVariable** debe
ejecutarse en el método **configureGenerator** del proyecto maestro y
tiene una sola firma, la cual se describe a continuación.

putEnvironmentVariable(String key, String value)

Agrega una variable a la lista de variables de ambiente del proyecto.
Sus parámetros son:

- **key**: clave con la que se asociará el valor especificado.

- **value**: valor que se asociará con la clave especificada.

##### *Campos predefinidos*

Utilice los campos predefinidos en los proyectos maestros para agregar
variables ejecutando el método **putEnvironmentVariable**; por ejemplo:

`putEnvironmentVariable(CONTENT_ROOT_DIR_LINUX, "/opt/content-root");`

`putEnvironmentVariable(CONTENT_ROOT_DIR_WINDOWS, "C:\content-root");`

Utilice el valor de las claves de los campos predefinidos, prefijándolas
con `environment.variable.`, para agregar variables como propiedades en
el archivo **private.properties**; por ejemplo:

`environment.variable.content.root.dir.linux=/opt/content-root`

`environment.variable.content.root.dir.windows=C:\content-root`

Con el método **putEnvironmentVariable** se agregan variables solamente
al proyecto que lo ejecuta; por su parte, las variables definidas en el
archivo **private.properties** son agregadas a todos los proyectos que
ejecuten el método **loadEnvironmentVariables**. Por lo general, se debe
ejecutar primero el método **loadEnvironmentVariables** y luego el
método **putEnvironmentVariable**, tantas veces como sea necesario; de
esta manera, las variables definidas en el archivo pueden ser
modificadas en cada proyecto; por ejemplo:

``` java
@Override
public void configureGenerator() {
    super.configureGenerator();
    loadEnvironmentVariables();
    putEnvironmentVariable(CONTENT_ROOT_DIR_LINUX, "/opt/contenido");
    putEnvironmentVariable(CONTENT_ROOT_DIR_WINDOWS, "C:/contenido");
}
```

En este ejemplo, salvo `CONTENT_ROOT_DIR_LINUX` y
`CONTENT_ROOT_DIR_WINDOWS`, las variables de ambiente del proyecto
tendrán el valor definido en el archivo **private.properties**.

La siguiente tabla muestra los campos predefinidos en los proyectos
maestros que contienen el valor de las claves de variables de ambiente
utilizadas por el generador **jee2**.

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Campo/Clave</strong></th>
<th style="text-align: left;"><strong>Descripción</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><p>CONTENT_ROOT_DIR_LINUX</p>
<div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a>content<span class="op">.</span><span class="fu">root</span><span class="op">.</span><span class="fu">dir</span><span class="op">.</span><span class="fu">linux</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Ruta del directorio de contenido
estático de la aplicación en Linux. El directorio debe existir antes de
definir las propiedades del sistema en el servidor de aplicaciones y el
servidor de aplicaciones se debe configurar para utilizar este
directorio en lugar del predeterminado.</p>
<p>Por ejemplo: <code>/opt/content-root</code></p>
<p>El valor de esta variable se usa al configurar el servidor de
aplicaciones para dar valor a la propiedad de sistema
<em><strong>alias</strong></em>.content.root.dir, donde
<em><strong>alias</strong></em> corresponde al alias del proyecto
generado.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>CONTENT_ROOT_DIR_WINDOWS</p>
<div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a>content<span class="op">.</span><span class="fu">root</span><span class="op">.</span><span class="fu">dir</span><span class="op">.</span><span class="fu">windows</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Ruta del directorio de contenido
estático de la aplicación en Windows. El directorio debe existir antes
de definir las propiedades del sistema en el servidor de aplicaciones y
el servidor de aplicaciones se debe configurar para utilizar este
directorio en lugar del predeterminado.</p>
<p>Por ejemplo: <code>%SystemDrive%\content-root</code></p>
<p>El valor de esta variable se usa al configurar el servidor de
aplicaciones para dar valor a la propiedad de sistema
<em><strong>alias</strong></em>.content.root.dir, donde
<em><strong>alias</strong></em> corresponde al alias del proyecto
generado.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>CONTENT_ROOT_SUBDIR</p>
<div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a>content<span class="op">.</span><span class="fu">root</span><span class="op">.</span><span class="fu">subdir</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Nombre del subdirectorio en el
directorio de contenido estático de la aplicación. El subdirectorio debe
existir antes de definir las propiedades del sistema en el servidor de
aplicaciones y el servidor de aplicaciones se debe configurar para
utilizar este subdirectorio en lugar del predeterminado. El nombre
predeterminado del subdirectorio es el alias del proyecto.</p>
<p>El valor de esta variable se usa al configurar el servidor de
aplicaciones para dar valor a la propiedad de sistema
<em><strong>alias</strong></em>.content.root.subdir, donde
<em><strong>alias</strong></em> corresponde al alias del proyecto
generado.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>GLASSFISH_HOME_DIR_LINUX</p>
<div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a>glassfish<span class="op">.</span><span class="fu">home</span><span class="op">.</span><span class="fu">dir</span><span class="op">.</span><span class="fu">linux</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Ruta del directorio HOME de GlassFish
en Linux.</p>
<p>Valor predeterminado:</p>
<p><code>/opt/glassfish</code><!-- --><em><strong>versión</strong></em><!-- --><code>/glassfish</code></p>
<p>donde <em><strong>versión</strong></em> es el valor de
VERSION_GLASSFISH</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>GLASSFISH_HOME_DIR_WINDOWS</p>
<div class="sourceCode" id="cb5"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true" tabindex="-1"></a>glassfish<span class="op">.</span><span class="fu">home</span><span class="op">.</span><span class="fu">dir</span><span class="op">.</span><span class="fu">windows</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Ruta del directorio HOME de GlassFish
en Windows.</p>
<p>Valor predeterminado:</p>
<p><code>%SystemDrive%\glassfish</code><!-- --><em><strong>versión</strong></em><!-- --><code>\ glassfish</code></p>
<p>donde <em><strong>versión</strong></em> es el valor de
VERSION_GLASSFISH</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>JASPERREPORTS_DATA_ADAPTER</p>
<div class="sourceCode" id="cb6"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true" tabindex="-1"></a>jasperreports<span class="op">.</span><span class="fu">data</span><span class="op">.</span><span class="fu">adapter</span></span></code></pre></div></td>
<td style="text-align: left;">Ruta del archivo .<code>jrdax</code> que
contiene la definición del adaptador de datos predeterminado, relativa a
la raíz del proyecto Jaspersoft Studio.</td>
</tr>
<tr>
<td style="text-align: left;"><p>JAVA_HOME_DIR_LINUX</p>
<div class="sourceCode" id="cb7"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb7-1"><a href="#cb7-1" aria-hidden="true" tabindex="-1"></a>java<span class="op">.</span><span class="fu">home</span><span class="op">.</span><span class="fu">dir</span><span class="op">.</span><span class="fu">linux</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Ruta del directorio HOME de Java en
Linux.</p>
<p>Valor predeterminado:</p>
<blockquote>
<p><code>/opt/Java/jdk-</code><!-- --><em><strong>versión</strong></em></p>
</blockquote>
<p>donde <em><strong>versión</strong></em> es el valor de
VERSION_JAVA</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>JAVA_HOME_DIR_WINDOWS</p>
<div class="sourceCode" id="cb8"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb8-1"><a href="#cb8-1" aria-hidden="true" tabindex="-1"></a>java<span class="op">.</span><span class="fu">home</span><span class="op">.</span><span class="fu">dir</span><span class="op">.</span><span class="fu">windows</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Ruta del directorio HOME de Java en
Windows.</p>
<p>Valor predeterminado:</p>
<blockquote>
<p><code>%ProgramFiles%\Java\jdk-</code><!-- --><em><strong>versión</strong></em></p>
</blockquote>
<p>donde <em><strong>versión</strong></em> es el valor de
VERSION_JAVA</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>ORACLE_DRIVER_ARTIFACT_ID</p>
<div class="sourceCode" id="cb9"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb9-1"><a href="#cb9-1" aria-hidden="true" tabindex="-1"></a>oracle<span class="op">.</span><span class="fu">driver</span><span class="op">.</span><span class="fu">artifact</span><span class="op">.</span><span class="fu">id</span></span></code></pre></div></td>
<td style="text-align: left;"><p>ID del artefacto Maven del driver JDBC
de Oracle.</p>
<p>Valor predeterminado: <code>ojdbc17</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>ORACLE_DRIVER_GROUP_ID</p>
<div class="sourceCode" id="cb10"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb10-1"><a href="#cb10-1" aria-hidden="true" tabindex="-1"></a>oracle<span class="op">.</span><span class="fu">driver</span><span class="op">.</span><span class="fu">group</span><span class="op">.</span><span class="fu">id</span></span></code></pre></div></td>
<td style="text-align: left;"><p>ID del grupo Maven del driver JDBC de
Oracle.</p>
<p>Valor predeterminado: <code>com.oracle.database.jdbc</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>ORACLE_DRIVER_ID</p>
<div class="sourceCode" id="cb11"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb11-1"><a href="#cb11-1" aria-hidden="true" tabindex="-1"></a>oracle<span class="op">.</span><span class="fu">driver</span><span class="op">.</span><span class="fu">id</span></span></code></pre></div></td>
<td style="text-align: left;"><p>ID del módulo WildFly del driver JDBC
de Oracle.</p>
<p>Valor predeterminado: <code>ojdbc17</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>ORACLE_DRIVER_JAR</p>
<div class="sourceCode" id="cb12"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb12-1"><a href="#cb12-1" aria-hidden="true" tabindex="-1"></a>oracle<span class="op">.</span><span class="fu">driver</span><span class="op">.</span><span class="fu">jar</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Archivo jar del driver JDBC de Oracle
del subdirectorio <code>/lib/jdbc/oracle</code> del directorio
third-party.</p>
<p>Valor predeterminado: <code>ojdbc17.jar</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>ORACLE_DRIVER_VERSION</p>
<div class="sourceCode" id="cb13"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb13-1"><a href="#cb13-1" aria-hidden="true" tabindex="-1"></a>oracle<span class="op">.</span><span class="fu">driver</span><span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión del driver JDBC de Oracle.</p>
<p>Valor predeterminado: <code>23.26.3.0.0</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>ORACLE_HOME_DIR_LINUX</p>
<div class="sourceCode" id="cb14"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb14-1"><a href="#cb14-1" aria-hidden="true" tabindex="-1"></a>oracle<span class="op">.</span><span class="fu">home</span><span class="op">.</span><span class="fu">dir</span><span class="op">.</span><span class="fu">linux</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Ruta del directorio HOME de Oracle en
Linux.</p>
<p>Valor predeterminado:
<code>/opt/oracle/product/</code><!-- --><em><strong>versión</strong></em><!-- --><code>/dbhomeFree</code></p>
<p>donde <em><strong>versión</strong></em> es el valor de
VERSION_ORACLE</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>ORACLE_HOME_DIR_WINDOWS</p>
<div class="sourceCode" id="cb15"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb15-1"><a href="#cb15-1" aria-hidden="true" tabindex="-1"></a>oracle<span class="op">.</span><span class="fu">home</span><span class="op">.</span><span class="fu">dir</span><span class="op">.</span><span class="fu">windows</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Ruta del directorio HOME de Oracle en
Windows.</p>
<p>Valor predeterminado:
<code>%SystemDrive%\oracle\product\</code><!-- --><em><strong>versión</strong></em><!-- --><code>\ dbhomeFree</code></p>
<p>donde <em><strong>versión</strong></em> es el valor de
VERSION_ORACLE</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>ORACLE_SERVICE</p>
<div class="sourceCode" id="cb16"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb16-1"><a href="#cb16-1" aria-hidden="true" tabindex="-1"></a>oracle<span class="op">.</span><span class="fu">service</span></span></code></pre></div></td>
<td style="text-align: left;"><p>ID del Servicio de Oracle.</p>
<p>Valor predeterminado:</p>
<blockquote>
<p><code>FREEPDB1</code></p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"><p>PLATAFORMA_JAVA</p>
<div class="sourceCode" id="cb17"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb17-1"><a href="#cb17-1" aria-hidden="true" tabindex="-1"></a>java<span class="op">.</span><span class="fu">platform</span></span></code></pre></div></td>
<td style="text-align: left;">Valor: <code>jakarta </code>Inmutable a
partir de la versión 7 de <strong>jee2</strong></td>
</tr>
<tr>
<td style="text-align: left;"><p>POSTGRESQL_DRIVER_ARTIFACT_ID</p>
<div class="sourceCode" id="cb18"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb18-1"><a href="#cb18-1" aria-hidden="true" tabindex="-1"></a>postgresql<span class="op">.</span><span class="fu">driver</span><span class="op">.</span><span class="fu">artifact</span><span class="op">.</span><span class="fu">id</span></span></code></pre></div></td>
<td style="text-align: left;"><p>ID del artefacto Maven del driver JDBC
de PostgreSQL.</p>
<p>Valor predeterminado: <code>postgresql</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>POSTGRESQL_DRIVER_GROUP_ID</p>
<div class="sourceCode" id="cb19"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb19-1"><a href="#cb19-1" aria-hidden="true" tabindex="-1"></a>postgresql<span class="op">.</span><span class="fu">driver</span><span class="op">.</span><span class="fu">group</span><span class="op">.</span><span class="fu">id</span></span></code></pre></div></td>
<td style="text-align: left;"><p>ID del grupo Maven del driver JDBC de
PostgreSQL.</p>
<p>Valor predeterminado: <code>org.postgresql</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>POSTGRESQL_DRIVER_ID</p>
<div class="sourceCode" id="cb20"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb20-1"><a href="#cb20-1" aria-hidden="true" tabindex="-1"></a>postgresql<span class="op">.</span><span class="fu">driver</span><span class="op">.</span><span class="fu">id</span></span></code></pre></div></td>
<td style="text-align: left;"><p>ID del módulo WildFly del driver JDBC
de PostgreSQL.</p>
<p>Valor predeterminado: <code>pgjdbc4</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>POSTGRESQL_DRIVER_JAR</p>
<div class="sourceCode" id="cb21"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb21-1"><a href="#cb21-1" aria-hidden="true" tabindex="-1"></a>postgresql<span class="op">.</span><span class="fu">driver</span><span class="op">.</span><span class="fu">jar</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Archivo jar del driver JDBC de
PostgreSQL del subdirectorio <code>/lib/jdbc/postgresql</code> del
directorio third-party.</p>
<p>Valor predeterminado:
<code>postgresql</code>‑<em><strong>versión</strong></em><!-- --><code>.jar</code></p>
<p>donde <em><strong>versión</strong></em> es el valor de
POSTGRESQL_DRIVER_VERSION</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>POSTGRESQL_DRIVER_VERSION</p>
<div class="sourceCode" id="cb22"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb22-1"><a href="#cb22-1" aria-hidden="true" tabindex="-1"></a>postgresql<span class="op">.</span><span class="fu">driver</span><span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión del driver JDBC de
PostgreSQL.</p>
<p>Valor predeterminado: <code>42.7.13</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>POSTGRESQL_HOME_DIR_LINUX</p>
<div class="sourceCode" id="cb23"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb23-1"><a href="#cb23-1" aria-hidden="true" tabindex="-1"></a>postgresql<span class="op">.</span><span class="fu">home</span><span class="op">.</span><span class="fu">dir</span><span class="op">.</span><span class="fu">linux</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Ruta del directorio HOME de PostgreSQL
en Linux.</p>
<p>Valor predeterminado:
<code>/opt/PostgreSQL/</code><!-- --><em><strong>versión</strong></em></p>
<p>donde <em><strong>versión</strong></em> es el valor de
VERSION_POSTGRESQL</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>POSTGRESQL_HOME_DIR_WINDOWS</p>
<div class="sourceCode" id="cb24"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb24-1"><a href="#cb24-1" aria-hidden="true" tabindex="-1"></a>postgresql<span class="op">.</span><span class="fu">home</span><span class="op">.</span><span class="fu">dir</span><span class="op">.</span><span class="fu">windows</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Ruta del directorio HOME de PostgreSQL
en Windows.</p>
<p>Valor predeterminado:</p>
<p><code>%ProgramFiles%\PostgreSQL\</code><!-- --><em><strong>versión</strong></em></p>
<p>donde <em><strong>versión</strong></em> es el valor de
VERSION_POSTGRESQL</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>THIRD_PARTY_DIR_LINUX</p>
<div class="sourceCode" id="cb25"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb25-1"><a href="#cb25-1" aria-hidden="true" tabindex="-1"></a>third<span class="op">.</span><span class="fu">party</span><span class="op">.</span><span class="fu">dir</span><span class="op">.</span><span class="fu">linux</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Ruta del directorio third-party en
Linux.</p>
<p>Valor predeterminado:<u><br />
</u><code>/opt/third-party‑</code><!-- --><em><strong>versión</strong></em></p>
<p>donde <em><strong>versión</strong></em> es el valor de
VERSION_THIRD_PARTY_DIR</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>THIRD_PARTY_DIR_WINDOWS</p>
<div class="sourceCode" id="cb26"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb26-1"><a href="#cb26-1" aria-hidden="true" tabindex="-1"></a>third<span class="op">.</span><span class="fu">party</span><span class="op">.</span><span class="fu">dir</span><span class="op">.</span><span class="fu">windows</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Ruta del directorio third-party en
Windows.</p>
<p>Valor predeterminado:</p>
<p><code>%SystemDrive%\third-party‑</code><!-- --><em><strong>versión</strong></em></p>
<p>donde <em><strong>versión</strong></em> es el valor de
VERSION_THIRD_PARTY_DIR</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>THIRD_PARTY_DIR_ZIP_URL</p>
<div class="sourceCode" id="cb27"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb27-1"><a href="#cb27-1" aria-hidden="true" tabindex="-1"></a>third<span class="op">.</span><span class="fu">party</span><span class="op">.</span><span class="fu">dir</span><span class="op">.</span><span class="fu">zip</span><span class="op">.</span><span class="fu">url</span></span></code></pre></div></td>
<td style="text-align: left;"><p>URL del zip del directorio
third-party</p>
<p>Valor predeterminado:</p>
<p>https://drive.google.com/file/...</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>WILDFLY_HOME_DIR_LINUX</p>
<div class="sourceCode" id="cb28"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb28-1"><a href="#cb28-1" aria-hidden="true" tabindex="-1"></a>jboss<span class="op">.</span><span class="fu">home</span><span class="op">.</span><span class="fu">dir</span><span class="op">.</span><span class="fu">linux</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Ruta del directorio HOME de WildFly en
Linux.</p>
<p>Valor predeterminado:
<code>/opt/wildfly‑</code><!-- --><em><strong>versión</strong></em></p>
<p>donde <em><strong>versión</strong></em> es el valor de
VERSION_WILDFLY</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>WILDFLY_HOME_DIR_WINDOWS</p>
<div class="sourceCode" id="cb29"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb29-1"><a href="#cb29-1" aria-hidden="true" tabindex="-1"></a>jboss<span class="op">.</span><span class="fu">home</span><span class="op">.</span><span class="fu">dir</span><span class="op">.</span><span class="fu">windows</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Ruta del directorio HOME de WildFly en
Windows.</p>
<p>Valor predeterminado:</p>
<p><code>%SystemDrive%\wildfly‑</code><!-- --><em><strong>versión</strong></em></p>
<p>donde <em><strong>versión</strong></em> es el valor de
VERSION_WILDFLY</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_ECLIPSELINK</p>
<div class="sourceCode" id="cb30"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb30-1"><a href="#cb30-1" aria-hidden="true" tabindex="-1"></a>eclipselink<span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de EclipseLink.</p>
<p>Valor predeterminado: <code>5.0.1</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_GLASSFISH</p>
<div class="sourceCode" id="cb31"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb31-1"><a href="#cb31-1" aria-hidden="true" tabindex="-1"></a>glassfish<span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de GlassFish.</p>
<p>Valor predeterminado: <code>8</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_JAKARTA</p>
<div class="sourceCode" id="cb32"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb32-1"><a href="#cb32-1" aria-hidden="true" tabindex="-1"></a>jakarta<span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de Jakarta EE.</p>
<p>Valor predeterminado: <code>11</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_JASPERREPORTS</p>
<div class="sourceCode" id="cb33"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb33-1"><a href="#cb33-1" aria-hidden="true" tabindex="-1"></a>jasperreports<span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de JasperReports.</p>
<p>Valor predeterminado: <code>6.21.5</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_JAVA</p>
<div class="sourceCode" id="cb34"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb34-1"><a href="#cb34-1" aria-hidden="true" tabindex="-1"></a>java<span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de Java.</p>
<p>Valor predeterminado: <code>25</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_ORACLE</p>
<div class="sourceCode" id="cb35"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb35-1"><a href="#cb35-1" aria-hidden="true" tabindex="-1"></a>oracle<span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de Oracle.</p>
<p>Valor predeterminado: <code>26ai</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_POSTGRESQL</p>
<div class="sourceCode" id="cb36"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb36-1"><a href="#cb36-1" aria-hidden="true" tabindex="-1"></a>postgresql<span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de PostgreSQL.</p>
<p>Valor predeterminado: <code>18</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_PRIMEFACES</p>
<div class="sourceCode" id="cb37"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb37-1"><a href="#cb37-1" aria-hidden="true" tabindex="-1"></a>primefaces<span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de PrimeFaces.</p>
<p>Valor predeterminado: <code>15.0.20</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><div class="sourceCode" id="cb38"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb38-1"><a href="#cb38-1" aria-hidden="true" tabindex="-1"></a>VERSION_GOOGLE_CLOUD</span>
<span id="cb38-2"><a href="#cb38-2" aria-hidden="true" tabindex="-1"></a>google<span class="op">.</span><span class="fu">cloud</span><span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;">Versión de la librería de Google
Cloud<br />
Valor predeterminado: <code>26.87.0</code></td>
</tr>
<tr>
<td style="text-align: left;"><div class="sourceCode" id="cb39"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb39-1"><a href="#cb39-1" aria-hidden="true" tabindex="-1"></a>VERSION_GOOGLE_GSON</span>
<span id="cb39-2"><a href="#cb39-2" aria-hidden="true" tabindex="-1"></a>google<span class="op">.</span><span class="fu">gson</span><span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;">Versión de la librería GSON de
Google<br />
Valor predeterminado: <code>2.13.2</code></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_THIRD_PARTY_DIR</p>
<div class="sourceCode" id="cb40"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb40-1"><a href="#cb40-1" aria-hidden="true" tabindex="-1"></a>third<span class="op">.</span><span class="fu">party</span><span class="op">.</span><span class="fu">dir</span><span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión del directorio third-party.</p>
<p>Valor predeterminado: <code>7.0</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_WILDFLY</p>
<div class="sourceCode" id="cb41"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb41-1"><a href="#cb41-1" aria-hidden="true" tabindex="-1"></a>jboss<span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de WildFly.</p>
<p>Valor predeterminado: <code>41.0.0.Final</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_APACHE_COMMONS_CODEC</p>
<div class="sourceCode" id="cb42"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb42-1"><a href="#cb42-1" aria-hidden="true" tabindex="-1"></a>apache<span class="op">.</span><span class="fu">commons</span><span class="op">.</span><span class="fu">codec</span><span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de Apache Commons Codec.</p>
<p>Valor predeterminado: <code>1.19.0</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_APACHE_PDFBOX</p>
<div class="sourceCode" id="cb43"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb43-1"><a href="#cb43-1" aria-hidden="true" tabindex="-1"></a>apache<span class="op">.</span><span class="fu">pdfbox</span><span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de Apache PDFBox.</p>
<p>Valor predeterminado: <code>3.0.8</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_APACHE_TIKA</p>
<div class="sourceCode" id="cb44"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb44-1"><a href="#cb44-1" aria-hidden="true" tabindex="-1"></a>apache<span class="op">.</span><span class="fu">tika</span><span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de Apache Tika.</p>
<p>Valor predeterminado: <code>4.0.0</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_APACHE_VELOCITY</p>
<div class="sourceCode" id="cb45"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb45-1"><a href="#cb45-1" aria-hidden="true" tabindex="-1"></a>apache<span class="op">.</span><span class="fu">velocity</span><span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de Apache Velocity.</p>
<p>Valor predeterminado: <code>2.4.1</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_BARCODE4J</p>
<div class="sourceCode" id="cb46"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb46-1"><a href="#cb46-1" aria-hidden="true" tabindex="-1"></a>net<span class="op">.</span><span class="fu">sf</span><span class="op">.</span><span class="fu">barcode4j</span><span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de Barcode4J.</p>
<p>Valor predeterminado: <code>2.1</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_BATIK_BRIDGE</p>
<div class="sourceCode" id="cb47"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb47-1"><a href="#cb47-1" aria-hidden="true" tabindex="-1"></a>org<span class="op">.</span><span class="fu">apache</span><span class="op">.</span><span class="fu">xmlgraphics</span><span class="op">.</span><span class="fu">batik</span><span class="op">-</span>bridge<span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de Batik Bridge.</p>
<p>Valor predeterminado: <code>1.19</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_BOUNCYCASTLE_PKIX</p>
<div class="sourceCode" id="cb48"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb48-1"><a href="#cb48-1" aria-hidden="true" tabindex="-1"></a>bouncycastle<span class="op">.</span><span class="fu">pkix</span><span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de BouncyCastle PKIX.</p>
<p>Valor predeterminado: <code>1.85</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_BOUNCYCASTLE_PROV</p>
<div class="sourceCode" id="cb49"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb49-1"><a href="#cb49-1" aria-hidden="true" tabindex="-1"></a>bouncycastle<span class="op">.</span><span class="fu">prov</span><span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de BouncyCastle PROV.</p>
<p>Valor predeterminado: <code>1.85.2</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_CHARTJS_JAVA_MODEL</p>
<div class="sourceCode" id="cb50"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb50-1"><a href="#cb50-1" aria-hidden="true" tabindex="-1"></a>chartjs<span class="op">.</span><span class="fu">java</span><span class="op">.</span><span class="fu">model</span><span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de ChartJS Java Model.</p>
<p>Valor predeterminado: <code>3.0.2</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_CRYPTACULAR</p>
<div class="sourceCode" id="cb51"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb51-1"><a href="#cb51-1" aria-hidden="true" tabindex="-1"></a>cryptacular<span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de Cryptacular.</p>
<p>Valor predeterminado: <code>1.3.0</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_GOOGLE_AUTHENTICATOR</p>
<div class="sourceCode" id="cb52"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb52-1"><a href="#cb52-1" aria-hidden="true" tabindex="-1"></a>warrenstrange<span class="op">.</span><span class="fu">googleauth</span><span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de Google Authenticator.</p>
<p>Valor predeterminado: <code>1.5.0</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_GOOGLE_GUAVA</p>
<div class="sourceCode" id="cb53"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb53-1"><a href="#cb53-1" aria-hidden="true" tabindex="-1"></a>google<span class="op">.</span><span class="fu">guava</span><span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de Google Guava.</p>
<p>Valor predeterminado: <code>33.5.0-jre</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_GOOGLE_ZXING</p>
<div class="sourceCode" id="cb54"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb54-1"><a href="#cb54-1" aria-hidden="true" tabindex="-1"></a>com<span class="op">.</span><span class="fu">google</span><span class="op">.</span><span class="fu">zxing</span><span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de Google ZXing.</p>
<p>Valor predeterminado: <code>3.5.4</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_JACKSON_BOM</p>
<div class="sourceCode" id="cb55"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb55-1"><a href="#cb55-1" aria-hidden="true" tabindex="-1"></a>jackson<span class="op">.</span><span class="fu">bom</span><span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de Jackson BOM.</p>
<p>Valor predeterminado: <code>2.22.2</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_JSQLPARSER</p>
<div class="sourceCode" id="cb56"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb56-1"><a href="#cb56-1" aria-hidden="true" tabindex="-1"></a>jsqlparser<span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de JSQLParser.</p>
<p>Valor predeterminado: <code>5.3</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_LOG4J</p>
<div class="sourceCode" id="cb57"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb57-1"><a href="#cb57-1" aria-hidden="true" tabindex="-1"></a>log4j<span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de Log4J.</p>
<p>Valor predeterminado: <code>2.26.1</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>COMPATIBILIDAD_LOG4J1</p>
<div class="sourceCode" id="cb58"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb58-1"><a href="#cb58-1" aria-hidden="true" tabindex="-1"></a>log4j1<span class="op">.</span><span class="fu">compatibility</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Compatibilidad con Log4J 1.</p>
<p>Valor predeterminado: <code>log4j-1.2-api</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_PASSAY</p>
<div class="sourceCode" id="cb59"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb59-1"><a href="#cb59-1" aria-hidden="true" tabindex="-1"></a>passay<span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de Passay.</p>
<p>Valor predeterminado: <code>2.0.0</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_PLANTUML</p>
<div class="sourceCode" id="cb60"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb60-1"><a href="#cb60-1" aria-hidden="true" tabindex="-1"></a>plantuml<span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de PlantUML.</p>
<p>Valor predeterminado: <code>1.2026.8</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_TWILIO</p>
<div class="sourceCode" id="cb61"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb61-1"><a href="#cb61-1" aria-hidden="true" tabindex="-1"></a>twilio<span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de Twilio.</p>
<p>Valor predeterminado: <code>13.0.0</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>VERSION_WEBAUTHN4J</p>
<div class="sourceCode" id="cb62"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb62-1"><a href="#cb62-1" aria-hidden="true" tabindex="-1"></a>webauthn4j<span class="op">.</span><span class="fu">version</span></span></code></pre></div></td>
<td style="text-align: left;"><p>Versión de WebAuthn4J.</p>
<p>Valor predeterminado: <code>0.31.9.RELEASE</code></p></td>
</tr>
</tbody>
</table>

###### *Rutas de archivos o directorios*

Las variables de ambiente que especifican una ruta de archivo o
directorio pueden utilizar las variables predefinidas por el sistema
operativo. En ambientes Linux también pueden utilizar la variable
`SystemDriveDir`, cuyo valor varía dependiendo del ambiente, como se
muestra en la siguiente tabla:

| **Ambiente** | **Valor** |
|----|----|
| [Cygwin](https://www.cygwin.com/) | `/cygdrive/c` |
| Linux ejecutando en [Subsistema de Windows para Linux](https://docs.microsoft.com/es-es/windows/wsl/about) | `/mnt/c` |
| Otros ambientes | `/opt` |

#### Método setAlertLoggingLevel

El método **setAlertLoggingLevel** del meta‑proyecto se utiliza para
establecer el nivel de severidad de los mensajes de alerta que se emiten
al generar la aplicación. El valor predeterminado de esta propiedad es
OFF (no emitir mensajes de alerta).

El método **setAlertLoggingLevel** es un método estático que debe
ejecutarse en el método **setStaticAttributes** del proyecto maestro;
tiene una sola firma, la cual se describe a continuación.

setAlertLoggingLevel(LoggingLevel level)

Establece el nivel de severidad de los mensajes de alerta. Su único
parámetro es:

- **level** {TRACE, DEBUG, INFO, WARN}: elemento de la enumeración
  **LoggingLevel** que determina el nivel de severidad de los mensajes
  de alerta que se emiten al generar la aplicación. Especifique TRACE,
  DEBUG, INFO o WARN para emitir los mensajes con uno de esos niveles.

#### Método setAlias

El método **setAlias** del meta‑proyecto se utiliza para establecer el
alias (código alterno) del proyecto. El alias solo puede contener letras
minúsculas y números, debe comenzar por una letra, y no puede ser
**jee2ap101**, **meta** o workspace. Se recomienda utilizar un alias que
tenga el nombre de su proyecto como prefijo.

Si utiliza el generador **jee2**, el alias del proyecto maestro es el
nombre del directorio raíz de los archivos generados; por lo tanto, se
debe establecer un alias diferente antes de cada ejecución del método
generate (Vea [Definición de proyectos
maestros](#definición-de-proyectos-maestros) en este mismo documento).

El método **setAlias** debe ejecutarse antes de cada ejecución del
método generate y tiene una sola firma, la cual se describe a
continuación.

setAlias(String alias)

Establece el alias del proyecto. Su único parámetro es:

- **alias**: código alterno del proyecto.

Alternativamente, el alias del proyecto maestro se puede especificar
mediante el elemento **alias** de la anotación
[MasterProject](#anotación-masterproject).

#### Método setAnomalousAccessMonitoringEnabled

El método **setAnomalousAccessMonitoringEnabled** del meta‑proyecto se
utiliza para especificar si el proyecto generado tiene habilitado, o no,
el monitoreo de accesos anómalos.

El método **setAnomalousAccessMonitoringEnabled** debe ejecutarse en el
método **configureGenerator** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setAnomalousAccessMonitoringEnabled(boolean enabled)

Especifica si el proyecto generado tiene habilitado, o no, el monitoreo
de accesos anómalos. Su único parámetro es:

- **enabled**: `true`, si el proyecto generado tiene habilitado, o no,
  el monitoreo de accesos anómalos; de lo contrario `false`.

#### Método setApplicationOrigin

El método **setApplicationOrigin** del meta-proyecto se utiliza para
establecer el origen de la aplicación empresarial que contiene las
vistas (páginas) de un conjunto de entidades.

Este atributo solo tiene efecto si el proyecto generado puede utilizar
vistas (páginas) de otros proyectos. Utilice el método
[setMultiApplication](#método-setmultiapplication) del proyecto maestro
para permitir el uso de vistas de otros proyectos.

El método **setApplicationOrigin** debe ejecutarse en el método
**configureGenerator** del meta-proyecto y tiene varias firmas, las
cuales se describen a continuación.

setApplicationOrigin(String origin, Class\<? extends Entity\>...
entityClasses)

Sus parámetros son:

- **origin**: origen de las vistas de las entidades del conjunto
  definido por el siguiente parámetro; consta del protocolo, el nombre o
  dirección IP del servidor y el número de puerto.

> Por ejemplo, **http://86.48.31.84:8080**.

- **entityClasses**: una o más clases de entidades cuyo origen se va a
  establecer.

setApplicationOrigin(String origin, Class\<? extends Project\>
moduleClass)

Sus parámetros son:

- **origin**: origen de las vistas de las entidades del conjunto
  definido por el siguiente parámetro; consta del protocolo, el nombre o
  dirección IP del servidor y el número de puerto.

> Por ejemplo, **http://86.48.31.84:8080**.

- **moduleClass**: clase del módulo que contiene las entidades cuyo
  origen se va a establecer.

#### Método setApplicationContextRoot

El método **setApplicationContextRoot** del meta-proyecto se utiliza
para establecer la raíz de contexto del módulo Web de la aplicación
empresarial que contiene las vistas (páginas) de un conjunto de
entidades.

Este atributo solo tiene efecto si el proyecto generado puede utilizar
vistas (páginas) de otros proyectos. Utilice el método
[setMultiApplication](#método-setmultiapplication) del proyecto maestro
para permitir el uso de vistas de otros proyectos.

El método **setApplicationContextRoot** debe ejecutarse en el método
**configureGenerator** del meta-proyecto y tiene varias firmas, las
cuales se describen a continuación.

setApplicationContextRoot(String contextRoot, Class\<? extends
Entity\>... entityClasses)

Sus parámetros son:

- **contextRoot**: raíz de contexto del módulo Web de la aplicación que
  contiene las vistas de las entidades del conjunto definido por el
  siguiente parámetro.

> Por ejemplo, **showcase102-web**.

- **entityClasses**: una o más clases de entidades cuya raíz de contexto
  se va a establecer.

setApplicationContextRoot(String contextRoot, Class\<? extends Project\>
moduleClass)

Sus parámetros son:

- **contextRoot**: raíz de contexto del módulo Web de la aplicación que
  contiene las vistas de las entidades del conjunto definido por el
  siguiente parámetro.

> Por ejemplo, **showcase102-web**.

- **moduleClass**: clase del módulo que contiene las entidades cuya raíz
  de contexto se va a establecer.

#### Método setApplicationConsolePath

El método **setApplicationConsolePath** del meta-proyecto se utiliza
para establecer la parte intermedia del path de las vistas (páginas) de
procesamiento de un conjunto de entidades.

El método **setApplicationConsolePath** debe ejecutarse en el método
**configureGenerator** del meta-proyecto y tiene varias firmas, las
cuales se describen a continuación.

setApplicationConsolePath(String consolePath, Class\<? extends
Entity\>... entityClasses)

Sus parámetros son:

- **consolePath**: parte intermedia del path de las vistas (páginas) de
  procesamiento de las entidades del conjunto definido por el siguiente
  parámetro.

> Por ejemplo, **faces/views/base/crop/procesamiento**.

- **entityClasses**: una o más clases de entidades cuya parte intermedia
  del path se va a establecer.

setApplicationConsolePath(String consolePath, Class\<? extends Project\>
moduleClass)

Sus parámetros son:

- **consolePath**: parte intermedia del path de las vistas (páginas) de
  procesamiento de las entidades del conjunto definido por el siguiente
  parámetro.

> Por ejemplo, **faces/views/base/crop/procesamiento**.

- **moduleClass**: clase del módulo que contiene las entidades cuya
  parte intermedia del path se va a establecer.

#### Método setApplicationReadingPath

El método **setApplicationReadingPath** del meta-proyecto se utiliza
para establecer la parte intermedia del path de las vistas (páginas) de
consulta de un conjunto de entidades.

El método **setApplicationReadingPath** debe ejecutarse en el método
**configureGenerator** del meta-proyecto y tiene varias firmas, las
cuales se describen a continuación.

setApplicationReadingPath(String readingPath, Class\<? extends
Entity\>... entityClasses)

Sus parámetros son:

- **readingPath**: parte intermedia del path de las vistas (páginas) de
  consulta de las entidades del conjunto definido por el siguiente
  parámetro.

> Por ejemplo, **faces/views/base/crop/consulta**.

- **entityClasses**: una o más clases de entidades cuya parte intermedia
  del path se va a establecer.

setApplicationReadingPath(String readingPath, Class\<? extends Project\>
moduleClass)

Sus parámetros son:

- **readingPath**: parte intermedia del path de las vistas (páginas) de
  consulta de las entidades del conjunto definido por el siguiente
  parámetro.

> Por ejemplo, **faces/views/base/crop/consulta**.

- **moduleClass**: clase del módulo que contiene las entidades cuya
  parte intermedia del path se va a establecer.

#### Método setApplicationWritingPath

El método **setApplicationWritingPath** del meta-proyecto se utiliza
para establecer la parte intermedia del path de las vistas (páginas) de
registro de un conjunto de entidades.

El método **setApplicationWritingPath** debe ejecutarse en el método
**configureGenerator** del meta-proyecto y tiene varias firmas, las
cuales se describen a continuación.

setApplicationWritingPath(String writingPath, Class\<? extends
Entity\>... entityClasses)

Sus parámetros son:

- **writingPath**: parte intermedia del path de las vistas (páginas) de
  registro de las entidades del conjunto definido por el siguiente
  parámetro.

> Por ejemplo, **faces/views/base/crop/registro**.

- **entityClasses**: una o más clases de entidades cuya parte intermedia
  del path se va a establecer.

setApplicationWritingPath(String writingPath, Class\<? extends Project\>
moduleClass)

Sus parámetros son:

- **writingPath**: parte intermedia del path de las vistas (páginas) de
  registro de las entidades del conjunto definido por el siguiente
  parámetro.

> Por ejemplo, **faces/views/base/crop/registro**.

- **moduleClass**: clase del módulo que contiene las entidades cuya
  parte intermedia del path se va a establecer.

#### Método setBplCodeGenEnabled

El método **setBplCodeGenEnabled** del meta-proyecto se utiliza para
especificar si se debe, o no, generar código BPL (Business Process
Logic) para un conjunto de entidades.

El método **setBplCodeGenEnabled** debe ejecutarse en el método
**configureGenerator** del meta-proyecto y tiene varias firmas, las
cuales se describen a continuación.

setBplCodeGenEnabled(boolean enabled, Class\<? extends Entity\>...
entityClasses)

Sus parámetros son:

- **enabled**: `true` o `false` para generar, o no, código BPL para las
  entidades del conjunto definido por el parámetro **entityClasses**.

- **entityClasses**: una o más clases de entidades cuya generación de
  código BPL se va a establecer.

setBplCodeGenEnabled(boolean enabled, boolean updateOnlyEntities,\
Class\<? extends Entity\>... entityClasses)

Sus parámetros son:

- **enabled**: `true` o `false` para generar, o no, código BPL para las
  entidades del conjunto definido por el parámetro **entityClasses**.

- **updateOnlyEntities**: `true` para actualizar solo las entidades; o
  `false`, para actualizar el atributo de las entidades y sus
  operaciones.

- **entityClasses**: una o más clases de entidades cuya generación de
  código BPL se va a establecer.

setBplCodeGenEnabled(boolean enabled, Class\<? extends Project\>
moduleClass)

Sus parámetros son:

- **enabled**: `true` o `false` para generar, o no, código BPL para las
  entidades del conjunto definido por el parámetro **moduleClass**.

- **moduleClass**: clase del módulo que contiene las entidades cuya
  generación de código BPL se va a establecer.

setBplCodeGenEnabled(boolean enabled, boolean updateOnlyEntities,\
Class\<? extends Project\> moduleClass)

Sus parámetros son:

- **enabled**: `true` o `false` para generar, o no, código BPL para las
  entidades del conjunto definido por el parámetro **moduleClass**.

- **updateOnlyEntities**: `true` para actualizar solo las entidades; o
  `false`, para actualizar el atributo de las entidades y sus
  operaciones.

- **moduleClass**: clase del módulo que contiene las entidades cuya
  generación de código BPL se va a establecer.

#### Método setBwsCodeGenEnabled

El método **setBwsCodeGenEnabled** del meta-proyecto se utiliza para
especificar si se debe, o no, generar código BWS (Business Web Service)
para un conjunto de entidades.

El método **setBwsCodeGenEnabled** debe ejecutarse en el método
**configureGenerator** del meta-proyecto y tiene varias firmas, las
cuales se describen a continuación.

setBwsCodeGenEnabled(boolean enabled, Class\<? extends Entity\>...
entityClasses)

Sus parámetros son:

- **enabled**: `true` o `false` para generar, o no, código BWS para las
  entidades del conjunto definido por el parámetro **entityClasses**.

- **entityClasses**: una o más clases de entidades cuya generación de
  código BWS se va a establecer.

setBwsCodeGenEnabled(boolean enabled, Class\<? extends Project\>
moduleClass)

Sus parámetros son:

- **enabled**: `true` o `false` para generar, o no, código BWS para las
  entidades del conjunto definido por el parámetro **moduleClass**.

- **moduleClass**: clase del módulo que contiene las entidades cuya
  generación de código BWS se va a establecer.

#### Método setDafCodeGenEnabled

El método **setDafCodeGenEnabled** del meta-proyecto se utiliza para
especificar si se debe, o no, generar una fachada de acceso a datos
(código DAF, por las siglas en inglés de Data Access Façade) para un
conjunto de entidades.

El método **setDafCodeGenEnabled** debe ejecutarse en el método
**configureGenerator** del meta-proyecto y tiene varias firmas, las
cuales se describen a continuación.

setDafCodeGenEnabled(boolean enabled, Class\<? extends Entity\>...
entityClasses)

Sus parámetros son:

- **enabled**: `true` o `false` para generar, o no, código DAF para las
  entidades del conjunto definido por el parámetro **entityClasses**.

- **entityClasses**: una o más clases de entidades cuya generación de
  código DAF se va a establecer.

setDafCodeGenEnabled(boolean enabled, Class\<? extends Project\>
moduleClass)

Sus parámetros son:

- **enabled**: `true` o `false` para generar, o no, código DAF para las
  entidades del conjunto definido por el parámetro **moduleClass**.

- **moduleClass**: clase del módulo que contiene las entidades cuya
  generación de código DAF se va a establecer.

#### Método setFwsCodeGenEnabled

El método **setFwsCodeGenEnabled** del meta-proyecto se utiliza para
especificar si se debe, o no, generar código FWS (Façade Web Service)
para un conjunto de entidades.

El método **setFwsCodeGenEnabled** debe ejecutarse en el método
**configureGenerator** del meta-proyecto y tiene varias firmas, las
cuales se describen a continuación.

setFwsCodeGenEnabled(boolean enabled, Class\<? extends Entity\>...
entityClasses)

Sus parámetros son:

- **enabled**: `true` o `false` para generar, o no, código FWS para las
  entidades del conjunto definido por el parámetro **entityClasses**.

- **entityClasses**: una o más clases de entidades cuya generación de
  código FWS se va a establecer.

setFwsCodeGenEnabled(boolean enabled, Class\<? extends Project\>
moduleClass)

Sus parámetros son:

- **enabled**: `true` o `false` para generar, o no, código FWS para las
  entidades del conjunto definido por el parámetro **moduleClass**.

- **moduleClass**: clase del módulo que contiene las entidades cuya
  generación de código FWS se va a establecer.

#### Método setForeignEntityClass

El método **setForeignEntityClass** del meta-proyecto se utiliza para
especificar un conjunto de entidades que se debe agregar, o no, al
conjunto de entidades foráneas de la aplicación. Las entidades foráneas
son entidades cuyas correspondientes tablas no están definidas en la
base de datos de la aplicación, sino en otra que típicamente reside en
un servidor diferente.

El método **setForeignEntityClass** debe ejecutarse en el método
**configureAnalyzer** del meta-proyecto y tiene varias firmas, las
cuales se describen a continuación.

setForeignEntityClass(Boolean foreignEntityClass, Class\<? extends
Entity\>... entityClasses)

Sus parámetros son:

- **foreignEntityClass**: `true` o `false` para agregar o no las
  entidades, respectivamente; `null`, para agregar las entidades solo si
  pertenecen a un módulo de entidades foráneas (vea el elemento foreign
  de la [Anotación ProjectModule](#anotación-projectmodule)).

- **entityClasses**: una o más clases de entidades que se van a agregar,
  o no, al conjunto de entidades foráneas de la aplicación.

setForeignEntityClass(Boolean foreignEntityClass, Class\<? extends
Project\> moduleClass)

Sus parámetros son:

- **foreignEntityClass**: `true` o `false` para agregar o no las
  entidades, respectivamente; `null`, para agregar las entidades solo si
  pertenecen a un módulo de entidades foráneas (vea el elemento foreign
  de la [Anotación ProjectModule](#anotación-projectmodule)).

- **moduleClass**: clase del módulo que contiene las entidades que se
  van a agregar, o no, al conjunto de entidades foráneas de la
  aplicación.

#### Método setPrivateEntityClass

El método **setPrivateEntityClass** del meta-proyecto se utiliza para
especificar un conjunto de entidades que se debe agregar, o no, al
conjunto de entidades privadas de la aplicación. Las entidades privadas
son entidades para las que no se deben generar vistas.

El método **setPrivateEntityClass** debe ejecutarse en el método
**configureAnalyzer** del meta-proyecto y tiene varias firmas, las
cuales se describen a continuación.

setPrivateEntityClass(Boolean privateEntityClass, Class\<? extends
Entity\>... entityClasses)

Sus parámetros son:

- **privateEntityClass**: `true` o `false` para agregar o no las
  entidades, respectivamente; `null`, para agregar las entidades solo si
  pertenecen a un módulo de entidades privadas (vea el elemento private
  de la [Anotación ProjectModule](#anotación-projectmodule)).

- **entityClasses**: una o más clases de entidades que se van a agregar,
  o no, al conjunto de entidades privadas de la aplicación.

setPrivateEntityClass(Boolean privateEntityClass, Class\<? extends
Project\> moduleClass)

Sus parámetros son:

- **privateEntityClass**: `true` o `false` para agregar o no las
  entidades, respectivamente; `null`, para agregar las entidades solo si
  pertenecen a un módulo de entidades privadas (vea el elemento private
  de la [Anotación ProjectModule](#anotación-projectmodule)).

- **moduleClass**: clase del módulo que contiene las entidades que se
  van a agregar, o no, al conjunto de entidades privadas de la
  aplicación.

#### Método setDisablePrivateAndOtherContextEntitiesBplCodeGen

El método **setDisablePrivateAndOtherContextEntitiesBplCodeGen** del
meta-proyecto se utiliza para inhabilitar la generación de código BPL
(Business Process Logic) de entidades privadas y de entidades cuyas
vistas (páginas) se encuentran en el módulo Web de la aplicación
empresarial de otro proyecto.

El método **setDisablePrivateAndOtherContextEntitiesBplCodeGen** debe
ejecutarse en el método **configureGenerator** del meta-proyecto y tiene
una sola firma, la cual se describe a continuación.

setDisablePrivateAndOtherContextEntitiesBplCodeGen(boolean disable)

Su único parámetro es:

- **disable**: `true` o `false` para inhabilitar, o no, la generación de
  código BPL.

#### Método setDisablePrivateAndOtherContextEntitiesBwsCodeGen

El método **setDisablePrivateAndOtherContextEntitiesBwsCodeGen** del
meta-proyecto se utiliza para inhabilitar la generación de código BWS
(Business Web Service) de entidades privadas y de entidades cuyas vistas
(páginas) se encuentran en el módulo Web de la aplicación empresarial de
otro proyecto.

El método **setDisablePrivateAndOtherContextEntitiesBwsCodeGen** debe
ejecutarse en el método **configureGenerator** del meta-proyecto y tiene
una sola firma, la cual se describe a continuación.

setDisablePrivateAndOtherContextEntitiesBwsCodeGen(boolean disable)

Su único parámetro es:

- **disable**: `true` o `false` para inhabilitar, o no, la generación de
  código BWS.

#### Método setDisablePrivateAndOtherContextEntitiesDafCodeGen

El método **setDisablePrivateAndOtherContextEntitiesDafCodeGen** del
meta-proyecto se utiliza para inhabilitar la generación de fachadas de
acceso a datos (código DAF, por las siglas en inglés de Data Access
Façade) de entidades privadas y de entidades cuyas vistas (páginas) se
encuentran en el módulo Web de la aplicación empresarial de otro
proyecto.

El método **setDisablePrivateAndOtherContextEntitiesDafCodeGen** debe
ejecutarse en el método **configureGenerator** del meta-proyecto y tiene
una sola firma, la cual se describe a continuación.

setDisablePrivateAndOtherContextEntitiesDafCodeGen(boolean disable)

Su único parámetro es:

- **disable**: `true` o `false` para inhabilitar, o no, la generación de
  código DAF.

#### Método setDisablePrivateAndOtherContextEntitiesFwsCodeGen

El método **setDisablePrivateAndOtherContextEntitiesFwsCodeGen** del
meta-proyecto se utiliza para inhabilitar la generación de código FWS
(Façade Web Service) de entidades privadas y de entidades cuyas vistas
(páginas) se encuentran en el módulo Web de la aplicación empresarial de
otro proyecto.

El método **setDisablePrivateAndOtherContextEntitiesFwsCodeGen** debe
ejecutarse en el método **configureGenerator** del meta-proyecto y tiene
una sola firma, la cual se describe a continuación.

setDisablePrivateAndOtherContextEntitiesFwsCodeGen(boolean disable)

Su único parámetro es:

- **disable**: `true` o `false` para inhabilitar, o no, la generación de
  código FWS.

#### Método setAuthenticatedUserAutomaticRegistrationEnabled

El método **setAuthenticatedUserAutomaticRegistrationEnabled** del
meta‑proyecto se utiliza para especificar si el proyecto generado debe
registrar automáticamente, o no, los usuarios que se conectan y no están
registrados en la base de datos. Un usuario se puede conectar sin estar
registrado en la base de datos si el tipo de dominio de seguridad del
proyecto no es JDBC.

Si utiliza el generador **jee2**, el valor establecido con este método
se usa para dar valor a la variable de ambiente
RBAC_USER_AUTO_INSERT_ENABLED, la cual a su vez se usa al configurar el
servidor de aplicaciones para dar valor a la propiedad de sistema
***alias***.rbac.user.auto.insert, donde ***alias*** corresponde al
alias del proyecto generado.

El método **setAuthenticatedUserAutomaticRegistrationEnabled** debe
ejecutarse en el método **configureGenerator** del proyecto maestro y
tiene una sola firma, la cual se describe a continuación.

setAuthenticatedUserAutomaticRegistrationEnabled(boolean enabled)

Especifica si el proyecto generado debe registrar automáticamente, o no,
los usuarios que se conectan y no están registrados en la base de datos.
Su único parámetro es:

- **enabled**: `true`, si el proyecto generado debe registrar
  automáticamente, o no, los usuarios que se conectan y no están
  registrados en la base de datos; de lo contrario `false`.

#### Método setAuthenticatedUserAutomaticSynchronizationEnabled

El método **setAuthenticatedUserAutomaticSynchronizationEnabled** del
meta‑proyecto se utiliza para especificar si el proyecto generado debe
sincronizar automáticamente, o no, los roles de los usuarios cuando se
conectan. La sincronización se realiza solo si el tipo de dominio de
seguridad del proyecto no es JDBC.

Si utiliza el generador **jee2**, el valor establecido con este método
se usa para dar valor a la variable de ambiente
RBAC_USER_AUTO_SYNC_ENABLED, la cual a su vez se usa al configurar el
servidor de aplicaciones para dar valor a la propiedad de sistema
***alias***.rbac.user.auto.sync, donde ***alias*** corresponde al alias
del proyecto generado.

El método **setAuthenticatedUserAutomaticSynchronizationEnabled** debe
ejecutarse en el método **configureGenerator** del proyecto maestro y
tiene una sola firma, la cual se describe a continuación.

setAuthenticatedUserAutomaticSynchronizationEnabled(boolean enabled)

Especifica si el proyecto generado debe sincronizar automáticamente, o
no, los roles de los usuarios cuando se conectan. Su único parámetro es:

- **enabled**: `true`, si el proyecto generado debe sincronizar
  automáticamente, o no, los roles de los usuarios cuando se conectan;
  de lo contrario `false`.

#### Método setBootstrappingFileName

El método **setBootstrappingFileName** del meta‑proyecto se utiliza para
establecer el nombre del archivo de configuración inicial del proyecto,
en caso de que se deba utilizar un archivo diferente al predeterminado
(**bootstrapping.properties**).

El método **setBootstrappingFileName** es un método estático que debe
ejecutarse en el método **setStaticAttributes** del proyecto maestro;
tiene una sola firma, la cual se describe a continuación.

setBootstrappingFileName(String name)

Establece el nombre del archivo de configuración inicial del proyecto.
Su único parámetro es:

- **name**: nombre del archivo, sin la ruta; el archivo debe estar
  almacenado en el subdirectorio `src/main/resources`, donde mismo se
  encuentra el archivo de configuración inicial predeterminado
  (**bootstrapping.properties**).

#### Método setBusinessOperationConfirmationRequired

El método **setBusinessOperationConfirmationRequired** del meta‑proyecto
se utiliza para establecer el valor predeterminado del elemento
confirmation de la anotación **OperationClass**.

El método **setBusinessOperationConfirmationRequired** debe ejecutarse
en el método **configureBuilder** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setBusinessOperationConfirmationRequired(Kleenean confirmation)

Establece el valor predeterminado del elemento confirmation de la
anotación **OperationClass**. Su único parámetro es:

- **confirmation**: TRUE para solicitar confirmación; FALSE para no
  solicitar confirmación.

#### Método setCSVSeparator

El método **setCSVSeparator** del meta‑proyecto se utiliza para
establecer el carácter para separar los campos en archivos CSV para un
Locale específico.

El método **setCSVSeparator** es un método estático que debe ejecutarse
en el método **setStaticAttributes** del proyecto maestro; tiene una
sola firma, la cual se describe a continuación.

setCSVSeparator(Locale locale, char separator)

Establece el separador de campos para un Locale específico. Sus
parámetros son:

- **locale**: objeto Locale que representa una o región geográfica,
  política, cultural, etc.

- **separator**: separador de campos.

#### Método setCSVQuote

El método **setCSVQuote** del meta‑proyecto se utiliza para establecer
el carácter para delimitar los campos en archivos CSV para un Locale
específico.

El método **setCSVQuote** es un método estático que debe ejecutarse en
el método **setStaticAttributes** del proyecto maestro; tiene una sola
firma, la cual se describe a continuación.

setCSVQuote(Locale locale, char quote)

Establece el delimitador de campos para un Locale específico. Sus
parámetros son:

- **locale**: objeto Locale que representa una o región geográfica,
  política, cultural, etc.

- **quote**: delimitador de campos.

#### Método setCSVEscape

El método **setCSVEscape** del meta‑proyecto se utiliza para establecer
el carácter para incluir el delimitador en el valor de los campos en
archivos CSV para un Locale específico.

El método **setCSVEscape** es un método estático que debe ejecutarse en
el método **setStaticAttributes** del proyecto maestro; tiene una sola
firma, la cual se describe a continuación.

setCSVEscape(Locale locale, char escape)

Establece el escape del delimitador de campos para un Locale específico.
Sus parámetros son:

- **locale**: objeto Locale que representa una o región geográfica,
  política, cultural, etc.

- **escape**: escape del delimitador de campos.

#### Método setCSVLineEnd

El método **setCSVLineEnd** del meta‑proyecto se utiliza para establecer
el fin de línea en archivos CSV para un Locale específico.

El método **setCSVLineEnd** es un método estático que debe ejecutarse en
el método **setStaticAttributes** del proyecto maestro; tiene una sola
firma, la cual se describe a continuación.

setCSVLineEnd(Locale locale, String lineEnd)

Establece el fin de línea para un Locale específico. Sus parámetros son:

- **locale**: objeto Locale que representa una o región geográfica,
  política, cultural, etc.

- **lineEnd**: fin de línea.

#### Método setCSVNullValue

El método **setCSVNullValue** del meta‑proyecto se utiliza para
establecer el equivalente a valores nulos en archivos CSV para un Locale
específico.

El método **setCSVNullValue** es un método estático que debe ejecutarse
en el método **setStaticAttributes** del proyecto maestro; tiene una
sola firma, la cual se describe a continuación.

setCSVNullValue(Locale locale, String nullValue)

Establece el equivalente a valores nulos para un Locale específico. Sus
parámetros son:

- **locale**: objeto Locale que representa una o región geográfica,
  política, cultural, etc.

- **nullValue**: equivalente a valores nulos.

#### Método setDatabaseOperationConfirmationRequired

El método **setDatabaseOperationConfirmationRequired** del meta‑proyecto
se utiliza para establecer el valor predeterminado del elemento
confirmation de las anotaciones **EntityInsertOperation**,
**EntityUpdateOperation** y **EntityDeleteOperation**.

El método **setDatabaseOperationConfirmationRequired** debe ejecutarse
en el método **configureBuilder** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setDatabaseOperationConfirmationRequired(Kleenean confirmation)

Establece el valor predeterminado del elemento confirmation de las
anotaciones **EntityInsertOperation**, **EntityUpdateOperation** y
**EntityDeleteOperation**. Su único parámetro es:

- **confirmation**: TRUE para solicitar confirmación; FALSE para no
  solicitar confirmación; UNSPECIFIED para utilizar el valor
  predeterminado. El valor predeterminado es TRUE para la operación
  delete, y FALSE para las demás operaciones.

#### Método setDatabaseName

El método **setDatabaseName** del meta‑proyecto se utiliza para
establecer el nombre de la base de datos del proyecto, en caso de que se
deba utilizar un nombre diferente al predeterminado; el nombre
predeterminado es el alias del proyecto

El método **setDatabaseName** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setDatabaseName(String name)

Establece el nombre de la base de datos del proyecto. Su único parámetro
es:

- **name**: nombre de la base de datos.

#### Método setDatabaseFormerSchemaName

El método **setDatabaseFormerSchemaName** del meta‑proyecto se utiliza
para establecer el nombre del esquema previo de la base de datos del
proyecto, en caso de que se deba utilizar un nombre diferente al
predeterminado; el nombre predeterminado es former.

El método **setDatabaseFormerSchemaName** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setDatabaseFormerSchemaName(String name)

Establece el nombre del esquema previo de la base de datos del proyecto.
Su único parámetro es:

- **name**: nombre del esquema previo.

#### Método setDateFormat

El método **setDateFormat** del meta‑proyecto se utiliza para establecer
el formato de fecha para un Locale específico. El formato se especifica
mediante un patrón de fecha y hora. Para obtener información sobre
patrones de fecha y hora consulte la documentación de
[SimpleDateFormat](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html).

El método **setDateFormat** es un método estático que debe ejecutarse en
el método **setStaticAttributes** del proyecto maestro; tiene una sola
firma, la cual se describe a continuación.

setDateFormat(Locale locale, String format)

Establece el formato de fecha para un Locale específico. Sus parámetros
son:

- **locale**: objeto Locale que representa una o región geográfica,
  política, cultural, etc.

- **format**: patrón de fecha y hora.

#### Método setDecimalSeparator

El método **setDecimalSeparator** del meta‑proyecto se utiliza para
establecer el separador decimal para un Locale específico. El separador
decimal es un carácter usado para indicar la separación entre la parte
entera y la parte fraccional de un número decimal.

El método **setDecimalSeparator** es un método estático que debe
ejecutarse en el método **setStaticAttributes** del proyecto maestro;
tiene una sola firma, la cual se describe a continuación.

setDecimalSeparator(Locale locale, char separator)

Establece el separador decimal para un Locale específico. Sus parámetros
son:

- **locale**: objeto Locale que representa una o región geográfica,
  política, cultural, etc.

- **separator**: separador decimal.

#### Método setDefaultEntityTableViewResponsiveMode

El método **setDefaultEntityTableViewResponsiveMode** del meta‑proyecto
se utiliza para establecer el valor predeterminado del elemento
**responsiveMode** de la anotación
[EntityTableView](meta-programacion-entidades-parte-1#anotación-entitytableview) de las meta‑entidades. A
partir de la versión 6.3 su valor inicial es AUTO.

El método **setDefaultEntityTableViewResponsiveMode** es un método
estático que debe ejecutarse en el método **setStaticAttributes** del
proyecto maestro; tiene dos firmas, las cuales se describen a
continuación.

setDefaultEntityTableViewResponsiveMode(TableResponsiveMode mode)

Establece el valor predeterminado del atributo **responsiveMode** de las
meta‑entidades. Este valor reemplaza el especificado en las
meta-entidades solo cuando ese valor sea UNSPECIFIED. Su único parámetro
es:

- **mode**: valor predeterminado del atributo **responsiveMode** de las
  meta‑entidades. Su valor es uno de los elementos de la enumeración
  **TableResponsiveMode**. Seleccione AUTO o PRIORITY para mostrar las
  columnas de la tabla dependiendo de su prioridad, según el tamaño de
  la pantalla; la diferencia entre estas opciones es que, especificando
  AUTO, la prioridad de las columnas se determina de manera automática.
  Seleccione REFLOW para mostrar todas las columnas, apiladas o no,
  según el tamaño de la pantalla. Seleccione NONE o UNSPECIFIED para que
  las tablas no sean responsive.

setDefaultEntityTableViewResponsiveMode(TableResponsiveMode mode,
boolean replace)

Establece el valor predeterminado del atributo **responsiveMode** de las
meta‑entidades. Este valor reemplaza el especificado en las
meta-entidades dependiendo del valor del parámetro **replace**. Sus
parámetros son:

- **mode**: valor predeterminado del atributo **responsiveMode** de las
  meta‑entidades. Su valor es uno de los elementos de la enumeración
  **TableResponsiveMode**. Seleccione AUTO o PRIORITY para mostrar las
  columnas de la tabla dependiendo de su prioridad, según el tamaño de
  la pantalla; la diferencia entre estas opciones es que, especificando
  AUTO, la prioridad de las columnas se determina de manera automática.
  Seleccione REFLOW para mostrar todas las columnas, apiladas o no,
  según el tamaño de la pantalla. Seleccione NONE o UNSPECIFIED para que
  las tablas no sean responsive.

- **replace**: `true` para reemplazar el valor especificado en las
  meta-entidades con el valor del parámetro **mode** independientemente
  del valor especificado en la meta-entidad; `false` para reemplazar el
  valor especificado en las meta-entidades solo cuando ese valor sea
  UNSPECIFIED.

#### Método setDefaultEntityCodeGenBPL

El método **setDefaultEntityCodeGenBPL** del meta‑proyecto se utiliza
para establecer el valor predeterminado del del elemento **bpl** de la
anotación [EntityCodeGen](meta-programacion-entidades-parte-1#anotación-entitycodegen) de las
meta‑entidades. El atributo indica si se debe, o no, generar código BPL
(Business Process Logic) para la entidad.

El método **setDefaultEntityCodeGenBPL** es un método estático que debe
ejecutarse en el método **setStaticAttributes** del proyecto maestro;
tiene una sola firma, la cual se describe a continuación.

setDefaultEntityCodeGenBPL(boolean b)

Establece el valor predeterminado del atributo **bpl** de las
meta‑entidades. Su único parámetro es:

- **b**: valor predeterminado del atributo **bpl**.

#### Método setDefaultEntityCodeGenBWS

El método **setDefaultEntityCodeGenBWS** del meta‑proyecto se utiliza
para establecer el valor predeterminado del elemento **bws** de la
anotación [EntityCodeGen](meta-programacion-entidades-parte-1#anotación-entitycodegen) de las
meta‑entidades. El atributo indica si se debe, o no, generar código BWS
(Business Web Service) para la entidad.

El método **setDefaultEntityCodeGenBWS** es un método estático que debe
ejecutarse en el método **setStaticAttributes** del proyecto maestro;
tiene una sola firma, la cual se describe a continuación.

setDefaultEntityCodeGenBWS(boolean b)

Establece el valor predeterminado del atributo **bws** de las
meta‑entidades. Su único parámetro es:

- **b**: valor predeterminado del atributo **bws**.

#### Método setDefaultEntityCodeGenDAF

El método **setDefaultEntityCodeGenDAF** del meta‑proyecto se utiliza
para establecer el valor predeterminado del del elemento **daf** de la
anotación [EntityCodeGen](meta-programacion-entidades-parte-1#anotación-entitycodegen) de las
meta‑entidades. El atributo indica si se debe, o no, generar una fachada
de acceso a datos (código DAF, por las siglas en inglés de Data Access
Façade) para la entidad.

El método **setDefaultEntityCodeGenDAF** es un método estático que debe
ejecutarse en el método **setStaticAttributes** del proyecto maestro;
tiene una sola firma, la cual se describe a continuación.

setDefaultEntityCodeGenDAF(boolean b)

Establece el valor predeterminado del atributo **daf** de las
meta‑entidades. Su único parámetro es:

- **b**: valor predeterminado del atributo **daf**.

#### Método setDefaultEntityCodeGenFWS

El método **setDefaultEntityCodeGenFWS** del meta‑proyecto se utiliza
para establecer el valor predeterminado del del elemento **fws** de la
anotación [EntityCodeGen](meta-programacion-entidades-parte-1#anotación-entitycodegen) de las
meta‑entidades. El atributo indica si se debe, o no, generar código FWS
(Façade Web Service) para la entidad.

El método **setDefaultEntityCodeGenFWS** es un método estático que debe
ejecutarse en el método **setStaticAttributes** del proyecto maestro;
tiene una sola firma, la cual se describe a continuación.

setDefaultEntityCodeGenFWS(boolean b)

Establece el valor predeterminado del atributo **fws** de las
meta‑entidades. Su único parámetro es:

- **b**: valor predeterminado del atributo **fws**.

#### Método setDefaultEntityCodeGenGUI

El método **setDefaultEntityCodeGenGUI** del meta‑proyecto se utiliza
para establecer el valor predeterminado del del elemento **gui** de la
anotación [EntityCodeGen](meta-programacion-entidades-parte-1#anotación-entitycodegen) de las
meta‑entidades. El atributo indica si se debe, o no, generar código GUI
(Graphical User Interface) para la entidad.

El método **setDefaultEntityCodeGenGUI** es un método estático que debe
ejecutarse en el método **setStaticAttributes** del proyecto maestro;
tiene una sola firma, la cual se describe a continuación.

setDefaultEntityCodeGenGUI(boolean b)

Establece el valor predeterminado del atributo **gui** de las
meta‑entidades. Su único parámetro es:

- **b**: valor predeterminado del atributo **gui**.

#### Método setDefaultEntityCodeGenSMC

El método **setDefaultEntityCodeGenSMC** del meta‑proyecto se utiliza
para establecer el valor predeterminado del del elemento **state** de la
anotación [EntityCodeGen](meta-programacion-entidades-parte-1#anotación-entitycodegen) de las
meta‑entidades. El atributo indica si se debe, o no, generar código SMC
(State Machine Code) para la entidad.

El método **setDefaultEntityCodeGenSMC** es un método estático que debe
ejecutarse en el método **setStaticAttributes** del proyecto maestro;
tiene una sola firma, la cual se describe a continuación.

setDefaultEntityCodeGenSMC(boolean b)

Establece el valor predeterminado del atributo **state** de las
meta‑entidades. Su único parámetro es:

- **b**: valor predeterminado del atributo **state**.

#### Método setDefaultEntityCodeGenSQL

El método **setDefaultEntityCodeGenSQL** del meta‑proyecto se utiliza
para establecer el valor predeterminado del del elemento **sql** de la
anotación [EntityCodeGen](meta-programacion-entidades-parte-1#anotación-entitycodegen) de las
meta‑entidades. El atributo indica si se debe, o no, generar código SQL
(Structured Query Language) para la entidad.

El método **setDefaultEntityCodeGenSQL** es un método estático que debe
ejecutarse en el método **setStaticAttributes** del proyecto maestro;
tiene una sola firma, la cual se describe a continuación.

setDefaultEntityCodeGenSQL(boolean b)

Establece el valor predeterminado del atributo **sql** de las
meta‑entidades. Su único parámetro es:

- **b**: valor predeterminado del atributo **sql**.

#### Método setDefaultDescription

El método **setDefaultDescription** del meta‑proyecto se utiliza para
establecer la descripción del proyecto que se almacena en el archivo de
recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultDescription** debe ejecutarse en el método
**settleAttributes** del meta‑proyecto y tiene una sola firma, la cual
se describe a continuación.

setDefaultDescription(String defaultDescription)

Establece la descripción del proyecto. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen el proyecto.

#### Método setDefaultShortDescription

El método **setDefaultShortDescription** del meta‑proyecto se utiliza
para establecer la descripción corta del proyecto que se almacena en el
archivo de recursos por defecto. En caso de que el archivo de recursos
para el idioma seleccionado por el usuario no esté disponible, la
interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setDefaultShortDescription** debe ejecutarse en el método
**settleAttributes** del meta‑proyecto y tiene una sola firma, la cual
se describe a continuación.

setDefaultShortDescription(String defaultDescription)

Establece la descripción corta del proyecto. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen brevemente
  el proyecto.

#### Método setDefaultLabel

El método **setDefaultLabel** del meta‑proyecto se utiliza para
establecer la etiqueta del proyecto que se almacena en el archivo de
recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setDefaultLabel** debe ejecutarse en el método
**settleAttributes** del meta‑proyecto y tiene una sola firma, la cual
se describe a continuación.

setDefaultLabel(String defaultLabel)

Establece la etiqueta del proyecto. Su único parámetro es:

- **defaultLabel**: sustantivo singular que se usa como etiqueta del
  proyecto.

#### Método setDefaultShortLabel

El método **setDefaultShortLabel** del meta‑proyecto se utiliza para
establecer la etiqueta corta del proyecto que se almacena en el archivo
de recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setDefaultShortLabel** debe ejecutarse en el método
**settleAttributes** del meta‑proyecto y tiene una sola firma, la cual
se describe a continuación.

setDefaultShortLabel(String defaultLabel)

Establece la etiqueta corta del proyecto. Su único parámetro es:

- **defaultLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta del proyecto.

#### Método setDefaultBooleanDisplayType

El método **setDefaultBooleanDisplayType** del meta‑proyecto se utiliza
para establecer el tipo predeterminado de componente que se utiliza para
mostrar el valor de propiedades Boolean que no permiten valores nulos en
las vistas (páginas) de consulta y registro, y de parámetros Boolean
requeridos en las vistas (páginas) de ejecución de operaciones de
negocio. El valor inicial del atributo es TOGGLE.

El método **setDefaultBooleanDisplayType** debe ejecutarse en el método
**configureBuilder** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setDefaultBooleanDisplayType(BooleanDisplayType type)

Establece el tipo predeterminado de componente que se utiliza para
mostrar el valor de propiedades y parámetros Boolean. Su único parámetro
es:

- **type**: uno de los elementos de la enumeración
  **BooleanDisplayType**. Seleccione DROPDOWN, CHECKBOX o TOGGLE para
  utilizar una lista desplegable, una casilla de verificación o un
  interruptor de palanca, respectivamente.

#### Método setDefaultPropertyFieldSerializable

El método **setDefaultPropertyFieldSerializable** del meta‑proyecto se
utiliza para establecer el valor predeterminado del elemento
**serializable** de la anotación
[PropertyField](meta-programacion-entidades-parte-2#anotación-propertyfield) de las meta‑propiedades. El
atributo indica si la propiedad se debe serializar, o no.

El método **setDefaultPropertyFieldSerializable** es un método estático
que debe ejecutarse en el método **setStaticAttributes** del proyecto
maestro; tiene una sola firma, la cual se describe a continuación.

setDefaultPropertyFieldSerializable(boolean b)

Establece el valor predeterminado del atributo **serializable** de las
meta‑propiedades. Su único parámetro es:

- **b**: valor predeterminado del atributo **serializable**.

#### Método setDefaultPropertyFieldSerializableIUID

El método **setDefaultPropertyFieldSerializableIUID** del meta‑proyecto
se utiliza para establecer el valor predeterminado del elemento
**serializableIUID** de la anotación
[PropertyField](meta-programacion-entidades-parte-2#anotación-propertyfield) de las meta‑propiedades. El
atributo indica si la propiedad se debe serializar, o no, como un IUID
(Item Unique Identification).

El método **setDefaultPropertyFieldSerializableIUID** es un método
estático que debe ejecutarse en el método **setStaticAttributes** del
proyecto maestro; tiene una sola firma, la cual se describe a
continuación.

setDefaultPropertyFieldSerializableIUID(boolean b)

Establece el valor predeterminado del atributo **serializableIUID** de
las meta‑propiedades. Su único parámetro es:

- **b**: valor predeterminado del atributo **serializableIUID**.

#### Método setDefaultSMSProvider

El método **setDefaultSMSProvider** del meta‑proyecto se utiliza para
especificar el proveedor de mensajería de texto (SMS) predeterminado. El
valor puede ser cualquiera de los elementos de la enumeración
`ShortMessageServiceProvider`, es decir: UNSPECIFIED, TWILIO o
TELEMO_GROUP. El valor predeterminado de esta propiedad es TWILIO.

El método **setDefaultSMSProvider** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setDefaultSMSProvider(ShortMessageServiceProvider provider)

Especifica el proveedor de mensajería de texto predeterminado. Su único
parámetro es:

- **provider** {UNSPECIFIED, TWILIO, TELEMO_GROUP}: proveedor de
  mensajería de texto predeterminado.

#### Método setMaximumStringFieldMaxLength

El método **setMaximumStringFieldMaxLength** del meta‑proyecto se
utiliza para establecer la cantidad máxima de caracteres de propiedades
**StringProperty** y de parámetros **StringParameter** con longitud
limitada.

El método **setMaximumStringFieldMaxLength** es un método estático que
debe ejecutarse en el método **setStaticAttributes** del proyecto
maestro; tiene una sola firma, la cual se describe a continuación.

setMaximumStringFieldMaxLength(int maxLength)

Establece la cantidad máxima de caracteres de propiedades
**StringProperty** y de parámetros **StringParameter** con longitud
limitada. Su único parámetro es:

- **maxLength**: cantidad de caracteres. Su valor debe ser un número
  entero entre 2.000 y 32.767. El valor predeterminado es 32.767.

#### Método setDefaultStringFieldMaxLength

El método **setDefaultStringFieldMaxLength** del meta‑proyecto se
utiliza para establecer la cantidad predeterminada de caracteres de
propiedades **StringProperty** y de parámetros **StringParameter** con
longitud limitada.

El método **setDefaultStringFieldMaxLength** es un método estático que
debe ejecutarse en el método **setStaticAttributes** del proyecto
maestro; tiene una sola firma, la cual se describe a continuación.

setDefaultStringFieldMaxLength(int maxLength)

Establece la cantidad predeterminada de caracteres de propiedades
**StringProperty** y de parámetros **StringParameter** con longitud
limitada. Su único parámetro es:

- **maxLength**: cantidad de caracteres. Su valor debe ser un número
  entero entre 0 y la cantidad máxima de caracteres de propiedades
  **StringProperty** y de parámetros **StringParameter** con longitud
  limitada, que por omisión es 32.767 y puede ser establecida mediante
  el método **setMaximumStringFieldMaxLength**. El valor predeterminado
  es 2.000. Especifique 0 para utilizar el máximo permitido por la
  plataforma, el cual dependerá del conjunto de caracteres que utiliza
  la base de datos de la aplicación.

#### Método setMaximumStringIndexMaxLength

El método **setMaximumStringIndexMaxLength** del meta‑proyecto se
utiliza para establecer la cantidad máxima de caracteres de propiedades
**StringProperty** que son indexadas y, por lo tanto, con longitud
limitada.

El método **setMaximumStringIndexMaxLength** es un método estático que
debe ejecutarse en el método **setStaticAttributes** del proyecto
maestro; tiene una sola firma, la cual se describe a continuación.

setMaximumStringIndexMaxLength(int maxLength)

Establece la cantidad máxima de caracteres de propiedades
**StringProperty** que son indexadas y, por lo tanto, con longitud
limitada. Su único parámetro es:

- **maxLength**: cantidad de caracteres. Su valor debe ser un número
  entero entre 1 y el menor entre 6.384 y la cantidad máxima de
  caracteres de propiedades **StringProperty** con longitud limitada,
  que por omisión es 32.767 y puede ser establecida mediante el método
  **setMaximumStringFieldMaxLength**. El valor predeterminado es 1.596
  (menos de 6398 bytes utilizando el conjunto de caracteres AL32UTF8).
  El máximo valor que se podría especificar dependerá de la
  configuración de la base de datos de la aplicación. Tanto en Oracle
  como en PostgreSQL, dependerá del conjunto de caracteres que utiliza
  la base de datos. En Oracle, también dependerá del tamaño del bloque
  del *tablespace* donde se crea el índice de la propiedad. Mas
  información en este artículo: [How to Fix ORA-01450: Maximum Key
  Length (6398) Exceeded
  Errors](https://blogs.oracle.com/sql/post/how-to-fix-ora-01450-maximum-key-length-6398-exceeded-errors).

#### Método setDefaultStringIndexMaxLength

El método **setDefaultStringIndexMaxLength** del meta‑proyecto se
utiliza para establecer la cantidad predeterminada de caracteres de
propiedades **StringProperty** que son indexadas y, por lo tanto, con
longitud limitada.

El método **setDefaultStringIndexMaxLength** es un método estático que
debe ejecutarse en el método **setStaticAttributes** del proyecto
maestro; tiene una sola firma, la cual se describe a continuación.

setDefaultStringIndexMaxLength(int maxLength)

Establece la cantidad predeterminada de caracteres de propiedades
**StringProperty** que son indexadas y, por lo tanto, con longitud
limitada. Su único parámetro es:

- **maxLength**: cantidad de caracteres. Su valor debe ser un número
  entero entre 1 y la cantidad máxima de caracteres de propiedades
  **StringProperty** que son indexadas, que por omisión es 6.384 y puede
  ser establecida mediante el método **setMaximumStringIndexMaxLength**.
  El valor predeterminado es 1.596 (menos de 6398 bytes utilizando el
  conjunto de caracteres AL32UTF8).

#### Método setDefaultCharacterKeyMaxLength

El método **setDefaultCharacterKeyMaxLength** del meta‑proyecto se
utiliza para establecer la cantidad predeterminada de caracteres de
propiedades **StringProperty** que son la clave de negocio de la entidad
y, por lo tanto, indexadas y con longitud limitada.

El método **setDefaultCharacterKeyMaxLength** es un método estático que
debe ejecutarse en el método **setStaticAttributes** del proyecto
maestro; tiene una sola firma, la cual se describe a continuación.

setDefaultCharacterKeyMaxLength(int maxLength)

Establece la cantidad predeterminada de caracteres de propiedades
**StringProperty** que son la clave de negocio de la entidad y, por lo
tanto, indexadas y con longitud limitada. Su único parámetro es:

- **maxLength**: cantidad de caracteres. Su valor debe ser un número
  entero entre 30 y la cantidad máxima de caracteres de propiedades
  **StringProperty** que son indexadas, que por omisión es 1.596 y puede
  ser establecida mediante el método **setMaximumStringIndexMaxLength**.
  El valor predeterminado es 30.

#### Método setDefaultNamePropertyMaxLength

El método **setDefaultNamePropertyMaxLength** del meta‑proyecto se
utiliza para establecer la cantidad predeterminada de caracteres de
propiedades **StringProperty** que son la propiedad nombre de la entidad
y, por lo tanto, indexadas y con longitud limitada.

El método **setDefaultNamePropertyMaxLength** es un método estático que
debe ejecutarse en el método **setStaticAttributes** del proyecto
maestro; tiene una sola firma, la cual se describe a continuación.

setDefaultNamePropertyMaxLength(int maxLength)

Establece la cantidad predeterminada de caracteres de propiedades
**StringProperty** que son la propiedad nombre de la entidad y, por lo
tanto, indexadas y con longitud limitada. Su único parámetro es:

- **maxLength**: cantidad de caracteres. Su valor debe ser un número
  entero entre 100 y la cantidad máxima de caracteres de propiedades
  **StringProperty** que son indexadas, que por omisión es 1.596 y puede
  ser establecida mediante el método **setMaximumStringIndexMaxLength**.
  El valor predeterminado es 30.

#### Método setDefaultDescriptionPropertyMaxLength

El método **setDefaultDescriptionPropertyMaxLength** del meta‑proyecto
se utiliza para establecer la cantidad predeterminada de caracteres de
propiedades **StringProperty** que son la propiedad descripción de la
entidad.

El método **setDefaultDescriptionPropertyMaxLength** es un método
estático que debe ejecutarse en el método **setStaticAttributes** del
proyecto maestro; tiene una sola firma, la cual se describe a
continuación.

setDefaultDescriptionPropertyMaxLength(int maxLength)

Establece la cantidad predeterminada de caracteres de propiedades
**StringProperty** que son la propiedad descripción de la entidad. Su
único parámetro es:

- **maxLength**: cantidad de caracteres. Su valor debe ser un número
  entero entre 0 y la cantidad máxima de caracteres de propiedades
  **StringProperty** con longitud limitada, que por omisión es 32.767 y
  puede ser establecida mediante el método
  **setMaximumStringFieldMaxLength**. El valor predeterminado es 2.000.
  Especifique 0 para utilizar el máximo permitido por la plataforma, el
  cual dependerá del conjunto de caracteres que utiliza la base de datos
  de la aplicación.

#### Método setDefaultUrlPropertyMaxLength

El método **setDefaultUrlPropertyMaxLength** del meta‑proyecto se
utiliza para establecer la cantidad predeterminada de caracteres de
propiedades **StringProperty** que contienen una URL.

El método **setDefaultUrlPropertyMaxLength** es un método estático que
debe ejecutarse en el método **setStaticAttributes** del proyecto
maestro; tiene una sola firma, la cual se describe a continuación.

setDefaultUrlPropertyMaxLength(int maxLength)

Establece la cantidad predeterminada de caracteres de propiedades
**StringProperty** que contienen una URL. Su único parámetro es:

- **maxLength**: cantidad de caracteres. Su valor debe ser un número
  entero entre 1 y la cantidad máxima de caracteres de propiedades
  **StringProperty** con longitud limitada, que por omisión es 32.767 y
  puede ser establecida mediante el método
  **setMaximumStringFieldMaxLength**. El valor predeterminado es 2.000.

#### Método setDefaultEmbeddedDocumentMaxLength

El método **setDefaultEmbeddedDocumentMaxLength** del meta‑proyecto se
utiliza para establecer la cantidad predeterminada de caracteres de
propiedades **StringProperty** que contienen la definición de un
documento incrustado.

El método **setDefaultEmbeddedDocumentMaxLength** es un método estático
que debe ejecutarse en el método **setStaticAttributes** del proyecto
maestro; tiene una sola firma, la cual se describe a continuación.

setDefaultEmbeddedDocumentMaxLength(int maxLength)

Establece la cantidad predeterminada de caracteres de propiedades
**StringProperty** que contienen la definición de un documento
incrustado. Su único parámetro es:

- **maxLength**: cantidad de caracteres. Su valor debe ser un número
  entero entre 1 y la cantidad máxima de caracteres de propiedades
  **StringProperty** con longitud limitada, que por omisión es 32.767 y
  puede ser establecida mediante el método
  **setMaximumStringFieldMaxLength**. El valor predeterminado es 2.000.

#### Método setDefaultFileReferenceMaxLength

El método **setDefaultFileReferenceMaxLength** del meta‑proyecto se
utiliza para establecer la cantidad predeterminada de caracteres de
propiedades **StringProperty** y parámetros **StringParameter** que
hacen referencia a un archivo.

El método **setDefaultFileReferenceMaxLength** es un método estático que
debe ejecutarse en el método **setStaticAttributes** del proyecto
maestro; tiene una sola firma, la cual se describe a continuación.

setDefaultFileReferenceMaxLength(int maxLength)

Establece la cantidad predeterminada de caracteres de propiedades
**StringProperty** y parámetros **StringParameter** que hacen referencia
a un archivo. Su único parámetro es:

- **maxLength**: cantidad de caracteres. Su valor debe ser un número
  entero entre 1 y la cantidad máxima de caracteres de propiedades
  **StringProperty** con longitud limitada, que por omisión es 32.767 y
  puede ser establecida mediante el método
  **setMaximumStringFieldMaxLength**. El valor predeterminado es 2.000.

#### Método setDefaultInlineHelpType

El método **setDefaultInlineHelpType** del meta‑proyecto se utiliza para
establecer el tipo de ayuda en línea predeterminado de los artefactos
del proyecto, tales como colecciones y propiedades de entidades,
parámetros de operaciones, etc.

El método **setDefaultInlineHelpType** es un método estático que debe
ejecutarse en el método **setStaticAttributes** del proyecto maestro;
tiene una sola firma, la cual se describe a continuación.

setDefaultInlineHelpType(InlineHelpType type)

Establece el tipo de ayuda en línea predeterminado de los artefactos del
proyecto. Su único parámetro es:

- **type**: atributo del artefacto que se debe utilizar como ayuda en
  línea. Su valor es uno de los elementos de la enumeración
  **InlineHelpType**. Seleccione SHORT_DESCRIPTION para utilizar la
  descripción corta del artefacto, establecida con el método
  **setDefaultShortDescription** o con el método
  **setLocalizedShortDescription**. Seleccione DESCRIPTION para utilizar
  la descripción corta del artefacto, si ésta fue establecida; o, de lo
  contrario, la descripción del artefacto, establecida con el método
  **setDefaultDescription** o con el método **setLocalizedDescription**.
  Seleccione NONE si desea que los artefactos no tengan ayuda en línea.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es DESCRIPTION.

#### Método setDetailLoggingLevel

El método **setDetailLoggingLevel** del meta‑proyecto se utiliza para
establecer el nivel de severidad de los mensajes de detalle que se
emiten al generar la aplicación. El valor predeterminado de esta
propiedad es OFF (no emitir mensajes de detalle).

El método **setDetailLoggingLevel** es un método estático que debe
ejecutarse en el método **setStaticAttributes** del proyecto maestro;
tiene una sola firma, la cual se describe a continuación.

setDetailLoggingLevel(LoggingLevel level)

Establece el nivel de severidad de los mensajes de detalle. Su único
parámetro es:

- **level** {TRACE, DEBUG, INFO}: elemento de la enumeración
  **LoggingLevel** que determina el nivel de severidad de los mensajes
  de detalle que se emiten al generar la aplicación. Especifique TRACE,
  DEBUG o INFO para emitir los mensajes con uno de esos niveles.

#### Método setDictionaryLoggingLevel

El método **setDictionaryLoggingLevel** del meta‑proyecto se utiliza
para establecer el nivel de severidad de los mensajes informativos del
diccionario que se emiten al generar la aplicación. El valor
predeterminado de esta propiedad es OFF (no emitir mensajes informativos
del diccionario).

El método **setDictionaryLoggingLevel** es un método estático que debe
ejecutarse en el método **setStaticAttributes** del proyecto maestro;
tiene una sola firma, la cual se describe a continuación.

setDictionaryLoggingLevel(LoggingLevel level)

Establece el nivel de severidad de los mensajes de diccionario. Su único
parámetro es:

- **level** {TRACE, DEBUG, INFO}: elemento de la enumeración
  **LoggingLevel** que determina el nivel de severidad de los mensajes
  informativos del diccionario que se emiten al generar la aplicación.
  Especifique TRACE, DEBUG o INFO para emitir los mensajes con uno de
  esos niveles.

#### Método setE164RegionCode

El método **setE164RegionCode** del meta‑proyecto se utiliza para
especificar la región que determina el plan nacional de numeración
telefónica (E.164) predeterminado del proyecto. En otras palabras,
define la región predeterminada para validar, normalizar y formatear
números telefónicos internacionales y locales.

El método **setE164RegionCode** debe ejecutarse en el método
**configureBuilder** del proyecto maestro; tiene una sola firma, la cual
se describe a continuación.

setE164RegionCode(String region)

Establece la región que determina el plan nacional de numeración
telefónica (E.164) predeterminado del proyecto. Su único parámetro es:

- **region**: código de país de dos letras (ISO 3166-1 alfa-2) que
  represente una región telefónica válida conforme a la norma E.164.

#### Método setExporterShellEnabled

El método **setExporterShellEnabled** del meta‑proyecto se utiliza para
especificar si el proyecto generado puede utilizar, o no, procesos
nativos del sistema operativo para exportar archivos. El valor
predeterminado de esta propiedad es `false` (no se pueden utilizar
procesos nativos).

Si utiliza el generador jee2, el valor establecido con este método se
usa para dar valor a la variable de ambiente EXPORTER_SHELL_ENABLED, la
cual a su vez se usa al configurar el servidor de aplicaciones para dar
valor a la propiedad de sistema ***alias***.exporter.shell, donde
***alias*** corresponde al alias del proyecto generado.

Tal como se menciona en la sección **Configuración de proyectos
generados con jee2** de la [Guía de Instalación](#GuiaInstalacionLinux),
para exportar archivos con procesos nativos del sistema operativo,
podría ser necesario ajustar el valor de la variable EXPORTER_CLASSPATH
en los scripts **variables-java** (**.bat** y **.sh**). En esos scripts
se asigna el valor de la variable CLASSPATH a EXPORTER_CLASSPATH. El
valor de CLASSPATH lo establecen otros scripts. CLASSPATH incluye, en
orden alfabético, los archivos .jar de las dependencias de la librería
***alias‑*lib‑dir** de la aplicación ***alias‑*add‑ons** (donde
***alias*** corresponde al alias del proyecto generado). Entre las
dependencias de ***alias‑*lib‑dir** está la librería ***alias‑*lib** de
la aplicación empresarial y, por transitividad, todas las dependencias
de ***alias‑*lib**; por lo tanto, se debe construir (build) el proyecto
***alias‑*add‑ons** después de modificar la lista de dependencias de
***alias‑*lib‑dir** y/o de ***alias‑*lib**. De ser necesario agregar
archivos .jar a CLASSPATH, se deben agregar las correspondientes
dependencias a ***alias‑*lib‑dir**, utilizando el método
[addProjectDependency](#método-addprojectdependency). Por lo general, no
se requieren ajustes a EXPORTER_CLASSPATH, salvo en casos especiales
como, por ejemplo, cuando el orden de los .jar en CLASSPATH no sea
apropiado.

El método **setExporterShellEnabled** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setExporterShellEnabled(boolean enabled)

Especifica si el proyecto generado utiliza, o no, procesos nativos del
sistema operativo para exportar archivos. Su único parámetro es:

- **enabled**: `true`, si el proyecto generado utiliza procesos nativos
  del sistema operativo; de lo contrario `false`.

#### Método setTwoFactorAuthenticationEnabled

El método **setTwoFactorAuthenticationEnabled** del meta‑proyecto se
utiliza para especificar si el proyecto generado permite, o no, la
autenticación de dos fases.

El método **setTwoFactorAuthenticationEnabled** debe ejecutarse en el
método **configureGenerator** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setTwoFactorAuthenticationEnabled(boolean enabled)

Especifica si el proyecto generado permite, o no, utilizar autenticación
de dos fases. Su único parámetro es:

- **enabled**: `true`, si el proyecto generado permite utilizar
  autenticación de dos fases; de lo contrario `false`.

#### Método setGoogleAuthenticatorEnabled

El método **setGoogleAuthenticatorEnabled** del meta‑proyecto se utiliza
para especificar si el proyecto generado permite, o no, la autenticación
de dos fases utilizando [Google
Authenticator](https://support.google.com/accounts/answer/1066447?hl=es-419&co=GENIE.Platform%3DAndroid).

Para permitir la autenticación de dos fases utilizando Google
Authenticator en una aplicación generada con la plataforma **jee2** de
Adalid, es necesario suministrar la clave requerida por el algoritmo
AES-GCM para cifrar y descifrar los tokens de Google Authenticator y
configurar el servidor de aplicaciones en el que se ejecuta la
aplicación, como se explica en el capítulo **Uso de Google**
**Authenticator** del documento [Uso de Servicios en la
Nube](#UsoServiciosNube).

El método **setGoogleAuthenticatorEnabled** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setGoogleAuthenticatorEnabled(boolean enabled)

Especifica si el proyecto generado permite, o no, utilizar Google
Authenticator. Su único parámetro es:

- **enabled**: `true`, si el proyecto generado permite utilizar Google
  Authenticator; de lo contrario `false`.

#### Método setGoogleRecaptchaSecretKey

El método **setGoogleRecaptchaSecretKey** del meta‑proyecto se utiliza
para establecer la clave secreta de los proyectos que utilizan Google
reCAPTCHA v2.

El método **setGoogleRecaptchaSecretKey** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setGoogleRecaptchaSecretKey(String key)

Establece la clave secreta del proyecto. Su único parámetro es:

- **key**: clave secreta del proyecto. El valor predeterminado es la
  clave secreta de prueba. Con las claves de prueba, siempre se obtendrá
  "No CAPTCHA" y se aprobarán todas las solicitudes de verificación.

#### Método setGoogleRecaptchaSiteKey

El método **setGoogleRecaptchaSiteKey** del meta‑proyecto se utiliza
para establecer la clave de sitio de los proyectos que utilizan Google
reCAPTCHA v2.

El método **setGoogleRecaptchaSiteKey** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setGoogleRecaptchaSiteKey(String key)

Establece la clave de sitio del proyecto. Su único parámetro es:

- **key**: clave de sitio del proyecto. El valor predeterminado es la
  clave de sitio de prueba. Con las claves de prueba, siempre se
  obtendrá "No CAPTCHA" y se aprobarán todas las solicitudes de
  verificación.

#### Método setGoogleSignInEnabled

El método **setGoogleSignInEnabled** del meta‑proyecto se utiliza para
especificar si el proyecto generado permite, o no, el acceso con Google.
Su valor predeterminado es `false` (función inhabilitada).

Para utilizar el acceso con Google es necesario obtener el ID del
Cliente OAuth 2.0 definido para su proyecto y configurar el servidor de
aplicaciones en el que se ejecuta la aplicación, como se explica en el
capítulo **Uso de Google** **Sign-In** del documento [Uso de Servicios
en la Nube](#UsoServiciosNube).

El método **setGoogleSignInEnabled** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setGoogleSignInEnabled(boolean enabled)

Especifica si el proyecto generado permite, o no, el acceso con Google.
Su único parámetro es:

- **enabled**: `true`, si el proyecto generado permite el acceso con
  Google; de lo contrario `false`.

#### Método setWebGoogleSignIn

El método **setWebGoogleSignIn** del meta‑proyecto se utiliza para
especificar la política de acceso con Google del módulo Web del proyecto
generado. Esta política define si el acceso está deshabilitado o
permitido para usuarios locales y/o de tipo Google. <u>Esta política
solo se utiliza si el proyecto generado permite el acceso con
Google</u>.

El método **setWebGoogleSignIn** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setWebGoogleSignIn(GoogleSignInAccess policy)

Especifica la política de acceso con Google del módulo Web. Su único
parámetro es:

- **policy** {NOBODY, GOOGLE_USERS_ONLY, LOCAL_USERS_ONLY,
  <u>GOOGLE_AND_LOCAL_USERS</u>}: elemento de la enumeración
  **GoogleSignInAccess**. Especifique NOBODY para que el módulo no
  permita acceso con Google. Especifique GOOGLE_USERS_ONLY para que solo
  lo permita a usuarios de tipo Google. Especifique LOCAL_USERS_ONLY
  para que solo lo permita a usuarios locales que tengan una cuenta
  Google asociada. Especifique GOOGLE_AND_LOCAL_USERS para que lo
  permita a usuarios de tipo Google y a usuarios locales que tengan una
  cuenta Google asociada. El valor predeterminado es
  GOOGLE_AND_LOCAL_USERS.

#### Método setWebApiGoogleSignIn

El método **setWebApiGoogleSignIn** del meta‑proyecto se utiliza para
especificar la política de acceso con Google del módulo Web API del
proyecto generado. Esta política define si el acceso está deshabilitado
o permitido para usuarios locales y/o de tipo Google. <u>Esta política
solo se utiliza si el proyecto generado permite el acceso con
Google</u>.

El método **setWebApiGoogleSignIn** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setWebApiGoogleSignIn(GoogleSignInAccess policy)

Especifica la política de acceso con Google del módulo Web API. Su único
parámetro es:

- **policy** {NOBODY, GOOGLE_USERS_ONLY, LOCAL_USERS_ONLY,
  <u>GOOGLE_AND_LOCAL_USERS</u>}: elemento de la enumeración
  **GoogleSignInAccess**. Especifique NOBODY para que el módulo no
  permita acceso con Google. Especifique GOOGLE_USERS_ONLY para que solo
  lo permita a usuarios de tipo Google. Especifique LOCAL_USERS_ONLY
  para que solo lo permita a usuarios locales que tengan una cuenta
  Google asociada. Especifique GOOGLE_AND_LOCAL_USERS para que lo
  permita a usuarios de tipo Google y a usuarios locales que tengan una
  cuenta Google asociada. El valor predeterminado es
  GOOGLE_AND_LOCAL_USERS.

#### Método setGoogleCloudStorageEnabled

El método **setGoogleCloudStorageEnabled** del meta‑proyecto se utiliza
para especificar si el proyecto generado permite, o no, almacenar
archivos en Google Cloud Storage. Si se permite, los informes, los
archivos exportados y los archivos adjuntos (cargados) serán almacenados
en Google Cloud Storage.

Para utilizar Google Cloud Storage en una aplicación generada con la
plataforma **jee2** de Adalid, es necesario obtener el archivo JSON de
la clave de cuenta de servicio para su proyecto y configurar el servidor
de aplicaciones en el que se ejecuta la aplicación, como se explica en
el capítulo **Uso de Google** **Cloud Storage** del documento [Uso de
Servicios en la Nube](#UsoServiciosNube).

El método **setGoogleCloudStorageEnabled** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setGoogleCloudStorageEnabled(boolean enabled)

Especifica si el proyecto generado permite, o no, almacenar archivos en
Google Cloud Storage. Su único parámetro es:

- **enabled**: `true`, si el proyecto generado permite almacenar
  archivos en Google Cloud Storage; de lo contrario `false`.

#### Método setGoogleCloudStorageBucket

El método **setGoogleCloudStorageBucket** del meta‑proyecto se utiliza
para especificar el nombre del bucket de Google Cloud Storage de su
proyecto.

Si no se especifica, el nombre del bucket será generado, dando formato
de UUID al hash MD5 del alias del proyecto. Si no existe el bucket con
el nombre especificado o generado, la aplicación lo creará cuando sea
necesario. Sin embargo, para mayor control sobre su configuración, se
recomienda crear el bucket utilizando la consola de Google Cloud y
especificar su nombre para generar la aplicación.

El método **setGoogleCloudStorageBucket** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setGoogleCloudStorageBucket(String bucketName)

Especifica el nombre del bucket de Google Cloud Storage de su proyecto.
Su único parámetro es:

- **bucketName**: nombre del bucket. Debe cumplir los siguientes
  requisitos:

  - Solo puede contener letras minúsculas, caracteres numéricos, guiones
    (-), guiones bajos (\_) y puntos (.). No se permiten espacios. Los
    nombres que contienen puntos se deben verificar.

  - Debe comenzar y terminar con un número o una letra.

  - Puede contener entre 3 y 63 caracteres. Los nombres que contienen
    puntos pueden contener hasta 222 caracteres, pero cada componente
    separado por puntos no puede tener más de 63 caracteres. No puede
    semejar una dirección IP (por ejemplo, 192.168.4.16).

  - No puede comenzar con el prefijo "goog", ni contener “google” o
    términos similares, como “g00gle”.

##### *Consideraciones sobre el nombre del bucket*

Los nombres de los buckets se encuentran en un directorio de nombres
compartido por todos los usuarios de Cloud Storage. Por lo tanto:

- Cada bucket debe tener un nombre único a nivel global.

- Los nombres de buckets son visibles de forma pública; por esta razón
  no se recomienda incluir códigos de usuario, direcciones de correo
  electrónico, nombres o números de proyectos o cualquier otra
  información de identificación personal en los nombres de los buckets,
  ya que cualquier persona puede averiguar sobre la existencia de un
  bucket.

Para más información, consulte [Consideraciones de los nombres de
depósitos](https://cloud.google.com/storage/docs/buckets?hl=es-419#considerations).

#### Método setHelpDocument

El método **setHelpDocument** del meta‑proyecto se utiliza para
establecer el documento incrustado de ayuda del proyecto. Cada módulo y
cada entidad del proyecto podrían tener su propio documento incrustado
de ayuda, según lo establecido mediante los elementos de sus anotaciones
[ProjectModule](#anotación-projectmodule) y
[EntityClass](meta-programacion-entidades-parte-1#anotación-entityclass). También se puede especificar un
documento incrustado diferente para cada formato de vista de cada
entidad, mediante las anotaciones
[EntityTableView](meta-programacion-entidades-parte-1#anotación-entitytableview),
[EntityDetailView](meta-programacion-entidades-parte-1#anotación-entitydetailview),
[EntityTreeView](meta-programacion-entidades-parte-1#anotación-entitytreeview) y
[EntityConsoleView](meta-programacion-entidades-parte-1#anotación-entityconsoleview). Las vistas utilizarán
el documento incrustado definido para el correspondiente formato de
vista de la entidad, la entidad de la vista, el módulo al que pertenece
la entidad de la vista o el proyecto maestro, buscando en ese orden; si
ninguno de ellos está definido, no habrá un documento incrustado
disponible para la vista.

El método **setHelpDocument** debe ejecutarse en el método
**settleAttributes** del proyecto y tiene una sola firma, la cual se
describe a continuación.

setHelpDocument(String document)

Establece la definición del documento incrustado de ayuda del proyecto.
Su único parámetro es:

- **document**: definición del documento incrustado de ayuda del
  proyecto; si utiliza el generador **jee2**, puede ser una URL o un
  **iframe** que incluya la URL del documento.

Alternativamente, el documento incrustado de ayuda del proyecto maestro
y de los módulos se puede especificar mediante el elemento
**helpDocument** de las anotaciones
[MasterProject](#anotación-masterproject) y
[ProjectModule](#anotación-projectmodule), respectivamente.

#### Método setHelpFileAutoName

El método protegido **setHelpFileAutoName** del meta‑proyecto se utiliza
para especificar el método de generación automática del nombre del
archivo de ayuda del proyecto. Cada módulo, cada entidad y cada vista
(página) de cada entidad del proyecto podrían tener su propio archivo de
ayuda, según lo establecido utilizando este método o los elementos de
las anotaciones [MasterProject](#anotación-masterproject) del proyecto
maestro, o [ProjectModule](#anotación-projectmodule) y
[EntityClass](meta-programacion-entidades-parte-1#anotación-entityclass) de cada módulo y cada entidad,
respectivamente.

El método **setHelpFileAutoName** debe ejecutarse en el método
**settleAttributes** del meta‑proyecto y tiene una sola firma, la cual
se describe a continuación.

setHelpFileAutoName(HelpFileAutoName helpFileAutoName)

Establece el método de generación automática del nombre del archivo de
ayuda del proyecto. Su único parámetro es:

- **helpFileAutoName**: método de generación automática del nombre del
  archivo de ayuda de las vistas (páginas) del proyecto. Su valor es uno
  de los elementos de la enumeración **HelpFileAutoName**. Seleccione
  DISPLAY o ENTITY para generar automáticamente el nombre del archivo de
  ayuda de las vistas con el nombre de la vista o con el de la entidad
  de la vista, respectivamente; alternativamente, omita el elemento o
  seleccione NONE para no generar nombres de archivos de ayuda de vistas
  automáticamente. Seleccione ENTITY para utilizar los archivos de ayuda
  generados por la clase utilitaria **WebAppHelp**.

#### Método setHelpFileAutoType

El método protegido **setHelpFileAutoType** del meta‑proyecto se utiliza
para especificar el tipo (la extensión sin el punto) del archivo de
ayuda del proyecto. Cada módulo, cada entidad y cada vista (página) de
cada entidad del proyecto podrían tener su propio tipo de archivo de
ayuda, según lo establecido utilizando este método o los elementos de
las anotaciones [MasterProject](#anotación-masterproject) del proyecto
maestro, o [ProjectModule](#anotación-projectmodule) y
[EntityClass](meta-programacion-entidades-parte-1#anotación-entityclass) de cada módulo y cada entidad.
Este atributo solo se utiliza si el valor especificado, o determinado,
para el atributo **helpFileAutoName** es DISPLAY o ENTITY.

El método **setHelpFileAutoType** debe ejecutarse en el método
**settleAttributes** del meta‑proyecto y tiene una sola firma, la cual
se describe a continuación.

setHelpFileAutoType(String helpFileAutoType)

Establece el tipo del archivo de ayuda del proyecto. Su único parámetro
es:

- **helpFileAutoType**: tipo (la extensión sin el punto) de los nombres
  de archivo de ayuda generados automáticamente. Su valor puede ser
  **html**, **xhtml**, **pdf**, **gif**, **jpg**, **jpeg** o **png**.
  Especifique **xhtml** para utilizar los archivos de ayuda generados
  por la clase utilitaria **WebAppHelp**.

#### Método setHelpFileName

El método **setHelpFileName** del meta‑proyecto se utiliza para
establecer el nombre del archivo de ayuda del proyecto. Cada módulo,
cada entidad y cada vista (página) de cada entidad del proyecto podrían
tener su propio archivo de ayuda, según lo establecido mediante los
elementos de las anotaciones [ProjectModule](#anotación-projectmodule) y
[EntityClass](meta-programacion-entidades-parte-1#anotación-entityclass) de cada módulo y cada entidad.
También se puede especificar un archivo diferente para cada formato de
vista de cada entidad, mediante las anotaciones
[EntityTableView](meta-programacion-entidades-parte-1#anotación-entitytableview),
[EntityDetailView](meta-programacion-entidades-parte-1#anotación-entitydetailview),
[EntityTreeView](meta-programacion-entidades-parte-1#anotación-entitytreeview) y
[EntityConsoleView](meta-programacion-entidades-parte-1#anotación-entityconsoleview). La vista que no tenga
su propio archivo de ayuda utilizará el definido para el correspondiente
formato de vista de la entidad, la entidad de la vista, el módulo al que
pertenece la entidad de la vista o el proyecto maestro, buscando en ese
orden; si ninguno de ellos está definido, la página de ayuda no estará
disponible para la vista.

El método **setHelpFileName** debe ejecutarse en el método
**settleAttributes** del proyecto y tiene una sola firma, la cual se
describe a continuación.

setHelpFileName(String fileName)

Establece el nombre del archivo de ayuda del proyecto. Su único
parámetro es:

- **fileName**: ruta y nombre del archivo de ayuda del proyecto; si
  utiliza el generador **jee2**, la ruta del archivo debe ser relativa
  al subdirectorio especificado mediante el atributo extraordinario
  HELP_RESOURCES_FOLDER del proyecto maestro, y cuyo valor por omisión
  es el subdirectorio `resources/help/custom-made` del módulo Web de la
  aplicación (vea el método [addAttribute](#método-addattribute)).

Alternativamente, el nombre del archivo de ayuda del proyecto maestro y
de los módulos se puede especificar mediante el elemento
**helpFileName** de las anotaciones
[MasterProject](#anotación-masterproject) y
[ProjectModule](#anotación-projectmodule), respectivamente.

#### Método setInternetAccessAllowed

El método **setInternetAccessAllowed** del meta‑proyecto se utiliza para
especificar si el proyecto generado incluye, o no, características que
requieren acceso a internet para su funcionamiento (por ejemplo, si la
página **Inicio de Sesión** incluye, o no, un elemento [Google
reCAPTCHA](https://www.google.com/recaptcha/intro/index.html)). El valor
predeterminado de esta propiedad es `false` (no se incluyen
características que requieren acceso a internet).

Si utiliza el generador jee2, el valor establecido con este método se
usa para dar valor a la variable de ambiente INTERNET_ACCESS_ALLOWED, la
cual a su vez se usa al configurar el servidor de aplicaciones para dar
valor a la propiedad de sistema ***alias***.internet.access, donde
***alias*** corresponde al alias del proyecto generado.

El método **setInternetAccessAllowed** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setInternetAccessAllowed(boolean allowed)

Especifica si el proyecto generado incluye, o no, características que
requieren acceso a internet. Su único parámetro es:

- **allowed**: `true`, si el proyecto generado incluye características
  que requieren acceso a internet; de lo contrario `false`.

#### Método setLocale

El método **setLocale** del meta‑proyecto se utiliza para establecer el
objeto Locale predeterminado del proyecto. Un objeto Locale representa
una o región geográfica, política, cultural, etc. Un objeto Locale
determina, entre otras cosas, el idioma del archivo de recursos por
defecto y el formato predeterminado de fecha y hora. El valor
predeterminado de esta propiedad es el Locale predeterminado de la JVM.

El método **setLocale** es un método estático que debe ejecutarse en el
método **setStaticAttributes** del proyecto maestro; tiene una sola
firma, la cual se describe a continuación.

setLocale(Locale locale)

Establece Locale predeterminado del proyecto. Su único parámetro es:

- **locale**: objeto Locale.

#### Método setLocalizedDescription

El método **setLocalizedDescription** del meta‑proyecto se utiliza para
establecer la descripción del proyecto que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setLocalizedDescription** debe ejecutarse en el método
**settleAttributes** del meta‑proyecto y tiene una sola firma, la cual
se describe a continuación.

setLocalizedDescription(Locale locale, String localizedDescription)

Establece la descripción del proyecto. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen el
  proyecto.

#### Método setLocalizedShortDescription

El método **setLocalizedShortDescription** del meta‑proyecto se utiliza
para establecer la descripción corta del proyecto que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedShortDescription** debe ejecutarse en el método
**settleAttributes** del meta‑proyecto y tiene una sola firma, la cual
se describe a continuación.

setLocalizedShortDescription(Locale locale, String localizedDescription)

Establece la descripción corta del proyecto. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen brevemente
  el proyecto.

#### Método setLocalizedLabel

El método **setLocalizedLabel** del meta‑proyecto se utiliza para
establecer la etiqueta del proyecto que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setLocalizedLabel** debe ejecutarse en el método
**settleAttributes** del meta‑proyecto y tiene una sola firma, la cual
se describe a continuación.

setLocalizedLabel(Locale locale, String localizedLabel)

Establece la etiqueta del proyecto. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular que se usa como etiqueta del
  proyecto.

#### Método setLocalizedShortLabel

El método **setLocalizedShortLabel** del meta‑proyecto se utiliza para
establecer la etiqueta corta del proyecto que se almacena en el archivo
de recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setLocalizedShortLabel** debe ejecutarse en el método
**settleAttributes** del meta‑proyecto y tiene una sola firma, la cual
se describe a continuación.

setLocalizedShortLabel(Locale locale, String localizedLabel)

Establece la etiqueta corta del proyecto. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta del proyecto.

#### Método setLoginPasswordAutoComplete

El método **setLoginPasswordAutoComplete** del meta‑proyecto se utiliza
para especificar el valor del atributo autocomplete del password en la
página de login.

El método **setLoginPasswordAutoComplete** debe ejecutarse en el método
**configureBuilder** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setLoginPasswordAutoComplete(AutoComplete autoComplete)

Su único parámetro es:

- **autoComplete**: elemento de la enumeración **AutoComplete**. Puede
  ser: OFF, ON, CURRENT_PASSWORD, NEW_PASSWORD o ONE_TIME_CODE. Su valor
  predeterminado es CURRENT_PASSWORD.

#### Método setMultiApplication

El método **setMultiApplication** del meta‑proyecto se utiliza para
especificar si el proyecto generado puede utilizar, o no, vistas
(páginas) de aplicaciones empresariales de otros proyectos. Por lo
general, el módulo Web de un proyecto contiene todas las vistas
correspondientes a las entidades referenciadas en el proyecto; pero
también podría utilizar vistas que se encuentren en el módulo Web de la
aplicación empresarial de otro proyecto.

El método **setMultiApplication** debe ejecutarse en el método
**configureBuilder** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setMultiApplication(boolean multiple)

Su único parámetro es:

- **multiple**: `true` para permitir el uso de vistas (páginas) de
  aplicaciones empresariales de otros proyectos.

#### Método setMessageDigestAlgorithm

El método **setMessageDigestAlgorithm** del meta‑proyecto se utiliza
para especificar el nombre del algoritmo de encriptación del proyecto
generado. El valor predeterminado de esta propiedad es MD5.

Si utiliza el generador jee2, el valor establecido con este método se
usa para dar valor a la variable de ambiente MESSAGE_DIGEST_ALGORITHM,
la cual a su vez se usa al configurar el servidor de aplicaciones para
dar valor a la propiedad de sistema
***alias***.message.digest.algorithm, donde ***alias*** corresponde al
alias del proyecto generado.

El método **setMessageDigestAlgorithm** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setMessageDigestAlgorithm(String messageDigestAlgorithm)

Especifica el nombre del algoritmo de encriptación del proyecto
generado. Su único parámetro es:

- **messageDigestAlgorithm**: nombre del algoritmo de encriptación del
  proyecto generado. Utilice como argumento el nombre de un algoritmo
  soportado por la plataforma; por ejemplo: `MD2`, `MD5`, `SHA-1`,
  `SHA-256`, `SHA-384`, `SHA-512`.

#### Método setMissingValueGraphicImageName

El método **setMissingValueGraphicImageName** del meta‑proyecto se
utiliza para establecer el nombre de la imagen gráfica de valor
requerido no especificado asociada a todas las propiedades de todas las
entidades del proyecto. La imagen se utiliza para el valor nulo en las
vistas (páginas) de consulta y/o registro. Solo aplica a propiedades
requeridas que puedan tener valor nulo, siempre que no sean propiedades
calculadas o variantes.

El método **setMissingValueGraphicImageName** debe ejecutarse en el
método **configureBuilder** del proyecto maestro y tiene una sola firma,
la cual se describe a continuación.

setMissingValueGraphicImageName(String name)

Establece el nombre de imagen gráfica de valor requerido no especificado
asociada a las propiedades. Su único parámetro es:

- **name**: nombre de imagen gráfica de valor requerido no especificado
  asociada a las propiedades. Puede ser el nombre de un archivo de
  imagen gráfica o el de una clase Font Awesome.

#### Método setNullValueGraphicImageName

El método **setNullValueGraphicImageName** del meta‑proyecto se utiliza
para establecer el nombre de la imagen gráfica de valor no especificado
asociada a todas las propiedades de todas las entidades del proyecto. La
imagen de la propiedad se utiliza para resaltar su valor en las vistas
(páginas) de consulta y/o registro. No aplica a propiedades que tengan
definida una expresión establecida con el método
**setGraphicImageNameExpression** o con
**setGraphicImageFontAwesomeClassNameExpression**; en caso de ser
necesario, esas expresiones deberían especificar la imagen gráfica de
posibles valores y también de valor no especificado.

El método **setNullValueGraphicImageName** debe ejecutarse en el método
**configureBuilder** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setNullValueGraphicImageName(String name)

Establece el nombre de imagen gráfica de valor no especificado asociada
a las propiedades. Su único parámetro es:

- **name**: nombre de imagen gráfica de valor no especificado asociada a
  las propiedades. Puede ser el nombre de un archivo de imagen gráfica o
  el de una clase Font Awesome.

#### Método setUnnecessaryValueGraphicImageName

El método **setUnnecessaryValueGraphicImageName** del meta‑proyecto se
utiliza para establecer el nombre de la imagen gráfica de valor
innecesario (no aplicable) asociada a todas las propiedades de todas las
entidades del proyecto. La imagen de la propiedad se utiliza para
resaltar su valor en las vistas (páginas) de consulta y/o tabular. Solo
aplica a propiedades que tengan un filtro de presentación (vea el método
[setRenderingFilter](meta-programacion-operaciones#método-setrenderingfilter)).

El método **setUnnecessaryValueGraphicImageName** debe ejecutarse en el
método **configureBuilder** del proyecto maestro y tiene una sola firma,
la cual se describe a continuación.

setUnnecessaryValueGraphicImageName(String name)

Establece el nombre de imagen gráfica de valor innecesario (no
aplicable) asociada a las propiedades. Su único parámetro es:

- **name**: nombre de imagen gráfica de valor innecesario (no aplicable)
  asociada a las propiedades. Puede ser el nombre de un archivo de
  imagen gráfica o el de una clase Font Awesome.

#### Método setOperatingSystemShellKeepTempFiles

El método **setOperatingSystemShellKeepTempFiles** del meta‑proyecto se
utiliza para especificar si los procesos nativos del sistema operativo
conservan o eliminan sus archivos temporales al finalizar. El valor
predeterminado de esta propiedad es `true` en ambientes de desarrollo y
pruebas, y `false` en los demás ambientes.

Si utiliza el generador jee2, el valor establecido con este método se
usa para dar valor a la variable de ambiente
OPERATING_SYSTEM_SHELL_KEEP_TEMP_FILES, la cual a su vez se usa al
configurar el servidor de aplicaciones para dar valor a la propiedad de
sistema ***alias***.operating.system.shell.keep.temp.files, donde
***alias*** corresponde al alias del proyecto generado.

El método **setOperatingSystemShellKeepTempFiles** debe ejecutarse en el
método **configureGenerator** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setOperatingSystemShellKeepTempFiles(boolean keep)

Especifica si los procesos nativos del sistema operativo conservan o
eliminan sus archivos temporales al finalizar. Su único parámetro es:

- **keep**: `true`, si los procesos nativos del sistema operativo deben
  conservar sus archivos temporales al finalizar; de lo contrario
  `false`.

#### Método setPdfElectronicSignatureEnabledEnabled

El método **setPdfElectronicSignatureEnabledEnabled** del meta‑proyecto
se utiliza para especificar si se agrega, o no, una firma electrónica a
los archivos PDF que producen las operaciones de negocio para generar
informes; Para que la aplicación generada pueda firmar electrónicamente
los archivos PDF que produce es necesario configurar el servidor de
aplicaciones en el que se ejecuta, como se explica en la sección [Firma
electrónica de los archivos PDF
generados](meta-programacion-apendices#firma-electrónica-de-los-archivos-pdf-generados).

El método **setPdfElectronicSignatureEnabledEnabled** debe ejecutarse en
el método **configureGenerator** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setPdfElectronicSignatureEnabledEnabled(boolean enabled)

Especifica si se agrega, o no, una firma electrónica a los archivos PDF
que producen las operaciones de negocio para generar informes. Su único
parámetro es:

- **enabled**: `true`, si se agrega, o no, una firma electrónica a los
  archivos PDF que producen las operaciones de negocio para generar
  informes; de lo contrario `false`.

#### Método setPlantUMLEnabled

El método **setPlantUMLEnabled** del meta‑proyecto se utiliza para
especificar si el proyecto generado incluye, o no, componentes para
generar diagramas UML. El valor predeterminado de esta propiedad es true
(si se incluyen componentes para generar diagramas UML).

El método **setPlantUMLEnabled** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setPlantUMLEnabled(boolean enabled)

Especifica si el proyecto generado incluye, o no, componentes para
generar diagramas UML. Su único parámetro es:

- **enabled**: `true`, si el proyecto generado incluye, o no,
  componentes para generar diagramas UML; de lo contrario `false`.

#### Método setProjectAssignNewPasswordEnabled

El método **setProjectAssignNewPasswordEnabled** del meta‑proyecto se
utiliza para especificar si el proyecto generado debe tener habilitada,
o no, la función de asignación de contraseñas de usuario. Esa función
permite, a los usuarios debidamente autorizados, asignar una nueva
contraseña a otro usuario, sin tener que conocer la contraseña actual.
Esta propiedad es utilizada solo si el tipo de dominio de seguridad del
proyecto es JDBC, en cuyo caso su valor predeterminado es `true`
(función habilitada).

El método **setProjectAssignNewPasswordEnabled** debe ejecutarse en el
método **configureGenerator** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setProjectAssignNewPasswordEnabled(boolean enabled)

Especifica si el proyecto generado debe tener habilitada, o no, la
función de asignación de contraseñas de usuario. Su único parámetro es:

- **enabled**: `true`, si el proyecto generado debe tener habilitada la
  función de asignación de contraseñas de usuario; de lo contrario
  `false`.

#### Método setProjectChangeForgottenPasswordEnabled

El método **setProjectChangeForgottenPasswordEnabled** del meta‑proyecto
se utiliza para especificar si el proyecto generado debe tener
habilitada, o no, la función de cambio de contraseñas olvidadas. Esa
función permite, a cada usuario que tenga registrada una cuenta de
correo electrónico, cambiar su propia contraseña, sin tener que recordar
su contraseña actual; para ello requiere acceso a algún servidor de
correo electrónico a través de Internet. Esta propiedad es utilizada
solo si el tipo de dominio de seguridad del proyecto es JDBC, en cuyo
caso su valor predeterminado es `true` (función habilitada).

El método **setProjectChangeForgottenPasswordEnabled** debe ejecutarse
en el método **configureGenerator** del proyecto maestro y tiene una
sola firma, la cual se describe a continuación.

setProjectChangeForgottenPasswordEnabled(boolean enabled)

Especifica si el proyecto generado debe tener habilitada, o no, la
función de cambio de contraseñas olvidadas. Su único parámetro es:

- **enabled**: `true`, si el proyecto generado debe tener habilitada la
  función de cambio de contraseñas olvidadas; de lo contrario `false`.

#### Método setProjectChangeForgottenPasswordTimeout

El método **setProjectChangeForgottenPasswordTimeout** del meta‑proyecto
se utiliza para especificar el tiempo de espera, expresado en minutos,
de la función de cambio de contraseñas olvidadas. El tiempo de espera
predeterminado es de 2 minutos.

El método **setProjectChangeForgottenPasswordTimeout** debe ejecutarse
en el método **configureGenerator** del proyecto maestro y tiene una
sola firma, la cual se describe a continuación.

setProjectChangeForgottenPasswordTimeout(int timeout)

Especifica el tiempo de espera de la función de cambio de contraseñas
olvidadas. Su único parámetro es:

- **timeout**: tiempo de espera, expresado en minutos. Debe ser un
  número entre 1 y 10. Si es menor que 1 se utiliza 1; si es mayor que
  10 se utiliza 10.

#### Método setProjectChangeOwnPasswordEnabled

El método **setProjectChangeOwnPasswordEnabled** del meta‑proyecto se
utiliza para especificar si el proyecto generado debe tener habilitada,
o no, la función de cambio de contraseña del propio usuario. Esa función
permite a cada usuario cambiar su propia contraseña, pero solo si
recuerda su contraseña actual. Esta propiedad es utilizada solo si el
tipo de dominio de seguridad del proyecto es JDBC, en cuyo caso su valor
predeterminado es `true` (función habilitada).

El método **setProjectChangeOwnPasswordEnabled** debe ejecutarse en el
método **configureGenerator** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setProjectChangeOwnPasswordEnabled(boolean enabled)

Especifica si el proyecto generado debe tener habilitada, o no, la
función de cambio de contraseña del propio usuario. Su único parámetro
es:

- **enabled**: `true`, si el proyecto generado debe tener habilitada la
  función de cambio de contraseña del propio usuario; de lo contrario
  `false`.

#### Método setProjectChangeOwnEmailEnabled

El método **setProjectChangeOwnEmailEnabled** del meta‑proyecto se
utiliza para especificar si el proyecto generado debe tener habilitada,
o no, la función de cambio de correos electrónicos del propio usuario.
Esa función permite a cada usuario cambiar su propio correo electrónico.
Su valor predeterminado es `true` (función habilitada).
<u>Ocasionalmente se exigirá una prueba de presencia (verificación de
usuario) usando una passkey; en esas ocasiones, si el usuario no dispone
de una passkey no podrá ejecutar la operación</u>.

El método **setProjectChangeOwnEmailEnabled** debe ejecutarse en el
método **configureGenerator** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setProjectChangeOwnEmailEnabled(boolean enabled)

Especifica si el proyecto generado debe tener habilitada, o no, la
función de cambio de correos electrónicos del propio usuario. Su único
parámetro es:

- **enabled**: `true`, si el proyecto generado debe tener habilitada la
  función de cambio de correos electrónicos del propio usuario; de lo
  contrario `false`.

#### Método setProjectChangeOwnPhoneEnabled

El método **setProjectChangeOwnPhoneEnabled** del meta‑proyecto se
utiliza para especificar si el proyecto generado debe tener habilitada,
o no, la función de cambio de números telefónicos del propio usuario.
Esa función permite a cada usuario cambiar sus propio número telefónico.
Su valor predeterminado es `true` (función habilitada).
<u>Ocasionalmente se exigirá una prueba de presencia (verificación de
usuario) usando una passkey; en esas ocasiones, si el usuario no dispone
de una passkey no podrá ejecutar la operación</u>.

El método **setProjectChangeOwnPhoneEnabled** debe ejecutarse en el
método **configureGenerator** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setProjectChangeOwnPhoneEnabled(boolean enabled)

Especifica si el proyecto generado debe tener habilitada, o no, la
función de cambio de números telefónicos del propio usuario. Su único
parámetro es:

- **enabled**: `true`, si el proyecto generado debe tener habilitada la
  función de cambio de números telefónicos del propio usuario; de lo
  contrario `false`.

#### Método setProjectChangeOwnCalendarEnabled

El método **setProjectChangeOwnCalendarEnabled** del meta‑proyecto se
utiliza para especificar si el proyecto generado debe tener habilitada,
o no, la función de cambio de calendario del propio usuario. Esa función
permite a cada usuario cambiar sus propio calendario. Su valor
predeterminado es `true` (función habilitada).

El método **setProjectChangeOwnCalendarEnabled** debe ejecutarse en el
método **configureGenerator** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setProjectChangeOwnCalendarEnabled(boolean enabled)

Especifica si el proyecto generado debe tener habilitada, o no, la
función de cambio de calendario del propio usuario. Su único parámetro
es:

- **enabled**: `true`, si el proyecto generado debe tener habilitada la
  función de cambio de calendario del propio usuario; de lo contrario
  `false`.

#### Método setProjectChangeOwnPasskeyEnabled

El método **setProjectChangeOwnPasskeyEnabled** del meta‑proyecto se
utiliza para especificar si el proyecto generado debe tener habilitada,
o no, la función de registro de passkeys del propio usuario. Esa función
permite a cada usuario crear un passkey que le permita autenticación sin
contraseña. Esta propiedad es utilizada solo si la función de
autenticación con passkeys está habilitada, en cuyo caso su valor
predeterminado es `true` (función habilitada).

El método **setProjectChangeOwnPasskeyEnabled** debe ejecutarse en el
método **configureGenerator** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setProjectChangeOwnPasskeyEnabled(boolean enabled)

Especifica si el proyecto generado debe tener habilitada, o no, la
función de registro de passkeys del propio usuario. Su único parámetro
es:

- **enabled**: `true`, si el proyecto generado debe tener habilitada la
  función de registro de passkeys del propio usuario; de lo contrario
  `false`.

#### Método setProjectChangeOwn2FAMethodEnabled

El método **setProjectChangeOwn2FAMethodEnabled** del meta‑proyecto se
utiliza para especificar si el proyecto generado debe tener habilitada,
o no, la función de registro del método de autenticación de dos factores
(2FA) del propio usuario. Esa función permite a cada usuario cambiar su
método 2FA. Su valor predeterminado es `true` (función habilitada).
<u>Ocasionalmente se exigirá una prueba de presencia (verificación de
usuario) usando una passkey; en esas ocasiones, si el usuario no dispone
de una passkey no podrá ejecutar la operación</u>.

Los métodos posibles son: **Ninguno**, **Correo Electrónico**, **Mensaje
de Texto** y **Autenticador de Google**. Dependiendo de la configuración
de la aplicación, solo algunas de las opciones estarán disponibles.
Además, para seleccionar **Correo Electrónico**, el usuario debe tener
una cuenta de correo electrónico registrada en la aplicación; para
**Mensaje de Texto**, un número de teléfono móvil. capaz de recibir
mensajes SMS. registrado en la aplicación; y para **Autenticador de
Google**, un dispositivo en el cual tenga instalada la aplicación
[Google
Authenticator](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2&hl=es).

Al seleccionar **Autenticador de Google**, si la cuenta del usuario aún
no está inscrita en el Autenticador de Google, la aplicación mostrará un
código QR en la pantalla. El usuario debe escanear ese código con Google
Authenticator en su dispositivo, lo que inscribe su cuenta mediante una
clave secreta. Luego, debe ingresar el código de 6 dígitos que aparece
en Google Authenticator para confirmar que la inscripción fue exitosa.
En caso de que sea necesario anular una inscripción previa, por ejemplo,
por pérdida de un dispositivo que no tenía la sincronización con su
Cuenta de Google activada, debe cambiar el método de autenticación a
**Ninguno**. Solo después de anular la anterior podrá realizar una nueva
inscripción.

El método **setProjectChangeOwn2FAMethodEnabled** debe ejecutarse en el
método **configureGenerator** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setProjectChangeOwn2FAMethodEnabled(boolean enabled)

Especifica si el proyecto generado debe tener habilitada, o no, la
función de registro del método de autenticación de dos factores (2FA)
del propio usuario. Su único parámetro es:

- **enabled**: `true`, si el proyecto generado debe tener habilitada la
  función de registro del método 2FA del propio usuario; de lo contrario
  `false`.

#### Método setProjectPasskeyLoginEnabled

El método **setProjectPasskeyLoginEnabled** del meta‑proyecto se utiliza
para especificar si el proyecto generado debe tener habilitada, o no, la
función de autenticación con passkeys. Esa función permite a cada
usuario utilizar un passkey para autenticación sin contraseña. Su valor
predeterminado es `true` (función habilitada).

El método **setProjectPasskeyLoginEnabled** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setProjectPasskeyLoginEnabled(boolean enabled)

Especifica si el proyecto generado debe tener habilitada, o no, la
función de autenticación con passkeys. Su único parámetro es:

- **enabled**: `true`, si el proyecto generado debe tener habilitada la
  función de autenticación con passkeys; de lo contrario `false`.

##### *Configuración del Servidor de Aplicaciones*

Opcionalmente, se puede definir la propiedad del sistema
**passkey.log.in.timeout** en el archivo de configuración del servidor
de aplicaciones. El valor de esta propiedad determina el tiempo de
espera (timeout) de conexión al servidor de autenticación, expresado en
segundos. Su valor por omisión es de 60 segundos.

#### Método setProjectFilterSnippetPath

El método **setProjectFilterSnippetPath** del meta‑proyecto se utiliza
para especificar la ruta del snippet predeterminado en las vistas de las
entidades que incluyen un snippet para suministrar criterios de búsqueda
(vea el elemento **quickFilter** de la anotación
[EntityTableView](meta-programacion-entidades-parte-1#anotación-entitytableview)).

El método **setProjectFilterSnippetPath** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setProjectFilterSnippetPath(String path)

Especifica el snippet predeterminado para suministrar criterios de
búsqueda. Su único parámetro es:

- **path**: especifica la ruta y el nombre del snippet predeterminado
  para suministrar criterios de búsqueda en las vistas (páginas) de
  consulta y registro tabular de la entidad. Se puede utilizar el
  snippet genérico `QUICK_FILTER_SNIPPET` o algún otro snippet agregado
  al proyecto generado. Los snippets se deben agregar en el
  subdirectorio `resources/snippets/custom-made` del directorio
  `src/main/webapp` del módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de **path** no comienza
  por `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de **path** no termina con `.xhtml`, ese sufijo se le agrega
  automáticamente.

#### Método setProjectMailingEnabled

El método **setProjectMailingEnabled** del meta‑proyecto se utiliza para
especificar si el proyecto generado incluye, o no, características que
requieren acceso a un servidor de correo electrónico (e-mail) para su
funcionamiento (por ejemplo, si las notificaciones de tareas se envían,
o no, por correo electrónico). El valor predeterminado de esta propiedad
es `false` (no se incluyen características que requieren acceso a un
servidor de correo electrónico).

Si utiliza el generador jee2, el valor establecido con este método se
usa para dar valor a la variable de ambiente PROJECT_MAILING_ENABLED, la
cual a su vez se usa al configurar el servidor de aplicaciones para dar
valor a la propiedad de sistema ***alias***.project.mailing, donde
***alias*** corresponde al alias del proyecto generado.

El método **setProjectMailingEnabled** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setProjectMailingEnabled(boolean enabled)

Especifica si el proyecto generado incluye, o no, características que
requieren acceso a un servidor de correo electrónico. Su único parámetro
es:

- **enabled**: `true`, si el proyecto generado incluye características
  que requieren acceso a un servidor de correo electrónico; de lo
  contrario `false`.

#### Método setProjectTextingEnabled

El método **setProjectTextingEnabled** del meta‑proyecto se utiliza para
especificar si el proyecto generado incluye, o no, características que
requieren acceso a un servidor de mensajería de texto (SMS) para su
funcionamiento (por ejemplo, si las notificaciones de tareas se envían,
o no, por SMS). El valor predeterminado de esta propiedad es `false` (no
se incluyen características que requieren acceso a un servidor de SMS).

Si utiliza el generador jee2, el valor establecido con este método se
usa para dar valor a la variable de ambiente PROJECT_TEXTING_ENABLED, la
cual a su vez se usa al configurar el servidor de aplicaciones para dar
valor a la propiedad de sistema ***alias***.project.texting, donde
***alias*** corresponde al alias del proyecto generado.

El método **setProjectTextingEnabled** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setProjectTextingEnabled(boolean enabled)

Especifica si el proyecto generado incluye, o no, características que
requieren acceso a un servidor de SMS. Su único parámetro es:

- **enabled**: `true`, si el proyecto generado incluye características
  que requieren acceso a un servidor de SMS; de lo contrario `false`.

#### Método setProjectStage

El método **setProjectStage** del meta‑proyecto se utiliza para
especificar la etapa en la que se encuentra el proyecto generado. El
valor puede ser cualquiera de los elementos de la enumeración
`ProjectStage`, es decir: DEVELOPMENT, TESTING, ACCEPTANCE o PRODUCTION.
El valor predeterminado de esta propiedad es DEVELOPMENT.

Si utiliza el generador jee2, el valor establecido con este método se
usa para dar valor a la variable de ambiente PROJECT_STAGE, la cual a su
vez se usa al configurar el servidor de aplicaciones para dar valor a la
propiedad de sistema ***alias***.project.stage, donde ***alias***
corresponde al alias del proyecto generado.

El método **setProjectStage** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setProjectStage(ProjectStage stage)

Especifica la etapa en la que se encuentra el proyecto generado. Su
único parámetro es:

- **stage** {DEVELOPMENT, TESTING, ACCEPTANCE, PRODUCTION}: etapa en la
  que se encuentra el proyecto generado, Desarrollo, Pruebas, Pruebas de
  Aceptación y Producción, respectivamente.

#### Método setProjectRecaptchaEnabled

El método **setProjectRecaptchaEnabled** del meta‑proyecto se utiliza
para especificar si el proyecto generado utiliza, o no, [Google
reCAPTCHA](https://www.google.com/recaptcha/intro/index.html). El valor
predeterminado de esta propiedad es `false` (no se utiliza Google
reCAPTCHA). Consulte el capítulo **Uso de Google reCAPTCHA** del
documento [Uso de Servicios en la Nube](#UsoServiciosNube).

Si utiliza el generador jee2, el valor establecido con este método se
usa para dar valor a la variable de ambiente PROJECT_RECAPTCHA_ENABLED,
la cual a su vez se usa al configurar el servidor de aplicaciones para
dar valor a la propiedad de sistema ***alias***.project.recaptcha, donde
***alias*** corresponde al alias del proyecto generado.

El método **setProjectRecaptchaEnabled** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setProjectRecaptchaEnabled(boolean enabled)

Especifica si el proyecto generado utiliza, o no, Google reCAPTCHA. Su
único parámetro es:

- **enabled**: `true`, si el proyecto generado utiliza Google reCAPTCHA;
  de lo contrario `false`.

#### Método setProjectRecaptchaSiteVerificationEnabled

El método **setProjectRecaptchaSiteVerificationEnabled** del
meta‑proyecto se utiliza para especificar si el proyecto generado debe o
no hacer la verificación del servidor cuando utiliza [Google
reCAPTCHA](https://www.google.com/recaptcha/intro/index.html). El valor
predeterminado de esta propiedad es `false` (no se debe hacer la
verificación del servidor). Consulte el capítulo **Uso de Google
reCAPTCHA** del documento [Uso de Servicios en la
Nube](#UsoServiciosNube).

Si utiliza el generador jee2, el valor establecido con este método se
usa para dar valor a la variable de ambiente
PROJECT_RECAPTCHA_SITE_VERIFICATION_ENABLED, la cual a su vez se usa al
configurar el servidor de aplicaciones para dar valor a la propiedad de
sistema ***alias***.project.recaptcha.site.verification, donde
***alias*** corresponde al alias del proyecto generado.

El método **setProjectRecaptchaSiteVerificationEnabled** debe ejecutarse
en el método **configureGenerator** del proyecto maestro y tiene una
sola firma, la cual se describe a continuación.

setProjectRecaptchaSiteVerificationEnabled(boolean enabled)

Especifica si el proyecto generado debe o no hacer la verificación del
servidor cuando utiliza Google reCAPTCHA. Su único parámetro es:

- **enabled**: `true`, si el proyecto generado debe hacer la
  verificación del servidor cuando utiliza Google reCAPTCHA; de lo
  contrario `false`.

#### Método setReporterShellEnabled

El método **setReporterShellEnabled** del meta‑proyecto se utiliza para
especificar si el proyecto generado puede utilizar, o no, procesos
nativos del sistema operativo para generar informes. El valor
predeterminado de esta propiedad es `false` (no se pueden utilizar
procesos nativos).

Si utiliza el generador jee2, el valor establecido con este método se
usa para dar valor a la variable de ambiente REPORTER_SHELL_ENABLED, la
cual a su vez se usa al configurar el servidor de aplicaciones para dar
valor a la propiedad de sistema ***alias***.reporter.shell, donde
***alias*** corresponde al alias del proyecto generado.

Tal como se menciona en la sección **Configuración de proyectos
generados con jee2** de la [Guía de Instalación](#GuiaInstalacionLinux),
para generar informes con procesos nativos del sistema operativo, podría
ser necesario ajustar el valor de la variable REPORTER_CLASSPATH en los
scripts **variables-java** (**.bat** y **.sh**). En esos scripts se
asigna el valor de la variable CLASSPATH a REPORTER_CLASSPATH. El valor
de CLASSPATH lo establecen otros scripts. CLASSPATH incluye, en orden
alfabético, los archivos .jar de las dependencias de la librería
***alias‑*lib‑dir** de la aplicación ***alias‑*add‑ons** (donde
***alias*** corresponde al alias del proyecto generado). Entre las
dependencias de ***alias‑*lib‑dir** está la librería ***alias‑*lib** de
la aplicación empresarial y, por transitividad, todas las dependencias
de ***alias‑*lib**; por lo tanto, se debe construir (build) el proyecto
***alias‑*add‑ons** después de modificar la lista de dependencias de
***alias‑*lib‑dir** y/o de ***alias‑*lib**. De ser necesario agregar
archivos .jar a CLASSPATH, se deben agregar las correspondientes
dependencias a ***alias‑*lib‑dir**, utilizando el método
[addProjectDependency](#método-addprojectdependency). Por lo general, no
se requieren ajustes a REPORTER_CLASSPATH, salvo en casos especiales
como, por ejemplo, cuando el orden de los .jar en CLASSPATH no sea
apropiado.

El método **setReporterShellEnabled** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setReporterShellEnabled(boolean enabled)

Especifica si el proyecto generado utiliza, o no, procesos nativos del
sistema operativo para generar informes. Su único parámetro es:

- **enabled**: `true`, si el proyecto generado utiliza procesos nativos
  del sistema operativo; de lo contrario `false`.

#### Método setRequestClientCertificateEnabled

El método **setRequestClientCertificateEnabled** del meta‑proyecto se
utiliza para especificar si el servidor solicita (pero no exige) un
certificado digital en el protocolo SSL/TLS y, en consecuencia,
habilitar el [Gestor Contextual de Certificados de
Cliente](meta-programacion-apendices#apéndice-7-gestor-contextual-de-certificados-de-cliente); La
respuesta del método debe reflejar la configuración del servidor de
aplicaciones, de modo que la aplicación se comporte de manera coherente
con la política de autenticación del servidor.

El método **setRequestClientCertificateEnabled** debe ejecutarse en el
método **configureGenerator** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setRequestClientCertificateEnabled(boolean enabled)

Especifica si el servidor solicita (pero no exige) un certificado
digital en el protocolo SSL/TLS. Su único parámetro es:

- **enabled**: `true`, si el servidor solicita (pero no exige) un
  certificado digital en el protocolo SSL/TLS; de lo contrario `false`.

#### Método setRequireClientCertificateEnabled

El método **setRequireClientCertificateEnabled** del meta‑proyecto se
utiliza para especificar si el servidor exige un certificado digital en
el protocolo SSL/TLS y, en consecuencia, habilitar el [Gestor Contextual
de Certificados de
Cliente](meta-programacion-apendices#apéndice-7-gestor-contextual-de-certificados-de-cliente); La
respuesta del método debe reflejar la configuración del servidor de
aplicaciones, de modo que la aplicación se comporte de manera coherente
con la política de autenticación del servidor.

El método **setRequireClientCertificateEnabled** debe ejecutarse en el
método **configureGenerator** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setRequireClientCertificateEnabled(boolean enabled)

Especifica si el servidor exige un certificado digital en el protocolo
SSL/TLS. Su único parámetro es:

- **enabled**: `true`, si el servidor exige un certificado digital en el
  protocolo SSL/TLS; de lo contrario `false`.

#### Método setValidClientCertificateSubFor2FAEnabled

El método **setValidClientCertificateSubFor2FAEnabled** del
meta‑proyecto se utiliza para especificar si la aplicación puede omitir
la segunda fase de autenticación (2FA) cuando se presentó un certificado
digital válido.

El método **setValidClientCertificateSubFor2FAEnabled** debe ejecutarse
en el método **configureGenerator** del proyecto maestro y tiene una
sola firma, la cual se describe a continuación.

setValidClientCertificateSubFor2FAEnabled(boolean enabled)

Especifica si la aplicación puede omitir la segunda fase de
autenticación (2FA) cuando se presentó un certificado digital válido. Su
único parámetro es:

- **enabled**: `true`, si la aplicación puede omitir la segunda fase de
  autenticación (2FA) cuando se presentó un certificado digital válido;
  de lo contrario `false`.

#### Método setClientCertificateLoggingEnabled

El método **setClientCertificateLoggingEnabled** del meta‑proyecto se
utiliza para especificar si la aplicación puede escribir trazas de
certificados de cliente en el log del servidor de aplicaciones.

El método **setClientCertificateLoggingEnabled** debe ejecutarse en el
método **configureGenerator** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setClientCertificateLoggingEnabled(boolean enabled)

Especifica si la aplicación puede escribir trazas de certificados de
cliente en el log del servidor de aplicaciones. Su único parámetro es:

- **enabled**: `true`, si la aplicación puede escribir trazas de
  certificados de cliente en el log del servidor de aplicaciones; de lo
  contrario `false`.

#### Método setRoleBasedAccessControllerName

El método **setRoleBasedAccessControllerName** del meta‑proyecto se
utiliza para establecer el nombre del controlador de seguridad del
proyecto. El valor predeterminado de esta propiedad es el alias del
proyecto.

Si utiliza el generador jee2, el valor establecido con este método se
usa para dar valor a la variable de ambiente RBAC_ROLE_USER_SOURCE, la
cual a su vez se usa al configurar el servidor de aplicaciones para dar
valor a la propiedad de sistema ***alias***.rbac.role.user.source, donde
***alias*** corresponde al alias del proyecto generado.

El método **setRoleBasedAccessControllerName** debe ejecutarse en el
método **configureGenerator** del proyecto maestro y tiene varias
firmas, las cuales se describen a continuación.

setRoleBasedAccessControllerName(String roleBasedAccessControllerName)

Establece el nombre del controlador de seguridad del proyecto. Su único
parámetro es:

- **roleBasedAccessControllerName**: nombre del controlador de seguridad
  del proyecto. Especifique LDAP, si el controlador de seguridad del
  proyecto cumple el protocolo LDAP (Lightweight Directory Access
  Protocol) y desea que el controlador, además de la autenticación,
  también controle la asignación de los roles de los usuarios.
  Especifique el alias del proyecto si el controlador de seguridad del
  proyecto es un controlador de base de datos, o si desea que el
  controlador LDAP solamente controle la autenticación, y la aplicación
  controle la asignación de los roles de los usuarios con la información
  almacenada en su base de datos.

setRoleBasedAccessControllerName(SecurityRealmType securityRealmType)

Establece el nombre del controlador de seguridad del proyecto. Su único
parámetro es:

- **securityRealmType** {JDBC, LDAP}: elemento de la enumeración
  **SecurityRealmType** que corresponde al tipo de dominio de seguridad
  del proyecto. Especifique LDAP, si el controlador de seguridad del
  proyecto cumple el protocolo LDAP (Lightweight Directory Access
  Protocol) y desea que el controlador, además de la autenticación,
  también controle la asignación de los roles de los usuarios.
  Especifique JDBC (Java Database Connectivity) si el controlador de
  seguridad del proyecto es un controlador de base de datos, o si desea
  que el controlador LDAP solamente controle la autenticación, y la
  aplicación controle la asignación de los roles de los usuarios con la
  información almacenada en su base de datos.

#### Método setRoleCodePrefix

El método **setRoleCodePrefix** del meta‑proyecto se utiliza para
establecer el prefijo de código de rol del controlador de seguridad del
proyecto. Esta propiedad solo se utiliza si el controlador de seguridad
del proyecto cumple el protocolo LDAP. El prefijo de código de rol se
antepone a los códigos de los roles definidos en la aplicación para
determinar los correspondientes códigos en el directorio LDAP. Dado que
esta propiedad no tiene valor predeterminado, si no se establece su
valor, el código de cada rol en el directorio LDAP debe ser igual al
código definido en la aplicación.

Si utiliza el generador jee2, el valor establecido con este método se
usa para dar valor a la variable de ambiente RBAC_ROLE_CODE_PREFIX, la
cual a su vez se usa al configurar el servidor de aplicaciones para dar
valor a la propiedad de sistema ***alias***.rbac.role.code.prefix, donde
***alias*** corresponde al alias del proyecto generado.

El método **setRoleCodePrefix** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setRoleCodePrefix(String roleCodePrefix)

Establece el prefijo de código de rol del controlador de seguridad del
proyecto. Su único parámetro es:

- **roleCodePrefix**: prefijo de código de rol del controlador de
  seguridad del proyecto.

#### Método setRoleWebAppDissociationAllowed

El método **setRoleWebAppDissociationAllowed** del meta‑proyecto se
utiliza para especificar si se deben incluir componentes que permitan
disociar roles y aplicaciones Web en el módulo de Control de Acceso del
proyecto generado. De manera predeterminada, todos los roles están
asociados con todas las aplicaciones. Si hubiese roles que no deban ser
utilizados por algunas aplicaciones, sería necesario disociar esos roles
de esas aplicaciones. Por lo general, este método se utiliza solamente
en proyectos maestros que generan un módulo de Control de Acceso
compartido por múltiples aplicaciones.

El método **setRoleWebAppDissociationAllowed** debe ejecutarse en el
método **configureBuilder** del proyecto maestro y tiene una sola firma,
la cual se describe a continuación.

setRoleWebAppDissociationAllowed(boolean allowed)

Su único parámetro es:

- **allowed**: `true` incluir componentes para disociar roles y
  aplicaciones Web; de lo contrario, `false`.

#### Método setSecurityRealmType

El método **setSecurityRealmType** del meta‑proyecto se utiliza para
establecer el tipo de dominio de seguridad del proyecto. El valor
predeterminado de esta propiedad es JDBC.

El método **setSecurityRealmType** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setSecurityRealmType(SecurityRealmType securityRealmType)

Establece el tipo de dominio de seguridad del proyecto. Su único
parámetro es:

- **securityRealmType** {JDBC, LDAP}: elemento de la enumeración
  **SecurityRealmType** que corresponde al tipo de dominio de seguridad
  del proyecto. Especifique JDBC (Java Database Connectivity) si el
  controlador de seguridad del proyecto es un controlador de base de
  datos. Especifique LDAP si el controlador de seguridad del proyecto
  cumple el protocolo LDAP (Lightweight Directory Access Protocol).

#### Método setSqlAgentShellEnabled

El método **setSqlAgentShellEnabled** del meta‑proyecto se utiliza para
especificar si el proyecto generado puede utilizar, o no, procesos
nativos del sistema operativo para ejecutar procedimientos almacenados
en la base de datos. El valor predeterminado de esta propiedad es `true`
(se pueden utilizar procesos nativos).

Si utiliza el generador jee2, el valor establecido con este método se
usa para dar valor a la variable de ambiente SQLAGENT_SHELL_ENABLED, la
cual a su vez se usa al configurar el servidor de aplicaciones para dar
valor a la propiedad de sistema ***alias***.sqlagent.shell, donde
***alias*** corresponde al alias del proyecto generado.

El método **setSqlAgentShellEnabled** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setSqlAgentShellEnabled(boolean enabled)

Especifica si el proyecto generado utiliza, o no, procesos nativos del
sistema operativo para ejecutar procedimientos almacenados en la base de
datos. Su único parámetro es:

- **enabled**: `true`, si el proyecto generado utiliza procesos nativos
  del sistema operativo; de lo contrario `false`.

**ADVERTENCIA**: El servidor de base de datos puede no estar instalado
en el mismo computador que el servidor de aplicaciones. En esos casos,
al habilitar la ejecución de procedimientos almacenados mediante
procesos nativos del sistema operativo, es necesario instalar y
configurar el Cliente de la base de datos en el computador donde esté
instalado el servidor de aplicaciones. Esto se debe a que los procesos
nativos utilizan localmente utilitarios como **sqlplus** o **psql** para
conectarse y ejecutar los procedimientos almacenados en la base de datos
remota.

#### Método setSupportedLocales

El método **setSupportedLocales** del meta‑proyecto se utiliza para
establecer la lista de objetos Locale que serán generados en el
proyecto. Un objeto Locale representa una o región geográfica, política,
cultural, etc. Un objeto Locale determina, entre otras cosas, el idioma
del archivo de recursos y el formato predeterminado de fecha y hora.

Se genera un archivo de recursos para cada configuración regional
soportada. En caso de que el archivo de recursos para el idioma
seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto. La configuración
regional del archivo de recursos por defecto se especifica con el
[método setLocale](#método-setlocale).

El método **setSupportedLocales** debe ejecutarse en el método
**configureBuilder** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setSupportedLocales(Locale... locales)

Establece la lista de objetos Locale del proyecto. Su único parámetro
es:

- **locales**: configuraciones regionales soportadas por el proyecto.

**Notas:**

- Si no se ejecuta este método, la lista solo contendrá el objeto Locale
  predeterminado del proyecto (vea [Método
  setLocale](#método-setlocale)).

- Actualmente solo permite especificar los objetos Locale
  correspondientes a inglés y español, lo cual se puede hacer con las
  constantes `ENGLISH` y `SPANISH`, respectivamente. Por ejemplo:
  `setSupportedLocales(ENGLISH, SPANISH);`

#### Método setTheme

El método **setTheme** del meta‑proyecto se utiliza para especificar el
nombre del tema de interfaz gráfica del proyecto generado. El valor
predeterminado de esta propiedad es `saga` (campo `SAGA` de la clase
`PrimeFacesThemes`).

El método **setTheme** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setTheme(String theme)

Especifica el nombre del tema de interfaz gráfica del proyecto generado.
Su único parámetro es:

- **theme**: nombre del tema de interfaz gráfica; si el proyecto
  generado permite cambiar el tema (vea el método
  [setThemeSwitchingEnabled](#método-setthemeswitchingenabled)), este
  será el nombre del tema inicial. Puede utilizar como argumento alguno
  de los campos definidos en la clase `PrimeFacesThemes`.

Alternativamente, el nombre del tema se puede especificar en la
propiedad `primefaces.theme` del archivo **private.properties**, el cual
se procesa mediante el método
[loadPrivateProperties](#método-loadprivateproperties).

**Nota**: Si no está disponible en el repositorio central de Maven,
deberá instalar el jar que contiene el tema de interfaz gráfica en su
repositorio local, siguiendo las instrucciones descritas en las guías de
Maven
(<https://maven.apache.org/guides/mini/guide-3rd-party-jars-local.html>);
así ocurre con los temas
[Premium](https://www.primefaces.org/premium-layouts-and-themes-updated/).

#### Método setThemeArtifactId

El método **setThemeArtifactId** del meta‑proyecto se utiliza para
especificar el nombre del artefacto Maven del tema de interfaz gráfica
del proyecto generado. Si el proyecto generado permite cambiar el tema
(vea el método
[setThemeSwitchingEnabled](#método-setthemeswitchingenabled)), el valor
predeterminado de esta propiedad es `all-themes`; de lo contrario, es el
valor especificado mediante el método [setTheme](#método-settheme). Si
el proyecto generado no permite cambiar el tema y no se ejecuta el
método **setTheme**, el valor predeterminado es `saga`.

El método **setThemeArtifactId** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setThemeArtifactId(String artifactId)

Especifica el nombre del artefacto Maven del tema de interfaz gráfica
del proyecto generado. Su único parámetro es:

- **artifactId**: nombre del artefacto Maven del tema de interfaz
  gráfica.

Alternativamente, el nombre del artefacto se puede especificar en la
propiedad `primefaces.theme.artifactId` del archivo
**private.properties**, el cual se procesa mediante el método
[loadPrivateProperties](#método-loadprivateproperties).

**Nota**: Si no está disponible en el repositorio central de Maven,
deberá instalar el jar que contiene el tema de interfaz gráfica en su
repositorio local, siguiendo las instrucciones descritas en las guías de
Maven
(<https://maven.apache.org/guides/mini/guide-3rd-party-jars-local.html>);
así ocurre con los temas
[Premium](https://www.primefaces.org/premium-layouts-and-themes-updated/).

#### Método setThemeGroupId

El método **setThemeGroupId** del meta‑proyecto se utiliza para
especificar el nombre del grupo del artefacto Maven del tema de interfaz
gráfica del proyecto generado. El valor predeterminado de esta propiedad
es `org.primefaces.themes`.

El método **setThemeGroupId** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setThemeGroupId(String groupId)

Especifica el nombre del grupo del artefacto Maven del tema de interfaz
gráfica del proyecto generado. Su único parámetro es:

- **groupId**: nombre del grupo del artefacto Maven del tema de interfaz
  gráfica.

Alternativamente, el nombre del grupo se puede especificar en la
propiedad `primefaces.theme.groupId` del archivo **private.properties**,
el cual se procesa mediante el método
[loadPrivateProperties](#método-loadprivateproperties).

**Nota**: Si no está disponible en el repositorio central de Maven,
deberá instalar el jar que contiene el tema de interfaz gráfica en su
repositorio local, siguiendo las instrucciones descritas en las guías de
Maven
(<https://maven.apache.org/guides/mini/guide-3rd-party-jars-local.html>);
así ocurre con los temas
[Premium](https://www.primefaces.org/premium-layouts-and-themes-updated/).

#### Método setThemeVersion

El método **setThemeVersion** del meta‑proyecto se utiliza para
especificar la versión del artefacto Maven del tema de interfaz gráfica
del proyecto generado. El valor predeterminado de esta propiedad es
`[1.0.10,)` (versión 1.0.10 en adelante).

El método **setThemeVersion** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setThemeVersion(String version)

Especifica la versión del artefacto Maven del tema de interfaz gráfica
del proyecto generado. Su único parámetro es:

- **version**: versión del artefacto Maven del tema de interfaz gráfica.

Alternativamente, la versión del artefacto se puede especificar en la
propiedad `primefaces.theme.version` del archivo **private.properties**,
el cual se procesa mediante el método
[loadPrivateProperties](#método-loadprivateproperties).

**Nota**: Si no está disponible en el repositorio central de Maven,
deberá instalar el jar que contiene el tema de interfaz gráfica en su
repositorio local, siguiendo las instrucciones descritas en las guías de
Maven
(<https://maven.apache.org/guides/mini/guide-3rd-party-jars-local.html>);
así ocurre con los temas
[Premium](https://www.primefaces.org/premium-layouts-and-themes-updated/).

#### Método setThemeSwitchingEnabled

El método **setThemeSwitchingEnabled** del meta‑proyecto se utiliza para
especificar si el proyecto generado permite, o no, cambiar el tema de
interfaz gráfica. El valor predeterminado de esta propiedad es `false`
(no permite cambiar el tema).

El método **setThemeSwitchingEnabled** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setThemeSwitchingEnabled(boolean enabled)

Especifica si el proyecto generado permite, o no, cambiar el tema de
interfaz gráfica. Su único parámetro es:

- **enabled**: `true`, si el proyecto generado permite cambiar el tema
  de interfaz gráfica; de lo contrario `false`.

Alternativamente, se puede especificar la propiedad
`primefaces.theme.switching.enabled` del archivo **private.properties**,
el cual se procesa mediante el método
[loadPrivateProperties](#método-loadprivateproperties).

#### Método setThemeDialogWidthSubtrahend

El método **setThemeDialogWidthSubtrahend** del meta‑proyecto se utiliza
para especificar la cantidad de pixeles para ajustar el ancho de
diálogos dinámicos. El valor predeterminado de esta propiedad es 32.

El método **setThemeDialogWidthSubtrahend** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setThemeDialogWidthSubtrahend(int subtrahend)

Especifica la cantidad de pixeles para ajustar el ancho de diálogos
dinámicos. Su único parámetro es:

- **subtrahend**: cantidad de pixeles que se restan del ancho disponible
  para determinar al ancho del diálogo; debe ser un numero entre 0
  y 320. El valor predeterminado es 32.

#### Método setThemeDialogHeightSubtrahend

El método **setThemeDialogHeightSubtrahend** del meta‑proyecto se
utiliza para especificar la cantidad de pixeles para ajustar el alto de
diálogos dinámicos. El valor predeterminado de esta propiedad es 40.

El método **setThemeDialogHeightSubtrahend** debe ejecutarse en el
método **configureGenerator** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setThemeDialogHeightSubtrahend(int subtrahend)

Especifica la cantidad de pixeles para ajustar el alto de diálogos
dinámicos. Su único parámetro es:

- **subtrahend**: cantidad de pixeles que se restan del alto disponible
  para determinar al ancho del diálogo; debe ser un numero entre 0
  y 240. El valor predeterminado es 40.

#### Método setThemeDialogPosition

El método **setThemeDialogPosition** del meta‑proyecto se utiliza para
especificar la posición inicial de diálogos dinámicos. El valor
predeterminado de esta propiedad es CENTER.

El método **setThemeDialogPosition** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setThemeDialogPosition(DialogPosition position)

Especifica la posición inicial de diálogos dinámicos. Su único parámetro
es:

- **position** {CENTER, LEFT, RIGHT, TOP, BOTTOM, LEFT_TOP, LEFT_BOTTOM,
  RIGHT_TOP, RIGHT_BOTTOM}: elemento de la enumeración
  **DialogPosition**. El valor predeterminado es CENTER.

#### Método setThousandSeparator

El método **setThousandSeparator** del meta‑proyecto se utiliza para
establecer el separador de millares para un Locale específico. El
separador de millares es un carácter situado entre los dígitos de la
parte entera de un número para facilitar su lectura, agrupando las
cifras de tres en tres.

El método **setThousandSeparator** es un método estático que debe
ejecutarse en el método **setStaticAttributes** del proyecto maestro;
tiene una sola firma, la cual se describe a continuación.

setThousandSeparator(Locale locale, char separator)

Establece el separador de millares para un Locale específico. Sus
parámetros son:

- **locale**: objeto Locale que representa una o región geográfica,
  política, cultural, etc.

- **separator**: separador de millares.

#### Método setTimeFormat

El método **setTimeFormat** del meta‑proyecto se utiliza para establecer
el formato de hora para un Locale específico. El formato se especifica
mediante un patrón de fecha y hora. Para obtener información sobre
patrones de fecha y hora consulte la documentación de
[SimpleTimeFormat](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html).

El método **setTimeFormat** es un método estático que debe ejecutarse en
el método **setStaticAttributes** del proyecto maestro; tiene una sola
firma, la cual se describe a continuación.

setTimeFormat(Locale locale, String format)

Establece el formato de hora para un Locale específico. Sus parámetros
son:

- **locale**: objeto Locale que representa una o región geográfica,
  política, cultural, etc.

- **format**: patrón de fecha y hora.

#### Método setTimestampFormat

El método **setTimestampFormat** del meta‑proyecto se utiliza para
establecer el formato de fecha y hora para un Locale específico. El
formato se especifica mediante un patrón de fecha y hora. Para obtener
información sobre patrones de fecha y hora consulte la documentación de
[SimpleTimestampFormat](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html).

El método **setTimestampFormat** es un método estático que debe
ejecutarse en el método **setStaticAttributes** del proyecto maestro;
tiene una sola firma, la cual se describe a continuación.

setTimestampFormat(Locale locale, String format)

Establece el formato de fecha y hora para un Locale específico. Sus
parámetros son:

- **locale**: objeto Locale que representa una o región geográfica,
  política, cultural, etc.

- **format**: patrón de fecha y hora.

#### Método setTwoFactorVerificationTimeout

El método **setTwoFactorVerificationTimeout** del meta‑proyecto se
utiliza para especificar el tiempo de espera, expresado en minutos, de
la función de verificación de códigos para la autenticación de dos fases
enviados por correo o SMS. El tiempo de espera predeterminado es de 2
minutos.

Para permitir la autenticación de dos fases mediante el envío de códigos
de verificación por correo o SMS, basta con habilitar el acceso a un
servidor de correo electrónico (e-mail) o a un servidor de mensajería de
texto (SMS), respectivamente. Vea los métodos
[setProjectMailingEnabled](#método-setprojectmailingenabled) y
[setProjectTextingEnabled](#método-setprojecttextingenabled).

El método **setTwoFactorVerificationTimeout** debe ejecutarse en el
método **configureGenerator** del proyecto maestro y tiene una sola
firma, la cual se describe a continuación.

setTwoFactorVerificationTimeout(int timeout)

Especifica si el proyecto generado permite, o no, utilizar Google
Authenticator. Su único parámetro es:

- **timeout**: tiempo de espera, expresado en minutos. Debe ser un
  número entre 1 y 10. Si es menor que 1 se utiliza 1; si es mayor que
  10 se utiliza 10.

#### Método setTrackingLoggingLevel

El método **setTrackingLoggingLevel** del meta‑proyecto se utiliza para
establecer el nivel de severidad de los mensajes de seguimiento que se
emiten al generar la aplicación. El valor predeterminado de esta
propiedad es OFF (no emitir mensajes de seguimiento).

El método **setTrackingLoggingLevel** es un método estático que debe
ejecutarse en el método **setStaticAttributes** del proyecto maestro;
tiene una sola firma, la cual se describe a continuación.

setTrackingLoggingLevel(LoggingLevel level)

Establece el nivel de severidad de los mensajes de seguimiento. Su único
parámetro es:

- **level** {TRACE, DEBUG, INFO}: elemento de la enumeración
  **LoggingLevel** que determina el nivel de severidad de los mensajes
  de seguimiento que se emiten al generar la aplicación. Especifique
  TRACE, DEBUG o INFO para emitir los mensajes con uno de esos niveles.

#### Método setTransitionLoggingLevel

El método **setTransitionLoggingLevel** del meta‑proyecto se utiliza
para establecer el nivel de severidad de los mensajes de transición que
se emiten al generar la aplicación. El valor predeterminado de esta
propiedad es OFF (no emitir mensajes de transición).

El método **setTransitionLoggingLevel** es un método estático que debe
ejecutarse en el método **setStaticAttributes** del proyecto maestro;
tiene una sola firma, la cual se describe a continuación.

setTransitionLoggingLevel(LoggingLevel level)

Establece el nivel de severidad de los mensajes de transición. Su único
parámetro es:

- **level** {TRACE, DEBUG, INFO, WARN, ERROR, FATAL}: elemento de la
  enumeración **LoggingLevel** que determina el nivel de severidad de
  los mensajes de transición que se emiten al generar la aplicación.
  Especifique TRACE, DEBUG, INFO, WARN, ERROR o FATAL para emitir los
  mensajes con uno de esos niveles.

#### Método setSpecialExpressionLoggingLevel

El método **setSpecialExpressionLoggingLevel** del meta‑proyecto se
utiliza para establecer el nivel de severidad de los mensajes acerca de
las expresiones especiales encontradas al generar la aplicación. El
valor predeterminado de esta propiedad es OFF (no emitir mensajes acerca
de expresiones especiales).

El método **setSpecialExpressionLoggingLevel** es un método estático que
debe ejecutarse en el método **setStaticAttributes** del proyecto
maestro; tiene una sola firma, la cual se describe a continuación.

setSpecialExpressionLoggingLevel(LoggingLevel level)

Establece el nivel de severidad de los mensajes acerca de las
expresiones especiales. Su único parámetro es:

- **level** {TRACE, DEBUG, INFO, WARN}: elemento de la enumeración
  **LoggingLevel** que determina el nivel de severidad de los mensajes
  acerca de expresiones especiales que se emiten al generar la
  aplicación. Especifique TRACE, DEBUG, INFO o WARN para emitir los
  mensajes con uno de esos niveles.

#### Método setUnusualExpressionLoggingLevel

El método **setUnusualExpressionLoggingLevel** del meta‑proyecto se
utiliza para establecer el nivel de severidad de los mensajes acerca de
las expresiones inusuales encontradas al generar la aplicación. El valor
predeterminado de esta propiedad es WARN (emitir los mensajes como
advertencias). El método **setUnusualExpressionLoggingLevel** es un
método estático que debe ejecutarse en el método **setStaticAttributes**
del proyecto maestro; tiene una sola firma, la cual se describe a
continuación.

setUnusualExpressionLoggingLevel(LoggingLevel level)

Establece el nivel de severidad de los mensajes acerca de las
expresiones inusuales. Su único parámetro es:

- **level** {TRACE, DEBUG, INFO, WARN}: elemento de la enumeración
  **LoggingLevel** que determina el nivel de severidad de los mensajes
  acerca de expresiones inusuales que se emiten al generar la
  aplicación. Especifique TRACE, DEBUG, INFO o WARN para emitir los
  mensajes con uno de esos niveles.

#### Método setApplicationMessageEntityClass

El método **setApplicationMessageEntityClass** del meta‑proyecto se
utiliza para establecer la clase de la meta‑entidad que corresponde a la
entidad **Mensaje de la Aplicación** del proyecto.

El método **setApplicationMessageEntityClass** debe ejecutarse en el
método **configureBuilder** del proyecto maestro y tiene una sola firma,
la cual se describe a continuación.

setApplicationMessageEntityClass(Class\<? extends Entity\> clazz)

Establece la clase de la meta‑entidad que corresponde a la entidad
**Mensaje de la Aplicación** del proyecto. Su único parámetro es:

- **clazz**: clase de la meta‑entidad que corresponde a la entidad
  **Mensaje de la Aplicación** del proyecto.

La meta‑entidad
**meta.entidad.comun.configuracion.basica.MensajeAplicacion** de
**jee2** es la meta-entidad de ese generador que corresponde a la
entidad **Mensaje de la Aplicación**. Los proyectos maestros que
extienden la clase **ProyectoBase** ya tienen establecida esa clase como
entidad **Mensaje de la Aplicación**.

#### Método setSegmentSetFactoryEntityClass

El método **setSegmentSetFactoryEntityClass** del meta‑proyecto se
utiliza para establecer la clase de la meta‑entidad que corresponde a la
entidad **Clase de Fabricador** del proyecto.

El método **setSegmentSetFactoryEntityClass** debe ejecutarse en el
método **configureBuilder** del proyecto maestro y tiene una sola firma,
la cual se describe a continuación.

setSegmentSetFactoryEntityClass(Class\<? extends Entity\> clazz)

Establece la clase de la meta‑entidad que corresponde a la entidad
**Clase de Fabricador** del proyecto. Su único parámetro es:

- **clazz**: clase de la meta‑entidad que corresponde a la entidad
  **Clase de Fabricador** del proyecto.

La meta‑entidad **meta.entidad.comun.control.acceso.ClaseFabricador** de
**jee2** es la meta-entidad de ese generador que corresponde a la
entidad **Clase de Fabricador**. Los proyectos maestros que extienden la
clase **ProyectoBase** ya tienen establecida esa clase como entidad
**Clase de Fabricador**.

#### Método setTaskNotificationEntityClass

El método **setTaskNotificationEntityClass** del meta‑proyecto se
utiliza para establecer la clase de la meta‑entidad que corresponde a la
entidad **Notificación de Tarea** del proyecto.

El método **setTaskNotificationEntityClass** debe ejecutarse en el
método **configureBuilder** del proyecto maestro y tiene una sola firma,
la cual se describe a continuación.

setTaskNotificationEntityClass(Class\<? extends Entity\> clazz)

Establece la clase de la meta‑entidad que corresponde a la entidad
**Notificación de Tarea** del proyecto. Su único parámetro es:

- **clazz**: clase de la meta‑entidad que corresponde a la entidad
  **Notificación de Tarea** del proyecto.

La meta‑entidad **meta.entidad.comun.operacion.basica.TareaUsuario** de
**jee2** es la meta-entidad de ese generador que corresponde a la
entidad **Notificación de Tarea**. Los proyectos maestros que extienden
la clase **ProyectoBase** ya tienen establecida esa clase como entidad
**Notificación de Tarea**.

#### Método setUploadedFileEntityClass

El método **setUploadedFileEntityClass** del meta‑proyecto se utiliza
para establecer la clase de la meta‑entidad que corresponde a la entidad
**Archivo Adjunto** del proyecto.

El método **setUploadedFileEntityClass** debe ejecutarse en el método
**configureBuilder** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setUploadedFileEntityClass(Class\<? extends Entity\> clazz)

Establece la clase de la meta‑entidad que corresponde a la entidad
**Archivo Adjunto** del proyecto. Su único parámetro es:

- **clazz**: clase de la meta‑entidad que corresponde a la entidad
  **Archivo Adjunto** del proyecto.

La meta‑entidad **meta.entidad.comun.auditoria.ArchivoAdjunto** de
**jee2** es la meta-entidad de ese generador que corresponde a la
entidad **Archivo Adjunto**. Los proyectos maestros que extienden la
clase **ProyectoBase** ya tienen establecida esa clase como entidad
**Archivo Adjunto**.

#### Método setUrlHmacSignatureEnabled

El método **setUrlHmacSignatureEnabled** del meta‑proyecto se utiliza
para especificar si se agrega, o no, una firma HMAC a las URL para
compartir los informes que producen las operaciones de negocio; Para que
la aplicación generada pueda firmar con HMAC las URL es necesario
configurar el servidor de aplicaciones en el que se ejecuta, como se
explica en la sección [Firma HMAC de las URL para compartir
informes](meta-programacion-apendices#firma-hmac-de-las-url-para-compartir-informes).

El método **setUrlHmacSignatureEnabled** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setUrlHmacSignatureEnabled(boolean enabled)

Especifica si se agrega, o no, una firma HMAC a las URL para compartir
los informes que producen las operaciones de negocio. Su único parámetro
es:

- **enabled**: `true`, si se agrega, o no, una firma HMAC a las URL para
  compartir los informes que producen las operaciones de negocio; de lo
  contrario `false`.

#### Método setUserEntityClass

El método **setUserEntityClass** del meta‑proyecto se utiliza para
establecer la clase de la meta‑entidad que corresponde a la entidad
**Usuario** del proyecto.

El método **setUserEntityClass** debe ejecutarse en el método
**configureBuilder** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setUserEntityClass(Class\<? extends Entity\> clazz)

Establece la clase de la meta‑entidad que corresponde a la entidad
**Usuario** del proyecto. Su único parámetro es:

- **clazz**: clase de la meta‑entidad que corresponde a la entidad
  **Usuario** del proyecto.

La meta‑entidad **meta.entidad.comun.control.acceso.Usuario** de
**jee2** es la meta-entidad de ese generador que corresponde a la
entidad **Usuario**. Los proyectos maestros que extienden la clase
**ProyectoBase** ya tienen establecida esa clase como entidad
**Usuario**.

#### Método setVersionEntityClass

El método **setVersionEntityClass** del meta‑proyecto se utiliza para
establecer la clase de la meta‑entidad que corresponde a la entidad
**Versión** del proyecto.

El método **setVersionEntityClass** debe ejecutarse en el método
**configureBuilder** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setVersionEntityClass(Class\<? extends Entity\> clazz)

Establece la clase de la meta‑entidad que corresponde a la entidad
**Versión** del proyecto. Su único parámetro es:

- **clazz**: clase de la meta‑entidad que corresponde a la entidad
  **Versión** del proyecto.

La meta‑entidad
**meta.entidad.comun.configuracion.basica.VersionAdalid** de **jee2** es
la meta-entidad de ese generador que corresponde a la entidad
**Versión**. Los proyectos maestros que extienden la clase
**ProyectoBase** ya tienen establecida esa clase como entidad
**Versión**.

#### Método setVersion

El método **setVersion** del meta‑proyecto se utiliza para especificar
la versión del artefacto Maven del proyecto generado. El valor
predeterminado de esta propiedad es `1.0-SNAPSHOT`.

El método **setVersion** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setVersion(String version)

Especifica la versión del artefacto Maven del proyecto generado. Su
único parámetro es:

- **version**: versión del artefacto Maven del proyecto generado.

#### Método setWarnose

El método **setWarnose** del meta‑proyecto se utiliza para habilitar o
inhabilitar las anotaciones [EntityWarnings](meta-programacion-entidades-parte-1#anotación-entitywarnings),
de manera que al generar la aplicación se muestren, o no, todas las
advertencias de todas las entidades. El método **setWarnose** es un
método estático que debe ejecutarse en el método **setStaticAttributes**
del proyecto maestro; tiene una sola firma, la cual se describe a
continuación.

setWarnose(boolean warnose)

Habilita o inhabilita las anotaciones **EntityWarnings**. Su único
parámetro es:

- **warnose**: `true` para inhabilitar las anotaciones y, en
  consecuencia, emitir todos los mensajes; y `false` para habilitar las
  anotaciones y, en consecuencia, emitir los mensajes según los
  elementos de cada anotación.

#### Método setWebAuthMethod

El método **setWebAuthMethod** del meta‑proyecto se utiliza para
establecer el mecanismo de autenticación del módulo Web del proyecto. El
valor predeterminado de esta propiedad es FORM.

El método **setWebAuthMethod** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

Para información complementaria sobre los diferentes métodos de
autenticación, consulte la documentación de Java (la sección [Specifying
Authentication
Mechanisms](https://javaee.github.io/tutorial/security-webtier002.html#specifying-authentication-mechanisms)
del capítulo [Securing Web
Applications](https://javaee.github.io/tutorial/security-webtier002.html)
de [The Java EE Tutorial](https://javaee.github.io/tutorial/toc.html) es
un buen punto de partida).

setWebAuthMethod(WebLoginAuthMethod method)

Establece el mecanismo de autenticación del módulo Web del proyecto. Su
único parámetro es:

- **method** {BASIC, <u>FORM</u>, NONE}: elemento de la enumeración
  **WebLoginAuthMethod** que corresponde al mecanismo de autenticación
  del módulo Web del proyecto.

#### Método setWebApiAuthMethod

El método **setWebApiAuthMethod** del meta‑proyecto se utiliza para
establecer el mecanismo de autenticación del módulo Web API del
proyecto. El valor predeterminado de esta propiedad es NONE.

El método **setWebApiAuthMethod** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

Para información complementaria sobre los diferentes métodos de
autenticación, consulte la documentación de Java (la sección [Specifying
Authentication
Mechanisms](https://javaee.github.io/tutorial/security-webtier002.html#specifying-authentication-mechanisms)
del capítulo [Securing Web
Applications](https://javaee.github.io/tutorial/security-webtier002.html)
de [The Java EE Tutorial](https://javaee.github.io/tutorial/toc.html) es
un buen punto de partida).

setWebApiAuthMethod(WebLoginAuthMethod method)

Establece el mecanismo de autenticación del módulo Web API del proyecto.
Su único parámetro es:

- **method** {<u>BASIC</u>, NONE}: elemento de la enumeración
  **WebLoginAuthMethod** que corresponde al mecanismo de autenticación
  del módulo Web API del proyecto.

#### Método getWebTokenAuthMethod

El método **getWebTokenAuthMethod** del meta‑proyecto se utiliza para
establecer el mecanismo de autenticación que el módulo Web del proyecto
utiliza para generar tokens JWT. El valor predeterminado de esta
propiedad es GOOGLE, si el proyecto permite el acceso con Google; de lo
contrario, BASIC.

El método **getWebTokenAuthMethod** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

getWebTokenAuthMethod(WebTokenAuthMethod method)

Establece el mecanismo de autenticación que el módulo Web del proyecto
utiliza para generar tokens JWT. Su único parámetro es:

- **method** {BASIC, GOOGLE, NONE}: elemento de la enumeración
  **WebTokenAuthMethod** que corresponde al mecanismo de autenticación
  que el módulo Web del proyecto utiliza para generar tokens JWT.

#### Método getWebApiTokenAuthMethod

El método **getWebApiTokenAuthMethod** del meta‑proyecto se utiliza para
establecer el mecanismo de autenticación que el módulo Web API del
proyecto utiliza para generar tokens JWT. El valor predeterminado de
esta propiedad es GOOGLE, si el proyecto permite el acceso con Google;
de lo contrario, BASIC.

El método **getWebApiTokenAuthMethod** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

getWebApiTokenAuthMethod(WebTokenAuthMethod method)

Establece el mecanismo de autenticación que el módulo Web API del
proyecto utiliza para generar tokens JWT. Su único parámetro es:

- **method** {BASIC, GOOGLE, NONE}: elemento de la enumeración
  **WebTokenAuthMethod** que corresponde al mecanismo de autenticación
  que el módulo Web API del proyecto utiliza para generar tokens JWT.

#### Método setWebServicesEnabled

El método **setWebServicesEnabled** del meta‑proyecto se utiliza para
especificar si el proyecto generado incluye, o no, servicios web
RESTful. El valor predeterminado de esta propiedad es `false` (no se
incluyen servicios web).

El método **setWebServicesEnabled** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setWebServicesEnabled(boolean enabled)

Especifica si el proyecto generado incluye, o no, servicios web. Su
único parámetro es:

- **enabled**: `true`, si el proyecto generado incluye servicios web; de
  lo contrario `false`.

La generación de los servicios web también depende del valor
especificado mediante el método
[setInternetAccessAllowed](#método-setwebservicesenabled).
Adicionalmente, la generación de *Façade Web Services* (servicios para
ejecutar operaciones de consulta y registro) también depende del
elemento **fws** de la anotación
[EntityCodeGen](meta-programacion-entidades-parte-1#anotación-entitycodegen) de cada entidad; y la
generación de *Business Web Services* (servicios para ejecutar
operaciones de negocio) también depende del elemento **bws** de la
anotación [EntityCodeGen](meta-programacion-entidades-parte-1#anotación-entitycodegen) de cada entidad y
del elemento **serviceable** de la anotación
[ProcessOperationClass](meta-programacion-operaciones#anotación-processoperationclass) de cada
operación.

#### Método setWebTransportGuarantee

El método **setWebTransportGuarantee** del meta‑proyecto se utiliza para
establecer el nivel de protección requerido para los datos durante la
transmisión entre cliente y servidor que debe utilizar el módulo Web del
proyecto. El valor predeterminado de esta propiedad es CONFIDENTIAL si
el servidor solicita o exige un certificado digital en el protocolo
SSL/TLS; de lo contrario, NONE.

El método **setWebTransportGuarantee** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setWebTransportGuarantee(WebTransportGuarantee guar)

Establece el nivel de protección requerido para los datos durante la
transmisión entre cliente y servidor que debe utilizar el módulo Web del
proyecto. Su único parámetro es:

- **guar** {NONE, INTEGRAL, CONFIDENTIAL}: elemento de la enumeración
  **WebTransportGuarantee** que corresponde al nivel de protección
  requerido para los datos durante la transmisión entre cliente y
  servidor que debe utilizar el módulo Web del proyecto.

#### Método setWebApiTransportGuarantee

El método **setWebApiTransportGuarantee** del meta‑proyecto se utiliza
para establecer el nivel de protección requerido para los datos durante
la transmisión entre cliente y servidor que debe utilizar el módulo Web
API del proyecto. El valor predeterminado de esta propiedad es
CONFIDENTIAL si el servidor solicita o exige un certificado digital en
el protocolo SSL/TLS; de lo contrario, NONE.

El método **setWebApiTransportGuarantee** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene una sola firma, la
cual se describe a continuación.

setWebApiTransportGuarantee(WebTransportGuarantee guar)

Establece el nivel de protección requerido para los datos durante la
transmisión entre cliente y servidor que debe utilizar el módulo Web API
del proyecto. Su único parámetro es:

- **guar** {NONE, INTEGRAL, CONFIDENTIAL}: elemento de la enumeración
  **WebTransportGuarantee** que corresponde al nivel de protección
  requerido para los datos durante la transmisión entre cliente y
  servidor que debe utilizar el módulo Web API del proyecto.

## Definición de clases de informe

Una Clase de Informe es un componente que modela una configuración
personalizada para una operación de generación de informe dinámico
dentro de la aplicación generada. Su objetivo fundamental es definir
datos calculados, expresiones de texto enriquecido y ajustes de formato
que complementan la emisión del informe, incorporando dichas
definiciones directamente en el metamodelo de la aplicación.

A diferencia de las clases de informe que los usuarios crean y modifican
en tiempo de ejecución desde el asistente de informes dinámicos de la
aplicación, las clases de informe definidas en el metamodelo constituyen
configuraciones predefinidas del sistema. Al generarse los scripts de
base de datos, estas definiciones quedan disponibles de inmediato y se
preservan ante regeneraciones completas del proyecto y reconstrucciones
de la base de datos.

Las clases de informe se descubren y registran automáticamente a nivel
de proyecto. Para incluir una clase de informe en la aplicación
generada, basta con declarar un campo cuyo tipo extienda de
**JasperReportClass** en un módulo de proyecto o directamente en el
proyecto maestro. El analizador sintáctico de Adalid inspecciona las
clases mediante reflexión e incorpora la definición de la clase de
informe en el modelo PIM (Platform Independent Model) del sistema. Por
ejemplo:

``` java
    protected InformePedidosResumidos InformePedidosResumidos;
```

El modelo de meta-programación de clases de informe está conformado por
tres clases principales ubicadas en el paquete `adalid.core.jasper`:

- **JasperReportClass**: clase abstracta base que define la identidad,
  ciclo de vida, atributos, operación de informe asociada y colecciones
  de datos y expresiones de la clase de informe.

- **JasperReportDataField**: representa un dato o campo calculado
  definido en la clase de informe mediante una expresión Java.

- **JasperReportExpression**: representa una expresión de texto o
  fragmento HTML utilizado en la clase de informe.

Para generar el meta-java de las rutinas almacenadas en la base de datos
de la aplicación, utilice la clase `RoutineWriter` del proyecto
**meta**, como se explica en la sección [Generación de Clases de
Informe](meta-programacion-apendices#generación-de-clases-de-informe) del [Apéndice 8: Generación
de meta-java a partir de una base de
datos](meta-programacion-apendices#apéndice-8-generación-de-meta-java-a-partir-de-una-base-de-datos).

### JasperReportClass

La clase abstracta `adalid.core.jasper.JasperReportClass` es la
superclase que deben extender todas las clases de informe en el
metamodelo. Toda clase de informe concreta hereda los mecanismos para
gestionar su ciclo de vida, sus datos y sus expresiones.

#### Protocolo de ciclo de vida

Para definir una clase de informe, la subclase debe sobrescribir uno o
más de los métodos protegidos que conforman su protocolo de
inicialización y configuración de componentes. Estos métodos se ejecutan
en el siguiente orden:

- **settleAttributes**: se utiliza para establecer los atributos básicos
  de la clase de informe: código, nombre, descripción, ajuste de tamaño
  de fuente y operación de informe asociada. Debe comenzar ejecutando el
  método `super.settleAttributes()`.

- **settleDataFields**: se utiliza para registrar y configurar los datos
  definidos en la clase de informe mediante invocaciones sucesivas al
  método **addDataField**. Debe comenzar ejecutando el método
  `super.settleDataFields()`.

- **settleExpressions**: se utiliza para registrar y configurar las
  expresiones de texto o HTML mediante invocaciones sucesivas al método
  **addExpression**. Debe comenzar ejecutando el método
  `super.settleExpressions()`.

#### Métodos

setName(String name)

Establece el nombre funcional de la clase de informe. Su parámetro es:

- **name**: nombre o título de la clase de informe.

setCode(String code)

Establece el código alfanumérico identificador de la clase de informe.
Si no se especifica explícitamente, Adalid deriva automáticamente un
código por defecto a partir del nombre, anteponiendo una barra diagonal
y sustituyendo los espacios en blanco por barras (por ejemplo:
"/Pedidos/Resumidos"). Los códigos que inician con '/' identifican a las
clases de informe especiales del sistema; si el valor asignado no inicia
con '/', Adalid lo antepone automáticamente. Su parámetro es:

- **code**: código de la clase de informe.

setDescription(String description)

Establece la descripción general de la clase de informe. Su parámetro
es:

- **description**: texto descriptivo de la clase de informe.

setFontSizeAdjustment(int adjustment)

Establece la cantidad a restar al tamaño de la fuente para que el texto
se imprima correctamente en el informe. Acepta valores enteros entre `0`
y `4`; su valor predeterminado es `0`. Su parámetro es:

- **adjustment**: ajuste de tamaño de fuente entre 0 y 4.

setReportOperationClass(Class\<? extends ReportOperation\>
operationClass)

Asocia la operación de generación de informes a la cual pertenece esta
clase de informe. Su parámetro es:

- **operationClass**: clase que extiende `ReportOperation`.

El siguiente fragmento muestra la configuración típica de atributos
dentro de **settleAttributes**:

``` java
    @Override
    protected void settleAttributes() {
        super.settleAttributes();
        setCode("/CIJ1");
        setName("Clase de Informe Jasper #1");
        setFontSizeAdjustment(4);
        setReportOperationClass(EmitirInformeDinamico.class);
    }
```

addDataField(String name)

Crea y registra un nuevo dato en la clase de informe y retorna la
instancia correspondiente de **JasperReportDataField** para permitir
encadenamiento fluido. El nombre se normaliza automáticamente a
minúsculas, debe comenzar por una letra seguida únicamente de caracteres
alfanuméricos o guiones bajos, y no puede superar los 30 caracteres. Su
parámetro es:

- **name**: nombre identificador del dato dentro de la clase de informe.

El siguiente ejemplo ilustra el registro de datos en
**settleDataFields**:

``` java
    @Override
    protected void settleDataFields() {
        super.settleDataFields();
        addDataField("codigo")
            .setJavaExpression("$F{codigo}");
        addDataField("nombre")
            .setJavaExpression("$F{nombre}");
    }
```

addExpression(String name)

Crea y registra una nueva expresión en la clase de informe y retorna la
instancia correspondiente de **JasperReportExpression** para permitir
encadenamiento fluido. Al igual que **addDataField**, el nombre se
normaliza a minúsculas, debe comenzar por una letra seguida únicamente
de caracteres alfanuméricos o guiones bajos, y no puede superar los 30
caracteres. Su parámetro es:

- **name**: nombre identificador de la expresión dentro de la clase de
  informe.

El siguiente ejemplo ilustra el registro de expresiones en
**settleExpressions**:

``` java
    @Override
    protected void settleExpressions() {
        super.settleExpressions();
        addExpression("resumen")
            .setTextName("@expression$resumen");
    }
```

#### Validación e invariantes

Durante la fase de resolución del proyecto, Adalid verifica que toda
clase de informe cumpla con las siguientes reglas de consistencia:

- Operación de informe obligatoria y única: toda clase de informe debe
  asociarse a una operación `ReportOperation` no privada que pertenezca
  exactamente a una entidad del proyecto.

- Compatibilidad multi-aplicación: si una clase de informe referencia
  una entidad perteneciente a otra aplicación (foreign entity), el
  método `isUnavailable()` marca la clase de informe como no disponible
  en la aplicación actual de forma preventiva, evitando errores de
  resolución.

- Unicidad de nombre de clase y código: no pueden registrarse dos clases
  de informe con el mismo nombre simple ni con el mismo código dentro
  del proyecto.

- Unicidad y formato de datos y expresiones: dentro de una clase de
  informe, cada dato y cada expresión debe tener un nombre único,
  ajustado al patrón `^[a-zA-Z]\w*$` y con longitud máxima de 30
  caracteres.

- Integridad de expresiones Java y texto HTML: todo dato debe tener una
  expresión Java no vacía y toda expresión debe especificar su texto
  mediante **setText** o **setTextName**.

- Advertencias por longitud: si el código excede 30 caracteres, el
  nombre excede 100, la descripción excede 2000, o la expresión Java o
  descripción de un dato excede 2000 caracteres, Adalid emite una
  advertencia indicando que el valor será truncado al generar el código
  SQL.

### JasperReportDataField

La clase `adalid.core.jasper.JasperReportDataField` representa un dato o
campo calculado dentro de la clase de informe. Se configura utilizando
una interfaz de construcción fluida (fluent builder), permitiendo
especificar su expresión Java y su descripción.

Por ejemplo:

``` java
    @Override
    protected void settleDataFields() {
        super.settleDataFields();
        addDataField("codigo")
            .setJavaExpression("$F{codigo}")
            .setDescription("Código identificador del registro.");
        addDataField("detalle")
            .setJavaExpression("$F{codigo} + \" - \" + $F{nombre}");
    }
```

#### Métodos

setJavaExpression(String javaExpression)

Establece la expresión Java que calcula o suministra el valor del dato
en el informe; puede incluir texto, invocaciones a métodos y referencias
a campos (`$F`), parámetros (`$P`) o variables (`$V`). Si no se
especifica, adopta el valor predeterminado `$F{<nombre>}`. Retorna la
misma instancia de **JasperReportDataField** para permitir
encadenamiento fluido. Su parámetro es:

- **javaExpression**: expresión Java del dato.

setDescription(String description)

Establece la descripción del dato del informe. Retorna la misma
instancia de **JasperReportDataField** para permitir encadenamiento
fluido. Su parámetro es:

- **description**: texto descriptivo del dato.

### JasperReportExpression

La clase `adalid.core.jasper.JasperReportExpression` representa una
expresión de texto o fragmento HTML dentro de la clase de informe. Se
configura utilizando una interfaz de construcción fluida (fluent
builder), estableciendo su contenido mediante **setText** o
**setTextName**.

#### Métodos

setText(String text)

Establece el texto o fragmento HTML en línea de la expresión. Para
expresiones extensas o formateadas con estilos enriquecidos, se
recomienda utilizar un archivo HTML externo mediante **setTextName**.
Retorna la misma instancia de **JasperReportExpression** para permitir
encadenamiento fluido. Su parámetro es:

- **text**: texto o fragmento HTML de la expresión.

setTextName(String textName)

Establece el nombre del archivo que contiene el fragmento HTML con el
texto enriquecido de la expresión.

El archivo no debe ser un documento HTML completo sino un fragmento que
pueda ser incluido en el informe generado. Su contenido debe ajustarse
estrictamente a la sintaxis del marcado **styled** de JasperReports;
dado que esta difiere del estándar HTML, no se debe utilizar el archivo
`quill‑editor.html` del proyecto **meta** para crear o editar estos
archivos.

El archivo debe estar en el subdirectorio
`src/main/resources/html/meta/jasper/ NombreClaseInforme` del proyecto
**meta**, donde `NombreClaseInforme` corresponde al nombre simple de la
clase. El parámetro **textName** no necesita tener el sufijo `.html`,
este se añade automáticamente.

Este método retorna la misma instancia de **JasperReportExpression**
para permitir encadenamiento fluido. Su parámetro es:

- **textName**: nombre del archivo HTML.

El siguiente ejemplo muestra la configuración típica de expresiones
dentro de **settleExpressions**. La ruta relativa del archivo sería
`src/main/resources/html/meta/jasper/NombreClaseInforme/ @expression$resumen.html`:

``` java
    @Override
    protected void settleExpressions() {
        super.settleExpressions();
        addExpression("titulo")
            .setText("Resumen ejecutivo del período");
        addExpression("resumen")
            .setTextName("@expression$resumen");
    }
```

## Definición de rutinas de usuario

Una Rutina de Usuario es un componente que modela un procedimiento o
guía interactiva paso-a-paso dentro de la aplicación generada. Su
objetivo fundamental es acompañar y orientar al usuario a través de una
secuencia ordenada de vistas (páginas) de formularios, tablas o consolas
de procesamiento, facilitando la ejecución de tareas operativas
complejas sin requerir la consulta de manuales externos.

A diferencia de las máquinas de estado o flujos de trabajo de negocio
(BPM), los cuales son de alcance multiusuario, asíncronos y distribuidos
a lo largo del tiempo entre múltiples ejecutantes y supervisores, las
rutinas de usuario son de alcance individual, estructuradas como una
lista de verificación dinámica y enfocada. Aunque típicamente se
ejecutan en una sola sesión de trabajo, su estado de ejecución es
persistente, lo que permite al usuario pausar la actividad, cerrar la
sesión y reanudar el recorrido exactamente en el punto donde lo dejó. La
rutina mantiene el control del contexto y transfiere instancias de
entidades entre pasos sucesivos mediante variables fuertemente
tipificadas.

Las rutinas se descubren y registran automáticamente a nivel de
proyecto. Para incluir una rutina en la aplicación generada, basta con
declarar un campo cuyo tipo extienda de **UserRoutine** en un módulo de
proyecto (por ejemplo, como se hace en los módulos ConfiguracionAvanzada
y ConfiguracionRutinas) o directamente en el proyecto maestro. El
analizador sintáctico de Adalid inspecciona las clases mediante
reflexión e incorpora la definición de la rutina en el modelo PIM
(Platform Independent Model) del sistema. Por ejemplo:

``` java
    protected RutinaAgregarRutina RutinaAgregarRutina;
```

El modelo de meta-programación de rutinas de usuario está conformado por
tres clases principales ubicadas en el paquete `adalid.core.routines`:

- **UserRoutine**: clase abstracta base que define la identidad, ciclo
  de vida, atributos y colecciones de pasos y variables de la rutina.

- **UserRoutineVariable**: representa un contenedor de datos tipificado
  que almacena y transfiere instancias de entidades entre pasos.

- **UserRoutineStep**: representa cada una de las actividades operativas
  individuales que componen la secuencia de la rutina.

Adalid incluye la clase `meta.rutina.RutinaAgregarRutina`; esa clase
define una rutina que guía al usuario de la aplicación generada en la
creación, parametrización y activación de nuevas rutinas. Esa rutina
está disponible en las aplicaciones que incluyen el módulo
ConfiguracionAvanzada o el módulo ConfiguracionRutinas.

Para generar el meta-java de las rutinas almacenadas en la base de datos
de la aplicación, utilice la clase `RoutineWriter` del proyecto
**meta**, como se explica en la sección [Generación de Rutinas de
Usuario](meta-programacion-apendices#generación-de-rutinas-de-usuario) del [Apéndice 8: Generación
de meta-java a partir de una base de
datos](meta-programacion-apendices#apéndice-8-generación-de-meta-java-a-partir-de-una-base-de-datos).

### UserRoutine

La clase abstracta `adalid.core.routines.UserRoutine` es la superclase
que deben extender todas las rutinas de usuario en el metamodelo. Toda
rutina concreta hereda los mecanismos para gestionar su ciclo de vida,
sus variables y su secuencia de pasos operativos.

#### Protocolo de ciclo de vida

Para definir una rutina, la subclase debe sobrescribir uno o más de los
métodos protegidos que conforman su protocolo de inicialización y
configuración de componentes. Estos métodos se ejecutan en el siguiente
orden:

- **settleAttributes**: se utiliza para establecer los atributos básicos
  de la rutina: código, nombre, descripciones y referencias a recursos
  de ayuda externa. Debe comenzar ejecutando el método
  `super.settleAttributes()`.

- **settleVariables**: se utiliza para registrar y configurar las
  variables definidas en la rutina mediante invocaciones sucesivas al
  método **addVariable**. Debe comenzar ejecutando el método
  `super.settleVariables()`.

- **settleSteps**: se utiliza para registrar y configurar los pasos que
  integran el recorrido operativo mediante invocaciones sucesivas al
  método **addStep**. Debe comenzar ejecutando el método
  `super.settleSteps()`.

#### Métodos

setName(String name)

Establece el nombre funcional de la rutina de usuario. Su parámetro es:

- **name**: nombre o título de la rutina.

setCode(String code)

Establece el código alfanumérico identificador de la rutina. Si no se
especifica explícitamente, Adalid deriva automáticamente un código por
defecto a partir del nombre, anteponiendo una barra diagonal y
sustituyendo los espacios en blanco por barras (por ejemplo:
"/agregar/rutina"). Los códigos que inician con '/' identifican a las
rutinas especiales del sistema. Su parámetro es:

- **code**: código de la rutina.

setDescription(String description)

Establece la descripción o instrucciones operativas generales de la
rutina mediante una cadena de texto o fragmento HTML. Retorna la misma
instancia de **UserRoutine** para permitir encadenamiento fluido. Su
parámetro es:

- **description**: texto descriptivo o instructivo de la rutina.

setDescriptionName(String descriptionName)

Establece el nombre del archivo que contiene el fragmento HTML con la
descripción o instrucciones operativas generales de la rutina.

El archivo no debe ser un documento HTML completo sino un fragmento que
pueda ser incluido en las páginas de la aplicación. Para facilitar la
creación y edición de fragmentos HTML con la estructura requerida, en el
subdirectorio `src/main/resources/html/tools` del proyecto **meta** se
encuentra el archivo `quill‑editor.html`. Este archivo implementa el
editor Quill de texto enriquecido para navegadores de escritorio. Esta
es una herramienta web autónoma que no requiere ningún servidor para
ejecutarse; basta con abrir el archivo directamente utilizando Chrome o
cualquier otro navegador basado en Chromium. Tales navegadores permiten
abrir y guardar los archivos directamente en el sistema de archivos
local.

El archivo debe estar en el subdirectorio
`src/main/resources/meta/rutina/NombreClaseRutina` del proyecto
**meta**, donde `NombreClaseRutina` corresponde al nombre simple de la
clase. El parámetro **descriptionName** no necesita tener el sufijo
`.html`, este se añade automáticamente.

Este método retorna la misma instancia de **UserRoutine** para permitir
encadenamiento fluido. Su parámetro es:

- **descriptionName**: nombre del archivo HTML.

El siguiente ejemplo muestra la configuración típica de atributos dentro
de **settleAttributes**. La ruta relativa del archivo sería
`src/main/resources/meta/rutina/NombreClaseRutina/@routine.html`.

``` java
    @Override
    protected void settleAttributes() {
        super.settleAttributes();
        setName("agregar rutina");
        setDescriptionName("@routine");
    }
```

addVariable(Class\<? extends Entity\> entityClass, String name)

Crea y registra una nueva variable de rutina tipificada con la clase de
entidad especificada. Retorna la instancia correspondiente de
**UserRoutineVariable** para permitir encadenamiento fluido. Sus
parámetros son:

- **entityClass**: clase Java de la meta-entidad asociada a la variable.

- **name**: nombre identificador de la variable dentro de la rutina.

El siguiente ejemplo ilustra la declaración y registro de variables en
**settleVariables**.

``` java
    UserRoutineVariable rutina, primerPaso, segundoPaso, pasoAdicional;

    @Override
    protected void settleVariables() {
        super.settleVariables();
        rutina = addVariable(RutinaUsuario.class, "rutina");
        primerPaso = addVariable(PasoRutina.class, "primer paso");
        segundoPaso = addVariable(PasoRutina.class, "segundo paso");
        pasoAdicional = addVariable(PasoRutina.class, "paso adicional");
    }
```

addStep(Class\<? extends Entity\> entityClass)

Crea, numera secuencialmente, registra y retorna un nuevo paso de rutina
asociado a la clase de entidad especificada. Retorna la instancia
correspondiente de **UserRoutineStep** para permitir encadenamiento
fluido. Los pasos se numeran automáticamente de manera correlativa (10,
20, 30...) a medida que se agregan. Su parámetro es:

- **entityClass**: clase Java de la meta-entidad sobre la cual operará
  el paso.

El siguiente ejemplo ilustra el registro de pasos en **settleSteps**.

``` java
    @Override
    protected void settleSteps() {
        super.settleSteps();
        addStep(RutinaUsuario.class)
            .setName("agregar rutina")
            .setOperationType(BasicDatabaseOperationType.INSERT)
            .setOutput(rutina);
        addStep(RutinaUsuario.class)
            .setName("corregir rutina")
            .setOperationType(BasicDatabaseOperationType.UPDATE)
            .setInput(rutina);
    }
```

#### Validación e invariantes

Durante la fase de resolución del proyecto, Adalid verifica que toda
rutina cumpla con las siguientes reglas de consistencia:

- Cantidad mínima de pasos: una rutina debe tener al menos dos pasos
  definidos para ser considerada válida.

- Compatibilidad multi-aplicación: si una rutina referencia entidades
  pertenecientes a otra aplicación (foreign entities), el método
  `isUnavailable()` marca la rutina como no disponible en la aplicación
  actual de forma preventiva, evitando errores de resolución.

### UserRoutineVariable

La clase `adalid.core.routines.UserRoutineVariable` representa un
contenedor de datos fuertemente tipificado que vincula una instancia de
una entidad con el contexto de ejecución de la rutina. Las variables
deben definirse como campos de la clase, de modo de poder definirlas en
el método `settleVariables` y luego utilizarlas en el método
`settleSteps`.

Por ejemplo:

``` java
    UserRoutineVariable rutina, primerPaso, segundoPaso, pasoAdicional;

    @Override
    protected void settleVariables() {
        super.settleVariables();
        rutina = addVariable(RutinaUsuario.class, "rutina");
        primerPaso = addVariable(PasoRutina.class, "primer paso");
        segundoPaso = addVariable(PasoRutina.class, "segundo paso");
        pasoAdicional = addVariable(PasoRutina.class, "paso adicional");
    }
```

Las variables actúan como el bus de datos del procedimiento:

- Captura de resultados: la variable asignada a **setOutput** en el paso
  N almacena la instancia producida (creada o consultada).

- Alimentación de contexto: esa misma variable es asignada a
  **setInput** en el paso N+1 para suministrar la entidad sobre la cual
  se ejecutará la modificación, la consulta detallada o el proceso de
  negocio.

El siguiente ejemplo muestra cómo una variable (rutina) captura el
registro creado en el primer paso y luego se reutiliza como contexto de
entrada en los pasos subsiguientes.

``` java
    @Override
    protected void settleSteps() {
        super.settleSteps();
        addStep(RutinaUsuario.class)
            .setName("agregar rutina")
            .setOperationType(BasicDatabaseOperationType.INSERT)
            .setOutput(rutina);
        addStep(RutinaUsuario.class)
            .setName("corregir rutina")
            .setOperationType(BasicDatabaseOperationType.UPDATE)
            .setInput(rutina);
    }
```

#### Métodos

setDescription(String description)

Establece la descripción o instrucciones operativas generales de la
variable mediante una cadena de texto o fragmento HTML. Retorna la misma
instancia de **UserRoutineVariable** para permitir encadenamiento
fluido. Su parámetro es:

- **description**: texto descriptivo o instructivo de la variable.

setDescriptionName(String descriptionName)

Establece el nombre del archivo que contiene el fragmento HTML con la
descripción o consideraciones operativas generales de la variable.

El archivo no debe ser un documento HTML completo sino un fragmento que
pueda ser incluido en las páginas de la aplicación. Para facilitar la
creación y edición de fragmentos HTML con la estructura requerida, en el
subdirectorio `src/main/resources/html/tools` del proyecto **meta** se
encuentra el archivo `quill‑editor.html`. Este archivo implementa el
editor Quill de texto enriquecido para navegadores de escritorio. Esta
es una herramienta web autónoma que no requiere ningún servidor para
ejecutarse; basta con abrir el archivo directamente utilizando Chrome o
cualquier otro navegador basado en Chromium. Tales navegadores permiten
abrir y guardar los archivos directamente en el sistema de archivos
local.

El archivo debe estar en el subdirectorio
`src/main/resources/meta/rutina/NombreClaseRutina` del proyecto
**meta**, donde `NombreClaseRutina` corresponde al nombre simple de la
clase. El parámetro **descriptionName** no necesita tener el sufijo
`.html`, este se añade automáticamente.

Este método retorna la misma instancia de **UserRoutineVariable** para
permitir encadenamiento fluido. Su parámetro es:

- **descriptionName**: nombre del archivo HTML.

### UserRoutineStep

La clase `adalid.core.routines.UserRoutineStep` representa una actividad
específica dentro de la rutina. Se configura utilizando una interfaz de
construcción fluida (fluent builder), permitiendo enlazar vistas
(páginas), operaciones, entidades maestras, variables y controles de
navegación.

#### Métodos para identificación y documentación del paso

setName(String name)

Establece el nombre del paso. Si se omite, Adalid lo infiere
automáticamente a partir de la etiqueta de la operación asociada.
Retorna la misma instancia de **UserRoutineStep** para permitir
encadenamiento fluido. Su parámetro es:

- **name**: nombre identificador del paso dentro de la rutina.

setDescription(String description)

Establece la descripción o instrucciones operativas generales del paso
mediante una cadena de texto o fragmento HTML. Retorna la misma
instancia de **UserRoutineStep** para permitir encadenamiento fluido. Su
parámetro es:

- **description**: texto descriptivo o instructivo del paso.

setDescriptionName(String descriptionName)

Establece el nombre del archivo que contiene el fragmento HTML con la
descripción o instrucciones operativas generales del paso.

El archivo no debe ser un documento HTML completo sino un fragmento que
pueda ser incluido en las páginas de la aplicación. Para facilitar la
creación y edición de fragmentos HTML con la estructura requerida, en el
subdirectorio `src/main/resources/html/tools` del proyecto **meta** se
encuentra el archivo `quill‑editor.html`. Este archivo implementa el
editor Quill de texto enriquecido para navegadores de escritorio. Esta
es una herramienta web autónoma que no requiere ningún servidor para
ejecutarse; basta con abrir el archivo directamente utilizando Chrome o
cualquier otro navegador basado en Chromium. Tales navegadores permiten
abrir y guardar los archivos directamente en el sistema de archivos
local.

El archivo debe estar en el subdirectorio
`src/main/resources/meta/rutina/NombreClaseRutina` del proyecto
**meta**, donde `NombreClaseRutina` corresponde al nombre simple de la
clase. El parámetro **descriptionName** no necesita tener el sufijo
`.html`, este se añade automáticamente.

Este método retorna la misma instancia de **UserRoutineStep** para
permitir encadenamiento fluido. Su parámetro es:

- **descriptionName**: nombre del archivo HTML.

#### Métodos para establecer el tipo de operación

Todo paso ejecuta una operación de la aplicación. La operación puede ser
de consulta, creación, modificación, exportación, generación de informe
u otro proceso de negocio; la operación ejecutada por el paso se define
ejecutando uno (y solo uno) de los cuatro métodos que se explican a
continuación.

setOperationType(BasicDatabaseOperationType type)

Establece el tipo de operación básica de base de datos que se ejecutará
en el paso. Los valores posibles son:

- `SELECT`: búsqueda de un registro.

- `INSERT`: inserción de un nuevo registro.

- `UPDATE`: actualización de un registro existente.

setProcessOperationClass(Class\<? extends ProcessOperation\>
operationClass)

Asocia una operación de negocio al paso. Retorna la misma instancia de
**UserRoutineStep** para permitir encadenamiento fluido. Su parámetro
es:

- **operationClass**: clase que extiende `ProcessOperation`.

Por ejemplo:

``` java
    addStep(RutinaUsuario.class)
        .setName("activar la rutina")
        .setProcessOperationClass(RutinaUsuario.Activar.class)
        .setInput(rutina)
        .setMandatory(false);
```

setExportOperationClass(Class\<? extends ExportOperation\>
operationClass)

Asocia una operación de exportación de archivos directamente al paso.
Retorna la misma instancia de **UserRoutineStep** para permitir
encadenamiento fluido. Su parámetro es:

- **operationClass**: clase que extiende `ExportOperation`.

setReportOperationClass(Class\<? extends ReportOperation\>
operationClass)

Asocia una operación de generación de informes directamente al paso.
Retorna la misma instancia de **UserRoutineStep** para permitir
encadenamiento fluido. Su parámetro es:

- **operationClass**: clase que extiende `ReportOperation`.

#### Métodos para el enlace de datos (variables de entrada y salida)

setInput(UserRoutineVariable input)

Asigna la variable de entrada de la rutina que provee la instancia
necesaria para ejecutar el paso. Solo aplica a operaciones que utilizan
una vista maestro-detalle (para suministrar la variable que corresponde
al maestro), operaciones UPDATE, y operaciones de exportación,
generación de informe u otro proceso de negocio con parámetro de
instancia. Es requerida en operaciones UPDATE, en pasos que utilizan
vistas maestro-detalle (donde la variable provee la instancia del
maestro), y en procesos que demandan un registro de contexto. Retorna la
misma instancia de **UserRoutineStep** para permitir encadenamiento
fluido. Su parámetro es:

- **input**: variable de la rutina; debe ser la variable de salida de un
  paso anterior; es requerida en operaciones UPDATE y en pasos que
  utilizan vistas maestro-detalle, donde la variable provee la instancia
  del maestro.

setOutput(UserRoutineVariable output)

Asigna la variable de salida de la rutina donde se capturará y
almacenará la instancia resultante tras completar la operación del paso.
Solo aplica a operaciones SELECT e INSERT, y también en operaciones de
negocio que agregan registros; en todos estos casos es requerida.
Retorna la misma instancia de **UserRoutineStep** para permitir
encadenamiento fluido. Su parámetro es:

- **output**: variable de la rutina; no puede ser la variable de entrada
  del mismo paso.

#### Métodos para la configuración de vistas Maestro-Detalle

setMasterClass(Class\<? extends Entity\> masterClass)

Establece la clase de la entidad maestra cuando el paso utiliza una
vista maestro-detalle (por ejemplo, registrar pasos pertenecientes a una
rutina). La variable de entrada debe suministrar la instancia maestra.
Solo aplica a operaciones SELECT e INSERT. Retorna la misma instancia de
**UserRoutineStep** para permitir encadenamiento fluido. Su parámetro
es:

- **masterClass**: clase que implementa `Entity`.

Por ejemplo:

``` java
    addStep(PasoRutina.class)
        .setName("agregar el primer paso")
        .setOperationType(BasicDatabaseOperationType.INSERT)
        .setMasterClass(RutinaUsuario.class)
        .setInput(rutina)
        .setOutput(primerPaso)
        .setReturnUponCommit(true)
        .setMandatory(true);
```

setReference(String reference)

Especifica el nombre de la propiedad que vincula la entidad del paso con
su entidad maestra. Si se omite, Adalid la infiere automáticamente
escaneando los campos `@ManyToOne` de la entidad que apuntan a
**masterClass**, priorizando aquellos marcados con
`main = Kleenean.TRUE`. Solo aplica cuando el paso utiliza una vista
maestro-detalle. Retorna la misma instancia de **UserRoutineStep** para
permitir encadenamiento fluido. Su parámetro es:

- **reference**: nombre de la propiedad de referencia.

#### Métodos para el control de flujo y navegación

setMandatory(boolean mandatory)

Determina si la ejecución del paso es de carácter obligatorio (`true`) o
si el usuario tiene permitido omitirlo (`false`) dentro del flujo. Su
valor predeterminado es `false`. La interfaz visual de la aplicación
indica claramente el carácter obligatorio u opcional de cada paso en el
navegador de la guía. Retorna la misma instancia de **UserRoutineStep**
para permitir encadenamiento fluido.

setUnrestricted(boolean unrestricted)

Indica si el diálogo o formulario modal del paso permite el acceso
irrestricto sin aplicar filtros de búsqueda de control de acceso en la
consulta (`true`). Su valor predeterminado es `false`. Solo aplica si la
operación del paso es SELECT. Retorna la misma instancia de
**UserRoutineStep** para permitir encadenamiento fluido.

setReturnUponCommit(boolean returnUponCommit)

Indica si el diálogo o formulario modal del paso debe cerrarse
automáticamente tras confirmar exitosamente la transacción (`true`),
para avanzar de inmediato al siguiente paso. Su valor predeterminado es
`false`. No aplica si la operación del paso es SELECT. Retorna la misma
instancia de **UserRoutineStep** para permitir encadenamiento fluido.

setDisplayType(StepDisplayType stepDisplayType)

Establece explícitamente el tipo de vista que utiliza el paso. Retorna
la misma instancia de **UserRoutineStep** para permitir encadenamiento
fluido. Su parámetro es:

- **stepDisplayType**: tipo de vista que utiliza el paso; puede ser:

  - READING_TABLE, para operaciones SELECT.

  - WRITING_TABLE, para operaciones SELECT e INSERT.

  - WRITING_DETAIL, para operaciones INSERT y UPDATE.

  - PROCESSING_CONSOLE, para operaciones de exportación, generación de
    informe u otro proceso de negocio.

Por omisión, el tipo de vista se infiere automáticamente a partir de la
operación asignada al paso:

- READING_TABLE, para operaciones SELECT.

- WRITING_DETAIL, para operaciones INSERT y UPDATE.

- WRITING_TABLE, para operaciones INSERT si la aplicación no dispone de
  una vista de registro detallado para la entidad.

- PROCESSING_CONSOLE, para operaciones de exportación, generación de
  informe u otro proceso de negocio.

Por lo tanto, la ejecución explícita de **setDisplayType** solo es
requerida cuando se desea alterar este comportamiento predeterminado.

Por ejemplo:

``` java
    addStep(PasoRutina.class)
        .setName("corregir y/o agregar mas pasos")
        .setOperationType(BasicDatabaseOperationType.SELECT)
        .setDisplayType(StepDisplayType.WRITING_TABLE)
        .setMasterClass(RutinaUsuario.class)
        .setInput(rutina)
        .setOutput(pasoAdicional)
        .setMandatory(false);
```

