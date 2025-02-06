# Proyecto Adalid, Plataforma jee2, versión 5.3 Módulo adalid.jee2.shared.lib

# Tabla de Contenido

[Archivo module.xml 2](#archivo-module.xml)

[Configuración del proyecto Maestro para utilizar el módulo
3](#configuración-del-proyecto-maestro-para-utilizar-el-módulo)

[Configuración de WildFly para utilizar el módulo
3](#configuración-de-wildfly-para-utilizar-el-módulo)

# Archivo module.xml

El módulo debe tener todos los jars de la librería del proyecto,
***alias*-lib**, a excepción de los dos jars propios de la aplicación
**(*alias*-lib** y ***alias*-resources)**. Después de compilar (clean
and build) un proyecto que no utiliza el módulo, los jars de la librería
están en alias**/*alias*-lib/target/lib**. Por ejemplo:

\<?xml version=\"1.0\" encoding=\"UTF-8\"?\>

\<module name=\"adalid.jee2.shared.lib\"
xmlns=\"urn:jboss:module:1.9\"\>

\<dependencies\>

\<module name=\"javax.api\"/\>

\</dependencies\>

\<resources\>

\<resource-root path=\"bcprov-jdk18on-1.77.jar\"/\>

\<resource-root path=\"commons-beanutils-1.9.4.jar\"/\>

\<resource-root path=\"commons-collections-3.2.2.jar\"/\>

\<resource-root path=\"commons-collections4-4.2.jar\"/\>

\<resource-root path=\"commons-digester-2.1.jar\"/\>

\<resource-root path=\"commons-io-2.5.jar\"/\>

\<resource-root path=\"commons-lang-2.6.jar\"/\>

\<resource-root path=\"commons-lang3-3.8.1.jar\"/\>

\<resource-root path=\"commons-logging-1.1.1.jar\"/\>

\<resource-root path=\"ecj-3.21.0.jar\"/\>

\<resource-root path=\"gson-2.10.1.jar\"/\>

\<resource-root path=\"jackson-annotations-2.15.3.jar\"/\>

\<resource-root path=\"jackson-core-2.15.3.jar\"/\>

\<resource-root path=\"jackson-databind-2.15.3.jar\"/\>

\<resource-root path=\"jackson-dataformat-xml-2.15.3.jar\"/\>

\<resource-root path=\"jakarta.activation-api-2.1.2.jar\"/\>

\<resource-root path=\"jakarta.json.bind-api-3.0.0.jar\"/\>

\<resource-root path=\"jakarta.xml.bind-api-4.0.1.jar\"/\>

\<resource-root path=\"jasperreports-6.21.2.jar\"/\>

\<resource-root path=\"jasperreports-fonts-6.21.2.jar\"/\>

\<resource-root path=\"jasperreports-functions-6.21.2.jar\"/\>

\<resource-root path=\"jcommon-1.0.23.jar\"/\>

\<resource-root path=\"jfreechart-1.0.19.jar\"/\>

\<resource-root path=\"log4j-1.2.17.jar\"/\>

\<resource-root path=\"openpdf-1.3.32.jar\"/\>

\<resource-root path=\"plantuml-1.2024.5.jar\"/\>

\<resource-root path=\"slf4j-api-1.7.36.jar\"/\>

\<resource-root path=\"slf4j-simple-1.7.29.jar\"/\>

\<resource-root path=\"stax2-api-4.2.1.jar\"/\>

\<resource-root path=\"tika-core-2.4.1.jar\"/\>

\<resource-root path=\"velocity-engine-core-2.1.jar\"/\>

\<resource-root path=\"woodstox-core-6.5.1.jar\"/\>

\</resources\>

\</module\>

El jar de **PlantUML** (plantuml-1.2024.5.jar), cuyo tamaño es casi 12
MB, podría ser excluido si la generación dinámica de diagramas UML, de
todos los proyectos que utilizan el módulo, está inhabilitada.
Actualmente, la generación dinámica de diagramas UML solo es utilizada
por la página **Mapa de Sitio** para mostrar a cada usuario un *mind
map* con solo las opciones del menú a las que está autorizado. La
generación dinámica de diagramas UML se puede inhabilitar, ejecutando la
siguiente instrucción en el método **configureGenerator** del proyecto
Maestro:

setPlantUMLEnabled(false);

# Configuración del proyecto Maestro para utilizar el módulo

Para que la aplicación generada utilice el módulo, en el método
**configureGenerator** del proyecto Maestro se debe agregar esta
dependencia:

addProjectDependency(

ProjectDependency.of(

\"adalid.jee2.shared.lib\",

\"adalid-jee2-shared-lib\",

\"5.3\"

),

ProjectModuleType.JDS

);

# Configuración de WildFly para utilizar el módulo

La ruta del módulo es
**WILDFLY_HOME/modules/system/layers/base/adalid/jee2/shared/lib/main**.

En ese directorio se deben colocar el archivo **module.xml** y los jars
del módulo.

**ADVERTENCIA**: el módulo se debe mantener sincronizado con la librería
del proyecto. Si se agregan nuevas dependencias a la librería
(dependencias con ProjectModuleType.LIB), éstas también se deben agregar
a los **resources** del archivo **module.xml**; y sus jars se deben
copiar al directorio del módulo.
