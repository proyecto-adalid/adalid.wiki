# ¿Qué es Adalid?

Adalid es un sistema de procesamiento de plantillas de código abierto
(open-source) diseñado específicamente para apoyar el desarrollo de
aplicaciones de software. Utilizando un motor de plantillas, Adalid
combina un modelo de datos abstracto para producir gran variedad de
documentos, típicamente código fuente. También puede generar
documentación de la aplicación, datos de prueba, archivos de ayuda en
línea, control de acceso y otros archivos de configuración, *scripts* de
instalación y actualización, etc. Adalid está diseñado para permitirle
construir sus propios generadores, dándole total control sobre el
proceso de generación y los documentos producidos.

Los generadores de código han probado ser efectivos en la reducción de
costos del desarrollo de software y en la mejora de su calidad. Estas
herramientas son particularmente útiles para hacer cumplir patrones y
estándares, reducir el tiempo y el esfuerzo requerido para la
codificación y las pruebas, garantizar consistencia y minimizar errores.
En particular, un sistema de procesamiento de plantillas, como Adalid,
también permite escalar el mejor talento de la organización, ya que las
habilidades de las personas encargadas de preparar y mantener los
modelos y las plantillas se reflejan en cada uno de los documentos
generados. Además, dado que Adalid ofrece la capacidad de generar código
para múltiples plataformas, cuando se trata de una compañía de software,
Adalid permite ampliar el mercado de los productos de la empresa.

Adalid es una adaptación libre y simplificada de la arquitectura
dirigida por modelos conocida como MDA, por las siglas en inglés de
Model-Driven Architecture. El modelo de datos de Adalid es un modelo de
los componentes de la aplicación y su funcionalidad, es independiente de
la plataforma y conocido como PIM, por las siglas en inglés de Platform
Independent Model. La mayoría de los procesadores de plantillas utilizan
una base de datos o archivos de texto, en formatos tales como XML, para
almacenar el modelo de datos. En lugar de esto, Adalid provee una
librería de clases Java de artefactos que se utilizan para definir los
elementos del modelo; y los modelos definidos a su vez se almacenan como
librerías de clases Java. Los artefactos de Adalid se extienden para
traducir el PIM en uno o más modelos específicos de la plataforma,
conocidos como PSM, por las siglas en inglés de Platform Specific Model.
Finalmente, los PSM se combinan con plantillas para generar código
fuente para cualquier plataforma de software.

Adalid utiliza Apache Velocity Engine como motor de plantillas, de
manera que las plantillas pueden ser elaboradas utilizando el poderoso
lenguaje de plantillas de Velocity. La facilidad de extender el modelo
de datos y de añadir nuevas plantillas permite virtualmente la
generación de cualquier clase de documentos.

La extensibilidad y la reusabilidad son principios fundamentales en
Adalid. Como cualquier otra aplicación Java open-source, agregar nuevas
funciones y modificar las existentes se puede lograr simplemente
extendiendo los artefactos de Adalid. Y, como se mencionó antes, los
modelos de datos son definidos y almacenados como librerías de clases
Java, de manera que también son fácilmente reutilizados, extendidos,
controlados (con cualquier sistema de control de versiones) e incluso
organizados en una jerarquía de modelos.

# ¿Qué es jee2?

Adalid está diseñado para que usted pueda construir sus propios
generadores, lo que le da control total sobre el proceso de generación y
los documentos resultantes. Usando artefactos y plantillas específicas
es posible generar código fuente para cualquier plataforma de software,
o tantas variantes como usted necesite para una plataforma específica.

**jee2** es un generador de aplicaciones construido con Adalid, que
cuenta con más de 1.200 plantillas. **jee2** genera aplicaciones Web
militarizadas, transaccionales, centradas en base de datos, que ejecutan
en la plataforma Jakarta Enterprise Edition, con el servidor de
aplicaciones GlassFish o WildFly, y con el servidor de bases de datos
Oracle o PostgreSQL, bajo Linux o Windows. Entre los componentes más
relevantes generados por **jee2** están los siguientes:

- Scripts de base de datos, configuración del ambiente e instalación

- Interfaz de usuario Web

- Archivos e Informes

- Reglas de negocio e Interfaces de Servicio

- Control de Acceso, Gestión de Tareas y Auditoría.

### Scripts de base de datos, configuración del ambiente e instalación

La generación de scripts de base de datos sigue siendo una tarea
esencial. La capacidad y el rendimiento de los sistemas de información
dependen en gran medida del diseño de base de datos y de cómo se
implementa dicho diseño. Una buena parte de las plantillas de **jee2**
son plantillas de scripts para la definición de objetos de base de
datos. Junto con las plantillas para generar scripts de objetos básicos,
tales como tablas, índices, secuencias, restricciones, etc., hay
plantillas avanzadas para generar disparadores, funciones de reglas de
negocio, funciones de servicio de procesos de negocio, vistas
actualizables de múltiples tablas, funciones de control de acceso,
gestión de tareas, auditoría, generación de meta‑data y de datos de
prueba, etc. Los scripts se generan para Oracle y para PostgreSQL.

Además de los scripts de base de datos, **jee2** también incluye
plantillas de scripts para la configuración del servidor de aplicaciones
GlassFish y WildFly, y para la instalación y administración de la
aplicación generada en ambientes de prueba y producción.

Todos los scripts se generan para Linux y para Windows.

### Interfaz de usuario Web

