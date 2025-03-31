# Proyecto Adalid, Plataforma jee2, versión 6.1 Guía de Instalación y Configuración en ambiente Windows

# Tabla de Contenido

[Archivos necesarios para la instalación de Adalid y jee2
2](#archivos-necesarios-para-la-instalación-de-adalid-y-jee2)

[Requisitos para la instalación 2](#requisitos-para-la-instalación)

[Instalación de librerías de terceras partes
3](#instalación-de-librerías-de-terceras-partes)

[Instalación de Adalid 4](#instalación-de-adalid)

[Instalación de complementos para NetBeans
5](#instalación-de-complementos-para-netbeans)

[Configuración de NetBeans para meta-proyectos
7](#configuración-de-netbeans-para-meta-proyectos)

[Creación de meta-proyectos con meta-jee2-archetype
9](#creación-de-meta-proyectos-con-meta-jee2-archetype)

[Actualización de meta-proyectos creados con una versión anterior
12](#actualización-de-meta-proyectos-creados-con-una-versión-anterior)

[Extensión de meta-proyectos creados con meta-jee2-archetype
12](#extensión-de-meta-proyectos-creados-con-meta-jee2-archetype)

[Configuración de NetBeans para proyectos generados con jee2
13](#configuración-de-netbeans-para-proyectos-generados-con-jee2)

[Configuración de eclipse para proyectos generados con la plataforma
jee2
14](#configuración-de-eclipse-para-proyectos-generados-con-la-plataforma-jee2)

[Generación de proyectos con la plataforma jee2
14](#generación-de-proyectos-con-la-plataforma-jee2)

[Configuración de proyectos generados con la plataforma jee2
16](#configuración-de-proyectos-generados-con-la-plataforma-jee2)

[Configuración de PostgreSQL para proyectos generados con jee2
18](#configuración-de-postgresql-para-proyectos-generados-con-jee2)

[Configuración de Oracle para proyectos generados con jee2
18](#configuración-de-oracle-para-proyectos-generados-con-jee2)

[Configuración de GlassFish para proyectos generados con jee2
19](#configuración-de-glassfish-para-proyectos-generados-con-jee2)

[Configuración de WildFly para proyectos generados con jee2
21](#configuración-de-wildfly-para-proyectos-generados-con-jee2)

[Ejecución de proyectos generados con jee2
23](#ejecución-de-proyectos-generados-con-jee2)

[Biblioteca 24](#biblioteca)

# Archivos necesarios para la instalación de Adalid y jee2

Para instalar **Adalid** y su plataforma **jee2** son necesarios los
siguientes archivos:

-   adalid-6.1.0.zip

-   third‑party‑6.1.zip

Estos archivos se encuentran en el directorio raíz del disco de
instalación. El archivo third‑party‑6.1.zip también se puede descargar
de Google Drive con [este
hipervínculo](https://drive.google.com/file/d/1Ht195TPfz8okpI9nvxAQ8R3ztCA63JCg/view?usp=sharing).

# Requisitos para la instalación

Los siguientes productos son necesarios para el funcionamiento de Adalid
y/o de los meta‑proyectos creados con el arquetipo
**meta‑jee2‑archetype** y/o de los proyectos (aplicaciones) generados
con la plataforma **jee2**. Las versiones corresponden a las versiones
mínimas requeridas. Teóricamente debería funcionar con versiones
superiores.

-   Windows 10 o superior.

-   Java JDK 21.\
    URL: <http://www.oracle.com/technetwork/java/javase/downloads>

-   NetBeans 23 o superior.\
    URL: <https://netbeans.apache.org/download/index.html>\
    \
    Alternativamente, Eclipse 2024-09 o superior.\
    URL: <https://www.eclipse.org/downloads>

-   WildFly versión 34 o superior.\
    URL: <http://wildfly.org/downloads/>\
    \
    Alternativamente, GlassFish 7 o superior\
    URL:
    <https://projects.eclipse.org/projects/ee4j.glassfish/downloads>

-   PostgreSQL 17.0 o superior.\
    URL: <https://www.postgresql.org/download/>\
    \
    Alternativamente, Oracle Express 21c.\
    URL:
    <http://www.oracle.com/technetwork/database/database-technologies/express-edition/downloads/index.html>

# Instalación de librerías de terceras partes

Para instalar las librerías de terceras partes siga los siguientes
pasos:

-   Descomprimir el archivo **third‑party‑6.1.zip** en la raíz de la
    unidad **C:**\
    \
    Esta acción crea el directorio **C:\\third‑party‑6.1**.\
    \
    **Nota**: si previamente ha instalado Adalid en **C:\\**, antes de
    ejecutar este paso debe eliminar o renombrar el directorio
    **third‑party‑6.1** de la versión anterior.

### Instalación de utilitarios para Windows

Para trabajar en Windows, se recomienda instalar el utilitario
**dos2unix** de SourceForge. Siga los siguientes pasos:

-   Si no dispone del zip del utilitario, descárguelo de la [página de
    descargas de
    SourceForge](http://sourceforge.net/projects/dos2unix/).

-   Para instalar, cree el subdirectorio **dos2unix** en el directorio
    **C:\\third‑party‑6.1\\tools**. **\
    **Luego descomprima el zip del utilitario en **dos2unix**. Esta
    acción debe crear los subdirectorios **bin** y **share** en
    **C:\\third‑party‑6.1\\tools\\dos2unix**. Los scripts de instalación
    generados podrán utilizar cualquier directorio de
    **C:\\third‑party‑6.1\\tools** cuyo nombre comience por
    **dos2unix**. Por ejemplo,
    **C:\\third‑party‑6.1\\tools\\dos2unix-7.5.2-win64**.

# Instalación de Adalid

Para instalar Adalid siga los siguientes pasos:

-   Crear el directorio **workspace**\
    \
    **Nota**: el directorio **workspace** puede ser creado en cualquier
    directorio [cuya ruta no contenga espacios en blanco]{.underline};
    en lo sucesivo se da por hecho que el directorio **workspace** se
    encuentra en la raíz de la unidad **C**.\
    \
    **ADVERTENCIA**: en Windows la variable SQLPATH de Oracle tiene un
    límite de 255 caracteres; si la ruta del directorio **workspace** es
    larga, o si el alias del proyecto (especificado en la [Generación de
    proyectos con la plataforma
    jee2](#generación-de-proyectos-con-la-plataforma-jee2)) es largo, la
    variable SQLPATH podría exceder ese límite y, como consecuencia,
    algunos scripts podrían fallar. Por lo tanto, para generar
    aplicaciones que utilicen Oracle como manejador de base de datos, es
    preferible crear el directorio **workspace** en la raíz de alguna
    unidad (que podría ser virtual).

<!-- -->

-   Descomprimir el archivo **adalid-6.1.0.zip** en **C:\\workspace**.\
    \
    Esta acción crea el directorio **C:\\workspace\\adalid\
    \
    Nota**: si previamente ha instalado Adalid en **C:\\workspace**,
    antes de ejecutar este paso debe eliminar o renombrar el directorio
    **adalid** de la versión anterior.

# Instalación de complementos para NetBeans

Adalid incluye algunos complementos para facilitar el trabajo con
NetBeans. Para instalar estos complementos siga los siguientes pasos:

-   Instalar el módulo de plantillas de código de Adalid.\
    \
    En el menú de barra de NetBeans, seleccione **Tools**.\
    \
    En el menú desplegable **Tools** seleccione **Plugins**.\
    \
    En la ventana **Plugins**, seleccione la pestaña **Downloaded**.\
    \
    En la pestaña **Downloaded**, haga clic en el botón **Add
    Plugins\...**\
    \
    En la ventana **Add Plugins**, busque el directorio
    **C:\\workspace\\adalid\\lib**, seleccione el archivo
    **adalid‑code‑templates.nbm** y haga clic en el botón **Open**.\
    \
    De regreso en la ventana **Plugins**, haga clic en el botón
    **Install**.\
    \
    ![](./instalacion-windows/media/image1.png)

-   Agregar las plantillas de archivos.\
    \
    En el menú de barra de NetBeans, seleccione **Tools**.\
    \
    En el menú desplegable **Tools** seleccione **Templates**.\
    \
    En la ventana **Template Manager**, seleccione la primera de las
    carpetas de la lista de plantillas y haga clic en el botón **New
    Folder**. Esta acción crea una carpeta **New Folder** dentro de la
    carpeta previamente seleccionada.\
    \
    En la ventana **Template Manager**, haga clic en el botón
    **Rename**.\
    \
    En la ventana **Rename template**, escriba **Adalid** en todos los
    campos y haga clic en el botón **OK**.\
    \
    De regreso en la ventana **Template Manager**, seleccione la carpeta
    **Adalid** en la lista de plantillas, arrástrela fuera de la carpeta
    que la contiene y suéltela entre otras dos carpetas cualesquiera.\
    \
    En la ventana **Template Manager**, seleccione la carpeta **Adalid**
    en la lista de plantillas (debería estar muy cerca del comienzo de
    la lista, ya que ésta se encuentra en orden alfabético) y haga clic
    en el botón **Add\...**\
    \
    En la ventana **Add Existing Template**, busque el directorio
    **C:\\workspace\\adalid\\source\\
    development\\resources\\freemarker\\file-templates\\entities**,
    seleccione uno cualquiera de los archivos y haga clic en el botón
    **Add**.\
    \
    Repita los pasos anteriores para agregar el resto de las plantillas
    que se encuentran en
    **C:\\workspace\\adalid\\source\\development\\resources\\freemarker\\file-templates\\entities**.\
    \
    ![](./instalacion-windows/media/image2.png)

-   Agregar la plantilla de licencia.\
    \
    En la ventana **Template Manager**, seleccione la carpeta
    **Licenses** en la lista de plantillas y haga clic en el botón
    **Add\...**\
    \
    En la ventana **Add Existing Template**, busque el directorio
    **C:\\workspace\\adalid\\source\\
    development\\resources\\freemarker\\file-templates\\licenses**,
    seleccione el archivo **license‑GNU.txt** y haga clic en el botón
    **Add**.\
    \
    ![](./instalacion-windows/media/image3.png)

-   Reiniciar NetBeans.

# Configuración de NetBeans para meta-proyectos

**A partir de la versión 6 los meta-proyectos requieren JDK 21**. Aun
cuando la plataforma Java predeterminada de NetBeans sea JDK 21, es
decir, "JDK 21 (Default)", se debe definir la plataforma "JDK 21" y
configurar los meta‑proyectos para que utilicen esa plataforma. La
plataforma se define con el "Java Platform Manager" de NetBeans. La
configuración se hace en la ventana de propiedades de cada
meta‑proyecto, en el elemento "Java Platform" de la categoría
"Build/Compile". Al configurar el meta‑proyecto, se agrega el elemento
netbeans.hint.jdkPlatform a su archivo nb‑configuration.xml; el valor de
netbeans.hint.jdkPlatform es el nombre de la plataforma, con un guion
bajo en lugar del espacio en blanco; es decir, JDK_21.

![](./instalacion-windows/media/image4.png)

![](./instalacion-windows/media/image5.png)

La clase *root‑package*.meta.util.config.CopyNetBeansFiles, en donde
*root‑package* corresponde al nombre del paquete raíz que se especificó
al crear el meta‑proyecto con el arquetipo, sirve para copiar archivos
de configuración de NetBeans del directorio de ejemplos al directorio
raíz del proyecto. Podrá copiar el archivo nb‑configuration.xml y/o el
archivo nbactions.xml.

# Creación de meta-proyectos con meta-jee2-archetype

Utilice el IDE para crear un meta‑proyecto utilizando el arquetipo
**meta‑jee2‑archetype**, cuyas coordenadas Maven se muestran en la
siguiente tabla.

  -----------------------------------------------------------------------
  Group Id         **org.proyecto-adalid.meta**
  ---------------- ------------------------------------------------------
  Artifact Id      **meta‑jee2‑archetype**

  Version          **6.1.0**

  Repository       <https://repo.maven.apache.org/maven2/>
  -----------------------------------------------------------------------

Por ejemplo, utilizando NetBeans se deben ejecutar los siguientes pasos:

-   En el menú de barra de NetBeans, seleccione **File**.

-   En el menú desplegable **File** seleccione **New Project...**

    -   Esta acción da inicio a la secuencia de pasos para la creación
        de proyectos:

        -   Paso 1: **Choose Project**

        -   Paso 2: **Maven Archetype**

        -   Paso 3: **Name and Location**

-   En el paso 1, **Choose Project**

    -   En la lista **Categories**, seleccione **Java with Maven**.

    -   En la lista **Projects**, seleccione **Project from Archetype**.

    -   Haga clic en el botón **Next**.

![](./instalacion-windows/media/image6.png)

-   En el paso 2, **Maven Archetype**

    -   Busque **meta‑jee2‑archetype** (basta con escribir **jee2** en
        el campo **Search**) y selecciónelo en la lista **Known
        Archetypes**; esta acción asigna valores a los siguientes
        campos:

        -   **Group ID**: org.proyecto-adalid.meta

        -   **Artifact ID**: meta‑jee2‑archetype

        -   **Version**: **6.1.0**

        -   **Repository**: <http://repo.maven.apache.org/maven2/>

    -   Haga clic en el botón **Next**.

![](./instalacion-windows/media/image7.png)

-   En el paso 3, **Name and Location**

    -   En el campo **Project Name**, escriba el nombre de su proyecto.
        El nombre determina el nombre del subdirectorio donde se creará
        el meta‑proyecto y también el **Artifact Id** de **Maven**; por
        lo tanto, tiene que cumplir con las convenciones de nomenclatura
        de Windows y también con las [convenciones de nomenclatura de
        Maven](https://maven.apache.org/guides/mini/guide-naming-conventions.html).
        Preferiblemente, el nombre comienza por una letra y solo
        contiene letras minúsculas y números.

    -   En el campo **Project Location**, escriba la ruta del directorio
        **workspace** creado en la [Instalación de
        Adalid](#instalación-de-utilitarios-para-windows).

    -   En el campo **Group Id**, escriba el nombre de su grupo. El
        nombre tiene que cumplir con las convenciones de nomenclatura de
        **Maven**.

    -   En el campo **Version**, escriba la versión de su proyecto. La
        versión tiene que cumplir con las convenciones de nomenclatura
        de **Maven**. Normalmente se comienza por la versión
        1.0-SNAPSHOT.

    -   En el campo **Package**, escriba el nombre del paquete raíz de
        su proyecto. El nombre tiene que cumplir con las convenciones de
        nomenclatura de **Java**.

    -   Haga clic en el botón **Finish**; esta acción genera el meta
        proyecto en el directorio **workspace**.

![](./instalacion-windows/media/image8.png)

# Actualización de meta-proyectos creados con una versión anterior

Para incorporar los cambios introducidos en esta versión, compare los
archivos de configuración e internacionalización de los meta‑proyectos
creados con versiones anteriores con los generados por el arquetipo de
esta versión. Específicamente, compare:

-   \\pom.xml

-   \\nbactions.xml

-   \\nb-configuration.xml

-   src\\main\\resources\\ assembly-lib.xml

-   src\\main\\resources\\bootstrapping.properties

-   src\\main\\resources\\log4j.properties

-   src\\main\\resources\\private.properties

-   \\src\\main\\resources\\adalid\\util\\Runner.properties

-   \\src\\main\\resources\\configuration\\NetBeans\\nbactions.xml

-   \\src\\main\\resources\\configuration\\NetBeans\\nb-configuration.xml

Sin restar importancia a los cambios introducidos en los demás archivos,
los más importantes están en los archivos pom.xml y private.properties.
En el archivo pom.xml:

-   Actualice la propiedad maven.compiler.release para utilizar Java JDK
    21.

\<properties\>

\<maven.compiler.release\>21\</maven.compiler.release\>

\</properties\>

-   Actualice las versiones de dependencias y plugins, comenzando por la
    dependencia de Adalid.

\<dependency\>

\<groupId\>org.proyecto-adalid\</groupId\>

\<artifactId\>adalid-alfa\</artifactId\>

\<version\>6.1.0\</version\>

\</dependency\>

En el archivo private.properties actualice el valor de las propiedades
correspondientes a variables de ambiente (propiedades cuyo nombre
comienza con environment.variable). Alternativamente, elimine todas esas
propiedades para utilizar los valores predeterminados de la nueva
versión.

Por último, se recomienda comparar y actualizar, o incluso reemplazar,
las clases generadas en el paquete util con las generadas por el
arquetipo de esta versión.

# Extensión de meta-proyectos creados con meta-jee2-archetype

Los meta‑proyectos creados con el arquetipo **meta‑jee2‑archetype**
sirven de base para el modelaje de sus aplicaciones. La ejecución de los
meta‑proyectos genera otros proyectos, que implementan las aplicaciones
modeladas.

Los meta‑proyectos creados con el arquetipo **meta‑jee2‑archetype**
incluyen los módulos predefinidos de la plataforma **jee2**: Control de
Acceso, Auditoría y Control de Pruebas. Por lo tanto, después de
finalizar la configuración, es posible generar y ejecutar una aplicación
con solo esos módulos, tal como se describe más adelante en esta misma
guía.

Para obtener información detallada sobre cómo extender los
meta‑proyectos creados con el arquetipo **meta‑jee2‑archetype** con
módulos propios de su aplicación, consulte la [Guía de
Meta‑Programación](#GuiaMetaProgramacion).

# Configuración de NetBeans para proyectos generados con jee2

***Plataforma Java***

Los proyectos generados incluyen los archivos de configuración de
NetBeans (archivos nb‑configuration.xml) de cada uno de los módulos
(EJB, Web, etc.) de la aplicación. Esos archivos contienen la definición
de la propiedad netbeans.hint.jdkPlatform, la cual identifica la
plataforma Java utilizada por los módulos. El valor generado para la
propiedad es JDK\_*versión-mayor*; El valor de *versión-mayor* se deriva
de la versión de Java que se establece en las clases **Maestro**,
mediante la instrucción putEnvironmentVariable, tal como se explica en
la sección [Generación de proyectos con la plataforma
jee2](#generación-de-proyectos-con-la-plataforma-jee2); la versión debe
coincidir con la versión de Java utilizada por el servidor de
aplicaciones (GlassFish o WildFly). A partir de la versión 6.0 se debe
utilizar Java JDK 21. Puede modificar los archivos nb‑configuration.xml
generados, ya que esos archivos solo se generan si no existen. Por otra
parte, mediante el Java Platform Manager de NetBeans, puede definir la
plataforma JDK 21. Note que, en lugar de un guion bajo, en el nombre de
la plataforma tiene un espacio en blanco entre JDK y *versión-mayor*.
Note también que, para utilizar la plataforma predeterminada de
NetBeans, JDK 21 (Default) en la siguiente imagen, se debe eliminar la
propiedad netbeans.hint.jdkPlatform de nb‑configuration.xml.

![](./instalacion-windows/media/image4.png)

***Servidor de aplicaciones***

Si desea construir (*build*) y ejecutar los proyectos generados con la
plataforma **jee2** utilizando NetBeans, entonces deberá instalar y
agregar al menos un servidor de aplicaciones a la configuración de
NetBeans, preferiblemente antes de generar el proyecto.

Puede utilizar GlassFish o, alternativamente, WildFly. Consulte la
documentación del servidor escogido para obtener información sobre su
instalación. Después de instalar el servidor de aplicaciones, debe
agregarlo a la configuración de NetBeans. Consulte la documentación de
NetBeans para obtener información sobre como agregar un nuevo servidor
de aplicaciones.

Cuando se utiliza WildFly como servidor de aplicaciones, los proyectos
generados con la plataforma **jee2** necesitan utilizar la configuración
completa y, por lo tanto, al agregar el servidor a NetBeans es necesario
especificar el archivo de configuración **standalone‑full.xml**.

![](./instalacion-windows/media/image9.png)

# Configuración de eclipse para proyectos generados con la plataforma jee2

Si desea construir (*build*) y ejecutar los proyectos generados con la
plataforma **jee2** utilizando eclipse, entonces deberá instalar y
agregar al menos un servidor de aplicaciones a la configuración de
eclipse, preferiblemente antes de generar el proyecto.

Puede utilizar GlassFish o, alternativamente, WildFly. Consulte la
documentación del servidor escogido para obtener información sobre su
instalación. Después de instalar el servidor, debe agregarlo a la
configuración de eclipse. Consulte la documentación de eclipse para
obtener información sobre como agregar un servidor de aplicaciones.

Cuando se utiliza WildFly como servidor de aplicaciones, los proyectos
generados con la plataforma **jee2** necesitan utilizar la configuración
completa y, por lo tanto, al agregar el servidor a eclipse es necesario
especificar el archivo de configuración **standalone‑full.xml**.

# Generación de proyectos con la plataforma jee2

Para generar proyectos con la plataforma **jee2** a partir de
meta‑proyectos creados con el arquetipo **meta‑jee2‑archetype** siga los
siguientes pasos:

-   Especificar la versión de los productos requeridos instalados para
    generar el proyecto (Java, GlassFish o WildFly, Oracle o
    PostgreSQL).\
    \
    Abra el meta‑proyecto creado con el arquetipo
    **meta‑jee2‑archetype**.\
    \
    El paquete *root‑package*.meta.proyecto, donde *root‑package*
    corresponde al nombre del paquete raíz que se especificó al crear el
    meta‑proyecto con el arquetipo, incluye una clase **Maestro** por
    cada variante de la plataforma **jee2**:\
    \
    Maestro101, para generar proyectos con PostgreSQL y GlassFish.\
    Maestro102, para generar proyectos con PostgreSQL y WildFly\
    Maestro111, para generar proyectos con Oracle y GlassFish\
    Maestro102, para generar proyectos con Oracle y WildFly.\
    \
    En las clases **Maestro**, las instrucciones putEnvironmentVariable
    establecen la versión de Java, GlassFish, WildFly, Oracle y
    PostgreSQL, etc. No es necesario especificar la versión de cada
    producto. Basta con especificar las versiones de los productos
    correspondientes a la variante de la plataforma **jee2** que va a
    utilizar para generar el proyecto. La variante se establece tal como
    se explica más adelante, en esta misma sección. Si no se establece
    la versión de alguno de los productos, entonces se utilizará el
    valor de la correspondiente propiedad **environment.variable** del
    archivo **private.properties** del meta-proyecto.

<!-- -->

-   Especificar el nombre del proyecto a generar en la clase
    **Maestro**.\
    \
    En las clases **Maestro**, la anotación \@MasterProject establece el
    alias del proyecto, el cual se utilizará como nombre del proyecto.
    Si lo desea, puede cambiar el alias para generar el proyecto con un
    nombre diferente. El alias solo puede contener letras minúsculas y
    números, debe comenzar por una letra, y no puede ser **jee2ap101**,
    **meta** o **workspace**. Se recomienda utilizar un alias que tenga
    el nombre de su proyecto como prefijo.\
    \
    **Nota**: en lo sucesivo se da por hecho que el alias y, por lo
    tanto, el nombre del proyecto generado es **xyz2ap101**.\
    \
    **ADVERTENCIA**: en Windows la variable SQLPATH de Oracle tiene un
    límite de 255 caracteres; si la ruta del directorio **workspace**
    (creado en la [Instalación de
    Adalid](#instalación-de-utilitarios-para-windows)) es larga, o si el
    alias del proyecto es largo, la variable SQLPATH podría exceder ese
    límite y, como consecuencia, algunos scripts podrían fallar. Por lo
    tanto, para generar aplicaciones que utilicen Oracle como manejador
    de base de datos, es preferible utilizar un alias de máximo 10
    caracteres de longitud.

-   Especificar la variante de la plataforma **jee2** a utilizar para
    generar el proyecto, mediante el argumento del método build en la
    siguiente instrucción:\
    \
    *Maestro*.class.getDeclaredConstructor().newInstance().build(*plataforma*);\
    \
    Las variantes disponibles son:\
    \
    PLATAFORMA_MAVEN_POSTGRESQL_GLASSFISH\
    PLATAFORMA_MAVEN_POSTGRESQL_WILDFLY\
    PLATAFORMA_MAVEN_ORACLE_GLASSFISH\
    PLATAFORMA_MAVEN_ORACLE_WILDFLY

-   Ejecutar la clase **Maestro**.\
    \
    Esta acción genera el proyecto **xyz2ap101** en el directorio
    **C:\\workspace\\xyz2ap101\\source\\ xyz2ap101**\
    \
    Consulte la documentación del IDE seleccionado para obtener
    información sobre cómo ejecutar una clase de un proyecto.

-   Construir (build) el proyecto **xyz2ap101**.\
    \
    Consulte la documentación del IDE seleccionado para obtener
    información sobre cómo construir un proyecto.

-   Construir (build) el proyecto **xyz2ap101-add-ons**.

# Configuración de proyectos generados con la plataforma jee2

Para configurar los proyectos generados con la plataforma **jee2** siga
los siguientes pasos:

-   Ejecutar el script **C:\\workspace\\xyz2ap101\\home‑setup.bat**.\
    \
    La clase *root‑package*.meta.util.windows.RunHomeSetup del
    meta‑proyecto sirve para ejecutar el script **home‑setup.bat**. El
    prefijo *root‑package* corresponde al nombre del paquete raíz que se
    especificó al crear el meta‑proyecto con el arquetipo.\
    \
    Antes de ejecutar RunHomeSetup, revise el valor de su campo DIR;
    éste debe ser el nombre del directorio raíz del proyecto, generado
    en el directorio **C:\\workspace**; el valor predeterminado de DIR
    sería el alias del proyecto; por ejemplo, xyz2ap101.

-   Revisar y, en caso de ser necesario, ajustar las variables de
    entorno que se establecen en los siguientes archivos del directorio
    **C:\\workspace\\xyz2ap101\\source\\management**:***\
    \
    *variables‑conf.bat\
    variables‑home.bat\
    variables‑java.bat**\
    \
    Si utiliza GlassFish:\
    \
    **asadmin.password\
    variables‑glassfish.bat\
    **\
    Si utiliza WildFly:\
    \
    **variables‑jboss.bat\
    **\
    Si utiliza PostgreSQL:\
    \
    **variables‑postgresql.bat\
    **\
    Si utiliza Oracle:\
    \
    **variables‑oracle.bat**

<!-- -->

-   Revisar y, en caso de ser necesario, ajustar las variables en el
    archivo **variables-home.bat** del directorio
    **C:\\workspace\\xyz2ap101\\source\\development\\resources\\scripts\\windows**.

Normalmente solo las variables definidas en el script
**variables‑home.bat** necesitan ser ajustadas a su ambiente de trabajo,
ya que los valores de las variables definidas en los demás archivos
coinciden con los valores predeterminados de los correspondientes
productos. Adicionalmente, para exportar archivos o generar informes con
procesos nativos del sistema operativo (vea la descripción de los
métodos **setExporterShellEnabled** y **setReporterShellEnabled** en la
[Guía de Meta‑Programación](#GuiaMetaProgramacion)), podría ser
necesario ajustar el valor de las variables EXPORTER_CLASSPATH y
REPORTER_CLASSPATH en el archivo **variables‑java.bat**.

Después de modificar los archivos del directorio
**C:\\workspace\\xyz2ap101\\source\\management**, puede verificar sus
cambios ejecutando el script **check‑variables.bat** que se encuentra en
ese mismo directorio. **ADVERTENCIA**: Si ejecuta nuevamente script
**home‑setup.bat**, los scripts son reemplazados con los scripts
predefinidos y, por lo tanto, se pierden los cambios realizados.

# Configuración de PostgreSQL para proyectos generados con jee2

Por lo general, la base de datos se configura conjuntamente con el
servidor de aplicaciones, ejecutando el script **install.bat**, según se
explica más adelante, en las secciones "Configuración de GlassFish para
proyectos generados con jee2" y "Configuración de WildFly para proyectos
generados con jee2". Para configurar PostgreSQL para los proyectos
generados con la plataforma **jee2**, sin configurar un servidor de
aplicaciones, siga los siguientes pasos:

-   Iniciar PostgreSQL.

-   Ejecutar el script
    **C:\\workspace\\xyz2ap101\\source\\management\\resources\\scripts\\windows\\
    postgresql\\createdb.bat**.

-   Ejecutar el script
    **C:\\workspace\\xyz2ap101\\source\\management\\resources\\scripts\\windows\\
    postgresql\\makedb.bat**.

El servidor de base de datos puede no estar instalado en el mismo
computador que el servidor de aplicaciones. En esos casos es necesario
instalar el Cliente PostgreSQL en el computador donde esté instalado el
servidor de aplicaciones.

# Configuración de Oracle para proyectos generados con jee2

Por lo general, la base de datos se configura conjuntamente con el
servidor de aplicaciones, ejecutando el script **install.bat**, según se
explica más adelante, en las secciones "Configuración de GlassFish para
proyectos generados con jee2" y "Configuración de WildFly para proyectos
generados con jee2". Para configurar Oracle para los proyectos generados
con la plataforma **jee2**, sin configurar un servidor de aplicaciones,
siga los siguientes pasos:

-   Iniciar Oracle.

-   Ejecutar el script
    **C:\\workspace\\xyz1ap101\\source\\management\\resources\\scripts\\windows\\
    oracle\\createdb.bat**.

-   Ejecutar el script
    **C:\\workspace\\xyz1ap101\\source\\management\\resources\\scripts\\windows\\
    oracle\\makedb.bat**.

El servidor de base de datos puede no estar instalado en el mismo
computador que el servidor de aplicaciones. En esos casos es necesario
instalar el Cliente Oracle en el computador donde esté instalado el
servidor de aplicaciones.

# Configuración de GlassFish para proyectos generados con jee2

Para configurar GlassFish para los proyectos generados con la plataforma
**jee2** siga los siguientes pasos:

-   Detener GlassFish y hacer una copia de respaldo de los siguientes
    archivos:\
    \
    ***domain1*\\config\\default‑web.xml\
    *domain1*\\config\\domain.xml**\
    \
    **Nota**: utilizando NetBeans, puede conocer la ruta y el nombre del
    subdirectorio ***domain1***.\
    En el menú de barra de NetBeans, seleccione **Window**; en el menú
    desplegable **Window**, seleccione **Services**; en la ventana
    **Services**, expanda el nodo **Servers**, haga clic‑derecho en el
    nodo **GlassFish Server** y seleccione **Properties**; en la pestaña
    **Common**, las propiedades **Domains folder** y **Domain** muestran
    la ruta y el nombre del subdirectorio del dominio en el que se
    desplegaría la aplicación, respectivamente; el subdirectorio del
    dominio predeterminado es **domain1**.\
    \
    ![](./instalacion-windows/media/image10.png)

<!-- -->

-   Copiar el archivo **log4j.properties** del directorio
    **C:\\workspace\\xyz2ap101\\source\\
    management\\setup\\config\\log4j\\glassfish** al subdirectorio
    **config** del subdirectorio **domain1**. En la propiedad
    **log4j.appender.rolling.file**, reemplace GLASSFISH_HOME con la
    ruta completa del directorio de inicio de GlassFish, usando barras
    oblicuas en lugar de barras oblicuas invertidas; por ejemplo
    C:/glassfish-7.0.

-   Ejecutar el script **install.bat**. Los scripts de instalación son
    generados en un subdirectorio de
    **C:\\workspace\\xyz2ap101\\source\\management\\resources\\scripts\\windows\\release**;
    el nombre del subdirectorio depende de la base de datos. Ejecute
    **oracle\\glassfish\\install.bat** o
    **postgresql\\glassfish\\install.bat**, dependiendo de la base de
    datos seleccionada para generar su aplicación.\
    \
    La clase *root‑package*.meta.util.windows.RunSetupScript del
    meta‑proyecto sirve para ejecutar el script **install.bat**. El
    prefijo *root‑package* corresponde al nombre del paquete raíz que se
    especificó al crear el meta‑proyecto con el arquetipo.\
    \
    Antes de ejecutar RunSetupScript, revise el valor de su campo DIR;
    éste debe ser la ruta del directorio de scripts de instalación del
    proyecto, relativa al directorio **C:\\workspace**; para el proyecto
    **xyz2ap101**, el valor predeterminado de DIR sería
    xyz2ap101/source/management/resources/scripts/windows/release.

# Configuración de WildFly para proyectos generados con jee2

Los proyectos generados con la plataforma **jee2** necesitan utilizar la
configuración completa de WildFly, es decir, el archivo de configuración
**standalone‑full.xml**.

Para configurar WildFly para los proyectos generados con la plataforma
**jee2** siga los siguientes pasos:

-   Detener WildFly.

<!-- -->

-   Ejecutar el script **before-install-or-upgrade.bat** generado en
    **C:\\workspace\\xyz2ap101\\source\\
    management\\resources\\scripts\\windows\\release\\jboss**. Este
    script crea copias de respaldo de los archivos de WildFly que deben
    ser modificados; éstos son:\
    \
    ***JBOSS_HOME*\\bin\\jboss-cli.xml\
    *JBOSS_HOME*\\bin\\standalone.conf.bat\
    *JBOSS_HOME*\\modules\\system\\layers\\base\\org\\eclipse\\persistence\\main\\module.xml\
    *JBOSS_HOME*\\standalone\\configuration\\standalone‑full.xml\
    \
    **Las copias se crean en el directorio
    **JBOSS_HOME\\*aaaammdd*-*hhmm*-before-xyz2ap101**, donde
    ***aaaammdd*** y ***hhmm*** corresponden a la fecha y hora de
    ejecución del script.\
    \
    La clase *root‑package*.meta.util.windows.RunSetupScript del
    meta‑proyecto sirve para ejecutar el script
    **before-install-or-upgrade.bat**. El prefijo *root‑package*
    corresponde al nombre del paquete raíz que se especificó al crear el
    meta‑proyecto con el arquetipo.\
    \
    Antes de ejecutar RunSetupScript, revise el valor de su campo DIR;
    éste debe ser la ruta del directorio de scripts de instalación del
    proyecto, relativa al directorio **C:\\workspace**; para el proyecto
    **xyz2ap101**, el valor predeterminado de DIR sería
    xyz2ap101/source/management/resources/scripts/windows/release.

<!-- -->

-   Configurar CLI para que resuelva automáticamente los valores de
    parámetros y argumentos, estableciendo el valor de
    **resolve-parameter-values** en **true** en el archivo
    **jboss-cli.xml**.

> \<resolve-parameter-values\>true\</resolve-parameter-values\>

-   Ajustar los parámetros de la JVM en el archivo
    **standalone.conf.bat**. Si utiliza NetBeans, puede ajustar los
    parámetros de la JVM en las propiedades del servidor WildFly. Se
    recomienda dar a WildFly tanta memoria como sea posible sin afectar
    negativamente los demás procesos que ejecutan en el mismo servidor.
    Utilice los argumentos de JVM **-Xms** y **-Xmx** para configurar el
    mínimo y el máximo de memoria RAM disponible para WildFly. Se
    recomienda configurarlos con el mismo valor. Utilice
    **‑XX:MetaspaceSize** y **‑XX:MaxMetaspaceSize** para configurar el
    Metaspace; se recomienda mantener la proporción entre ambos valores.
    Concretamente, en la línea que establece la variable **JAVA_OPTS**,
    o **JBOSS_JAVA_SIZING**, dependiendo de la versión de WildFly, se
    debe cambiar:\
    \
    **‑Xms64m** al menos por **‑Xms1g**\
    **‑Xmx512m** al menos por **‑Xmx4g**\
    **‑XX:MetaspaceSize=96m** al menos por **‑XX:MetaspaceSize=384m**\
    **‑XX:MaxMetaspaceSize=256m** al menos por
    **‑XX:MaxMetaspaceSize=1g**\
    **\
    **Agregue los parámetros de su configuración regional; por ejemplo:\
    \
    **-Duser.language=es\
    -Duser.country=VE\
    **\
    Adicionalmente se recomienda agregar:\
    \
    **-XX:+UseParallelGC**

> **Nota**: si utiliza NetBeans, puede ajustar los parámetros de la JVM
> en la ventana Servers.
>
> ![](./instalacion-windows/media/image11.png)

-   Ejecutar el script **install.bat**. Los scripts de instalación son
    generados en un subdirectorio de
    **C:\\workspace\\xyz2ap101\\source\\management\\resources\\scripts\\windows\\release**.
    Ejecute **oracle\\jboss\\install.bat** o
    **postgresql\\jboss\\install.bat**, dependiendo de la base de datos
    seleccionada para generar su aplicación.\
    \
    La clase *root‑package*.meta.util.windows.RunSetupScript del
    meta‑proyecto sirve para ejecutar el script **install.bat**. El
    prefijo *root‑package* corresponde al nombre del paquete raíz que se
    especificó al crear el meta‑proyecto con el arquetipo.\
    \
    Antes de ejecutar RunSetupScript, revise el valor de su campo DIR;
    éste debe ser la ruta del directorio de scripts de instalación del
    proyecto, relativa al directorio **C:\\workspace**; para el proyecto
    **xyz2ap101**, el valor predeterminado de DIR sería
    xyz2ap101/source/management/resources/scripts/windows/release.

-   Copiar el archivo **log4j.properties** del directorio
    **C:\\workspace\\xyz2ap101\\source\\
    management\\setup\\config\\log4j\\wildfly** al subdirectorio
    **standalone\\configuration** de WildFly. En la propiedad
    **log4j.appender.rolling.file**, reemplace WILDFLY_HOME con la ruta
    completa del directorio de inicio de WildFly, usando barras oblicuas
    en lugar de barras oblicuas invertidas; por ejemplo,
    C:/wildfly-34.0.1.Final.

# Ejecución de proyectos generados con jee2

Para ejecutar los proyectos generados con la plataforma **jee2** siga
los siguientes pasos:

-   Ejecutar el proyecto **xyz2ap101** utilizando el IDE.\
    \
    El IDE debería iniciar el navegador web y abrir la página **Inicio
    de Sesión** de la aplicación. Si esto no sucede, inicie el navegador
    y abra la página **http://localhost:8080/xyz2ap101‑web/**.\
    \
    ![](./instalacion-windows/media/image12.png)

-   Iniciar sesión en la aplicación\
    \
    Utilice el usuario **admin** y la contraseña **sesamo**. Al comenzar
    la sesión de trabajo se abre la página del **Menú Principal**.\
    \
    ![](./instalacion-windows/media/image13.png)

# Biblioteca

La documentación de esta versión se puede descargar de [Google
Drive](https://drive.google.com/drive/folders/1Xu7Da1KBeoT-o80qSGTkYxfUZ30_qpGl?usp=sharing).

### Guía de Instalación y Configuración en ambientes Linux

[Descargar
PDF](https://drive.google.com/file/d/1KqiveD-i8N4XbmeMqaAln5d9o79pMTek/view?usp=sharing)

-   Archivos necesarios para la instalación de Adalid y jee2

-   Requisitos para la instalación

-   Instalación de librerías de terceras partes

-   Instalación de Adalid

-   Instalación de complementos para NetBeans

-   Creación de meta-proyectos con meta-jee2-archetype

-   Configuración de NetBeans para meta-proyectos

-   Actualización de meta-proyectos creados con la versión anterior

-   Extensión de meta-proyectos creados con meta-jee2-archetype

-   Configuración de NetBeans para proyectos generados con jee2

-   Configuración de eclipse para proyectos generados con la plataforma
    jee2

-   Generación de proyectos con la plataforma jee2

-   Configuración de proyectos generados con la plataforma jee2

-   Configuración de PostgreSQL para proyectos generados con jee2

-   Configuración de Oracle para proyectos generados con jee2

-   Configuración de GlassFish para proyectos generados con jee2

-   Configuración de WildFly para proyectos generados con jee2

### Guía de Instalación y Configuración en ambientes Windows

[Descargar
PDF](https://drive.google.com/file/d/1JPc3u25N0LzVMpdNBAEbEHDdm7erZKEC/view?usp=sharing)

-   Archivos necesarios para la instalación de Adalid y jee2

-   Requisitos para la instalación

-   Instalación de librerías de terceras partes

-   Instalación de utilitarios para Windows

-   Instalación de Adalid

-   Instalación de complementos para NetBeans

-   Creación de meta-proyectos con meta-jee2-archetype

-   Configuración de NetBeans para meta-proyectos

-   Actualización de meta-proyectos creados con la versión anterior

-   Extensión de meta-proyectos creados con meta-jee2-archetype

-   Configuración de NetBeans para proyectos generados con jee2

-   Configuración de eclipse para proyectos generados con la plataforma
    jee2

-   Generación de proyectos con la plataforma jee2

-   Configuración de proyectos generados con la plataforma jee2

-   Configuración de PostgreSQL para proyectos generados con jee2

-   Configuración de Oracle para proyectos generados con jee2

-   Configuración de GlassFish para proyectos generados con jee2

-   Configuración de WildFly para proyectos generados con jee2

-   Ejecución de proyectos generados con jee2

### Guía de Meta-Programación

[Descargar
PDF](https://drive.google.com/file/d/1wfU1f1X3cvrZop4DvueTSIaHLoXzq2mm/view?usp=sharing)

-   Meta programación de entidades

-   Meta programación de operaciones de negocio

-   Meta programación de proyectos

-   Generación de datos

-   Apéndice 1: Meta-entidades predefinidas de jee2

-   Apéndice 2: Comparaciones con StandardRelationalOp

-   Apéndice 3: Creación y administración de la base de datos

-   Apéndice 4: Configuración y administración del servidor Java EE

-   Apéndice 5: Refinación de aplicaciones jee2

-   Apéndice 6: Uso de los servicios Web generados

-   Apéndice 7: Generación de meta-java a partir de una base de datos

-   Apéndice 8: Generación del archivo zip de instalación

### Guía de Operación

[Descargar
PDF](https://drive.google.com/file/d/1UEyPgaCLNaVLr_f258Pc9-tF_WDhZwK6/view?usp=sharing)

-   Interfaz de Usuario

-   Servicios básicos de la plataforma jee2

-   Servicios complementarios de la plataforma jee2

-   Módulos genéricos de la plataforma jee2

### Manual de Referencia

[Descargar
PDF](https://drive.google.com/file/d/1nldO7m0QxbpAqterUAkjaJDaxee44R11/view?usp=sharing)

-   Archivos bootstrapping.properties

-   Archivos de propiedades de plataformas

-   Archivos de propiedades de plantillas

### Uso de Servicios en la Nube

[Descargar
PDF](https://drive.google.com/file/d/1w2_EqJ7xXspT_QbshbXDhm8ZgjvGOD8B/view?usp=sharing)

-   Uso de Google reCAPTCHA

-   Uso de Google Maps Embed API

-   Uso de Telemo SMS

-   Uso de Twilio SMS

### Guía de Complementos Extraoficiales

[Descargar
PDF](https://drive.google.com/file/d/1H62IRuLelRMktXB9ZjP7hY-h_tgK4b9R/view?usp=sharing)

-   Definición y generación de máquinas de estado

-   Generación de diagramas UML

-   Generación de archivos de ayuda en-línea
