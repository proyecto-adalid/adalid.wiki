# Apéndice 1: Meta-entidades predefinidas de jee2

Las siguientes entidades son utilizadas por los servicios básicos, los
servicios complementarios y los módulos genéricos de Auditoría y Control
de Acceso; por lo tanto, siempre forman parte de las aplicaciones
generadas.

1.  AccesoAnomalo

2.  AccionArchivoCargado

3.  Aplicacion

4.  ArchivoAdjunto

5.  AtributoAplicacion

6.  AtributoAplicacionAjustable

7.  CampoValorTemporal

8.  ClaseFabricador

9.  ClaseJava

10. ClaseRecurso

11. ClienteServicioWeb

12. ColumnasOcultas

13. CondicionEjeFun

14. CondicionTarea

15. ConjuntoSegmento

16. DialogoDinamicoRemoto

17. Dominio

18. DominioParametro

19. ElementoSegmento

20. FiltroFuncion

21. FiltroFuncionPar

22. FormatoPaginaInforme

23. Funcion

24. FuncionParametro

25. GrupoProceso

26. GrupoUsuario

27. MensajeAplicacion

28. Metodo2fa

29. ModuloAplicacion

30. OperadorCom

31. Pagina

32. PaginaEspecial

33. PaginaInicio

34. PaginaUsuario

35. Parametro

36. PorUltimaVez

37. RangoAgregacion

38. RangoComparacion

39. RastroFuncion

40. RastroFuncionPar

41. RastroInforme

42. RastroProceso

43. RastroProcesoNativo

44. Recurso

45. RecursoUsuario

46. RecursoValor

47. Rol

48. RolAplicacion

49. RolFiltroFuncion

50. RolFuncion

51. RolFuncionPar

52. RolPagina

53. RolPaginaEspecial

54. RolUsuario

55. RolVistaFuncionSegmento

56. Segmento

57. SeveridadAccesoAnomalo

58. SeveridadMensaje

59. SubtipoGrafico

60. TareaUsuario

61. TareaUsuarioCorreo

62. TareaVirtual

63. TipoAccesoAnomalo

64. TipoAgregacion

65. TipoClaseRecurso

66. TipoComparacion

67. TipoDatoPar

68. TipoDominio

69. TipoFuncion

70. TipoGrafico

71. TipoInforme

72. TipoNodo

73. TipoPagina

74. TipoParametro

75. TipoParametroDom

76. TipoRastroFun

77. TipoRecurso

78. TipoRestriccionFormatos

79. TipoRol

80. TipoUsuario

81. TipoValor

82. TipoValorCriterio

83. TransicionTareaUsuario

84. Usuario

85. UsuarioFuncion

86. UsuarioFuncionPar

87. UsuarioModulo

88. UsuarioPasskey

89. UsuarioPassword

90. UsuarioSegmento

91. UsuarioTipoAccesoAnomalo

92. VersionAdalid

93. VistaFuncion

94. VistaFuncionCol

### ENTIDADES OPCIONALES

Las siguientes entidades son utilizadas por módulos o servicios
específicos y; por lo tanto, solo forman parte de las aplicaciones
generadas que explícitamente incluyen esos módulos o servicios.

#### Módulo de Configuración Avanzada

1.  ClaseInformeJasper

2.  DatoInformeJasper

3.  ExpresionInformeJasper

4.  PasoRutina

5.  RutinaUsuario

6.  VariableRutina

#### Módulo de Importación de Archivos 

1.  ArchivoImportado

2.  CodigoCaracteres

3.  FormatoArchivoImportado

4.  LineaArchivoImportado

5.  TipoArchivoImportado

#### Módulo de Control de Pruebas

1.  AmbientePrueba

2.  CasoPrueba

3.  DocumentoPrueba

4.  DocumentoPruebaX1

5.  DocumentoPruebaX2

6.  DocumentoPruebaX3

7.  DocumentoPruebaX4

8.  DocumentoPruebaX5

9.  DocumentoPruebaX6

10. EjecucionLineaPrueba

11. EjecucionPrueba

12. EscenarioPrueba

13. LineaPrueba

14. PaquetePrueba

15. ParametroLineaPrueba

16. ParteAmbientePrueba

17. PiezaAmbientePrueba

18. ProgramaPrueba

19. TipoDocumentoPrueba

20. TipoPiezaPrueba

21. TipoResultadoPrueba

#### Módulo de Rutinas de Usuario

1.  CondicionEjecucionPaso

2.  CondicionEjecucionRutina

3.  EjecucionRutinaUsuario

4.  EjecucionPasoRutina

5.  EjecucionVariableRutina

6.  PasoRutina

7.  RutinaUsuario

8.  VariableRutina

# Apéndice 2: Operadores de comparación estándar

La siguiente tabla muestra la comparación con operadores SQL
correspondiente a cada elemento de la enumeración
**StandardRelationalOp**. En cada caso, “*columna*” corresponde al
nombre de la columna que se compara; y el signo “**?**”, al valor que se
recibe como parámetro para construir la comparación.

| **Elemento**        | **Comparación**                               |
|---------------------|-----------------------------------------------|
| EQ                  | *columna* = **?**                             |
| NEQ                 | *columna* \<\> **?**                          |
| GT                  | *columna* \> **?**                            |
| GTEQ                | *columna* \>= **?**                           |
| LT                  | *columna* \< **?**                            |
| LTEQ                | *columna* \<= **?**                           |
| LIKE                | *columna* LIKE **?**                          |
| NOT_LIKE            | *columna* NOT LIKE **?**                      |
| IS_NULL_OR_EQ       | *columna* IS NULL OR *columna* = **?**        |
| IS_NULL_OR_NEQ      | *columna* IS NULL OR *columna* \<\> **?**     |
| IS_NULL_OR_GT       | *columna* IS NULL OR *columna* \> **?**       |
| IS_NULL_OR_GTEQ     | *columna* IS NULL OR *columna* \>= **?**      |
| IS_NULL_OR_LT       | *columna* IS NULL OR *columna* \< **?**       |
| IS_NULL_OR_LTEQ     | *columna* IS NULL OR *columna* \<= **?**      |
| IS_NULL_OR_LIKE     | *columna* IS NULL OR *columna* LIKE **?**     |
| IS_NULL_OR_NOT_LIKE | *columna* IS NULL OR *columna* NOT LIKE **?** |

# Apéndice 3: Creación y administración de la base de datos

### PostgreSQL

El generador **jee2** incluye plantillas de scripts para la creación y
administración de la base de datos de la aplicación en el servidor de
base de datos PostgreSQL. Los scripts se generan en un subdirectorio del
directorio raíz de la aplicación:

- En Linux: **source/management/resources/ scripts/linux/postgresql**

- En Windows: **source\management\resources\scripts\windows\postgresql**

La siguiente tabla muestra los principales scripts generados.

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 18%" />
<col style="width: 81%" />
</colgroup>
<thead>
<tr>
<th><strong>Script</strong></th>
<th><strong>Función</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>auxuser</td>
<td>Crea un usuario alterno para la aplicación</td>
</tr>
<tr>
<td>cleandb</td>
<td>Limpia las tablas de la aplicación en la base de datos</td>
</tr>
<tr>
<td>cleanup</td>
<td>Limpia las tablas de auditoría de la aplicación en la base de
datos</td>
</tr>
<tr>
<td>copy-former</td>
<td>Copia los datos de los objetos del esquema "former" a archivos de
texto</td>
</tr>
<tr>
<td>createdb</td>
<td>Crea la base de datos de la aplicación</td>
</tr>
<tr>
<td>createuser</td>
<td>Crea un usuario para la aplicación</td>
</tr>
<tr>
<td>dropauxuser</td>
<td>Elimina el usuario alterno y todos sus objetos y privilegios</td>
</tr>
<tr>
<td>dropdb</td>
<td>Elimina la base de datos de la aplicación</td>
</tr>
<tr>
<td>dropmakedb</td>
<td>Elimina y crea la base de datos y los objetos de la aplicación</td>
</tr>
<tr>
<td>dropuser</td>
<td>Elimina una cuenta de usuario de PostgreSQL</td>
</tr>
<tr>
<td>dump</td>
<td>Crea un archivo respaldo de toda la base de datos</td>
</tr>
<tr>
<td>makedb</td>
<td>Crea los objetos de la aplicación en el esquema "public" de la base
de datos</td>
</tr>
<tr>
<td>makedb2nd</td>
<td>Crea los objetos de la aplicación en el esquema "second" de la base
de datos</td>
</tr>
<tr>
<td>maketestdb</td>
<td><p>Elimina y crea la base de datos y los objetos de la
aplicación.</p>
<p>Adicionalmente carga datos generados en las tablas de la
aplicación.</p></td>
</tr>
<tr>
<td>migrate-former</td>
<td>Copia los datos de una versión anterior de la base de datos</td>
</tr>
<tr>
<td>migratedb</td>
<td>Copia los datos de una versión anterior de la base de datos</td>
</tr>
<tr>
<td>renamedb</td>
<td>Renombra la base de datos</td>
</tr>
<tr>
<td>restore</td>
<td>Restaura la base de datos a partir de un archivo respaldo</td>
</tr>
<tr>
<td>showdb</td>
<td>Lista los objetos de la aplicación en la base de datos</td>
</tr>
<tr>
<td>updatedb</td>
<td>Actualiza los objetos de la aplicación en la base de datos</td>
</tr>
<tr>
<td>upgradedb</td>
<td>Actualiza los objetos de la aplicación en la base de datos</td>
</tr>
<tr>
<td>vacuumdb</td>
<td>Reorganiza y comprime la base de datos</td>
</tr>
</tbody>
</table>

Antes de ejecutar por primera vez uno cualquiera de los scripts
generados, se debe configurar el proyecto, tal como se describe en la
sección **Configuración de proyectos generados con jee2** de la Guía de
Instalación y Configuración, disponible para ambientes
[Linux](#GuiaInstalacionLinux) y [Windows](#GuiaInstalacionWindows).

Para crear la base de datos por primera vez, se debe ejecutar primero el
script **createdb** y luego el script **makedb**. Alternativamente, si
se desea crear la base de datos de la aplicación con datos generados, se
puede ejecutar solo el script **maketestdb**. Para más información sobre
la generación de datos vea el capítulo [Generación de
datos](meta-programacion-datos#generación-de-datos).

Si después de crear la base de datos se hacen cambios al modelo de la
aplicación, entonces se debe crear nuevamente la base de datos. En este
caso se debe ejecutar el script **dropmakedb**. Alternativamente, si se
desea crear la base de datos de la aplicación con datos generados, se
puede ejecutar solo el script **maketestdb**.

#### Método básico para la migración de datos

**ADVERTENCIA**: a partir de la versión 4 este método está etiquetado
como obsoleto (Deprecated) y ya no debe utilizarse. En su lugar, utilice
el método para la actualización incremental de la base de datos que se
describe más adelante. Por ahora no se elimina, para mantener la
compatibilidad con versiones anteriores; pero podría eliminarse en una
futura versión.

~~Si se desea crear la base de datos de la aplicación y copiar los datos
de la versión anterior, se puede ejecutar el script **makedb** y luego
el script **migratedb**.~~

~~El script **makedb** primero renombra el esquema~~ public ~~como~~
former~~; luego crea nuevamente el esquema~~ public~~, donde se crean
todos los objetos de la aplicación; de esta manera, los datos anteriores
quedan almacenados en los objetos del esquema~~ former~~.~~

~~El script **migratedb** copia los datos almacenados en los objetos del
esquema~~ former ~~a los objetos del esquema~~ public~~. La copia se
lleva a cabo ejecutando las funciones definidas en alguno de los
archivos del subdirectorio
**source\management\resources\database\postgresql\data-migration\\
custom-made**. Cada vez que la aplicación se genera, se produce un nuevo
archivo con las funciones para copiar los datos, pero se almacena en
otro subdirectorio, específicamente en
**source\management\resources\database\postgresql\data-migration\base**.
El nombre del archivo generado es
**insert-select-past-data-*timestamp*.sql**, donde ***timestamp*** es el
“sello de tiempo” del momento en el que se produce el archivo. Antes de
ejecutar el script **migratedb** se debe copiar el archivo
**insert-select-past-data-*timestamp*.sql** que corresponde a la
revisión del modelo que generó los objetos del esquema~~ former, del
~~subdirectorio **source\management\\
resources\database\postgresql\data-migration\base** al subdirectorio
**source\management\\
resources\database\postgresql\data-migration\custom-made**. Por esta
razón se recomienda, al concluir cada revisión importante del modelo,
copiar el archivo **insert-select-past-data-*timestamp*.sql** al
subdirectorio
**source\management\resources\database\postgresql\data-migration\custom-made**
y darle un nombre más representativo de la revisión realizada, pero sin
cambiar la extensión **sql**. Por otra parte, dependiendo de los cambios
realizados al modelo, las funciones generadas para copiar datos podrían
necesitar ajustes manuales, previos a la ejecución del script
**migratedb**. Entre los cambios que obligan a ajustar estas funciones
se encuentran:~~

- ~~Entidades eliminadas.~~

- ~~Entidades renombradas.~~

- ~~Propiedades de entidades eliminadas.~~

- ~~Propiedades de entidades renombradas.~~

- ~~Tipos de datos de propiedades incompatibles con el tipo anterior;
  por ejemplo, al cambiar una propiedad de DateProperty a
  IntegerProperty o viceversa.~~

- ~~Nuevos límites y/o restricciones a los datos; por ejemplo, al
  reducir la cantidad máxima de caracteres (longitud) de una propiedad
  StringProperty o la cantidad de dígitos significativos (precisión) de
  una propiedad BigDecimalProperty.~~

#### Método alternativo para la migración de datos

**ADVERTENCIA**: a partir de la versión 4 este método está etiquetado
como obsoleto (Deprecated) y ya no debe utilizarse. En su lugar, utilice
el método para la actualización incremental de la base de datos que se
describe más adelante. Por ahora no se elimina, para mantener la
compatibilidad con versiones anteriores; pero podría eliminarse en una
futura versión.

~~El script **migratedb** es apropiado para la migración de datos de
prueba, ya que normalmente el volumen de estos datos es bajo. Existe
otro método para la migración, que utiliza los scripts **copy-former** y
**migrate-former** en lugar del **migratedb**, y que resulta más
apropiado para migrar altos volúmenes de datos. La secuencia de pasos de
este método alternativo es la siguiente:~~

- ~~Crear el subdirectorio
  **source\management\backup\postgresql\former**.~~

- ~~Dependiendo del sistema operativo, dar autorización~~ read/write
  ~~al usuario del servicio PostgreSQL sobre el subdirectorio creado en
  el paso anterior. Por ejemplo, para el proyecto **xyz2ap101**, en
  Windows se debe dar autorización~~ read/write ~~al usuario~~ Network
  Service~~.~~

- ~~Ejecutar el script **makedb**.~~

- ~~Ejecutar la clase
  [root-package.meta.util.SQLMerger](#uso-de-sqlmerger) del proyecto
  **meta**, donde `root‑package` corresponde al nombre del paquete raíz
  especificado al crear el meta‑proyecto con el arquetipo. La ejecución
  de la clase genera los siguientes archivos en
  **source\management\resources\database\postgresql\data-migration\base**:~~

  - ~~**copy-former-*yyyymmdd*.sql** (***yyyymmdd*** es la fecha de
    creación del archivo)~~

  - **~~migrate-former-yyyymmdd.sql~~**

- ~~Revisar y modificar (en caso de que sea necesario) el archivo
  **migrate-former-yyyymmdd.sql**. Al igual que para
  **insert-select-past-data-*timestamp*.sql**, dependiendo de los
  cambios realizados al modelo, las funciones generadas en
  **migrate-former-yyyymmdd.sql** podrían necesitar ajustes manuales.
  Los posibles ajustes se pueden ubicar fácilmente buscando la cadena
  WATCH OUT. A veces es solo una advertencia, otras veces es un error;
  el comentario contiguo indica cuál de los dos es. Aun cuando sea un
  error se podrá ejecutar si se está seguro de que la tabla en la que
  aparece tal error está vacía o, dependiendo del error, si se está
  seguro de que la columna a la que se refiere el error no tiene valores
  nulos. Si no es así, se debe tomar la correspondiente acción para
  corregir el error (probablemente modificar el modelo y regenerar).~~

- ~~Después de corregir los errores, copiar los archivos
  **copy-former-*yyyymmdd*.sql** y **migrate-former-yyyymmdd.sql** al
  subdirectorio **source\management\resources\\
  database\postgresql\data-migration\custom-made**.~~

- ~~Ejecutar el script **copy-former**; este script permite seleccionar
  un archivo **copy-former-*yyyymmdd*.sql** y lo ejecuta; esto crea
  copias de todas las tablas que se puedan copiar con un comando COPY,
  el cual es menos flexible pero más eficiente que el comando
  INSERT/SELECT. Las copias se crean en archivos de texto, en el
  directorio creado en el primer paso.~~

- ~~Ejecutar el script **migrate-former**; este script permite
  seleccionar un archivo **migrate-former-*yyyymmdd*.sql** y lo ejecuta;
  esto copia los datos de los archivos de texto creados por
  **copy-former** y los datos del resto de las tablas mediante comandos
  INSERT/SELECT.~~

#### Método para la actualización incremental de la base de datos

El método que utiliza los scripts **copydb**, **makedb** y **migratedb**
es apropiado para la migración de datos de prueba, ya que normalmente el
volumen de estos datos es bajo. Existe un método para la actualización
incremental de la base de datos que utiliza los scripts **makedb2nd** y
**upgradedb** en lugar de los scripts **copydb**, **makedb** y
**migratedb**, y que resulta más apropiado para manejar altos volúmenes
de datos.

La base de datos puede actualizarse de forma incremental de manera
segura si en los cambios realizados no hay:

- tablas eliminadas.

- columnas eliminadas.

- tablas con columnas nuevas, sin valor predeterminado, que no admiten
  nulos.

- tablas con columnas coincidentes, sin valor predeterminado, que ahora
  no admiten nulos.

- tablas con columnas coincidentes con tipos de datos incompatibles.

- tablas con columnas alfanuméricas coincidentes con una longitud más
  corta.

- tablas con columnas numéricas coincidentes con menos dígitos enteros.

- tablas con columnas coincidentes con nueva restricción de clave
  foránea.

- tablas con columnas coincidentes con diferente restricción de clave
  foránea.

- filas en las tablas de enumeraciones, con la misma clave primaria,
  pero con una clave de negocio diferente.

- filas eliminadas en las tablas de enumeraciones.

La secuencia de pasos de este método es la siguiente:

- Ejecutar el script **makedb2nd**. Este script crea los objetos con el
  nuevo modelo de la aplicación en la base de datos, en el esquema
  `second`. Los objetos de la base de datos definidos en el esquema
  `public` no se ven afectados por este script.

- Ejecutar la clase
  [root-package.meta.util.SQLMerger2nd](#uso-de-sqlmerger2nd) del
  proyecto **meta**, donde `root‑package` corresponde al nombre del
  paquete raíz especificado al crear el meta‑proyecto con el arquetipo;
  la ejecución genera el archivo **source\management\\
  resources\database\postgresql\data-migration\base\alter*-alias-yyyymmdd*.sql**
  (donde ***alias*** es el alias del proyecto generado y ***yyyymmdd***
  es la fecha de creación del archivo).

- Revisar y modificar (en caso de que sea necesario) el archivo
  **alter-*alias‑yyyymmdd*.sql**.

- Después de revisarlo y/o corregirlo, copiarlo al subdirectorio
  **source\management\\
  resources\database\postgresql\data-migration\custom-made**.

- Ejecutar el script **upgradedb**; este script permite seleccionar un
  archivo **alter-*alias-yyyymmdd*.sql** y lo ejecuta; esto actualiza
  los objetos de la base de datos definidos por el usuario principal.

### Oracle

El generador **jee2** incluye plantillas de scripts para la creación y
administración de la base de datos de la aplicación en el servidor de
base de datos Oracle. Los scripts se generan en un subdirectorio del
directorio raíz de la aplicación:

- En Linux: **source/management/resources/ scripts/linux/oracle**

- En Windows: **source\management\resources\scripts\windows\oracle**

La siguiente tabla muestra los principales scripts generados.

| **Script** | **Función** |
|----|----|
| auxuser | Crea, autoriza y sincroniza un usuario alterno para la aplicación |
| cleandb | Limpia las tablas de la aplicación en la base de datos |
| cleanup | Limpia las tablas de auditoría de la aplicación en la base de datos |
| compiledb | Compila los objetos de la aplicación en la base de datos |
| copy-former | Exporta tablas del usuario former a un archivo de respaldo |
| copydb | Copia todas las tablas de la aplicación en el esquema del usuario former |
| createdb | Crea la base de datos de la aplicación |
| dropdb | Elimina la base de datos de la aplicación |
| export | Crea un archivo respaldo de la base de datos |
| import | Restaura la base de datos a partir de un archivo respaldo |
| makedb | Crea los objetos de la aplicación en la base de datos |
| makedb2nd | Crea los objetos de la aplicación en el esquema secundario de la base de datos |
| maketestdb | Crea los objetos de la aplicación en la base de datos y agrega datos generados |
| migrate-former | Copia datos de las tablas del usuario former a las tablas de la aplicación |
| migratedb | Copia datos de las tablas del usuario former a las tablas de la aplicación |
| showdb | Lista los objetos de la aplicación en la base de datos |
| updatedb | Actualiza los objetos de la aplicación en la base de datos |
| upgradedb | Actualiza los objetos de la aplicación en la base de datos |

Antes de ejecutar por primera vez uno cualquiera de los scripts
generados, se debe configurar el proyecto, tal como se describe en la
sección **Configuración de proyectos generados con jee2** de la Guía de
Instalación y Configuración, disponible para ambientes
[Linux](#GuiaInstalacionLinux) y [Windows](#GuiaInstalacionWindows).

Para crear la base de datos por primera vez, se debe ejecutar primero el
script **createdb** y luego el script **makedb**. Si se desea crear la
base de datos de la aplicación con datos generados, se puede ejecutar el
script **maketestdb** en lugar de **makedb**. Para más información sobre
la generación de datos vea el capítulo [Generación de
datos](meta-programacion-datos#generación-de-datos).

Si después de crear la base de datos se hacen cambios al modelo de la
aplicación, entonces se debe crear nuevamente la base de datos,
ejecutando **makedb** o **maketestdb**.

#### Método básico para la migración de datos

**ADVERTENCIA**: a partir de la versión 4 este método está etiquetado
como obsoleto (Deprecated) y ya no debe utilizarse. En su lugar, utilice
el método para la actualización incremental de la base de datos que se
describe más adelante. Por ahora no se elimina, para mantener la
compatibilidad con versiones anteriores; pero podría eliminarse en una
futura versión.

~~Si se desea crear la base de datos de la aplicación y copiar los datos
de la versión anterior, se pueden ejecutar los scripts **copydb**,
**makedb** y **migratedb**, en ese orden.~~

~~El script **copydb** primero elimina el usuario~~ former ~~y todos sus
objetos en la base de datos, y luego copia todas las tablas de la
aplicación en el esquema del usuario~~ former~~. El script **migratedb**
copia los datos almacenados en las tablas del usuario~~ former ~~a las
tablas de la aplicación. La copia se lleva a cabo ejecutando las
funciones definidas en alguno de los archivos del subdirectorio
**source\management\resources\database\oracle\data-migration\custom-made**.
Cada vez que la aplicación se genera, se produce un nuevo archivo con
las funciones para copiar los datos, pero se almacena en otro
subdirectorio, específicamente en **source\management\resources\\
database\oracle\data-migration\base**. El nombre del archivo generado es
**insert-select-past-data-*timestamp*.sql**, donde ***timestamp*** es el
“sello de tiempo” del momento en el que se produce el archivo. Antes de
ejecutar el script **migratedb** se debe copiar el archivo
**insert-select-past-data-*timestamp*.sql** que corresponde a la
revisión del modelo que generó los objetos del esquema~~ former, del
~~subdirectorio **source\management\\
resources\database\oracle\data-migration\base** al subdirectorio
**source\management\\
resources\database\oracle\data-migration\custom-made**. Por esta razón
se recomienda, al concluir cada revisión importante del modelo, copiar
el archivo **insert-select-past-data-*timestamp*.sql** al subdirectorio
**source\management\resources\\
database\oracle\data-migration\custom-made** y darle un nombre más
representativo de la revisión realizada, pero sin cambiar la extensión
**sql**. Por otra parte, dependiendo de los cambios realizados al
modelo, las funciones generadas para copiar datos podrían necesitar
ajustes manuales, previos a la ejecución del script **migratedb**. Entre
los cambios que obligan a ajustar estas funciones se encuentran:~~

- ~~Entidades eliminadas.~~

- ~~Entidades renombradas.~~

- ~~Propiedades de entidades eliminadas.~~

- ~~Propiedades de entidades renombradas.~~

- ~~Tipos de datos de propiedades incompatibles con el tipo anterior;
  por ejemplo, al cambiar una propiedad de DateProperty a
  IntegerProperty o viceversa.~~

- ~~Nuevos límites y/o restricciones a los datos; por ejemplo, al
  reducir la cantidad máxima de caracteres (longitud) de una propiedad
  StringProperty o la cantidad de dígitos significativos (precisión) de
  una propiedad BigDecimalProperty.~~

#### Método alternativo para la migración de datos

**ADVERTENCIA**: a partir de la versión 4 este método está etiquetado
como obsoleto (Deprecated) y ya no debe utilizarse. En su lugar, utilice
el método para la actualización incremental de la base de datos que se
describe más adelante. Por ahora no se elimina, para mantener la
compatibilidad con versiones anteriores; pero podría eliminarse en una
futura versión.

~~El script **migratedb** es apropiado para la migración de datos de
prueba, ya que normalmente el volumen de estos datos es bajo. Existe
otro método para la migración, que utiliza los scripts **copy-former** y
**migrate-former** en lugar del **migratedb**, y que resulta más
apropiado para migrar altos volúmenes de datos. La secuencia de pasos de
este método alternativo es la siguiente:~~

- ~~Ejecutar el script **copydb**. Este script primero elimina el
  usuario~~ former ~~y todos sus objetos en la base de datos, y luego
  copia las tablas de la aplicación en el esquema del usuario~~
  former~~.~~

  - ~~**ADVERTENCIA**: el script **copydb** no copia todas las tablas de
    la aplicación; excluye aquellas cuyo nombre comienza por `ZYX_` o
    termina en `_TEMPORAL`.~~

  - ~~**ADVERTENCIA**: dependiendo del sistema operativo, antes de
    ejecutar el script **copydb** se debe dar autorización~~ read/write
    ~~al usuario del servicio Oracle sobre el directorio del sistema
    operativo en la máquina del servidor de base de datos
    correspondiente al directorio de Oracle ***ALIAS*\_LOGS** (donde
    ***ALIAS*** es el alias del proyecto generado, en letras
    mayúsculas). Por ejemplo, para el proyecto **xyz2ap112**, para
    Oracle XE en Windows se debe dar autorización~~ read/write ~~al
    usuario **OracleServiceXE** sobre el directorio del sistema
    operativo que corresponde al directorio **XYZ2AP112_LOGS** de
    Oracle.~~

- ~~Ejecutar el script **makedb**. Este script crea los objetos con el
  nuevo modelo de la aplicación en la base de datos.~~

- ~~Ejecutar la clase
  [root-package.meta.util.SQLMerger](#uso-de-sqlmerger) del proyecto
  **meta**, donde `root‑package` corresponde al nombre del paquete raíz
  especificado al crear el meta‑proyecto con el arquetipo; la ejecución
  de la clase genera los siguientes archivos en
  **source\management\resources\database\oracle\data-migration\base**:~~

  - ~~**copy-former-*yyyymmdd*.sql** (***yyyymmdd*** es la fecha de
    creación del archivo)~~

  - **~~migrate-former-yyyymmdd.sql~~**

- ~~Revisar y modificar (en caso de que sea necesario) el archivo
  **migrate-former-yyyymmdd.sql**. Al igual que para
  **insert-select-past-data-*timestamp*.sql**, dependiendo de los
  cambios realizados al modelo, las funciones generadas en
  **migrate-former-yyyymmdd.sql** podrían necesitar ajustes manuales.
  Los posibles ajustes se pueden ubicar fácilmente buscando la cadena
  WATCH OUT. A veces es solo una advertencia, otras veces es un error;
  el comentario contiguo indica cuál de los dos es. Aun cuando sea un
  error se podrá ejecutar si se está seguro de que la tabla en la que
  aparece tal error está vacía o, dependiendo del error, si se está
  seguro de que la columna a la que se refiere el error no tiene valores
  nulos. Si no es así, se debe tomar la correspondiente acción para
  corregir el error (probablemente modificar el modelo y regenerar).~~

- ~~Después de corregir los errores, copiar los archivos
  **copy-former-*yyyymmdd*.sql** y **migrate-former-yyyymmdd.sql** al
  subdirectorio **source\management\resources\\
  database\oracle\data-migration\custom-made**.~~

- ~~Ejecutar el script **copy-former**; este script permite seleccionar
  un archivo **copy-former-*yyyymmdd*.sql** y lo ejecuta; esto crea una
  copia de todas las tablas que se puedan copiar con DBMS_DATAPUMP, el
  cual es menos flexible pero más eficiente que el comando
  INSERT/SELECT. La copia se crea en un archivo DMP, en el directorio
  **source\\ management\backup\oracle**.~~

- ~~Ejecutar el script **migrate-former**; este script permite
  seleccionar un archivo **migrate-former-*yyyymmdd*.sql** y lo ejecuta;
  esto copia los datos archivo DMP creado por **copy-former** y los
  datos del resto de las tablas mediante comandos INSERT/SELECT.~~

#### Método para la actualización incremental de la base de datos

El método que utiliza los scripts **copydb**, **makedb** y **migratedb**
es apropiado para la migración de datos de prueba, ya que normalmente el
volumen de estos datos es bajo. Existe un método para la actualización
incremental de la base de datos que utiliza los scripts **makedb2nd** y
**upgradedb** en lugar de los scripts **copydb**, **makedb** y
**migratedb**, y que resulta más apropiado para manejar altos volúmenes
de datos.

La base de datos puede actualizarse de forma incremental de manera
segura si en los cambios realizados no hay:

- tablas eliminadas.

- columnas eliminadas.

- tablas con columnas nuevas, sin valor predeterminado, que no admiten
  nulos.

- tablas con columnas coincidentes, sin valor predeterminado, que ahora
  no admiten nulos.

- tablas con columnas coincidentes con tipos de datos incompatibles.

- tablas con columnas alfanuméricas coincidentes con una longitud más
  corta.

- tablas con columnas numéricas coincidentes con menos dígitos enteros.

- tablas con columnas coincidentes con nueva restricción de clave
  foránea.

- tablas con columnas coincidentes con diferente restricción de clave
  foránea.

- filas en las tablas de enumeraciones, con la misma clave primaria,
  pero con una clave de negocio diferente.

- filas eliminadas en las tablas de enumeraciones.

La secuencia de pasos de este método es la siguiente:

- Ejecutar el script **makedb2nd**. Este script crea los objetos con el
  nuevo modelo de la aplicación en la base de datos, en el esquema de un
  usuario auxiliar. Los objetos de la base de datos definidos por el
  usuario principal no se ven afectados por este script.

- Ejecutar la clase
  [root-package.meta.util.SQLMerger2nd](#uso-de-sqlmerger2nd) del
  proyecto **meta**, donde `root‑package` corresponde al nombre del
  paquete raíz especificado al crear el meta‑proyecto con el arquetipo;
  la ejecución genera el archivo **source\management\\
  resources\database\oracle\data-migration\base\alter-*alias-yyyymmdd*.sql**
  (donde ***alias*** es el alias del proyecto generado y ***yyyymmdd***
  es la fecha de creación del archivo).

- Revisar y modificar (en caso de que sea necesario) el archivo
  **alter-*alias‑yyyymmdd*.sql**.

- Después de revisarlo y/o corregirlo, copiarlo al subdirectorio
  **source\management\\
  resources\database\oracle\data-migration\custom-made**.

- Ejecutar el script **upgradedb**; este script permite seleccionar un
  archivo **alter-*alias-yyyymmdd*.sql** y lo ejecuta; esto actualiza
  los objetos de la base de datos definidos por el usuario principal.

### Uso de SQLMerger

La clase `root-package.meta.util.SQLMerger` del proyecto **meta**, donde
`root‑package` corresponde al nombre del paquete raíz especificado al
crear el meta‑proyecto con el arquetipo, es una helper class que utiliza
la clase `adalid.util.sql.SqlMerger`.

El constructor de `adalid.util.sql.SqlMerger` requiere los siguientes
argumentos: manejador (`dbms`), servidor (`host`), puerto (`port`),
usuario (`user`), contraseña (`password`), base de datos (`database`),
esquema (`schema`) y esquema anterior (`oldSchema`). Después de
`oldSchema`, el constructor toma los siguientes argumentos opcionales:
servidor anterior (`oldHost`), puerto del servidor anterior (`oldPort`),
usuario del servidor anterior (`oldUser`), contraseña del usuario del
servidor anterior (`oldPassword`) y base de datos anterior
(`oldDatabase`); por omisión, estos últimos argumentos toman el valor de
`host`, `user`, `password` y `database`, respectivamente. Para ejecutar
`root-package.meta.util.SQLMerger`, utilice el IDE para especificar los
argumentos del programa o agregue una propiedad al archivo
**private.properties** o al archivo **bootstrapping properties**. En el
último caso, los argumentos deben escribirse como una lista de valores
separada por comas en el valor de la propiedad, de la siguiente manera:

``` java
root-package.meta.util.SQLMerger.args=postgresql, localhost, 5432, postgres, postgres, xyz2ap101, public, former, , , , ,
```

O, para Oracle XE:

``` java
root-package.meta.util.SQLMerger.args=oracle, localhost, 1521, XYZ2AP112, oracle, XE, xyz2ap112, former, , , , ,
```

Alternativamente, si se utiliza más de un manejador de base de datos con
frecuencia, podría escribir una propiedad para cada manejador, de la
siguiente manera:

``` java
adalid.util.sql.SqlMerger.postgresql.args=localhost, 5432, postgres, postgres, xyz2ap101, public, former, , , , ,

adalid.util.sql.SqlMerger.oracle.args=localhost, 1521, XYZ2AP112, oracle, XE, xyz2ap112, former, , , , ,
```

En este caso, se le pedirá que elija el manejador en tiempo de ejecución
para determinar la lista de argumentos a utilizar.

**ADVERTENCIA**: `SQLMerger` no procesa todas las tablas de la base de
datos; excluye aquellas cuyo nombre comienza por `ZYX_`.

### Uso de SQLMerger2nd

La clase `root-package.meta.util.SQLMerger2nd` del proyecto **meta**,
donde `root‑package` corresponde al nombre del paquete raíz especificado
al crear el meta‑proyecto con el arquetipo, es una helper class que
utiliza la clase `adalid.util.sql.SqlMerger2nd`.

El constructor de `adalid.util.sql.SqlMerger2nd` requiere los siguientes
argumentos: manejador (`dbms`), servidor (`host`), puerto (`port`),
usuario (`user`), contraseña (`password`), base de datos (`database`),
esquema (`schema`) y esquema auxiliar (`newSchema`). Después de
`newSchema`, el constructor toma los siguientes argumentos opcionales:
servidor auxiliar (`newHost`), puerto del servidor auxiliar (`newPort`),
usuario del servidor auxiliar (`newUser`), contraseña del usuario del
servidor auxiliar (`newPassword`) y base de datos auxiliar
(`newDatabase`); por omisión, estos últimos argumentos toman el valor de
`host`, `user`, `password` y `database`, respectivamente. Para ejecutar
`root-package.meta.util.SQLMerger2nd`, utilice el IDE para especificar
los argumentos del programa o agregue una propiedad al archivo
**private.properties** o al archivo **bootstrapping properties**. En el
último caso, los argumentos deben escribirse como una lista de valores
separada por comas en el valor de la propiedad, de la siguiente manera:

``` java
root-package.meta.util.SQLMerger2nd.args=postgresql, localhost, 5432, postgres, postgres, xyz2ap101, public, second, , , , ,
```

O, para Oracle XE:

``` java
root-package.meta.util.SQLMerger2nd.args=oracle, localhost, 1521, XYZ2AP112, oracle, XE, xyz2ap112, xyz2ap112_2nd, , , XYZ2AP112_2ND, oracle,
```

Alternativamente, si se utiliza más de un manejador de base de datos con
frecuencia, podría escribir una propiedad para cada manejador, de la
siguiente manera:

``` java
adalid.util.sql.SqlMerger2nd.postgresql.args=localhost, 5432, postgres, postgres, xyz2ap101, public, second, , , , ,

adalid.util.sql.SqlMerger2nd.oracle.args=localhost, 1521, XYZ2AP112, oracle, XE, xyz2ap112, xyz2ap112_2nd, , , XYZ2AP112_2ND, oracle,
```

En este caso, se le pedirá que elija el manejador en tiempo de ejecución
para determinar la lista de argumentos a utilizar.

**ADVERTENCIA**: `SQLMerger2nd` no procesa todas las tablas de la base
de datos; excluye aquellas cuyo nombre comienza por `ZYX_`.

# Apéndice 4: Configuración y administración del servidor Java EE

### GlassFish

El generador **jee2** incluye plantillas de scripts para la
configuración y administración del servidor de aplicaciones GlassFish.
Los scripts se generan en un subdirectorio del directorio raíz de la
aplicación:

- En Linux: **source/management/resources/ scripts/linux/glassfish**

- En Windows: **source\management\resources\scripts\windows\glassfish**

La siguiente tabla muestra los principales scripts generados.

| **Script** | **Función** |
|----|:---|
| add-libraries | Agrega archivos JAR de librerías al servidor |
| add-optional-libraries | Agrega archivos JAR de librerías opcionales al servidor |
| create-jdbc | Crea el dominio de seguridad, los conjuntos de conexiones y demás recursos JDBC |
| create-jms | Crea las fábricas de conexiones, los conjuntos de conexiones y demás recursos JMS |
| create-jvm-options | Crea opciones JVM del sistema |
| create-jvm-options.en_US | Crea opciones JVM del sistema para el idioma inglés |
| create-jvm-options.es_VE | Crea opciones JVM del sistema para el idioma español |
| create-mail | Crea los recursos JavaMail |
| create-system-properties | Crea propiedades del sistema |
| delete-jdbc | Elimina el dominio de seguridad, los conjuntos de conexiones y demás recursos JDBC |
| delete-jms | Elimina las fábricas de conexiones, los conjuntos de conexiones y demás recursos JMS |
| delete-jvm-options | Elimina opciones JVM del sistema |
| delete-jvm-options.en_US | Elimina opciones JVM del sistema para el idioma inglés |
| delete-jvm-options.es_VE | Elimina opciones JVM del sistema para el idioma español |
| delete-mail | Elimina los recursos JavaMail |
| delete-system-properties | Elimina propiedades del sistema |
| deploy | Despliega la aplicación empresarial |
| domain-debug | Inicia la ejecución del dominio en modo debug |
| domain-start | Inicia la ejecución del dominio |
| domain-stop | Detiene la ejecución del dominio |
| list-components | Produce una lista de los componentes desplegados |
| list-javamail-resources | Produce una lista de los recursos JavaMail |
| list-jdbc-resources | Produce una lista de los recursos JDBC |
| list-jms-resources | Produce una lista de los recursos JMS |
| list-jndi-entries | Produce una lista de los componentes JNDI |
| list-jvm-options | Produce una lista de las opciones JVM del sistema |
| list-libraries | Produce una lista de las librerías del sistema |
| list-system-properties | Produce una lista de las propiedades del sistema |
| remove-libraries | Elimina archivos JAR de librerías |
| remove-optional-libraries | Elimina archivos JAR de librerías opcionales |
| server-config | Establece parámetros de configuración del servidor de aplicaciones |
| undeploy | Anula el despliegue de la aplicación empresarial |

Antes de ejecutar por primera vez uno cualquiera de los scripts
generados, se debe configurar el proyecto, tal como se describe en la
sección **Configuración de proyectos generados con jee2** de la Guía de
Instalación y Configuración, disponible para ambientes
[Linux](#GuiaInstalacionLinux) y [Windows](#GuiaInstalacionWindows).

Antes de ejecutar la aplicación por primera vez, se debe configurar el
servidor GlassFish, tal como se describe en la sección **Configuración
de GlassFish para proyectos generados con jee2** de la Guía de
Instalación y Configuración.

### WildFly

El generador **jee2** incluye plantillas de scripts para la
configuración y administración del servidor de aplicaciones WildFly. Los
scripts se generan en un subdirectorio del directorio raíz de la
aplicación:

- En Linux: **source/management/resources/ scripts/linux/jboss**

- En Windows: **source\management\resources\scripts\windows\jboss**

La siguiente tabla muestra los principales scripts generados.

| **Script** | **Función** |
|----|:---|
| add-modules | Agrega módulos al servidor de aplicaciones |
| create-jdbc | Crea el dominio de seguridad, los conjuntos de conexiones y demás recursos JDBC |
| create-jms | Crea las fábricas de conexiones, los conjuntos de conexiones y demás recursos JMS |
| create-loggers | Crea los loggers de la aplicación |
| create-mail | Crea los recursos JavaMail |
| create-server-attributes | Agrega atributos al servidor de aplicaciones |
| create-system-properties | Crea propiedades del sistema |
| delete-jdbc | Elimina el dominio de seguridad, los conjuntos de conexiones y demás recursos JDBC |
| delete-jms | Elimina las fábricas de conexiones, los conjuntos de conexiones y demás recursos JMS |
| create-loggers | Elimina los loggers de la aplicación |
| delete-mail | Elimina los recursos JavaMail |
| delete-system-properties | Elimina propiedades del sistema |
| ear-deploy | Despliega la aplicación empresarial |
| ear-undeploy | Anula el despliegue de la aplicación empresarial |
| list-deployments | Produce una lista de las aplicaciones desplegadas |
| list-javamail-resources | Produce una lista de los recursos JavaMail |
| list-system-properties | Produce una lista de las propiedades del sistema |
| setup-add | Crea propiedades del sistema, loggers y demás recursos |
| setup-remove | Elimina propiedades del sistema, loggers y demás recursos |
| standalone-debug | Inicia la ejecución del servidor en modo debug |
| standalone-start | Inicia la ejecución del servidor |
| standalone-stop | Detiene la ejecución del servidor |

Antes de ejecutar por primera vez uno cualquiera de los scripts
generados, se debe configurar el proyecto, tal como se describe en la
sección **Configuración de proyectos generados con jee2** de la Guía de
Instalación y Configuración, disponible para ambientes
[Linux](#GuiaInstalacionLinux) y [Windows](#GuiaInstalacionWindows).

Antes de ejecutar la aplicación por primera vez, se debe configurar el
servidor WildFly, tal como se describe en la sección **Configuración de
WildFly para proyectos generados con jee2** de la Guía de Instalación y
Configuración.

# Apéndice 5: Refinación de aplicaciones jee2

### Contenido

- [Visión general](#visión-general)

- [Implementación de operaciones de negocio mediante funciones de base
  de
  datos](#implementación-de-operaciones-de-negocio-mediante-funciones-de-base-de-datos)

- [Implementación de operaciones de negocio mediante métodos de clases
  EJB](#implementación-de-operaciones-de-negocio-mediante-métodos-de-clases-ejb)

- [Implementación de operaciones de importación de archivos
  CSV](#implementación-de-operaciones-de-importación-de-archivos-csv)

- [Implementación de operaciones de importación de archivos
  JSON](#implementación-de-operaciones-de-importación-de-archivos-json)

- [Implementación de operaciones de importación de archivos
  ZIP](#implementación-de-operaciones-de-importación-de-archivos-zip)

- [Implementación de operaciones de negocio
  calendarizadas](#implementación-de-operaciones-de-negocio-calendarizadas)

- [Implementación de predicados mediante clases
  EJB](#implementación-de-predicados-mediante-clases-ejb)

- [Implementación de operaciones de negocio para generar
  informes](#implementación-de-operaciones-de-negocio-para-generar-informes)

- [Implementación de reglas de negocio mediante disparadores de base de
  datos](#implementación-de-reglas-de-negocio-mediante-disparadores-de-base-de-datos)

- [Implementación de Fabricadores de Conjuntos de
  Segmentos](#implementación-de-fabricadores-de-conjuntos-de-segmentos)

- [Monitor de procesos nativos](#monitor-de-procesos-nativos)

- [Envío de mensajes de tareas pendientes](#envío-de-mensajes-de-tareas)

- [Personalización del asunto y el mensaje de correos de
  tareas](#personalización-de-correos-de-tareas)

- [Implementación del servicio de mensajería de
  texto](#implementación-del-servicio-de-mensajería-de-texto)

- [Personalización de mensajes de texto de
  tareas](#personalización-de-mensajes-de-texto-de-tareas)

- [Envío de mensajes de procesos de
  negocio](#envío-de-mensajes-de-procesos-de-negocio)

- [Refinación de la interfaz de usuario
  Web](#refinación-de-la-interfaz-de-usuario-web)

- [Refinación de las plantillas para generar la
  aplicación](#refinación-de-las-plantillas-para-generar-la-aplicación)

- [Definición de reglas para validar
  contraseñas](#definición-de-reglas-para-validar-contraseñas)

- [Firma Electrónica de los archivos
  PDF](#firma-electrónica-de-los-archivos-pdf-generados)

- [Firma HMAC de las URL para compartir
  informes](#firma-hmac-de-las-url-para-compartir-informes)

- [Generación de Monolitos
  Modulares](#generación-de-monolitos-modulares)

### Visión general

Para refinar la aplicación se agregan los artefactos necesarios,
teniendo el cuidado de no modificar ni eliminar los artefactos generados
por Adalid (salvo los indicados más adelante, en la sección [Archivos
generados que pueden ser
modificados](#archivos-generados-que-pueden-ser-modificados)), de manera
que posteriormente se puedan incorporar cambios al modelo y regenerar la
aplicación sin perder la refinación.

El generador **jee2** genera una aplicación empresarial (enterprise
application). El nombre de esta aplicación, y el del directorio donde se
genera, es el **alias** del proyecto generado (vea [Método
setAlias](meta-programacion-proyectos#método-setalias)). La aplicación empresarial está integrada
por los siguientes módulos Java EE y librerías Java SE:

- Un módulo EJB que contiene los componentes de negocio de la
  aplicación. El nombre del módulo, y el del directorio donde se genera,
  es el **alias** del proyecto generado con el sufijo **‑ejb**.

- Un módulo Web que contiene los componentes de la interfaz de la
  aplicación. El nombre del módulo, y el del directorio donde se genera,
  es el **alias** del proyecto generado con el sufijo **‑web**.

- Un módulo Web que contiene los componentes de los servicios Web de la
  aplicación. Este módulo es opcional; solo se genera si la aplicación
  tiene servicios Web. El nombre del módulo, y el del directorio donde
  se genera, es el **alias** del proyecto generado con el sufijo
  **‑web‑api**.

- Una librería de clases estándar que contiene componentes compartidos
  por los módulos Java EE. El nombre de la librería, y el del directorio
  donde se genera, es el **alias** del proyecto generado con el sufijo
  **‑lib**.

- Una librería que contiene archivos de configuración y archivos de
  propiedades para la internacionalización de la aplicación. El nombre
  de la librería, y el del directorio donde se genera, es el **alias**
  del proyecto generado con el sufijo **‑resources**.

En cada uno de los módulos y librerías hay subdirectorios específicos
donde, en caso de ser necesario, se pueden crear paquetes y archivos
adicionales sin el riesgo de que sean modificados o eliminados por
Adalid al regenerar la aplicación, tal como se muestra en la siguiente
tabla.

<table style="width:90%;" data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 25%" />
<col style="width: 64%" />
</colgroup>
<thead>
<tr>
<th><strong>Módulo/Librería</strong></th>
<th><strong>Subdirectorio</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><em><strong>alias‑</strong></em>ejb</td>
<td>src\main\java</td>
</tr>
<tr>
<td><em><strong>alias‑</strong></em>web</td>
<td>src\main\java<br />
src\main\webapp\resources\css\custom-made<br />
src\main\webapp\resources\help\custom-made<br />
src\main\webapp\resources\images\custom-made<br />
src\main\webapp\resources\js\custom-made<br />
src\main\webapp\resources\media\custom-made<br />
src\main\webapp\resources\snippets\custom-made<br />
src\main\webapp\templates\custom-made<br />
src\main\webapp\views\custom-made</td>
</tr>
<tr>
<td><em><strong>alias‑</strong></em>web‑api</td>
<td>src\main\java</td>
</tr>
<tr>
<td><em><strong>alias‑</strong></em>lib</td>
<td>src\main\java</td>
</tr>
<tr>
<td><em><strong>alias‑</strong></em>resources</td>
<td>src\main\resources</td>
</tr>
</tbody>
</table>

Junto con la aplicación empresarial, **jee2** genera otra aplicación que
contiene complementos para la aplicación empresarial. El nombre de esta
aplicación, y el del directorio donde se genera, es el **alias** del
proyecto generado con el sufijo **‑add‑ons**. La aplicación está
integrada por:

- Una librería Java SE para generar el directorio de dependencias
  necesarias al utilizar procesos nativos del sistema operativo para
  exportar archivos y generar informes (vea los métodos
  [setExporterShellEnabled](meta-programacion-proyectos#método-setexportershellenabled) y
  [setReporterShellEnabled](meta-programacion-proyectos#método-setreportershellenabled)). El nombre
  de la librería, y el del directorio donde se genera, es el **alias**
  del proyecto generado con el sufijo **‑lib‑dir**.

Además de las aplicaciones, **jee2** genera otros dos directorios:
development y management. El primero contiene scripts y otros archivos
utilizados en la fase de desarrollo; y el segundo, scripts, archivos de
configuración, plantillas y otros archivos utilizados en las fases de
desarrollo, prueba y producción. Tanto en el directorio development como
en el directorio management se pueden crear subdirectorios y archivos
adicionales, teniendo el cuidado de no modificar ni eliminar los
generados; sin embargo, algunos subdirectorios están reservados para
archivos generados. Los subdirectorios reservados son:

- management\backup

- management\dist

- management\logs

- management\resources\bootstrapping

- management\resources\config

- management\resources\database\\\base

- management\resources\database\\\bypass

- management\resources\database\\\catalog-data\base

- management\resources\database\\\data-cleansing\base

- management\resources\database\\\data-generation\base

- management\resources\database\\\data-migration\base

- management\resources\database\\\data-upgrading\base

- management\resources\database\\\data\base

- management\resources\database\\\functions\base

- management\resources\database\\\packages\base

- management\resources\database\\\sequences\base

- management\resources\database\\\tables\base

- management\resources\database\\\tantamount-to-tables\base

- management\resources\database\\\tantamount-to-tables\data-provider

- management\resources\database\\\temporary-tables\base

- management\resources\database\\\triggers\base

- management\resources\database\\\util\base

- management\resources\database\\\views\base

- management\resources\database\\\wrap-up\base

- management\resources\database\\\zyx\base

- management\resources\reporting\jasper\reports\base

- management\resources\reporting\jasper\reports\entity-list

- management\resources\velocity

- management\setup

- management\sql

#### Archivos generados que pueden ser modificados

Existen archivos generados que si pueden ser modificados. Estos archivos
solo se generan si el archivo no existe, de modo que las modificaciones
no se pierden al regenerar la aplicación. La siguiente tabla muestra los
archivos que pueden ser modificados.

| **Subdirectorios** | **Archivos** |
|----|----|
| ***alias‑***web\src\main\webapp\resources\images\base | Imágenes (\*.gif, \*.jpg, \*.png, etc.) |
| ~~***alias‑***web\src\main\webapp\resources\js\base~~ | ~~Google.reCAPTCHA.js~~ |
| development\resources\reporting\jasper\studio\\ | Imágenes (\*.gif, \*.jpg, \*.png, etc.) |
| management\resources\reporting\jasper\reports\\ | Imágenes (\*.gif, \*.jpg, \*.png, etc.) |

Por ejemplo, es común sustituir el archivo index.png del subdirectorio
***alias‑***web\src\main\webapp\\ resources\images\base, que corresponde
a la imagen que aparece en la página **Inicio de Sesión**; ~~y el
archivo Google.reCAPTCHA.js del subdirectorio
***alias‑***web\src\main\webapp\resources\js\base, que contiene la clave
de sitio utilizada por [Google
reCAPTCHA](https://www.google.com/recaptcha/intro/index.html), como se
explica en el capítulo **Uso de Google reCAPTCHA** del documento [Uso de
Servicios en la Nube](#UsoServiciosNube)~~.

También es común modificar las imágenes (\*.gif, \*.jpg, \*.png, etc.)
utilizadas en los informes, las cuales se encuentran en los siguientes
subdirectorios:

- development\resources\reporting\jasper\studio\templates\\*versión*\resources

- management\resources\reporting\jasper\reports\custom-made\resources

- management\resources\reporting\jasper\reports\custom-made\subreports\resources

- management\resources\reporting\jasper\reports\entity-list\resources

- management\resources\reporting\jasper\reports\entity-list\subreports\resources

- management\resources\reporting\jasper\reports\user-defined\resources

- management\resources\reporting\jasper\reports\user-defined\subreports\resources

Además, en caso de ser necesario, es posible evitar que algunos archivos
generados sean regenerados si ya existen, de modo que puedan ser
modificados y las modificaciones no se pierdan al regenerar la
aplicación (a menos que se elimine el archivo antes de regenerar). Para
especificar los archivos que no se deben regenerar si ya existen se
utiliza el método
[addFilePreservationPattern](meta-programacion-proyectos#método-addfilepreservationpattern).

**ADVERTENCIA**: a partir de la versión 4.7 la clave de sitio se puede
establecer mediante el método **setGoogleRecaptchaSiteKey** y, por lo
tanto, el archivo Google.reCAPTCHA.js se regenera si ya existe, a menos
que esto se evite utilizando el método **addFilePreservationPattern**.

**NOTA**: a partir de la versión 4.8 es posible configurar la
sustitución de algunos archivos de imágenes predefinidos sin tener que
reemplazar los archivos generados. Consulte la sección [Agregar archivos
de imágenes para sustituir los
generados](#agregar-archivos-de-imágenes-para-sustituir-los-generados.).

### Implementación de operaciones de negocio mediante funciones de base de datos

#### PostgreSQL

La manera más sencilla, dinámica y eficiente de implementar las
operaciones de negocio es mediante funciones de PostgreSQL, codificadas
utilizando PL/pgSQL. Para cada operación se genera una función stub
(sustituto temporal de código aún no desarrollado) que no hace nada;
esto permite ejecutar la aplicación antes de terminar la codificación de
todas las operaciones de negocio definidas en el modelo. Todas las
funciones stub se generan en el archivo
**create-business-function.sql**, ubicado en el subdirectorio
**source\management\sql\postgresql** del directorio raíz de la
aplicación.

Además de las funciones stub, el archivo también contiene las funciones
de control de las operaciones, las cuales ejecutan, entre otras, a las
funciones stub. Los nombres de las funciones de control tienen la forma
***entidad*\$*operacion***, en donde ***entidad*** corresponde al nombre
SQL de la entidad a la cual pertenece la operación; y ***operacion***
corresponde al nombre SQL de la operación. El nombre de las funciones
stub depende del valor del atributo **overloading** de la operación (vea
[Anotación ProcessOperationClass](meta-programacion-operaciones#anotación-processoperationclass)). Si
el valor de **overloading** es TRUE, el nombre de la función stub será
igual al de la función de control; para diferenciar la firma, la función
stub pierde el parámetro **\_super\$**, que es el primero de los
parámetros de la función de control y corresponde al número de
identificación del rastro de la ejecución de la operación. Si el valor
de **overloading** es FALSE, el nombre de la función stub será el nombre
de la función de control más el sufijo **\$biz**; en este caso, la lista
de parámetros de la función stub y la de la función de control son
iguales.

Continuando con el ejemplo de la entidad Persona, a continuación, se
muestra una de sus funciones stub.

``` java
create or replace function
persona$enviar_felicitacion$biz(_super$ bigint, _persona$ bigint)
returns integer as $$
begin
    return 0;
end;
$$ language plpgsql;
```

Para implementar una operación de negocio mediante una función de
PostgreSQL, se debe sobrescribir la correspondiente función stub. Los
scripts que se utilizan para crear la base de datos (vea el [apéndice
3](#apéndice-3-creación-y-administración-de-la-base-de-datos)) ejecutan
el archivo **create-business-function.sql** antes de ejecutar los
archivos con extensión **sql** que se encuentran en el subdirectorio
**source\management\\ resources\database\postgresql\functions**. Por lo
tanto, para implementar una operación de negocio mediante una función de
PostgreSQL, sin modificar el archivo **create-business-function.sql**
generado, se deben seguir los siguientes pasos:

- Crear un subdirectorio, preferiblemente con el nombre de la entidad a
  la cual pertenece la operación, en el subdirectorio
  **source\management\resources\database\postgresql\\
  functions\custom-made**.

- Crear un archivo con extensión **sql**, preferiblemente con el nombre
  de la operación, en el subdirectorio correspondiente a la entidad,
  creado en el paso anterior.

- Codificar la función en el archivo correspondiente a la operación,
  creado en el paso anterior. Se puede comenzar copiando la función
  stub. Note que se debe utilizar create or replace function para
  sobrescribir la función stub.

##### Establecer la respuesta de operaciones de negocio implementadas con PL/pgSQL

En caso de que ocurra algún error que impida la culminación exitosa de
un proceso de negocio, la función de PostgreSQL que lo implementa debe
producir una excepción mediante la instrucción [RAISE EXCEPTION USING
MESSAGE](https://www.postgresql.org/docs/12/plpgsql-errors-and-messages.html).

Si no se produce una excepción, el usuario recibirá el mensaje
informativo de operación exitosa establecido mediante los métodos
[setDefaultSuccessMessage](meta-programacion-operaciones#método-setdefaultsuccessmessage) o
[setLocalizedSuccessMessage](meta-programacion-operaciones#método-setlocalizedsuccessmessage) de la
meta-operación. Si se desea un dar mensaje diferente, la función debe
actualizar la columna `descripcion_error` de la tabla
`rastro_proceso_temporal`; por ejemplo, en la función `rol$copiar$biz`
se ejecuta:

``` java
v$codigo := 'rol_A_copiado_como_B';
v$format := mensaje_aplicacion$format(v$codigo, null,
    argvarray((row_rol.codigo_rol, codigo_rol_nuevo)));
update rastro_proceso_temporal set
    descripcion_error = coalesce(v$format, '~'||v$codigo);
```

Si, en lugar de un mensaje informativo, se desea un mensaje de
advertencia, la función también debe actualizar la columna
`severidad_mensaje` de la tabla `rastro_proceso_temporal`; por ejemplo,
en la función `rol$modificar_conjunto$biz` se ejecuta:

``` java
update rastro_proceso_temporal set
    severidad_mensaje = _smx.ADVERTENCIA,
    descripcion_error = coalesce(v$format, '~'||v$codigo);
```

En el ejemplo anterior, la función `rol$copiar$biz` obtiene el texto del
mensaje de la tabla de mensajes de la aplicación, utilizando la función
`mensaje_aplicacion$format`. Puede generar mensajes propios de su
aplicación agregando las propiedades correspondientes a los archivos
`BundleMensajes_en__PLUS.properties` y
`BundleMensajes_es__PLUS.properties` que se encuentran en el directorio
`src/main/resources/adalid/jee2/bundles` de su meta-proyecto, para luego
regenerar la aplicación y actualizar la base de datos de la aplicación.

A partir de la versión 4.8, las funciones que construyen una nueva
instancia (procesos de negocio decorados con la anotación
[ConstructionOperationClass](meta-programacion-operaciones#anotación-constructionoperationclass)),
también deben actualizar la columna `id_recurso_obtenido` de la tabla
`rastro_proceso_temporal`, para mostrar la instancia construida abriendo
la página de consulta o registro de esa clase de entidad (vea el
elemento `onsuccess` de la anotación). El valor de `id_recurso_obtenido`
sería el ID de la nueva instancia; por ejemplo, en la función
`rol$copiar$biz` se ejecuta:

``` java
update rastro_proceso_temporal set 
    id_recurso_obtenido = id_rol_nuevo,
    descripcion_error = coalesce(v$format, '~'||v$codigo);
```

#### Oracle

La manera más sencilla, dinámica y eficiente de implementar las
operaciones de negocio es mediante funciones de Oracle, codificadas
utilizando PL/SQL. Para cada operación se genera una función stub
(sustituto temporal de código aún no desarrollado) que no hace nada;
esto permite ejecutar la aplicación antes de terminar la codificación de
todas las operaciones de negocio definidas en el modelo. Todas las
funciones stub se generan en el archivo
**create-business-function.sql**, ubicado en el subdirectorio
**source\management\sql\oracle** del directorio raíz de la aplicación.

Además de las funciones stub, el archivo también contiene las funciones
de control de las operaciones, las cuales ejecutan, entre otras, a las
funciones stub. Los nombres de las funciones de control tienen la forma
***entidad*\$*operacion***, en donde ***entidad*** corresponde al nombre
SQL de la entidad a la cual pertenece la operación; y ***operacion***
corresponde al nombre SQL de la operación. El nombre de la función stub
es el nombre de la función de control más el sufijo **\$biz**; la lista
de parámetros de la función stub y la de la función de control son
iguales.

Para implementar una operación de negocio mediante una función de
Oracle, se debe sobrescribir la correspondiente función stub. Los
scripts que se utilizan para crear la base de datos (vea el [apéndice
3](#apéndice-3-creación-y-administración-de-la-base-de-datos)) ejecutan
el archivo **create-business-function.sql** antes de ejecutar los
archivos con extensión **sql** que se encuentran en el subdirectorio
**source\management\\ resources\database\oracle\functions**. Por lo
tanto, para implementar una operación de negocio mediante una función de
Oracle, sin modificar el archivo **create-business-function.sql**
generado, se deben seguir los siguientes pasos:

- Crear un subdirectorio, preferiblemente con el nombre de la entidad a
  la cual pertenece la operación, en el subdirectorio
  **source\management\resources\database\oracle\\
  functions\custom-made**.

- Crear un archivo con extensión **sql**, preferiblemente con el nombre
  de la operación, en el subdirectorio correspondiente a la entidad,
  creado en el paso anterior.

- Codificar la función en el archivo correspondiente a la operación,
  creado en el paso anterior. Se puede comenzar copiando la función
  stub. Note que se debe utilizar create or replace function para
  sobrescribir la función stub.

##### Establecer la respuesta de operaciones de negocio implementadas con PL/SQL

En caso de que ocurra algún error que impida la culminación exitosa de
un proceso de negocio, la función de Oracle que lo implementa debe
producir una excepción mediante el procedimiento
[RAISE_APPLICATION_ERROR](https://docs.oracle.com/en/database/oracle/oracle-database/18/lnpls/plsql-error-handling.html#GUID-66346B68-7A18-438C-951B-A60F970D98B8).

Si no se produce una excepción, el usuario recibirá el mensaje
informativo de operación exitosa establecido mediante los métodos
[setDefaultSuccessMessage](meta-programacion-operaciones#método-setdefaultsuccessmessage) o
[setLocalizedSuccessMessage](meta-programacion-operaciones#método-setlocalizedsuccessmessage) de la
meta-operación. Si se desea un dar mensaje diferente, la función debe
ejecutar la función `rastro_proceso_temporal$modify`; por ejemplo, en la
función `rol$copiar$biz` se ejecuta:

``` java
v$codigo := 'rol_A_copiado_como_B';
v$format := mensaje_aplicacion$format(v$codigo, null,
    argvarray(row_rol.codigo_rol, codigo_rol_nuevo));
return rastro_proceso_temporal$modify(v$cef.EJECUTADO_SIN_ERRORES,
    null, null, coalesce(v$format, '~'||v$codigo));
```

Si, en lugar de un mensaje informativo, se desea un mensaje de
advertencia, se utiliza el segundo parámetro de la función
`rastro_proceso_temporal$modify`; por ejemplo, en la función
`rol$modificar_conjunto$biz` se ejecuta:

``` java
return rastro_proceso_temporal$modify(v$cef.EJECUTADO_SIN_ERRORES,
    v$smx.ADVERTENCIA, null, coalesce(v$format, '~'||v$codigo));
```

En el ejemplo anterior, la función `rol$copiar$biz` obtiene el texto del
mensaje de la tabla de mensajes de la aplicación, utilizando la función
`mensaje_aplicacion$format`. Puede generar mensajes propios de su
aplicación agregando las propiedades correspondientes a los archivos
`BundleMensajes_en__PLUS.properties` y
`BundleMensajes_es__PLUS.properties` que se encuentran en el directorio
`src/main/resources/adalid/jee2/bundles` de su meta-proyecto, para luego
regenerar la aplicación y actualizar la base de datos de la aplicación.

A partir de la versión 4.8, las funciones que construyen una nueva
instancia (procesos de negocio decorados con la anotación
[ConstructionOperationClass](meta-programacion-operaciones#anotación-constructionoperationclass)),
también deben actualizar la columna `id_recurso_obtenido` de la tabla
`rastro_proceso_temporal`, para mostrar la instancia construida abriendo
la página de consulta o registro de esa clase de entidad (vea el
elemento `onsuccess` de la anotación). La función debe ejecutar
`rastro_proceso_temporal$change` en lugar de
`rastro_proceso_temporal$modify`. El ID de la nueva instancia sería el
argumento del tercer parámetro; por ejemplo, en la función
`rol$copiar$biz` se ejecuta:

``` java
return rastro_proceso_temporal$change(v$cef.EJECUTADO_SIN_ERRORES,
    null, id_rol_nuevo, null, coalesce(v$format, '~'||v$codigo));
```

##### Creación de paquetes

Se pueden agregar paquetes a la base de datos y utilizarlos en las
funciones que implementan las operaciones de negocio. Una manera de
hacerlo es incluir los correspondientes scripts en archivos con
extensión **sql** en el subdirectorio
**source\management\resources\database\oracle\\ functions\custom-made**.
Alternativamente, se pueden agregar subdirectorios en el subdirectorio
**source\management\resources\database\oracle\packages\custom-made**.
Cada subdirectorio debe incluir un solo archivo, llamado
**package.sql**, y un solo subdirectorio, llamado **package_body**. El
archivo **package.sql** debe contener la declaración de todas las
funciones y procedimientos del paquete, en la sintaxis propia de la
instrucción `create package`, pero sin incluir `create package`. La
instrucción `create package` será generada utilizando el nombre del
subdirectorio que contiene el archivo **package.sql** como nombre del
paquete. El subdirectorio **package_body** debe incluir archivos **sql**
(opcionalmente distribuidos en otros subdirectorios) que contengan la
definición de las funciones y procedimientos del paquete, en la sintaxis
propia de la instrucción `create package body`, pero sin incluir
`create package body`. La instrucción `create package body` será
generada utilizando el nombre del subdirectorio que contiene el archivo
**package.sql** como nombre del paquete.

### Implementación de operaciones de negocio mediante métodos de clases EJB

Mediante métodos de clases EJB se pueden implementar las operaciones de
negocio con independencia del gestor de base de datos. Para cada entidad
que tiene operaciones de negocio definidas en el modelo se genera una
clase EJB en el paquete ***root*.ejb.business.process.logic** del módulo
EJB de la aplicación, donde ***root*** corresponde al paquete raíz del
proyecto generado. En esa clase se genera un método para cada operación
de negocio de la entidad, el cual ejecuta la función stub de PostgreSQL;
esto permite ejecutar la aplicación antes de terminar la codificación de
todas las operaciones de negocio definidas en el modelo.

Los nombres de estas clases EJB tienen la forma
***Entidad*BusinessProcessLogicBean**, donde ***Entidad*** corresponde
al nombre de la entidad. Los nombres de los métodos son iguales al de
sus correspondientes operaciones.

Para implementar las operaciones de negocio de una entidad mediante
métodos de una clase EJB, sin modificar la clase
***Entidad*BusinessProcessLogicBean** generada, se deben seguir los
siguientes pasos:

- Crear el paquete ***root*.ejb.business.process.logic.impl** en el
  subdirectorio **src\main\java** del módulo EJB de la aplicación.

- Crear una clase EJB con el nombre
  ***Entidad*BusinessProcessLogicImpl**, donde ***Entidad*** corresponde
  al nombre de la entidad cuyas operaciones se desea implementar, en el
  paquete creado en el paso anterior. La clase debe ser un bean de
  sesión sin estado y, por lo tanto, debe decorarse con la anotación
  **@Stateless**; la clase debe implementar la interfaz
  ***root*.ejb.business.process.logic.*Entidad*BusinessProcessLogicLocal**.
  Alternativamente, se puede generar la clase
  ***Entidad*BusinessProcessLogicImpl**. La clase
  ***Entidad*BusinessProcessLogicImpl** generada es una plantilla de
  implementación de componentes de lógica de procesos de negocio; su
  generación se puede controlar utilizando el elemento **bpi** de la
  anotación [EntityCodeGen](meta-programacion-entidades-parte-1#anotación-entitycodegen) de la meta-entidad
  y el [atributo
  extraordinario](meta-programacion-proyectos#atributos-extraordinarios-predefinidos-para-los-proyectos-maestros)
  DISABLE_BPL_IMPL_GENERATION al proyecto maestro. **Las plantillas que
  ya existen no son regeneradas**.

- Codificar los métodos correspondientes a las operaciones de negocio en
  la clase correspondiente a la entidad, creada o generada en el paso
  anterior.

##### Establecer la respuesta de operaciones de negocio implementadas con métodos de clases EJB

En caso de que ocurra algún error que impida la culminación exitosa de
un proceso de negocio, el método que lo implementa debe producir una
excepción. El usuario recibirá el mensaje utilizado para producir la
excepción.

Si no se produce una excepción, el usuario recibirá el mensaje
informativo de operación exitosa establecido mediante los métodos
[setDefaultSuccessMessage](meta-programacion-operaciones#método-setdefaultsuccessmessage) o
[setLocalizedSuccessMessage](meta-programacion-operaciones#método-setlocalizedsuccessmessage) de la
meta-operación. Si se desea dar un mensaje diferente, el método debe
ejecutar el método `setMensaje` del objeto `message` que recibe como
primer parámetro; por ejemplo, en el método `eliminarArchivoServidorWeb`
de la clase `ArchivoAdjuntoBusinessProcessLogicBase` se ejecuta:

``` java
message.setMensaje(
    fairMessage("archivo_si_eliminado", instance.getArchivoCliente())
);
```

En ese mismo método, para dar un mensaje de advertencia en lugar de uno
informativo, se ejecuta:

``` java
message.setMensaje(
    fairWarning("archivo_no_existe", instance.getArchivoCliente())
);
```

En ese mismo método, para dar un mensaje de error, se ejecuta:

``` java
message.setMensaje(
    foulMessage("archivo_no_eliminado", instance.getArchivoCliente())
);
```

Los métodos `fairMessage`, `fairWarning` y `foulMessage` son heredados
de la clase `AbstractBusinessProcessBean`.

A partir de la versión 4.8, los métodos que construyen una nueva
instancia (procesos de negocio decorados con la anotación
[ConstructionOperationClass](meta-programacion-operaciones#anotación-constructionoperationclass)),
también deben ejecutar el método `setIdRecursoObtenido` del objeto
`message` que reciben como primer parámetro, para mostrar la instancia
construida abriendo la página de consulta o registro de esa clase de
entidad (vea el elemento `onsuccess` de la anotación). El valor
establecido con `setIdRecursoObtenido` sería el ID de la nueva
instancia.

### Implementación de operaciones de importación de archivos CSV

La generación de código para la importación de archivos CSV solo aplica
a entidades persistentes que no sean enumeraciones. Para generar la
operación de importación de archivos CSV de una entidad, se deben seguir
los siguientes pasos:

#### *En el meta-proyecto*

Agregar a la entidad la operación de importación `ImportarArchivoCSV`
que se encuentra en el paquete
`meta.entidad.comun.operacion.importacion`; por ejemplo:

``` java
protected ImportarArchivoCSV importarCsv;
```

Opcionalmente, configurar la operación de importación utilizando los
*fluent setters* del campo `settings` de la clase `ImportarArchivoCSV`
en el método `settleOperations` de la entidad:

- `setLocale(Locale locale)`, para especificar la configuración regional
  que debe utilizar el método `parse`. Su valor predeterminado es el
  `Locale` predeterminado del proyecto.

- `setDatePattern(String pattern)`, para especificar el formato de fecha
  que debe utilizar el método `parse`. Su valor predeterminado es
  `yyyy-MM-dd`

- `setTimePattern(String pattern)`, para especificar el formato de hora
  que debe utilizar el método `parse`. Su valor predeterminado es
  `HH:mm`

- `setTimestampPattern(String pattern)`, para especificar el formato de
  fecha y hora que debe utilizar el método `parse`. Su valor
  predeterminado es `dd/MM/yyyy HH:mm`

- `setAmPm(String am, String pm)`, para especificar los marcadores de AM
  y PM que debe utilizar el método `parse`. Sus valores predeterminados
  son `AM` y `PM`, respectivamente.

- `setLenient(boolean lenient)`, para especificar si se debe utilizar, o
  no, la validación flexible de fechas y horas en el método `parse`. Su
  valor predeterminado es `false`

- `setSeparator(char separator)`, para especificar el carácter utilizado
  para separar los campos en el archivo CSV. Su valor predeterminado es
  una coma.

- `setQuoteChar(char quoteChar)`, para especificar el carácter utilizado
  para encerrar los valores de los campos en el archivo CSV. Su valor
  predeterminado es una comilla doble.

- `setSkipFirstLine(boolean skip)`, para especificar si se debe omitir
  la primera línea del archivo CSV porque contiene los nombres de los
  campos del resto de las líneas. Su valor predeterminado es `false`

Por ejemplo:

``` java
protected void settleOperations() {
    super.settleOperations();
    importarCsv.settings
        .setLocale(SPANISH)
        .setDatePattern("dd-MM-yyyy")
        .setTimePattern("hh:mm a")
        .setTimestampPattern("dd-MM-yyyy hh:mm a")
        .setAmPm("A.M.", "P.M.")
        .setLenient(true);
}
```

La clase `ImportarArchivoCSV` tiene métodos públicos que permiten marcar
grupos de parámetros como campos ocultos, y así forzar el uso de sus
valores predeterminados. Estos métodos son:

- `hideFieldOptionParameters()`: oculta los parámetros correspondientes
  a la configuración regional; los patrones de fecha, de hora y de fecha
  y hora; los marcadores de AM y PM; y la validación flexible.

- `hideFileOptionParameters()`: oculta los parámetros correspondientes
  al conjunto de caracteres, el separador, las comillas y la omisión de
  la primera línea del archivo.

- `hideLineActionParameters()`: oculta los parámetros correspondientes a
  las acciones de actualizar y agregar filas a la base de datos.

- `hideLineOptionParameters()`: oculta los parámetros correspondientes a
  la cantidad de líneas esperadas y a la de líneas agrupadas para
  confirmar en lote.

Incluir las siguientes entidades del paquete
`meta.entidad.comun.operacion.importacion` en alguno de los módulos del
proyecto Maestro:

`meta.entidad.comun.operacion.importacion.ArchivoImportado`

`meta.entidad.comun.operacion.importacion.LineaArchivoImportado`

También se debe incluir una extensión de la entidad
`TipoArchivoImportado` del paquete
`meta.entidad.comun.operacion.importacion` en alguno de los módulos del
proyecto Maestro; en esa extensión se debe agregar la instancia
correspondiente a cada entidad con importación; por ejemplo, para
importar archivos CSV de las entidades `Cliente`, `PersonaFisica` y
`PersonaJurídica`:

``` java
package showcase.meta.entidad.configuracion.fija;
public class TipoArchivoImportado
extends meta.entidad.comun.operacion.importacion.TipoArchivoImportado {
    public TipoArchivoImportado(Artifact da, Field df) {
        super(da, df);
    }
    public Instance CLIENTE, PERSONA_FISICA, PERSONA_JURIDICA;
}
```

A partir de la versión 7.0, las aplicaciones generadas con la plataforma
**jee2** pueden incluir el módulo
`meta.proyecto.comun.EntidadesImportacion` en el proyecto maestro; ese
módulo contiene todas las entidades del paquete
`meta.entidad.comun.operacion.importacion`; pero aun agregando ese
módulo al proyecto maestro, sigue siendo necesario incluir la extensión
de la entidad `TipoArchivoImportado` en alguno de los módulos del
proyecto maestro.

La opción más recomendable es sustituir el módulo de auditoría en el
proyecto maestro con una extensión del módulo
`meta.proyecto.comun.AuditoriaImportacion` en la que se incluya la
extensión de la entidad `TipoArchivoImportado`; por ejemplo:

package showcase.meta.modulo;

import showcase.meta.entidad.configuracion.fija.TipoArchivoImportado;

public class Auditoria extends meta.proyecto.comun.AuditoriaImportacion
{

protected TipoArchivoImportado TipoArchivoImportadoExtendido;

}

En el proyecto maestro se sustituye el módulo común de auditoria por la
extensión anterior:

``` java
@ProjectModule(menu = Kleenean.TRUE, role = Kleenean.TRUE, roleTypes = {RoleType.PROCESSOR, RoleType.READER})
protected showcase.meta.modulo.Auditoria modx10;
```

#### *En el proyecto generado*

Revisar y, en caso de que sea necesario, realizar ajustes a la plantilla
de implementación de componentes de importación de archivos CSV;
generada. La plantilla es una clase llamada ***EntidadOperacion*Impl**,
donde ***Entidad*** y ***Operacion*** corresponden al nombre de la
entidad y de la operación, respectivamente, que se genera en el paquete
***root*.ejb.csv.importer.impl** en el subdirectorio **src\main\java**
del módulo EJB de la aplicación.

La clase ***EntidadOperacion*Impl** extiende la clase
***Entidad*CsvImporterBase** e implementa la interfaz
***Entidad*CsvImporterLocal**. La clase ***EntidadOperacion*Impl**
contiene la clase interna **Linea*Entidad***. La clase
**Linea*Entidad*** representa una línea del archivo CSV; sus métodos se
encargan del análisis sintáctico (*parsing*) de los campos de la línea,
validar su contenido y obtener valores de campos que no están presentes
en el archivo.

Los ajustes más frecuentes a la clase ***EntidadOperacion*Impl** son:

- Agregar los `addPointer` faltantes en el método
  `newFileImporterContext`; debe haber un `addPointer` para cada campo
  del archivo, aunque su valor no sea necesario y no se obtenga en el
  método `parsear`. El método `addPointer` tiene 2 parámetros:
  `fieldName` y `pointer`. El primero de ellos, `fieldName`, es un
  nombre arbitrario de campo, que se usa luego en el método `parse`;
  debe ser único en todo el contexto, es decir, no se debe ejecutar más
  de un `addPointer` con el mismo `fieldName`. Los métodos `parse`
  ejecutados en el método `parsear` reciben un `fieldName` como segundo
  parámetro; el valor del campo se obtiene solo si ese parámetro es
  igual al `fieldName` de un `addPointer`; de lo contrario, su valor
  será `null`, pero no dará error, aunque sea requerido; por lo tanto,
  no es necesario eliminar asignaciones del método `parsear`, basta con
  no usar el `fieldName` de su método `parse` en un `addPointer`. El
  segundo parámetro, `pointer`, es uno de los nombres arbitrarios
  utilizados como `fieldName` en un `addPointer`; por lo general,
  `pointer` tiene el mismo valor que `fieldName`; pero, en los casos en
  los que se quiera dar un mismo valor a varias columnas de la tabla en
  la base de datos, puede ser el `fieldName` de otro `addPointer` cuyo
  pointer sea igual a su `fieldName`.

- <u>Reordenar los `addPointer` para que queden exactamente en el orden
  de las columnas en el archivo</u>.

- Codificar métodos para obtener el valor de propiedades que hacen
  referencia a entidades, o hacer *override* de los métodos generados
  con este propósito. Los métodos generados tienen un solo parámetro.
  Para entidades que representan una enumeración, el parámetro es un
  `Integer` que corresponde a la propiedad número de la entidad. Para
  las demás entidades, el parámetro puede ser un `String` o un `Long`,
  que corresponde a la propiedad código o a la propiedad ID de la
  entidad, respectivamente. El siguiente ejemplo muestra el código
  generado para obtener las instancias de `FormaPago` y `Banco`, y luego
  las instrucciones del método `parsear()` que las utilizan.

``` java
protected Formapago formaPago(Integer pdq) {
    return pdq == null ? null : formaPagoFacade.find(pdq);
}

protected Banco banco(String pdq) {
    return pdq == null ? null : bancoFacade.findByCodigo(pdq);
}

formaPago = formaPago(parse(this, "formaPago",
    CsvImporterDataType.INTEGER, false,
    missing("<cliente.forma_pago>")));

banco = banco (parse(this, "banco",
    CsvImporterDataType.STRING, false, 30,
    missing("<cliente.banco>")));
```

- Codificar métodos para transformar el valor de propiedades de un tipo
  primitivo o elemental
  (`Boolean, Character, String, BigDecimal, BigInteger, Byte, Double, Float, Integer, Long, Short, Date, Time`
  o `Timestamp`), cuando el valor obtenido por el método `parse` no sea
  el esperado por la aplicación.

- Cuando la entidad tiene clave de negocio con valor predeterminado
  incondicional; se debe usar el método `rematar()` de la clase
  **Linea*Entidad*** para darle valor. Por ejemplo:

``` java
private void rematar() {
    codigo = letraNacionalidad + "-" + numeroCedula;
}
```

- Cuando la entidad no tiene clave de negocio y se quiere actualizar
  instancias ya existentes, se debe usar el método
  `getRowSearchCriteria()` de la clase **Linea*Entidad*** para obtener
  la cláusula WHERE que utiliza el método `getRow()`. El método
  `getRow()` obtiene la instancia ya existente de la entidad que
  corresponde a la línea. Por ejemplo:

``` java
@Override
protected String getRowSearchCriteria() {
    if (archivo.getActualizarFilas()) {
        return usuario == null || rol == null ? null
            : "usuario=" + usuario.getId() + " AND "
            + "rol=" + rol.getId();
    }
    return null;
}
```

**ADVERTENCIA**: A partir de la versión 7.0, cambia la nomenclatura de
las clases de importación de archivos CSV que se generan en el paquete
***root*.ejb.csv.importer.impl** del subdirectorio **src\main\java** del
módulo EJB de la aplicación, donde ***root*** corresponde al nombre del
paquete raíz del proyecto. Anteriormente se generaba una sola clase por
entidad, con el nombre ***Entidad*CsvImporterImpl**, donde ***Entidad***
corresponde al nombre de la entidad. A partir de esta versión, se genera
una clase por cada operación de importación de la entidad; y las clases
se llaman ***EntidadOperacion*Impl**, donde ***Operacion*** corresponde
al nombre de la operación. Las clases generadas por las versiones
anteriores, ***Entidad*CsvImporterImpl**, tendrán errores de
compilación, y deberán ser eliminadas después de copiar el código
personalizado que se les haya agregado, si hubiere, a las nuevas clases
***EntidadOperacion*Impl**. Además, los métodos `dateParser()`,
`timeParser()`, `timestampParser()` y `numberParser()`han sido marcados
como obsoletos (Deprecated) y ya no deben utilizarse. En su lugar, se
debe configurar la operación de importación en el meta-proyecto,
utilizando los *fluent setters* del campo `settings` de la clase
`ImportarArchivoCSV` en el método `settleOperations` de la entidad. Por
ahora estos métodos no se eliminan, para mantener la compatibilidad con
versiones anteriores; pero podrían eliminarse en una futura versión.

**Las clases *EntidadOperacion*Impl que ya existen no son regeneradas**.
Por lo tanto, los ajustes realizados no se pierden al regenerar la
aplicación; se puede forzar la regeneración de una de estas clases
eliminando su archivo antes de regenerar la aplicación.

### Implementación de operaciones de importación de archivos JSON

La generación de código para la importación de archivos JSON solo aplica
a entidades persistentes que no sean enumeraciones. Para generar la
operación de importación de archivos JSON de una entidad, se deben
seguir los siguientes pasos:

#### *En el meta-proyecto*

Agregar a la entidad la operación de importación `ImportarArchivoJSON`
que se encuentra en el paquete
`meta.entidad.comun.operacion.importacion`; por ejemplo:

``` java
protected ImportarArchivoJSON importarJson;
```

Opcionalmente, configurar la operación de importación utilizando los
*fluent setters* del campo `settings` de la clase `ImportarArchivoJSON`
en el método `settleOperations` de la entidad:

- `setLocale(Locale locale)`, para especificar la configuración regional
  que debe utilizar el método `parse`. Su valor predeterminado es el
  `Locale` predeterminado del proyecto.

- `setDatePattern(String pattern)`, para especificar el formato de fecha
  que debe utilizar el método `parse`. Su valor predeterminado es
  `yyyy-MM-dd`

- `setTimePattern(String pattern)`, para especificar el formato de hora
  que debe utilizar el método `parse`. Su valor predeterminado es
  `HH:mm`

- `setTimestampPattern(String pattern)`, para especificar el formato de
  fecha y hora que debe utilizar el método `parse`. Su valor
  predeterminado es `dd/MM/yyyy HH:mm`

- `setAmPm(String am, String pm)`, para especificar los marcadores de AM
  y PM que debe utilizar el método `parse`. Sus valores predeterminados
  son `AM` y `PM`, respectivamente.

- `setLenient(boolean lenient)`, para especificar si se debe utilizar, o
  no, la validación flexible de fechas y horas en el método `parse`. Su
  valor predeterminado es `false`

- `setGeoJson(boolean geoJson)`, para especificar que el formato de los
  archivos a importar es GeoJSON (RFC 7946). Su valor predeterminado es
  `false`

- `setPrimaryNodePointer(String pointer)`, para especificar el JSON
  Pointer (RFC 6901) donde comienza el nodo primario del archivo. Para
  los archivos GeoJSON, su valor predeterminado es `/features`. Para los
  archivos con formato estándar no hay un valor predeterminado. Para más
  información sobre el nodo primario, consulte la sección [Archivos JSON
  con headers y footers](#archivos-json-con-headers-y-footers).

- `setStopperNodePointer(String pointer)`, para especificar el JSON
  Pointer (RFC 6901) donde finalizan los footers del archivo. No tiene
  valor predeterminado. Para más información sobre el nodo primario,
  consulte la sección [Archivos JSON con headers y
  footers](#archivos-json-con-headers-y-footers).

Por ejemplo:

``` java
protected void settleOperations() {
    super.settleOperations();
    importarJson.settings
        .setGeoJson(false)
        .setPrimaryNodePointer("/estaciones")
        .setStopperNodePointer("/contadores")
        .setLocale(SPANISH)
        .setDatePattern("dd-MM-yyyy")
        .setTimePattern("hh:mm a")
        .setTimestampPattern("dd-MM-yyyy hh:mm a")
        .setAmPm("A.M.", "P.M.")
        .setLenient(true);
}
```

La clase `ImportarArchivoJSON` tiene métodos públicos que permiten
marcar grupos de parámetros como campos ocultos, y así forzar el uso de
sus valores predeterminados. Estos métodos son:

- `hideFieldOptionParameters()`: oculta los parámetros correspondientes
  a la configuración regional; los patrones de fecha, de hora y de fecha
  y hora; los marcadores de AM y PM; y la validación flexible.

- `hideFileOptionParameters()`: oculta el parámetro correspondiente al
  conjunto de caracteres del archivo.

- `hideLineActionParameters()`: oculta los parámetros correspondientes a
  las acciones de actualizar y agregar filas a la base de datos.

- `hideLineOptionParameters()`: oculta los parámetros correspondientes a
  la cantidad de líneas esperadas y a la de líneas agrupadas para
  confirmar en lote.

Opcionalmente, especificar los elementos **defaultJsonPointer** y
**defaultJsonPointerType** en la anotación
[PropertyField](meta-programacion-entidades-parte-2#anotación-propertyfield) las propiedades de la entidad.
Por ejemplo:

``` java
@BusinessKey
@PropertyField(defaultJsonPointer = "/metadatos/codigo")
public StringProperty codigo;

@NameProperty
@PropertyField(defaultJsonPointer = "/metadatos/nombre")
public StringProperty nombre;

@PropertyField(defaultJsonPointer = "/estados/actualizado/min_value", defaultJsonPointerType = JsonPointerType.HEADER)
public IntegerProperty minActualizado;

@PropertyField(defaultJsonPointer = "/estados/actualizado/max_value", defaultJsonPointerType = JsonPointerType.HEADER)
public IntegerProperty maxActualizado;
```

Incluir las siguientes entidades del paquete
`meta.entidad.comun.operacion.importacion` en alguno de los módulos del
proyecto Maestro:

`meta.entidad.comun.operacion.importacion.ArchivoImportado`

`meta.entidad.comun.operacion.importacion.LineaArchivoImportado`

También se debe incluir una extensión de la entidad
`TipoArchivoImportado` del paquete
`meta.entidad.comun.operacion.importacion` en alguno de los módulos del
proyecto Maestro; en esa extensión se debe agregar la instancia
correspondiente a cada entidad con importación; por ejemplo, para
importar archivos JSON de las entidades `Cliente`, `PersonaFisica` y
`PersonaJurídica`:

``` java
public class TipoArchivoImportado
extends meta.entidad.comun.operacion.importacion.TipoArchivoImportado {
    public TipoArchivoImportado(Artifact da, Field df) {
        super(da, df);
    }
    public Instance CLIENTE, PERSONA_FISICA, PERSONA_JURIDICA;
}
```

A partir de la versión 7.0, las aplicaciones generadas con la plataforma
**jee2** pueden incluir el módulo
`meta.proyecto.comun.EntidadesImportacion` en el proyecto maestro; ese
módulo contiene todas las entidades del paquete
`meta.entidad.comun.operacion.importacion`; pero aun agregando ese
módulo al proyecto maestro, sigue siendo necesario incluir la extensión
de la entidad `TipoArchivoImportado` en alguno de los módulos del
proyecto maestro.

La opción más recomendable es sustituir el módulo de auditoría en el
proyecto maestro con una extensión del módulo
`meta.proyecto.comun.AuditoriaImportacion` en la que se incluya la
extensión de la entidad `TipoArchivoImportado`; por ejemplo:

package showcase.meta.modulo;

import showcase.meta.entidad.configuracion.fija.TipoArchivoImportado;

public class Auditoria extends meta.proyecto.comun.AuditoriaImportacion
{

protected TipoArchivoImportado TipoArchivoImportadoExtendido;

}

En el proyecto maestro se sustituye el módulo común de auditoria por la
extensión anterior:

``` java
@ProjectModule(menu = Kleenean.TRUE, role = Kleenean.TRUE, roleTypes = {RoleType.PROCESSOR, RoleType.READER})
protected showcase.meta.modulo.Auditoria modx10;
```

#### *En el proyecto generado*

Revisar y, en caso de que sea necesario, realizar ajustes a la plantilla
de implementación de componentes de importación de archivos JSON;
generada. La plantilla es una clase llamada ***EntidadOperacion*Impl**,
donde ***Entidad*** y ***Operacion*** corresponden al nombre de la
entidad y de la operación, respectivamente, que se genera en el paquete
***root*.ejb.json.importer.impl** en el subdirectorio **src\main\java**
del módulo EJB de la aplicación.

La clase ***EntidadOperacion*Impl** extiende la clase
***Entidad*JsonImporterBase** e implementa la interfaz
***Entidad*JsonImporterLocal**. La clase ***EntidadOperacion*Impl**
contiene la clase interna **Linea*Entidad***. La clase
**Linea*Entidad*** representa un objeto del archivo JSON; sus métodos se
encargan del análisis sintáctico (*parsing*) de los campos de la línea,
validar su contenido y obtener valores de campos que no están presentes
en el archivo.

Los ajustes más frecuentes a la clase ***EntidadOperacion*Impl** son:

- Agregar los `addPointer` faltantes en el método
  `newFileImporterContext`; debe haber un `addPointer` para cada campo
  del archivo cuyo valor se deba obtener en el método `parsear`. El
  método `addPointer` tiene 2 parámetros: `fieldName` y `pointer`. El
  primero de ellos, `fieldName`, es un nombre arbitrario de campo, que
  se usa luego en el método `parse`; debe ser único en todo el contexto,
  es decir, no se debe ejecutar más de un `addPointer` con el mismo
  `fieldName`. Los métodos `parse` ejecutados en el método `parsear`
  reciben un `fieldName` como segundo parámetro; el valor del campo se
  obtiene solo si ese parámetro es igual al `fieldName` de un
  `addPointer`; de lo contrario, su valor será `null`, pero no dará
  error, aunque sea requerido; por lo tanto, no es necesario eliminar
  asignaciones del método `parsear`, basta con eliminar los `addPointer`
  de los campos que no sean necesarios. El segundo parámetro, `pointer`,
  es el JSON Pointer (RFC 6901) correspondiente a un campo del archivo;
  revise y cambie los pointers de ser necesario; en los casos en los que
  se quiera dar un mismo valor a varias columnas de la tabla en la base
  de datos, puede ser el `pointer` de otro `addPointer`. Dado que JSON
  utiliza rutas explícitas (JSON Pointers), el orden en el que se
  declaran los métodos `addPointer` es completamente irrelevante.

- Codificar métodos para obtener el valor de propiedades que hacen
  referencia a entidades, o hacer *override* de los métodos generados
  con este propósito. Los métodos generados tienen un solo parámetro.
  Para entidades que representan una enumeración, el parámetro es un
  `Integer` que corresponde a la propiedad número de la entidad. Para
  las demás entidades, el parámetro puede ser un `String` o un `Long`,
  que corresponde a la propiedad código o a la propiedad ID de la
  entidad, respectivamente. El siguiente ejemplo muestra el código
  generado para obtener las instancias de `FormaPago` y `Banco`, y luego
  las instrucciones del método `parsear()` que las utilizan.

``` java
protected Formapago formaPago(Integer pdq) {
    return pdq == null ? null : formaPagoFacade.find(pdq);
}

protected Banco banco(String pdq) {
    return pdq == null ? null : bancoFacade.findByCodigo(pdq);
}

formaPago = formaPago(parse(this, "formaPago",
    JsonImporterDataType.INTEGER, false,
    missing("<cliente.forma_pago>")));

banco = banco (parse(this, "banco",
    JsonImporterDataType.STRING, false, 30,
    missing("<cliente.banco>")));
```

- Codificar métodos para transformar el valor de propiedades de un tipo
  primitivo o elemental
  (`Boolean, Character, String, BigDecimal, BigInteger, Byte, Double, Float, Integer, Long, Short, Date, Time`
  o `Timestamp`), cuando el valor obtenido por el método `parse` no sea
  el esperado por la aplicación.

- Cuando la entidad tiene clave de negocio con valor predeterminado
  incondicional; se debe usar el método `rematar()` de la clase
  **Linea*Entidad*** para darle valor. Por ejemplo:

``` java
private void rematar() {
    codigo = letraNacionalidad + "-" + numeroCedula;
}
```

- Cuando la entidad no tiene clave de negocio y se quiere actualizar
  instancias ya existentes, se debe usar el método
  `getRowSearchCriteria()` de la clase **Linea*Entidad*** para obtener
  la cláusula WHERE que utiliza el método `getRow()`. El método
  `getRow()` obtiene la instancia ya existente de la entidad que
  corresponde a la línea. Por ejemplo:

``` java
@Override
protected String getRowSearchCriteria() {
    if (archivo.getActualizarFilas()) {
        return usuario == null || rol == null ? null
            : "usuario=" + usuario.getId() + " AND "
            + "rol=" + rol.getId();
    }
    return null;
}
```

**Las clases *EntidadOperacion*Impl que ya existen no son regeneradas**.
Por lo tanto, los ajustes realizados no se pierden al regenerar la
aplicación; se puede forzar la regeneración de una de estas clases
eliminando su archivo antes de regenerar la aplicación.

#### Importación de archivos GeoJSON

Un archivo JSON estándar (JavaScript Object Notation) es un formato de
texto genérico diseñado para almacenar e intercambiar datos
estructurados. Un archivo GeoJSON es un archivo JSON, pero estructurado
bajo un estándar estricto diseñado *específicamente* para representar
datos geográficos espaciales. Por lo tanto, todo archivo GeoJSON es un
archivo JSON válido, pero no todo archivo JSON es un GeoJSON.

Además de los pasos necesarios para la importación de archivos JSON
descritos en la sección anterior, para generar la de archivos GeoJSON,
en el meta-proyecto también se deben seguir los siguientes pasos:

- Definir las propiedades que representan las coordenadas geográficas de
  la entidad; por ejemplo:

``` java
@ColumnField(nullable = Kleenean.FALSE)
public LongitudeProperty longitud;

@ColumnField(nullable = Kleenean.FALSE)
public LatitudeProperty latitud;

@ColumnField(nullable = Kleenean.TRUE)
public ElevationProperty elevacion;

@Override
protected void settleProperties() {
    super.settleProperties();
    setGeoJsonCoordinates(longitud, latitud, elevacion);
}
```

- Utilizar el campo `settings` de la clase `ImportarArchivoJSON` para
  establecer su atributo `geoJson` en `true`. Por ejemplo, si el nombre
  del campo de `ImportarArchivoJSON` es `importarJson`:

``` java
@Override
protected void settleOperations() {
    super.settleOperations();
    importarJson.settings
        .setGeoJson(true)
        .setLocale(SPANISH)
        .setDatePattern("dd-MM-yyyy")
        .setTimePattern("hh:mm a")
        .setTimestampPattern("dd-MM-yyyy hh:mm a")
        .setAmPm("A.M.", "P.M.")
        .setLenient(true);
}
```

#### Archivos JSON con headers y footers

El propósito principal de los importadores de archivos JSON generados
por la plataforma **jee2** es leer un archivo e insertar o actualizar
una fila en alguna tabla de la base de datos por cada objeto JSON
contenido en el "nodo primario" del archivo. El nodo primario es un nodo
que contiene un arreglo o mapa de objetos JSON.

El archivo JSON podría consistir únicamente en el nodo primario, pero
éste podría estar precedido y/o seguido por otros nodos. Los nodos que
preceden al nodo primario se denominan "headers" y los nodos que le
siguen se denominan "footers".

Estos nodos adicionales no se limitan a almacenar metadatos generales
(como la versión del formato, el sistema de origen, la fecha de
generación o el identificador de lote). Muchas veces, los headers
incluyen datos que son comunes a todos los objetos del nodo primario, lo
cual evita la redundancia de información en cada registro individual.
Por su parte, los footers resultan de gran utilidad para incorporar
totales de control (como la cantidad de registros procesados o la
sumatoria de importes), firmas de validación o marcadores de cierre que
garantizan la integridad y completitud del archivo importado.

Para que el motor de importación sepa exactamente cómo delimitar estas
secciones, se utilizan dos propiedades del contexto:
`primaryNodePointer` y `stopperNodePointer`; ambos utilizan la sintaxis
de JSON Pointer (RFC 6901). El `primaryNodePointer` le indica al motor
dónde terminan los headers y comienza el nodo primario. Por otro lado,
el `stopperNodePointer` funciona como un límite para la recolección de
los footers; una vez que el motor termina de procesar el último objeto
del nodo primario, comienza a leer los nodos subsecuentes hasta
encontrarse con el `stopperNodePointer`. Esta barrera de detención sirve
para optimizar el proceso, de modo que el motor no tenga que continuar
leyendo hasta el final del archivo. Para establecer los punteros
`primaryNodePointer` y `stopperNodePointer` se utilizan los respectivos
métodos del contexto en el método `newFileImporterContext`:

- `setPrimaryNodePointer(String pointer)`

- `setStopperNodePointer(String pointer)`

Por ejemplo:

``` java
return super.newFileImporterContext(ai, dp, tp, tsp, np)
    .addPointer("codigo", "/properties/C_I_Nro")
    .addPointer("nombre", "/properties/NOMBRE_R_1")
    .setPrimaryNodePointer("/personas")
    .setStopperNodePointer("EOF");
```

En el ejemplo anterior, note que el valor especificado para el
`stopperNodePointer` (`EOF`) no es un JSON Pointer válido según la norma
RFC 6901. Al proveer deliberadamente un puntero inexistente, el motor de
importación nunca encontrará el nodo de detención y continuará
procesando el archivo hasta el final. Esta técnica se puede utilizar
para que todos los nodos ubicados después del nodo primario sean
recolectados como footers.

Para procesar y aprovechar la información contenida en estos nodos, la
plataforma incluye los siguientes métodos en la clase
`JsonImporterBase`:

- ``` java
  afterHeaderParsing(JsonImporterContext context)
  ```

- ``` java
  afterFooterParsing(JsonImporterContext context).
  ```

Durante la lectura del archivo, el importador analiza y extrae
automáticamente los nodos correspondientes a headers y footers, y los
almacena directamente en el objeto `JsonImporterContext` mediante la
ejecución interna de los métodos `setHeaders` y `setFooters`.

Para utilizar esta funcionalidad, debe hacer `override` de los métodos
`afterHeaderParsing` y/o `afterFooterParsing` en la clase de
implementación generada ***EntidadOperacion*Impl**. Dentro de estos
métodos, se puede acceder directamente a los valores extraídos invocando
los métodos utilitarios `context.getHeader(String pointer)` y
`context.getFooter(String pointer)`; también se puede acceder a los
mapas completos invocando `context.getHeaders()` y
`context.getFooters().` Esto permite inyectar lógica de negocio
personalizada; por ejemplo, puede obtener un dato común del header para
ser asignado a todas las filas agregadas o actualizadas, abortar la
importación en `afterHeaderParsing` si la versión del archivo no es
compatible, o validar en `afterFooterParsing` que la cantidad de
registros procesados coincida exactamente con los totales de control del
footer.

### Implementación de operaciones de importación de archivos ZIP

La generación de código para la importación de archivos ZIP solo aplica
a entidades que tengan definida alguna operación de importación de
archivos CSV o JSON. Los archivos ZIP pueden contener un conjunto de
archivos CSV o JSON, y, opcionalmente, archivos de imagen, audio y
vídeo, referenciados por los archivos CSV o JSON. Para generar la
operación de importación de archivos ZIP de una entidad, se deben seguir
los siguientes pasos:

#### *En el meta-proyecto*

Agregar a la entidad la operación de importación `ImportarArchivoZIP`
que se encuentra en el paquete
`meta.entidad.comun.operacion.importacion`; por ejemplo:

``` java
protected ImportarArchivoZIP importarZip;
```

Configurar la operación de importación vinculando la operación de
procesamiento interno (CSV o JSON) utilizando los *fluent setters* del
campo `settings` de la clase `ImportarArchivoZIP` en el método
`settleOperations` de la entidad:

- `setProcessOperation(ProcessOperation processOperation)`, para
  especificar la operación de importación (CSV o JSON) que se ejecutará
  sobre los archivos extraídos del ZIP. Este método es requerido y
  acepta una instancia de la operación de importación correspondiente.

- `setMediaRootFolder(String folder)`, para especificar el nombre de la
  carpeta raíz dentro del archivo ZIP que contiene los archivos
  multimedia (imágenes, audio, vídeo) referenciados. Su valor
  predeterminado es "Media".

Por ejemplo:

``` java
protected void settleOperations() {
    super.settleOperations();
    importarZip.settings
        .setProcessOperation(importarCsv)
        .setMediaRootFolder("ArchivosAdjuntos");
}
```

#### *En el proyecto generado*

A diferencia de las operaciones de importación de archivos CSV o JSON,
la importación de archivos ZIP genera código 100% funcional y no
requiere de la intervención manual del desarrollador. No se genera
ninguna plantilla de implementación para refinar, ya que el importador
ZIP actúa exclusivamente como un contenedor que extrae y delega el
análisis de los archivos a las operaciones CSV o JSON subyacentes.

### Implementación de operaciones de negocio calendarizadas

Las aplicaciones generadas con **jee2** permiten ejecutar operaciones de
negocio de acuerdo a un calendario predeterminado. El calendario se
define mediante la clase **TimerBean** del paquete
***root*.ejb.core.control**, el cual se encuentra en el módulo EJB de la
aplicación.

Para implementar las operaciones calendarizadas mediante métodos de una
clase EJB se deben seguir los siguientes pasos:

- Crear el paquete ***root*.ejb.business.process.logic.impl** en el
  subdirectorio **src\main\java** del módulo EJB de la aplicación.

- Crear una clase EJB con el nombre
  **BusinessProcessLogicSchedulerImpl**, en el paquete creado en el paso
  anterior. La clase debe ser un bean de sesión sin estado, por lo que
  debe decorarse con la anotación **@Stateless**, y debe implementar la
  interfaz
  ***root*.ejb.business.process.logic.BusinessProcessLogicSchedulerLocal**.

- Codificar los métodos de la interfaz
  **BusinessProcessLogicSchedulerLocal** en la clase creada en el paso
  anterior.

Si existe la clase **BusinessProcessLogicSchedulerImpl**, su método
**diario** se ejecutará cada día, a las 4:00 AM; su método **semanal**
los días lunes, a las 2:00 AM; y su método **mensual** el primer día de
cada mes, a las 12:00 AM.

Si no existe la clase **BusinessProcessLogicSchedulerImpl**, entonces
las operaciones pueden ser implementadas mediante procedimientos
almacenados en la base de datos, Si existe el procedimiento
***alias*\$diario**, éste se ejecutará cada día, a las 4:00 AM. Si
existe el procedimiento ***alias*\$semanal**, éste se ejecutará los días
lunes, a las 2:00 AM. Si existe el procedimiento ***alias*\$mensual**,
éste se ejecutará el primer día de cada mes, a las 12:00 AM.

**Nota:** si utiliza PostgreSQL, dependiendo de la versión utilizada,
los procedimientos almacenados pueden, o no, ejecutar la instrucción
COMMIT, con algunas restricciones. Si fuese necesario ejecutar la
instrucción COMMIT, lo cual es común en este tipo de procedimientos,
dependiendo de las restricciones podría ser necesario sobrescribir los
procedimientos **aplicacion\$diario**, **aplicacion\$semanal** y
**aplicacion\$mensual**, los cuales ejecutan las funciones
**aplicacion\$diario\$biz**, **aplicacion\$semanal\$biz** y
**aplicacion\$mensual\$biz**, que a su vez ejecutan los procedimientos
***alias*\$diario**, ***alias*\$semanal** Y ***alias*\$mensual**,
respectivamente. Si sobrescribe alguno de esos procedimientos, no deje
de incluir el código necesario para actualizar las pistas de auditoría.

Normalmente, el proceso diario no cumple ninguna función los días lunes
y tampoco los días primero de mes; esos días sus funciones son
realizadas el proceso semanal o por el mensual, respectivamente.
Análogamente, el proceso semanal no cumple ninguna función los días
primero de mes; esos días sus funciones son realizadas el proceso
mensual. De esta manera no importa que el proceso diario se ejecute
cuando aún se está ejecutando el semanal o el mensual; y tampoco importa
que el proceso semanal se ejecute cuando todavía está ejecutando el
mensual.

Para permitir especificar un horario diferente para la ejecución de los
procesos **diario**, **semanal** y **mensual**, los proyectos maestros
incluyen sendas instancias de la clase **JobSchedule**:
**dailyProcessSchedule**, **weeklyProcessSchedule** y
**monthlyProcessSchedule** respectivamente.

La siguiente tabla muestra los campos de la clase **JobSchedule**. Cada
campo corresponde a un elemento de la anotación
[javax.ejb.Schedule](https://javaee.github.io/javaee-spec/javadocs/javax/ejb/Schedule.html).

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 24%" />
<col style="width: 64%" />
<col style="width: 10%" />
</colgroup>
<thead>
<tr>
<th><strong>Nombre</strong></th>
<th style="text-align: left;"><strong>Descripción</strong></th>
<th><strong>Default</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>second</td>
<td style="text-align: left;">Especifica uno o más segundos en un
minuto</td>
<td><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;0&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>minute</td>
<td style="text-align: left;">Especifica uno o más minutos en una
hora</td>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;0&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>hour</td>
<td style="text-align: left;">Especifica una o más horas en un día</td>
<td><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;0&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>dayOfWeek</td>
<td style="text-align: left;">Especifica uno o más días en una
semana</td>
<td><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;*&quot;</span> </span></code></pre></div></td>
</tr>
<tr>
<td>dayOfMonth</td>
<td style="text-align: left;">Especifica uno o más días en un mes</td>
<td><div class="sourceCode" id="cb5"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;*&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>month</td>
<td style="text-align: left;">Especifica uno o más meses en un año</td>
<td><div class="sourceCode" id="cb6"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;*&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>year</td>
<td style="text-align: left;">Especifica uno o más años</td>
<td><div class="sourceCode" id="cb7"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb7-1"><a href="#cb7-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;*&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>timezone</td>
<td style="text-align: left;">Especifica la zona horaria para evaluar la
programación</td>
<td><div class="sourceCode" id="cb8"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb8-1"><a href="#cb8-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;&quot;</span> </span></code></pre></div></td>
</tr>
<tr>
<td>info</td>
<td style="text-align: left;">Especifica información asociada al
temporizador</td>
<td><div class="sourceCode" id="cb9"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb9-1"><a href="#cb9-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>persistent</td>
<td style="text-align: left;">Especifica si el temporizador que se crea
es persistente</td>
<td><div class="sourceCode" id="cb10"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb10-1"><a href="#cb10-1" aria-hidden="true" tabindex="-1"></a><span class="kw">false</span></span></code></pre></div></td>
</tr>
<tr>
<td>permanentlyDisabled</td>
<td style="text-align: left;">Especifica si el temporizador que se crea
está deshabilitado permanentemente.</td>
<td><div class="sourceCode" id="cb11"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb11-1"><a href="#cb11-1" aria-hidden="true" tabindex="-1"></a><span class="kw">false</span></span></code></pre></div></td>
</tr>
</tbody>
</table>

A continuación, se muestra el código utilizado para definir los horarios
predeterminados.

``` java
dailyProcessSchedule.hour = "4";

weeklyProcessSchedule.hour = "2";
weeklyProcessSchedule.dayOfWeek = "Mon";

monthlyProcessSchedule.dayOfMonth = "1";
```

Adicionalmente a los campos de la anotación **javax.ejb.Schedule**, la
clase **JobSchedule** también incluye el campo **permanentlyDisabled**.
Si el valor de ese campo es `true`, entonces el temporizador estará
deshabilitado permanentemente y, por lo tanto, nunca ejecutará su
operación de negocio. El valor predeterminado de **permanentlyDisabled**
es `false`.

Se puede cambiar cualquiera de los campos de cualquiera de los objetos
**JobSchedule** agregando el código necesario en el método
**configureGenerator** del proyecto maestro.

#### Horarios adicionales definidos por el usuario

Además de personalizar los horarios predefinidos, también es posible
agregar horarios adicionales para que sean incluidos en la aplicación
generada. Esto se logra ejecutando el método **addJobSchedule** en el
método **configureGenerator** del proyecto maestro. Después de agregar
un horario, éste se puede configurar de la misma forma que los horarios
predefinidos.

En el siguiente ejemplo se agregan dos horarios; el primero, para tareas
que deban ser ejecutadas cada hora, a la hora en punto; el segundo, para
tareas que deban ser ejecutadas cada día, a las 6:00 AM.

``` java
        JobSchedule cadaHora = addJobSchedule("cadaHora");
        cadaHora.hour = "*";
        JobSchedule cadaDia6AM = addJobSchedule("cadaDia6AM");
        cadaDia6AM.hour = "6";
```

El único parámetro del método **addJobSchedule** es el nombre del
horario; éste debe ser un identificador válido de Java y no puede ser el
nombre de un horario predefinido. Los nombres de los horarios
predefinidos son:

- nativeProcessMonitorSchedule

- taskNotifierSchedule

- dailyProcessSchedule

- weeklyProcessSchedule

- monthlyProcessSchedule

A partir del nombre del horario se obtiene el nombre de la
correspondiente clase generada. Con el código del ejemplo anterior, la
aplicación generada incluirá las clases **CadaHora** y **CadaDia6AM**.
Esas clases podrán ser utilizadas para obtener el valor de los elementos
de la anotación
[javax.ejb.Schedule](https://javaee.github.io/javaee-spec/javadocs/javax/ejb/Schedule.html)
de los métodos (de clases programadas por el usuario, no generadas) que
implementan las correspondientes tareas calendarizadas.

### Implementación de predicados mediante clases EJB

Las aplicaciones generadas con **jee2** permiten complementar las reglas
de negocio generadas con clases Java que evalúan predicados.

Cada predicado debe tener una interfaz `Local` y una clase de
implementación `Stateless`. Estas interfaces y clases se deben definir
En el paquete ***root*.ejb.predicate** del módulo EJB de la aplicación,
donde ***root*** corresponde al paquete raíz del proyecto generado.

Los nombres de las interfaces deben ser el nombre del predicado seguido
del sufijo `Local`. Los nombres de las clases de implementación deben
ser el nombre del predicado seguido del sufijo `Impl`.

Las interfaces locales deben extender la interfaz `Predicate<T>` del
paquete ***root*.ejb.core.predicator**, utilizando alguna de las clases
de entidad como `T`. La única función en `Predicate<T>` es el método
`boolean evaluate(T t)` el cual será implementado en las clases
correspondientes. El método `evaluate` de los predicados debe retornar
`true` o `false`, cuando el predicado se cumple, o no, respectivamente.

Por ejemplo, para implementar el predicado `UsuarioEspecial` que evalúa
instancias de la entidad `Usuario`, la interfaz del predicado podría ser
así:

``` java
@Local
public interface UsuarioEspecialLocal extends Predicate<Usuario> {
    @Override
    boolean evaluate(Usuario usuario);
}
```

Y la clase de implementación podría ser así:

``` java
@Stateless
public class UsuarioEspecialImpl implements UsuarioEspecialLocal {
    @Override
    public boolean evaluate(Usuario usuario) {
        return usuario != null && usuario.esUsuarioEspecial;
    }
}
```

### Implementación de operaciones de negocio para generar informes

El generador **jee2** utiliza JasperReports para generar informes. Para
cada una de las operaciones de negocio para generar informes se debe
codificar un archivo **jrxml** de
[JasperReports](http://community.jaspersoft.com/project/jasperreports-library),
utilizando [Jaspersoft
Studio](https://community.jaspersoft.com/project/jaspersoft-studio) u
otra herramienta funcionalmente equivalente. El generador **jee2**
genera plantillas de informes en los subdirectorios
**development\resources\reporting\jasper\studio\templates\\** (un
subdirectorio por cada versión mayor de JasperReports), que pueden ser
utilizadas con Jaspersoft Studio. Los archivos **jrxml** codificados se
deben colocar en el subdirectorio **custom-made** del subdirectorio
**source\management\resources\reporting\jasper\reports** del directorio
raíz de la aplicación.

Los nombres de estos archivos deben tener la forma
***entidad*\$*operacion.*jrxml**, en donde ***entidad*** corresponde al
nombre SQL de la entidad a la cual pertenece la operación; y
***operacion*** corresponde al nombre SQL de la operación para generar
informes.

Por regla general, los informes utilizan las vistas generadas. En caso
de ser necesario, se pueden definir vistas adicionales para los
informes, creando un archivo con extensión **sql** para cada vista, y
colocándolo en el subdirectorio
**source\management\resources\database\postgresql\views\\ custom-made**
del directorio raíz de la aplicación. Los scripts que se utilizan para
crear la base de datos (vea el [apéndice
3](#apéndice-3-creación-y-administración-de-la-base-de-datos)) ejecutan
todos los archivos con extensión **sql** que se encuentran en el
subdirectorio **source\management\resources\database\postgresql\views**.

Si la consulta de la operación es dinámica (vea [Anotación
ReportOperationClass](meta-programacion-operaciones#anotación-reportoperationclass)) los nombres de
los parámetros de la operación deben ser nombres de columnas de la vista
que utiliza el informe. Si la consulta de la operación es estática, los
nombres de los parámetros de la operación deben ser nombres de
parámetros definidos en el informe.

Por otra parte, para personalizar la apariencia de los informes, se
pueden modificar las hojas de estilo y los archivos de imágenes
generados que se encuentran en los siguientes subdirectorios:

- source\management\resources\reporting\jasper\reports\custom-made

- source\management\resources\reporting\jasper\reports\custom-made\subreports\resources

- source\management\resources\reporting\jasper\reports\entity-list

- source\management\resources\reporting\jasper\reports\entity-list\subreports\resources

### Implementación de reglas de negocio mediante disparadores de base de datos

#### PostgreSQL

La manera más sencilla, dinámica y eficiente de implementar las reglas
de negocio, que no pueden ser definidas en el modelo, es mediante
disparadores (triggers) y funciones de PostgreSQL. Para las operaciones
insert, update y delete sobre las tablas que corresponden a las
entidades del modelo se generan los disparadores before row y after row,
y sus respectivas funciones; estas funciones ejecutan otras funciones
que implementan las reglas definidas en el modelo, tales como
asignaciones de valores por omisión, conversiones y restricciones Check.
Todos los disparadores se generan en el archivo **create-trigger.sql** y
todas las funciones se generan en el archivo
**create-trigger-function.sql**, ambos ubicados en el subdirectorio
**source\management\sql\postgresql** del directorio raíz de la
aplicación.

Los nombres de los disparadores y de sus respectivas funciones tienen la
forma ***tabla*\$*tipo*\_*operacion\_*row**, en donde ***tabla***
corresponde al nombre de la tabla que corresponde a la entidad;
***tipo*** corresponde al tipo de disparador (before o after); y
***operacion*** corresponde al nombre SQL de la operación (insert,
update o delete).

Continuando con el ejemplo de la entidad Persona, a continuación, se
muestran sus disparadores y las respectivas funciones.

``` java
drop trigger if exists persona$before_insert_row on persona cascade;
create trigger persona$before_insert_row before insert on persona
    for each row execute procedure persona$before_insert_row();
drop trigger if exists persona$before_update_row on persona cascade;
create trigger persona$before_update_row before update on persona
    for each row execute procedure persona$before_update_row();
drop trigger if exists persona$before_delete_row on persona cascade;
create trigger persona$before_delete_row before delete on persona
    for each row execute procedure persona$before_delete_row();
drop trigger if exists persona$after_insert_row on persona cascade;
create trigger persona$after_insert_row after insert on persona
    for each row execute procedure persona$after_insert_row();
drop trigger if exists persona$after_update_row on persona cascade;
create trigger persona$after_update_row after update on persona
    for each row execute procedure persona$after_update_row();
drop trigger if exists persona$after_delete_row on persona cascade;
create trigger persona$after_delete_row after delete on persona
    for each row execute procedure persona$after_delete_row();
create or replace function persona$before_insert_row() returns trigger
as $$
begin
    raise notice 'persona$before_insert_row()';
--  new = persona$before_value(new);
    new = persona$default_value(new);
--  new = persona$after_value(new);
    new = persona$convert(new);
--  perform persona$before_check(new);
    perform persona$check(new);
--  perform persona$after_check(new);
    return new;
end;
$$ language plpgsql;
create or replace function persona$before_update_row() returns trigger
as $$
begin
    raise notice 'persona$before_update_row()';
--  new = persona$before_value(new, old);
    new = persona$default_value(new, old);
--  new = persona$after_value(new, old);
    new = persona$convert(new);
--  perform persona$before_check(new, old);
    perform persona$check(new);
--  perform persona$after_check(new, old);
    return new;
end;
$$ language plpgsql;
create or replace function persona$before_delete_row() returns trigger
as $$
begin
    raise notice 'persona$before_delete_row()';
    return old;
end;
$$ language plpgsql;
create or replace function persona$after_insert_row() returns trigger
as $$
begin
    raise notice 'persona$after_insert_row()';
    return null;
end;
$$ language plpgsql;
create or replace function persona$after_update_row() returns trigger
as $$
begin
    raise notice 'persona$after_update_row()';
    return null;
end;
$$ language plpgsql;
create or replace function persona$after_delete_row() returns trigger
as $$
begin
    raise notice 'persona$after_delete_row()';
    perform persona$delete$job(old.id);
    return null;
end;
$$ language plpgsql;
```

Existen al menos dos maneras de implementar reglas de negocio mediante
disparadores de base de datos sin modificar los archivos generados
(**create-trigger.sql** y **create-trigger-function.sql**). La primera
es definir disparadores y funciones adicionales para las tablas que
corresponden a las entidades. PostgreSQL permite definir varios
disparadores para un mismo evento de una misma tabla, y los ejecuta
ordenados alfabéticamente por nombre. Para definir disparadores y
funciones adicionales para una entidad, se deben seguir los siguientes
pasos:

- Crear un archivo con extensión **sql**, preferiblemente con el nombre
  de la entidad, en el subdirectorio
  **source\management\resources\database\postgresql\triggers\custom-made**.

- Codificar la definición de los disparadores de la tabla que
  corresponde a la entidad en el archivo creado en el paso anterior.

- Crear un subdirectorio, preferiblemente con el nombre de la entidad,
  en el subdirectorio
  **source\management\resources\database\postgresql\functions\custom-made**.

- Crear archivos con extensión **sql**, preferiblemente con el nombre
  del disparador, para cada disparador de la tabla que corresponde a la
  entidad, en el subdirectorio creado en el paso anterior.

- Codificar las respectivas funciones en los archivos correspondientes a
  los disparadores, creados en el paso anterior.

La segunda manera de implementar reglas de negocio mediante disparadores
es codificar funciones para complementar las funciones generadas; pero,
en esta versión, esto está limitado a las funciones
**before_insert_row** y **before_update_row**. Para cada función
**before_insert_row** y **before_update_row** se pueden codificar las
siguientes funciones complementarias:

- before_value

- after_value

- before_check

- after_check

En el ejemplo anterior se puede ver el orden en el que son ejecutadas
estas funciones. Cabe resaltar que las funciones complementarias que se
ejecutan en **before_insert_row** y **before_update_row** tienen el
mismo nombre, pero diferente lista de parámetros: **(**new**)** para
**before_insert_row** y **(**new, old**)** para **before_update_row**,
ya que la variable old invariablemente tiene el valor NULL en
disparadores **before_insert_row**. De modo que no son 4 sino 8
funciones complementarias; esto permite codificar reglas diferentes para
cada operación. Para definir una función complementaria para una
entidad, se deben seguir los siguientes pasos:

- Crear un subdirectorio, preferiblemente con el nombre de la entidad,
  en el subdirectorio
  **source\management\resources\database\postgresql\functions\custom-made**.

- Crear un archivo con extensión **sql**, preferiblemente con el nombre
  corto de la función complementaria (**before_value**, **after_value**,
  **before_check**, **after_check**), en el subdirectorio
  correspondiente a la entidad, creado en el paso anterior.

- Codificar las dos funciones (mismo nombre, pero diferente lista de
  parámetros) en el archivo creado en el paso anterior.

- Habilitar la ejecución de las funciones complementarias, decorando la
  meta‑entidad con la anotación
  [EntityTriggers](meta-programacion-entidades-parte-1#anotación-entitytriggers). El valor predeterminado
  de los atributos de esa anotación es FALSE, lo que significa que no se
  debe ejecutar ninguna de las funciones complementarias. En el ejemplo
  anterior se puede ver que las líneas que ejecutan las funciones
  complementarias son comentarios. Esos comentarios se convierten en
  instrucciones cuando el valor del correspondiente elemento de la
  anotación es TRUE.

##### *Generación de sufijos de identificadores de* triggers

Adalid genera los identificadores de los triggers SQL a partir de los
identificadores especificados en el modelo de la aplicación,
convirtiendo de formato Java a formato SQL y concatenando el
identificador generado para la tabla con un sufijo diferente para cada
tipo de trigger.

Los sufijos generados sin utilizar acrónimos son de hasta 18 caracteres;
y los generados utilizando acrónimos son de 4 caracteres. La siguiente
tabla muestra los sufijos de triggers en PostgreSQL.

<table style="width:52%;" data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 26%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr>
<th><strong>Sin utilizar acrónimos</strong></th>
<th><strong>Utilizando acrónimos</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a>$before_insert_row</span></code></pre></div></td>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a>$bir</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a>$before_update_row</span></code></pre></div></td>
<td><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a>$bur</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb5"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true" tabindex="-1"></a>$before_delete_row</span></code></pre></div></td>
<td><div class="sourceCode" id="cb6"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true" tabindex="-1"></a>$bdr</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb7"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb7-1"><a href="#cb7-1" aria-hidden="true" tabindex="-1"></a>$after_insert_row</span></code></pre></div></td>
<td><div class="sourceCode" id="cb8"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb8-1"><a href="#cb8-1" aria-hidden="true" tabindex="-1"></a>$air</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb9"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb9-1"><a href="#cb9-1" aria-hidden="true" tabindex="-1"></a>$after_update_row</span></code></pre></div></td>
<td><div class="sourceCode" id="cb10"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb10-1"><a href="#cb10-1" aria-hidden="true" tabindex="-1"></a>$aur</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb11"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb11-1"><a href="#cb11-1" aria-hidden="true" tabindex="-1"></a>$after_delete_row</span></code></pre></div></td>
<td><div class="sourceCode" id="cb12"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb12-1"><a href="#cb12-1" aria-hidden="true" tabindex="-1"></a>$adr</span></code></pre></div></td>
</tr>
</tbody>
</table>

El valor de la propiedad
`postgresql.identifier.trigger.acronym.as.suffix` del archivo
bootstrapping.properties determina si se generan los sufijos utilizando
acrónimos. El valor por omisión de esta propiedad es `false`; sin
embargo, los meta-proyectos generados con el arquetipo de la versión 4.0
en adelante incluyen esta propiedad con valor `true`. Consulte el
[Manual de Referencia](#ManualReferencia) para obtener más información
acerca del archivo **bootstrapping.properties**.

##### *Generación de sufijos de identificadores de funciones utilizadas por triggers*

Adalid genera los identificadores de algunas funciones utilizadas por
triggers SQL a partir de los identificadores especificados en el modelo
de la aplicación, convirtiendo de formato Java a formato SQL y
concatenando el identificador generado para la tabla con un sufijo
diferente para cada tipo de función.

Los sufijos generados sin utilizar acrónimos son de hasta 14 caracteres;
y los generados utilizando acrónimos son de 4 caracteres. La siguiente
tabla muestra los sufijos de funciones de triggers en PostgreSQL.

<table style="width:51%;" data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr>
<th><strong>Sin utilizar acrónimos</strong></th>
<th><strong>Utilizando acrónimos</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a>$after_check</span></code></pre></div></td>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a>$ack</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a>$after_value</span></code></pre></div></td>
<td><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a>$adv</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb5"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true" tabindex="-1"></a>$before_check</span></code></pre></div></td>
<td><div class="sourceCode" id="cb6"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true" tabindex="-1"></a>$bck</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb7"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb7-1"><a href="#cb7-1" aria-hidden="true" tabindex="-1"></a>$before_value</span></code></pre></div></td>
<td><div class="sourceCode" id="cb8"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb8-1"><a href="#cb8-1" aria-hidden="true" tabindex="-1"></a>$bdv</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb9"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb9-1"><a href="#cb9-1" aria-hidden="true" tabindex="-1"></a>$default_value</span></code></pre></div></td>
<td><div class="sourceCode" id="cb10"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb10-1"><a href="#cb10-1" aria-hidden="true" tabindex="-1"></a>$dvx</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb11"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb11-1"><a href="#cb11-1" aria-hidden="true" tabindex="-1"></a>$initial_value</span></code></pre></div></td>
<td><div class="sourceCode" id="cb12"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb12-1"><a href="#cb12-1" aria-hidden="true" tabindex="-1"></a>$ivx</span></code></pre></div></td>
</tr>
</tbody>
</table>

El valor de `postgresql.identifier.trigger.function.acronym.as.suffix`
del archivo bootstrapping.properties determina si se generan los sufijos
utilizando acrónimos. El valor por omisión de esta propiedad es `false`;
sin embargo, los meta-proyectos generados con el arquetipo de la versión
4.0 en adelante incluyen esta propiedad con valor `true`. Consulte el
[Manual de Referencia](#ManualReferencia) para obtener más información
acerca del archivo **bootstrapping.properties**.

#### Oracle

La manera más sencilla, dinámica y eficiente de implementar las reglas
de negocio, que no pueden ser definidas en el modelo, es mediante
disparadores (triggers) y funciones de Oracle. Para las operaciones
insert, update y delete sobre las tablas que corresponden a las
entidades del modelo se generan disparadores compuestos (compound
triggers) y funciones que implementan las reglas definidas en el modelo,
tales como asignaciones de valores por omisión, conversiones y
restricciones Check. Los disparadores se generan en el archivo
**create-trigger.sql** y las funciones se generan en el archivo
**create-trigger-function.sql**, ambos ubicados en el subdirectorio
**source\management\\ sql\oracle** del directorio raíz de la aplicación.

Los nombres de los disparadores tienen la forma
***tabla*\$*operacion***, en donde ***tabla*** corresponde al nombre de
la tabla que corresponde a la entidad; y ***operacion*** corresponde al
nombre SQL de la operación (insert, update o delete). Los nombres de las
funciones tienen la forma ***tabla*\$*sufijo***, en donde ***tabla***
corresponde al nombre de la tabla que corresponde a la entidad; y
***sufijo*** identifica el momento en el que se ejecuta la función,
según se muestra en la siguiente tabla.

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 8%" />
<col style="width: 91%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Sufijo</strong></th>
<th style="text-align: left;"><strong>Momento en el que se ejecuta la
función</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a>bir</span></code></pre></div></td>
<td style="text-align: left;">Antes de insertar la fila (trigger Before
Insert Row).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a>bv1</span></code></pre></div></td>
<td style="text-align: left;">Antes de insertar la fila (función
<code>bir</code>), justo antes de asignar el valor por omisión a las
columnas de la fila.</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a>av1</span></code></pre></div></td>
<td style="text-align: left;">Antes de insertar la fila (función
<code>bir</code>), justo después de asignar el valor por omisión a las
columnas de la fila.</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a>bix</span></code></pre></div></td>
<td style="text-align: left;">Antes de insertar la fila (ultima
instrucción de la función <code>bir</code>).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb5"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true" tabindex="-1"></a>bur</span></code></pre></div></td>
<td style="text-align: left;">Antes de actualizar la fila (trigger
Before Update Row).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb6"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true" tabindex="-1"></a>bv2</span></code></pre></div></td>
<td style="text-align: left;">Antes de actualizar la fila (función
<code>bur</code>), justo antes de asignar el valor por omisión a las
columnas de la fila.</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb7"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb7-1"><a href="#cb7-1" aria-hidden="true" tabindex="-1"></a>av2</span></code></pre></div></td>
<td style="text-align: left;">Antes de actualizar la fila (función
<code>bur</code>), justo después de asignar el valor por omisión a las
columnas de la fila.</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb8"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb8-1"><a href="#cb8-1" aria-hidden="true" tabindex="-1"></a>bux</span></code></pre></div></td>
<td style="text-align: left;">Antes de actualizar la fila (ultima
instrucción de la función <code>bur</code>).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb9"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb9-1"><a href="#cb9-1" aria-hidden="true" tabindex="-1"></a>bc1</span></code></pre></div></td>
<td style="text-align: left;">Antes de insertar o actualizar la fila
(triggers insert y update), justo antes de comprobar las restricciones
(checks) de la fila.</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb10"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb10-1"><a href="#cb10-1" aria-hidden="true" tabindex="-1"></a>ac1</span></code></pre></div></td>
<td style="text-align: left;">Antes de insertar o actualizar la fila
(triggers insert y update), justo después de comprobar las restricciones
(checks) de la fila.</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb11"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb11-1"><a href="#cb11-1" aria-hidden="true" tabindex="-1"></a>bdr</span></code></pre></div></td>
<td style="text-align: left;">Antes de eliminar la fila (trigger Before
Delete Row).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb12"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb12-1"><a href="#cb12-1" aria-hidden="true" tabindex="-1"></a>bdx</span></code></pre></div></td>
<td style="text-align: left;">Antes de eliminar la fila (ultima
instrucción de la función <code>bdr</code>).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb13"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb13-1"><a href="#cb13-1" aria-hidden="true" tabindex="-1"></a>air</span></code></pre></div></td>
<td style="text-align: left;">Después de insertar la fila (trigger After
Insert Row).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb14"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb14-1"><a href="#cb14-1" aria-hidden="true" tabindex="-1"></a>aia</span></code></pre></div></td>
<td style="text-align: left;">Después de insertar la fila (actualización
de agregaciones en la función <code>air</code>).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb15"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb15-1"><a href="#cb15-1" aria-hidden="true" tabindex="-1"></a>aix</span></code></pre></div></td>
<td style="text-align: left;">Después de insertar la fila (ultima
instrucción de la función <code>air</code>).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb16"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb16-1"><a href="#cb16-1" aria-hidden="true" tabindex="-1"></a>ais</span></code></pre></div></td>
<td style="text-align: left;">Después de insertar todas las filas
(trigger After Insert Statement).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb17"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb17-1"><a href="#cb17-1" aria-hidden="true" tabindex="-1"></a>aiy</span></code></pre></div></td>
<td style="text-align: left;">Después de insertar todas las filas
(primera instrucción de la función <code>ais</code>).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb18"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb18-1"><a href="#cb18-1" aria-hidden="true" tabindex="-1"></a>aur</span></code></pre></div></td>
<td style="text-align: left;">Después de actualizar la fila (trigger
After Update Row).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb19"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb19-1"><a href="#cb19-1" aria-hidden="true" tabindex="-1"></a>aua</span></code></pre></div></td>
<td style="text-align: left;">Después de actualizar la fila
(actualización de agregaciones en la función <code>aur</code>).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb20"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb20-1"><a href="#cb20-1" aria-hidden="true" tabindex="-1"></a>aux</span></code></pre></div></td>
<td style="text-align: left;">Después de actualizar la fila (ultima
instrucción de la función <code>aur</code>).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb21"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb21-1"><a href="#cb21-1" aria-hidden="true" tabindex="-1"></a>aus</span></code></pre></div></td>
<td style="text-align: left;">Después de actualizar todas las filas
(trigger After Update Statement).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb22"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb22-1"><a href="#cb22-1" aria-hidden="true" tabindex="-1"></a>auy</span></code></pre></div></td>
<td style="text-align: left;">Después de actualizar todas las filas
(primera instrucción de la función <code>aus</code>).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb23"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb23-1"><a href="#cb23-1" aria-hidden="true" tabindex="-1"></a>adr</span></code></pre></div></td>
<td style="text-align: left;">Después de eliminar la fila (trigger After
Delete Row).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb24"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb24-1"><a href="#cb24-1" aria-hidden="true" tabindex="-1"></a>adx</span></code></pre></div></td>
<td style="text-align: left;">Después de eliminar la fila (ultima
instrucción de la función <code>adr</code>).</td>
</tr>
<tr>
<td style="text-align: center;"><div class="sourceCode" id="cb25"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb25-1"><a href="#cb25-1" aria-hidden="true" tabindex="-1"></a>ads</span></code></pre></div></td>
<td style="text-align: left;">Después de eliminar todas las filas
(trigger After Delete Statement).</td>
</tr>
</tbody>
</table>

Existen al menos dos maneras de implementar reglas de negocio mediante
disparadores de base de datos sin modificar los archivos generados
(**create-trigger.sql** y **create-trigger-function.sql**). La primera
es definir disparadores y funciones adicionales para las tablas que
corresponden a las entidades. Oracle permite definir varios disparadores
para un mismo evento de una misma tabla, pero, a diferencia de
PostgreSQL, no garantiza el orden de ejecución de los disparadores; por
lo tanto, esta técnica solo se debe utilizar si el orden de ejecución no
altera el resultado. Para definir disparadores y funciones adicionales
para una entidad, se deben seguir los siguientes pasos:

- Crear un archivo con extensión **sql**, preferiblemente con el nombre
  de la entidad, en el subdirectorio
  **source\management\resources\database\oracle\triggers\custom-made**.

- Codificar la definición de los disparadores de la tabla que
  corresponde a la entidad en el archivo creado en el paso anterior.

- Crear un subdirectorio, preferiblemente con el nombre de la entidad,
  en el subdirectorio
  **source\management\resources\database\oracle\functions\custom-made**.

- Crear archivos con extensión **sql**, preferiblemente con el nombre
  del disparador, para cada disparador de la tabla que corresponde a la
  entidad, en el subdirectorio creado en el paso anterior.

- Codificar las respectivas funciones en los archivos correspondientes a
  los disparadores, creados en el paso anterior.

La segunda manera de implementar reglas de negocio mediante disparadores
es codificar funciones para complementar las funciones generadas. Las
funciones con sufijo **bir**, **bur**, **bdr**, **air**, **aur,**
**adr**, **ais** y **aus**, ejecutan las funciones stub (sustituto
temporal de código aún no desarrollado) con sufijo **bix**, **bux**,
**bdx**, **aix**, **aux**, **adx**, **aiy** y **auy**, respectivamente.
Todas estas funciones stub se pueden reemplazar para complementar las
funciones que las ejecutan. Adicionalmente, las funciones con sufijo
**bir**, ejecutan las funciones stub con sufijo **bv1** y **av1**; las
funciones con sufijo **bur**, ejecutan las funciones stub con sufijo
**bv2** y **av2**; y en la sección after statement de los disparadores
de insert y update se ejecutan las funciones stub con sufijo **bc1** y
**ac1**. Todas estas funciones stub también se pueden reemplazar para
complementar las funciones y disparadores que las ejecutan.

Para definir una función complementaria para una entidad, se deben
seguir los siguientes pasos:

- Crear un subdirectorio, preferiblemente con el nombre de la entidad,
  en el subdirectorio
  **source\management\resources\database\postgresql\functions\custom-made**.

- Crear un archivo con extensión **sql**, preferiblemente con el nombre
  corto de la función complementaria, en el subdirectorio
  correspondiente a la entidad, creado en el paso anterior.

- Codificar las funciones en el archivo creado en el paso anterior.

- Habilitar la ejecución de las funciones complementarias codificadas.
  La ejecución de las funciones con sufijo **bv1**, **av1**, **bv2**,
  **av2**, **bc1** y **ac1**, se habilita decorando la meta‑entidad con
  la anotación [EntityTriggers](meta-programacion-entidades-parte-1#anotación-entitytriggers): el elemento
  **beforeValue** habilita las funciones **bv1** y **bv2**; el elemento
  **afterValue** habilita las funciones **av1** y **av2**; el elemento
  **beforeCheck** habilita las funciones **bc1**; y el elemento
  **afterCheck** habilita las funciones **ac1**. El valor predeterminado
  de los elementos de esa anotación es FALSE, lo que significa que no se
  debe ejecutar ninguna de estas funciones complementarias. La ejecución
  del resto de las funciones complementarias (**bix**, **bux**, **bdx**,
  **aix**, **aux**, **adx**, **aiy** y **auy**) siempre está habilitada.

### Implementación de Fabricadores de Conjuntos de Segmentos

El módulo de Control de Acceso permite controlar el acceso a segmentos
de una entidad mediante la definición de Conjuntos de Segmentos que se
utilizan al autorizar funciones de las entidades con acceso segmentado.
A través de la interfaz gráfica de la aplicación, el usuario puede
definir estos conjuntos, indicando explícitamente cada uno de los
segmentos que los integran. En caso de que se necesite autorizar
conjuntos cuyos segmentos se determinen de manera dinámica, se deben
utilizar Fabricadores de Conjuntos de Segmentos.

Los fabricadores son clases Java que implementan la interfaz
`FabricadorConjuntoSegmentos`. En toda aplicación generada con **jee2**
hay fabricadores predefinidos; estos son:

- `FabricadorConjuntoGrupoDelUsuarioActual`: produce el conjunto
  unitario que contiene solo el grupo al que pertenece el usuario
  actual.

- `FabricadorConjuntoGrupoDelUsuarioActualConSusSubgrupos`: produce el
  conjunto que incluye el grupo al que pertenece el usuario actual y
  todos sus subgrupos directos o indirectos (subgrupos de los
  subgrupos).

- `FabricadorConjuntoGrupoDelUsuarioActualConSusSubgruposDirectos`:
  produce el conjunto que incluye el grupo al que pertenece el usuario
  actual y todos sus subgrupos directos.

- `FabricadorConjuntoSubgruposDelGrupoDelUsuarioActual`: produce el
  conjunto que incluye todos los subgrupos directos o indirectos
  (subgrupos de los subgrupos) del grupo al que pertenece el usuario
  actual. Este conjunto no incluye el grupo al que pertenece el usuario
  actual.

- `FabricadorConjuntoSubgruposDirectosDelGrupoDelUsuarioActual`: produce
  el conjunto que incluye todos los subgrupos directos del grupo al que
  pertenece el usuario actual. Este conjunto no incluye el grupo al que
  pertenece el usuario actual.

- `FabricadorConjuntoGruposDelConjuntoConSusSubgrupos`: que incluye
  todos los grupos definidos como elementos del conjunto, y todos los
  subgrupos directos o indirectos (subgrupos de los subgrupos) de esos
  grupos.

- `FabricadorConjuntoGruposDelConjuntoConSusSubgruposDirectos`: produce
  el conjunto que incluye todos los grupos definidos como elementos del
  conjunto, y todos los subgrupos directos de esos grupos.

- `FabricadorConjuntoUsuariosSupervisados`: produce el conjunto de
  identificadores de los usuarios supervisados, directa e
  indirectamente, por el usuario supervisor que recibe como parámetro,
  incluyendo el identificador del usuario supervisor.

- `FabricadorConjuntoUsuariosSupervisadosDirectamente`: produce el
  conjunto de identificadores de los usuarios supervisados directamente
  por el usuario supervisor que recibe como parámetro, incluyendo el
  identificador del usuario supervisor.

- `FabricadorConjuntoUsuariosSupervisadosSinIncluirSupervisor`: produce
  el conjunto de identificadores de los usuarios supervisados, directa e
  indirectamente, por el usuario supervisor que recibe como parámetro,
  sin incluir el identificador del usuario supervisor.

- `FabricadorConjuntoUsuariosSupervisadosDirectamenteSinIncluirSupervisor`:
  produce el conjunto de identificadores de los usuarios supervisados
  directamente por el usuario supervisor que recibe como parámetro, sin
  incluir el identificador del usuario supervisor.

- `FabricadorConjuntoUsuariosUsuarioActual`: produce el conjunto
  unitario que contiene solo el identificador del usuario que recibe
  como parámetro.

- `FabricadorConjuntoUsuariosUsuarioOperacionesCalendarizadas`: produce
  el conjunto unitario que contiene solo el identificador del usuario
  que utiliza la aplicación para ejecutar procesos calendarizados.

Los métodos de la interfaz `FabricadorConjuntoSegmentos` son:

1.  ``` java
    String getCodigoDominioRecurso();
    ```

2.  ``` java
    Set<Long> getElementosConjunto(UsuarioBase usuario);
    ```

El método `getCodigoDominioRecurso` debe retornar el código de la clase
de los segmentos; por ejemplo, este es el método del fabricador
`FabricadorConjuntoUsuariosSupervisados`:

``` java
@Override
public String getCodigoDominioRecurso() {
    return UsuarioConstants.CODIGO_DOMINIO_RECURSO;
}
```

El método `getElementosConjunto` debe retornar el conjunto de
identificadores (claves primarias) de los segmentos que integran el
conjunto.

Adicionalmente, para cada fabricador se debe agregar la correspondiente
instancia a una extensión de la meta‑entidad
`meta.entidad.comun.control.acceso.ClaseFabricador` incluida en alguno
de los módulos del proyecto Maestro. Por ejemplo:

``` java
public class ClaseFabricador
    extends meta.entidad.comun.control.acceso.ClaseFabricador {
    ...	
    public Instance C101;
    public Instance C111;
    @Override
    protected void settleInstances() {
        super.settleInstances();
        C101.newInstanceField(numero, 101);
        C101.newInstanceField(codigo, "FabricadorConjuntoABC");
        C101.newInstanceField(codigoClaseRecurso, "abc");
        C101.newInstanceField(nombreClaseFabricador,
        "project_root_package_name.lib.core.control.fcs.FabricadorConjuntoABC");
        C111.newInstanceField(numero, 111);
        C111.newInstanceField(codigo, "FabricadorConjuntoXYZ");
        C111.newInstanceField(codigoClaseRecurso, "xyz");
        C111.newInstanceField(nombreClaseFabricador,
        "project_root_package_name.lib.core.control.fcs.FabricadorConjuntoXYZ");
    }
}
```

### Monitor de procesos nativos

Las aplicaciones generadas con **jee2** pueden ejecutar procesos
asíncronos como subprocesos del servidor de aplicaciones o como procesos
nativos del sistema operativo.

La ejecución como subprocesos del servidor aprovecha el entorno de la
máquina virtual, ideal para la lógica de negocio estándar. Sin embargo,
para tareas que requieren utilidades externas, rutinas propias del
sistema operativo o el uso intensivo de recursos fuera del control de la
aplicación, es mejor utilizar procesos nativos.

Dado que el ciclo de vida de los procesos nativos transcurre fuera del
control directo del servidor de aplicaciones, es necesario contar con un
mecanismo de monitoreo; de lo contrario, si el proceso falla
externamente, es cancelado a nivel de sistema o termina de forma
abrupta, la aplicación perdería el rastro de la ejecución, dejando la
auditoría en un estado inconsistente. En las aplicaciones generadas con
**jee2** ese mecanismo de monitoreo es implementado por la clase
**NativeProcessMonitorBean** del paquete ***root*.ejb.core.monitor**,
que se encuentra en el módulo EJB de la aplicación.

Si la aplicación tiene habilitada la ejecución de procesos asíncronos
como procesos nativos del sistema operativo, periódicamente consulta la
bitácora de procesos nativos activos para obtener la lista de procesos
nativos asociados al nodo (servidor) de ejecución actual. Por cada
rastro encontrado, el monitor verifica a nivel de sistema operativo el
estado del identificador del proceso. Si el proceso ya completó su tarea
de manera natural o que está inactivo, el monitor elimina el rastro
temporal nativo. Lo más importante: si el proceso finalizó abruptamente
sin actualizar su estado de manera controlada, el monitor actualiza la
bitácora correspondiente (informes o procesos), cambiando su condición a
ejecución cancelada y registrando un mensaje de terminación anormal.

De forma predeterminada, la revisión se ejecuta en los minutos 0, 10,
20, 30, 40 y 50 de cada hora de cada día. Para permitir especificar un
horario diferente, los proyectos maestros incluyen la instancia
**nativeProcessMonitorSchedule** de la clase **JobSchedule**.

La siguiente tabla muestra los campos de la clase **JobSchedule**. Cada
campo corresponde a un elemento de la anotación
[javax.ejb.Schedule](https://javaee.github.io/javaee-spec/javadocs/javax/ejb/Schedule.html).

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 24%" />
<col style="width: 64%" />
<col style="width: 10%" />
</colgroup>
<thead>
<tr>
<th><strong>Nombre</strong></th>
<th style="text-align: left;"><strong>Descripción</strong></th>
<th><strong>Default</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>second</td>
<td style="text-align: left;">Especifica uno o más segundos en un
minuto</td>
<td><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;0&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>minute</td>
<td style="text-align: left;">Especifica uno o más minutos en una
hora</td>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;0&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>hour</td>
<td style="text-align: left;">Especifica una o más horas en un día</td>
<td><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;0&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>dayOfWeek</td>
<td style="text-align: left;">Especifica uno o más días en una
semana</td>
<td><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;*&quot;</span> </span></code></pre></div></td>
</tr>
<tr>
<td>dayOfMonth</td>
<td style="text-align: left;">Especifica uno o más días en un mes</td>
<td><div class="sourceCode" id="cb5"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;*&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>month</td>
<td style="text-align: left;">Especifica uno o más meses en un año</td>
<td><div class="sourceCode" id="cb6"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;*&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>year</td>
<td style="text-align: left;">Especifica uno o más años</td>
<td><div class="sourceCode" id="cb7"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb7-1"><a href="#cb7-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;*&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>timezone</td>
<td style="text-align: left;">Especifica la zona horaria para evaluar la
programación</td>
<td><div class="sourceCode" id="cb8"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb8-1"><a href="#cb8-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;&quot;</span> </span></code></pre></div></td>
</tr>
<tr>
<td>info</td>
<td style="text-align: left;">Especifica información asociada al
temporizador</td>
<td><div class="sourceCode" id="cb9"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb9-1"><a href="#cb9-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>persistent</td>
<td style="text-align: left;">Especifica si el temporizador que se crea
es persistente</td>
<td><div class="sourceCode" id="cb10"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb10-1"><a href="#cb10-1" aria-hidden="true" tabindex="-1"></a><span class="kw">false</span></span></code></pre></div></td>
</tr>
<tr>
<td>permanentlyDisabled</td>
<td style="text-align: left;">Especifica si el temporizador que se crea
está deshabilitado permanentemente.</td>
<td><div class="sourceCode" id="cb11"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb11-1"><a href="#cb11-1" aria-hidden="true" tabindex="-1"></a><span class="kw">false</span></span></code></pre></div></td>
</tr>
</tbody>
</table>

A continuación, se muestra el código utilizado para definir el horario
predeterminado.

``` java
nativeProcessMonitorSchedule.hour = "*";
nativeProcessMonitorSchedule.minute = "*/10";
```

Se puede cambiar cualquiera de los campos del objeto
**nativeProcessMonitorSchedule** agregando el código necesario en el
método **configureGenerator** del proyecto maestro. La frecuencia de
ejecución predeterminada (cada 10 minutos) es adecuada en la mayoría de
los casos. La mayor frecuencia recomendada es cada 5 minutos. **La mayor
frecuencia que se debe especificar es cada minuto**. Una frecuencia más
alta podría impedir la ejecución del proceso. Adicionalmente, si el
temporizador se configura como permanentemente deshabilitado, la
aplicación cancela automáticamente la revisión periódica, omite
cualquier intento de registrar rastros nativos en la base de datos y
oculta la Bitácora de Procesos Nativos Activos de las vistas del
sistema.

#### Identificación del nodo de ejecución

En este contexto, un "nodo" representa una instancia específica del
servidor de aplicaciones. En entornos distribuidos (como clústeres) o en
configuraciones donde múltiples instancias comparten la misma base de
datos, es fundamental que cada instancia monitoree exclusivamente los
procesos nativos que ella misma ha iniciado. Esto garantiza que un nodo
no intente inspeccionar o cancelar procesos que se están ejecutando en
el sistema operativo de un nodo diferente.

Para aislar y gestionar correctamente estos procesos, el monitor de
procesos nativos filtra los registros temporales utilizando el
identificador único del nodo. La aplicación determina este identificador
siguiendo este orden de prelación:

- **Propiedad del sistema**: La aplicación busca el valor de la
  propiedad del sistema **native.process.monitor.node.id**. Los
  administradores de la plataforma pueden asignar un nombre unívoco a
  cada nodo definiendo esta propiedad en la configuración del servidor
  de aplicaciones (ya sea GlassFish o WildFly). Esta configuración es
  especialmente crítica cuando se ejecutan múltiples instancias del
  servidor de aplicaciones sobre el mismo computador.

- **Nombre del equipo (Hostname)**: Si la propiedad del sistema no se
  encuentra definida, la aplicación intenta resolver y utilizar el
  nombre de host de la máquina.

- **Valor por omisión**: Si la resolución del nombre de host falla por
  restricciones de red o del sistema operativo, la aplicación utiliza
  como último recurso la cadena "unknown-host-name".

Configurar explícitamente la propiedad
**native.process.monitor.node.id** es una práctica de administración
recomendada, ya que facilita la trazabilidad de los procesos asíncronos
y evita comportamientos impredecibles en el monitoreo nativo en
arquitecturas complejas.

### Envío de mensajes de tareas

Las aplicaciones generadas con **jee2** pueden enviar, a cada usuario,
un mensaje por correo electrónico y/o mensajería de texto (SMS), para
notificarle cuando él, o alguno de sus supervisados, tiene una o más
tareas nuevas; o cuando una tarea ha sido asignada, asumida, relevada,
abandonada, cancelada o finalizada. También es posible enviar mensajes
de advertencia a los supervisores cuando, al cabo de cierto tiempo, una
tarea no haya sido asignada o asumida por alguno de sus supervisados; o
cuando, al cabo de cierto tiempo, una tarea no haya sido finalizada.
Además, también es posible *escalar* estas advertencias, enviando un
mensaje al supervisor del último supervisor que recibió la advertencia.

La clase **NotifierBean** del paquete ***root*.ejb.core.mail**, que se
encuentra en el módulo EJB de la aplicación, es ejecutada periódicamente
para revisar la lista de tareas y enviar por correo electrónico los
mensajes que deban ser enviados en cada revisión. De forma
predeterminada, la revisión se ejecuta en el segundo 30 de los minutos
0, 15, 30 y 45 de cada hora de cada día. Para permitir especificar un
horario diferente, los proyectos maestros incluyen la instancia
**taskNotifierSchedule** de la clase **JobSchedule**.

La siguiente tabla muestra los campos de la clase **JobSchedule**. Cada
campo corresponde a un elemento de la anotación
[javax.ejb.Schedule](https://javaee.github.io/javaee-spec/javadocs/javax/ejb/Schedule.html).

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 24%" />
<col style="width: 64%" />
<col style="width: 10%" />
</colgroup>
<thead>
<tr>
<th><strong>Nombre</strong></th>
<th style="text-align: left;"><strong>Descripción</strong></th>
<th><strong>Default</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>second</td>
<td style="text-align: left;">Especifica uno o más segundos en un
minuto</td>
<td><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;0&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>minute</td>
<td style="text-align: left;">Especifica uno o más minutos en una
hora</td>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;0&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>hour</td>
<td style="text-align: left;">Especifica una o más horas en un día</td>
<td><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;0&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>dayOfWeek</td>
<td style="text-align: left;">Especifica uno o más días en una
semana</td>
<td><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;*&quot;</span> </span></code></pre></div></td>
</tr>
<tr>
<td>dayOfMonth</td>
<td style="text-align: left;">Especifica uno o más días en un mes</td>
<td><div class="sourceCode" id="cb5"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;*&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>month</td>
<td style="text-align: left;">Especifica uno o más meses en un año</td>
<td><div class="sourceCode" id="cb6"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;*&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>year</td>
<td style="text-align: left;">Especifica uno o más años</td>
<td><div class="sourceCode" id="cb7"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb7-1"><a href="#cb7-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;*&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>timezone</td>
<td style="text-align: left;">Especifica la zona horaria para evaluar la
programación</td>
<td><div class="sourceCode" id="cb8"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb8-1"><a href="#cb8-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;&quot;</span> </span></code></pre></div></td>
</tr>
<tr>
<td>info</td>
<td style="text-align: left;">Especifica información asociada al
temporizador</td>
<td><div class="sourceCode" id="cb9"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb9-1"><a href="#cb9-1" aria-hidden="true" tabindex="-1"></a><span class="st">&quot;&quot;</span></span></code></pre></div></td>
</tr>
<tr>
<td>persistent</td>
<td style="text-align: left;">Especifica si el temporizador que se crea
es persistente</td>
<td><div class="sourceCode" id="cb10"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb10-1"><a href="#cb10-1" aria-hidden="true" tabindex="-1"></a><span class="kw">false</span></span></code></pre></div></td>
</tr>
<tr>
<td>permanentlyDisabled</td>
<td style="text-align: left;">Especifica si el temporizador que se crea
está deshabilitado permanentemente.</td>
<td><div class="sourceCode" id="cb11"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb11-1"><a href="#cb11-1" aria-hidden="true" tabindex="-1"></a><span class="kw">false</span></span></code></pre></div></td>
</tr>
</tbody>
</table>

A continuación, se muestra el código utilizado para definir el horario
predeterminado.

``` java
taskNotifierSchedule.hour = "*";
taskNotifierSchedule.minute = "*/15";
taskNotifierSchedule.second = "30";
```

Se puede cambiar cualquiera de los campos del objeto
**taskNotifierSchedule** agregando el código necesario en el método
**configureGenerator** del proyecto maestro. La frecuencia de ejecución
predeterminada (cada 15 minutos) es adecuada en la mayoría de los casos.
La mayor frecuencia recomendada es cada 5 minutos. **La mayor frecuencia
que se debe especificar es cada minuto**. Una frecuencia más alta podría
impedir la ejecución del proceso.

Por otra parte, se puede especificar el plazo para enviar cada tipo de
mensaje mediante elementos de la [Anotación
ProcessOperationClass](meta-programacion-operaciones#anotación-processoperationclass).
Alternativamente, se puede agregar al proyecto generado una clase que
determine la fecha y hora para enviar los mensajes; para esto se deben
seguir los siguientes pasos:

- Crear el paquete ***root*.ejb.core.mail.impl** en el subdirectorio
  **src\main\java** del módulo EJB de la aplicación.

- Crear una clase EJB con el nombre **TareaUsuarioSchedulerImpl**, en el
  paquete creado en el paso anterior. La clase
  **TareaUsuarioSchedulerImpl** debe ser un bean de sesión sin estado,
  por lo que debe decorarse con la anotación **@Stateless**, y debe
  implementar la interfaz
  ***root*.ejb.core.mail.TareaUsuarioSchedulerLocal**.

- Codificar los métodos de la interfaz **TareaUsuarioSchedulerLocal** en
  la clase creada en el paso anterior.

La clase **NotifierBean** ejecuta los métodos de la clase que implementa
la interfaz **TareaUsuarioSchedulerLocal** según el horario definido con
**taskNotifierSchedule**. Los métodos de la interfaz
**TareaUsuarioSchedulerLocal** se describen a continuación.

Date getProximoNotificarDestinatario(TareaUsuarioCorreo tarea)

El método **getProximoNotificarDestinatario** se utiliza para obtener la
fecha y hora en la que se debe enviar el mensaje de notificación de
nueva tarea correspondiente a la tarea que el método recibe como
parámetro. El método se ejecuta solo para tareas para las que no se haya
enviado previamente el mensaje de notificación de nueva tarea. Si el
método retorna un valor menor que la fecha y hora actual, entonces se
enviará un mensaje de este tipo para esa tarea en ese momento.

Date getProximoNotificarSupervisor(TareaUsuarioCorreo tarea)

El método **getProximoNotificarSupervisor** se utiliza para obtener la
fecha y hora en la que se debe enviar el mensaje de notificación de
nueva tarea de usuarios subordinados correspondiente a la tarea que el
método recibe como parámetro. El método se ejecuta solo para tareas para
las que no se haya enviado previamente el mensaje de notificación de
nueva tarea de usuarios subordinados, ni ninguno de los mensajes de
advertencia (tarea no asignada y/o finalizada). Si el método retorna un
valor menor que la fecha y hora actual, entonces se enviará un mensaje
de este tipo para esa tarea en ese momento.

Date getProximoNotificarAsignacion(TareaUsuarioCorreo tarea)

El método **getProximoNotificarAsignacion** se utiliza para obtener la
fecha y hora en la que se debe enviar el mensaje de notificación de
asignación correspondiente a la tarea que el método recibe como
parámetro. De manera predeterminada, el método se ejecuta solo para
tareas para las que no se haya enviado previamente el mensaje de
notificación de asignación. Si el método retorna un valor menor que la
fecha y hora actual, entonces se enviará un mensaje de este tipo para
esa tarea en ese momento.

Date getProximoNotificarAsuncion(TareaUsuarioCorreo tarea)

El método **getProximoNotificarAsuncion** se utiliza para obtener la
fecha y hora en la que se debe enviar el mensaje de notificación de
asunción correspondiente a la tarea que el método recibe como parámetro.
De manera predeterminada, el método se ejecuta solo para tareas para las
que no se haya enviado previamente el mensaje de notificación de
asunción. Si el método retorna un valor menor que la fecha y hora
actual, entonces se enviará un mensaje de este tipo para esa tarea en
ese momento.

Date getProximoNotificarRelevacion(TareaUsuarioCorreo tarea)

El método **getProximoNotificarRelevacion** se utiliza para obtener la
fecha y hora en la que se debe enviar el mensaje de notificación de
relevación correspondiente a la tarea que el método recibe como
parámetro. De manera predeterminada, el método se ejecuta solo para
tareas para las que no se haya enviado previamente el mensaje de
notificación de relevación. Si el método retorna un valor menor que la
fecha y hora actual, entonces se enviará un mensaje de este tipo para
esa tarea en ese momento.

Date getProximoNotificarAbandono(TareaUsuarioCorreo tarea)

El método **getProximoNotificarAbandono** se utiliza para obtener la
fecha y hora en la que se debe enviar el mensaje de notificación de
abandono correspondiente a la tarea que el método recibe como parámetro.
De manera predeterminada, el método se ejecuta solo para tareas para las
que no se haya enviado previamente el mensaje de notificación de
abandono. Si el método retorna un valor menor que la fecha y hora
actual, entonces se enviará un mensaje de este tipo para esa tarea en
ese momento.

Date getProximoNotificarCancelacion(TareaUsuarioCorreo tarea)

El método **getProximoNotificarCancelacion** se utiliza para obtener la
fecha y hora en la que se debe enviar el mensaje de notificación de
cancelación correspondiente a la tarea que el método recibe como
parámetro. De manera predeterminada, el método se ejecuta solo para
tareas para las que no se haya enviado previamente el mensaje de
notificación de cancelación. Si el método retorna un valor menor que la
fecha y hora actual, entonces se enviará un mensaje de este tipo para
esa tarea en ese momento.

Date getProximoNotificarFinalizacion(TareaUsuarioCorreo tarea)

El método **getProximoNotificarFinalizacion** se utiliza para obtener la
fecha y hora en la que se debe enviar el mensaje de notificación de
finalización correspondiente a la tarea que el método recibe como
parámetro. De manera predeterminada, el método se ejecuta solo para
tareas para las que no se haya enviado previamente el mensaje de
notificación de finalización. Si el método retorna un valor menor que la
fecha y hora actual, entonces se enviará un mensaje de este tipo para
esa tarea en ese momento.

Date getProximoAdvertirAsignar(TareaUsuarioCorreo tarea)

El método **getProximoAdvertirAsignar** se utiliza para obtener la fecha
y hora en la que se debe enviar el próximo mensaje de advertencia de
tarea no asignada correspondiente a la tarea que el método recibe como
parámetro. El método se ejecuta solo para tareas para las que no se haya
enviado previamente un mensaje de advertencia de tarea no finalizada. Si
el método retorna un valor menor que la fecha y hora actual y, cuando ya
se haya enviado un mensaje de este tipo, mayor que la fecha y hora del
último mensaje enviado, entonces se enviará un mensaje de este tipo para
esa tarea en ese momento.

Date getProximoAdvertirFinalizar(TareaUsuarioCorreo tarea)

El método **getProximoAdvertirFinalizar** se utiliza para obtener la
fecha y hora en la que se debe enviar el próximo mensaje de advertencia
de tarea no finalizada correspondiente a la tarea que el método recibe
como parámetro. Si el método retorna un valor menor que la fecha y hora
actual y, cuando ya se haya enviado un mensaje de este tipo, mayor que
la fecha y hora del último mensaje enviado, entonces se enviará un
mensaje de este tipo para esa tarea en ese momento.

Date getProximoEscalarAsignar(TareaUsuarioCorreo tarea)

El método **getProximoEscalarAsignar** se utiliza para obtener la fecha
y hora en la que se debe enviar el próximo mensaje de escalamiento de
advertencia de tarea no asignada correspondiente a la tarea que el
método recibe como parámetro. El método se ejecuta solo para tareas para
las que no se haya enviado previamente un mensaje de escalamiento de
advertencia de tarea no finalizada. Si el método retorna un valor menor
que la fecha y hora actual y, cuando ya se haya enviado un mensaje de
este tipo, mayor que la fecha y hora del último mensaje enviado,
entonces se enviará un mensaje de este tipo para esa tarea en ese
momento.

Date getProximoEscalarFinalizar(TareaUsuarioCorreo tarea)

El método **getProximoEscalarFinalizar** se utiliza para obtener la
fecha y hora en la que se debe enviar el próximo mensaje de escalamiento
de advertencia de tarea no finalizada correspondiente a la tarea que el
método recibe como parámetro. Si el método retorna un valor menor que la
fecha y hora actual y, cuando ya se haya enviado un mensaje de este
tipo, mayor que la fecha y hora del último mensaje enviado, entonces se
enviará un mensaje de este tipo para esa tarea en ese momento.

### Personalización de correos de tareas

La clase **NotifierBean** es ejecutada periódicamente para revisar la
lista de tareas y enviar por correo electrónico los mensajes que deban
ser enviados en cada revisión. El asunto, el texto del mensaje y los
destinatarios tienen valores predeterminados para cada tipo de mensaje
enviado que resultan apropiados en la mayoría de los casos; sin embargo,
estos valores pueden ser personalizados. Para personalizar los correos
de tareas se deben seguir los siguientes pasos:

- Crear el paquete ***root*.ejb.core.mail.impl** en el subdirectorio
  **src\main\java** del módulo EJB de la aplicación.

- Crear una clase EJB con el nombre **CorreoTareaWriterImpl**, en el
  paquete creado en el paso anterior. La clase debe ser un bean de
  sesión sin estado, por lo que debe decorarse con la anotación
  **@Stateless**, y debe implementar la interfaz ***root*.ejb.core.mail.
  CorreoTareaWriterLocal**.

- Codificar los métodos de la interfaz **CorreoTareaWriterLocal** en la
  clase creada en el paso anterior.

Todos los métodos de la interfaz **CorreoTareaWriterLocal** reciben como
único parámetro una instancia de la clase **CorreoTarea**. La instancia
de la tarea que corresponde al mensaje se puede obtener utilizando el
método **getTarea()** de **CorreoTarea**. Otros métodos de
**CorreoTarea** permiten personalizar el asunto, el texto del mensaje y
los destinatarios del correo. Específicamente:

- El asunto se puede establecer utilizando el método **setAsunto(String
  asunto)**.

- El mensaje se puede establecer utilizando el método
  **setMensaje(String mensaje)**. El mensaje predeterminado consta de
  las siguientes secciones: prólogo, descripción, detalle, transiciones,
  hipervínculo y epílogo. Con el método
  **getSeccionMensajePredeterminado (SeccionMensajeCorreoTarea
  seccion)** se puede obtener el texto de cada sección, lo que facilita
  establecer un mensaje personalizado que incorpore secciones del
  predeterminado. En tales casos, el mensaje personalizado debe comenzar
  con el prólogo y finalizar con el epílogo; las demás secciones son
  opcionales.

- Se pueden agregar direcciones de correo a la lista de destinatarios
  utilizando los métodos **addDireccionAdicional(String direccion)** y
  **addDireccionesAdicionales(Set\<String\> direcciones)**.

- Se pueden agregar direcciones de correo a la lista de destinatarios a
  los que se envía una copia del mensaje utilizando los métodos
  **addDireccionCCAdicional(String direccion)** y
  **addDireccionesCCAdicionales(Set\<String\> direcciones)**.

Los métodos de la interfaz **CorreoTareaWriterLocal** se describen a
continuación.

void notificarDestinatario(CorreoTarea correo)

El método **notificarDestinatario** se utiliza para personalizar el
correo de notificación de nuevas tareas que el método recibe como
parámetro.

void notificarSupervisor(CorreoTarea correo)

El método **notificarSupervisor** se utiliza para personalizar el correo
de notificación de nuevas tareas, dirigido a los supervisores, que el
método recibe como parámetro.

void notificarAsignacion(CorreoTarea correo)

El método **notificarAsignacion** se utiliza para personalizar el correo
de notificación de asignación de tareas que el método recibe como
parámetro.

void notificarAsuncion(CorreoTarea correo)

El método **notificarAsuncion** se utiliza para personalizar el correo
de notificación de asunción de tareas, dirigido a los supervisores, que
el método recibe como parámetro.

void notificarRelevacion(CorreoTarea correo)

El método **notificarRelevacion** se utiliza para personalizar el correo
de notificación de relevación de tareas que el método recibe como
parámetro.

void notificarAbandono(CorreoTarea correo)

El método **notificarAbandono** se utiliza para personalizar el correo
de notificación de abandono de tareas, dirigido a los supervisores, que
el método recibe como parámetro.

void notificarCancelacion(CorreoTarea correo)

El método **notificarCancelacion** se utiliza para personalizar el
correo de notificación de cancelación de tareas que el método recibe
como parámetro.

void notificarFinalizacion(CorreoTarea correo)

El método **notificarFinalizacion** se utiliza para personalizar el
correo de notificación de finalización de tareas, dirigido a los
supervisores, que el método recibe como parámetro.

void advertirAsignar(CorreoTarea correo)

El método **advertirAsignar** se utiliza para personalizar el correo de
advertencia de tareas aún no asignadas, dirigido a los supervisores, que
el método recibe como parámetro.

void advertirFinalizar(CorreoTarea correo)

El método **advertirFinalizar** se utiliza para personalizar el correo
de advertencia de tareas aún no finalizadas, dirigido a los
supervisores, que el método recibe como parámetro.

void escalarAsignar(CorreoTarea correo)

El método **escalarAsignar** se utiliza para personalizar el correo de
advertencia de tareas aún no asignadas, dirigido a los supervisores de
los supervisores, que el método recibe como parámetro.

void escalarFinalizar(CorreoTarea correo)

El método **escalarFinalizar** se utiliza para personalizar el correo de
advertencia de tareas aún no finalizadas, dirigido a los supervisores de
los supervisores, que el método recibe como parámetro.

### Implementación del servicio de mensajería de texto

La clase **TwilioTexterBean** del paquete ***root*.ejb.core.sms**, que
se encuentra en el módulo EJB de la aplicación, implementa la mensajería
de texto utilizando a [Twilio](https://www.twilio.com/) como proveedor
del servicio. El capítulo **Uso de Twilio SMS** del documento [Uso de
Servicios en la Nube](#UsoServiciosNube) contiene la información
necesaria para generar y configurar sus aplicaciones de forma que puedan
utilizar el servicio de mensajería de Twilio.

La clase **TelemoTexterBean** del paquete ***root*.ejb.core.sms**, que
se encuentra en el módulo EJB de la aplicación, implementa la mensajería
de texto utilizando a [Telemo Group](https://www.telemogroup.com/) como
proveedor del servicio. El documento **Uso de Telemo SMS** del documento
[Uso de Servicios en la Nube](#UsoServiciosNube) contiene la información
necesaria para generar y configurar sus aplicaciones de forma que puedan
utilizar el servicio de mensajería de Telemo Group.

El método [setDefaultSMSProvider](meta-programacion-proyectos#método-setdefaultsmsprovider) permite
especificar cual será el proveedor de mensajería de texto
predeterminado.

Para utilizar otro proveedor de mensajería, se deben seguir los
siguientes pasos:

- Crear el paquete ***root*.ejb.core.sms.impl** en el subdirectorio
  **src\main\java** del módulo EJB de la aplicación.

- Crear una clase EJB con el nombre **TexterImpl**, en el paquete creado
  en el paso anterior. La clase debe ser un bean de sesión sin estado,
  por lo que debe decorarse con la anotación **@Stateless**, y debe
  implementar la interfaz ***root*.ejb.core.sms.TexterLocal**.

- Codificar el método **sendMessages** de la interfaz **TexterLocal** en
  la clase creada en el paso anterior.

### Personalización de mensajes de texto de tareas

La clase **NotifierBean** es ejecutada periódicamente para revisar la
lista de tareas y enviar por mensajería de texto los mensajes que deban
ser enviados en cada revisión. El texto de los mensajes tiene valores
predeterminados para cada tipo de mensaje, que resultan apropiados en la
mayoría de los casos; sin embargo, estos valores pueden ser
personalizados. Para personalizar los mensajes de texto se deben seguir
los siguientes pasos:

- Crear el paquete ***root*.ejb.core.sms.impl** en el subdirectorio
  **src\main\java** del módulo EJB de la aplicación.

- Crear una clase EJB con el nombre **MensajeTextoTareaWriterImpl**, en
  el paquete creado en el paso anterior. La clase debe ser un bean de
  sesión sin estado, por lo que debe decorarse con la anotación
  **@Stateless**, y debe implementar la interfaz ***root*.ejb.core.sms.
  MensajeTextoTareaWriterLocal**.

- Codificar los métodos de la interfaz **MensajeTextoTareaWriterLocal**
  en la clase creada en el paso anterior. Todos los métodos de la
  interfaz tienen una implementación predeterminada, de modo que solo es
  necesario codificar los que correspondan a los mensajes que se desea
  personalizar.

Los métodos de la interfaz **MensajeTextoTareaWriterLocal** se describen
a continuación.

String notificarDestinatario()

El método **notificarDestinatario** se utiliza para obtener el texto del
mensaje SMS de notificación de nuevas tareas.

String notificarSupervisor()

El método **notificarSupervisor** se utiliza para obtener el texto del
mensaje SMS de notificación de nuevas tareas, dirigido a los
supervisores.

String notificarAsignacion()

El método **notificarAsignacion** se utiliza para obtener el texto del
mensaje SMS de notificación de asignación de tareas.

String notificarAsuncion()

El método **notificarAsuncion** se utiliza para obtener el texto del
mensaje SMS de notificación de asunción de tareas, dirigido a los
supervisores.

String notificarRelevacion()

El método **notificarRelevacion** se utiliza para obtener el texto del
mensaje SMS de notificación de relevación de tareas.

String notificarAbandono()

El método **notificarAbandono** se utiliza para obtener el texto del
mensaje SMS de notificación de abandono de tareas, dirigido a los
supervisores.

String notificarCancelacion()

El método **notificarCancelacion** se utiliza obtener el texto del
mensaje SMS de notificación de cancelación de tareas.

String notificarFinalizacion()

El método **notificarFinalizacion** se utiliza para obtener el texto del
mensaje SMS de notificación de finalización de tareas.

String advertirAsignar()

El método **advertirAsignar** se utiliza para obtener el texto del
mensaje SMS de advertencia de tareas aún no asignadas, dirigido a los
supervisores.

String advertirFinalizar()

El método **advertirFinalizar** se utiliza para obtener el texto del
mensaje SMS de advertencia de tareas aún no finalizadas, dirigido a los
supervisores.

String escalarAsignar()

El método **escalarAsignar** se utiliza para obtener el texto del
mensaje SMS de advertencia de tareas aún no asignadas, dirigido a los
supervisores de los supervisores.

String escalarFinalizar()

El método **escalarFinalizar** se utiliza para obtener el texto del
mensaje SMS de advertencia de tareas aún no finalizadas, dirigido a los
supervisores de los supervisores.

### Envío de mensajes de procesos de negocio

En la sección [Envío de mensajes de
tareas](#envío-de-mensajes-de-tareas) se describe como las aplicaciones
generadas con **jee2** pueden enviar, a cada usuario, un mensaje por
correo electrónico y/o mensajería de texto (SMS), para notificarle
cuando él, o alguno de sus supervisados, tiene tareas que realizar.

Al ejecutar algunas operaciones de negocio, también podría ser necesario
enviar correos a personas que no tengan la responsabilidad de realizar
tareas. Para enviar tales correos se deben seguir los siguientes pasos:

- Crear el paquete ***root*.ejb.core.mail.impl** en el subdirectorio
  **src\main\java** del módulo EJB de la aplicación.

- Crear una clase EJB con el nombre **CorreoWriterImpl**, en el paquete
  creado en el paso anterior. La clase **CorreoWriterImpl** debe ser un
  bean de sesión sin estado, razón por la cual debe decorarse con la
  anotación **@Stateless**, y debe implementar la interfaz
  ***root*.ejb.core.mail.CorreoWriterLocal**.

- Codificar los métodos de la interfaz **CorreoWriterLocal** en la clase
  creada en el paso anterior.

Actualmente la interfaz **CorreoWriterLocal** tiene un solo método, el
cual se describe a continuación.

List\<Correo\> getCorreos(BusinessProcessMessage message, Recurso
recurso)

El método **getCorreos** recibe como parámetros el mensaje
correspondiente a la operación de negocio ejecutada y la instancia del
recurso sobre la cual se ejecutó la operación. Este último parámetro
solo tiene valor cuando se trata de una operación de instancia; si se
trata de una operación de clase, su valor es `null`. El método
**getCorreos** debe producir y retornar la lista de correos que se deben
enviar. El método debe retornar `null` cuando no haya que enviar
correos. Los correos de la lista se enviarán asincrónicamente, de manera
que el envío no afecte el tiempo de respuesta del proceso de negocio que
espera el usuario.

En el siguiente ejemplo produce una lista que contiene un solo correo,
el cual se envía al usuario cada vez que sus autorizaciones son
sincronizadas.

``` java
@Named
@Stateless
public class CorreoWriterImpl implements CorreoWriterLocal {

    @Override
    public List<Correo> getCorreos(
    BusinessProcessMessage message, Recurso recurso) {
        if (message instanceof UsuarioSincronizarMessage
        &&  recurso instanceof Usuario) {
            return getCorreos(
                (UsuarioSincronizarMessage) message, (Usuario) recurso);
        }
        return null;
    }

    private List<Correo> getCorreos(
    UsuarioSincronizarMessage message, Usuario usuario) {
        if (CondicionEjeFunEnumeration.EJECUTADO_SIN_ERRORES.
        equals(message.getCondicion())) {
            String direccion = usuario.getCorreoElectronico();
            if (direccion != null) {
                String asunto = "sincronización de autorizaciones";
                String mensaje = message.getMensaje();
                Correo correo = new Correo(asunto, mensaje, direccion);
                return Arrays.asList(correo);
            }
        }
        return null;
    }

}
```

La clase ***root*.ejb.core.mail.Correo** tiene los siguientes
constructores púbicos:

``` java
Correo(String asunto, String mensaje, Collection<String> direcciones)
Correo(String asunto, String mensaje, String... direcciones)
```

Ambos constructores tienen como parámetros el texto del asunto, el texto
del mensaje y el conjunto de direcciones de correo electrónico a las que
se debe enviar el correo. El texto del mensaje puede ser HTML. La única
diferencia entre ambos constructores es que el parámetro `direcciones`
puede ser una colección o un arreglo. En el ejemplo anterior se utiliza
el segundo constructor, con un arreglo de una sola dirección.

### Refinación de la interfaz de usuario Web

- [Asistentes de páginas Web
  generadas](#asistentes-de-páginas-web-generadas)

- [Extensión de páginas Web
  generadas](#extensión-de-páginas-web-generadas)

- [Extensión de arquetipos de entidad de páginas Web
  generadas](#extensión-de-arquetipos-de-entidad-de-páginas-web-generadas)

- [Agregar snippets a páginas Web](#agregar-snippets-a-páginas-web)

- [Agregar componentes compuestos para los
  snippets](#agregar-componentes-compuestos-para-los-snippets)

- [Agregar un layout de páginas
  Web](#agregar-un-layout-de-páginas-web-personalizado)

- [Agregar archivos de imágenes para sustituir los
  generados](#agregar-archivos-de-imágenes-para-sustituir-los-generados.)

- [Agregar archivos CSS](#agregar-archivos-css)

- [Agregar páginas Web](#agregar-páginas-web)

- [Agregar un dashboard como página de
  inicio](#agregar-un-dashboard-como-página-de-inicio)

- [Especificar la página de inicio
  predeterminada](#especificar-la-página-de-inicio-predeterminada)

- [Especificar el archivo y el documento incrustado de ayuda de páginas
  Web](#especificar-el-archivo-y-el-documento-incrustado-de-ayuda-de-páginas-web)

- [Establecer la visibilidad y la etiqueta de los botones de la barra de
  botones de
  acción](#establecer-la-visibilidad-y-la-etiqueta-de-los-botones-de-la-barra-de-botones-de-acción)

- [Ajustes al menú de la aplicación](#_Ajustes_al_menú)

- [Lista de temas de interfaz
  gráfica](#lista-de-temas-de-interfaz-gráfica)

- [Lista de días feriados](#lista-de-días-feriados)

- [Lista de sitios Web permitidos o no
  permitidos](#lista-de-sitios-web-permitidos-o-no-permitidos)

- [Lista de formatos de archivos restringidos o no restringidos para la
  descarga](#lista-de-formatos-de-archivos-restringidos-o-no-restringidos-para-la-descarga)

- [Generación de mapas de Google
  Maps](#generación-de-mapas-de-google-maps)

- [Sincronización de Permisos de
  Usuario](#sincronización-de-permisos-de-usuario)

- [Internacionalización de la
  aplicación](#internacionalización-de-la-aplicación)

- [Directorio de contenido estático seguro para la
  aplicación](#directorio-de-contenido-estático-seguro-para-la-aplicación)

#### Asistentes de páginas Web generadas

Para cada página Web generada (archivo con extensión `.xhtml` generado
en algún subdirectorio de src\main\webapp\views\base\crop) también se
genera una clase Java con el mismo nombre (en algún paquete creado en el
directorio src\more\java), la cual implementa los métodos utilizados por
la página. Los principales métodos de la clase Java generada pueden ser
sustituidos o complementados mediante una clase *Asistente*. Las clases
asistentes deben implementar una de las interfaces de asistencia,
dependiendo de la página que será asistida. Las interfaces de asistencia
incluyen un método para establecer la página asistida y los métodos
asistidos de esa clase de página. Las interfaces de asistencia son:

- `AsistentePaginaConsulta`

- `AsistentePaginaRegistro`

- `AsistentePaginaProcesamiento`.

Adicionalmente, las clases asistentes deben extender la clase
`AbstractDependentBean` y estar decoradas con las anotaciones `@Named` y
`@Dependent`, como se muestra en el siguiente ejemplo.

``` java
@Named
@Dependent
public class AsistenteCliente34 extends AbstractDependentBean
    implements AsistentePaginaProcesamiento<Cliente> {
    @Override
    @PostConstruct
    public void postConstruct() {
        super.postConstruct();
    }
    @Override
    @PreDestroy
    public void preDestroy() {
        super.preDestroy();
    }
    private PaginaProcesamiento<Cliente> paginaAsistida;
    @Override
    public PaginaProcesamiento<Cliente> getPaginaAsistida() {
        return paginaAsistida;
    }
    @Override
    public void setPaginaAsistida(PaginaBase<Cliente> pagina) {
        paginaAsistida = (PaginaProcesamiento<Cliente>) pagina;
    }
    @Override
    public String aplicar() {
        return paginaAsistida.aplicar(true);
    }
    @Override
    public String procesar() {
        return paginaAsistida.procesar(true);
    }
}
```

En el ejemplo anterior, la clase asistente **AsistenteCliente34**
ejecuta dos métodos no asistidos de la clase de la página, **aplicar** y
**procesar**, utilizando true como argumento para el parámetro
**sinAsistencia**. Eso es lo mismo que hace la implementación por
default de estos métodos, por lo que se obtendría el mismo resultado
simplemente omitiendo su implementación en la clase asistente. Salvo los
métodos `getPaginaAsistida` y `setPaginaAsistida`, todos los métodos de
las interfaces de asistencia tienen una implementación por default. De
esta forma se pueden sustituir o complementar solo algunos métodos, y
dejar que el resto ejecute el método generado en la interfaz de
asistencia que, por lo general, hace callback al correspondiente método
en la clase de la página.

La forma más rápida y sencilla de comenzar la programación de una clase
asistente es utilizar una de las plantillas de asistentes de página
generadas; su generación se puede controlar utilizando el elemento
**assistants** de la anotación [EntityCodeGen](meta-programacion-entidades-parte-1#anotación-entitycodegen)
de la meta-entidad y el [atributo
extraordinario](meta-programacion-proyectos#atributos-extraordinarios-predefinidos-para-los-proyectos-maestros)
DISABLE_PAGE_ASSISTANT_GENERATION al proyecto maestro. **Las plantillas
que ya existen no son regeneradas**.

##### *Asistentes para múltiples páginas*

También es posible construir asistentes que sean utilizados por más de
una página. Al ejecutar una página, ésta busca primero un asistente cuyo
nombre sea el nombre de la clase de la página con el prefijo
`asistente`. En el ejemplo anterior, no se especifica el nombre del bean
JSF (elemento value de la anotación @Named) y, por default, su valor es
`asistenteCliente34`, el cual satisface la primera búsqueda hecha por la
página `Cliente34`. Si la página no consigue un asistente con ese
nombre, entonces buscará otro, cuyo nombre tendrá un prefijo que
dependerá de la interfaz implementada por la página, seguido del nombre
de la clase de la entidad principal de la página. En el ejemplo
anterior, si la página `Cliente34` no encuentra el asistente
`asistenteCliente34`, entonces buscará
`asistentePaginaProcesamientoCliente`, ya que `Cliente34` es una página
de procesamiento (página que implementa `PaginaProcesamiento`) de la
entidad `Cliente`. Finalmente, si la página aún no consigue su
asistente, entonces buscará otro, con el prefijo `asistentePaginaBase`,
seguido del nombre de la clase de la entidad principal de la página. En
el ejemplo anterior, buscará `asistentePaginaBaseCliente`. El siguiente
cuadro muestra los prefijos utilizados para la búsqueda, en el orden en
el que se utilizan.

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 41%" />
<col style="width: 58%" />
</colgroup>
<thead>
<tr>
<th><strong>Si la página implementa:</strong></th>
<th><strong>busca un asistente con prefijo:</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a>PaginaRegistro</span></code></pre></div></td>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a>asistentePaginaRegistro</span></code></pre></div></td>
</tr>
<tr>
<td><code>PaginaConsulta</code></td>
<td><code>asistentePaginaConsulta</code></td>
</tr>
<tr>
<td><code>PaginaProcesamiento</code></td>
<td><code>asistentePaginaProcesamiento</code></td>
</tr>
<tr>
<td><code>PaginaBase</code></td>
<td><code>asistentePaginaBase</code></td>
</tr>
</tbody>
</table>

Como se puede apreciar, el prefijo corresponde a la interfaz de
asistencia que debería implementar la clase asistente. Por ejemplo:

- `asistentePaginaRegistroCliente` debería implementar la interfaz
  `AsistentePaginaRegistro`, y sería utilizado por cualquier página de
  registro de la entidad `Cliente`.

- `asistentePaginaConsultaCliente`, la interfaz
  `AsistentePaginaConsulta`, y sería utilizado por cualquier página de
  consulta de la entidad `Cliente`.

- `asistentePaginaProcesamientoCliente`, debería implementar la interfaz
  `AsistentePaginaProcesamiento`, y sería utilizado por cualquier página
  de procesamiento de la entidad `Cliente`.

- `asistentePaginaBaseCliente`, la interfaz `AsistentePaginaBase`, y
  sería utilizado por cualquier página de la entidad `Cliente`; esto
  sería suficiente si solo es necesario asistir métodos de la interfaz
  `AsistentePaginaBase` en todas las páginas de la entidad `Cliente`.
  Alternativamente, `asistentePaginaBaseCliente` podría implementar la
  interfaz `AsistentePaginaRegistro`, y así sería utilizado por
  cualquier página de registro y/o consulta de la entidad `Cliente`, ya
  que `AsistentePaginaRegistro` extiende `AsistentePaginaConsulta`, que
  a su vez extiende `AsistentePaginaBase`.

#### Extensión de páginas Web generadas

Para cada página Web generada (archivo con extensión `.xhtml` generado
en algún subdirectorio de src\main\webapp\views\base\crop) también se
genera una clase Java con el mismo nombre (en algún paquete creado en el
directorio src\more\java), la cual implementa los métodos utilizados por
la página. Por lo general, la clase generada será una clase concreta y
estará decorada con las anotaciones `@Named` y `@ViewScoped`; el nombre
del bean JSF será el nombre de la clase (y de la página) con la primera
letra en minúscula.

En algunos casos podría ser necesario complementar o modificar el
comportamiento de las páginas generadas. Esto se puede lograr agregando
al proyecto clases que extiendan las clases Java que utilizan las
páginas generadas. Esas clases se deben agregar en algún paquete creado
en el directorio src\main\java. Las clases agregadas deben estar
decoradas con las anotaciones `@Named` y `@ViewScoped` y deben incluir
los métodos `postConstruct` y `preDestroy`. La anotación `@Named` debe
especificar nombre del bean JSF (el nombre de la clase extendida con la
primera letra en minúscula). Por ejemplo, para extender la clase
`RastroFuncion11` generada en el paquete
`xyz101.web.consulta.recursos.auditoria.pages`, la clase agregada sería
así:

`@Named`

`@ViewScoped`

`public class RastroFuncion11`

`extends xyz101.web.consulta.recursos.auditoria.pages.RastroFuncion11 {`

` @Override`

` @PostConstruct`

` public void postConstruct() {`

` super.postConstruct();`

` }`

` @Override`

` @PreDestroy`

` public void preDestroy() {`

` super.preDestroy();`

` }`

`}`

Además, es necesario que las clases generadas sean abstractas, no estén
decoradas con las anotaciones `@Named` y `@ViewScoped`, y sus métodos
`postConstruct` y `preDestroy` no estén decorados con las anotaciones
`@PostConstruct` y `@PreDestroy`. Esto último se logra agregando
atributos al proyecto, ejecutando el método
[addAttribute](#método-addattribute-1) en el método **addAttributes**
del proyecto maestro. En el siguiente ejemplo se muestra como agregar
los atributos necesarios para que las clases de las páginas
RastroFuncion11 y RastroFuncion12 sean generadas como abstractas y sin
anotaciones.

``` java
    @Override
    public void addAttributes() {
        super.addAttributes();
        addAttribute(Page.class, "RastroFuncion11",
            KVP.join(PageAttributeKeys.ABSTRACT, true)
        );
        addAttribute(Page.class, "RastroFuncion12",
            KVP.join(PageAttributeKeys.ABSTRACT, true)
        );
    }
```

A partir de la versión 5.0, en lugar utilizar el método **addAttribute**
se recomienda utilizar el método **addPageAbstractAttribute**, como se
ilustra en el siguiente ejemplo.

``` java
    @Override
    public void addAttributes() {
        super.addAttributes();
        addPageAbstractAttribute("RastroFuncion11");
        addPageAbstractAttribute("RastroFuncion12");
    }
```

#### Extensión de arquetipos de entidad de páginas Web generadas

Para cada página Web generada (archivo con extensión `.xhtml` generado
en algún subdirectorio de src\main\webapp\views\base\crop) también se
genera una clase Java con el mismo nombre (en algún paquete creado en el
directorio src\more\java), la cual implementa los métodos utilizados por
la página. Todas las clases Java (beans JSF) de páginas de consulta y
registro de una misma entidad extienden una clase, conocida como
*arquetipo de entidad*, que contiene los métodos comunes a las
diferentes presentaciones (Tabular, Árbol y Forma, con o sin pestañas) y
formatos de página (Independiente, Maestro/Detalle) de esa entidad; de
manera que, en la mayoría de los casos, en lugar de extender el bean JSF
de la página, se puede extender el *arquetipo*.

Las clases que extienden arquetipos deben ser clases abstractas y se
deben agregar en algún paquete creado en el directorio src\main\java. El
nombre del paquete debe ser el nombre del paquete del arquetipo
extendido más un sufijo, y el nombre de la clase debe ser el mismo
nombre de la clase extendida, con o sin un sufijo. Además, es necesario
que los beans JSF de páginas generadas extiendan los arquetipos
agregados en lugar de los generados; esto se logra agregando atributos a
la entidad, ejecutando el método [addAttribute](#método-addattribute-1)
en el método **addAttributes** del proyecto maestro. En el siguiente
ejemplo se muestra como agregar los atributos necesarios para que los
beans JSF de las páginas de la entidad RastroFuncion utilicen el
arquetipo ArquetipoPaginaRastroFuncion**X** del paquete
***root***.web.archetypes.**ext** (donde ***root*** corresponde al
paquete raíz del proyecto generado), el cual extiende el arquetipo
generado.

``` java
    @Override
    public void addAttributes() {
        super.addAttributes();
        Entity rastroFuncion = getEntity(RastroFuncion.class);
        rastroFuncion.addAttribute(
            EntityAttributeKeys.PAGE_ARCHETYPE_CLASS_NAME_SUFFIX,
            "X"
        );
        rastroFuncion.addAttribute(
            EntityAttributeKeys.PAGE_ARCHETYPE_PACKAGE_NAME_SUFFIX,
           "ext"
        );
    }
```

#### Agregar snippets a páginas Web

En algunos casos podría ser necesario agregar código a los archivos
xhtml de las páginas Web.

Los archivos xhtml de las páginas generadas utilizan un layout que
permite incluir otros archivos de código xhtml (snippets) en el
encabezado de la página (elemento `<h:head>`), en la barra de botones de
acción, antes y después del componente principal, y antes, después y
adentro del encabezado del maestro (en las páginas Maestro/Detalle). Se
pueden agregar snippets a las diferentes vistas (páginas) de las
entidades, mediante los elementos de las anotaciones
[EntityTableView](meta-programacion-entidades-parte-1#anotación-entitytableview),
[EntityDetailView](meta-programacion-entidades-parte-1#anotación-entitydetailview),
[EntityTreeView](meta-programacion-entidades-parte-1#anotación-entitytreeview) y
[EntityConsoleView](meta-programacion-entidades-parte-1#anotación-entityconsoleview).

Si fuese necesario, los beans JSF de las páginas se pueden extender como
se explica en la sección [Extensión de páginas Web
generadas](#extensión-de-páginas-web-generadas) para sobrescribir
(@Override) los métodos generados que devuelven la ruta de los snippets
agregados. La siguiente tabla muestra los métodos generados que
corresponden a elementos de las anotaciones **EntityTableView**,
**EntityDetailView**, **EntityTreeView**, **EntityConsoleView** y
**EntityMasterView**.

<table style="width:100%;" data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 38%" />
<col style="width: 22%" />
<col style="width: 39%" />
</colgroup>
<thead>
<tr>
<th><strong>Método</strong></th>
<th><strong>Anotación</strong></th>
<th><strong>Elemento</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="2">getHeadSnippetPath</td>
<td>EntityTableView<br />
EntityDetailView<br />
EntityTreeView</td>
<td><p>readingViewHeadSnippet</p>
<p>writingViewHeadSnippet</p></td>
</tr>
<tr>
<td>EntityConsoleView</td>
<td>headSnippet</td>
</tr>
<tr>
<td rowspan="2">getNorthEastSnippetPath</td>
<td>EntityTableView<br />
EntityDetailView<br />
EntityTreeView</td>
<td><p>readingViewEasternToolbarSnippet</p>
<p>writingViewEasternToolbarSnippet</p></td>
</tr>
<tr>
<td>EntityConsoleView</td>
<td>easternToolbarSnippet</td>
</tr>
<tr>
<td rowspan="2">getNorthWestSnippetPath</td>
<td>EntityTableView<br />
EntityDetailView<br />
EntityTreeView</td>
<td><p>readingViewWesternToolbarSnippet</p>
<p>writingViewWesternToolbarSnippet</p></td>
</tr>
<tr>
<td>EntityConsoleView</td>
<td>westernToolbarSnippet</td>
</tr>
<tr>
<td rowspan="4">getAboveMainSnippetPath</td>
<td>EntityTableView</td>
<td><p>readingViewAboveTableSnippet</p>
<p>writingViewAboveTableSnippet</p></td>
</tr>
<tr>
<td>EntityDetailView</td>
<td><p>readingViewAboveDetailSnippet</p>
<p>writingViewAboveDetailSnippet</p></td>
</tr>
<tr>
<td>EntityTreeView</td>
<td><p>readingViewAboveTreeSnippet</p>
<p>writingViewAboveTreeSnippet</p></td>
</tr>
<tr>
<td>EntityConsoleView</td>
<td>aboveProcessingPanelSnippet</td>
</tr>
<tr>
<td rowspan="4">getBelowMainSnippetPath</td>
<td>EntityTableView</td>
<td><p>readingViewBelowTableSnippet</p>
<p>writingViewBelowTableSnippet</p></td>
</tr>
<tr>
<td>EntityDetailView</td>
<td><p>readingViewBelowDetailSnippet</p>
<p>writingViewBelowDetailSnippet</p></td>
</tr>
<tr>
<td>EntityTreeView</td>
<td><p>readingViewBelowTreeSnippet</p>
<p>writingViewBelowTreeSnippet</p></td>
</tr>
<tr>
<td>EntityConsoleView</td>
<td>belowProcessingPanelSnippet</td>
</tr>
<tr>
<td>getAboveMasterHeadingSnippetPath</td>
<td rowspan="3">EntityMasterView</td>
<td>aboveHeadingSnippet</td>
</tr>
<tr>
<td>getBelowMasterHeadingSnippetPath</td>
<td>belowHeadingSnippet</td>
</tr>
<tr>
<td>getInsideMasterHeadingSnippetPath</td>
<td>insideHeadingSnippet</td>
</tr>
</tbody>
</table>

También es posible agregar un snippet diferente a cada una de las
páginas Maestro/Detalle en las que la entidad es el Maestro, ya que los
snippets especificados mediante elementos de anotaciones **ManyToOne**
de propiedades que hacen referencia a la entidad tienen precedencia
sobre los especificados con la anotación **EntityMasterView**. La
siguiente tabla muestra los métodos generados que corresponden a
elementos de la anotación **ManyToOne**.

| **Método**                        | **Elemento**               |
|-----------------------------------|----------------------------|
| getAboveMasterHeadingSnippetPath  | aboveMasterHeadingSnippet  |
| getBelowMasterHeadingSnippetPath  | belowMasterHeadingSnippet  |
| getInsideMasterHeadingSnippetPath | insideMasterHeadingSnippet |

La anotación **EntityTableView** también permite agregar snippets en
columnas de la tabla en las páginas de consulta y/o registro tabular,
específicamente en las columnas de botones de acción, iconos de
información y número de la fila. La siguiente tabla muestra los métodos
generados que corresponden a elementos de la anotación
**EntityTableView**.

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th><strong>Método</strong></th>
<th><strong>Elemento</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>getRowActionSnippetPath</td>
<td>readingViewRowActionSnippet<br />
writingViewRowActionSnippet</td>
</tr>
<tr>
<td>getRowStatusSnippetPath</td>
<td>readingViewRowStatusSnippet<br />
writingViewRowStatusSnippet</td>
</tr>
<tr>
<td>getRowNumberSnippetPath</td>
<td>readingViewRowNumberSnippet<br />
writingViewRowNumberSnippet</td>
</tr>
</tbody>
</table>

Si una entidad tiene colecciones, las páginas de consulta y/o registro
detallado pueden contener uno o más componentes de tabla, uno para cada
colección. La anotación **EntityCollectionField** permite agregar
snippets antes y después de las tablas de colecciones y también en las
columnas de botones de acción, iconos de información y número de la
fila. La siguiente tabla muestra los métodos generados que corresponden
a elementos de la anotación **EntityCollectionField**. En todos los
casos, ***Clase*** corresponde a la clase de la colección.

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th><strong>Método</strong></th>
<th><strong>Elemento</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>get<em><strong>Clase</strong></em>CollectionAfterReadingSnippetPath</td>
<td>afterReadingSnippet</td>
</tr>
<tr>
<td>get<em><strong>Clase</strong></em>CollectionAfterWritingSnippetPath</td>
<td>afterWritingSnippet</td>
</tr>
<tr>
<td>get<em><strong>Clase</strong></em>CollectionBeforeReadingSnippetPath</td>
<td>beforeReadingSnippet</td>
</tr>
<tr>
<td>get<em><strong>Clase</strong></em>CollectionBeforeWritingSnippetPath</td>
<td>beforeWritingSnippet</td>
</tr>
<tr>
<td>get<em><strong>Clase</strong></em>CollectionRowActionSnippetPath</td>
<td><p>readingViewRowActionSnippet</p>
<p>writingViewRowActionSnippet</p></td>
</tr>
<tr>
<td>get<em><strong>Clase</strong></em>CollectionRowStatusSnippetPath</td>
<td><p>readingViewRowStatusSnippet</p>
<p>writingViewRowStatusSnippet</p></td>
</tr>
<tr>
<td>get<em><strong>Clase</strong></em>CollectionRowNumberSnippetPath</td>
<td><p>readingViewRowNumberSnippet</p>
<p>writingViewRowNumberSnippet</p></td>
</tr>
</tbody>
</table>

Adicionalmente, también se pueden agregar snippets para cada parámetro
de cada operación y cada propiedad de cada entidad, mediante elementos
de las anotaciones [ParameterField](meta-programacion-operaciones#anotación-parameterfield) y
[PropertyField](meta-programacion-entidades-parte-2#anotación-propertyfield).

Si fuese necesario, los beans JSF de las páginas de ejecución de
operaciones de negocio se pueden extender como se explica en la sección
[Extensión de páginas Web
generadas](#extensión-de-páginas-web-generadas) para sobrescribir
(@Override) los métodos generados que devuelven la ruta de los snippets
agregados a parámetros mediante el elemento **snippet** de la anotación
**ParameterField**. El nombre de los métodos generados es
get***ParámetroOperación***SnippetFileName(), donde ***Parámetro***
corresponde al nombre del parámetro y ***Operación*** al nombre de la
operación. Por ejemplo, el nombre del método correspondiente al snippet
del parámetro **direccion** de la operación **EnviarPedido** sería
`getDireccionEnviarPedidoSnippetFileName()`.

Análogamente, si fuese necesario, los *arquetipos de entidad* se pueden
extender como se explica en la sección [Extensión de arquetipos de
entidad de páginas Web
generadas](#extensión-de-arquetipos-de-entidad-de-páginas-web-generadas)
para sobrescribir (@Override) los métodos generados que devuelven la
ruta de los snippets agregados a propiedades. La siguiente tabla muestra
los métodos generados por cada elemento de la anotación
**PropertyField**. En todos los casos, ***Propiedad*** corresponde al
nombre de la propiedad.

| **Método**                                       | **Elemento**         |
|--------------------------------------------------|----------------------|
| get***Propiedad***MasterHeadingSnippetFileName() | masterHeadingSnippet |
| get***Propiedad***ReadingTableSnippetFileName()  | readingTableSnippet  |
| get***Propiedad***WritingTableSnippetFileName()  | writingTableSnippet  |
| get***Propiedad***ReadingDetailSnippetFileName() | readingDetailSnippet |
| get***Propiedad***WritingDetailSnippetFileName() | writingDetailSnippet |

Los snippets se deben agregar en el subdirectorio
`resources/snippets/custom-made` del directorio `src/main/webapp` del
módulo Web, o en algún subdirectorio de
`resources/snippets/custom-made`. Los métodos anteriores deben devolver
una ruta relativa a `src/main/webapp`; por lo tanto, el valor devuelto
debe comenzar por `/resources/snippets/custom-made/`. Además, los
snippets deben ser archivos xhtml; por lo tanto, el valor devuelto debe
terminar con `.xhtml`.

#### Agregar componentes compuestos para los snippets

En algunos casos podría ser conveniente definir y utilizar componentes
compuestos en los snippets. Un componente compuesto debe residir dentro
de una biblioteca de recursos. En una aplicación generada con **jee2**,
los componentes compuestos se deben agregar en el subdirectorio
resources/ezcomp/custom-made del directorio src/main/webapp del módulo
Web; las páginas generadas definen el namespace XML **ezcustom** para
esa librería.

#### Agregar un layout de páginas Web personalizado

En algunos casos podría ser necesario agregar un layout de páginas Web
personalizado. El nombre del archivo de layout personalizado debe ser
**fullPageLayout.xhtml** y se debe agregar en el subdirectorio
src\main\webapp\templates\custom-made; adicionalmente, especifique true
en el atributo CUSTOM_LAYOUT descrito en la sección [Atributos
extraordinarios predefinidos para los proyectos
maestros](meta-programacion-proyectos#atributos-extraordinarios-predefinidos-para-los-proyectos-maestros).

#### Agregar archivos de imágenes para sustituir los generados.

En virtud de lo explicado en la sección [Archivos generados que pueden
ser modificados](#archivos-generados-que-pueden-ser-modificados), los
archivos de imágenes generados en el subdirectorio
src\main\webapp\resources\images\base del módulo Web de la aplicación
pueden ser remplazados *in situ*, ya que esos archivos no son
regenerados si ya existen. Alternativamente, en lugar de reemplazarlos,
es posible agregar otros archivos de imágenes al módulo Web para
sustituir algunos de ellos, configurando objetos predefinidos de la
clase **ImageFile**. A tal efecto, los archivos de imágenes se deben
agregar en el subdirectorio
src\main\webapp\resources\images\custom-made, o en algún subdirectorio
de éste. La configuración de los objetos **ImageFile** se debe hacer en
el método **configureGenerator** del proyecto maestro. Los objetos
**ImageFile** predefinidos son:

- **headerLeftBanner**: imagen que se muestra en el bloque izquierdo del
  encabezado de página, dependiendo del valor del [atributo
  extraordinario](meta-programacion-proyectos#atributos-extraordinarios-predefinidos-para-los-proyectos-maestros)
  HLB_RENDERING. El archivo de imagen generado y predeterminado para
  este bloque es index_hlb.png.

- **headerRightBanner**: imagen que se muestra en el bloque derecho del
  encabezado de página, dependiendo del valor del [atributo
  extraordinario](meta-programacion-proyectos#atributos-extraordinarios-predefinidos-para-los-proyectos-maestros)
  HRB_RENDERING. El archivo de imagen generado y predeterminado para
  este bloque es index_hrb.png.

- **welcomePageBanner**: imagen que se muestra en las páginas **Inicio
  de Sesión** y **Final de Sesión**, entre otras. El archivo de imagen
  generado y predeterminado para estas páginas es index.png.

- **changePasswordBanner:** imagen que se muestra en la página **¿Olvidó
  su contraseña?** El archivo de imagen generado y predeterminado para
  esta página es index.png.

- **helpPageLogo**: imagen que se muestra en las páginas de ayuda. El
  archivo de imagen generado y predeterminado para estas páginas es
  logo.png.

- **pageBookmarkIcon**: imagen del ícono del marcador de la página en el
  navegador Web. El archivo de imagen generado y predeterminado para
  este bloque es `favicon.png`.

Por ejemplo, asumiendo que se agregó el archivo
mi-imagen-de-bienvenida.gif al subdirectorio
src\main\webapp\resources\images\custom-made del módulo Web de la
aplicación, se puede configurar el objeto **welcomePageBanner**
agregando la siguiente instrucción al método **configureGenerator** del
proyecto maestro:

``` java
welcomePageBanner.path = "mi-imagen-de-bienvenida.gif";
```

Además, si fuese necesario limitar el tamaño de la imagen, se puede
establecer el valor de los campos `width` y `height` del objeto. No es
necesario establecer ambos. Cuando solo se establece uno de ellos, el
otro valor es calculado de forma que se mantenga la relación entre ancho
y alto de la imagen y, por lo tanto, ésta no se muestre distorsionada.

Por ejemplo, se puede limitar el ancho de la imagen a 250 pixeles
agregando la siguiente instrucción al método **configureGenerator** del
proyecto maestro:

``` java
welcomePageBanner.width = 250;
```

#### Agregar archivos CSS

El layout de páginas Web generado incluye los archivos **styles.css** y
**variations.css** del subdirectorio src\main\webapp\resources\css\base.
El archivo **styles.css** contiene las reglas que aplican para todos los
temas; y el archivo **variations.css** no contiene reglas.

Si fuese necesario agregar nuevas reglas para todos los temas, o
modificar alguna de las reglas definidas en el archivo **styles.css**,
se debe copiar el archivo **variations.css** al subdirectorio
src\main\webapp\resources\css\custom-made, y en ese archivo definir las
nuevas reglas.

Adicionalmente, el layout generado incluye un archivo **css**
correspondiente al tema seleccionado. Para algunos temas, comunitarios y
Premium, se generan sus correspondientes archivos **css** en el
subdirectorio src\main\webapp\resources\css\base\themes. Para los temas
que no tengan su propio archivo de reglas, se utiliza el archivo
**\_default.css**.

Si fuese necesario agregar reglas para otros temas, o modificar alguna
de las reglas de los archivos de temas generados, se debe agregar (o
copiar) el archivo correspondiente al subdirectorio
src\main\webapp\resources\css\custom-made\themes, y en ese archivo
definir las nuevas reglas.

#### Agregar páginas Web

En algunos casos podría ser necesario agregar páginas Web al proyecto.
Los archivos `xhtml` se deben agregar en algún subdirectorio de
src\main\webapp\views\custom-made del módulo Web; y los backing beans
(archivos `java`) se deben agregar en algún paquete creado en el
subdirectorio src\main\java del módulo Web. Por lo general, los archivos
`xhtml` agregados utilizarán el layout predeterminado; de ser así, es
necesario agregar al menos un backing bean para cada archivo `xhtml`,
que implemente los métodos de la interfaz `PaginaAbstracta`. La forma
más rápida y sencilla de hacerlo es extendiendo
`PaginaBaseAbstracta<Recurso>`.

Adicionalmente, se debe utilizar el método
[addSpecialPage](meta-programacion-proyectos#método-addspecialpage) del proyecto maestro para
incluir las páginas agregadas en la lista de páginas especiales del
módulo Web del proyecto.

##### *Páginas especiales generadas*

La plataforma **jee2** genera algunas páginas especiales en la
aplicación. El proyecto maestro contiene una instancia de la clase
**SpecialPage** para cada una de ellas, que puede ser utilizada para
alterar los atributos de la página, mediante los métodos descritos en
[SpecialPage.of](#método-specialpage.of). La siguiente tabla muestra las
instancias de las páginas especiales generadas.

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 34%" />
<col style="width: 38%" />
<col style="width: 27%" />
</colgroup>
<thead>
<tr>
<th><strong>Instancia</strong></th>
<th style="text-align: left;"><strong>Página</strong></th>
<th><strong>Archivo .xhtml</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a>paginaCalendarioProcesos</span></code></pre></div></td>
<td style="text-align: left;">Procesos calendarizados</td>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a>CalendarioProcesos</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a>paginaDistribucionTareas</span></code></pre></div></td>
<td style="text-align: left;">Gráficos de distribución de tareas</td>
<td><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a>DistribucionTareas</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb5"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true" tabindex="-1"></a>paginaIndicadoresGestion</span></code></pre></div></td>
<td style="text-align: left;">Tablero de indicadores de gestión</td>
<td><div class="sourceCode" id="cb6"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true" tabindex="-1"></a>IndicadoresGestion</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb7"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb7-1"><a href="#cb7-1" aria-hidden="true" tabindex="-1"></a>paginaMapa</span></code></pre></div></td>
<td style="text-align: left;">Mapa del Sitio</td>
<td><div class="sourceCode" id="cb8"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb8-1"><a href="#cb8-1" aria-hidden="true" tabindex="-1"></a>Mapa</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb9"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb9-1"><a href="#cb9-1" aria-hidden="true" tabindex="-1"></a>paginaMapaGoogle</span></code></pre></div></td>
<td style="text-align: left;">Mapa Google</td>
<td><div class="sourceCode" id="cb10"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb10-1"><a href="#cb10-1" aria-hidden="true" tabindex="-1"></a>MapaGoogle</span></code></pre></div></td>
</tr>
</tbody>
</table>

A excepción de **Mapa Google**, las demás páginas pueden ser utilizadas
por los usuarios como página de inicio. Solo **Mapa del Sitio** y **Mapa
Google** son públicas; por lo tanto, para utilizar alguna de las otras
páginas, los usuarios necesitan una autorización explícita. Estos
atributos se pueden alterar utilizando los métodos **setStartOption** y
**setPublicView** de cada instancia.

#### Agregar un dashboard como página de inicio

Un dashboard es una página de gestión de la información que muestra de
manera visual los indicadores clave de desempeño (KPI), métricas y datos
fundamentales para hacer un seguimiento del estado de una empresa, un
departamento, una campaña o un proceso específico. Para agregar un
dashboard como página de inicio se deben seguir los siguientes pasos:

- Agregar la página especial del dashboard utilizando los métodos
  [addSpecialPage](meta-programacion-proyectos#método-addspecialpage) y
  [SpecialPage.of](#método-specialpage.of) del proyecto maestro. Por
  ejemplo:

``` java
addSpecialPage(SpecialPage.of("Dashboard",
        "/faces/views/custom-made/dashboards/Dashboard.xhtml"
    )
);
```

- Agregar los [atributos
  extraordinarios](meta-programacion-proyectos#atributos-extraordinarios-predefinidos-para-los-proyectos-maestros)
  para definir la página de inicio utilizando el método
  [addAttribute](meta-programacion-proyectos#método-addattribute) del proyecto maestro. Por
  ejemplo:

``` java

addAttribute(ProjectAttributeKeys.INITIAL_PAGE_NAME, "Dashboard");
addAttribute(ProjectAttributeKeys.INITIAL_PAGE_LOCATION,
    "/faces/views/custom-made/dashboards/Dashboard.xhtml");
```

- Regenerar el proyecto.

- En el subdirectorio `src\main\webapp\views\custom-made\dashboards` del
  módulo Web del proyecto generado, agregar el archivo `xhtml` de la
  nueva página de inicio; en el ejemplo anterior, ese archivo sería
  `Dashboard.xhtml`.

- En algún paquete creado en el subdirectorio `src\main\java` del módulo
  Web del proyecto generado, agregar los backing beans (archivos `java`)
  necesarios para la página del dashboard. Por lo general, el archivo
  `xhtml` de esa página utilizará el layout predeterminado; de ser así,
  es necesario agregar al menos un backing bean que implemente los
  métodos de la interfaz `PaginaAbstracta`. La forma más rápida y
  sencilla de hacerlo es extendiendo `PaginaBaseAbstracta<Recurso>`. El
  siguiente ejemplo muestra el archivo del backing bean
  `Dashboard.java`.

`@Named`

`@ViewScoped`

`public class Dashboard extends PaginaBaseAbstracta<Recurso> {`

`@Override`

`@PostConstruct`

`public void postConstruct() {`

`super.postConstruct();`

`}`

`@Override`

`@PreDestroy`

`public void preDestroy() {`

`super.preDestroy();`

`}`

> `}`

#### Especificar la página de inicio predeterminada

Al comenzar la sesión de trabajo se abre la página de inicio. Cada
usuario puede elegir su página de inicio, como se explica en el capítulo
**Personalización** de la [Guía de Operación](#GuiaOperacion). Si el
usuario tiene notificaciones de tareas pendientes, la página de inicio
predeterminada sería **Consulta de Tareas**; de lo contrario, **Menú de
Inicio**. Para utilizar otra página de la aplicación en lugar de **Menú
de Inicio**, se deben seguir los siguientes pasos:

- Agregar los [atributos
  extraordinarios](meta-programacion-proyectos#atributos-extraordinarios-predefinidos-para-los-proyectos-maestros)
  para definir la página de inicio utilizando el método
  [addAttribute](meta-programacion-proyectos#método-addattribute) del proyecto maestro. Por
  ejemplo, para utilizar la página **Favoritos**:

``` java
addAttribute(ProjectAttributeKeys.INITIAL_PAGE_NAME, "Favoritos");
addAttribute(ProjectAttributeKeys.INITIAL_PAGE_LOCATION,
    "/faces/views/base/code/Favoritos.xhtml"
);
```

- Regenerar el proyecto.

#### Especificar el archivo y el documento incrustado de ayuda de páginas Web

Por lo general, las anotaciones **EntityClass**, **EntityTableView**,
**EntityDetailView**, **EntityTreeView**, **EntityConsoleView**,
**ProjectModule** y **MasterProject** son suficientes para para
especificar el archivo y el documento incrustado de ayuda de las vistas
(páginas Web) de la interfaz. Si en algún caso fuese necesario
especificar esos atributos para una página específica, esto se logra
agregando atributos al proyecto, ejecutando el método
[addAttribute](#método-addattribute-1) en el método **addAttributes**
del proyecto maestro. En el siguiente ejemplo se muestra como agregar
los atributos necesarios para las páginas Favoritos, Menu y
Personalizacion.

``` java

    @Override
    public void addAttributes() {
        super.addAttributes();
        addAttribute(Page.class, "Favoritos",
            KVP.join(PageAttributeKeys.HELP_FILE_NAME,
                "Favoritos.xhtml"),
            KVP.join(PageAttributeKeys.HELP_EMBEDDED_DOCUMENT,
                "https://www.youtube.com/embed/tJevBNQsKtU")
        );
        addAttribute(Page.class, "Menu",
            KVP.join(PageAttributeKeys.HELP_FILE_NAME,
                "Menu.xhtml"),
            KVP.join(PageAttributeKeys.HELP_EMBEDDED_DOCUMENT,
                "https://www.youtube.com/embed/msVuCEs8Ydo")
        );
        addAttribute(Page.class, "Personalizacion",
            KVP.join(PageAttributeKeys.HELP_FILE_NAME,
                "Personalizacion.xhtml"),
            KVP.join(PageAttributeKeys.HELP_EMBEDDED_DOCUMENT,
                "https://www.youtube.com/embed/p-MNSLsjjdo")
        );
    }
```

A partir de la versión 5.0, en lugar utilizar el método **addAttribute**
se recomienda utilizar los métodos **addPageHelpFileNameAttribute** y
**addPageHelpEmbeddedDocumentAttribute**, como se ilustra en el
siguiente ejemplo.

``` java

    @Override
    public void addAttributes() {
        super.addAttributes();
        addPageHelpFileNameAttribute("Favoritos", "Favoritos.xhtml");
        addPageHelpFileNameAttribute("Menu", "Menu.xhtml");
        addPageHelpFileNameAttribute("Personalizacion",
            "Personalizacion.xhtml"
        );
        addPageHelpEmbeddedDocumentAttribute("Favoritos",
            "https://www.youtube.com/embed/tJevBNQsKtU"
        );
        addPageHelpEmbeddedDocumentAttribute("Menu",
            "https://www.youtube.com/embed/msVuCEs8Ydo"
        );
        addPageHelpEmbeddedDocumentAttribute("Personalizacion",
            "https://www.youtube.com/embed/p-MNSLsjjdo"
        );
    }
```

#### Establecer la visibilidad y la etiqueta de los botones de la barra de botones de acción

El layout de páginas Web predeterminado incluye una barra de botones de
acción en la región superior de la página. La barra se define en el
snippet `northForm30.xhtml` que se encuentra en el módulo Web de la
aplicación generada. Los botones que muestra la barra varían dependiendo
del tipo de página, y aquellos botones que no pueden ser utilizados en
un momento dado son ocultados o inhabilitados automáticamente. También
es posible ocultar permanentemente algunos botones, y mostrar una
etiqueta en los botones visibles que, de manera predeterminada, solo
muestran un icono.

Para cada botón que se desea ocultar permanentemente, se debe agregar
una propiedad al archivo `BaseBundle_adalid__PLUS.properties`; este
archivo se encuentra en el subdirectorio
`/src/main/resources/adalid/jee2/bundles` del meta-proyecto. Por
ejemplo, para ocultar los botones que abren las bitácoras, es decir, los
botones `botonAbrirBitacoraFunciones`, `botonAbrirBitacoraInformes` y
`botonAbrirBitacoraProcesos`, se deben agregar las siguientes
propiedades:

``` java
toolbar.options.botonAbrirBitacoraFunciones.visible=false
toolbar.options.botonAbrirBitacoraInformes.visible=false
toolbar.options.botonAbrirBitacoraProcesos.visible=false
```

Por otra parte, para cada botón al que se desea dar una etiqueta
personalizada, se debe agregar una propiedad a los archivos de recursos
por idioma que se encuentran en el subdirectorio
`/src/main/resources/adalid/jee2/bundles` del meta-proyecto, éstos son:

- `BundleWebui_en__PLUS.properties`

- `BundleWebui_es__PLUS.properties`

Por ejemplo, para establecer la etiqueta de los botones que abren las
bitácoras, se deben agregar las siguientes propiedades:

``` java
botonAbrirBitacoraFuncionesSinClase.toolBar=Funciones
botonAbrirMenuBitacoraFunciones.toolBar=Funciones...
botonAbrirBitacoraInformesSinClase.toolBar=Informes
botonAbrirMenuBitacoraInformes.toolBar=Informes...
botonAbrirBitacoraProcesosSinClase.toolBar=Procesos
botonAbrirMenuBitacoraProcesos.toolBar=Procesos...
```

Si, en lugar de establecer una etiqueta personalizada, se desea mostrar
la etiqueta predeterminada, en las propiedades se debe especificar
`.text`; por ejemplo:

``` java
botonAbrirBitacoraFuncionesSinClase.toolBar=.text
botonAbrirMenuBitacoraFunciones.toolBar=.text
botonAbrirBitacoraInformesSinClase.toolBar=.text
botonAbrirMenuBitacoraInformes.toolBar=.text
botonAbrirBitacoraProcesosSinClase.toolBar=.text
botonAbrirMenuBitacoraProcesos.toolBar=.text
```

En esta versión, de manera predeterminada los botones de la barra solo
muestran un icono, a excepción de los botones `botonAbrirPagina` y
`botonProcesarSeleccion`, que también muestran la etiqueta
predeterminada. Si se desea ocultar la etiqueta, en las propiedades se
debe especificar `.none`; por ejemplo:

``` java
botonAbrirPagina.toolBar=.none
botonProcesarSeleccion.toolBar=.none
```

**ADVERTENCIA**: hasta la versión 5.3 de **jee2**, para establecer una
etiqueta personalizada se debía agregar una propiedad al archivo
`BundleWebui.properties` ubicado en el subdirectorio
`/lib/base/bundle/code` de la librería que contiene los archivos de
propiedades para la internacionalización de la aplicación generada (el
nombre de la librería, y el del directorio donde se genera, es el
**alias** del proyecto generado con el sufijo **‑resources**). A partir
de la versión 6.0, el archivo `BundleWebui.properties` no se utiliza con
ese propósito y, por lo tanto, no es generado, pero tampoco es eliminado
automáticamente. Se recomienda agregar las etiquetas a los archivos del
meta-proyecto, cómo se explicó antes, y luego eliminar el archivo
`BundleWebui.properties`. Puede eliminar el archivo manualmente o puede
hacerlo agregando la siguiente instrucción al método **addDirectives**
del proyecto Maestro:

``` java
addFileExclusionPattern(
    "^.*/src/main/resources/.*/lib/base/bundle/code/BundleWebui\\.properties$"
);
```

#### Ajustes al menú de la aplicación

El menú de la aplicación se suele presentar en forma de árbol (página
Menú de Inicio) y también como menú escalonado (botón Menú de la barra
de botones de acción).

Por lo general, el contenido de ambas presentaciones es el mismo. Sin
embargo, cada presentación cuenta con su propio controlador: la clase
`TreeMenuController` controla el menú en forma de árbol; la clase
`TieredMenuController` controla el menú escalonado.

Por lo general, al agregar páginas Web al proyecto es necesario
modificar los menús de la aplicación para incluir las páginas agregadas.
Esto, y cualquier otro ajuste a los menús, se puede lograr agregando
clases Java que complementen los controladores de menú. Las clases
agregadas deben implementar interfaces específicas para cada
controlador: para complementar la clase `TreeMenuController` se debe
agregar una clase que implemente la interfaz `TreeMenuSettler`; para
complementar la clase `TieredMenuController` se debe agregar una clase
que implemente la interfaz `TieredMenuSettler`. La forma más rápida y
sencilla de hacerlo es extendiendo las clases abstractas
`AbstractTreeMenuSettlerBean` y `AbstractTieredMenuSettlerBean`. Las
clases agregadas deben estar decoradas con las anotaciones `@Named` y
`@RequestScoped`. La anotación `@Named` debe especificar el nombre de la
interfaz implementada, con la primera letra en minúscula, es decir,
`treeMenuController` y `tieredMenuSettler`, respectivamente. Ambas
interfaces incluyen los métodos `prePrune` y `postPrune`, que se
ejecutan antes y después de “recortar” el menú, respectivamente. Los
controladores “recortan” el menú para eliminar las páginas no
autorizadas al usuario. La diferencia entre ambas interfaces está en el
parámetro que reciben sus métodos; el parámetro siempre representa el
menú de la aplicación, pero su implementación varía dependiendo del
controlador: los métodos de `TreeMenuSettler` reciben un objeto
`org.primefaces.model.TreeNode`; y los métodos de `TieredMenuSettler`,
un objeto `org.primefaces.model.menu.MenuModel`. A continuación, se
muestra un ejemplo con cada interfaz.

``` java
@Named(value = "treeMenuSettler")
@ApplicationScoped
public class TreeMenuSettlerBean extends AbstractApplicationBean implements TreeMenuSettler {
    @Override
    @PostConstruct
    public void postConstruct() {
        super.postConstruct();
    }
    @Override
    @PreDestroy
    public void preDestroy() {
        super.preDestroy();
    }
    @Override
    public void prePrune(TreeNode root) {
        // instrucciones a ejecutar antes de “recortar” el menú
    }
    @Override
    public void postPrune(TreeNode root) {
        // instrucciones a ejecutar después de “recortar” el menú
    }
}

@Named(value = "tieredMenuSettler")
@ApplicationScoped
public class TieredMenuSettlerBean extends AbstractApplicationBean implements TieredMenuSettler {
    @Override
    @PostConstruct
    public void postConstruct() {
        super.postConstruct();
    }
    @Override
    @PreDestroy
    public void preDestroy() {
        super.preDestroy();
    }
    @Override
    public void prePrune(MenuModel model) {
        // instrucciones a ejecutar antes de “recortar” el menú
    }
    @Override
    public void postPrune(MenuModel model) {
        // instrucciones a ejecutar después de “recortar” el menú
    }
}
```

##### *Método alternativo para ocultar opciones de menú*

A partir de la versión 6.4, existe un método alternativo para
simultáneamente ocultar opciones de la página Menú de Inicio y del menú
escalonado. Este método consiste en agregar clases que implementen la
interfaz `MenuNodeFilter`. Las clases agregadas deben estar decoradas
con las anotaciones `@ApplicationScoped` y `@Priority`. Si se agregan
varias clases que implementan `MenuNodeFilter` en la aplicación, el
contenedor de inyección de dependencias las detectará todas y las
evaluará en orden de prioridad; por lo tanto, la anotación `@Priority`
determina el orden en el que se evalúan los filtros. Los filtros con
menor valor numérico tienen mayor prioridad, (como
`Interceptor.Priority.PLATFORM_BEFORE`), y se ejecutan antes que los
filtros con valores numéricos más altos. Se recomienda utilizar
`Interceptor.Priority.APPLICATION`.

Por ejemplo:

``` java
@ApplicationScoped
@Priority(Interceptor.Priority.APPLICATION)
public class RastroProcesoNativoMenuNodeFilter
    implements MenuNodeFilter {
    @Override
    public boolean exclude(
        Object parent, String code, String view, String target) {
        return view.startsWith(
            RastroProcesoNativo.ENTITY_CLASS_SIMPLE_NAME) &&
            !( EA.isExporterShellEnabled()
            || EA.isReporterShellEnabled()
            || EA.isSqlAgentShellEnabled());
    }
}
```

La interfaz `MenuNodeFilter` solo contiene el método **exclude**, el
cual es ejecutado para cada hoja del árbol, es decir, para cada opción
del menú que corresponde a una vista de la aplicación. La evaluación
sigue una estrategia de tipo **OR** lógico. Con el primer filtro cuyo
método **exclude** devuelva `true`, la opción de menú será descartada de
inmediato y se detiene la evaluación de los filtros restantes para ese
nodo Los parámetros del método **exclude** corresponden a las
propiedades del nodo que se está evaluando.

- **parent:** Hace referencia al contenedor o nodo padre directo en la
  jerarquía del menú. Dependiendo del constructor que invoque el filtro,
  este objeto puede ser una instancia de `MenuModel` o
  `TieredMenuSubMenu` (en el caso del menú escalonado), o un `TreeNode`
  (en el caso del menú en árbol). Permite evaluar el contexto jerárquico
  superior del nodo actual.

- **code:** Una cadena de texto única que identifica el nodo en la
  estructura jerárquica de la aplicación. Suele utilizarse para la
  internacionalización de etiquetas o auditorías de permisos.

- **view:** El nombre del archivo de la vista que el nodo abre al ser
  seleccionado; por ejemplo, `RastroProcesoNativo11.xhtml`. Es ideal
  para aplicar reglas de exclusión basadas en entidades o pantallas
  específicas.

- **target:** el identificador del módulo, el área técnica o el ID de la
  biblioteca de recursos web encargada de procesar la vista (por
  ejemplo, "jee2ap101-web-consulta-recursos-auditoria"). Es útil para
  excluir de forma masiva opciones pertenecientes a un subcomponente o
  módulo completo del sistema.

#### Lista de temas de interfaz gráfica

Si el proyecto generado permite cambiar el tema de interfaz gráfica (vea
el método [setThemeSwitchingEnabled](meta-programacion-proyectos#método-setthemeswitchingenabled)),
se debe especificar la lista de temas disponibles. Por omisión la lista
solo contiene los temas de libre distribución que se encuentran en el
jar de PrimeFaces. Para utilizar otros temas, por ejemplo, alguno de los
temas [*Premium*](https://www.primefaces.org/store/templates.xhtml), se
deben seguir los siguientes pasos:

- Agregar las dependencias necesarias al archivo `pom.xml` del módulo
  Web. Si todos los temas se encuentran en un mismo jar, se puede
  agregar la dependencia mediante los métodos
  [setThemeArtifactId](meta-programacion-proyectos#método-setthemeartifactid),
  [setThemeGroupId](meta-programacion-proyectos#método-setthemegroupid) y
  [setThemeVersion](meta-programacion-proyectos#método-setthemeversion). De lo contrario, se pueden
  agregar las dependencias adicionales mediante el método
  [addProjectDependency](meta-programacion-proyectos#método-addprojectdependency). Por ejemplo,
  para utilizar los temas Omega, Serenity y Ultima, habría que agregar:

``` java

<dependency>
    <groupId>org.primefaces.themes</groupId>
    <artifactId>omega</artifactId>
    <version>5.0.0</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>org.primefaces.themes</groupId>
    <artifactId>serenity</artifactId>
    <version>5.0.0</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>org.primefaces.themes</groupId>
    <artifactId>ultima</artifactId>
    <version>5.0.0</version>
    <scope>runtime</scope>
</dependency>

de la siguiente manera:

ProjectDependency pd;
String groupId = "org.primefaces.themes";

pd = ProjectDependency.of(groupId, "omega", "5.0.0");
pd.setScope(ProjectDependencyScope.RUNTIME);
addProjectDependency(pd, ProjectModuleType.WEB);
pd = ProjectDependency.of(groupId, "serenity", "5.0.0");
pd.setScope(ProjectDependencyScope.RUNTIME);
addProjectDependency(pd, ProjectModuleType.WEB);
pd = ProjectDependency.of(groupId, "ultima", "5.0.0");
pd.setScope(ProjectDependencyScope.RUNTIME);
addProjectDependency(pd, ProjectModuleType.WEB);
```

> **Nota**: Si el tema no está disponible en el repositorio Maven de
> PrimeFaces o en el repositorio Central de Maven, deberá instalar el
> jar que contiene el tema de interfaz gráfica en su repositorio local,
> siguiendo las instrucciones descritas en las guías de Maven
> (<https://maven.apache.org/guides/mini/guide-3rd-party-jars-local.html>);
> así ocurre con los temas Premium.

- En casos especiales, por ejemplo, si fuese necesario incluir el
  elemento `exclusions` en alguna dependencia, habría que agregar tales
  dependencias manualmente al archivo `pom.xml`. Si se le agregaron
  dependencias manualmente, también se deberá agregar una directriz de
  preservación de archivos a la lista de directrices del proyecto, para
  preservar el archivo `pom.xml` (vea el método
  [addFilePreservationPattern](meta-programacion-proyectos#método-addfilepreservationpattern)). La
  expresión regular utilizada para definir la directriz sería
  `^.*/alias‑web/pom\\.xml$`. Por ejemplo:

``` java

addFilePreservationPattern("^.*/xyz2ap101-web/pom\\.xml$");
```

- Proveer la lista de temas disponibles. Para esto, se debe agregar una
  clase que implemente la interfaz `ThemesBean`. La clase agregada debe
  estar decorada con las anotaciones `@Named` y `@ApplicationScoped`. La
  anotación `@Named` debe especificar el nombre de la interfaz, con la
  primera letra en minúscula, es decir, `themesBean`. La forma más
  rápida y sencilla de hacerlo es extendiendo la clase abstracta
  `AbstractThemesBean`, como se muestra en el siguiente ejemplo.

@Named(value = "themesBean")

@ApplicationScoped

public class Themes extends AbstractThemesBean {

@Override

@PostConstruct

public void postConstruct() {

super.postConstruct();

}

@Override

@PreDestroy

public void preDestroy() {

super.preDestroy();

}

@Override

protected void addThemes() {

addThemes(new PrimeOne());

addThemes(new Luna());

addThemes(new Nova());

addThemes(new Omega());

addThemes(new Serenity());

addThemes(new Ultima());

}

``` java
}
```

En el método `addThemes()` puede agregar temas y/o listas de temas,
utilizando los métodos addTheme(String artifact, String name) y/o
addThemes(ThemesList list), respectivamente. Las clases `PrimeOne`,
`Luna` y `Nova` son listas de los temas de libre distribución que se
encuentran en el jar de PrimeFaces. Estas clases son generadas en el
paquete ***root*.web.app.themes** del módulo Web de la aplicación, donde
***root*** corresponde al paquete raíz del proyecto generado. Puede
utilizar estas clases como modelo para construir otras clases de listas
de temas. Por ejemplo:

``` java
public class Omega extends AbstractThemesList {
    @Override
    protected void addThemes() {
        addTheme("omega-blue", "Omega Blue");
        addTheme("omega-green", "Omega Green");
        addTheme("omega-orange", "Omega Orange");
        addTheme("omega-purple", "Omega Purple");
    }
}
```

Si desea utilizar la plantilla de diseño (*layout template*) del tema,
se debe especificar la ruta de la plantilla utilizando el método
**setTemplate**. La ruta debe ser relativa al directorio `templates` del
módulo Web; por ejemplo:

``` java
addTheme("omega-blue", "Omega Blue").setTemplate(
    "custom-made/omega-layout/template.xhtml"
);
```

La ruta relativa debe comenzar por alguno de los subdirectorios del
directorio `templates`. Ëstos son: `base` y `custom-made`. Si no
comienza por uno de éstos, se asume que se trata de una ruta relativa a
`templates/custom-made`. Además, la ruta relativa puede no incluir la
extensión del archivo de la plantilla; en ese caso se asume que se trata
de un archivo con extensión `.xhtml`. De modo que el ejemplo anterior es
equivalente a éste:

``` java
addTheme("omega-blue", "Omega Blue").setTemplate("omega-layout/template");
```

Solo los temas
[*Premium*](https://www.primefaces.org/store/templates.xhtml) incluyen
una plantilla de diseño.

#### Lista de días feriados

Si existen propiedades de tipo **DateProperty** o **TimestampProperty**,
o parámetros de tipo **DateParameter** o **TimestampParameter**, cuyo
valor no deba ser un día feriado (vea el elemento **disabledHolidays**
de la anotación [DateField](meta-programacion-operaciones#anotación-datefield)), se debe especificar
la lista de días feriados. Para esto, se debe agregar una clase que
implemente la interfaz `HolidaysBean`. La clase agregada debe estar
decorada con las anotaciones `@Named` y `@ApplicationScoped`. La
anotación `@Named` debe especificar el nombre de la interfaz, con la
primera letra en minúscula, es decir, `holidaysBean`. La forma más
rápida y sencilla de hacerlo es extendiendo la clase abstracta
`AbstractHolidaysBean`, como se muestra en el siguiente ejemplo.

``` java
@Named(value = "holidaysBean")
@ApplicationScoped
public class Holidays extends AbstractHolidaysBean {
    @Override
    @PostConstruct
    public void postConstruct() {
        super.postConstruct();
    }
    @Override
    @PreDestroy
    public void preDestroy() {
        super.preDestroy();
    }
    @Override
    protected void addHolidays() {
        addHolidays(new FeriadosVenezuela());
    }
}
```

En el método addHolidays() puede agregar días feriados y listas de días
feriados, utilizando los métodos addHoliday(String string, boolean
fixed) y addHolidays(HolidaysList list), respectivamente. Puede utilizar
la clase generada `FeriadosVenezuela` como modelo para construir otras
clases de listas de días feriados. Por ejemplo:

``` java
public class FeriadosParaguay extends AbstractHolidaysList {
    @Override
    protected void addHolidays() {
        /*
         Feriados fijos (el mismo dia todos los años)
         */
        addHoliday("1582-01-01", true); // Año Nuevo
        addHoliday("1870-03-01", true); // Día de los Héroes de la Patria
        addHoliday("1886-05-01", true); // Día Internacional de los Trabajadores
        addHoliday("1811-05-14", true); // Día de la Independencia Nacional
        addHoliday("1935-06-12", true); // Día de la Paz del Chaco
        addHoliday("1537-08-15", true); // Día de la Fundación de Asunción
        addHoliday("1932-09-29", true); // Batalla de Boquerón
        addHoliday("1765-08-12", true); // Día de la Virgen de Caacupé
        addHoliday("0221-12-25", true); // Navidad
        /*
         Feriados móviles 2020
         */
        addHoliday("2020-02-24", false); // Lunes de Carnaval
        addHoliday("2020-02-25", false); // Martes de Carnaval
        addHoliday("2020-04-09", false); // Jueves Santo
        addHoliday("2020-04-10", false); // Viernes Santo
    }
}
```

Dado que, por regla general, la lista de días feriados es una clase
`@ApplicationScoped` que implementa la interfaz `HolidaysBean`, de ser
necesario actualizar la lista se debe ejecutar el método
`reloadHolidays()` de `HolidaysBean`. Esto podría ocurrir, por ejemplo,
si la lista se obtiene de una tabla de la base de datos a la que el
usuario pueda agregar, modificar o eliminar filas a través de la
aplicación.

#### Lista de sitios Web permitidos o no permitidos

Si existen propiedades o parámetros cuyo valor sea una URL (vea las
anotaciones [UrlProperty](meta-programacion-entidades-parte-2#anotación-urlproperty) y
[UniformResourceLocator](meta-programacion-operaciones#anotación-uniformresourcelocator)), o
propiedades cuyo valor sea la definición de un documento incrustado (vea
la anotación [EmbeddedDocument](meta-programacion-operaciones#anotación-embeddeddocument)), se puede
especificar una lista de sitios Web permitidos, específica para la
propiedad o parámetro, en el elemento **sourceURLs** de la anotación.
Esa lista será utilizada para validar al momento de dar valor a la
propiedad o parámetro. Adicionalmente, también se puede definir una
lista general de sitios Web permitidos o no permitidos. Esa lista será
utilizada para validar al momento de dar valor a propiedades o
parámetros que no tengan su lista específica, y también posteriormente,
para inhabilitar los enlaces de las propiedades que tengan una URL
inválida, incluyendo las URL que forman parte de la definición de
documentos incrustados. Por lo tanto, aun cuando la lista de sitios Web
de la anotación haya permitido ingresar una URL inválida, la validación
con la lista general inhabilitará los enlaces correspondientes. Para
definir una lista general, se debe agregar una clase que implemente la
interfaz `WebSitesBean`. La clase agregada debe estar decorada con las
anotaciones `@Named` y `@ApplicationScoped`. La anotación `@Named` debe
especificar el nombre de la interfaz, con la primera letra en minúscula,
es decir, `webSitesBean`. La forma más rápida y sencilla de hacerlo es
extendiendo la clase abstracta `AbstractWebSitesBean`, como se muestra
en el siguiente ejemplo.

@Named(value = "webSitesBean")

@ApplicationScoped

public class `Web`Sites extends Abstract`Web`SitesBean {

@Override

@PostConstruct

public void postConstruct() {

super.postConstruct();

}

@Override

@PreDestroy

public void preDestroy() {

super.preDestroy();

}

@Override

protected void addSites() {

addTrustedSites(new GoogleSites());

}

}

En el método `addSites()` puede agregar sitios permitidos o no
permitidos. Para agregar sitios permitidos, o listas de sitios
permitidos, utilice los métodos `addTrustedSite(String url),` o
`addTrustedSites(WebSitesList list)`, respectivamente. Para agregar
sitios no permitidos, o listas de sitios no permitidos, utilice los
métodos addUntrustedSite`(String url),` o
addUntrustedSites`(WebSitesList list)`, respectivamente. Si agrega
sitios permitidos, solo las URL de esos sitios serán consideradas
válidas. Si no agrega sitios permitidos, pero agrega sitios no
permitidos, solo las URL de esos sitios serán consideradas inválidas.
Para los sitios permitidos debe especificar al menos el
[protocolo](https://es.wikipedia.org/wiki/Protocolo_de_red) y el
[servidor o host](https://es.wikipedia.org/wiki/Host); opcionalmente
puede especificar el [puerto de
red](https://es.wikipedia.org/wiki/Puerto_de_red) y la
[ruta](https://es.wikipedia.org/wiki/Ruta_(inform%C3%A1tica)). Para los
sitios no permitidos basta con especificar el servidor; de esa manera,
todas las URL del servidor de un sitio no permitido serían consideradas
como inválidas, sin importar el protocolo. Si agrega sitios permitidos y
no permitidos, la validación se hará solo con la lista de sitios
permitidos. Puede utilizar la clase generada `GoogleSites` como modelo
para construir otras clases de listas de sitios. Por ejemplo:

``` java
public class WikipediaSites extends AbstractWebSitesList {
    @Override
    protected void addSites() {
        addTrustedSite("https://en.wikipedia.org");
        addTrustedSite("https://es.wikipedia.org");
        addTrustedSite("https://pt.wikipedia.org");
    }
}
```

Dado que, por regla general, la lista de sitios Web es una clase
`@ApplicationScoped` que implementa la interfaz `WebSitesBean`, de ser
necesario actualizar la lista se debe ejecutar el método `reloadSites()`
de `WebSitesBean`. Esto podría ocurrir, por ejemplo, si la lista se
obtiene de una tabla de la base de datos a la que el usuario pueda
agregar, modificar o eliminar filas a través de la aplicación.

#### Lista de formatos de archivos restringidos o no restringidos para la descarga

Se puede definir una lista de formatos de archivos restringidos o no
restringidos para la descarga. La lista será utilizada para permitir
solo la descarga de archivos de ciertos formatos a aquellos usuarios que
tengan acceso restringido para descargar archivos. Para definir una
lista de formatos de archivos, se debe agregar una clase que implemente
la interfaz `FileFormatsBean`. La clase agregada debe estar decorada con
las anotaciones `@Named` y `@ApplicationScoped`. La anotación `@Named`
debe especificar el nombre de la interfaz, con la primera letra en
minúscula, es decir, `fileFormatsBean`. La forma más rápida y sencilla
de hacerlo es extendiendo la clase abstracta `AbstractFileFormatsBean`,
como se muestra en el siguiente ejemplo.

@Named(value = "fileFormatsBean")

@ApplicationScoped

public class FileFormats extends AbstractFileFormatsBean {

@Override

@PostConstruct

public void postConstruct() {

super.postConstruct();

}

@Override

@PreDestroy

public void preDestroy() {

super.preDestroy();

}

@Override

protected void addFormats() {

addRestrictedFileFormats(new ArchivosEditables());

}

}

En el método addFormats`()` pueden agregar formatos de archivo
restringidos o no restringidos. Para agregar formatos restringidos, o
listas de formatos restringidos, utilice los métodos
`addRestrictedFileFormat(String extension),` o
`addRestrictedFileFormats (FileFormatsList list)`, respectivamente. Para
agregar formatos no restringidos, o listas de formatos no restringidos,
utilice los métodos addUnrestrictedFileFormat(String extension`),` o
addUnrestrictedFileFormats(FileFormatsList list`)`, respectivamente. Si
agrega formatos no restringidos, los usuarios con acceso restringido
para descargar solo podrán descargar archivos de esos formatos. Si no
agrega formatos no restringidos, pero agrega formatos restringidos, los
usuarios con acceso restringido para descargar no podrán descargar
archivos de esos formatos. Si agrega formatos restringidos y no
restringidos, la verificación se hará solo con la lista de formatos no
restringidos. Puede utilizar la clase generada `ArchivosEditables` como
modelo para construir otras clases de listas de formatos. Por ejemplo:

``` java
public class MSOfficeFileFormats extends AbstractFileFormatsList {

    @Override
    protected void addFormats() {
        addRestrictedFileFormat("DOCX");
        addRestrictedFileFormat("PPTX");
        addRestrictedFileFormat("XLSX");
    }
}
```

Dado que, por regla general, la lista de formatos de archivos es una
clase `@ApplicationScoped` que implementa la interfaz `FileFormatsBean`,
de ser necesario actualizar la lista se debe ejecutar el método
`reloadFormats()` de `FileFormatsBean`. Esto podría ocurrir, por
ejemplo, si la lista se obtiene de una tabla de la base de datos a la
que el usuario pueda agregar, modificar o eliminar filas a través de la
aplicación.

#### Generación de mapas de Google Maps

Utilizando el API de [Google Maps
Embed](https://developers.google.com/maps/documentation/embed/get-started),
la aplicación puede generar mapas de Google Maps, a partir de una lista
de lugares definidos por sus coordenadas geográficas.

Para utilizar el API en una aplicación generada con la plataforma
**jee2** de Adalid, es necesario obtener una clave del API y configurar
el servidor de aplicaciones en el que se ejecuta la aplicación, como se
explica en el capítulo **Uso de Google Maps Embed API** del documento
[Uso de Servicios en la Nube](#UsoServiciosNube).

Los mapas muestran un marcador para cada lugar. Cada marcador puede
incluir una etiqueta con información relevante para el usuario, y se
puede personalizar en color y estilo para diferenciar puntos
específicos; por ejemplo, para resaltar el primero y el último de la
lista y los marcadores de lugares intermedios.

Además de mostrar los marcadores, los mapas también pueden mostrar rutas
entre ellos, partiendo del primero al último marcador, pasando por todos
los intermedios. Dependiendo del número de marcadores, se puede
especificar un modo de transporte, como conducción, caminata, bicicleta
o transporte público. Si solo hay un marcador, el mapa mostrará
únicamente ese punto, sin trazar ninguna ruta.

Para facilitar la generación de mapas de Google, el módulo web de las
aplicaciones generadas con la plataforma jee2 incluye la clase
`GoogleMapsBean`. Al utilizar esta clase, primero se debe construir la
lista de marcadores, asegurándose de que cada ubicación tenga
coordenadas válidas y de que la información asociada sea la adecuada
para la etiqueta. Una vez construida la lista de marcadores, se ejecuta
al método `openDialog` del *bean*, pasando la lista de marcadores, el
estilo, el modo de viaje y el nivel de zoom deseado. Esto abre un
diálogo interactivo que muestra el mapa con los elementos visuales
definidos.

Esta funcionalidad permite integrar mapas dinámicos en las páginas de la
aplicación, mostrando ubicaciones y rutas de forma interactiva y en
tiempo real, sin necesidad de definir previamente los marcadores de
manera estática.

El siguiente ejemplo genera un mapa con 3 marcadores y la ruta de
conducción entre ellos:

``` java
@Inject
private GoogleMapsBean googleMapsBean;
// Crear lista de marcadores
List<GoogleMapsBean.Marker> markers = new ArrayList<>();
// Agregar marcadores con coordenadas y etiqueta
markers.add(googleMapsBean.marker(10.497612212530218, -66.85642810352972,
    "Centro Comercial San Ignacio", Color.GREEN));
markers.add(googleMapsBean.marker(10.490148180741414, -66.85449967847919,
    "Centro Comercial San Sambil", Color.YELLOW));
markers.add(googleMapsBean.marker(10.496550178123867, -66.84562706644093,
    "Centro Plaza", Color.RED));
// Abrir mapa dinámico con los marcadores
googleMapsBean.openDialog(
    markers, // lista de marcadores
    GoogleMapsBean.MarkerStyle.CIRCLE, // estilo de los marcadores
    GoogleMapsBean.TravelMode.DRIVING, // modo de transporte para rutas
    15 // nivel de zoom inicial
);
```

#### Sincronización de Permisos de Usuario

El módulo de control de acceso permite establecer los permisos de cada
usuario para ejecutar las funciones de la aplicación. El módulo de
control de acceso de **jee2** se basa en el modelo de control de acceso
por roles, donde se asignan funciones (operaciones) y usuarios a roles,
y los permisos de un usuario son la suma de los permisos de los roles a
los que se ha asignado el usuario. Con **jee2** se extiende el modelo
para incorporar autorizaciones de lectura y/o escritura a nivel de
campos y también los esquemas de personalización, segmentación y
supervisión. La personalización consiste en definir un propietario para
una clase de entidad y luego otorgar permisos para ejecutar una función
solo sobre las instancias de la clase que pertenezcan al usuario. La
segmentación consiste en definir conjuntos de segmentos para una clase
de entidad y luego otorgar permisos para ejecutar una función solo sobre
las instancias de la clase que pertenezcan al conjunto seleccionado. Una
clase de entidad puede estar personalizada y segmentada a la vez; y
cuando se segmenta mediante el propietario se obtiene el esquema de
supervisión. Utilizando ese esquema, un usuario se puede autorizar no
solo a las instancias de la clase que le pertenecen, sino también a las
que pertenecen a los usuarios que supervisa, directa e indirectamente.
Por otra parte, al asignar una función a un rol se puede especificar si
la función es o no una tarea de los usuarios asignados al rol; esto
permite diferenciar quien puede y quien “puede y debe” ejecutar una
función. El módulo provee un mecanismo de autenticación, muy útil para
ambientes de desarrollo y pruebas. En el ambiente de producción se debe
utilizar un mecanismo de autenticación estándar, tal como LDAP.

Cada vez que un usuario inicia una sesión de trabajo se obtienen sus
permisos, definidos en el servidor LDAP y/o en la base de datos de la
aplicación, y se almacenan en la memoria del servidor de aplicaciones.
Esto ofrece mejor rendimiento al comprobar que el usuario tenga los
permisos necesarios para cada operación que pretenda ejecutar. Con este
mecanismo, si un usuario tiene una sesión de trabajo activa, los cambios
realizados a sus permisos no lo afectan en ese momento; tales cambios se
tomarán en cuenta cuando inicie una nueva sesión. En virtud de lo
anterior, el módulo de control de acceso incluye la operación
**sincronizar usuario**. Cuando se sincroniza un usuario que tiene una
sesión de trabajo activa, sus permisos se actualizarán al ejecutar su
siguiente petición (request). Para sincronizar un usuario
programáticamente, se puede ejecutar el método
`UsuarioUtils.sincronizar()`, para sincronizar el usuario actual; o el
método `UsuarioUtils.sincronizar(String codigoUsuario)`, para
sincronizar el usuario identificado por el parámetro `codigoUsuario`.

A partir de la versión 4.0, las páginas generadas incluyen métodos
adicionales para la sincronización de los permisos del usuario,
especialmente diseñados para facilitar el uso de *conjuntos de segmentos
dinámicos*, es decir, conjuntos cuyos elementos son generados por un
*fabricador de conjuntos de segmentos* (clase que implementa la interfaz
`FabricadorConjuntoSegmentos`). De manera predeterminada, estos métodos
sincronizan los permisos del usuario actual sobre las funciones que
ejecuta la página, y que le hayan sido otorgados sobre conjuntos de
segmentos dinámicos, en los siguientes eventos:

- **Al inicializar** (abrir) la página.

- **Al restaurar** la página, lo cual ocurre al regresar a una página
  previamente abierta, tocando o clicando en uno de los hipervínculos
  del componente *Migas de Pan* (Breadcrumbs).

- En las páginas de procesamiento, **al retornar** a la página desde el
  diálogo de búsqueda de un parámetro de instancia (parámetro decorado
  con `@InstanceReference`), si en el diálogo se confirmaron operaciones
  de agregar (insert) o editar (update).

- En las páginas de registro, **al retornar** a la página desde el
  diálogo de búsqueda de la propiedad segmento de la entidad (propiedad
  decorada con `@SegmentProperty`), sí en el diálogo se confirmaron
  operaciones de agregar (insert) o editar (update).

- En las páginas de registro, **al confirmar** operaciones de agregar
  (insert) y editar (update), si la entidad es *auto segmentada*, es
  decir, su propiedad segmento (propiedad decorada con
  `@SegmentProperty`) es una referencia a la misma entidad.

Dependiendo de la manera en la que cada *fabricador* genera los
conjuntos de segmentos, podría ser necesario personalizar la
sincronización. Para facilitar esta tarea, las páginas y los asistentes
de páginas incluyen los siguientes métodos:

- ``` java
  RecheckUserCredentials revisarCredencialesUsuarioAlInicializar(OnOpenAction action);
  ```

- ``` java
  RecheckUserCredentials revisarCredencialesUsuarioAlRestaurar(OnOpenAction action);
  ```

- ``` java
  RecheckUserCredentials revisarCredencialesUsuarioAlRetornar(WebDialogResponse response);
  ```

- ``` java
  RecheckUserCredentials revisarCredencialesUsuarioAlConfirmar(DatabaseAction action);
  ```

Los elementos de la enumeración `RecheckUserCredentials` son: YES, NO,
IF. Se retorna YES para sincronizar incondicionalmente; NO, para no
sincronizar; IF, para sincronizar solo si se cumplen algunas condiciones
adicionales, específicas para cada caso.

Estas son las implementaciones por default:

``` java
RecheckUserCredentials revisarCredencialesUsuarioAlInicializar(OnOpenAction action) {
    return RecheckUserCredentials.IF;
}

RecheckUserCredentials revisarCredencialesUsuarioAlRestaurar(OnOpenAction action) {
    return RecheckUserCredentials.IF;
}

RecheckUserCredentials revisarCredencialesUsuarioAlRetornar(WebDialogResponse response) {
    return response != null && (response.isInsertedRows() || response.isUpdatedRows())
        ? RecheckUserCredentials.IF
        : RecheckUserCredentials.NO;
}

RecheckUserCredentials revisarCredencialesUsuarioAlConfirmar(DatabaseAction action) {
    return DatabaseAction.INSERT.equals(action) || DatabaseAction.UPDATE.equals(action)
        ? RecheckUserCredentials.IF
        : RecheckUserCredentials.NO;
}
```

Como se puede observar, ningún método retorna YES. Si se cumplen ciertas
condiciones, en algunos métodos la respuesta es IF; y de lo contrario,
NO.

| **Evento** | **Condiciones para retornar IF** |
|:---|----|
| Al Inicializar | Ninguna, siempre retorna IF. |
| Al Restaurar | Ninguna, siempre retorna IF. |
| Al Retornar | En el diálogo de búsqueda se confirmaron operaciones de insert o update. |
| Al Confirmar | La operación confirmada es insert o update. |

Estas son las condiciones adicionales que se deben cumplir para
sincronizar si la respuesta es IF:

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 15%" />
<col style="width: 84%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Evento</strong></th>
<th><strong>Condiciones adicionales para sincronizar si la respuesta es
IF</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">Al Inicializar</td>
<td>Ninguna (por ahora funciona igual que si la respuesta es YES).</td>
</tr>
<tr>
<td style="text-align: left;">Al Restaurar</td>
<td>Ninguna (por ahora funciona igual que si la respuesta es YES).</td>
</tr>
<tr>
<td rowspan="2" style="text-align: left;">Al Retornar</td>
<td>En páginas de procesamiento, el diálogo búsqueda corresponde al
parámetro de instancia de alguna operación.</td>
</tr>
<tr>
<td>En páginas de registro, el diálogo búsqueda corresponde a la
propiedad segmento de la entidad.</td>
</tr>
<tr>
<td style="text-align: left;">Al Confirmar</td>
<td>La entidad es <em>auto segmentada.</em></td>
</tr>
</tbody>
</table>

##### *Métodos adicionales*

Las páginas y los asistentes de páginas de procesamiento también
incluyen los siguientes métodos:

- ``` java
  posEjecutar(AbstractMessage message);
  ```

- ``` java
  posEjecutar(AbstractMessage message, T row);
  ```

Estos métodos se ejecutan después de ejecutar operaciones de negocio. La
primera firma corresponde a operaciones de clase; la segunda, a
operaciones de instancia. Si se necesita sincronizar los permisos del
usuario actual sobre las funciones que ejecuta la página, y que le hayan
sido otorgados sobre conjuntos de segmentos dinámicos, después de
ejecutar una operación de negocio, se debe ejecutar el método
`revisarCredencialesUsuario()` del bean JSF de la página; y para una
sincronización completa se debe ejecutar el método
`UsuarioUtils.sincronizar`.

Las páginas y los asistentes de páginas de consulta y registro también
incluyen el método:

- ``` java
  posEjecutar(AbstractMessage message, T row);
  ```

Este método se ejecuta después de ejecutar operaciones de negocio. Solo
tiene esta firma, porque en las páginas de consulta y registro no se
ejecutan operaciones de negocio de clase. Si se necesita sincronizar los
permisos del usuario actual sobre las funciones que ejecuta la página, y
que le hayan sido otorgados sobre conjuntos de segmentos dinámicos,
después de ejecutar una operación de negocio, se debe ejecutar el método
`revisarCredencialesUsuario()` del bean JSF de la página; y para una
sincronización completa se debe ejecutar el método
`UsuarioUtils.sincronizar`.

Las páginas y los asistentes de páginas de registro también incluyen los
siguientes métodos:

- ``` java
  posInsert(List<T> rows);
  ```

- ``` java
  posUpdate(List<T> rows);
  ```

- ``` java
  posDelete(List<T> rows);
  ```

Si después de confirmar una operación de insert, update o delete, se
necesita una sincronización completa, entonces se debe ejecutar el
método `UsuarioUtils.sincronizar` en el método `posInsert`, `posUpdate`
o `posDelete`, respectivamente; en esos casos, adicionalmente se podría
utilizar el método `revisarCredencialesUsuarioAlConfirmar` para retornar
NO, y así evitar una doble sincronización. Y si solo se necesita
sincronizar los permisos del usuario actual sobre las funciones que
ejecuta la página, y que le hayan sido otorgados sobre conjuntos de
segmentos dinámicos, es preferible utilizar el método
`revisarCredencialesUsuarioAlConfirmar`, como se explicó anteriormente.

#### Internacionalización de la aplicación

El generador **jee2** genera archivos de recursos para cada
configuración regional soportada y, adicionalmente, archivos de recursos
por defecto, también conocidos como **archivos base** a partir del
modelo de la aplicación. En caso de que un archivo de recursos para el
idioma seleccionado por el usuario no esté disponible, la interfaz de la
aplicación utiliza el archivo base para obtener los recursos necesarios.

Los archivos de recursos son manejados con objetos de la clase
[ResourceBundle](http://docs.oracle.com/javase/7/docs/api/java/util/ResourceBundle.html)
de Java, de manera que el nombre de los archivos debe cumplir con las
reglas de nomenclatura correspondientes. Los archivos de recursos
generados son archivos de propiedades y, por lo tanto, tienen extensión
properties.

Los archivos son generados en el paquete ***root*.lib.base.bundle.crop**
de la librería de recursos de la aplicación, donde ***root***
corresponde al paquete raíz del proyecto generado. Los archivos
generados son:

- BundleDominios.properties: recursos de entidades.

- BundleEnums.properties: recursos de entidades que representan
  enumeraciones.

- BundleFunciones.properties: recursos de operaciones.

- BundleMensajes.properties: mensajes asociados a artefactos de
  diferentes clases.

- BundleMenus.properties: recursos de páginas generadas para entidades.

- BundleParametros.properties: recursos de parámetros de operaciones y
  propiedades de entidades.

- BundleWebui.properties: otros recursos asociados a artefactos de
  diferentes clases.

La gran mayoría de los recursos definidos en estos archivos son
propiedades (parejas clave/valor) correspondientes a textos establecidos
mediante los métodos *setLocalized…* y *setDefault…* de los distintos
artefactos del modelo. Por ejemplo, en BundleDominios están las
propiedades de textos establecidos con métodos **setLocalizedLabel**,
**setDefaultLabel**, **setLocalizedCollectionLabel**, etc., de
meta-entidades; en BundleFunciones, las de textos establecidos con
métodos **setLocalizedLabel**, **setDefaultLabel**,
**setLocalizedDescription**, etc., de meta-operaciones.

En caso de ser necesario, puede hacer que se generen propiedades
adicionales en los archivos BundleMensajes y BundleWebui; para ello,
simplemente agregue propiedades a los archivos que se encuentran en el
directorio `src/main/resources/adalid/jee2/bundles` de su meta-proyecto
y regenere la aplicación.

Actualmente, los idiomas soportados por el generador **jee2** son inglés
y español. Para agregar otro idioma a la aplicación generada, se deben
seguir los siguientes pasos:

- Copiar los archivos base, generados en el paquete
  ***root*.lib.base.bundle.crop**, al paquete
  ***root*.lib.base.bundle.code** de la librería de recursos de la
  aplicación.

- Renombrar los archivos copiados en el punto anterior, colocándoles el
  sufijo correspondiente al idioma que se desea agregar. El sufijo debe
  tener al menos el código del idioma y, opcionalmente, el código de
  país y la variante del archivo; por ejemplo, el sufijo **\_pt_BR**
  debe utilizarse para los archivos en portugués (pt) de Brasil (BR).

- Traducir los valores de las propiedades de los archivos renombrados en
  el punto anterior.

La interfaz de la aplicación primero busca en los archivos que se
encuentran en el paquete ***root*.lib.base.bundle.code**; después, en
los del paquete ***root*.lib.base.bundle.crop**. Por lo tanto, siguiendo
un procedimiento similar al anterior, es posible personalizar
propiedades; se deben seguir los siguientes pasos:

- Crear archivos vacíos en el paquete ***root*.lib.base.bundle.code**
  con el mismo nombre de los archivos del paquete
  ***root*.lib.base.bundle.crop** que contienen las propiedades que
  desea personalizar.

- Copiar solo las propiedades que desea personalizar, de los archivos
  generados a los archivos creados en el punto anterior. No copie los
  archivos completos; esto ocultaría totalmente los futuros cambios
  hechos al modelo.

- Modificar los archivos copiados al paquete
  ***root*.lib.base.bundle.code**. No modifique los archivos del paquete
  ***root*.lib.base.bundle.crop**; esas modificaciones se pierden al
  regenerar la aplicación.

Para información complementaria sobre la internacionalización de
aplicaciones, consulte la documentación de Java (el capítulo
[Internationalization](http://docs.oracle.com/javase/tutorial/i18n/index.html)
de [The Java
Tutorials](http://docs.oracle.com/javase/tutorial/index.html) es un buen
punto de partida).

#### Directorio de contenido estático seguro para la aplicación

De manera predeterminada, los archivos e informes generados por la
aplicación, y también los archivos adjuntos cargados (uploaded), son
almacenados en el directorio de contenido estático principal del
servidor de aplicaciones; por ejemplo, en el subdirectorio **docroot**
del directorio del dominio GlassFish; o en el subdirectorio
welcome‑content del directorio HOME de WildFly. Por regla general, es
preferible configurar la aplicación y el servidor de aplicaciones para
que tales archivos se almacenen en un directorio seguro. El directorio
es seguro si no se configura como raíz de documentos alternativa de la
aplicación o del servidor de aplicaciones; de esta manera, aún se podrá
acceder a su contenido a través de la interfaz gráfica de la aplicación,
sujeto al control de acceso provisto por la aplicación. El directorio
principal del servidor (docroot o welcome‑content) no es seguro; si se
dispone de la URL de un archivo, éste sería accesible mediante un
navegador (browser) sin siquiera iniciar una sesión de trabajo en la
aplicación.

Para utilizar un directorio de contenido estático seguro, se deben
seguir los siguientes pasos:

- Crear el directorio para almacenar el contenido estático fuera del
  directorio HOME del servidor de aplicaciones. Adicionalmente, si el
  servidor de aplicaciones está instalado en Linux, otorgar al servidor
  de aplicaciones acceso de lectura y escritura sobre el directorio.

- Definir las siguientes propiedades de sistema (system properties),
  donde ***alias*** es el alias del proyecto generado, en el archivo de
  configuración del servidor de aplicaciones (**domain.xml** de
  GlassFish o **standalone‑full.xml** de WildFly):

  - `alias.content.root.dir=ruta`\
    donde ***ruta*** es la ruta absoluta (absolute path) del directorio
    de contenido.

  - `alias.alternate.document.root.secured=true`

  - `alias.media.file.exposure.risk.acceptable=true `Especifique true si
    se desea que la aplicación pueda copiar archivos al directorio de
    contenido estático principal; de lo contrario false. Para el
    correcto funcionamiento de los componentes utilizados para recortar
    imágenes y para la reproducción de archivos de audio y video, es
    necesario copiar temporalmente los archivos al directorio de
    contenido estático principal, por lo que habría riesgo de exposición
    mientras se recorta o lleva a cabo su reproducción. Para mitigar ese
    riesgo, la aplicación genera la URL de la copia de manera aleatoria,
    y la interfaz gráfica no la muestra al usuario.

Los scripts generados de instalación y actualización (install y upgrade,
.sh y .bat), agregan las propiedades de sistema que necesita la
aplicación al archivo de configuración del servidor de aplicaciones.
Tales scripts utilizan el valor de las correspondientes variables de
ambiente definidas en los scripts variables‑conf (.sh y .bat), que se
encuentran en el directorio HOME de la aplicación. Los scripts
variables‑conf deben ser ajustados según se explica en la sección
**Configuración de proyectos generados con el generador jee2** de la
Guía de Instalación y Configuración (en ambientes
[Linux](#GuiaInstalacionLinux) y [Windows](#GuiaInstalacionWindows)). El
valor de estas (y otras) variables de ambiente se puede establecer en el
proyecto Maestro:

- El método [putEnvironmentVariable](meta-programacion-proyectos#método-putenvironmentvariable) con
  los campos CONTENT_ROOT_DIR_LINUX y/o CONTENT_ROOT_DIR_WINDOWS,
  permite definir la ruta del directorio.

- El método [addAttribute](meta-programacion-proyectos#método-addattribute) con los campos
  ALTERNATE_DOCUMENT_ROOT_SECURED y MEDIA_FILE_EXPOSURE_RISK_ACCEPTABLE,
  permite definir el valor de las otras dos variables.

### Refinación de las plantillas para generar la aplicación

A diferencia de la mayoría de los generadores de código actualmente
disponibles en el mercado, Adalid ha sido diseñado para permitirle
construir sus propios generadores, dándole total control sobre el
proceso de generación y los documentos producidos. Además, también es
posible personalizar las plantillas utilizadas para generar la
aplicación de manera individual para cada proyecto. Adalid primero busca
las plantillas en el subdirectorio **resources\velocity** del proyecto
**meta** y luego en los subdirectorios
**source\development\resources\velocity\*** de Adalid. Por lo tanto,
para personalizar una plantilla se deben seguir los siguientes pasos:

- Copiar la plantilla que se desea personalizar al directorio del
  proyecto **meta**. Al copiar la plantilla, se debe copiar la
  estructura de directorios a partir del subdirectorio **source\\
  development\resources\velocity\***. Por ejemplo, para personalizar una
  plantilla que se encuentra en
  **source\development\resources\velocity\templates\database\postgresql**
  ésta se debe copiar al subdirectorio
  **resources\velocity\templates\database\postgresql** del proyecto
  **meta**. La clase `root‑package.meta.util.extra.CopyTemplate`, en
  donde `root‑package` corresponde al nombre del paquete raíz que se
  especificó al crear el proyecto **meta** con el arquetipo, sirve para
  copiar plantillas con su estructura de directorios.

- Modificar la plantilla copiada en el paso anterior.

Adalid utiliza Apache Velocity Engine como motor de plantillas, de
manera que las plantillas deben ser elaboradas utilizando el lenguaje de
plantillas de Velocity. Para más información sobre Velocity, consulte la
página [The Apache Velocity Project](http://velocity.apache.org/).

### Definición de reglas para validar contraseñas

Una contraseña débil puede ser fácilmente adivinada o descubierta
mediante ataques automatizados. Una contraseña es débil si es demasiado
corta, o solo contiene letras o números, o sigue patrones obvios como
“123456” o “qwerty”, etc. Para reducir estos riesgos, es recomendable
exigir contraseñas fuertes: combinaciones suficientemente largas que
incluyan letras mayúsculas y minúsculas, números, caracteres especiales,
y que no repitan secuencias comunes. Si el proyecto generado tiene
habilitada la función de asignación de contraseñas de usuario, la de
cambio de contraseñas olvidadas o la de cambio de contraseña del propio
usuario, las contraseñas son validadas utilizando un conjunto de reglas
predefinidas. Para facilitar la modificación de esas reglas, los
proyectos maestros incluyen el campo `strongPasswordValidatorRules`, el
cual corresponde a una instancia de la clase
`StrongPasswordValidatorRules`. Cada campo de esa clase define una regla
diferente; todos los campos públicos pueden modificarse directamente,
sin necesidad de métodos *setter*. Solo para definir los *substrings*
prohibidos se utiliza alguna de las firmas del método **prohibit**. Las
reglas se definen agregando el código necesario en el método
**configureGenerator** del proyecto maestro. Por ejemplo:

``` java
strongPasswordValidatorRules.minimumLength = 12;
strongPasswordValidatorRules.minimumUpperCaseNumber = 2;
strongPasswordValidatorRules.prohibit("password", "secret");
```

Para no validar las contraseñas, basta agregar la siguiente instrucción:

``` java
strongPasswordValidatorRules.enabled = false;
```

La siguiente tabla muestra los campos de la clase
`StrongPasswordValidatorRules`.

<table style="width:100%;" data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 39%" />
<col style="width: 50%" />
<col style="width: 10%" />
</colgroup>
<thead>
<tr>
<th><strong>Nombre</strong></th>
<th style="text-align: left;"><strong>Descripción</strong></th>
<th style="text-align: center;"><strong>Default</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a>minimumLength</span></code></pre></div></td>
<td style="text-align: left;">Especifica la longitud mínima que debe
tener la contraseña. Su valor debe ser mayor o igual a 4 y menor o igual
a 128.</td>
<td style="text-align: center;">8</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a>maximumLength</span></code></pre></div></td>
<td style="text-align: left;">Especifica la longitud máxima permitida
para la contraseña. Su valor debe ser mayor o igual que
<code>minimumLength</code> y menor o igual a 128.</td>
<td style="text-align: center;">32</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a>minimumUpperCaseNumber</span></code></pre></div></td>
<td style="text-align: left;">Número mínimo de caracteres en mayúsculas
que debe contener la contraseña. Su valor debe ser mayor o igual a 0 y
menor o igual que <code>maximumLength</code>.</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a>minimumLowerCaseNumber</span></code></pre></div></td>
<td style="text-align: left;">Número mínimo de caracteres en minúsculas
que debe contener la contraseña. Su valor debe ser mayor o igual a 0 y
menor o igual que <code>maximumLength</code>.</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb5"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true" tabindex="-1"></a>minimumDigitNumber</span></code></pre></div></td>
<td style="text-align: left;">Número mínimo de dígitos (0–9) que debe
contener la contraseña. Su valor debe ser mayor o igual a 0 y menor o
igual que <code>maximumLength</code>.</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb6"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true" tabindex="-1"></a>minimumSpecialNumber</span></code></pre></div></td>
<td style="text-align: left;">Número mínimo de caracteres especiales
(por ejemplo, @, #, !, etc.) que debe contener la contraseña. Su valor
debe ser mayor o igual a 0 y menor o igual que
<code>maximumLength</code>.</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb7"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb7-1"><a href="#cb7-1" aria-hidden="true" tabindex="-1"></a>maximumRepeatingCharacters</span></code></pre></div></td>
<td style="text-align: left;">Número máximo de caracteres repetidos
consecutivos permitidos en la contraseña. Su valor debe ser mayor o
igual a 0 y menor o igual que <code>maximumLength</code>.</td>
<td style="text-align: center;">3</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb8"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb8-1"><a href="#cb8-1" aria-hidden="true" tabindex="-1"></a>maximumAlphabeticalSequence</span></code></pre></div></td>
<td style="text-align: left;">Número máximo de caracteres consecutivos
en secuencia alfabética permitidos. Su valor debe ser mayor o igual a 0
y menor o igual que <code>maximumLength</code>.</td>
<td style="text-align: center;">3</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb9"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb9-1"><a href="#cb9-1" aria-hidden="true" tabindex="-1"></a>maximumNumericalSequence</span></code></pre></div></td>
<td style="text-align: left;">Número máximo de caracteres consecutivos
en secuencia numérica permitidos. Su valor debe ser mayor o igual a 0 y
menor o igual que <code>maximumLength</code>.</td>
<td style="text-align: center;">3</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb10"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb10-1"><a href="#cb10-1" aria-hidden="true" tabindex="-1"></a>maximumKeyboardSequence</span></code></pre></div></td>
<td style="text-align: left;">Número máximo de caracteres consecutivos
en secuencias comunes del teclado permitidos. Su valor debe ser mayor o
igual a 0 y menor o igual que <code>maximumLength</code>.</td>
<td style="text-align: center;">4</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb11"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb11-1"><a href="#cb11-1" aria-hidden="true" tabindex="-1"></a>rangeLowerBound</span></code></pre></div></td>
<td style="text-align: left;">Límite inferior del rango de números que
puede tener una contraseña. Su valor debe ser mayor o igual a 0 y menor
o igual a 100.000.000. Si su valor es igual al valor de
<code>rangeUpperBound</code>, entonces no se utiliza esta regla. El
rango definido incluye en límite inferior.</td>
<td style="text-align: center;">1000</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb12"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb12-1"><a href="#cb12-1" aria-hidden="true" tabindex="-1"></a>rangeUpperBound</span></code></pre></div></td>
<td style="text-align: left;">Límite superior del rango de números que
puede tener una contraseña. Su valor debe ser mayor que
<code>rangeLowerBound</code> y menor o igual a 1.000.000.000. Si su
valor es igual al valor de <code>rangeLowerBound</code>, entonces no se
utiliza esta regla. El rango definido no incluye en límite
superior.</td>
<td style="text-align: center;">10.000</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb13"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb13-1"><a href="#cb13-1" aria-hidden="true" tabindex="-1"></a>passwordHistorySize</span></code></pre></div></td>
<td style="text-align: left;">Número de contraseñas anteriores que no se
pueden reutilizar. Su valor debe ser un número del 0 al 5. Si su valor
es 0, se pueden reutilizar todas.</td>
<td style="text-align: center;"><div class="sourceCode" id="cb14"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb14-1"><a href="#cb14-1" aria-hidden="true" tabindex="-1"></a><span class="dv">5</span></span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb15"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb15-1"><a href="#cb15-1" aria-hidden="true" tabindex="-1"></a>prohibitSpaces</span></code></pre></div></td>
<td style="text-align: left;"><code>true</code> si la contraseña no debe
contener espacios; de lo contrario <code>false</code>.</td>
<td style="text-align: center;"><div class="sourceCode" id="cb16"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb16-1"><a href="#cb16-1" aria-hidden="true" tabindex="-1"></a><span class="kw">true</span></span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb17"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb17-1"><a href="#cb17-1" aria-hidden="true" tabindex="-1"></a>prohibitUserCode</span></code></pre></div></td>
<td style="text-align: left;"><code>true</code> si la contraseña no debe
contener el código de usuario, incluso si está escrito al revés, de
derecha a izquierda; de lo contrario <code>false</code>.</td>
<td style="text-align: center;"><div class="sourceCode" id="cb18"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb18-1"><a href="#cb18-1" aria-hidden="true" tabindex="-1"></a><span class="kw">true</span></span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb19"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb19-1"><a href="#cb19-1" aria-hidden="true" tabindex="-1"></a>prohibitUserSubstrings</span></code></pre></div></td>
<td style="text-align: left;"><code>true</code> si la contraseña no debe
contener <em>substrings</em> del nombre de usuario, incluso si están
escritos al revés, de derecha a izquierda; de lo contrario
<code>false</code>.</td>
<td style="text-align: center;"><div class="sourceCode" id="cb20"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb20-1"><a href="#cb20-1" aria-hidden="true" tabindex="-1"></a><span class="kw">true</span></span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb21"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb21-1"><a href="#cb21-1" aria-hidden="true" tabindex="-1"></a>enabled</span></code></pre></div></td>
<td style="text-align: left;"><code>true</code> si la validación de
contraseñas está habilitada; de lo contrario <code>false</code>.</td>
<td style="text-align: center;"><div class="sourceCode" id="cb22"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb22-1"><a href="#cb22-1" aria-hidden="true" tabindex="-1"></a><span class="kw">true</span></span></code></pre></div></td>
</tr>
</tbody>
</table>

#### Método prohibit

El método **prohibit** se utiliza para para definir un conjunto de
*substrings* que las contraseñas no pueden incluir, incluso si están
escritos al revés.

El método **prohibit** debe ejecutarse en el método
**configureGenerator** del proyecto maestro y tiene tres firmas, las
cuales se describen a continuación.

prohibit()

Prohíbe el conjunto de *substrings* predefinido: `admin`, `change`,
`clave`, `contrase`, `demo`, `guest`, `letmein`, `login`, `passw`,
`root`, `secret`, `test` y `welcome`.

``` java
strongPasswordValidatorRules.prohibit();
```

prohibit(String... substrings)

Prohíbe uno o más *substrings*. Por ejemplo:

``` java
strongPasswordValidatorRules.prohibit("password", "secret");
```

prohibit(Collection\<String\> substrings)

Prohíbe todos los *substrings* incluidos en el conjunto. Por ejemplo:

``` java
Set<String> substrings = Set.of("password", "secret");
strongPasswordValidatorRules.prohibit(substrings);
```

### Firma electrónica de los archivos PDF generados

Para que la aplicación generada pueda firmar electrónicamente los
archivos PDF que produce es necesario configurar el servidor de
aplicaciones en el que se ejecuta. La configuración consiste en
suministrar el archivo de firma electrónica (en formato .pfx o .p12) y
el archivo que contiene la contraseña del archivo de firma electrónica.

Para suministrar el archivo de firma electrónica debe escoger una de las
siguientes opciones:

- Almacenar el archivo en un directorio al cual el servidor de
  aplicaciones tenga acceso, y añadir la propiedad
  **electronic.signature.file** a las propiedades del sistema del
  servidor de aplicaciones; el valor de la propiedad sería la ruta
  absoluta del archivo. El formato del archivo puede ser .pfx o .p12.

- Almacenar el archivo en formato .p12 con el nombre ***alias*.p12**,
  donde ***alias*** corresponde al alias del proyecto, en un directorio
  al que el servidor de aplicaciones tenga acceso. La ruta del archivo
  se determina de esta manera: si la propiedad del sistema
  **credentials.dir** está definida y contiene la ruta de un directorio
  legible, se utiliza esa ruta; de lo contrario, se utiliza la ruta del
  subdirectorio **credenciales** del directorio de trabajo del usuario
  (*user working directory*) del servidor de aplicaciones. En Java, El
  directorio de trabajo del usuario corresponde al valor de la propiedad
  del sistema `user.dir`; su valor por defecto es propio del servidor de
  aplicaciones:

<!-- -->

- GlassFish: **GLASSFISH_HOME/domains/domain1/config**

- WildFly: **JBOSS_HOME/bin**

Para suministrar el archivo que contiene la contraseña del archivo de
firma electrónica debe escoger una de las siguientes opciones:

- Almacenar el archivo en un directorio al cual el servidor de
  aplicaciones tenga acceso, y añadir la propiedad
  **electronic.signature.password.file** a las propiedades del sistema
  del servidor de aplicaciones; el valor de la propiedad sería la ruta
  absoluta del archivo.

- Almacenar el archivo con el nombre ***alias*.pwd** a las propiedades
  del sistema del servidor de aplicaciones, donde ***alias***
  corresponde al alias del proyecto, en un directorio al que el servidor
  de aplicaciones tenga acceso. La ruta del archivo se determina de esta
  manera: si la propiedad del sistema **credentials.dir** está definida
  y contiene la ruta de un directorio legible, se utiliza esa ruta; de
  lo contrario, se utiliza la ruta del subdirectorio **credenciales**
  del directorio de trabajo del usuario (*user working directory*) del
  servidor de aplicaciones. En Java, El directorio de trabajo del
  usuario corresponde al valor de la propiedad del sistema `user.dir`;
  su valor por defecto es propio del servidor de aplicaciones:

<!-- -->

- GlassFish: **GLASSFISH_HOME/domains/domain1/config**

- WildFly: **JBOSS_HOME/bin**

Las propiedades **electronic.signature.file**,
**electronic.signature.password.file** y **credentials.dir** se pueden
definir para un proyecto específico o para una suite de proyectos,
utilizando el prefijo ***alias*** o ***suite***, respectivamente;
también para todos los proyectos en el servidor de aplicaciones,
omitiendo el prefijo o utilizando el prefijo **application**. Por
ejemplo:

- ***alias***<!-- -->**.electronic.signature.file**, donde ***alias***
  corresponde al alias del proyecto.

- ***suite***<!-- -->**.electronic.signature.file**, donde ***suite***
  corresponde al código de la suite a la que pertenece el proyecto.

- **electronic.signature.file** o
  **application**<!-- -->**.electronic.signature.file**, para todos los
  proyectos.

Por motivos de seguridad, es conveniente restringir el acceso a los
archivos.

### Firma HMAC de las URL para compartir informes

Para que la aplicación generada pueda firmar con HMAC las URL para
compartir informes, es necesario configurar el servidor de aplicaciones
en el que se ejecuta. La configuración consiste en suministrar la clave
secreta requerida para cifrar y descifrar las URL. Para ello debe
escoger una de las siguientes opciones:

- Almacenar la clave secreta en un archivo ubicado en un directorio al
  cual el servidor de aplicaciones tenga acceso, y añadir la propiedad
  **hmac.key.file** a las propiedades del sistema del servidor de
  aplicaciones; el valor de la propiedad sería la ruta absoluta del
  archivo.

- Almacenar la clave secreta en un archivo llamado ***alias*.hmac.key**,
  donde ***alias*** corresponde al alias del proyecto, en un directorio
  al que el servidor de aplicaciones tenga acceso. La ruta del archivo
  se determina de esta manera: si la propiedad del sistema
  **credentials.dir** está definida y contiene la ruta de un directorio
  legible, se utiliza esa ruta; de lo contrario, se utiliza la ruta del
  subdirectorio **credenciales** del directorio de trabajo del usuario
  (*user working directory*) del servidor de aplicaciones. En Java, El
  directorio de trabajo del usuario corresponde al valor de la propiedad
  del sistema `user.dir`; su valor por defecto es propio del servidor de
  aplicaciones:

<!-- -->

- GlassFish: **GLASSFISH_HOME/domains/domain1/config**

- WildFly: **JBOSS_HOME/bin**

Las propiedades **hmac.key.file** y **credentials.dir** se pueden
definir para un proyecto específico o para una suite de proyectos,
utilizando el prefijo ***alias*** o ***suite***, respectivamente;
también para todos los proyectos en el servidor de aplicaciones,
omitiendo el prefijo o utilizando el prefijo **application**. Por
ejemplo:

- ***alias***<!-- -->**.hmac.key.file**, donde ***alias*** corresponde
  al alias del proyecto.

- ***suite***<!-- -->**.hmac.key.file**, donde ***suite*** corresponde
  al código de la suite a la que pertenece el proyecto.

- **hmac.key.file** o **application**<!-- -->**.hmac.key.file**, para
  todos los proyectos.

Dado que las claves secretas deben mantenerse protegidas por motivos de
seguridad, es conveniente restringir el acceso al archivo que las
contiene.

Opcionalmente, se pueden definir otras dos propiedades del sistema para
controlar el ciclo de vida y la frecuencia de acceso a los informes
compartidos, mitigando así posibles ataques de denegación de servicio
(DoS) por saturación de sesiones en el servidor. Estas propiedades son:

- **max.inactive.interval**: Define el tiempo máximo de vida (en
  minutos) de la sesión HTTP temporal que se crea al acceder al informe.
  Su valor debe estar comprendido entre 1 y 10. Si se omite o se
  suministra un valor fuera de este rango, se utilizará un límite por
  defecto de 3 minutos.

- **requests.per.interval**: Establece la cantidad máxima de peticiones
  permitidas para un mismo informe dentro del período de tiempo definido
  por la propiedad max.inactive.interval. Su valor debe estar
  comprendido entre 1 y 10. Si se omite o se suministra un valor fuera
  de este rango, se utilizará un límite por defecto de 5 peticiones.

Al igual que las anteriores, estas propiedades también se pueden definir
para un proyecto específico o para una suite de proyectos, utilizando el
prefijo ***alias*** o ***suite***, respectivamente; o para todos los
proyectos en el servidor de aplicaciones, omitiendo el prefijo o
utilizando el prefijo **application**.

### Generación de Monolitos Modulares

En el ciclo de vida de una aplicación empresarial Jakarta EE (JEE) es
común iniciar el desarrollo consolidando todos los módulos de la
aplicación en un único artefacto desplegable, es decir, en un Monolito.
Sin embargo, por razones de escalabilidad, rendimiento o segmentación,
puede ser conveniente dividirla en Monolitos Modulares, es decir, en
múltiples aplicaciones empresariales independientes que interactúan
entre sí y comparten una misma base de datos.

Este anexo describe el particionamiento de un sistema monolítico en un
conjunto de unidades de despliegue:

- Una base de datos centralizada.

- Una aplicación transversal para la los servicios y módulos provistos
  por la plataforma **jee2**, tales como Control de Acceso, Auditoría,
  Gestión de Tareas, etc.

- Varias aplicaciones independientes dedicadas a los módulos específicos
  del negocio.

Este particionamiento se configura a nivel del PSM, es decir, el
Platform Specific Model. El PIM, o Platform Independent Model, que
define las entidades, reglas de negocio y operaciones, no sufre
alteraciones. Por lo tanto, la configuración se realiza solo a través de
las clases correspondientes a proyectos Maestros, indicando el
empaquetado, la raíz de contexto y las interfaces gráficas que deben
generarse.

#### *El Monolito Original*

En el ejemplo de este anexo, el modelo monolítico original se configura
mediante dos clases principales:

- **MaestroBase**: define los módulos que componen el sistema. En este
  modelo, se asume que todos los módulos deben contar con su interfaz
  gráfica y reglas de seguridad generadas localmente, activando los
  parámetros menú y role de la anotación **@ProjectModule**.

``` java
public abstract class MaestroBase extends ProyectoPrime {
    @ProjectModule(menu = Kleenean.TRUE, role = Kleenean.TRUE)
    protected ModuloClientes mod1;
    @ProjectModule(menu = Kleenean.TRUE, role = Kleenean.TRUE)
    protected ModuloPedidos mod2;
    @ProjectModule(menu = Kleenean.TRUE, role = Kleenean.TRUE)
    protected ModuloDocumentos mod3;
    @ProjectModule(menu = Kleenean.TRUE, role = Kleenean.TRUE,
        roleTypes = {RoleType.PROCESSOR, RoleType.READER})
    protected Auditoria modx1;
    @ProjectModule(menu = Kleenean.TRUE, role = Kleenean.TRUE)
    protected ControlAcceso modx2;
    @ProjectModule(role = Kleenean.TRUE, roleTypes = RoleType.PROCESSOR)
    protected ControlProcesos modx3;
    @ProjectModule(role = Kleenean.TRUE,
        roleTypes = {RoleType.PROCESSOR, RoleType.READER})
    protected ControlServicios modx6;
    @ProjectModule(role = Kleenean.TRUE,
        roleTypes = {RoleType.PROCESSOR, RoleType.READER})
    protected ControlTareas modx7;
}
```

- **MaestroMonolito**: genera el monolito original; utiliza la anotación
  **@MasterProject** y los métodos **configureBuilder** y
  **configureGenerator** para definir el artefacto final y su base de
  datos asociada.

``` java
@MasterProject(alias = MaestroMonolito.ALIAS, ...)
public class MaestroMonolito extends MaestroBase {
    public static final String ALIAS = "xyz2ap101";
    public static final String DATABASE = "xyz2db101";
    @Override
    public void configureBuilder() {
        super.configureBuilder();
        setRoleWebAppDissociationAllowed(true);
    }
     @Override
    public void configureGenerator() {
        super.configureGenerator();
        setDatabaseName(DATABASE);
    }
}
```

#### *La Jerarquía Modular*

Para lograr la separación física, se sustituye **MaestroMonolito** por
una familia de generadores especializados:

- **MaestroPostgreSQL**: genera la base de datos compartida; extiende
  **MaestroBase**, donde todos los módulos están activos, para asegurar
  que el generador construya el esquema completo. Utiliza los siguientes
  métodos:

  - **setRoleWebAppDissociationAllowed**: para incluir componentes que
    permitan disociar roles y aplicaciones Web. De manera
    predeterminada, todos los roles están asociados con todas las
    aplicaciones; si hubiese roles que no deban ser utilizados por
    algunas aplicaciones, esta configuración permite disociarlos. Por lo
    general, se utiliza solamente en proyectos maestros que generan una
    base de datos y un Control de Acceso compartidos.

  - **addWebApplication**: para agregar cada aplicación a la lista de
    aplicaciones Web del proyecto. Dado que automáticamente se genera
    una sola aplicación Web, este método permite agregar aplicaciones
    adicionales para proyectos maestros que generan una base de datos
    compartida por múltiples aplicaciones.

``` java
@MasterProject(acronym = XYZ.ACRONYM, alias = "xyz2db101")
public class MaestroPostgreSQL extends MaestroMonolito {
    @Override
    public void configureBuilder() {
        super.configureBuilder();
        setRoleWebAppDissociationAllowed(true);
        addWebApplication(WebApplication.of("xyz2ap10100-web",
            "Infraestructura Compartida"));
        addWebApplication(WebApplication.of("xyz2ap10101-web",
            "Gestión de Clientes"));
        addWebApplication(WebApplication.of("xyz2ap10102-web",
            "Gestión de Pedidos"));
        addWebApplication(WebApplication.of("xyz2ap10103-web",
            "Gestión de Documentos"));
    }
}
```

- **MaestroModulosJEE2**: genera la aplicación de servicios
  transversales. Utiliza los siguientes métodos y anotaciones:

  - **setMultiApplication**: para especificar que el proyecto generado
    puede utilizar vistas (páginas) del módulo Web de aplicaciones
    empresariales de otros proyectos.

  - **setApplicationContextRoot**: para establecer la raíz de contexto
    del módulo Web de la aplicación empresarial que contiene las vistas
    (páginas) de los módulos foráneos.

  - **@ProjectModule**: para mantener activa la infraestructura, pero
    silenciando la compilación local de las vistas e interfaces de los
    módulos de negocio (omitiendo los parámetros **menu** y **role**).

``` java
@MasterProject(alias = "xyz2ap10100")
public class MaestroModulosJEE2 extends ProyectoPrime {
    @Override
    public void configureBuilder() {
        super.configureBuilder();
        setMultiApplication(true);
    }
    @Override
    public void configureGenerator() {
        super.configureGenerator();
        setApplicationContextRoot("xyz2ap10101-web",
            ModuloClientes.class);
        setApplicationContextRoot("xyz2ap10102-web",
            ModuloPedidos.class);
        setApplicationContextRoot("xyz2ap10103-web",
            ModuloDocumentos.class);
    }
    @ProjectModule
    protected ModuloClientes mod1;
    @ProjectModule
    protected ModuloPedidos mod2;
    @ProjectModule
    protected ModuloDocumentos mod3;
    @ProjectModule(menu = Kleenean.TRUE, role = Kleenean.TRUE,
        roleTypes = {RoleType.PROCESSOR, RoleType.READER})
    protected Auditoria modx1;
    @ProjectModule(menu = Kleenean.TRUE, role = Kleenean.TRUE)
    protected ControlAcceso modx2;
    @ProjectModule(role = Kleenean.TRUE, roleTypes = RoleType.PROCESSOR)
    protected ControlProcesos modx3;
    @ProjectModule(role = Kleenean.TRUE,
        roleTypes = {RoleType.PROCESSOR, RoleType.READER})
    protected ControlServicios modx6;
    @ProjectModule(role = Kleenean.TRUE,
        roleTypes = {RoleType.PROCESSOR, RoleType.READER})
    protected ControlTareas modx7;
}
```

- **MaestroBaseModulosNegocio**: superclase común para las aplicaciones
  de negocio. - Utiliza los siguientes métodos y anotaciones:

  - **setDisablePrivateAndOtherContextEntitiesBplCodeGen**: para
    inhabilitar la generación de código BPL (Business Process Logic) de
    entidades cuyas vistas se encuentran en el módulo Web de otra
    aplicación.

  - **setDisablePrivateAndOtherContextEntitiesBwsCodeGen**: para
    inhabilitar la generación de código BWS (Business Web Service) de
    esas mismas entidades.

  - **configureGenerator**: para mapear en bloque las dependencias
    transversales estableciendo sus raíces de contexto hacia la
    aplicación de infraestructura.

``` java
public abstract class MaestroBaseModulosNegocio extends ProyectoPrime {
    @Override
    public void configureBuilder() {
        super.configureBuilder();
        setMultiApplication(true);
    }
    @Override
    public void configureGenerator() {
        super.configureGenerator();
        setDisablePrivateAndOtherContextEntitiesBplCodeGen(true);
        setDisablePrivateAndOtherContextEntitiesBwsCodeGen(true);
        configureGenerator("xyz2ap10100");
    }
    protected void configureGenerator(String alias) {
        setApplicationContextRoot(alias + "-web", ControlAcceso.class);
        setApplicationContextRoot(alias + "-web", ControlProcesos.class);
    }
    protected Usuario Usuario;
    @ProjectModule
    protected Auditoria modx1;
    @ProjectModule
    protected ControlAcceso modx2;
    @ProjectModule
    protected ControlProcesos modx3;
    @ProjectModule
    protected ControlServicios modx6;
    @ProjectModule
    protected ControlTareas modx7;
}
```

- **MaestroClientes**<!-- -->**,** **MaestroPedidos**<!-- -->**,**
  **MaestroDocumentos**: generan las aplicaciones para los módulos
  específicos del negocio. Utilizan los siguientes métodos:

  - **setApplicationContextRoot**: Establece la raíz de contexto del
    módulo Web; el valor null especifica que las vistas correspondientes
    residen en la aplicación empresarial actual.

  - **setApplicationContextRoot**: Establece la raíz de contexto de
    dominios hermanos ubicados en aplicaciones empresariales de otros
    proyectos.

  - **setBwsCodeGenEnabled**: Especifica si se debe, o no, generar
    código BWS (Business Web Service) para una entidad determinada.

  - **setFwsCodeGenEnabled** Especifica si se debe, o no, generar código
    FWS (Façade Web Service) para una entidad determinada.

``` java
@MasterProject(alias = "xyz2ap10101")
public class MaestroClientes extends MaestroBaseModulosNegocio {
    @Override
    public void configureGenerator() {
        super.configureGenerator();
        setApplicationContextRoot(null, ModuloClientes.class);
        setApplicationContextRoot("xyz2ap10102-web",
            ModuloPedidos.class);
        setApplicationContextRoot("xyz2ap10103-web",
            ModuloDocumentos.class);
        setApplicationContextRoot(null, Segmento.class);
    }
    @ProjectModule(menu = Kleenean.TRUE, role = Kleenean.TRUE)
    protected ModuloClientes mod1;
    @ProjectModule
    protected ModuloPedidos mod2;
    @ProjectModule
    protected ModuloDocumentos mod3;
}
@MasterProject(alias = "xyz2ap10102")
public class MaestroPedidos extends MaestroBaseModulosNegocio {
    protected Cliente Cliente;
    @Override
    public void configureGenerator() {
        super.configureGenerator();
        setApplicationContextRoot("xyz2ap10101-web",
            ModuloClientes.class);
        setApplicationContextRoot(null, ModuloPedidos.class);
        setApplicationContextRoot("xyz2ap10103-web",
            ModuloDocumentos.class);
        setApplicationContextRoot(null, Segmento.class);
        setApplicationContextRoot(null, DocumentoProducto.class);
    }
    @Override
    protected void disablePrivateAndOtherContextEntitiesCodeGen() {
        super.disablePrivateAndOtherContextEntitiesCodeGen();
        setBwsCodeGenEnabled(false, DocumentoProducto.class);
        setFwsCodeGenEnabled(false, DocumentoProducto.class);
    }
    @ProjectModule
    protected ModuloClientes mod1;
    @ProjectModule(menu = Kleenean.TRUE, role = Kleenean.TRUE)
    protected ModuloPedidos mod2;
    @ProjectModule
    protected ModuloDocumentos mod3;
}
@MasterProject(alias = "xyz2ap10103")
public class MaestroDocumentos extends MaestroBaseModulosNegocio {
    protected Cliente Cliente;
    protected Producto Producto;
    protected DocumentoCliente DocumentoCliente;
    protected DocumentoProducto DocumentoProducto;
    @Override
    public void configureGenerator() {
        super.configureGenerator();
        setApplicationContextRoot("xyz2ap10101-web",
            ModuloClientes.class);
        setApplicationContextRoot("xyz2ap10102-web",
            ModuloPedidos.class);
        setApplicationContextRoot(null, ModuloDocumentos.class);
        setApplicationContextRoot(null, Segmento.class);
    }
    @ProjectModule
    protected ModuloClientes mod1;
    @ProjectModule
    protected ModuloPedidos mod2;
    @ProjectModule(menu = Kleenean.TRUE, role = Kleenean.TRUE)
    protected ModuloDocumentos mod3;
}
```

#### *Principales Métodos para la Configuración de Monolitos Modulares*

A continuación, se presenta un resumen de los principales métodos
descritos en la Guía de Meta-Programación, directamente relacionados con
la configuración y enrutamiento de Monolitos Modulares.

- **Gestión de Aplicaciones y Enrutamiento (Topología)**

  - **addWebApplication**: Agrega una aplicación a la lista de
    aplicaciones Web del proyecto. Indispensable en proyectos maestros
    que generan una base de datos compartida por múltiples aplicaciones.

  - **setMultiApplication**: Especifica si el proyecto generado puede
    utilizar vistas (páginas) del módulo Web de aplicaciones
    empresariales de otros proyectos.

  - **setApplicationContextRoot**: Establece la raíz de contexto del
    módulo Web de la aplicación empresarial que contiene las vistas de
    una entidad o de un conjunto de entidades.

  - **setApplicationOrigin**: Establece el origen de la aplicación
    empresarial que contiene las vistas (páginas) de la entidad (ej.
    protocolo, IP o nombre del servidor y puerto).

  - **setApplicationConsolePath**: Establece la parte intermedia del
    path de las vistas (páginas) de consola de procesamiento de una
    entidad.

  - **setApplicationReadingPath**: Establece la parte intermedia del
    path de las vistas (páginas) de consulta de una entidad.

  - **setApplicationRegistrationPath**: Establece la parte intermedia
    del path de las vistas (páginas) de registro de una entidad.

- **Configuración de Base de Datos y Control de Acceso Distribuido**

  - **setRoleWebAppDissociationAllowed**: Especifica si se deben incluir
    componentes que permitan disociar roles y aplicaciones Web en el
    módulo de Control de Acceso.

  - **setSecurityRealmType**: Establece el tipo de dominio de seguridad
    del proyecto, vital para coordinar el acceso entre diferentes
    dominios aislados.

- **Inhabilitación de Generación de Código Transversal** Evita la
  generación de código inerte para entidades que pertenecen a
  aplicaciones empresariales de otros proyectos:

  - **setDisablePrivateAndOtherContextEntitiesBplCodeGen**: Inhabilita
    la generación de código BPL (Business Process Logic) de entidades
    ajenas al contexto actual.

  - **setDisablePrivateAndOtherContextEntitiesBwsCodeGen**: Inhabilita
    la generación de código BWS (Business Web Service) de entidades
    ajenas.

  - **setDisablePrivateAndOtherContextEntitiesDafCodeGen**: Inhabilita
    la generación de fachadas DAF (Data Access Façade) de entidades
    ajenas.

  - **setDisablePrivateAndOtherContextEntitiesFwsCodeGen**: Inhabilita
    la generación de código FWS (Façade Web Service) de entidades
    ajenas.

- **Valores por Defecto de Generación de Código** Establecen el
  comportamiento base de un proyecto modular:

  - **setDefaultEntityCodeGenBPL**: Establece el valor por defecto de
    generación de código BPL para el proyecto.

  - **setDefaultEntityCodeGenBWS**: Ídem para código BWS.

  - **setDefaultEntityCodeGenDAF**: Ídem para fachadas DAF.

  - **setDefaultEntityCodeGenFWS**: Ídem para código FWS.

- **Configuración Específica por Entidad** Controlan puntualmente la
  generación de capas lógicas para entidades específicas (por ejemplo,
  entidades foráneas importadas localmente):

  - **setBplCodeGenEnabled**: Especifica si se debe generar código BPL
    para una entidad.

  - **setBwsCodeGenEnabled**: Especifica si se debe generar código BWS
    para una entidad.

  - **setDafCodeGenEnabled**: Especifica si se debe generar una fachada
    de acceso a datos (DAF) para una entidad.

  - **setFwsCodeGenEnabled**: Especifica si se debe generar código FWS
    para una entidad.

# Apéndice 6: Uso de los servicios Web generados

Los servicios Web generados son construidos utilizando JAX-RS. JAX-RS es
el API de Java para servicios web RESTful. Los servicios web RESTful son
servicios web ligeros y poco acoplados, particularmente adecuados para
crear un API para clientes por Internet. Representational State Transfer
(REST) es un estilo arquitectónico de aplicación cliente-servidor
centrado en la transferencia de representaciones de recursos a través de
solicitudes y respuestas. En el estilo arquitectónico REST, los datos y
la funcionalidad se consideran recursos y se accede a ellos mediante
identificadores uniformes de recursos (URI), generalmente enlaces en la
Web. Los recursos están representados por documentos y se actúa
utilizando un conjunto de operaciones simples y bien definidas.

Dependiendo de las opciones seleccionadas, el proyecto generado puede
incluir servicios para ejecutar operaciones de negocio y para
operaciones de consulta y registro (vea los métodos
[setInternetAccessAllowed](meta-programacion-proyectos#método-setwebservicesenabled) y
[setWebServicesEnabled](meta-programacion-proyectos#método-setwebservicesenabled) del proyecto
maestro y las anotaciones [EntityCodeGen](meta-programacion-entidades-parte-1#anotación-entitycodegen) y
[ProcessOperationClass](meta-programacion-operaciones#anotación-processoperationclass)).

Para construir clientes de servicios Web RESTful con Java, se utiliza el
API de Cliente JAX-RS. Para obtener información al respecto, consulte la
documentación de Java (el capítulo [Accessing REST Resources with the
Jakarta REST Client
API](https://eclipse-ee4j.github.io/jakartaee-tutorial/#accessing-rest-resources-with-the-jakarta-rest-client-api)
de [The Jakarta EE
Tutorial](https://eclipse-ee4j.github.io/jakartaee-tutorial/) es un buen
punto de partida). Las secciones siguientes proveen la información
necesaria para la construcción de clientes con cualquiera de las
opciones disponibles.

Las rutas de los servicios siempre son relativas a la raíz de contexto
(context-root) del módulo Web que contiene el API REST del proyecto. El
formato de la URL completa (absoluta) de un servicio es
**protocolo://servidor:puerto/context-root/ruta-relativa-del-servicio**,
combinado:

- El **protocolo**, **servidor** y **puerto** donde está desplegado el
  servidor de aplicaciones.

- El **context-root** del módulo Web que contiene el API REST. En los
  proyectos generados la raíz de contexto de este módulo es el alias del
  proyecto generado con el sufijo `-web-api`.

- La ruta relativa del servicio.

Por ejemplo, si el servidor está en **http://localhost:8080** y el alias
del proyecto es **showcase102**, la URL completa para acceder al
servicio de inicio de sesión, cuya ruta relativa es
**/services/auth/login**, sería:

**http://localhost:8080/showcase102-web-api/services/auth/login**

### Servicios para ejecutar operaciones de negocio

Los servicios para ejecutar operaciones de negocio responden a
solicitudes HTTP POST.

La ruta relativa de estos servicios es
**/**services**/**process**/*entidad*/*método***.

Por ejemplo, la ruta relativa para ejecutar el método
**solicitarVerificacion** de la entidad **DocumentoCliente** sería
**/**services**/**process**/documentoCliente/solicitarVerificacion**.

Los métodos consumen y producen un objeto de la clase Message
correspondiente a la operación, representados mediante XML o JSON. Estos
objetos se transmiten como entidades en los cuerpos de las solicitudes y
las respuestas HTTP (HTTP request and response entity bodies). Los
campos **condicion** y **mensaje** de los objetos Message producidos
contienen información sobre el resultado de la ejecución de la
operación.

En el ejemplo anterior, el método **solicitarVerificacion** de la
entidad **DocumentoCliente** consume y produce un objeto de la clase
**DocumentoClienteSolicitarVerificacionMessage**.

El paquete ***root*.lib.data.jms.business.message**, donde ***root***
corresponde al paquete raíz del proyecto generado, contiene la
definición de todas las clases Message.

### Servicios para ejecutar operaciones de consulta y registro (CRUD)

#### Servicios para obtener una instancia de una clase de entidad

Los servicios para obtener una instancia de una clase de entidad
persistente mediante su clave primaria responden a solicitudes HTTP GET.

La ruta relativa de estos servicios es
**/**services**/**facade**/*entidad*/*clave***.

Por ejemplo, la ruta relativa para obtener el cliente cuya clave
primaria es 123456789 sería
**/**services**/**facade**/*cliente/123456789***.

Los servicios producen un objeto de la correspondiente clase de entidad,
representado mediante XML o JSON. Este objeto se transmite como entidad
en los cuerpos de las respuestas HTTP (HTTP response entity bodies).

En el ejemplo anterior, el servicio produce un objeto de la clase
**Cliente**.

El paquete ***root*.ejb.persistence.entity**, donde ***root***
corresponde al paquete raíz del proyecto generado, contiene la
definición de todas las clases de entidad.

#### Servicios para obtener una lista de instancias de una clase de entidad

Los servicios para obtener una lista de instancias de una clase de
entidad persistente mediante criterios de búsqueda responden a
solicitudes HTTP GET.

La ruta relativa de estos servicios es
**/**services**/**facade**/*entidad*?criteria=*criterios*&max=*cantidad***.

Los criterios de búsqueda y la cantidad de instancias a retornar se
especifican mediante los parámetros criteria y max, respectivamente.
Ambos son opcionales. Si no se especifica ninguno, el servicio producirá
una lista con todas las instancias de la entidad. Si se especifica el
parámetro criteria, la lista producida incluye solo las instancias que
satisfacen los criterios de búsqueda especificados. Los criterios se
deben especificar con la sintaxis de la cláusula WHERE de SQL. Si se
especifica el parámetro max, la lista producida incluye solo la cantidad
de instancias especificada. Por ejemplo, la ruta relativa para obtener
los 10 primeros clientes con un límite de crédito mayor que 5000 sería
**/**services**/**facade**/cliente?criteria=limite_credito\>5000&max=10**.

El parámetro **criteria** debe cumplir con las siguientes restricciones:

- Su longitud debe ser menor o igual al valor establecido para la
  propiedad del sistema **sql.parser.max.criteria.length** en el archivo
  de configuración del servidor de aplicaciones, cuyo valor por omisión
  es de 1000 caracteres. Este valor se puede definir para un proyecto
  específico, para una suite de proyectos o para todos los proyectos en
  el servidor de aplicaciones, estableciendo la correspondiente
  propiedad del sistema:

  - ***alias*.sql.parser.max.criteria.length**, donde *alias*
    corresponde al alias del proyecto.

  - ***suite*.sql.parser.max.criteria.length**, donde *suite*
    corresponde al código de la suite a la que pertenece el proyecto.

  - **sql.parser.max.criteria.length** o
    **application.sql.parser.max.criteria.length** para todos los
    proyectos.

- Solo puede contener espacios y caracteres ANSI visibles, a excepción
  del punto y coma.

- No puede contener las siguientes secuencias de caracteres: `--`, `/*`
  y `*/`

- No puede contener *subqueries*.

- No puede contener criterios con `CASE`. Más aún, solo puede contener
  *keywords* que sean comúnmente utilizados en cláusulas `WHERE`.

- Solo puede contener nombres de columnas de la tabla correspondiente a
  la entidad.

- No puede contener funciones de usuario. Más aún, solo puede contener
  funciones *built‑in* que sean comúnmente utilizadas en cláusulas
  `WHERE`.

Los servicios producen una lista de objetos de la correspondiente clase
de entidad, representados mediante XML o JSON. La lista se transmite
como entidad en los cuerpos de las respuestas HTTP (HTTP response entity
bodies).

En el ejemplo anterior, el servicio produce una lista de objetos de la
clase **Cliente** `(List<Cliente>)`.

El paquete ***root*.ejb.persistence.entity**, donde ***root***
corresponde al paquete raíz del proyecto generado, contiene la
definición de todas las clases de entidad.

#### Servicios para agregar una instancia de una clase de entidad

Los servicios para agregar una instancia de una clase de entidad
persistente responden a solicitudes HTTP POST. Estos servicios no se
generan para entidades abstractas.

La ruta relativa de estos servicios es
**/**services**/**facade**/*entidad*/*clave***.

Por ejemplo, la ruta relativa para agregar el cliente cuya clave
primaria es 123456789 sería
**/**services**/**facade**/*cliente/123456789***.

Los servicios consumen un objeto de la correspondiente clase de entidad,
representado mediante XML o JSON. Este objeto se transmite como entidad
en los cuerpos de las solicitudes HTTP (HTTP request entity bodies).

En el ejemplo anterior, el servicio consume un objeto de la clase
**Cliente**.

El paquete ***root*.ejb.persistence.entity**, donde ***root***
corresponde al paquete raíz del proyecto generado, contiene la
definición de todas las clases de entidad.

#### Servicios para agregar una lista de instancias de una clase de entidad

Los servicios para agregar una lista de instancias de una clase de
entidad persistente responden a solicitudes HTTP POST. Estos servicios
no se generan para entidades abstractas.

La ruta relativa de estos servicios es
**/**services**/**facade**/*entidad***.

Por ejemplo, la ruta relativa para agregar clientes sería
**/**services**/**facade**/cliente**.

Los servicios consumen una lista de objetos de la correspondiente clase
de entidad, representados mediante XML o JSON. La lista se transmite
como entidad en los cuerpos de las solicitudes HTTP (HTTP request entity
bodies).

En el ejemplo anterior, el servicio consume una lista de objetos de la
clase **Cliente** `(List<Cliente>)`.

El paquete ***root*.ejb.persistence.entity**, donde ***root***
corresponde al paquete raíz del proyecto generado, contiene la
definición de todas las clases de entidad.

#### Servicios para actualizar una instancia de una clase de entidad

Los servicios para actualizar una instancia de una clase de entidad
persistente responden a solicitudes HTTP PUT. Estos servicios no se
generan para entidades abstractas.

La ruta relativa de estos servicios es
**/**services**/**facade**/*entidad*/*clave***.

Por ejemplo, la ruta relativa para actualizar el cliente cuya clave
primaria es 123456789 sería
**/**services**/**facade**/*cliente/123456789***.

Los servicios consumen y producen un objeto de la correspondiente clase
de entidad, representado mediante XML o JSON. Estos objetos se
transmiten como entidades en los cuerpos de las solicitudes y las
respuestas HTTP (HTTP request and response entity bodies). El objeto
producido (actualizado) puede ser o no ser igual al objeto consumido, ya
que algunos campos del objeto podrían ser haber sido modificados por
disparadores (triggers) de la base de datos.

En el ejemplo anterior, el servicio consume y produce un objeto de la
clase **Cliente**.

El paquete ***root*.ejb.persistence.entity**, donde ***root***
corresponde al paquete raíz del proyecto generado, contiene la
definición de todas las clases de entidad.

#### Servicios para actualizar una lista de instancias de una clase de entidad

Los servicios para actualizar una lista de instancias de una clase de
entidad persistente responden a solicitudes HTTP PUT. Estos servicios no
se generan para entidades abstractas.

La ruta relativa de estos servicios es
**/**services**/**facade**/*entidad***.

Por ejemplo, la ruta relativa para actualizar clientes sería
**/**services**/**facade**/cliente**.

Los servicios consumen y producen una lista de objetos de la
correspondiente clase de entidad, representados mediante XML o JSON. Las
listas se transmiten como entidades en los cuerpos de las solicitudes y
las respuestas HTTP (HTTP request and response entity bodies). Los
objetos en las listas producidas pueden ser o no ser iguales a los
objetos en las listas consumidas, ya que algunos campos de algunos
objetos podrían ser haber sido modificados por disparadores (triggers)
de la base de datos.

En el ejemplo anterior, el servicio consume y produce una lista de
objetos de la clase **Cliente** `(List<Cliente>)`.

El paquete ***root*.ejb.persistence.entity**, donde ***root***
corresponde al paquete raíz del proyecto generado, contiene la
definición de todas las clases de entidad.

#### Servicios para eliminar una instancia de una clase de entidad

Los servicios para eliminar una instancia de una clase de entidad
persistente responden a solicitudes HTTP DELETE.

La ruta relativa de estos servicios es
**/**services**/**facade**/*entidad*/*clave***

Por ejemplo, la ruta relativa para eliminar el cliente cuya clave
primaria es 123456789 sería
**/**services**/**facade**/*cliente/123456789***.

#### Servicios para eliminar una lista de instancias de una clase de entidad

Los servicios para eliminar una instancia de una clase de entidad
persistente responden a solicitudes HTTP DELETE.

La ruta relativa de estos servicios es
**/services/facade/entidad?id=*clave&id=clave*…**

Por ejemplo, la ruta relativa para eliminar tres clientes, cuyas claves
primarias son 123, 456 y 789, respectivamente, sería
**/**services**/**facade**/cliente?id=*123*&id=*456*&id=*789***.

### Respuesta de error

Cuando se produce un error que impide la normal ejecución de un
servicio, la respuesta incluye, además del código de estado HTTP,
información complementaria en formato JSON que facilita la
identificación del error por parte del cliente. La respuesta contiene
las siguientes propiedades:

- **statusCode**: código de estado HTTP; por ejemplo, 401.

- **statusReason**: frase descriptiva del estado HTTP; por ejemplo,
  "Unauthorized”.

- **errorNumber**: código de error de la aplicación; por ejemplo, "035".

- **errorPhrase**: texto breve asociado al código de error; por ejemplo,
  "Expired bearer token".

- **errorReason**: descripción del error, incluyendo información de
  excepción, si aplica.

- **errorNotice**: descripción del error, cuando no tiene el código de
  error de la aplicación.

Los campos propios de la aplicación también se incluyen como headers
HTTP, para que los clientes puedan acceder a ellos directamente sin
procesar el body. Los nombres de los headers comienzan con el
context-root del módulo API REST de la aplicación. Los headers
disponibles son:

- ***context-root*-error-number**, correspondiente a la propiedad
  **errorNumber**.

- ***context-root*-error-phrase**, correspondiente a la propiedad
  **errorPhrase**.

- ***context-root*-error-reason**, correspondiente a la propiedad
  **errorReason**.

- ***context-root*-error-notice**, correspondiente a la propiedad
  **errorNotice**.

### Códigos de estado HTTP

Los servicios generados utilizan códigos de estado HTTP para comunicar
el resultado de la solicitud al cliente. Estos códigos de estado se
dividen en diferentes categorías para indicar la naturaleza de la
respuesta. A continuación, se muestra un resumen de algunos códigos de
estado HTTP comunes que utilizan en los servicios:

#### *Respuestas informativas*

- **100 Continue**: El servidor ha recibido la parte inicial de la
  solicitud y espera que el cliente continúe con la solicitud.

#### *Respuestas exitosas*

- **200 OK**: La solicitud se ha realizado correctamente.

- **201 Created**: La solicitud se ha cumplido y ha dado lugar a la
  creación de un nuevo recurso.

- **202 Accepted**: La solicitud ha sido aceptada para su procesamiento,
  pero el procesamiento no se ha completado.

- **204 No Content**: El servidor procesó correctamente la solicitud,
  pero no devuelve ningún contenido.

#### *Respuestas de redireccionamiento*

- **301 Moved Permanently**: el recurso solicitado se ha movido
  permanentemente a una nueva ubicación.

- **302 Found (Moved Temporarily)**: El recurso solicitado reside
  temporalmente en una URL diferente.

- **304 Not Modified**: la versión en caché del cliente del recurso
  solicitado sigue siendo válida y el servidor no necesita enviar una
  nueva versión.

#### *Respuestas de error del cliente*

- **400 Bad Request**: el servidor no puede procesar la solicitud debido
  a un error del cliente, como sintaxis mal formada o parámetros no
  válidos.

- **401 Unauthorized**: La solicitud requiere autenticación de usuario.

- **403 Forbidden**: El servidor entendió la solicitud, pero se niega a
  autorizarla.

- **404 Not Found**: No se pudo encontrar el recurso solicitado en el
  servidor.

- **405 Method Not Allowed**: el método HTTP utilizado en la solicitud
  no es compatible con el recurso solicitado.

#### *Respuestas de error del servidor*

- **500 Internal Server Error**: El servidor encontró una condición
  inesperada que le impidió cumplir con la solicitud.

- **501 Not Implemented**: El servidor no admite la funcionalidad
  necesaria para cumplir con la solicitud.

- **503 Service Unavailable**: el servidor no puede manejar la solicitud
  debido a una sobrecarga temporal o mantenimiento.

### Códigos de error de la aplicación

Los códigos de estado HTTP no contemplan errores arrojados por la
aplicación. Cuando esto sucede, es decir, cuando la respuesta del
servicio no es HTTP 200 OK, la respuesta incluye el código de error de
la aplicación. A continuación, se muestra una lista de los códigos de
los errores más comunes que se producen en los servicios:

- **000 · Missing credentials**: faltan las credenciales necesarias para
  poder establecer la conexión y utilizar el servicio.

- **001 · Missing Username**: las credenciales no incluyen el código del
  usuario.

- **002 · Missing Password**: las credenciales no incluyen la contraseña
  del usuario.

- **010 · Missing Principal**: no se pudo obtener el objeto `Principal`
  correspondiente al usuario del servicio.

- **011 · Missing Principal Name**: el objeto `Principal`
  correspondiente al usuario del servicio no tiene código del usuario.

- **012 · Different Principal Name**: el objeto `Principal`
  correspondiente al usuario del servicio tiene un código del usuario
  diferente al de las credenciales.

- **020 · Missing Current User**: no se pudo obtener el objeto
  `UsuarioActual` correspondiente al usuario del servicio.

- **021 · Missing Current User Name**: el objeto `UsuarioActual`
  correspondiente al usuario del servicio no tiene código del usuario.

- **022 · Different Current User Name**: el objeto `UsuarioActual`
  correspondiente al usuario del servicio tiene un código del usuario
  diferente al de las credenciales.

- **023 · Inactive User**: el usuario del servicio no está activo.

- **030 · Missing Message User**: el objeto `Message` consumido por el
  servicio no tiene el objeto `Usuario` correspondiente al usuario del
  servicio.

- **031 · Missing Message User Name**: el objeto `Usuario` del objeto
  `Message` consumido por el servicio no tiene código del usuario.

- **032 · Different Message User Name**: el objeto `Usuario` del objeto
  `Message` consumido por el servicio tiene un código del usuario
  diferente al de las credenciales.

- **033 · Invalid credentials**: las credenciales del usuario no son
  válidas.

- **034 · Invalid bearer token**: el token JWT suministrado por el
  usuario no es válido.

- **035 · Expired bearer token**: el token JWT suministrado por el
  usuario ya no es válido.

- **036 · Dormant bearer token**: el token JWT suministrado por el
  usuario aún no es válido.

- **040 · Missing Function**: el objeto `Message` consumido por el
  servicio no tiene el ID de la función que debe ejecutar el servicio.

- **041 · Missing Function Code**: el objeto `Message` consumido por el
  servicio no tiene el código de la función que debe ejecutar el
  servicio.

- **042 · Unauthorized Function**: el usuario no está autorizado para
  ejecutar su función.

- **043 · Illegal Argument Exception**: uno o más argumentos del objeto
  `Message` consumido por el servicio son nulos o inválidos.

- **050 · Missing Resource**: no se pudo obtener el recurso solicitado.

- **051 · Missing Resource Code**: no se pudo obtener el código del
  recurso solicitado.

- **052 · Unauthorized Resource**: el usuario del servicio no está
  autorizado para ejecutar su función sobre el recurso solicitado.

- **060 · Abnormal Termination due to runtime errors**: terminación
  anormal debido a errores de tiempo de ejecución.

- **061 · Abnormal Termination due to resource state**: el estado actual
  del recurso solicitado no permite ejecutar la función del servicio.

- **062 · Abnormal Termination due to business rules**: las reglas de
  negocio del recurso solicitado no permiten ejecutar la función del
  servicio.

- **091 · Unsupported authentication scheme**: el esquema de
  autenticación de la solicitud no está permitido.

- **092 · Unsupported Identity Provider**: el servicio externo que
  verifica la identidad del usuario y emite el token de la solicitud no
  está permitido.

- **093 · Token generation error**: error al generar el token JWT.

- **094 · Token refresh is disabled**: el servicio de regeneración de
  tokens no está habilitado.

### Autenticación

Los clientes de los servicios Web de las aplicaciones generadas con
**jee2** deben utilizar alguno de los servicios de autenticación para
obtener un token JWT que les permita ejecutar los demás servicios.

Los servicios de autenticación disponibles dependen del mecanismo de
autenticación del módulo Web API del proyecto y del mecanismo que ese
módulo utiliza para generar tokens JWT. Esos mecanismos se definen con
los métodos [setWebApiAuthMethod](meta-programacion-proyectos#método-setwebapiauthmethod) y
[setWebApiTokenAuthMethod](meta-programacion-proyectos#método-getwebapitokenauthmethod),
respectivamente. El servicio de Autenticación Básica está disponible
cuando ambos mecanismos son BASIC. El servicio de Autenticación con
Google está disponible cuando el mecanismo de autenticación es BASIC o
NONE, y el mecanismo para generar tokens JWT es GOOGLE.

El servicio de Autenticación Básica responde a solicitudes HTTP POST. Su
ruta relativa es **/services/auth/login**. Para ejecutarlo se debe
suministrar el código y la contraseña de un usuario registrado en la
aplicación en el encabezado de autorización **Basic** de la solicitud.
Por ejemplo:

``` java
Authorization: Basic YWRtaW46cGFzc3dvcmQ=
```

El servicio de Autenticación con Google también responde a solicitudes
HTTP POST. Su ruta relativa es **/services/auth/google**. Para
ejecutarlo se debe enviar el token obtenido utilizando el API de [Google
Sign-In](https://developers.google.com/identity/sign-in/web/sign-in?hl=es-419)
en el cuerpo de la solicitud. Por ejemplo:

``` java
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
}
```

#### *Respuesta de los servicios de autenticación*

Los servicios de autenticación validan las credenciales recibidas y
generan un token de acceso JWT (JSON Web Token) que representa al
usuario autenticado. Este token es *autoverificable*, por lo que el
servidor no necesita mantener una sesión en memoria; el cliente debe
enviarlo en cada solicitud posterior.

La respuesta de los servicios de autenticación contiene la siguiente
información:

- **id**: propiedad **id** del usuario autenticado; es un es un número
  entero de 64 bits (long).

- **name**: propiedad **nombreUsuario** del usuario autenticado.

- **email**: propiedad **correoElectronico** del usuario autenticado.

- **googleAccount**: propiedad **correoCuentaGoogle** del usuario
  autenticado (solo si el usuario tiene una cuenta de correo Google
  asociada).

- **expiration**: fecha y hora de expiración de la vigencia del token de
  acceso, expresada en segundos transcurridos desde el 1 de enero de
  1970 a las 00:00:00 UTC; por ejemplo, 1769054400 sería el 30 de enero
  de 2026 a las 12:00:00 UTC.

- **timeToLive**: plazo de vigencia del token de acceso, expresado en
  minutos.

- **token**: token de acceso a los demás servicios.

Por ejemplo:

``` java
{
    "email": "jorge.campins@proyecto-adalid.org",
    "expiration": 1769054400,
    "googleAccount": " jorge.campins@yahoo.com",
    "id": 176229389535105200,
    "name": "Jorge Campins",
    "timeToLive": 15,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
}
```

Para ejecutar los demás servicios, el cliente debe enviar el token de
acceso en el encabezado de autorización **Bearer** de la solicitud. Por
ejemplo:

``` java
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

Si el servicio de Regeneración de Tokens está habilitado, la respuesta
de los servicios de autenticación también incluye:

- **refreshActivation**: fecha y hora de activación de la vigencia del
  token de regeneración, expresada en segundos transcurridos desde el 1
  de enero de 1970 a las 00:00:00 UTC.

- **refreshExpiration**: fecha y hora de expiración de la vigencia del
  token de regeneración, expresada en segundos transcurridos desde el 1
  de enero de 1970 a las 00:00:00 UTC.

- **refreshTimeOnHold**: periodo de espera para la activación del token
  de regeneración, expresado en minutos.

- **refreshTimeToLive**: duración del token de regeneración, expresada
  en minutos.

- **refreshToken**: token de regeneración; este token solo es utilizado
  para ejecutar el servicio de regeneración y obtener otra pareja de
  tokens (de acceso y regeneración).

#### *Vigencia de los Tokens*

La vigencia de los tokens la determina el valor de varias propiedades de
sistema del servidor de aplicaciones, como se explica en la sección
[Configuración del Servidor de
Aplicaciones](#configuración-del-servidor-de-aplicaciones-1).

Cada token tiene una duración (TTL) predeterminada. Las solicitudes que
utilizan tokens vencidos son rechazadas y por respuesta reciben el error
HTTP **401/035 · Expired bearer token**.

La duración de los token de acceso (ATTL) la determina la propiedad
**jwt.ttl**. <u>Este valor se expresa en minutos</u>. Su valor debe ser
un número entero entre 5 y 120. Su valor por omisión es 15.

La duración de los token de regeneración (RTTL) la determina el valor de
la propiedad **refresh.jwt.ttl**. <u>Este valor se expresa en
minutos</u>. Para habilitar el servicio de Regeneración de Tokens, su
valor debe ser un número entero entre el doble de ATTL y 480. Su valor
por omisión es el cuádruple de ATTL. Para inhabilitar el servicio se
debe especificar 0.

El periodo de espera para la activación de los token de regeneración
(RTOH) lo determina el valor de la propiedad **refresh.jwt.toh**.
<u>Este valor se expresa en minutos</u>. Su valor debe ser un número
entero entre 1 y ATTL; si es mayor que ATTL se utilizará su valor por
omisión. Su valor por omisión es ATTL menos 1. Las solicitudes que
utilizan tokens de regeneración durante su periodo de espera son
rechazadas y por respuesta reciben el error HTTP **401/036 · Dormant
bearer token**.

El margen de tolerancia del desfase de reloj para la validación de la
duración y del periodo de espera de los tokens lo determina la propiedad
**jwt.clock.skew**. <u>Este valor se expresa en segundos</u>. Su valor
debe ser un número entero entre 5 y 60. Su valor por omisión es 30.

La siguiente tabla muestra algunos modelos frecuentemente utilizados
para la configuración de la vigencia de los tokens.

| **Modelo** | **ATTL** | **RTOH** | **RTTL** | **Ventajas** |
|:---|:---|:---|:---|:---|
| Estricto | 5 min | 4 min | 10 min | Máxima seguridad; ventana de exposición mínima; ideal cuando se requiere control estricto de sesiones. |
| Intermedio | 15 min | 14 min | 60 min | Seguridad balanceada: sesiones activas cortas. |
| Flexible | 60 min | 59 min | 240 min | Mayor comodidad para usuarios; permite sesiones más largas y experiencia más fluida. |

#### Regeneración *de Tokens*

El servicio de Regeneración de Tokens responde a solicitudes HTTP POST.
Su ruta relativa es **/services/auth/refresh**. Para ejecutarlo se debe
enviar el token de regeneración en el encabezado de autorización
**Bearer** de la solicitud. Por ejemplo:

``` java
Authorization: Bearer ikqVDUciOiJIUzI1NiIsInR5cCI6IkpXr4I...
```

Después de transcurrido el periodo de espera para la activación, el
cliente puede regenerar tokens de forma proactiva antes de que el token
de acceso expire, a fin de evitar interrupciones durante operaciones
largas o procesos de sincronización de datos. Cada token de regeneración
puede ser utilizado una sola vez.

Si el servicio de Regeneración de Tokens no está habilitado, cuando el
token de acceso ha expirado, el cliente debe volver a ejecutar el
servicio de autenticación para obtener uno nuevo.

#### *Recomendaciones*

- En el servidor de aplicaciones:

  - Utilice HTTPS para proteger el encabezado de autorización.

  - Habilite el servicio de Regeneración de Tokens, utilizando un valor
    bajo para la duración de los tokens de acceso y uno alto para los de
    regeneración; por ejemplo, 15 y 60 minutos, respectivamente.

- En el cliente:

  - Conserve el token de acceso solo en memoria, y el token de
    regeneración solo en memoria o en un almacenamiento seguro,
    dependiendo de su duración.

  - Minimice el uso del servicio de Autenticación Básica. Utilice el
    token de acceso hasta que expire y luego obtenga otra pareja de
    tokens usando el servicio de Regeneración de Tokens. De esta manera,
    solo en caso de inactividad prolongada será necesario volver a
    autenticar para obtener una nueva pareja de tokens.

### Configuración del Servidor de Aplicaciones

Opcionalmente, se pueden definir las siguientes propiedades del sistema
en el archivo de configuración del servidor de aplicaciones:

- **error.response.body.format**: formato del cuerpo de las respuestas
  de error; éste puede ser HTML o JSON. Su valor por omisión es JSON.

- **jwt.ttl**: duración de los token de acceso, expresado en minutos.
  Debe ser un número entero entre 5 y 120. Su valor por omisión es 15.

- **refresh.jwt.ttl**: duración de los token de recuperación, expresado
  en minutos. Debe ser un número entero entre el doble de **jwt.ttl**
  y 480. Su valor por omisión es el cuádruple de **jwt.ttl**.

- **refresh.jwt.toh**: periodo de espera para la activación de los token
  de regeneración, expresado en minutos. Debe ser un número entero entre
  1 y **jwt.ttl**. Su valor por omisión es **jwt.ttl** menos 1.

- **jwt.clock.skew**: margen de tolerancia de reloj, expresado en
  segundos. Debe ser un número entero entre 5 y 60. Su valor por omisión
  es 30.

Estas propiedades se pueden definir para un proyecto específico o para
una suite de proyectos, utilizando el prefijo ***alias*** o ***suite***,
respectivamente; también para todos los proyectos en servidor de
aplicaciones, omitiendo el prefijo o utilizando el prefijo
**application**. Por ejemplo:

- ***alias*.error.response.body.format**, donde *alias* corresponde al
  alias del proyecto.

- ***suite*.error.response.body.format**, donde *suite* corresponde al
  código de la suite a la que pertenece el proyecto.

- **error.response.body.format** o
  **application.error.response.body.format**, para todos los proyectos.

### Uso de Jackson 2.x como proveedor de JSON en GlassFish 5.x

Si utiliza GlassFish 5.x y desea que los servicios Web utilicen Jackson
2.x como proveedor de JSON, se deben seguir los siguientes pasos:

- Agregar el módulo `jersey-media-json-jackson` al archivo pom.xml del
  módulo web‑api de la aplicación generada, ejecutando el método
  [addProjectDependency](meta-programacion-proyectos#método-addprojectdependency) del proyecto
  Maestro:

``` java
addProjectDependency(
    ProjectDependency.of(
        "org.glassfish.jersey.media",
        "jersey-media-json-jackson",
        "2.9.1"
    ),
    ProjectModuleType.WEB_API
);
```

> GlassFish 5.1 se distribuye con la versión 2.9 de Jackson. Si utiliza
> esa versión de GlassFish, se recomienda agregar la versión 2.9.1 de
> `jersey-media-json-jackson`.

- Agregar una clase que implemente la interfaz
  `ApplicationComponentCollections`. La clase debe estar decorada con
  las anotaciones `@Named` y `@ApplicationScoped`. La anotación `@Named`
  debe especificar el nombre de la interfaz, con la primera letra en
  minúscula, es decir, `applicationComponentCollections`. En el método
  `getClasses`, se debe retornar un `Set` que incluya la clase
  `JacksonFeature`, tal como se muestra en el siguiente ejemplo:

``` java
@Named(value = "applicationComponentCollections")
@ApplicationScoped
public class ACCBean implements ApplicationComponentCollections {
    @Override
    public Set<Class<?>> getClasses() {
        Set<Class<?>> resources = new java.util.HashSet<>();
        resources.add(
            org.glassfish.jersey.jackson.JacksonFeature.class
        );
        return resources;
    }
}
```

Si utiliza el API de Cliente JAX-RS para construir los clientes,
asegúrese de éstos también registren la clase `JacksonFeature`; por
ejemplo:

``` java
Client cliente = ClientBuilder.newClient()
    .register(org.glassfish.jersey.jackson.JacksonFeature.class);
```

# Apéndice 7: Gestor Contextual de Certificados de Cliente

El Gestor Contextual de Certificados de Cliente es un componente que
centraliza el acceso y la gestión de los certificados digitales
presentados durante una conexión SSL/TLS dentro del contexto de
ejecución de la aplicación (por ejemplo, una petición HTTP). Su función
es obtener, exponer y registrar información relevante de dichos
certificados, como la presencia, los requisitos de uso, el sujeto, el
emisor, un identificador único, etc., facilitando así la integración con
los procesos de autenticación, autorización y auditoría propios de la
aplicación. El gestor sirve como complemento de los validadores
criptográficos y las librerías de seguridad de bajo nivel utilizadas por
los clientes de los módulos Web de la aplicación para establecer la
conexión con el servidor de aplicaciones, tales como el navegador web o
aplicaciones que consumen servicios el API REST.

La plataforma **jee2** genera un gestor por defecto para cada uno de los
módulos Web de la aplicación, es decir, para los módulos web del GUI y
del API REST (si lo incluye). Para definir un gestor personalizado, se
debe agregar una clase que implemente la interfaz
`ClientCertificatesBean`. La clase agregada debe estar decorada con las
anotaciones `@Named` y `@ApplicationScoped`. La anotación `@Named` debe
especificar el nombre de la interfaz, con la primera letra en minúscula,
es decir, `clientCertificatesBean`. La forma más rápida y sencilla de
hacerlo es extendiendo la clase abstracta
AbstractClientCertificatesBean, como se muestra en el siguiente ejemplo.

@ApplicationScoped

@Named(value = "`clientCertificatesBean`")

public class GestorCertificados extends AbstractClientCertificatesBean {

@Override

@PostConstruct

public void postConstruct() {

super.postConstruct();

}

@Override

@PreDestroy

public void preDestroy() {

super.preDestroy();

}

@Override

public boolean isCertificateValid(Usuario user,

X509Certificate certificate) {

return user != null && certificate != null

&& user.getCodigoUsuario()

.equals(getCertificateSubjectRDN("CN", certificate));

}

}

## Interfaz ClientCertificatesBean

Los métodos de la interfaz `ClientCertificatesBean` se describen a
continuación.

X509Certificate\[\] getCertificates()

Si se presentó un certificado digital al establecer la conexión,
devuelve un arreglo que contiene el certificado del usuario en la
primera posición, seguido de los certificados de la cadena de
certificación hasta llegar al certificado raíz; de lo contrario,
devuelve `null`.

X509Certificate getCertificate()

Si se presentó un certificado digital al establecer la conexión,
devuelve el certificado del usuario (el primer certificado del arreglo);
de lo contrario, devuelve `null`.

String getCertificateUUID()

Si se presentó un certificado digital al establecer la conexión,
devuelve un identificador único del certificado del usuario (el primer
certificado del arreglo), compuesto por su número de serie y el nombre
canónico del emisor; de lo contrario, devuelve `null`.

String getCertificateUUID(X509Certificate certificate)

Devuelve un identificador único del certificado que recibe como
parámetro, compuesto por su número de serie y el nombre canónico del
emisor; devuelve `null` si el certificado es `null`.

Map\<RDN, String\> getCertificateSubjectDN()

Si se presentó un certificado digital al establecer la conexión,
devuelve un mapa de componentes del DN (Distinguished Name) del sujeto
del certificado del usuario (el primer certificado del arreglo); de lo
contrario, devuelve `null`.

Map\<RDN, String\> getCertificateSubjectDN(X509Certificate certificate)

Devuelve un mapa de componentes del DN (Distinguished Name) del sujeto
del certificado que recibe como parámetro; devuelve `null` si el
certificado es `null`.

Map\<RDN, String\> getCertificateIssuerDN()

Si se presentó un certificado digital al establecer la conexión,
devuelve un mapa de componentes del DN (Distinguished Name) del emisor
del certificado del usuario (el primer certificado del arreglo); de lo
contrario, devuelve `null`.

Map\<RDN, String\> getCertificateIssuerDN(X509Certificate certificate)

Devuelve un mapa de componentes del DN (Distinguished Name) del emisor
del certificado que recibe como parámetro; devuelve `null` si el
certificado es `null`.

String
getCertificateSubjectRDN([RDN](#sincronización-de-permisos-de-usuario)
rdn)

String getCertificateSubjectRDN(String type)

Si se presentó un certificado digital al establecer la conexión,
devuelve un componente del DN (Distinguished Name) del sujeto del
certificado del usuario (el primer certificado del arreglo), según el
tipo de RDN solicitado (CN, OU, O, etc.); devuelve `null` si no se
presentó un certificado o si el DN no tiene el componente solicitado.

String
getCertificateSubjectRDN([RDN](#sincronización-de-permisos-de-usuario)
rdn, X509Certificate certificate)

String getCertificateSubjectRDN(String type, X509Certificate
certificate)

Devuelve un componente del DN (Distinguished Name) del sujeto del
certificado que recibe como parámetro, según el tipo de RDN solicitado
(CN, OU, O, etc.); devuelve `null` si el certificado es `null` o si el
DN no tiene el componente solicitado.

String
getCertificateIssuerRDN([RDN](#sincronización-de-permisos-de-usuario)
rdn)

String getCertificateIssuerRDN(String type)

Si se presentó un certificado digital al establecer la conexión,
devuelve un componente del DN (Distinguished Name) del emisor del
certificado del usuario (el primer certificado del arreglo), según el
tipo de RDN solicitado (CN, OU, O, etc.); devuelve `null` si no se
presentó ningún certificado o si el DN no tiene el componente
solicitado.

String
getCertificateIssuerRDN([RDN](#sincronización-de-permisos-de-usuario)
rdn, X509Certificate certificate)

String getCertificateIssuerRDN(String type, X509Certificate certificate)

Devuelve un componente del DN (Distinguished Name) del emisor del
certificado que recibe como parámetro, según el tipo de RDN solicitado
(CN, OU, O, etc.); devuelve `null` si el certificado es `null` o si el
DN no tiene el componente solicitado.

String\[\] splitRdn(String string)

Algunos RDN pueden aparecer más de una vez en el DN de un certificado.
Los casos más comunes son `ORGANIZATIONAL_UNIT` (`OU`) y
`DOMAIN_COMPONENT` (`DC`).

Cuando un RDN se repite, el `String` que devuelven los métodos
previamente descritos, contiene todos los valores encontrados. Este
método sirve para separar ese `String` y obtener un arreglo de los
valores en el mismo orden en que aparecen en el DN del certificado. Este
método devuelve `null`, si el `String` que recibe como parámetro está
vacío o solo contiene caracteres definidos como espacio en blanco en
Unicode.

boolean isMultiValuedRdn(String string)

Devuelve `true` si el `String` que recibe como parámetro representa
múltiples valores de un RDN; devuelve `false` si representa un único
valor, es `null`, está vacío o solo contiene caracteres definidos como
espacio en blanco en Unicode.

boolean isSingleValuedRdn(String string)

Devuelve `true` si el `String` que recibe como parámetro representa un
único valor de un RDN; devuelve `false` si representa múltiples valores,
es `null`, está vacío o solo contiene caracteres definidos como espacio
en blanco en Unicode.

boolean isCertificatePresent()

Devuelve `true` si se presentó un certificado digital al establecer la
conexión; de lo contrario, devuelve `false`.

boolean isCertificateRequested()

Devuelve `true` si el servidor solicita (pero no exige) un certificado
digital en el protocolo SSL/TLS; de lo contrario, devuelve `false`. La
respuesta del método debe reflejar la configuración del servidor de
aplicaciones, de modo que la aplicación se comporte de manera coherente
con la política de autenticación del servidor.

Si la variable de entorno
***ALIAS***\_REQUEST_CLIENT_CERTIFICATE_ENABLED está definida, donde
***ALIAS*** corresponde al alias del proyecto generado en mayúsculas, la
implementación por omisión devuelve el valor lógico (boolean)
correspondiente al valor de esa variable; de lo contrario, si la
propiedad de sistema ***alias***.`request.client.certificate.enabled`
está definida, donde ***alias*** corresponde al alias del proyecto
generado en minúsculas, devuelve el valor lógico (boolean)
correspondiente al valor de esa propiedad; si ni la variable de entorno
ni la propiedad de sistema están definidas, devuelve el valor
establecido con el método
[setRequestClientCertificateEnabled](meta-programacion-proyectos#método-setrequestclientcertificateenabled),
cuyo valor predeterminado es `false`.

boolean isCertificateRequired()

Devuelve `true` si el servidor exige un certificado digital en el
protocolo SSL/TLS y rechaza la conexión si no se presenta un certificado
válido; de lo contrario, devuelve `false`. La respuesta del método debe
reflejar la configuración del servidor de aplicaciones, de modo que la
aplicación se comporte de manera coherente con la política de
autenticación del servidor.

Si la variable de entorno
***ALIAS***\_REQUIRE_CLIENT_CERTIFICATE_ENABLED está definida, donde
***ALIAS*** corresponde al alias del proyecto generado en mayúsculas, la
implementación por omisión devuelve el valor lógico (boolean)
correspondiente al valor de esa variable; de lo contrario, si la
propiedad de sistema ***alias***.`require.client.certificate.enabled`
está definida, donde ***alias*** corresponde al alias del proyecto
generado en minúsculas, devuelve el valor lógico (boolean)
correspondiente al valor de esa propiedad; si ni la variable de entorno
ni la propiedad de sistema están definidas, devuelve el valor
establecido con el método
[setRequireClientCertificateEnabled](meta-programacion-proyectos#método-setrequireclientcertificateenabled),
cuyo valor predeterminado es `false`.

boolean isCertificateRequestedOrRequired()

Devuelve `true` si el servidor solicita o exige un certificado digital
en el protocolo SSL/TLS; de lo contrario, devuelve `false`; la
implementación por omisión devuelve la disyunción lógica de los dos
métodos anteriores.

boolean isCertificateSubFor2FA()

Devuelve `true` si la aplicación puede omitir la segunda fase de
autenticación (2FA) cuando se presenta un certificado válido; de lo
contrario, devuelve `false`.

Si la variable de entorno
***ALIAS***\_VALID_CLIENT_CERTIFICATE_SUB_FOR_2FA_ENABLED está definida,
donde ***ALIAS*** corresponde al alias del proyecto generado en
mayúsculas, la implementación por omisión devuelve el valor lógico
(boolean) correspondiente al valor de esa variable; de lo contrario, si
***alias***.`valid.client.certificate.sub.for.2fa.enabled` es una
propiedad de sistema definida, donde ***alias*** corresponde al alias
del proyecto generado en minúsculas, devuelve el valor lógico (boolean)
correspondiente al valor de esa propiedad; si ni la variable de entorno
ni la propiedad de sistema están definidas, la implementación por
omisión devuelve el valor establecido con el método
[setValidClientCertificateSubFor2FAEnabled](meta-programacion-proyectos#método-setvalidclientcertificatesubfor2faenabled),
cuyo valor predeterminado es `false`.

boolean isCertificateValid()

Si se presentó un certificado digital al establecer la conexión,
devuelve `true` si el certificado del usuario (el primer certificado del
arreglo) es válido para la aplicación; de lo contrario, devuelve
`false`; la implementación por omisión devuelve `true` si se presentó un
certificado; de lo contrario, devuelve `false`.

boolean isCertificateValid(X509Certificate certificate)

Devuelve `true` si el certificado que recibe como parámetro es válido
para la aplicación; de lo contrario, devuelve `false`; la implementación
por omisión devuelve `true` si el parámetro `certificate` no es `null`.

boolean isCertificateValid(Usuario user)

Si se presentó un certificado digital al establecer la conexión,
devuelve `true` si el certificado del usuario (el primer certificado del
arreglo) es válido para la aplicación; de lo contrario, devuelve
`false`; la implementación por omisión devuelve `true` si se presentó un
certificado y si el parámetro `user`, la instancia de la entidad
correspondiente al usuario que presenta el certificado, no es `null`; de
lo contrario, devuelve `false`.

boolean isCertificateValid(X509Certificate certificate, Usuario user)

Devuelve `true` si el certificado que recibe como parámetro es válido
para la aplicación; de lo contrario, devuelve `false`; la implementación
por omisión devuelve `true` si ninguno de los parámetros es `null`; de
lo contrario, devuelve `false`.

void logCertificates()

Escribe en el log del servidor de aplicaciones la siguiente información
del certificado digital presentado al establecer la conexión: nombres
canónicos y RDNs (Relative Distinguished Names) del sujeto y del emisor,
y el identificador único del certificado del cliente, basado en su
número de serie y el nombre canónico del emisor.

## Elementos de la enumeración RDN

La siguiente tabla muestra los elementos de la enumeración `RDN` que
utilizan los métodos `getCertificateSubjectDN`,
`getCertificateIssuerDN`, `getCertificateSubjectRDN` y
`getCertificateIssuerRDN`, y el valor de las propiedades `type`,
`keyword` y `oid` de cada elemento.

| **elemento** | **type** | **keyword** | **oid** |
|----|----|----|----|
| COMMON_NAME | CN | CN | 2.5.4.3 |
| ORGANIZATIONAL_UNIT | OU | OU | 2.5.4.11 |
| ORGANIZATION | O | O | 2.5.4.10 |
| LOCALITY | L | L | 2.5.4.7 |
| STATE_OR_PROVINCE | ST | ST | 2.5.4.8 |
| COUNTRY | C | C | 2.5.4.6 |
| DOMAIN_COMPONENT | DC | DC | 0.9.2342.19200300.100.1.25 |
| STREET_ADDRESS | STREET | STREET | 2.5.4.9 |
| USER_ID | UID | UID | 0.9.2342.19200300.100.1.1 |
| EMAIL_ADDRESS | 1.2.840.113549.1.9.1 | EMAILADDRESS | 1.2.840.113549.1.9.1 |
| SERIAL_NUMBER | 2.5.4.5 | SERIALNUMBER | 2.5.4.5 |
| TITLE | 2.5.4.12 | T | 2.5.4.12 |
| GIVEN_NAME | 2.5.4.42 | GIVENNAME | 2.5.4.42 |
| SURNAME | 2.5.4.4 | SURNAME | 2.5.4.4 |
| POSTAL_CODE | 2.5.4.17 | OID.2.5.4.17 | 2.5.4.17 |
| DN_QUALIFIER | 2.5.4.46 | DNQ | 2.5.4.46 |

Para obtener un componente del DN (Distinguished Name) que no se
encuentra en la enumeración se pueden utilizar los métodos
`getCertificateSubjectRDN` y `getCertificateIssuerRDN` cuyo parámetro
`type` es `String` en lugar de `RDN`. El argumento para ese parámetro
debe ser el tipo de componente en formato canónico; en la mayoría de los
casos sería el `OID` del componente.

## Múltiples valores de un mismo RDN

Algunos RDN pueden aparecer más de una vez en el DN de un certificado.
Los casos más comunes son `ORGANIZATIONAL_UNIT` (`OU`) y
`DOMAIN_COMPONENT` (`DC`). Cuando un RDN aparece más de una vez en el
DN, el `String` que devuelven los métodos de la interfaz
`ClientCertificatesBean` que obtienen RDNs contiene todos los valores
encontrados. Los métodos `isMultiValuedRdn` y `isSingleValuedRdn` sirven
para determinar si un `String` representa múltiples valores o un único
valor de un RDN, respectivamente. El método `splitRdn` sirve para
separar un `String` que representa múltiples valores y obtener un
arreglo de los valores en el mismo orden en que aparecen en el DN del
certificado. Por ejemplo:

``` java
@Override
public boolean isCertificateValid(X509Certificate c, Usuario u) {
    if (c == null) return false;
    if (u == null) return true;
    String correo = u.getCorreoElectronico();
    if (correo == null) return false;
    String email = getCertificateSubjectRDN(RDN.EMAIL_ADDRESS, c);
    if (email == null) return false;
    if (isSingleValuedRdn(email)) return correo.equalsIgnoreCase(email);
    if (isMultiValuedRdn(email)) {
        for (String e : splitRdn(email)) {
            if (correo.equalsIgnoreCase(e)) return true;
        }
    }
    return false;
}
```

## Presentación de certificados

Los clientes de los módulos Web de la aplicación presentan certificados
digitales de la siguiente manera:

- **Módulo de la Interfaz de Usuario**: para presentar un certificado,
  el usuario debe acceder a la Interfaz de Usuario Web mediante un
  navegador, utilizando el protocolo HTTPS. El navegador envía un
  certificado digital al servidor si este lo solicita o lo requiere. La
  selección del certificado se realiza a través de un diálogo del
  navegador y/o del sistema operativo.

- **Módulo del API REST**: para presentar un certificado, los clientes
  que consumen los servicios del API REST, deben suministrar el
  certificado programáticamente como parte de la conexión TLS/SSL; por
  ejemplo, configurando la conexión HTTPS para incluir la clave privada
  y el certificado del cliente, ya sea desde un archivo de tipo
  PKCS12/PKCS#12, .PFX, o desde un objeto de seguridad en memoria.

En ambos casos, la lógica de validación del certificado en la aplicación
es la misma; únicamente difiere la forma en que el certificado se
entrega al servidor. Una vez que el Gestor Contextual de Certificados de
Cliente recibe un certificado, puede acceder a todos sus componentes:
sujeto, emisor, número de serie, etc.

## Configuración de WildFly para utilizar certificados

A continuación, se describen los pasos necesarios para configurar
WildFly con HTTPS y utilizar certificados digitales:

- Generar un certificado “auto firmado” para pruebas o adquirir un
  certificado emitido por una Autoridad Certificadora (AC). El
  certificado debe incluir la clave privada.

- Configurar TLS en el subsistema Elytron. Por ejemplo:

``` java
<tls>
    <key-stores>
        <key-store name="applicationKS">
            <credential-reference clear-text="secret"/>
            <implementation type="PKCS12"/>
            <file path="application.keystore"
                  relative-to="jboss.server.config.dir"/>
        </key-store>
        <key-store name="applicationTS">
            <credential-reference clear-text="secret"/>
            <implementation type="PKCS12"/>
            <file path="application.truststore"
                  relative-to="jboss.server.config.dir"/>
        </key-store>
    </key-stores>
    <key-managers>
        <key-manager name="applicationKM"
                     key-store="applicationKS">
            <credential-reference clear-text="secret"/>
        </key-manager>
    </key-managers>
    <trust-managers>
        <trust-manager name="applicationTM"
                       key-store="applicationTS"/>
    </trust-managers>
    <server-ssl-contexts>
        <server-ssl-context name="applicationSSC"
                            want-client-auth="true"
                            key-manager="applicationKM"
                            trust-manager="applicationTM"/>
    </server-ssl-contexts>
</tls>
```

> El atributo `want-client-auth="true"` en `server-ssl-context` hace que
> el servidor solicite, pero no exija, un certificado digital para la
> conexión. Para requerir un certificado, se debe usar
> `need-client-auth="true"`.

- Almacenar el certificado digital obtenido para el servidor en el
  `application.keystore` definido en `<tls>`. Por ejemplo, utilizando un
  certificado “auto firmado”:

``` java
keytool -genkeypair
-keyalg RSA -keysize 2048 -storetype PKCS12 -validity 7305
-alias localhost
-dname "CN=localhost, OU=Development, O=Adalid"
-keystore application.keystore
-keypass secret
-storepass secret
-noprompt
```

> El valor del CN del certificado debe coincidir con el nombre DNS que
> usarán los clientes para conectarse.

- Almacenar los certificados de Autoridades Certificadoras en los que el
  servidor pueda confiar en el `application.truststore` definido en
  `<tls>`. Por ejemplo:

``` java
keytool -importcert
-file GlobalSign.cer
-alias "GlobalSign Root CA"
-keystore application.truststore
-storepass secret
-noprompt
```

- Configurar el *listener* de HTTPS el subsistema Undertow. Por ejemplo:

``` java
<https-listener name="https"
                socket-binding="https"
                max-post-size="2147483647"
                ssl-context="applicationSSC"
                enable-http2="true"/>
```

# Apéndice 8: Generación de meta-java a partir de una base de datos

## Generación de Entidades

Para generar meta‑java de entidades a partir de las tablas de una base
de datos, ejecute la clase `root‑package.meta.util.SQLWriter` del
proyecto **meta**, donde `root‑package` corresponde al nombre del
paquete raíz especificado al crear el meta‑proyecto con el arquetipo.

`SQLWriter` es una helper class que utiliza la clase
`adalid.util.sql.SqlWriter`, la cual a su vez utiliza la plataforma
**meta‑java‑sql**.

El constructor de `adalid.util.sql.SqlWriter` requiere los siguientes
argumentos: manejador (`dbms`), servidor (`host`), puerto (`port`),
usuario (`user`), contraseña (`password`), base de datos (`database`) y
esquema (`schema`). Para ejecutar `SQLWriter`, utilice el IDE para
especificar los argumentos del programa o agregue una propiedad al
archivo **private.properties**. En el último caso, los argumentos deben
escribirse como una lista de valores separada por comas en el valor de
la propiedad; por ejemplo:

- Para conectarse a PostgreSQL y generar a partir del esquema `public`
  de la base de datos `zxcvbnm`:

  - ``` java
    root‑package.meta.util.SQLWriter.args=postgresql, localhost, 5432, postgres, postgres, zxcvbnm, public
    ```

- Para conectarse a Oracle XE 21c y generar a partir del esquema
  `zxcvbnm` de la base de datos `XEPDB1`:

  - ``` java
    root‑package.meta.util.SQLWriter.args=oracle, localhost, 1521, XYZ2AP112, oracle, XEPDB1, zxcvbnm
    ```

- Para conectarse a Oracle 26ai Free y generar a partir del esquema
  `zxcvbnm` de la base de datos `FREEPDB1`:

  - ``` java
    root‑package.meta.util.SQLWriter.args=oracle, localhost, 1521, XYZ2AP112, oracle, FREEPDB1, zxcvbnm
    ```

**ADVERTENCIA**: para conectarse a una base de datos se utiliza el
correspondiente driver JDBC. Revise las dependencias de Runtime en el
archivo **pom.xml** del proyecto **meta**; asegúrese de que el driver
sea compatible con la versión del manejador de base de datos al que se
va a conectar.

Alternativamente, si se utiliza más de un manejador de base de datos con
frecuencia, podría escribir una propiedad para cada manejador, de la
siguiente manera:

- Para conectarse a PostgreSQL y generar a partir del esquema `public`
  de la base de datos `zxcvbnm`:

  - ``` java
    adalid.util.sql.SqlWriter.postgresql.args=localhost, 5432, postgres, postgres, zxcvbnm, public
    ```

- Para conectarse a Oracle XE 21c y generar a partir del esquema
  `zxcvbnm` de la base de datos `XEPDB1`:

  - ``` java
    adalid.util.sql.SqlWriter.oracle.args=localhost, 1521, XYZ2AP112, oracle, XEPDB1, zxcvbnm
    ```

- Para conectarse a Oracle 26ai Free y generar a partir del esquema
  `zxcvbnm` de la base de datos `FREEPDB1`:

  - ``` java
    adalid.util.sql.SqlWriter.oracle.args=localhost, 1521, XYZ2AP112, oracle, FREEPDB1, zxcvbnm
    ```

En este caso, se le pedirá que elija el manejador en tiempo de ejecución
para determinar la lista de argumentos a utilizar.

Las meta‑clases se generan en el paquete `meta`, el cual se almacena en
el subdirectorio definido por la propiedad `metajava.path` del archivo
**bootstrapping.properties**, y cuyo valor predeterminado es
`src/test/java`. Consulte el [Manual de Referencia](#ManualReferencia)
para obtener más información acerca del archivo
**bootstrapping.properties**.

**ADVERTENCIA**: `SQLWriter` no procesa todas las tablas de la base de
datos; excluye aquellas cuyo nombre comienza por `ZYX_`.

## Generación de Clases de Informe

Para generar meta‑java de clases de informe a partir de las clases
definidas en la base de datos de la aplicación, ejecute la clase
`root‑package.meta.util.JasperWriter` del proyecto **meta**, donde
`root‑package` corresponde al nombre del paquete raíz especificado al
crear el meta‑proyecto con el arquetipo.

`JasperWriter` es una helper class que utiliza la clase
`adalid.util.sql.etc.JasperWriter`, la cual a su vez utiliza la
plataforma **meta-java-jasper**.

El constructor de `adalid.util.sql.etc.JasperWriter` requiere los
siguientes argumentos: manejador (`dbms`), servidor (`host`), puerto
(`port`), usuario (`user`), contraseña (`password`), base de datos
(`database`) y esquema (`schema`). Para ejecutar `JasperWriter`, utilice
el IDE para especificar los argumentos del programa o agregue una
propiedad al archivo **private.properties**. En el último caso, los
argumentos deben escribirse como una lista de valores separada por comas
en el valor de la propiedad; por ejemplo:

- Para conectarse a PostgreSQL y generar a partir del esquema `public`
  de la base de datos `zxcvbnm`:

  - ``` java
    root‑package.meta.util.JasperWriter.args=postgresql, localhost, 5432, postgres, postgres, zxcvbnm, public
    ```

- Para conectarse a Oracle XE 21c y generar a partir del esquema
  `zxcvbnm` de la base de datos `XEPDB1`:

  - ``` java
    root‑package.meta.util.JasperWriter.args=oracle, localhost, 1521, XYZ2AP112, oracle, XEPDB1, zxcvbnm
    ```

- Para conectarse a Oracle 26ai Free y generar a partir del esquema
  `zxcvbnm` de la base de datos `FREEPDB1`:

  - ``` java
    root‑package.meta.util.JasperWriter.args=oracle, localhost, 1521, XYZ2AP112, oracle, FREEPDB1, zxcvbnm
    ```

**ADVERTENCIA**: para conectarse a una base de datos se utiliza el
correspondiente driver JDBC. Revise las dependencias de Runtime en el
archivo **pom.xml** del proyecto **meta**; asegúrese de que el driver
sea compatible con la versión del manejador de base de datos al que se
va a conectar.

Alternativamente, si se utiliza más de un manejador de base de datos con
frecuencia, podría escribir una propiedad para cada manejador, de la
siguiente manera:

- Para conectarse a PostgreSQL y generar a partir del esquema `public`
  de la base de datos `zxcvbnm`:

  - ``` java
    adalid.util.sql.etc.JasperWriter.postgresql.args=localhost, 5432, postgres, postgres, zxcvbnm, public
    ```

- Para conectarse a Oracle XE 21c y generar a partir del esquema
  `zxcvbnm` de la base de datos `XEPDB1`:

  - ``` java
    adalid.util.sql.etc.JasperWriter.oracle.args=localhost, 1521, XYZ2AP112, oracle, XEPDB1, zxcvbnm
    ```

- Para conectarse a Oracle 26ai Free y generar a partir del esquema
  `zxcvbnm` de la base de datos `FREEPDB1`:

  - ``` java
    adalid.util.sql.etc.JasperWriter.oracle.args=localhost, 1521, XYZ2AP112, oracle, FREEPDB1, zxcvbnm
    ```

En este caso, se le pedirá que elija el manejador en tiempo de ejecución
para determinar la lista de argumentos a utilizar.

Las meta‑clases se generan en el paquete `meta.jasper`, el cual se
almacena en el subdirectorio definido por la propiedad `metajava.path`
del archivo **bootstrapping.properties**, y cuyo valor predeterminado es
`src/test/java`. Consulte el [Manual de Referencia](#ManualReferencia)
para obtener más información acerca del archivo
**bootstrapping.properties**.

Los fragmentos HTML de las expresiones se generan en el subdirectorio
`html/meta/jasper/NombreClaseInforme`, donde `NombreClaseInforme`
corresponde al nombre simple de la meta-clase generada, en el
subdirectorio `resources` que corresponde al subdirectorio `java`
definido por la propiedad `metajava.path` del archivo
**bootstrapping.properties**; por lo tanto, su valor predeterminado es
`src/test/resources/html/meta/jasper/NombreClaseInforme`.

## Generación de Rutinas de Usuario

Para generar meta‑java de rutinas de usuario a partir de las rutinas
definidas en la base de datos de la aplicación, ejecute la clase
`root‑package.meta.util.RoutineWriter` del proyecto **meta**, donde
`root‑package` corresponde al nombre del paquete raíz especificado al
crear el meta‑proyecto con el arquetipo.

`RoutineWriter` utiliza la clase `adalid.util.sql.etc.RoutineWriter`, la
cual a su vez utiliza la plataforma **meta-java-routine**.

El constructor de `adalid.util.sql.etc.RoutineWriter` requiere los
siguientes argumentos: manejador (`dbms`), servidor (`host`), puerto
(`port`), usuario (`user`), contraseña (`password`), base de datos
(`database`) y esquema (`schema`). Para ejecutar `RoutineWriter`,
utilice el IDE para especificar los argumentos del programa o agregue
una propiedad al archivo **private.properties**. En el último caso, los
argumentos deben escribirse como una lista de valores separada por comas
en el valor de la propiedad; por ejemplo:

- Para conectarse a PostgreSQL y generar a partir del esquema `public`
  de la base de datos `zxcvbnm`:

  - ``` java
    root‑package.meta.util.RoutineWriter.args=postgresql, localhost, 5432, postgres, postgres, zxcvbnm, public
    ```

- Para conectarse a Oracle XE 21c y generar a partir del esquema
  `zxcvbnm` de la base de datos `XEPDB1`:

  - ``` java
    root‑package.meta.util.RoutineWriter.args=oracle, localhost, 1521, XYZ2AP112, oracle, XEPDB1, zxcvbnm
    ```

- Para conectarse a Oracle 26ai Free y generar a partir del esquema
  `zxcvbnm` de la base de datos `FREEPDB1`:

  - ``` java
    root‑package.meta.util.RoutineWriter.args=oracle, localhost, 1521, XYZ2AP112, oracle, FREEPDB1, zxcvbnm
    ```

**ADVERTENCIA**: para conectarse a una base de datos se utiliza el
correspondiente driver JDBC. Revise las dependencias de Runtime en el
archivo **pom.xml** del proyecto **meta**; asegúrese de que el driver
sea compatible con la versión del manejador de base de datos al que se
va a conectar.

Alternativamente, si se utiliza más de un manejador de base de datos con
frecuencia, podría escribir una propiedad para cada manejador, de la
siguiente manera:

- Para conectarse a PostgreSQL y generar a partir del esquema `public`
  de la base de datos `zxcvbnm`:

  - ``` java
    adalid.util.sql.etc.RoutineWriter.postgresql.args=localhost, 5432, postgres, postgres, zxcvbnm, public
    ```

- Para conectarse a Oracle XE 21c y generar a partir del esquema
  `zxcvbnm` de la base de datos `XEPDB1`:

  - ``` java
    adalid.util.sql.etc.RoutineWriter.oracle.args=localhost, 1521, XYZ2AP112, oracle, XEPDB1, zxcvbnm
    ```

- Para conectarse a Oracle 26ai Free y generar a partir del esquema
  `zxcvbnm` de la base de datos `FREEPDB1`:

  - ``` java
    adalid.util.sql.etc.RoutineWriter.oracle.args=localhost, 1521, XYZ2AP112, oracle, FREEPDB1, zxcvbnm
    ```

En este caso, se le pedirá que elija el manejador en tiempo de ejecución
para determinar la lista de argumentos a utilizar.

Las meta‑clases se generan en el paquete `meta.rutina`, el cual se
almacena en el subdirectorio definido por la propiedad `metajava.path`
del archivo **bootstrapping.properties**, y cuyo valor predeterminado es
`src/test/java`. Consulte el [Manual de Referencia](#ManualReferencia)
para obtener más información acerca del archivo
**bootstrapping.properties**.

Los fragmentos HTML se generan en el subdirectorio
`html/meta/rutina/NombreClaseRutina`, donde `NombreClaseRutina`
corresponde al nombre simple de la meta-clase generada, en el
subdirectorio `resources` que corresponde al subdirectorio `java`
definido por la propiedad `metajava.path` del archivo
**bootstrapping.properties**; por lo tanto, su valor predeterminado es
`src/test/resources/html/meta/rutina/NombreClaseRutina`.

## Generación de Vistas de Entidad

Para generar meta‑java de vistas de entidad a partir de las vistas
definidas en la base de datos de la aplicación, ejecute la clase
`root‑package.meta.util.EntityViewWriter` del proyecto **meta**, donde
`root‑package` corresponde al nombre del paquete raíz especificado al
crear el meta‑proyecto con el arquetipo.

`EntityViewWriter` utiliza la clase
`adalid.util.sql.etc.EntityViewWriter`, la cual a su vez utiliza la
plataforma **meta-java-view**.

El constructor de `adalid.util.sql.etc.EntityViewWriter` requiere los
siguientes argumentos: manejador (`dbms`), servidor (`host`), puerto
(`port`), usuario (`user`), contraseña (`password`), base de datos
(`database`) y esquema (`schema`). Para ejecutar `EntityViewWriter`,
utilice el IDE para especificar los argumentos del programa o agregue
una propiedad al archivo **private.properties**. En el último caso, los
argumentos deben escribirse como una lista de valores separada por comas
en el valor de la propiedad; por ejemplo:

- Para conectarse a PostgreSQL y generar a partir del esquema `public`
  de la base de datos `zxcvbnm`:

  - ``` java
    root‑package.meta.util.EntityViewWriter.args=postgresql, localhost, 5432, postgres, postgres, zxcvbnm, public
    ```

- Para conectarse a Oracle XE 21c y generar a partir del esquema
  `zxcvbnm` de la base de datos `XEPDB1`:

  - ``` java
    root‑package.meta.util.EntityViewWriter.args=oracle, localhost, 1521, XYZ2AP112, oracle, XEPDB1, zxcvbnm
    ```

- Para conectarse a Oracle 26ai Free y generar a partir del esquema
  `zxcvbnm` de la base de datos `FREEPDB1`:

  - ``` java
    root‑package.meta.util.EntityViewWriter.args=oracle, localhost, 1521, XYZ2AP112, oracle, FREEPDB1, zxcvbnm
    ```

**ADVERTENCIA**: para conectarse a una base de datos se utiliza el
correspondiente driver JDBC. Revise las dependencias de Runtime en el
archivo **pom.xml** del proyecto **meta**; asegúrese de que el driver
sea compatible con la versión del manejador de base de datos al que se
va a conectar.

Alternativamente, si se utiliza más de un manejador de base de datos con
frecuencia, podría escribir una propiedad para cada manejador, de la
siguiente manera:

- Para conectarse a PostgreSQL y generar a partir del esquema `public`
  de la base de datos `zxcvbnm`:

  - ``` java
    adalid.util.sql.etc.EntityViewWriter.postgresql.args=localhost, 5432, postgres, postgres, zxcvbnm, public
    ```

- Para conectarse a Oracle XE 21c y generar a partir del esquema
  `zxcvbnm` de la base de datos `XEPDB1`:

  - ``` java
    adalid.util.sql.etc.EntityViewWriter.oracle.args=localhost, 1521, XYZ2AP112, oracle, XEPDB1, zxcvbnm
    ```

- Para conectarse a Oracle 26ai Free y generar a partir del esquema
  `zxcvbnm` de la base de datos `FREEPDB1`:

  - ``` java
    adalid.util.sql.etc.EntityViewWriter.oracle.args=localhost, 1521, XYZ2AP112, oracle, FREEPDB1, zxcvbnm
    ```

En este caso, se le pedirá que elija el manejador en tiempo de ejecución
para determinar la lista de argumentos a utilizar.

Las meta‑clases se generan en el paquete `meta.vista`, el cual se
almacena en el subdirectorio definido por la propiedad `metajava.path`
del archivo **bootstrapping.properties**, y cuyo valor predeterminado es
`src/test/java`. Consulte el [Manual de Referencia](#ManualReferencia)
para obtener más información acerca del archivo
**bootstrapping.properties**.

# Apéndice 9: Generación del archivo zip de instalación

Para generar el archivo zip para instalar la aplicación generada en
otros computadores, ejecute el script release que se encuentra en el
directorio de scripts de desarrollo:

- En ambiente Linux:\
  \
  `alias/source/development/resources/scripts/linux/release.sh`

- En ambiente Windows:\
  \
  `alias\source\development\resources\scripts\windows\release.bat`

Donde ***alias*** corresponde al alias del proyecto.

Las clases `RunZipRelease` de los paquetes
`root‑package.meta.util.linux` y `root‑package.meta.util.windows` del
proyecto **meta**, donde `root‑package` corresponde al nombre del
paquete raíz especificado al crear el meta‑proyecto con el arquetipo,
sirven para ejecutar los scripts **release.sh** y **release.bat**, en
ambientes Linux y Windows, respectivamente. Antes de ejecutar
`RunZipRelease`, revise el valor de su campo `DIR`; éste debe ser la
ruta del directorio de scripts de desarrollo del proyecto.

# Resumen de novedades de versiones anteriores

### Versión 4.0

La versión 4.0 ofrece numerosas correcciones y mejoras, entre las que
destacan:

- Soporte para la versión 11 de Java.

  - **A partir de esta versión, los meta‑proyectos requieren JDK 11.**

  - Dependiendo de la configuración del meta‑proyecto, los proyectos
    generados requieren JDK 1.8 o JDK 11.

- Soporte para la versión 13 de PostgreSQL.

- Soporte para la versión 18.4.0 (18c) de Oracle.

- Soporte para la versión 23.0.2.Final de WildFly.

- Soporte para la versión 6.16.0 de JasperReports.

- Nuevos métodos para establecer propiedades para almacenar agregados de
  los valores no nulos de una propiedad:

  - **keepCountOn**

  - **keepTallyOn**

  - **keepSumOn**

- Nuevo método **addInitialValueReferencedProperties** para agregar
  otras propiedades de la misma entidad al mapa de propiedades
  referenciadas por la expresión de valor inicial de una propiedad.

- Nuevo método **addInitialValueReferencedParameters** para agregar
  otros parámetros de la misma operación al mapa de parámetros
  referenciados por la expresión de valor inicial de un parámetro.

- Nuevo método **addSelectSegment** para agregar segmentos de selección
  para las operaciones select, export y report de las vistas (páginas)
  de consulta, registro y procesamiento de la entidad.

- Nuevo elemento main en las anotaciones **ManyToOne** y **OneToOne**,
  para indicar si la relación con la entidad referenciada corresponde, o
  no, a la relación principal con esa entidad. El elemento main, junto
  con el elemento **displayMode** de la anotación
  **EntityReferenceSearch**, se usa para determinar las vistas (páginas)
  para buscar, mostrar el detalle y agregar una nueva instancia de la
  entidad referenciada por una propiedad o un parámetro.

- Nuevo elemento **menu** en la anotación **ManyToOne** para especificar
  si las vistas (páginas) Maestro/Detalle generadas deben ser accesibles
  desde el menú de contexto de la entidad.

- Nuevos métodos **addProjectDependency** para agregar una dependencia a
  la lista de dependencias de los módulos o librerías del proyecto.

- Nuevos elementos **helpFileAutoName** y **helpFileAutoType** en las
  anotaciones **ProjectModule** y **EntityClass**, para mayor
  flexibilidad en la generación automática del nombre del archivo de
  ayuda de las vistas (páginas) de la interfaz.

- Nuevo elemento **helpFile** en las anotaciones **EntityTableView**,
  **EntityDetailView**, **EntityTreeView** y **EntityConsoleView**, para
  mayor flexibilidad en la especificación del nombre del archivo de
  ayuda de las vistas (páginas) de la interfaz.

- Nuevo elemento **helpDocument** en las anotaciones **EntityClass**,
  **EntityTableView**, **EntityDetailView**, **EntityTreeView**,
  **EntityConsoleView**, **ProjectModule** y **MasterProject** para
  especificar el documento incrustado de ayuda de las vistas de la
  interfaz, que típicamente sería un tutorial de la vista almacenado en
  YouTube u otro proveedor de contenido similar.

- Nuevo elemento **menu** en las anotaciones **EntityTableView**,
  **EntityDetailView**, **EntityTreeView** y **EntityConsoleView** para
  especificar si las vistas (páginas) generadas que deben ser accesibles
  desde el menú principal de la aplicación.

- Nuevos elementos en las anotaciones **EntityTableView**,
  **EntityDetailView** y **EntityTreeView** para especificar los nombres
  de los archivos [snippet](#agregar-snippets-a-páginas-web) de las
  vistas (páginas) de consulta y registro:

  - **readingViewHeadSnippet**

  - **readingViewEasternToolbarSnippet**

  - **readingViewWesternToolbarSnippet**

  - **writingViewHeadSnippet**

  - **writingViewEasternToolbarSnippet**

  - **writingViewWesternToolbarSnippet**

- Nuevos elementos en la anotación **EntityConsoleView** para
  especificar los nombres de los archivos
  [snippet](#agregar-snippets-a-páginas-web) de las vistas (páginas) de
  procesamiento:

  - **headSnippet**

  - **easternToolbarSnippet**

  - **westernToolbarSnippet**

- Nuevo elemento **snippet** en la anotación **ParameterField**, para
  especificar la ruta y el nombre del
  [snippet](#agregar-snippets-a-páginas-web) del parámetro en las vistas
  (páginas) de ejecución de operaciones de negocio.

- Nuevos elementos **readingTableSnippet**, **writingTableSnippet**,
  **readingDetailSnippet** y **writingDetailSnippet** en la anotación
  **PropertyField**, para especificar la ruta y el nombre del
  [snippet](#agregar-snippets-a-páginas-web) de la propiedad en las
  vistas (páginas) de consulta y registro.

- Nuevos elementos **notifyAssignment**, **notifyAssumption**,
  **notifyRelief**, **notifyAbandonment**, **notifyCancellation** y
  **notifyCompletion** en la anotación **ProcessOperationClass**, para
  controlar el envío de correos de notificación de asignación, asunción,
  relevación, abandono, cancelación y finalización de tareas,
  respectivamente. Estos elementos generan nuevos métodos en las
  interfaces [TareaUsuarioSchedulerLocal](#envío-de-mensajes-de-tareas)
  y [CorreoTareaWriterLocal](#personalización-de-correos-de-tareas) del
  paquete ***root*.ejb.core.mail** del módulo EJB de la aplicación,
  donde ***root*** corresponde al paquete raíz del proyecto generado.
  Los proyectos que incluyen clases personalizadas (no generadas) que
  implementan estas interfaces ejecutarán la implementación
  predeterminada de los nuevos métodos, hasta que esas clases sean
  actualizadas para incluir una implementación personalizada de tales
  métodos.

- Nuevo elemento **automaticAssumption** en la anotación
  **ProcessOperation**, para controlar la asunción automática de
  responsabilidad de tareas.

- Nuevos elementos confirmation en las anotaciones
  **EntityInsertOperation**, **EntityUpdateOperation**,
  **EntityDeleteOperation** y **OperationClass**, para especificar si
  las vistas (páginas) de registro y procesamiento deben solicitar, o
  no, confirmación al agregar, modificar eliminar y ejecutar otras
  operaciones.

- Nuevos métodos para especificar el valor predeterminado del elemento
  confirmation de las anotaciones **EntityInsertOperation**,
  **EntityUpdateOperation**, **EntityDeleteOperation** y
  **OperationClass**:

  - **setDatabaseOperationConfirmationRequired**

  - **setBusinessOperationConfirmationRequired**

- Nuevos métodos para especificar el mensaje de confirmación de las
  operaciones de negocio:

  - **setDefaultConfirmationMessage**

  - **setLocalizedConfirmationMessage**

- Nuevos elementos type, **symbol**, **symbolPosition** y
  **symbolSeparator** en la anotación **NumericField** para especificar
  el patrón de análisis y otros atributos que se utilizarán al formatear
  y analizar el valor de la propiedad o parámetro.

- Nuevos métodos para especificar el valor regional del elemento
  **symbol** de la anotación **NumericField**:

  - **setDefaultSymbol**

  - **setLocalizedSymbol**

- Nuevos métodos **setDecimalSeparator** y **setThousandSeparator** para
  especificar el valor regional del separador decimal y del separador de
  millares, respectivamente.

- Nuevos métodos **setDateFormat**, **setTimeFormat** y
  **setTimestampFormat** para especificar el valor regional del formato
  de fecha, hora, y fecha y hora, respectivamente.

- Nuevo elemento **textField** en la anotación **FileReference**, para
  especificar el nombre de la propiedad donde se almacena la descripción
  del archivo cargado.

- Nuevo elemento **fileTypes** en las anotaciones
  **ExportOperationClass** y **ReportOperationClass**, para especificar
  los tipos de archivo que puede generar la operación.

- Nuevos elementos **aboutBusinessKey**, **aboutDiscriminatorProperty**,
  **aboutPropertiesWithoutSection**, **aboutTreeView**,
  **aboutTriggers**, **aboutVersionProperty**, **aboutVisibleFields**,
  **aboutSpecialExpressions** y **aboutUnusualExpressions** en la
  anotación **EntityWarnings**, para controlar la emisión de mensajes de
  advertencia específicos al construir y generar la aplicación.

- Nuevo método **setWarnose** para habilitar o inhabilitar las
  anotaciones **EntityWarnings**, de manera que al generar la aplicación
  se muestren, o no, las advertencias de todas las entidades.

- Nuevos métodos **setWebAuthMethod** y **setWebApiAuthMethod** para
  establecer el mecanismo de autenticación del módulo Web y del módulo
  Web API del proyecto.

- Nuevos métodos **setSpecialExpressionLoggingLevel** y
  **setUnusualExpressionLoggingLevel** para establecer el nivel de
  severidad de los mensajes acerca de las expresiones especiales e
  inusuales encontradas al generar la aplicación.

- Nuevos métodos **setDefaultRangeErrorMessage** y
  **setLocalizedRangeErrorMessage** para establecer el mensaje de error
  asociado al rango de valores de propiedades y parámetros numéricos y
  temporales, que se almacena en los archivos de recursos de
  configuración regional.

- Nueva regla para determinar el valor predeterminado de la escala de
  números **BigDecimal**; el valor predeterminado es 2 si la precisión
  es mayor o igual a 2; de lo contrario, es el valor de la precisión, lo
  cual define números sin parte entera.

- Nuevo método **setShareable** para especificar si una vista se puede
  compartir, o no. Las vistas compartibles se definen como vistas
  públicas en la aplicación generada, de modo que todos los usuarios
  autorizados a hacer consultas sobre la entidad puedan utilizarla. De
  manera predeterminada, todas las vistas del modelo son compartibles.
  Este método se puede utilizar para dejar de compartir algunas de
  ellas.

- Nuevos métodos **setLinkOuterChildren**, **setLinkOuterCollaterals** y
  **setLinkOuterSiblings**, para generar enlaces entre vistas (páginas)
  que se encuentren en diferentes paquetes.

- Nuevo elemento **roleTypes** en la anotación **ProjectModule**, para
  especificar los tipos de rol que se deben generar para el módulo. De
  manera predeterminada, para cada módulo se generan todos los tipos de
  rol.

- Nuevo elemento **searchURL** en las anotaciones
  **UniformResourceLocator**, **UrlProperty** y **EmbeddedDocument**,
  para especificar la URL de un sitio Web donde buscar el valor de la
  propiedad.

- Nuevas clases de artefactos, Step y **StepField**, para definir grupos
  de propiedades de escritura y generar formularios de entrada de datos
  *paso‑a‑paso*, como se describe en la sección [Definición de grupos de
  propiedades](meta-programacion-entidades-parte-3#definición-de-grupos-de-propiedades).

- Nuevas clases de artefactos, **EntityCollection** y
  **EntityCollectionAggregate**, para definir colecciones de entidad,
  como se describe en la sección [Definición de
  colecciones](meta-programacion-entidades-parte-3#definición-de-colecciones).

- Nuevos operadores (con sus respectivos métodos) para construir
  expresiones alfanuméricas (String):

  - LEFT (método **left**).

  - RIGHT (método **right**).

  - SUBSTR (método **substr**).

  - TO_LOCALE_STRING (método **toLocaleString**).

- Nuevos operadores (con sus respectivos métodos) para construir
  expresiones temporales (Date):

  - FIRST_DATE_OF_MONTH (método **firstDateOfMonth**).

  - FIRST_DATE_OF_QUARTER (método **firstDateOfQuarter**).

  - FIRST_DATE_OF_SEMESTER (método **firstDateOfSemester**).

  - FIRST_DATE_OF_YEAR (método **firstDateOfYear**).

  - LAST_DATE_OF_MONTH (método **lastDateOfMonth**).

  - LAST_DATE_OF_QUARTER (método **lastDateOfQuarter**).

  - LAST_DATE_OF_SEMESTER (método **lastDateOfSemester**).

  - LAST_DATE_OF_YEAR (método **lastDateOfYear**).

- Nuevos operadores (con sus respectivos métodos) para construir
  expresiones de comparación:

  - EXISTS (método **exists**).

  - NOT_EXISTS (método **notExists**).

  - IS_IN (método **isIn**).

  - IS_NOT_IN (método **isNotIn**).

  - IS_BETWEEN (método **isBetween**).

  - IS_NOT_BETWEEN (método **isNotBetween**).

  - IS_NULL_OR_IN (método **isNullOrIn**).

  - IS_NULL_OR_NOT_IN (método **isNullOrNotIn**).

  - IS_NULL_OR_BETWEEN (método **isNullOrBetween**).

  - IS_NULL_OR_NOT_BETWEEN (método **isNullOrNotBetween**).

#### *Nuevos métodos de generación de código*

La versión 4.0 también ofrece mejoras en los métodos de generación de
código, que pueden ser activadas o desactivadas mediante propiedades del
archivo **bootstrapping.properties**.

Las mejoras aplican a los métodos para la generación de:

- Claves primarias de tablas del catálogo de **jee2** (método
  [enableDictionary](meta-programacion-datos#generación-de-datos)).

- Identificadores de triggers y funciones de triggers en PostgreSQL.

- Identificadores de los demás artefactos en Oracle y PostgreSQL.

De manera predeterminada, las mejoras estarán activas en los
meta‑proyectos generados con el arquetipo de la versión 4.0, e inactivas
en los generados con versiones anteriores.

Consulte el [Manual de Referencia](#ManualReferencia) para obtener más
información sobre como activar o desactivar estas mejoras.

#### *Uso de Entidades Superficiales y Cadenas de Asignación*

Una *entidad superficial* es una entidad que no hace referencia a otra
entidad; en otras palabras, todas sus propiedades son primitivas. En
contraposición, una *entidad profunda* es una entidad que si hace
referencia a otras entidades. El uso de entidades superficiales permite
reducir la memoria necesaria para generar la aplicación. Vea la sección
**Uso de Entidades Superficiales** de las anotaciones Allocation de
[propiedades](meta-programacion-operaciones#uso-de-entidades-superficiales) y
[parámetros](#uso-de-entidades-superficiales-1).

Las *cadenas de asignación* (allocation strings) ofrecen control total
para especificar las entidades que son referenciadas por otra entidad u
operación, y, por lo tanto, deben ser construidas al generar la
aplicación. Mediante su uso se pueden complementar, o sustituir
totalmente, las anotaciones Allocation. Vea la descripción del método
**addAllocationStrings** de [entidades](meta-programacion-operaciones#método-addallocationstrings) y
[operaciones](#método-addallocationstrings-1).

### Versión 4.1

La versión 4.1 ofrece numerosas correcciones y mejoras, casi en su
totalidad en las plantillas de los componentes de las colecciones, de
los grupos de propiedades de escritura y del servicio de gestión de
tareas.

Para meta‑programación se agregó:

- Nuevo elemento **indexed** en la anotación **ColumnField**, para
  especificar si una columna debe tener, o no, un índice.

- Nuevo método **setNullifyingFilter** para establecer el filtro de
  anulación de una colección en las vistas (páginas) de registro de la
  entidad.

### Versión 4.2

La versión 4.2 ofrece numerosas correcciones y mejoras, entre las que
destacan:

- Nuevos métodos para establecer la descripción de filtros de entidades
  que se almacena en los archivos de recursos de configuración regional:

  - **setDeleteFilterTag**

  - **setLocalizedDeleteFilterTag**

  - **setSelectFilterTag**

  - **setLocalizedSelectFilterTag**

  - **setUpdateFilterTag**

  - **setLocalizedUpdateFilterTag**

- Nuevos métodos para establecer la descripción de filtros de
  colecciones que se almacena en los archivos de recursos de
  configuración regional:

  - **setNullifyingFilterTag**

  - **setLocalizedNullifyingFilterTag**

  - **setRenderingFilterTag**

  - **setLocalizedRenderingFilterTag**

- Nuevos métodos para establecer la descripción de valores máximos y
  mínimos de agregaciones de colecciones, que se almacena en los
  archivos de recursos de configuración regional:

  - **setMaximumValueTag**

  - **setLocalizedMaximumValueTag**

  - **setMinimumValueTag**

  - **setLocalizedMinimumValueTag**

- Nuevos métodos para establecer la descripción de filtros de
  propiedades que hacen referencia a entidades, que se almacena en los
  archivos de recursos de configuración regional:

  - **setInsertFilterTag**

  - **setLocalizedInsertFilterTag**

  - **setMasterDetailFilterTag**

  - **setLocalizedMasterDetailFilterTag**

- Nuevos métodos para establecer la descripción de filtros de
  propiedades y parámetros que hacen referencia a entidades, que se
  almacena en los archivos de recursos de configuración regional:

  - **setSearchQueryFilterTag**

  - **setLocalizedSearchQueryFilterTag**

- Nuevos métodos para establecer la descripción de filtros de las demás
  clases de propiedades y parámetros, que se almacena en los archivos de
  recursos de configuración regional:

  - **setModifyingFilterTag**

  - **setLocalizedModifyingFilterTag**

  - **setNullifyingFilterTag**

  - **setLocalizedNullifyingFilterTag**

  - **setRenderingFilterTag**

  - **setLocalizedRenderingFilterTag**

  - **setRequiringFilterTag**

  - **setLocalizedRequiringFilterTag**

### Versión 4.3

La versión 4.3 ofrece numerosas correcciones y mejoras, entre las que
destacan:

- Nueva anotación **BigIntegerField** para establecer atributos de
  propiedades **BigIntegerProperty** y parámetros
  **BigIntegerParameter**.

- Nuevo método **setLocalizedAggregateTitle** para establecer el título
  de la función de agregación de las propiedades en una configuración
  regional diferente a la predeterminada.

- Nuevo método **setPageFormatClass** para establecer la clase que
  define el formato de página de los informes generados para una vista.
  El formato de página define el tamaño del papel, la orientación y los
  márgenes del reporte.

- Nuevo método **setVersionEntityClass** para establecer la clase de la
  meta‑entidad que corresponde a la entidad **Versión** del proyecto.

- Nuevo método **setPrimalDefaultValue** para establecer el valor por
  omisión primitivo de propiedades y parámetros.

- Nuevo método **setPrimalInitialValue** para establecer el valor
  inicial primitivo de propiedades y parámetros.

- Nuevo método **setPrimalMaxValue** para establecer el valor máximo
  primitivo de propiedades y parámetros numéricos.

- Nuevo método **setPrimalMinValue** para establecer el valor mínimo
  primitivo de propiedades y parámetros numéricos.

- Nuevo método **addJobSchedule** para generar horarios adicionales para
  la implementación de tareas calendarizadas.

- Nuevo atributo extraordinario de proyecto maestro,
  **TASK_MAIL_BEFORE_COMMIT**, para establecer si el gestor de tareas
  envía todos los mensajes, que deban ser enviados en cada revisión,
  antes de confirmar sus cambios a la base de datos.

- Nuevo atributo extraordinario de proyecto maestro,
  **TASK_MAIL_SINGLE_THREADED**, para establecer si el gestor de tareas
  envía los mensajes a través de un solo hilo de ejecución.

- Nuevo método **setExporterShellEnabled** para especificar si el
  proyecto generado puede utilizar, o no, procesos nativos del sistema
  operativo para exportar archivos.

- Nuevo método **setReporterShellEnabled** para especificar si el
  proyecto generado puede utilizar, o no, procesos nativos del sistema
  operativo para generar informes.

- Nuevo método **setSqlAgentShellEnabled** para especificar si el
  proyecto generado puede utilizar, o no, procesos nativos del sistema
  operativo para ejecutar procedimientos almacenados en la base de
  datos.

- Nuevo elemento **shell** en la anotación **OperationClass**, para
  especificar si la operación se debe ejecutar utilizando un proceso
  nativo del sistema operativo.

### Versión 4.4

La versión 4.4 ofrece numerosas correcciones y mejoras en las plantillas
de los componentes de los módulos genéricos y servicios complementarios
de la plataforma **jee2**, entre las que cabe resaltar el envío de
mensajes de texto (SMS) y la generación de la aplicación de complementos
(add‑ons) para la aplicación empresarial (vea los métodos
**setExporterShellEnabled** y **setReporterShellEnabled**).

Adicionalmente:

- Soporte para la versión 14 de PostgreSQL.

- Soporte para la versión 26 de WildFly.

- Nuevo método **setDefaultStringFieldMaxLength** para establecer la
  cantidad predeterminada de caracteres de propiedades StringProperty y
  parámetros StringParameter con longitud limitada. Hasta la versión
  anterior, exceptuando claves de negocio y propiedades nombre, este
  valor era 0, para utilizar el máximo permitido por la plataforma. A
  partir de esta versión su valor predeterminado es 2.000. <u>Si desea
  continuar utilizando el valor de las versiones anteriores, agregue
  setDefaultStringFieldMaxLength(0) a sus proyectos maestros</u>.

- Nuevo método **setDefaultStringIndexMaxLength** para establecer la
  cantidad predeterminada de caracteres de propiedades StringProperty
  que son indexadas.

- Nuevo método **setDefaultCharacterKeyMaxLength** para establecer la
  cantidad predeterminada de caracteres de propiedades StringProperty
  que son la clave de negocio de la entidad. Su valor predeterminado
  sigue siendo 30.

- Nuevo método **setDefaultNamePropertyMaxLength** para establecer la
  cantidad predeterminada de caracteres de propiedades StringProperty
  que son la propiedad nombre de la entidad. Su valor predeterminado
  sigue siendo 100.

- Nuevo método **setDefaultDescriptionPropertyMaxLength** para
  establecer la cantidad predeterminada de caracteres de propiedades
  StringProperty que son la propiedad descripción de la entidad.

- Nuevo método **setDefaultUrlPropertyMaxLength** para establecer la
  cantidad predeterminada de caracteres de propiedades StringProperty
  que contienen una URL.

- Nuevo método **setDefaultEmbeddedDocumentMaxLength** para establecer
  la cantidad predeterminada de caracteres de propiedades
  **StringProperty** que contienen la definición de un documento
  incrustado.

- Nuevo método **setDefaultFileReferenceMaxLength** para establecer la
  cantidad predeterminada de caracteres de propiedades StringProperty
  que hacen referencia a un archivo.

- Nuevo método **setMaximumStringFieldMaxLength** para para establecer
  la cantidad máxima de caracteres de propiedades StringProperty y
  parámetros StringParameter con longitud limitada. Su valor
  predeterminado sigue siendo 32.767.

- Nuevo método **setMaximumStringIndexMaxLength** para para establecer
  la cantidad máxima de caracteres de propiedades **StringProperty** que
  son indexadas.

- Nuevo elemento acronym en la anotación **MasterProject** para
  especificar el acrónimo del proyecto. El acrónimo se utiliza para
  identificar el origen de los mensajes de texto.

- Nuevo método **setProjectTextingEnabled** para especificar si el
  proyecto generado incluye, o no, características que requieren acceso
  a un servidor de mensajería de texto.

- Nuevo método **setDefaultSMSProvider** para especificar el proveedor
  de mensajería de texto predeterminado.

- Nuevos métodos **removeProjectDependency** para eliminar una
  dependencia de la lista de dependencias de los módulos o librerías del
  proyecto.

- Nuevo método **setOperatingSystemShellKeepTempFiles** para especificar
  si los procesos nativos del sistema operativo conservan o eliminan sus
  archivos temporales al finalizar.

- Nuevos métodos **setApplicationMessageEntityClass**,
  **setSegmentSetFactoryEntityClass** y
  **setTaskNotificationEntityClass**, para establecer la clase de la
  meta‑entidad que corresponde a las entidades **Mensaje de la
  Aplicación**, **Clase de Fabricador** y **Notificación de Tarea** del
  proyecto, respectivamente.

- Nuevos métodos **setDefaultSuccessMessage** y
  **setLocalizedSuccessMessage** para establecer el mensaje de éxito de
  las operaciones de negocio.

### Versión 4.5

La versión 4.5 ofrece numerosas correcciones y mejoras en las plantillas
de los componentes de los módulos genéricos y servicios complementarios
de la plataforma **jee2**, entre las que cabe resaltar el soporte para
la versión 11 de PrimeFaces y la utilización de servicios de Google
Maps.

**ADVERTENCIA**: Con la nueva versión de PrimeFaces, están disponibles
los temas Arya, Luna, Nova, Saga y Vela; y han sido removidos los temas
comunitarios de la librería `all-themes`. El tema predeterminado es
Saga.

**ADVERTENCIA**: las versiones 8, 10 y 11 de PrimeFaces incluyen cambios
que pueden hacer fallar las aplicaciones a las que se hayan agregado
layouts o snippets personalizados. Revise la documentación de PrimeFaces
para obtener información al respecto, comenzando por las siguientes
páginas:

- [Migration guide 7.0 🡪
  8.0](https://primefaces.github.io/primefaces/11_0_0/#/../migrationguide/8_0)

- [Migration guide 8.0 🡪
  10.0](https://primefaces.github.io/primefaces/11_0_0/#/../migrationguide/10_0_0)

- [Migration guide 10.0 🡪
  11.0](https://primefaces.github.io/primefaces/11_0_0/#/../migrationguide/11_0_0)

Las plantillas del layout y de los snippets propios de **jee2** han sido
corregidas para que los componentes generados funcionan correctamente
con la versión 11. En particular, el layout de páginas Web (archivo
`fullPageLayout.xhtml`) ahora utiliza el componente
[Layout](https://www.primefaces.org/showcase-ext/views/layout.jsf) de
[PrimeFaces Extensions](https://primefaces-extensions.github.io/); si
tiene layouts personalizados en sus aplicaciones, ese archivo puede
servirle de orientación para corregirlos.

Adicionalmente:

- La anotación **Filter** fue etiquetada como obsoleta (Deprecated) y ya
  no tiene efecto en la generación de código. Por ahora no se elimina,
  para mantener la compatibilidad con versiones anteriores.
  **ADVERTENCIA**: podría eliminarse en una futura versión. En lugar de
  la anotación **Filter**, utilice el método **setSearchQueryFilter**
  y/o el elemento **restrictedAccess** de la anotación
  **EntityReferenceConversionValidation**.

- Nueva anotación **EntityReferenceConversionValidation**, para
  configurar la forma en que las vistas (páginas) convierten y validan
  las referencias (propiedades o parámetros que hacen referencia a una
  entidad).

- Nuevo atributo extraordinario de proyecto maestro,
  **TIERED_MENU_MAX_ITEMS_PER_TIER**, para establecer el número máximo
  de elementos por nivel de menús escalonados. Su valor por omisión es
  20, el valor invariable hasta la versión anterior.

- Nuevos elementos **avatarShape**, **avatarDefault**, **avatarWidth** y
  **avatarHeight** en la anotación **ImageProperty** para especificar la
  forma y las dimensiones del *avatar* de la entidad.

- Cambios en los elementos **displayWidth** y **displayHeight** de las
  anotaciones **ImageProperty** y **GraphicImage**, para permitir
  especificar un trío de números de pixeles de ancho y alto de la imagen
  en la vista, correspondientes a tamaño grande, mediano y pequeño,
  respectivamente.

- Cambios en los elementos **displayWidth** y **displayHeight** de
  anotación **EmbeddedDocument**, para permitir especificar un trío de
  números de pixeles de ancho y alto del documento en la vista,
  correspondientes a tamaño grande, mediano y pequeño, respectivamente.

- Nuevo elemento **resizable** en la anotación **EmbeddedDocument**,
  para especificar si el tamaño del documento se debe ajustar de manera
  dinámica y proporcional en función de las dimensiones reales del
  documento y de los valores especificados para los elementos
  **displayWidth** y **displayHeight**.

- Nuevo elemento **treeStructureModifier** en la anotación
  **ProcessOperationClass**, para especificar si la operación modifica
  la propiedad padre de la entidad y, por lo tanto, su estructura de
  árbol.

- Cambios en el elemento **style** de la anotación
  **EntityReferenceDisplay**; el nuevo valor predeterminado es NAME.

- Nuevo convertidor especial, **GOOGLE_MAPS_EMBED_CONVERTER**, para
  utilizar el API de [Google Maps
  Embed](https://developers.google.com/maps/documentation/embed/get-started).

- Nuevos métodos **ascii**, **diacriticless** y **diacriticlessAscii**
  para propiedades **StringProperty** y parámetros **StringParameter**.

- Nuevo elemento **menuType** en la anotación **ProjectModule**, para
  especificar el tipo de vistas (páginas) que se deben incluir en el
  módulo.

- Nuevo elemento **loremIpsum** en la anotación **CharacterDataGen**,
  para especificar si se permite utilizar, o no, textos [Lorem
  ipsum](https://es.wikipedia.org/wiki/Lorem_ipsum) para generar datos
  para una propiedad.

- Nuevas funciones predefinidas que se pueden especificar como valor del
  elemento function de la anotación **CharacterDataGen**.

**ADVERTENCIA**: se modificó el valor predeterminado del atributo
**max** de la anotación **FileReference**. Hasta la versión anterior ese
valor era 1.000.000 (1 MB); a partir de esta versión es 100.000 (100
KB). Este cambio afectará las futuras operaciones de carga de archivos
que utilizan el valor predeterminado; no tiene impacto sobre los
archivos previamente cargados.

**ADVERTENCIA**: la clase `root‑package.web.samples.GoogleSites`, donde
`root‑package` corresponde al nombre del paquete raíz especificado al
crear el meta‑proyecto con el arquetipo, ahora se encuentra en el
paquete `root‑package.web.google`.

### Versión 4.6

La versión 4.6 ofrece numerosas correcciones y mejoras, entre las que
destacan:

- Soporte para la versión 21c de Oracle.

- Soporte para la versión 15 de PostgreSQL.

- Nuevo atributo extraordinario de proyecto maestro,
  **INITIAL_PAGE_NAME**, para establecer el nombre de la página inicial
  predeterminada de la interfaz gráfica de la aplicación generada. Su
  valor por omisión es `Menu`.

- Nuevo atributo extraordinario de proyecto maestro,
  **TOGGLE_SWITCHES_ALLOWED**, para especificar si la interfaz gráfica
  de la aplicación puede utilizar interruptores de palanca en lugar de
  listas desplegables para propiedades y parámetros de tipo Boolean que
  no permiten valores nulos. Su valor por omisión es `true`.

- Nuevos campos predefinidos en los proyectos maestros para agregar
  variables de ambiente:

  - **VERSION_PRIMEFACES_EXTENSIONS**: versión de PrimeFaces Extensions.

  - **VERSION_GOOGLE_GSON**: versión de Google Gson (librería requerida
    por los componentes de layout de PrimeFaces Extensions).

- Nuevo elemento TOGGLE en la enumeración **BooleanDisplayType**, para
  utilizar interruptores de palanca en lugar de listas desplegables para
  propiedades y parámetros de tipo Boolean que no permiten valores
  nulos, especificando TOGGLE como valor del elemento **displayType** de
  la anotación **BooleanField**.

- Nuevo método **setDefaultBooleanDisplayType**, para establecer el tipo
  predeterminado de componente que se utiliza para mostrar el valor de
  propiedades Boolean que no permiten valores nulos en las vistas
  (páginas) de consulta y registro, y de parámetros Boolean requeridos
  en las vistas (páginas) de ejecución de operaciones de negocio.

- Nuevo elemento **displayFormat** en la anotación
  **EntityReferenceSearch**, para especificar el formato de la vista
  (página) que se utiliza para buscar y seleccionar instancias de la
  entidad referenciada. Su valor predeterminado es TABLE.

- Nuevo elemento **anchorType** en la anotación **PropertyField**, para
  especificar el tipo de anclaje de la propiedad; el tipo de anclaje
  determina si la propiedad es mostrada de manera independiente o
  conjunta con su propiedad ancla en las vistas (páginas) de
  presentación detallada.

- Nuevo elemento **anchorType** en la anotación **ParameterField**, para
  especificar el tipo de anclaje del parámetro; el tipo de anclaje
  determina si el parámetro es mostrado de manera independiente o
  conjunta con su parámetro ancla en las vistas (páginas) de
  procesamiento.

- Nuevos métodos **setDefaultAnchorLabel** y **setLocalizedAnchorLabel**
  para establecer la etiqueta del grupo de propiedades o parámetros
  anclados que se almacena en el archivo de recursos de configuración
  regional.

- Nuevos métodos **setDefaultAnchoredLabel** y
  **setLocalizedAnchoredLabel** para establecer la etiqueta de la
  propiedad o parámetro dentro del grupo de propiedades o parámetros
  anclados que se almacena en el archivo de recursos de configuración
  regional.

- Nuevo método **setCustomTag** para definir la etiqueta personalizada
  de las instancias de entidades que representan una enumeración.

- Nuevo método **addSpecialPage** para agregar una página especial a la
  lista de páginas especiales del módulo Web del proyecto.

- Nuevo elemento **inserting** en la anotación **EntityDetailView** para
  especificar si la opción de menú generada para la vista de registro
  debe, o no, abrir la página en modo de inserción.

### Versión 4.7

La versión 4.7 ofrece numerosas correcciones y mejoras, entre las que
destacan:

- Soporte para la versión 12 de PrimeFaces.

- Nuevo atributo extraordinario de proyecto maestro,
  **HELP_DOCUMENT_URL**, para establecer la URL del documento de ayuda o
  de la página externa que contiene la documentación de la aplicación
  generada.

- Nueva anotación **EntityViewLocation** para configurar la URL de las
  vistas (páginas) de la entidad.

- Nuevo elemento **daf** en la anotación **EntityCodeGen** para
  especificar si se debe, o no, generar una fachada de acceso a datos
  (código DAF, por las siglas en inglés de Data Access Façade) para la
  entidad.

- Nuevo método **setApplicationOrigin** para establecer el origen de la
  aplicación empresarial que contiene las vistas (páginas) de una
  entidad y de un conjunto de entidades.

- Nuevo método **setApplicationContextRoot** para establecer la raíz de
  contexto del módulo Web de la aplicación empresarial que contiene las
  vistas (páginas) de una entidad y de un conjunto de entidades.

- Nuevo método **setApplicationConsolePath** para establecer la parte
  intermedia del path de las vistas (páginas) de procesamiento de una
  entidad y de un conjunto de entidades.

- Nuevo método **setApplicationReadingPath** para establecer la parte
  intermedia del path de las vistas (páginas) de consulta de una entidad
  y de un conjunto de entidades.

- Nuevo método **setApplicationWritingPath** para establecer la parte
  intermedia del path de las vistas (páginas) de registro de una entidad
  y de un conjunto de entidades.

- Nuevo método **setBplCodeGenEnabled** para especificar si se debe, o
  no, generar código BPL (Business Process Logic) para una entidad y
  para un conjunto de entidades.

- Nuevo método **setBwsCodeGenEnabled** para especificar si se debe, o
  no, generar código BWS (Business Web Service) para una entidad y para
  un conjunto de entidades.

- Nuevo método **setDafCodeGenEnabled** para especificar si se debe, o
  no, generar una fachada de acceso a datos (código DAF, por las siglas
  en inglés de Data Access Façade) para una entidad y para un conjunto
  de entidades.

- Nuevo método **setFwsCodeGenEnabled** para especificar si se debe, o
  no, generar código FWS (Façade Web Service) para una entidad y para un
  conjunto de entidades.

- Nuevo método **setGuiCodeGenEnabled** para especificar si se debe, o
  no, generar código GUI (Graphical User Interface) para una entidad y
  para un conjunto de entidades.

- Nuevo método **setSqlCodeGenEnabled** para especificar si se debe, o
  no, generar código SQL para una entidad y para un conjunto de
  entidades.

- Nuevo método **setForeignEntityClass** para especificar si una entidad
  y un conjunto de entidades se debe agregar, o no, al conjunto de
  entidades foráneas de la aplicación.

- Nuevo método **setPrivateEntityClass** para especificar si una entidad
  y un conjunto de entidades se debe agregar, o no, al conjunto de
  entidades privadas de la aplicación.

- Nuevo método **setDisablePrivateAndOtherContextEntitiesBplCodeGen**
  para inhabilitar la generación de código BPL (Business Process Logic)
  de entidades privadas y de entidades cuyas vistas (páginas) se
  encuentran en el módulo Web de la aplicación empresarial de otro
  proyecto.

- Nuevo método **setDisablePrivateAndOtherContextEntitiesBwsCodeGen**
  para inhabilitar la generación de código BWS (Business Web Service) de
  entidades privadas y de entidades cuyas vistas (páginas) se encuentran
  en el módulo Web de la aplicación empresarial de otro proyecto.

- Nuevo método **setDisablePrivateAndOtherContextEntitiesDafCodeGen**
  para inhabilitar la generación de fachadas de acceso a datos (código
  DAF, por las siglas en inglés de Data Access Façade) de entidades
  privadas y de entidades cuyas vistas (páginas) se encuentran en el
  módulo Web de la aplicación empresarial de otro proyecto.

- Nuevo método **setDisablePrivateAndOtherContextEntitiesFwsCodeGen**
  para inhabilitar la generación de código FWS (Façade Web Service) de
  entidades privadas y de entidades cuyas vistas (páginas) se encuentran
  en el módulo Web de la aplicación empresarial de otro proyecto.

- Nuevo método **setMultiApplication** para especificar si el proyecto
  generado puede utilizar, o no, vistas (páginas) del módulo Web de
  aplicaciones empresariales de otros proyectos.

- Nuevo método **setGoogleRecaptchaSecretKey** para especificar la
  *clave secreta* de los proyectos que utilizan Google reCAPTCHA v2.

- Nuevo método **setGoogleRecaptchaSiteKey** para especificar la *clave
  de sitio* de los proyectos que utilizan Google reCAPTCHA v2.

- Nuevo elemento **autoComplete** en la anotación **StringField** para
  especificar si los campos de entrada de la propiedad o parámetro deben
  tener habilitado, o no, el autocompletado. Cuando el usuario comienza
  a escribir en un campo que tiene habilitado el autocompletado, el
  navegador debe mostrar y permitir seleccionar alguno de los valores
  escritos anteriormente.

- Nuevo método **setProjectAssignNewPasswordEnabled** para especificar
  si el proyecto generado debe tener habilitada, o no, la función de
  asignación de contraseñas de usuario.

- Nuevo método **setProjectChangeForgottenPasswordEnabled** para
  especificar si el proyecto generado debe tener habilitada, o no, la
  función de cambio de contraseñas olvidadas.

- Nuevo método **setProjectChangeForgottenPasswordTimeout** para
  especificar el tiempo de espera, expresado en minutos, de la función
  de cambio de contraseñas olvidadas. El tiempo de espera predeterminado
  es de 15 minutos.

- Nuevo método **setProjectChangeOwnPasswordEnabled** para especificar
  si el proyecto generado debe tener habilitada, o no, la función de
  cambio de contraseña del propio usuario.

- Nuevas reglas para la anotación **StringField**: si la propiedad o
  parámetro permite el uso del formato de texto enriquecido (RTF),
  entonces tendrá longitud *ilimitada*.

### Versión 4.8

La versión 4.8 ofrece numerosas correcciones y mejoras, entre las que
destacan:

- Soporte para la versión 6.20 de JasperReports.

- Nuevo campo **permanentlyDisabled** en la clase **JobSchedule** para
  especificar si el temporizador para la ejecución calendarizada de un
  proceso de negocio está, o no, deshabilitado permanentemente. Su valor
  predeterminado es `false`.

- Nuevos métodos **setDefaultMenuOptionLabel** y
  **setLocalizedMenuOptionLabel** para establecer la etiqueta
  personalizada de la opción de menú de las vistas (páginas) de la
  entidad.

- Nuevo método **setThemeDialogPosition** para establecer la posición
  inicial de diálogos dinámicos.

- Nuevos métodos **setThemeDialogWidthSubtrahend** y
  **setThemeDialogHeightSubtrahend** para establecer el tamaño de
  diálogos dinámicos.

- Nuevos métodos **setCSVSeparator**, **setCSVQuote**, **setCSVEscape**,
  **setCSVLineEnd** y **setCSVNullValue**, para configurar parámetros de
  procesos de exportación e importación de archivos CSV.

- Nuevo elemento **viewSequence** en las anotaciones **ManyToOne** y
  **OneToOne**, para especificar la posición relativa en la que se
  muestran las vistas (páginas) Maestro/Detalle de la entidad.

- Nuevo método **setRemoveHeadingPropertyArray** para especificar el
  conjunto de propiedades que se deben excluir del encabezado del
  Maestro en las vistas (páginas) Maestro/Detalle.

- Nuevo método **setRemoveHeadingPropertyNotInArray** para especificar
  el conjunto de propiedades que no se deben excluir del encabezado del
  Maestro en las vistas (páginas) Maestro/Detalle.

- Nuevo elemento **masterHeadingSnippet** en la anotación
  **PropertyField**, para especificar la ruta y el nombre del snippet de
  la propiedad en el encabezado del Maestro en las vistas (páginas)
  Maestro/Detalle.

- Nuevos elementos **readingViewAboveDetailSnippet**,
  **readingViewBelowDetailSnippet**, **writingViewAboveDetailSnippet** y
  **writingViewBelowDetailSnippet**, en la anotación
  **EntityDetailView**, para especificar la ruta y el nombre de los
  snippets ubicados encima y debajo del detalle en las vistas (páginas)
  de consulta y/o registro detallado la entidad.

- Nuevos elementos **readingViewAboveTableSnippet**,
  **readingViewBelowTableSnippet**, **writingViewAboveTableSnippet** y
  **writingViewBelowTableSnippet**, en la anotación **EntityTableView**,
  para especificar la ruta y el nombre de los snippets ubicados encima y
  debajo de la tabla en las vistas (páginas) de consulta y/o registro
  tabular la entidad.

- Nuevos elementos **readingViewAboveTreeSnippet**,
  **readingViewBelowTreeSnippet**, **writingViewAboveTreeSnippet** y
  **writingViewBelowTreeSnippet**, en la anotación **EntityTreeView**,
  para especificar la ruta y el nombre de los snippets ubicados encima y
  debajo del árbol en las vistas (páginas) de consulta y/o registro
  jerárquico la entidad.

- Nuevos objetos predefinidos de la clase **ImageFile** para configurar
  la sustitución de archivos de imágenes predefinidos.

- Nuevo método **setConfirmationIconClass**, para especificar la clase
  del icono de confirmación de las operaciones de negocio.

- Nuevo elemento **onsuccess** en la anotación
  **ConstructionOperationClass**, para especificar la acción que se debe
  llevar a cabo al finalizar la operación, cuando ésta se ejecuta con
  éxito.

### Versión 4.9

La versión 4.9 ofrece correcciones y mejoras, entre las que destacan:

- Nuevos elementos en la anotación **ManyToOne**, para especificar la
  ruta y el nombre de snippets de la referencia en el encabezado del
  Maestro en las vistas (páginas) Maestro/Detalle:

  - **aboveMasterHeadingSnippet**

  - **belowMasterHeadingSnippet**

  - **insideMasterHeadingSnippet**

- Nueva anotación **EntityMasterView**, para especificar la ruta y el
  nombre de snippets de la entidad en el encabezado del Maestro en las
  vistas (páginas) Maestro/Detalle.

- Nuevo elemento **menu** en la anotación **OneToOne** para especificar
  si las vistas (páginas) Maestro/Detalle generadas deben ser accesibles
  desde el menú de contexto de la entidad.

- Nuevo elemento **inlineHelp** en las anotaciones
  **EntityCollectionField**, **PropertyField** y **ParameterField**,
  para establecer el tipo de ayuda en línea predeterminado de
  colecciones y propiedades de entidades, y de parámetros de
  operaciones, respectivamente.

- Nuevo método **setDefaultInlineHelpType** para para establecer el tipo
  de ayuda en línea predeterminado de los artefactos del proyecto, tales
  como colecciones y propiedades de entidades, parámetros de
  operaciones, etc.

- Nuevo elemento **descending** en la anotación
  **EntityReferenceSearch**, para especificar si las opciones de la
  lista desplegable o del grupo de botones de radio se muestran
  ordenadas de forma descendente. Su valor predeterminado es false
  (orden ascendente).

- Nuevo atributo extraordinario de proyecto maestro,
  **DATA_TABLE_SHOW_GRID_LINES**, para establecer si las páginas de
  presentación tabular de la interfaz gráfica de la aplicación generada
  deben mostrar los bordes de las celdas de la tabla. El valor
  predeterminado es false.

- Nuevo atributo extraordinario de proyecto maestro,
  **DATA_TABLE_SHOW_STRIPED_ROWS**, para establecer si las páginas de
  presentación tabular de la interfaz gráfica de la aplicación generada
  deben alternar el color de fondo de las filas de la tabla para separar
  visualmente el contenido. El valor predeterminado es false.

- Nuevo atributo extraordinario de proyecto maestro,
  **DATA_TABLE_SIZE**, para establecer el tamaño de las filas de la
  tabla en las páginas de presentación tabular de la interfaz gráfica de
  la aplicación generada. El valor predeterminado es MEDIUM.

### Versión 5.0

La versión 5.0 ofrece numerosas correcciones y mejoras, entre las que
destacan:

- Soporte para la versión 17 de Java.

  - **A partir de esta versión, los meta‑proyectos requieren JDK 17.**

  - Dependiendo de la configuración del meta‑proyecto, los proyectos
    generados requieren JDK 1.8, JDK 11 o JDK 17.

- Soporte para la versión 16 de PostgreSQL.

- Soporte para la plataforma Jakarta EE 10:

  - Soporte para la versión 7 de GlassFish.

  - Soporte para la versión 29 de WildFly.

- Soporte para la versión 13 de PrimeFaces.

- Nuevo elemento **quickFilter** en la anotación **EntityTableView**,
  para especificar si las vistas generadas incluyen, o no, un snippet
  para suministrar criterios de búsqueda para la consulta (como, por
  ejemplo, el snippet genérico `Constants.QUICK_FILTER_SNIPPET`).

- Nueva opción NO_ACTION para el elemento **onload** de la anotación
  **EntitySelectOperation**, para no consultar ni solicitar criterios de
  búsqueda al comenzar las vistas de consulta y registro. La opción
  NO_ACTION suele utilizarse si la vista incluye un snippet para
  suministrar criterios de búsqueda para la consulta.

- Nuevo método **setProjectFilterSnippetPath**, para establecer la ruta
  del snippet para suministrar criterios de búsqueda en las vistas de
  las entidades del proyecto maestro.

- Nuevos elementos en la anotación **EntityCollectionField**:

  - **readingViewRowActionSnippet**, para especificar la ruta y el
    nombre del snippet de la columna de botones de acción de las filas
    de la colección en vistas de consulta.

  - **readingViewRowStatusSnippet**, para especificar la ruta y el
    nombre del snippet de la columna de iconos de estado de las filas de
    la colección en vistas de consulta.

  - **readingViewRowNumberSnippet**, para especificar la ruta y el
    nombre del snippet de la columna de números de secuencia de las
    filas de la colección en vistas de consulta.

  - **writingViewRowActionSnippet**, para especificar la ruta y el
    nombre del snippet de la columna de botones de acción de las filas
    de la colección en vistas de registro.

  - **writingViewRowStatusSnippet**, para especificar la ruta y el
    nombre del snippet de la columna de iconos de estado de las filas de
    la colección en vistas de registro.

  - **writingViewRowNumberSnippet**, para especificar la ruta y el
    nombre del snippet de la columna de números de secuencia de las
    filas de la colección en vistas de registro.

- Nuevos elementos en la anotación **EntityTableView**:

  - **readingViewRowActionSnippet**, para especificar la ruta y el
    nombre del snippet de la columna de botones de acción de las filas
    de la tabla en vistas de consulta.

  - **readingViewRowStatusSnippet**, para especificar la ruta y el
    nombre del snippet de la columna de iconos de estado de las filas de
    la tabla en vistas de consulta.

  - **readingViewRowNumberSnippet**, para especificar la ruta y el
    nombre del snippet de la columna de números de secuencia de las
    filas de la tabla en vistas de consulta.

  - **writingViewRowActionSnippet**, para especificar la ruta y el
    nombre del snippet de la columna de botones de acción de las filas
    de la tabla en vistas de registro.

  - **writingViewRowStatusSnippet**, para especificar la ruta y el
    nombre del snippet de la columna de iconos de estado de las filas de
    la tabla en vistas de registro.

  - **writingViewRowNumberSnippet**, para especificar la ruta y el
    nombre del snippet de la columna de números de secuencia de las
    filas de la tabla en vistas de registro.

- Nuevo atributo extraordinario de proyecto maestro,
  **TASK_MAIL_ADDRESS**, para establecer la dirección de correo
  electrónico a la que el gestor de tareas debe enviar los mensajes
  cuando no sea posible determinar una dirección de correo válida para
  los mensajes de una tarea.

- Nuevo atributo extraordinario de proyecto maestro,
  **LOGIN_NOTIFICATION**, para especificar si la aplicación debe enviar,
  o no, una notificación al usuario cada vez que se da inicio a una
  sesión de trabajo con su código de usuario.

- Nuevo atributo extraordinario de proyecto maestro,
  **INVALID_LOGIN_NOTIFICATION**, para especificar si la aplicación debe
  enviar, o no, una notificación al usuario cada vez que se detecta un
  intento fallido de inicio de sesión de trabajo con su código de
  usuario.

- Nuevo método **setProjectChangeOwnEmailEnabled** para especificar si
  el proyecto generado debe tener habilitada, o no, la función de cambio
  de correos electrónicos del propio usuario.

- Nuevo elemento **pathTemplate** en la anotación **FileReference**,
  para especificar la plantilla de ruta de los archivos cargados en el
  servidor de aplicaciones.

- Nuevo elemento **undoLimit** en la anotación **FileReference**, para
  especificar el número máximo de veces que se puede eliminar y volver a
  cargar los archivos en una misma operación.

- Nuevo elemento **virusScan** en la anotación **FileReference**, para
  especificar si la operación de carga debe, o no, escanear los archivos
  cargados.

- Nuevos métodos para agregar atributos al meta-proyecto:

  - **addPageAbstractAttribute**

  - **addPageHelpEmbeddedDocumentAttribute**

  - **addPageHelpFileNameAttribute**

  - **addWebContextParameter**

  - **addWebApiContextParameter**

- Nuevo método **setHappyPath** para especificar la secuencia de estados
  de la entidad que están en el *camino feliz*.

- Nuevo método **setHappyPathDisplaySpots** para establecer los puntos
  donde la interfaz de usuario muestra el *camino feliz* de la entidad.

- Nuevos métodos **setTransitionDate** y **setTransitionTimestamp** para
  expresiones que definen estados de la entidad, para especificar la
  propiedad que contiene la fecha, o la fecha y hora, de la transición
  para llegar al estado.

- Nuevo elemento **transitionUser** en la anotación **StateProperty**
  para especificar el nombre de la propiedad donde se almacena la
  referencia al usuario que ejecutó la operación de negocio que produjo
  la última transición.

- Nuevo elemento **transitionDateTime** en la anotación
  **StateProperty** para especificar el nombre de la propiedad donde se
  almacena la fecha, o fecha y hora, de la última transición.

- Nuevo método **addToModuleMenu** para agregar la página especial al
  menú de uno o más módulos de la aplicación.

- Nuevo método **setStartOption** para establecer si la página especial
  puede, o no, ser utilizada por los usuarios como página de inicio.

- Nuevas clases de propiedades primitivas (extensiones de
  StringProperty):

  - **EmailAddressProperty**

  - **InternationalPhoneNumberProperty**

  - **InternationalSmartphoneNumberProperty**

  - **LocalPhoneNumberProperty**

  - **LocalSmartphoneNumberProperty**

- Nuevas clases de parámetros primitivos (extensiones de
  StringParameter):

  - **EmailAddressParameter**

  - **InternationalPhoneNumberParameter**

  - **InternationalSmartphoneNumberParameter**

  - **LocalPhoneNumberParameter**

  - **LocalSmartphoneNumberParameter**

#### ADVERTENCIAS

- A partir de esta versión, los meta‑proyectos requieren JDK 17.
  Dependiendo de la configuración del meta‑proyecto, los proyectos
  generados requieren JDK 1.8, JDK 11 o JDK 17.

- El soporte para JDK 1.8 será eliminado en la versión 6.0 de la
  plataforma **jee2**.

- El soporte para Java EE 8 y, por lo tanto, para GlassFish 5.1 y
  WildFly 26, o anterior, será eliminado en la versión 6.0 de la
  plataforma **jee2**.

- Los layout de páginas Web generados ya no utilizan Primefaces
  Extensions y, por lo tanto, esas dependencias ya no son agregadas
  automáticamente. Si sus proyectos requieren Primefaces Extensions, las
  dependencias necesarias deberán ser agregadas utilizando el método
  **addProjectDependency**.

- La versión 13 de PrimeFaces ya no es compatible con el navegador
  Internet Explorer de Microsoft.

- Si se han agregado snippets con componentes de PrimeFaces a sus
  aplicaciones, lea la [guía de migración de
  PrimeFaces](https://primefaces.github.io/primefaces/13_0_0/#/../migrationguide/13_0_0)
  y asegúrese de que los componentes utilizados en esos snippets no
  hayan sido eliminados y no tengan cambios que afecten negativamente
  sus aplicaciones.

- Si se han agregado temas premium de PrimeFaces a sus aplicaciones,
  asegúrese de utilizar el tema correspondiente a la plataforma del
  servidor de aplicaciones: Java EE 8 o Jakarta EE 10. Los proyectos
  generados para Jakarta EE 10 que incluyen temas premium para Java EE 8
  no funcionan correctamente.

### Versión 5.1

La versión 5.1 ofrece numerosas correcciones y mejoras, entre las que
destacan:

- Soporte para la versión 6.21 de JasperReports.

- Nuevo elemento **createViaAPI** en la anotación **PropertyField** para
  especificar si la propiedad es, o no, requerida por la operación
  insert del API REST de la aplicación.

- Nuevo elemento **updateViaAPI** en la anotación **PropertyField** para
  especificar si la propiedad es, o no, requerida por la operación
  update del API REST de la aplicación.

- Nuevo elemento **responsiveMode** en la anotación **EntityTableView**
  para especificar el modo responsive de la tabla. De manera
  predeterminada las tablas no son responsive.

- Nuevo elemento **responsivePriority** en la anotación
  **PropertyField** para especificar la prioridad de la columna
  correspondiente a la propiedad en las vistas (páginas) de consulta y
  registro tabular, cuando el modo responsive de la tabla es PRIORITY.

- Nueva firma del método **setDeleteFilter**, para especificar si el
  filtro de selección de la operación delete que se implementa en las
  vistas también se implementa en el trigger before delete de la tabla
  de la base de datos que corresponde a la entidad.

- Nueva firma del método **setUpdateFilter**, para especificar si el
  filtro de selección de la operación update que se implementa en las
  vistas también se implementa en el trigger before update de la tabla
  de la base de datos que corresponde a la entidad.

- Nueva anotación **BinaryField** para establecer atributos de
  propiedades **BinaryProperty**.

- Nuevo elemento **displayLength** en la anotación **StringProperty**
  para especificar la cantidad de caracteres que se utiliza para
  calcular el tamaño del componente correspondiente a la propiedad o
  parámetro en las vistas (páginas) de la aplicación.

- Nuevo elemento **KNOB** en la enumeración **NumericFieldType**, para
  especificar el uso de botones giratorios (knobs) para números enteros
  (propiedades ByteProperty, ShortProperty e IntegerProperty o
  parámetros ByteParameter, ShortParameter e IntegerParameter), en la
  anotación **NumericField**. Nuevo elemento **step** en la anotación
  **NumericField**, para especificar el incremento de los botones
  giratorios.

- Nuevo elemento **filterType** en la anotación
  **EntityReferenceDisplay**, para especificar el tipo de componente que
  será utilizado para filtrar las filas visibles en las vistas (páginas)
  de presentación tabular.

- Nuevo método **concatenate** para propiedades **StringProperty** y
  parámetros **StringParameter**. A diferencia de los métodos
  **concat**, los métodos **concatenate** devuelven nulo si alguno de
  los argumentos es nulo.

- Nuevo método **setMissingInstanceQuickAddingMasterOverride** para
  establecer el maestro que debe utilizar para construir el filtro de la
  función Adición Rápida.

- Nuevos métodos **setDefaultColumnHeader** y
  **setLocalizedColumnHeader** para establecer el encabezado de columna
  de las propiedades de una entidad.

#### ADVERTENCIAS

- A partir de esta versión, el ancho predeterminado de la imagen
  **welcomePageBanner**, es de 200 pixeles. Anteriormente era de 250.
  Los atributos de ésta y otras imágenes se pueden establecer como se
  describe en la sección [Agregar archivos de imágenes para sustituir
  los
  generados](#agregar-archivos-de-imágenes-para-sustituir-los-generados.)
  del Apéndice 5.

### Versión 5.2

La versión 5.2 ofrece numerosas correcciones y mejoras, casi en su
totalidad en las plantillas de los componentes de la interfaz Web, para
dar a los servicios y módulos genéricos de la aplicación una interfaz
responsive.

Para meta‑programación se agregó:

- Nuevo método **setTableResponsiveMode**, para establecer el modo
  responsive de las vistas (páginas) de consulta y/o registro tabular de
  la entidad. Este método cumple la misma función que el elemento
  **responsiveMode** de la anotación **EntityTableView**, introducido en
  la versión 5.1.

- Nuevo método **setDefaultEntityTableViewResponsiveMode**, para
  establecer el modo responsive predeterminado de las vistas (páginas)
  de consulta y/o registro tabular del proyecto.

### Versión 5.3

La versión 5.3 ofrece numerosas correcciones y mejoras, entre las que
destacan:

- Nuevo elemento **fetch** en la anotación **StringField**, para
  especificar la estrategia para obtener datos de la base de datos,
  específicamente, si la operación de consulta obtiene el valor de la
  propiedad simultáneamente con el resto de las propiedades de la
  entidad o posteriormente, por demanda. Este elemento solo aplica si la
  longitud de la propiedad es *ilimitada*, es decir, su **maxLength** es
  0.

- Nuevo método **setFetchType** para establecer la estrategia para
  obtener datos de la base de datos. Este método solo aplica si la
  meta‑propiedad es **BinaryProperty**, o si es **StringProperty** con
  longitud *ilimitada*, es decir, su **maxLength** es 0.

- Nuevo elemento AUTO en la enumeración **TableResponsiveMode**, para
  establecer el modo responsive de las vistas (páginas) de consulta y/o
  registro tabular de la entidad. Al igual que el elemento PRIORITY
  introducido en la versión 5.1, el elemento AUTO se utiliza para
  mostrar las columnas de la tabla dependiendo de su prioridad, según el
  tamaño de la pantalla; a diferencia del elemento PRIORITY,
  especificando AUTO la prioridad de las columnas se determina de manera
  automática, pero conservando las prioridades establecidas manualmente,
  mediante el elemento **responsivePriority** de las anotaciones
  **PropertyField**.

- Nuevo método **setPublicView** de la clase **SpecialPage**, para
  establecer si la página especial es, o no, pública; es decir, si la
  página puede, o no, ser utilizada por todos los usuarios del sistema,
  aun cuando no tengan autorización explícita para hacerlo. Su valor
  predeterminado es `false`. La página **Mapa del Sitio** es la única de
  las páginas especiales generadas que es pública y puede ser utilizada
  por cualquier usuario como página de inicio.

- Nuevo método **setPlantUMLEnabled**, para especificar si el proyecto
  generado incluye, o no, componentes para generar diagramas UML. El
  valor predeterminado de esta propiedad es true (si se incluyen
  componentes para generar diagramas UML). De los componentes generados,
  solo la página **Mapa del Sitio** utiliza diagramas UML.

- Nuevo método **setNullsNotDistinct**, para definir la forma en la que
  se deben manejar los valores nulos en restricciones e índices únicos.

- Nuevo método **setDatabaseConnection**, para establecer el objeto para
  conexión a la base de datos en la que se encuentra la tabla
  correspondiente a la entidad, lo cual solo es necesario si la tabla no
  está definida en la base de datos del proyecto. Con esta versión se
  pueden establecer conexiones a bases de datos Oracle, PostgreSQL y
  MariaDB.

- Nuevo método **addWebApplication**, para agregar una aplicación a la
  lista de aplicaciones Web del proyecto. Por lo general, en todo
  proyecto se genera automáticamente una sola aplicación Web; esté
  método permite agregar aplicaciones adicionales y, por lo tanto, suele
  utilizarse solamente en proyectos maestros que generan una base de
  datos compartida por múltiples aplicaciones.

- Nuevo método **setRoleWebAppDissociationAllowed**, para especificar si
  se deben incluir componentes que permitan disociar roles y
  aplicaciones Web en el módulo de Control de Acceso del proyecto
  generado. De manera predeterminada, todos los roles están asociados
  con todas las aplicaciones. Si hubiese roles que no deban ser
  utilizados por algunas aplicaciones, sería necesario disociar esos
  roles de esas aplicaciones. Por lo general, este método se utiliza
  solamente en proyectos maestros que generan un módulo de Control de
  Acceso compartido por múltiples aplicaciones.

- Nuevo campo **CONTENT_ROOT_SUBDIR** en los proyectos maestros para
  agregar la variable de ambiente que define el nombre del subdirectorio
  en el directorio de contenido estático de la aplicación. El nombre
  predeterminado del subdirectorio es el alias del proyecto.

### Versión 6.0

La versión 6.0 ofrece numerosas correcciones y mejoras, entre las que
destacan:

- Soporte para la versión 21 de Java.

- Soporte para la versión 17 de PostgreSQL.

- Soporte para la plataforma Jakarta EE 10:

  - Soporte para la versión 7 de GlassFish.

  - Soporte para la versión 34 de WildFly.

- Soporte para la versión 14 de PrimeFaces.

- Soporte para la versión 7 de JasperReports. Se mantiene el soporte
  para la versión 6.21.4 y ésta es la versión predeterminada. La versión
  a utilizar se puede establecer mediante la propiedad
  `environment.variable.jasperreports.version` del archivo
  `private.properties` de los meta-proyectos; también mediante el método
  [putEnvironmentVariable](meta-programacion-proyectos#método-putenvironmentvariable).

- Nuevos campos predefinidos en los proyectos maestros para agregar
  variables de ambiente:

  - **VERSION_JASPERREPORTS**: versión de JasperReports.

  - **JASPERREPORTS_DATA_ADAPTER**: ruta del archivo .`jrdax` que
    contiene la definición del adaptador de datos predeterminado,
    relativa a la raíz del proyecto Jaspersoft Studio.

- Nuevo método [setGoogleSignInEnabled](meta-programacion-proyectos#método-setgooglesigninenabled)
  para especificar si el proyecto generado permite, o no, el acceso con
  Google.

- Nuevo método
  [setGoogleCloudStorageEnabled](meta-programacion-proyectos#método-setgooglecloudstorageenabled)
  para especificar si el proyecto generado permite, o no, almacenar
  archivos en Google Cloud Storage.

- Nuevo método
  [setGoogleCloudStorageBucket](meta-programacion-proyectos#método-setgooglecloudstoragebucket)
  para especificar el nombre del bucket de Google Cloud Storage de su
  proyecto.

- Nuevo elemento **rootLimit** en la anotación
  [EntityTreeView](meta-programacion-entidades-parte-1#anotación-entitytreeview) para especificar el máximo
  número de nodos raíz (sin nodo superior) que muestran las vistas
  (páginas) de consulta y/o registro jerárquico.

- Nuevo elemento **branchLimit** en la anotación
  [EntityTreeView](meta-programacion-entidades-parte-1#anotación-entitytreeview) para especificar el máximo
  número de nodos por rama que muestran las vistas (páginas) de consulta
  y/o registro jerárquico.

- Nuevos elementos en la anotación
  [EntityCollectionField](meta-programacion-entidades-parte-3#anotación-entitycollectionfield):

  - **afterReadingSnippet**, para especificar la ruta y el nombre del
    snippet que se encuentra después de la colección de lectura en
    vistas (páginas) de consulta y registro.

  - **afterWritingSnippet**, para especificar la ruta y el nombre del
    snippet que se encuentra después de la colección de escritura en
    vistas (páginas) de registro.

  - **beforeReadingSnippet**, para especificar la ruta y el nombre del
    snippet que se encuentra antes de la colección de lectura en vistas
    (páginas) de consulta y registro.

  - **beforeWritingSnippet**, para especificar la ruta y el nombre del
    snippet que se encuentra antes de la colección de escritura en
    vistas (páginas) de registro.

- Nuevo [atributo extraordinario para los proyectos
  maestros](meta-programacion-proyectos#atributos-extraordinarios-predefinidos-para-los-proyectos-maestros)

  - **ALLOW_OPEN_PROCESSING_CONSOLE_AS_DIALOG**, para establecer si la
    interfaz gráfica de la aplicación generada puede abrir las consolas
    de procesamiento como un diálogo cuando sea oportuno. El valor
    predeterminado es true.

- Nuevo elemento **dialogSize** en la anotación
  [OperationClass](meta-programacion-operaciones#anotación-operationclass), para especificar el
  tamaño de la ventana emergente para ejecutar la operación, cuando se
  abre la consola de procesamiento como un diálogo.

- Nuevos elementos **aboutStepCreatableFields** y
  **aboutStepUpdatableFields** en la anotación
  [EntityWarnings](meta-programacion-entidades-parte-1#anotación-entitywarnings) para especificar si se
  debe, o no, emitir mensajes de advertencia acerca pasos del asistente
  (wizard) de la entidad sin campos habilitados al agregar o modificar,
  respectivamente.

- Nuevo campo booleano `smsNumber`, y sus correspondientes métodos get y
  set, en la clase **InternationalPhoneNumberProperty**, para definir si
  la interfaz de la aplicación generada permite, o no, usar el valor de
  las propiedades de esa clase para enviar mensajes de texto, siempre y
  cuando el proyecto generado tenga acceso a un servidor de mensajería
  de texto (SMS), como Twilio o Telemo SMS (vea los métodos
  [setProjectTextingEnabled](meta-programacion-proyectos#método-setprojecttextingenabled) y
  [setDefaultSMSProvider](meta-programacion-proyectos#método-setdefaultsmsprovider)).

- Los parámetros de operaciones para generar archivos e informes pueden
  ser validados agregando expresiones `Check` a la operación, tal como
  se ha venido haciendo con operaciones de procesos de negocio.

- Nuevo mecanismo para [establecer la visibilidad y la etiqueta de los
  botones de la barra de botones de
  acción](#establecer-la-visibilidad-y-la-etiqueta-de-los-botones-de-la-barra-de-botones-de-acción).

#### ADVERTENCIAS

- A partir de esta versión, los meta‑proyectos y los proyectos generados
  requieren JDK 21. Se eliminó el soporte para versiones anteriores.

- Si se han agregado snippets con componentes de PrimeFaces a sus
  aplicaciones, lea la [guía de migración de
  PrimeFaces](https://primefaces.github.io/primefaces/13_0_0/#/../migrationguide/13_0_0)
  y asegúrese de que los componentes utilizados en esos snippets no
  hayan sido eliminados y no tengan cambios que afecten negativamente
  sus aplicaciones.

- Algunos temas premium de PrimeFaces no son compatibles con la versión
  14 de PrimeFaces. Por ejemplo, los temas Freya y Serenity que utiliza
  el showcase; para poder continuar utilizando esos temas con la versión
  14, fue necesario agregar la clase `SearchExpressionFacade` en el
  paquete `org.primefaces.expression` del módulo web de la aplicación
  showcase102. A la fecha de esta publicación, PrimeFaces aún no ha
  liberado una versión de estos temas que sea compatible con la versión
  14.

- JasperReports versión 7 requiere Jackson 2.17. WildFly comenzó a
  utilizar Jackson 2.17 a partir de su versión 34. Por lo tanto,
  JasperReports versión 7 no es compatible con versiones de WildFly
  anteriores a la 34.

- Si al ejecutar las aplicaciones generadas se presentan problemas al
  visualizar archivos PDF, es posible que una extensión de visor de PDF
  esté interfiriendo con el visor integrado en el navegador. En este
  caso, se recomienda deshabilitar cualquier extensión de visor de PDF o
  habilitar la opción de descarga automática de archivos PDF en lugar de
  visualizarlos directamente en el navegador.

  - <u>Google Chrome</u>:

    - Para deshabilitar una extensión de visor de PDF, acceda a la
      configuración de Chrome a través de <chrome://extensions>, busque
      la extensión de visor de PDF instalada y desactívela.

    - Para habilitar la opción de descarga automática de archivos PDF,
      acceda a <chrome://settings/content/pdfDocuments> y active la
      opción "Descargar archivos PDF" (Download PDFs).

  - <u>Mozilla Firefox</u>:

    - Para deshabilitar una extensión de visor de PDF, acceda a la
      configuración de Firefox a través de <about:addons>, seleccione la
      sección de extensiones y desactive cualquier visor de PDF.

    - Para habilitar la opción de descarga automática de archivos PDF,
      acceda a través de <about:preferences#general>, en la sección
      “Aplicaciones” (Applications) busque "Portable Document Format
      (PDF)" en la lista y seleccione "Guardar archivo" (Save File).

### Versión 6.1

La versión 6.1 ofrece importantes correcciones y mejoras, casi en su
totalidad en las plantillas de los componentes de consulta, de los
servicios en la nube (Google reCAPTCHA, mensajería de texto, etc.) y de
la interfaz Web, incluyendo soporte para la versión 15 de PrimeFaces y
la versión 35 de WildFly.

Para meta‑programación se agregó:

- Nuevo elemento **columnFilter** en la anotación **PropertyField**,
  para especificar si una columna debe tener, o no, el componente para
  filtrar en la barra de títulos de la tabla.

- Nuevos [atributos extraordinarios para los proyectos
  maestros](meta-programacion-proyectos#atributos-extraordinarios-predefinidos-para-los-proyectos-maestros)

  - **BIG_SCREEN_DEVICE_ZOOM**, para establecer el nivel de zoom
    predeterminado de las páginas de la aplicación en dispositivos fijos
    y portátiles con pantalla grande (desktops, laptops, etc.). El valor
    predeterminado es 1, equivalente a 100%.

  - **SMALL_SCREEN_DEVICE_ZOOM**, para establecer el nivel de zoom
    predeterminado de las páginas de la aplicación en dispositivos
    móviles con pantalla pequeña (tablets, smartphones, etc.). El valor
    predeterminado es 0.75, equivalente a 75%.

#### ADVERTENCIAS

- Al momento de publicar este documento, los temas premium de PrimeFaces
  disponibles en [PrimeStore](https://www.primefaces.org/store/) aún no
  son compatibles con las versiones 14 y 15 de PrimeFaces.

- A partir de esta versión, los proyectos generados utilizan el cliente
  HTTP propio de Java en lugar del cliente de Apache HttpComponents y,
  por lo tanto, los correspondientes artefactos del grupo
  `org.apache.httpcomponents` ya no son agregados automáticamente como
  dependencias del proyecto. Si la refinación de su proyecto incluye
  componentes que dependen de esos artefactos, deberán ser agregados en
  el proyecto maestro, utilizando el método
  [addProjectDependency](meta-programacion-proyectos#método-addprojectdependency).

- Con esta versión se debe utilizar la librería de terceras partes 6.1.
  El archivo **third‑party‑6.1.zip** se puede descargar de Google Drive
  con [este
  hipervínculo](https://drive.google.com/file/d/1Ht195TPfz8okpI9nvxAQ8R3ztCA63JCg/view?usp=sharing).

### Versión 6.2

La versión 6.2 ofrece numerosas correcciones y mejoras, entre las que
destacan las nuevas funciones del Módulo de Control de Acceso:

- Definición de reglas para validar contraseñas:

  - Longitud mínima y máxima.

  - Número mínimo y máximo de dígitos, mayúsculas, minúsculas y
    caracteres especiales.

  - Número máximo de caracteres repetidos consecutivos.

  - Número máximo de caracteres consecutivos en secuencia alfabética o
    numérica.

  - Número máximo de caracteres consecutivos en secuencias comunes del
    teclado.

  - Límite inferior y superior del rango de números que puede tener una
    contraseña.

  - Prohibición de espacios, código del usuario y *substrings* del
    nombre de usuario.

  - Número de contraseñas anteriores que no se pueden reutilizar.

- Autenticación de dos fases (2FA, por las siglas en inglés de 2-Factor
  Authentication), mediante:

  - Códigos de acceso enviados por correo electrónico o mensajería de
    texto.

  - Códigos de acceso provistos por el app Google Authenticator en
    teléfonos inteligentes.

- Auditoría de inicios de sesión exitosos y/o fallidos.

- Notificación de inicios de sesión exitosos y/o fallidos por correo
  electrónico, SMS o ambos.

- Monitoreo de accesos anómalos y generación de mensajes de alerta y/o
  alarma por correo electrónico, SMS o ambos, para los siguientes
  eventos:

  - Fallos al iniciar sesión (primer factor) o al verificar la identidad
    (segundo factor).

  - Éxitos tras varios intentos fallidos.

  - Intentos de usuarios inactivos.

  - Intentos de usuarios desconocidos.

Para meta‑programación se agregó:

- [Definición de reglas para validar
  contraseñas](#definición-de-reglas-para-validar-contraseñas),
  descritas en el [apéndice
  5](#apéndice-5-refinación-de-aplicaciones-jee2).

- Nuevo método **setTwoFactorAuthenticationEnabled** para especificar si
  el proyecto generado permite, o no, la autenticación de dos fases.

- Nuevo método **setGoogleAuthenticatorEnabled** para especificar si el
  proyecto generado permite, o no, la autenticación de dos fases
  utilizando [Google
  Authenticator](https://support.google.com/accounts/answer/1066447?hl=es-419&co=GENIE.Platform%3DAndroid).

- Nuevo método **setTwoFactorVerificationTimeout** para especificar el
  tiempo de espera de la función de verificación de códigos para la
  autenticación de dos fases enviados por correo o SMS.

- Nuevo método **setAnomalousAccessMonitoringEnabled** para especificar
  si el proyecto generado tiene habilitado, o no, el monitoreo de
  accesos anómalos.

- Nuevo atributo extraordinario de proyecto maestro, **LOGIN_LOGGING**,
  para especificar si la aplicación debe grabar, o no, una pista de
  auditoría cada vez que se da inicio a una sesión de trabajo.

- Nuevo atributo extraordinario de proyecto maestro,
  **INVALID_LOGIN_LOGGING**, para especificar si la aplicación debe
  grabar, o no, una pista de auditoría cada vez que se detecta un
  intento fallido de inicio de sesión de trabajo.

- Nuevo método **setProjectChangeOwnPhoneEnabled** para especificar si
  el proyecto generado debe tener habilitada, o no, la función de cambio
  de números telefónicos del propio usuario.

- Nuevo elemento **hiddenWhenNull** en la anotación
  [PropertyField](meta-programacion-entidades-parte-2#anotación-propertyfield), para especificar si la
  propiedad se oculta, o no, al mostrar el resultado de la consulta en
  las vistas (páginas) de consulta y registro, cuando su valor es nulo.

- Nuevo elemento **hierarchicalKey** en la anotación
  [EntityClass](meta-programacion-entidades-parte-1#anotación-entityclass), para especificar la posición
  relativa de la entidad dentro de la jerarquía de clases a la que
  pertenece. Cuando no se especifica, su valor será el valor del
  discriminador de la entidad; por lo tanto, este elemento necesita
  establecerse solo en entidades abstractas, ya que éstas no tienen un
  valor de discriminador propio.

- Nuevos elementos en la anotación
  [EntityDocGen](meta-programacion-entidades-parte-1#anotación-entitydocgen), para especificar si los
  diagramas son, o no, personalizados:

  - **customMadeClassDiagram**

  - **customMadeStateDiagram**

  - **customMadeInsertActivityDiagram**

  - **customMadeUpdateActivityDiagram**

- Nuevos elementos **dialogWidth** y **dialogHeight** en la anotación
  [OperationClass](meta-programacion-operaciones#anotación-operationclass), para especificar el
  tamaño de la ventana emergente para ejecutar la operación, cuando se
  abre la consola de procesamiento como un diálogo.

- Nuevo elemento **autoProcess** en la anotación
  [FileReference](#anotación-filereference-1), para especificar si la
  operación de negocio que hace la carga debe, o no, ejecutarse
  automáticamente al cargar los archivos.

- Nuevo operador EVALUATE_PREDICATE, con su respectivo método
  **evaluate** para construir expresiones lógicas personalizadas.

- Nuevas firmas para los métodos **isIn**, **isNotIn**, **isNullOrIn**,
  **isNullOrNotIn** para propiedades alfanuméricas, numéricas y
  temporales.

- Nuevo elemento **disabledDays** en las anotaciones **DateField** y
  **TimestampField**, para especificar si el valor de la propiedad o
  parámetro puede ser, o no, cualquier día de la semana que no sea
  excluido por otro elemento de la anotación.

- Nuevo elemento **disabledDates** en las anotaciones **DateField** y
  **TimestampField**, para especificar si el valor de la propiedad o
  parámetro puede ser, o no, cualquier fecha que no sea excluida por
  otro elemento de la anotación.

- Nuevo atributo extraordinario de proyecto maestro,
  **CURRENT_SESSION_VALIDATION_ENABLED**, para especificar si las
  páginas web de la aplicación generada deben abortar si ya existe otra
  ventana abierta para la sesión actual.

#### ADVERTENCIAS

- Con esta versión se debe utilizar la librería de terceras partes 6.2.
  El archivo **third‑party‑6.2.zip** se puede descargar de Google Drive
  con [este
  hipervínculo](https://drive.google.com/file/d/12qLFiK-4PRUfJfg2EDCS5Jq13o_wKRRu/view?usp=sharing).

### Versión 6.3

La versión 6.3 ofrece numerosas correcciones y mejoras, entre las que
destacan:

- Soporte para la versión 18 de PostgreSQL.

- Soporte para la versión 38 de WildFly:

- [Implementación de operaciones de importación de archivos
  CSV](#implementación-de-operaciones-de-importación-de-archivos-csv).

- Nuevo servicio REST para la [Regeneración de
  Tokens](#regeneración-de-tokens).

- Definición de parámetros de operaciones de negocio para una URL o un
  documento incrustado, usando las anotaciones
  [UniformResourceLocator](#anotación-uniformresourcelocator-1) y
  [EmbeddedDocument](#anotación-embeddeddocument-1), respectivamente.

- Nuevas clases de parámetros extendidos,
  [GoogleCalendarParameter](#calendarios-de-google-calendar-1),
  [GoogleMapParameter](#mapas-de-google-maps-1) y
  [YouTubeParameter](#vídeos-de-youtube-1), para facilitar la definición
  de parámetros que contengan la definición de calendarios de Google
  Calendar, mapas de Google Maps y vídeos de YouTube, respectivamente.

- Nuevas clases de propiedades extendidas,
  [GoogleCalendarProperty](meta-programacion-operaciones#calendarios-de-google-calendar),
  [GoogleMapProperty](meta-programacion-operaciones#mapas-de-google-maps) y
  [YouTubeProperty](meta-programacion-operaciones#vídeos-de-youtube), para facilitar la definición de
  propiedades que contengan la definición de calendarios de Google
  Calendar, mapas de Google Maps y vídeos de YouTube, respectivamente.

- Nuevo componente para la [generación de mapas de Google
  Maps](#generación-de-mapas-de-google-maps).

- Nuevo elemento **personalizedAccess** en la anotación
  [OperationClass](meta-programacion-operaciones#anotación-operationclass) para especificar el tipo
  de control de acceso personalizado de la operación.

- Nuevo elemento **fileField** en la anotación
  [InstanceReference](meta-programacion-operaciones#anotación-instancereference) para especificar el
  nombre de la propiedad de la instancia donde se almacena la referencia
  al archivo generado por la operación.

- Nuevo elemento **bpi** en la anotación
  [EntityCodeGen](meta-programacion-entidades-parte-1#anotación-entitycodegen) para especificar si se
  genera, o no, una implementación personalizable del código BPL
  (Business Process Logic) para la entidad.

- Nuevo elemento **assistants** en la anotación
  [EntityCodeGen](meta-programacion-entidades-parte-1#anotación-entitycodegen) para especificar las clases
  de página de la entidad para las que se debe generar el asistente.

- Nuevo atributo extraordinario de proyecto maestro,
  **DISABLE_CSV_IMPORTER_GENERATION**, para inhabilitar la generación de
  código de importación de archivos CSV.

- Nuevo método
  [setPdfElectronicSignatureEnabled](meta-programacion-proyectos#método-setpdfelectronicsignatureenabledenabled)
  para especificar si se agrega, o no, una firma electrónica a los
  archivos PDF que producen las operaciones de negocio para generar
  informes.

- Nuevo método
  [setUrlHmacSignatureEnabled](meta-programacion-proyectos#método-seturlhmacsignatureenabled) para
  especificar si se agrega, o no, una firma HMAC a las URL para
  compartir los informes que producen las operaciones de negocio.

- Nuevo método
  [setUrlExpirationDateParameter](meta-programacion-operaciones#método-seturlexpirationdateparameter)
  para establecer el parámetro de la operación que corresponde a la
  fecha de expiración del URL del archivo del informe generado por la
  aplicación.

- Nuevo método
  [setRequestClientCertificateEnabled](meta-programacion-proyectos#método-setrequestclientcertificateenabled)
  para especificar si el servidor solicita (pero no exige) un
  certificado digital en el protocolo SSL.

- Nuevo método
  [setRequireClientCertificateEnabled](meta-programacion-proyectos#método-setrequireclientcertificateenabled)
  para especificar si el servidor exige un certificado digital en el
  protocolo SSL.

- Nuevo método
  [setValidClientCertificateSubFor2FAEnabled](meta-programacion-proyectos#método-setvalidclientcertificatesubfor2faenabled)
  para especificar si la aplicación puede omitir la segunda fase de
  autenticación (2FA) cuando se presentó un certificado digital válido.

- Nuevo método
  [setWebTransportGuarantee](meta-programacion-proyectos#método-setwebtransportguarantee) para
  especificar nivel de protección requerido para los datos durante la
  transmisión entre cliente y servidor que debe utilizar el módulo Web
  del proyecto generado.

- Nuevo método
  [setWebApiTransportGuarantee](meta-programacion-proyectos#método-setwebapitransportguarantee)
  para especificar el nivel de protección requerido para los datos
  durante la transmisión entre cliente y servidor que debe utilizar el
  módulo Web API del proyecto generado.

- Nuevos métodos [setWebTokenAuthMethod](meta-programacion-proyectos#método-getwebtokenauthmethod)
  y [setWebApiTokenAuthMethod](meta-programacion-proyectos#método-getwebapitokenauthmethod) para
  establecer el mecanismo de autenticación que utiliza el módulo Web y
  el módulo Web API del proyecto para generar tokens JWT.

- Nueva anotación [PasswordField](meta-programacion-operaciones#anotación-passwordfield) para definir
  parámetros y propiedades de contraseñas.

- Nueva sobrecarga del método **setInitialValue(ListOptionsReference)**
  para establecer el valor inicial de parámetros y propiedades que
  referencian una entidad, y cuyo valor se busca mediante una lista
  desplegable (drop-down list) o un grupo de botones de radio (radio
  buttons).

- Nuevo método
  [setDubiousKeyFieldsWarningEnabled](meta-programacion-entidades-parte-3#método-setdubiouskeyfieldswarningenabled)
  para definir si se debe, o no, emitir un mensaje de advertencia cuando
  una clave tiene campos considerados dudosos.

- El valor predeterminado del elemento
  **defaultEntityTableViewResponsiveMode** de los proyectos maestros,
  establecido mediante el método
  **setDefaultEntityTableViewResponsiveMode**, cambió de NONE a AUTO.

#### ADVERTENCIAS

- Con esta versión se debe utilizar la librería de terceras partes 6.3.
  El archivo **third‑party‑6.3.zip** se puede descargar de Google Drive
  con [este
  hipervínculo](https://drive.google.com/file/d/1JNbg28G1nmjhgxi0aqSbF1lS6yHrQipd/view?usp=sharing).

- El tipo de dato del elemento **descending** de la anotación
  **EntityReferenceSearch** cambió de `boolean` a `Kleenean`. <u>Este
  cambio provocará errores de compilación en los meta-proyectos que
  actualmente utilizan este elemento</u>. A partir de ahora, en lugar de
  usar `true` o `false`, debe usarse `Kleenean.TRUE` o `Kleenean.FALSE`,
  respectivamente.

- La anotación [PasswordField](meta-programacion-operaciones#anotación-passwordfield) sustituye al
  atributo **password** de las anotaciones **ParameterField** y
  **PropertyField**, el cual ha sido etiquetado como obsoleto
  (Deprecated) y ya no debe utilizarse. Por ahora no se elimina, para
  mantener la compatibilidad con versiones anteriores, pero será
  eliminado en una próxima versión.

### Versión 6.4

La versión 6.4 ofrece numerosas correcciones y mejoras, entre las que
destacan:

- Soporte para la versión 39 de WildFly.

- Nuevos métodos para especificar la política del acceso con Google a
  nivel de módulo:

  - [setWebGoogleSignIn](meta-programacion-proyectos#método-setwebgooglesignin)

  - [setWebApiGoogleSignIn](meta-programacion-proyectos#método-setwebapigooglesignin)

- Nuevo campo **settings** en la clase **ImportarArchivoCSV** para
  definir el formato de fechas y/u horas y números de las [operaciones
  de importación de archivos
  CSV](#implementación-de-operaciones-de-importación-de-archivos-csv).

- Nuevo método
  [setAddOrderByToEntityViews](meta-programacion-proyectos#método-setaddorderbytoentityviews) para
  establecer si el criterio de ordenamiento de las operaciones select,
  export y report de las vistas (páginas) de consulta y/o registro de la
  entidad debe ser, o no, agregado a la definición (DDL) de las vistas
  (SQL) utilizadas por las páginas de la entidad. El valor
  predeterminado de este atributo es `false`.

- Nuevo método
  [setClientCertificateLoggingEnabled](meta-programacion-proyectos#método-setclientcertificateloggingenabled)
  para especificar si la aplicación puede omitir la segunda fase de
  autenticación (2FA) cuando se presentó un certificado digital válido.

- Nuevo método
  [setProjectChangeOwnCalendarEnabled](meta-programacion-proyectos#método-setprojectchangeowncalendarenabled)
  para especificar si el proyecto generado debe tener habilitada, o no,
  la función de cambio de calendario del propio usuario.

- Nuevo método
  [setProjectPasskeyLoginEnabled](meta-programacion-proyectos#método-setprojectpasskeyloginenabled)
  para especificar si el proyecto generado debe tener habilitada, o no,
  la función de autenticación con passkeys.

- Nuevo método
  [setProjectChangeOwnPasskeyEnabled](meta-programacion-proyectos#método-setprojectchangeownpasskeyenabled)
  para especificar si el proyecto generado debe tener habilitada, o no,
  la función de registro de passkeys del propio usuario.

- Nuevo atributo extraordinario de proyecto maestro,
  **TOGGLE_PASSWORD_ALLOWED**, para especificar si la interfaz gráfica
  de la aplicación puede utilizar íconos para mostrar u ocultar el valor
  de los campos de contraseña en texto plano. Su valor por omisión es
  `true`.

- Nueva anotación [EntityHooks](meta-programacion-entidades-parte-1#anotación-entityhooks) para configurar
  la generación de métodos de intercepción (hooks) en los componentes de
  la capa de persistencia (Facades) de la entidad. Estos métodos
  permiten la ejecución de lógica técnica o de preparación mediante
  interceptores de Jakarta EE antes de las operaciones de base de datos.

- Nueva instancia **nativeProcessMonitorSchedule** de la clase
  **JobSchedule** para definir el horario de ejecución del [monitor de
  procesos nativos](#monitor-de-procesos-nativos) en el método
  **configureGenerator** del proyecto maestro.

- Se agregaron plantillas de informes para JasperReports versión 7, que
  pueden ser utilizadas por el *Asistente* para nuevos informes de
  Jaspersoft Studio versión 7. Estas plantillas se generan en el
  subdirectorio
  <u>/source/development/resources/reporting/jasper/studio/templates/7</u>
  del proyecto generado.

- Nueva función [AutoPreserve](meta-programacion-proyectos#autopreserve) para evitar la
  sobreescritura de los archivos generados cuando su nuevo contenido sea
  equivalente al del archivo existente.

Además, la versión 6.4 incorpora importantes correcciones y mejoras en
las plantillas de componentes del Módulo de Control de Acceso, los
servicios Web y del [Gestor Contextual de Certificados de
Cliente](#apéndice-7-gestor-contextual-de-certificados-de-cliente).

#### ADVERTENCIAS

- Con esta versión se debe utilizar la librería de terceras partes 6.4.
  El archivo **third‑party‑6.4.zip** se puede descargar de Google Drive
  con [este
  hipervínculo](https://drive.google.com/file/d/19ll8pdUlcDUA-tKjivGjH9rn5zGisN41/view?usp=sharing).

- El módulo de Control de Acceso de esta versión incorpora un mecanismo
  de protección de la tabla **usuario** que permite las inserciones de
  filas y las actualizaciones de las columnas que definen la identidad,
  los canales de comunicación y recuperación y los privilegios
  especiales del usuario solo a través de la interfaz Web de las
  aplicaciones generadas. En consecuencia, el uso de herramientas de
  gestión de bases de datos tales como DBeaver, SQL Developer, pgAdmin,
  etc., requiere la desactivación de los disparadores `BEFORE INSERT`
  y/o `BEFORE UPDATE`, y su posterior reactivación tan pronto haya
  concluido la tarea.

- A partir de esta versión, las plantillas de informes para
  JasperReports versión 6 son generadas en el subdirectorio
  <u>/</u><u>source/development/resources/reporting/jasper/studio/templates/6</u>
  del proyecto generado; las plantillas generadas por versiones
  anteriores no son eliminadas, ya que podrían estar siendo utilizadas
  por Jaspersoft Studio versión 6. Se recomienda cambiar la ruta de las
  plantillas en Jaspersoft Studio y luego eliminar el subdirectorio que
  contiene las plantillas anteriores, es decir, el subdirectorio
  <u>/</u><u>source/development/resources/reporting/jasper//templates</u>.
  Por otra parte, a partir de esta versión, las plantillas y los
  informes generados para JasperReports versión 6 utilizan las hojas de
  estilo generadas con sufijo **jr6**; por ejemplo,
  showcase1020**jr6**.jrtx. Las hojas de estilo generadas por la versión
  anterior (sin sufijo jr6) no se eliminan porque podrían haber sido
  personalizadas; en ese caso, es necesario eliminar la hoja generada y
  copiar la personalizada, agregándole el sufijo jr6. Las hojas de
  estilo de para JasperReports versión 7 siempre han sido generadas con
  sufijo **jr7**, de modo que nada hay que hacer al respecto.

- El mecanismo de validación de carga de archivos en las aplicaciones
  generadas posee una arquitectura de seguridad sumamente robusta basada
  en la inspección profunda de bytes. Esta implementación es 100%
  efectiva para detectar e impedir la suplantación de extensiones en
  formatos que poseen firmas binarias estáticas o *magic numbers*, tales
  como documentos PDF, imágenes (GIF, JPG, JPEG, PNG), ejecutables, y
  archivos multimedia. Sin embargo, la validación no es 100% efectiva
  frente a archivos de texto plano (CSV, TXT, etc.) o formatos
  documentales modernos basados en contenedores ZIP como los documentos
  de MS Office (DOCX, XLSX, PPTX, etc.), dado que la lectura parcial en
  memoria por motivos de rendimiento impide descomprimir el contenedor,
  forzando al sistema a activar un protocolo de contingencia que confía
  en los encabezados MIME declarados por el navegador del cliente. Por
  tal motivo, se recomienda restringir el acceso a las operaciones que
  permiten cargar archivos de este segundo grupo a usuarios capaces de
  verificar el contenido de los archivos antes de cargarlos.