Con **jee2** se generan diferentes tipos de páginas web para cada clase
de entidad. Las páginas de de consulta y registro (CRUD) pueden ser
cualquier combinación de las presentaciones, *Tabular*, *Árbol* y
*Forma*, con o sin *asistentes (*wizards*)*, con o sin *pestañas*
(tabs); de los formatos, *Independiente* o *Maestro/Detalle*; y de los
modos disponibles, *Lectura y Escritura* o *Sólo Lectura*. Existe además
una plantilla de página para ejecutar procesos de negocio y otros
procesos, tales como generación de informes y archivos, carga y descarga
de archivos, etc.

También se generan páginas de *Inicio de Sesión*, *Menú*, *Mapa del
Sitio*, *Personalización*, *Ejecución de Rutinas* (guías paso a paso) y
*Favoritos*. Por lo general, cada usuario mantiene su propia lista de
favoritos, pero los roles definidos mediante el módulo de control de
acceso también pueden tener estas listas, de modo que puedan ser
compartidos por todos los usuarios asignados al rol.

Cada página generada utiliza archivos de recursos (resource bundles)
para implementar una interfaz de usuario multilingüe. Las páginas se
presentan a cada usuario en el idioma su elección, siempre que el
archivo correspondiente esté disponible. Actualmente **jee2** genera
estos archivos en español e inglés. Traducir estos archivos es todo lo
que necesita hacer para agregar idiomas adicionales a su aplicación.

Cada página de presentación tabular permite hacer consultas a la base de
datos a través de campos de búsqueda predefinidos o de filtros definidos
por el usuario final en tiempo de ejecución. El resultado de la consulta
se almacena temporalmente en un caché de memoria; así se reduce la
transferencia de datos entre el servidor de aplicaciones y el servidor
de base de datos. El resultado de la consulta se puede almacenar de
forma permanente como archivos o informes en formato PDF, o en formatos
editables tales como CSV, TSV, JSON, RTF, ODT, ODS, HTML, DOCX, PPTX y
XLSX, que pueden descargarse para ser procesados con la aplicación de
oficina de su elección (OpenOffice, Microsoft Office, etc.). El
resultado de la consulta se puede guardar como un informe detallado,
resumido o gráfico, utilizando la vista predeterminada de la clase de
entidad de la página o vistas definidas por el usuario final. Además de
permitir seleccionar las propiedades de la entidad que se muestran en el
informe, las vistas definidas por el usuario final también permiten
especificar operadores de agregación, criterios de agrupación, criterios
de ordenamiento, etc. Por lo general, cada usuario mantiene su propia
lista de filtros y vistas, pero los roles definidos mediante el módulo
de control de acceso también pueden tener estas listas, de modo que
puedan ser compartidos por todos los usuarios asignados al rol.

Todas las páginas generadas cumplen con las reglas de negocio
especificadas en el modelo. La verificación de las reglas se lleva a
cabo lo antes posible, mediante JavaScript incrustado en la página y/o
un componente de Java en el servidor de aplicaciones y/o una función de
SQL en el servidor de base de datos.

Las referencias a otras entidades en una página web se manejan ya sea a
través de listas desplegables o de páginas de búsqueda. Estas páginas de
búsqueda suelen ser de presentación tabular y de sólo lectura; en ellas
el usuario puede realizar consultas a través de campos de búsqueda
predefinidos o de filtros definidos por el usuario final.

Como se mencionó antes, las páginas se generan para cada clase de
entidad, no para cada tabla de la base de datos. Esta diferencia es
particularmente importante en la generación de páginas para entidades en
una jerarquía de clases para la que ha especificado una estrategia de
herencia distinta a TABLE_PER_CLASS.

### Archivos e Informes

Con **jee2** se pueden generar diferentes tipos de archivos e informes
para cada clase de entidad. Los archivos se generan en formato CSV, TSV
y JSON, y pueden ser detallados o resumidos. Los informes se generan en
formato PDF, RTF, ODT, ODS, HTML, DOCX, PPTX y XLSX, y pueden ser
detallados, resumidos o gráficos. Tanto para los archivos como para los
informes, el resultado de la correspondiente consulta se puede acotar
mediante campos de búsqueda predefinidos.

Cada informe generado utiliza archivos de recursos (resource bundles)
para implementar una interfaz de usuario multilingüe. Los informes se
presentan a cada usuario en el idioma su elección, siempre que el
archivo correspondiente esté disponible. Actualmente **jee2** genera
estos archivos en español e inglés. Traducir estos archivos es todo lo
que necesita hacer para agregar idiomas adicionales a su aplicación.

A partir de la versión 7.0, las aplicaciones generadas también pueden
importar archivos en formato CSV, JSON, incluyendo GEOJSON, y ZIP. Estos
últimos permiten importar un conjunto de archivos CSV o JSON junto con
archivos de imagen, audio y vídeo, que sean referenciados por los
archivos CSV o JSON.

### Reglas de negocio e Interfaces de Servicio

Como parte de su modelo, puede definir reglas de negocio de varias
maneras. Existen métodos sencillos para definir reglas simples, como
campos opcionales o requeridos, campos únicos, valores iniciales y por
defecto, valores mínimos y máximos, longitudes mínimas y máximas de una
cadena de caracteres, patrones de cadenas de caracteres, etc.

Adalid proporciona también métodos más sofisticados para definir sus
reglas de negocio. Ellos son: expresiones, transiciones y disparadores.

Hay varias clases de expresiones, por ejemplo: Comparación, Condicional,
Escalar, Agregados de datos y de filas. En cada una de estas clases de
expresiones existe una expresión para cada tipo de datos, por ejemplo:
lógicos (booleanos), caracteres, datos numéricos y temporales. Con
expresiones lógicas que se logra definir la mayor parte de las reglas de
negocio. Adalid ofrece un conjunto de operadores lógicos en el que
además de los operadores fundamentales AND, OR y NOT, se encuentran
otros como NAND, NOR, XOR, XNOR e IMPLIES.

