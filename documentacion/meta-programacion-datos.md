# Generación de datos

Como parte de la meta‑programación, se pueden especificar diferentes
opciones para generar datos que le ayudarán a probar y demostrar su
aplicación. Estas opciones se especifican decorando meta‑entidades y
meta‑propiedades con anotaciones específicas para este propósito, como
se explica en la siguiente sección.

## Definición de opciones para generar datos

> Para generar datos para una entidad, decore la correspondiente
> meta‑entidad con la anotación **@EntityDataGen**. Los elementos de la
> anotación son:

- **start** \[<u>1</u>:2.000.000.000\]: especifica el primer número de
  la serie. Debe ser un número entero del 1 al 2.000.000.000, y debe ser
  menor o igual que el valor especificado, o determinado, para el
  elemento stop. El valor predeterminado es 1.

- **stop** \[1:2.100.000.000\]: especifica el último número de la serie.
  Debe ser un número entero del 1 al 2.100.000.000, y debe ser mayor o
  igual que el valor especificado, o determinado, para el elemento
  start. El valor predeterminado es 100.

- **step** \[<u>1</u>:1.000.000\]: especifica el intervalo entre los
  números de la serie. Debe ser un número entero del 1 al 1.000.000, y
  tiene que ser menor o igual que la diferencia entre stop y start. El
  valor predeterminado es 1.

El número de filas generadas será: stop** - **start** + 1**.

### Generación de referencias a otras entidades

Decore las propiedades que hacen referencia a otras entidades con la
anotación **@EntityReferenceDataGen**. Los elementos de la anotación
son:

