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
en la plataforma Java Enterprise Edition, con el servidor de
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

También se generan páginas de *Inicio de Sesión*, *Menú* y *Favoritos*.
Por lo general, cada usuario mantiene su propia lista de favoritos, pero
los roles definidos mediante el módulo de control de acceso también
pueden tener estas listas, de modo que puedan ser compartidos por todos
los usuarios asignados al rol.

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
editables tales como CSV, TSV, RTF, ODT, ODS, HTML, DOCX, PPTX y XLSX,
que pueden descargarse para ser procesados con la aplicación de oficina
de su elección (OpenOffice, Microsoft Office, etc.). El resultado de la
consulta se puede guardar como un informe detallado, resumido o gráfico,
utilizando la vista predeterminada de la clase de entidad de la página o
vistas definidas por el usuario final. Además de permitir seleccionar
las propiedades de la entidad que se muestran en el informe, las vistas
definidas por el usuario final también permiten especificar operadores
de agregación, criterios de agrupación, criterios de ordenamiento, etc.
Por lo general, cada usuario mantiene su propia lista de filtros y
vistas, pero los roles definidos mediante el módulo de control de acceso
también pueden tener estas listas, de modo que puedan ser compartidos
por todos los usuarios asignados al rol.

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
para cada clase de entidad. Los archivos se generan en formato CSV y
TSV, y pueden ser detallados o resumidos. Los informes se generan en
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
2-Factor Authentication); notificación de inicios de sesión exitosos y/o
fallidos, monitoreo de accesos anómalos y generación de mensajes de
alerta y/o alarma para los siguientes eventos: fallos al iniciar sesión
o al verificar la identidad, éxitos tras varios intentos fallidos,
intentos de usuarios inactivos o desconocidos. Alternativamente, también
puede utilizar un mecanismo de autenticación convencional, tal como LDAP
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

# ¿Qué hay de nuevo en la versión 6?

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
  acción](meta-programacion-apendices#establecer-la-visibilidad-y-la-etiqueta-de-los-botones-de-la-barra-de-botones-de-acción).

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
  contraseñas](meta-programacion-apendices#definición-de-reglas-para-validar-contraseñas),
  descritas en el [apéndice
  5](meta-programacion-apendices#apéndice-5-refinación-de-aplicaciones-jee2).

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
  CSV](meta-programacion-apendices#implementación-de-operaciones-de-importación-de-archivos-csv).

- Nuevo servicio REST para la [Regeneración de
  Tokens](meta-programacion-apendices#regeneración-de-tokens).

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
  Maps](meta-programacion-apendices#generación-de-mapas-de-google-maps).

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
  CSV](meta-programacion-apendices#implementación-de-operaciones-de-importación-de-archivos-csv).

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
  procesos nativos](meta-programacion-apendices#monitor-de-procesos-nativos) en el método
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
Cliente](meta-programacion-apendices#apéndice-7-gestor-contextual-de-certificados-de-cliente).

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