Las expresiones lógicas se utilizan para definir las restricciones,
segmentos y estados de cada clase de entidad. Las restricciones son
expresiones que deben ser verdaderas en todas las instancias de la
clase. Los segmentos son expresiones que son verdaderas sólo en algunos
casos. Y los estados son un tipo especial de segmentos, el tipo que le
permite definir transiciones, que son caminos válidos entre dos estados.
Al definir las operaciones de la clase de entidad, se pueden especificar
las transiciones realizadas por cada operación, y así se construye una
máquina de estados. También se pueden definir directamente restricciones
adicionales para las operaciones. Por último, es posible utilizar un
disparador para definir las operaciones que se deben realizar cuando una
instancia de la entidad llega a un estado específico.

En cuanto a los procesos de negocio, **jee2** no genera el código de
proceso en sí, sino sus interfaces de servicio, es decir todo lo
necesario para comprobar los privilegios para acceder al código de
negocio, ejecutarlo, grabar las correspondientes pistas de auditoría y
devolver una respuesta. Los procesos de negocio se codifican ya sea como
un método de un Enterprise Java Bean (EJB) o como una función de SQL. En
el modelo se define la forma cómo se debe ejecutar el proceso de
negocio. Podría ser sincrónica o asincrónica. La ejecución sincrónica se
implementa a través de EJB, y la ejecución asíncrona a través de Java
Message Service (JMS), que es la manera ortodoxa de implementar
múltiples hilos (multi-threading) en la plataforma Java EE. Finalmente,
tanto las operaciones de negocio como las de consulta y registro de cada
entidad, pueden ser expuestas mediante servicios Web RESTful.

### Control de Acceso, Gestión de Tareas y Auditoría

El módulo de control de acceso de **jee2** se basa en el modelo de
control de acceso por roles, donde se asignan funciones (operaciones) y
usuarios a roles, y los permisos de un usuario son la suma de los
permisos de los roles a los que se ha asignado el usuario. Con **jee2**
se extiende el modelo para incorporar autorizaciones de lectura y/o
escritura a nivel de campos y también los conceptos de personalización,
segmentación y supervisión. La personalización consiste en definir un
propietario para una clase de entidad y luego otorgar permisos para
ejecutar una función solo sobre las instancias de la clase que
pertenezcan al usuario. La segmentación consiste en definir conjuntos de
segmentos para una clase de entidad y luego otorgar permisos para
ejecutar una función solo sobre las instancias de la clase que
pertenezcan al conjunto seleccionado. La supervisión es una combinación
de personalización y segmentación, que permite otorgar permisos para
ejecutar una función solo sobre las instancias de la clase que
pertenezcan al usuario o a alguno de sus supervisados, directa o
indirectamente. Además, al asignar una función a un rol se puede
especificar si la función es o no una tarea de los usuarios asignados al
rol; esto permite diferenciar quien puede y quien “puede y debe”
ejecutar una función.

El módulo de control de acceso provee mecanismos de autenticación con
contraseñas, incluyendo la definición de reglas para validar
contraseñas; autenticación con passkeys; autenticación con Google
Sign‑In, autenticación de dos fases (2FA, por las siglas en inglés de
2-Factor Authentication); verificación mediante códigos de un solo uso
(OTP); notificación de inicios de sesión exitosos y/o fallidos,
monitoreo de accesos anómalos y generación de mensajes de alerta y/o
alarma para los siguientes eventos: fallos al iniciar sesión o al
verificar la identidad, éxitos tras varios intentos fallidos, intentos
de usuarios inactivos o desconocidos. Alternativamente, también puede
utilizar un mecanismo de autenticación convencional, tal como LDAP
(OpenLDAP, Active Directory, etc.).

La gestión de tareas consiste en llevar el control de las tareas que
cada usuario debe realizar. Mediante el uso de restricciones, estados y
disparadores, se pueden especificar las operaciones (funciones) que
deben ejecutarse cuando una instancia de una clase de entidad llega a un
estado determinado. El gestor de tareas evalúa el estado de la instancia
después de agregarla o actualizarla, y también después de ejecutar una
función de negocio sobre la instancia. Se evalúan todos los estados
finales de las transiciones definidas para la operación. Si la entidad
alcanzó un estado para el cual existe un disparador, entonces el gestor
procede a notificar a los usuarios que deben ejecutar la operación
especificada en el disparador. El gestor envía una notificación a todos
aquellos usuarios que "pueden y deben" ejecutar la operación, tomando en
cuenta si la autorización es personalizada y/o segmentada. Las
notificaciones son enviadas por correo electrónico y/o SMS. Cuando el
usuario recibe una notificación puede asumir la responsabilidad de
ejecutar la tarea. Automáticamente el gestor de tareas oculta la
notificación de los demás usuarios que "pueden y deben" ejecutar la
tarea. Si después de asumir una tarea, un usuario decide que no puede
ejecutarla, entonces puede abandonarla. Automáticamente el gestor de
tareas vuelve a mostrar la notificación a todos los usuarios que "pueden
y deben" ejecutar la tarea. Además, si cuenta con la autorización
correspondiente, un usuario podrá asignar o quitar la responsabilidad de
ejecutar una tarea a otro usuario; y cancelar la ejecución de una tarea
cuando no sea posible o no sea necesario realizarla. Las notificaciones
también se envían después de un período de tiempo específico cuando una
tarea no se ha asignado y/o finalizado. Dichas notificaciones se
escalarán a través de la cadena de supervisores, si así se define.
Finalmente, el gestor de tareas también actualiza automáticamente la
condición de la tarea a "ejecutada" cuando se ejecuta exitosamente la
correspondiente operación.

