Proyecto Adalid\
Guía de Complementos Extraoficiales
===================================

# Tabla de Contenido

[Definición y generación de máquinas de
estado](#definición-y-generación-de-máquinas-de-estado)

[Máquinas de estados UML](#máquinas-de-estados-uml)

[Definición de estados, transiciones y
disparadores](#definición-de-estados-transiciones-y-disparadores)

[Generación diagramas de estado
UML](#generación-diagramas-de-estado-uml)

[Generación de meta‑java de máquinas de
estado](#generación-de-metajava-de-máquinas-de-estado)

[Generación de diagramas UML](#generación-de-diagramas-uml)

[Generación de archivos de ayuda
en-línea](#generación-de-archivos-de-ayuda-en-línea)

# Definición y generación de máquinas de estado

## Máquinas de estados UML

Una máquina de estado UML, también conocida como diagrama de estado UML,
es una implementación significativamente mejorada del concepto
matemático de un autómata finito en aplicaciones informáticas tal como
se expresa en la notación del lenguaje de modelado unificado (UML).

Las máquinas de estado permiten organizar la forma en que funciona un
dispositivo, un programa de computadora u otro proceso de tal manera que
una entidad siempre esté exactamente en uno de una serie de estados
posibles y donde haya transiciones condicionales definidas entre estos
estados.

Por ejemplo, este es el diagrama de estados UML de la entidad
**Convocatoria**, generado a partir de su definición en el modelo.

![](./complementos/media/image1.png)

Como se puede apreciar en este ejemplo, el diagrama de estados UML es un
[grafo dirigido](https://es.wikipedia.org/wiki/Grafo_dirigido) en el que
los nodos corresponden a los estados de la entidad y los arcos
corresponden a las operaciones de la entidad que realizan las
transiciones entre estados.

En el diagrama también se aprecian algunas extensiones al UML
introducidas por Adalid. La primera de esas extensiones aplica a la
transición inicial. Según el UML, cada diagrama de estado debe tener una
transición de este tipo, la cual se origina en un círculo sólido,
termina en el estado predeterminado, y no se debe etiquetar, ya que no
es desencadenada por un evento. Otra particularidad de la transición
inicial es que es la única transición que no tiene estado inicial; por
definición, solo tiene estado final. En las máquinas de estado de
Adalid, puede haber más de una transición inicial, una para cada posible
estado en el que la operación **insert** de la entidad pueda agregar las
nuevas instancias y, como todas las demás transiciones, se etiquetan con
el nombre de la operación. La operación **insert** es ejecutada por las
páginas de registro de la entidad y por todas las operaciones de negocio
(de la misma o de otras entidades) que puedan agregar nuevas instancias
de la entidad; por lo tanto, las transiciones iniciales siempre son
desencadenadas por el evento (trigger de base de datos) **after insert**
de la operación **insert**. Todas las demás transiciones son
desencadenadas por la ejecución de alguna operación de negocio propia de
la entidad.

Otra extensión permite visualizar en el diagrama los disparadores de
notificaciones asociados a cada estado. El Gestor de Tareas de las
aplicaciones generadas con la plataforma **jee2** envía una notificación
a todos aquellos usuarios que "pueden y deben" ejecutar la operación
especificada en cada disparador de cada estado; en el diagrama anterior,
enviará una notificación a todos aquellos usuarios que "pueden y deben"
ejecutar la operación **notificar** para cada Convocatoria que sea
colocada en el estado **registrada**.

No todas las operaciones de negocio pueden ser ejecutadas directamente
por el usuario a través de la interfaz gráfica de la aplicación
generada. Las operaciones *programáticas* son, por definición,
ejecutadas solamente por triggers de base de datos o por otras
operaciones de negocio (de la misma o de otras entidades). Otra
extensión permite visualizar en el diagrama los nombres de operaciones
programáticas en letra cursiva; en el diagrama anterior, ese es el caso
de la operación **finalizar**. Dado que todas las transiciones de la
máquina de estados de una entidad solamente pueden ser desencadenadas
por la ejecución de alguna operación propia de la entidad (**insert** o
de negocio), cuando la transición sea consecuencia de la ejecución de
una operación de otra entidad (**insert**, **update**, **delete** o de
negocio), esa operación deberá ejecutar la operación propia de la
entidad que realiza la transición; en ese escenario, las operaciones
programáticas son necesarias para realizar transiciones que los usuarios
no deban ejecutar directamente.

La siguiente tabla resume las transiciones de la máquina de estado de la
entidad **Convocatoria**.

| **Operación** | **Estado Inicial** | **Estado Final** |
|---------------|--------------------|------------------|
| insert        |                    | registrada       |
| notificar     | registrada         | notificada       |
| finalizar     | notificada         | finalizada       |

La siguiente tabla resume los disparadores de la máquina de estado de la
entidad **Convocatoria**.

| **Operación** | **Estado Inicial** |
|---------------|--------------------|
| notificar     | registrada         |

El ejemplo anterior muestra una máquina de estados particularmente
simple. El siguiente, una mucho más compleja.

![](./complementos/media/image2.png)

![](./complementos/media/image3.png)

A pesar de su complejidad, la máquina de estados de la entidad
**GrupoInscripcion** también está completamente definida con los mismos
elementos básicos: estados, transiciones y disparadores de
notificaciones.

En el diagrama anterior se puede apreciar que la relación entre
operaciones y estados es *de muchos a muchos* (many-to-many), es decir:

- Una misma operación puede ser ejecutada en diferentes estados
  (iniciales); por ejemplo, la operación **disolver** se puede ejecutar
  en los estados **registrado**, **confirmado** y **objetado**.

- Una misma operación puede realizar transiciones a diferentes estados
  (finales); por ejemplo, la operación **generarPago** puede realizar
  transiciones del estado **aprobado** a los estados **pagoPendiente** o
  **pagoExonerado**.

- Además, aunque es menos frecuente, un mismo estado puede ser el
  resultado de dos o más operaciones; de esto no hay un ejemplo en el
  diagrama anterior.

En cambio, la relación entre disparadores y estados es *de uno a muchos*
(one-to-many), es decir:

- Un estado puede tener varios disparadores, uno para cada operación que
  “pueda y deba” ser ejecutada en ese estado.

- Un disparador solo pertenece a un estado.

La siguiente tabla resume las transiciones de la máquina de estado de la
entidad **GrupoInscripcion**.

| **Operación** | **Estado Inicial** | **Estado Final** |
|----|----|----|
| insert |  | registrado |
| confirmar | registrado | confirmado |
| corregir | objetado | corregido |
| disolver | registrado | disuelto |
| disolver | confirmado | disuelto |
| disolver | objetado | disuelto |
| aprobar | confirmado | aprobado |
| aprobar | corregido | aprobado |
| objetar | confirmado | objetado |
| objetar | corregido | objetado |
| generarPago | aprobado | pagoExonerado |
| generarPago | aprobado | pagoPendiente |
| confirmarPago | pagoPendiente | pagado |
| solicitarCorreccionPago | pagado | pagoInvalido |
| solicitarCorreccionPago | pagoCorregido | pagoInvalido |
| confirmarCorreccionPago | pagoInvalido | pagoCorregido |
| validarPago | pagado | pagoValidado |
| validarPago | pagoCorregido | pagoValidado |
| confirmarContratoFirmadoIes | pagoExonerado | contratoFirmadoIes |
| confirmarContratoFirmadoIes | pagoValidado | contratoFirmadoIes |
| confirmarContratoFirmadoIes | contratoCorregidoAneaes | contratoFirmadoIes |
| solicitarCorreccionContratoAneaes | pagoExonerado | contratoCorreccionAneaes |
| solicitarCorreccionContratoAneaes | pagoValidado | contratoCorreccionAneaes |
| solicitarCorreccionContratoAneaes | contratoCorregidoAneaes | contratoCorreccionAneaes |
| confirmarCorreccionContratoAneaes | contratoCorreccionAneaes | contratoCorregidoAneaes |
| confirmarContratoFirmadoAneaes | contratoFirmadoIes | contratoFirmadoAneaes |
| confirmarContratoFirmadoAneaes | contratoCorregidoIes | contratoFirmadoAneaes |
| solicitarCorreccionContratoIes | contratoFirmadoIes | contratoCorreccionIes |
| solicitarCorreccionContratoIes | contratoCorregidoIes | contratoCorreccionIes |
| confirmarCorreccionContratoIes | contratoCorreccionIes | contratoCorregidoIes |
| asignar | contratoFirmadoAneaes | asignado |

La siguiente tabla resume los disparadores de la máquina de estado de la
entidad **GrupoInscripcion**.

| **Operación**                     | **Estado Inicial**       |
|-----------------------------------|:-------------------------|
| confirmar                         | registrado               |
| corregir                          | objetado                 |
| aprobar                           | confirmado               |
| aprobar                           | corregido                |
| generarPago                       | aprobado                 |
| validarPago                       | pagado                   |
| validarPago                       | pagoCorregido            |
| confirmarPago                     | pagoPendiente            |
| confirmarCorreccionPago           | pagoInvalido             |
| confirmarContratoFirmadoIes       | pagoExonerado            |
| confirmarContratoFirmadoIes       | pagoValidado             |
| confirmarContratoFirmadoIes       | contratoCorregidoAneaes  |
| confirmarCorreccionContratoIes    | contratoCorreccionIes    |
| confirmarContratoFirmadoAneaes    | contratoFirmadoIes       |
| confirmarContratoFirmadoAneaes    | contratoCorregidoIes     |
| confirmarCorreccionContratoAneaes | contratoCorreccionAneaes |
| asignar                           | contratoFirmadoAneaes    |

## Definición de estados, transiciones y disparadores

He aquí algunas pautas para la definición de estados, transiciones y
disparadores:

- Debe existir al menos un estado en el cual colocar las nuevas
  instancias de la entidad. En UML se le conoce como el estado
  predeterminado y es el estado final de la transición inicial. Aunque
  usualmente es una sola, en las máquinas de estado de Adalid, puede
  haber más de una transición inicial, una para cada posible estado en
  el que la operación **insert** de la entidad pueda agregar nuevas
  instancias.

- La mayoría de los estados se puede identificar a partir del Modelo de
  Procesos de Negocio o BPM, por las siglas en inglés de Business
  Process Model. Por regla general, cada vez que en el BPM el control
  del proceso pasa de un actor a otro, hay una transición a otro estado;
  la transición es realizada por la operación que corresponde a la
  última de las tareas que el primero de los actores debe realizar hasta
  ese momento; y el estado es un estado inicial de la operación que
  corresponde a la primera de las tareas que debe llevar a cabo el
  segundo actor. Adicionalmente, se suele agregar un disparador a la
  máquina de estados para que el Gestor de Tareas notifique al segundo
  actor que la entidad está lista para que lleve a cabo sus tareas. Por
  eso es importante que en el BPM se definan los actores con suficiente
  nivel de detalle, de modo que, asumiendo que el BPM se representa con
  BPMN, a cada salto de *carril de* *piscina* (pool lane) le corresponda
  una transición a otro estado. En algunos casos, la operación para
  realizar la transición podría ni siquiera estar definida en el BPM;
  esto suele ocurrir cuando la culminación de las tareas queda a
  criterio del usuario; por ejemplo, si el usuario debe registrar cierta
  información de manera opcional; en esos casos, se debe agregar una
  nueva operación que usualmente es muy simple, ya que solo debe
  realizar la transición cuando el usuario decida que su tarea está
  terminada. Por otra parte, para cada carril se debe definir al menos
  un rol en el Módulo de Control de Acceso; y en ese rol se deben
  autorizar las operaciones que debe ejecutar el actor al que
  corresponde el carril.

- También puede darse el caso de que, aún sin cambiar de actor, sea
  necesario definir nuevos estados y transiciones. Si, por ejemplo,
  fuese necesario esperar un periodo de tiempo entre una tarea y la
  siguiente, o esperar que ocurra un evento fuera de la máquina de
  estados (quizá incluso fuera de la aplicación), se debería colocar la
  entidad en un estado que indique que se encuentra en ese periodo de
  espera y, posteriormente, colocarla en otro estado que indique que esa
  espera ha concluido; de esta manera, las estadísticas del tiempo para
  realizar la tarea antes del periodo de espera no se distorsionan.
  Usualmente, mediante procesos de negocio calendarizados se evalúa
  continuamente la entidad hasta que concluye la espera, se realiza la
  transición al siguiente estado (espera concluida) y, mediante un
  disparador, se notifica al actor que debe realizar la siguiente tarea.

## Generación diagramas de estado UML

Para generar los diagramas de estado UML de su aplicación, ejecute la
clase `MetaDataUmlState` del meta‑proyecto, la cual construye el
proyecto Maestro utilizando la plataforma **meta‑data‑uml‑state**.

La clase `MetaDataUmlState` se encuentra en el paquete
`root‑package.meta.util.extra`; el prefijo `root‑package` corresponde al
nombre del paquete raíz que se especificó al crear el meta-proyecto con
el arquetipo **meta‑jee2‑archetype**.

Para cada entidad del proyecto que tenga definida una máquina de estados
se genera un archivo gráfico (.png) y uno de texto (.txt) que contiene
las instrucciones para la generación del diagrama utilizando
[PlantUML](https://plantuml.com/es/). Los archivos se almacenan en el
subdirectorio `/source/development/resources/ documents/uml/state` del
proyecto generado.

## Generación de meta‑java de máquinas de estado

Para generar meta‑java de máquinas de estado de su aplicación, ejecute
la clase `MetaJavaStates` del meta‑proyecto, la cual construye el
proyecto Maestro con la plataforma **meta‑java‑states**.

La clase `MetaJavaStates` se encuentra en el paquete
`root‑package.meta.util.extra`; el prefijo `root‑package` corresponde al
nombre del paquete raíz que se especificó al crear el meta-proyecto con
el arquetipo **meta‑jee2‑archetype**.

Para cada entidad del proyecto que tenga una propiedad *estado*, es
decir, una referencia a una enumeración decorada con la anotación
**StateProperty**, se genera una extensión con el código meta‑java de la
máquina de estado, a partir de las instancias definidas en la
enumeración (cada instancia corresponde a un estado). Las extensiones se
generan en el paquete `meta.entidad.ext`, el cual se almacena en el
subdirectorio definido por la propiedad `metajava.path` del archivo
**bootstrapping.properties**, y cuyo valor predeterminado es
`src/test/java`. Para obtener más información respecto al archivo
bootstrapping.properties, consulte el Manual de Referencia.

Para mejores resultados, los estados, es decir, las instancias de la
enumeración, se deben definir en el orden en el que normalmente se
efectúan las transiciones; y los nombres de las instancias deben incluir
el participio pasado del verbo, en singular o plural, masculino o
femenino, que mejor identifique al estado; por ejemplo:

- ``` java
  SOLICITUD_REGISTRADA
  ```

- ``` java
  SOLICITUD_APROBADA
  ```

- ``` java
  SOLICITUD_RECHAZADA
  ```

- ``` java
  SOLICITUD_CORREGIDA
  ```

- ``` java
  SERVICIO_INSTALADO
  ```

Algunos verbos tienen un significado especial al momento de generar las
correspondientes operaciones, transiciones y disparadores. Estos son:

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 69%" />
<col style="width: 30%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Participio pasado incluido en el
nombre del estado</strong></th>
<th><strong>Significado</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">ACEPTADA, ACEPTADAS, ACEPTADO,
ACEPTADOS</td>
<td rowspan="3">Aceptación</td>
</tr>
<tr>
<td style="text-align: left;">APROBADA, APROBADAS, APROBADO,
APROBADOS</td>
</tr>
<tr>
<td style="text-align: left;">OTORGADA, OTORGADAS, OTORGADO,
OTORGADOS</td>
</tr>
<tr>
<td style="text-align: left;">RECHAZADA, RECHAZADAS, RECHAZADO,
RECHAZADOS</td>
<td rowspan="3">Rechazo</td>
</tr>
<tr>
<td style="text-align: left;">DENEGADA, DENEGADAS, DENEGADO,
DENEGADOS</td>
</tr>
<tr>
<td style="text-align: left;">NEGADA, NEGADAS, NEGADO, NEGADOS</td>
</tr>
<tr>
<td style="text-align: left;">CORREGIDA, CORREGIDAS, CORREGIDO,
CORREGIDOS</td>
<td rowspan="3">Corrección</td>
</tr>
<tr>
<td style="text-align: left;">ENMENDADA, ENMENDADAS, ENMENDADO,
ENMENDADOS</td>
</tr>
<tr>
<td style="text-align: left;">RECTIFICADA, RECTIFICADAS, RECTIFICADO,
RECTIFICADOS</td>
</tr>
</tbody>
</table>

Si los estados son los mencionados en el ejemplo anterior, se generan
las siguientes operaciones:

- ``` java
  aprobarSolicitud
  ```

- ``` java
  rechazarSolicitud
  ```

- ``` java
  corregirSolicitud
  ```

- ``` java
  instalarServicio
  ```

…y las siguientes transiciones:

- ``` java
  insert.addTransition(null, solicitudRegistrada);
  ```

- ``` java
  aprobarSolicitud.addTransition(solicitudRegistrada, solicitudAprobada);
  ```

- ``` java
  rechazarSolicitud.addTransition(solicitudRegistrada, solicitudRechazada);
  ```

- ``` java
  corregirSolicitud.addTransition(solicitudRechazada, solicitudCorregida);
  ```

- ``` java
  aprobarSolicitud.addTransition(solicitudCorregida, solicitudAprobada);
  ```

- ``` java
  rechazarSolicitud.addTransition(solicitudCorregida, solicitudRechazada);
  ```

- ``` java
  instalarServicio.addTransition(solicitudAprobada, servicioInstalado);
  ```

…y los siguientes disparadores:

- ``` java
  aprobarSolicitud.addTriggerOn(solicitudRegistrada);
  ```

- ``` java
  corregirSolicitud.addTriggerOn(solicitudRechazada);
  ```

- ``` java
  aprobarSolicitud.addTriggerOn(solicitudCorregida);
  ```

- ``` java
  instalarServicio.addTriggerOn(solicitudAprobada);
  ```

Como se puede observar, cuando un estado de **Aceptación** es seguido
por uno de **Rechazo**, se produce una bifurcación; y si el estado de
**Rechazo** es seguido por uno de **Corrección**, se produce un lazo
entre ellos del que se puede escapar al estado de **Aceptación**.

La siguiente figura muestra el correspondiente Diagrama de Estados.

> ![](./complementos/media/image4.png)

# Generación de diagramas UML

Para generar los diagramas UML de su aplicación, ejecute la clase
`MetaDataUml` del meta‑proyecto, la cual construye el proyecto Maestro
con la plataforma **meta‑data‑uml**.

La clase `MetaDataUml` se encuentra en el paquete
`root‑package.meta.util.extra`; el prefijo `root‑package` corresponde al
nombre del paquete raíz que se especificó al crear el meta-proyecto con
el arquetipo **meta‑jee2‑archetype**.

La clase `MetaDataUml` genera diagramas de actividad, clase, estado y
mapas mentales. Los diagramas de actividad se generan para las
operaciones de *insert*, *update* y de negocio de entidades; los
diagramas de clases se generan para módulos y entidades; los diagramas
de estado se generan para entidades que tengan definida una máquina de
estados; los mapas mentales se generan para el proyecto y para cada
módulo. Por cada diagrama se genera un archivo gráfico (.png) y uno de
texto (.txt) que contiene las instrucciones para la generación del
diagrama utilizando [PlantUML](https://plantuml.com/es/). Los archivos
se almacenan en el subdirectorio
`/source/development/resources/documents/uml` del proyecto generado.

El paquete `root‑package.meta.util.extra` también incluye clases que
permiten generar diagramas de un solo tipo; éstas son:

- `MetaDataUmlActivity`, para generar solo diagramas de actividad

- `MetaDataUmlClass`, para generar solo diagramas de clase.

- `MetaDataUmlMap`, para generar solo mapas mentales.

- `MetaDataUmlState`, para generar solo diagramas de estado (vea la
  sección [Generación diagramas de estado
  UML](#generación-diagramas-de-estado-uml) en el capítulo anterior).

A partir de la versión 6.0, el paquete `root‑package.meta.util.extra`
también incluye la clase `RunPlantUML`, la cual genera archivos de
imagen a partir de archivos de texto seleccionados.

### Texto con estilo

En los diagramas UML generados se incluyen los textos asociados a
diversos artefactos del modelo mediante los siguientes métodos:

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th><strong>Métodos sin parámetro Locale</strong></th>
<th><strong>Métodos con parámetro Locale</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a>setCalculableValueTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a>setLocalizedCalculableValueTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a>setCurrentValueTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a>setLocalizedCurrentValueTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb5"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true" tabindex="-1"></a>setDefaultValueTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb6"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true" tabindex="-1"></a>setLocalizedDefaultValueTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb7"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb7-1"><a href="#cb7-1" aria-hidden="true" tabindex="-1"></a>setDeleteFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb8"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb8-1"><a href="#cb8-1" aria-hidden="true" tabindex="-1"></a>setLocalizedDeleteFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb9"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb9-1"><a href="#cb9-1" aria-hidden="true" tabindex="-1"></a>setInitialValueTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb10"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb10-1"><a href="#cb10-1" aria-hidden="true" tabindex="-1"></a>setLocalizedInitialValueTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb11"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb11-1"><a href="#cb11-1" aria-hidden="true" tabindex="-1"></a>setInsertFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb12"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb12-1"><a href="#cb12-1" aria-hidden="true" tabindex="-1"></a>setLocalizedInsertFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb13"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb13-1"><a href="#cb13-1" aria-hidden="true" tabindex="-1"></a>setMasterDetailFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb14"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb14-1"><a href="#cb14-1" aria-hidden="true" tabindex="-1"></a>setLocalizedMasterDetailFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb15"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb15-1"><a href="#cb15-1" aria-hidden="true" tabindex="-1"></a>setMaximumValueTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb16"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb16-1"><a href="#cb16-1" aria-hidden="true" tabindex="-1"></a>setLocalizedMaximumValueTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb17"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb17-1"><a href="#cb17-1" aria-hidden="true" tabindex="-1"></a>setMinimumValueTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb18"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb18-1"><a href="#cb18-1" aria-hidden="true" tabindex="-1"></a>setLocalizedMinimumValueTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb19"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb19-1"><a href="#cb19-1" aria-hidden="true" tabindex="-1"></a>setModifyingFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb20"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb20-1"><a href="#cb20-1" aria-hidden="true" tabindex="-1"></a>setLocalizedModifyingFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb21"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb21-1"><a href="#cb21-1" aria-hidden="true" tabindex="-1"></a>setNullifyingFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb22"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb22-1"><a href="#cb22-1" aria-hidden="true" tabindex="-1"></a>setLocalizedNullifyingFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb23"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb23-1"><a href="#cb23-1" aria-hidden="true" tabindex="-1"></a>setRenderingFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb24"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb24-1"><a href="#cb24-1" aria-hidden="true" tabindex="-1"></a>setLocalizedRenderingFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb25"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb25-1"><a href="#cb25-1" aria-hidden="true" tabindex="-1"></a>setRequiringFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb26"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb26-1"><a href="#cb26-1" aria-hidden="true" tabindex="-1"></a>setLocalizedRequiringFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb27"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb27-1"><a href="#cb27-1" aria-hidden="true" tabindex="-1"></a>setSearchQueryFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb28"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb28-1"><a href="#cb28-1" aria-hidden="true" tabindex="-1"></a>setLocalizedSearchQueryFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb29"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb29-1"><a href="#cb29-1" aria-hidden="true" tabindex="-1"></a>setSelectFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb30"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb30-1"><a href="#cb30-1" aria-hidden="true" tabindex="-1"></a>setLocalizedSelectFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb31"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb31-1"><a href="#cb31-1" aria-hidden="true" tabindex="-1"></a>setUpdateFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb32"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb32-1"><a href="#cb32-1" aria-hidden="true" tabindex="-1"></a>setLocalizedUpdateFilterTag</span></code></pre></div></td>
</tr>
</tbody>
</table>

Agregando seudo etiquetas a los textos suministrados con estos métodos,
es posible obtener texto con estilo en los diagramas UML. Al generar los
diagramas, las seudo etiquetas se convierten en etiquetas Creole. Creole
es un lenguaje de marcado ligero, comúnmente utilizado en wikis.
PlantUML integra un motor Creole para tener una forma estandarizada de
emitir texto con estilo.

Los métodos públicos y estáticos de la clase
`adalid.commons.util.MarkupUtils` permiten agregar seudo etiquetas con
facilidad. La siguiente tabla muestra los métodos de esa clase que son
comúnmente utilizados para obtener texto con estilo en los diagramas
UML.

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 39%" />
<col style="width: 60%" />
</colgroup>
<thead>
<tr>
<th><strong>Método</strong></th>
<th><strong>Descripción</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a><span class="bu">String</span> <span class="fu">b</span><span class="op">(</span><span class="bu">String</span> string<span class="op">)</span></span></code></pre></div></td>
<td>Crea una seudo etiqueta que define texto en negritas.</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a><span class="bu">String</span> <span class="fu">h</span><span class="op">(</span><span class="bu">String</span> string<span class="op">)</span></span></code></pre></div></td>
<td>Crea una seudo etiqueta que define texto resaltado.</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a><span class="bu">String</span> <span class="fu">i</span><span class="op">(</span><span class="bu">String</span> string<span class="op">)</span></span></code></pre></div></td>
<td>Crea una seudo etiqueta que define texto en letra cursiva.</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a><span class="bu">String</span> <span class="fu">s</span><span class="op">(</span><span class="bu">String</span> string<span class="op">)</span></span></code></pre></div></td>
<td>Crea una seudo etiqueta que define texto tachado.</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb5"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true" tabindex="-1"></a><span class="bu">String</span> <span class="fu">u</span><span class="op">(</span><span class="bu">String</span> string<span class="op">)</span></span></code></pre></div></td>
<td>Crea una seudo etiqueta que define texto subrayado.</td>
</tr>
</tbody>
</table>

Además, la clase `adalid.core.` `AbstractArtifact`, que es la clase base
de todos los artefactos del modelo, incluye métodos protegidos con los
mismos nombres, que ejecutan los métodos de `MarkupUtils`; de manera que
ni siquiera es necesario importar `MarkupUtils` en meta‑entidades,
meta‑operaciones, meta‑módulos, meta‑proyectos, etc., para utilizar
tales métodos.

Por ejemplo:

``` java
        paginaMenu.setLocalizedRequiringFilterTag(ENGLISH,
            "if " + b("landing page") + " is \"Menu page\""
        );
        paginaMenu.setLocalizedRequiringFilterTag(SPANISH, 
            "sí " + b("página de inicio") + " es \"Página del menú\""
        );
```

Los métodos se pueden utilizar conjuntamente, sin importar el orden. Por
ejemplo, para obtener texto en negritas y letra cursiva se utilizaría
`b(i(texto))`. De hecho, en los diagramas UML, el texto resaltado se
implementa como texto subrayado y en negritas. Por lo que `h(texto)` es
equivalente a `u(b(texto))`.

# Generación de archivos de ayuda en-línea

Para generar los archivos de ayuda en-línea de su aplicación, ejecute la
clase `WebAppHelp` del meta‑ proyecto, la cual construye el proyecto
Maestro utilizando la plataforma **web-app-help**.

La clase `WebAppHelp` se encuentra en el paquete
`root‑package.meta.util.extra`; el prefijo `root‑package` corresponde al
nombre del paquete raíz que se especificó al crear el meta-proyecto con
el arquetipo **meta‑jee2‑archetype**.

La clase `WebAppHelp` genera un archivo xhtml por proyecto y uno para
cada entidad del proyecto; también genera archivos gráficos de diagramas
UML y mapas mentales que utilizan los archivos de ayuda del proyecto.
Los archivos se almacenan en el subdirectorio
`src/main/webapp/resources/help/base` del módulo Web de la aplicación
generada.

**NOTA**: hasta la versión 4.1, los archivos de ayuda generados se
almacenaban en el subdirectorio
`src/main/webapp/resources/help/custom-made`. A partir de la 4.2 se
generan en `base` en lugar de `custom-made`. Dado que la aplicación
primero busca los archivos en `custom-made` y luego en `base`, si fuese
necesario personalizar un archivo, se puede copiar a `custom-made`,
conservando la ruta relativa, y modificar la copia. Por ejemplo, para
personalizar el archivo `base/entity/Usuario.xhtml`, se debe crear el
archivo `custom-made/entity/Usuario.xhtml`.

**ADVERTENCIA**: en virtud de lo expuesto en la nota previa, si su
aplicación contiene archivos generados con versiones anteriores, en
`custom-made`, deberá eliminarlos para utilizar los archivos generados
en `base`.

Para que las páginas de la aplicación generada utilicen los archivos de
ayuda generados, es necesario incluir los elementos **helpFile**,
**helpFileAutoName** y **helpFileAutoType** en la anotación
**@MasterProject** del proyecto Maestro, de la siguiente manera:

``` java
helpFile = "alias.xhtml", helpFileAutoName = HelpFileAutoName.ENTITY, helpFileAutoType = "xhtml"
```

donde ***alias*** es el valor del elemento **alias** de la anotación
**@MasterProject**; por ejemplo:

``` java
@MasterProject(alias = "xyz2ap101", helpFile = "xyz2ap101.xhtml", helpFileAutoName = HelpFileAutoName.ENTITY, helpFileAutoType = "xhtml")
```

### Texto con estilo

En los archivos de ayuda generados se incluyen los textos asociados a
diversos artefactos del modelo mediante los siguientes métodos:

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th><strong>Métodos sin parámetro Locale</strong></th>
<th><strong>Métodos con parámetro Locale</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a>setCalculableValueTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a>setLocalizedCalculableValueTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a>setCurrentValueTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a>setLocalizedCurrentValueTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb5"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true" tabindex="-1"></a>setDefaultValueTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb6"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true" tabindex="-1"></a>setLocalizedDefaultValueTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb7"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb7-1"><a href="#cb7-1" aria-hidden="true" tabindex="-1"></a>setDeleteFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb8"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb8-1"><a href="#cb8-1" aria-hidden="true" tabindex="-1"></a>setLocalizedDeleteFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb9"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb9-1"><a href="#cb9-1" aria-hidden="true" tabindex="-1"></a>setInitialValueTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb10"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb10-1"><a href="#cb10-1" aria-hidden="true" tabindex="-1"></a>setLocalizedInitialValueTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb11"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb11-1"><a href="#cb11-1" aria-hidden="true" tabindex="-1"></a>setInsertFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb12"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb12-1"><a href="#cb12-1" aria-hidden="true" tabindex="-1"></a>setLocalizedInsertFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb13"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb13-1"><a href="#cb13-1" aria-hidden="true" tabindex="-1"></a>setMasterDetailFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb14"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb14-1"><a href="#cb14-1" aria-hidden="true" tabindex="-1"></a>setLocalizedMasterDetailFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb15"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb15-1"><a href="#cb15-1" aria-hidden="true" tabindex="-1"></a>setMaximumValueTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb16"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb16-1"><a href="#cb16-1" aria-hidden="true" tabindex="-1"></a>setLocalizedMaximumValueTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb17"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb17-1"><a href="#cb17-1" aria-hidden="true" tabindex="-1"></a>setMinimumValueTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb18"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb18-1"><a href="#cb18-1" aria-hidden="true" tabindex="-1"></a>setLocalizedMinimumValueTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb19"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb19-1"><a href="#cb19-1" aria-hidden="true" tabindex="-1"></a>setModifyingFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb20"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb20-1"><a href="#cb20-1" aria-hidden="true" tabindex="-1"></a>setLocalizedModifyingFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb21"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb21-1"><a href="#cb21-1" aria-hidden="true" tabindex="-1"></a>setNullifyingFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb22"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb22-1"><a href="#cb22-1" aria-hidden="true" tabindex="-1"></a>setLocalizedNullifyingFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb23"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb23-1"><a href="#cb23-1" aria-hidden="true" tabindex="-1"></a>setRenderingFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb24"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb24-1"><a href="#cb24-1" aria-hidden="true" tabindex="-1"></a>setLocalizedRenderingFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb25"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb25-1"><a href="#cb25-1" aria-hidden="true" tabindex="-1"></a>setRequiringFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb26"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb26-1"><a href="#cb26-1" aria-hidden="true" tabindex="-1"></a>setLocalizedRequiringFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb27"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb27-1"><a href="#cb27-1" aria-hidden="true" tabindex="-1"></a>setSearchQueryFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb28"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb28-1"><a href="#cb28-1" aria-hidden="true" tabindex="-1"></a>setLocalizedSearchQueryFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb29"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb29-1"><a href="#cb29-1" aria-hidden="true" tabindex="-1"></a>setSelectFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb30"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb30-1"><a href="#cb30-1" aria-hidden="true" tabindex="-1"></a>setLocalizedSelectFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb31"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb31-1"><a href="#cb31-1" aria-hidden="true" tabindex="-1"></a>setUpdateFilterTag</span></code></pre></div></td>
<td><div class="sourceCode" id="cb32"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb32-1"><a href="#cb32-1" aria-hidden="true" tabindex="-1"></a>setLocalizedUpdateFilterTag</span></code></pre></div></td>
</tr>
<tr>
<td><div class="sourceCode" id="cb33"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb33-1"><a href="#cb33-1" aria-hidden="true" tabindex="-1"></a>setDefaultDescription</span></code></pre></div></td>
<td><div class="sourceCode" id="cb34"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb34-1"><a href="#cb34-1" aria-hidden="true" tabindex="-1"></a>setLocalizedDescription</span></code></pre></div></td>
</tr>
</tbody>
</table>

Agregando seudo etiquetas a los textos suministrados con estos métodos,
es posible obtener texto con estilo en los archivos de ayuda. Al generar
los archivos, las seudo etiquetas se convierten en etiquetas HTML.

Los métodos públicos y estáticos de la clase
`adalid.commons.util.MarkupUtils` permiten agregar seudo etiquetas con
facilidad. La siguiente tabla muestra los métodos de esa clase que son
comúnmente utilizados para obtener texto con estilo en los archivos de
ayuda.

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 39%" />
<col style="width: 60%" />
</colgroup>
<thead>
<tr>
<th><strong>Método</strong></th>
<th><strong>Descripción</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><div class="sourceCode" id="cb1"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a><span class="bu">String</span> <span class="fu">b</span><span class="op">(</span><span class="bu">String</span> string<span class="op">)</span></span></code></pre></div></td>
<td>Crea una seudo etiqueta que define texto en negritas.</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb2"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true" tabindex="-1"></a><span class="bu">String</span> <span class="fu">h</span><span class="op">(</span><span class="bu">String</span> string<span class="op">)</span></span></code></pre></div></td>
<td>Crea una seudo etiqueta que define texto resaltado.</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb3"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true" tabindex="-1"></a><span class="bu">String</span> <span class="fu">i</span><span class="op">(</span><span class="bu">String</span> string<span class="op">)</span></span></code></pre></div></td>
<td>Crea una seudo etiqueta que define texto en letra cursiva.</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb4"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true" tabindex="-1"></a><span class="bu">String</span> <span class="fu">s</span><span class="op">(</span><span class="bu">String</span> string<span class="op">)</span></span></code></pre></div></td>
<td>Crea una seudo etiqueta que define texto tachado.</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb5"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true" tabindex="-1"></a><span class="bu">String</span> <span class="fu">u</span><span class="op">(</span><span class="bu">String</span> string<span class="op">)</span></span></code></pre></div></td>
<td>Crea una seudo etiqueta que define texto subrayado.</td>
</tr>
<tr>
<td><div class="sourceCode" id="cb6"><pre
class="sourceCode java"><code class="sourceCode java"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true" tabindex="-1"></a><span class="bu">String</span> <span class="fu">ul</span><span class="op">(</span><span class="bu">String</span><span class="kw">...</span> strings<span class="op">)</span></span></code></pre></div></td>
<td>Crea una seudo etiqueta que define una lista con viñetas.</td>
</tr>
</tbody>
</table>

La clase `MarkupUtils` también incluye las constantes `BR` y `HT`, para
agregar saltos de línea y tabulaciones horizontales, respectivamente. Se
recomienda utilizar listas con viñetas, saltos de línea y tabulaciones
<u>solamente</u> en descripciones de entidades, operaciones, módulos y
proyectos; es decir, solo en los métodos `setDefaultDescription` y/o
`setLocalizedDescription` de meta‑entidades, meta‑operaciones,
meta‑módulos y meta‑proyectos.

Además, la clase `adalid.core.` `AbstractArtifact`, que es la clase base
de todos los artefactos del modelo, incluye métodos protegidos con los
mismos nombres, que ejecutan los métodos de `MarkupUtils`, y también las
constantes `BR` y `HT`; de manera que ni siquiera es necesario importar
`MarkupUtils` en meta‑entidades, meta‑operaciones, meta‑módulos,
meta‑proyectos, etc., para utilizar tales métodos y constantes.

Por ejemplo:

``` java
setLocalizedDescription(SPANISH, ""
    + "El módulo de Auditoría mantiene un registro de la ejecución de todas "
    + "las funciones, procesos e informes de la aplicación y de todos "
    + "los archivos cargados al servidor. "
    + BR + BR
    + "El módulo de Auditoría incluye consolas de procesamiento y páginas "
    + "de consulta para las siguientes clases de entidades: "
    + ul(
        "Archivos Adjuntos",
        "Rastros de Funciones",
        "Rastros de Parámetros de Funciones",
        "Rastros de Informes",
        "Rastros de Procesos"
    )
    + "El acceso a los rastros de auditoría es personalizado y, a la vez, "
    + "segmentado por ejecutante.");
```

Los métodos se pueden utilizar conjuntamente, sin importar el orden. Por
ejemplo, para obtener texto en negritas y letra cursiva se utilizaría
`b(i(texto))`.

### Hipervínculos

También es posible obtener hipervínculos en el texto de los archivos de
ayuda. Para ello se utiliza el método `a(String href, String text)`. Ese
método crea una seudo etiqueta que define un hipervínculo a la URL
especificada en el parámetro `href`, con el texto especificado en el
parámetro `text`. Al generar los archivos, las seudo etiquetas se
convierten en etiquetas HTML.

Por ejemplo:

``` java
a("http://es.wikipedia.org/", "Wikipedia, la enciclopedia libre")
```

Se recomienda utilizar hipervínculos <u>solamente</u> en descripciones
de entidades, operaciones, módulos y proyectos; es decir, solo en los
métodos `setDefaultDescription` y/o `setLocalizedDescription` de
meta‑entidades, meta‑operaciones, meta‑módulos y meta‑proyectos.