- **type** {<u>UNSPECIFIED</u>, DEFAULT, SERIES, RANDOM}: especifica el
  método para generar datos para esta propiedad. Su valor es uno de los
  elementos de la enumeración **DataGenType**. Seleccione DEFAULT para
  generar el valor por omisión de la propiedad (para dar un valor por
  omisión a una propiedad se utiliza el método
  [setDefaultValue](meta-programacion-operaciones#método-setdefaultvalue)). Seleccione SERIES para
  generar un valor en serie. Seleccione RANDOM para generar un valor
  aleatorio.

- **nullable** \[<u>0</u>:100\]: especifica el porcentaje de valores
  nulos que se generarán. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento **type** es RANDOM. El
  valor de **nullable** debe ser un número entero del 0 al 100. El valor
  predeterminado es 10. Si el valor de **nullable** es 100, solo se
  generarán valores nulos.

En el caso de enumeraciones, se puede asignar un peso a cada instancia
de la enumeración, decorando la instancia con la anotación
**@InstanceDataGen**. Esta anotación tiene un único elemento, el cual se
describe a continuación:

- **weight** \[0:100\]: especifica el peso de la instancia. Este
  elemento solo se utiliza si el valor especificado, o determinado, para
  el elemento **type** de la anotación **@EntityReferenceDataGen** es
  RANDOM. El valor de **weight** debe ser un número entero del 0 al 100.
  El valor predeterminado es 1. Si todos los pesos son iguales la
  distribución tiende a ser homogénea.

### Generación de datos booleanos

Decore las propiedades de tipo **BooleanProperty** con la anotación
**@BooleanDataGen**. Los elementos de la anotación son:

- **type** {<u>UNSPECIFIED</u>, DEFAULT, SERIES, RANDOM}: especifica el
  método para generar datos para la propiedad. Su valor es uno de los
  elementos de la enumeración **DataGenType**. Seleccione DEFAULT para
  generar el valor por omisión de la propiedad (para dar un valor por
  omisión a una propiedad se utiliza el método
  [setDefaultValue](meta-programacion-operaciones#método-setdefaultvalue)). Seleccione SERIES para
  generar un valor en serie. Seleccione RANDOM para generar un valor
  aleatorio. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado del atributo es RANDOM.

- **nullable** \[<u>0</u>:100\]: especifica el porcentaje de valores
  nulos que se generarán. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento **type** es RANDOM. El
  valor de **nullable** debe ser un número entero del 0 al 100. El valor
  predeterminado es 0. Si el valor de **nullable** es 100, solo se
  generarán valores nulos. Si **nullable + trueable \> 100**, entonces
  se ajustará el valor de **nullable** a **100 – trueable**, y no se
  generarán valores FALSE.

- **trueable** \[<u>0</u>:100\]: especifica el porcentaje de valores
  TRUE que se generarán. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento **type** es RANDOM. El
  valor de **trueable** debe ser un número entero del 0 al 100. El valor
  predeterminado es 0. Si el valor de **trueable** es 0, todos los
  valores no nulos serán FALSE. Si el valor de **nullable** es 100, solo
  se generarán valores TRUE. Si **nullable + trueable \> 100**, entonces
  se ajustará el valor de **nullable** a **100 – trueable**, y no se
  generarán valores FALSE.

- **function**: especifica el nombre de la función definida por el
  usuario que se utilizará para generar los datos. Este elemento solo se
  utiliza si el valor especificado, o determinado, para el elemento
  **type** es RANDOM o SERIES. La función no se ejecuta si el valor
  generado por el método RANDOM o SERIES es nulo. Los parámetros que
  recibe la función son:

  - **tabla**: nombre de la tabla; su tipo de dato corresponde a
    java.lang.String.

  - **columna**: nombre de la columna; su tipo de dato corresponde a
    java.lang.String.

  - **clave**: clave primaria de la fila; su tipo de dato corresponde a
    java.lang.Integer.

  - **secuencia**: número de secuencia de la fila; su tipo de dato
    corresponde a java.lang.Integer.

  - **valor**: valor calculado por el método RANDOM o SERIES; su tipo de
    dato corresponde a java.lang.Boolean.

### Generación de datos alfanuméricos

Decore las propiedades de tipo **StringProperty** con la anotación
**@CharacterDataGen**. Los elementos de la anotación son:

- **type** {<u>UNSPECIFIED</u>, DEFAULT, SERIES, RANDOM}: especifica el
  método para generar datos para la propiedad. Su valor es uno de los
  elementos de la enumeración **DataGenType**. Seleccione DEFAULT para
  generar el valor por omisión de la propiedad (para dar un valor por
  omisión a una propiedad se utiliza el método
  [setDefaultValue](meta-programacion-operaciones#método-setdefaultvalue)). Seleccione SERIES para
  generar un valor en serie, concatenando **prefix**, **secuencia** y
  **suffix**, donde el valor de **prefix** y **suffix** viene dado por
  sus correspondientes elementos, descritos más adelante; y el valor de
  **secuencia** se obtiene de una serie cíclica que se define utilizando
  los elementos **start**, **stop** y **step**, también descritos más
  adelante. Seleccione RANDOM para generar un valor aleatorio.
  Alternativamente, omita el elemento o seleccione UNSPECIFIED para
  utilizar el valor predeterminado del atributo. El valor predeterminado
  del atributo es RANDOM.

- **loremIpsum** {<u>UNSPECIFIED</u>, TRUE, FALSE}: indica si se permite
  utilizar, o no, textos [Lorem
  ipsum](https://es.wikipedia.org/wiki/Lorem_ipsum) para generar datos
  para la propiedad. Su valor es uno de los elementos de la enumeración
  **Kleenean**. Seleccione TRUE para permitir el uso de textos Lorem
  ipsum; en caso contrario, seleccione FALSE. Alternativamente, omita el
  elemento o seleccione UNSPECIFIED para utilizar el valor
  predeterminado del atributo. El valor predeterminado del atributo es
  FALSE cuando se cumple al menos una de las siguientes condiciones:

  - El método (type) no es UNSPECIFIED.

  - La propiedad tiene un valor por omisión.

  - La propiedad no admite valores duplicados.

  - La propiedad es la propiedad Nombre de la entidad, es decir, está
    decorada con la anotación `@NameProperty`.

  - La cantidad máxima de caracteres que pueden tener los valores de la
    propiedad, determinada por el valor del elemento `maxLength` de su
    anotación `@StringField`, es menor que 30.

  - La propiedad contiene contraseñas, es decir, el valor del elemento
    `password` de su anotación `@PropertyField` es `TRUE`.

  - La propiedad contiene definiciones de documentos incrustados, es
    decir, está decorada con la anotación `@EmbeddedDocument`.

  - La propiedad contiene referencias a archivos, es decir, está
    decorada con la anotación `@FileReference`.

  - La propiedad contiene URLs, es decir, está decorada con la anotación
    `@UrlProperty` o con la anotación `@UniformResourceLocator`.

  - La propiedad es variante, es decir, está decorada con la anotación
    `@VariantString`.

- **start** \[<u>1</u>:2.000.000.000\]: especifica el primer número de
  la serie. Debe ser un número entero del 1 al 2.000.000.000 y tiene que
  ser menor que el valor especificado, o determinado, para el elemento
  stop. El valor predeterminado es 1.

- **stop** \[1:<u>2.100.000.000</u>\]: especifica el último número de la
  serie. Debe ser un número entero del 1 al 2.100.000.000 y tiene que
  ser mayor que el valor especificado, o determinado, para el elemento
  start. El valor predeterminado es 2.100.000.000.

- **step** \[<u>1</u>:1.000.000\]: especifica el intervalo entre los
  números de la serie. Debe ser un número entero del 1 al 1.000.000 y
  tiene que ser menor o igual que la diferencia entre stop y start. El
  valor predeterminado es 1.

- **nullable** \[<u>0</u>:100\]: especifica el porcentaje de valores
  nulos que se generarán. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento **type** es RANDOM. El
  valor de **nullable** debe ser un número entero del 0 al 100. El valor
  predeterminado es 0. Si el valor de **nullable** es 100, solo se
  generarán valores nulos.

- **pattern**: especifica la cadena de caracteres que se utiliza como
  patrón en él método RANDOM. Los caracteres del patrón se copian al
  resultado o se sustituyen por caracteres generados aleatoriamente, de
  la siguiente manera: cada letra **a** minúscula se sustituye por una
  letra minúscula; cada letra **A** mayúscula, por una letra mayúscula;
  cada signo de interrogación (**?**), por una letra, minúscula o
  mayúscula; cada dígito **0**, por un dígito; cada letra **x**
  minúscula**,** por un dígito o una letra minúscula; cada letra **X**
  mayúscula, por un dígito o una letra mayúscula; y cada asterisco (\*),
  por un dígito o una letra, minúscula o mayúscula; los demás caracteres
  son copiados. Para evitar la sustitución de alguno de los caracteres
  especiales previamente mencionados (**a, A, ?, 0, x, X, \***), éste
  debe ser precedido por una barra oblicua inversa (**\\**). Cuando un
  carácter es precedido por una barra oblicua inversa se omite la barra
  y se copia el carácter al resultado; por lo tanto, para copiar una
  barra oblicua inversa debe escribirla dos veces seguidas (**\\**).

- **prefix**: especifica la cadena de caracteres que se utiliza como
  prefijo de los valores generados por los métodos RANDOM y SERIES.

- **suffix**: especifica la cadena de caracteres que se utiliza como
  sufijo de los valores generados por los métodos RANDOM y SERIES.

- **function**: especifica el nombre de la función definida por el
  usuario que se utilizará para generar los datos. Este elemento solo se
  utiliza si el valor especificado, o determinado, para el elemento
  **type** es RANDOM o SERIES. La función no se ejecuta si el valor
  generado por el método RANDOM o SERIES es nulo. Los parámetros que
  recibe la función son:

  - **tabla**: nombre de la tabla; su tipo de dato corresponde a
    java.lang.String.

  - **columna**: nombre de la columna; su tipo de dato corresponde a
    java.lang.String.

  - **clave**: clave primaria de la fila; su tipo de dato corresponde a
    java.lang.Integer.

  - **secuencia**: número de secuencia de la fila; su tipo de dato
    corresponde a java.lang.Integer.

  - **valor**: valor calculado por el método RANDOM o SERIES; su tipo de
    dato corresponde a java.lang.String.

Algunas propiedades tienen funciones predefinidas que se utilizan cuando
no se especifica el valor del elemento function, como se muestra en la
siguiente tabla.

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 42%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Función</strong></th>
<th style="text-align: left;"><strong>Propiedades que la
utilizan</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a>util<span class="op">.</span><span class="fu">string_codigo_entidad</span></span></code></pre></div></td>
<td style="text-align: left;">Claves de negocio
(<code>@BusinessKey</code>)</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a>util<span class="op">.</span><span class="fu">string_nombre_entidad</span></span></code></pre></div></td>
<td style="text-align: left;">Propiedades Nombre
(<code>@NameProperty</code>)</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a>util<span class="op">.</span><span class="fu">string_descripcion_entidad</span></span></code></pre></div></td>
<td style="text-align: left;">Propiedades Descripción
(<code>@DescriptionProperty</code>)</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a>util<span class="op">.</span><span class="fu">string_codigo_usuario</span></span></code></pre></div></td>
<td style="text-align: left;">Propiedades cuyo valor por omisión sea
<code>SpecialCharacterValue.CURRENT_USER_CODE</code></td>
</tr>
</tbody>
</table>

Para evitar que se utilice la función predeterminada de una propiedad,
especifique `function="null"` en su anotación @CharacterDataGen.

La siguiente tabla muestra otras funciones predefinidas que también se
pueden especificar como valor del elemento function de esta anotación.

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 38%" />
<col style="width: 61%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Función</strong></th>
<th style="text-align: left;"><strong>¿Qué genera?</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a>util<span class="op">.</span><span class="fu">string_apellido</span></span></code></pre></div></td>
<td style="text-align: left;">Apellidos de personas</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a>util<span class="op">.</span><span class="fu">string_nombre</span></span></code></pre></div></td>
<td style="text-align: left;">Solo nombres de persona (sin
apellidos)</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a>util<span class="op">.</span><span class="fu">string_nombre_persona</span></span></code></pre></div></td>
<td style="text-align: left;">Nombres y apellidos de personas, separados
por un espacio</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a>util<span class="op">.</span><span class="fu">string_nombre_propiedad</span></span></code></pre></div></td>
<td style="text-align: left;">Nombres de propiedades seguidos por un
número</td>
</tr>
</tbody>
</table>

### Generación de datos numéricos

Decore las propiedades de tipo **BigDecimalProperty, BigIntegerProperty,
ByteProperty, DoubleProperty, FloatProperty, IntegerProperty,
LongProperty** y **ShortProperty**, con la anotación
**@NumericDataGen**. Los elementos de la anotación son:

- **type** {<u>UNSPECIFIED</u>, DEFAULT, SERIES, RANDOM}: especifica el
  método para generar datos para la propiedad. Su valor es uno de los
  elementos de la enumeración **DataGenType**. Seleccione DEFAULT para
  generar el valor por omisión de la propiedad (para dar un valor por
  omisión a una propiedad se utiliza el método
  [setDefaultValue](meta-programacion-operaciones#método-setdefaultvalue)). Seleccione SERIES para
  generar un valor en serie, mediante la fórmula
  **min + factor × secuencia**, donde el valor de **min** y **factor**
  viene dado por sus correspondientes elementos, descritos más adelante;
  y el valor de **secuencia** se obtiene de una serie cíclica que se
  define utilizando los elementos **start**, **stop** y **step**,
  también descritos más adelante. Seleccione RANDOM para generar un
  valor aleatorio, mediante la fórmula **min + factor × f(**random**),**
  donde el valor de **min** y **factor** viene dado por sus
  correspondientes elementos, descritos más adelante; la acción que
  realiza la función **f** viene dada por el elemento **action**,
  también descrito más adelante; y el valor de **random** se obtiene de
  manera aleatoria entre **min** y **max**, donde el valor de **min** y
  **max** viene dado por sus correspondientes elementos, también
  descritos más adelante. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para utilizar el valor predeterminado del
  atributo. El valor predeterminado del atributo es RANDOM.

- **start** \[<u>1</u>:2.000.000.000\]: especifica el primer número de
  la serie. Debe ser un número entero del 1 al 2.000.000.000 y tiene que
  ser menor que el valor especificado, o determinado, para el elemento
  stop. El valor predeterminado es 1.

- **stop** \[1:<u>2.100.000.000</u>\]: especifica el último número de la
  serie. Debe ser un número entero del 1 al 2.100.000.000 y tiene que
  ser mayor que el valor especificado, o determinado, para el elemento
  start. El valor predeterminado es 2.100.000.000.

- **step** \[<u>1</u>:1.000.000\]: especifica el intervalo entre los
  números de la serie. Debe ser un número entero del 1 al 1.000.000 y
  tiene que ser menor o igual que la diferencia entre stop y start. El
  valor predeterminado es 1.

- **nullable** \[<u>0</u>:100\]: especifica el porcentaje de valores
  nulos que se generarán. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento **type** es RANDOM. El
  valor de **nullable** debe ser un número entero del 0 al 100. El valor
  predeterminado es 0. Si el valor de **nullable** es 100, solo se
  generarán valores nulos.

- **min**: especifica el mínimo número **random** generado. Este
  elemento solo se utiliza si el valor especificado, o determinado, para
  el elemento **type** es RANDOM o SERIES. Debe ser un número entero del
  ‑2147483648 al 2147483647. El valor predeterminado es el valor mínimo
  de la propiedad (para dar un valor mínimo a una propiedad se utiliza
  el método [setMinValue](meta-programacion-operaciones#método-setminvalue)). El número **random**
  generado es un resultado intermedio que puede ser redondeado o
  truncado, multiplicado por **factor** y comparado contra el valor
  mínimo y máximo de la propiedad para obtener el resultado final. En
  ningún caso el resultado final será menor que el valor mínimo de la
  propiedad.

- **max**: especifica el máximo número **random** generado. Este
  elemento solo se utiliza si el valor especificado, o determinado, para
  el elemento **type** es RANDOM o SERIES. Debe ser un número entero del
  ‑2147483648 al 2147483647. El valor predeterminado es el valor máximo
  de la propiedad (para dar un valor máximo a una propiedad se utiliza
  el método [setMaxValue](meta-programacion-operaciones#método-setmaxvalue)). El número **random**
  generado es un resultado intermedio que puede ser redondeado o
  truncado, multiplicado por **factor** y comparado contra el valor
  mínimo y máximo de la propiedad para obtener el resultado final. En
  ningún caso el valor generado será mayor que el valor máximo de la
  propiedad.

- **action** \[<u>UNSPECIFIED</u>, ROUND, TRUNCATE\]: especifica la
  acción que se realiza sobre el número **random** generado. Este
  elemento solo se utiliza si el valor especificado, o determinado, para
  el elemento **type** es RANDOM. Su valor es uno de los elementos de la
  enumeración **DataGenNumericAction**. Seleccione ROUND o TRUNCATE para
  redondear o truncar el número **random** generado antes de
  multiplicarlo por **factor**. Alternativamente, omita el elemento o
  seleccione UNSPECIFIED para no ejecutar ninguna acción previa a la
  multiplicación por **factor**.

- **factor**: especifica el factor que multiplica al número **random**
  generado. Este elemento solo se utiliza si el valor especificado, o
  determinado, para el elemento **type** es RANDOM o SERIES. Puede ser
  cualquier número decimal. El valor predeterminado es 1.

- **function**: especifica el nombre de la función definida por el
  usuario que se utilizará para generar los datos. Este elemento solo se
  utiliza si el valor especificado, o determinado, para el elemento
  **type** es RANDOM o SERIES. La función no se ejecuta si el valor
  generado por el método RANDOM o SERIES es nulo. Los parámetros que
  recibe la función son:

  - **tabla**: nombre de la tabla; su tipo de dato corresponde a
    java.lang.String.

  - **columna**: nombre de la columna; su tipo de dato corresponde a
    java.lang.String.

  - **clave**: clave primaria de la fila; su tipo de dato corresponde a
    java.lang.Integer.

  - **secuencia**: número de secuencia de la fila; su tipo de dato
    corresponde a java.lang.Integer.

  - **valor**: valor calculado por el método RANDOM o SERIES; su tipo de
    dato corresponde a java.lang.Number.

### Generación de datos temporales

Decore las propiedades de tipo **DateProperty**, **TimeProperty** y
**TimestampProperty**, con la anotación **@TemporalDataGen**. Los
elementos de **@TemporalDataGen** son:

- **type** {<u>UNSPECIFIED</u>, DEFAULT, SERIES, RANDOM}: especifica el
  método para generar datos para la propiedad. Su valor es uno de los
  elementos de la enumeración **DataGenType**. Seleccione DEFAULT para
  generar el valor por omisión de la propiedad (para dar un valor por
  omisión a una propiedad se utiliza el método
  [setDefaultValue](meta-programacion-operaciones#método-setdefaultvalue)). Seleccione SERIES para
  generar un valor en serie, mediante la fórmula **min + secuencia**,
  donde el valor de **min** viene dado por su correspondiente elemento,
  descrito más adelante; el valor de **secuencia** se obtiene de una
  serie cíclica que se define utilizando los elementos **start**,
  **stop** y **step**, también descritos más adelante; y el intervalo al
  cual se suma el valor de **secuencia** viene dado por el valor del
  elemento **interval**, también descrito más adelante. Seleccione
  RANDOM para generar un valor aleatorio, mediante la fórmula
  **min + **random**,** donde el valor de **min** viene dado por su
  correspondiente elemento, descrito más adelante; y el valor de
  **random** es un número de días, minutos o segundos, para
  **DateProperty**, **TimeProperty** o **TimestampProperty**,
  respectivamente, que se obtiene de manera aleatoria entre **min** y
  **max**. Alternativamente, omita el elemento o seleccione UNSPECIFIED
  para utilizar el valor predeterminado del atributo. El valor
  predeterminado del atributo es RANDOM.

- **start** \[<u>1</u>:2.000.000.000\]: especifica el primer número de
  la serie. Debe ser un número entero del 1 al 2.000.000.000 y tiene que
  ser menor que el valor especificado, o determinado, para el elemento
  stop. El valor predeterminado es 1.

- **stop** \[1:<u>2.100.000.000</u>\]: especifica el último número de la
  serie. Debe ser un número entero del 1 al 2.100.000.000 y tiene que
  ser mayor que el valor especificado, o determinado, para el elemento
  start. El valor predeterminado es 2.100.000.000.

- **step** \[<u>1</u>:1.000.000\]: especifica el intervalo entre los
  números de la serie. Debe ser un número entero del 1 al 1.000.000 y
  tiene que ser menor o igual que la diferencia entre stop y start. El
  valor predeterminado es 1.

- **nullable** \[<u>0</u>:100\]: especifica el porcentaje de valores
  nulos que se generarán. Este elemento solo se utiliza si el valor
  especificado, o determinado, para el elemento **type** es RANDOM. El
  valor de **nullable** debe ser un número entero del 0 al 100. El valor
  predeterminado es 0. Si el valor de **nullable** es 100, solo se
  generarán valores nulos.

- **min**: especifica el mínimo valor generado. Este elemento solo se
  utiliza si el valor especificado, o determinado, para el elemento
  **type** es RANDOM o SERIES. Puede ser un valor constante, acorde con
  el tipo de dato. El formato de una constante de tipo **Date** es
  **yyyy‑mm‑dd**. El formato de una constante de tipo **Time** es
  hh:mm:ss. El formato de una constante de tipo **Timestamp** es
  **yyyy‑mm‑dd hh:mm:ss**. También puede ser una expresión para calcular
  un valor relativo a la fecha y hora de ejecución. Escriba un número
  entero, positivo o negativo, seguido de una letra que identifique el
  intervalo de tiempo al cual desea sumar el número. La letra **D**
  mayúscula corresponde a día; la **M** mayúscula, a mes; la **Y**
  mayúscula, a año; la **h** minúscula, a hora; la **m** minúscula, a
  minuto; y la **s** minúscula, a segundo. El valor predeterminado para
  las propiedades de tipo **DateProperty** es la fecha actual menos 60
  años. El valor predeterminado para las propiedades de tipo
  **DateProperty** es la 00:00. El valor predeterminado para las
  propiedades de tipo **TimestampProperty** es la fecha actual menos 60
  años y la hora actual.

- **max**: especifica el máximo valor generado. Este elemento solo se
  utiliza si el valor especificado, o determinado, para el elemento
  **type** es RANDOM o SERIES. Puede ser un valor constante, acorde con
  el tipo de dato. El formato de una constante de tipo **Date** es
  **yyyy‑mm‑dd**. El formato de una constante de tipo **Time** es
  **hh:mm:ss**. El formato de una constante de tipo **Timestamp** es
  **yyyy‑mm‑dd hh:mm:ss**. También puede ser una expresión para calcular
  un valor relativo a la fecha y hora de ejecución. Escriba un número
  entero, positivo o negativo, seguido de una letra que identifique el
  intervalo de tiempo al cual desea sumar el número. La letra **D**
  mayúscula corresponde a día; la **M** mayúscula, a mes; la **Y**
  mayúscula, a año; la **h** minúscula, a hora; la **m** minúscula, a
  minuto; y la **s** minúscula, a segundo. El valor predeterminado para
  las propiedades de tipo **DateProperty** es la fecha actual más 60
  años. El valor predeterminado para las propiedades de tipo
  **DateProperty** es la 23:59. El valor predeterminado para las
  propiedades de tipo **TimestampProperty** es la fecha actual más 60
  años y la hora actual.

- **interval** {<u>UNSPECIFIED</u>, YEAR, MONTH, DAY, HOUR, MINUTE,
  SECOND}: especifica el intervalo que se incrementa al calcular valores
  en serie. Este elemento solo se utiliza si el valor especificado, o
  determinado, para el elemento **type** es SERIES. Su valor es uno de
  los elementos de la enumeración **DataGenTemporalInterval**.
  Seleccione YEAR, MONTH, DAY, HOUR, MINUTE o SECOND para sumar el valor
  de **secuencia** al año, mes, día, hora, minuto o segundo,
  respectivamente. Alternativamente, omita el elemento o seleccione
  UNSPECIFIED para utilizar el valor predeterminado del atributo. El
  valor predeterminado para las propiedades de tipo **DateProperty** y
  **TimestampProperty** es DAY. El valor omisión para las propiedades de
  tipo **TimeProperty** es HOUR.

- **function**: especifica el nombre de la función definida por el
  usuario que se utilizará para generar los datos. Este elemento solo se
  utiliza si el valor especificado, o determinado, para el elemento
  **type** es RANDOM o SERIES. La función no se ejecuta si el valor
  generado por el método RANDOM o SERIES es nulo. Los parámetros que
  recibe la función son:

  - **tabla**: nombre de la tabla; su tipo de dato corresponde a
    java.lang.String.

  - **columna**: nombre de la columna; su tipo de dato corresponde a
    java.lang.String.

  - **clave**: clave primaria de la fila; su tipo de dato corresponde a
    java.lang.Integer.

  - **secuencia**: número de secuencia de la fila; su tipo de dato
    corresponde a java.lang.Integer.

  - **valor**: valor calculado por el método RANDOM o SERIES; su tipo de
    dato corresponde a java.sql.Date o java.sql.Time o
    java.sql.Timestamp, según corresponda.

