Proyecto Adalid, Plataforma jee2, versión 7.0\
Guía de Instalación y Configuración en ambiente Windows
=======================================================

# Tabla de Contenido

[Archivos necesarios para la instalación de Adalid y
jee2](#archivos-necesarios-para-la-instalación-de-adalid-y-jee2)

[Requisitos para la instalación](#requisitos-para-la-instalación)

[Requisitos para el desarrollo de
aplicaciones](#requisitos-para-el-desarrollo-de-aplicaciones)

[Instalación de librerías de terceras
partes](#instalación-de-librerías-de-terceras-partes)

[Instalación de Adalid](#instalación-de-adalid)

[Instalación de complementos para
NetBeans](#instalación-de-complementos-para-netbeans)

[Configuración de NetBeans para
meta-proyectos](#configuración-de-netbeans-para-meta-proyectos)

[Creación de meta-proyectos con
meta-jee2-archetype](#creación-de-meta-proyectos-con-meta-jee2-archetype)

[Actualización de meta-proyectos creados con una versión
anterior](#actualización-de-meta-proyectos-creados-con-una-versión-anterior)

[Extensión de meta-proyectos creados con
meta-jee2-archetype](#extensión-de-meta-proyectos-creados-con-meta-jee2-archetype)

[Configuración de NetBeans para proyectos generados con
jee2](#configuración-de-netbeans-para-proyectos-generados-con-jee2)

[Configuración de eclipse para proyectos generados con la plataforma
jee2](#configuración-de-eclipse-para-proyectos-generados-con-la-plataforma-jee2)

[Generación de proyectos con la plataforma
jee2](#generación-de-proyectos-con-la-plataforma-jee2)

[Configuración de proyectos generados con la plataforma
jee2](#configuración-de-proyectos-generados-con-la-plataforma-jee2)

[Configuración de PostgreSQL para proyectos generados con
jee2](#configuración-de-postgresql-para-proyectos-generados-con-jee2)

[Configuración de Oracle para proyectos generados con
jee2](#configuración-de-oracle-para-proyectos-generados-con-jee2)

[Configuración de GlassFish para proyectos generados con
jee2](#configuración-de-glassfish-para-proyectos-generados-con-jee2)

[Configuración de WildFly para proyectos generados con
jee2](#configuración-de-wildfly-para-proyectos-generados-con-jee2)

[Configuración del servidor de aplicaciones para utilizar Single
Sign-On](#configuración-del-servidor-de-aplicaciones-para-utilizar-single-sign-on)

[Configuración del servidor de aplicaciones para autenticar contra
LDAP](#configuración-del-servidor-de-aplicaciones-para-autenticar-contra-ldap)

[Ejecución de proyectos generados con
jee2](#ejecución-de-proyectos-generados-con-jee2)

[Biblioteca](#biblioteca)

# Archivos necesarios para la instalación de Adalid y jee2

Para instalar **Adalid** y su plataforma **jee2** son necesarios los
siguientes archivos:

- adalid-7.0.0.zip

- third‑party‑7.0.zip

Estos archivos se encuentran en el directorio raíz del disco de
instalación. El archivo third‑party‑7.0.zip también se puede descargar
de Google Drive con [este
hipervínculo](https://drive.google.com/file/d/1JNbg28G1nmjhgxi0aqSbF1lS6yHrQipd/view?usp=sharing).

# Requisitos para la instalación

Los siguientes productos son necesarios para el funcionamiento de Adalid
y/o de los meta‑proyectos creados con el arquetipo
**meta‑jee2‑archetype** y/o de los proyectos (aplicaciones) generados
con la plataforma **jee2**. Las versiones corresponden a las versiones
sugeridas. Teóricamente debería funcionar con versiones superiores.

- Windows 11

- Java JDK 25\
  URL: <https://www.oracle.com/java/technologies/downloads>

- WildFly versión 41 (Jakarta EE 11)\
  URL: <https://wildfly.org/downloads>\
  \
  Alternativamente, GlassFish 8 (Jakarta EE 11)\
  URL: <https://projects.eclipse.org/projects/ee4j.glassfish/downloads>

- PostgreSQL 18.0\
  URL: <https://www.postgresql.org/download>\
  \
  Alternativamente, Oracle Database 26ai Free\
  URL: <https://www.oracle.com/database/free/get-started/#windows>

# Requisitos para el desarrollo de aplicaciones

Los siguientes productos son necesarios para el desarrollo de
aplicaciones con la plataforma **jee2**. Las versiones corresponden a
las versiones sugeridas.

- IDE que utilice Maven y soporte el desarrollo de aplicaciones con JDK
  25 y Jakarta EE 11.\
  Por ejemplo:

  - NetBeans 30\
    URL: <https://netbeans.apache.org/download>

  - Eclipse IDE for Enterprise Java and Web Developers 2026-03\
    URL: <https://www.eclipse.org/downloads/packages>

# Instalación de librerías de terceras partes

Para instalar las librerías de terceras partes siga los siguientes
pasos:

- Descomprimir el archivo **third‑party‑7.0.zip** en la raíz de la
  unidad **C:**\
  \
  Esta acción crea el directorio **C:\third‑party‑7.0**.\
  \
  **Nota**: si previamente ha instalado Adalid en **C:\\**, antes de
  ejecutar este paso debe eliminar o renombrar el directorio
  **third‑party‑7.0** previamente instalado.

## Instalación de utilitarios para Windows

Para trabajar en Windows, se recomienda instalar los utilitarios
**FileTouch** de SoftTree Technologies y **dos2unix** y **FART** de
SourceForge. Siga los siguientes pasos:

- Descargue **FileTouch** de la [página de descargas de SoftTree
  Technologies](http://www.softtreetech.com/24x7/archive/47.htm).

- Descomprima y copie el archivo **FileTouch.exe** en
  **C:\third‑party‑7.0\tools\FileTouch**.

- Descargue el zip de **dos2unix** de la [página de descargas de
  SourceForge](http://sourceforge.net/projects/dos2unix/).

- Cree el subdirectorio **dos2unix** en el directorio
  **C:\third‑party‑7.0\tools**. **\**
  Luego descomprima el zip del utilitario en **dos2unix**. Esta acción
  debe crear los subdirectorios **bin** y **share** en
  **C:\third‑party‑7.0\tools\dos2unix**. Los scripts de instalación
  generados podrán utilizar cualquier directorio de
  **C:\third‑party‑7.0\tools** cuyo nombre comience por **dos2unix**.
  Por ejemplo, **C:\third‑party‑7.0\tools\dos2unix-7.5.4-win64**.

- Descargue el zip de **dos2unix** de la [página de descargas de
  SourceForge](http://sourceforge.net/projects/dos2unix/).

- Descomprima y copie el archivo **fart.exe** en
  **C:\third‑party‑7.0\tools\\fart**.

# Instalación de Adalid

Para instalar Adalid siga los siguientes pasos:

- Crear el directorio **workspace**<!-- -->`  `<!-- -->**Nota**: el
  directorio **workspace** puede ser creado en cualquier directorio
  <u>cuya ruta no contenga espacios en blanco</u>; en lo sucesivo se da
  por hecho que el directorio **workspace** se encuentra en la raíz de
  la unidad **C**.\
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

- Descomprimir el archivo **adalid-7.0.0.zip** en
  **C:\workspace**.`  `Esta acción crea el directorio
  **C:\workspace\adalid\
  \
  Nota**: si previamente ha instalado Adalid en **C:\workspace**, antes
  de ejecutar este paso debe eliminar o renombrar el directorio
  **adalid** de la versión anterior.

# Instalación de complementos para NetBeans

Adalid incluye algunos complementos para facilitar el trabajo con
NetBeans. Para instalar estos complementos siga los siguientes pasos:

- Instalar el módulo de plantillas de código de Adalid.\
  \
  En el menú de barra de NetBeans, seleccione **Tools**.\
  \
  En el menú desplegable **Tools** seleccione **Plugins**.\
  \
  En la ventana **Plugins**, seleccione la pestaña **Downloaded**.\
  \
  En la pestaña **Downloaded**, haga clic en el botón **Add
  Plugins...**\
  \
  En la ventana **Add Plugins**, busque el directorio
  **C:\workspace\adalid\lib**, seleccione el archivo
  **adalid‑code‑templates.nbm** y haga clic en el botón **Open**.\
  \
  De regreso en la ventana **Plugins**, haga clic en el botón
  **Install**.\
  \
  ![](./instalacion-windows/media/image1.png)

- Agregar las plantillas de archivos.\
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
  En la ventana **Template Manager**, haga clic en el botón **Rename**.\
  \
  En la ventana **Rename template**, escriba **Adalid** en todos los
  campos y haga clic en el botón **OK**.\
  \
  De regreso en la ventana **Template Manager**, seleccione la carpeta
  **Adalid** en la lista de plantillas, arrástrela fuera de la carpeta
  que la contiene y suéltela entre otras dos carpetas cualesquiera.\
  \
  En la ventana **Template Manager**, seleccione la carpeta **Adalid**
  en la lista de plantillas (debería estar muy cerca del comienzo de la
  lista, ya que ésta se encuentra en orden alfabético) y haga clic en el
  botón **Add...**\
  \
  En la ventana **Add Existing Template**, busque el directorio
  **C:\workspace\adalid\source\\
  development\resources\freemarker\file-templates\entities**, seleccione
  uno cualquiera de los archivos y haga clic en el botón **Add**.\
  \
  Repita los pasos anteriores para agregar el resto de las plantillas
  que se encuentran en
  **C:\workspace\adalid\source\development\resources\freemarker\file-templates\entities**.\
  \
  ![](./instalacion-windows/media/image2.png)

- Agregar la plantilla de licencia.\
  \
  En la ventana **Template Manager**, seleccione la carpeta **Licenses**
  en la lista de plantillas y haga clic en el botón **Add...**\
  \
  En la ventana **Add Existing Template**, busque el directorio
  **C:\workspace\adalid\source\\
  development\resources\freemarker\file-templates\licenses**, seleccione
  el archivo **license‑GNU.txt** y haga clic en el botón **Add**.\
  \
  ![](./instalacion-windows/media/image3.png)

- Reiniciar NetBeans.

# Configuración de NetBeans para meta-proyectos

**A partir de la versión 7.0.0 los meta-proyectos requieren JDK 25**.
Aun cuando la plataforma Java predeterminada de NetBeans sea **JDK 25**,
en otras palabras, aun cuando la plataforma **JDK 25 (Default)** esté
definida, se debe definir la plataforma **JDK 25** y configurar los
meta‑proyectos creados con versiones anteriores de **jee2** para que
utilicen esa plataforma. Note que el nombre de la plataforma tiene un
solo espacio en blanco entre **JDK** y **25**. La plataforma se define
con el **Java Platform Manager** de NetBeans y la configuración se puede
hacer en la ventana de propiedades de cada meta‑proyecto, en el elemento
**Java Platform** de la categoría **Build/Compile**. Al configurar el
meta‑proyecto, se agrega el elemento **netbeans.hint.jdkPlatform** a su
archivo **nb‑configuration.xml**; el valor de
**netbeans.hint.jdkPlatform** es el nombre de la plataforma, con un
guion bajo en lugar del espacio en blanco; es decir, **JDK_25**. Por
ejemplo:

``` java
<?xml version="1.0" encoding="UTF-8"?>
<project-shared-configuration>
    <properties xmlns="http://www.netbeans.org/ns/maven-properties-data/1">
        <netbeans.hint.jdkPlatform>JDK_25</netbeans.hint.jdkPlatform>
    </properties>
</project-shared-configuration>
```

**NOTA**: Se recomienda mantener **JDK 21** como plataforma Java
predeterminada de NetBeans.

![](./instalacion-windows/media/image4.png)

![](./instalacion-windows/media/image5.png)

La clase `root‑package.meta.util.config.CopyNetBeansFiles`, en donde
`root‑package` corresponde al nombre del paquete raíz que se especificó
al crear el meta‑proyecto con el arquetipo, sirve para copiar archivos
de configuración de NetBeans del directorio de ejemplos al directorio
raíz del proyecto. Podrá copiar el archivo nb‑configuration.xml y/o el
archivo nbactions.xml.

# Creación de meta-proyectos con meta-jee2-archetype

Utilice el IDE para crear un meta‑proyecto utilizando el arquetipo
**meta‑jee2‑archetype**, cuyas coordenadas Maven se muestran en la
siguiente tabla.

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 23%" />
<col style="width: 76%" />
</colgroup>
<thead>
<tr>
<th><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a><span class="bu">Group</span> Id</span></code></pre></div></th>
<th><strong>org.proyecto-adalid.meta</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a>Artifact Id</span></code></pre></div></td>
<td><strong>meta‑jee2‑archetype</strong></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a>Version</span></code></pre></div></td>
<td><strong>7.0.0</strong></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a>Repository</span></code></pre></div></td>
<td><a
href="https://repo.maven.apache.org/maven2/">https://repo.maven.apache.org/maven2/</a></td>
</tr>
</tbody>
</table>

Por ejemplo, utilizando NetBeans se deben ejecutar los siguientes pasos:

- En el menú de barra de NetBeans, seleccione **File**.

- En el menú desplegable **File** seleccione **New Project…**

  - Esta acción da inicio a la secuencia de pasos para la creación de
    proyectos:

    - Paso 1: **Choose Project**

    - Paso 2: **Maven Archetype**

    - Paso 3: **Name and Location**

- En el paso 1, **Choose Project**

  - En la lista **Categories**, seleccione **Java with Maven**.

  - En la lista **Projects**, seleccione **Project from Archetype**.

  - Haga clic en el botón **Next**.

![](./instalacion-windows/media/image6.png)

- En el paso 2, **Maven Archetype**

  - Busque **meta‑jee2‑archetype** (basta con escribir **jee2** en el
    campo **Search**) y selecciónelo en la lista **Known Archetypes**;
    esta acción asigna valores a los siguientes campos:

    - **Group ID**: org.proyecto-adalid.meta

    - **Artifact ID**: meta‑jee2‑archetype

    - **Version**: **7.0.0**

    - **Repository**: <http://repo.maven.apache.org/maven2/>

  - Haga clic en el botón **Next**.

![](./instalacion-windows/media/image7.png)

- En el paso 3, **Name and Location**

  - En el campo **Project Name**, escriba el nombre de su proyecto. El
    nombre determina el nombre del subdirectorio donde se creará el
    meta‑proyecto y también el **Artifact Id** de **Maven**; por lo
    tanto, tiene que cumplir con las convenciones de nomenclatura de
    Windows y también con las [convenciones de nomenclatura de
    Maven](https://maven.apache.org/guides/mini/guide-naming-conventions.html).
    Preferiblemente, el nombre comienza por una letra y solo contiene
    letras minúsculas y números.

  - En el campo **Project Location**, escriba la ruta del directorio
    **workspace** creado en la [Instalación de
    Adalid](#instalación-de-utilitarios-para-windows).

  - En el campo **Group Id**, escriba el nombre de su grupo. El nombre
    tiene que cumplir con las convenciones de nomenclatura de **Maven**.

  - En el campo **Version**, escriba la versión de su proyecto. La
    versión tiene que cumplir con las convenciones de nomenclatura de
    **Maven**. Normalmente se comienza por la versión 1.0-SNAPSHOT.

  - En el campo **Package**, escriba el nombre del paquete raíz de su
    proyecto. El nombre tiene que cumplir con las convenciones de
    nomenclatura de **Java**.

  - Haga clic en el botón **Finish**; esta acción genera el meta
    proyecto en el directorio **workspace**.

![](./instalacion-windows/media/image8.png)

# Actualización de meta-proyectos creados con una versión anterior

Para incorporar los cambios introducidos en esta versión, compare los
archivos de configuración e internacionalización de los meta‑proyectos
creados con versiones anteriores con los generados por el arquetipo de
esta versión. Específicamente, compare:

- \pom.xml

- \nbactions.xml

- \nb-configuration.xml

- src\main\resources\\ assembly-lib.xml

- src\main\resources\bootstrapping.properties

- src\main\resources\log4j2.xml

- src\main\resources\private.properties

- \src\main\resources\adalid\util\Runner.properties

- \src\main\resources\configuration\NetBeans\nbactions.xml

- \src\main\resources\configuration\NetBeans\nb-configuration.xml

Sin restar importancia a los cambios introducidos en los demás archivos,
los más importantes están en los archivos pom.xml y private.properties.
En el archivo pom.xml:

- Actualice la propiedad `maven.compiler.release` para utilizar Java
  **JDK 25**.

``` java
    <properties>
        <maven.compiler.release>25</maven.compiler.release>
    </properties>
```

- Actualice las versiones de dependencias y plugins, comenzando por la
  dependencia de Adalid.

``` java
        <dependency>
            <groupId>org.proyecto-adalid</groupId>
            <artifactId>adalid-alfa</artifactId>
            <version>7.0.0</version>
        </dependency>
```

En el archivo private.properties actualice el valor de las propiedades
correspondientes a variables de ambiente (propiedades cuyo nombre
comienza con `environment.variable`). Alternativamente, elimine todas
esas propiedades para utilizar los valores predeterminados de la nueva
versión.

Además, copie los archivos que se agregaron En la versión 7.0.0:

- \src\main\resources\html\en\project.html

- \src\main\resources\html\es\project.html

- \src\main\resources\tools\quill-editor.html

Por último, se recomienda comparar y actualizar, o incluso reemplazar,
las clases generadas en el paquete `util` con las generadas por el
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

Los proyectos generados con la plataforma **jee2** incluyen los archivos
de configuración de NetBeans (archivos **nb‑configuration.xml**) de cada
uno de los módulos (EJB, Web, etc.) de la aplicación. Esos archivos
contienen la definición de la propiedad **netbeans.hint.jdkPlatform**,
la cual identifica la plataforma Java utilizada por los módulos. El
valor generado para la propiedad es **JDK\_*versión-mayor***; El valor
de ***versión-mayor*** se deriva de la versión de Java que se establece
en la clase **Maestro**, mediante la instrucción
**putEnvironmentVariable**, tal como se explica en la sección
[Generación de proyectos con la plataforma
jee2](#generación-de-proyectos-con-la-plataforma-jee2); la versión debe
coincidir con la versión de Java utilizada por el servidor de
aplicaciones (GlassFish o WildFly).

**A partir de la versión 7.0.0 los proyectos generados requieren JDK
25**. Aun cuando la plataforma Java predeterminada de NetBeans sea **JDK
25**, en otras palabras, aun cuando la plataforma **JDK 25 (Default)**
esté definida, se debe definir la plataforma **JDK 25** y configurar los
proyectos generados con versiones anteriores de **jee2** para que
utilicen esa plataforma. Note que el nombre de la plataforma tiene un
solo espacio en blanco entre **JDK** y **25**. La plataforma se define
con el **Java Platform Manager** de NetBeans y la configuración se puede
hacer en la ventana de propiedades de cada proyecto generado, en el
elemento **Java Platform** de la categoría **Build/Compile**. Al
configurar el proyecto, se agrega el elemento
**netbeans.hint.jdkPlatform** a su archivo **nb‑configuration.xml**; el
valor de **netbeans.hint.jdkPlatform** es el nombre de la plataforma,
con un guion bajo en lugar del espacio en blanco; es decir, **JDK_25**.

La clase `root‑package.meta.util.config.UpdateNetbeansConfig`, en donde
`root‑package` corresponde al nombre del paquete raíz que se especificó
al crear el meta‑proyecto con el arquetipo, sirve para actualizar la
versión de la plataforma Java en los archivos **nb-configuration.xml**
de NetBeans.

![](./instalacion-windows/media/image4.png)

**NOTA**: Se recomienda mantener **JDK 21** como plataforma Java
predeterminada de NetBeans.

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

- Especificar la versión de los productos requeridos instalados para
  generar el proyecto (Java, GlassFish o WildFly, Oracle o PostgreSQL).\
  \
  Abra el meta‑proyecto creado con el arquetipo
  **meta‑jee2‑archetype**.\
  \
  El paquete `root‑package.meta.proyecto`, donde `root‑package`
  corresponde al nombre del paquete raíz que se especificó al crear el
  meta‑proyecto con el arquetipo, incluye una clase **Maestro** por cada
  variante de la plataforma **jee2**:\
  \
  `Maestro101`, para generar proyectos con PostgreSQL y GlassFish.\
  `Maestro102`, para generar proyectos con PostgreSQL y WildFly\
  `Maestro111`, para generar proyectos con Oracle y GlassFish\
  `Maestro102`, para generar proyectos con Oracle y WildFly.\
  \
  En las clases **Maestro**, las instrucciones `putEnvironmentVariable`
  establecen la versión de Java, GlassFish, WildFly, Oracle y
  PostgreSQL, etc. No es necesario especificar la versión de cada
  producto. Basta con especificar las versiones de los productos
  correspondientes a la variante de la plataforma **jee2** que va a
  utilizar para generar el proyecto. La variante se establece tal como
  se explica más adelante, en esta misma sección. Si no se establece la
  versión de alguno de los productos, entonces se utilizará el valor de
  la correspondiente propiedad **environment.variable** del archivo
  **private.properties** del meta-proyecto.

<!-- -->

- Especificar el nombre del proyecto a generar en la clase **Maestro**.\
  \
  En las clases **Maestro**, la anotación `@MasterProject` establece el
  alias del proyecto, el cual se utilizará como nombre del proyecto. Si
  lo desea, puede cambiar el alias para generar el proyecto con un
  nombre diferente. El alias solo puede contener letras minúsculas y
  números, debe comenzar por una letra, y no puede ser **jee2ap101**,
  **meta** o **workspace**. Se recomienda utilizar un alias que tenga el
  nombre de su proyecto como prefijo.\
  \
  **Nota**: en lo sucesivo se da por hecho que el alias y, por lo tanto,
  el nombre del proyecto generado es **xyz2ap101**.

- Especificar la variante de la plataforma **jee2** a utilizar para
  generar el proyecto, mediante el argumento del método `build` en la
  siguiente instrucción:\
  \
  `Maestro.class.getDeclaredConstructor().newInstance().build(plataforma);`\
  \
  Las variantes disponibles son:\
  \
  `PLATAFORMA_MAVEN_POSTGRESQL_GLASSFISH PLATAFORMA_MAVEN_POSTGRESQL_WILDFLY PLATAFORMA_MAVEN_ORACLE_GLASSFISH PLATAFORMA_MAVEN_ORACLE_WILDFLY`

- Ejecutar la clase **Maestro**.\
  \
  Esta acción genera el proyecto **xyz2ap101** en el directorio
  **C:\workspace\xyz2ap101\source\\ xyz2ap101**. Consulte la
  documentación del IDE seleccionado para obtener información sobre cómo
  ejecutar una clase de un proyecto.

- Construir (build) el proyecto **xyz2ap101**. Consulte la documentación
  del IDE seleccionado para obtener información sobre cómo construir un
  proyecto.

- Construir (build) el proyecto **xyz2ap101-add-ons**.

# Configuración de proyectos generados con la plataforma jee2

Para configurar los proyectos generados con la plataforma **jee2** siga
los siguientes pasos:

- Ejecutar el script **C:\workspace\xyz2ap101\home‑setup.bat**.\
  \
  La clase `root‑package.meta.util.windows.RunHomeSetup` del
  meta‑proyecto sirve para ejecutar el script **home‑setup.bat**. El
  prefijo `root‑package` corresponde al nombre del paquete raíz que se
  especificó al crear el meta‑proyecto con el arquetipo.\
  \
  Antes de ejecutar `RunHomeSetup`, revise el valor de su campo `DIR`;
  éste debe ser el nombre del directorio raíz del proyecto, generado en
  el directorio **C:\workspace**; el valor predeterminado de `DIR` sería
  el alias del proyecto; por ejemplo, `xyz2ap101`.

- Revisar y, en caso de ser necesario, ajustar las variables de entorno
  que se establecen en los siguientes archivos del directorio
  **C:\workspace\xyz2ap101\source\management**:***\
  \*
  variables‑conf.bat\
  variables‑home.bat\
  variables‑java.bat**\
  \
  Si utiliza GlassFish:\
  \
  **asadmin.password\
  variables‑glassfish.bat\**
  \
  Si utiliza WildFly:\
  \
  **variables‑jboss.bat\**
  \
  Si utiliza PostgreSQL:\
  \
  **variables‑postgresql.bat\**
  \
  Si utiliza Oracle:\
  \
  **variables‑oracle.bat**

<!-- -->

- Revisar y, en caso de ser necesario, ajustar las variables en el
  archivo **variables-home.bat** del directorio
  **C:\workspace\xyz2ap101\source\development\resources\scripts\windows**.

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
**C:\workspace\xyz2ap101\source\management**, puede verificar sus
cambios ejecutando el script **check‑variables.bat** que se encuentra en
ese mismo directorio. **ADVERTENCIA**: Si ejecuta nuevamente script
**home‑setup.bat**, los scripts son reemplazados con los scripts
predefinidos y, por lo tanto, se pierden los cambios realizados.

# Configuración de PostgreSQL para proyectos generados con jee2

Por lo general, la base de datos se configura conjuntamente con el
servidor de aplicaciones, ejecutando el script **install.bat**, según se
explica más adelante, en las secciones “Configuración de GlassFish para
proyectos generados con jee2” y “Configuración de WildFly para proyectos
generados con jee2”. Para configurar PostgreSQL para los proyectos
generados con la plataforma **jee2**, sin configurar un servidor de
aplicaciones, siga los siguientes pasos:

- Iniciar PostgreSQL.

- Ejecutar el script
  **C:\workspace\xyz2ap101\source\management\resources\scripts\windows\\
  postgresql\createdb.bat**.

- Ejecutar el script
  **C:\workspace\xyz2ap101\source\management\resources\scripts\windows\\
  postgresql\makedb.bat**.

**ADVERTENCIA**: El servidor de base de datos puede no estar instalado
en el mismo computador que el servidor de aplicaciones. En esos casos es
necesario instalar y configurar el Cliente PostgreSQL en el computador
donde esté instalado el servidor de aplicaciones. Esto se debe a que los
procesos nativos utilizan localmente el utilitario **psql** para
conectarse y ejecutar los procedimientos almacenados en la base de datos
remota.

# Configuración de Oracle para proyectos generados con jee2

Por lo general, la base de datos se configura conjuntamente con el
servidor de aplicaciones, ejecutando el script **install.bat**, según se
explica más adelante, en las secciones “Configuración de GlassFish para
proyectos generados con jee2” y “Configuración de WildFly para proyectos
generados con jee2”. Para configurar Oracle para los proyectos generados
con la plataforma **jee2**, sin configurar un servidor de aplicaciones,
siga los siguientes pasos:

- Iniciar Oracle.

- Ejecutar el script
  **C:\workspace\xyz1ap101\source\management\resources\scripts\windows\\
  oracle\createdb.bat**.

- Ejecutar el script
  **C:\workspace\xyz1ap101\source\management\resources\scripts\windows\\
  oracle\makedb.bat**.

**ADVERTENCIA**: El servidor de base de datos puede no estar instalado
en el mismo computador que el servidor de aplicaciones. En esos casos es
necesario instalar y configurar el Cliente Oracle en el computador donde
esté instalado el servidor de aplicaciones. Esto se debe a que los
procesos nativos utilizan localmente el utilitario **sqlplus** para
conectarse y ejecutar los procedimientos almacenados en la base de datos
remota.

**ADVERTENCIA**: el valor predeterminado del parámetro de inicialización
`MAX_STRING_SIZE` sigue siendo `STANDARD` y, por lo tanto, se aplican
los límites de longitud de las versiones de Oracle Database anteriores a
Oracle Database 12c; por ejemplo, 4000 bytes para `VARCHAR2` y
`NVARCHAR2`, y 2000 bytes para `RAW`. Para que se aplique el límite de
32767 bytes introducido en Oracle Database 12c es necesario cambiar el
valor de `MAX_STRING_SIZE` a `EXTENDED`. Las instrucciones detalladas
para realizar este cambio se encuentran en la documentación oficial
disponible en el [Oracle Help
Center](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/MAX_STRING_SIZE.html).

# Configuración de GlassFish para proyectos generados con jee2

Para configurar GlassFish para los proyectos generados con la plataforma
**jee2** siga los siguientes pasos:

- Detener GlassFish y hacer una copia de respaldo de los siguientes
  archivos:\
  \
  ***domain1*\config\default‑web.xml\
  *domain1*\config\domain.xml**\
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

- Copiar el archivo **log4j2.xml** del directorio
  **C:\workspace\xyz2ap101\source\\
  management\setup\config\log4j\glassfish** al subdirectorio **config**
  del subdirectorio **domain1**.

- Ejecutar el script **install.bat**. Los scripts de instalación son
  generados en un subdirectorio de
  **C:\workspace\xyz2ap101\source\management\resources\scripts\windows\release**;
  el nombre del subdirectorio depende de la base de datos. Ejecute
  **oracle\glassfish\install.bat** o
  **postgresql\glassfish**<!-- -->**\\install.bat**, dependiendo de la
  base de datos seleccionada para generar su aplicación.\
  \
  La clase `root‑package.meta.util.windows.RunSetupScript` del
  meta‑proyecto sirve para ejecutar el script **install.bat**. El
  prefijo `root‑package` corresponde al nombre del paquete raíz que se
  especificó al crear el meta‑proyecto con el arquetipo.\
  \
  Antes de ejecutar `RunSetupScript`, revise el valor de su campo `DIR`;
  éste debe ser la ruta del directorio de scripts de instalación del
  proyecto, relativa al directorio **C:\workspace**; para el proyecto
  **xyz2ap101**, el valor predeterminado de `DIR` sería
  `xyz2ap101/source/management/resources/scripts/windows/release`.

## Recomendaciones para ambientes de producción

La configuración generada por los *scripts* de instalación está pensada
para facilitar el desarrollo y las pruebas locales. Antes de pasar a un
ambiente de producción, se recomienda aplicar los siguientes ajustes en
el servidor GlassFish y en la construcción del despliegue:

- **Ajustar los parámetros de la JVM.** En la sección `<java-config>`
  del archivo **domain.xml**, asigne a GlassFish tanta memoria como sea
  posible sin afectar negativamente los demás procesos del servidor,
  configurando `-Xms` y `-Xmx` con el mismo valor (por ejemplo, `‑Xms8g`
  y `‑Xmx8g`). En ambientes de producción se recomienda utilizar el
  garbage collector `G1GC` conjuntamente con `UseStringDeduplication` y
  `AlwaysPreTouch`:

``` java
<jvm-options>-Xms8g</jvm-options>
<jvm-options>-Xmx8g</jvm-options>
<jvm-options>-XX:+UseG1GC</jvm-options>
<jvm-options>-XX:+UseStringDeduplication</jvm-options>
<jvm-options>-XX:+AlwaysPreTouch</jvm-options>
```

> Alternativamente, el garbage collector `ZGC` es una buena opción para
> reducir latencia:

``` java
<jvm-options>-XX:+UseZGC</jvm-options>
<jvm-options>-XX:+AlwaysPreTouch</jvm-options>
```

- **Habilitar la compresión HTTP (GZIP).** En el archivo **domain.xml**,
  agregue los atributos de compresión en los elementos `<http>` de los
  protocolos `http-listener-1` y `http-listener-2` (dentro de
  `server-config` y, si aplica, `default-config`). Esto reduce entre un
  75% y un 85% el tamaño de transferencia de páginas XHTML, hojas de
  estilo CSS, archivos JavaScript y respuestas parciales AJAX de
  PrimeFaces:

``` java
<protocol name="http-listener-1">
    <http max-connections="250" default-virtual-server="server"
          compression="on"
          compression-min-size-bytes="1024"
          compressable-mime-type="text/html,text/xml,text/plain,text/css,text/javascript,application/javascript,application/json,application/xml,application/xhtml+xml,image/svg+xml">
        <file-cache/>
    </http>
</protocol>
<protocol name="http-listener-2" security-enabled="true">
    <http max-connections="250" default-virtual-server="server"
          compression="on"
          compression-min-size-bytes="1024"
          compressable-mime-type="text/html,text/xml,text/plain,text/css,text/javascript,application/javascript,application/json,application/xml,application/xhtml+xml,image/svg+xml">
        <file-cache/>
    </http>
    <ssl classname="com.sun.enterprise.security.ssl.GlassfishSSLImpl" cert-nickname="s1as"/>
</protocol>
```

- **Activar el caché de sentencias preparadas y dimensionar el** *pool*
  **JDBC.** En el elemento `<jdbc-connection-pool>` correspondiente a la
  aplicación dentro de **domain.xml**, habilite `statement-cache-size` y
  ajuste el tamaño del *pool* según la concurrencia esperada (por
  ejemplo, `steady-pool-size="8"` y `max-pool-size="50"`):

``` java
<jdbc-connection-pool
    datasource-classname="org.postgresql.ds.PGSimpleDataSource"
    name="xyz2ap101-pool"
    res-type="javax.sql.DataSource"
    steady-pool-size="8"
    max-pool-size="50"
    statement-cache-size="100">
    ...
</jdbc-connection-pool>
```

> **Nota**: en ambientes de desarrollo donde se ejecutan cambios de
> estructura en la base de datos (`ALTER TABLE`) sin reiniciar
> GlassFish, conviene mantener `statement-cache-size="0"` para evitar
> errores por planes en caché obsoletos.

- **Optimizar la configuración de registros** en el archivo
  **log4j2.xml** del dominio:

  - Mantenga los loggers de la aplicación en nivel `INFO` (o `WARN` en
    producción estricta); evite dejar loggers en `DEBUG` o `TRACE`.

  - Aumente el tamaño de rotación (por ejemplo, `10 MB` con `max="5"`)
    para evitar rotaciones frecuentes bajo carga.

  - Envuelva el appender `rolling` dentro de un appender asíncrono para
    evitar que la escritura en disco bloquee los hilos de atención HTTP.
    Opcionalmente, establezca `additivity="false"` en los loggers de
    aplicación si no desea duplicar las entradas `INFO` hacia la consola
    (stdout):

``` java
<RollingFile
    name="rolling"
    fileName="${sys:com.sun.aas.instanceRoot}/logs/log4j.appender.rolling.log"
    filePattern="${sys:com.sun.aas.instanceRoot}/logs/log4j.appender.rolling-%i.log">
    <PatternLayout pattern="%d{yy-MM-dd HH:mm:ss,SSS} | %-5p | %c{1} | %t | %m%n"/>
    <Policies>
        <SizeBasedTriggeringPolicy size="10 MB"/>
    </Policies>
    <DefaultRolloverStrategy max="5"/>
</RollingFile>

<Async name="asyncRolling" blocking="false">
    <AppenderRef ref="rolling"/>
</Async>
```

> Luego apunte el `<AppenderRef>` de los loggers de aplicación hacia
> `asyncRolling`:

``` java
<Logger name="org.proyecto.adalid" level="INFO" additivity="false">
    <AppenderRef ref="asyncRolling"/>
</Logger>
```

- **Verificar la etapa del proyecto JSF.** Asegúrese de generar el
  proyecto para producción. Con ello, **jee2** genera automáticamente
  `jakarta.faces.PROJECT_STAGE` en `Production` y
  `jakarta.faces.FACELETS_REFRESH_PERIOD` en `-1` dentro de **web.xml**,
  desactivando la verificación periódica de plantillas Facelets en disco
  y mejorando el rendimiento de caché de recursos estáticos.

# Configuración de WildFly para proyectos generados con jee2

Los proyectos generados con la plataforma **jee2** necesitan utilizar la
configuración completa de WildFly, es decir, el archivo de configuración
**standalone‑full.xml**.

Para configurar WildFly para los proyectos generados con la plataforma
**jee2** siga los siguientes pasos:

- Detener WildFly.

<!-- -->

- Ejecutar el script **before-install-or-upgrade.bat** generado en
  **C:\workspace\xyz2ap101\source\\
  management\resources\scripts\windows\release\jboss**. Este script crea
  copias de respaldo de los archivos de WildFly que deben ser
  modificados; éstos son:\
  \
  ***JBOSS_HOME*\bin\jboss-cli.xml\
  *JBOSS_HOME*\bin\standalone.conf.bat\
  *JBOSS_HOME*\modules\system\layers\base\org\eclipse\persistence\main\module.xml\
  *JBOSS_HOME*\standalone\configuration\standalone‑full.xml\
  \**
  Las copias se crean en el directorio
  **JBOSS_HOME\\*aaaammdd*-*hhmm*-before-xyz2ap101**, donde
  ***aaaammdd*** y ***hhmm*** corresponden a la fecha y hora de
  ejecución del script.\
  \
  La clase `root‑package.meta.util.windows.RunSetupScript` del
  meta‑proyecto sirve para ejecutar el script
  **before-install-or-upgrade.bat**. El prefijo `root‑package`
  corresponde al nombre del paquete raíz que se especificó al crear el
  meta‑proyecto con el arquetipo.\
  \
  Antes de ejecutar `RunSetupScript`, revise el valor de su campo `DIR`;
  éste debe ser la ruta del directorio de scripts de instalación del
  proyecto, relativa al directorio **C:\workspace**; para el proyecto
  **xyz2ap101**, el valor predeterminado de `DIR` sería
  `xyz2ap101/source/management/resources/scripts/windows/release`.

<!-- -->

- Configurar CLI para que resuelva automáticamente los valores de
  parámetros y argumentos, estableciendo el valor de
  **resolve-parameter-values** en **true** en el archivo
  **jboss-cli.xml**.

``` java
<resolve-parameter-values>true</resolve-parameter-values>
```

Ajustar los parámetros de la JVM en el archivo **standalone.conf.bat**.
Si utiliza NetBeans, puede ajustar los parámetros de la JVM en las
propiedades del servidor WildFly. Se recomienda dar a WildFly tanta
memoria como sea posible sin afectar negativamente los demás procesos
que ejecutan en el mismo servidor. Utilice los argumentos de JVM `-Xms`
y `-Xmx` para configurar el mínimo y el máximo de memoria RAM disponible
para WildFly. En ambientes de producción se recomienda configurarlos con
el mismo valor. Utilice los argumentos `‑XX:MetaspaceSize` y
`‑XX:MaxMetaspaceSize` para configurar el mínimo y el máximo de
Metaspace. En la línea que establece la variable `JBOSS_JAVA_SIZING` se
debe especificar, al menos:\
\
`‑Xms2g`\
`‑Xmx4g`\
` ‑XX:MetaspaceSize=512m`\
`‑XX:MaxMetaspaceSize=1g`\
` `

Agregue los parámetros de su configuración regional; por ejemplo:\
\
`-Duser.language=es -Duser.country=VE `\
Adicionalmente se recomienda utilizar el garbage collector `G1GC` (por
defecto desde Java 9) conjuntamente con `UseStringDeduplication`.\
\
`-XX:+UseG1GC -XX:+UseStringDeduplication`\
\
En ambientes de desarrollo se recomienda agregar
`jboss.modules.permgen.clearUnused`.\
\
`-Djboss.modules.permgen.clearUnused=true `\
En ambientes de producción, se recomienda agregar `AlwaysPreTouch`.\
\
`-XX:+AlwaysPreTouch `\
Alternativamente, el garbage collector `ZGC` es una buena opción para
reducir latencia.\
\
`-XX:+UseZGC -XX:+AlwaysPreTouch `\
**Nota**: si utiliza NetBeans, puede ajustar los parámetros de la JVM en
la ventana Servers.

> ![](./instalacion-windows/media/image11.png)

- Copiar el archivo **log4j2.xml** del directorio
  **C:\workspace\xyz2ap101\source\\
  management\setup\config\log4j\wildfly** al subdirectorio
  **standalone\configuration** de WildFly.

- Ejecutar el script **install.bat**. Los scripts de instalación son
  generados en un subdirectorio de
  **C:\workspace\xyz2ap101\source\management\resources\scripts\windows\release**.
  Ejecute **oracle\jboss\install.bat** o
  **postgresql\jboss\install.bat**, dependiendo de la base de datos
  seleccionada para generar su aplicación.\
  \
  La clase `root‑package.meta.util.windows.RunSetupScript` del
  meta‑proyecto sirve para ejecutar el script **install.bat**. El
  prefijo `root‑package` corresponde al nombre del paquete raíz que se
  especificó al crear el meta‑proyecto con el arquetipo.\
  \
  Antes de ejecutar `RunSetupScript`, revise el valor de su campo `DIR`;
  éste debe ser la ruta del directorio de scripts de instalación del
  proyecto, relativa al directorio **C:\workspace**; para el proyecto
  **xyz2ap101**, el valor predeterminado de `DIR` sería
  `xyz2ap101/source/management/resources/scripts/windows/release`.

## Recomendaciones para ambientes de producción

La configuración generada por los *scripts* de instalación está pensada
para facilitar el desarrollo y las pruebas locales. Antes de pasar a un
ambiente de producción, se recomienda aplicar los siguientes ajustes en
el servidor WildFly y en la construcción del despliegue:

- **Ajustar los parámetros de la JVM.** En el archivo
  **standalone.conf.bat**

  - Asigne a WildFly tanta memoria como sea posible sin afectar
    negativamente los demás procesos del servidor, configurando `-Xms` y
    `-Xmx` con el mismo valor (por ejemplo, `‑Xms8g` y `‑Xmx8g`) para
    evitar redimensionamientos del heap en tiempo de ejecución.

  - Omita el parámetro de desarrollo
    `‑Djboss.modules.permgen.clearUnused=true`.

  - En ambientes de producción se recomienda agregar `AlwaysPreTouch` al
    garbage collector `G1GC` conjuntamente con `UseStringDeduplication`:

``` java
-XX:+UseG1GC -XX:+UseStringDeduplication -XX:+AlwaysPreTouch
```

- Alternativamente, el garbage collector `ZGC` es una buena opción para
  reducir latencia:

``` java
-XX:+UseZGC -XX:+AlwaysPreTouch
```

- **Habilitar la compresión HTTP (GZIP).** En el subsistema `undertow`
  del archivo **standalone-full.xml**, declare un filtro `<gzip>` dentro
  de `<filters>` (respetando el orden del esquema XSD: antes de
  `<rewrite>`) y referéncielo mediante `<filter-ref>` dentro de
  `<host name="default-host">` (antes de `<http-invoker>`). Esto
  comprime tanto recursos estáticos (CSS, JS, SVG) como respuestas
  dinámicas JSF/AJAX con transferencia por bloques (chunked), omitiendo
  respuestas menores a 1 KB:

``` java
<host name="default-host" alias="localhost">
    <location name="/" handler="welcome-content"/>
    <filter-ref name="gzipFilter" predicate="exists(%{o,Content-Type}) and regex(pattern='^(?:text/.*|application/(?:javascript|x-javascript|json|xml|xhtml\+xml)|image/svg\+xml)(?:;.*)?$', value=%{o,Content-Type}, case-sensitive=false) and not min-content-size(1024)"/>
    <http-invoker http-authentication-factory="application-http-authentication"/>
</host>
```

> Y en el bloque `<filters>`:

``` java
<filters>
    <gzip name="gzipFilter"/>
    <rewrite name="redirect-http-to-https" target="https://%v:8443%U%q" redirect="true"/>
</filters>
```

- **Dimensionar el** *pool* **de conexiones y activar el caché de
  sentencias preparadas JDBC.** En cada `<datasource>` de aplicación
  dentro del subsistema `datasources` de **standalone-full.xml**,
  agregue las secciones `<pool>` (entre `<driver>` y `<security>`) y
  `<statement>` (después de `<security>`), ajustando el tamaño del
  *pool* a la concurrencia esperada:

``` java
<datasource jta="true" jndi-name="java:/jdbc/xyz2ap101" pool-name="xyz2ap101-pool" enabled="true" use-java-context="true" spy="false" use-ccm="true">
    <connection-url>jdbc:postgresql://localhost:5432/xyz2ap101</connection-url>
    <driver>pgjdbc4</driver>
    <pool>
        <min-pool-size>5</min-pool-size>
        <max-pool-size>50</max-pool-size>
    </pool>
    <security user-name="postgres" password="postgres"/>
    <statement>
        <prepared-statement-cache-size>100</prepared-statement-cache-size>
        <share-prepared-statements>true</share-prepared-statements>
    </statement>
</datasource>
```

> **Nota**: en equipos de desarrollo con varias fuentes de datos
> locales, conviene omitir `<min-pool-size>` (valor predeterminado `0`)
> para no mantener conexiones inactivas consumiendo memoria RAM, y
> omitir `<prepared-statement-cache-size>` si se ejecutan cambios DDL
> (`ALTER TABLE`) en caliente sin reiniciar WildFly.

- **Optimizar la configuración de registros** en el archivo
  **standalone/configuration/log4j2.xml**:

  - Mantenga todos los loggers en nivel `INFO` (o `WARN` en producción
    estricta); verifique que no queden loggers de depuración en `DEBUG`
    o `TRACE`.

  - Aumente el umbral de rotación (por ejemplo, `10 MB` con `max="5"`) y
    envuelva el appender `rolling` en un appender asíncrono para evitar
    contención de E/S en los hilos HTTP. Opcionalmente, utilice
    `additivity="false"` en los loggers de aplicación para evitar
    escritura duplicada hacia `stdout`:

``` java
<RollingFile
    name="rolling"
    fileName="${sys:jboss.home.dir}/standalone/log/log4j.appender.rolling.log"
    filePattern="${sys:jboss.home.dir}/standalone/log/log4j.appender.rolling-%i.log">
    <PatternLayout pattern="%d{yy-MM-dd HH:mm:ss,SSS} | %-5p | %c{1} | %t | %m%n"/>
    <Policies>
        <SizeBasedTriggeringPolicy size="10 MB"/>
    </Policies>
    <DefaultRolloverStrategy max="5"/>
</RollingFile>

<Async name="asyncRolling" blocking="false">
    <AppenderRef ref="rolling"/>
</Async>
```

> Luego apunte el `<AppenderRef>` de los loggers de aplicación hacia
> `asyncRolling`:

``` java
<Logger name="org.proyecto.adalid" level="INFO" additivity="false">
    <AppenderRef ref="asyncRolling"/>
</Logger>
```

- **Codificación UTF-8 y etapa del proyecto JSF.**

  - Verifique que el contenedor de servlets en **standalone-full.xml**
    declare `default-encoding="UTF-8"` para asegurar el manejo correcto
    de caracteres acentuados en peticiones y formularios.

  - Asegúrese de generar el proyecto para producción. Con ello, **jee2**
    genera automáticamente `jakarta.faces.PROJECT_STAGE` en `Production`
    y `jakarta.faces.FACELETS_REFRESH_PERIOD` en `-1` dentro de
    **web.xml**, desactivando la verificación periódica de plantillas
    Facelets en disco y mejorando el rendimiento de caché de recursos
    estáticos.

# Configuración del servidor de aplicaciones para utilizar Single Sign-On

Independientemente del servidor de aplicaciones utilizado, los proyectos
generados con la plataforma **jee2** implementan Single Sign-On (SSO) de
manera nativa sobre Jakarta Security 4.0, por lo que **no requieren
configurar SSO en el contenedor** (ni en GlassFish ni en
Undertow/Elytron de WildFly). La configuración consiste únicamente en
suministrar el archivo que contiene la clave secreta compartida por las
aplicaciones de una misma suite para firmar y verificar la cookie de
sesión SSO. Para ello debe escoger una de las siguientes opciones:

- Almacenar el archivo de clave en un directorio al cual el servidor de
  aplicaciones tenga acceso, y añadir la propiedad
  ***suite*.sso.key.file**, donde ***suite*** corresponde al código de
  la suite a la que pertenece el proyecto, a las propiedades del sistema
  del servidor de aplicaciones; el valor de la propiedad sería la ruta
  absoluta del archivo.

- Almacenar el archivo de clave con el nombre ***suite*.sso.key**, en un
  directorio al que el servidor de aplicaciones tenga acceso. La ruta
  del archivo se determina de esta manera: si la propiedad del sistema
  **credentials.dir** está definida y contiene la ruta de un directorio
  legible, se utiliza esa ruta; de lo contrario, se utiliza la ruta del
  subdirectorio **credenciales** del directorio de trabajo del usuario
  (user working directory) del servidor de aplicaciones. En Java, el
  directorio de trabajo del usuario corresponde al valor de la propiedad
  del sistema `user.dir`; su valor por defecto es propio del servidor de
  aplicaciones:

  - GlassFish: GLASSFISH_HOME/domains/domain1/config

  - WildFly: JBOSS_HOME/bin

La propiedad **credentials.dir** se puede definir para un proyecto
específico o para una suite de proyectos, utilizando el prefijo
***alias*** o ***suite***, respectivamente; también para todos los
proyectos en el servidor de aplicaciones, omitiendo el prefijo o
utilizando el prefijo **application**. Por ejemplo:

- ***alias*.credentials.dir**, donde ***alias*** corresponde al alias
  del proyecto.

- ***suite*.credentials.dir**, donde ***suite*** corresponde al código
  de la suite a la que pertenece el proyecto.

- **credentials.dir** o **application.credentials.dir**, para todos los
  proyectos.

El archivo de clave debe contener una cadena de texto secreta (se
recomienda una clave aleatoria de 256 bits codificada en Base64; por
ejemplo, generada con `openssl rand -base64 32`). Su comportamiento al
iniciar la aplicación es el siguiente:

- Si el archivo existe y contiene una clave válida, todas las
  aplicaciones de la suite compartirán esa clave para firmar y verificar
  los tokens SSO.

- Si el archivo no existe o está vacío, el sistema intentará generar
  automáticamente una clave aleatoria de 256 bits en Base64 y guardarla
  en la ruta configurada (registrando un aviso según la etapa del
  proyecto: `INFO` en desarrollo, `WARN` en aceptación y `ERROR` en
  producción).

- Si el directorio no tiene permisos de escritura y la clave no puede
  generarse, en etapas de aceptación o producción **el despliegue se
  aborta** para evitar comprometer la integridad de los tokens.

**Nota**: en ambientes de producción se recomienda generar el archivo
***suite*.sso.key**, asignarle permisos de solo lectura únicamente al
usuario del sistema operativo que ejecuta el servidor de aplicaciones y
distribuir exactamente el mismo archivo en todos los nodos cuando exista
un clúster o balanceo de carga.

Para el correcto funcionamiento de SSO entre aplicaciones de una misma
suite, tenga en cuenta las siguientes consideraciones:

- **Cookie de sesión**: al iniciar sesión en cualquiera de las
  aplicaciones de la suite (mediante contraseña local o LDAP, passkey o
  Google Sign-In), se emite la cookie volátil ***SUITE*\_SSO_TOKEN**
  (donde ***SUITE*** es el código de la suite en mayúsculas), firmada
  con HMAC‑SHA256 y configurada con `Path=/`, `HttpOnly`, `SameSite=Lax`
  y `Max-Age=-1` (se descarta al cerrar el navegador y se revoca
  automáticamente al cerrar sesión en cualquier aplicación de la suite).

- **Mismo nombre de host**: dado que la cookie se emite con `Path=/` y
  sin atributo `Domain`, todas las aplicaciones de la suite deben ser
  accesibles bajo el mismo nombre de host (en el mismo servidor o detrás
  de un mismo proxy inverso o balanceador).

- **HTTPS en producción**: la bandera `Secure` de la cookie se activa
  automáticamente cuando las peticiones llegan por HTTPS; en ambientes
  de producción todas las aplicaciones de la suite deben publicarse
  exclusivamente mediante HTTPS.

- **Base de datos o directorio LDAP compartido**: las aplicaciones de la
  suite deben compartir la misma base de datos de seguridad (o el mismo
  directorio LDAP), ya que cada aplicación verifica que el usuario
  permanezca activo y obtiene sus roles al validar el token SSO.

- **WildFly**: para que Jakarta Security 4.0 opere sin interferencia de
  Elytron, el dominio de seguridad predeterminado `other` en
  **standalone-full.xml** requiere `integrated-jaspi="false"`, ajuste
  que ya aplica automáticamente el script de instalación
  (**install.bat** o **install.sh**). En caso de verificación manual,
  puede ejecutarse mediante JBoss CLI:

``` java
/subsystem=undertow/application-security-domain=other:write-attribute(name=integrated-jaspi,value=false)
```

# Configuración del servidor de aplicaciones para autenticar contra LDAP

Independientemente del servidor de aplicaciones utilizado, para que los
proyectos generados con la plataforma **jee2** puedan realizar la
autenticación contra un servidor LDAP, es necesario configurar el
servidor de aplicaciones en el que se ejecutan. La configuración
consiste en suministrar el archivo JSON que contiene los parámetros
necesarios para conectarse con el servidor LDAP y llevar a cabo la
autenticación. Para ello debe escoger una de las siguientes opciones:

- Almacenar el archivo JSON en un directorio al cual el servidor de
  aplicaciones tenga acceso, y añadir la propiedad
  ***suite*.ldap.realm.json**, donde ***suite*** corresponde al código
  de la suite a la que pertenece el proyecto, a las propiedades del
  sistema del servidor de aplicaciones; el valor de la propiedad sería
  la ruta absoluta del archivo.

- Almacenar el archivo JSON con el nombre ***suite*.ldap.realm.json**,
  en un directorio al que el servidor de aplicaciones tenga acceso. La
  ruta del archivo se determina de esta manera: si la propiedad del
  sistema **credentials.dir** está definida y contiene la ruta de un
  directorio legible, se utiliza esa ruta; de lo contrario, se utiliza
  la ruta del subdirectorio **credenciales** del directorio de trabajo
  del usuario (user working directory) del servidor de aplicaciones. En
  Java, el directorio de trabajo del usuario corresponde al valor de la
  propiedad del sistema `user.dir`; su valor por defecto es propio del
  servidor de aplicaciones:

<!-- -->

- GlassFish: **GLASSFISH_HOME/domains/domain1/config**

- WildFly: **JBOSS_HOME/bin**

La propiedad **credentials.dir** se puede definir para un proyecto
específico o para una suite de proyectos, utilizando el prefijo
***alias*** o ***suite***, respectivamente; también para todos los
proyectos en el servidor de aplicaciones, omitiendo el prefijo o
utilizando el prefijo **application**. Por ejemplo:

- ***alias*.**<!-- -->**credentials.dir**, donde ***alias*** corresponde
  al alias del proyecto.

- ***suite*.**<!-- -->**credentials.dir**, donde ***suite*** corresponde
  al código de la suite a la que pertenece el proyecto.

- **credentials.dir** o **application.**<!-- -->**credentials.dir**,
  para todos los proyectos.

El archivo JSON debe contener los siguientes campos:

- **url**: La URL de conexión al servidor LDAP. Debe incluir protocolo,
  host y puerto.

- **bindDn**: El DN (Distinguished Name) del usuario administrativo o
  cuenta de servicio que la aplicación utilizará para conectarse al
  servidor y realizar las búsquedas en el directorio.

- **bindCredential**: La contraseña correspondiente a la cuenta de
  servicio especificada en bindDn.

- **connectTimeout**: El tiempo máximo de espera, en milisegundos, para
  establecer la conexión inicial con el servidor LDAP. Si no se
  especifica, se utiliza 5000.

- **readTimeout**: El tiempo máximo de espera, en milisegundos, para
  recibir una respuesta del servidor tras enviar una petición. Si no se
  especifica, se utiliza 5000.

- **userSearchBase**: El DN del nodo base o contexto a partir del cual
  el sistema iniciará la búsqueda de usuarios.

- **userSearchFilter**: El filtro LDAP empleado para localizar a un
  usuario al momento de iniciar sesión. Debe contener el marcador {0},
  el cual será reemplazado por el nombre de la cuenta (login) del
  usuario, ingresado en la página de inicio de sesión.

- **userNameAttribute**: El atributo del directorio LDAP que almacena el
  nombre de la cuenta (login) del usuario. Si no se especifica, se
  utiliza CN.

- **userFullNameAttributes**: Un conjunto de atributos LDAP que el
  sistema evaluará en orden para obtener el nombre completo del usuario.
  Si no se especifica, se utiliza \["displayName", "name", "CN"\]. En
  cualquier caso, el atributo especificado en userNameAttribute es
  agregado automáticamente al final del conjunto. El valor por omisión
  cubre los escenarios más comunes, y el userNameAttribute garantiza al
  menos un valor válido. Los atributos por omisión son:

  - **displayName**: Es el atributo estándar más utilizado globalmente
    para representar el nombre completo y formateado del usuario.

  - **name**: Es el atributo típicamente utilizado por Microsoft Active
    Directory para representar el nombre completo y formateado del
    usuario.

  - **CN**: Es el atributo que representa el nombre común (Common Name)
    de todos los objetos (no solo personas) en el directorio.

  - **userNameAttribute**: Es el atributo del directorio LDAP que
    almacena el nombre de la cuenta (login) del usuario.

- **userRecursiveSearch**: Si es `true`, la búsqueda de usuarios se
  realizará de manera recursiva en todos los subniveles (SUBTREE_SCOPE),
  ideal si los usuarios están en OUs anidadas. Si es `false`, se buscará
  únicamente en el primer nivel (ONELEVEL_SCOPE) del userSearchBase, lo
  cual es más eficiente para estructuras planas.

- **groupSearchBase**: El DN del nodo base o contexto a partir del cual
  se iniciará la búsqueda de los grupos a los que pertenece el usuario.

- **groupSearchFilter**: El filtro LDAP para recuperar los grupos del
  usuario. Admite los marcadores {0} y {1}, que serán reemplazados por
  el nombre de la cuenta (login) y el DN del usuario ya autenticado,
  respectivamente.

- **groupNameAttribute**: El atributo LDAP del objeto grupo que contiene
  su nombre. Este valor será utilizado en el mapeo de roles.

- **groupRecursiveSearch**: Si es `true`, la búsqueda de grupos se
  realizará de manera recursiva en todos los subniveles (SUBTREE_SCOPE),
  ideal si los usuarios están en OUs anidadas. Si es `false`, se buscará
  únicamente en el primer nivel (ONELEVEL_SCOPE) del groupSearchBase, lo
  cual es más eficiente para estructuras planas.

- **roleMapping**: Un conjunto pares ordenados clave, valor, utilizado
  para obtener roles a partir de los grupos del usuario. Las claves son
  patrones regulares Java, que se comparan contra el nombre del grupo
  (obtenido del groupNameAttribute), y los valores representan el código
  del rol de la aplicación.

Por ejemplo:

``` java
{
    "url": "ldap://localhost:10389",
    "bindDn": "uid=admin,ou=system",
    "bindCredential": "secret",
    "connectTimeout": 5000,
    "readTimeout": 5000,
    "userSearchBase": "ou=ADALID,dc=example,dc=com",
    "userSearchFilter": "(cn={0})",
    "userNameAttribute": "cn",
    "userFullNameAttributes": ["displayName", "name", "sn"],
    "userRecursiveSearch": true,
    "groupSearchBase": "ou=ADALID,dc=example,dc=com",
    "groupSearchFilter": "(member={1})",
    "groupNameAttribute": "cn",
    "groupRecursiveSearch": false,
    "roleMapping": {
        "Administradores": "SuperGestor",
        "Auditores": "SuperLector",
        "Usuarios\\w*": "Operador"
    }
}
```

# Ejecución de proyectos generados con jee2

Para ejecutar los proyectos generados con la plataforma **jee2** siga
los siguientes pasos:

- Ejecutar el proyecto **xyz2ap101** utilizando el IDE.\
  \
  El IDE debería iniciar el navegador web y abrir la página **Inicio de
  Sesión** de la aplicación. Si esto no sucede, inicie el navegador y
  abra la página **http://localhost:8080/xyz2ap101‑web/**.\
  \
  ![](./instalacion-windows/media/image12.png)

- Iniciar sesión en la aplicación\
  \
  Utilice el usuario admin y la contraseña sesamo. Al comenzar la sesión
  de trabajo se abre la página del **Menú Principal**.\
  \
  ![](./instalacion-windows/media/image13.png)

# Biblioteca

La documentación de esta versión se puede descargar de [Google
Drive](https://drive.google.com/drive/folders/1ZDe7nRzvRo72LLX_bIoCF2cUshic7Pv0?usp=sharing).

### Guía de Instalación y Configuración en ambientes Linux

- Archivos necesarios para la instalación de Adalid y jee2

- Requisitos para la instalación

- Instalación de librerías de terceras partes

- Instalación de Adalid

- Instalación de complementos para NetBeans

- Creación de meta-proyectos con meta-jee2-archetype

- Configuración de NetBeans para meta-proyectos

- Actualización de meta-proyectos creados con la versión anterior

- Extensión de meta-proyectos creados con meta-jee2-archetype

- Configuración de NetBeans para proyectos generados con jee2

- Configuración de eclipse para proyectos generados con la plataforma
  jee2

- Generación de proyectos con la plataforma jee2

- Configuración de proyectos generados con la plataforma jee2

- Configuración de PostgreSQL para proyectos generados con jee2

- Configuración de Oracle para proyectos generados con jee2

- Configuración de GlassFish para proyectos generados con jee2

- Configuración de WildFly para proyectos generados con jee2

### Guía de Instalación y Configuración en ambientes Windows

- Archivos necesarios para la instalación de Adalid y jee2

- Requisitos para la instalación

- Instalación de librerías de terceras partes

- Instalación de utilitarios para Windows

- Instalación de Adalid

- Instalación de complementos para NetBeans

- Creación de meta-proyectos con meta-jee2-archetype

- Configuración de NetBeans para meta-proyectos

- Actualización de meta-proyectos creados con la versión anterior

- Extensión de meta-proyectos creados con meta-jee2-archetype

- Configuración de NetBeans para proyectos generados con jee2

- Configuración de eclipse para proyectos generados con la plataforma
  jee2

- Generación de proyectos con la plataforma jee2

- Configuración de proyectos generados con la plataforma jee2

- Configuración de PostgreSQL para proyectos generados con jee2

- Configuración de Oracle para proyectos generados con jee2

- Configuración de GlassFish para proyectos generados con jee2

- Configuración de WildFly para proyectos generados con jee2

- Ejecución de proyectos generados con jee2

### Guía de Meta-Programación

- Meta programación de entidades

- Meta programación de operaciones de negocio

- Meta programación de proyectos

- Generación de datos

- Apéndice 1: Meta-entidades predefinidas de jee2

- Apéndice 2: Operadores de comparación estándar

- Apéndice 3: Creación y administración de la base de datos

- Apéndice 4: Configuración y administración del servidor Java EE

- Apéndice 5: Refinación de aplicaciones jee2

- Apéndice 6: Uso de los servicios Web generados

- Apéndice 7: Generación de meta-java a partir de una base de datos

- Apéndice 8: Generación del archivo zip de instalación

### Guía de Operación

- Interfaz de Usuario

- Servicios básicos de la plataforma jee2

- Servicios complementarios de la plataforma jee2

- Módulos genéricos de la plataforma jee2

### Manual de Referencia

- Archivos bootstrapping.properties

- Archivos de propiedades de plataformas

- Archivos de propiedades de plantillas

### Uso de Servicios en la Nube

- Uso de Google reCAPTCHA

- Uso de Google Maps Embed API

- Uso de Google Sign-In

- Uso de Google Authenticator

- Uso de Google Cloud Storage

- Uso de Telemo SMS

- Uso de Twilio SMS

### Guía de Complementos Extraoficiales

- Definición y generación de máquinas de estado

- Generación de diagramas UML

- Generación de archivos de ayuda en-línea
