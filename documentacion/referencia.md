Proyecto Adalid, Plataforma jee2, versión 6.4\
Manual de Referencia
==============================================

# Tabla de Contenido

[Archivos de propiedades](#archivos-de-propiedades)

[Archivos bootstrapping.properties](#archivos-bootstrapping.properties)

[Archivos de propiedades de
plataformas](#archivos-de-propiedades-de-plataformas)

[Archivos de propiedades de
plantillas](#archivos-de-propiedades-de-plantillas)

# Archivos de propiedades

## Archivos bootstrapping.properties

Cada meta‑proyecto debe tener un archivo **bootstrapping.properties**.
Este archivo contiene las propiedades de arranque necesarias para la
generación de proyectos[^1] y se encuentra en el subdirectorio
**src\main\resources** del directorio raíz del meta‑proyecto.

### Propiedad root.folder

Ruta absoluta del directorio raíz de los subdirectorios donde se
almacenan los archivos de los proyectos generados. El valor por omisión
de esta propiedad es el valor de la variable **WORKSPACE** (vea la
descripción de esta variable más adelante, en la sección **Variables**).

### Propiedad velocity.folder

Ruta absoluta del directorio que contiene las macros y plantillas de las
plataformas utilizadas por el meta‑proyecto. Esta propiedad no tiene
valor por omisión y se puede repetir para especificar varios
directorios.

### Propiedad velocity.properties.file

Ruta absoluta del archivo de propiedades de configuración de Velocity.
El valor por omisión de esta propiedad es
***user‑working-directory*/velocity.properties**, donde
***user‑working-directory*** corresponde al valor de la propiedad
**user.dir** de la plataforma Java.

Adalid suministra un archivo de propiedades de configuración de Velocity
(archivo **velocity.properties** del directorio
**adalid/source/development/resources/velocity**). Es posible utilizar
otro archivo de configuración, siempre que éste especifique
**adalid.commons.velocity.VelocityFileResourceLoader** en la propiedad
**file.resource.loader.class**, y que incluya
**macros/global-macros.vm** en la propiedad **velocimacro.library**.

Para mayor información sobre las propiedades de configuración de
Velocity, consulte la sección “***Velocity Configuration Keys and
Values***” de la [Guía del Desarrollador de
Velocity](http://velocity.apache.org/engine/releases/velocity-1.7/developer-guide.html).

### Propiedad velocity.supplementary.properties.file 

Ruta absoluta del archivo de propiedades complementarias de
configuración de Velocity. El valor por omisión de esta propiedad es
***velocity-properties-directory*/velocity.supplementary.properties**,
donde ***velocity-properties-directory*** corresponde al directorio
donde se encuentra el archivo especificado en la propiedad
**velocity.properties.file**.

Adalid suministra un archivo de propiedades complementarias de
configuración de Velocity (archivo **velocity.supplementary.properties**
del directorio **adalid/source/development/resources/velocity**). Es
posible utilizar otro archivo de propiedades complementarias de
configuración. Se recomienda que ese archivo incluya las propiedades del
archivo suministrado por Adalid.

Con propiedades del archivo **velocity.supplementary.properties** se
puede especificar una codificación alternativa para plantillas y
documentos generados con una extensión específica.

La propiedad **input.encoding** del archivo **velocity.properties**
especifica la codificación de caracteres (*encoding*) de las plantillas.
El valor por omisión es ISO-8859-1. Se puede utilizar una codificación
alternativa, como UTF-8.

También se puede utilizar una codificación alternativa para plantillas
con una extensión específica. Para ello, agregue la propiedad
correspondiente a **velocity.supplementary.properties**. Por ejemplo,
agregue **velocity.template.encoding.java=UTF-8** para decodificar las
plantillas con extensión **.java** con UTF-8.

Para especificar una codificación alternativa para una plantilla
específica, utilice la propiedad
[template-encoding](#propiedad-template-encoding) del correspondiente
[archivo de propiedades de
plantilla](#archivos-de-propiedades-de-plantillas).

La propiedad **output.encoding** del archivo **velocity.properties**
especifica la codificación de caracteres (*encoding*) de los documentos
generados. El valor por omisión es ISO-8859-1. Se puede utilizar una
codificación alternativa, como UTF-8.

También se puede utilizar una codificación alternativa para documentos
generados con una extensión específica. Para ello, agregue la propiedad
correspondiente a **velocity.supplementary.properties**. Por ejemplo,
agregue **velocity.document.encoding.java=UTF-8** para codificar los
documentos generados con extensión **.java** con UTF-8.

Para especificar una codificación alternativa para un documento
específico, utilice la propiedad
[file-encoding](#propiedad-file-encoding) del correspondiente [archivo
de propiedades de plantilla](#archivos-de-propiedades-de-plantillas).

### Propiedad sql.dictionary.file.line.separator

Fin de línea de los archivos del diccionario del catálogo. El catálogo
es un conjunto de tablas de la base de datos generada que contienen
meta-data de la aplicación. El diccionario es un conjunto de archivos de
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

El valor por omisión de esta propiedad es `System.lineSeparator()`; se
puede especificar `CRLF` (\r\n) o `LF` (\n) como fin de línea.

### Propiedad sql.dictionary.path

Ruta, relativa al directorio raíz del meta‑proyecto, del subdirectorio
donde se almacenan los archivos del diccionario del catálogo. El
catálogo es un conjunto de tablas de la base de datos generada que
contienen meta-data de la aplicación. El diccionario es un conjunto de
archivos de propiedades (extensión `.properties`), uno para una de las
siguientes entidades:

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

El valor por omisión de esta propiedad es `resources`; sin embargo, los
meta-proyectos generados con el arquetipo de la versión 4.0 en adelante
incluyen esta propiedad con valor `src/main/resources`.

### Propiedad sql.identifier.hash.code.affix

Generación de afijos de identificadores SQL utilizando una [función
hash](https://es.wikipedia.org/wiki/Funci%C3%B3n_hash).

Adalid genera los identificadores de artefactos SQL a partir de los
identificadores especificados en el modelo de la aplicación,
convirtiendo de formato Java a formato SQL, lo cual produce
identificadores más largos que los originales. Además, para ciertos
artefactos es necesario concatenar varios identificadores, por lo que
algunos resultados son realmente largos. Cuando el resultado excede el
límite de caracteres permitido por el manejador de base de datos (63
para PostgreSQL y 30 para Oracle), el identificador generado se debe
*recortar* para respetar el límite. Para reducir el riesgo de colisiones
(generación del mismo identificador SQL para dos o más identificadores
Java diferentes), el identificador *recortado* incluye un afijo (sufijo
o infijo), derivado del identificador completo.

Los afijos generados sin utilizar la función *hash* son de 5 caracteres
numéricos; y los generados utilizando la función *hash* tienen hasta 7
caracteres alfanuméricos, lo que disminuye considerablemente el riesgo
de colisiones.

El valor por omisión de esta propiedad es `false`; sin embargo, los
meta-proyectos generados con el arquetipo de la versión 4.0 en adelante
incluyen esta propiedad con valor `true`.

### Propiedad sql.identifier.hash.pkey.value

Generación de claves primarias de tablas del catálogo de **jee2**
utilizando una [función
hash](https://es.wikipedia.org/wiki/Funci%C3%B3n_hash).

El catálogo es un conjunto de tablas de la base de datos generada que
contienen meta-data de la aplicación. Adalid genera las claves primarias
de las tablas del catálogo a partir de los identificadores especificados
en el modelo de la aplicación, convirtiendo los identificadores a
números enteros *grandes*, de tipo `bigint` de PostgreSQL y `NUMBER(19)`
de Oracle.

Las claves primarias generadas sin utilizar la función *hash* van del 1
al 9.223.372.036.854.775.807; y las generadas utilizando la función
*hash* van del ‑9.223.372.036.854.775.808 al 9.223.372.036.854.775.807,
lo que disminuye a la mitad el riesgo de colisiones.

El valor por omisión de esta propiedad es `false`; sin embargo, los
meta-proyectos generados con el arquetipo de la versión 4.0 en adelante
incluyen esta propiedad con valor `true`.

### Propiedad sql.identifier.info

Información de identificadores SQL demasiado largos.

Esta propiedad determina si al generar se muestran, o no, mensajes
informativos para cada identificador SQL que exceda el límite de
caracteres permitido por el manejador de base de datos. El límite es de
63 para PostgreSQL, y de 30 o 128 para Oracle, dependiendo de su versión
y del valor de la propiedad oracle.database.avoid.long.identifiers, que
se explica más adelante. El mensaje incluye el identificador completo y
los *recortados*, con afijos generados utilizando y sin utilizar la
función *hash*.

El valor por omisión de esta propiedad es `false`.

### Propiedad sql.identifier.warn

Advertencias de identificadores SQL demasiado largos.

Esta propiedad determina si al generar se muestran, o no, mensajes de
advertencia para cada identificador SQL que excede el límite de
caracteres permitido por el manejador de base de datos (63 para
PostgreSQL y 30 para Oracle). El mensaje incluye el identificador
completo y el *recortado*.

El valor por omisión de esta propiedad es `false`.

### Propiedad postgresql.identifier.cryptic.constraint.indexes

Uso de identificadores crípticos para índices y restricciones (claves
únicas y foráneas).

Adalid genera los identificadores de índices y restricciones SQL a
partir de los identificadores especificados en el modelo de la
aplicación. Si el valor de esta propiedad es `false`, esos
identificadores se generan concatenando el identificador de la tabla y
un sufijo numérico; pero, si es `true`, se genera encriptando la
definición completa del índice o restricción, de manera que el
identificador no cambia si su definición no cambia. Cuando se utilizan
identificadores crípticos, la aplicación generada puede hacer *upgrade*
de la base de datos utilizando el script **upgradedb2**, el cual solo
elimina y vuelve a crear índices y restricciones cuya definición haya
cambiado.

El valor por omisión de esta propiedad es `false`; sin embargo, los
meta-proyectos generados con el arquetipo de la versión 5.3 en adelante
incluyen esta propiedad con valor `true`.

### Propiedad postgresql.identifier.trigger.acronym.as.suffix

Generación de sufijos de identificadores de *triggers* en PostgreSQL
utilizando acrónimos.

Adalid genera los identificadores de los *triggers* SQL a partir de los
identificadores especificados en el modelo de la aplicación,
convirtiendo de formato Java a formato SQL y concatenando el
identificador generado para la tabla con un sufijo diferente para cada
tipo de *trigger*.

En Oracle, el sufijo siempre es un separador (\$) y un acrónimo de 3
caracteres alfabéticos. En PostgreSQL, los sufijos generados sin
utilizar acrónimos son de hasta 18 caracteres; y los generados
utilizando acrónimos son de 4 caracteres. La siguiente tabla muestra los
sufijos de *triggers* en PostgreSQL.

<table style="width:49%;" data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 25%" />
<col style="width: 23%" />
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

El valor por omisión de esta propiedad es `false`; sin embargo, los
meta-proyectos generados con el arquetipo de la versión 4.0 en adelante
incluyen esta propiedad con valor `true`.

### Propiedad postgresql.identifier.trigger.function.acronym.as.suffix

Generación de sufijos de identificadores de funciones utilizadas por
*triggers* en PostgreSQL utilizando acrónimos.

Adalid genera los identificadores de algunas funciones utilizadas por
*triggers* SQL a partir de los identificadores especificados en el
modelo de la aplicación, convirtiendo de formato Java a formato SQL y
concatenando el identificador generado para la tabla con un sufijo
diferente para cada tipo de función.

En Oracle, el sufijo siempre es un separador (\$) y un acrónimo de 3
caracteres. En PostgreSQL, los sufijos generados sin utilizar acrónimos
son de hasta 14 caracteres; y los generados utilizando acrónimos son de
4 caracteres. La siguiente tabla muestra los sufijos de funciones de
*triggers* en PostgreSQL.

<table style="width:48%;" data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 24%" />
<col style="width: 23%" />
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

El valor por omisión de esta propiedad es `false`; sin embargo, los
meta-proyectos generados con el arquetipo de la versión 4.0 en adelante
incluyen esta propiedad con valor `true`.

### Propiedad oracle.database.avoid.long.identifiers

A partir de la versión 12.2 de Oracle, el límite de caracteres que puede
tener un identificador pasó de 30 a 128. Esta propiedad especifica si se
evita, o no, el uso de identificadores *largos* (de más de 30
caracteres) cuando se genera para Oracle 12.2 o superior.

Especifique `true` para generar identificadores de hasta 30 caracteres.
Especifique `false` u omita la propiedad para generar identificadores
tan largos como lo permita la versión de Oracle. El valor por omisión de
esta propiedad es `false`.

### Propiedad oracle.database.national.character.set

Esta propiedad especifica si las columnas que contienen datos
alfanuméricos podrán, o no, almacenar caracteres Unicode.

Especifique `true` para generar columnas NCHAR, NVARCHAR2 y NCLOB, que
permiten almacenar caracteres Unicode. Especifique `false` u omita la
propiedad para generar columnas CHAR, VARCHAR2 y CLOB, que no permiten
almacenar caracteres Unicode. El valor por omisión de esta propiedad es
`false`.

### Propiedad oracle.database.extended.max.string.size

A partir de Oracle Database 12c, se puede especificar un tamaño máximo
de 32767 bytes para los tipos de datos VARCHAR2 y NVARCHAR2.

Puede controlar si su base de datos admite este nuevo tamaño máximo
estableciendo su parámetro de inicialización MAX_STRING_SIZE como
EXTENDED, siguiendo el procedimiento que se describe en la página
[Database 12c: Extended
Datatypes](https://gumpx.wordpress.com/tag/database-must-in-upgrade-mode-to-begin-max_string_size-migration/).
El valor predeterminado es STANDARD.

Si su base de datos admite este nuevo tamaño máximo, y su parámetro de
inicialización MAX_STRING_SIZE es EXTENDED, especifique `true` para
generar columnas VARCHAR2 y NVARCHAR2 de hasta 32767 bytes. Especifique
`false` u omita la propiedad para generar columnas VARCHAR2 y NVARCHAR2
de hasta 4000 bytes. El valor por omisión de esta propiedad es `false`.

### Propiedad oracle.identifier.cryptic.constraint.indexes

Uso de identificadores crípticos para índices y restricciones (claves
únicas y foráneas).

Adalid genera los identificadores de índices y restricciones SQL a
partir de los identificadores especificados en el modelo de la
aplicación. Si el valor de esta propiedad es `false`, esos
identificadores se generan concatenando el identificador de la tabla y
un sufijo numérico; pero, si es `true`, se genera encriptando la
definición completa del índice o restricción, de manera que el
identificador no cambia si su definición no cambia. Cuando se utilizan
identificadores crípticos, la aplicación generada puede hacer *upgrade*
de la base de datos utilizando el script **upgradedb2**, el cual solo
elimina y vuelve a crear índices y restricciones cuya definición haya
cambiado.

El valor por omisión de esta propiedad es `false`; sin embargo, los
meta-proyectos generados con el arquetipo de la versión 5.3 en adelante
incluyen esta propiedad con valor `true`.

Los identificadores crípticos tienen más de 30 caracteres y, por lo
tanto, aún si el valor de esta propiedad es `true`, no se generan a
menos que el valor de
[oracle.database.avoid.long.identifiers](#propiedad-oracle.database.avoid.long.identifiers)
sea `false`.

### Variables

El valor de algunas propiedades del archivo **bootstrapping.properties**
puede comenzar con una referencia a las variables **USER_DIR**,
**USER_HOME** o **WORKSPACE**. La notación tales referencias sigue las
reglas de Velocity, tal como se muestra en la siguiente tabla.

| **Variable** | **Notación Formal** | **Notación Abreviada** |
|--------------|---------------------|------------------------|
| USER_DIR     | \${USER_DIR}        | \$USER_DIR             |
| USER_HOME    | \${USER_HOME}       | \$USER_HOME            |
| WORKSPACE    | \${WORKSPACE}       | \$WORKSPACE            |

El valor de **USER_DIR** es la ruta del directorio de trabajo del
usuario (*user working directory*), determinado por la propiedad
**user.dir** de la plataforma Java. El valor de **USER_HOME** es la ruta
del directorio inicial del usuario (*user home directory*), determinado
por la propiedad **user.home** de la plataforma Java. El valor de
**WORKSPACE** se determina de la siguiente manera:

- Primero se busca un archivo de nombre **workspace**; la búsqueda
  comienza en el directorio de trabajo del usuario (**user.dir**) y
  continúa, ascendentemente, hasta conseguir el archivo o llegar al
  directorio raíz. Si se consigue el archivo, el valor de la variable
  **WORKSPACE** será la ruta del directorio que lo contiene.
  **Advertencia**: en Linux esta búsqueda distingue mayúsculas y
  minúsculas.

- Si la búsqueda anterior no consigue el archivo, entonces se procede de
  la misma manera a buscar un directorio de nombre **workspace**. Si se
  consigue, el valor de la variable **WORKSPACE** será la ruta de ese
  directorio.

- Por último, si la búsqueda anterior tampoco da resultado, entonces el
  valor de la variable **WORKSPACE** será **\$USER_HOME/workspace**;
  como ya se mencionó, el valor de la variable **USER_HOME** es la ruta
  del directorio inicial del usuario. Ese directorio suele ser
  **/home/*usuario*** en Linux, y **C:\Users\\*usuario*** en Windows; en
  ambos casos, ***usuario*** corresponde al código del usuario.

### Observaciones

El carácter separador de ruta (*path separator*) que se utiliza en los
valores de las propiedades es la barra oblicua (*slash*), aun en
ambiente Windows.

### Archivo bootstrapping.properties para la plataforma jee2

``` java
root.folder = $WORKSPACE
velocity.folder = $WORKSPACE/adalid/source/development/resources/velocity-prime
velocity.folder = $WORKSPACE/adalid/source/development/resources/velocity-oracle
velocity.folder = $WORKSPACE/adalid/source/development/resources/velocity
velocity.properties.file = \
    $WORKSPACE/adalid/source/development/resources/velocity/velocity.properties
velocity.supplementary.properties.file = \
    $WORKSPACE/adalid/source/development/resources/velocity/velocity.supplementary.properties
```

### Archivo velocity.properties para la plataforma jee2

``` java
runtime.log.logsystem.class = org.apache.velocity.runtime.log.Log4JLogChute
runtime.log.logsystem.log4j.logger = adalid.commons.velocity.VelocityEngineer
file.resource.loader.description = Custom Velocity File Resource Loader
file.resource.loader.class = adalid.commons.velocity.VelocityFileResourceLoader
file.resource.loader.cache = true
velocimacro.library = macros/global-macros.vm
velocimacro.library.autoreload = true
velocimacro.permissions.allow.inline = true
velocimacro.permissions.allow.inline.local.scope = true
velocimacro.permissions.allow.inline.to.replace.global = true
directive.parse.max.depth = 20
input.encoding = ISO-8859-1
output.encoding = ISO-8859-1
```

### Archivo velocity.supplementary.properties para la plataforma jee2

``` java
velocity.document.encoding.classpath=UTF-8
velocity.document.encoding.component=UTF-8
velocity.document.encoding.java=UTF-8
velocity.document.encoding.jrtx=UTF-8
velocity.document.encoding.jrxml=UTF-8
velocity.document.encoding.js=UTF-8
velocity.document.encoding.jsdtscope=UTF-8
velocity.document.encoding.jsp=UTF-8
velocity.document.encoding.jspf=UTF-8
velocity.document.encoding.project=UTF-8
velocity.document.encoding.tld=UTF-8
velocity.document.encoding.userlibraries=UTF-8
velocity.document.encoding.xhtml=UTF-8
velocity.document.encoding.xml=UTF-8
```

## Archivos de propiedades de plataformas

Cada plataforma (o variante de una plataforma) de Adalid se define
mediante un archivo de propiedades que tiene el nombre de la plataforma
(o de la variante) y la extensión **.properties**. Cuando se genera un
proyecto, los archivos de propiedades de las plataformas utilizadas por
el meta‑proyecto se buscan en el directorio definido mediante la
propiedad **platforms.folder** del archivo **bootstrapping.properties**
del meta‑proyecto.

### Propiedades file.resource.loader.path

Ruta de un directorio que contiene archivos de propiedades de
plantillas. La ruta es relativa al directorio definido mediante la
propiedad **platforms.folder** del archivo **bootstrapping.properties**.

Un mismo archivo puede contener tantas propiedades
**file.resource.loader.path** como sea necesario para especificar todos
los directorios de archivos de propiedades de plantillas de la
plataforma.

Cuando se genera un proyecto, se procesan todos los archivos de
propiedades de plantillas que se encuentran en los directorios
especificados, en sus subdirectorios y en los directorios intermedios
entre el directorio definido mediante la propiedad **platforms.folder**
del archivo **bootstrapping.properties** y los directorios
especificados.

### Propiedades .string

Las propiedades **.**<!-- -->**string** permiten definir variables cuyo
valor es una cadena de caracteres. Los nombres de estas propiedades
tienen la forma ***identificador*.string**, en donde ***identificador***
corresponde al nombre que se da a la variable y debe cumplir con las
reglas de nomenclatura de Velocity; es decir, debe comenzar por una
letra y solo puede contener letras, números, guiones y guiones bajos
(*underscores*). El valor de la propiedad es el valor que se da a la
variable.

Se pueden incluir referencias a variables definidas mediante propiedades
**.**<!-- -->**string** en los valores de las propiedades
**do.isolated.delete** y **do.cascaded.delete** del mismo archivo, en
los valores de las propiedades de los archivos de propiedades de
plantillas que se procesan al generar el proyecto y en las plantillas
especificadas en tales archivos. Siguiendo las reglas de Velocity, la
notación formal para las referencias a estas variables es
**\${*identificador*}** y la notación abreviada es
**\$*identificador***.

### Propiedades .class

Las propiedades **.**<!-- -->**class** permiten definir variables cuyo
valor es una clase Java. Los nombres de estas propiedades tienen la
forma ***identificador*.class**, en donde ***identificador***
corresponde al nombre que se da a la variable y debe cumplir con las
reglas de nomenclatura de Velocity; es decir, debe comenzar por una
letra y solo puede contener letras, números, guiones y guiones bajos
(*underscores*). El valor de la propiedad es el nombre completo
(incluyendo el paquete) de una clase Java.

Las variables definidas mediante propiedades **.**<!-- -->**class**
pueden ser utilizadas en las plantillas especificadas en los archivos de
propiedades de plantillas que se procesan al generar el proyecto. Estas
variables se utilizan para ejecutar los métodos estáticos de la clase
especificada. Siguiendo las reglas de Velocity, la notación formal para
las referencias a estas variables es **\${*identificador*}** y la
notación abreviada es **\$*identificador***.

Existe un conjunto de clases para las cuales se definen variables de
manera automática, sin necesidad de utilizar propiedades **.class**. El
nombre de estas variables es el nombre simple (sin el paquete) de la
clase correspondiente a su valor. La siguiente tabla muestra las
variables definidas automáticamente.

| **Variable** | **Valor** | **Notación formal** |
|----|----|----|
| VelocityAid | adalid.commons.velocity.VelocityAid | \${VelocityAid} |
| BitUtils | adalid.commons.util.BitUtils | \${StrUtils} |
| FilUtils | adalid.commons.util.FilUtils | \${StrUtils} |
| ManUtils | adalid.commons.util.ManUtils | \${StrUtils} |
| ObjUtils | adalid.commons.util.ObjUtils | \${ObjUtils} |
| StrUtils | adalid.commons.util.StrUtils | \${StrUtils} |
| TimeUtils | adalid.commons.util.TimeUtils | \${TimeUtils} |
| ChoiceFormat | java.text.ChoiceFormat | \${ChoiceFormat} |
| DateFormat | java.text.DateFormat | \${DateFormat} |
| DateFormatSymbols | java.text.DateFormatSymbols | \${DateFormatSymbols} |
| DecimalFormat | java.text.DecimalFormat | \${DecimalFormat} |
| DecimalFormatSymbols | java.text.DecimalFormatSymbols | \${DecimalFormatSymbols} |
| MessageFormat | java.text.MessageFormat | \${MessageFormat} |
| NumberFormat | java.text.NumberFormat | \${NumberFormat} |
| SimpleDateFormat | java.text.SimpleDateFormat | \${SimpleDateFormat} |
| Locale | java.util.Locale | \${Locale} |
| StringUtils | org.apache.commons.lang.StringUtils | \${StringUtils} |
| StringEscapeUtils | org.apache.commons.lang.StringEscapeUtils | \${StringEscapeUtils} |
| Boolean | java.lang.Boolean | \${Boolean} |
| Byte | java.lang.Byte | \${Byte} |
| Character | java.lang.Character | \${Character} |
| Double | java.lang.Double | \${Double} |
| Float | java.lang.Float | \${Float} |
| Integer | java.lang.Integer | \${Integer} |
| Long | java.lang.Long | \${Long} |
| Short | java.lang.Short | \${Short} |
| String | java.lang.String | \${String} |
| System | java.lang.System | \${System} |
| BigDecimal | java.math.BigDecimal | \${BigDecimal} |
| BigInteger | java.math.BigInteger | \${BigInteger} |
| Date | java.sql.Date | \${Date} |
| Time | java.sql.Time | \${Time} |
| Timestamp | java.sql.Timestamp | \${Timestamp} |

### Propiedades .instance

Las propiedades **.**<!-- -->**instance** permiten definir variables
cuyo valor es una instancia de una clase Java. Los nombres de estas
propiedades tienen la forma ***identificador.*instance**, en donde
***identificador*** corresponde al nombre que se da a la variable y debe
cumplir con las reglas de nomenclatura de Velocity; es decir, debe
comenzar por una letra y solo puede contener letras, números, guiones y
guiones bajos (*underscores*). El valor de la propiedad es el nombre
completo (incluyendo el paquete) de una clase Java que tenga un
constructor público sin parámetros.

Las variables definidas mediante propiedades **.**<!-- -->**instance**
pueden ser utilizadas en las plantillas especificadas en los archivos de
propiedades de plantillas que se procesan al generar el proyecto. Estas
variables se utilizan para ejecutar los métodos de la clase
especificada. Siguiendo las reglas de Velocity, la notación formal para
las referencias a estas variables es **\${*identificador*}** y la
notación abreviada es **\$*identificador***.

Existe una variable de este tipo que se define de manera automática, sin
necesidad utilizar una propiedad **.instance**. El nombre de esta
variable es **project**. El valor de la variable **project** es la
instancia del proyecto que se genera. Siguiendo las reglas de Velocity,
la notación formal para las referencias a esta variable es
**\${project}** y la notación abreviada es **\$project**.

### Propiedades .programmer

Las propiedades **.**<!-- -->**programmer** permiten definir variables
cuyo valor es una instancia de una clase Java. Los nombres de estas
propiedades tienen la forma ***identificador*.programmer**, en donde
***identificador*** corresponde al nombre que se da a la variable y debe
cumplir con las reglas de nomenclatura de Velocity; es decir, debe
comenzar por una letra y solo puede contener letras, números, guiones y
guiones bajos (underscores). El valor de la propiedad es el nombre
completo (incluyendo el paquete) de una clase Java que implemente la
interfaz **adalid.commons.interfaces.Programmer** y tenga un constructor
público sin parámetros.

Las variables definidas mediante propiedades **.**<!-- -->**programmer**
pueden ser utilizadas en las plantillas especificadas en los archivos de
propiedades de plantillas que se procesan al generar el proyecto. Estas
variables se utilizan para ejecutar los métodos de la clase
especificada. Siguiendo las reglas de Velocity, la notación formal para
las referencias a estas variables es **\${*identificador*}** y la
notación abreviada es **\$*identificador***.

### Propiedades .wrapper

Las propiedades **.**<!-- -->**wrapper** permiten especificar las clases
envolventes (*wrapper classes*) de las distintas clases de artefactos de
Adalid. Los nombres de estas propiedades tienen la forma
***wrappable*.wrapper**, en donde ***wrappable*** corresponde al nombre
completo (incluyendo el paquete) de una clase de artefactos de Adalid.
El valor de la propiedad es el nombre completo (incluyendo el paquete)
de una clase Java que implemente la interfaz
**adalid.commons.interfaces.Wrapper** y tenga un constructor con un
objeto de la clase identificada por ***wrappable*** como único
parámetro. Todas las clases de artefactos de Adalid tienen una clase
envolvente predeterminada. Solo para especificar una clase envolvente
diferente para una clase de artefacto en particular hay necesidad de
utilizar una propiedad **.wrapper**. La siguiente tabla muestra las
clases envolventes predeterminadas.

| **Clase de artefacto** | **Clase envolvente predeterminada** |
|:---|----|
| Expresiones | adalid.core.wrappers.ExpressionWrapper |
| Campos de Claves de Acceso | adalid.core.wrappers.KeyFieldWrapper |
| Operaciones | adalid.core.wrappers.OperationWrapper |
| Entidades Persistentes | adalid.core.wrappers.PersistentEntityReferenceWrapper |
| Todas las demás clases de entidades | adalid.core.wrappers.EntityWrapper |
| Propiedades y Parámetros de tipo primitivo | adalid.core.wrappers.DataArtifactWrapper |
| Todas las demás clases de artefactos | adalid.core.wrappers.ArtifactWrapper |

### Propiedades do.isolated.delete

Ruta absoluta de un directorio cuyos archivos son eliminados antes de la
generación del proyecto.

Un mismo archivo puede contener tantas propiedades
**do.isolated.delete** como sea necesario para especificar todos los
directorios cuyos archivos deben ser eliminados.

### Propiedades do.cascaded.delete

Ruta absoluta de un directorio cuyos archivos son eliminados antes de la
generación del proyecto. A diferencia de la propiedad
**do.isolated.delete**, con esta propiedad también son eliminados los
archivos de los subdirectorios del directorio especificado.

Un mismo archivo puede contener tantas propiedades
**do.cascaded.delete** como sea necesario para especificar todos los
directorios cuyos archivos deben ser eliminados.

### Variables

El valor de las propiedades de los archivos de propiedades de
plataformas puede contener referencias a las siguientes variables:

- **project**: instancia del proyecto que se genera.

- **rootFolderSlashedPath**: ruta que se especifica mediante la
  propiedad **root.folder** del archivo **bootstrapping.properties** del
  meta‑proyecto.

- Variables definidas mediante propiedades **.**<!-- -->**string** en
  este mismo archivo

El valor de las propiedades **file.resource.loader.path**,
**do.isolated.delete** y **do.cascaded.delete** puede comenzar con una
referencia a la variable **rootFolderSlashedPath** y contener
referencias a la variable **project**.

El valor de las propiedades **do.isolated.delete** y
**do.cascaded.delete** puede contener referencias a las variables
definidas mediante propiedades **.**<!-- -->**string** en este mismo
archivo.

Siguiendo las reglas de Velocity, la notación formal para las
referencias a una variable es **\${*variable*}** y la notación abreviada
es **\$*variable***, donde ***variable*** corresponde al nombre de la
variable.

### Observaciones

El carácter separador de ruta (*path separator*) que se utiliza en los
valores de las propiedades es la barra oblicua (*slash*), aun en
ambiente Windows.

## Archivos de propiedades de plantillas

### Propiedad template

Ruta de una plantilla para generar archivos. La ruta es relativa al
directorio definido mediante el valor de la propiedad
**file.resource.loader.path** del archivo **velocity.properties**. Esta
propiedad no tiene valor por omisión.

### Propiedad template-type

Tipo de la plantilla especificada mediante la propiedad **template**.
Los valores que puede tomar esta propiedad son: **document** y
**velocity**. Si es **document**, los archivos se generan simplemente
copiando la plantilla. Si es **velocity**, los archivos se generan
utilizando el motor de plantillas (*template engine*) de Velocity para
combinar la plantilla con el modelo de la aplicación. El valor por
omisión de esta propiedad es **velocity**.

### Propiedad template-encoding

Codificación de caracteres de la plantilla especificada mediante la
propiedad **template**. La siguiente tabla muestra los valores que puede
tomar esta propiedad.

| **Valor** | **Descripción** |
|----|----|
| US‑ASCII | ASCII de 7 bits, también conocido como ISO646‑US |
| ISO‑8859‑1 | Alfabeto Latino número 1, también conocido como ISO‑LATIN‑1 |
| UTF‑8 | Formato de transformación Unicode de 8 bits |
| UTF‑16 | Formato de transformación Unicode de 16 bits |
| UTF‑16BE | Formato de transformación Unicode de 16 bits, orden big‑endian |
| UTF‑16LE | Formato de transformación Unicode de 16 bits, orden little‑endian |

El valor por omisión de esta propiedad es **ISO‑8859‑1**.

### Propiedad for-each

Especifica una o más variables que identifican un elemento de una
colección de objetos del modelo de la aplicación. Se genera un archivo
para cada elemento de la colección, utilizando la plantilla especificada
mediante la propiedad **template**.

En su forma simple, el valor de la propiedad **for‑each** es el nombre
de una variable y debe cumplir con las reglas de nomenclatura de
Velocity; es decir, debe comenzar por una letra y solo puede contener
letras, números, guiones y guiones bajos (*underscores*). El valor de la
variable es el elemento de la colección para el que se genera el
archivo. La variable puede ser utilizada en la plantilla especificada
mediante la propiedad **template** para acceder a los métodos del
elemento. Siguiendo las reglas de Velocity, la notación formal para las
referencias a estas variables es **\${*variable*}** y la notación
abreviada es **\$*variable***, en donde ***variable*** corresponde al
nombre especificado.

Cuando se utiliza la forma simple de la propiedad **for‑each**, la
colección se obtiene ejecutando un método del objeto **project**, es
decir, de la instancia del proyecto que se genera. El nombre de este
método puede ser determinado a partir del nombre de la variable o puede
ser explícitamente especificado mediante una propiedad **.getter**, como
se explica en la siguiente sección.

Por ejemplo:

``` java
for‑each = entity
entity.getter = getEntitiesList
```

En el ejemplo anterior se utiliza el método **getEntitiesList** del
objeto **project** para obtener una colección de entidades, y se produce
un archivo para cada entidad de la colección. La plantilla puede acceder
a los métodos de la entidad con referencias a la variable **entity**.

En su forma compuesta, el valor de la propiedad **for‑each** es el
nombre de dos o más variables, separados por un punto y sin espacios
intermedios, al estilo de la notación punteada de Java. Cada uno de los
nombres especificados debe cumplir con las reglas de nomenclatura de
Velocity. El valor de la última variable es el elemento de la colección
para el que se genera el archivo. Los valores de las primeras variables
son los objetos intermedios entre el objeto **project** y el elemento.
Cada una de las variables puede ser utilizada en la plantilla
especificada mediante la propiedad **template** para acceder a los
métodos de los objetos correspondientes.

Cuando se utiliza la forma compuesta de la propiedad **for‑each**,
primero se obtiene un objeto o una colección ejecutando un método del
objeto **project**. Luego se ejecuta un método del objeto obtenido, o de
cada elemento de la colección obtenida, para obtener otro objeto u otra
colección, y esta operación se repite hasta obtener los elementos de la
colección correspondiente a la última variable. El nombre de estos
métodos puede ser determinado a partir del nombre de las variables o
puede ser explícitamente especificado mediante una propiedad
**.getter**, como se explica en la siguiente sección.

Por ejemplo:

``` java
for‑each = entity.operation
entity.getter = getEntitiesList
operation.getter = getBusinessOperationsList
```

En el ejemplo anterior se ejecuta el método **getEntitiesList** del
objeto **project** para obtener una colección de entidades; a
continuación, para cada entidad de la colección se ejecuta su método
**getBusinessOperationsList** para obtener una colección de operaciones,
y se produce un archivo para cada operación de la colección. La
plantilla puede acceder a los métodos de la entidad con referencias a la
variable **entity** y a los métodos de la operación con referencias a la
variable **operation**.

### Propiedades .getter

Las propiedades **.**<!-- -->**getter** permiten definir los métodos
para obtener los objetos o colecciones correspondientes a variables
especificadas mediante la propiedad **for‑each**. Los nombres de estas
propiedades tienen la forma ***variable*.getter**, en donde
***variable*** corresponde al nombre de alguna de las variables
especificadas mediante la propiedad **for‑each**. Los valores de estas
propiedades son nombres de métodos sin parámetros de los objetos
correspondientes.

Se debe especificar una sola propiedad **.getter** para cada variable de
la propiedad **for‑each**. Si no se especifica la propiedad
**.**<!-- -->**getter** de una variable, entonces el nombre del método
que se utiliza para esa variable será el primero de los siguientes
nombres que coincida con el de un método sin parámetros del objeto
correspondiente:

- **get*Plural*List**, donde ***Plural*** es el sustantivo plural del
  nombre de la variable. Para determinar el sustantivo plural se asume
  que el nombre de la variable es un sustantivo simple del idioma
  inglés.

- **get*Plural***, donde ***Plural*** es el sustantivo plural del nombre
  de la variable. Para determinar el sustantivo plural se asume que el
  nombre de la variable es un sustantivo simple del idioma inglés.

- **get*Singular***, donde ***Singular*** es el sustantivo singular del
  nombre de la variable. Para determinar el sustantivo singular se asume
  que el nombre de la variable es un sustantivo simple del idioma
  inglés.

- **get*Variable***, donde ***Variable*** es el nombre de la variable.

Por ejemplo, para la siguiente propiedad **for‑each**:

``` java
for‑each = entity
```

Si no se especifica la propiedad **entity.getter**, entonces el nombre
del método para la variable **entity** será el primero de los siguientes
nombres que coincida con el de un método sin parámetros de la entidad:
**getEntitiesList**, **getEntities**, **getEntity**. Note que son solo
tres posibilidades porque tanto **get*Singular*** como **get*Variable***
dan como resultado **getEntity**.

### Propiedades .predicate

Las propiedades **.**<!-- -->**predicate** permiten definir predicados
para filtrar las colecciones correspondientes a variables especificadas
mediante la propiedad **for‑each**. Los nombres de estas propiedades
tienen la forma ***variable*.predicate**, en donde ***variable***
corresponde al nombre de alguna de las variables especificadas mediante
la propiedad **for‑each**. Los valores de estas propiedades son nombres
completos (incluyendo el paquete) de clases Java que implementen la
interfaz **org.apache.commons.collections.Predicate** y tengan un
constructor público sin parámetros.

Se pueden especificar tantas propiedades **.predicate** como sea
necesario para una misma colección. Los predicados se combinan con el
método establecido por la correspondiente propiedad **.predicate.join**.

### Propiedades .not.predicate

Las propiedades **.not.predicate** permiten definir predicados negados
para filtrar las colecciones correspondientes a variables especificadas
mediante la propiedad **for‑each**. Los nombres de estas propiedades
tienen la forma ***variable*.predicate**, en donde ***variable***
corresponde al nombre de alguna de las variables especificadas mediante
la propiedad **for‑each**. Los valores de estas propiedades son nombres
completos (incluyendo el paquete) de clases Java que implementen la
interfaz **org.apache.commons.collections.Predicate** y tengan un
constructor público sin parámetros.

Se pueden especificar tantas propiedades **.not.predicate** como sea
necesario para una misma colección. Los predicados se combinan con el
método establecido por la correspondiente propiedad **.predicate.join**.

### Propiedades .predicate.join

Método que se utiliza para combinar los predicados definidos para
filtrar una colección. Solo es relevante cuando se especifica más de una
propiedad **.**<!-- -->**predicate** y/o **.not.predicate** para una
misma colección. Los valores que puede tomar esta propiedad son: **all,
any, none** y **one**. Si es **all**, se generan archivos para los
elementos de la colección que cumplan con todos los predicados. Si es
**any**, se generan archivos para los elementos de la colección que
cumplan al menos con uno de los predicados. Si es **none**, se generan
archivos para los elementos de la colección que no cumplan ninguno de
los predicados. Si es **one**, se generan archivos para los elementos de
la colección que no cumplan con uno y solo uno de los predicados. El
valor por omisión de esta propiedad es **all**.

### Propiedades .comparator

Las propiedades **.**<!-- -->**comparator** permiten definir
comparadores para ordenar las colecciones correspondientes a variables
especificadas mediante la propiedad **for‑each**. Los nombres de estas
propiedades tienen la forma ***variable*.comparator**, en donde
***variable*** corresponde al nombre de alguna de las variables
especificadas mediante la propiedad **for‑each**. Los valores de estas
propiedades son nombres completos (incluyendo el paquete) de clases Java
que implementen la interfaz **java.util.Comparator** y tengan un
constructor público sin parámetros.

Se pueden especificar tantas propiedades **.comparator** como sea
necesario para una misma colección. Los comparadores se combinan para
ordenar los elementos de la colección usando todos los comparadores
especificados y en el orden en el que son especificados.

### Propiedad path

Ruta absoluta del directorio donde se almacenan los archivos generados.
El valor por omisión de esta propiedad es el valor de la propiedad
**root.folder** del archivo **bootstrapping.properties**.

### Propiedad package

Paquete Java donde se almacenan los archivos generados. Si el archivo
generado no es un archivo Java, entonces define el subdirectorio (del
directorio definido mediante la propiedad **path**) donde se almacenan
los archivos generados. Para determinar la tuta del subdirectorio, se
cambian los puntos en el nombre del paquete por el carácter separador de
ruta (*path separator*). Esta propiedad no tiene valor por omisión, pero
es opcional.

### Propiedad file

Nombre y, opcionalmente, extensión de los archivos generados. Esta
propiedad no tiene valor por omisión.

### Propiedad file-encoding

Codificación de caracteres de los archivos generados. La siguiente tabla
muestra los valores que puede tomar esta propiedad.

| **Valor** | **Descripción** |
|----|----|
| US‑ASCII | ASCII de 7 bits, también conocido como ISO646‑US |
| ISO‑8859‑1 | Alfabeto Latino número 1, también conocido como ISO‑LATIN‑1 |
| UTF‑8 | Formato de transformación Unicode de 8 bits |
| UTF‑16 | Formato de transformación Unicode de 16 bits |
| UTF‑16BE | Formato de transformación Unicode de 16 bits, orden big‑endian |
| UTF‑16LE | Formato de transformación Unicode de 16 bits, orden little‑endian |

El valor por omisión de esta propiedad es **ISO‑8859‑1**.

### Propiedad disabled

Indica si se generan, o no, archivos. Los valores que puede tomar esta
propiedad son: **true** y **false**. Si es **true**, no se generan
archivos. El valor por omisión de esta propiedad es **false**.

### Propiedad preserve

Indica si se generan, o no, archivos que ya existen. Los valores que
puede tomar esta propiedad son: **true** y **false**. Si es **true**, no
se generan los archivos que ya existen. El valor por omisión de esta
propiedad es **false**.

### Propiedad execute-command

Comando del Sistema Operativo (Windows) que se ejecuta al finalizar la
generación de cada archivo. Esta propiedad no tiene valor por omisión,
pero es opcional.

### Propiedad execute-directory

Ruta del directorio de trabajo (*working directory*) del proceso que se
inicia para ejecutar el comando especificado mediante la propiedad
**execute‑command**. La ruta puede ser absoluta o relativa al directorio
de trabajo del usuario (*user working directory*), cuya ruta se obtiene
de la propiedad **user.dir** de la plataforma Java. El valor por omisión
de esta propiedad es el valor de la propiedad **user.dir** de la
plataforma Java.

### Propiedades .string

Las propiedades **.**<!-- -->**string** permiten definir variables cuyo
valor es una cadena de caracteres. Los nombres de estas propiedades
tienen la forma ***identificador*.string**, en donde ***identificador***
corresponde al nombre que se da a la variable y debe cumplir con las
reglas de nomenclatura de Velocity; es decir, debe comenzar por una
letra y solo puede contener letras, números, guiones y guiones bajos
(*underscores*). El valor de la propiedad es el valor que se da a la
variable.

Se pueden incluir referencias a variables definidas mediante propiedades
**.**<!-- -->**string** en los valores de las propiedades **template**,
**path**, **package**, **file**, **execute-command** y
**execute-directory** del mismo archivo y en la plantilla especificada
mediante la propiedad **template**. Siguiendo las reglas de Velocity, la
notación formal para las referencias a estas variables es
**\${*identificador*}** y la notación abreviada es
**\$*identificador***.

### Propiedades .class

Las propiedades **.**<!-- -->**class** permiten definir variables cuyo
valor es una clase Java. Los nombres de estas propiedades tienen la
forma ***identificador*.class**, en donde ***identificador***
corresponde al nombre que se da a la variable y debe cumplir con las
reglas de nomenclatura de Velocity; es decir, debe comenzar por una
letra y solo puede contener letras, números, guiones y guiones bajos
(*underscores*). El valor de la propiedad es el nombre completo
(incluyendo el paquete) de una clase Java.

Las variables definidas mediante propiedades **.**<!-- -->**class**
pueden ser utilizadas en la plantilla especificada mediante la propiedad
**template**. Estas variables se utilizan para ejecutar los métodos
estáticos de la clase especificada. Siguiendo las reglas de Velocity, la
notación formal para las referencias a estas variables es
**\${*identificador*}** y la notación abreviada es
**\$*identificador***.

Existe un conjunto de clases para las cuales se definen variables de
manera automática, sin necesidad de utilizar propiedades **.class**. El
nombre de estas variables es el nombre simple (sin el paquete) de la
clase correspondiente a su valor. La tabla definida en la sección
[Propiedades .class de Archivos de propiedades de
plataformas](#propiedades-.class) muestra las variables definidas
automáticamente.

### Propiedades .instance

Las propiedades **.**<!-- -->**instance** permiten definir variables
cuyo valor es una instancia de una clase Java. Los nombres de estas
propiedades tienen la forma ***identificador.*instance**, en donde
***identificador*** corresponde al nombre que se da a la variable y debe
cumplir con las reglas de nomenclatura de Velocity; es decir, debe
comenzar por una letra y solo puede contener letras, números, guiones y
guiones bajos (*underscores*). El valor de la propiedad es el nombre
completo (incluyendo el paquete) de una clase Java que tenga un
constructor público sin parámetros.

Las variables definidas mediante propiedades **.**<!-- -->**instance**
pueden ser utilizadas en la plantilla especificada mediante la propiedad
**template**. Estas variables se utilizan para ejecutar los métodos de
la clase especificada. Siguiendo las reglas de Velocity, la notación
formal para las referencias a estas variables es **\${*identificador*}**
y la notación abreviada es **\$*identificador***.

Existe una variable de este tipo que se define de manera automática, sin
necesidad utilizar una propiedad **.instance**. El nombre de esta
variable es **project**. El valor de la variable **project** es la
instancia del proyecto que se genera. Siguiendo las reglas de Velocity,
la notación formal para las referencias a esta variable es
**\${project}** y la notación abreviada es **\$project**.

### Propiedades .programmer

Las propiedades **.**<!-- -->**programmer** permiten definir variables
cuyo valor es una instancia de una clase Java. Los nombres de estas
propiedades tienen la forma ***identificador*.programmer**, en donde
***identificador*** corresponde al nombre que se da a la variable y debe
cumplir con las reglas de nomenclatura de Velocity; es decir, debe
comenzar por una letra y solo puede contener letras, números, guiones y
guiones bajos (*underscores*). El valor de la propiedad es el nombre
completo (incluyendo el paquete) de una clase Java que implemente la
interfaz **adalid.commons.interfaces.Programmer** y tenga un constructor
público sin parámetros.

Las variables definidas mediante propiedades **.**<!-- -->**programmer**
pueden ser utilizadas en la plantilla especificada mediante la propiedad
**template**. Estas variables se utilizan para ejecutar los métodos de
la clase especificada. Siguiendo las reglas de Velocity, la notación
formal para las referencias a estas variables es **\${*identificador*}**
y la notación abreviada es **\$*identificador***.

### Propiedades .wrapper

Las propiedades **.**<!-- -->**wrapper** permiten especificar las clases
envolventes (*wrapper classes*) de las distintas clases de artefactos de
Adalid. Los nombres de estas propiedades tienen la forma
***wrappable*.wrapper**, en donde ***wrappable*** corresponde al nombre
completo (incluyendo el paquete) de una clase de artefactos de Adalid.
El valor de la propiedad es el nombre completo (incluyendo el paquete)
de una clase Java que implemente la interfaz
**adalid.commons.interfaces.Wrapper** y tenga un constructor con un
objeto de la clase identificada por ***wrappable*** como único
parámetro.

Todas las clases de artefactos de Adalid tienen una clase envolvente
predeterminada. Solo para especificar una clase envolvente diferente
para una clase de artefacto en particular hay necesidad de utilizar una
propiedad **.wrapper**. La siguiente tabla muestra las clases
envolventes predeterminadas.

| **Clase de artefacto** | **Clase envolvente predeterminada** |
|:---|----|
| Expresiones | adalid.core.wrappers.ExpressionWrapper |
| Campos de Claves de Acceso | adalid.core.wrappers.KeyFieldWrapper |
| Entidades Persistentes | adalid.core.wrappers.PersistentEntityReferenceWrapper |
| Propiedades y Parámetros de tipo primitivo | adalid.core.wrappers.DataArtifactWrapper |
| Todas las demás clases de artefactos | adalid.core.wrappers.ArtifactWrapper |

### Variables

El valor de las propiedades de los archivos de propiedades de plantillas
puede contener referencias a las siguientes variables:

- **project**: instancia del proyecto que se genera.

- **rootFolderSlashedPath**: ruta que se especifica mediante la
  propiedad **root.folder** del archivo **bootstrapping.properties** del
  meta‑proyecto.

- Variables definidas mediante la propiedad **for-each**.

- Variables definidas mediante propiedades **.string**, en este mismo
  archivo y en el archivo de propiedades de la plataforma.

El valor de las propiedades **template**, **path**, **execute-command**
y **execute-directory** puede comenzar con una referencia a la variable
**rootFolderSlashedPath**.

El valor de las propiedades **template**, **path**, **package**,
**file**, **execute-command** y **execute-directory** puede puede
contener referencias a la variable **project**, a las variables
definidas mediante la propiedad **for-each** y a las variables definidas
mediante propiedades **.string**, en este mismo archivo y en el archivo
de propiedades de la plataforma.

Siguiendo las reglas de Velocity, la notación formal para las
referencias a una variable es **\${*variable*}** y la notación abreviada
es **\$*variable***, donde ***variable*** corresponde al nombre de la
variable.

### Observaciones

El carácter separador de ruta (*path separator*) que se utiliza en los
valores de las propiedades es la barra oblicua (*slash*), aun en
ambiente Windows.

[^1]:  Los meta‑proyectos sirven para modelar aplicaciones y la
    ejecución de los meta‑proyectos genera proyectos que implementan las
    aplicaciones modeladas.
