# Meta‑programación de operaciones de negocio

Cada operación de negocio de cada entidad de su aplicación se debe
definir mediante una clase Java que extienda, directa o indirectamente,
la clase **Operation**. A las clases Java que definen las operaciones de
negocio se les conoce como **meta‑operaciones**.

Una meta‑operación puede ser una clase anidada (nested class) en la
entidad a la que pertenece o una clase de nivel superior (top level
class). En cualquiera de los dos casos debe definirse con el modificador
de acceso public.

Las operaciones de negocio para generar archivos se deben definir
mediante una clase Java que extienda, directa o indirectamente, la clase
**ExportOperation**, la cual a su vez extiende la clase **Operation**.

Las operaciones de negocio para generar informes se deben definir
mediante una clase Java que extienda, directa o indirectamente, la clase
**ReportOperation**, la cual a su vez extiende la clase **Operation**.

Todas las demás operaciones de negocio se deben definir mediante una
clase Java que extienda, directa o indirectamente, la clase
**ProcessOperation**, la cual a su vez extiende la clase **Operation**.

Continuando con el ejemplo de la meta‑entidad Persona, a continuación,
se ilustra la definición de meta‑operaciones.

``` java
@ProcessOperationClass
@OperationClass(access = OperationAccess.RESTRICTED)
public class RegistrarMatrimonio extends ProcessOperation {
}

@ProcessOperationClass
@OperationClass(access = OperationAccess.RESTRICTED)
public class EnviarFelicitacion extends ProcessOperation {
}

@ReportOperationClass
@OperationClass(access = OperationAccess.RESTRICTED)
public class PersonasCasadas extends ReportOperation {
}
```

## Definición de atributos de operaciones

### Definición de atributos de operaciones mediante anotaciones