Por último, pero no menos importante, el módulo de Auditoría mantiene un
registro detallado de los inicios de sesión, exitosos y/o fallidos, de
la ejecución de todas las funciones, procesos e informes de la
aplicación, y de todos los archivos cargados (uploaded) al servidor.

# ¿Qué hay de nuevo en la versión 7?

### Versión 7.0

La versión 7.0 ofrece numerosas correcciones y mejoras. En primer lugar,
da el salto hacia las especificaciones más recientes de la industria,
generando aplicaciones sobre la última versión con soporte a largo plazo
de Java (JDK 25) y la plataforma Jakarta EE 11, en servidores GlassFish
versión 8 y WildFly versión 41. Esta evolución estructural,
complementada con la actualización de diversas librerías de terceros
(como Apache Log4j 2, Commons Lang 3 y Commons Collections 4),
representa una mejora sustancial que garantiza vigencia y soporte
técnico a largo plazo, reduce de manera significativa las
vulnerabilidades de seguridad presentes en componentes anteriores,
optimiza el rendimiento en tiempo de ejecución y permite aprovechar las
capacidades más avanzadas del entorno empresarial. A esto se suma el
soporte para la versión 26ai de Oracle.

Aprovechando las bondades de la nueva plataforma, se incorporaron
importantes mejoras en las plantillas de componentes de control de
acceso, interfaz web y generación de bases de datos, tales como:

- Control de acceso y seguridad

  - Sustitución de los mecanismos dependientes del servidor de
    aplicaciones por componentes nativos basados en Jakarta Security
    4.0, tales como Custom Form Authentication y beans IdentityStore
    desacoplados para la interfaz web y el API REST.

  - Soporte para autenticación multimodal en las plantillas de inicio de
    sesión, permitiendo el uso de llaves de acceso (Passkeys), inicio de
    sesión con Google (GSI) y credenciales tradicionales bajo un mismo
    flujo estándar.

  - Soporte para pruebas de presencia (verificación de usuario) usando
    Passkeys para poder ejecutar operaciones críticas (de alto riesgo).

  - Verificación mediante códigos de un solo uso (OTP), enviados por
    correo electrónico o SMS, para operaciones de actualización de datos
    de contacto, tales como cambiar correo, cambiar cuenta de Google y
    cambiar teléfonos.

- Interfaz web

  - Generación de diálogos no modales para navegar rápidamente entre
    registros en las páginas de consulta y/o registro detallado.

  - Generación de diálogos no modales para previsualizar detalles en las
    páginas de consulta y/o registro jerárquico.

  - Generación del **Menú de Acciones**, para seleccionar y abrir
    páginas de la aplicación especificando la acción que se desea
    realizar.

  - Generación del **Historial de Registros Reciente**, para acceder de
    forma rápida a los registros que ha consultado, agregado o
    modificado recientemente.

  - Generación del servicio de **Ejecución de Rutinas**, para la
    ejecución de rutinas interactivas de procesamiento paso a paso.

- Generación de bases de datos

  - Generación de índices únicos basados en funciones (NVL) en las
    plantillas para Oracle, que emulan el estándar NULLS DISTINCT y
    eliminan por completo la necesidad de valores *centinela* en
    columnas que admiten nulos.

Para meta‑programación se agregó:

