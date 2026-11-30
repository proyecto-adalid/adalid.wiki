Proyecto Adalid, Plataforma jee2, versión 7.0\
Guía de Operación
==============================================

# Tabla de Contenido

[Interfaz de Usuario](#interfaz-de-usuario)

[Componentes comunes](#componentes-comunes)

[Páginas especiales](#páginas-especiales)

[Páginas para gestión de entidades](#páginas-para-gestión-de-entidades)

[Servicios básicos de la plataforma
jee2](#servicios-básicos-de-la-plataforma-jee2)

[Inicio de Sesión](#inicio-de-sesión)

[Menú de Inicio](#menú-de-inicio)

[Mapa del Sitio](#mapa-del-sitio)

[Favoritos](#favoritos)

[Menú de Acciones](#menú-de-acciones)

[Historial de Registros Recientes](#historial-de-registros-recientes)

[Ejecuciones de Rutinas](#ejecuciones-de-rutinas)

[Gestión de Tareas](#gestión-de-tareas)

[Personalización](#personalización)

[Final de Sesión](#final-de-sesión)

[Servicios complementarios de la plataforma
jee2](#servicios-complementarios-de-la-plataforma-jee2)

[Gestión de Vistas](#gestión-de-vistas)

[Gestión de Filtros de Búsqueda](#gestión-de-filtros-de-búsqueda)

[Módulos genéricos de la plataforma
jee2](#módulos-genéricos-de-la-plataforma-jee2)

[Control de Acceso](#control-de-acceso)

[Auditoría](#auditoría)

[Módulos opcionales de la plataforma
jee2](#módulos-opcionales-de-la-plataforma-jee2)

[Importación de Archivos](#importación-de-archivos)

[Configuración Avanzada](#configuración-avanzada)

# Interfaz de Usuario

Las aplicaciones generadas con la plataforma **jee2** tienen una
[interfaz de usuario](#interfaz-de-usuario-1) web. Por lo tanto, para
interactuar con la aplicación, solo necesita tener instalado un
navegador web en su computador.

A partir de la versión 5.2, **jee2** puede generar una interfaz de
usuario *responsiva*, lo que en este contexto significa que es capaz de
adaptarse al tamaño de la pantalla, la plataforma y la orientación del
dispositivo en cada momento.

Las páginas web de las aplicaciones generadas con la plataforma **jee2**
se dividen en paquetes, según la función de la página. Estos paquetes
son:

- **Paquete Básico**. Contiene páginas de servicios básicos de la
  plataforma **jee2** tales como: [Inicio de Sesión](#inicio-de-sesión),
  [Menú de Inicio](#menú-de-inicio), [Favoritos](#favoritos),
  [Personalización](#personalización) y [Final de
  Sesión](#final-de-sesión).

- **Consulta de Tareas.** Contiene las páginas de consulta de las
  entidades del servicio [Gestión de Tareas](#gestión-de-tareas).

- **Consulta de Vistas**. Contiene las páginas de consulta de las
  entidades del servicio [Gestión de Vistas](#gestión-de-vistas).

- **Consulta de Filtros**. Contiene las páginas de consulta de las
  entidades del servicio [Gestión de Filtros de
  Búsqueda](#gestión-de-filtros-de-búsqueda).

- **Consulta de Recursos de Control de Acceso.** Contiene las páginas de
  consulta de las entidades del módulo [Control de
  Acceso](#control-de-acceso).

- **Consulta de Pistas de Auditoria.** Contiene las páginas de consulta
  de las entidades del módulo [Auditoria](#auditoría).

- **Consulta de Recursos Básicos**. Contiene las páginas de consulta de
  las entidades de los demás servicios y módulos genéricos de la
  plataforma **jee2**.

- **Consulta de Recursos**. Contiene las páginas de consulta de las
  entidades de los módulos específicos de la aplicación.

- **Procesamiento de Vistas**. Contiene las consolas de procesamiento
  (páginas para la ejecución de procesos de negocio y otros procesos) de
  las entidades del servicio [Gestión de Vistas](#gestión-de-vistas).

- **Procesamiento de Filtros**. Contiene las consolas de procesamiento
  (páginas para la ejecución de procesos de negocio y otros procesos) de
  las entidades del servicio [Gestión de Filtros de
  Búsqueda](#gestión-de-filtros-de-búsqueda).

- **Procesamiento de Recursos de Control de Acceso**. Contiene las
  consolas de procesamiento (páginas para la ejecución de procesos de
  negocio y otros procesos) de las entidades del módulo [Control de
  Acceso](#control-de-acceso).

- **Procesamiento de Pistas de Auditoria**. Contiene las consolas de
  procesamiento (páginas para la ejecución de procesos de negocio y
  otros procesos) de las entidades del módulo [Auditoria](#auditoría).

- **Procesamiento de Recursos Básicos**. Contiene las páginas de
  procesamiento (páginas para la ejecución de procesos de negocio y
  otros procesos) de las entidades de los demás servicios y módulos
  genéricos de la plataforma **jee2**.

- **Procesamiento de Recursos**. Contiene las consolas de procesamiento
  (páginas para la ejecución de procesos de negocio y otros procesos) de
  las entidades de los módulos específicos de la aplicación.

- **Registro de Vistas**. Contiene las páginas de registro de las
  entidades del servicio [Gestión de Vistas](#gestión-de-vistas).

- **Registro de Filtros**. Contiene las páginas de registro de las
  entidades del servicio [Gestión de Filtros de
  Búsqueda](#gestión-de-filtros-de-búsqueda).

- **Registro de Recursos de Control de Acceso**. Contiene las páginas de
  registro de las entidades del módulo [Control de
  Acceso](#control-de-acceso).

- **Registro de Recursos Básicos**. Contiene las páginas de registro de
  las entidades de los demás servicios y módulos genéricos de la
  plataforma **jee2**.

- **Registro de Recursos**. Contiene las páginas de registro de las
  entidades de los módulos específicos de la aplicación.

Las aplicaciones generadas con la plataforma **jee2** tienen los
siguientes tipos de páginas web:

- [Páginas especiales](#páginas-especiales)

- [Páginas para gestión de
  entidades](#páginas-para-gestión-de-entidades)

Cada página generada utiliza archivos de recursos (*resource bundles*)
para implementar una interfaz de usuario multilingüe. Las páginas se
presentan a cada usuario en el idioma de su elección, siempre que el
archivo correspondiente esté disponible. Actualmente **jee2** se
distribuye con archivos en español e inglés. Utilice las funciones del
navegador web para seleccionar el idioma de su preferencia.

Por regla general, al apuntar con el ratón cualquier componente visual
de una página, se despliega un texto de ayuda sobre el componente.

## Componentes comunes

Las páginas tienen componentes comunes. Estos son:

- [Encabezado de Página](#encabezado-de-página)

- [Migas de Pan](#migas-de-pan) (*Breadcrumbs*)

- [Barra de Botones de Acción](#barra-de-botones-de-acción) (*Toolbar*)

- [Mensaje Principal](#mensaje-principal)

- [Cuadro de Mensajes](#cuadro-de-mensajes)

- [Pie de Página](#pie-de-página)

- [Botones Agregar, Buscar, Ver Detalle y Dar un
  vistazo](#botones-agregar-buscar-ver-detalle-y-dar-un-vistazo)

### Encabezado de Página

El **Encabezado de Página** se encuentra en el extremo superior de la
página, por encima de todos los demás componentes. En su extremo
izquierdo aparece el nombre de la página actual; en su extremo derecho,
un botón para abrir a la página [Personalización](#personalización); la
imagen del botón puede ser sustituida por una imagen seleccionada por el
usuario (usualmente su retrato) mediante las funciones de la página
[Personalización](#personalización).

Si la interfaz es *responsiva*, este componente aparece y desaparece
automáticamente, según las dimensiones de la ventana del navegador.

La siguiente imagen muestra el **Encabezado de Página** de la página
<u>Consulta de Clientes</u>.

![](./operacion/media/image1.png)

### Migas de Pan

Las **Migas de Pan** se encuentran en la región superior de la página,
por debajo del **Encabezado de Página**.

Si la interfaz es *responsiva*, este componente aparece y desaparece
automáticamente, según las dimensiones de la ventana del navegador.

La siguiente imagen muestra el componente **Migas de Pan** después de
navegar desde la página <u>Consulta de Clientes</u> hasta la página
<u>Consulta de Renglones de Pedido</u>.

![](./operacion/media/image2.png)

Las **Migas de Pan** son hipervínculos separados por un signo de
intercalación, que permiten regresar rápidamente a una página
previamente abierta. El primero de los hipervínculos abre la página de
inicio de la aplicación, que por lo general es el [Menú de
Inicio](#menú-de-inicio). El último hipervínculo corresponde a la página
actual (<u>Renglones</u> en el ejemplo anterior) y, por lo tanto,
siempre estará inhabilitado. Si la interfaz es *responsiva*, cuando
desaparecen las **Migas de Pan**, en su lugar aparece el botón **Migas**
de la [Barra de Botones de Acción](#barra-de-botones-de-acción). De esta
manera, siempre hay una manera de regresar a las páginas abiertas.

### Barra de Botones de Acción

La **Barra de Botones de Acción** se encuentra en la región superior de
la página, por debajo de las **Migas de Pan**. Los botones que aparecen
en la barra varían dependiendo del tipo de la página actual; aquellos
botones que no puedan ser utilizados en un momento dado estarán
inhabilitados; o, si la interfaz es *responsiva*, estarán inhabilitados
u ocultos, según las dimensiones de la pantalla del dispositivo.

La siguiente tabla muestra cada uno de los botones que pueden aparecer
en la barra.

| **Botón** | **Nombre** | **Función** |
|:--:|:---|----|
| ![](./operacion/media/image3.png) | **Migas** | Mostrar la lista de páginas abiertas anteriormente. Dado que la interfaz es *responsiva*, las [Migas de Pan](#migas-de-pan) aparecen y desaparecen automáticamente según las dimensiones de la ventana del navegador. Cuando las migas desaparecen, en su lugar aparece este botón. De esta manera, siempre hay una manera de regresar a las páginas abiertas. |
| ![](./operacion/media/image4.png) | **Inicio** | Abrir el menú escalonado de la aplicación. Al igual que el [Menú de Inicio](#menú-de-inicio), el menú escalonado contiene un nodo para cada módulo, paquete y página autorizada al usuario. |
| ![](./operacion/media/image5.png) | **Favoritos** | Abrir la página [Favoritos](#favoritos). En esa página se despliega la lista de hipervínculos de *lugares favoritos* del usuario; esto es, las páginas de la aplicación que el usuario ha agregado a su lista de páginas favoritas. |
| ![](./operacion/media/image6.png) | **Agregar Favorito** | Agregar la página actual a la lista de páginas favoritas. |
| ![](./operacion/media/image7.png) | **Acciones** | Abrir el diálogo [Menú de Acciones](#favoritos). Ese diálogo permite abrir una página de la aplicación especificando la acción que se desea ejecutar. |
| ![](./operacion/media/image8.png) | **Historial** | Abrir el diálogo [Historial de Registros Recientes](#favoritos). Ese diálogo permite abrir una página de la aplicación para ver el detalle de un registro recientemente consultado, agregado o editado. |
| ![](./operacion/media/image9.png) | **Rutinas** | Abrir la página [Consulta de Ejecuciones de Rutinas](#consulta-de-tareas), para consultar y ejecutar rutinas de usuario autorizadas. |
| ![](./operacion/media/image10.png) | **Tareas** | Abrir la página [Consulta de Tareas](#consulta-de-tareas), para consultar y ejecutar operaciones sobre las notificaciones de tareas. |
| ![](./operacion/media/image11.png) | **Funciones** | Abrir la página [Bitácora de Funciones](#bitácora-de-funciones), para consultar los rastros de auditoría de la ejecución de operaciones de registro y procesos de negocio. |
| ![](./operacion/media/image12.png) | **Informes** | Abrir la página [Bitácora de Informes](#bitácora-de-informes), para consultar los rastros de auditoría de la generación de informes y archivos. |
| ![](./operacion/media/image13.png) | **Procesos** | Abrir la página [Bitácora de Procesos](#bitácora-de-procesos), para consultar los rastros de auditoría de los procesos de negocio. |
| ![](./operacion/media/image14.png) | **Abrir** | Mostrar la lista de páginas relacionadas. En la lista se puede seleccionar una página para abrirla. Solo aparece en [páginas de Consulta y Registro](#páginas-de-consulta-y-registro). |
| ![](./operacion/media/image15.png) | **Ejecutar** | Mostrar la lista de funciones de negocio de la página. En la lista se puede seleccionar una función para ejecutarla sobre el(los) registro(s) seleccionado(s). Solo aparece en [páginas de Consulta y Registro](#páginas-de-consulta-y-registro). La lista incluye solo funciones de instancia de la entidad. Las funciones de instancia son aquellas que operan sobre un solo registro y, por lo general, tienen como primer parámetro obligatorio la referencia al registro con el que operan. El contenido de la lista depende de la presentación de la página. En [páginas de presentación Tabular](#páginas-de-presentación-tabular) incluye solo funciones cuyo único parámetro obligatorio y sin valor predeterminado sea la referencia al registro, de manera que pueda ser ejecutada con cada una de los registros (filas de la tabla) seleccionados, utilizando valores predeterminados para los demás parámetros de la función (si los tiene). En [páginas de presentación Forma](#páginas-de-presentación-forma), la lista incluye todas las funciones de instancia de la entidad; aquellas cuyo único parámetro obligatorio y sin valor predeterminado sea la referencia al registro, se ejecutan utilizando valores predeterminados para los demás parámetros de la función (si los tiene); para ejecutar las demás funciones se abre la [Consola de Procesamiento](#consolas-de-procesamiento). Note que, en la lista, la etiqueta de esas funciones termina con puntos suspensivos; además, su texto de ayuda (que aparece al apuntar con el ratón), indica que se abrirá la Consola para ejecutar la función. |
| ![](./operacion/media/image16.png) | **Procesar** | Ejecutar el proceso seleccionado. Solo aparece en [Consolas de Procesamiento](#consolas-de-procesamiento). |
| ![](./operacion/media/image17.png) | **Filtrar** | Mostrar el diálogo para especificar los [criterios de búsqueda](#diálogo-de-criterios-de-búsqueda) de la consulta. Solo aparece en [páginas de presentación Tabular](#páginas-de-presentación-tabular). |
| ![](./operacion/media/image18.png) | **Guardar** | Mostrar el diálogo para [guardar el resultado de la consulta](#diálogo-para-guardar-el-resultado-de-la-consulta). Solo aparece en [páginas de presentación Tabular](#páginas-de-presentación-tabular). |
| ![](./operacion/media/image19.png) | **Refrescar** | Volver a consultar, utilizando los criterios de búsqueda de la última consulta. Solo aparece en [páginas de Consulta y Registro](#páginas-de-consulta-y-registro). |
| ![](./operacion/media/image20.png) | **Primera** | Mostrar el primer registro del resultado de la consulta. Solo aparece en [páginas de presentación Forma](#páginas-de-presentación-forma). |
| ![](./operacion/media/image21.png) | **Anterior** | Mostrar el registro anterior. Solo aparece en [páginas de presentación Forma](#páginas-de-presentación-forma). |
| ![](./operacion/media/image22.png) | **Siguiente** | Mostrar el registro siguiente. Solo aparece en [páginas de presentación Forma](#páginas-de-presentación-forma). |
| ![](./operacion/media/image23.png) | **Última** | Mostrar el último registro del resultado de la consulta. Solo aparece en [páginas de presentación Forma](#páginas-de-presentación-forma). |
| ![](./operacion/media/image24.png) | **Agregar** | Agregar un nuevo registro. Solo aparece en [páginas de Registro](#páginas-de-consulta-y-registro). |
| ![](./operacion/media/image25.png) | **Agregar extensión** | Agregar un nuevo registro. Solo aparece en [páginas de Registro](#páginas-de-consulta-y-registro) de entidades que son extendidas al menos por otra entidad. |
| ![](./operacion/media/image26.png) | **Agregar selección** | Abrir la página que permite seleccionar uno o más registros para agregar. Solo aparece en [páginas de Registro](#páginas-de-consulta-y-registro) que tengan habilitada la función de *Adición Rápida*. |
| ![](./operacion/media/image27.png) | **Agregar con operación** | Abrir la página que permite agregar un nuevo registro utilizando una operación de negocio. Solo aparece en [páginas de Registro](#páginas-de-consulta-y-registro) de entidades que tengan al menos una operación de negocio para agregar registros. |
| ![](./operacion/media/image28.png) | **Editar** | Editar el(los) registro(s) seleccionado(s). Solo aparece en [páginas de Registro](#páginas-de-consulta-y-registro). |
| ![](./operacion/media/image29.png) | **Eliminar** | Eliminar el(los) registro(s) seleccionado(s). Solo aparece en [páginas de Registro](#páginas-de-consulta-y-registro). |
| ![](./operacion/media/image30.png) | **Descartar** | Descartar los cambios realizados a los registros agregados o editados. Solo aparece en [páginas de Registro](#páginas-de-consulta-y-registro). |
| ![](./operacion/media/image31.png) | **Aplicar** | Validar los cambios realizados a los campos de la página. |
| ![](./operacion/media/image32.png) | **Aplicar y Retornar** | Validar los cambios realizados a los campos de la página y retornar a la página que contiene la colección. Solo aparece en [páginas de Registro](#páginas-de-consulta-y-registro) de colecciones. |
| ![](./operacion/media/image33.png) | **Confirmar** | Confirmar (guardar en la base de datos) los cambios realizados a los registros agregados o editados. Solo aparece en [páginas de Registro](#páginas-de-consulta-y-registro). |
| ![](./operacion/media/image34.png) | **Principio** | Ir al principio de la página. |
| ![](./operacion/media/image35.png) | **Final** | Ir al final de la página. |
| ![](./operacion/media/image36.png) | **Retornar** | Retornar el(los) registro(s) seleccionado(s). Solo aparece en diálogos de búsqueda. |
| ![](./operacion/media/image37.png) | **Cerrar** | Cerrar el diálogo sin retornar ningún registro. Solo aparece en diálogos. |
| ![](./operacion/media/image38.png) | **Ayuda** | Mostrar la ayuda para la página actual. |
| ![](./operacion/media/image39.png) | **Tutorial** | Mostrar el tutorial para la página actual. |
| ![](./operacion/media/image40.png) | **Documentación** | Abrir la página de documentación de la aplicación. |
| ![](./operacion/media/image41.png) | **Ayuda de la Barra** | Mostrar la ayuda para la barra de botones de acción. |
| ![](./operacion/media/image42.png) | **Finalizar** | Finalizar la sesión de trabajo. |
| ![](./operacion/media/image43.png) | **Ver más botones** | Mostrar el menú de botones ocultos. Dado que la interfaz es *responsiva*, los botones **Favoritos**, **Agregar Favorito**, **Acciones**, **Historial**, **Rutinas**, **Tareas**, **Funciones**, **Informes**, **Procesos**, **Ayuda** y **Finalizar** aparecen y desaparecen automáticamente según las dimensiones de la ventana del navegador. Este botón permite ejecutar esas acciones. |

El botón **Tareas** puede aparecer decorado con el número de tareas
actualmente asignadas al usuario; y los botones **Informes** y
**Procesos** pueden aparecer decorados con el número de informes y
procesos no leídos ni descargados que tiene el usuario.

La siguiente imagen muestra los botones decorados, indicando que el
usuario tiene tres tareas asignadas y dos informes no leídos ni
descargados.

![](./operacion/media/image44.png)

### Mensaje Principal

El **Mensaje Principal** se encuentra en la región superior de la
página, por debajo de la **Barra de Botones de Acción**.

Por regla general, solo cuando el [Cuadro de
Mensajes](#cuadro-de-mensajes) no se encuentra totalmente visible, el
**Mensaje Principal** muestra el mensaje de mayor importancia o el que
mejor resume los mensajes emitidos por la aplicación en un momento dado;
el resto de los mensajes se muestran en el componente **Cuadro de
Mensajes** descrito posteriormente. Al tocar o clicar el **Mensaje
Principal**, el contenido de la página se desplaza verticalmente hasta
el final, de manera que el **Cuadro de Mensajes** quede totalmente
visible.

La siguiente imagen muestra un ejemplo del componente **Mensaje
Principal**.

![](./operacion/media/image45.png)

La siguiente tabla muestra la imagen del icono del Mensaje Principal.

|             **Imagen**             | **Descripción**     |
|:----------------------------------:|:--------------------|
| ![](./operacion/media/image46.png) | Mensaje informativo |
| ![](./operacion/media/image47.png) | Advertencia         |
| ![](./operacion/media/image48.png) | Error               |
| ![](./operacion/media/image49.png) | Error severo        |

En algunos casos, cuando todos los mensajes emitidos por la aplicación
sean informativos, el **Mensaje Principal** podría mostrar uno o varios
hipervínculos que permiten abrir páginas para visualizar el resultado de
la última operación realizada. Por ejemplo, después de generar un
archivo o informe, muestra un hipervínculo para visualizar el objeto
generado; en esos casos, al tocar o clicar el **Mensaje Principal**, se
abre el visor de archivos o informes, según corresponda.

La siguiente imagen muestra un ejemplo del componente **Mensaje
Principal** después de generar un informe.

![](./operacion/media/image50.png)

### Cuadro de Mensajes

El **Cuadro de Mensajes** se encuentra en la región inferior de la
página, por debajo del componente de datos.

La siguiente imagen muestra un ejemplo del componente **Cuadro de
Mensajes**.

![](./operacion/media/image51.png)

El **Cuadro de Mensajes** muestra todos los mensajes emitidos por la
aplicación en un momento dado. Al tocar o clicar el **Cuadro de
Mensajes** el contenido de la página se desplaza verticalmente hasta el
inicio.

### Pie de Página

El **Pie de Página** se encuentra en el extremo inferior de la página,
por debajo de todos los demás componentes.

Si la interfaz es *responsiva*, este componente aparece y desaparece
automáticamente, según las dimensiones de la ventana del navegador.

La siguiente imagen muestra un ejemplo del componente **Pie de Página**.

![](./operacion/media/image52.png)

El **Pie de Página** muestra la fecha y hora de la última petición
enviada al sistema, el ambiente (Desarrollo, Pruebas, Aceptación o
Producción) y el nombre del usuario.

### Botones Agregar, Buscar, Ver Detalle y Dar un vistazo

En las páginas de consulta y/o registro, las referencias de la entidad
de la página a otras entidades pueden ser implementadas mediante una
lista desplegable, o por un cuadro de texto para escribir el código de
la entidad referenciada y uno o más botones de acción.

La siguiente tabla muestra la imagen de los botones de referencias.

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 13%" />
<col style="width: 14%" />
<col style="width: 72%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Imagen</strong></th>
<th style="text-align: left;"><strong>Nombre</strong></th>
<th><strong>Función</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;"><img
src="./operacion/media/image53.png" /><br />
<br />
<img src="./operacion/media/image54.png" /></td>
<td style="text-align: left;"><strong>Agregar</strong></td>
<td>Comenzar un diálogo de inserción, abriendo la página de registro
detallado de la entidad referenciada. Puede devolver el código de la
instancia agregada a la página que hace la referencia tocando o clicando
el botón <strong>Retornar</strong> de la <a
href="#barra-de-botones-de-acción">Barra de Botones de Acción</a>. El
botón <strong>Agregar</strong> solo está disponible al agregar o
editar.</td>
</tr>
<tr>
<td style="text-align: center;"><img
src="./operacion/media/image55.png" /></td>
<td style="text-align: left;"><strong>Buscar</strong></td>
<td>Comenzar un diálogo de búsqueda, abriendo la página de consulta o
registro de la entidad referenciada. Puede devolver el código de la
instancia seleccionada a la página que hace la referencia tocando o
clicando el botón <strong>Retornar</strong> de la <a
href="#casilla-de-selección-barra-de-botones-de-acción-iconos-de-información-y-número-de-la-fila">Barra
de Botones de Acción de la Fila</a> en <a
href="#páginas-de-presentación-tabular">páginas de presentación
Tabular</a>, o en el botón <strong>Retornar</strong> de la <a
href="#barra-de-botones-de-acción">Barra de Botones de Acción</a> en <a
href="#páginas-de-presentación-forma">páginas de presentación Forma</a>.
El botón <strong>Buscar</strong> solo está disponible al agregar o
editar.</td>
</tr>
<tr>
<td style="text-align: center;"><img
src="./operacion/media/image56.png" /></td>
<td style="text-align: left;"><strong>Ver detalle</strong></td>
<td>Abrir la página de consulta detallada de la entidad
referenciada.</td>
</tr>
<tr>
<td style="text-align: center;"><img
src="./operacion/media/image57.png" /></td>
<td style="text-align: left;"><strong>Dar un vistazo</strong></td>
<td>Mostrar el cuadro de consulta rápida de la entidad
referenciada.</td>
</tr>
</tbody>
</table>

## Páginas especiales

Las aplicaciones generadas con la plataforma **jee2** contienen un
conjunto de páginas especiales que prestan algunos de los servicios
básicos y complementarios de la plataforma. Estas páginas son:

- [Inicio de Sesión](#inicio-de-sesión)

- [Menú de Inicio](#menú-de-inicio)

- [Favoritos](#favoritos)

- [Personalización](#personalización)

- [Final de Sesión](#final-de-sesión)

## Páginas para gestión de entidades

Las aplicaciones generadas con la plataforma **jee2** tienen los
siguientes tipos de páginas web para la gestión de las entidades de la
aplicación:

- [Páginas de Consulta y Registro](#páginas-de-consulta-y-registro)

- [Consolas de Procesamiento](#consolas-de-procesamiento)

### Páginas de Consulta y Registro

Para cada clase de [entidad](#entidad) de la aplicación se generan
varios tipos de páginas de consulta y registro. Éstos pueden ser
cualquier combinación de las modalidades, formatos y presentaciones
disponibles.

Las páginas de consulta son páginas que trabajan en modalidad **Solo
Lectura**; las páginas de registro, en modalidad **Lectura y
Escritura**. Estas últimas, además de consultar, también permiten
agregar, editar y eliminar.

Hay dos formatos disponibles, tanto para páginas de consulta como de
registro. Los formatos disponibles son:

- **Independiente**: páginas que muestran información de todos los
  registros de la clase de entidad.

- **Maestro/Detalle**: páginas que muestran información solo de los
  registros (detalles) relacionados con otro registro (maestro)
  previamente seleccionado. En la aplicación de ejemplo showcase102, las
  páginas <u>Pedidos por Cliente</u> y <u>Renglones por Pedido</u> son
  páginas Maestro/Detalle. La primera muestra los pedidos de un cliente
  (el cliente es el maestro y los pedidos, el detalle). La segunda
  muestra los renglones de un pedido (el pedido es el maestro y los
  renglones, el detalle).

Hay tres presentaciones disponibles, tanto para páginas de consulta como
de registro. Las presentaciones disponibles son:

- [Tabular](#páginas-de-presentación-tabular): páginas que muestran la
  información de varios registros a la vez, mediante una tabla. Pueden
  ser páginas de formato Independiente o Maestro/Detalle.

- [Árbol](#páginas-de-presentación-árbol): páginas que muestran la
  información de todos los registros de la clase de entidad, de manera
  jerárquica. Son páginas de formato Independiente.

- [Forma](#páginas-de-presentación-forma): páginas que muestran la
  información de una sola entidad a la vez, mediante un [formulario
  columnar](#formulario-columnar). Pueden ser páginas de formato
  Independiente o Maestro/Detalle, con o sin pestañas, con o sin
  asistente.

#### Páginas de presentación Tabular

Las páginas de consulta y/o registro tabular de la entidad, conocidas
como **Tablas de Consulta** y/o **Tablas de Registro**, respectivamente,
permiten visualizar varios registros a la vez, presentados mediante una
tabla que muestra una fila para cada registro y una columna para cada
propiedad visible del registro. Pueden ser páginas de formato
Independiente o Maestro/Detalle.

La siguiente imagen muestra la página <u>Consulta de Clientes</u> de la
aplicación showcase102. Es una página de formato Independiente y
presentación **Tabular** que trabaja con registros de la entidad
**Cliente**.

![](./operacion/media/image58.png)

Normalmente el diseñador de la aplicación define como visibles en las
Tablas de Consulta y/o Registro aquellas propiedades que cumplen alguno
de los siguientes criterios:

- Propiedades que permiten identificar el registro (código, nombre,
  descripción, etc.).

- Propiedades que permiten conocer el estado en el que se encuentra el
  registro.

- Propiedades que son obligatorias al momento de agregar un nuevo
  registro.

El resto de las propiedades del registro usualmente son visibles solo en
las páginas de consulta y/o registro detallado (vea la sección [Páginas
de presentación Forma](#páginas-de-presentación-forma) de este mismo
documento).

##### DIÁLOGO DE CRITERIOS DE BÚSQUEDA

Las Tablas de Consulta y/o Registro permiten hacer consultas a la base
de datos a través de filtros definidos por el usuario final (vea la
sección [Gestión de Filtros de
Búsqueda](#gestión-de-filtros-de-búsqueda) de este mismo documento), o
de campos de búsqueda predefinidos. Normalmente el diseñador de la
aplicación define los campos de búsqueda utilizando criterios similares
a los que utiliza para determinar las propiedades visibles.

La siguiente imagen muestra el diálogo de **Criterios de búsqueda** de
la página de <u>Consulta de Clientes</u> de la aplicación showcase102.

![](./operacion/media/image59.png)

El primer elemento del diálogo es siempre <u>filtro</u>, una lista
desplegable que permite seleccionar un filtro de búsqueda previamente
definido por el usuario final (vea la sección [Gestión de Filtros de
Búsqueda](#gestión-de-filtros-de-búsqueda) de este mismo documento).

Para definir un nuevo filtro, toque o clique el botón
![](./operacion/media/image60.png) que se encuentra inmediatamente a la
derecha de la lista. Para duplicar el filtro, toque o clique el botón
![](./operacion/media/image61.png). Para abrir la página de [Registro de
Filtros de Búsqueda](#registro-de-filtros-de-búsqueda), toque o clique
el botón ![](./operacion/media/image62.png). Para ver y editar los
criterios del filtro seleccionado, toque o clique el botón
![](./operacion/media/image63.png).

En las páginas de algunas entidades, el diálogo incluye la lista
desplegable <u>segmento</u> después de <u>filtro</u>. Los segmentos son
filtros definidos por el diseñador de la aplicación.

Después de <u>filtro</u> y <u>segmento</u> están los campos de búsqueda
predefinidos. Para cada campo puede seleccionar un operador de
comparación en la correspondiente lista desplegable. Salvo en el caso de
campos lógicos (en el ejemplo: <u>crédito analizado</u>, <u>crédito
aprobado</u> y <u>crédito auditado</u>), el operador de comparación
requiere un valor. El componente que se utiliza para especificar ese
valor se encuentra a continuación de la lista desplegable del operador
de comparación; ese componente puede ser otra lista desplegable (en el
ejemplo: <u>tipo de cliente</u> y <u>país</u>), o un cuadro de texto. En
el caso de cuadros de texto para referencias a entidades, el valor debe
ser el código de la entidad; puede escribirlo o buscarlo, tocando o
clicando el botón ![](./operacion/media/image55.png) que se encuentra
inmediatamente a la derecha del cuadro de texto (en el ejemplo:
<u>actividad económica</u>, <u>ejecutivo</u> y <u>jurisdicción</u>). En
el caso de campos de tipo temporal, es decir, fechas, horas y
*timestamps*[^1] (en el ejemplo: <u>inicio</u>), el valor no
necesariamente tiene que ser una fecha, una hora o un *timestamp*;
también puede ser un **sumando o sustraendo temporal**, es decir, un
intervalo de tiempo para sumar o restar a la fecha actual o al
*timestamp* actual. Los intervalos se representan mediante un número
entero, positivo (sin signo o precedido del signo más) o negativo
(precedido del signo menos), seguido por una letra que identifica la
unidad de tiempo del intervalo. Las letras válidas son: **D** (días),
**M** (meses), **A** (años), **Y** (años), **h** (horas), **m**
(minutos), y **s** (segundos). Los intervalos definidos con letras
mayúsculas (**D**, **M**, **A**, **Y**) se suman o restan (según el
signo del número) a la fecha actual. Los intervalos definidos con letras
minúsculas (**h**, **m**, **s**) se suman o restan (según el signo del
número) al *timestamp* actual. Por ejemplo, para obtener los clientes
con fecha de inicio en los últimos 3 meses, en el campo <u>inicio</u> se
especificaría el operador de comparación **Es mayor que** y el valor
-**3M** (con signo negativo).

El resultado de la consulta será el conjunto de registros que cumplen
con todos los criterios especificados.

En la parte inferior del diálogo de **Criterios de búsqueda** se
muestran los botones que corresponden a las acciones disponibles. Estas
acciones son:

- **Aplicar**: ejecutar una consulta con los criterios de búsqueda
  especificados.

- **Borrar**: descartar todos los criterios de búsqueda especificados.
  El botón ![](./operacion/media/image64.png) de cada criterio permite
  descartar solo ese criterio.

- **Guardar**: guardar un nuevo filtro con los criterios especificados
  más los del filtro de búsqueda especificado.

- **Ocultar**: ocultar el diálogo de **Criterios de búsqueda**.

- **Ayuda**: mostrar la ayuda del diálogo de **Criterios de búsqueda**.
  Si la interfaz es *responsiva*, este botón aparece y desaparece
  automáticamente, según las dimensiones de la ventana del navegador.

En las páginas que permiten agregar nuevos registros, si no existen
registros que cumplan con los criterios de búsqueda especificados,
aparecen automáticamente uno o más botones **Agregar**, justo debajo de
los demás botones de acción. Por ejemplo:

![](./operacion/media/image65.png)

El resultado de la consulta se almacena temporalmente en un caché de
memoria; así se reduce la transferencia de datos entre el servidor de
aplicaciones y el servidor de base de datos. Para evitar el uso
indiscriminado del caché de memoria, las páginas suelen tener un límite
máximo de registros que pueden mostrar; por lo general ese límite es de
100 registros. Los campos y filtros de búsqueda sirven para acotar el
conjunto de resultados.

El resultado de la consulta se puede almacenar de forma permanente como
un archivo que puede visualizarse o descargarse para ser procesado con
una aplicación instalada en su computador. El botón **Guardar** de la
[Barra de Botones de Acción](#barra-de-botones-de-acción) muestra el
menú de opciones para guardar el resultado de la consulta. La siguiente
imagen muestra las opciones del menú.

![](./operacion/media/image66.png)

Las opciones **Formato CSV predeterminado** y **Formato PDF
predeterminado** permiten guardar el resultado de la consulta como un
archivo o informe detallado, respectivamente; ambas opciones utilizan la
vista predeterminada de la clase de entidad de la página. La opción
**Formato definido por el usuario**, permite guardar el resultado de la
consulta como un archivo detallado o resumido, o como un informe
detallado, resumido o gráfico, utilizando vistas definidas por el
usuario final (vea la descripción del diálogo para **Guardar el
resultado de la consulta** más adelante).

El límite máximo de registros incluidos en los informes o archivos suele
ser mucho mayor que el límite de la página, ya que la memoria utilizada
para la generación de estos archivos es liberada automáticamente al
terminar la generación; por lo general ese límite es de 10.000
registros.

##### DIÁLOGO PARA GUARDAR EL RESULTADO DE LA CONSULTA

Las Tablas de Consulta y/o Registro permiten guardar el resultado de las
consultas a la base de datos en varios formatos y utilizando vistas
definidas por el usuario final (vea la sección [Gestión de
Vistas](#gestión-de-vistas) de este mismo documento).

La siguiente imagen muestra el diálogo para **Guardar el resultado de la
consulta** de la página de <u>Registro de Clientes</u> de la aplicación
showcase102.

![](./operacion/media/image67.png)

A continuación, se describe cada uno de los elementos del diálogo.

- **vista**: lista desplegable que permite seleccionar una vista
  previamente definida por el usuario final (vea la sección [Gestión de
  Vistas](#servicios-complementarios-de-la-plataforma-jee2) de este
  mismo documento). Para definir una nueva vista, toque o clique el
  botón ![](./operacion/media/image60.png) que se encuentra
  inmediatamente a la derecha de la lista. Para duplicar la vista, toque
  o clique el botón ![](./operacion/media/image61.png). Para abrir la
  página de [Registro de Vistas](#registro-de-vistas), toque o clique el
  botón ![](./operacion/media/image62.png). Para ver y editar las
  columnas de la vista seleccionada, toque o clique el botón
  ![](./operacion/media/image63.png).

- **guardar como**: lista desplegable que permite seleccionar la forma
  en la que desea guardar el resultado de la consulta. Seleccione
  **Informe** o **Archivo**, para guardar el resultado de la consulta
  como un informe o como un archivo de datos, respectivamente.

- **formato**: lista desplegable que permite seleccionar el formato de
  informe o archivo en el que desea guardar el resultado de la consulta.
  <u>Los informes se pueden guardar en los siguientes formatos</u>: PDF,
  RTF, ODT, ODS, HTML, DOCX, PPTX y XLSX; seleccione PDF (siglas en
  inglés de *Portable Document Format*, «formato de documento portátil»)
  para generar archivos que puedan ser abiertos con Adobe Acrobat u otra
  aplicación similar; seleccione RTF (siglas en inglés de *Rich Text
  Format*, «formato de texto enriquecido») para generar archivos de
  texto estándar que contengan "texto enriquecido"; seleccione ODT para
  generar archivos que puedan ser abiertos con OpenOffice Writer u otro
  programa similar; seleccione ODS para generar archivos que puedan ser
  abiertos con OpenOffice Calc u otro programa similar; seleccione HTML
  para generar archivos de texto escritos con lenguaje de marcado de
  hipertexto (HTML), típicamente páginas web; seleccione DOCX para
  generar archivos que puedan ser abiertos con Microsoft Word u otro
  programa similar; seleccione PPTX para generar archivos que puedan ser
  abiertos con Microsoft PowerPoint u otro programa similar; seleccione
  XLSX para generar archivos que puedan ser abiertos con Microsoft Excel
  u otro programa similar. <u>Los archivos se pueden guardar en los
  siguientes formatos</u>: CSV, TSV y JSON; seleccione CSV para generar
  archivos de valores separados por coma o punto y coma, dependiendo de
  la configuración regional; seleccione TSV para generar archivos de
  valores separados por tabulaciones. Seleccione JSON para generar
  archivos de valores en notación de objetos JavaScript.

- **tipo**: lista desplegable que permite seleccionar el tipo de informe
  o archivo en el que desea guardar el resultado de la consulta.
  Seleccione **Detalle** o **Resumen**, para guardar el resultado de la
  consulta como un informe o archivo detallado o resumido,
  respectivamente. Si el resultado se guarda como **Informe**,
  adicionalmente puede especificar el tipo **Gráfico**, y especificar el
  valor del tipo y subtipo de gráfico en las siguientes listas
  desplegables.

- **tipo de gráfico**: lista desplegable que permite seleccionar el tipo
  de gráfico en el que desea guardar el resultado de la consulta. Los
  informes gráficos se pueden guardar en los siguientes tipos de
  gráfico: **Barra**, **Barra Apilada**, **Área**, **Área Apilada**,
  **Línea** y **Torta**.

- **subtipo de gráfico**: lista desplegable que permite seleccionar el
  subtipo de gráfico en el que desea guardar el resultado de la
  consulta. Salvo los gráficos de torta, los informes gráficos se pueden
  guardar en los siguientes subtipos de gráfico: **Series por
  Agregación** y **Series por Grupo**.

- **límite**: límite máximo de registros incluidos en los informes o
  archivos; este límite suele ser mucho mayor que el límite de la
  página, ya que la memoria utilizada es liberada automáticamente al
  terminar la generación. Por lo general este límite es de 10.000
  registros. Este límite puede ser diferente para cada usuario. Si lo
  desea, el usuario puede especificar un límite menor al que tiene
  asignado. De esta manera puede prevenir la generación de un archivo o
  informe de mayor tamaño que el esperado. El límite especificado debe
  estar en el rango que aparece a la derecha del cuadro de texto (en el
  ejemplo, `1:10.000`, es decir, de 1 a 10.000). El límite predefinido
  es 1.000 registros.

- **Expiración**: fecha de expiración del acceso directo al archivo del
  informe almacenado en el servidor que se incluye como código QR en la
  primera página. Este elemento solo es visible si la aplicación tiene
  la firma digital de informes habilitada, para así poder comprobar la
  vigencia, autenticidad e integridad del QR. El QR no se incluye si no
  se especifica una fecha de expiración.

En la parte inferior del diálogo para **Guardar el resultado de la
consulta** se muestran los botones que corresponden a las acciones
disponibles. Estas acciones son:

- **Guardar**: guardar el resultado de la consulta con el formato, tipo
  y vista especificados.

- **Ver el archivo**: abrir la página para visualizar el informe o
  archivo generado al guardar el resultado de la consulta. Este botón
  solo está habilitado para formatos PDF, HTML, CSV, TSV y JSON.

- **Bitácora de Informes**: abrir la página [Bitácora de
  Informes](#bitácora-de-informes).

- **Ocultar**: ocultar el diálogo para **Guardar el resultado de la
  consulta**.

- **Ayuda**: mostrar la ayuda del diálogo para **Guardar el resultado de
  la consulta**. Si la interfaz es *responsiva*, este botón aparece y
  desaparece automáticamente, según las dimensiones de la ventana del
  navegador.

##### PANEL DE CRITERIOS DE BÚSQUEDA RÁPIDA

Opcionalmente, la página puede incluir un panel de criterios de búsqueda
rápida. Si la interfaz es *responsiva*, este panel aparece y desaparece
automáticamente, según las dimensiones de la ventana del navegador.

La siguiente imagen muestra el panel de criterios de búsqueda rápida de
la página <u>Consulta de Usuarios</u>.

![](./operacion/media/image68.png)

En la parte inferior del panel se muestran los botones que corresponden
a las acciones disponibles. Estas acciones son:

- **Aplicar**: ejecutar una consulta con los criterios de búsqueda
  especificados.

- **Borrar**: descartar los criterios de búsqueda especificados. El
  botón ![](./operacion/media/image64.png) de cada criterio permite
  descartar solo ese criterio.

- **Mas criterios…**: mostrar el [diálogo de criterios de
  búsqueda](#diálogo-de-criterios-de-búsqueda) de la página.

##### BARRA DE BOTONES DE ACCIÓN DE LA TABLA

La tabla incluye dos barras de botones de acción, una por encima y otra
por debajo de las filas.

La siguiente imagen ilustra la barra de botones de acción de la tabla.

![](./operacion/media/image69.png)

La siguiente tabla muestra cada uno de los elementos de la barra.

| **Imagen** | **Función** |
|:--:|:---|
| ![](./operacion/media/image70.png) | Ir a la primera página. |
| ![](./operacion/media/image71.png) | Ir a la página anterior. |
| ![](./operacion/media/image72.png) | Estos nueve botones permiten ir rápidamente de la página actual a una cualquiera de las ***m*** páginas anteriores o ***n*** páginas siguientes, donde ***m*** y ***n*** varían en función de la página actual. |
| ![](./operacion/media/image73.png) | Ir a la siguiente página. |
| ![](./operacion/media/image74.png) | Ir a la última página. |
| ![](./operacion/media/image75.png) | Seleccionar el número de filas por cada página de la tabla. Salvo casos especiales, la aplicación conserva la selección realizada por cada usuario en cada página. |

##### BOTÓN DE SELECCIÓN DE COLUMNAS DE LA TABLA

La tabla incluye un botón que permite seleccionar las columnas que se
deben mostrar. Salvo casos especiales, la aplicación conserva la
selección realizada por cada usuario en cada página.

Si la interfaz es *responsiva*, este botón aparece y desaparece
automáticamente, según las dimensiones de la ventana del navegador.

La siguiente imagen ilustra el botón de selección de columnas de la
tabla.

![](./operacion/media/image76.png)

##### BARRA DE TÍTULOS DE LA TABLA

La barra de títulos de la tabla incluye componentes que permiten ordenar
y filtrar las filas visibles.

La siguiente imagen ilustra la barra de títulos de la tabla.

![](./operacion/media/image77.png)

El icono ![](./operacion/media/image78.png) que se encuentra a la
derecha del nombre de cada columna permite ordenar las filas visibles.
Al tocar o clicar sobre el icono de una columna las filas se ordenan
ascendentemente por el valor de esa columna. Al tocar o clicar
nuevamente sobre el icono las filas se ordenan descendentemente. Para
ordenar por más de una columna se debe presionar la tecla SHIFT al tocar
o clicar sobre el icono de las columnas adicionales.

El componente que se encuentra por debajo del nombre de cada columna
permite filtrar aún más el resultado que se obtuvo al consultar la base
de datos aplicando los criterios especificados en el [diálogo de
criterios de búsqueda](#diálogo-de-criterios-de-búsqueda), permitiendo
al usuario ocultar algunas filas sin necesidad de hacer una nueva
consulta (a la base de datos). Si la interfaz es *responsiva*, este
componente aparece y desaparece automáticamente, según las dimensiones
de la ventana del navegador.

La barra muestra un cuadro de texto para las columnas que corresponden a
referencias a otras entidades (<u>tipo de cliente</u>, <u>ejecutivo</u>
y <u>país</u>), propiedades alfanuméricas (<u>código</u> y
<u>nombre</u>), propiedades numéricas y propiedades temporales[^2]
(<u>inicio</u>). La barra muestra una lista desplegable para las
columnas que corresponden a propiedades lógicas (<u>crédito
aprobado</u>).

El operador de comparación predeterminado para referencias a otras
entidades y propiedades alfanuméricas es **Comienza por**; para
propiedades numéricas, temporales y lógicas, **Es igual a**. En el caso
de referencias a otras entidades y propiedades de tipo alfanumérico,
numérico o temporal, es posible filtrar utilizando otros operadores de
comparación mediante el uso de caracteres especiales.

La siguiente tabla ilustra el uso de caracteres especiales para filtrar.

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 31%" />
<col style="width: 7%" />
<col style="width: 60%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Tipo de dato</strong></th>
<th><strong>Valor</strong></th>
<th style="text-align: left;"><strong>Comparación</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="14" style="text-align: left;">Referencias a otras entidades
y propiedades alfanuméricas</td>
<td><strong><em>x</em>*</strong></td>
<td style="text-align: left;">El valor de la propiedad comienza por
<em><strong>x<br />
</strong></em>Es equivalente a escribir solo
<em><strong>x</strong></em>, sin el asterisco</td>
</tr>
<tr>
<td><strong>*<em>x</em></strong></td>
<td style="text-align: left;">El valor de la propiedad termina en
<em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>*<em>x</em>*</strong></td>
<td style="text-align: left;">El valor de la propiedad contiene
<em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>!<em>x</em>*</strong></td>
<td style="text-align: left;">El valor de la propiedad no comienza por
<em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>!*<em>x</em></strong></td>
<td style="text-align: left;">El valor de la propiedad no termina en
<em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>!*<em>x</em>*</strong></td>
<td style="text-align: left;">El valor de la propiedad no contiene
<em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>=x</strong></td>
<td style="text-align: left;">El valor de la propiedad es igual a
<em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>&gt;<em>x</em></strong></td>
<td style="text-align: left;">El valor de la propiedad es mayor que
<em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>&gt;=<em>x</em></strong></td>
<td style="text-align: left;">El valor de la propiedad es mayor o igual
a <em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>&lt;<em>x</em></strong></td>
<td style="text-align: left;">El valor de la propiedad es menor que
<em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>&lt;=<em>x</em></strong></td>
<td style="text-align: left;">El valor de la propiedad es menor o igual
a <em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>&lt;&gt;<em>x</em></strong></td>
<td style="text-align: left;">El valor de la propiedad no es igual a
<em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>!=<em>x</em></strong></td>
<td style="text-align: left;">El valor de la propiedad no es igual a
<em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>!<em>x</em></strong></td>
<td style="text-align: left;">El valor de la propiedad no es igual a
<em><strong>x</strong></em></td>
</tr>
<tr>
<td rowspan="8" style="text-align: left;">Propiedades numéricas y
temporales</td>
<td><strong>=x</strong></td>
<td style="text-align: left;">El valor de la propiedad es igual a
<em><strong>x<br />
</strong></em>Es equivalente a solo escribir
<em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>&gt;<em>x</em></strong></td>
<td style="text-align: left;">El valor de la propiedad es mayor que
<em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>&gt;=<em>x</em></strong></td>
<td style="text-align: left;">El valor de la propiedad es mayor o igual
a <em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>&lt;<em>x</em></strong></td>
<td style="text-align: left;">El valor de la propiedad es menor que
<em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>&lt;=<em>x</em></strong></td>
<td style="text-align: left;">El valor de la propiedad es menor o igual
a <em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>&lt;&gt;<em>x</em></strong></td>
<td style="text-align: left;">El valor de la propiedad no es igual a
<em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>!=<em>x</em></strong></td>
<td style="text-align: left;">El valor de la propiedad no es igual a
<em><strong>x</strong></em></td>
</tr>
<tr>
<td><strong>!<em>x</em></strong></td>
<td style="text-align: left;">El valor de la propiedad no es igual a
<em><strong>x</strong></em></td>
</tr>
</tbody>
</table>

En el caso de referencias a otras entidades y propiedades de tipo
alfanumérico, no importa si la cadena de caracteres **x** está escrita
en mayúsculas o en minúsculas. Por otra parte, si **x** contiene
asteriscos o signos de admiración, éstos deben escribirse entre barras
diagonales para evitar que se utilicen para determinar el operador de
comparación; por ejemplo, para buscar Clientes cuyo código comience por
un asterisco, en el cuadro de texto correspondiente se debe escribir:
`/*/*` (en lugar de `**`).

En el caso de propiedades de tipo temporal, el valor de **x** no
necesariamente tiene que ser una fecha, una hora o un *timestamp*.
También puede ser un **sumando o sustraendo temporal**, es decir, un
intervalo de tiempo para sumar o restar a la fecha actual o al
*timestamp* actual. Los intervalos se representan mediante un número
entero, positivo (sin signo o precedido del signo más) o negativo
(precedido del signo menos), seguido por una letra que identifica la
unidad de tiempo del intervalo. Las letras válidas son: **D** (días),
**M** (meses), **A** (años), **Y** (años), **h** (horas), **m**
(minutos), y **s** (segundos). Los intervalos definidos con letras
mayúsculas (**D**, **M**, **A**, **Y**) se suman o restan (según el
signo del número) a la fecha actual. Los intervalos definidos con letras
minúsculas (**h**, **m**, **s**) se suman o restan (según el signo del
número) al *timestamp* actual. Por ejemplo, en el cuadro de texto de la
columna **inicio** se puede especificar el valor **\>=‑3M**, para
obtener los clientes con fecha de inicio en los últimos 3 meses.

En el caso de propiedades de tipo lógico, el operador de comparación es
siempre **Es igual a**; la lista desplegable permite seleccionar **Sí**
o **No**, equivalentes a **Es verdadero** o **Es falso**,
respectivamente.

##### CASILLA DE SELECCIÓN, BARRA DE BOTONES DE ACCIÓN, ICONOS DE INFORMACIÓN Y NÚMERO DE LA FILA

En las páginas de consulta tabular, las primeras tres columnas de la
tabla son las mismas en todas las páginas. Estas columnas son, de
izquierda a derecha, la casilla de selección, la barra de botones de
acción y el número de la fila.

Si la interfaz es *responsiva*, las columnas de la casilla de selección
y la barra de botones de acción aparecen y desaparecen automáticamente,
según las dimensiones de la ventana del navegador.

La siguiente imagen ilustra las primeras columnas de la página
<u>Consulta de Usuarios</u> de la aplicación showcase102.

![](./operacion/media/image79.png)

La primera columna de la tabla corresponde a la casilla de selección. La
casilla permite seleccionar filas para luego ejecutar una acción sobre
cada una de ellas, tocando o clicando alguno de los siguientes botones
de la [Barra de Botones de Acción](#barra-de-botones-de-acción):
**Editar**, **Eliminar y** **Ejecutar**. Alternativamente, estas y otras
acciones de pueden ejecutar tocando o clicando los botones de la barra
de botones de acción de la fila, que aparece en la segunda columna; cada
botón despliega su ayuda emergente al apuntarlo con el ratón. La barra
solo muestra los botones de las acciones disponibles en el momento. La
tercera columna muestra el número de la fila; este número no forma parte
del registro almacenado en la base de datos; es la posición de la fila
dentro del conjunto de filas que se obtiene como resultado de la
consulta a la base de datos. Cuando se está consultando, si existe una
página de consulta y/o registro detallado para la entidad, el número de
la fila es un hipervínculo que abre esa página para mostrar la fila.

En las páginas de registro tabular, la tabla también incluye la columna
de iconos de información de la acción en curso; cada icono despliega su
ayuda emergente al apuntarlo con el ratón. Esa columna aparece al
agregar, editar o eliminar filas, entre las columnas de la barra de
botones de acción y la del número de la fila.

Si la interfaz es *responsiva*, la columna de iconos de información
aparece y desaparece automáticamente, según las dimensiones de la
ventana del navegador

Las siguientes imágenes ilustran las primeras columnas de la página
<u>Registro de Usuarios</u> de la aplicación showcase102, antes y
después de editar la primera fila.

![](./operacion/media/image80.png)

![](./operacion/media/image81.png)

La siguiente tabla muestra cada uno de los botones de la barra de
botones de acción de la fila.

| **Botón** | **Nombre** | **Función** |
|:--:|----|:---|
| ![](./operacion/media/image82.png) | **Menú** | Abrir el menú de contexto. Este menú incluye una lista de páginas relacionadas y una lista de funciones de negocio de la entidad. En la lista de páginas se puede seleccionar una página para abrirla y en la lista de funciones se puede seleccionar una función para ejecutarla. |
| ![](./operacion/media/image83.png) | **Editar** | Editar la fila. Este botón solo se muestra en páginas de registro. |
| ![](./operacion/media/image84.png) | **Eliminar** | Eliminar la fila. Este botón solo se muestra en páginas de registro. |
| ![](./operacion/media/image85.png) | **Descartar** | Descartar los cambios realizados a la fila al agregar o editar. Este botón solo se muestra en páginas de registro. |
| ![](./operacion/media/image86.png) | **Retornar** | Retornar la fila. Este botón solo se muestra en diálogos de búsqueda, los cuales comienzan al tocar o clicar un [Botón Buscar](#botones-agregar-buscar-ver-detalle-y-dar-un-vistazo). |

#### Páginas de presentación Árbol

Las páginas de consulta y/o registro jerárquico de la entidad, conocidas
como **Árboles de Consulta** y/o **Árboles de Registro**,
respectivamente, permiten visualizar los registros presentados de manera
jerárquica. Son páginas de formato Independiente.

La siguiente imagen muestra la página <u>Registro jerárquico de
Usuarios</u> de la aplicación showcase102. Es una página de registro de
presentación **Árbol**, que trabaja con registros de la entidad
**Usuario**.

![](./operacion/media/image87.png)

Los Árboles de Consulta y/o Registro, muestran solo propiedades que
permiten identificar el registro (en el ejemplo, el código y el nombre,
este último entre comillas dobles). Opcionalmente, los registros pueden
tener el botón ![](./operacion/media/image57.png) para mostrar su cuadro
de consulta rápida. El resto de las propiedades son visibles en las
páginas de consulta y/o registro detallado (vea la sección [Páginas de
presentación Forma](#páginas-de-presentación-forma) de este mismo
documento).

Al tocar o clicar un registro contraído, éste se expande para mostrar
sus registros subordinados. Al tocar y mantener, o clicar con el botón
derecho, en cualquier registro (contraído o expandido), se muestra su
menú de contexto. Ese menú incluye una lista de páginas relacionadas y
una lista de funciones de negocio de la entidad. En la lista de páginas
se puede seleccionar una página para abrirla y en la lista de funciones
se puede seleccionar una función para ejecutarla. El menú también
incluye botones propios del manejo de nodos de árboles; la siguiente
tabla muestra tales botones.

<table data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 19%" />
<col style="width: 12%" />
<col style="width: 67%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Botón</strong></th>
<th><strong>Nombre</strong></th>
<th><strong>Función</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;"><img
src="./operacion/media/image88.png" /></td>
<td><strong>Contraer</strong></td>
<td><p>Contraer el registro para ocultar sus registros subordinados.
Solo aplica a registros expandidos con registros subordinados.</p>
<p>El icono de registros no expandidos es <img
src="./operacion/media/image89.png" /></p>
<p>El icono de registros expandidos con registros subordinados es <img
src="./operacion/media/image90.png" /><br />
El icono de registros expandidos sin registros subordinados es <img
src="./operacion/media/image91.png" /></p></td>
</tr>
<tr>
<td style="text-align: center;"><img
src="./operacion/media/image92.png" /></td>
<td><strong>Expandir</strong></td>
<td>Expandir el registro para mostrar sus registros subordinados, si
existen. Solo aplica a registros no expandidos. Al expandir un registro,
su icono cambia. Al contraer un registro, su icono no cambia.</td>
</tr>
<tr>
<td style="text-align: center;"><img
src="./operacion/media/image93.png" /></td>
<td><strong>Ocultar</strong></td>
<td>Ocultar el registro (sin eliminarlo). Para mostrar nuevamente un
registro oculto, expanda nuevamente su registro superior con el botón
<strong>Expandir</strong>.</td>
</tr>
<tr>
<td style="text-align: center;"><img
src="./operacion/media/image86.png" /></td>
<td><strong>Retornar</strong></td>
<td>Retornar el registro. Este botón solo se muestra en diálogos de
búsqueda, los cuales comienzan al tocar o clicar un <a
href="#botones-agregar-buscar-ver-detalle-y-dar-un-vistazo">Botón
Buscar</a>.</td>
</tr>
</tbody>
</table>

Además, en los **Árboles de Registro**, las acciones **Agregar**
automáticamente abren la página de registro detallado, donde se pueden
agregar nuevas instancias.

#### Páginas de presentación Forma

Las páginas de consulta y/o registro detallado de la entidad, conocidas
como **Detalles de Consulta** y/o **Detalles de Registro**,
respectivamente, permiten visualizar todas las propiedades de un
registro, mediante un [formulario columnar](#formulario-columnar).
Pueden ser páginas de formato Independiente o Maestro/Detalle, con o sin
[pestañas](#pestañas).

La siguiente imagen muestra la página <u>Consulta detallada de
Clientes</u> de la aplicación showcase102. Es una página de consulta de
formato Independiente y presentación **Forma**, que trabaja con
registros de la entidad **Cliente**.

![](./operacion/media/image94.png)

Adicionalmente, las páginas de registro detallado pueden agregar y/o
editar mediante un **Asistente**. El Asistente implementa un flujo de
trabajo mediante la creación de varios pasos a partir de un formulario
de una sola página. Solo el paso actual se procesa parcialmente y el
siguiente paso se muestra si el paso actual pasa las validaciones. El
flujo del asistente es estrictamente secuencial; el botón **Confirmar**
solo se habilita al llegar al paso final, donde el usuario puede revisar
la información suministrada en todos los pasos anteriores antes de
confirmar. Dependiendo de los datos suministrados, algunos pasos pueden
ser automáticamente omitidos.

La siguiente imagen muestra el Asistente de la página <u>Registro
detallado de Clientes</u>.

![](./operacion/media/image95.png)

### Consolas de Procesamiento

Para cada entidad de la aplicación se genera una página para la
ejecución de procesos de negocio y otros procesos, tales como generación
de informes, carga y descarga de archivos, etc. Estas páginas son
conocidas como **Consolas de Procesamiento**.

La siguiente imagen muestra la página <u>Procesamiento de Clientes</u>
de la aplicación showcase102. Es una consola que permite ejecutar
procesos de negocios de la entidad **Cliente**.

![](./operacion/media/image96.png)

El proceso de negocio que se desea ejecutar se selecciona en la lista
desplegable **acción**. La lista incluye todos Los procesos de negocio
de la entidad de entidad. Al seleccionar el proceso, la consola
automáticamente muestra los campos necesarios para suministrar el valor
de todos los parámetros del proceso seleccionado. Finalmente, para
ejecutar el proceso, toque o clique el botón **Procesar**.

# Servicios básicos de la plataforma jee2

## Inicio de Sesión

Toda interacción entre el usuario y la aplicación tiene lugar a través
de la [interfaz de usuario](#interfaz-de-usuario-1), en un marco
temporal denominado sesión de trabajo. El usuario debe comenzar su
sesión de trabajo abriendo alguna página de la aplicación con su
navegador web.

La dirección web predeterminada de la página de inicio de las
aplicaciones generadas con la plataforma **jee2**, tiene la forma
**http://*servidor:puerto*/*código*‑web/**, donde: ***servidor***
corresponde al nombre o dirección IP del computador donde está instalado
el servidor de aplicaciones (GlassFish o WildFly) en el que a su vez
está instalada la aplicación; ***puerto*** corresponde al número del
puerto de ***servidor*** que se utiliza para establecer la comunicación
con el servidor de aplicaciones; y ***código*** corresponde al código
que identifica a la aplicación. Por ejemplo,
[http://localhost:8080/showcase102-web/](http://localhost:8080/xyz2ap101-web/)
es la dirección web predeterminada de la página de inicio de la
aplicación **showcase102**, cuando el servidor es el mismo computador
del usuario y utiliza el puerto número 8080, el cual es el puerto
predeterminado tanto de GlassFish como de WildFly.

Si la aplicación recibe una petición fuera del marco de una sesión de
trabajo, automáticamente primero abre la página **Inicio de Sesión**. En
esta página se identifica y autentica al usuario con un procedimiento de
autenticación por contraseña.

La siguiente imagen muestra la presentación inicial de la página
**Inicio de Sesión** de la aplicación showcase102.

![](./operacion/media/image97.png)

Al escribir el código de usuario y tocar o clicar el botón del campo
**Usuario**, la página muestra las opciones de autenticación disponibles
para el usuario.

![](./operacion/media/image98.png)

Al tocar o clicar el botón **Iniciar con passkey**, el navegador abre un
cuadro de diálogo nativo del sistema operativo donde se puede iniciar la
sesión mediante el uso de biometría, como huella dactilar o
reconocimiento facial, o el PIN del dispositivo, eliminando así la
necesidad y el riesgo de introducir la contraseña. Alternativamente, al
tocar o clicar el vínculo **O con contraseña…**, la página muestra el
campo **Contraseña** y el botón para iniciar la sesión con la
contraseña.

![](./operacion/media/image99.png)

Solo los usuarios debidamente registrados (vea la sección [Control de
Acceso](#control-de-acceso) de este mismo documento) disponen de un
código de usuario y una contraseña que les permite iniciar una sesión de
trabajo.

Si la autenticación tiene éxito, comienza la sesión de trabajo y se abre
la página de inicio. Cada usuario puede elegir su página de inicio, como
se explica en la sección [Cambiar
configuración](#cambiar-configuración). Si el usuario tiene
notificaciones de tareas pendientes, la página de inicio predeterminada
sería la página [Consulta de Tareas](#consulta-de-tareas); de lo
contrario, la página [Menú de Inicio](#menú-de-inicio).

Si la autenticación falla, no se da inicio a la sesión de trabajo, no es
posible interactuar con la aplicación y, en lugar de la página
solicitada, se abre la página **Error de autenticación**.

La siguiente imagen muestra la página **Error de autenticación** de la
aplicación showcase102.

![](./operacion/media/image100.png)

Si la aplicación tiene habilitada la función de cambio de contraseñas
olvidadas, entonces la página **Error de autenticación** tiene un
hipervínculo para abrir la página **¿Olvidó su contraseña?** la cual
contiene los componentes y las instrucciones para obtener una nueva
contraseña. La siguiente imagen muestra la página **¿Olvidó su
contraseña?** de la aplicación showcase102.

![](./operacion/media/image101.png)

La siguiente imagen muestra la página **¿Olvidó su contraseña?** de la
aplicación showcase102 cuando es abierta con el hipervínculo incluido en
el mensaje enviado por correo electrónico.

![](./operacion/media/image102.png)

### Autenticación de dos fases

Cuando el usuario tiene habilitado un método de autenticación de dos
fases, si la autenticación tiene éxito, en lugar de comenzar la sesión
de trabajo y abrir la página de inicio, se abre la página para la
verificación del código de acceso correspondiente al método
seleccionado. En esa página, el usuario debe suministrar el código para
iniciar la sesión. La siguiente imagen muestra la página para verificar
códigos enviados por correo electrónico de la aplicación showcase102.

![](./operacion/media/image103.png)

### Autenticación de dos fases con el método Autenticador de Google

Para realizar la autenticación de dos fases con el método Autenticador
de Google, el usuario debe tener un dispositivo en el cual tenga
instalada la aplicación [Google
Authenticator](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2&hl=es).
Una vez habilitada la autenticación con este método, si la cuenta del
usuario aún no está inscrita en el Autenticador de Google, la aplicación
mostrará un código QR en la pantalla. El usuario debe escanear ese
código con Google Authenticator en su dispositivo, lo que inscribe su
cuenta mediante una clave secreta. Luego, debe ingresar el código de 6
dígitos que aparece en Google Authenticator para confirmar que la
inscripción fue exitosa. La siguiente imagen muestra la página de la
aplicación showcase102 para realizar la autenticación por primera vez.

![](./operacion/media/image104.png)

Posteriormente, el usuario solo deberá ingresar los códigos generados
por Google Authenticator cada vez que inicie sesión. La siguiente imagen
muestra la página de la aplicación showcase102 para verificar códigos
provistos por Google Authenticator.

![](./operacion/media/image105.png)

## Menú de Inicio

La página **Menú de Inicio** es un [Árbol de
Consulta](#páginas-de-presentación-árbol) especial. Los nodos superiores
del árbol corresponden a los módulos de la aplicación. En el nodo de
cada módulo están las ramas que corresponden a los paquetes del módulo:
Consulta, Procesamiento y Registro. En el nodo de cada paquete se
encuentran las hojas del árbol (nodos terminales) que corresponden a las
páginas de las [entidades de operación](#entidades-de-operación) del
paquete; y, si existen, también podría haber una rama para las hojas que
corresponden a las páginas de las [entidades de
configuración](#entidades-de-configuración) del paquete. Las hojas del
árbol son hipervínculos que permiten abrir páginas de la aplicación.

Al tocar o clicar sobre un nodo contraído del árbol, éste se expande. Al
tocar o clicar sobre un nodo expandido del árbol, éste se contrae. Al
tocar o clicar sobre una hoja del árbol, se abre la página
correspondiente.

La página **Menú de Inicio** solo muestra los hipervínculos de las
páginas autorizadas al usuario.

La siguiente imagen muestra la página **Menú de Inicio** de la
aplicación showcase102.

![](./operacion/media/image106.png)

## Mapa del Sitio

La página **Mapa del Sitio** es una página especial que cumple la misma
función que la página **Menú de Inicio**, pero mostrando el contenido
del menú de forma gráfica. La página **Mapa del Sitio** es pública y,
por lo tanto, puede ser utilizada por cualquier usuario como página de
inicio.

La página **Mapa del Sitio** solo muestra los hipervínculos de las
páginas autorizadas al usuario.

La siguiente imagen muestra la página **Mapa del Sitio** de la
aplicación showcase102.

![](./operacion/media/image107.png)

## Favoritos

La página **Favoritos** es una [Tabla de
Registro](#páginas-de-presentación-tabular) especial que trabaja con
registros de la entidad **PaginaUsuario**, alias <u>Favoritos</u>. Las
filas de la tabla contienen hipervínculos que permiten abrir páginas de
la aplicación. Al tocar o clicar sobre el nombre de una página en una
fila de la tabla, se abre la página correspondiente.

La página **Favoritos** solo muestra los hipervínculos de las páginas
que el usuario ha agregado a su lista de páginas favoritas, siempre y
cuando esas páginas sigan estando autorizadas al usuario; las páginas
agregadas, pero no autorizadas, permanecen ocultas hasta que,
eventualmente, el usuario obtenga nuevamente la autorización necesaria.

La página **Favoritos** no permite agregar ni editar, pero si eliminar.
Para agregar páginas a su lista de páginas favoritas, utilice el botón
**Agregar Favorito** de la [Barra de Botones de
Acción](#barra-de-botones-de-acción) cuando se encuentre en la página
que desea agregar.

La siguiente imagen muestra la página **Favoritos** de la aplicación
showcase102.

![](./operacion/media/image108.png)

## Menú de Acciones

El diálogo **Menú de Acciones** permite abrir una página de la
aplicación especificando una acción. Escriba la acción que desea
ejecutar en el campo **acción**, opcionalmente seguida de dos puntos (:)
y el código del registro sobre el que desea ejecutarla; por ejemplo,
"ver cliente" abriría la página que permite filtrar y ver un conjunto de
clientes; en cambio, "ver cliente:1235813" abriría la página que muestra
la información del cliente con el código 1235813. No es estrictamente
necesario escribir palabras completas. Podría escribir solo el comienzo
de cada palabra. Escribir las palabras completas reduce la lista de
acciones elegibles y aumenta la posibilidad de que la acción que desea
ejecutar quede de primera en la lista y sea seleccionada
automáticamente. También puede tocar o clicar el botón del micrófono
para dictar la acción; por ejemplo, diciendo "ver cliente" o "ver
cliente con código 1235813" (o "con el código 1235813").
Alternativamente, puede seleccionar una acción de la lista **acciones
autorizadas**; si la acción seleccionada puede o debe ser ejecutada
sobre un registro específico, aparecerá un campo que podrá utilizar para
buscar el código del registro. Finalmente, presione la tecla Entrar, o
toque o clique el botón **➜** o el botón **Abrir**, para abrir la página
correspondiente.

Se puede acceder al diálogo clicando el botón **Acciones** de la [Barra
de Botones de Acción](#barra-de-botones-de-acción) y también mediante
los atajos de teclado Ctrl+K y Ctrl+M; este último además activa el
micrófono al abrirlo.

La siguiente imagen muestra el diálogo **Menú de Acciones** de la
aplicación showcase102.

![](./operacion/media/image109.png)

**ADVERTENCIA**: actualmente Firefox no admite la Web Speech API de
forma nativa, a diferencia de Chrome, Edge, Safari y los navegadores
basados en Chromium, que si incluyen motores de conversión de voz a
texto.

## Historial de Registros Recientes

El diálogo **Historial de Registros Recientes** permite acceder de forma
rápida a los registros que ha consultado, agregado o modificado
recientemente. El diálogo presenta cada registro con su denominación y
una indicación temporal descriptiva; por ejemplo, "Visto hoy", "Editado
ayer" o "Agregado hace 5 días". Los registros no anclados se mantienen
en un historial limitado a las diez entradas más recientes. Si desea
conservar un registro de forma permanente para que no sea desplazado por
otros nuevos, toque o clique el botón de la tachuela para anclarlo; los
registros anclados se destacan en negrita y se ubican al principio de la
lista. Para reanudar su trabajo en cualquiera de los registros del
historial, simplemente toque o clique sobre su enlace; el diálogo se
cerrará automáticamente y abrirá la página con la información detallada
del registro seleccionado.

Se puede acceder al diálogo clicando el botón **Historial** de la [Barra
de Botones de Acción](#barra-de-botones-de-acción) y también mediante el
atajo de teclado Ctrl+H.

La siguiente imagen muestra el diálogo **Historial de Registros
Recientes** de la aplicación showcase102.

![](./operacion/media/image110.png)

## Ejecuciones de Rutinas

Las ejecuciones de rutinas representan las instancias de procedimientos
guiados que los usuarios llevan a cabo a través de la aplicación. Una
rutina guía al usuario paso a paso a través de una secuencia ordenada de
operaciones (consultas, registros, actualizaciones o procesos de
negocio), asegurando que los procedimientos operativos estandarizados se
completen de manera consistente y verificable. A medida que el usuario
avanza en la rutina, el sistema registra la condición de cada paso y
transfiere los datos e instancias resultantes entre los distintos pasos
mediante variables de rutina.

### Consulta de Ejecuciones de Rutinas

La página **Consulta de Ejecuciones de Rutinas** es una [Tabla de
Consulta](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **EjecucionRutinaUsuario**, alias <u>Ejecuciones de
Rutinas</u>.

La siguiente imagen muestra la página **Consulta de Ejecuciones de
Rutinas** de la aplicación showcase102.

![](./operacion/media/image111.png)

Esta página permite a cada usuario consultar el historial de sus
ejecuciones de rutinas, verificar la condición actual de cada una
(Iniciada, Finalizada o Cancelada), la fecha y hora de inicio y
finalización, y acceder a las opciones para continuar o retomar la
ejecución de una rutina que haya quedado pendiente.

### Consulta detallada de Ejecuciones de Rutinas

La página **Consulta detallada de Ejecuciones de Rutinas** es un
[Detalle de Consulta](#páginas-de-presentación-forma) que trabaja con
registros de la entidad **EjecucionRutinaUsuario**, alias <u>Ejecuciones
de Rutinas</u>.

La siguiente imagen muestra la página **Consulta detallada de
Ejecuciones de Rutinas** de la aplicación showcase102.

![](./operacion/media/image112.png)

### Consulta de Ejecuciones de Pasos

La página **Consulta de Ejecuciones de Pasos** es una [Tabla de
Consulta](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **EjecucionPasoRutina**, alias <u>Ejecuciones de Pasos</u>.

La siguiente imagen muestra la página **Consulta de Ejecuciones de
Pasos** de la aplicación showcase102.

![](./operacion/media/image113.png)

### Consulta detallada de Ejecuciones de Pasos

La página **Consulta detallada de Ejecuciones de Pasos** es un [Detalle
de Consulta](#páginas-de-presentación-forma) que trabaja con registros
de la entidad **EjecucionPasoRutina**, alias <u>Ejecuciones de
Pasos</u>.

La siguiente imagen muestra la página **Consulta detallada de
Ejecuciones de Pasos** de la aplicación showcase102.

![](./operacion/media/image114.png)

### Comenzar Rutina

El diálogo **Comenzar Rutina** es el punto de inicio para la ejecución
de procedimientos interactivos. Puede abrirse clicando el botón
**Comenzar** de la barra de botones de acción. Este diálogo presenta el
catálogo de todas las rutinas activas autorizadas para el usuario
actual. Permite buscar rutinas interactivamente ingresando texto o
mediante reconocimiento de voz. Al seleccionar una rutina, el sistema
crea de forma atómica una nueva ejecución en condición Iniciada,
inicializa sus pasos y variables correspondientes, y abre de inmediato
la página de **Ejecución de Rutina**.

La siguiente imagen muestra el diálogo **Comenzar Rutina** de la
aplicación showcase102.

![](./operacion/media/image115.png)

### Ejecución de Rutina

La página **Ejecución de Rutina** sirve como panel de control
interactivo durante todo el ciclo de vida del procedimiento. En esta
página, el usuario visualiza la lista ordenada de pasos que componen la
rutina, junto con su condición actual (Pendiente, Ejecutado u Omitido).
Al presionar el botón de ejecución sobre un paso, el sistema abre el
diálogo correspondiente, inicializando automáticamente las variables de
entrada. Una vez confirmada la operación en dicho diálogo, el control
retorna a la página **Ejecución de Rutina**, actualizando la condición
del paso a Ejecutado y capturando los datos resultantes en las variables
de salida. El usuario también puede omitir pasos opcionales, y hasta
cancelar la rutina en cualquier momento si así lo requiere.

La siguiente imagen muestra la página **Ejecución de Rutina** de la
aplicación showcase102.

![](./operacion/media/image116.png)

## Gestión de Tareas

La gestión de tareas consiste en llevar el control de las tareas que
cada usuario debe realizar. Mediante el uso de restricciones, estados y
disparadores, se pueden especificar las operaciones (funciones) que
deben ejecutarse cuando un registro llega a un estado determinado. El
gestor de tareas evalúa el estado del registro después de agregarlo y/o
actualizarlo, y también después de ejecutar una función de negocio de
instancia con el registro. Se evalúan todos los estados finales de las
transiciones definidas para la operación. Si el registro alcanzó un
estado para el cual existe un disparador, entonces el gestor procede a
notificar a los usuarios que deben ejecutar la operación especificada en
el disparador. El gestor envía una notificación a todos aquellos
usuarios que "pueden y deben" ejecutar la operación. Además, al
notificar se toma en cuenta si la autorización es personalizada y/o
segmentada. Cuando el usuario recibe una notificación puede asumir la
responsabilidad de ejecutar la tarea. Automáticamente el gestor de
tareas oculta la notificación de los demás usuarios que "pueden y deben"
ejecutar la tarea. Si después de asumir una tarea, un usuario determina
que no puede ejecutarla, puede abandonarla. Automáticamente el gestor de
tareas vuelve a mostrar la notificación a todos los usuarios que "pueden
y deben" ejecutar la tarea. Además, si cuenta con la autorización
correspondiente, un usuario podrá asignar o quitar la responsabilidad de
ejecutar una tarea a otro usuario; y cancelar la ejecución de una tarea
cuando no sea posible o no sea necesario realizarla. El gestor de tareas
actualiza automáticamente la condición de la tarea a "ejecutada" cuando
se ejecuta exitosamente la correspondiente operación.

Las funciones del servicio de gestión de tareas están incluidas en los
siguientes roles predefinidos:

- ProcesadorControlTareas.

- LectorControlTareas.

El acceso a la lista de tareas es personalizado y, a la vez, segmentado
por destinatario. Esto significa que, a menos que reciba una
autorización explícita, solo podrá ver sus tareas y las de sus
supervisados. Por otra parte, si cuenta con autorizaciones explícitas,
también podrá ejecutar los procesos **Asignar**, **Quitar** y
**Cancelar** de la clase **TareaUsuario**. El rol
**ProcesadorControlTareas** contiene las funciones correspondientes a
los procesos de negocio del servicio Gestión de Tareas.

### Notificaciones de Tareas

La gestión de tareas incluye las siguientes [páginas de
consulta](#páginas-de-consulta-y-registro):

- [Consulta de Tareas](#consulta-de-tareas)

- [Consulta detallada de Tareas](#consulta-detallada-de-tareas)

Ambas páginas permiten, además de consultar registros de la entidad
**TareaUsuario**, alias <u>Notificaciones de Tareas</u>, ejecutar los
procesos de negocio propios de la clase.

Las principales propiedades de la entidad **TareaUsuario** son:

- **Tarea**: número que identifica a la tarea.

- **Destinatario**: usuario al que va dirigida la notificación.

- **Descripción**

  - **Función**: operación de negocio que debe ejecutarse.

  - **Recurso**: entidad sobre la que debe ejecutarse la operación de
    negocio.

  - **Condición**: estado en el que se encuentra la tarea; éste puede
    ser:

    - **Disponible**: la tarea no ha sido ejecutada ni asignada a ningún
      usuario.

    - **Asignada**: la tarea no ha sido ejecutada, pero fue asignada a
      un usuario.

    - **Ejecutada**: la tarea fue ejecutada.

    - **Cancelada**: la tarea fue cancelada antes de ser ejecutada.

  - **Fecha/Hora:** fecha y hora del último cambio en la condición de la
    tarea.

  - **Fecha/Hora Límite:** fecha y hora de finalización esperada de la
    tarea.

  - **Prioridad:** número que indica la prioridad de la tarea.

- **Participantes**

  - **Responsable**: usuario a quien ha sido asignada la responsabilidad
    de ejecutar la tarea.

  - **Supervisor**: usuario que asignó la responsabilidad de ejecutar la
    tarea.

  - **Finalizador**: usuario que ejecutó o canceló la tarea.

- **Cronología**

  - **Condición**: estado en el que se encuentra la tarea**.**

  - **Usuario**: usuario que ejecutó la operación que produjo el último
    cambio de condición.

  - **Fecha/Hora:** fecha y hora del último cambio en la condición de la
    tarea.

  - **Registro:** fecha y hora de la notificación de la tarea.

  - **Asignación:** fecha y hora de la asignación de la tarea.

  - **Asunción:** fecha y hora de la asunción de la tarea.

  - **Relevación:** fecha y hora de la relevación de la tarea.

  - **Abandono:** fecha y hora del abandono de la tarea.

  - **Cancelación:** fecha y hora de la cancelación de la tarea.

  - **Finalización:** fecha y hora de la finalización de la tarea.

Los estados de la entidad **TareaUsuario** son:

- **Disponible**: la responsabilidad de realizar la tarea no está
  asignada y, por lo tanto, la tarea está disponible para ser asignada o
  asumida por cualquiera de los usuarios notificados.

- **Asignada**: la responsabilidad de llevar a cabo la tarea está
  asignada a uno de los usuarios notificados.

- **Asumible**: la tarea está disponible y la notificación está dirigida
  al usuario actual; "Asumible" es un sub-estado de "Disponible", que se
  usa para determinar si las operaciones "Asignar" y "Asumir" están, o
  no, habilitadas.

- **Abandonable**: la tarea está asignada al usuario actual y la
  notificación está dirigida al usuario actual; "Abandonable" es un
  sub-estado de "Asignada", que se usa para determinar si las
  operaciones "Relevar" y "Abandonar" están, o no, habilitadas.

- **Pendiente**: la tarea no está ejecutada ni cancelada.

- **Ejecutada**: la tarea fue ejecutada; este estado se alcanza
  independientemente del resultado de la ejecución, es decir, no implica
  que se haya ejecutado sido sin errores.

- **Cancelada**: la tarea fue cancelada; este estado no se alcanza como
  consecuencia de un error; una tarea puede ser cancelada por un usuario
  autorizado o automáticamente por el sistema, si el recurso es
  eliminado o modificado de tal forma que esta tarea ya no deba ser
  ejecutada.

- **Finalizada**: la tarea fue ejecutada o cancelada.

Los procesos de negocio de la entidad **TareaUsuario** son:

- **Asumir**: permite tomar la responsabilidad de ejecutar la tarea;
  esta operación solo aplica a tareas en estado **Disponible**.

- **Abandonar**: permite abandonar la responsabilidad de ejecutar la
  tarea; esta operación solo aplica a tareas en estado **Asignada**.

- **Asignar**: permite asignar la responsabilidad de ejecutar la tarea;
  esta operación solo aplica a tareas en estado **Disponible**. A
  diferencia de la operación **Asumir**, esta operación requiere de
  autorización explícita, ya que permite asignar responsabilidades a
  terceros. Normalmente está reservada para usuarios en cargos de
  supervisión.

- **Relevar**: permite relevar la responsabilidad de ejecutar la tarea;
  esta operación solo aplica a tareas en estado **Asignada**. A
  diferencia de la operación **Abandonar**, esta operación requiere de
  autorización explícita, ya que permite relevar responsabilidades a
  terceros. Normalmente está reservada para usuarios en cargos de
  supervisión.

- **Cancelar**: cancela la ejecución de la tarea; esta operación solo
  aplica a tareas en estado **Disponible** o **Asignada**. Las tareas
  solo se cancelan cuando no sea posible o no sea necesario realizarla.
  Esta operación requiere de autorización explícita, ya que permite
  alterar el flujo normal de trabajo. Normalmente está reservada para
  usuarios en cargos de supervisión.

#### Consulta de Tareas

La página **Consulta de Tareas** es una [Tabla de
Consulta](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **TareaUsuario**, alias <u>Notificaciones de Tareas</u>.

La siguiente imagen muestra la página **Consulta de Tareas** de la
aplicación showcase102.

![](./operacion/media/image117.png)

El botón de acción ![](./operacion/media/image118.png) que se encuentra
después de la **función** abre la correspondiente [Consola de
Procesamiento](#consolas-de-procesamiento). El botón de acción
![](./operacion/media/image118.png) que se encuentra después del
**nombre del recurso** abre el correspondiente [Detalle de
Registro](#páginas-de-presentación-forma); o, si éste no existe, el
correspondiente [Detalle de Consulta](#páginas-de-presentación-forma).

#### Consulta detallada de Tareas

La página **Consulta detallada de Tareas** es un [Detalle de
Consulta](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **TareaUsuario**, alias <u>Notificaciones de Tareas</u>.

La siguiente imagen muestra la página **Consulta detallada de Tareas**
de la aplicación showcase102.

![](./operacion/media/image119.png)

El botón de acción ![](./operacion/media/image118.png) con la etiqueta
**página función**, abre la correspondiente [Consola de
Procesamiento](#consolas-de-procesamiento). El botón de acción
![](./operacion/media/image118.png) con la etiqueta **página recurso**,
abre el correspondiente [Detalle de
Registro](#páginas-de-presentación-forma); o, si éste no existe, el
correspondiente [Detalle de Consulta](#páginas-de-presentación-forma).

### Tablero de Gestión de Tareas

La página **Tablero de Gestión de Tareas** es una página especial
pública y, por lo tanto, puede ser utilizada por cualquier usuario como
página de inicio.

La página **Tablero de Gestión de Tareas** muestra las tareas por
condición del usuario y de los usuarios supervisados por el usuario;
también las tareas con advertencias o escalamientos. Además, el
calendario Google del usuario, si lo ha registrado como se explica en
[Cambiar calendario](#cambiar-calendario); y el calendario de ejecución
de procesos calendarizados, si el usuario está autorizado a la página
especial **Ejecución de procesos calendarizados**, o tiene el rol
**Procesador de Operaciones Calendarizadas**.

La siguiente imagen muestra la página **Tablero de Gestión de Tareas**
de la aplicación showcase102.

![](./operacion/media/image120.png)

## Personalización

La página **Personalización** es una [Consola de
Procesamiento](#consolas-de-procesamiento) especial que permite al
usuario ejecutar las siguientes funciones:

- [Cambiar configuración](#cambiar-configuración)**:** cambiar su
  configuración personal, es decir, su página de inicio, tema de la
  interfaz gráfica, etc.

- [Cambiar contraseña](#cambiar-contraseña): cambiar su contraseña para
  acceder a la aplicación.

- [Cambiar/Agregar passkey](#cambiaragregar-passkey): cambiar o agregar
  passkeys que permitan la autenticación sin contraseña.

- [Cambiar 2FA](#cambiar-2fa): cambiar el método de autenticación de dos
  factores (2FA).

- [Cambiar correo](#cambiar-correo): cambiar la cuenta de correo
  electrónico que tiene registrada en la aplicación.

- [Cambiar correo cuenta Google](#cambiar-correo-cuenta-google): cambiar
  la cuenta de correo electrónico de la cuenta Google que tiene
  registrada en la aplicación.

- [Cambiar teléfonos](#cambiar-teléfonos): cambiar los números
  telefónicos que tiene registrados en la aplicación.

- [Cambiar calendario](#cambiar-calendario): cambiar el calendario que
  tiene registrado en la aplicación.

- [Cargar retrato](#cargar-retrato): Cargar un archivo de imagen
  (usualmente su retrato), para mostrar como imagen del botón en el
  [Encabezado de Página](#encabezado-de-página).

- [Recortar retrato](#recortar-retrato): Recortar la imagen previamente
  cargada.

- [Tomar retrato](#tomar-retrato): Tomar una fotografía (usualmente su
  retrato) utilizando la cámara de su computador, para mostrar como
  imagen del botón en el [Encabezado de Página](#encabezado-de-página).

### Cambiar configuración

Mediante la función **Cambiar configuración** el usuario puede modificar
su configuración personal.

Los parámetros de esta función son:

- **página de inicio:** especifica la página que se abre cuando el
  usuario inicia una nueva sesión de trabajo. Los valores posibles son:

  - <u>Predeterminada</u>: abre una página seleccionada por la
    aplicación. Si el usuario tiene notificaciones de tareas pendientes,
    ésta sería la página [Consulta de Tareas](#consulta-de-tareas); de
    lo contrario, la página [Menú de Inicio](#menú-de-inicio).

  - <u>Menú</u>: abre la página [Menú de Inicio](#menú-de-inicio).

  - <u>Favoritos</u>: abre la página [Favoritos](#favoritos).

  - <u>Tareas</u>: abre la página [Consulta de
    Tareas](#consulta-de-tareas).

  - <u>Página del menú</u>: abre la página que se especifica en el
    parámetro **página del menú**. Por lo general, esta sería una página
    generada que también se puede abrir desde el **Menú de Inicio** de
    la aplicación.

  - <u>Otra página</u>: abre la página que se especifica en el parámetro
    **otra página**. Por lo general, esta sería una página especial (no
    generada), que no se puede abrir desde el **Menú de Inicio** de la
    aplicación.

- **página del menú**: página del menú que se ha de utilizar como página
  de inicio; se debe especificar si página de inicio es <u>Página del
  menú</u>.

- **otra página**: página especial que se ha de utilizar como página de
  inicio; se debe especificar si página de inicio es <u>Otra página</u>.

- **tema**: especifica el tema de la interfaz. Un tema es una serie de
  elementos gráficos que modifican la apariencia externa de la
  aplicación. La lista de temas incluye al menos todos los temas
  *comunitarios* de la biblioteca de componentes
  ([PrimeFaces](https://es.wikipedia.org/wiki/PrimeFaces)), y podría
  incluir también algunos temas *premium*. Este parámetro solo está
  disponible cuando la aplicación fue generada con la opción de permitir
  cambiar el tema.

- **filas por página**: especifica el número inicial de filas por página
  en las [páginas de consulta y/o registro
  tabular](#páginas-de-presentación-tabular).

- **ayuda en línea**: especifica si se deben mostrar, o no, las
  descripciones de los campos en las [páginas de consulta y/o registro
  detallado](#páginas-de-presentación-forma) y en las [consolas de
  procesamiento](#consolas-de-procesamiento).

- **confirmar al descartar**: especifica si se debe confirmar, o no, al
  descartar los cambios realizados en las páginas de registro.

- **confirmar al finalizar la sesión**: especifica si se debe confirmar,
  o no, la finalización de la sesión de trabajo, al tocar o clicar el
  botón **Cerrar Sesión** de la [Barra de Botones de
  Acción](#barra-de-botones-de-acción).

- **mostrar inspector**: especifica si se debe mostrar, o no, el diálogo
  Inspector al abrir la página.

- **mostrar navegador**: especifica si se debe mostrar, o no, el diálogo
  Navegador al abrir la página.

La siguiente imagen muestra la página **Personalización** de la
aplicación showcase102 al seleccionar la función **Cambiar
configuración**.

![](./operacion/media/image121.png)

### Cambiar contraseña

Mediante la función **Cambiar contraseña** el usuario puede modificar su
contraseña para acceder a la aplicación. Esta función solo está
disponible cuando se utiliza el mecanismo de autenticación JDBC, el cual
utiliza las credenciales almacenadas en la base de datos de la
aplicación. Tal mecanismo es propio del módulo de Control de Acceso de
la plataforma **jee2**, y resulta muy útil para ambientes de desarrollo
y pruebas. En ambientes de producción normalmente se utiliza otro
mecanismo de autenticación, como LDAP.

Escriba su contraseña actual en el campo **contraseña** y luego escriba
su nueva contraseña dos veces, en los campos **nueva contraseña** y
**confirmación de la contraseña** Finalmente toque o clique el botón
**Procesar** de la [Barra de Botones de
Acción](#barra-de-botones-de-acción).

La siguiente imagen muestra la página **Personalización** de la
aplicación showcase102 al seleccionar la función **Cambiar contraseña**.

![](./operacion/media/image122.png)

### Cambiar/Agregar passkey

La función **Cambiar/Agregar passkey** permite a cada usuario agregar o
cambiar sus passkeys previamente agregadas. Esta función solo está
disponible cuando se utiliza el mecanismo de autenticación JDBC, el cual
utiliza las credenciales almacenadas en la base de datos de la
aplicación.

Las passkeys fortalecen la seguridad y agilizan el acceso mediante el
uso de biometría, como huella dactilar o reconocimiento facial, o el PIN
del dispositivo, eliminando así la necesidad de introducir contraseñas.

Para comenzar, escriba su contraseña actual en el campo **contraseña** y
un nombre descriptivo en el campo de **nombre del dispositivo** (por
ejemplo: "Laptop de la oficina" o "Móvil personal"); el nombre le
permitirá identificar fácilmente su passkey en el futuro. Luego toque o
clique el botón **Procesar** de la [Barra de Botones de
Acción](#barra-de-botones-de-acción).

Finalmente, el navegador muestra un cuadro de diálogo nativo del sistema
operativo donde deberá seguir las instrucciones visuales para vincular
su método de autenticación. Una vez completado este paso, recibirá una
confirmación de éxito y, a partir de ese momento, podrá iniciar sesión
de forma segura y simplificada con su passkey.

La siguiente imagen muestra la página **Personalización** de la
aplicación showcase102 al seleccionar la función **Cambiar/Agregar
passkey**.

![](./operacion/media/image123.png)

### Cambiar 2FA

Mediante la función **Cambiar 2FA** el usuario puede cambiar el método
de autenticación de dos factores (2FA) que tiene registrado en la
aplicación.

Seleccione una opción en el campo **método 2FA**. Las opciones posibles
son: **Ninguno**, **Correo Electrónico**, **Mensaje de Texto** y
**Autenticador de Google**. Dependiendo de la configuración de la
aplicación, solo algunas de las opciones estarán disponibles. Además,
para seleccionar **Correo Electrónico**, el usuario debe tener una
cuenta de correo electrónico registrada en la aplicación; para **Mensaje
de Texto**, un número de teléfono móvil. capaz de recibir mensajes SMS.
registrado en la aplicación; y para **Autenticador de Google**, un
dispositivo en el cual tenga instalada la aplicación [Google
Authenticator](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2&hl=es).
Después de seleccionar el método, toque o clique el botón **Procesar**
de la [Barra de Botones de Acción](#barra-de-botones-de-acción).
<u>Ocasionalmente se exigirá una prueba de presencia (verificación de
usuario) usando una passkey; en esas ocasiones, si no dispone de una
passkey no podrá ejecutar la operación</u>.

Al seleccionar **Autenticador de Google**, si la cuenta del usuario aún
no está inscrita en el Autenticador de Google, la aplicación mostrará un
código QR en la pantalla. Debe escanear ese código con Google
Authenticator en su dispositivo, lo que inscribe su cuenta mediante una
clave secreta. Luego, debe ingresar el código de 6 dígitos que aparece
en Google Authenticator para confirmar que la inscripción fue exitosa.
En caso de que sea necesario anular una inscripción previa, por ejemplo,
por pérdida de un dispositivo que no tenía la sincronización con su
Cuenta de Google activada, debe cambiar el método de autenticación a
**Ninguno**. Solo después de anular la anterior podrá realizar una nueva
inscripción.

La siguiente imagen muestra la página **Personalización** de la
aplicación showcase102 al seleccionar la función **Cambiar 2FA**.

![](./operacion/media/image124.png)

### Cambiar correo

Mediante la función **Cambiar correo** el usuario puede modificar la
cuenta de correo electrónico que tiene registrada en la aplicación.

Escriba su nuevo correo dos veces, en los campos **nuevo correo** y
**confirmación del correo**. Finalmente toque o clique el botón
**Procesar** de la [Barra de Botones de
Acción](#barra-de-botones-de-acción). <u>Ocasionalmente se exigirá una
prueba de presencia (verificación de usuario) usando una passkey; en
esas ocasiones, si no dispone de una passkey no podrá ejecutar la
operación</u>.

La siguiente imagen muestra la página **Personalización** de la
aplicación showcase102 al seleccionar la función **Cambiar correo**.

![](./operacion/media/image125.png)

### Cambiar correo cuenta Google

Mediante la función **Cambiar correo cuenta Google** el usuario puede
modificar la cuenta de correo electrónico de la cuenta Google que tiene
registrada en la aplicación. <u>Una vez registrada la cuenta, si la
aplicación está configurada para utilizar Google Sign-In (Acceso con
Google), el usuario podrá utilizar ese servicio para iniciar sesiones de
trabajo con su cuenta Google</u>.

Escriba su nuevo correo dos veces, en los campos **nuevo correo** y
**confirmación del correo**. Finalmente toque o clique el botón
**Procesar** de la [Barra de Botones de
Acción](#barra-de-botones-de-acción). <u>Ocasionalmente se exigirá una
prueba de presencia (verificación de usuario) usando una passkey; en
esas ocasiones, si no dispone de una passkey no podrá ejecutar la
operación</u>.

### Cambiar teléfonos

Mediante la función **Cambiar teléfonos** el usuario puede modificar los
números telefónicos que tiene registrados en la aplicación.

Escriba sus números telefónicos, en los campos **número WhatsApp** y
**número SMS**. Finalmente toque o clique el botón **Procesar** de la
[Barra de Botones de Acción](#barra-de-botones-de-acción).
<u>Ocasionalmente se exigirá una prueba de presencia (verificación de
usuario) usando una passkey; en esas ocasiones, si no dispone de una
passkey no podrá ejecutar la operación</u>.

La siguiente imagen muestra la página **Personalización** de la
aplicación showcase102 al seleccionar la función **Cambiar teléfonos**.

![](./operacion/media/image126.png)

### Cambiar calendario

Mediante la función **Cambiar calendario** el usuario puede modificar el
calendario que tiene registrado en la aplicación.

Toque o clique el botón **Buscar** del campo **calendario** para abrir
Google Calendar. En el lado izquierdo, ubique el calendario que desea
registrar. Coloque el puntero sobre el nombre del calendario y toque o
clique el menú de tres puntos. En el menú, seleccione **Configuración y
uso compartido**. En la página de configuración, desplácese hasta la
sección **Integrar calendario** y toque o clique el botón
**Personalizar**. Seleccione los elementos a mostrar, la vista
predeterminada, el primer día de la semana, el idioma y la zona horaria.
Copie el código que aparece en el cuadro **Incorporar código**. Regrese
a esta página y pegue el código copiado en el campo **calendario**.
Finalmente toque o clique el botón **Procesar** de la [Barra de Botones
de Acción](#barra-de-botones-de-acción).

La siguiente imagen muestra la página **Personalización** de la
aplicación showcase102 al seleccionar la función **Cambiar calendario**.

![](./operacion/media/image127.png)

### Cargar retrato

Mediante la función **Cargar retrato** el usuario puede cargar un
archivo de imagen para reemplazar el retrato que tiene registrado en la
aplicación.

Seleccione y cargue un archivo siguiendo las instrucciones que aparecen
en el campo **retrato**, y luego toque o clique el botón **Procesar** de
la [Barra de Botones de Acción](#barra-de-botones-de-acción).

La siguiente imagen muestra la página **Personalización** de la
aplicación showcase102 al seleccionar la función **Cargar retrato**.

![](./operacion/media/image128.png)

### Recortar retrato

Mediante la función **Recortar retrato** el usuario puede recortar el
retrato que tiene registrado en la aplicación.

Seleccione el área de la imagen en el campo **retrato**, y luego toque o
clique el botón **Recortar**. Finalmente, toque o clique el botón
**Procesar** de la [Barra de Botones de
Acción](#barra-de-botones-de-acción).

La siguiente imagen muestra la página **Personalización** de la
aplicación showcase102 al seleccionar la función **Recortar retrato**.

![](./operacion/media/image129.png)

### Tomar retrato

Mediante la función **Tomar retrato** el usuario puede tomar una
fotografía con la cámara de su dispositivo para reemplazar el retrato
que tiene registrado en la aplicación.

Primero toque o clique el botón **Fotografiar**. y luego en el botón
**Procesar** de la [Barra de Botones de
Acción](#barra-de-botones-de-acción).

La siguiente imagen muestra la página **Personalización** de la
aplicación showcase102 al seleccionar la función **Tomar retrato**.

![](./operacion/media/image130.png)

## Final de Sesión

La sesión de trabajo puede ser terminada voluntariamente por el usuario
o de manera automática por el servidor de aplicaciones. Para terminar la
sesión, el usuario debe tocar o clicar el botón **Finalizar** de la
[Barra de Botones de Acción](#barra-de-botones-de-acción). El servidor
de aplicaciones finaliza las sesiones de manera automática al cabo de un
intervalo de tiempo sin actividad. Este intervalo lo determina un
parámetro de configuración del servidor de aplicaciones, cuyo valor
predeterminado es de 30 minutos en Ambientes (*Stages*) de Desarrollo
(*Development*) y Prueba (*UnitTest*); y 5 minutos en ambientes de
Aceptación (*SystemTest*) y Producción (*Production*).

Cuando el usuario finaliza la sesión de trabajo, se abre la página
**Final de Sesión**.

La siguiente imagen muestra la página **Final de Sesión** de la
aplicación showcase102.

![](./operacion/media/image131.png)

# Servicios complementarios de la plataforma jee2

Los servicios complementarios incluyen la Gestión de Vistas y la Gestión
Filtros de Búsqueda. Esos servicios se utilizan para la realizar
consultas ad-hoc y para la generación de Archivos e Informes.

Las funciones de los servicios complementarios están incluidas en los
siguientes roles predefinidos:

- ProcesadorControlServicios.

- LectorControlServicios.

## Gestión de Vistas

La gestión de vistas incluye [páginas de
registro](#páginas-de-consulta-y-registro) para las siguientes
entidades:

- [Vistas](#vistas)

- [Columnas de Vistas](#columnas-de-vistas)

El acceso a las vistas y sus columnas es personalizado por propietario.
Esto significa que, a menos que reciba una autorización explícita, solo
podrá ver sus vistas y las vistas públicas. Por otra parte, si cuenta
con autorizaciones explícitas, también podrá ejecutar Los procesos de
negocio de la entidad **VistaFuncion**. El rol
**ProcesadorControlServicios** contiene las funciones correspondientes a
los procesos de negocio del servicio Gestión de Vistas.

### Vistas

La gestión de vistas incluye las siguientes [páginas de
registro](#páginas-de-consulta-y-registro) para la entidad
**VistaFuncion**, alias <u>Vistas</u>:

- [Registro de Vistas](#registro-de-vistas)

- [Registro detallado de Vistas](#registro-detallado-de-vistas)

Ambas páginas permiten agregar, editar y eliminar registros de la
entidad **VistaFuncion**. Por otra parte, la página [Procesamiento de
Vistas](#procesamiento-de-vistas) permite ejecutar todos los procesos de
negocio propios de la entidad.

Las principales propiedades de la entidad **VistaFuncion** son:

- **Código**: cadena de caracteres que identifica a la vista.

- **Nombre**: descripción corta de la vista.

- **Descripción**: descripción larga de la vista.

- **Propietario**: usuario propietario de la vista.

- **Remitente**: usuario que envió la copia de la vista.

- **Pública**: indicador de vista pública. Las vistas públicas pueden
  ser utilizadas por todos los usuarios autorizados a hacer consultas
  sobre la entidad de la vista. Las vistas públicas no pueden ser
  modificadas ni eliminadas.

- **Especial**: indicador de vista especial. Las vistas especiales se
  definen automáticamente a partir del modelo de la aplicación. Se
  generan como vistas públicas, pero pueden ser privatizadas. Las vistas
  especiales no pueden ser modificadas ni eliminadas.

- **Formato**: formato de página preconfigurado. Los formatos de página
  preconfigurados definen el tamaño del papel, la orientación
  (horizontal o vertical) y los márgenes del informe.

- **Ancho de página**: Ancho de la hoja de papel, expresado en pixeles.

- **Altura de página**: Altura de la hoja de papel, expresado en
  pixeles.

- **Margen superior**: Margen superior, expresado en pixeles.

- **Margen inferior**: Margen inferior, expresado en pixeles.

- **Margen izquierdo**: Margen izquierdo, expresado en pixeles.

- **Margen derecho**: Margen derecho, expresado en pixeles.

- **Ancho de impresión**: Ancho del área de impresión, expresado en
  pixeles; es igual a: **Ancho de página - Margen izquierdo - Margen
  derecho**.

- **Ancho del detalle**: Ancho del grupo de detalle, expresado en
  pixeles; es la suma del ancho de todos los campos del grupo.

- **Disponible en detalle**: Ancho disponible para campos en el grupo de
  detalle, expresado en pixeles; es igual a: **Ancho de impresión -
  Ancho del detalle**.

**Notas**:

- Una pulgada equivale a 72 pixeles.

- El valor de **Ancho de página**, **Altura de página**, **Margen
  superior**, **Margen inferior**, **Margen izquierdo** y **Margen
  derecho**, solo se puede especificar si **Formato** es
  **Personalizado**.

- Si el valor de **Ancho de página** es mayor que el valor de **Altura
  de página**, entonces el informe tendrá orientación horizontal; de lo
  contrario, orientación vertical.

- Si el valor de **Disponible en detalle** es negativo, significa que no
  hay suficiente espacio para mostrar todos los campos del detalle. Para
  incrementar el valor de **Disponible en detalle**:

  - Seleccione un formato de página preconfigurado con mayor tamaño de
    papel

  - Si **Formato** es **Personalizado**:

    - Aumente **Ancho de página**

    - Reduzca **Margen izquierdo** y/o **Margen derecho**

    - Reduzca el ancho de campos del detalle

Los procesos de negocio de la entidad **VistaFuncion** son:

- **Publicar**: convierte una vista privada en pública. Esta operación
  requiere de autorización explícita.

- **Privatizar**: convierte una vista pública en privada. Esta operación
  requiere de autorización explícita.

- **Enviar copia**: crea una copia privada de una de sus vistas para
  otro usuario. Esta operación requiere de autorización explícita.

#### Registro de Vistas

La página **Registro de Vistas** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **VistaFuncion**, alias <u>Vistas</u>.

La siguiente imagen muestra la página **Registro de Vistas** de la
aplicación showcase102.

![](./operacion/media/image132.png)

#### Registro detallado de Vistas

La página **Registro detallado de Vistas** es un [Detalle de
Registro](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **VistaFuncion**, alias <u>Vistas</u>.

La siguiente imagen muestra la página **Registro detallado de Vistas**
de la aplicación showcase102.

![](./operacion/media/image133.png)

#### Procesamiento de Vistas

La página **Procesamiento de Vistas** es una [Consola de
Procesamiento](#consolas-de-procesamiento) que trabaja con registros de
la entidad **VistaFuncion**, alias <u>Vistas</u>.

La siguiente imagen muestra la página **Procesamiento de Vistas** de la
aplicación showcase102.

![](./operacion/media/image134.png)

### Columnas de Vistas

La gestión de vistas incluye las siguientes [páginas de
registro](#páginas-de-consulta-y-registro) para la entidad
**VistaFuncionCol**, alias <u>Columnas de Vistas</u>:

- [Registro de Columnas de Vistas](#registro-de-columnas-de-vistas)

- [Registro detallado de Columnas de
  Vistas](#registro-detallado-de-columnas-de-vistas)

A estas páginas se accede desde el [menú de páginas
maestro/detalle](#_MENÚ_DE_PÁGINAS) de las páginas de [Vistas](#vistas).

Ambas páginas permiten agregar, editar y eliminar registros de la
entidad **VistaFuncionCol**.

Las principales propiedades de la entidad **VistaFuncionCol** son:

- **Vista**: vista a la que pertenece la columna.

- **Columna**: nombre de la propiedad de la entidad que corresponde a la
  columna.

- **Alias:** nombre asignado a la columna en el archivo generado.

- **Etiqueta:** etiqueta de la columna en los informes generados; si no
  se especifica una etiqueta entonces se utiliza la etiqueta
  predeterminada.

- **Secuencia**: posición relativa de la columna en el informe generado.

- **Agregación**: operador de agregación.

- **Grupo**: grupo al que pertenece la columna. Las columnas que
  pertenecen a un grupo se muestran en el correspondiente encabezado del
  informe.

- **Orden**: indica si la columna se utiliza, o no, para ordenar los
  resultados de la vista.

- **Ancho**: tamaño de la columna en el informe generado, expresado
  pixeles. Una pulgada equivale a 72 pixeles. Si es 0, entonces la
  columna no será visible.

#### Registro de Columnas de Vistas

La página **Registro de Columnas de Vistas** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **VistaFuncionCol**, alias <u>Columnas de Vistas</u>.

La siguiente imagen muestra la página **Registro de Columnas de Vistas**
de la aplicación showcase102.

![](./operacion/media/image135.png)

#### Registro detallado de Columnas de Vistas

La página **Registro detallado de Columnas de Vistas** es un [Detalle de
Registro](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **VistaFuncionCol**, alias <u>Columnas de Vistas</u>.

La siguiente imagen muestra la página **Registro detallado de Columnas
de Vistas** de la aplicación showcase102.

![](./operacion/media/image136.png)

## Gestión de Filtros de Búsqueda

La gestión de filtros de búsqueda incluye [páginas de
registro](#páginas-de-consulta-y-registro) para las siguientes
entidades:

- [Filtros de Búsqueda](#filtros-de-búsqueda)

- [Criterios de Filtros de Búsqueda](#criterios-de-filtros-de-búsqueda)

El acceso a los filtros y criterios de búsqueda es personalizado por
propietario. Esto significa que, a menos que reciba una autorización
explícita, solo podrá ver sus filtros y los filtros públicos. Por otra
parte, si cuenta con autorizaciones explícitas, también podrá ejecutar
Los procesos de negocio de la entidad **FiltroFuncion**. El rol
**ProcesadorControlServicios** contiene las funciones correspondientes a
los procesos de negocio del servicio Gestión de Filtros.

### Filtros de Búsqueda

La gestión de filtros de búsqueda incluye las siguientes [páginas de
registro](#páginas-de-consulta-y-registro) para la entidad
**FiltroFuncion**, alias <u>Filtros de Búsqueda</u>:

- [Registro de Filtros de Búsqueda](#registro-de-filtros-de-búsqueda)

- [Registro detallado de Filtros de
  Búsqueda](#registro-detallado-de-filtros-de-búsqueda)

Ambas páginas permiten agregar, editar y eliminar registros de la
entidad **FiltroFuncion**. Por otra parte, la página [Procesamiento de
Filtros de Búsqueda](#procesamiento-de-filtros-de-búsqueda) permite
ejecutar todos los procesos de negocio propios de la entidad.

Las principales propiedades de la entidad **FiltroFuncion** son:

- **Código**: cadena de caracteres que identifica al filtro.

- **Nombre**: descripción corta del filtro.

- **Descripción**: descripción larga del filtro.

- **Propietario**: usuario propietario el filtro.

- **Remitente**: usuario que envió la copia del filtro.

- **Público**: indicador de filtro público. Los filtros públicos pueden
  ser utilizados por todos los usuarios autorizados a hacer consultas
  sobre la entidad del filtro. Los filtros públicos no pueden ser
  modificados ni eliminados.

Los procesos de negocio de la entidad **FiltroFuncion** son:

- **Publicar**: convierte un filtro privado en público. Esta operación
  requiere de autorización explícita.

- **Privatizar**: convierte un filtro público en privado. Esta operación
  requiere de autorización explícita.

- **Enviar copia**: crea una copia privada de uno de sus filtros para
  otro usuario. Esta operación requiere de autorización explícita.

#### Registro de Filtros de Búsqueda

La página **Registro de Filtros de Búsqueda** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **FiltroFuncion**, alias <u>Filtros de Búsqueda</u>.

La siguiente imagen muestra la página **Registro de Filtros de
Búsqueda** de la aplicación showcase102.

![](./operacion/media/image137.png)

#### Registro detallado de Filtros de Búsqueda

La página **Registro detallado de Filtros de Búsqueda** es un [Detalle
de Registro](#páginas-de-presentación-forma) que trabaja con registros
de la entidad **FiltroFuncion**, alias <u>Filtros de Búsqueda</u>.

La siguiente imagen muestra la página **Registro detallado de Filtros de
Búsqueda** de la aplicación showcase102.

![](./operacion/media/image138.png)

#### Procesamiento de Filtros de Búsqueda

La página **Procesamiento de Filtros de Búsqueda** es una [Consola de
Procesamiento](#consolas-de-procesamiento) que trabaja con registros de
la entidad **FiltroFuncion**, alias <u>Filtros de Búsqueda</u>.

La siguiente imagen muestra la página **Procesamiento de Filtros de
Búsqueda** de la aplicación showcase102.

![](./operacion/media/image139.png)

### Criterios de Filtros de Búsqueda

La gestión de filtros de búsqueda incluye las siguientes [páginas de
registro](#páginas-de-consulta-y-registro) para la entidad
**FiltroFuncionPar**, alias <u>Criterios de Filtros de Búsqueda</u>:

- [Registro de Criterios de Filtro de
  Búsqueda](#registro-de-criterios-de-filtro-de-búsqueda)

- [Registro detallado de Criterios de Filtro de
  Búsqueda](#registro-detallado-de-criterios-de-filtro-de-búsqueda)

A estas páginas se accede desde el [menú de páginas
maestro/detalle](#_MENÚ_DE_PÁGINAS) de las páginas de [Filtros de
Búsqueda](#filtros-de-búsqueda).

Ambas páginas permiten agregar, editar y eliminar registros de la
entidad **FiltroFuncionPar**.

Las principales propiedades de la entidad **FiltroFuncionPar** son:

- **Filtro**: filtro al que pertenece el criterio.

- **Parámetro**: nombre de la propiedad de la entidad para la que se
  establece el filtro.

- **Operador**: operador de comparación.

- **Valor**: valor de la propiedad de la entidad para la que se
  establece el filtro. Algunos operadores de comparación como, por
  ejemplo, <u>Es nulo</u>, <u>Es verdadero</u> y <u>Es falso</u>, no
  necesitan (ni permiten) un valor, ya que el valor está implícito en el
  operador (<u>nulo</u>, <u>verdadero</u> y <u>falso</u>). Cuando la
  propiedad es una referencia a una entidad, el lugar de **Valor** se
  debe especificar el código de la entidad referenciada en la propiedad
  **Código**, que se explica más adelante. Para las propiedades de tipo
  de dato numérico, alfanumérico, fecha, hora y *timestamp* (fecha y
  hora) se debe especificar un valor cónsono con el tipo de dato de la
  propiedad. Las únicas excepciones a esta última regla son los
  **sumandos o sustraendos temporales** para propiedades de tipo fecha,
  hora y *timestamp*. En esos casos, al especificar el valor, en lugar
  de una fecha, una hora o un *timestamp*, se puede especificar un
  intervalo de tiempo para sumar o restar a la fecha actual (CURRENT
  DATE) o al *timestamp* actual (CURRENT TIMESTAMP). Los intervalos se
  representan mediante un número entero, positivo (sin signo) o negativo
  (precedido del signo menos), seguido por una letra que identifica la
  unidad de tiempo del intervalo. Las letras válidas son: **D** (días),
  **M** (meses), **A** (años), **Y** (años), **h** (horas), **m**
  (minutos), y **s** (segundos). Los intervalos definidos con letras
  mayúsculas (**D**, **M**, **A**, **Y**) se suman o restan (según el
  signo del número) a la fecha actual. Los intervalos definidos con
  letras minúsculas (**h**, **m**, **s**) se suman o restan (según el
  signo del número) al *timestamp* actual. Por ejemplo, el criterio de
  búsqueda **fecha de nacimiento** **es menor o igual** que **‑60A**,
  permite obtener las personas mayores de 60 años, ya que el valor
  **‑60A** equivale a la fecha actual menos 60 años.

#### Registro de Criterios de Filtro de Búsqueda

La página **Registro de Criterios de Filtro de Búsqueda** es una [Tabla
de Registro](#páginas-de-presentación-tabular) que trabaja con registros
de la entidad **FiltroFuncionPar**, alias <u>Criterios de Filtros de
Búsqueda</u>.

La siguiente imagen muestra la página **Registro de Criterios de Filtro
de Búsqueda** de la aplicación showcase102.

![](./operacion/media/image140.png)

#### Registro detallado de Criterios de Filtro de Búsqueda

La página **Registro detallado de Criterios de Filtro de Búsqueda** es
un [Detalle de Registro](#páginas-de-presentación-forma) que trabaja con
registros de la entidad **FiltroFuncionPar**, alias <u>Criterios de
Filtros de Búsqueda</u>.

La siguiente imagen muestra la página **Registro detallado de Criterio
de Filtros de Búsqueda** de la aplicación showcase102.

![](./operacion/media/image141.png)

# Módulos genéricos de la plataforma jee2

## Control de Acceso

El módulo de control de acceso permite establecer los permisos de cada
usuario para ejecutar las funciones de la aplicación. El módulo de
control de acceso de **jee2** se basa en el modelo de control de acceso
por roles, donde se asignan funciones (operaciones) y usuarios a roles,
y los permisos de un usuario son la suma de los permisos de los roles a
los que se ha asignado el usuario. Con **jee2** se extiende el modelo
para incorporar autorizaciones de lectura y/o escritura a nivel de
campos y también los esquemas de personalización, segmentación y
supervisión. La personalización consiste en definir un propietario para
una entidad y luego otorgar permisos para ejecutar una función solo
sobre los registros de la entidad que pertenezcan al usuario. La
segmentación consiste en definir conjuntos de segmentos para una entidad
y luego otorgar permisos para ejecutar una función solo sobre los
registros de la entidad que pertenezcan al conjunto seleccionado. Una
entidad puede estar personalizada y segmentada a la vez; y cuando se
segmenta mediante el propietario se obtiene el esquema de supervisión.
Utilizando ese esquema, un usuario se puede autorizar no solo a los
registros que le pertenecen, sino también a los que pertenecen a los
usuarios que supervisa, directa e indirectamente. Por otra parte, al
asignar una función a un rol se puede especificar si la función es o no
una tarea de los usuarios asignados al rol; esto permite diferenciar
quien puede y quien “puede y debe” ejecutar una función.

El módulo de control de acceso provee un mecanismo de autenticación que
incluye definición de reglas para validar contraseñas, autenticación de
dos fases (2FA, por las siglas en inglés de 2-Factor Authentication),
notificación de inicios de sesión exitosos y/o fallidos, monitoreo de
accesos anómalos y generación de mensajes de alerta y/o alarma para los
siguientes eventos: fallos al iniciar sesión o al verificar la
identidad, éxitos tras varios intentos fallidos, intentos de usuarios
inactivos o desconocidos. Alternativamente, también puede utilizar un
mecanismo de autenticación estándar, tal como LDAP.

El módulo de Control de Acceso incluye [consolas de
procesamiento](#consolas-de-procesamiento) y [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para las siguientes
entidades:

- Entidades de Operación

  - [Grupos de Usuarios](#grupos-de-usuarios)

  - [Conjuntos de Segmentos](#conjuntos-de-segmentos)

  - [Elementos de Conjuntos de
    Segmentos](#elementos-de-conjuntos-de-segmentos)

  - [Roles](#roles)

  - [Filtros por Rol](#filtros-por-rol)

  - [Funciones por Rol](#funciones-por-rol)

  - [Parámetros de Funciones por Rol](#parámetros-de-funciones-por-rol)

  - [Favoritos por Rol](#favoritos-por-rol)

  - [Páginas Especiales por Rol](#páginas-especiales-por-rol)

  - [Usuarios por Rol](#usuarios-por-rol)

  - [Vistas por Rol](#vistas-por-rol)

  - [Disociaciones por Rol](#disociaciones-por-rol)

  - [Usuarios](#usuarios)

  - [Roles por Usuario](#roles-por-usuario)

  - [Módulos por Usuario](#módulos-por-usuario)

- Entidades de Configuración

  - [Atributos Ajustables de la
    Aplicación](#atributos-ajustables-de-la-aplicación)

  - [Tipos de Accesos Anómalos](#tipos-de-accesos-anómalos)

  - [Asociaciones Usuario/Tipos de Accesos
    Anómalos](#asociaciones-usuariotipos-de-accesos-anómalos)

También incluye una página de consulta para las entidades [Accesos
Anómalos](#accesos-anómalos) y [Páginas
Especiales](#páginas-especiales-1).

Las funciones del módulo de Control de Acceso están incluidas en los
siguientes roles predefinidos:

- RegistradorControlAcceso.

- ProcesadorControlAcceso.

- LectorControlAcceso.

- ConfiguradorControlAcceso.

- GestorControlAcceso.

### Grupos de Usuarios

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**GrupoUsuario**, alias <u>Grupos de Usuarios</u>. Dado que la única
diferencia entre las páginas de consulta y las de registro es que las
primeras trabajan en modalidad **Solo Lectura** y las segundas en
modalidad **Lectura y Escritura**, en este documento solo se ilustran
las páginas de registro. Estas son:

- [Registro de Grupos de Usuarios](#registro-de-grupos-de-usuarios)

- [Registro detallado de Grupos de
  Usuarios](#registro-detallado-de-grupos-de-usuarios)

- [Registro jerárquico de Grupos de
  Usuarios](#registro-jerárquico-de-grupos-de-usuarios)

Ambas páginas permiten agregar, editar y eliminar registros de la
entidad **GrupoUsuario**.

Las principales propiedades de la entidad **GrupoUsuario** son:

- **Código**: cadena de caracteres que identifica al grupo.

- **Nombre**: descripción corta del grupo.

- **Contenedor**: grupo al que pertenece el grupo.

- **Grupo Especial**: grupo definido por el diseñador. Los grupos
  especiales no pueden ser modificados o eliminados por un usuario, ni
  siquiera por uno designado como súper-usuario.

#### Registro de Grupos de Usuarios

La página **Registro de Grupos de Usuarios** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **GrupoUsuario**, alias <u>Grupos de Usuarios</u>.

La siguiente imagen muestra la página **Registro de Grupos de Usuarios**
de la aplicación showcase102.

![](./operacion/media/image142.png)

#### Registro detallado de Grupos de Usuarios

La página **Registro detallado de Grupos de Usuarios** es un [Detalle de
Registro](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **GrupoUsuario**, alias <u>Grupos de Usuarios</u>.

La siguiente imagen muestra la página **Registro detallado de Grupos de
Usuarios** de la aplicación showcase102.

![](./operacion/media/image143.png)

#### Registro jerárquico de Grupos de Usuarios

La página **Registro jerárquico de Grupos de Usuarios** es un [Árbol de
Registro](#páginas-de-presentación-árbol) que trabaja con registros de
la entidad **GrupoUsuario**, alias <u>Grupos de Usuarios</u>.

La siguiente imagen muestra la página **Registro jerárquico de Grupos de
Usuarios** de la aplicación showcase102.

![](./operacion/media/image144.png)

### Conjuntos de Segmentos

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**ConjuntoSegmento**, alias <u>Conjuntos de Segmentos</u>. Dado que la
única diferencia entre las páginas de consulta y las de registro es que
las primeras trabajan en modalidad **Solo Lectura** y las segundas en
modalidad **Lectura y Escritura**, en este documento solo se ilustran
las páginas de registro. Estas son:

- [Registro de Conjuntos de
  Segmentos](#registro-de-conjuntos-de-segmentos)

- [Registro detallado de Conjuntos de
  Segmentos](#registro-detallado-de-conjuntos-de-segmentos)

Ambas páginas permiten agregar, editar y eliminar registros de la
entidad **ConjuntoSegmento**. Por otra parte, la página [Procesamiento
de Conjuntos de Segmentos](#procesamiento-de-conjuntos-de-segmentos)
permite ejecutar todos los procesos de negocio propios de la entidad.

Las principales propiedades de la entidad **ConjuntoSegmento** son:

- **Código**: cadena de caracteres que identifica al conjunto.

- **Nombre**: descripción corta del conjunto.

- **Descripción**: descripción larga del conjunto.

- **Clase**: clase de los elementos del conjunto.

- **Clase Fabricador**: vea la descripción en la sección [Fabricadores
  de Conjuntos de Segmentos](#fabricadores-de-conjuntos-de-segmentos).

- **Conjunto Especial**: conjunto definido por el diseñador. Los
  conjuntos especiales no pueden ser modificados o eliminados por un
  usuario, ni siquiera por uno designado como súper-usuario.

- **Grupo**: grupo al que pertenece el conjunto. El grupo es la
  propiedad segmento de la entidad, lo que permite otorgar permisos solo
  sobre conjuntos que pertenezcan un grupo determinado.

El único proceso de negocio de la entidad **ConjuntoSegmento** es:

- **Copiar**: copia un conjunto con otro código y nombre; la copia
  incluye los elementos del conjunto original.

#### Registro de Conjuntos de Segmentos

La página **Registro de Conjuntos de Segmentos** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **ConjuntoSegmento**, alias <u>Conjuntos de Segmentos</u>.

La siguiente imagen muestra la página **Registro de Conjuntos de
Segmentos** de la aplicación showcase102.

![](./operacion/media/image145.png)

#### Registro detallado de Conjuntos de Segmentos

La página **Registro detallado de Conjuntos de Segmentos** es un
[Detalle de Registro](#páginas-de-presentación-forma) que trabaja con
registros de la entidad **ConjuntoSegmento**, alias <u>Conjuntos de
Segmentos</u>.

La siguiente imagen muestra la página **Registro detallado de Conjuntos
de Segmentos** de la aplicación showcase102.

![](./operacion/media/image146.png)

#### Procesamiento de Conjuntos de Segmentos

La página **Procesamiento de Conjuntos de Segmentos** es una [Consola de
Procesamiento](#consolas-de-procesamiento) que trabaja con
procesamientos de la entidad **ConjuntoSegmento**, alias <u>Conjuntos de
Segmentos</u>.

La siguiente imagen muestra la página **Procesamiento de Conjuntos de
Segmentos** de la aplicación showcase102.

![](./operacion/media/image147.png)

### Elementos de Conjuntos de Segmentos

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**ElementoSegmento**, alias <u>Elementos de Conjuntos de Segmentos</u>,
una página de cada modalidad. Dado que la única diferencia entre la
página de consulta y la de registro es que la primera trabaja en
modalidad **Solo Lectura** y la segunda en modalidad **Lectura y
Escritura**, en este documento solo se ilustra la página de registro.
Esta es:

- [Registro de Elementos del Conjunto de
  Segmentos](#registro-de-elementos-del-conjunto-de-segmentos)

A esta página se accede desde el [menú de páginas
maestro/detalle](#_MENÚ_DE_PÁGINAS) de las páginas de [Conjuntos de
Segmentos](#conjuntos-de-segmentos).

La página permite agregar, editar y eliminar registros de la entidad
**ElementoSegmento**.

Las principales propiedades de la entidad **ElementoSegmento** son:

- **Conjunto**: conjunto al que pertenece el segmento.

- **Segmento**: entidad de la clase especificada en la propiedad
  **Clase** del [Conjunto de Segmentos](#conjuntos-de-segmentos) que
  corresponde al elemento.

#### Registro de Elementos del Conjunto de Segmentos

La página **Registro de Elementos del Conjunto de Segmentos** es una
[Tabla de Registro](#páginas-de-presentación-tabular) que trabaja con
registros de la entidad **ElementoSegmento**, alias <u>Elementos de
Conjuntos de Segmentos</u>.

La siguiente imagen muestra la página **Registro de Elementos del
Conjunto de Segmentos** de la aplicación showcase102.

![](./operacion/media/image148.png)

### Fabricadores de Conjuntos de Segmentos

Utilizando las páginas de registro de Conjuntos de Segmentos y Elementos
de Conjuntos de Segmentos descritas anteriormente, el usuario puede
definir tales conjuntos, indicando explícitamente cada uno de los
segmentos que los integran. Para definir conjuntos cuyos segmentos se
determinen de manera dinámica (en tiempo de ejecución), se debe
especificar la propiedad **Clase Fabricador** al definir el conjunto.
Los fabricadores son los componentes de la aplicación que sirven para
determinar los segmentos autorizados al usuario actual.

Toda aplicación generada con la plataforma **jee2** dispone al menos de
los siguientes conjuntos predefinidos que utilizan fabricadores.

#### Fabricadores de conjuntos de usuarios

- `UsuariosSupervisados`: conjunto de los usuarios supervisados, directa
  e indirectamente, por el usuario actual. Este conjunto incluye todos
  los niveles de usuarios supervisados indirectamente y también incluye
  al usuario actual.

- `UsuariosSupervisadosDirectamente`: conjunto de los usuarios
  supervisados directamente por el usuario actual. Este conjunto también
  incluye al usuario actual.

- `UsuariosSupervisadosIndirectamente`: conjunto de los usuarios
  supervisados, directa e indirectamente, por el usuario actual, pero
  solo hasta el primer nivel de usuarios supervisados indirectamente.
  Este conjunto también incluye al usuario actual.

- `UsuariosSupervisadosSinIncluirSupervisor`: conjunto de los usuarios
  supervisados, directa e indirectamente, por el usuario actual. Este
  conjunto incluye todos los niveles de usuarios supervisados
  indirectamente pero no incluye al usuario actual.

- `UsuariosSupervisadosDirectamenteSinIncluirSupervisor`: conjunto de
  los usuarios supervisados directamente por el usuario actual. Este
  conjunto no incluye al usuario actual.

- `UsuariosSupervisadosIndirectamenteSinIncluirSupervisor`: conjunto de
  los usuarios supervisados, directa e indirectamente, por el usuario
  actual, pero solo hasta el primer nivel de usuarios supervisados
  indirectamente. Este conjunto no incluye al usuario actual.

- `UsuariosUsuarioActual`: conjunto unitario que contiene solo el
  usuario actual.

- `UsuariosUsuarioOperacionesCalendarizadas`: conjunto unitario que
  contiene solo el usuario que utiliza la aplicación para ejecutar
  procesos calendarizados.

#### Fabricadores de conjuntos de grupos de usuarios

- `GrupoDelUsuarioActual`: conjunto unitario que contiene solo el grupo
  al que pertenece el usuario actual.

- `GrupoDelUsuarioActualConSusSubgrupos`: conjunto que incluye el grupo
  al que pertenece el usuario actual y todos sus subgrupos directos o
  indirectos (subgrupos de los subgrupos).

- `GrupoDelUsuarioActualConSusSubgruposDirectos`: conjunto que incluye
  el grupo al que pertenece el usuario actual y todos sus subgrupos
  directos.

- `SubgruposDelGrupoDelUsuarioActual`: conjunto que incluye todos los
  subgrupos directos o indirectos (subgrupos de los subgrupos) del grupo
  al que pertenece el usuario actual. Este conjunto no incluye el grupo
  al que pertenece el usuario actual.

- `SubgruposDirectosDelGrupoDelUsuarioActual`: conjunto que incluye
  todos los subgrupos directos del grupo al que pertenece el usuario
  actual. Este conjunto no incluye el grupo al que pertenece el usuario
  actual.

- `GruposDelConjuntoConSusSubgrupos`: conjunto que incluye todos los
  grupos definidos como elementos del conjunto, y todos los subgrupos
  directos o indirectos (subgrupos de los subgrupos) de esos grupos.

- `GruposDelConjuntoConSusSubgruposDirectos`: conjunto que incluye todos
  los grupos definidos como elementos del conjunto, y todos los
  subgrupos directos de esos grupos.

### Roles

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) y una [consola de
procesamiento](#consolas-de-procesamiento) para la entidad **Rol**. Dado
que la única diferencia entre las páginas de consulta y las de registro
es que las primeras trabajan en modalidad **Solo Lectura** y las
segundas en modalidad **Lectura y Escritura**, en este documento solo se
ilustran las páginas de registro. Estas son:

- [Registro de Roles](#registro-de-roles)

- [Registro detallado de Roles](#registro-detallado-de-roles)

Estas páginas permiten, además de agregar, editar y eliminar registros
de la entidad **Rol**, ejecutar algunos de los procesos de negocio de la
entidad. Por otra parte, la página [Procesamiento de
Roles](#procesamiento-de-roles) permite ejecutar todos los procesos de
negocio propios de la entidad.

Las principales propiedades de la entidad **Rol** son:

- **Código**: cadena de caracteres que identifica al rol.

- **Nombre**: descripción corta del rol.

- **Descripción**: descripción larga del rol.

- **Súper**: indicador de súper-rol. Estos son:

  - **Súper Gestor**: rol que permite ejecutar todas las operaciones de
    la aplicación.

  - **Súper Lector**: rol que permite ejecutar todas las operaciones de
    consulta de la aplicación.

- **Especial**: indicador de rol especial. Además de los súper-roles,
  solo existe otro rol especial:

  - **Operador**: rol que permite ejecutar todas las operaciones
    públicas de la aplicación. Todo usuario autorizado a ejecutar la
    aplicación recibe, automáticamente, el rol **Operador**.

- **Tipo**: tipo de rol. Al generar la aplicación, se crean
  automáticamente los roles especiales y también un conjunto de roles
  por cada módulo de la aplicación. Esto se hace para facilitar la
  administración del acceso a las operaciones. Los roles especiales y
  los roles predefinidos por módulo son **roles protegidos** y no pueden
  ser modificados o eliminados por un usuario, ni siquiera por uno
  designado como súper-usuario. Los roles protegidos son tipificados
  mediante la propiedad **Tipo**. Los tipos de rol son:

  - **Operador**: rol que permite ejecutar todas las operaciones
    públicas del módulo o de la aplicación, cuando se trata de un rol
    especial.

  - **Registrador**: rol que permite ejecutar todas las operaciones de
    consulta y registro (agregar, modificar y eliminar) de las
    [entidades de operación](#entidades-de-operación).

  - **Procesador**: rol que permite ejecutar todas las operaciones de
    negocio del módulo.

  - **Lector**: rol que permite ejecutar todas las operaciones de
    lectura del módulo o de la aplicación, cuando se trata de un rol
    especial.

  - **Configurador**: rol que permite ejecutar todas las operaciones de
    consulta y registro (agregar, modificar y eliminar) de las
    [entidades de configuración](#entidades-de-configuración) del
    módulo.

  - **Gestor**: rol que permite ejecutar todas las operaciones del
    módulo o de la aplicación, cuando se trata de un rol especial.

- **Grupo**: grupo al que pertenece el rol. El grupo es la propiedad
  segmento de la entidad, lo que permite otorgar permisos solo sobre
  roles que pertenezcan un grupo determinado.

Los procesos de negocio de la entidad **Rol** son:

- **Copiar**: copia un rol con otro código y nombre; la copia incluye
  los filtros, funciones y favoritos asociados al rol original, pero no
  los usuarios.

- **Modificar conjunto**: modifica el conjunto de segmentos de las
  funciones asociadas al rol.

- **Propagar favoritos**: produce una copia de los favoritos asociados
  al rol para cada usuario asociado al rol. Cuando se asocia un usuario
  a un rol, el usuario recibe una copia de todos los favoritos asociados
  al rol hasta ese momento. La función **Propagar favoritos** produce
  las copias de los favoritos agregados después de asociar el usuario al
  rol.

- **Propagar filtros**: produce una copia de los filtros asociados al
  rol para cada usuario asociado al rol. Cuando se asocia un usuario a
  un rol, el usuario recibe una copia de todos los filtros asociados al
  rol hasta ese momento. La función **Propagar filtros** produce las
  copias de los filtros agregados después de asociar el usuario al rol.

- **Propagar vistas**: produce una copia de las vistas asociadas al rol
  para cada usuario asociado al rol. Cuando se asocia un usuario a un
  rol, el usuario recibe una copia de todas las vistas asociadas al rol
  hasta ese momento. La función **Propagar vistas** produce las copias
  de las vistas agregadas después de asociar el usuario al rol.

#### Registro de Roles

La página **Registro de Roles** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **Rol**.

La siguiente imagen muestra la página **Registro de Roles** de la
aplicación showcase102.

![](./operacion/media/image149.png)

#### Registro detallado de Roles

La página **Registro detallado de Roles** es un [Detalle de
Registro](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **Rol**.

La siguiente imagen muestra la página **Registro detallado de Roles** de
la aplicación showcase102.

![](./operacion/media/image150.png)

#### Procesamiento de Roles

La página **Procesamiento de Roles** es una [Consola de
Procesamiento](#consolas-de-procesamiento) que trabaja con registros de
la entidad **Rol**.

La siguiente imagen muestra la página **Procesamiento de Roles** de la
aplicación showcase102.

![](./operacion/media/image151.png)

### Filtros por Rol

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolFiltroFuncion**, alias <u>Filtros por Rol</u>, una página de cada
modalidad. Dado que la única diferencia entre la página de consulta y la
de registro es que la primera trabaja en modalidad **Solo Lectura** y la
segunda en modalidad **Lectura y Escritura**, en este documento solo se
ilustra la página de registro. Esta es:

- [Registro de Filtros por Rol](#registro-de-filtros-por-rol)

A esta página se accede desde el [menú de páginas
maestro/detalle](#_MENÚ_DE_PÁGINAS) de las páginas de [Roles](#roles).

La página permite agregar, editar y eliminar registros de la entidad
**RolFiltroFuncion**.

Las principales propiedades de la entidad **RolFiltroFuncion** son:

- **Rol**: rol al que se asocia el filtro.

- **Filtro**: filtro que se asocia al rol.

#### Registro de Filtros por Rol

La página **Registro de Filtros por Rol** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **RolFiltroFuncion**, alias <u>Filtros por Rol</u>.

La siguiente imagen muestra la página **Registro de Filtros por Rol** de
la aplicación showcase102.

![](./operacion/media/image152.png)

### Funciones por Rol

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolFuncion**, alias <u>Funciones por Rol</u>, una página de cada
modalidad. Dado que la única diferencia entre la página de consulta y la
de registro es que la primera trabaja en modalidad **Solo Lectura** y la
segunda en modalidad **Lectura y Escritura**, en este documento solo se
ilustra la página de registro. Esta es:

- [Registro de Funciones por Rol](#registro-de-funciones-por-rol)

A esta página se accede desde el [menú de páginas
maestro/detalle](#_MENÚ_DE_PÁGINAS) de las páginas de [Roles](#roles).

La página permite agregar, editar y eliminar registros de la entidad
**RolFuncion**. Cada registro corresponde a un permiso otorgado para
ejecutar una función.

Las principales propiedades de la entidad **RolFuncion** son:

- **Rol**: rol al que se asocia la función.

- **Función**: función que se asocia al rol.

- **Conjunto**: conjunto de segmentos sobre el que se autoriza el uso de
  la función. Solo aplica a funciones de entidades que tienen una
  propiedad *segmento*.

- **Acceso Personalizado**: indicador de acceso personalizado. Solo
  aplica a funciones de entidades que tienen una propiedad
  *propietario*.

- **Tarea**: indicador de tarea; permite diferenciar quien puede y quien
  “puede y debe” ejecutar una función. Solo aplica si la función
  corresponde a un proceso de negocio.

El módulo de Control de Acceso ofrece los siguientes esquemas para
administrar los permisos de ejecución de las funciones de la aplicación:

- **Personalización**: aplica a funciones de entidades que tienen una
  propiedad *propietario*, cuyo valor identifica el usuario al que
  pertenece cada instancia (registro) de la entidad; a tales funciones
  se les denomina *personalizables*. Este esquema permite autorizar
  funciones sobre todas las instancias de la entidad o solo sobre
  aquellas que pertenecen al usuario. Las instancias que no tienen
  propietario asignado se consideran *públicas* (accesibles por todos
  los usuarios). Si la función está definida como <u>estrictamente
  personalizada</u> solamente se puede autorizar con acceso
  personalizado, es decir, sobre las instancias de la entidad que
  pertenecen al usuario.

- **Segmentación**: aplica a funciones de entidades que tienen una
  propiedad *segmento*, cuyo valor identifica el segmento (subconjunto)
  al que pertenece cada instancia de la entidad; a tales funciones se
  les denomina *segmentables*. Este esquema permite autorizar funciones
  sobre todas las instancias de la entidad o solo sobre las instancias
  de la entidad que pertenecen a uno o más conjuntos de segmentos. Las
  instancias que no tienen segmento asignado se consideran *públicas*
  (accesibles por todos los usuarios).

- **Supervisión**: aplica a funciones de entidades que tienen una
  propiedad que es a la vez *propietario* y *segmento*; a tales
  funciones se les denomina *supervisables*. Este esquema permite
  autorizar funciones sobre todas las instancias de la entidad o solo
  sobre las instancias de la entidad que pertenecen al usuario o a los
  usuarios que dependen directa y/o indirectamente del usuario; esto se
  cumple siempre y cuando la función no esté definida como estrictamente
  personalizada. Las instancias que no tienen propietario asignado se
  consideran *públicas* (accesibles por todos los usuarios).

- **Personalización/Segmentación**: aplica a funciones de entidades que
  tienen una propiedad *propietario* y una propiedad *segmento*, que son
  diferentes; a tales funciones se les denomina
  *personalizables/segmentables*. Este esquema permite autorizar
  funciones sobre todas las instancias de la entidad o solo sobre las
  instancias de la entidad que pertenecen al usuario y, simultáneamente,
  a uno o más conjuntos de segmentos; esto se cumple siempre y cuando la
  función no esté definida como estrictamente personalizada. Las
  instancias que no tienen propietario ni segmento asignado se
  consideran *públicas* (accesibles por todos los usuarios).

Por otra parte, las funciones de la aplicación pueden ser de acceso
<u>privado</u>, <u>público</u>, <u>protegido</u> o <u>restringido</u>.
Las funciones con acceso <u>privado</u> no pueden ser ejecutadas
directamente por los usuarios del sistema. Son ejecutadas solo por otras
funciones, a través de la Interfaz de Programación (API). Las funciones
con acceso <u>público</u>, <u>protegido</u> y <u>restringido</u> si
pueden ser ejecutadas directamente por los usuarios del sistema, a
través de la Interfaz de Usuario (UI). Las funciones con acceso
<u>público</u> pueden ser ejecutadas por todos los usuarios del sistema
sobre todas las instancias de la entidad, aun cuando no tengan
autorización explícita para ello. Las funciones con acceso
<u>protegido</u> pueden ser ejecutadas por usuarios designados como
súper-usuario o por usuarios explícitamente autorizados. Al igual que
las funciones con acceso protegido, las funciones con acceso
<u>restringido</u> pueden ser ejecutadas por usuarios designados como
súper-usuario o por usuarios explícitamente autorizados; pero, a
diferencia de las funciones con acceso protegido, las funciones
*personalizables*, *supervisables* y *personalizables/segmentables* con
acceso restringido, también pueden ser ejecutadas por usuarios que no
tengan autorización explícita: las *personalizables* y
*personalizables/segmentables*, sobre las instancias de la entidad que
sean propiedad del usuario; y las *supervisables*, sobre las instancias
de la entidad que sean propiedad del usuario o de alguno de sus usuarios
supervisados directamente.

La siguiente tabla muestra los permisos otorgados para cada combinación
de esquema, conjunto y acceso personalizado.

<table style="width:97%;" data-custom-style="Tablaconcuadrcula">
<colgroup>
<col style="width: 18%" />
<col style="width: 12%" />
<col style="width: 18%" />
<col style="width: 48%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Esquema</strong></th>
<th style="text-align: center;"><strong>Con Conjunto</strong></th>
<th style="text-align: center;"><strong>Con Acceso<br />
Personalizado</strong></th>
<th style="text-align: left;"><strong>Instancias (registros)
autorizadas</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="2" style="text-align: center;">Personalización</td>
<td rowspan="2" style="text-align: center;">No aplica</td>
<td style="text-align: center;">Sí</td>
<td style="text-align: left;">Públicas o propias del usuario</td>
</tr>
<tr>
<td style="text-align: center;">No</td>
<td style="text-align: left;">Todas</td>
</tr>
<tr>
<td rowspan="2" style="text-align: center;">Segmentación</td>
<td style="text-align: center;">Sí</td>
<td rowspan="2" style="text-align: center;">No aplica</td>
<td style="text-align: left;">Públicas o de algún segmento del
conjunto</td>
</tr>
<tr>
<td style="text-align: center;">No</td>
<td style="text-align: left;">Todas</td>
</tr>
<tr>
<td rowspan="3" style="text-align: center;">Supervisión<br />
(propietario y segmento son la misma propiedad)</td>
<td style="text-align: center;">Si</td>
<td style="text-align: center;">No aplica</td>
<td style="text-align: left;">Públicas o de algún segmento del
conjunto</td>
</tr>
<tr>
<td rowspan="2" style="text-align: center;">No</td>
<td style="text-align: center;">Sí</td>
<td style="text-align: left;">Públicas o propias del usuario o de sus
usuarios supervisados, directa e indirectamente</td>
</tr>
<tr>
<td style="text-align: center;">No</td>
<td style="text-align: left;">Todas</td>
</tr>
<tr>
<td rowspan="4" style="text-align: center;"><p>Personalización<br />
y</p>
<p>Segmentación<br />
(propietario y segmento son propiedades diferentes)</p></td>
<td rowspan="2" style="text-align: center;">Sí</td>
<td style="text-align: center;">Si</td>
<td style="text-align: left;">Públicas o propias del usuario que
pertenezcan a algún segmento del conjunto</td>
</tr>
<tr>
<td style="text-align: center;">No</td>
<td style="text-align: left;">Públicas o que pertenezcan a algún
segmento del conjunto (de cualquier usuario)</td>
</tr>
<tr>
<td rowspan="2" style="text-align: center;">No</td>
<td style="text-align: center;">Sí</td>
<td style="text-align: left;">Públicas o propias del usuario (de
cualquier segmento)</td>
</tr>
<tr>
<td style="text-align: center;">No</td>
<td style="text-align: left;">Todas</td>
</tr>
</tbody>
</table>

#### Autorizaciones implícitas de las funciones restringidas

Como se mencionó anteriormente, en los esquemas <u>personalización</u> y
<u>personalización/segmentación</u>, las funciones restringidas sin
autorización explicita, tienen autorización implícita sobre los
registros propios del usuario; y en el esquema <u>supervisión</u>, sobre
registros propios del usuario y de sus usuarios supervisados
directamente.

#### Suma de autorizaciones

El módulo de control de acceso de **jee2** se basa en el modelo de
control de acceso por roles, donde se asignan funciones (operaciones) y
usuarios a roles, y los permisos de un usuario son la suma de los
permisos de los roles a los que se ha asignado el usuario. La suma se
lleva a cabo de la siguiente manera:

- **Funciones Personalizables**: sí un usuario solo recibe
  autorizaciones con acceso personalizado para una función
  personalizable, podrá ejecutar esa función solo sobre las instancias
  (registros) que le pertenezcan; y, si recibe al menos una autorización
  sin acceso personalizado, podrá ejecutarla sobre las instancias de
  cualquier usuario.

- **Funciones Segmentables**: sí un usuario solo recibe autorizaciones
  con conjunto de segmentos para una función segmentable, podrá ejecutar
  esa función solo sobre la unión de esos conjuntos, es decir, solo
  sobre las instancias (registros) que pertenezcan a algún segmento
  (elemento) de cualquiera de esos conjuntos; y, si recibe al menos una
  autorización sin conjunto, podrá ejecutarla sobre las instancias de
  cualquier segmento.

- **Funciones Supervisables (propietario y segmento son la misma
  propiedad)**: sí un usuario solo recibe autorizaciones con conjunto de
  segmentos para una función supervisable, podrá ejecutar esa función
  solo sobre la unión de esos conjuntos, es decir, solo sobre las
  instancias (registros) que pertenezcan a algún usuario (elemento) de
  cualquiera de esos conjuntos; una autorización sin conjunto y con
  acceso personalizado, le permitirá ejecutarla sobre las instancias que
  le pertenezcan a él o a cualquiera de sus usuarios supervisados,
  directa e indirectamente; y, si recibe al menos una autorización sin
  conjunto y sin acceso personalizado, podrá ejecutarla sobre las
  instancias de cualquier usuario.

- **Funciones Personalizables/Segmentables (propietario y segmento son
  propiedades diferentes)**: sí un usuario solo recibe autorizaciones
  con acceso personalizado para una función personalizable/segmentable,
  podrá ejecutar esa función solo sobre las instancias (registros) que
  le pertenezcan; y, si recibe al menos una autorización sin acceso
  personalizado, podrá ejecutarla sobre las instancias de cualquier
  usuario. Por otra parte, sí un usuario recibe varias autorizaciones
  con conjunto de segmentos para una función personalizable/segmentable,
  podrá ejecutar esa función sobre la unión de esos conjuntos, es decir,
  sobre las instancias (registros) que pertenezcan a algún segmento
  (elemento) de cualquiera de esos conjuntos; y, si recibe al menos una
  autorización sin conjunto, podrá ejecutarla sobre las instancias de
  cualquier segmento. Por lo tanto, si todas las autorizaciones que
  recibe son con acceso personalizado y con conjunto, el usuario podrá
  ejecutar esa función solo sobre las instancias que le pertenezcan y
  que, además, pertenezcan a algún segmento (elemento) de alguno de los
  conjuntos autorizados; y a menos que todas las autorizaciones que
  reciba sean con acceso personalizado y con conjunto, el usuario podrá
  ejecutar la función sobre cualquier instancia de la entidad.

#### Registro de Funciones por Rol

La página **Registro de Funciones por Rol** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **RolFiltroFuncion**, alias <u>Funciones por Rol</u>.

La siguiente imagen muestra la página **Registro de Funciones por Rol**
de la aplicación showcase102.

![](./operacion/media/image153.png)

### Parámetros de Funciones Por Rol

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolFuncionPar**, alias <u>Parámetros de Funciones por Rol</u>, una
página de cada modalidad. Dado que la única diferencia entre la página
de consulta y la de registro es que la primera trabaja en modalidad
**Solo Lectura** y la segunda en modalidad **Lectura y Escritura**, en
este documento solo se ilustra la página de registro. Esta es:

- [Registro de Parámetros de Funciones por
  Rol](#registro-de-parámetros-de-funciones-por-rol)

A esta página se accede desde el [menú de páginas
maestro/detalle](#_MENÚ_DE_PÁGINAS) de las páginas de [Funciones por
Rol](#funciones-por-rol).

La página permite agregar, editar y eliminar registros de la entidad
**RolFuncionPar**.

Las principales propiedades de la entidad **RolFuncionPar** son:

- **Rol/Función**: asociación de rol y función.

- **Parámetro**: parámetro de la función de la asociación. No todos los
  parámetros de la función necesitan ser autorizados; solo aquellos que
  son de acceso restringido. Los parámetros de acceso restringido de
  funciones de consulta (select) deben estar autorizados para poder
  utilizarlos en filtros y visualizarlos en las páginas de consulta y
  registro. Los parámetros de acceso restringido de funciones de
  registro (insert, update) deben estar autorizados para poder
  utilizarlos al agregar y editar entidades en las páginas de registro.

#### Registro de Parámetros de Funciones por Rol

La página **Registro de Parámetros de Funciones por Rol** es una [Tabla
de Registro](#páginas-de-presentación-tabular) que trabaja con registros
de la entidad **RolFuncionPar**, alias <u>Parámetros de Funciones por
Rol</u>.

La siguiente imagen muestra la página **Registro de Parámetros de
Funciones por Rol** de la aplicación showcase102.

![](./operacion/media/image154.png)

### Favoritos por Rol

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolPagina**, alias <u>Favoritos por Rol</u>, una página de cada
modalidad. Dado que la única diferencia entre la página de consulta y la
de registro es que la primera trabaja en modalidad **Solo Lectura** y la
segunda en modalidad **Lectura y Escritura**, en este documento solo se
ilustra la página de registro. Esta es:

- [Registro de Favoritos por Rol](#registro-de-favoritos-por-rol)

A esta página se accede desde el [menú de páginas
maestro/detalle](#_MENÚ_DE_PÁGINAS) de las páginas de [Roles](#roles).

La página permite agregar, editar y eliminar registros de la entidad
**RolPagina**.

Las principales propiedades de la entidad **RolPagina** son:

- **Rol**: rol al que se asocia la página.

- **Página**: página que se asocia al rol.

#### Registro de Favoritos por Rol

La página **Registro de Favoritos por Rol** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **RolPagina**, alias <u>Favoritos por Rol</u>.

La siguiente imagen muestra la página **Registro de Favoritos por Rol**
de la aplicación showcase102.

![](./operacion/media/image155.png)

### Páginas Especiales por Rol

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolPaginaEspecial**, alias <u>Páginas Especiales por Rol</u>, una
página de cada modalidad. Dado que la única diferencia entre la página
de consulta y la de registro es que la primera trabaja en modalidad
**Solo Lectura** y la segunda en modalidad **Lectura y Escritura**, en
este documento solo se ilustra la página de registro. Esta es:

- [Registro de Páginas Especiales por
  Rol](#registro-de-páginas-especiales-por-rol)

A esta página se accede desde el [menú de páginas
maestro/detalle](#_MENÚ_DE_PÁGINAS) de las páginas de [Roles](#roles).

La página permite agregar, editar y eliminar registros de la entidad
**RolPaginaEspecial**.

Las principales propiedades de la entidad **RolPaginaEspecial** son:

- **Rol**: rol al que se asocia la página.

- **Página especial**: página especial que se asocia al rol.

- **Inactiva**: indicador de página especial inactiva (página que
  temporalmente no se puede abrir desde la aplicación).

#### Registro de Páginas Especiales por Rol

La página **Registro de Páginas Especiales por Rol** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **RolPaginaEspecial**, alias <u>Páginas Especiales por
Rol</u>.

La siguiente imagen muestra la página **Registro de Páginas Especiales
por Rol** de la aplicación showcase102.

![](./operacion/media/image156.png)

### Usuarios por Rol

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolUsuario**, alias <u>Usuarios por Rol</u>, una página de cada
modalidad. Dado que la única diferencia entre la página de consulta y la
de registro es que la primera trabaja en modalidad **Solo Lectura** y la
segunda en modalidad **Lectura y Escritura**, en este documento solo se
ilustra la página de registro. Esta es:

- [Registro de Usuarios por Rol](#registro-de-usuarios-por-rol)

A esta página se accede desde el [menú de páginas
maestro/detalle](#_MENÚ_DE_PÁGINAS) de las páginas de [Roles](#roles).

La página permite agregar, editar y eliminar registros de la entidad
**RolUsuario**.

Las principales propiedades de la entidad **RolUsuario** son:

- **Rol**: rol al que se asocia el usuario.

- **Usuario**: usuario que se asocia al rol.

#### Registro de Usuarios por Rol

La página **Registro de Usuarios por Rol** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **RolUsuario**, alias <u>Usuarios por Rol</u>.

La siguiente imagen muestra la página **Registro de Usuarios por Rol**
de la aplicación showcase102.

![](./operacion/media/image157.png)

### Vistas por Rol

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolVistaFuncion**, alias <u>Vistas por Rol</u>, una página de cada
modalidad. Dado que la única diferencia entre la página de consulta y la
de registro es que la primera trabaja en modalidad **Solo Lectura** y la
segunda en modalidad **Lectura y Escritura**, en este documento solo se
ilustra la página de registro. Esta es:

- [Registro de Vistas por Rol](#registro-de-filtros-por-rol)

A esta página se accede desde el [menú de páginas
maestro/detalle](#_MENÚ_DE_PÁGINAS) de las páginas de [Roles](#roles).

La página permite agregar, editar y eliminar registros de la entidad
**RolVistaFuncion**.

Las principales propiedades de la entidad **RolVistaFuncion** son:

- **Rol**: rol al que se asocia la vista.

- **Vista**: vista que se asocia al rol.

#### Registro de Vistas por Rol

La página **Registro de Vistas por Rol** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **RolVistaFuncion**, alias <u>Vistas por Rol</u>.

La siguiente imagen muestra la página **Registro de Vistas por Rol** de
la aplicación showcase102.

![](./operacion/media/image158.png)

### Disociaciones por Rol

Si, y solo si, el módulo de Control de Acceso es compartido por
múltiples aplicaciones, éste incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolAplicacion**, alias <u>Disociaciones por Rol</u>, una página de
cada modalidad. Dado que la única diferencia entre la página de consulta
y la de registro es que la primera trabaja en modalidad **Solo Lectura**
y la segunda en modalidad **Lectura y Escritura**, en este documento
solo se ilustra la página de registro. Esta es:

- [Registro de Disociaciones por
  Rol](#registro-de-disociaciones-por-rol)

A esta página se accede desde el [menú de páginas
maestro/detalle](#_MENÚ_DE_PÁGINAS) de las páginas de [Roles](#roles).

La página permite agregar, editar y eliminar registros de la entidad
**RolAplicacion**.

Las principales propiedades de la entidad **RolAplicacion** son:

- **Rol**: rol que se disocia de la aplicación.

- **Vista**: aplicación que se disocia del rol.

- **Simple**: una disociación simple elimina la asociación entre el rol
  y la aplicación; una disociación múltiple (no simple) elimina las
  asociaciones entre el rol y todas las aplicaciones que no tengan una
  disociación múltiple con el rol.

#### Registro de Disociaciones por Rol

La página **Registro de Disociaciones por Rol** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **RolAplicacion**, alias <u>Disociaciones por Rol</u>.

De manera predeterminada, todos los roles están asociados con todas las
aplicaciones. Si hubiese roles que no deban ser utilizados por algunas
aplicaciones, sería necesario disociar esos roles de esas aplicaciones,
agregando disociaciones en esta página.

La siguiente imagen muestra la página **Registro de Disociaciones por
Rol** de la aplicación showcase102.

![](./operacion/media/image159.png)

### Usuarios

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) y una [consola de
procesamiento](#consolas-de-procesamiento) para la entidad **Usuario**.
Dado que la única diferencia entre las páginas de consulta y las de
registro es que las primeras trabajan en modalidad **Solo Lectura** y
las segundas en modalidad **Lectura y Escritura**, en este documento
solo se ilustran las páginas de registro. Estas son:

- [Registro de Usuarios](#registro-de-usuarios)

- [Registro detallado de Usuarios](#registro-detallado-de-usuarios)

- [Registro jerárquico de Usuarios](#registro-jerárquico-de-usuarios)

Estas páginas permiten, además de agregar, editar y eliminar registros
de la entidad **Usuario**, ejecutar algunos de los procesos de negocio
de la entidad. Por otra parte, la página [Procesamiento de
Usuarios](#procesamiento-de-usuarios) permite ejecutar todos los
procesos de negocio propios de la entidad.

Las principales propiedades de la entidad **Usuario** son:

- **Código**: cadena de caracteres que identifica al usuario.

- **Nombre**: nombre del usuario.

- **General**

  - **Retrato**: foto del usuario.

  - **Método 2FA**: método de autenticación de dos fases: correo
    electrónico, mensajes de texto o Autenticador de Google.

  - **Correo electrónico**: cuenta de correo electrónico del usuario.

  - **teléfono inteligente**: número de teléfono móvil capaz de ejecutar
    aplicaciones (Autenticador de Google, WhatsApp, etc.); debe comenzar
    con un código de país, seguido de un número de suscriptor global o
    un código de área y un número de suscriptor; por ejemplo, +58
    4121234567, +58-412-1234567.

  - **teléfono móvil**: número de teléfono móvil capaz de recibir
    mensajes SMS; debe comenzar con un código de país, seguido de un
    número de suscriptor global o un código de área y un número de
    suscriptor; por ejemplo, +58 4121234567, +58-412-1234567.

  - **Súper**: indicador de súper-usuario (usuario que puede ejecutar
    todas las operaciones de la aplicación).

  - **Auditor**: indicador de súper-auditor (usuario que puede ejecutar
    todas las operaciones de lectura de la aplicación).

  - **Especial**: indicador de usuario especial. Los usuarios especiales
    no pueden ser modificados o eliminados por un usuario, ni siquiera
    por uno designado como súper-usuario Los usuarios especiales son:

    - **admin**: usuario que puede ejecutar todas las operaciones de la
      aplicación.

    - **audit**: usuario que puede ejecutar todas las operaciones de
      consulta de la aplicación.

    - **oper**: usuario que puede ejecutar todas las operaciones
      públicas de la aplicación.

  - **Inactivo**: indicador de usuario inactivo (usuario que
    temporalmente no puede utilizar la aplicación).

  - **Automático**: usuario registrado automáticamente.

  - **Fecha/Hora Registro:** fecha/hora de registro automático.

  - **Grupo**: grupo al que pertenece el usuario. El grupo es la
    propiedad segmento de la entidad, lo que permite otorgar permisos
    solo sobre usuarios que pertenezcan un grupo determinado.

  - **Supervisor**: usuario que supervisa la labor del usuario.

- **Configuración**

  - **Página de inicio**: tipo de página de inicio.

  - **Tema de la interfaz**: tema de la interfaz gráfica.

  - **Filas por página**: número inicial de filas por página de
    presentación tabular.

  - **Ayuda en línea**: mostrar las descripciones de los campos de la
    página.

  - **Confirmar al descartar**: confirmar al descartar en las páginas de
    registro.

  - **Confirmar al finalizar**: confirmar al finalizar la sesión de
    trabajo.

- **Límites**

  - **Límite archivo detalle**: límite de filas al guardar el resultado
    de la consulta, mediante vistas definidas por el usuario, en
    archivos de tipo "Detalle"; si es 0 el usuario no tiene límite.

  - **Límite archivo resumen**: límite de filas al guardar el resultado
    de la consulta, mediante vistas definidas por el usuario, en
    archivos de tipo "Resumen"; si es 0 el usuario no tiene límite.

  - **Límite informe detalle**: límite de filas al guardar el resultado
    de la consulta, mediante vistas definidas por el usuario, en
    informes de tipo "Detalle"; si es 0 el usuario no tiene límite.

  - **Límite informe resumen**: límite de filas al guardar el resultado
    de la consulta, mediante vistas definidas por el usuario, en
    informes de tipo "Resumen"; si es 0 el usuario no tiene límite.

  - **Límite informe gráfico**: límite de filas al guardar el resultado
    de la consulta, mediante vistas definidas por el usuario, en
    informes de tipo "Gráfico"; si es 0 el usuario no tiene límite.

- **Restricciones**

  - **Menús registrados**: acceso solo a menús de módulos registrados en
    la lista de módulos del usuario. Dado que una misma entidad puede
    pertenecer a varios módulos, un usuario puede recibir autorización
    para una misma entidad a través de roles de varios módulos; y dado
    que el menú principal de la aplicación muestra las opciones que
    corresponden a todas las entidades autorizadas al usuario, existe la
    posibilidad de que en el menú del usuario haya módulos que realmente
    no necesita. Esta situación se evita activando esta opción y
    registrando los módulos necesarios en la lista de módulos del
    usuario.

  - **Menús restringidos**: acceso restringido a menús de páginas de
    consulta. Activando esta opción, el usuario solo verá las opciones
    de Procesamiento y Registro del menú.

  - **Operadores restringidos**: acceso restringido a operadores de
    comparación en criterios de búsqueda. Activando esta opción, el
    usuario solo podrá utilizar los operadores de comparación más
    básicos (es igual, comienza por, etc.) al especificar los criterios
    de sus filtros de búsqueda.

  - **Filtros restringidos**: acceso restringido a filtros de búsqueda
    en páginas de consulta o registro. Activando esta opción, el usuario
    no podrá crear sus propios filtros de búsqueda.

  - **Vistas restringidas**: acceso restringido para guardar el
    resultado de la consulta, mediante vistas definidas por el usuario,
    en archivos e informes de cualquier formato. Activando esta opción,
    el usuario no podrá crear sus propias vistas.

  - **Descargas restringidas**: acceso restringido para descargar
    archivos de cualquier formato. Activando esta opción, el usuario no
    podrá descargar archivos.

  - **Formatos restringidos**: acceso restringido para descargar
    archivos de formatos restringidos y/o para generar archivos e
    informes en formatos editables, tales como CSV, TSV, JSON, RTF, ODT,
    ODS, HTML, DOCX, PPTX y XLSX. Activando esta opción, el usuario solo
    podrá descargar y/o generar archivos en formatos no-editables, como
    PDF.

Los procesos de negocio de la entidad **Usuario** son:

- **Copiar**: copia un usuario con otro código y nombre; la copia
  incluye los roles del usuario, pero no el password.

- **Asignar password**: asigna una nueva contraseña a un usuario. Esta
  función solo está disponible cuando se utiliza el mecanismo de
  autenticación JDBC, el cual utiliza las credenciales almacenadas en la
  base de datos de la aplicación.

- **Designar súper-**<!-- -->**auditor**: designa un usuario como
  súper-auditor.

- **Anular súper-auditor**: anula la designación de un usuario como
  súper-auditor.

- **Designar súper-usuario**: designa un usuario como súper-usuario.

- **Anular súper-usuario**: anula la designación de un usuario como
  súper-usuario.

- **Asignar supervisor**: asigna un supervisor a un usuario.

- **Anular supervisor**: anula el supervisor a un usuario.

- **Desactivar**: desactiva un usuario activo.

- **Reactivar**: reactiva un usuario inactivo.

- **Asignar método 2FA**: asigna un nuevo método de autenticación de dos
  fases (2FA) a un conjunto de usuarios.

- **Desvincular autenticador**: desvincula el usuario de Google
  Authenticator.

- **Sincronizar**: sincroniza las autorizaciones de un usuario. Las
  autorizaciones del usuario serán actualizadas la próxima vez que el
  usuario inicie una sesión de trabajo.

#### Registro de Usuarios

La página **Registro de Usuarios** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **Usuario**.

La siguiente imagen muestra la página **Registro de Usuarios** de la
aplicación showcase102.

![](./operacion/media/image160.png)

#### Registro detallado de Usuarios

La página **Registro detallado de Usuarios** es un [Detalle de
Registro](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **Usuario**.

La siguiente imagen muestra la página **Registro detallado de Usuarios**
de la aplicación showcase102.

![](./operacion/media/image161.png)

#### Registro jerárquico de Usuarios

La página **Registro jerárquico de Usuarios** es un [Árbol de
Registro](#páginas-de-presentación-árbol) que trabaja con registros de
la entidad **Usuario**.

La siguiente imagen muestra la página **Registro jerárquico de
Usuarios** de la aplicación showcase102.

![](./operacion/media/image162.png)

#### Procesamiento de Usuarios

La página **Procesamiento de Usuarios** es una [Consola de
Procesamiento](#consolas-de-procesamiento) que trabaja con registros de
la entidad **Usuario**.

La siguiente imagen muestra la página **Procesamiento de Usuarios** de
la aplicación showcase102.

![](./operacion/media/image163.png)

### Roles por Usuario

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolUsuario**, alias <u>Roles por Usuario</u>, una página de cada
modalidad. Dado que la única diferencia entre la página de consulta y la
de registro es que la primera trabaja en modalidad **Solo Lectura** y la
segunda en modalidad **Lectura y Escritura**, en este documento solo se
ilustra la página de registro. Esta es:

- [Registro de Roles por Usuario](#registro-de-roles-por-usuario)

A esta página se accede desde el [menú de páginas
maestro/detalle](#_MENÚ_DE_PÁGINAS) de las páginas de
[Usuarios](#usuarios)[\_Registro_Detallado_de_3](#roles).

La página permite agregar, editar y eliminar registros de la entidad
**RolUsuario**.

Las principales propiedades de la entidad **RolUsuario** son:

- **Rol**: rol al que se asocia el usuario.

- **Usuario**: usuario que se asocia al rol.

#### Registro de Roles por Usuario

La página **Registro de Roles por Usuario** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **RolUsuario**, alias <u>Roles por Usuario</u>.

La siguiente imagen muestra la página **Registro de Roles por Usuario**
de la aplicación showcase102.

![](./operacion/media/image164.png)

### Módulos por Usuario

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**UsuarioModulo**, alias <u>Módulos por Usuario</u>, una página de cada
modalidad. Dado que la única diferencia entre la página de consulta y la
de registro es que la primera trabaja en modalidad **Solo Lectura** y la
segunda en modalidad **Lectura y Escritura**, en este documento solo se
ilustra la página de registro. Esta es:

- [Registro de Módulos por Usuario](#registro-de-módulos-por-usuario)

La página permite agregar, editar y eliminar registros de la entidad
**UsuarioModulo**.

Las principales propiedades de la entidad **UsuarioModulo** son:

- **Módulo**: módulo al que se asocia el usuario.

- **Usuario**: usuario que se asocia al módulo.

#### Registro de Módulos por Usuario

La página **Registro de Módulos por Usuario** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **UsuarioModulo**, alias <u>Módulos por Usuario</u>.

La siguiente imagen muestra la página **Registro de Módulos por
Usuario** de la aplicación showcase102.

![](./operacion/media/image165.png)

### Passkeys

El módulo de Control de Acceso incluye una página tabular de consulta y
registro para la entidad **UsuarioPasskey**, alias <u>Passkeys</u>. Esta
página permite, consultar, modificar y eliminar registros de la entidad
**UsuarioPasskey**. Para agregar se debe utilizar la función
**Cambiar/Agregar passkey** de la página
[Personalización](#personalización).

Las principales propiedades de la entidad **UsuarioPasskey** son:

- **Usuario**: usuario de la aplicación a quien pertenece la passkey.

- **Nombre del dispositivo**: nombre descriptivo del dispositivo que
  contiene la passkey.

- **Fecha de registro**: fecha y hora del registro de la passkey.

- **Último uso**: fecha y hora del último inicio de sesión hecho con la
  passkey.

**ADVERTENCIA**: al eliminar el registro de una passkey, ésta ya no será
válida para iniciar sesión en la aplicación. Sin embargo, las passkeys
también se almacenan de forma segura en el gestor de contraseñas del
navegador o de algún dispositivo del usuario, según la opción
seleccionada al momento de registrarlas, y las aplicaciones web no
tienen permiso para eliminarlas. Por lo tanto, en algunos casos el
navegador o sistema operativo podría seguir ofreciendo la passkey
almacenada al visitar la página de inicio de sesión. Para evitarlo, el
usuario debe eliminarla manualmente del gestor de contraseñas donde está
almacenada.

#### Registro de Passkeys

La página **Registro de Passkeys** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **UsuarioPasskey**, alias <u>Passkeys</u>.

La siguiente imagen muestra la página **Registro de Passkeys** de la
aplicación showcase102.

![](./operacion/media/image166.png)

### Atributos Ajustables de la Aplicación

El módulo de Control de Acceso incluye una página de registro detallado
para la entidad **AtributoAplicacionAjustable**, alias <u>Atributos
Ajustables de la Aplicación</u>.

La página permite modificar el registro de la entidad
**AtributoAplicacionAjustable**. Los cambios tienen efecto después que
finaliza el período de monitoreo en curso.

Las principales propiedades de la entidad
**AtributoAplicacionAjustable** son:

- **Periodo de monitoreo**: período de tiempo, expresado en minutos,
  entre ejecuciones sucesivas del monitor de eventos de inicio de
  sesión.

- **Usuarios para alarmar**: número de usuarios con accesos anómalos en
  un momento dato que causa preocupación y genera una alarma.

- **Incremento para advertir**: incremento en el número de usuarios con
  accesos anómalos durante el período que levanta sospecha y genera una
  advertencia.

#### Registro detallado de Atributos Ajustables de la Aplicación

La página **Registro detallado de Atributos Ajustables de la
Aplicación** es un [Detalle de Registro](#páginas-de-presentación-forma)
que trabaja con registros de la entidad **AtributoAplicacionAjustable**,
alias <u>Atributos Ajustables de la Aplicación</u>.

La siguiente imagen muestra la página **Registro detallado de Atributos
Ajustables de la Aplicación** de la aplicación showcase102.

![](./operacion/media/image167.png)

### Tipos de Accesos Anómalos

El módulo de Control de Acceso incluye una página de registro para la
entidad **TipoAccesoAnomalo**, alias <u>Tipos de Accesos Anómalos</u>.

La página permite modificar los registros de la entidad
**TipoAccesoAnomalo**. Los cambios tienen efecto después que finaliza el
período de monitoreo en curso.

Las principales propiedades de la entidad **TipoAccesoAnomalo** son:

- **Código**: código que identifica al tipo y corresponde al nombre del
  evento.

- **Intentos para advertir**: número de intentos consecutivos para
  levantar sospecha y generar una advertencia.

- **Minutos para advertir**: período de tiempo, expresado en minutos, en
  el que el número de intentos consecutivos levanta sospecha y genera
  una advertencia.

- **Intentos para alarmar**: número de intentos consecutivos para causar
  preocupación y generar una alarma.

- **Minutos para alarmar**: período de tiempo, expresado en minutos, en
  el que el número de intentos consecutivos causa preocupación y genera
  una alarma.

#### Registro de Tipos de Accesos Anómalos

La página **Registro de Tipos de Accesos Anómalos** es un [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **TipoAccesoAnomalo**, alias <u>Tipos de Accesos
Anómalos</u>.

La siguiente imagen muestra la página **Registro de Tipos de Accesos
Anómalos** de la aplicación showcase102.

![](./operacion/media/image168.png)

### Asociaciones Usuario/Tipos de Accesos Anómalos

El módulo de Control de Acceso incluye una página de registro para la
entidad **UsuarioTipoAccesoAnomalo**, alias <u>Asociaciones
Usuario/Tipos de Accesos Anómalos</u>. La página permite agregar,
modificar y eliminar registros de la entidad
**UsuarioTipoAccesoAnomalo**. Los cambios tienen efecto después que
finaliza el período de monitoreo en curso.

Las principales propiedades de la entidad **UsuarioTipoAccesoAnomalo**
son:

- **Usuario**: usuario que se asocia al tipo de acceso anómalo.

- **Tipo**: código que identifica al tipo y corresponde al nombre del
  evento; si no se especifica, el registro aplica a la generación de
  alertas y advertencias del monitor de accesos anómalos.

- **Severidad**: severidad de la anomalía detectada: Advertencia o
  Alarma.

La página muestra la cuenta de **correo electrónico** y el número de
**teléfono móvil** del usuario.

#### Registro de Asociaciones Usuario/Tipos de Accesos Anómalos

La página **Registro de Asociaciones Usuario/Tipos de Accesos Anómalos**
es un [Tabla de Registro](#páginas-de-presentación-tabular) que trabaja
con registros de la entidad **UsuarioTipoAccesoAnomalo**, alias
<u>Asociaciones Usuario/Tipos de Accesos Anómalos</u>.

La siguiente imagen muestra la página **Registro de Asociaciones
Usuario/Tipos de Accesos Anómalos** de la aplicación showcase102.

![](./operacion/media/image169.png)

### Accesos Anómalos

El módulo de Control de Acceso incluye una página de consulta para la
entidad **AccesoAnomalo**, alias <u>Accesos Anómalos</u>.

Las principales propiedades de la entidad **AccesoAnomalo** son:

- **Fecha/Hora**: fecha y hora de la emisión de la advertencia o alarma.

- **Severidad**: severidad de la anomalía detectada: Advertencia o
  Alarma.

- **Tipo**: tipo de evento detectado: Éxito anómalo (éxito tras varios
  intentos fallidos), Contraseña inválida (primer y/o segundo factor),
  Intento de usuario desconocido (no registrado en la base de datos de
  la aplicación), Intento de usuario inactivo.

- **Usuario**: usuario que presenta la anomalía; no aplica si se trata
  de intento de usuario desconocido.

- **Código del usuario**: código del usuario que presenta la anomalía;
  no aplica si se trata de intento de usuario desconocido.

- **Intentos**: cantidad de intentos que generó la advertencia o alarma.

- **Minutos**: lapso de tiempo en el que ocurrieron los intentos.

- **Correos**: direcciones de correo electrónico a las que se envió el
  mensaje de esta anomalía.

- **Teléfonos**: números de teléfono a los que se envió el mensaje de
  esta anomalía.

#### Consulta de Accesos Anómalos

La página **Consulta de Accesos Anómalos** es una [Tabla de
Consulta](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **AccesoAnomalo**.

La siguiente imagen muestra la página **Consulta de Accesos Anómalos**
de la aplicación showcase102.

![](./operacion/media/image170.png)

### Páginas Especiales

El módulo de Control de Acceso incluye una página de consulta para la
entidad **PaginaEspecial**, alias <u>Páginas Especiales</u>. Esta página
permite, además de consultar los registros de la entidad
**PaginaEspecial**, ejecutar los procesos de negocio de la entidad.

Las principales propiedades de la entidad **PaginaEspecial** son:

- **Descripción**: descripción de la página especial.

- **URI**: [Identificador de recursos
  uniforme](https://es.wikipedia.org/wiki/Identificador_de_recursos_uniforme)
  de la página especial.

- **Inactiva**: indicador de página especial inactiva (página que
  temporalmente no se puede abrir desde la aplicación).

Los procesos de negocio de la entidad **PaginaEspecial** son:

- **Desactivar**: desactiva una página especial.

- **Reactivar**: reactiva una página especial.

#### Consulta de Páginas Especiales

La página **Consulta de Páginas Especiales** es una [Tabla de
Consulta](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **PaginaEspecial**.

La siguiente imagen muestra la página **Consulta de Páginas Especiales**
de la aplicación showcase102.

![](./operacion/media/image171.png)

## Auditoría

El módulo de Auditoría mantiene un registro detallado de los inicios de
sesión, exitosos y/o fallidos, de la ejecución de todas las funciones,
procesos e informes de la aplicación, y de todos los archivos cargados
(uploaded) al servidor.

El módulo de Auditoría incluye las siguientes bitácoras:

- [Bitácora de Archivos Adjuntos](#bitácora-de-archivos-adjuntos)

- [Bitácora de Funciones](#bitácora-de-funciones)

- [Bitácora de Informes](#bitácora-de-informes)

- [Bitácora de Procesos](#bitácora-de-procesos)

- [Bitácora de Procesos Nativos
  Activos](#bitácora-de-procesos-nativos-activos)

Las funciones del módulo de Auditoría están incluidas en los siguientes
roles predefinidos:

- ProcesadorAuditoria.

- LectorAuditoria.

El acceso a los rastros de auditoría es personalizado y, a la vez,
segmentado por ejecutante. Esto significa que, a menos que reciba una
autorización explícita, solo podrá ver los rastros de sus ejecuciones y
las ejecuciones de sus supervisados. Por otra parte, si cuenta con
autorizaciones explícitas, también podrá ejecutar los procesos de
negocio de las clases del módulo**.** El rol **ProcesadorAuditoria**
contiene las funciones correspondientes a los procesos de negocio del
módulo de Auditoría.

### Bitácora de Archivos Adjuntos

Puede ver el rastro de auditoría de la ejecución de las operaciones de
carga de archivos en el servidor en las páginas [Consulta de Archivos
Adjuntos](#consulta-de-archivos-adjuntos) y [Consulta detallada de
Archivos Adjuntos](#consulta-detallada-de-archivos-adjuntos). Ambas
páginas trabajan con instancias de la entidad **ArchivoAdjunto**, alias
<u>Archivos Adjuntos</u>.

Las principales propiedades de la entidad **ArchivoAdjunto** son:

- **Archivo Servidor**: nombre del archivo en el servidor de
  aplicaciones.

- **Archivo Cliente**: nombre del archivo original (archivo en el
  computador del usuario que realizó la carga).

- **Propietario**: usuario que realizó la carga.

- **Fecha Hora Carga**: fecha y hora en la que se realizó la carga.

- **Tipo Contenido**: tipo MIME que corresponde al contenido del archivo
  (vea [Multipurpose Internet Mail
  Extensions](http://es.wikipedia.org/wiki/Multipurpose_Internet_Mail_Extensions))

- **Longitud**: tamaño del archivo, en bytes.

- **Restaurable**: indicador que muestra si el archivo puede, o no, ser
  restaurado después de ser eliminado del servidor de aplicaciones.

El único proceso de negocio de la entidad **ArchivoAdjunto** es:

- **Restaurar el archivo del servidor web**: restaura el archivo del
  servidor web con el contenido del archivo almacenado en la base de
  datos. Esta operación requiere de autorización explícita.

#### Consulta de Archivos Adjuntos

La página **Consulta de Archivos Adjuntos** es una [Tabla de
Consulta](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **ArchivoAdjunto**, alias <u>Archivos Adjuntos</u>.

La siguiente imagen muestra la página **Consulta de Archivos Adjuntos**
de la aplicación showcase102.

![](./operacion/media/image172.png)

#### Consulta detallada de Archivos Adjuntos

La página **Consulta detallada de Archivos Adjuntos** es un [Detalle de
Consulta](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **ArchivoAdjunto**, alias <u>Archivos Adjuntos</u>.

La siguiente imagen muestra la página **Consulta detallada de Archivos
Adjuntos** de la aplicación showcase102.

![](./operacion/media/image173.png)

### Bitácora de Funciones

Puede ver los rastros de auditoría de la ejecución de operaciones de
registro y procesos de negocio, síncronos o asíncronos, en las páginas
[Consulta de Rastros de Auditoría de
Funciones](#consulta-de-rastros-de-auditoría-de-funciones) y [Consulta
detallada de Rastros de Auditoría de
Funciones](#consulta-detallada-de-rastros-de-auditoría-de-funciones).
Ambas páginas trabajan con instancias de la entidad **RastroFuncion**,
alias <u>Rastros de Función</u>. Por otra parte, la página
[Procesamiento de Rastros de Auditoría de
Funciones](#procesamiento-de-rastros-de-auditoría-de-funciones) permite
ejecutar todos los procesos de negocio propios de la entidad.

Las principales propiedades de la entidad **RastroFuncion** son:

- **Rastro de función**: Número de identificación del rastro.

- **Rastro de proceso**: Número de identificación del correspondiente
  rastro del proceso de negocio.

- **Fecha y Hora**: fecha y hora de la ejecución de la función.

- **Usuario**: usuario que ejecutó la función.

- **Función**: función ejecutada.

- **Tipo de función**: tipo de la función ejecutada.

- **Página de la función**: hipervínculo para abrir la página para
  ejecutar la función.

- **Clase de recurso**: código y nombre de la clase de recurso de la
  entidad sobre la cual se ejecutó la función.

- **Recurso**: entidad sobre la cual se ejecutó la función.

- **Página del recurso**: hipervínculo para abrir la página para editar
  el recurso.

- **Condición**: código de condición de la ejecución. Este puede ser:

  - **Ejecutado sin errores**: la ejecución finalizó sin errores.

  - **Ejecutado con errores**: la ejecución finalizó con errores

  - **Ejecución cancelada**: la ejecución no finalizó a causa de uno o
    más errores.

- **Mensaje**: texto que describe el resultado de la ejecución de la
  función.

- **IP**: dirección IP desde la cual se ejecutó la función.

- **URI/URL**: URI/URL que recibió la solicitud de ejecución de la
  función.

Los procesos de negocio de la entidad **RastroFuncion** son:

- **Emitir informe de rastros de función por función**: emite un informe
  en formato PDF de rastros de ejecución de función.

- **Emitir informe de rastros de función por usuario**: emite un informe
  en formato PDF de rastros de ejecución de usuario.

- **Emitir informe de rastros de función por función con origen**: emite
  un informe en formato PDF de rastros de ejecución de función con
  origen, es decir, con dirección IP Y URI/URL.

- **Exportar archivo de rastros de función por función**: exporta un
  archivo en formato CSV de rastros de ejecución de función por función.

- **Exportar archivo de rastros de función por usuario**: exporta un
  archivo en formato CSV de rastros de ejecución de función por usuario.

- **Exportar archivo de rastros de función por función con origen**:
  exporta un archivo en formato CSV de rastros de ejecución de función
  por función con origen, es decir, con dirección IP Y URI/URL.

Adicionalmente, puede ver los parámetros de cada una de las ejecuciones
en las páginas [Consulta de Rastros de Auditoría de
Parámetros](#consulta-de-rastros-de-auditoría-de-parámetros) y [Consulta
detallada de Rastros de Auditoría de
Parámetros](#consulta-detallada-de-rastros-de-auditoría-de-parámetros).
Esta página trabaja con instancias de la entidad **RastroFuncionPar**,
alias <u>Parámetros de Rastro de Función</u>. Por otra parte, la página
[Procesamiento de Rastros de Auditoría de
Parámetros](#procesamiento-de-rastros-de-auditoría-de-parámetros)
permite ejecutar todos los procesos de negocio propios de la entidad.

Las principales propiedades de la entidad **RastroFuncionPar** son:

- **Rastro de función**: Número de identificación del rastro de la
  ejecución de la función.

- **Rastro de parámetro**: Número de identificación del rastro del
  parámetro de la función ejecutada.

- **Parámetro**: código y nombre parámetro de la función ejecutada.

- **Valor**: texto con formato que representa el valor del argumento
  correspondiente al parámetro.

- **Valor anterior**: texto con formato que representa el valor anterior
  del argumento correspondiente al parámetro; aplica a operaciones de
  actualización de la base de datos.

- **Valor sin formato**: texto sin formato que representa el valor del
  argumento correspondiente al parámetro.

- **Valor anterior sin formato**: texto sin formato que representa el
  valor anterior del argumento correspondiente al parámetro; aplica a
  operaciones de actualización de la base de datos.

- **Código del valor**: código correspondiente al valor del parámetro;
  aplica a parámetros que representan una entidad.

- **Nombre del valor**: nombre correspondiente al valor del parámetro;
  aplica a parámetros que representan una entidad.

- **Diferente:** indicador que muestra si el valor es, o no, diferente
  al valor anterior.

Los procesos de negocio de la entidad **RastroFuncionPar** son:

- **Generar informe de rastros con parámetros**: emite un informe de
  rastros de ejecución de función que incluye los parámetros de la
  ejecución.

- **Generar archivo de rastros con parámetros**: exporta un archivo de
  rastros de ejecución de función que incluye los parámetros de la
  ejecución.

#### Consulta de Rastros de Auditoría de Funciones 

La página **Consulta de Rastros de Auditoría de Funciones** es una
[Tabla de Consulta](#páginas-de-presentación-tabular) que trabaja con
registros de la entidad **RastroFuncion**, alias <u>Rastros de
Función</u>.

La siguiente imagen muestra la página **Consulta de Rastros de Auditoría
de Funciones** de la aplicación showcase102.

![](./operacion/media/image174.png)

#### Consulta detallada de Rastros de Auditoría de Funciones 

La página **Consulta detallada de Rastros de Auditoría de Funciones** es
un [Detalle de Consulta](#páginas-de-presentación-forma) que trabaja con
registros de la entidad **RastroFuncion**, alias <u>Rastros de
Función</u>.

La siguiente imagen muestra la página **Consulta detallada de Rastros de
Auditoría de Funciones** de la aplicación showcase102.

![](./operacion/media/image175.png)

#### Procesamiento de Rastros de Auditoría de Funciones

La página **Procesamiento de Rastros de Auditoría de Funciones** es una
[Consola de Procesamiento](#consolas-de-procesamiento) que trabaja con
registros de la entidad **RastroFuncion**, alias <u>Rastros de
Función</u>.

La siguiente imagen muestra la página **Procesamiento de Rastros de
Auditoría de Funciones** de la aplicación showcase102.

![](./operacion/media/image176.png)

#### Consulta de Rastros de Auditoría de Parámetros

La página **Consulta de Rastros de Auditoría de Parámetros** es una
[Tabla de Consulta](#páginas-de-presentación-tabular) que trabaja con
registros de la entidad **RastroFuncionPar**, alias <u>Parámetros de
Rastro de Función</u>.

La siguiente imagen muestra la página **Consulta de Rastros de Auditoría
de Parámetros** de la aplicación showcase102.

![](./operacion/media/image177.png)

#### Consulta detallada de Rastros de Auditoría de Parámetros

La página **Consulta detallada de Rastros de Auditoría de Parámetros**
es un [Detalle de Consulta](#páginas-de-presentación-forma) que trabaja
con registros de la entidad **RastroFuncionPar**, alias <u>Parámetros de
Rastro de Función</u>.

La siguiente imagen muestra la página **Consulta detallada de Rastros de
Auditoría de Parámetros** de la aplicación showcase102.

![](./operacion/media/image178.png)

#### Procesamiento de Rastros de Auditoría de Parámetros

La página **Procesamiento de Rastros de Auditoría de Parámetros** es una
[Consola de Procesamiento](#consolas-de-procesamiento) que trabaja con
registros de la entidad **RastroFuncionPar**, alias <u>Parámetros de
Rastro de Función</u>.

La siguiente imagen muestra la página **Procesamiento de Rastros de
Auditoría de Parámetros** de la aplicación showcase102.

![](./operacion/media/image179.png)

### Bitácora de Informes

La generación de informes y archivos es un proceso asíncrono. Cuando
ejecute un proceso asíncrono, normalmente recibirá una respuesta
inmediata, pero, a menos que el proceso haya finalizado muy rápidamente,
la respuesta solo le informa que la ejecución del proceso ha sido
solicitada. Solicitar un proceso significa que éste ha sido colocado en
una cola de procesos por ejecutar. La ejecución del proceso comienza y
finaliza al cabo de un lapso de tiempo indeterminado, dependiendo de la
cantidad de procesos en la cola y de las características del proceso,
respectivamente. La principal ventaja de los procesos asíncronos es que,
después de recibir la primera respuesta (*ejecución solicitada*), la
aplicación queda lista para recibir más peticiones del usuario. La
respuesta final del proceso será registrada como un rastro de auditoría
en la **Bitácora de Informes**. Puede ver los rastros de auditoría de la
generación de informes y archivos en las páginas [Consulta de Rastros de
Auditoría de Informes](#consulta-de-rastros-de-auditoría-de-informes) y
[Consulta detallada de Rastros de Auditoría de
Informes](#consulta-detallada-de-rastros-de-auditoría-de-informes).
Ambas páginas trabajan con instancias de la entidad **RastroInforme**,
alias <u>Rastros de Informe</u>. Por otra parte, la página
[Procesamiento de Rastros de Auditoría de
Informes](#procesamiento-de-rastros-de-auditoría-de-informes) permite
ejecutar todos los procesos de negocio propios de la entidad.

Las principales propiedades de la entidad **RastroInforme** son:

- **Rastro de informe**: Número de identificación del rastro.

- **Inicio**: fecha y hora de inicio de la ejecución del informe .

- **Fin**: fecha y hora de finalización de la ejecución del informe .

- **Informe**: nombre del informe.

- **Archivo**: archivo generado por la función.

- **Formato**: formato del archivo.

- **Tipo**: tipo del archivo.

- **Gráfico**: tipo de gráfico del archivo.

- **Subtipo**: subtipo de gráfico del archivo.

- **Personal**: indicador de informe personalizado.

- **Usuario**: usuario que ejecutó la función para generar el informe.

- **Remitente**: usuario que envió la copia del rastro del informe.

- **Función**: función ejecutada para generar el informe.

- **Tipo de función**: tipo de la función ejecutada para generar el
  informe.

- **Clase de recurso**: clase del recurso principal del informe.

- **Recurso**: recurso principal del informe.

- **Condición**: código de condición de la ejecución. Este puede ser:

  - **Ejecutado pendiente**: la ejecución no ha comenzado.

  - **Ejecutado en progreso**: la ejecución está en progreso.

  - **Ejecutado sin errores**: la ejecución finalizó sin errores.

  - **Ejecutado con errores**: la ejecución finalizó con errores

  - **Ejecución cancelada**: la ejecución no finalizó a causa de uno o
    más errores.

- **Mensaje**: texto que describe el resultado de la ejecución del
  informe.

- **IP**: dirección IP desde la cual se ejecutó el informe.

- **URI/URL**: URI/URL que recibió la solicitud de ejecución del
  informe.

- **Descargado**: indicador de informe descargado.

- **Eliminado**: indicador de informe eliminado lógicamente.

- **Lenguaje**: idioma de las etiquetas del informe.

- **Criterios de búsqueda**: criterios de búsqueda utilizados para
  restringir el resultado de la consulta del informe.

- **Instrucción select**: instrucción SQL ejecutada por el informe.

- **Select restringido**: indicador de selección restringida.

- **Filas seleccionadas**: cantidad de filas en el resultado de la
  consulta del informe.

- **Límite**: límite de filas en el resultado de la consulta del
  informe.

- **Leído**: indicador de informe leído.

Los procesos de negocio de la entidad **RastroInforme** son:

- **Enviar copia**: crea una copia del rastro de uno de sus informes
  para otro usuario, lo que permite a ese usuario visualizar el informe
  o archivo correspondiente al rastro. Esta operación requiere de
  autorización explícita.

- **Marcar como leído**: enciende el indicador de informe leído.

- **Marcar como no leído ni descargado**: apaga los indicadores de
  informe leído y descargado.

#### Consulta de Rastros de Auditoría de Informes

La página **Consulta de Rastros de Auditoría de Informes** es una [Tabla
de Consulta](#páginas-de-presentación-tabular) que trabaja con registros
de la entidad **RastroInforme**, alias <u>Rastros de Informe</u>.

La siguiente imagen muestra la página **Consulta de Rastros de Auditoría
de Informes** de la aplicación showcase102.

![](./operacion/media/image180.png)

#### Consulta detallada de Rastros de Auditoría de Informes

La página **Consulta detallada de Rastros de Auditoría de Informes** es
un [Detalle de Consulta](#páginas-de-presentación-forma) que trabaja con
registros de la entidad **RastroInforme**, alias <u>Rastros de
Informe</u>.

La siguiente imagen muestra la página **Consulta detallada de Rastros de
Auditoría de Informes** de la aplicación showcase102.

![](./operacion/media/image181.png)

#### Procesamiento de Rastros de Auditoría de Informes

La página **Procesamiento de Rastros de Auditoría de Informes** es una
[Consola de Procesamiento](#consolas-de-procesamiento) que trabaja con
registros de la entidad **RastroInforme**, alias <u>Rastros de
Informe</u>.

La siguiente imagen muestra la página **Procesamiento de Rastros de
Auditoría de Informes** de la aplicación showcase102.

![](./operacion/media/image182.png)

### Bitácora de Procesos

Algunos procesos de negocio son asíncronos. Cuando ejecute un proceso
asíncrono, normalmente recibirá una respuesta inmediata, pero, a menos
que el proceso haya finalizado muy rápidamente, la respuesta solo le
informa que la ejecución del proceso ha sido solicitada. Solicitar un
proceso significa que éste ha sido colocado en una cola de procesos por
ejecutar. La ejecución del proceso comienza y finaliza al cabo de un
lapso de tiempo indeterminado, dependiendo de la cantidad de procesos en
la cola y de las características del proceso, respectivamente. La
principal ventaja de los procesos asíncronos es que, después de recibir
la primera respuesta (*ejecución solicitada*), la aplicación queda lista
para recibir más peticiones del usuario. La respuesta final del proceso
(síncrono o asíncrono) será registrada como un rastro de auditoría en la
**Bitácora de Procesos**. Puede ver los rastros de auditoría de los
procesos de negocio en las páginas [Consulta de Rastros de Auditoría de
Procesos](#consulta-de-rastros-de-auditoría-de-procesos) y [Consulta
detallada de Rastros de Auditoría de
Procesos](#consulta-detallada-de-rastros-de-auditoría-de-procesos).
Ambas páginas trabajan con instancias de la entidad **RastroProceso**,
alias <u>Rastros de Proceso</u>.

Las principales propiedades de la entidad **RastroProceso** son:

- **Rastro de proceso**: Número de identificación del rastro.

- **Rastro de proceso superior**: Número de identificación del rastro
  del proceso que dio origen a este proceso; solo aplica a subprocesos.

- **Inicio**: fecha y hora de inicio de la ejecución del proceso.

- **Fin**: fecha y hora de finalización de la ejecución del proceso.

- **Usuario**: usuario que ejecutó el proceso.

- **Función**: función ejecutada por el proceso.

- **Clase de recurso**: código y nombre de la clase de recurso de la
  entidad sobre la cual se ejecutó el proceso.

- **Recurso**: entidad sobre la cual se ejecutó el proceso.

- **Lenguaje**: idioma de las etiquetas del proceso.

- **Condición**: código de condición de la ejecución. Este puede ser:

  - **Ejecutado pendiente**: la ejecución no ha comenzado.

  - **Ejecutado en progreso**: la ejecución está en progreso.

  - **Ejecutado sin errores**: la ejecución finalizó sin errores.

  - **Ejecutado con errores**: la ejecución finalizó con errores

  - **Ejecución cancelada**: la ejecución no finalizó a causa de uno o
    más errores.

- **Archivo**: archivo generado por el proceso.

- **Mensaje**: texto que describe el resultado de la ejecución del
  proceso.

- **Severidad**: código de severidad del mensaje. Esta puede ser:

  - **Informativo**

  - **Advertencia**

  - **Error**

  - **Fatal**

- **Archivos cargados**: cantidad de archivos cargados (uploaded) por el
  proceso.

- **IP**: dirección IP desde la cual se ejecutó el proceso.

- **URI/URL**: URI/URL que recibió la solicitud de ejecución del
  proceso.

#### Consulta de Rastros de Auditoría de Procesos

La página **Consulta de Rastros de Auditoría de Procesos** es una [Tabla
de Consulta](#páginas-de-presentación-tabular) que trabaja con registros
de la entidad **RastroProceso**, alias <u>Rastros de Proceso</u>.

La siguiente imagen muestra la página **Consulta de Rastros de Auditoría
de Procesos** de la aplicación showcase102.

![](./operacion/media/image183.png)

#### Consulta detallada de Rastros de Auditoría de Procesos

La página **Consulta detallada de Rastros de Auditoría de Procesos** es
un [Detalle de Consulta](#páginas-de-presentación-forma) que trabaja con
registros de la entidad **RastroProceso**, alias <u>Rastros de
Proceso</u>.

La siguiente imagen muestra la página **Consulta detallada de Rastros de
Auditoría de Procesos** de la aplicación showcase102.

![](./operacion/media/image184.png)

### Bitácora de Procesos Nativos Activos

Los procesos asíncronos pueden ser ejecutados como subprocesos del
servidor de aplicaciones o como procesos nativos del sistema operativo.
La **Bitácora de Procesos Nativos Activos** permite ver los rastros de
auditoría de los procesos asíncronos ejecutados como procesos nativos
del sistema operativo que se encuentran activos en un momento dado, en
las páginas [Consulta de Rastros de Auditoría de Procesos Nativos
Activos](#consulta-de-rastros-de-auditoría-de-procesos) y [Consulta
detallada de Rastros de Auditoría de Procesos Nativos
Activos](#consulta-detallada-de-rastros-de-auditoría-de-procesos). Ambas
páginas trabajan con instancias de la entidad **RastroProcesoNativo**,
alias <u>Rastros de Proceso Nativo</u>.

Las principales propiedades de la entidad **RastroProcesoNativo** son:

- **Inicio**: fecha y hora de inicio de la ejecución del proceso.

- **Nodo**: identificador único del servidor o instancia donde se está
  ejecutando el proceso nativo.

- **Tipo de rastro**: este puede ser:

  - **Informe**: el proceso corresponde a una operación de generación de
    archivo o informe.

  - **Proceso**: el proceso corresponde a un proceso de negocio.

- **Rastro de proceso**: rastro de auditoría correspondiente al proceso
  nativo, en la [Bitácora de Informes](#bitácora-de-informes) o en la
  [Bitácora de Procesos](#bitácora-de-procesos), según su tipo de
  rastro.

#### Consulta de Rastros de Auditoría de Procesos Nativos Activos

La página **Consulta de Rastros de Auditoría de Procesos Nativos
Activos** es una [Tabla de Consulta](#páginas-de-presentación-tabular)
que trabaja con registros de la entidad **RastroProcesoNativo**, alias
<u>Rastros de Proceso Nativo</u>.

La siguiente imagen muestra la página **Consulta de Rastros de Auditoría
de Procesos Nativos Activos** de la aplicación showcase102.

![](./operacion/media/image185.png)

#### Consulta detallada de Rastros de Auditoría de Procesos Nativos Activos

La página **Consulta detallada de Rastros de Auditoría de Procesos
Nativos Activos** es un [Detalle de
Consulta](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **RastroProcesoNativo**, alias <u>Rastros de Proceso
Nativo</u>.

La siguiente imagen muestra la página **Consulta detallada de Rastros de
Auditoría de Procesos Nativos Activos** de la aplicación showcase102.

![](./operacion/media/image186.png)

# Módulos opcionales de la plataforma jee2

A partir de la versión 7.0, las aplicaciones generadas con la plataforma
**jee2** pueden incluir dos nuevos módulos:

- [Importación de Archivos](#importación-de-archivos)

- [Configuración Avanzada](#configuración-avanzada)

Por ser opcionales, no todas las aplicaciones generadas cuentan con
estos módulos.

## Importación de Archivos

El módulo de Importación de Archivos mantiene un registro histórico y
detallado de todas las operaciones de carga masiva de datos ejecutadas
en la aplicación. Su propósito es brindar visibilidad, auditoría y
trazabilidad centralizada sobre los archivos procesados por las
diferentes operaciones de importación del sistema, soportando fuentes de
datos en formatos **CSV**, **JSON**, **GeoJSON** y paquetes comprimidos
**ZIP**.

Mediante este módulo, los usuarios pueden consultar la condición final o
en curso de cada importación (pendiente, en progreso, ejecutada con o
sin errores, o cancelada), las marcas de tiempo de inicio y
confirmación, el usuario responsable y los parámetros técnicos
utilizados durante la lectura (tales como codificación de caracteres,
separadores y patrones de fecha y hora). Asimismo, permite examinar las
estadísticas globales del procesamiento, incluyendo los totales de
registros leídos, válidos, confirmados, omitidos, descartados, agregados
y actualizados.

Para aquellos archivos que presentaron advertencias o rechazos durante
su procesamiento, el módulo permite inspeccionar individualmente el
detalle de cada línea o nodo con fallos. Los usuarios pueden consultar
el contenido textual original del registro afectado, la descripción de
la inconsistencia detectada y el nivel de severidad asociado, lo que
facilita auditar los resultados de la carga y diagnosticar anomalías en
los archivos de origen.

El módulo de Importación de Archivos incluye [páginas de
consulta](#páginas-de-consulta-y-registro) para las siguientes
entidades:

- [Archivos Importados](#archivos-importados)

- [Líneas o Nodos de Archivos
  Importados](#líneas-o-nodos-de-archivos-importados)

Las páginas de **Archivos Importados** muestran la información general y
el balance global de cada archivo procesado por una operación de
importación de la aplicación. Permiten consultar el tipo y formato del
archivo, las marcas de tiempo de inicio y última confirmación en la base
de datos, el usuario ejecutante, los parámetros de análisis sintáctico
aplicados y el resumen cuantitativo del lote: totales de líneas o nodos
leídos, válidos, confirmados, omitidos, descartados, agregados y
actualizados, junto con la condición final de la ejecución.

Las páginas de **Líneas o Nodos de Archivos Importados** muestran el
registro individualizado de cada fila, línea o nodo que no pudo ser
procesado con éxito o que generó advertencias durante la importación.
Permiten consultar la referencia al archivo de origen, el número
secuencial de línea o nodo, el texto original exacto leído del archivo,
las observaciones o motivo del rechazo y el nivel de gravedad o
severidad de la incidencia. Esto permite a los usuarios auditar con
precisión las causas de rechazo de registros específicos sin necesidad
de inspeccionar los registros técnicos del servidor.

### Archivos Importados

Puede ver la información de los archivos importados por las operaciones
de importación de la aplicación en las páginas [Consulta de Archivos
Importados](#consulta-de-archivos-adjuntos) y [Consulta detallada de
Archivos Importados](#consulta-detallada-de-archivos-adjuntos). Ambas
páginas trabajan con instancias de la entidad **ArchivoImportado**,
alias <u>Archivos Importados</u>.

Las principales propiedades de la entidad **ArchivoImportado** son:

- **Tipo:** clasificación que determina la naturaleza de los datos
  contenidos en el archivo.

- **Formato:** estructura y formato de codificación del archivo: CSV,
  GeoJSON, JSON o Zip.

- **Fecha y Hora Inicio:** marca de tiempo en la que se inició la
  operación de importación.

- **Fecha y Hora Última Confirmación:** marca de tiempo de la última vez
  que se confirmaron datos procesados del archivo en la base de datos.

- **Archivo Zip:** enlace al archivo zip importado de donde se obtuvo
  este archivo.

- **Adjunto:** rastro de auditoría de la ejecución de operaciones de
  carga de archivos en el servidor.

- **Patrón de Fecha:** patrón utilizado para analizar los valores de
  fecha. No aplica a archivos zip.

- **Patrón de Hora:** patrón utilizado para analizar los valores de
  hora. No aplica a archivos zip.

- **Patrón de Fecha y Hora:** patrón utilizado para analizar los valores
  de fecha y hora. No aplica a archivos zip.

- **Validación Flexible:** Determina si las fechas y horas fuera de
  rango se ajustan automáticamente a valores válidos de calendario o son
  rechazadas. No aplica a archivos zip.

- **Idioma:** etiqueta de idioma que define los símbolos válidos en
  formatos de fecha, hora y números. No aplica a archivos zip.

- **Marcador AM:** Marcador de tiempo AM para formatos de 12 horas. No
  aplica a archivos zip.

- **Marcador PM:** Marcador de tiempo PM para formatos de 12 horas. No
  aplica a archivos zip.

- **Codificación:** conjunto de caracteres utilizado para codificar
  archivos de texto. No aplica a archivos zip.

- **Separador:** carácter utilizado para separar los campos en el
  archivo. Solo aplica a archivos CSV.

- **Comillas:** carácter utilizado para encerrar los valores de los
  campos en el archivo. Solo aplica a archivos CSV.

- **Omitir Primera Línea:** omitir la primera línea porque contiene los
  nombres de los campos del resto de las líneas. Solo aplica a archivos
  CSV.

- **Actualizar Filas:** actualizar las filas que ya existen.

- **Agregar Filas:** agregar las filas que no existen.

- **Líneas o Nodos Esperados:** cantidad de líneas o nodos que debería
  tener el archivo, sin contar la línea de encabezado con los nombres de
  los campos en los archivos CSV; 0 para no validar la cantidad de
  líneas o nodos en el archivo.

- **Líneas o Nodos Leídos:** cantidad de líneas o nodos leídos.

- **Líneas o Nodos Válidos:** cantidad de líneas o nodos sin errores.

- **Líneas o Nodos Inválidos:** cantidad de líneas o nodos con errores.

- **Líneas o Nodos Omitidos:** cantidad de líneas o nodos omitidos (no
  procesados).

- **Líneas o Nodos Confirmados:** cantidad de líneas o nodos
  confirmados.

- **Líneas o Nodos Descartados:** cantidad de líneas o nodos
  descartados.

- **Archivos Comprimidos:** cantidad de archivos comprimidos dentro del
  archivo zip.

- **Archivos Leídos:** cantidad de archivos leídos. Solo aplica a
  archivos zip.

- **Archivos Válidos:** cantidad de archivos sin errores. Solo aplica a
  archivos zip.

- **Archivos Inválidos:** cantidad de archivos con errores. Solo aplica
  a archivos zip.

- **Archivos Omitidos:** cantidad de archivos omitidos (no procesados).
  Solo aplica a archivos zip.

- **Archivos Confirmados:** cantidad de archivos confirmados. Solo
  aplica a archivos zip.

- **Archivos Descartados:** cantidad de archivos descartados. Solo
  aplica a archivos zip.

- **Filas Actualizadas:** cantidad de filas actualizadas.

- **Filas Agregadas:** cantidad de filas agregadas.

- **Condición:** estado actual de la ejecución de la función de
  importación: Ejecución pendiente, Ejecución en progreso, Ejecutado sin
  errores, Ejecutado con errores o Ejecución cancelada.

- **Usuario:** usuario que ejecutó la operación de importación.

- **Observaciones:** observaciones o comentarios opcionales.

#### Consulta de Archivos Importados

La página **Consulta de Archivos Importados** es una [Tabla de
Consulta](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **ArchivoImportado**, alias <u>Archivos Importados</u>.

La siguiente imagen muestra la página **Consulta de Archivos
Importados** de la aplicación showcase102.

![](./operacion/media/image187.png)

#### Consulta detallada de Archivos Importados

La página **Consulta detallada de Archivos Importados** es un [Detalle
de Consulta](#páginas-de-presentación-forma) que trabaja con registros
de la entidad **ArchivoImportado**, alias <u>Archivos Importados</u>.

La siguiente imagen muestra la página **Consulta detallada de Archivos
Importados** de la aplicación showcase102.

![](./operacion/media/image188.png)

### Líneas o Nodos de Archivos Importados

Puede ver la información de las líneas o nodos con errores de los
archivos importados por las operaciones de importación de la aplicación
en las páginas [Consulta de Líneas o Nodos de Archivo
Importado](#consulta-de-archivos-adjuntos) y [Consulta detallada de
Líneas o Nodos de Archivo
Importado](#consulta-detallada-de-archivos-adjuntos). Ambas páginas
trabajan con instancias de la entidad **LineaArchivoImportado**, alias
<u>Líneas o Nodos de Archivo Importado</u>.

Las principales propiedades de la entidad **LineaArchivoImportado** son:

- **Archivo:** archivo importado al que pertenece esta línea o nodo.

- **Número de Línea o Nodo:** número secuencial de la línea o nodo
  dentro del archivo importado.

- **Texto:** contenido de la línea o nodo del archivo importado.

- **Observaciones:** observaciones o comentarios opcionales.

- **Severidad:** nivel de gravedad asociado al procesamiento de esta
  línea o nodo (tal como informativo, advertencia o error).

#### Consulta de Líneas o Nodos de Archivos Importados

La página **Consulta de Líneas o Nodos de Archivos Importados** es una
[Tabla de Consulta](#páginas-de-presentación-tabular) que trabaja con
registros de la entidad **LineaArchivoImportado**, alias <u>Líneas O
Nodos de Archivos Importados</u>.

La siguiente imagen muestra la página **Consulta de Líneas o Nodos de
Archivos Importados** de la aplicación showcase102.

![](./operacion/media/image189.png)

#### Consulta detallada de Líneas o Nodos de Archivos Importados

La página **Consulta detallada de Líneas o Nodos de Archivos
Importados** es un [Detalle de Consulta](#páginas-de-presentación-forma)
que trabaja con registros de la entidad **LineaArchivoImportado**, alias
<u>Líneas o Nodos de Archivos Importados</u>.

La siguiente imagen muestra la página **Consulta detallada de Líneas o
Nodos de Archivos Importados** de la aplicación showcase102.

![](./operacion/media/image190.png)

## Configuración Avanzada

El módulo de Configuración Avanzada permite personalizar el
comportamiento de la aplicación en dos aspectos fundamentales: la
generación de contenidos dinámicos en los informes del sistema y la
definición de rutinas interactivas de procesamiento paso a paso.

Para los informes del sistema, el módulo permite definir datos
calculados mediante expresiones Java y plantillas de texto dinámico que
se incorporan a los informes en tiempo de ejecución, además de ajustar
el tamaño de las fuentes para asegurar una correcta presentación impresa
o digital, sin requerir cambios en el diseño original ni
*recompilación*.

Para las rutinas de procesamiento, permite configurar flujos de trabajo
guiados compuestos por secuencias de pasos operativos asociados a
páginas específicas del sistema. El módulo gestiona la transferencia de
datos entre pasos sucesivos mediante variables de entrada y salida,
permitiendo activar o desactivar las rutinas y controlar su asignación a
grupos de usuarios.

El módulo de Configuración Avanzada incluye [páginas de
registro](#páginas-de-consulta-y-registro) para las siguientes
entidades:

- [Clases de Informe](#clases-de-informe)

- [Datos de Informe](#datos-de-informe)

- [Expresiones de Informe](#expresiones-de-informe)

- [Rutinas](#rutinas)

- [Pasos de Rutina](#pasos-de-rutina)

- [Variables de Rutina](#variables-de-rutina)

Las páginas de Clases de Informe permiten gestionar los parámetros de
configuración de cada informe de la aplicación. Permiten registrar
ajustes en el tamaño de las fuentes tipográficas y administrar las
colecciones de datos calculados y expresiones dinámicas asociadas al
informe.

Las páginas de Datos de Informe permiten definir campos de datos
calculados en tiempo de ejecución para un informe. Permiten registrar el
nombre del dato, una expresión Java que evalúa y obtiene el valor del
campo a partir del contexto del informe, y una descripción funcional del
cálculo realizado.

Las páginas de Expresiones de Informe permiten gestionar textos
dinámicos y plantillas de contenido asociadas a los informes. Permiten
registrar el nombre de la expresión y el texto que será evaluado e
inyectado en el documento durante la generación del informe.

Las páginas de Rutinas permiten administrar las rutinas de procesamiento
configuradas en la aplicación. Permiten registrar el código, nombre y
descripción de cada rutina, asignarla a un grupo de usuarios, controlar
su condición (activa o inactiva) mediante operaciones de activación y
desactivación, y acceder a la configuración de sus pasos y variables.

Las páginas de Pasos de Rutina permiten definir la secuencia ordenada de
actividades que componen una rutina de usuario. Permiten especificar la
página y función que se ejecutará en cada paso, indicar si el paso es
obligatorio o condicional, y vincular las variables de entrada que
alimentan la operación y las variables de salida que capturan su
resultado.

Las páginas de Variables de Rutina permiten definir los contenedores de
datos que transfieren información entre los diferentes pasos de una
rutina. Permiten registrar el nombre, descripción y tipo de cada
variable, asegurando la consistencia en el intercambio de datos a lo
largo de todo el flujo guiado.

### Clases de Informe

El módulo de Configuración Avanzada incluye [páginas de
registro](#páginas-de-consulta-y-registro) para la entidad
**ClaseInformeJasper**, alias <u>Clases de Informe</u>.

Las principales propiedades de la entidad **ClaseInformeJasper** son:

- **Código:** código alfanumérico que identifica de forma única la clase
  de informe.

- **Nombre:** nombre corto o descriptivo de la clase de informe.

- **Descripción:** descripción detallada de la clase de informe y su
  propósito.

- **Función:** función de aplicación para la generación del informe. Una
  misma función puede utilizar varias clases de informe. Cuando una
  función tiene clases de informe asociadas, la Consola de Procesamiento
  muestra una lista desplegable que permite elegir la que se quiere
  utilizar, tal y como se aprecia en la imagen que aparece más abajo.

- **Ajuste de Fuente:** cantidad a restar al tamaño de la fuente para
  que el texto se imprima correctamente en el informe. El tamaño de
  fuentes utilizado en las páginas del módulo se encuentra entre 12 y 24
  pixeles; mediante esta propiedad es posible restar hasta 4 pixeles a
  cada uno, obteniendo tamaños entre 8 y 20 pixeles, más apropiados para
  un informe.

- **Especial**: indica si se trata de una clase predefinida por el
  sistema, cuyos campos y expresiones están protegidas contra
  modificaciones.

- **Inactiva**: indica si se trata de una clase temporalmente inactiva
  para que no esté disponible en el catálogo de clases para los
  usuarios.

- **Inhabilitada**: indica si se trata de una clase permanentemente
  inactiva y fuera de servicio, para que no pueda ser activada
  nuevamente por los usuarios.

- **Grupo**: grupo al que pertenece la clase. El grupo es la propiedad
  segmento de la entidad, lo que permite otorgar permisos solo sobre
  clases que pertenezcan un grupo determinado.

Los procesos de negocio de la entidad **ClaseInformeJasper** son:

- **Activar**: activa una clase de informe que se encuentra actualmente
  inactiva.

- **Desactivar**: desactiva una clase de informe que se encuentra
  actualmente activa.

- **Copiar**: copia una rutina con otro código y nombre; la copia
  incluye los campos y las expresiones de la clase original.

#### Registro de Clases de Informe

La página **Registro de Clases de Informes** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **ClaseInformeJasper**, alias <u>Clases de Informes</u>.

La siguiente imagen muestra la página **Registro de Clases de Informes**
de la aplicación showcase102.

![](./operacion/media/image191.png)

#### Registro detallado de Clases de Informe

La página **Registro detallado de Clases de Informes** es un [Detalle de
Registro](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **ClaseInformeJasper**, alias <u>Clases de Informes</u>.

La siguiente imagen muestra la página **Registro detallado de Clases de
Informes** de la aplicación showcase102.

![](./operacion/media/image192.png)

### Datos de Informe

El módulo de Configuración Avanzada incluye [páginas de
registro](#páginas-de-consulta-y-registro) para la entidad
**DatoInformeJasper**, alias <u>Datos de Informe</u>.

Las principales propiedades de la entidad **DatoInformeJasper** son:

- **Clase de Informe:** clase de informe a la que pertenece este dato.

- **Nombre:** nombre identificador del dato.

- **Expresión Java:** expresión utilizada para construir [expresiones de
  informe](#expresiones-de-informe); su valor por omisión es una
  referencia a un campo de texto del informe con el mismo nombre, es
  decir, **\$F{nombre}**; <u>también puede ser una expresión compleja,
  pero debe cumplir estrictamente con la sintaxis de Java</u> y puede
  incluir texto (entre comillas dobles), invocaciones a métodos y
  referencias a campos, parámetros o variables disponibles en el
  informe. Por ejemplo:\
  `"¡Hola " + $F{nombre} + "! Su saldo es " + Util.getMontoEscrito($F{saldo}) + " y vence el " + Util.getDMY($F{fecha})`

- **Descripción:** descripción detallada del propósito o uso del dato en
  el informe.

**Sugerencia**: utilice el generador de expresiones de Jaspersoft Studio
para construir las expresiones complejas, y luego córtelas y péguelas
para darle valor a la propiedad **Expresión Java**.

#### Registro de Datos de Informe

La página **Registro de Datos de Informes** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **DatoInformeJasper**, alias <u>Datos de Informes</u>.

La siguiente imagen muestra la página **Registro de Datos de Informes**
de la aplicación showcase102.

![](./operacion/media/image193.png)

#### Registro detallado de Datos de Informe

La página **Registro detallado de Datos de Informes** es un [Detalle de
Registro](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **DatoInformeJasper**, alias <u>Datos de Informes</u>.

La siguiente imagen muestra la página **Registro detallado de Datos de
Informes** de la aplicación showcase102.

![](./operacion/media/image194.png)

### Expresiones de Informe

El módulo de Configuración Avanzada incluye [páginas de
registro](#páginas-de-consulta-y-registro) para la entidad
**ExpresionInformeJasper**, alias <u>Expresiones de Informe</u>.

Las principales propiedades de la entidad **ExpresionInformeJasper**
son:

- **Clase de Informe:** clase de informe a la que pertenece esta
  expresión.

- **Nombre:** nombre identificador de la expresión. <u>La expresión
  reemplazará la definida en todos los campos de texto del informe cuyo
  atributo **Key** sea igual a este nombre</u>.

- **Texto:** contenido de la expresión (por ejemplo, condicionales o
  cálculos) a evaluar en el informe.

#### Registro de Expresiones de Informe

La página **Registro de Expresiones de Informes** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **ExpresionInformeJasper**, alias <u>Expresiones de
Informes</u>.

La siguiente imagen muestra la página **Registro de Expresiones de
Informes** de la aplicación showcase102.

![](./operacion/media/image195.png)

#### Registro detallado de Expresiones de Informe

La página **Registro detallado de Expresiones de Informes** es un
[Detalle de Registro](#páginas-de-presentación-forma) que trabaja con
registros de la entidad **ExpresionInformeJasper**, alias <u>Expresiones
de Informes</u>.

La siguiente imagen muestra la página **Registro detallado de
Expresiones de Informes** de la aplicación showcase102.

![](./operacion/media/image196.png)

La expresión **saludo**, que muestra la imagen, reemplazará la expresión
de todos los campos de texto del informe cuyo atributo **Key** sea igual
**saludo**. Además de reemplazar la expresión de los campos, también se
cambiará el valor de sus atributos **markup** a **styled**. Estas
modificaciones no son permanentes; el archivo `jrxml` del informe
permanece inalterado.

![](./operacion/media/image197.png)

El texto de la expresión puede incluir referencias a los datos del
informe. La expresión **saludo**, que muestra la imagen incluye
referencias a los datos **titulo**, **nombre** y **numero**. Las
referencias a datos tienen la forma **\${nombre del dato}**. El último
botón de la barra de botones de acción del editor de texto enriquecido
muestra una lista desplegable que permite buscar y seleccionar un dato
para pegar su referencia en la posición del cursor en el texto, como se
muestra en la siguiente imagen.

![](./operacion/media/image198.png)

### Rutinas

El módulo de Configuración Avanzada incluye [páginas de
registro](#páginas-de-consulta-y-registro) para la entidad
**RutinaUsuario**, alias <u>Rutinas</u>.

Las principales propiedades de la entidad **RutinaUsuario** son:

- **Código**: identificador alfanumérico único de la rutina dentro del
  sistema.

- **Nombre**: nombre descriptivo de la rutina que se muestra en los
  menús y diálogos de selección.

- **Descripción**: texto explicativo detallado sobre el objetivo y
  alcance del procedimiento guiado, con soporte para formato
  enriquecido.

- **Especial**: indica si se trata de una rutina predefinida por el
  sistema, cuyos pasos y estructura básica están protegidos contra
  modificaciones.

- **Inactiva**: indica si se trata de una rutina temporalmente inactiva
  para que no esté disponible en el catálogo de inicio para los
  usuarios.

- **Inhabilitada**: indica si se trata de una rutina permanentemente
  inactiva y fuera de servicio, para que no pueda ser activada
  nuevamente por los usuarios.

- **Grupo**: grupo al que pertenece la rutina. El grupo es la propiedad
  segmento de la entidad, lo que permite otorgar permisos solo sobre
  rutinas que pertenezcan un grupo determinado.

Los procesos de negocio de la entidad **RutinaUsuario** son:

- **Activar**: activa una rutina de usuario que se encuentra actualmente
  inactiva.

- **Desactivar**: desactiva una rutina de usuario que se encuentra
  actualmente activa.

- **Copiar**: copia una rutina con otro código y nombre; la copia
  incluye los pasos, las variables y las aplicaciones asociadas a la
  rutina original.

#### Registro de Rutinas

La página **Registro de Rutinas** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **RutinaUsuario**, alias <u>Rutinas</u>.

La siguiente imagen muestra la página **Registro de Rutinas** de la
aplicación showcase102.

![](./operacion/media/image199.png)

#### Registro detallado de Rutinas

La página **Registro detallado de Rutinas** es un [Detalle de
Registro](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **RutinaUsuario**, alias <u>Rutinas</u>.

La siguiente imagen muestra la página **Registro detallado de Rutinas**
de la aplicación showcase102.

![](./operacion/media/image200.png)

### Pasos de Rutina

El módulo de Configuración Avanzada incluye [páginas de
registro](#páginas-de-consulta-y-registro) para la entidad
**PasoRutina**, alias <u>Pasos de Rutina</u>.

Las principales propiedades de la entidad **PasoRutina** son:

- **Rutina**: rutina a la que pertenece el paso.

- **Número**: número correlativo que define el orden secuencial de
  ejecución del paso dentro de la rutina.

- **Nombre**: nombre del paso; por omisión adopta el nombre de la
  función asociada.

- **Descripción**: descripción de las acciones que el usuario debe
  ejecutar en este paso.

- **Página**: vista de la aplicación a través de la cual se ejecuta el
  paso.

- **Función**: operación de negocio o función del sistema que se ejecuta
  en la página.

- **Sin restricciones**: indica si la búsqueda o selección en el paso se
  realiza sin aplicar filtros restrictivos predeterminados.

- **Retorno al confirmar**: indica si, tras confirmar la acción en la
  página invocada, el sistema debe retornar automáticamente a la página
  **Ejecución de Rutina**.

- **Entrada**: variable de la rutina que suministra la instancia o
  identificador sobre el cual opera la función del paso.

- **Salida**: variable de la rutina donde se almacena el recurso o
  resultado obtenido al completar el paso.

#### Registro de Pasos de Rutina

La página **Registro de Pasos de Rutina** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **PasoRutina**, alias <u>Pasos de Rutina</u>.

La siguiente imagen muestra la página **Registro de Pasos de Rutina** de
la aplicación showcase102.

![](./operacion/media/image201.png)

#### Registro detallado de Pasos de Rutina

La página **Registro detallado de Pasos de Rutina** es un [Detalle de
Registro](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **PasoRutina**, alias <u>Pasos de Rutina</u>.

La siguiente imagen muestra la página **Registro detallado de Pasos de
Rutina** de la aplicación showcase102.

![](./operacion/media/image202.png)

### Variables de Rutina

El módulo de Configuración Avanzada incluye [páginas de
registro](#páginas-de-consulta-y-registro) para la entidad
**VariableRutina**, alias <u>Variables de Rutina</u>.

Las principales propiedades de la entidad **VariableRutina** son:

- **Rutina**: rutina a la que pertenece la variable.

- **Nombre**: nombre o identificador de la variable dentro del contexto
  de la rutina.

- **Descripción**: explicación del dato o resultado que almacena la
  variable a lo largo del procedimiento.

- **Clase**: clase de recurso que contendrá la variable (por ejemplo,
  Usuario, Rol, etc.).

#### Registro de Variables de Rutina

La página **Registro de Variables de Rutina** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **VariableRutina**, alias <u>Variables de Rutina</u>.

La siguiente imagen muestra la página **Registro de Variables de
Rutina** de la aplicación showcase102.

![](./operacion/media/image203.png)

#### Registro detallado de Variables de Rutina

La página **Registro detallado de Variables de Rutina** es un [Detalle
de Registro](#páginas-de-presentación-forma) que trabaja con registros
de la entidad **VariableRutina**, alias <u>Variables de Rutina</u>.

La siguiente imagen muestra la página **Registro detallado de Variables
de Rutina** de la aplicación showcase102.

![](./operacion/media/image204.png)

# Glosario de términos

### Auditoría

Registro de todos y cada uno de los accesos a los recursos que realiza
el usuario.

### Autenticación

Proceso por el cual el usuario se identifica de forma unívoca.

### Autorización

Proceso por el cual la aplicación autoriza al usuario identificado a
acceder a determinadas funciones y recursos.

### Entidad

Representación informática de una “cosa”, "objeto" o “evento” del mundo
real con existencia independiente, es decir, que se diferencia
unívocamente de otro, incluso siendo de la misma clase.

### Entidades de Configuración

[Entidades](#entidad) que se modifican o eliminan con poca frecuencia.
Normalmente la mayoría de estas entidades es conocida al momento de
iniciar la operación de la aplicación y, por lo tanto, la frecuencia con
la que se agregan nuevas entidades también es baja.

### Entidades de Operación

[Entidades](#entidad) que se agregan, modifican o eliminan
frecuentemente, como parte de la operación diaria de la aplicación.

### Formulario

Un formulario es un documento digital, diseñado con el propósito de que
el usuario introduzca o visualice datos estructurados (nombre,
apellidos, dirección, etc.) en las zonas del documento destinadas a ese
propósito.

### Formulario Columnar

[Formulario](#formulario) que muestra la información de una entidad como
una columna de datos, donde aparece el nombre de cada propiedad de la
entidad a la izquierda y el valor de la propiedad a la derecha.

### Interfaz de Usuario

Parte de la aplicación informática que permite el flujo de información
entre el usuario y la propia aplicación. La interfaz determina la forma
en que los usuarios pueden comunicarse con la computadora, y comprende
todos los puntos de contacto entre el usuario y el equipo.

### Interfaz de Programación

Conjunto de comandos y métodos que permiten la intercomunicación de una
función de la aplicación con cualquier otra función de la aplicación o
externa a la aplicación, sin intervención directa del usuario.

### Pestañas

Una pestaña, solapa o lengüeta (inglés: tab) es un elemento de la
[interfaz de usuario](#interfaz-de-usuario-1) que permite cambiar
rápidamente lo que se está viendo sin cambiar de ventana.

### Sesión de Trabajo

Toda interacción entre el usuario y la aplicación tiene lugar a través
de la Interfaz de Usuario, en un marco temporal denominado Sesión de
Trabajo.

### Segmento

Conjunto de recursos de una misma clase que satisfacen un criterio de
selección denominado *criterio de segmentación.*

### Súper-Usuario

Usuario que de manera implícita cuenta con las autorizaciones necesarias
para ejecutar todas las funciones de la aplicación sobre todos los
recursos de la aplicación.

### Usuario Estándar

Usuario que, en principio, solo cuenta con las autorizaciones necesarias
para ejecutar las funciones de la aplicación que son de acceso público.
Para que un usuario estándar pueda ejecutar una función de acceso
restringido es necesario asociar el usuario a algún rol que cuente con
la autorización correspondiente.

[^1]: Los *timestamps* con campos que tienen fecha y hora

[^2]: Las propiedades temporales pueden ser de tipo fecha, hora o
    *timestamp* (fecha y hora).