Una parte de los atributos de una operación se establece decorando la
meta‑operación con anotaciones, tal como se describe a continuación.
Otra parte de los atributos se establece incluyendo el *setter*
correspondiente en el método apropiado de la meta‑operación, tal como se
describe en la sección [Definición de atributos de operaciones mediante
métodos](#definición-de-atributos-de-operaciones-mediante-métodos) de
este mismo documento.

El valor de algunos atributos se puede establecer mediante una anotación
y también mediante un setter; en esos casos, cuando el valor es
especificado con la anotación y con el setter, el valor del atributo
será el especificado con la anotación.

Las anotaciones para establecer atributos de meta‑operaciones son:

- [OperationClass](#anotación-operationclass)

- ConstructionOperationClass

- [ExportOperationClass](#anotación-exportoperationclass)

- [ReportOperationClass](#anotación-reportoperationclass)

- [ProcessOperationClass](#anotación-processoperationclass)

- [ProcedureOperationClass](#anotación-procedureoperationclass)

#### Anotación OperationClass

La anotación **OperationClass** se utiliza para establecer atributos
básicos de la operación. Es válida para cualquier clase de operación de
negocio. Los elementos de la anotación son**:**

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
  con acceso protegido, las operaciones personalizables y supervisables
  con acceso restringido, también pueden ser ejecutadas por usuarios que
  no tengan autorización explícita: las personalizables, solo sobre las
  instancias de la entidad que sean propiedad del usuario; y
  supervisables, solo sobre las instancias de la entidad que sean
  propiedad del usuario o de alguno de sus usuarios supervisados
  directamente.

- **personalizedAccess** {<u>UNSPECIFIED</u>, ALLOWED, DISALLOWED,
  REQUIRED}: especifica el tipo de control de acceso personalizado de la
  operación. Su valor es uno de los elementos de la enumeración
  **PersonalizedAccess**. Este elemento solo es relevante si la
  operación es personalizable, es decir, pertenece a una entidad que
  tiene una propiedad propietario. Seleccione ALLOWED, DISALLOWED o
  REQUIRED si la aplicación permite, prohíbe o requiere autorizar la
  operación con acceso acceso personalizado, es decir, solo sobre las
  instancias de la entidad que pertenecen al usuario, respectivamente.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es ALLOWED.

- **asynchronous** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la
  operación se debe ejecutar de manera síncrona o asíncrona. Su valor es
  uno de los elementos de la enumeración **Kleenean**. Seleccione TRUE
  si se debe ejecutar de manera asíncrona; en caso contrario, seleccione
  FALSE. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es TRUE para operaciones de clase y FALSE
  para operaciones de instancia (vea la anotación
  [InstanceReference](#anotación-instancereference)). Este elemento no
  se utiliza si la operación es un proceso de exportación (extensión de
  `ExportOperation`), un informe (extensión de `ReportOperation`), o un
  procedimiento almacenado en la base de datos (extensión de
  `ProcedureOperation`), ya que tales operaciones siempre se deben
  ejecutar de manera asíncrona.

- **shell** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la operación se
  debe ejecutar utilizando un proceso nativo del sistema operativo,
  cuando el uso de procesos nativos esté permitido para la clase de
  operación (vea
  [setExporterShellEnabled](meta-programacion-proyectos#método-setexportershellenabled),
  [setReporterShellEnabled](meta-programacion-proyectos#método-setreportershellenabled) y
  [setSqlAgentShellEnabled](meta-programacion-proyectos#método-setsqlagentshellenabled)). Solo
  aplica si la operación es un proceso de exportación (extensión de
  `ExportOperation`), un informe (extensión de `ReportOperation`), u
  otra clase de operación de negocio (extensión de `ProcessOperation` o
  `ProcedureOperation`) que se ejecute asincrónicamente y que esté
  [implementada mediante una función o procedimiento almacenado en la
  base de
  datos](meta-programacion-apendices#implementación-de-operaciones-de-negocio-mediante-funciones-de-base-de-datos).
  Su valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para utilizar un proceso nativo; seleccione FALSE para
  utilizar un subproceso del servidor de aplicaciones. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE, si la operación es un proceso de exportación, es un informe, o
  está implementada mediante un procedimiento almacenado en la base de
  datos; en los demás casos, FALSE. Este elemento no se utiliza si la
  operación es un procedimiento almacenado en la base de datos, ya que
  tales operaciones siempre se deben ejecutar utilizando un proceso
  nativo.

- **complex** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si la operación
  es, o no, una operación compleja. Su valor es uno de los elementos de
  la enumeración **Kleenean**. Seleccione TRUE si la operación es
  compleja; en caso contrario, seleccione FALSE. Alternativamente, omita
  el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE. En las aplicaciones generadas con **jee2**, las páginas de
  consulta y registro permiten ejecutar las operaciones de instancia de
  la entidad. Las operaciones de instancia son aquellas que operan sobre
  una sola instancia y, por lo general, tienen como primer parámetro
  obligatorio la referencia a la instancia con la que operan (vea la
  anotación [InstanceReference](#anotación-instancereference)). Aquellas
  operaciones cuyo único parámetro obligatorio y sin valor
  predeterminado sea la referencia a la instancia se ejecutan en la de
  consulta o registro, utilizando valores predeterminados para los demás
  parámetros (si los tiene); para ejecutar las demás operaciones se abre
  la consola de procesamiento.

- **confirmation** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si las
  vistas (páginas) de procesamiento deben solicitar, o no, confirmación
  al ejecutar la operación. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para solicitar confirmación;
  en caso contrario, seleccione FALSE. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  el establecido con el método
  [setBusinessOperationConfirmationRequired](meta-programacion-proyectos#método-setbusinessoperationconfirmationrequired)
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

- **dialogSize** \[0:100\]: especifica el porcentaje del espacio
  disponible en la ventana actual que ocupa la ventana emergente para
  ejecutar la operación, cuando se abre la consola de procesamiento como
  un diálogo. Por lo general, cuando el porcentaje es menor que 50, la
  ventana emergente será del tamaño mínimo requerido, el cual es 640 x
  480 pixeles. Especifique 0 para no abrir la consola de procesamiento
  como un diálogo. El valor predeterminado es 100. Este elemento no es
  relevante si la operación es un constructor; esas operaciones nunca
  son ejecutadas como un diálogo.

- **dialogWidth** \[640:1920\]: especifica el ancho máximo (en píxeles)
  de la ventana emergente para ejecutar la operación, cuando se abre la
  consola de procesamiento como un diálogo. Debe ser un número entre 640
  y 1920. Este elemento se debe especificar conjuntamente con
  **dialogHeight**; de no ser así, el uso y el tamaño de la ventana
  emergente lo determina el valor de **dialogSize**. Este elemento no es
  relevante si la operación es un constructor; esas operaciones nunca
  son ejecutadas como un diálogo.

- **dialogHeight** \[480:1080\]: especifica el alto máximo (en píxeles)
  de la ventana emergente para ejecutar la operación, cuando se abre la
  consola de procesamiento como un diálogo. Debe ser un número entre 480
  y 1080. Este elemento se debe especificar conjuntamente con
  **dialogWidth**; de no ser así, el uso y el tamaño de la ventana
  emergente lo determina el valor de **dialogSize**. Este elemento no es
  relevante si la operación es un constructor; esas operaciones nunca
  son ejecutadas como un diálogo.

- **logging** {<u>UNSPECIFIED</u>, SUCCESS, FAILURE, BOTH}: especifica
  cuando se deben registrar pistas de auditoría de la ejecución de la
  operación. Su valor es uno de los elementos de la enumeración
  **OperationLogging**. Seleccione SUCCESS, FAILURE o BOTH si las pistas
  se deben registrar cuando la operación se ejecute exitosamente, cuando
  se produzca un error al ejecutar la operación, o en ambos casos,
  respectivamente. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es SUCCESS. Este elemento no se
  utiliza si el tipo de control de acceso de la operación es PRIVATE, ya
  que nunca se registran pistas de auditoría para tales operaciones. Por
  otra parte, las aplicaciones generadas con **jee2** registran todas
  las pistas en etapas de Desarrollo, Pruebas y Aceptación; de manera
  que, para esas aplicaciones, este elemento solo se utiliza en la etapa
  de Producción. La etapa en la que se encuentra el proyecto se
  establece mediante el método
  [setProjectStage](meta-programacion-proyectos#método-setprojectstage) del proyecto Maestro.

#### Anotación ConstructionOperationClass

La anotación **ConstructionOperationClass** se utiliza para establecer
atributos de meta‑operaciones que extienden la clase
**ProcessOperation**. Las operaciones decoradas con esta anotación se
incluyen en la lista de procesos de negocio que se pueden utilizar como
alternativa para agregar instancias de la clase de entidad que la
operación construye. Los elementos de la anotación son:

- **type**: especifica la clase de entidad que la operación construye.
  No puede ser una clase de entidad abstracta (decorada con la anotación
  [AbstractClass](meta-programacion-entidades-parte-1#anotación-abstractclass)).

- **onsuccess**: especifica la acción que se debe llevar a cabo al
  finalizar la operación, cuando ésta se ejecuta con éxito. Su valor es
  uno de los elementos de la enumeración
  **OnConstructionOperationSuccess**. Seleccione DISPLAY_NEW_INSTANCE
  para mostrar la instancia construida abriendo la vista (página) de
  consulta o registro de esa clase de entidad. Alternativamente, omita
  el elemento o seleccione UNSPECIFIED para no llevar a cabo una acción.

Para mostrar la instancia construida al finalizar la operación, además
de especificar DISPLAY_NEW_INSTANCE en el elemento **onsuccess**, es
necesario que la función de base de datos o el método de la clase EJB
que implementan el proceso de negocio proporcionen el ID de la nueva
instancia al establecer su respuesta. Vea las secciones [Establecer la
respuesta de operaciones de negocio implementadas con
PL/pgSQL](meta-programacion-apendices#establecer-la-respuesta-de-operaciones-de-negocio-implementadas-con-plpgsql),
[Establecer la respuesta de operaciones de negocio implementadas con
PL/SQL](meta-programacion-apendices#establecer-la-respuesta-de-operaciones-de-negocio-implementadas-con-plsql)
y [Establecer la respuesta de operaciones de negocio implementadas con
métodos de clases
EJB](meta-programacion-apendices#establecer-la-respuesta-de-operaciones-de-negocio-implementadas-con-métodos-de-clases-ejb)
del [apéndice 5](meta-programacion-apendices#apéndice-5-refinación-de-aplicaciones-jee2).

#### Anotación ExportOperationClass

La anotación **ExportOperationClass** se utiliza para establecer
atributos de meta‑operaciones que extienden la clase **ExportOperation**
(operaciones de negocio para generar archivos). Los elementos de la
anotación son**:**

- **name**: especifica el nombre alterno del procedimiento de generación
  del archivo.

- **view**: especifica el nombre de la vista SQL que se utiliza para la
  generación del archivo.

- **viewField**: especifica el nombre de la meta‑vista de la entidad que
  se utiliza para la generación del archivo. Si alguna de las
  propiedades de detalle de la meta‑vista tiene una función de
  agregación, entonces la operación puede generar el archivo tanto
  detallado como resumido; en caso contrario, solo puede generar el
  archivo detallado.

- **type** {<u>UNSPECIFIED</u>, DYNAMIC, PARAMETERIZED}: especifica el
  tipo de consulta de la operación. Su valor es uno de los elementos de
  la enumeración **ExportQueryType**. Seleccione DYNAMIC o PARAMETERIZED
  si la consulta es dinámica o parametrizada, respectivamente.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es DYNAMIC. Las consultas dinámicas son aquellas que
  dinámicamente construyen la cláusula WHERE de la consulta a partir de
  los parámetros no nulos de la operación y de sus respectivos
  operadores escalares de comparación (vea [Anotación
  ParameterField](#anotación-parameterfield)). Las consultas
  parametrizadas son consultas estáticas (su cláusula WHERE está
  prestablecida) que utilizan todos los parámetros (aún los nulos) de la
  operación.

- **fileTypes**<!-- -->`[]` {CSV, TSV, JSON}: especifica uno o más tipos
  de archivo que puede generar la operación. Su valor es una lista de
  elementos de la enumeración **ExportFileType**. Incluya CSV para
  generar archivos de valores separados por coma o punto y coma,
  dependiendo de la configuración regional. Incluya TSV para generar
  archivos de valores separados por tabulaciones. Incluya JSON para
  generar archivos de valores en notación de objetos JavaScript. El
  valor predeterminado del atributo es solamente CSV.

- **rowsLimit** \[0:1.000.000\]: específica el número de máximo de filas
  que se deben exportar. Su valor debe ser un número entero entre 0 y
  1.000.000. Utilice 0 cuando no exista límite. El valor predeterminado
  es 10.000.

- **detailRowsLimit** \[0:1.000.000\]: específica el número de máximo de
  filas que se deben exportar al generar archivos detallados. Su valor
  debe ser un número entero entre 0 y 1.000.000. Utilice 0 cuando no
  exista límite. El valor predeterminado es 10.000.

- **summaryRowsLimit** \[0:1.000.000\]: específica el número de máximo
  de filas que se deben exportar al generar archivos resumidos. Su valor
  debe ser un número entero entre 0 y 1.000.000. Utilice 0 cuando no
  exista límite. El valor predeterminado es 10.000.

- **chartRowsLimit** \[0:1.000.000\]: específica el número de máximo de
  filas que se deben exportar al generar archivos gráficos. Su valor
  debe ser un número entero entre 0 y 1.000.000. Utilice 0 cuando no
  exista límite. El valor predeterminado es 10.000.

- **sortOption** {<u>ASC</u>, DESC}: especifica el criterio de
  ordenamiento por omisión de las filas exportadas. Su valor es uno de
  los elementos de la enumeración **SortOption**. Seleccione ASC o DESC
  para exportar las filas ordenadas por el valor de su clave primaria,
  de manera ascendente o descendente, respectivamente. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  ASC.

#### Anotación ReportOperationClass

La anotación **ReportOperationClass** se utiliza para establecer
atributos de meta‑operaciones que extienden la clase **ReportOperation**
(operaciones de negocio para generar informes). Los elementos de la
anotación son**:**

- **name**: especifica el nombre alterno del procedimiento de generación
  del informe.

- **view**: especifica el nombre de la vista SQL que se utiliza para la
  generación del informe.

- **viewField**: especifica el nombre de la meta‑vista de la entidad que
  se utiliza para la generación del informe. Si alguna de las
  propiedades de detalle de la meta‑vista tiene una función de
  agregación, entonces la operación puede generar el informe tanto
  detallado como resumido; si además tiene al menos una propiedad de
  control y, por ende, al menos un grupo de agregación, entonces la
  operación también puede generar el informe gráfico; si la meta‑vista
  no tiene agregaciones ni grupos, entonces la operación solo puede
  generar el informe detallado.

- **type** {<u>UNSPECIFIED</u>, DYNAMIC, PARAMETERIZED}: especifica el
  tipo de consulta de la operación. Su valor es uno de los elementos de
  la enumeración **ReportQueryType**. Seleccione DYNAMIC o PARAMETERIZED
  si la consulta es dinámica o parametrizada, respectivamente.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es DYNAMIC. Las consultas dinámicas son aquellas que
  dinámicamente construyen la cláusula WHERE de la consulta a partir de
  los parámetros no nulos de la operación y de sus respectivos
  operadores escalares de comparación (vea [Anotación
  ParameterField](#anotación-parameterfield)). Las consultas
  parametrizadas son consultas estáticas (su cláusula WHERE está
  prestablecida) que utilizan todos los parámetros (aún los nulos) de la
  operación.

- **fileTypes**<!-- -->`[]` {PDF, RTF, ODT, ODS, HTML, DOCX, PPTX,
  XLSX}: especifica uno o más tipos de archivo que puede generar la
  operación. Su valor es una lista de elementos de la enumeración
  **ReportFileType**. Incluya PDF (siglas en inglés de *Portable*
  Document Format, «formato de documento portátil») para generar
  archivos que puedan ser abiertos con Adobe Acrobat u otra aplicación
  similar. Incluya RTF (siglas en inglés de Rich Text Format, «formato
  de texto enriquecido») para generar archivos de texto estándar que
  contengan "texto enriquecido". Incluya ODT para generar archivos que
  puedan ser abiertos con OpenOffice Writer u otro programa similar.
  Incluya ODS para generar archivos que puedan ser abiertos con
  OpenOffice Calc u otro programa similar. Incluya HTML para generar
  archivos de texto escritos con lenguaje de marcado de hipertexto
  (HTML), típicamente páginas web. Incluya DOCX para generar archivos
  que puedan ser abiertos con Microsoft Word u otro programa similar.
  Incluya PPTX para generar archivos que puedan ser abiertos con
  Microsoft PowerPoint u otro programa similar. Incluya XLSX para
  generar archivos que puedan ser abiertos con Microsoft Excel u otro
  programa similar. El valor predeterminado del atributo es solamente
  PDF.

- **rowsLimit** \[0:1.000.000\]: específica el número de máximo de filas
  que se deben reportar. Su valor debe ser un número entero entre 0 y
  1.000.000. Utilice 0 cuando no exista límite. El valor predeterminado
  es 10.000.

- **detailRowsLimit** \[0:1.000.000\]: específica el número de máximo de
  filas que se deben reportar al generar informes detallados. Su valor
  debe ser un número entero entre 0 y 1.000.000. Utilice 0 cuando no
  exista límite. El valor predeterminado es 10.000.

- **summaryRowsLimit** \[0:1.000.000\]: específica el número de máximo
  de filas que se deben reportar al generar informes resumidos. Su valor
  debe ser un número entero entre 0 y 1.000.000. Utilice 0 cuando no
  exista límite. El valor predeterminado es 10.000.

- **chartRowsLimit** \[0:1.000.000\]: específica el número de máximo de
  filas que se deben reportar al generar informes gráficos. Su valor
  debe ser un número entero entre 0 y 1.000.000. Utilice 0 cuando no
  exista límite. El valor predeterminado es 10.000.

- **chartTypes**<!-- -->`[]` {BAR, STACKED_BAR, AREA, STACKED_AREA,
  LINE, BAR_BY_GROUP, STACKED_BAR_BY_GROUP, AREA_BY_GROUP,
  STACKED_AREA_BY_GROUP, LINE_BY_GROUP, PIE}: especifica uno o más tipos
  de gráfico que puede generar la operación. Su valor es una lista de
  elementos de la enumeración **ReportChartType**. Incluya BAR,
  STACKED_BAR, AREA, STACKED_AREA o LINE para generar gráficos de
  barras, barras apiladas, áreas, áreas apiladas o líneas, <u>con series
  por agregación</u>, respectivamente. Incluya BAR_BY_GROUP,
  STACKED_BAR_BY_GROUP, AREA_BY_GROUP, STACKED_AREA_BY_GROUP o
  LINE_BY_GROUP para generar gráficos de barras, barras apiladas, áreas,
  áreas apiladas o líneas, <u>con series por grupo</u>, respectivamente.
  Incluya PIE para generar gráficos de torta. Alternativamente, omita el
  elemento para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es solamente BAR.

- **sortOption** {<u>ASC</u>, DESC}: especifica el criterio de
  ordenamiento por omisión de las filas reportadas. Su valor es uno de
  los elementos de la enumeración **SortOption**. Seleccione ASC o DESC
  para exportar las filas ordenadas por el valor de su clave primaria,
  de manera ascendente o descendente, respectivamente. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  ASC.

#### Anotación ProcessOperationClass

La anotación **ProcessOperationClass** se utiliza para establecer
atributos de meta‑operaciones que extienden la clase
**ProcessOperation**. Los elementos de la anotación son**:**

- **name**: especifica el nombre alterno del procedimiento.

- **overloading** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si al
  generar procedimientos SQL de la operación se puede, o no, sobrecargar
  (overload) el nombre del procedimiento. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE si se puede
  sobrecargar el nombre; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE. Para más información sobre el uso del atributo
  **overloading**, vea [Implementación de operaciones de negocio
  mediante funciones de base de datos](#_Implementación_de_operaciones).

- **newTaskNotification**: especifica el periodo de espera para enviar
  la notificación de nuevas tareas a los usuarios designados para
  ejecutar esta clase de procesos. Es una expresión para calcular un
  valor relativo a la fecha y hora de la ejecución del disparador que da
  origen a la tarea. Escriba un número entero, mayor o igual que cero,
  seguido de una letra que identifique el intervalo de tiempo. La letra
  **D** mayúscula corresponde a días; la **h** minúscula, a horas; y la
  **m** minúscula, a minutos. Si especifica el número sin la letra, el
  intervalo será en minutos. Este atributo no tiene valor
  predeterminado. Si no se especifica, no se envían notificaciones para
  esta clase de procesos.

- **notifySupervisor**: especifica si la notificación de nuevas tareas a
  los usuarios designados para ejecutar esta clase de procesos también
  se debe enviar, o no, a los supervisores de tales usuarios.
  Especifique true para enviar la notificación a los supervisores. El
  valor predeterminado de este atributo es false. Este atributo solo se
  utiliza si se especificó el valor de **newTaskNotification**.

- **notifyAssignment**: especifica si se debe enviar, o no, una
  notificación a los usuarios cuando su supervisor les asigna la
  responsabilidad de realizar una tarea de esta clase de procesos. El
  valor predeterminado de este atributo es false.

- **notifyAssumption**: especifica si se debe enviar, o no, una
  notificación a los supervisores cuando alguno de sus supervisados
  asume la responsabilidad de realizar una tarea de esta clase de
  procesos. El valor predeterminado de este atributo es false.

- **notifyRelief**: especifica si se debe enviar, o no, una notificación
  a los usuarios cuando su supervisor les releva de la responsabilidad
  de realizar una tarea de esta clase de procesos. El valor
  predeterminado de este atributo es false.

- **notifyAbandonment**: especifica si se debe enviar, o no, una
  notificación a los supervisores cuando alguno de sus supervisados
  abandona la responsabilidad de realizar una tarea de esta clase de
  procesos que le fue asignada. El valor predeterminado de este atributo
  es false.

- **notifyCancellation**: especifica si se debe enviar, o no, una
  notificación a los usuarios que tienen asignada una tarea de esta
  clase de procesos cuando su supervisor, o el sistema, cancela esa
  tarea. El valor predeterminado de este atributo es false.

- **notifyCompletion**: especifica si se debe enviar, o no, una
  notificación a los supervisores cuando alguno de sus supervisados
  finaliza una tarea de esta clase de procesos. El valor predeterminado
  de este atributo es false.

- **unassignedTaskNotification**: especifica el periodo de espera para
  enviar la primera notificación de tareas no asignadas a los
  supervisores de los usuarios designados para ejecutar esta clase de
  procesos. Es una expresión para calcular un valor relativo a la fecha
  y hora de la ejecución del disparador que da origen a la tarea.
  Escriba un número entero, mayor o igual que cero, seguido de una letra
  que identifique el intervalo de tiempo. La letra **D** mayúscula
  corresponde a días; la **h** minúscula, a horas; y la **m** minúscula,
  a minutos. Si especifica el número sin la letra, el intervalo será en
  minutos. Este atributo no tiene valor predeterminado. Si no se
  especifica, no se envían notificaciones para esta clase de procesos.

- **unfinishedTaskNotification**: especifica el periodo de espera para
  enviar la primera notificación de tareas no realizadas a los
  supervisores de los usuarios designados para ejecutar esta clase de
  procesos. Es una expresión para calcular un valor relativo a la fecha
  y hora de la ejecución del disparador que da origen a la tarea.
  Escriba un número entero, mayor o igual que cero, seguido de una letra
  que identifique el intervalo de tiempo. La letra **D** mayúscula
  corresponde a días; la **h** minúscula, a horas; y la **m** minúscula,
  a minutos. Si especifica el número sin la letra, el intervalo será en
  minutos. Este atributo no tiene valor predeterminado. Si no se
  especifica, no se envían notificaciones para esta clase de procesos.

- **unassignedTaskEscalation**: especifica el periodo de espera para
  enviar la primera notificación de tareas no asignadas a los
  supervisores de los supervisores de los usuarios designados para
  ejecutar esta clase de procesos. Es una expresión para calcular un
  valor relativo a la fecha y hora de la ejecución del disparador que da
  origen a la tarea. Escriba un número entero, mayor o igual que cero,
  seguido de una letra que identifique el intervalo de tiempo. La letra
  **D** mayúscula corresponde a días; la **h** minúscula, a horas; y la
  **m** minúscula, a minutos. Si especifica el número sin la letra, el
  intervalo será en minutos. Este atributo no tiene valor
  predeterminado. Si no se especifica, no se envían notificaciones para
  esta clase de procesos.

- **unfinishedTaskEscalation**: especifica el periodo de espera para
  enviar la primera notificación de tareas no realizadas a los
  supervisores de los supervisores de los usuarios designados para
  ejecutar esta clase de procesos. Es una expresión para calcular un
  valor relativo a la fecha y hora de la ejecución del disparador que da
  origen a la tarea. Escriba un número entero, mayor o igual que cero,
  seguido de una letra que identifique el intervalo de tiempo. La letra
  **D** mayúscula corresponde a días; la **h** minúscula, a horas; y la
  **m** minúscula, a minutos. Si especifica el número sin la letra, el
  intervalo será en minutos. Este atributo no tiene valor
  predeterminado. Si no se especifica, no se envían notificaciones para
  esta clase de procesos.

- **nextUnassignedTaskNotification**: especifica el periodo de espera
  para enviar las sucesivas notificaciones de tareas no asignadas a los
  supervisores de los usuarios designados para ejecutar esta clase de
  procesos. Es una expresión para calcular un valor relativo a la fecha
  y hora de la anterior notificación de esta categoría. Escriba un
  número entero, mayor o igual que cero, seguido de una letra que
  identifique el intervalo de tiempo. La letra **D** mayúscula
  corresponde a días; la **h** minúscula, a horas; y la **m** minúscula,
  a minutos. Si especifica el número sin la letra, el intervalo será en
  minutos. Este atributo no tiene valor predeterminado. Si no se
  especifica, no se envían notificaciones para esta clase de procesos.

- **nextUnfinishedTaskNotification**: especifica el periodo de espera
  para enviar las sucesivas notificaciones de tareas no realizadas a los
  supervisores de los usuarios designados para ejecutar esta clase de
  procesos. Es una expresión para calcular un valor relativo a la fecha
  y hora de la anterior notificación de esta categoría. Escriba un
  número entero, mayor o igual que cero, seguido de una letra que
  identifique el intervalo de tiempo. La letra **D** mayúscula
  corresponde a días; la **h** minúscula, a horas; y la **m** minúscula,
  a minutos. Si especifica el número sin la letra, el intervalo será en
  minutos. Este atributo no tiene valor predeterminado. Si no se
  especifica, no se envían notificaciones para esta clase de procesos.

- **nextUnassignedTaskEscalation**: especifica el periodo de espera para
  enviar las sucesivas notificaciones de tareas no asignadas a los
  supervisores de los supervisores de los usuarios designados para
  ejecutar esta clase de procesos. Es una expresión para calcular un
  valor relativo a la fecha y hora de la anterior notificación de esta
  categoría. Escriba un número entero, mayor o igual que cero, seguido
  de una letra que identifique el intervalo de tiempo. La letra **D**
  mayúscula corresponde a días; la **h** minúscula, a horas; y la **m**
  minúscula, a minutos. Si especifica el número sin la letra, el
  intervalo será en minutos. Este atributo no tiene valor
  predeterminado. Si no se especifica, no se envían notificaciones para
  esta clase de procesos.

- **nextUnfinishedTaskEscalation**: especifica el periodo de espera para
  enviar las sucesivas notificaciones de tareas no realizadas a los
  supervisores de los supervisores de los usuarios designados para
  ejecutar esta clase de procesos. Es una expresión para calcular un
  valor relativo a la fecha y hora de la anterior notificación de esta
  categoría. Escriba un número entero, mayor o igual que cero, seguido
  de una letra que identifique el intervalo de tiempo. La letra **D**
  mayúscula corresponde a días; la **h** minúscula, a horas; y la **m**
  minúscula, a minutos. Si especifica el número sin la letra, el
  intervalo será en minutos. Este atributo no tiene valor
  predeterminado. Si no se especifica, no se envían notificaciones para
  esta clase de procesos.

- **automaticAssumption** especifica si el usuario, cuyas acciones
  generan una tarea de esta clase de procesos, automáticamente asume, o
  no, la responsabilidad de realizar esa tarea. La asunción automática
  solo será posible si ejecutar el proceso es tarea del usuario y éste
  está debidamente autorizado para hacerlo sobre el recurso que
  corresponde a la tarea; además, si la tarea se dispara por ejecutar la
  función insert, la asunción se produce solo si la entidad tiene
  propiedad usuario (vea [Anotación
  UserProperty](meta-programacion-entidades-parte-2#anotación-userproperty)) o propiedad propietario (vea
  [Anotación OwnerProperty](meta-programacion-entidades-parte-2#anotación-ownerproperty)). Si tiene ambas,
  se utiliza la propiedad usuario. El valor predeterminado de este
  atributo es false.

- **treeStructureModifier** especifica si la operación modifica la
  propiedad padre de la entidad y, por lo tanto, su estructura de árbol.
  Una estructura de árbol es una caracterización física de un objeto y
  sus componentes que por su configuración se asemeja o recuerda a un
  árbol, en el sentido de que sus ramificaciones tienden a converger en
  un origen o raíz. Se utiliza comúnmente para representar gráficamente
  la naturaleza jerárquica de una estructura. Este elemento solo aplica
  si la entidad es jerárquica, es decir, tiene una relación de
  varios-a-uno con ella misma y la propiedad que establece tal relación
  ha sido designada como propiedad padre (vea [Anotación
  ParentProperty](meta-programacion-entidades-parte-2#anotación-parentproperty)). El valor predeterminado
  de este atributo es false.

- **deadline**: especifica el máximo periodo de tiempo en el que se
  deberían realizar las tareas de esta clase de procesos. Es una
  expresión para calcular un valor relativo a la fecha y hora de la
  ejecución del disparador que da origen a la tarea. Escriba un número
  entero, mayor o igual que cero, seguido de una letra que identifique
  el intervalo de tiempo. La letra **D** mayúscula corresponde a días;
  la **h** minúscula, a horas; y la **m** minúscula, a minutos. Si
  especifica el número sin la letra, el intervalo será en minutos. Este
  atributo no tiene valor predeterminado. Si no se especifica, no se
  calcula la fecha/hora límite para esta clase de procesos.

- **priority**: especifica la prioridad de las tareas de esta clase de
  procesos. Debe ser un número entero, mayor o igual que cero. El valor
  predeterminado de este atributo es 0 (la mínima prioridad).

- **processingGroup**: especifica el código que identifica el grupo de
  procesamiento al que pertenece la operación. Las aplicaciones
  generadas con **jee2** no permiten la ejecución simultánea de
  operaciones de un mismo grupo.

- **bpl** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o no,
  generar código BPL (Business Process Logic) para la operación. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para generar código BPL; en caso contrario, seleccione
  FALSE. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es el valor del elemento **bpl** de la
  anotación [EntityCodeGen](meta-programacion-entidades-parte-1#anotación-entitycodegen) de la entidad a la
  que pertenece la operación; por lo tanto, el valor predeterminado
  también depende del valor especificado mediante el método
  [setDefaultEntityCodeGenBPL](meta-programacion-proyectos#método-setdefaultentitycodegenbpl) del
  proyecto maestro. El valor de este elemento también se puede
  especificar mediante el método **setBplCodeGenEnabled** de la
  meta‑operación.

- **sql** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe, o no,
  generar código SQL para la operación. Su valor es uno de los elementos
  de la enumeración **Kleenean**. Seleccione TRUE para generar código
  SQL; en caso contrario, seleccione FALSE. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  el valor del elemento **sql** de la anotación
  [EntityCodeGen](meta-programacion-entidades-parte-1#anotación-entitycodegen) de la entidad a la que
  pertenece la operación; por lo tanto, el valor predeterminado también
  depende del valor especificado mediante el método
  [setDefaultEntityCodeGenSQL](meta-programacion-proyectos#método-setdefaultentitycodegensql) del
  proyecto maestro. El valor de este elemento también se puede
  especificar mediante el método **setSqlCodeGenEnabled** de la
  meta‑operación.

- **serviceable**: indica si se debe, o no, generar código BWS (Business
  Web Service) para la operación. Su valor es uno de los elementos de la
  enumeración Kleenean. Seleccione TRUE para generar código BWS; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es FALSE. El valor de
  este elemento también se puede especificar mediante el método
  **setServiceable** de la meta‑operación. La generación del código BWS
  también depende del valor especificado mediante los métodos
  [setInternetAccessAllowed](meta-programacion-proyectos#método-setwebservicesenabled) y
  [setWebServicesEnabled](meta-programacion-proyectos#método-setwebservicesenabled) del proyecto
  maestro, del elemento **bpl** de esta anotación y del elemento **bws**
  de la anotación [EntityCodeGen](meta-programacion-entidades-parte-1#anotación-entitycodegen) de la
  entidad a la que pertenece la operación. Las aplicaciones generadas
  con **jee2** implementan los Business Web Services mediante servicios
  web RESTful.

#### Anotación ProcedureOperationClass

La anotación **ProcedureOperationClass** se utiliza para establecer
atributos de meta‑operaciones que extienden la clase
**ProcedureOperation**. Los elementos de la anotación son**:**

- **type** {COMPOUND, SIMPLE, <u>VOID</u>}: especifica el tipo de
  procedimiento. Su valor es uno de los elementos de la enumeración
  **ProcedureType**. Seleccione COMPOUND, SIMPLE o VOID si el
  procedimiento retorna un tipo de dato compuesto (tabla, récord, etc.),
  un tipo de dato simple (primitivo), o no retorna un valor,
  respectivamente. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado es VOID.

- **dataType** {NULL, BOOLEAN, CHAR, VARCHAR, INTEGER, <u>BIGINT</u>,
  DECIMAL, NUMERIC, DATE, TIME, TIMESTAMP, OTHER}: especifica el tipo de
  dato que retorna el procedimiento. Este elemento solo se utiliza si el
  procedimiento es SIMPLE, ya que todo procedimiento COMPOUND retorna
  OTHER y todo procedimiento VOID retorna NULL. Su valor es uno de los
  elementos de la enumeración **ProcedureDataType**. Seleccione el
  elemento que corresponda al tipo de dato retornado por el
  procedimiento SQL. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado de un procedimiento SIMPLE es BIGINT.

**Nota**: en esta versión del generador **jee2**, la anotación
**ProcedureOperationClass** no tiene efecto en la generación de código;
todos los procedimientos son del tipo VOID y, por lo tanto, retornan
NULL. Futuras versiones podrían utilizar los demás valores posibles de
los elementos **type** y **dataType**.

### Definición de atributos de operaciones mediante métodos

Una parte de los atributos de una operación se establece decorando la
meta‑operación con anotaciones, tal como se describe en la sección
[Definición de atributos de operaciones mediante
anotaciones](#definición-de-atributos-de-operaciones) de este mismo
documento. Otra parte de los atributos se establece incluyendo el
*setter* correspondiente en el método apropiado de la meta‑operación,
tal como se describe a continuación.

Los métodos para establecer atributos de meta‑operaciones son:

- [addAllocationStrings](#método-addallocationstrings-1)

- [setConfirmationIconClass](#método-setconfirmationiconclass)

- [setDefaultActionLabel](#método-setdefaultactionlabel)

- [setDefaultCollectionLabel](#método-setdefaultcollectionlabel-1)

- [setDefaultCollectionShortLabel](#método-setdefaultcollectionshortlabel-1)

- [setDefaultDescription](#método-setdefaultdescription-11)

- [setDefaultShortDescription](#método-setdefaultshortdescription-11)

- [setDefaultLabel](#método-setdefaultlabel-6)

- [setDefaultShortLabel](#método-setdefaultshortlabel-6)

- [setDefaultConfirmationMessage](#método-setdefaultconfirmationmessage)

- [setDefaultSuccessMessage](#método-setdefaultsuccessmessage)

- [setLocalizedActionLabel](#método-setlocalizedactionlabel)

- setLocalizedCollectionLabel

- [setLocalizedCollectionShortLabel](#método-setlocalizedcollectionshortlabel-1)

- [setLocalizedDescription](#método-setlocalizeddescription-11)

- [setLocalizedShortDescription](#método-setlocalizedshortdescription-11)

- [setLocalizedLabel](#método-setlocalizedlabel-6)

- [setLocalizedShortLabel](#método-setlocalizedshortlabel-6)

- [setLocalizedConfirmationMessage](#método-setlocalizedconfirmationmessage)

- [setLocalizedSuccessMessage](#método-setlocalizedsuccessmessage)

- [setBplCodeGenEnabled](#método-setbplcodegenenabled-1)

- [setServiceable](#método-setserviceable)

- [setSqlCodeGenEnabled](#método-setsqlcodegenenabled-1)

- [addChartColor](#método-addchartcolor)

- [clearChartColorList](#método-clearchartcolorlist)

#### Método addAllocationStrings

El método **addAllocationStrings** de la meta‑operación se utiliza para
establecer sus *cadenas de asignación* (allocation strings). Las cadenas
de asignación permiten especificar meta‑entidades referenciadas por
expresiones de la meta‑operación, y que, por lo tanto, deben ser
construidas (*instanciadas*) al generar la aplicación.

El método **addAllocationStrings** debe ejecutarse en el método
**addAllocationStrings** (sin parámetros) de la meta‑operación y tiene
una sola firma, la cual se describe a continuación.

addAllocationStrings(String... strings)

Establece las *cadenas de asignación* (allocation strings) de la
meta‑operación. Su único parámetro es:

- **strings**: una o más cadenas de asignación (allocation strings).
  Cada cadena de asignación es una lista de referencias (meta‑parámetros
  que hacen referencia a otras meta‑entidades) separadas por puntos
  (siguiendo la notación de puntos de Java), comenzando por uno de los
  meta‑parámetros definidos en la meta‑operación.

#### Método setConfirmationIconClass

El método **setConfirmationIconClass** de la meta‑operación se utiliza
para establecer la clase del icono de confirmación de la operación.

El método **setConfirmationIconClass** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setConfirmationIconClass(String iconClass)

Establece la clase del icono de confirmación de la operación. Su único
parámetro es:

**iconClass**: clase del icono que se muestra en el diálogo de
confirmación.

#### Método setBplCodeGenEnabled

El método **setBplCodeGenEnabled** de la meta‑operación se utiliza para
especificar si se debe, o no, generar código BPL (Business Process
Logic) para la operación.

El método **setBplCodeGenEnabled** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setBplCodeGenEnabled(boolean enabled)

Establece si se debe, o no, generar código BPL para la operación. Su
único parámetro es:

- **enabled**: `true` o `false` para generar, o no, código BPL para la
  operación.

#### Método setServiceable

El método **setServiceable** de la meta‑operación se utiliza para
especificar si se debe, o no, generar código BWS (Business Web Service)
para la operación.

El método **setServiceable** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setServiceable(Kleenean serviceable)

Establece si se debe, o no, generar código BWS para la operación. Su
único parámetro es:

- **serviceable**: `TRUE` o `FALSE` para generar, o no, código BWS para
  la operación.

#### Método setSqlCodeGenEnabled

El método **setSqlCodeGenEnabled** de la meta‑operación se utiliza para
especificar si se debe, o no, generar código SQL para la operación.

El método **setSqlCodeGenEnabled** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setSqlCodeGenEnabled(boolean enabled)

Establece si se debe, o no, generar código SQL para la operación. Su
único parámetro es:

**enabled**: `true` o `false` para generar, o no, código SQL para la
operación.

#### Método setDefaultActionLabel

El método **setDefaultActionLabel** de la meta‑operación se utiliza para
establecer la etiqueta de acción de la operación que se utiliza en el
Menú de Acciones y se almacena en el archivo de recursos por defecto. En
caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener la etiqueta.

El método **setDefaultActionLabel** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultCollectionLabel(String actionLabel)

Establece la etiqueta de acción de la operación. Su único parámetro es:

- **actionLabel**: frase que se usa como etiqueta de acción de la
  operación.

#### Método setDefaultCollectionLabel

El método **setDefaultCollectionLabel** de la meta‑operación se utiliza
para establecer la etiqueta de colección de la operación que se almacena
en el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setDefaultCollectionLabel** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultCollectionLabel(String defaultLabel)

Establece la etiqueta de colección de la operación. Su único parámetro
es:

- **defaultLabel**: sustantivo plural que se usa como etiqueta de
  colección de la operación.

#### Método setDefaultCollectionShortLabel

El método **setDefaultCollectionShortLabel** de la meta‑operación se
utiliza para establecer la etiqueta corta de colección de la operación
que se almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la etiqueta.

El método **setDefaultCollectionShortLabel** debe ejecutarse en el
método **settleAttributes** de la meta‑operación y tiene una sola firma,
la cual se describe a continuación.

setDefaultCollectionShortLabel(String defaultLabel)

Establece la etiqueta corta de colección de la operación. Su único
parámetro es:

- **defaultLabel**: sustantivo plural, preferiblemente sin complementos,
  que se usa como etiqueta corta de colección de la operación.

#### Método setDefaultDescription

El método **setDefaultDescription** de la meta‑operación se utiliza para
establecer la descripción de la operación que se almacena en el archivo
de recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultDescription** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultDescription(String defaultDescription)

Establece la descripción de la operación. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen la
  operación.

#### Método setDefaultShortDescription

El método **setDefaultShortDescription** de la meta‑operación se utiliza
para establecer la descripción corta de la operación que se almacena en
el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setDefaultShortDescription** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultShortDescription(String defaultDescription)

Establece la descripción corta de la operación. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen brevemente
  la operación.

#### Método setDefaultLabel

El método **setDefaultLabel** de la meta‑operación se utiliza para
establecer la etiqueta de la operación que se almacena en el archivo de
recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setDefaultLabel** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultLabel(String defaultLabel)

Establece la etiqueta de la operación. Su único parámetro es:

- **defaultLabel**: sustantivo singular que se usa como etiqueta de la
  operación.

#### Método setDefaultShortLabel

El método **setDefaultShortLabel** de la meta‑operación se utiliza para
establecer la etiqueta corta de la operación que se almacena en el
archivo de recursos por defecto. En caso de que el archivo de recursos
para el idioma seleccionado por el usuario no esté disponible, la
interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setDefaultShortLabel** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultShortLabel(String defaultLabel)

Establece la etiqueta corta de la operación. Su único parámetro es:

- **defaultLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta de la operación.

#### Método setDefaultConfirmationMessage

El método **setDefaultConfirmationMessage** de la meta‑operación se
utiliza para establecer el mensaje de confirmación de la operación que
se almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el mensaje de confirmación.

El método **setDefaultConfirmationMessage** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultConfirmationMessage(String defaultMessage)

Establece el mensaje de confirmación de la operación. Su único parámetro
es:

- **defaultMessage**: mensaje que se muestra en el diálogo de
  confirmación.

#### Método setDefaultSuccessMessage

El método **setDefaultSuccessMessage** de la meta‑operación se utiliza
para establecer el mensaje de éxito de la operación que se almacena en
el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el mensaje de éxito.

El método **setDefaultSuccessMessage** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultSuccessMessage(String defaultMessage)

Establece el mensaje de éxito de la operación. Su único parámetro es:

- **defaultMessage**: mensaje que se muestra si la operación se ejecuta
  exitosamente.

#### Método setLocalizedActionLabel

El método **setLocalizedActionLabel** de la meta‑operación se utiliza
para establecer la etiqueta de acción de la operación que se utiliza en
el Menú de Acciones y se almacena en el archivo de recursos por defecto.
En caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener la etiqueta.

El método **setLocalizedActionLabel** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedActionLabel(Locale locale, String actionLabel)

Establece la etiqueta de acción de la operación. Sus parámetros son:

- **locale**: configuración regional.

- **actionLabel:** frase que se usa como etiqueta de acción de la
  operación.

#### Método setLocalizedCollectionLabel

El método **setLocalizedCollectionLabel** de la meta‑operación se
utiliza para establecer la etiqueta de colección de la operación que se
almacena en el archivo de recursos de configuración regional. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la etiqueta.

El método **setLocalizedCollectionLabel** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedCollectionLabel(Locale locale, String localizedLabel)

Establece la etiqueta de colección de la operación. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel:** sustantivo plural que se usa como etiqueta de
  colección de la operación.

#### Método setLocalizedCollectionShortLabel

El método **setLocalizedCollectionShortLabel** de la meta‑operación se
utiliza para establecer la etiqueta corta de colección de la operación
que se almacena en el archivo de recursos de configuración regional. En
caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener el valor de la etiqueta.

El método **setLocalizedCollectionShortLabel** debe ejecutarse en el
método **settleAttributes** de la meta‑operación y tiene una sola firma,
la cual se describe a continuación.

setLocalizedCollectionShortLabel(Locale locale, String localizedLabel)

Establece la etiqueta corta de colección de la operación. Sus parámetros
son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo plural, preferiblemente sin
  complementos, que se usa como etiqueta corta de colección de la
  operación.

#### Método setLocalizedDescription

El método **setLocalizedDescription** de la meta‑operación se utiliza
para establecer la descripción de la operación que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedDescription** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedDescription(Locale locale, String localizedDescription)

Establece la descripción de la operación. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen la
  operación.

#### Método setLocalizedShortDescription

El método **setLocalizedShortDescription** de la meta‑operación se
utiliza para establecer la descripción corta de la operación que se
almacena en el archivo de recursos de configuración regional. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedShortDescription** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedShortDescription(Locale locale, String localizedDescription)

Establece la descripción corta de la operación. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen brevemente
  la operación.

#### Método setLocalizedLabel

El método **setLocalizedLabel** de la meta‑operación se utiliza para
establecer la etiqueta de la operación que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setLocalizedLabel** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedLabel(Locale locale, String localizedLabel)

Establece la etiqueta de la operación. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular que se usa como etiqueta de la
  operación.

#### Método setLocalizedShortLabel

El método **setLocalizedShortLabel** de la meta‑operación se utiliza
para establecer la etiqueta corta de la operación que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la etiqueta.

El método **setLocalizedShortLabel** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedShortLabel(Locale locale, String localizedLabel)

Establece la etiqueta corta de la operación. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta de la operación.

#### Método setLocalizedConfirmationMessage

El método **setLocalizedConfirmationMessage** de la meta‑operación se
utiliza para establecer el mensaje de confirmación de la operación que
se almacena en el archivo de recursos de configuración regional. En caso
de que el archivo de recursos para el idioma seleccionado por el usuario
no esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el mensaje de confirmación.

El método **setLocalizedConfirmationMessage** debe ejecutarse en el
método **settleAttributes** de la meta‑operación y tiene una sola firma,
la cual se describe a continuación.

setLocalizedConfirmationMessage(Locale locale, String localizedMessage)

Establece el mensaje de confirmación de la operación. Sus parámetros
son:

- **locale**: configuración regional.

- **localizedMessage**: mensaje que se muestra en el diálogo de
  confirmación.

#### Método setLocalizedSuccessMessage

El método **setLocalizedSuccessMessage** de la meta‑operación se utiliza
para establecer el mensaje de éxito de la operación que se almacena en
el archivo de recursos de configuración regional. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el mensaje de éxito.

El método **setLocalizedSuccessMessage** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedSuccessMessage(Locale locale, String localizedMessage)

Establece el mensaje de éxito de la operación. Sus parámetros son:

- **locale**: configuración regional.

- **localizedMessage**: mensaje que se muestra si la operación se
  ejecuta exitosamente.

#### Método addChartColor

El método **addChartColor** de la meta‑operación se utiliza para agregar
colores a la lista de colores utilizada para generar informes gráficos.
Solo aplica a operaciones de la clase **ReportOperation**. Los colores
se agregan al final de la lista. Para especificar todos los colores,
primero se deben remover los colores almacenados inicialmente en la
lista, ejecutando el método **clearChartColorList**.

El método **addChartColor** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

addChartColor(Color... colors)

Agrega colores a la lista de colores utilizada para generar informes
gráficos. Su único parámetro es:

- **colors**: uno o más objetos de la clase **java.awt.Color**
  (separados por una coma).

#### Método clearChartColorList

El método **clearChartColorList** de la meta‑operación se utiliza para
remover todos los colores almacenados en la lista de colores utilizada
para generar informes gráficos. Solo aplica a operaciones de la clase
**ReportOperation**.

El método **clearChartColorList** debe ejecutarse en el método
**settleAttributes** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

clearChartColorList()

Remueve todos los colores almacenados en la lista de colores utilizada
para generar informes gráficos. Este método no tiene parámetros.

## Definición de parámetros

> Cada uno de los parámetros de la operación se debe definir como un
> campo de la meta‑operación. A los campos de la meta‑operación que
> definen parámetros se les conoce como **meta‑parámetros**.

Los meta‑parámetros se deben definir mediante una clase Java que
implemente, directa o indirectamente, la interfaz **Parameter**.

> En función del tipo de dato del parámetro que definen, los
> meta‑parámetros se dividen en dos grupos:

- **Primitivos**: si el parámetro es de un tipo primitivo o elemental,
  es decir, Boolean, Character, String, BigDecimal, BigInteger, Byte,
  Double, Float, Integer, Long, Short, Date, Time o Timestamp.

- **Referenciales**: si el parámetro es una referencia a una entidad.

Para definir meta‑parámetros primitivos se utilizan las siguientes
clases:

- **BigDecimalParameter**: para definir números decimales, con signo,
  precisión y escala variable.

- **BigIntegerParameter**: para definir números enteros, con signo y
  precisión variable.

- **BinaryParameter**: para definir “objetos binarios” (imágenes,
  vídeos, etc.).

- **BooleanParameter**: para definir booleanos (TRUE o FALSE).

- **ByteParameter**: para definir números enteros, con signo, entre -128
  y 127.

- **CharacterParameter**: para definir un solo carácter (letra, dígito o
  carácter especial).

- **DateParameter**: para definir fechas.

- **DoubleParameter**: para definir una representación de coma flotante
  de números reales (floating point) en formato (precisión) doble.

- **FloatParameter**: para definir una representación de coma flotante
  de números reales (floating point) en formato (precisión) simple.

- **IntegerParameter**: para definir números enteros, con signo, entre
  -2.147.483.648 y 2.147.483.647.

- **LongParameter**: para definir números enteros, con signo, entre
  -9.223.372.036.854.775.808 y 9.223.372.036.854.775.807.

- **ShortParameter**: para definir números enteros, con signo, entre
  -32.768 y 32.767.

- **StringParameter**: para definir cadenas de caracteres de longitud
  variable.

- **TimeParameter**: para definir horas.

- **TimestampParameter**: para definir “sellos de tiempo” (timestamps),

A partir de la versión 5.0, también están disponibles las siguientes
extensiones de **StringParameter**:

- **EmailAddressParameter**: cadenas de máximo 254 caracteres, que
  incluyen descripciones, validaciones y mensajes de error propios de
  direcciones de correo electrónico.

- **InternationalPhoneNumberParameter**: cadenas de máximo 20
  caracteres, que incluyen descripciones, validaciones y mensajes de
  error propios de números telefónicos, en formato internacional.

- **InternationalSmartphoneNumberParameter**: cadenas de máximo 20
  caracteres, que incluyen descripciones, validaciones y mensajes de
  error propios de números telefónicos inteligentes, en formato
  internacional.

- **LocalPhoneNumberParameter**: cadenas de máximo 20 caracteres, que
  incluyen descripciones, validaciones y mensajes de error propios de
  números telefónicos, en formato local (sin código de país).

- **LocalSmartphoneNumberParameter**: cadenas de máximo 20 caracteres,
  que incluyen descripciones, validaciones y mensajes de error propios
  de números telefónicos inteligentes, en formato local (sin código de
  país).

Para definir meta‑parámetros referenciales se utiliza cualquier
meta‑entidad. Tanto la clase **AbstractPersistentEntity** como la clase
**AbstractPersistentEnumerationEntity**, utilizadas para definir
meta‑entidades, implementan la interfaz **Parameter**.

Todo meta‑parámetro, primitivo o referencial, se debe definir sin
modificador de acceso (access modifier), con el modificador public o con
el modificador protected.

Continuando con el ejemplo de la meta‑operación RegistrarMatrimonio de
la meta‑entidad Persona, a continuación, se ilustra la definición de
meta‑parámetros.

``` java
@ProcessOperationClass
@OperationClass(access = OperationAccess.RESTRICTED)
public class RegistrarMatrimonio extends ProcessOperation {

    @InstanceReference
    @Allocation(maxDepth = 1, maxRound = 0)
    protected Persona persona;

    @ParameterField(required = Kleenean.TRUE)
    protected DateParameter fechaMatrimonio;

}
```

### Definición de atributos de parámetros mediante anotaciones

Una parte de los atributos de un parámetro se establece decorando el
meta‑parámetro con anotaciones, tal como se describe a continuación.
Otra parte de los atributos se establece incluyendo el *setter*
correspondiente en el método apropiado de la meta‑operación, tal como se
describe en la sección [Definición de atributos de parámetros mediante
métodos](#definición-de-atributos-de-parámetros-mediante-métodos) de
este mismo documento.

El valor de algunos atributos se puede establecer mediante una anotación
y también mediante un setter; en esos casos, cuando el valor es
especificado con la anotación y con el setter, el valor del atributo
será el especificado con la anotación.

Las anotaciones para establecer atributos de meta‑parámetros se dividen
en los siguientes grupos:

- Anotaciones básicas:

  - [ParameterField](#anotación-parameterfield)

  - [PasswordField](#anotación-passwordfield-1)

  - [BigDecimalField](#anotación-bigdecimalfield-1)

  - [BigIntegerField](#anotación-bigintegerfield-1)

  - [BooleanField](#anotación-booleanfield-1)

  - [NumericField](#anotación-numericfield-1)

  - [StringField](#anotación-stringfield-1)

  - [DateField](#anotación-datefield-1)

  - [TimeField](#anotación-timefield-1)

  - [TimestampField](#anotación-timestampfield-1)

- Anotaciones para establecer el rol del parámetro en la operación:

  - [InstanceReference](#anotación-instancereference)

- Anotaciones para meta‑parámetros referenciales:

  - [Allocation](#_Anotación_Allocation_2)

  - [EntityReferenceConversionValidation](#anotación-entityreferenceconversionvalidation-2)

  - [EntityReferenceDisplay](#anotación-entityreferencedisplay-2)

  - [EntityReferenceSearch](#anotación-entityreferencesearch-2)

  - [Filter](#anotación-filter-1)

- Otras anotaciones:

  - [EmbeddedDocument](#anotación-embeddeddocument-1)

  - [FileReference](#anotación-filereference-1)

  - [UniformResourceLocator](#anotación-uniformresourcelocator-1)

#### Anotación Allocation

La anotación **Allocation** se utiliza para establecer límites a la
instanciación de los meta‑parámetros referenciales de la operación.
Estos límites se deben ajustar en función de las expresiones programadas
en la meta‑operación, ya que éstas pueden utilizar propiedades de
entidades referenciadas. Si una expresión utiliza una propiedad de una
entidad referenciada que está fuera de alcance (out-of-scope) entonces,
al generar la aplicación, se produce un **NullPointerException** en la
instrucción correspondiente a la expresión. La solución a este problema
es aumentar los límites establecidos (explícitamente o por omisión) para
la instanciación del meta‑parámetro referencial que está fuera de
alcance.

El primero de los límites determina la profundidad máxima que se puede
alcanzar al instanciar el meta‑parámetro. Las propiedades de cada
meta‑parámetro tienen profundidad 1. Las propiedades de las entidades
referenciadas en el meta‑parámetro tienen profundidad 2. Las propiedades
de las entidades referenciadas por las entidades referenciadas en el
meta‑parámetro tienen profundidad 3, y así sucesivamente, ad-infinitum.

El segundo de los límites determina la cantidad máxima de referencias
circulares que se puede alcanzar al instanciar un meta‑parámetro. Una
referencia circular es una referencia a la misma entidad, hecha de forma
directa o indirecta (en otras palabras, hecha a cualquier profundidad).

Los elementos de la anotación son**:**

- **maxDepth**: específica la profundidad máxima del meta‑parámetro. Su
  valor debe ser un número entero mayor o igual a 1. El valor
  predeterminado es 1.

- **maxRound**: específica la cantidad máxima de referencias circulares
  del meta‑parámetro. Su valor debe ser un número entero mayor o igual
  a 0. El valor predeterminado es 0.

**Nota**: Si un meta‑parámetro referencial no es anotado con
@Allocation, cada una de las referencias de la meta‑entidad que
corresponde al meta‑parámetro son instanciadas de acuerdo a su
@Allocation, de manera que se puedan comprobar las expresiones definidas
en esa meta‑entidad. Esto es especialmente importante si se especifica
un filtro de búsqueda del valor de la referencia del parámetro (vea el
método [setSearchQueryFilter](#método-setsearchqueryfilter-1)), o si es
el parámetro hace referencia a la instancia de la entidad de la
operación (vea la anotación
[InstanceReference](#anotación-instancereference)), y la operación solo
puede ejecutarse en determinados estados de la entidad. Por eso se
recomienda no anotar los meta‑parámetros con @Allocation, a menos que
alguna de las expresiones de la operación requiera de mayor profundidad.

##### *Uso de Entidades Superficiales*

Una *entidad superficial* es una entidad que no hace referencia a otra
entidad; en otras palabras, todas sus propiedades son primitivas. En
contraposición, una *entidad profunda* es una entidad que si hace
referencia a otras entidades.

El uso de entidades superficiales permite reducir la memoria necesaria
para generar la aplicación. Si un parámetro de una operación, `O1`, hace
referencia a una entidad, `E2`, y ninguna de las expresiones de `O1`
utiliza las referencias definidas en `E2`, el meta‑parámetro de `O1` que
hace referencia a `E2` se puede definir utilizando la meta‑entidad
superficial de `E2`. Para ello, habría que definir una *jerarquía de
clases lineal* (una jerarquía de clases en la que ninguna clase es
extendida por más de una subclase) de al menos dos meta‑entidades de
`E2`: una meta‑entidad superficial, `meta.entidad.superficial.E2`, que
sea extendida por una meta‑entidad profunda, `meta.entidad.profunda.E2`.
Además, si ninguna referencia a `E2` se define utilizando
`meta.entidad.profunda.E2`, para que la aplicación generada la incluya
se debe hacer referencia a ella en la [definición de alguno de los
módulos del proyecto](meta-programacion-proyectos#definición-de-módulos).

#### Anotación BigDecimalField

La anotación **BigDecimalField** se utiliza para establecer atributos de
parámetros **BigDecimalParameter**. Los elementos de la anotación
son**:**

- **precision** \[1:60\]: específica la precisión o cantidad de dígitos
  significativos del parámetro. Su valor debe ser un número entero entre
  1 y 60. El valor predeterminado es 16. El valor de este elemento
  también se puede especificar mediante el método **setPrecision** del
  meta‑parámetro.

- **scale**: \[0:60\]: específica la escala o cantidad de decimales del
  parámetro. Su valor debe ser un número entero entre 0 y 60 y debe ser
  menor o igual a **precision**. El valor predeterminado es 2 si
  **precision** es mayor o igual a 2; de lo contrario, es el valor de
  **precision**, lo cual define números sin parte entera. El valor de
  este elemento también se puede especificar mediante el método
  **setScale** del meta‑parámetro.

#### Anotación BigIntegerField

La anotación **BigIntegerField** se utiliza para establecer atributos de
parámetros **BigIntegerParameter**. El único elemento de la anotación
es**:**

- **precision** \[1:60\]: específica la precisión o cantidad de dígitos
  significativos del parámetro. Su valor debe ser un número entero entre
  1 y 60. El valor predeterminado es 16. El valor de este elemento
  también se puede especificar mediante el método **setPrecision** del
  meta‑parámetro.

#### Anotación BooleanField

La anotación **BooleanField** se utiliza para establecer atributos de
parámetros **BooleanParameter**. Esta anotación tiene un único elemento,
el cual se describe a continuación**:**

- **displayType** {<u>UNSPECIFIED</u>, DROPDOWN, CHECKBOX, TOGGLE}:
  indica el tipo de componente que se utiliza para mostrar el valor del
  parámetro en las vistas (páginas) de procesamiento. Su valor es uno de
  los elementos de la enumeración **BooleanDisplayType**. Seleccione
  DROPDOWN, CHECKBOX o TOGGLE para utilizar una lista desplegable, una
  casilla de verificación o un interruptor de palanca, respectivamente.
  Las opciones CHECKBOX y TOGGLE solo aplican si el parámetro es
  requerido (vea el elemento **required** de la [Anotación
  ParameterField](#anotación-parameterfield)). Alternativamente, omita
  el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es y
  el establecido mediante el método **setDefaultBooleanDisplayType** del
  proyecto Maestro, si el parámetro es requerido; y DROPDOWN si no lo
  es. El valor de este elemento también se puede especificar mediante el
  método **setBooleanDisplayType** del meta‑parámetro.

#### Anotación DateField

La anotación **DateField** se utiliza para establecer atributos de
parámetros **DateParameter**. Los elementos de la anotación son:

- **disabledWeekends** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  valor del parámetro puede ser, o no, un día de fin de semana (sábado o
  domingo). Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione FALSE si el valor del parámetro puede ser un
  día de fin de semana; en caso contrario, seleccione TRUE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE. El valor de este elemento también se puede
  especificar mediante el método **setDisabledWeekends** del
  meta‑parámetro.

- **disabledWeekdays** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  valor del parámetro puede ser, o no, un día de semana (lunes a
  viernes). Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione FALSE si el valor del parámetro puede ser un
  día de semana; en caso contrario, seleccione TRUE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE. El valor de este elemento también se puede especificar mediante
  el método **setDisabledWeekdays** del meta‑parámetro.

- **disabledHolidays** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  valor del parámetro puede ser, o no, un día feriado. Su valor es uno
  de los elementos de la enumeración **Kleenean**. Seleccione FALSE si
  el valor del parámetro puede ser un día feriado; en caso contrario,
  seleccione TRUE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es FALSE. El valor de este elemento
  también se puede especificar mediante el método
  **setDisabledHolidays** del meta‑parámetro.

- **disabledDays** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el valor
  del parámetro puede ser, o no, cualquier día de la semana que no sea
  excluido por otro elemento de esta anotación. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione FALSE si el valor
  del parámetro puede ser cualquier día de la semana; en caso contrario,
  seleccione TRUE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es FALSE. Este elemento es relevante
  solo si también se específica el valor del elemento **validator**, ya
  que los componentes de validación generados no lo utilizan.

- **disabledDates** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  valor del parámetro puede ser, o no, cualquier fecha que no sea
  excluida por otro elemento de esta anotación. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione FALSE si el valor
  del parámetro puede ser cualquier fecha; en caso contrario, seleccione
  TRUE. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es FALSE. Este elemento es relevante solo
  si también se específica el valor del elemento **validator**, ya que
  los componentes de validación generados no lo utilizan.

- **yearRange** \[<u>5</u>:100\]: específica el intervalo predeterminado
  del año para este parámetro. Su valor debe ser un número entero entre
  5 y 100. El valor predeterminado es 5. El valor de este elemento
  también se puede especificar mediante el método **setYearRange** del
  meta‑parámetro.

- **converter:** específica el nombre de un componente personalizado que
  permite convertir el valor del parámetro. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialConverterName** del meta‑parámetro.

- **validator:** específica el nombre de un componente personalizado que
  permite validar el valor del parámetro. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialValidatorName** del meta‑parámetro.

#### Anotación EmbeddedDocument

La anotación **EmbeddedDocument** se utiliza para especificar atributos
de un parámetro **StringParameter** que contiene la definición de un
documento incrustado. Los elementos de la anotación son:

- **sourceType** {<u>UNSPECIFIED</u>, IFRAME, URL, BOTH}: indica el tipo
  de definición de documento incrustado que puede almacenar el
  parámetro. Su valor es uno de los elementos de la enumeración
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
  **setEmbeddedDocumentType** del meta-parámetro.

- **style** {<u>UNSPECIFIED</u>, FIELD, POPUP}: indica el tipo de
  presentación del documento incrustado. Su valor es uno de los
  elementos de la enumeración **EmbeddedDocumentStyle**. Seleccione
  FIELD para presentar el documento en el campo de la vista (página)
  correspondiente al parámetro. Seleccione POPUP para presentar el
  documento en una ventana emergente. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FIELD. El valor de este elemento también se puede especificar mediante
  el método **setEmbeddedDocumentStyle** del meta-parámetro.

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
  se puede especificar mediante el método **setResizable** del
  meta-parámetro.

- **frameBorder** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se debe
  mostrar o no un borde alrededor del documento en la vista. Este
  elemento solo se utiliza si el valor especificado, o determinado, para
  el elemento **sourceType** es URL o BOTH; si es BOTH, solo se utiliza
  cuando el valor del parámetro sea una URL. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE para mostrar
  el borde; en caso contrario, seleccione FALSE. Alternativamente, omita
  el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo
  depende de la plataforma. El valor de este elemento también se puede
  especificar mediante el método **setFrameBorder** del meta-parámetro.

- **encryptedMedia** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se
  permite mostrar, o no, documentos encriptados. Este elemento solo se
  utiliza si el valor especificado, o determinado, para el elemento
  **sourceType** es URL o BOTH; si es BOTH, solo se utiliza cuando el
  valor del parámetro sea una URL. Su valor es uno de los elementos de
  la enumeración **Kleenean**. Seleccione TRUE para permitir mostrar
  documentos encriptados; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo depende de la plataforma. El valor de este elemento
  también se puede especificar mediante el método **setEncryptedMedia**
  del meta-parámetro.

- **accelerometer** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se
  permite utilizar, o no, el acelerómetro del dispositivo al mostrar los
  documentos. Este elemento solo se utiliza si el valor especificado, o
  determinado, para el elemento **sourceType** es URL o BOTH; si es
  BOTH, solo se utiliza cuando el valor del parámetro sea una URL. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para permitir el uso del acelerómetro; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo depende de la
  plataforma. El valor de este elemento también se puede especificar
  mediante el método **setAccelerometer** del meta-parámetro.

- **autoplay** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se permite
  utilizar, o no, la función de reproducción automática para mostrar los
  documentos. Este elemento solo se utiliza si el valor especificado, o
  determinado, para el elemento **sourceType** es URL o BOTH; si es
  BOTH, solo se utiliza cuando el valor del parámetro sea una URL. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para permitir el uso de la función; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo depende de la plataforma. El valor
  de este elemento también se puede especificar mediante el método
  **setAutoplay** del meta-parámetro.

- **gyroscope** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se permite
  utilizar, o no, el giroscopio del dispositivo al mostrar los
  documentos. Este elemento solo se utiliza si el valor especificado, o
  determinado, para el elemento **sourceType** es URL o BOTH; si es
  BOTH, solo se utiliza cuando el valor del parámetro sea una URL. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para permitir el uso del giroscopio; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo depende de la
  plataforma. El valor de este elemento también se puede especificar
  mediante el método **setGyroscope** del meta-parámetro.

- **pictureInPicture** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se
  permite utilizar, o no, la función de imagen-en-imagen
  (picture-in-picture o PiP) para mostrar los documentos. Este elemento
  solo se utiliza si el valor especificado, o determinado, para el
  elemento **sourceType** es URL o BOTH; si es BOTH, solo se utiliza
  cuando el valor del parámetro sea una URL. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE para
  permitir el uso de la función; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo depende de la plataforma. El valor de este elemento
  también se puede especificar mediante el método
  **setPictureInPicture** del meta-parámetro.

- **fullScreen** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se permite
  mostrar, o no, los documentos en pantalla completa. Este elemento solo
  se utiliza si el valor especificado, o determinado, para el elemento
  **sourceType** es URL o BOTH; si es BOTH, solo se utiliza cuando el
  valor del parámetro sea una URL. Su valor es uno de los elementos de
  la enumeración **Kleenean**. Seleccione TRUE para permitir mostrar los
  documentos en pantalla completa; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo depende de la plataforma. El valor de este elemento
  también se puede especificar mediante el método **setFullScreen** del
  meta-parámetro.

- **sourceURLs**<!-- -->`[]`: especifica una o más
  [URL](https://es.wikipedia.org/wiki/Localizador_de_recursos_uniforme)
  de sitios válidos para definir el valor del parámetro. Para cada URL
  debe especificar al menos el
  [protocolo](https://es.wikipedia.org/wiki/Protocolo_de_red) y el
  [servidor o host](https://es.wikipedia.org/wiki/Host); opcionalmente
  puede especificar el [puerto de
  red](https://es.wikipedia.org/wiki/Puerto_de_red) y la
  [ruta](https://es.wikipedia.org/wiki/Ruta_(inform%C3%A1tica)). Si este
  elemento no se especifica, entonces el parámetro podrá contener una
  definición de documentos incrustados de cualquiera de los sitios en la
  [lista general](meta-programacion-apendices#lista-de-sitios-web-permitidos-o-no-permitidos)
  definida para la aplicación. El valor de este elemento también se
  puede especificar mediante el método **setEmbeddedDocumentURLs** del
  meta-parámetro.

- **searchURL**: especifica la URL de un sitio Web donde buscar el valor
  del parámetro. Por ejemplo: <https://calendar.google.com/calendar>,
  <https://www.google.com/maps>, <https://www.youtube.com>. Si se
  especifica el elemento **sourceURLs**, el valor predeterminado de
  **searchURL** se deriva de la primera de las URL de **sourceURLs**; y
  si no se especifica, el valor predeterminado es
  <https://www.google.com>. El valor de este elemento también se puede
  especificar mediante el método **setSearchURL**.

**Nota**: Si el parámetro está enlazado a una propiedad (vea el elemento
**linkedField** de la [Anotación
ParameterField](#anotación-parameterfield)), entonces el valor
predeterminado de cada elemento será el valor de ese elemento en la
anotación **EmbeddedDocument** de la propiedad enlazada.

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

La forma más sencilla de definir parámetros para que contengan la
definición de un calendario de Google Calendar es usando
**GoogleCalendarParameter**; esa clase extiende **StringParameter** e
inicializa el valor de los atributos propios de la definición de un
calendario de Google Calendar. Alternativamente, se pueden definir
utilizando la clase **StringParameter**, configurándola como se explica
a continuación:

- En la anotación **EmbeddedDocument** se debe especificar IFRAME en el
  elemento **sourceType**, GOOGLE_CALENDAR en el elemento **searchURL**,
  y EMBED_CALENDAR como única URL válida en el elemento **sourceURLs**;
  y en la anotación **StringField**, se debe especificar el convertidor
  especial GOOGLE_CALENDAR_EMBED_CONVERTER, como se muestra en el
  siguiente ejemplo.

``` java
@ParameterField
@EmbeddedDocument(sourceType = EmbeddedDocumentType.IFRAME,
    searchURL = GOOGLE_CALENDAR, sourceURLs = EMBED_CALENDAR)
@StringField(converter = GOOGLE_CALENDAR_EMBED_CONVERTER)
protected StringParameter calendario;
```

- Opcionalmente, se pueden utilizar constantes predefinidas en la
  entidad para establecer la descripción, la descripción corta y la
  descripción emergente del parámetro, como se muestra en el siguiente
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

La forma más sencilla de definir parámetros para que contengan la
definición de un mapa de Google Maps es usando **GoogleMapParameter**;
esa clase extiende **StringParameter** e inicializa el valor de los
atributos propios de la definición de un mapa de Google Maps.
Alternativamente, se pueden definir utilizando la clase
**StringParameter**, configurándola como se explica a continuación:

- En la anotación **EmbeddedDocument** se debe especificar IFRAME en el
  elemento **sourceType**, GOOGLE_MAPS en el elemento **searchURL**, y
  EMBED_MAPS como única URL válida en el elemento **sourceURLs**; y en
  la anotación **StringField**, se debe especificar el convertidor
  especial GOOGLE_MAPS_EMBED_CONVERTER, como se muestra en el siguiente
  ejemplo.

``` java
@ParameterField
@EmbeddedDocument(sourceType = EmbeddedDocumentType.IFRAME,
    searchURL = GOOGLE_MAPS, sourceURLs = EMBED_MAPS)
@StringField(converter = GOOGLE_MAPS_EMBED_CONVERTER)
protected StringParameter mapa;
```

- Opcionalmente, se pueden utilizar constantes predefinidas en la
  entidad para establecer la descripción, la descripción corta y la
  descripción emergente del parámetro, como se muestra en el siguiente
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

La forma más sencilla de definir parámetros para que contengan la
definición de un vídeo de YouTube es usando **YouTubeParameter**; esa
clase extiende **StringParameter** e inicializa el valor de los
atributos propios de la definición de un vídeo de YouTube.
Alternativamente, se pueden definir utilizando la clase
**StringParameter**, configurándola como se explica a continuación:

- En la anotación **EmbeddedDocument** se debe especificar IFRAME en el
  elemento **sourceType**, YOUTUBE en el elemento **searchURL**, y
  EMBED_YOUTUBE como única URL válida en el elemento **sourceURLs**; y
  en la anotación **StringField**, se debe especificar el convertidor
  especial YOUTUBE_EMBED_CONVERTER, como se muestra en el siguiente
  ejemplo.

``` java
@ParameterField
@EmbeddedDocument(sourceType = EmbeddedDocumentType.IFRAME,
    searchURL = YOUTUBE, sourceURLs = EMBED_YOUTUBE)
@StringField(converter = YOUTUBE_EMBED_CONVERTER)
protected StringParameter video;
```

- Opcionalmente, se pueden utilizar constantes predefinidas en la
  entidad para establecer la descripción, la descripción corta y la
  descripción emergente del parámetro, como se muestra en el siguiente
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
referencia (parámetro que hace referencia a otra entidad). Los elementos
de la anotación son:

- **customConverter** {<u>UNSPECIFIED</u>, TRUE, FALSE}: específica si
  existe un componente personalizado que permite convertir el valor del
  parámetro. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE si la aplicación tiene un componente
  personalizado para la conversión de la referencia. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE, en cuyo caso se utilizará el componente generado para la
  conversión. El valor de este elemento también se puede especificar
  mediante el método **setCustomConverterEntityReference** del
  meta‑parámetro.

- **restrictedAccess** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si es
  una referencia con o sin acceso restringido por las reglas de control
  de acceso. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE para que sea una referencia con acceso
  restringido; o FALSE, para que sea una referencia sin acceso
  restringido. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es TRUE. El valor de este elemento
  también se puede especificar mediante el método
  **setRestrictedAccessEntityReference** del meta‑parámetro.

#### Anotación EntityReferenceDisplay

La anotación **EntityReferenceDisplay** se utiliza para configurar la
forma en que las vistas (páginas) muestran el valor de un meta‑parámetro
referencial. Los elementos de la anotación que aplican a meta‑parámetros
son:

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
  valor predeterminado del atributo es El valor predeterminado del
  atributo es NAME. Si el valor es alguna de las opciones que incluyen
  NAME, y la entidad referenciada no tiene nombre, la página mostrará la
  clave alfanumérica en su lugar. Si el valor es alguna de las opciones
  que incluyen CHARACTER_KEY, y la entidad referenciada no tiene clave
  alfanumérica, la página mostrará la clave primaria en su lugar.

#### Anotación EntityReferenceSearch

La anotación **EntityReferenceSearch** se utiliza para configurar la
forma en que las vistas (páginas) implementan la búsqueda del valor de
un meta‑parámetro referencial y, adicionalmente, las vistas para mostrar
el detalle y agregar una nueva instancia de la entidad referenciada. Los
elementos de la anotación son**:**

- **searchType** {<u>UNSPECIFIED</u>, LIST, DISPLAY, NONE}: especifica
  el tipo de búsqueda. Su valor es uno de los elementos de la
  enumeración **SearchType**. Seleccione LIST, DISPLAY o NONE para
  buscar mediante una lista desplegable (drop-down list), una vista
  (página), o para no implementar ningún mecanismo de búsqueda,
  respectivamente. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es LIST, si la entidad corresponde a
  una enumeración; y DISPLAY, en los demás casos.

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

La anotación **FileReference** se utiliza para designar parámetros
**StringParameter** como referencias a archivos cargados en el servidor.
Los elementos de la anotación son**:**

- **autoStart** {<u>UNSPECIFIED</u>, TRUE, FALSE}: específica si la
  operación de carga debe, o no, comenzar automáticamente al seleccionar
  los archivos. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE para que la operación de carga comience
  automáticamente; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE. El valor de este elemento también se puede
  especificar mediante el método **setFileUploadAutoStart** del
  meta‑parámetro.

- **autoProcess** {<u>UNSPECIFIED</u>, TRUE, FALSE}: específica si la
  operación de negocio que hace la carga debe, o no, ejecutarse
  automáticamente al cargar los archivos. Este elemento es relevante
  solo si el valor especificado, o determinado, para el elemento
  **fileLimit** es 1. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE para ejecutar la operación de negocio
  automáticamente; en caso contrario, seleccione FALSE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE. El valor de este elemento también se puede
  especificar mediante el método **setFileUploadAutoProcess** del
  meta‑parámetro.

- **virusScan** {<u>UNSPECIFIED</u>, TRUE, FALSE}: específica si la
  operación de carga debe, o no, escanear los archivos cargados. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para escanear los archivos cargados; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es FALSE. El valor de
  este elemento también se puede especificar mediante el método
  **setFileUploadVirusScan** del meta‑parámetro.

- **fileLimit** \[<u>1</u>:100\]: específica el número máximo de
  archivos que se pueden cargar en una misma operación. Su valor debe
  ser un número entero, mayor o igual a 1 y menor o igual que 100.
  Alternativamente, omita el elemento para utilizar el valor
  predeterminado del atributo. El valor predeterminado es 1. El valor de
  este elemento también se puede especificar mediante el método
  **setFileUploadFileLimit** del meta‑parámetro.

- **undoLimit** \[0:4\]: específica el número máximo de veces que se
  puede eliminar y volver a cargar los archivos en una misma operación.
  Su valor debe ser un número entero, mayor o igual a 0 y menor o igual
  que 4. Alternativamente, omita el elemento para utilizar el valor
  predeterminado del atributo. El valor predeterminado es 2. El valor de
  este elemento también se puede especificar mediante el método
  **setFileUploadUndoLimit** del meta‑parámetro.

- **max**: específica el tamaño máximo (en bytes). Su valor debe ser un
  número entero, mayor o igual a 0. Utilice 0 para permitir la carga de
  archivos hasta el tamaño máximo permitido por la plataforma (1 GiB).
  Alternativamente, omita el elemento para utilizar el valor
  predeterminado del atributo. El valor predeterminado es 131.072 (128
  KiB). El valor de este elemento también se puede especificar mediante
  el método **setMaxInputFileSize** del meta‑parámetro.

- **types**<!-- -->`[]` {APPLICATION, AUDIO, DRAWING, IMAGE, MUSIC,
  TEXT, VIDEO}: especifica una o más extensiones MIME ([*Multipurpose
  Internet Mail
  Extensions*](http://es.wikipedia.org/wiki/Multipurpose_Internet_Mail_Extensions))
  que puede cargar la operación. Su valor es una lista de elementos de
  la enumeración **MimeType**. Omita el elemento para permitir la carga
  de archivos con cualquier extensión. El valor de este elemento también
  se puede especificar mediante el método **setValidInputFileTypes** del
  meta‑parámetro.

- **regex**: especifica la expresión regular que deben satisfacer los
  nombres de los archivos que se pueden cargar. Para más información
  sobre expresiones regulares consulte la documentación de Java (la
  página [*Regular
  Expressions*](http://docs.oracle.com/javase/tutorial/essential/regex)
  es un buen punto de partida). **ADVERTENCIA**: la expresión debe ser
  válida tanto en Java como en JavaScript y, por lo tanto, no debe
  contener características específicas de ninguno de los dos lenguajes.
  El valor de este elemento también se puede especificar mediante el
  método **setValidInputFilePattern** del meta‑parámetro.

- **storage** {<u>UNSPECIFIED</u>, FILE, ROW, ROW_AND_FILE}: especifica
  el tipo de almacenamiento de los archivos. Su valor es uno de los
  elementos de la enumeración **UploadStorageOption**. Seleccione FILE,
  ROW o ROW_AND_FILE para almacenar el archivo en el servidor de
  aplicaciones (web), en la base de datos, o en ambos, respectivamente.
  Alternativamente, omita el elemento para utilizar el valor
  predeterminado del atributo. El valor predeterminado es ROW_AND_FILE.
  El valor de este elemento también se puede especificar mediante el
  método **setUploadStorageOption** del meta‑parámetro.

- **pathTemplate**: especifica la plantilla de ruta de los archivos
  cargados en el servidor de aplicaciones. Este elemento solo se utiliza
  si el valor especificado, o determinado, para el elemento **storage**
  es FILE o ROW_AND_FILE. El valor de este elemento también se puede
  especificar mediante el método **setPathTemplate** del meta‑parámetro.
  La ruta del archivo se personaliza mediante esta plantilla, la cual
  puede contener secuencias de letras, números, guiones y guiones bajos
  (underscores), y una o más claves de elementos de datos. <u>Las claves
  se deben encerrar entre llaves</u>. La plantilla también puede
  contener nombres de propiedades de la entidad, <u>encerrados entre
  corchetes</u>; estos nombres son reemplazados por el valor que tiene
  la propiedad en la instancia de la entidad que corresponde al archivo
  cargado. Los elementos de la plantilla se pueden separar con puntos;
  esos puntos son reemplazados por el carácter de separación de rutas
  propio del sistema operativo: barra diagonal para Linux y barra
  diagonal invertida para Windows. La plantilla predeterminada es
  `{EntityName}.{References}.{UploadDate}`. Las claves de elementos de
  datos válidas son:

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

- **blobField**: especifica el nombre de la propiedad donde se almacena
  el contenido del archivo. Este elemento solo es elemento solo se
  utiliza si el valor del elemento **storage** es ROW o ROW_AND_FILE. El
  valor de este elemento también se puede especificar mediante el método
  **setBlobFieldName** del meta‑parámetro.

  - En operaciones decoradas con la [Anotación
    ConstructionOperationClass](#anotación-constructionoperationclass),
    la propiedad enlazada debe ser una propiedad de la entidad
    especificada mediante el elemento type de
    **ConstructionOperationClass**.

  - En operaciones que no estén decoradas con la anotación
    **ConstructionOperationClass**, la propiedad enlazada debe ser una
    propiedad de la entidad a la que pertenece la operación.

- **joinField**: especifica el nombre de la propiedad que hace
  referencia a la tabla de la base de datos donde se almacena el
  contenido del archivo. Este elemento solo se utiliza si el valor del
  elemento **storage** es ROW o ROW_AND_FILE. El valor de este elemento
  también se puede especificar mediante el método **setJoinFieldName**
  del meta‑parámetro.

  - En operaciones decoradas con la [Anotación
    ConstructionOperationClass](#anotación-constructionoperationclass),
    la propiedad enlazada debe ser una propiedad de la entidad
    especificada mediante el elemento type de
    **ConstructionOperationClass**.

  - En operaciones que no estén decoradas con la anotación
    **ConstructionOperationClass**, la propiedad enlazada debe ser una
    propiedad de la entidad a la que pertenece la operación.

- **loadField**: especifica el nombre de la propiedad donde se almacena
  la fecha y la hora en que se cargó el archivo. La clase de la
  propiedad especificada debe ser **DateProperty** o
  **TimestampProperty**. El valor de este elemento también se puede
  especificar mediante el método **setLoadFieldName** del
  meta‑parámetro.

  - En operaciones decoradas con la [Anotación
    ConstructionOperationClass](#anotación-constructionoperationclass),
    la propiedad enlazada debe ser una propiedad de la entidad
    especificada mediante el elemento type de
    **ConstructionOperationClass**.

  - En operaciones que no estén decoradas con la anotación
    **ConstructionOperationClass**, la propiedad enlazada debe ser una
    propiedad de la entidad a la que pertenece la operación.

- **textField**: especifica el nombre de la propiedad donde se almacena
  la descripción del archivo. La clase de la propiedad especificada debe
  ser **StringProperty**. El valor de este elemento también se puede
  especificar mediante el método **setTextFieldName** del
  meta‑parámetro.

  - En operaciones decoradas con la [Anotación
    ConstructionOperationClass](#anotación-constructionoperationclass),
    la propiedad enlazada debe ser una propiedad de la entidad
    especificada mediante el elemento type de
    **ConstructionOperationClass**.

  - En operaciones que no estén decoradas con la anotación
    **ConstructionOperationClass**, la propiedad enlazada debe ser una
    propiedad de la entidad a la que pertenece la operación.

**Nota**: Si el parámetro está enlazado a una propiedad (vea el elemento
**linkedField** de la [Anotación
ParameterField](#anotación-parameterfield)), entonces el valor
predeterminado de cada elemento será el valor de ese elemento en la
anotación **FileReference** de la propiedad enlazada.

#### Anotación Filter

**ADVERTENCIA**: a partir de la versión 4.5 la anotación **Filter** está
etiquetada como obsoleta (Deprecated) y ya no tiene efecto en la
generación de código. Por ahora no se elimina, para mantener la
compatibilidad con versiones anteriores; pero podría eliminarse en una
futura versión.

~~La anotación **Filter** se utiliza para especificar los filtros
automáticos que las vistas (páginas) implementan en la búsqueda del
valor de un meta‑parámetro referencial. Los elementos de la anotación
son**:**~~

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
  [Anotación OwnerProperty](meta-programacion-entidades-parte-2#anotación-ownerproperty)). Su valor es uno
  de los elementos de la enumeración **Kleenean**. Seleccione TRUE para
  filtrar; en caso contrario, seleccione FALSE. Alternativamente, omita
  el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE~~.

- ~~**segment** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se deben
  filtrar (ignorar), o no, las instancias de la entidad referenciada que
  no pertenecen a uno de los segmentos autorizados al usuario que
  realiza la búsqueda (vea [Anotación
  SegmentProperty](meta-programacion-entidades-parte-2#anotación-segmentproperty)). Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione TRUE para
  filtrar; en caso contrario, seleccione FALSE. Alternativamente, omita
  el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE~~.

#### Anotación InstanceReference

La anotación **InstanceReference** se utiliza para designar un
meta‑parámetro como referencia a la instancia de la entidad de la
operación. Por lo tanto, solo se puede designar como referencia a la
instancia a meta‑parámetros de la clase de la meta‑entidad a la que
corresponde la operación. Cada operación puede tener una referencia a la
instancia. Si no tiene referencia a la instancia, la operación es una
operación de clase, es decir, una operación que, al ejecutarse, afecta
un número indeterminado de instancias de la clase. El único elemento de
la anotación es**:**

- **fileField**: especifica el nombre de la propiedad de la instancia
  donde se almacena la referencia al archivo generado por la operación.
  Este elemento solo es relevante en operaciones de negocio para generar
  archivos e informes.

#### Anotación NumericField

La anotación **NumericField** se utiliza para establecer atributos de
parámetros numéricos. Los elementos de la anotación son**:**

- **type** {<u>UNSPECIFIED</u>, CURRENCY, NUMBER, PERCENT}: especifica
  el patrón de análisis que se utilizará al formatear y analizar el
  valor del parámetro. Su valor es uno de los elementos de la
  enumeración **NumericFieldType**. Seleccione CURRENCY para monedas,
  PERCENT para porcentajes o NUMBER para los demás tipos de números. El
  valor de este elemento también se puede especificar mediante el método
  **setConverterType** del meta‑parámetro.

- **divisor** \[1:N\]: específica el divisor para la regla
  **divisorRule**. Su valor debe ser un número entero entre 1 y otro
  número que depende de la clase de parámetro: 100, para
  **ByteParameter**; 10.000, para **ShortParameter**; y 1.000.000, para
  las demás clases. El valor predeterminado es 100. El valor de este
  elemento también se puede especificar mediante el método
  **setDivisor** del meta‑parámetro.

- **divisorRule** {<u>UNSPECIFIED</u>, CHECK, CEILING, FLOOR, ROUND}:
  especifica la regla que se debe aplicar al almacenar valores del
  parámetro en la base de datos. Su valor es uno de los elementos de la
  enumeración **DivisorRule**. Seleccione CHECK para comprobar que el
  valor del parámetro sea múltiplo de **divisor**, Seleccione CEILING
  para ajustar el valor del parámetro al menor múltiplo de **divisor**
  que sea mayor o igual al valor suministrado. Seleccione FLOOR para
  ajustar el valor del parámetro al mayor múltiplo de **divisor** que
  sea menor o igual al valor suministrado. Seleccione ROUND para ajustar
  el valor del parámetro al múltiplo de **divisor** más cercano al valor
  suministrado. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para no ejecutar acción alguna. El valor de este elemento
  también se puede especificar mediante el método **setDivisorRule** del
  meta‑parámetro.

- **symbol**: específica el símbolo o unidad en la que se expresa el
  valor del parámetro. Si se necesita un valor que varíe dependiendo de
  la configuración regional, adicionalmente especifique los valores
  regionales mediante los métodos **setDefaultSymbol** o
  **setLocalizedSymbol**. El valor predeterminado del atributo es **\$**
  o **%** si el patrón de análisis especificado en el elemento type es
  CURRENCY o PERCENT, respectivamente. El valor de este elemento también
  se puede especificar mediante el método **setSymbol** del
  meta‑parámetro.

- **symbolPosition** {<u>UNSPECIFIED</u>, PREFIX, SUFFIX}: específica la
  posición del símbolo o unidad en la que se expresa el valor del
  parámetro. Su valor es uno de los elementos de la enumeración
  **SymbolPosition**. Seleccione PREFIX para mostrar el símbolo antes
  del valor. Seleccione SUFFIX para mostrar el símbolo después del
  valor. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es SUFFIX. El valor de este elemento
  también se puede especificar mediante el método **setSymbolPosition**
  del meta‑parámetro.

- **symbolSeparator:** específica si se debe incluir, o no, un espacio
  de separación entre el símbolo o unidad y el valor del parámetro. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE para incluir un espacio de separación; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es TRUE si el símbolo
  comienza o termina por una letra o un número, dependiendo del valor
  del elemento **symbolPosition**; de lo contrario, FALSE. El valor de
  este elemento también se puede especificar mediante el método
  **setSymbolSeparator** del meta‑parámetro.

- **converter:** específica el nombre de un componente personalizado que
  permite convertir el valor del parámetro. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialConverterName** del meta‑parámetro.

- **validator:** específica el nombre de un componente personalizado que
  permite validar el valor del parámetro. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialValidatorName** del meta‑parámetro.

#### Anotación ParameterField

La anotación **ParameterField** se utiliza para establecer atributos
básicos del parámetro. Los elementos de la anotación son**:**

- **auditable** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  parámetro se debe incluir, o no, en las pistas de auditoría de la
  operación. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE para incluir el parámetro; en caso
  contrario, seleccione FALSE. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es FALSE para
  parámetros que corresponden a “objetos binarios” o a contraseñas; y
  TRUE para los demás parámetros.

- ~~**password** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  parámetro es, o no, una contraseña. Solo aplica a parámetros
  StringParameter. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE si el parámetro es una contraseña; en
  caso contrario, seleccione FALSE. Alternativamente, omita el elemento
  o seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es FALSE.~~
  **ADVERTENCIA**: a partir de la versión 6.3 este atributo está
  etiquetado como obsoleto (Deprecated) y ya no debe utilizarse; en su
  lugar, utilice la anotación **PasswordField**. Por ahora no se
  elimina, para mantener la compatibilidad con versiones anteriores,
  pero será eliminado en una próxima versión.

- **hidden** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el parámetro
  permanece, o no, oculto en las vistas (páginas) de procesamiento. Su
  valor es uno de los elementos de la enumeración **Kleenean**.
  Seleccione TRUE si el parámetro permanece oculto; en caso contrario,
  seleccione FALSE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es FALSE.

- **required** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el parámetro
  es, o no, obligatoriamente requerido por las vistas (páginas) de
  procesamiento. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE si el parámetro es obligatoriamente
  requerido; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE. Este elemento no se utiliza cuando el parámetro es la
  referencia a la instancia de la entidad de la operación (vea
  [Anotación InstanceReference](#anotación-instancereference)); tales
  parámetros siempre son obligatoriamente requeridos. Este elemento
  tampoco se utiliza si la clase del parámetro es **BinaryParameter**, o
  si el parámetro permanece oculto (vea el elemento **hidden** de esta
  misma anotación); tales parámetros nunca son obligatoriamente
  requeridos.

- **linkedField**: especifica el nombre de la propiedad enlazada a este
  parámetro.

  - En operaciones que extiendan la clase **ProcessOperation**, y estén
    decoradas con la [Anotación
    ConstructionOperationClass](#anotación-constructionoperationclass),
    la función SQL generada inserta una instancia de la entidad
    especificada mediante el elemento type de
    **ConstructionOperationClass**, asignando el valor suministrado para
    cada parámetro a su propiedad enlazada; por lo tanto, es este caso,
    la propiedad enlazada debe ser una propiedad de la entidad
    especificada mediante el elemento type.

  - En operaciones de instancia que extiendan la clase
    **ProcessOperation**, y no estén decoradas con la anotación
    **ConstructionOperationClass**, la función SQL generada actualiza la
    instancia identificada por el valor del parámetro de instancia de la
    operación (parámetro decorado con la [Anotación
    InstanceReference](#anotación-instancereference)), asignando el
    valor suministrado para cada parámetro a su propiedad enlazada; por
    lo tanto, es este caso, la propiedad enlazada debe ser una propiedad
    de la entidad a la que pertenece la operación.

  - En parámetros de operaciones para generar archivos e informes con
    consulta dinámica (vea [Anotación
    ExportOperationClass](#anotación-exportoperationclass) y [Anotación
    ReportOperationClass](#anotación-reportoperationclass)), el nombre
    SQL de la propiedad enlazada (vea [Método
    setSqlName](#método-setsqlname-1)) es utilizado como nombre de
    columna para agregar la correspondiente comparación a la cláusula
    WHERE de la operación, a menos que también se especifique el
    elemento **linkedColumn** de esta misma anotación; por lo tanto, es
    este caso, la propiedad enlazada debe ser una propiedad de la
    entidad a la que pertenece la operación.

- **linkedColumn**: especifica el nombre de la columna enlazada a este
  parámetro. Este elemento solo se utiliza para parámetros de
  operaciones para generar archivos e informes con consulta dinámica
  (vea [Anotación ExportOperationClass](#anotación-exportoperationclass)
  y [Anotación ReportOperationClass](#anotación-reportoperationclass)).
  Este nombre es utilizado para agregar la correspondiente comparación a
  la cláusula WHERE de la operación.

- **operator** {<u>UNSPECIFIED</u>, NONE, EQ, NEQ, GT, GTEQ, LT, LTEQ,
  LIKE, NOT_LIKE, IS_NULL_OR_EQ, IS_NULL_OR_NEQ, IS_NULL_OR_GT,
  IS_NULL_OR_GTEQ, IS_NULL_OR_LT, IS_NULL_OR_LTEQ, IS_NULL_OR_LIKE,
  IS_NULL_OR_NOT_LIKE}: especifica el operador escalar de comparación a
  utilizar. Su valor es uno de los elementos de la enumeración
  **StandardRelationalOp**. El
  [apéndice 2](meta-programacion-apendices#módulo-de-rutinas-de-usuario) muestra la comparación
  correspondiente a cada elemento de la enumeración. Este elemento solo
  se utiliza para parámetros de operaciones para generar archivos e
  informes con consulta dinámica (vea [Anotación
  ExportOperationClass](#anotación-exportoperationclass) y [Anotación
  ReportOperationClass](#anotación-reportoperationclass)). Especifique
  NONE para no agregar una comparación del parámetro a la cláusula WHERE
  de la operación. Especifique UNSPECIFIED para utilizar el valor
  predeterminado. El valor predeterminado es NONE para el parámetro
  correspondiente a la fecha de expiración de la URL; y EQ para los
  demás parámetros.

- **snippet**: especifica la ruta y el nombre del snippet del parámetro
  en las vistas (páginas) de ejecución de operaciones de negocio. Los
  snippets se deben agregar en el subdirectorio
  `resources/snippets/custom-made` del directorio `src/main/webapp` del
  módulo Web, o en algún subdirectorio de
  `resources/snippets/custom-made`; si el valor de snippet no comienza
  por `/resources/snippets/custom-made/`, ese prefijo se le agrega
  automáticamente. Además, los snippets deben ser archivos xhtml; si el
  valor de snippet no termina con `.xhtml`, ese sufijo se le agrega
  automáticamente. El valor de este elemento también se puede
  especificar mediante el método protegido
  **setProcessingConsoleSnippetFileName** del meta‑parámetro.

- **anchor**: especifica el nombre de otro parámetro a continuación del
  cual se muestra este parámetro en las vistas (páginas) de
  procesamiento.

- **anchorType**: especifica el tipo de anclaje del parámetro; el tipo
  de anclaje determina si el parámetro es mostrado de manera
  independiente o conjunta con su parámetro ancla en las vistas
  (páginas) de procesamiento. Este elemento solo se utiliza si el
  parámetro está anclado a otro parámetro, usando el elemento
  **anchor**. Su valor es uno de los elementos de la enumeración
  **AnchorType**. Seleccione UNLINKED para mostrar el parámetro como un
  elemento contiguo pero independiente de su parámetro ancla. Seleccione
  BLOCK para mostrar el parámetro conjuntamente con su parámetro ancla,
  como un elemento de bloque, comenzando en una nueva línea y ocupando
  todo el ancho disponible. Seleccione INLINE para mostrar el parámetro
  conjuntamente con su parámetro ancla, como un elemento en línea.
  Alternativamente, omita el elemento para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  UNLINKED.

- **sequence** \[**0:2.147.483.647**\]: específica el número de
  secuencia o posición relativa en la que se muestra el parámetro en las
  vistas (páginas) de procesamiento. Su valor debe ser un número entero
  entre 0 y 2.147.483.647. Alternativamente, omita el elemento para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es 0. El valor 0 representa la posición de la definición
  del parámetro en la operación; por lo tanto, si ningún parámetro tiene
  número de secuencia, las vistas muestran los parámetros en el orden en
  el que están definidos en la operación.

- **inlineHelp** {<u>UNSPECIFIED</u>, SHORT_DESCRIPTION, DESCRIPTION,
  NONE}: especifica el atributo del parámetro que se debe utilizar como
  ayuda en línea. Su valor es uno de los elementos de la enumeración
  **InlineHelpType**. Seleccione SHORT_DESCRIPTION para utilizar la
  descripción corta del parámetro, establecida con el método
  **setDefaultShortDescription** o con el método
  **setLocalizedShortDescription**. Seleccione DESCRIPTION para utilizar
  la descripción corta del parámetro, si ésta fue establecida; o, de lo
  contrario, la descripción del parámetro, establecida con el método
  **setDefaultDescription** o con el método **setLocalizedDescription**.
  Seleccione NONE si desea que el parámetro no tenga ayuda en línea.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es DESCRIPTION.

#### Anotación PasswordField

La anotación **PasswordField** se utiliza para especificar atributos de
un parámetro **StringParameter** que captura una contraseña. Los
elementos de la anotación son**:**

- **autoComplete** {<u>UNSPECIFIED</u>, OFF, ON, CURRENT_PASSWORD,
  NEW_PASSWORD, ONE_TIME_CODE}: especifica si los campos de entrada del
  parámetro deben tener habilitado, o no, el autocompletado. Cuando el
  usuario comienza a escribir en un campo que tiene habilitado el
  autocompletado, el navegador puede mostrar y/o permitir seleccionar
  alguna de las contraseñas escritas anteriormente. El valor de
  **autoComplete** es uno de los elementos de la enumeración
  **AutoComplete**. Seleccione ON u OFF para habilitar o inhabilitar el
  autocompletado, respectivamente. También puede seleccionar:
  CURRENT_PASSWORD, NEW_PASSWORD o ONE_TIME_CODE. Alternativamente,
  omita el atributo o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del navegador. El valor de este atributo también se
  puede especificar mediante el método **setAutoComplete** del
  parámetro. **ADVERTENCIA**: el navegador podría ignorar la opción de
  autocompletado dada por la aplicación.

- **feedback** {<u>UNSPECIFIED</u>, TRUE, FALSE}: especifica si los
  campos de entrada del parámetro deben mostrar, o no, el grado de
  *fortaleza* (débil, aceptable o fuerte) de la contraseña. Su valor es
  uno de los elementos de la enumeración **Kleenean**. Seleccione TRUE
  para mostrar el grado de fortaleza de la contraseña; en caso
  contrario, seleccione FALSE. Alternativamente, omita el atributo o
  seleccione UNSPECIFIED para utilizar el valor predeterminado. El valor
  predeterminado es TRUE si el parámetro no utiliza un componente
  personalizado para la validación y el valor del atributo
  **autoComplete** es ON o NEW_PASSWORD; y FALSE en caso contrario. El
  valor de este atributo también se puede especificar mediante el método
  **setPasswordFeedback** del parámetro.

- **ignoreLastPass** {<u>UNSPECIFIED</u>, TRUE, FALSE}: especifica si
  los campos de entrada del parámetro deben tener inhabilitado, o no, el
  [autocompletado de
  LastPass](https://www.lastpass.com/features/autofill). Su valor es uno
  de los elementos de la enumeración **Kleenean**. Seleccione TRUE para
  inhabilitar el autocompletado de LastPass; en caso contrario,
  seleccione FALSE. Alternativamente, omita el atributo o seleccione
  UNSPECIFIED para utilizar el valor predeterminado. El valor
  predeterminado es TRUE si el valor del atributo **autoComplete** es
  OFF o UNSPECIFIED; y FALSE en caso contrario. El valor de este
  atributo también se puede especificar mediante el método
  **setPasswordIgnoreLastPass** del parámetro. **ADVERTENCIA**: el
  navegador podría ignorar la opción de autofill dada por la aplicación.

- **redisplay** {<u>UNSPECIFIED</u>, TRUE, FALSE}: especifica si los
  campos de entrada del parámetro deben mostrar, o no, la última
  contraseña ingresada. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para mostrar la última
  contraseña ingresada; en caso contrario, seleccione FALSE.
  Alternativamente, omita el atributo o seleccione UNSPECIFIED para
  utilizar el valor predeterminado. El valor predeterminado es FALSE. El
  valor de este atributo también se puede especificar mediante el método
  **setPasswordRedisplay** del parámetro.

- **toggleMask** {<u>UNSPECIFIED</u>, TRUE, FALSE}: especifica si los
  campos de entrada del parámetro deben incluir, o no, el icono para
  mostrar y ocultar la contraseña. Su valor es uno de los elementos de
  la enumeración **Kleenean**. Seleccione TRUE para incluir el icono
  para mostrar y ocultar la contraseña; en caso contrario, seleccione
  FALSE. Alternativamente, omita el atributo o seleccione UNSPECIFIED
  para utilizar el valor predeterminado. El valor predeterminado es
  FALSE. El valor de este atributo también se puede especificar mediante
  el método **setPasswordToggleMask** del parámetro.

#### Anotación StringField

La anotación **StringField** se utiliza para establecer atributos de
parámetros **StringParameter**. Los elementos de la anotación son**:**

- **minLength** \[0:maxLength\]: específica la cantidad mínima de
  caracteres que deben tener los valores del parámetro. Su valor debe
  ser un número entero entre 0 y el valor del elemento **maxLength**. El
  valor predeterminado es 0. El valor de este elemento también se puede
  especificar mediante el método **setMinLength** del meta‑parámetro.

- **maxLength**: \[0:32.767\]: específica la cantidad máxima de
  caracteres que pueden tener los valores del parámetro. Puede
  especificar 0, y así definir parámetros con longitud *ilimitada*, es
  decir, parámetros cuya longitud máxima es muy grande, usualmente mayor
  que 1 GB, dependiendo de la plataforma destino de la aplicación. El
  valor predeterminado y el máximo valor permitido para este elemento es
  establecido mediante el método del proyecto Maestro correspondiente al
  parámetro, según se indica a continuación:

  - Referencias a archivos (@FileReference)

    - Método valor predeterminado:
      [setDefaultFileReferenceMaxLength](meta-programacion-proyectos#método-setdefaultfilereferencemaxlength)

      - Valor preestablecido: 2.000

    - Método valor máximo:
      [setMaximumStringFieldMaxLength](meta-programacion-proyectos#método-setmaximumstringfieldmaxlength)

      - Valor preestablecido: 32.767

  - Los demás parámetros

    - Método valor predeterminado:
      [setDefaultStringFieldMaxLength](meta-programacion-proyectos#método-setdefaultstringfieldmaxlength)

      - Valor preestablecido: 2.000

    - Método valor máximo:
      [setMaximumStringFieldMaxLength](meta-programacion-proyectos#método-setmaximumstringfieldmaxlength)

      - Valor preestablecido: 32.767

> El valor del elemento **maxLength** también se puede especificar
> mediante el método **setMaxLength** del meta‑parámetro.
>
> **ADVERTENCIA**: a partir de la versión 4.7, si el parámetro permite
> el uso del formato de texto enriquecido (vea el elemento
> **richTextFormat** de esta misma anotación), entonces se ignora el
> valor de **maxLength** y el parámetro tendrá longitud *ilimitada*.

- **mask**: especifica la plantilla de la máscara para capturar los
  valores del parámetro. El valor de este elemento también se puede
  especificar mediante el método **setInputMask** del meta‑parámetro. La
  plantilla puede tener una parte opcional; esa parte se debe colocar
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
  valores del parámetro con una máscara, para resaltar donde el usuario
  debe escribir una letra o número. Este elemento solo se utiliza si se
  especifica un valor para el elemento mask. No puede ser un carácter de
  control. Su valor predeterminado es el guion bajo (underscore). El
  valor de este elemento también se puede especificar mediante el método
  **setSlotChar** del meta‑parámetro.

- **regex**: especifica la expresión regular que deben satisfacer los
  valores del parámetro. Para más información sobre expresiones
  regulares consulte la documentación de Java (la página [*Regular
  Expressions*](http://docs.oracle.com/javase/tutorial/essential/regex)
  es un buen punto de partida). El valor de este elemento también se
  puede especificar mediante el método **setPattern** del
  meta‑parámetro.

- **autoComplete** {<u>UNSPECIFIED</u>, OFF, ON, NAME, GIVEN_NAME,
  FAMILY_NAME, USERNAME, EMAIL, TEL, ORGANIZATION, STREET_ADDRESS,
  POSTAL_CODE o COUNTRY}: especifica si los campos de entrada del
  parámetro deben tener habilitado, o no, el autocompletado. Cuando el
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
  puede especificar mediante el método **setAutoComplete** del
  parámetro. **ADVERTENCIA**: el navegador podría ignorar la opción de
  autocompletado dada por la aplicación.

- **letterCase** {<u>UNSPECIFIED</u>, LOWER, UPPER, CAPITALIZED,
  CAPITALIZED_NAME}: especifica la conversión que se debe realizar al
  almacenar valores del parámetro en la base de datos. Su valor es uno
  de los elementos de la enumeración **LetterCase**. Seleccione LOWER,
  UPPER, CAPITALIZED o CAPITALIZED_NAME para convertir todos los
  caracteres a minúsculas, todos a mayúsculas, el primer carácter de
  cada palabra a mayúscula y el resto a minúsculas, o el primer carácter
  de cada palabra a mayúscula, exceptuando las partículas
  preposicionales o nobiliarias (de, del, de la, d’, l’, o’, etc.),
  respectivamente. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para no ejecutar conversión alguna. El valor de este
  elemento también se puede especificar mediante el método
  **setLetterCase** del meta‑parámetro.

- **allowDiacritics** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se
  permiten, o no, signos diacríticos al almacenar valores del parámetro
  en la base de datos. Su valor es uno de los elementos de la
  enumeración **Kleenean**. Seleccione TRUE para permitir signos
  diacríticos; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  TRUE. El valor de este elemento también se puede especificar mediante
  el método **setAllowDiacritics** del meta‑parámetro.

- **richTextFormat** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  parámetro permite, o no, el uso del formato de texto enriquecido
  (RTF). Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE para utilizar formato de texto
  enriquecido; en caso contrario, seleccione FALSE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE. El valor de este elemento también se puede especificar mediante
  el método **setRichTextFormat** del meta‑parámetro.

- **converter:** específica el nombre de un componente personalizado que
  permite convertir el valor del parámetro. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialConverterName** del meta‑parámetro.

- **validator:** específica el nombre de un componente personalizado que
  permite validar el valor del parámetro. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialValidatorName** del meta‑parámetro.

#### Anotación TimeField

La anotación **TimeField** se utiliza para establecer atributos de
parámetros **TimeParameter**. Los elementos de la anotación son:

- **precision** \[0:6\]: específica la precisión o cantidad de decimales
  (en los segundos) del parámetro. Su valor debe ser un número entero
  entre 0 y 6. El valor predeterminado dependerá de cada plataforma. El
  valor de este elemento también se puede especificar mediante el método
  **setPrecision** del meta‑parámetro.

- **minHour** \[0:23\]: específica el menor valor que puede tomar la
  hora en este parámetro. Su valor debe ser un número entero entre 0
  y 23. El valor predeterminado es 0. El valor predeterminado dependerá
  de cada plataforma. El valor de este elemento también se puede
  especificar mediante el método **setMinHour** del meta‑parámetro.

- **maxHour** \[0:23\]: específica el mayor valor que puede tomar la
  hora en este parámetro. Su valor debe ser un número entero entre 0
  y 23. El valor predeterminado es 23. El valor de este elemento también
  se puede especificar mediante el método **setMaxHour** del
  meta‑parámetro.

- **stepHour** \[0:23\]: específica el valor del incremento de la hora
  de este parámetro. Su valor debe ser un número entero entre 0 y 23. El
  valor predeterminado es 1. El valor de este elemento también se puede
  especificar mediante el método **setStepHour** del meta‑parámetro.

- **minMinute** \[0:59\]: específica el menor valor que pueden tomar los
  minutos en este parámetro. Su valor debe ser un número entero entre 0
  y 59. El valor predeterminado es 0. El valor de este elemento también
  se puede especificar mediante el método **setMinMinute** del
  meta‑parámetro.

- **maxMinute** \[0:59\]: específica el mayor valor que pueden tomar los
  minutos en este parámetro. Su valor debe ser un número entero entre 0
  y 59. El valor predeterminado es 59. El valor de este elemento también
  se puede especificar mediante el método **setMaxMinute** del
  meta‑parámetro.

- **stepMinute** \[0:59\]: específica el valor del incremento de los
  minutos hora de este parámetro. Su valor debe ser un número entero
  entre 0 y 59. El valor predeterminado es 1. El valor de este elemento
  también se puede especificar mediante el método **setStepMinute** del
  meta‑parámetro.

- **minSecond** \[0:59\]: específica el menor valor que pueden tomar los
  segundos en este parámetro. Su valor debe ser un número entero entre 0
  y 59. El valor predeterminado es 0. El valor de este elemento también
  se puede especificar mediante el método **setMinSecond** del
  meta‑parámetro.

- **maxSecond** \[0:59\]: específica el mayor valor que pueden tomar los
  segundos en este parámetro. Su valor debe ser un número entero entre 0
  y 59. El valor predeterminado es 59. El valor de este elemento también
  se puede especificar mediante el método **setMaxSecond** del
  meta‑parámetro.

- **stepSecond** \[0:59\]: específica el valor del incremento de los
  segundos hora de este parámetro. Su valor debe ser un número entero
  entre 0 y 59. El valor predeterminado es 1. El valor de este elemento
  también se puede especificar mediante el método **setStepSecond** del
  meta‑parámetro.

- **converter:** específica el nombre de un componente personalizado que
  permite convertir el valor del parámetro. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialConverterName** del meta‑parámetro.

- **validator:** específica el nombre de un componente personalizado que
  permite validar el valor del parámetro. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialValidatorName** del meta‑parámetro.

#### Anotación TimestampField

La anotación **TimestampField** se utiliza para establecer atributos de
parámetros **TimestampParameter**. Los elementos de la anotación son:

- **precision** \[0:6\]: específica la precisión o cantidad de decimales
  (en los segundos) del parámetro. Su valor debe ser un número entero
  entre 0 y 6. El valor predeterminado dependerá de cada plataforma. El
  valor de este elemento también se puede especificar mediante el método
  **setPrecision** del meta‑parámetro.

- **disabledWeekends** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  valor del parámetro puede ser, o no, un día de fin de semana (sábado o
  domingo). Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione FALSE si el valor del parámetro puede ser un
  día de fin de semana; en caso contrario, seleccione TRUE.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es FALSE. El valor de este elemento también se puede
  especificar mediante el método **setDisabledWeekends** del
  meta‑parámetro.

- **disabledWeekdays** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  valor del parámetro puede ser, o no, un día de semana (lunes a
  viernes). Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione FALSE si el valor del parámetro puede ser un
  día de semana; en caso contrario, seleccione TRUE. Alternativamente,
  omita el elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE. El valor de este elemento también se puede especificar mediante
  el método **setDisabledWeekdays** del meta‑parámetro.

- **disabledHolidays** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  valor del parámetro puede ser, o no, un día feriado. Su valor es uno
  de los elementos de la enumeración **Kleenean**. Seleccione FALSE si
  el valor del parámetro puede ser un día feriado; en caso contrario,
  seleccione TRUE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es FALSE. El valor de este elemento
  también se puede especificar mediante el método
  **setDisabledHolidays** del meta‑parámetro.

- **disabledDays** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el valor
  del parámetro puede ser, o no, cualquier día de la semana que no sea
  excluido por otro elemento de esta anotación. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione FALSE si el valor
  del parámetro puede ser cualquier día de la semana; en caso contrario,
  seleccione TRUE. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es FALSE. Este elemento es relevante
  solo si también se específica el valor del elemento **validator**, ya
  que los componentes de validación generados no lo utilizan.

- **disabledDates** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si el
  valor del parámetro puede ser, o no, cualquier fecha que no sea
  excluida por otro elemento de esta anotación. Su valor es uno de los
  elementos de la enumeración **Kleenean**. Seleccione FALSE si el valor
  del parámetro puede ser cualquier fecha; en caso contrario, seleccione
  TRUE. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es FALSE. Este elemento es relevante solo
  si también se específica el valor del elemento **validator**, ya que
  los componentes de validación generados no lo utilizan.

- **yearRange** \[<u>5</u>:100\]: específica el intervalo predeterminado
  del año para este parámetro. Su valor debe ser un número entero entre
  5 y 100. El valor predeterminado es 5. El valor de este elemento
  también se puede especificar mediante el método **setYearRange** del
  meta‑parámetro.

- **minHour** \[0:23\]: específica el menor valor que puede tomar la
  hora en este parámetro. Su valor debe ser un número entero entre 0
  y 23. El valor predeterminado es 0. El valor predeterminado dependerá
  de cada plataforma. El valor de este elemento también se puede
  especificar mediante el método **setMinHour** del meta‑parámetro.

- **maxHour** \[0:23\]: específica el mayor valor que puede tomar la
  hora en este parámetro. Su valor debe ser un número entero entre 0
  y 23. El valor predeterminado es 23. El valor de este elemento también
  se puede especificar mediante el método **setMaxHour** del
  meta‑parámetro.

- **stepHour** \[0:23\]: específica el valor del incremento de la hora
  de este parámetro. Su valor debe ser un número entero entre 0 y 23. El
  valor predeterminado es 1. El valor de este elemento también se puede
  especificar mediante el método **setStepHour** del meta‑parámetro.

- **minMinute** \[0:59\]: específica el menor valor que pueden tomar los
  minutos en este parámetro. Su valor debe ser un número entero entre 0
  y 59. El valor predeterminado es 0. El valor de este elemento también
  se puede especificar mediante el método **setMinMinute** del
  meta‑parámetro.

- **maxMinute** \[0:59\]: específica el mayor valor que pueden tomar los
  minutos en este parámetro. Su valor debe ser un número entero entre 0
  y 59. El valor predeterminado es 59. El valor de este elemento también
  se puede especificar mediante el método **setMaxMinute** del
  meta‑parámetro.

- **stepMinute** \[0:59\]: específica el valor del incremento de los
  minutos hora de este parámetro. Su valor debe ser un número entero
  entre 0 y 59. El valor predeterminado es 1. El valor de este elemento
  también se puede especificar mediante el método **setStepMinute** del
  meta‑parámetro.

- **minSecond** \[0:59\]: específica el menor valor que pueden tomar los
  segundos en este parámetro. Su valor debe ser un número entero entre 0
  y 59. El valor predeterminado es 0. El valor de este elemento también
  se puede especificar mediante el método **setMinSecond** del
  meta‑parámetro.

- **maxSecond** \[0:59\]: específica el mayor valor que pueden tomar los
  segundos en este parámetro. Su valor debe ser un número entero entre 0
  y 59. El valor predeterminado es 59. El valor de este elemento también
  se puede especificar mediante el método **setMaxSecond** del
  meta‑parámetro.

- **stepSecond** \[0:59\]: específica el valor del incremento de los
  segundos hora de este parámetro. Su valor debe ser un número entero
  entre 0 y 59. El valor predeterminado es 1. El valor de este elemento
  también se puede especificar mediante el método **setStepSecond** del
  meta‑parámetro.

- **converter:** específica el nombre de un componente personalizado que
  permite convertir el valor del parámetro. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialConverterName** del meta‑parámetro.

- **validator:** específica el nombre de un componente personalizado que
  permite validar el valor del parámetro. El valor de este elemento
  también se puede especificar mediante el método
  **setSpecialValidatorName** del meta‑parámetro**.**

#### Anotación UniformResourceLocator 

La anotación **UniformResourceLocator** se utiliza para especificar
atributos de un parámetro **StringParameter** que contiene una URL. Los
elementos de la anotación son:

- **urlType** {<u>UNSPECIFIED</u>, INTERNAL, EXTERNAL}: indica el tipo
  de URL. Su valor es uno de los elementos de la enumeración
  **UrlType**. Seleccione INTERNAL si la URL corresponde a una vista
  (página) de la aplicación generada; en caso contrario seleccione
  EXTERNAL. El valor de este elemento también se puede especificar
  mediante el método **setUrlType** del meta‑parámetro.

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
  del meta‑parámetro.

- **urlDisplayType** {<u>UNSPECIFIED</u>, TEXT, HYPERLINK, BUTTON}:
  indica el tipo de componente que se utiliza para mostrar el valor del
  parámetro en las vistas (páginas) de consulta y/o registro. Su valor
  es uno de los elementos de la enumeración **UrlDisplayType**.
  Seleccione TEXT para utilizar un cuadro de texto. Seleccione HYPERLINK
  para utilizar un hipervínculo. Seleccione BUTTON para utilizar botón
  de acción. El valor de este elemento también se puede especificar
  mediante el método **setUrlDisplayType** del meta‑parámetro.

- **sourceURLs**<!-- -->`[]`: especifica una o más
  [URL](https://es.wikipedia.org/wiki/Localizador_de_recursos_uniforme)
  de sitios válidos para definir el valor del parámetro. Este elemento
  solo se utiliza si el valor especificado, o determinado, para el
  elemento **urlType** es EXTERNAL. Para cada URL debe especificar al
  menos el [protocolo](https://es.wikipedia.org/wiki/Protocolo_de_red) y
  el [servidor o host](https://es.wikipedia.org/wiki/Host);
  opcionalmente puede especificar el [puerto de
  red](https://es.wikipedia.org/wiki/Puerto_de_red) y la
  [ruta](https://es.wikipedia.org/wiki/Ruta_(inform%C3%A1tica)). Si este
  elemento no se especifica, entonces el parámetro podrá contener una
  URL de cualquiera de los sitios en la [lista
  general](meta-programacion-apendices#lista-de-sitios-web-permitidos-o-no-permitidos) definida
  para la aplicación. El valor de este elemento también se puede
  especificar mediante el método **setSourceURLs** del meta‑parámetro.

- **searchURL**: especifica la URL de un sitio Web donde buscar el valor
  del parámetro. Este elemento solo se utiliza si el valor especificado,
  o determinado, para el elemento **urlType** es EXTERNAL. El valor
  predeterminado es <https://www.google.com>. El valor de este elemento
  también se puede especificar mediante el método **setSearchURL** del
  meta‑parámetro.

**Nota**: Si el parámetro está enlazado a una propiedad (vea el elemento
**linkedField** de la [Anotación
ParameterField](#anotación-parameterfield)), entonces el valor
predeterminado de cada elemento será el valor de ese elemento en la
anotación **UniformResourceLocator** o en la anotación **UrlProperty**
de la propiedad enlazada.

### Definición de atributos de parámetros mediante métodos

Una parte de los atributos de un parámetro se establece decorando la
meta‑parámetro con anotaciones, tal como se describe en la sección
[Definición de atributos de parámetros mediante
anotaciones](#definición-de-atributos-de-parámetros-mediante-anotaciones)
de este mismo documento. Otra parte de los atributos se establece
incluyendo el *setter* correspondiente en el método apropiado de la
meta‑operación, tal como se describe a continuación.

Los métodos para establecer atributos de meta‑parámetros se dividen en
los siguientes grupos:

- Métodos relacionados con la interfaz de la aplicación:

  - [setDefaultAnchorLabel](#método-setdefaultanchorlabel-1)

  - [setDefaultAnchoredLabel](#método-setdefaultanchoredlabel-1)

  - [setDefaultLabel](#método-setdefaultlabel-7)

  - [setDefaultShortLabel](#método-setdefaultshortlabel-7)

  - [setDefaultDescription](#método-setdefaultdescription-12)

  - [setDefaultShortDescription](#método-setdefaultshortdescription-12)

  - [setDefaultTooltip](#método-setdefaulttooltip-6)

  - [setDefaultSymbol](#método-setdefaultsymbol-1)

  - [setDefaultRangeErrorMessage](#método-setdefaultrangeerrormessage-1)

  - [setDefaultRegexErrorMessage](#método-setdefaultregexerrormessage-1)

  - [setCurrentValueTag](#método-setcurrentvaluetag)

  - [setDefaultValueTag](#método-setdefaultvaluetag-1)

  - [setInitialValueTag](#método-setinitialvaluetag-1)

  - [setMaximumValueTag](#método-setmaximumvaluetag-2)

  - [setMinimumValueTag](#método-setminimumvaluetag-2)

  - [setModifyingFilterTag](#método-setmodifyingfiltertag-1)

  - [setNullifyingFilterTag](#método-setnullifyingfiltertag-2)

  - [setRenderingFilterTag](#método-setrenderingfiltertag-2)

  - [setRequiringFilterTag](#método-setrequiringfiltertag-1)

  - [setSearchQueryFilterTag](#método-setsearchqueryfiltertag-1)

  - [setLocalizedAnchorLabel](#método-setlocalizedanchorlabel-1)

  - [setLocalizedAnchoredLabel](#método-setlocalizedanchoredlabel-1)

  - [setLocalizedLabel](#método-setlocalizedlabel-7)

  - [setLocalizedShortLabel](#método-setlocalizedshortlabel-7)

  - [setLocalizedDescription](#método-setlocalizeddescription-12)

  - [setLocalizedShortDescription](#método-setlocalizedshortdescription-12)

  - [setLocalizedTooltip](#método-setlocalizedtooltip-6)

  - [setLocalizedSymbol](#método-setlocalizedsymbol-1)

  - [setLocalizedCurrentValueTag](#método-setlocalizedcurrentvaluetag)

  - [setLocalizedDefaultValueTag](#método-setlocalizeddefaultvaluetag-1)

  - [setLocalizedInitialValueTag](#método-setlocalizedinitialvaluetag-1)

  - [setLocalizedMaximumValueTag](#método-setlocalizedmaximumvaluetag-2)

  - [setLocalizedMinimumValueTag](#método-setlocalizedminimumvaluetag-2)

  - [setLocalizedModifyingFilterTag](#método-setlocalizedmodifyingfiltertag-1)

  - [setLocalizedNullifyingFilterTag](#método-setlocalizednullifyingfiltertag-2)

  - [setLocalizedRenderingFilterTag](#método-setlocalizedrenderingfiltertag-2)

  - [setLocalizedRequiringFilterTag](#método-setlocalizedrequiringfiltertag-1)

  - [setLocalizedSearchQueryFilterTag](#método-setlocalizedsearchqueryfiltertag-1)

  - [setLocalizedRangeErrorMessage](#método-setlocalizedrangeerrormessage-1)

  - [setLocalizedRegexErrorMessage](#método-setlocalizedregexerrormessage-1)

- Métodos para establecer filtros:

  - [setModifyingFilter](#método-setmodifyingfilter-1)

  - [setNullifyingFilter](#método-setnullifyingfilter-2)

  - [setRenderingFilter](#método-setrenderingfilter-3)

  - [setRequiringFilter](#método-setrequiringfilter-1)

  - [setRemoveInstanceArray](#método-setremoveinstancearray-1)

  - [setSearchInstanceArray](#método-setsearchinstancearray-1)

  - [setSearchQueryFilter](#método-setsearchqueryfilter-1)

  - [setSearchValueFilterFromSearchQueryFilter](#método-setsearchvaluefilterfromsearchqueryfilter-1)

  - [addSearchValueFilterProperty](#método-addsearchvaluefilterproperty-1)

- Métodos para establecer valores:

  - [addInitialValueReferencedParameters](#método-addinitialvaluereferencedparameters)

  - [setCurrentValue](#método-setcurrentvalue)

  - [setDefaultValue](#método-setdefaultvalue-1)

  - [setInitialValue](#método-setinitialvalue-1)

  - [setMaxValue](#método-setmaxvalue-1)

  - [setMinValue](#método-setminvalue-1)

  - [setPrimalDefaultValue](#método-setprimaldefaultvalue-1)

  - [setPrimalInitialValue](#método-setprimalinitialvalue-1)

  - [setPrimalMaxValue](#método-setprimalmaxvalue-1)

  - [setPrimalMinValue](#método-setprimalminvalue-1)

- Métodos para establecer el rol de los parámetros:

  - [setUrlExpirationDateParameter](#método-seturlexpirationdateparameter)

#### Método addInitialValueReferencedParameters

El método **addInitialValueReferencedParameters** se utiliza para
agregar otros parámetros de la misma operación al mapa de parámetros
referenciados por la expresión de valor inicial de este parámetro. Si el
parámetro tiene valor inicial, establecido mediante el método
[setInitialValue](#método-setinitialvalue-1), su valor es reinicializado
al cambiar el valor de cualquiera de los parámetros referenciados al
ejecutar la operación en la vista (página) de procesamiento.

El método **addInitialValueReferencedParameters** debe ejecutarse en el
método **settleParameters** de la meta‑entidad y tiene una sola firma,
la cual se describe a continuación.

addInitialValueReferencedParameters(Parameter... parameters)

Agrega otros parámetros de la misma operación al mapa de parámetros
referenciados por la expresión de valor inicial de este parámetro. Su
único parámetro es:

- **parameters**: uno o más parámetros de la misma operación.

#### Método addSearchValueFilterProperty

El método **addSearchValueFilterProperty** del meta‑parámetro se utiliza
para agregar una propiedad al filtro de valores para la búsqueda del
valor de la referencia (parámetro que hace referencia a otra entidad) en
vistas (páginas) de procesamiento de la entidad.

El filtro de valores para la búsqueda del valor de la referencia
establece valores de propiedades de instancias agregadas durante la
búsqueda de la referencia, cuando las vistas (páginas) de búsqueda sean
vistas de registro. Los campos de las vistas que correspondan a
propiedades del filtro serán protegidos, de modo que el usuario no pueda
darles un valor diferente al especificado en el filtro.

El método **addSearchValueFilterProperty** debe ejecutarse en el método
**settleFilters** de la meta‑operación y tiene firmas para las
diferentes combinaciones de clase de meta‑propiedad y clase de valor, es
decir, de los tipos de dato de los parámetros **property** y **value**,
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

#### Método setCurrentValue

El método **setCurrentValue** del meta‑parámetro se utiliza para
establecer el valor actual del parámetro. En parámetros de instancia
(vea la [Anotación InstanceReference](#anotación-instancereference)) de
operaciones que extienden la clase **ProcessOperation**, la función SQL
generada actualiza propiedades de la instancia con el valor especificado
mediante el parámetro **value** del método.

El método **setCurrentValue** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene varias firmas para
cada clase de meta‑parámetro (una para cada tipo de dato del parámetro
**value**), como se muestra en la siguiente tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase del
meta‑parámetro</strong></th>
<th style="text-align: left;"><strong>Tipo de dato del parámetro value
(&lt;T&gt;)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">BooleanParameter</td>
<td style="text-align: left;">java.lang.Boolean<br />
SpecialBooleanValue<br />
BooleanExpression</td>
</tr>
<tr>
<td style="text-align: left;">CharacterParameter<br />
StringParameter</td>
<td style="text-align: left;">java.lang.String<br />
SpecialCharacterValue<br />
CharacterExpression</td>
</tr>
<tr>
<td style="text-align: left;">BigDecimalParameter<br />
BigIntegerParameter<br />
ByteParameter<br />
DoubleParameter<br />
FloatParameter<br />
IntegerParameter<br />
LongParameter<br />
ShortParameter</td>
<td style="text-align: left;">java.lang.Number<br />
SpecialNumericValue<br />
NumericExpression</td>
</tr>
<tr>
<td style="text-align: left;">DateParameter<br />
TimeParameter<br />
TimestampParameter</td>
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

setCurrentValue(\<T\> value)

Establece el valor actual del parámetro. Su único parámetro es:

- **value**: nuevo valor.

#### Método setCurrentValueTag

El método **setCurrentValueTag** del meta‑parámetro se utiliza para
establecer la descripción del valor actual del parámetro que se almacena
en el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setCurrentValueTag** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setCurrentValueTag(String currentValueTag)

Establece la descripción del valor actual del parámetro. Su único
parámetro es:

- **currentValueTag**: una o más oraciones que describen muy brevemente
  el valor actual del parámetro.

#### Método setDefaultAnchorLabel

El método **setDefaultAnchorLabel** del meta-parámetro se utiliza para
establecer la etiqueta del grupo de parámetros anclados al parámetro que
se almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la etiqueta.

El método **setDefaultAnchorLabel** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultAnchorLabel(String defaultLabel)

Establece la etiqueta del grupo de parámetros anclados al parámetro. Su
único parámetro es:

- **defaultLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta del grupo de parámetros
  anclados.

#### Método setDefaultAnchoredLabel

El método **setDefaultAnchoredLabel** del meta-parámetro se utiliza para
establecer la etiqueta del parámetro dentro del grupo de parámetros
anclados que se almacena en el archivo de recursos por defecto. En caso
de que el archivo de recursos para el idioma seleccionado por el usuario
no esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la etiqueta.

El método **setDefaultAnchoredLabel** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultAnchoredLabel(String defaultLabel)

Establece la etiqueta del parámetro dentro del grupo de parámetros
anclados. Su único parámetro es:

- **defaultLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta del parámetro dentro del grupo
  de parámetros anclados.

#### Método setDefaultDescription

El método **setDefaultDescription** del meta‑parámetro se utiliza para
establecer la descripción del parámetro que se almacena en el archivo de
recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultDescription** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultDescription(String defaultDescription)

Establece la descripción del parámetro. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen el
  parámetro.

#### Método setDefaultShortDescription

El método **setDefaultShortDescription** del meta‑parámetro se utiliza
para establecer la descripción corta del parámetro que se almacena en el
archivo de recursos por defecto. En caso de que el archivo de recursos
para el idioma seleccionado por el usuario no esté disponible, la
interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setDefaultShortDescription** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultShortDescription(String defaultDescription)

Establece la descripción corta del parámetro. Su único parámetro es:

- **defaultDescription**: una o más oraciones que describen brevemente
  el parámetro.

#### Método setDefaultLabel

El método **setDefaultLabel** del meta‑parámetro se utiliza para
establecer la etiqueta del parámetro que se almacena en el archivo de
recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setDefaultLabel** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultLabel(String defaultLabel)

Establece la etiqueta del parámetro. Su único parámetro es:

- **defaultLabel**: sustantivo singular que se usa como etiqueta del
  parámetro.

#### Método setDefaultShortLabel

El método **setDefaultShortLabel** del meta‑parámetro se utiliza para
establecer la etiqueta corta del parámetro que se almacena en el archivo
de recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setDefaultShortLabel** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultShortLabel(String defaultLabel)

Establece la etiqueta corta del parámetro. Su único parámetro es:

- **defaultLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta del parámetro.

#### Método setDefaultTooltip

El método **setDefaultTooltip** del meta‑parámetro se utiliza para
establecer la descripción emergente (tooltip) del parámetro que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setDefaultTooltip** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultTooltip(String defaultTooltip)

Establece la descripción emergente del parámetro. Su único parámetro es:

- **defaultTooltip**: una o más oraciones que describen muy brevemente
  el parámetro.

#### Método setDefaultSymbol

El método **setDefaultSymbol** del meta‑parámetro se utiliza para
establecer el símbolo o unidad del parámetro que se almacena en el
archivo de recursos por defecto. En caso de que el archivo de recursos
para el idioma seleccionado por el usuario no esté disponible, la
interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor del símbolo.

El método **setDefaultSymbol** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultSymbol(String defaultSymbol)

Establece el símbolo o unidad del parámetro. Su único parámetro es:

- **defaultSymbol**: símbolo o unidad del parámetro.

#### Método setDefaultRangeErrorMessage

El método **setDefaultRangeErrorMessage** del meta‑parámetro se utiliza
para establecer el mensaje de error asociado al rango de valores del
parámetro, que se almacena en el archivo de recursos por defecto. En
caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener el valor del mensaje.

El rango de valores es definido mediante los métodos **setMinValue** y
**setMaxValue** de meta‑parámetros numéricos y temporales.

El método **setDefaultRangeErrorMessage** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultRangeErrorMessage(String message)

Establece el mensaje de error asociado al rango de valores del
parámetro. Su único parámetro es:

- **message**: mensaje de error. El mensaje puede contener los
  marcadores de posición `{0}`, `{1}` y `{2}` para mostrar al usuario el
  valor suministrado, el valor mínimo permitido y el valor máximo
  permitido, respectivamente.

#### Método setDefaultRegexErrorMessage

El método **setDefaultRegexErrorMessage** del meta‑parámetro se utiliza
para establecer el mensaje de error asociado a la expresión regular del
parámetro (definida mediante el elemento **regex** de la anotación
[StringField](#anotación-stringfield-1)) que se almacena en el archivo
de recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultRegexErrorMessage** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultRegexErrorMessage(String message)

Establece el mensaje de error asociado a la expresión regular del
parámetro. Su único parámetro es:

- **message**: mensaje de error asociado a la expresión regular del
  parámetro.

#### Método setDefaultValue

El método **setDefaultValue** del meta‑parámetro se utiliza para
establecer el valor por omisión del parámetro.

El método **setDefaultValue** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene varias firmas para
cada clase de meta‑parámetro (una para cada tipo de dato del parámetro
**value**), como se muestra en la siguiente tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase del
meta‑parámetro</strong></th>
<th style="text-align: left;"><strong>Tipo de dato del parámetro value
(&lt;T&gt;)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">BooleanParameter</td>
<td style="text-align: left;">java.lang.Boolean<br />
SpecialBooleanValue<br />
BooleanExpression</td>
</tr>
<tr>
<td style="text-align: left;">CharacterParameter<br />
StringParameter</td>
<td style="text-align: left;">java.lang.String<br />
SpecialCharacterValue<br />
CharacterExpression</td>
</tr>
<tr>
<td style="text-align: left;">BigDecimalParameter<br />
BigIntegerParameter<br />
ByteParameter<br />
DoubleParameter<br />
FloatParameter<br />
IntegerParameter<br />
LongParameter<br />
ShortParameter</td>
<td style="text-align: left;">java.lang.Number<br />
SpecialNumericValue<br />
NumericExpression</td>
</tr>
<tr>
<td style="text-align: left;">DateParameter<br />
TimeParameter<br />
TimestampParameter</td>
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

Establece el valor por omisión del parámetro. Su único parámetro es:

- **value**: valor por omisión.

#### Método setDefaultValueTag

El método **setDefaultValueTag** del meta‑parámetro se utiliza para
establecer la descripción del valor por omisión del parámetro que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setDefaultValueTag** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setDefaultValueTag(String defaultValueTag)

Establece la descripción del valor por omisión del parámetro. Su único
parámetro es:

- **defaultValueTag**: una o más oraciones que describen muy brevemente
  el valor por omisión del parámetro.

#### Método setInitialValue

El método **setInitialValue** del meta‑parámetro se utiliza para
establecer el valor inicial del parámetro. El valor inicial se utiliza
para inicializar el valor del parámetro en las vistas (páginas) de
procesamiento.

El método **setInitialValue** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene varias firmas para
cada clase de meta‑parámetro (una para cada tipo de dato del parámetro
**value**), como se muestra en la siguiente tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase del
meta‑parámetro</strong></th>
<th style="text-align: left;"><strong>Tipo de dato del parámetro value
(&lt;T&gt;)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">BooleanParameter</td>
<td style="text-align: left;">java.lang.Boolean<br />
SpecialBooleanValue<br />
BooleanExpression</td>
</tr>
<tr>
<td style="text-align: left;">CharacterParameter<br />
StringParameter</td>
<td style="text-align: left;">java.lang.String<br />
SpecialCharacterValue<br />
CharacterExpression</td>
</tr>
<tr>
<td style="text-align: left;">BigDecimalParameter<br />
BigIntegerParameter<br />
ByteParameter<br />
DoubleParameter<br />
FloatParameter<br />
IntegerParameter<br />
LongParameter<br />
ShortParameter</td>
<td style="text-align: left;">java.lang.Number<br />
SpecialNumericValue<br />
NumericExpression</td>
</tr>
<tr>
<td style="text-align: left;">DateParameter<br />
TimeParameter<br />
TimestampParameter</td>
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

Establece el valor inicial del parámetro. Su único parámetro es:

- **value**: valor inicial.

#### Método setInitialValueTag

El método **setInitialValueTag** del meta‑parámetro se utiliza para
establecer la descripción del valor inicial del parámetro que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setInitialValueTag** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setInitialValueTag(String initialValueTag)

Establece la descripción del valor inicial del parámetro. Su único
parámetro es:

- **initialValueTag**: una o más oraciones que describen muy brevemente
  el valor inicial del parámetro.

#### Método setLocalizedAnchorLabel

El método **setLocalizedAnchorLabel** del meta-parámetro se utiliza para
establecer la etiqueta del grupo de parámetros anclados al parámetro que
se almacena en el archivo de recursos de configuración regional. En caso
de que el archivo de recursos para el idioma seleccionado por el usuario
no esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la etiqueta.

El método **setLocalizedAnchorLabel** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedAnchorLabel(Locale locale, String localizedLabel)

Establece la etiqueta del grupo de parámetros anclados al parámetro. Sus
parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta del grupo de parámetros
  anclados.

#### Método setLocalizedAnchoredLabel

El método **setLocalizedAnchoredLabel** del meta-parámetro se utiliza
para establecer la etiqueta del parámetro dentro del grupo de parámetros
anclados que se almacena en el archivo de recursos de configuración
regional. En caso de que el archivo de recursos para el idioma
seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la etiqueta.

El método **setLocalizedAnchoredLabel** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedAnchoredLabel(Locale locale, String localizedLabel)

Establece la etiqueta del parámetro dentro del grupo de parámetros
anclados. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta del parámetro dentro del grupo
  de parámetros anclados.

#### Método setLocalizedDescription

El método **setLocalizedDescription** del meta‑parámetro se utiliza para
establecer la descripción del parámetro que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setLocalizedDescription** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedDescription(Locale locale, String localizedDescription)

Establece la descripción del parámetro. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen el
  parámetro.

#### Método setLocalizedShortDescription

El método **setLocalizedShortDescription** del meta‑parámetro se utiliza
para establecer la descripción corta del parámetro que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedShortDescription** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedShortDescription(Locale locale, String localizedDescription)

Establece la descripción corta del parámetro. Sus parámetros son:

- **locale**: configuración regional.

- **localizedDescription**: una o más oraciones que describen brevemente
  el parámetro.

#### Método setLocalizedLabel

El método **setLocalizedLabel** del meta‑parámetro se utiliza para
establecer la etiqueta del parámetro que se almacena en el archivo de
recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setLocalizedLabel** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedLabel(Locale locale, String localizedLabel)

Establece la etiqueta del parámetro. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular que se usa como etiqueta del
  parámetro.

#### Método setLocalizedShortLabel

El método **setLocalizedShortLabel** del meta‑parámetro se utiliza para
establecer la etiqueta corta del parámetro que se almacena en el archivo
de recursos de configuración regional. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la etiqueta.

El método **setLocalizedShortLabel** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedShortLabel(Locale locale, String localizedLabel)

Establece la etiqueta corta del parámetro. Sus parámetros son:

- **locale**: configuración regional.

- **localizedLabel**: sustantivo singular, preferiblemente sin
  complementos, que se usa como etiqueta corta del parámetro.

#### Método setLocalizedTooltip

El método **setLocalizedTooltip** del meta‑parámetro se utiliza para
establecer la descripción emergente (tooltip) del parámetro que se
almacena en el archivo de recursos de configuración regional. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedTooltip** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedTooltip(Locale locale, String localizedTooltip)

Establece la descripción emergente del parámetro. Sus parámetros son:

- **locale**: configuración regional.

- **localizedTooltip**: una o más oraciones que describen muy brevemente
  el parámetro.

#### Método setLocalizedSymbol

El método **setLocalizedSymbol** del meta‑parámetro se utiliza para
establecer el símbolo o unidad del parámetro que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor del símbolo.

El método **setLocalizedSymbol** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedSymbol(Locale locale, String localizedSymbol)

Establece el símbolo o unidad del parámetro. Sus parámetros son:

- **locale**: configuración regional.

- **localizedSymbol**: símbolo o unidad del parámetro.

#### Método setLocalizedCurrentValueTag

El método **setLocalizedCurrentValueTag** del meta‑parámetro se utiliza
para establecer la descripción del valor actual del parámetro que se
almacena en el archivo de recursos de configuración regional. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedCurrentValueTag** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedCurrentValueTag(Locale locale, String tag)

Establece la descripción del valor actual del parámetro. Sus parámetros
son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el valor
  actual del parámetro.

#### Método setLocalizedDefaultValueTag

El método **setLocalizedDefaultValueTag** del meta‑parámetro se utiliza
para establecer la descripción del valor por omisión del parámetro que
se almacena en el archivo de recursos de configuración regional. En caso
de que el archivo de recursos para el idioma seleccionado por el usuario
no esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedDefaultValueTag** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedDefaultValueTag(Locale locale, String tag)

Establece la descripción del valor por omisión del parámetro. Sus
parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el valor por
  omisión del parámetro.

#### Método setLocalizedInitialValueTag

El método **setLocalizedInitialValueTag** del meta‑parámetro se utiliza
para establecer la descripción del valor inicial del parámetro que se
almacena en el archivo de recursos de configuración regional. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedInitialValueTag** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedInitialValueTag(Locale locale, String tag)

Establece la descripción del valor inicial del parámetro. Sus parámetros
son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el valor
  inicial del parámetro.

#### Método setLocalizedMaximumValueTag

El método **setLocalizedMaximumValueTag** del meta‑parámetro se utiliza
para establecer la descripción del valor máximo del parámetro que se
almacena en el archivo de recursos de configuración regional. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedMaximumValueTag** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedMaximumValueTag(Locale locale, String tag)

Establece la descripción del valor máximo del parámetro. Sus parámetros
son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el valor
  máximo del parámetro.

#### Método setLocalizedMinimumValueTag

El método **setLocalizedMinimumValueTag** del meta‑parámetro se utiliza
para establecer la descripción del valor mínimo del parámetro que se
almacena en el archivo de recursos de configuración regional. En caso de
que el archivo de recursos para el idioma seleccionado por el usuario no
esté disponible, la interfaz de la aplicación utiliza el archivo de
recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedMinimumValueTag** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedMinimumValueTag(Locale locale, String tag)

Establece la descripción del valor mínimo del parámetro. Sus parámetros
son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el valor
  mínimo del parámetro.

#### Método setLocalizedModifyingFilterTag

El método **setLocalizedModifyingFilterTag** del meta‑parámetro se
utiliza para establecer la descripción del filtro de modificación que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedModifyingFilterTag** debe ejecutarse en el
método **settleFilters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedModifyingFilterTag(Locale locale, String tag)

Establece la descripción del filtro de modificación. Sus parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  modificación.

#### Método setLocalizedNullifyingFilterTag

El método **setLocalizedNullifyingFilterTag** del meta‑parámetro se
utiliza para establecer la descripción del filtro de anulación que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedNullifyingFilterTag** debe ejecutarse en el
método **settleFilters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedNullifyingFilterTag(Locale locale, String tag)

Establece la descripción del filtro de anulación. Sus parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  anulación.

#### Método setLocalizedRenderingFilterTag

El método **setLocalizedRenderingFilterTag** del meta‑parámetro se
utiliza para establecer la descripción del filtro de presentación que se
almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedRenderingFilterTag** debe ejecutarse en el
método **settleFilters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedRenderingFilterTag(Locale locale, String tag)

Establece la descripción del filtro de presentación. Sus parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  presentación.

#### Método setLocalizedRequiringFilterTag

El método **setLocalizedRequiringFilterTag** del meta‑parámetro se
utiliza para establecer la descripción del filtro de obligatoriedad que
se almacena en el archivo de recursos por defecto. En caso de que el
archivo de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedRequiringFilterTag** debe ejecutarse en el
método **settleFilters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedRequiringFilterTag(Locale locale, String tag)

Establece la descripción del filtro de obligatoriedad. Sus parámetros
son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  obligatoriedad.

#### Método setLocalizedSearchQueryFilterTag

El método **setLocalizedSearchQueryFilterTag** del meta‑parámetro se
utiliza para establecer la descripción del filtro de búsqueda del valor
de la referencia que se almacena en el archivo de recursos por defecto.
En caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener el valor de la descripción.

El método **setLocalizedSearchQueryFilterTag** debe ejecutarse en el
método **settleFilters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedSearchQueryFilterTag(Locale locale, String tag)

Establece la descripción del filtro de búsqueda del valor de la
referencia. Sus parámetros son:

- **locale**: configuración regional.

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  búsqueda.

#### Método setLocalizedRangeErrorMessage

El método **setLocalizedRangeErrorMessage** del meta‑parámetro se
utiliza para establecer el mensaje de error asociado al rango de valores
del parámetro, que se almacena en el archivo de recursos de
configuración regional. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor del mensaje.

El rango de valores es definido mediante los métodos **setMinValue** y
**setMaxValue** de meta‑parámetros numéricos y temporales.

El método **setLocalizedRangeErrorMessage** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedRangeErrorMessage(String message)

Establece el mensaje de error asociado al rango de valores del
parámetro. Sus parámetros son:

- **locale**: configuración regional.

- **message**: mensaje de error. El mensaje puede contener los
  marcadores de posición `{0}`, `{1}` y `{2}` para mostrar al usuario el
  valor suministrado, el valor mínimo permitido y el valor máximo
  permitido, respectivamente.

#### Método setLocalizedRegexErrorMessage

El método **setLocalizedRegexErrorMessage** del meta‑parámetro se
utiliza para establecer el mensaje de error asociado a la expresión
regular del parámetro (definida mediante el elemento **regex** de la
anotación [StringField](#anotación-stringfield-1)) que se almacena en el
archivo de recursos de configuración regional. En caso de que el archivo
de recursos para el idioma seleccionado por el usuario no esté
disponible, la interfaz de la aplicación utiliza el archivo de recursos
por defecto para obtener el valor de la descripción.

El método **setLocalizedRegexErrorMessage** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setLocalizedRegexErrorMessage(String message)

Establece el mensaje de error asociado a la expresión regular del
parámetro. Sus parámetros son:

- **locale**: configuración regional.

- **message**: mensaje de error asociado a la expresión regular del
  parámetro.

#### Método setMaxValue

El método **setMaxValue** del meta‑parámetro se utiliza para establecer
el valor máximo de parámetros numéricos y temporales.

El método **setMaxValue** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene varias firmas para
cada clase de meta‑parámetro (una para cada tipo de dato del parámetro
**value**), como se muestra en la siguiente tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase del
meta‑parámetro</strong></th>
<th style="text-align: left;"><strong>Tipo de dato del parámetro value
(&lt;T&gt;)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">BigDecimalParameter<br />
BigIntegerParameter<br />
ByteParameter<br />
DoubleParameter<br />
FloatParameter<br />
IntegerParameter<br />
LongParameter<br />
ShortParameter</td>
<td style="text-align: left;">Number<br />
SpecialNumericValue<br />
NumericExpression</td>
</tr>
<tr>
<td style="text-align: left;">DateParameter<br />
TimeParameter<br />
TimestampParameter</td>
<td style="text-align: left;">java.util.Date<br />
java.lang.String<br />
SpecialTemporalValue<br />
TemporalExpression</td>
</tr>
</tbody>
</table>

setMaxValue(\<T\> value)

Establece el valor máximo del parámetro. Su único parámetro es:

- **value**: valor máximo.

#### Método setMaximumValueTag

El método **setMaximumValueTag** del meta‑parámetro se utiliza para
establecer la descripción del valor máximo del parámetro que se almacena
en el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setMaximumValueTag** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setMaximumValueTag(String maximumValueTag)

Establece la descripción del valor máximo del parámetro. Su único
parámetro es:

- **maximumValueTag**: una o más oraciones que describen muy brevemente
  el valor máximo del parámetro.

#### Método setMinValue

El método **setMinValue** del meta‑parámetro se utiliza para establecer
el valor mínimo de parámetros numéricos y temporales.

El método **setMinValue** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene varias firmas para
cada clase de meta‑parámetro (una para cada tipo de dato del parámetro
**value**), como se muestra en la siguiente tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase del
meta‑parámetro</strong></th>
<th style="text-align: left;"><strong>Tipo de dato del parámetro value
(&lt;T&gt;)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">BigDecimalParameter<br />
BigIntegerParameter<br />
ByteParameter<br />
DoubleParameter<br />
FloatParameter<br />
IntegerParameter<br />
LongParameter<br />
ShortParameter</td>
<td style="text-align: left;">Number<br />
SpecialNumericValue<br />
NumericExpression</td>
</tr>
<tr>
<td style="text-align: left;">DateParameter<br />
TimeParameter<br />
TimestampParameter</td>
<td style="text-align: left;">java.util.Date<br />
java.lang.String<br />
SpecialTemporalValue<br />
TemporalExpression</td>
</tr>
</tbody>
</table>

setMinValue(\<T\> value)

Establece el valor mínimo del parámetro. Su único parámetro es:

- **value**: valor mínimo.

#### Método setMinimumValueTag

El método **setMinimumValueTag** del meta‑parámetro se utiliza para
establecer la descripción del valor mínimo del parámetro que se almacena
en el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setMinimumValueTag** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

setMinimumValueTag(String minimumValueTag)

Establece la descripción del valor mínimo del parámetro. Su único
parámetro es:

- **minimumValueTag**: una o más oraciones que describen muy brevemente
  el valor mínimo del parámetro.

#### Método setModifyingFilter

El método **setModifyingFilter** del meta‑parámetro se utiliza para
establecer el filtro de modificación del parámetro en las vistas
(páginas) de procesamiento.

El método **setModifyingFilter** debe ejecutarse en el método
**settleFilters** de la meta‑operación y tiene una sola firma, la cual
se describe a continuación.

setModifyingFilter(BooleanExpression filter)

Establece el filtro modificación del parámetro. Su único parámetro es:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](#definición-de-expresiones) de
  este mismo documento.

#### Método setModifyingFilterTag

El método **setModifyingFilterTag** del meta‑parámetro se utiliza para
establecer la descripción del filtro de modificación que se almacena en
el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setModifyingFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑operación y tiene una sola firma, la cual
se describe a continuación.

setModifyingFilterTag(String tag)

Establece la descripción del filtro de modificación. Su único parámetro
es:

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  modificación.

#### Método setNullifyingFilter

El método **setNullifyingFilter** del meta‑parámetro se utiliza para
establecer el filtro de anulación del parámetro en las vistas (páginas)
de procesamiento.

El método **setNullifyingFilter** debe ejecutarse en el método
**settleFilters** de la meta‑operación y tiene una sola firma, la cual
se describe a continuación.

setNullifyingFilter(BooleanExpression filter)

Establece el filtro anulación del parámetro. Su único parámetro es:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](#definición-de-expresiones) de
  este mismo documento.

#### Método setNullifyingFilterTag

El método **setNullifyingFilterTag** del meta‑parámetro se utiliza para
establecer la descripción del filtro de anulación que se almacena en el
archivo de recursos por defecto. En caso de que el archivo de recursos
para el idioma seleccionado por el usuario no esté disponible, la
interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setNullifyingFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑operación y tiene una sola firma, la cual
se describe a continuación.

setNullifyingFilterTag(String tag)

Establece la descripción del filtro de anulación. Su único parámetro es:

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  anulación.

#### Método setPrimalDefaultValue

El método **setPrimalDefaultValue** del meta‑parámetro se utiliza para
establecer el valor por omisión primitivo del parámetro. El valor por
omisión primitivo se utiliza cuando el valor por omisión no es primitivo
(como, por ejemplo, una expresión), y se requiere que lo sea.

El método **setPrimalDefaultValue** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene varias firmas, una
para cada clase de meta‑parámetro, como se muestra en la siguiente
tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase del
meta‑parámetro</strong></th>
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

Establece el valor por omisión primitivo del parámetro. Su único
parámetro es:

- **value**: valor por omisión primitivo del parámetro.

#### Método setPrimalInitialValue

El método **setPrimalInitialValue** del meta‑parámetro se utiliza para
establecer el valor inicial primitivo del parámetro. El valor inicial
primitivo se utiliza cuando el valor inicial no es primitivo (como, por
ejemplo, una expresión), y se requiere que lo sea.

El método **setPrimalInitialValue** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene varias firmas, una
para cada clase de meta‑parámetro, como se muestra en la siguiente
tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase del
meta‑parámetro</strong></th>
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

Establece el valor inicial primitivo del parámetro. Su único parámetro
es:

- **value**: valor inicial primitivo del parámetro.

#### Método setPrimalMaxValue

El método **setPrimalMaxValue** del meta‑parámetro se utiliza para
establecer el valor máximo primitivo del parámetro. Solo aplica a
parámetros numéricos y temporales. El valor máximo primitivo se utiliza
cuando el valor máximo no es primitivo (como, por ejemplo, una
expresión), y se requiere que lo sea.

El método **setPrimalMaxValue** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene varias firmas, una
para cada clase de meta‑parámetro, como se muestra en la siguiente
tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase del
meta‑parámetro</strong></th>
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

Establece el valor máximo primitivo del parámetro. Su único parámetro
es:

- **value**: valor máximo primitivo del parámetro.

#### Método setPrimalMinValue

El método **setPrimalMinValue** del meta‑parámetro se utiliza para
establecer el valor mínimo primitivo del parámetro. Solo aplica a
parámetros numéricos y temporales. El valor mínimo primitivo se utiliza
cuando el valor mínimo no es primitivo (como, por ejemplo, una
expresión), y se requiere que lo sea.

El método **setPrimalMinValue** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene varias firmas, una
para cada clase de meta‑parámetro, como se muestra en la siguiente
tabla.

<table style="width:96%;" data-custom-style="Tablaconcuadrculaclara">
<colgroup>
<col style="width: 38%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Clase del
meta‑parámetro</strong></th>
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

Establece el valor mínimo primitivo del parámetro. Su único parámetro
es:

- **value**: valor mínimo primitivo del parámetro.

#### Método setRenderingFilter

El método **setRenderingFilter** del meta‑parámetro se utiliza para
establecer el filtro de presentación del parámetro en las vistas
(páginas) de procesamiento.

El método **setRenderingFilter** debe ejecutarse en el método
**settleFilters** de la meta‑operación y tiene una sola firma, la cual
se describe a continuación.

setRenderingFilter(BooleanExpression filter)

Establece el filtro presentación del parámetro. Su único parámetro es:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑entidad, vea
  la sección [Definición de expresiones](#definición-de-expresiones) de
  este mismo documento.

#### Método setRenderingFilterTag

El método **setRenderingFilterTag** del meta‑parámetro se utiliza para
establecer la descripción del filtro de presentación que se almacena en
el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setRenderingFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑operación y tiene una sola firma, la cual
se describe a continuación.

setRenderingFilterTag(String tag)

Establece la descripción del filtro de presentación. Su único parámetro
es:

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  presentación.

#### Método setRequiringFilter

El método **setRequiringFilter** del meta‑parámetro se utiliza para
establecer el filtro de obligatoriedad del parámetro en las vistas
(páginas) de procesamiento.

El método **setRequiringFilter** debe ejecutarse en el método
**settleFilters** de la meta‑operación y tiene una sola firma, la cual
se describe a continuación.

setRequiringFilter(BooleanExpression filter)

Establece el filtro de obligatoriedad del parámetro. Su único parámetro
es:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑operación,
  vea la sección [Definición de
  expresiones](#definición-de-expresiones-1) de este mismo documento.

#### Método setRequiringFilterTag

El método **setRequiringFilterTag** del meta‑parámetro se utiliza para
establecer la descripción del filtro de obligatoriedad que se almacena
en el archivo de recursos por defecto. En caso de que el archivo de
recursos para el idioma seleccionado por el usuario no esté disponible,
la interfaz de la aplicación utiliza el archivo de recursos por defecto
para obtener el valor de la descripción.

El método **setRequiringFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑operación y tiene una sola firma, la cual
se describe a continuación.

setRequiringFilterTag(String tag)

Establece la descripción del filtro de obligatoriedad. Su único
parámetro es:

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  obligatoriedad.

#### Método setRemoveInstanceArray

El método **setRemoveInstanceArray** del meta‑parámetro se utiliza para
establecer el filtro de búsqueda del valor de la referencia (parámetro
que hace referencia a otra entidad) en las vistas (páginas) de
procesamiento, cuando la referencia representa una enumeración (entidad
que implementa la interfaz **EnumerationEntity**).

El método **setRemoveInstanceArray** debe ejecutarse en el método
**settleFilters** de la meta‑operación y tiene una sola firma, la cual
se describe a continuación.

setRemoveInstanceArray(Instance... instances)

Establece el filtro de búsqueda del parámetro. Su único parámetro es:

- **instances**: una o más instancias de la enumeración que no se pueden
  utilizar como valor del parámetro.

#### Método setSearchInstanceArray

El método **setSearchInstanceArray** del meta‑parámetro se utiliza para
establecer el filtro de búsqueda del valor de la referencia (parámetro
que hace referencia a otra entidad) en las vistas (páginas) de
procesamiento, cuando la referencia representa una enumeración (entidad
que implementa la interfaz **EnumerationEntity**).

El método **setSearchInstanceArray** debe ejecutarse en el método
**settleFilters** de la meta‑operación y tiene una sola firma, la cual
se describe a continuación.

setSearchInstanceArray(Instance... instances)

Establece el filtro de búsqueda del parámetro. Su único parámetro es:

- **instances**: una o más instancias de la enumeración que se pueden
  utilizar como valor del parámetro.

#### Método setSearchQueryFilter

El método **setSearchQueryFilter** del meta‑parámetro se utiliza para
establecer el filtro de búsqueda del valor de la referencia (parámetro
que hace referencia a una entidad) en las vistas (páginas) de
procesamiento.

El método **setSearchQueryFilter** debe ejecutarse en el método
**settleFilters** de la meta‑operación y tiene una sola firma, la cual
se describe a continuación.

setSearchQueryFilter(BooleanExpression filter)

Establece el filtro de búsqueda del parámetro. Su único parámetro es:

- **filter**: expresión booleana que se utiliza como filtro. Para más
  información sobre la definición de expresiones en la meta‑operación,
  vea la sección [Definición de
  expresiones](#definición-de-expresiones-1) de este mismo documento.

#### Método setSearchQueryFilterTag

El método **setSearchQueryFilterTag** del meta‑parámetro se utiliza para
establecer la descripción del filtro de búsqueda del valor de la
referencia que se almacena en el archivo de recursos por defecto. En
caso de que el archivo de recursos para el idioma seleccionado por el
usuario no esté disponible, la interfaz de la aplicación utiliza el
archivo de recursos por defecto para obtener el valor de la descripción.

El método **setSearchQueryFilterTag** debe ejecutarse en el método
**settleFilters** de la meta‑operación y tiene una sola firma, la cual
se describe a continuación.

setSearchQueryFilterTag(String tag)

Establece la descripción del filtro de búsqueda del valor de la
referencia. Su único parámetro es:

- **tag**: una o más oraciones que describen muy brevemente el filtro de
  búsqueda.

#### Método setSearchValueFilterFromSearchQueryFilter

El método **setSearchValueFilterFromSearchQueryFilter** del
meta‑parámetro se utiliza para especificar si se debe construir, o no,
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
en el método **settleFilters** de la meta‑operación y tiene una sola
firma, la cual se describe a continuación.

setSearchValueFilterFromSearchQueryFilter(boolean build)

Establece si se debe construir el filtro de valores para la búsqueda del
valor de la referencia a partir del filtro de búsqueda del valor de la
referencia. Su único parámetro es:

- **build**: `true`, si el filtro se debe construir (ignorando las
  propiedades agregadas con el método **addSearchValueFilterProperty**,
  y emitiendo mensajes de error); de lo contrario, `false`.

#### Método setUrlExpirationDateParameter

El método **setUrlExpirationDateParameter** de una meta‑operación que
extienda **ReportOperation** se utiliza para establecer el
meta-parámetro que corresponde a la fecha de expiración del [URL del
archivo del informe generado por la
aplicación](#url-del-archivo-del-informe-generado-por-la-aplicación).

El método **setUrlExpirationDateParameter** debe ejecutarse en el método
**settleParameters** de la meta‑operación y tiene dos firmas, las cuales
se describen a continuación.

setUrlExpirationDateParameter(DateParameter parameter)

setUrlExpirationDateParameter(TimestampParameter)

Establece el meta-parámetro de la operación que corresponde a la fecha
de expiración del URL del archivo del informe generado por la
aplicación. Su único parámetro es:

- **parameter**: meta-parámetro de la operación.

### Parámetros para la generación de informes

Las operaciones de negocio que extienden directa o indirectamente la
clase **ReportOperation** generan informes utilizando JasperReports. El
tipo de consulta de la operación se define mediante el elemento **type**
de la anotación [ReportOperationClass](#anotación-reportoperationclass),
y puede ser una consulta dinámica (`DYNAMIC`) o parametrizada
(`PARAMETERIZED`). Si la consulta es dinámica, la cláusula WHERE de la
consulta se construye a partir de los parámetros no nulos de la
operación y de sus respectivos operadores escalares de comparación. En
cambio, si la consulta es parametrizada, su cláusula WHERE está definida
dentro del informe y puede utilizar cualquiera de los parámetros,
incluso los nulos. En cualquier caso, JasperReports recibe todos los
parámetros de la operación y, adicionalmente, puede recibir algunos
parámetros propios de la plataforma **jee2**. La siguiente tabla muestra
los parámetros propios de **jee2**.

| **Parámetro propio de jee2** | **Descripción** |
|----|----|
| REPORT_KEY_CODE | Código del informe |
| REPORT_KEY_NAME | Nombre del informe |
| REPORT_OPEN_URL | [URL del archivo del informe generado por la aplicación](#url-del-archivo-del-informe-generado-por-la-aplicación) |
| PROJECT_STAGE | Fase actual de la aplicación dentro de su ciclo de vida |
| ENTERPRISE_APPLICATION_CODE | Código de la aplicación |
| ENTERPRISE_APPLICATION_NAME | Nombre de la aplicación |
| RESOURCES_DIR | Ruta relativa del directorio de recursos |
| SUBREPORTS_DIR | Ruta relativa del directorio de *subinformes* |
| END_USER_ID | ID del usuario que ejecuta el informe |
| END_USER_CODE | Código del usuario que ejecuta el informe |
| END_USER_NAME | Nombre del usuario que ejecuta el informe |
| DATE_ONLY_PATTERN | Patrón para dar formato de fecha |
| TIME_ONLY_PATTERN | Patrón para dar formato de hora |
| TIMESTAMP_PATTERN | Patrón para dar formato de fecha y hora |
| SQL_SELECT_STATEMENT | Instrucción SELECT del informe |
| SQL_WHERE_CLAUSE | Cláusula WHERE del SELECT del informe |
| SQL_LIMIT_CLAUSE | Cláusula LIMIT del SELECT del informe |
| CHART_DATASET_WHERE_CLAUSE | Cláusula WHERE del SELECT del gráfico del informe |

#### *URL del archivo del informe generado por la aplicación*

Cuando JasperReports recibe el parámetro REPORT_OPEN_URL, puede mostrar
la URL del archivo del informe generado por la aplicación utilizando
algunos de sus componentes; por ejemplo, un cuadro de texto
(`TextField`) para mostrar la URL como un enlace seleccionable
(clickable); una imagen (`Image`) con un icono que actúe como
hipervínculo; un código de barras (`Barcode`) o un código QR (`QRCode`),
que se pueda escanear desde un dispositivo móvil. De esta manera, el
informe impreso incluye un acceso directo al archivo generado por la
aplicación; la URL incluye la fecha de vencimiento y la firma digital
HMAC, lo que permite comprobar su vigencia, autenticidad e integridad.

JasperReports recibe el parámetro REPORT_OPEN_URL si, solo si:

- Se especifica el parámetro de la operación que corresponde a la fecha
  de expiración de la URL, ejecutando el método
  [setUrlExpirationDateParameter](#método-seturlexpirationdateparameter).
  El parámetro debe ser `DateParameter` o `TimestampParameter`.

- El usuario suministra la fecha de expiración al solicitar el informe,
  y ésta es una fecha futura. Si el tipo del parámetro es
  `TimestampParameter`., su valor debe ser mayor que la fecha y hora
  actual.

- Se habilita la firma HMAC utilizando el método
  [setUrlHmacSignatureEnabled](meta-programacion-proyectos#método-seturlhmacsignatureenabled).

- Se configura el servidor de aplicaciones como se explica en la sección
  [Firma HMAC de las URL para compartir
  informes](meta-programacion-apendices#firma-hmac-de-las-url-para-compartir-informes).

Por ejemplo:

@ReportOperationClass(type = ReportQueryType.PARAMETERIZED)

public class EmitirConstancia extends ReportOperation {

@InstanceReference

protected Trabajador trabajador;

@ParameterField(required = Kleenean.TRUE)

**protected DateParameter expiracion;**

@Override

protected void settleParameters() {

super.settleParameters();

**setUrlExpirationDateParameter(expiracion);**

TemporalExpression min = CURRENT_DATE.addDays(1);

TemporalExpression max = CURRENT_DATE.addDays(30);

expiracion.setDefaultLabel("fecha de expiración");

expiracion.setDefaultValue(max);

expiracion.setInitialValue(max);

expiracion.setMinValue(min);

expiracion.setMaxValue(max);

``` java
    }
}
```

## Definición de expresiones

> Una expresión es una construcción compuesta de variables, operadores y
> llamadas a métodos, que se construye de acuerdo a la sintaxis del
> lenguaje Java y que, al evaluarla, produce un solo valor.
>
> Cada una de las expresiones de la operación se puede definir como un
> campo de la meta‑operación. A los campos de la meta‑operación que
> definen expresiones se les conoce como **meta‑expresiones**.

Las meta‑expresiones se deben definir mediante una clase Java que
implemente, directa o indirectamente, la interfaz **Expression**.

> La expresión de la meta‑expresión, y el valor de sus atributos, se
> debe establecer en el método **settleExpressiones** de la
> meta‑operación. No todas las expresiones deben ser definidas como
> meta‑expresiones; si la expresión solo es utilizada como parámetro de
> un método entonces no es necesario definirla como meta‑expresión.
>
> El tipo de dato de una expresión es el tipo de dato del valor que
> produce. En función del tipo de dato de la expresión que definen, las
> meta‑expresiones se dividen en dos grupos:

- **Primitivas**: si la expresión es de un tipo primitivo o elemental,
  es decir, Boolean, Character, String, BigDecimal, BigInteger, Byte,
  Double, Float, Integer, Long, Short, Date, Time o Timestamp.

- **Referencias**: si la expresión es una referencia a una operación.
  Las meta‑expresiones de este grupo implementan la interfaz
  **EntityExpression**, la cual extiende la interfaz **Expression**.

A su vez, las meta‑expresiones primitivas se dividen en:

- **Booleanas**: si la expresión es de tipo Boolean. Las
  meta‑expresiones booleanas se deben definir mediante una clase Java
  que implemente, directa o indirectamente, la interfaz
  **BooleanExpression** (la cual extiende la interfaz **Expression**) o
  la subinterfaz Check.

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
> utilizan en métodos para definir valores de parámetros, filtros y
> límites:

- Métodos para definir valores de parámetros:

  - [setDefaultValue](#método-setdefaultvalue-1)

  - [setInitialValue](#método-setinitialvalue-1)

- Métodos para definir filtros de parámetros:

  - [setRequiringFilter](#método-setrequiringfilter-1)

  - [setSearchQueryFilter](#método-setsearchqueryfilter-1)

  - [setSearchValueFilterFromSearchQueryFilter](#método-setsearchvaluefilterfromsearchqueryfilter-1)

  - [addSearchValueFilterProperty](#definición-de-expresiones-1)

- Métodos para definir límites de parámetros:

  - [setMaxValue](#método-setmaxvalue-1)

  - [setMinValue](#método-setminvalue-1)

Además, las meta‑expresiones booleanas se utilizan para definir
restricciones de la operación. Las restricciones son expresiones que
deben ser verdaderas en todas las ejecuciones de la operación; por lo
tanto, usualmente se utilizan para generar validaciones en las vistas
(páginas) de procesamiento.

### Construcción de expresiones

La construcción de expresiones de meta‑operaciones cumple las mismas
reglas que la construcción de expresiones de meta‑entidades (vea
[Construcción de expresiones](#construcción-de-expresiones) en el
capítulo Meta‑programación de entidades).

### Definición de atributos de expresiones

Los atributos de una expresión se establecen incluyendo el *setter*
correspondiente en el método apropiado de la meta‑operación, tal como se
describe a continuación.

#### Método setDefaultDescription

El método **setDefaultDescription** de la meta‑expresión se utiliza para
establecer la descripción de la expresión que se almacena en el archivo
de recursos por defecto. En caso de que el archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo de recursos por defecto para obtener el
valor de la descripción.

El método **setDefaultDescription** debe ejecutarse en el método
**settleExpressions** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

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
**settleExpressions** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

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
por defecto para obtener el valor de la descripción.

El método **setDefaultErrorMessage** debe ejecutarse en el método
**settleExpressions** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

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
**settleExpressions** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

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
**settleExpressions** de la meta‑operación y tiene una sola firma, la
cual se describe a continuación.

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

