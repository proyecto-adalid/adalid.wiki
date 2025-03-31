# Proyecto Adalid, Plataforma jee2 Especificación de requisitos para el prototipo

# Tabla de Contenido

[Introducción 2](#introducción)

[Definición de entidades 3](#definición-de-entidades)

[Definición de atributos 3](#definición-de-atributos)

[Definición de propiedades 3](#definición-de-propiedades)

[Definición de instancias 4](#definición-de-instancias)

[Definición de operaciones de negocio
6](#definición-de-operaciones-de-negocio)

[Definición de atributos 6](#definición-de-atributos-1)

[Definición de parámetros 6](#definición-de-parámetros)

[Definición de máquinas de estado 8](#definición-de-máquinas-de-estado)

[Definición de estados de la entidad
8](#definición-de-estados-de-la-entidad)

[Definición de transiciones de operaciones
8](#definición-de-transiciones-de-operaciones)

[Definición de disparadores de operaciones
8](#definición-de-disparadores-de-operaciones)

[Definición de módulos 9](#definición-de-módulos)

# Introducción

Esta guía documenta la información que debe contener el modelo para
generar un prototipo básico de la aplicación. Para conocer toda la
información que puede llegar a contener el modelo para generar la
aplicación, refiérase a la Guía de Meta‑Programación.

# Definición de entidades

Cada entidad persistente de la aplicación se define en el modelo. Además
de un conjunto de atributos básicos de la entidad, también se definen
sus propiedades, instancias, operaciones, estados, transiciones y
disparadores.

## Definición de atributos

A continuación se describen los atributos básicos de las entidades.

### Atributos requeridos

Los siguientes son los atributos requeridos para definir una entidad.

-   **entityName**: nombre de la entidad.

-   **entityClass** {ENUMERATION, STANDARD}: clase de recurso.
    Especifique ENUMERATION o STANDARD si la entidad es una enumeración
    o una entidad estándar, respectivamente. Las enumeraciones son
    entidades cuyas instancias son definidas en el modelo, y a las que
    la aplicación generada no permite eliminar ni agregar más instancias
    (podría permitir modificarlas). Las entidades estándar son aquellas
    a las que la aplicación generada si permite agregar, modificar y/o
    eliminar instancias.

-   **entityType** {CONFIGURATION, OPERATION}: tipo de recurso.
    Especifique CONFIGURATION u OPERATION si la entidad es de
    configuración u operación, respectivamente. Las entidades de
    configuración son aquellas cuyas instancias de agregan, en su
    mayoría, durante la puesta en marcha de la aplicación, y a las que
    posteriormente los usuarios agregan, modifican y/o eliminan
    instancias con poca frecuencia. Las entidades de operación son
    aquellas a las que los usuarios agregan, modifican y/o eliminan
    instancias como parte de la operación diaria de la aplicación. Este
    atributo solo aplica a entidades estándar. Todas las enumeraciones
    son entidades de configuración.

-   **description**: breve descripción de la entidad.

#### Atributos requeridos si la entidad extiende otra entidad

-   **baseEntity**: nombre de la entidad extendida.

## Definición de propiedades

### Propiedades indispensables en enumeraciones

> Toda enumeración debe tener una clave primaria de tipo **Integer** y
> una clave de negocio de tipo **String**. Salvo que se especifiquen
> explícitamente, estas propiedades se definen automáticamente con el
> nombre **numero** y **codigo**, respectivamente. La longitud máxima de
> la clave de negocio definida automáticamente es de 30 caracteres. El
> resto de las propiedades (si existe alguna) deben especificarse
> explícitamente. La aplicación generada no permite modificar el valor
> de las propiedades clave primaria y código; pero podría permitir
> modificar el valor de las propiedades adicionales.

### Propiedades indispensables en entidades estándar

> Toda entidad estándar debe tener una clave primaria y una propiedad
> versión, ambas de tipo **Long**. Salvo que se especifiquen
> explícitamente, estas propiedades se definen automáticamente con el
> nombre **id** y **version**, respectivamente. Por otra parte, no es
> requerido, pero se recomienda incluir una clave de negocio y una
> propiedad nombre, ambas de tipo **String**. El resto de las
> propiedades deben especificarse explícitamente.

### Atributos requeridos

Los siguientes son los atributos requeridos para definir una propiedad.

-   **entityName**: nombre de la entidad a la que pertenece la
    propiedad.

-   **propertyName**: nombre de la propiedad.

-   **propertyType**: tipo de dato. Si la propiedad es una referencia a
    una entidad, especifique el nombre de la entidad referenciada. Si la
    propiedad es una primitiva, especifique uno de los siguientes tipos:

    -   **BigDecimal:** para definir números decimales, con signo y
        precisión variable.

    -   **Binary:** para definir "objetos binarios" (archivos MS Office,
        PDF, imágenes, vídeos, etc.).

    -   **Boolean:** para definir booleanos (TRUE o FALSE).

    -   **Date:** para definir fechas.

    -   **Integer:** para definir números enteros, con signo, entre
        -2.147.483.648 y 2.147.483.647.

    -   **Long:** para definir números enteros, con signo, entre
        -9.223.372.036.854.775.808 y 9.223.372.036.854.775.807.

    -   **String:** para definir cadenas de caracteres de longitud
        variable.

    -   **Time:** para definir horas.

    -   **Timestamp:** para definir sellos de tiempo (*timestamps*).

-   **required** {TRUE, FALSE}: indica si la el valor de la propiedad
    es, o no, obligatoriamente requerido para la ejecución de las
    operaciones **insert** y **update** de la entidad.

-   **description**: breve descripción de la propiedad.

#### Atributos requeridos si la propiedad es BigDecimal

-   **precision:** cantidad de dígitos significativos de la propiedad.

-   **scale:** cantidad de decimales de la propiedad.

#### Atributos requeridos si la propiedad es String

-   **length:** cantidad máxima de caracteres que pueden tener los
    valores de la propiedad.

## Definición de instancias

> Normalmente solo las entidades que representan una enumeración tienen
> instancias definidas; más aún, [toda enumeración debe tener al menos
> una instancia]{.underline}, ya que las instancias corresponden a los
> elementos de la enumeración. Las instancias generan filas en la tabla
> de la base de datos que corresponde a la entidad.

### Atributos requeridos

Los siguientes son los atributos requeridos para definir una instancia.

-   **entityName**: nombre de la entidad a la que pertenece la
    instancia.

-   **instanceName**: nombre de la instancia.

-   **description**: breve descripción de la instancia.

### Definición de valores de otras propiedades de la instancia

El valor de la clave primaria de la instancia lo determina el orden en
el que se definen las instancias de la entidad (la clave de la primera
instancia definida será 1, la siguiente será 2, etc.); y el valor de la
clave de negocio es el nombre de la instancia. Si la entidad tiene otras
propiedades, se debe especificar el valor de cada propiedad adicional
para cada instancia. Por ejemplo, si la entidad FormaPago es una
enumeración que tiene tres instancias y dos propiedades adicionales
llamadas porcentajeDescuento y montoLimite, entonces los valores de las
propiedades adicionales se especificarían como se ilustra en la
siguiente tabla:

  ------------------------------------------------------------------------
  **instanceName**              **porcentajeDescuento**    **montoLimite**
  ---------------------- ------------------------------ ------------------
  Efectivo                                           10         10,000,000

  Cheque                                              5         50,000,000

  Tarjeta de Crédito                                  0        100,000,000
  ------------------------------------------------------------------------

La clave primaria de **Efectivo** será 1; la de **Cheque**, 2; y la de
**Tarjeta de Crédito**, 3. Tal como se mencionó antes, la aplicación
generada no permite modificar el valor de las propiedades clave primaria
y código; pero podría permitir modificar el valor de las propiedades
adicionales; en este ejemplo, permitiría modificar el valor de
porcentajeDescuento y montoLimite.

# Definición de operaciones de negocio

No es necesario definir las operaciones básicas de consulta, inserción,
actualización y eliminación de instancias de la entidad; estas
operaciones se definen automáticamente con el nombre **select**,
**insert**, **update** y **delete**, respectivamente. Las demás
operaciones, conocidas como operaciones de negocio, deben definirse
explícitamente.

## Definición de atributos

A continuación se describen los atributos básicos de las operaciones.

### Atributos requeridos

Los siguientes son los atributos requeridos para definir una operación.

-   **entityName**: nombre de la entidad a la que pertenece la
    operación.

-   **operationName**: nombre de la operación.

-   **operationClass** {EXPORT, REPORT, PROCESS}: clase de operación.
    Especifique EXPORT o REPORT si la operación genera un archivo o un
    informe, respectivamente. Para las demás operaciones especifique
    PROCESS.

-   **operationType** {INSTANCE, CLASS}: tipo de operación. Especifique
    INSTANCE o CLASS si la operación es una operación de instancia o de
    clase, respectivamente. Las operaciones de instancia son operaciones
    que actúan sobre una instancia específica de la entidad a la que
    pertenece la operación; las operaciones de clase pueden actuar sobre
    un número indeterminado de instancias de esa entidad.

-   **description**: breve descripción de la operación.

## Definición de parámetros

Los parámetros de las operaciones EXPORT o REPORT se utilizan como
criterios de selección de las instancias que se deben incluir en el
archivo o informe generado, respectivamente. Los parámetros de las
operaciones PROCESS son utilizados arbitrariamente por esas operaciones.

### Propiedades indispensables en operaciones de instancia

> Toda operación de instancia debe incluir entre sus parámetros una
> referencia a la entidad a la que pertenece. Salvo que se especifique
> explícitamente, estos parámetros se definen automáticamente con el
> nombre de la entidad y son parámetros requeridos (no opcionales) de la
> operación.

### Atributos requeridos

Los siguientes son los atributos requeridos para definir un parámetro.

-   **entityName**: nombre de la entidad a la que pertenece la
    operación.

-   **operationName**: nombre de la operación a la que pertenece el
    parámetro.

-   **parameterName**: nombre del parámetro.

-   **parameterType**: tipo de dato. Si el parámetro es una referencia a
    una entidad, especifique el nombre de la entidad referenciada. Si el
    parámetro es una primitiva, especifique uno de los siguientes tipos:

    -   **BigDecimal:** para definir números decimales, con signo y
        precisión variable.

    -   **Binary:** para definir "objetos binarios" (archivos MS Office,
        PDF, imágenes, vídeos, etc.).

    -   **Boolean:** para definir booleanos (TRUE o FALSE).

    -   **Date:** para definir fechas.

    -   **Integer:** para definir números enteros, con signo, entre
        -2.147.483.648 y 2.147.483.647.

    -   **Long:** para definir números enteros, con signo, entre
        -9.223.372.036.854.775.808 y 9.223.372.036.854.775.807.

    -   **String:** para definir cadenas de caracteres de longitud
        variable.

    -   **Time:** para definir horas.

    -   **Timestamp:** para definir sellos de tiempo (*timestamps*).

-   **required** {TRUE, FALSE}: indica si el valor del parámetro es, o
    no, obligatoriamente requerido para la ejecución de la operación.

-   **description**: breve descripción del parámetro.

#### Atributos requeridos si el parámetro es BigDecimal

-   **precision:** cantidad de dígitos significativos del parámetro.

-   **scale:** cantidad de decimales del parámetro.

#### Atributos requeridos si el parámetro es String

-   **precision:** cantidad máxima de caracteres que pueden tener los
    valores del parámetro.

# Definición de máquinas de estado

## Definición de estados de la entidad

Cada estado de cada entidad de la aplicación se define en el modelo. El
estado especial **inexistente** se define automáticamente para cada
entidad. El resto de los estados debe ser definido explícitamente. Los
siguientes son los atributos requeridos para definir un estado.

-   **entityName**: nombre de la entidad a la que corresponde el estado.

-   **stateName**: nombre del estado.

-   **description**: breve descripción del estado.

## Definición de transiciones de operaciones

Las transiciones de estado las llevan a cabo las operaciones de negocio
de la entidad, salvo la operación **insert**, que puede hacer la
transición desde el estado **inexistente** a alguno de los otros estados
de la instancia. Una operación puede llevar a cabo una, ninguna o más de
una transición. Los siguientes son los atributos requeridos para definir
una transición.

-   **entityName**: nombre de la entidad a la que corresponde la
    transición.

-   **operationName**: nombre de la operación a la que corresponde la
    transición.

-   **initialState**: nombre del estado inicial de la transición.

-   **finalState**: nombre del estado final de la transición.

-   **description**: breve descripción de la transición.

## Definición de disparadores de operaciones

Los disparadores de operaciones permiten programar las correspondientes
notificaciones a los usuarios del sistema que deben ejecutar cierta(s)
operación(es) sobre una instancia de la entidad cuando dicha instancia
llega a un estado determinado. Los siguientes son los atributos
requeridos para definir un disparador.

-   **entityName**: nombre de la entidad a la que corresponde el
    disparador.

-   **operationName**: nombre de la operación a la que corresponde el
    disparador.

-   **stateName**: nombre del estado final de alguna transición.

-   **description**: breve descripción del disparador.

# Definición de módulos

Un módulo es una lista de entidades funcionalmente relacionadas. Los
siguientes son los atributos requeridos para definir un estado.

-   **moduleName**: nombre del módulo.

-   **description**: breve descripción del módulo.

Junto con estos atributos se debe especificar la lista de entidades que
integran el módulo.