- Nuevos módulos opcionales (consulte el [Apéndice 1: Meta-entidades
  predefinidas de jee2](meta-programacion-apendices#apéndice-1-meta-entidades-predefinidas-de-jee2)
  para ver las entidades de cada módulo):

  - **AuditoriaImportacion: extensión del Módulo de Auditoría que
    incluye las entidades del Módulo de Importación de Archivos.**

  - **ConfiguracionAvanzada**: Módulo de Configuración Avanzada.

  - **ControlRutinas**: Módulo de Rutinas de Usuario.

- Nuevos métodos para la [Implementación de operaciones de importación
  de archivos
  CSV](meta-programacion-apendices#implementación-de-operaciones-de-importación-de-archivos-csv)

- Nuevos métodos para la [Implementación de operaciones de importación
  de archivos
  JSON](meta-programacion-apendices#implementación-de-operaciones-de-importación-de-archivos-json)

- Nuevas clases para la [Definición de clases de
  informe](meta-programacion-proyectos#definición-de-clases-de-informe).

- Nuevas clases para la [Definición de rutinas de
  usuario](meta-programacion-proyectos#definición-de-rutinas-de-usuario).

- Nuevo método
  [setProjectChangeOwn2FAMethodEnabled](meta-programacion-proyectos#método-setprojectchangeown2famethodenabled)
  para especificar si el proyecto generado debe tener habilitada, o no,
  la función de registro del método de autenticación de dos factores
  (2FA) del propio usuario.

- Nuevo método
  [setLoginPasswordAutoComplete](meta-programacion-proyectos#método-setloginpasswordautocomplete)
  para especificar el valor del atributo autocomplete del password en la
  página de login.

- Nuevo elemento **proofOfPresence** en las anotaciones
  [OperationClass](meta-programacion-operaciones#anotación-operationclass),
  [EntityInsertOperation](meta-programacion-entidades-parte-1#anotación-entityinsertoperation),
  [EntityUpdateOperation](meta-programacion-entidades-parte-1#anotación-entityupdateoperation) y
  [EntityDeleteOperation](meta-programacion-entidades-parte-1#anotación-entitydeleteoperation), para
  especificar si la operación requiere una prueba de presencia
  (verificación de usuario) usando una passkey para poder ejecutarla.

- Nuevo elemento **returnUponCommit** en la anotación
  **EntityReferenceSearch**, para especificar si la vista (página) que
  se utiliza para la búsqueda y selección debe retornar automáticamente
  después de confirmar los cambios.

- Nuevo método
  [setFacadeServiceLenientCriteriaAllowed](meta-programacion-entidades-parte-1#método-setfacadeservicelenientcriteriaallowed)
  para especificar si el servicio web de fachada generado para la
  entidad permite, o no, que los criterios de búsqueda hagan referencia
  a columnas cuyo acceso esté restringido para el usuario.

- Nuevos métodos [setDefaultActionLabel](meta-programacion-operaciones#método-setdefaultactionlabel)
  y [setLocalizedActionLabel](meta-programacion-operaciones#método-setlocalizedactionlabel) para
  especificar la etiqueta de acción de la operación que se utiliza en el
  Menú de Acciones.

- Nuevo método [setE164RegionCode](meta-programacion-proyectos#método-sete164regioncode) para
  especificar la región que determina el plan nacional de numeración
  telefónica (E.164) predeterminado del proyecto.

- Nuevas propiedades extendidas, para definir propiedades que
  representan longitud, latitud y elevación: **LongitudeProperty**,
  **LatitudeProperty** y **ElevationProperty**.

- Nuevos parámetros extendidos, para definir parámetros que representan
  longitud, latitud y elevación: **LongitudeParameter**,
  **LatitudeParameter** y **ElevationParameter**.

- Nuevo método **setGeoJsonCoordinates** para especificar las
  propiedades que representan las coordenadas geográficas (longitud,
  latitud y elevación) de la entidad.

- Nuevo elemento JSON en la enumeración **ExportFileType**, para generar
  archivos de valores en notación de objetos JavaScript, incluyendo JSON
  en el valor del elemento **fileTypes** de la anotación
  **ExportOperationClass**.

- Nuevo elemento **defaultJsonPointer** en la anotación
  **PropertyField**, para especificar el JSON Pointer (RFC 6901)
  predeterminado de la propiedad.

- Nuevo elemento **defaultJsonPointerType** en la anotación
  **PropertyField**, para especificar el tipo de JSON Pointer
  predeterminado de la propiedad.

- Nuevo atributo extraordinario de proyecto maestro,
  **DISABLE_JSON_IMPORTER_GENERATION**, para inhabilitar la generación
  de código de importación de archivos JSON.

- Nuevo elemento **mode** en las anotaciones **EntityTableView**,
  **EntityDetailView** y **EntityTreeView**, para especificar el tipo de
  vistas (páginas) que se generan para la entidad (páginas de Consulta,
  Registro o ambas).

- Nuevo elemento **CAPITALIZED_NAME** en la enumeración **LetterCase**,
  para convertir el primer carácter de cada palabra a mayúscula,
  exceptuando las partículas preposicionales o nobiliarias tales como
  de, del, de la, d’, l’, o’, etc.

- Nuevo elemento **repeatable** en la anotación
  **ProcessOperationClass**, para especificar si si el proceso puede ser
  ejecutado repetidamente sobre el mismo recurso o contexto; por
  ejemplo, en operaciones idempotentes, recálculos, propagaciones o
  pasos de rutinas de usuario ya completados.

- Nuevo elemento **speakable** en la anotación **StringField**, para
  especificar si la propiedad permite, o no, el dictado de su valor
  mediante reconocimiento de voz en las vistas (páginas) de la
  aplicación.

#### ADVERTENCIAS

- Con esta versión se debe utilizar la librería de terceras partes 7.0.
  El archivo **third‑party‑7.0.zip** se puede descargar de Google Drive
  con [este
  hipervínculo](https://drive.google.com/file/d/1eFOaU5oMYr0o70eQ9dB-ROYK1CsKKcEz/view?usp=sharing).

- A partir de esta versión, los proyectos generados utilizan Apache
  Log4j versión 2, reemplazando la antigua versión 1.2.17. Si, como
  parte de la refinación de proyectos generados con versiones anteriores
  de **jee2**, se han agregado clases Java que utilizan Log4j versión 1,
  <u>tales clases deben ser actualizadas para que utilicen Log4j versión
  2.</u> Para permitir que esta actualización pueda ser llevada por
  etapas, los proyectos generados con esta versión incluyen entre sus
  dependencias la librería puente de Log4j (log4j-1.2-api). Esto
  significa que clases Java que utilizan Log4j versión 1 seguirán
  funcionando correctamente y sus mensajes serán redirigidos de forma
  transparente al motor de Log4j versión 2. **Sin embargo, el archivo
  log4j.properties debe ser reemplazado por su equivalente log4j2.xml**.

- La inclusión de la librería puente de Log4j es una medida transitoria
  para facilitar la actualización. En una futura versión de **jee2**, la
  librería ya no será agregada a las dependencias de los proyectos
  generados.

- A partir de esta versión, los proyectos generados utilizan Apache
  Commons Lang versión 3, reemplazando la antigua versión 2.6. Si, como
  parte de la refinación de proyectos generados con versiones anteriores
  de **jee2**, se han agregado clases Java que utilizan Commons Lang
  versión 2, <u>tales clases deben ser actualizadas para que utilicen la
  versión 3</u>, cambiando los import de org.apache.commons.lang a
  org.apache.commons.lang3. Además, ciertas clases como WordUtils y
  StringEscapeUtils fueron transferidas al paquete
  org.apache.commons.text de la librería Apache Commons Text; por lo
  tanto, los proyectos generados también incluyen la librería Commons
  Text entre sus dependencias.

- A partir de esta versión, los proyectos generados utilizan Apache
  Commons Collections versión 4, reemplazando la antigua versión 3.2.2.
  Si, como parte de la refinación de proyectos generados con versiones
  anteriores de **jee2**, se han agregado clases Java que utilizan
  Commons Collections versión 3, <u>tales clases deben ser actualizadas
  para que utilicen la versión 4</u>, cambiando los import de
  org.apache.commons.collections a org.apache.commons.collections4.
  Además, dado que la clase ExtendedProperties fue eliminada en la
  versión 4, los proyectos generados incluyen entre sus dependencias la
  librería Apache Commons Configuration 2 la cual contiene la clase
  org.apache.commons.configuration2.PropertiesConfiguration que puede
  ser utilizada como base para reemplazar ExtendedProperties.

- Algunos componentes, previamente marcados como obsoletos, han sido
  eliminados:

  - Anotación **Filter**. En su lugar se debe utilizar el elemento
    **restrictedAccess** de la anotación
    **EntityReferenceConversionValidation**.

  - Elemento **password** de las anotaciones **ParameterField** y
    **PropertyField**. En su lugar se debe utilizar la anotación
    **PasswordField**.

  - Enumeración **BusinessKeyType**. El tipo de datos de las claves de
    negocio sigue siendo el tipo de datos de la propiedad anotada con
    **BusinessKey**.

  - Campos PHONE_NUMBER_VALIDATOR y LOCAL_PHONE_NUMBER_VALIDATOR en
    entidades y operaciones. En su lugar, las propiedades y parámetros
    correspondientes a números telefónicos deben utilizar el convertidor
    PHONE_NUMBER_CONVERTER y LOCAL_PHONE_NUMBER_CONVERTER, para números
    telefónicos internacionales y locales, respectivamente. Las
    propiedades y parámetros de las siguientes clases no necesitan
    correcciones:

    - InternationalPhoneNumberProperty

    - InternationalSmartphoneNumberProperty

    - LocalPhoneNumberProperty

    - LocalSmartphoneNumberProperty

    - InternationalPhoneNumberParameter

    - InternationalSmartphoneNumberParameter

    - LocalPhoneNumberParameter

    - LocalSmartphoneNumberParameter

- El atributo que determina el plan nacional de numeración telefónica
  (E.164) predeterminado del proyecto no tiene un valor predefinido y,
  por lo tanto, a partir de esta versión es necesario ejecutar el método
  **setE164RegionCode** en los métodos **configureBuilder** de todos los
  proyectos maestros.

- Algunos componentes han sido marcados como obsoletos (@Deprecated) y
  serán eliminados en una versión posterior.

  - Constante **HELP_WINDOW_WIDTH_KEY** de la clase
    **ProjectAttributeKeys**. A partir de esta versión la ventana de
    ayuda es *responsive*.

  - Elemento **csv** de la anotación **EntityCodeGen**. A partir de esta
    versión, cada entidad puede tener varias operaciones de importación,
    no solo de archivos CSV, también de archivos JSON; el código de
    importación se genera para las operaciones de clase que extiendan
    ProcessOperation e implementen CsvImportOperation o
    JsonImportOperation.

  - Método **of()** de la clase **CsvImportSettings**. En su lugar se
    debe utilizar el método **of(ProcessOperation operation)** en
    operaciones de procesos que implementan la interfaz
    **CsvImportOperation**, pasando `this` como parámetro.

  - Métodos de proyectos Maestro:

    - **setWebAuthMethod** y **setWebApiAuthMethod**, dado que a partir
      de esta versión la autenticación se hace mediante Jakarta Security
      4.0, ejecutar estos métodos no tiene ningún efecto.

    - Métodos para controlar advertencias adicionales y sugerencias
      durante la compilación: **isShowDeprecation**,
      **setShowDeprecation**, **isLintDeprecation**,
      **setLintDeprecation**, **isLintUnchecked**, **setLintUnchecked**.
      En su lugar se deben utilizar los métodos del campo
      **xlintSettings** del proyecto Maestro; por ejemplo:

``` java
@Override
public void configureGenerator() {
    super.configureGenerator();
    xlintSettings.deprecation(true).unchecked(true);
}
```

- A partir de esta versión, `CascadeType.REFRESH` ya no siempre se
  agrega automáticamente al elemento `cascade` de las anotaciones
  `@OneToMany` cuando incluya `CascadeType.PERSIST`, `CascadeType.MERGE`
  o `CascadeType.REMOVE`; por lo tanto, `CascadeType.REFRESH` debe ser
  agregado en las anotaciones donde sea necesario.

- A partir de esta versión, cambia la nomenclatura de las clases de
  importación de archivos CSV que se generan en el paquete
  ***root*.ejb.csv.importer.impl** del subdirectorio **src\main\java**
  del módulo EJB de la aplicación, donde ***root*** corresponde al
  nombre del paquete raíz del proyecto. Anteriormente se generaba una
  sola clase por entidad, con el nombre ***Entidad*CsvImporterImpl**,
  donde ***Entidad*** corresponde al nombre de la entidad. A partir de
  esta versión, se genera una clase por cada operación de importación de
  la entidad; y las clases se llaman ***EntidadOperacion*Impl**, donde
  ***Operacion*** corresponde al nombre de la operación. Las clases
  generadas por las versiones anteriores, ***Entidad*CsvImporterImpl**,
  tendrán errores de compilación, y deberán ser eliminadas después de
  copiar el código personalizado que se les haya agregado, si hubiere, a
  las nuevas clases ***EntidadOperacion*Impl**. Además, los métodos
  `dateParser()`, `timeParser()`, `timestampParser()` y
  `numberParser()`han sido marcados como obsoletos (Deprecated) y ya no
  deben utilizarse. En su lugar, se debe configurar la operación de
  importación en el meta-proyecto, utilizando los *fluent setters* del
  campo `settings` de la clase `ImportarArchivoCSV` en el método
  `settleOperations` de la entidad. Por ahora estos métodos no se
  eliminan, para mantener la compatibilidad con versiones anteriores;
  pero podrían eliminarse en una futura versión. Adicionalmente, los
  campos de la clase **FileImporterBaseLine**, utilizados en las clases
  ***EntidadOperacion*Impl** (que sustituyen a las clases
  ***Entidad*CsvImporterImpl**), han sido renombrados para evitar
  colisiones con los nombres de las propiedades de la entidad.

<table style="width:98%;" data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 48%" />
<col style="width: 49%" />
</colgroup>
<thead>
<tr>
<th><strong>Nombre anterior</strong></th>
<th><strong>Nuevo nombre</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a>archivo</span></code></pre></div></td>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a>importedFile</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a>linea</span></code></pre></div></td>
<td><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a>lineNumber</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb5"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true" tabindex="-1"></a>campos</span></code></pre></div></td>
<td><div class="sourceCode" id="cb6"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true" tabindex="-1"></a>lineFields</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb7"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb7-1"><a href="#cb7-1" aria-hidden="true" tabindex="-1"></a>texto</span></code></pre></div></td>
<td><div class="sourceCode" id="cb8"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb8-1"><a href="#cb8-1" aria-hidden="true" tabindex="-1"></a>lineString</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb9"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb9-1"><a href="#cb9-1" aria-hidden="true" tabindex="-1"></a>errores</span></code></pre></div></td>
<td><div class="sourceCode" id="cb10"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb10-1"><a href="#cb10-1" aria-hidden="true" tabindex="-1"></a>lineErrors</span></code></pre></div></td>
</tr>
</tbody>
</table>

> Estos campos se utilizan en el método **iniciar** de la clase interna
> **Linea*Entidad*** de las clases ***EntidadOperacion*Impl**.

- A partir de esta versión, algunos campos estáticos de la clase
  **TimeUtils** han sido eliminados. Estos son:

  - ``` java
    DEFAULT_DATE_FORMATTER
    ```

  - ``` java
    DEFAULT_TIME_FORMATTER
    ```

  - ``` java
    DEFAULT_TIMESTAMP_FORMATTER
    ```

- Otros campos estáticos de la clase **TimeUtils**, que antes eran
  públicos, ahora son privados y, por lo tanto, ya no son accesibles
  desde otras clases. Esto causará errores de compilación en las clases
  que actualmente los utilizan. En su lugar, se agregaron campos con el
  mismo nombre más el sufijo \_V7, que son *thread-safe*. Los campos
  ahora privados son de clase **SimpleDateFormat**. Los nuevos campos
  son de clase **DateTimeFormatter**. La siguiente tabla muestra la
  correspondencia entre los campos privados y públicos.

<table style="width:98%;" data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 48%" />
<col style="width: 49%" />
</colgroup>
<thead>
<tr>
<th><strong>private static final SimpleDateFormat</strong></th>
<th><strong>public static final DateTimeFormatter</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a>JDBC_DATE_FORMATTER</span></code></pre></div></td>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a>JDBC_DATE_FORMATTER_V7</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a>JDBC_TIME_FORMATTER</span></code></pre></div></td>
<td><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a>JDBC_TIME_FORMATTER_V7</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb5"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true" tabindex="-1"></a>JDBC_TIMESTAMP_FORMATTER</span></code></pre></div></td>
<td><div class="sourceCode" id="cb6"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true" tabindex="-1"></a>JDBC_TIMESTAMP_FORMATTER_V7</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb7"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb7-1"><a href="#cb7-1" aria-hidden="true" tabindex="-1"></a>SIMPLE_DATE_FORMATTER</span></code></pre></div></td>
<td><div class="sourceCode" id="cb8"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb8-1"><a href="#cb8-1" aria-hidden="true" tabindex="-1"></a>SIMPLE_DATE_FORMATTER_V7</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb9"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb9-1"><a href="#cb9-1" aria-hidden="true" tabindex="-1"></a>SIMPLE_TIME_FORMATTER</span></code></pre></div></td>
<td><div class="sourceCode" id="cb10"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb10-1"><a href="#cb10-1" aria-hidden="true" tabindex="-1"></a>SIMPLE_TIME_FORMATTER_V7</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb11"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb11-1"><a href="#cb11-1" aria-hidden="true" tabindex="-1"></a>SIMPLE_TIMESTAMP_FORMATTER</span></code></pre></div></td>
<td><div class="sourceCode" id="cb12"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb12-1"><a href="#cb12-1" aria-hidden="true" tabindex="-1"></a>SIMPLE_TIMESTAMP_FORMATTER_V7</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb13"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb13-1"><a href="#cb13-1" aria-hidden="true" tabindex="-1"></a>VERY_SIMPLE_DATE_FORMATTER</span></code></pre></div></td>
<td><div class="sourceCode" id="cb14"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb14-1"><a href="#cb14-1" aria-hidden="true" tabindex="-1"></a>VERY_SIMPLE_DATE_FORMATTER_V7</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb15"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb15-1"><a href="#cb15-1" aria-hidden="true" tabindex="-1"></a>VERY_SIMPLE_TIME_FORMATTER</span></code></pre></div></td>
<td><div class="sourceCode" id="cb16"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb16-1"><a href="#cb16-1" aria-hidden="true" tabindex="-1"></a>VERY_SIMPLE_TIME_FORMATTER_V7</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb17"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb17-1"><a href="#cb17-1" aria-hidden="true" tabindex="-1"></a>VERY_SIMPLE_TIMESTAMP_FORMATTER</span></code></pre></div></td>
<td><div class="sourceCode" id="cb18"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb18-1"><a href="#cb18-1" aria-hidden="true" tabindex="-1"></a>VERY_SIMPLE_TIMESTAMP_FORMATTER_V7</span></code></pre></div></td>
</tr>
</tbody>
</table>

> Tenga en cuenta que existen dos sutiles diferencias de comportamiento
> algorítmico entre **SimpleDateFormat** y **DateTimeFormatter** al
> utilizar los campos V7:

- Fechas históricas: **SimpleDateFormat** utiliza el calendario Juliano
  para fechas previas al 15 de octubre de 1582, mientras que
  **DateTimeFormatter** proyecta el calendario Gregoriano de forma
  retrospectiva, aplicando sus reglas matemáticas hacia el pasado de
  forma infinita. Esto causará que la misma fecha histórica se formatee
  con una diferencia de varios días con el resultado de
  **SimpleDateFormat**.

- Configuración Regional: Los campos **SimpleDateFormat** utilizan el
  Locale del proyecto y marcadores personalizados para AM y PM. Los
  nuevos campos **DateTimeFormatter** utilizan el Locale por defecto de
  la máquina virtual (JVM). Aunque los patrones de formato actuales son
  estrictamente numéricos y el resultado es idéntico, si algún patrón se
  modifica para incluir texto, por ejemplo, MMM para meses o para
  agregar marcadores AM/PM, el idioma del texto dependerá directamente
  de la configuración del sistema operativo del servidor y no de la
  configuración del proyecto.

<!-- -->

- A partir de esta versión, el campo estático GLOBAL_NUMBER_FORMATTER de
  la clase **NumUtils** ha sido eliminado porque **NumberFormat** no es
  *thread-safe*. Esto causará errores de compilación en las clases que
  actualmente lo utilizan. En su lugar, utilice el método
  **getNumberFormat() de NumUtils**, el cual retorna una nueva instancia
  de **NumberFormat** configurada con el **Locale** del proyecto.

# Meta‑programación

Adalid provee una librería de clases Java de artefactos que se utilizan
para definir los elementos del modelo de la aplicación; y los modelos
definidos a su vez se almacenan como librerías de clases Java. De manera
que el modelo se define mediante una técnica conocida como
**meta‑programación**, utilizando Java como **meta‑lenguaje**. En
términos muy simples, meta‑programación es escribir programas que van a
escribir otros programas.

El uso de Java como meta‑lenguaje es una característica especial de
Adalid que permite que los modelos se puedan reutilizar, extender,
controlar (con cualquier sistema de control de versiones) e incluso
organizar en una jerarquía de modelos.

Además, los artefactos de Adalid integran conceptos que normalmente se
encuentran en fuentes independientes, tales como diagramas de clases,
diagramas de estado, diagramas de entidad-relación, etc., con el fin de
simplificar el proceso de definición del modelo de la aplicación.

El proceso de generación de aplicaciones con Adalid es bastante sencillo
y se puede resumir en los siguientes pasos:

1.  Definir las entidades de la aplicación, como se explica en el
    capítulo [Meta‑programación de
    entidades](meta-programacion-entidades-parte-1#metaprogramación-de-entidades), y sus operaciones, como
    se explica en el capítulo [Meta‑programación de operaciones de
    negocio](meta-programacion-operaciones#metaprogramación-de-operaciones-de-negocio).

2.  Definir los módulos de la aplicación y un proyecto maestro que
    incluya todos los módulos, como se explica en el capítulo
    [Meta‑programación de proyectos](meta-programacion-proyectos#metaprogramación-de-proyectos).

3.  Ejecutar el proyecto maestro. Esta acción genera la aplicación.

Una vez generada la aplicación, puede crear su correspondiente base de
datos y configurar el servidor de aplicaciones, como se explica en el
[apéndice 3](meta-programacion-apendices#apéndice-3-creación-y-administración-de-la-base-de-datos)
y en el [apéndice
4](meta-programacion-apendices#apéndice-4-configuración-y-administración-del-servidor-java-ee),
respectivamente. Después de crear la base de datos y configurar el
servidor puede ejecutar la aplicación.

Una vez generada la aplicación, podría ser necesario *refinarla*, para
personalizarla o para agregarle funciones que el código generado no
incluye. Para refinar la aplicación, agregue los artefactos necesarios
(por ejemplo, clases EJB y stored-procedures para implementar reglas y
operaciones de negocio, informes personalizados, etc.), teniendo el
cuidado de no modificar ni eliminar los artefactos generados por Adalid,
de manera que posteriormente pueda incorporar cambios al modelo y
regenerar la aplicación tantas veces como sea necesario. Para más
información, consulte el [apéndice
5](meta-programacion-apendices#apéndice-5-refinación-de-aplicaciones-jee2).

