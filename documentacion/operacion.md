# Proyecto Adalid, Plataforma jee2, versión 6.4 Guía de Operación

# Tabla de Contenido

[Interfaz de Usuario 2](#interfaz-de-usuario)

[Componentes comunes 3](#componentes-comunes)

[Páginas especiales 9](#páginas-especiales)

[Páginas para gestión de entidades
9](#páginas-para-gestión-de-entidades)

[Servicios básicos de la plataforma jee2
25](#servicios-básicos-de-la-plataforma-jee2)

[Inicio de Sesión 25](#inicio-de-sesión)

[Menú de Inicio 31](#menú-de-inicio)

[Mapa del Sitio 32](#mapa-del-sitio)

[Favoritos 33](#favoritos)

[Gestión de Tareas 34](#gestión-de-tareas)

[Personalización 39](#personalización)

[Final de Sesión 49](#final-de-sesión)

[Servicios complementarios de la plataforma jee2
50](#servicios-complementarios-de-la-plataforma-jee2)

[Gestión de Vistas 50](#gestión-de-vistas)

[Gestión de Filtros de Búsqueda 58](#gestión-de-filtros-de-búsqueda)

[Módulos genéricos de la plataforma jee2
62](#módulos-genéricos-de-la-plataforma-jee2)

[Control de Acceso 62](#control-de-acceso)

[Auditoría 100](#auditoría)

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
[Consulta de Clientes]{.underline}.

![](./operacion/media/image1.png)

### Migas de Pan

Las **Migas de Pan** se encuentran en la región superior de la página,
por debajo del **Encabezado de Página**.

Si la interfaz es *responsiva*, este componente aparece y desaparece
automáticamente, según las dimensiones de la ventana del navegador.

La siguiente imagen muestra el componente **Migas de Pan** después de
navegar desde la página [Consulta de Clientes]{.underline} hasta la
página [Consulta de Renglones de Pedido]{.underline}.

![](./operacion/media/image2.png)

Las **Migas de Pan** son hipervínculos separados por un signo de
intercalación, que permiten regresar rápidamente a una página
previamente abierta. El primero de los hipervínculos abre la página de
inicio de la aplicación, que por lo general es el [Menú de
Inicio](#menú-de-inicio). El último hipervínculo corresponde a la página
actual ([Renglones]{.underline} en el ejemplo anterior) y, por lo tanto,
siempre estará inhabilitado.

Si la interfaz es *responsiva*, cuando desaparecen las **Migas de Pan**,
en su lugar aparece el botón **Migas** de la [Barra de Botones de
Acción](#barra-de-botones-de-acción). De esta manera, siempre hay una
manera de regresar a las páginas abiertas.

### Barra de Botones de Acción

La **Barra de Botones de Acción** se encuentra en la región superior de
la página, por debajo de las **Migas de Pan**. Los botones que aparecen
en la barra varían dependiendo del tipo de la página actual; aquellos
botones que no puedan ser utilizados en un momento dado estarán
inhabilitados; o, si la interfaz es *responsiva*, estarán inhabilitados
u ocultos, según las dimensiones de la pantalla del dispositivo.

La siguiente tabla muestra cada uno de los botones que pueden aparecer
en la barra.

  ------------------------------------------------------------------------------------------------------------------------
               **Botón**               **Nombre**          **Función**
  ------------------------------------ ------------------- ---------------------------------------------------------------
   ![](./operacion/media/image3.png)   **Migas**           Mostrar la lista de páginas abiertas anteriormente. Si la
                                                           interfaz es *responsiva*, las [Migas de Pan](#migas-de-pan)
                                                           aparecen y desaparecen automáticamente según las dimensiones de
                                                           la ventana del navegador. Cuando las migas desaparecen, en su
                                                           lugar aparece este botón. De esta manera, siempre hay una
                                                           manera de regresar a las páginas abiertas.

   ![](./operacion/media/image4.png)   **Inicio**          Abrir la página de inicio la aplicación. Cada usuario puede
                                                           elegir su página de inicio, como se explica en la sección
                                                           [Cambiar configuración](#cambiar-configuración). Por lo
                                                           general, si el usuario tiene notificaciones de tareas
                                                           pendientes, la página de inicio predeterminada sería la página
                                                           [Consulta de Tareas](#consulta-de-tareas); de lo contrario, la
                                                           página [Menú de Inicio](#menú-de-inicio).

   ![](./operacion/media/image5.png)   **Favoritos**       Abrir la página [Favoritos](#favoritos). En esa página se
                                                           despliega la lista de hipervínculos de *lugares favoritos* del
                                                           usuario; esto es, las páginas de la aplicación que el usuario
                                                           ha agregado a su lista de páginas favoritas.

   ![](./operacion/media/image6.png)   **Agregar           Agregar la página actual a la lista de páginas favoritas.
                                       Favorito**          

   ![](./operacion/media/image7.png)   **Tareas**          Abrir la página [Consulta de Tareas](#consulta-de-tareas), para
                                                           consultar y ejecutar operaciones sobre las notificaciones de
                                                           tareas.

   ![](./operacion/media/image8.png)   **Funciones**       Abrir la página [Bitácora de
                                                           Funciones](#bitácora-de-funciones), para consultar los rastros
                                                           de auditoría de la ejecución de operaciones de registro y
                                                           procesos de negocio.

   ![](./operacion/media/image9.png)   **Informes**        Abrir la página [Bitácora de Informes](#bitácora-de-informes),
                                                           para consultar los rastros de auditoría de la generación de
                                                           informes y archivos.

   ![](./operacion/media/image10.png)  **Procesos**        Abrir la página [Bitácora de Procesos](#bitácora-de-procesos),
                                                           para consultar los rastros de auditoría de los procesos de
                                                           negocio.

   ![](./operacion/media/image11.png)  **Abrir**           Mostrar la lista de páginas relacionadas. En la lista se puede
                                                           seleccionar una página para abrirla. Solo aparece en [páginas
                                                           de Consulta y Registro](#páginas-de-consulta-y-registro).

   ![](./operacion/media/image12.png)  **Ejecutar**        Mostrar la lista de funciones de negocio de la página. En la
                                                           lista se puede seleccionar una función para ejecutarla sobre
                                                           el(los) registro(s) seleccionado(s). Solo aparece en [páginas
                                                           de Consulta y Registro](#páginas-de-consulta-y-registro). La
                                                           lista incluye solo funciones de instancia de la entidad. Las
                                                           funciones de instancia son aquellas que operan sobre un solo
                                                           registro y, por lo general, tienen como primer parámetro
                                                           obligatorio la referencia al registro con el que operan. El
                                                           contenido de la lista depende de la presentación de la página.
                                                           En [páginas de presentación
                                                           Tabular](#páginas-de-presentación-tabular) incluye solo
                                                           funciones cuyo único parámetro obligatorio y sin valor
                                                           predeterminado sea la referencia al registro, de manera que
                                                           pueda ser ejecutada con cada una de los registros (filas de la
                                                           tabla) seleccionados, utilizando valores predeterminados para
                                                           los demás parámetros de la función (si los tiene). En [páginas
                                                           de presentación Forma](#páginas-de-presentación-forma), la
                                                           lista incluye todas las funciones de instancia de la entidad;
                                                           aquellas cuyo único parámetro obligatorio y sin valor
                                                           predeterminado sea la referencia al registro, se ejecutan
                                                           utilizando valores predeterminados para los demás parámetros de
                                                           la función (si los tiene); para ejecutar las demás funciones se
                                                           abre la [Consola de Procesamiento](#consolas-de-procesamiento).
                                                           Note que, en la lista, la etiqueta de esas funciones termina
                                                           con puntos suspensivos; además, su texto de ayuda (que aparece
                                                           al apuntar con el ratón), indica que se abrirá la Consola para
                                                           ejecutar la función.

   ![](./operacion/media/image13.png)  **Procesar**        Ejecutar el proceso seleccionado. Solo aparece en [Consolas de
                                                           Procesamiento](#consolas-de-procesamiento).

   ![](./operacion/media/image14.png)  **Filtrar**         Mostrar el diálogo para especificar los [criterios de
                                                           búsqueda](#diálogo-de-criterios-de-búsqueda) de la consulta.
                                                           Solo aparece en [páginas de presentación
                                                           Tabular](#páginas-de-presentación-tabular).

   ![](./operacion/media/image15.png)  **Guardar**         Mostrar el diálogo para [guardar el resultado de la
                                                           consulta](#diálogo-para-guardar-el-resultado-de-la-consulta).
                                                           Solo aparece en [páginas de presentación
                                                           Tabular](#páginas-de-presentación-tabular).

   ![](./operacion/media/image16.png)  **Refrescar**       Volver a consultar, utilizando los criterios de búsqueda de la
                                                           última consulta. Solo aparece en [páginas de Consulta y
                                                           Registro](#páginas-de-consulta-y-registro).

   ![](./operacion/media/image17.png)  **Primera**         Mostrar el primer registro del resultado de la consulta. Solo
                                                           aparece en [páginas de presentación
                                                           Forma](#páginas-de-presentación-forma).

   ![](./operacion/media/image18.png)  **Anterior**        Mostrar el registro anterior. Solo aparece en [páginas de
                                                           presentación Forma](#páginas-de-presentación-forma).

   ![](./operacion/media/image19.png)  **Siguiente**       Mostrar el registro siguiente. Solo aparece en [páginas de
                                                           presentación Forma](#páginas-de-presentación-forma).

   ![](./operacion/media/image20.png)  **Última**          Mostrar el último registro del resultado de la consulta. Solo
                                                           aparece en [páginas de presentación
                                                           Forma](#páginas-de-presentación-forma).

   ![](./operacion/media/image21.png)  **Agregar**         Agregar un nuevo registro. Solo aparece en [páginas de
                                                           Registro](#páginas-de-consulta-y-registro).

   ![](./operacion/media/image22.png)  **Agregar           Agregar un nuevo registro. Solo aparece en [páginas de
                                       extensión**         Registro](#páginas-de-consulta-y-registro) de entidades que son
                                                           extendidas al menos por otra entidad.

   ![](./operacion/media/image23.png)  **Agregar           Abrir la página que permite seleccionar uno o más registros
                                       selección**         para agregar. Solo aparece en [páginas de
                                                           Registro](#páginas-de-consulta-y-registro) que tengan
                                                           habilitada la función de *Adición Rápida*.

   ![](./operacion/media/image24.png)  **Agregar con       Abrir la página que permite agregar un nuevo registro
                                       operación**         utilizando una operación de negocio. Solo aparece en [páginas
                                                           de Registro](#páginas-de-consulta-y-registro) de entidades que
                                                           tengan al menos una operación de negocio para agregar
                                                           registros.

   ![](./operacion/media/image25.png)  **Editar**          Editar el(los) registro(s) seleccionado(s). Solo aparece en
                                                           [páginas de Registro](#páginas-de-consulta-y-registro).

   ![](./operacion/media/image26.png)  **Eliminar**        Eliminar el(los) registro(s) seleccionado(s). Solo aparece en
                                                           [páginas de Registro](#páginas-de-consulta-y-registro).

   ![](./operacion/media/image27.png)  **Descartar**       Descartar los cambios realizados a los registros agregados o
                                                           editados. Solo aparece en [páginas de
                                                           Registro](#páginas-de-consulta-y-registro).

   ![](./operacion/media/image28.png)  **Aplicar**         Validar los cambios realizados a los campos de la página.

   ![](./operacion/media/image29.png)  **Aplicar y         Validar los cambios realizados a los campos de la página y
                                       Retornar**          retornar a la página que contiene la colección. Solo aparece en
                                                           [páginas de Registro](#páginas-de-consulta-y-registro) de
                                                           colecciones.

   ![](./operacion/media/image30.png)  **Confirmar**       Confirmar (guardar en la base de datos) los cambios realizados
                                                           a los registros agregados o editados. Solo aparece en [páginas
                                                           de Registro](#páginas-de-consulta-y-registro).

   ![](./operacion/media/image31.png)  **Principio**       Ir al principio de la página.

   ![](./operacion/media/image32.png)  **Final**           Ir al final de la página.

   ![](./operacion/media/image33.png)  **Retornar**        Retornar el(los) registro(s) seleccionado(s). Solo aparece en
                                                           diálogos de búsqueda.

   ![](./operacion/media/image34.png)  **Cerrar**          Cerrar el diálogo sin retornar ningún registro. Solo aparece en
                                                           diálogos.

   ![](./operacion/media/image35.png)  **Ayuda**           Mostrar la ayuda para la página actual.

   ![](./operacion/media/image36.png)  **Tutorial**        Mostrar el tutorial para la página actual.

   ![](./operacion/media/image37.png)  **Documentación**   Abrir la página de documentación de la aplicación.

   ![](./operacion/media/image38.png)  **Ayuda de la       Mostrar la ayuda para la barra de botones de acción.
                                       Barra**             

   ![](./operacion/media/image39.png)  **Finalizar**       Finalizar la sesión de trabajo.
  ------------------------------------------------------------------------------------------------------------------------

[]{#_MENÚ_DE_PÁGINAS .anchor}

El botón **Tareas** puede aparecer decorado con el número de tareas
actualmente asignadas al usuario; y los botones **Informes** y
**Procesos** pueden aparecer decorados con el número de informes y
procesos no leídos ni descargados que tiene el usuario.

La siguiente imagen muestra los botones decorados, indicando que el
usuario tiene tres tareas asignadas y dos informes no leídos ni
descargados.

![](./operacion/media/image40.png)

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

![](./operacion/media/image41.png)

La siguiente tabla muestra la imagen del icono del Mensaje Principal.

  -----------------------------------------------------------------------------------------------------
               **Imagen**              **Descripción**
  ------------------------------------ ----------------------------------------------------------------
   ![](./operacion/media/image42.png)  Mensaje informativo

   ![](./operacion/media/image43.png)  Advertencia

   ![](./operacion/media/image44.png)  Error

   ![](./operacion/media/image45.png)  Error severo
  -----------------------------------------------------------------------------------------------------

En algunos casos, cuando todos los mensajes emitidos por la aplicación
sean informativos, el **Mensaje Principal** podría mostrar uno o varios
hipervínculos que permiten abrir páginas para visualizar el resultado de
la última operación realizada. Por ejemplo, después de generar un
archivo o informe, muestra un hipervínculo para visualizar el objeto
generado; en esos casos, al tocar o clicar el **Mensaje Principal**, se
abre el visor de archivos o informes, según corresponda.

La siguiente imagen muestra un ejemplo del componente **Mensaje
Principal** después de generar un informe.

![](./operacion/media/image46.png)

### Cuadro de Mensajes

El **Cuadro de Mensajes** se encuentra en la región inferior de la
página, por debajo del componente de datos.

La siguiente imagen muestra un ejemplo del componente **Cuadro de
Mensajes**.

![](./operacion/media/image47.png)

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

![](./operacion/media/image48.png)

El **Pie de Página** muestra la fecha y hora de la última petición
enviada al sistema, el ambiente (Desarrollo, Pruebas, Aceptación o
Producción) y el nombre del usuario.

### Botones Agregar, Buscar, Ver Detalle y Dar un vistazo

En las páginas de consulta y/o registro, las referencias de la entidad
de la página a otras entidades pueden ser implementadas mediante una
lista desplegable, o por un cuadro de texto para escribir el código de
la entidad referenciada y uno o más botones de acción.

La siguiente tabla muestra la imagen de los botones de referencias.

  -------------------------------------------------------------------------------------------------------------------------------------------------------
               **Imagen**               **Nombre**    **Función**
  ------------------------------------- ------------- ---------------------------------------------------------------------------------------------------
   ![](./operacion/media/image49.png)\  **Agregar**   Comenzar un diálogo de inserción, abriendo la página de registro detallado de la entidad
                    \                                 referenciada. Puede devolver el código de la instancia agregada a la página que hace la referencia
   ![](./operacion/media/image50.png)                 tocando o clicando el botón **Retornar** de la [Barra de Botones de
                                                      Acción](#barra-de-botones-de-acción). El botón **Agregar** solo está disponible al agregar o
                                                      editar.

   ![](./operacion/media/image51.png)   **Buscar**    Comenzar un diálogo de búsqueda, abriendo la página de consulta o registro de la entidad
                                                      referenciada. Puede devolver el código de la instancia seleccionada a la página que hace la
                                                      referencia tocando o clicando el botón **Retornar** de la [Barra de Botones de Acción de la
                                                      Fila](#casilla-de-selección-barra-de-botones-de-acción-iconos-de-información-y-número-de-la-fila)
                                                      en [páginas de presentación Tabular](#páginas-de-presentación-tabular), o en el botón **Retornar**
                                                      de la [Barra de Botones de Acción](#barra-de-botones-de-acción) en [páginas de presentación
                                                      Forma](#páginas-de-presentación-forma). El botón **Buscar** solo está disponible al agregar o
                                                      editar.

   ![](./operacion/media/image52.png)   **Ver         Abrir la página de consulta detallada de la entidad referenciada.
                                        detalle**     

   ![](./operacion/media/image53.png)   **Dar un      Mostrar el cuadro de consulta rápida de la entidad referenciada.
                                        vistazo**     
  -------------------------------------------------------------------------------------------------------------------------------------------------------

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
  páginas [Pedidos por Cliente]{.underline} y [Renglones por
  Pedido]{.underline} son páginas Maestro/Detalle. La primera muestra
  los pedidos de un cliente (el cliente es el maestro y los pedidos, el
  detalle). La segunda muestra los renglones de un pedido (el pedido es
  el maestro y los renglones, el detalle).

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

La siguiente imagen muestra la página [Consulta de Clientes]{.underline}
de la aplicación showcase102. Es una página de formato Independiente y
presentación **Tabular** que trabaja con registros de la entidad
**Cliente**.

![](./operacion/media/image54.png)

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
la página de [Consulta de Clientes]{.underline} de la aplicación
showcase102.

![](./operacion/media/image55.png)

El primer elemento del diálogo es siempre [filtro]{.underline}, una
lista desplegable que permite seleccionar un filtro de búsqueda
previamente definido por el usuario final (vea la sección [Gestión de
Filtros de Búsqueda](#gestión-de-filtros-de-búsqueda) de este mismo
documento).

Para definir un nuevo filtro, toque o clique el botón
![](./operacion/media/image56.png) que se encuentra inmediatamente a la
derecha de la lista. Para duplicar el filtro, toque o clique el botón
![](./operacion/media/image57.png). Para abrir la página de [Registro de
Filtros de Búsqueda](#registro-de-filtros-de-búsqueda), toque o clique
el botón ![](./operacion/media/image58.png). Para ver y editar los
criterios del filtro seleccionado, toque o clique el botón
![](./operacion/media/image59.png).

En las páginas de algunas entidades, el diálogo incluye la lista
desplegable [segmento]{.underline} después de [filtro]{.underline}. Los
segmentos son filtros definidos por el diseñador de la aplicación.

Después de [filtro]{.underline} y [segmento]{.underline} están los
campos de búsqueda predefinidos. Para cada campo puede seleccionar un
operador de comparación en la correspondiente lista desplegable. Salvo
en el caso de campos lógicos (en el ejemplo: [crédito
analizado]{.underline}, [crédito aprobado]{.underline} y [crédito
auditado]{.underline}), el operador de comparación requiere un valor. El
componente que se utiliza para especificar ese valor se encuentra a
continuación de la lista desplegable del operador de comparación; ese
componente puede ser otra lista desplegable (en el ejemplo: [tipo de
cliente]{.underline} y [país]{.underline}), o un cuadro de texto. En el
caso de cuadros de texto para referencias a entidades, el valor debe ser
el código de la entidad; puede escribirlo o buscarlo, tocando o clicando
el botón ![](./operacion/media/image51.png) que se encuentra
inmediatamente a la derecha del cuadro de texto (en el ejemplo:
[actividad económica]{.underline}, [ejecutivo]{.underline} y
[jurisdicción]{.underline}). En el caso de campos de tipo temporal, es
decir, fechas, horas y *timestamps*[^1] (en el ejemplo:
[inicio]{.underline}), el valor no necesariamente tiene que ser una
fecha, una hora o un *timestamp*; también puede ser un **sumando o
sustraendo temporal**, es decir, un intervalo de tiempo para sumar o
restar a la fecha actual o al *timestamp* actual. Los intervalos se
representan mediante un número entero, positivo (sin signo o precedido
del signo más) o negativo (precedido del signo menos), seguido por una
letra que identifica la unidad de tiempo del intervalo. Las letras
válidas son: **D** (días), **M** (meses), **A** (años), **Y** (años),
**h** (horas), **m** (minutos), y **s** (segundos). Los intervalos
definidos con letras mayúsculas (**D**, **M**, **A**, **Y**) se suman o
restan (según el signo del número) a la fecha actual. Los intervalos
definidos con letras minúsculas (**h**, **m**, **s**) se suman o restan
(según el signo del número) al *timestamp* actual. Por ejemplo, para
obtener los clientes con fecha de inicio en los últimos 3 meses, en el
campo [inicio]{.underline} se especificaría el operador de comparación
**Es mayor que** y el valor -**3M** (con signo negativo).

El resultado de la consulta será el conjunto de registros que cumplen
con todos los criterios especificados.

En la parte inferior del diálogo de **Criterios de búsqueda** se
muestran los botones que corresponden a las acciones disponibles. Estas
acciones son:

- **Aplicar**: ejecutar una consulta con los criterios de búsqueda
  especificados.

- **Borrar**: descartar todos los criterios de búsqueda especificados.
  El botón ![](./operacion/media/image60.png) de cada criterio permite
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

![](./operacion/media/image61.png)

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

![](./operacion/media/image62.png)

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
consulta** de la página de [Registro de Clientes]{.underline} de la
aplicación showcase102.

![](./operacion/media/image63.png)

A continuación, se describe cada uno de los elementos del diálogo.

- **vista**: lista desplegable que permite seleccionar una vista
  previamente definida por el usuario final (vea la sección [Gestión de
  Vistas](#servicios-complementarios-de-la-plataforma-jee2) de este
  mismo documento). Para definir una nueva vista, toque o clique el
  botón ![](./operacion/media/image56.png) que se encuentra
  inmediatamente a la derecha de la lista. Para duplicar la vista, toque
  o clique el botón ![](./operacion/media/image57.png). Para abrir la
  página de [Registro de Vistas](#registro-de-vistas), toque o clique el
  botón ![](./operacion/media/image58.png). Para ver y editar las
  columnas de la vista seleccionada, toque o clique el botón
  ![](./operacion/media/image59.png).

- **guardar como**: lista desplegable que permite seleccionar la forma
  en la que desea guardar el resultado de la consulta. Seleccione
  **Informe** o **Archivo**, para guardar el resultado de la consulta
  como un informe o como un archivo de datos, respectivamente.

- **formato**: lista desplegable que permite seleccionar el formato de
  informe o archivo en el que desea guardar el resultado de la consulta.
  [Los informes se pueden guardar en los siguientes
  formatos]{.underline}: PDF, RTF, ODT, ODS, HTML, DOCX, PPTX y XLSX;
  seleccione PDF (siglas en inglés de *Portable Document Format*,
  «formato de documento portátil») para generar archivos que puedan ser
  abiertos con Adobe Acrobat u otra aplicación similar; seleccione RTF
  (siglas en inglés de *Rich Text Format*, «formato de texto
  enriquecido») para generar archivos de texto estándar que contengan
  \"texto enriquecido\"; seleccione ODT para generar archivos que puedan
  ser abiertos con OpenOffice Writer u otro programa similar; seleccione
  ODS para generar archivos que puedan ser abiertos con OpenOffice Calc
  u otro programa similar; seleccione HTML para generar archivos de
  texto escritos con lenguaje de marcado de hipertexto (HTML),
  típicamente páginas web; seleccione DOCX para generar archivos que
  puedan ser abiertos con Microsoft Word u otro programa similar;
  seleccione PPTX para generar archivos que puedan ser abiertos con
  Microsoft PowerPoint u otro programa similar; seleccione XLSX para
  generar archivos que puedan ser abiertos con Microsoft Excel u otro
  programa similar. [Los archivos se pueden guardar en los siguientes
  formatos]{.underline}: CSV y TSV; seleccione CSV para generar archivos
  de valores separados por coma o punto y coma, dependiendo de la
  configuración regional; seleccione TSV para generar archivos de
  valores separados por tabulaciones.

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
  ejemplo, 1:10.000, es decir, de 1 a 10.000). El límite predefinido es
  1.000 registros.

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
  solo está habilitado para formatos PDF, HTML, CSV y TSV.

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
la página [Consulta de Usuarios]{.underline}.

![](./operacion/media/image64.png)

En la parte inferior del panel se muestran los botones que corresponden
a las acciones disponibles. Estas acciones son:

- **Aplicar**: ejecutar una consulta con los criterios de búsqueda
  especificados.

- **Borrar**: descartar los criterios de búsqueda especificados. El
  botón ![](./operacion/media/image60.png) de cada criterio permite
  descartar solo ese criterio.

- **Mas criterios...**: mostrar el [diálogo de criterios de
  búsqueda](#diálogo-de-criterios-de-búsqueda) de la página.

##### BARRA DE BOTONES DE ACCIÓN DE LA TABLA

La tabla incluye dos barras de botones de acción, una por encima y otra
por debajo de las filas.

La siguiente imagen ilustra la barra de botones de acción de la tabla.

![](./operacion/media/image65.png)

La siguiente tabla muestra cada uno de los elementos de la barra.

  -----------------------------------------------------------------------
                **Imagen**               **Función**
  -------------------------------------- --------------------------------
    ![](./operacion/media/image66.png)   Ir a la primera página.

    ![](./operacion/media/image67.png)   Ir a la página anterior.

    ![](./operacion/media/image68.png)   Estos nueve botones permiten ir
                                         rápidamente de la página actual
                                         a una cualquiera de las ***m***
                                         páginas anteriores o ***n***
                                         páginas siguientes, donde
                                         ***m*** y ***n*** varían en
                                         función de la página actual.

    ![](./operacion/media/image69.png)   Ir a la siguiente página.

    ![](./operacion/media/image70.png)   Ir a la última página.

    ![](./operacion/media/image71.png)   Seleccionar el número de filas
                                         por cada página de la tabla.
                                         Salvo casos especiales, la
                                         aplicación conserva la selección
                                         realizada por cada usuario en
                                         cada página.
  -----------------------------------------------------------------------

##### BOTÓN DE SELECCIÓN DE COLUMNAS DE LA TABLA

La tabla incluye un botón que permite seleccionar las columnas que se
deben mostrar. Salvo casos especiales, la aplicación conserva la
selección realizada por cada usuario en cada página.

Si la interfaz es *responsiva*, este botón aparece y desaparece
automáticamente, según las dimensiones de la ventana del navegador.

La siguiente imagen ilustra el botón de selección de columnas de la
tabla.

![](./operacion/media/image72.png)

##### BARRA DE TÍTULOS DE LA TABLA

La barra de títulos de la tabla incluye componentes que permiten ordenar
y filtrar las filas visibles.

La siguiente imagen ilustra la barra de títulos de la tabla.

![](./operacion/media/image73.png)

El icono ![](./operacion/media/image74.png) que se encuentra a la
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
referencias a otras entidades ([tipo de cliente]{.underline},
[ejecutivo]{.underline} y [país]{.underline}), propiedades alfanuméricas
([código]{.underline} y [nombre]{.underline}), propiedades numéricas y
propiedades temporales[^2] ([inicio]{.underline}). La barra muestra una
lista desplegable para las columnas que corresponden a propiedades
lógicas ([crédito aprobado]{.underline}).

El operador de comparación predeterminado para referencias a otras
entidades y propiedades alfanuméricas es **Comienza por**; para
propiedades numéricas, temporales y lógicas, **Es igual a**. En el caso
de referencias a otras entidades y propiedades de tipo alfanumérico,
numérico o temporal, es posible filtrar utilizando otros operadores de
comparación mediante el uso de caracteres especiales.

La siguiente tabla ilustra el uso de caracteres especiales para filtrar.

+----------------------+--------------+------------------------------------------+
| **Tipo de dato**     | **Valor**    | **Comparación**                          |
+:=====================+==============+:=========================================+
| Referencias a otras  | ***x*\***    | El valor de la propiedad comienza por    |
| entidades y          |              | ***x\***                                 |
| propiedades          |              | Es equivalente a escribir solo ***x***,  |
| alfanuméricas        |              | sin el asterisco                         |
|                      +--------------+------------------------------------------+
|                      | **\**x***    | El valor de la propiedad termina en      |
|                      |              | ***x***                                  |
|                      +--------------+------------------------------------------+
|                      | **\**x*\***  | El valor de la propiedad contiene        |
|                      |              | ***x***                                  |
|                      +--------------+------------------------------------------+
|                      | **!*x*\***   | El valor de la propiedad no comienza por |
|                      |              | ***x***                                  |
|                      +--------------+------------------------------------------+
|                      | **!\**x***   | El valor de la propiedad no termina en   |
|                      |              | ***x***                                  |
|                      +--------------+------------------------------------------+
|                      | **!\**x*\*** | El valor de la propiedad no contiene     |
|                      |              | ***x***                                  |
|                      +--------------+------------------------------------------+
|                      | **=x**       | El valor de la propiedad es igual a      |
|                      |              | ***x***                                  |
|                      +--------------+------------------------------------------+
|                      | **\>*x***    | El valor de la propiedad es mayor que    |
|                      |              | ***x***                                  |
|                      +--------------+------------------------------------------+
|                      | **\>=*x***   | El valor de la propiedad es mayor o      |
|                      |              | igual a ***x***                          |
|                      +--------------+------------------------------------------+
|                      | **\<*x***    | El valor de la propiedad es menor que    |
|                      |              | ***x***                                  |
|                      +--------------+------------------------------------------+
|                      | **\<=*x***   | El valor de la propiedad es menor o      |
|                      |              | igual a ***x***                          |
|                      +--------------+------------------------------------------+
|                      | **\<\>*x***  | El valor de la propiedad no es igual a   |
|                      |              | ***x***                                  |
|                      +--------------+------------------------------------------+
|                      | **!=*x***    | El valor de la propiedad no es igual a   |
|                      |              | ***x***                                  |
|                      +--------------+------------------------------------------+
|                      | **!*x***     | El valor de la propiedad no es igual a   |
|                      |              | ***x***                                  |
+----------------------+--------------+------------------------------------------+
| Propiedades          | **=x**       | El valor de la propiedad es igual a      |
| numéricas y          |              | ***x\***                                 |
| temporales           |              | Es equivalente a solo escribir ***x***   |
|                      +--------------+------------------------------------------+
|                      | **\>*x***    | El valor de la propiedad es mayor que    |
|                      |              | ***x***                                  |
|                      +--------------+------------------------------------------+
|                      | **\>=*x***   | El valor de la propiedad es mayor o      |
|                      |              | igual a ***x***                          |
|                      +--------------+------------------------------------------+
|                      | **\<*x***    | El valor de la propiedad es menor que    |
|                      |              | ***x***                                  |
|                      +--------------+------------------------------------------+
|                      | **\<=*x***   | El valor de la propiedad es menor o      |
|                      |              | igual a ***x***                          |
|                      +--------------+------------------------------------------+
|                      | **\<\>*x***  | El valor de la propiedad no es igual a   |
|                      |              | ***x***                                  |
|                      +--------------+------------------------------------------+
|                      | **!=*x***    | El valor de la propiedad no es igual a   |
|                      |              | ***x***                                  |
|                      +--------------+------------------------------------------+
|                      | **!*x***     | El valor de la propiedad no es igual a   |
|                      |              | ***x***                                  |
+----------------------+--------------+------------------------------------------+

En el caso de referencias a otras entidades y propiedades de tipo
alfanumérico, no importa si la cadena de caracteres **x** está escrita
en mayúsculas o en minúsculas. Por otra parte, si **x** contiene
asteriscos o signos de admiración, éstos deben escribirse entre barras
diagonales para evitar que se utilicen para determinar el operador de
comparación; por ejemplo, para buscar Clientes cuyo código comience por
un asterisco, en el cuadro de texto correspondiente se debe escribir:
/\*/\* (en lugar de \*\*).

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

La siguiente imagen ilustra las primeras columnas de la página [Consulta
de Usuarios]{.underline} de la aplicación showcase102.

![](./operacion/media/image75.png)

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
[Registro de Usuarios]{.underline} de la aplicación showcase102, antes y
después de editar la primera fila.

![](./operacion/media/image76.png)

![](./operacion/media/image77.png)

La siguiente tabla muestra cada uno de los botones de la barra de
botones de acción de la fila.

  ---------------------------------------------------------------------------------------------------------------------
               **Botón**               **Nombre**      **Función**
  ------------------------------------ --------------- ----------------------------------------------------------------
   ![](./operacion/media/image78.png)  **Menú**        Abrir el menú de contexto. Este menú incluye una lista de
                                                       páginas relacionadas y una lista de funciones de negocio de la
                                                       entidad. En la lista de páginas se puede seleccionar una página
                                                       para abrirla y en la lista de funciones se puede seleccionar una
                                                       función para ejecutarla.

   ![](./operacion/media/image79.png)  **Editar**      Editar la fila. Este botón solo se muestra en páginas de
                                                       registro.

   ![](./operacion/media/image80.png)  **Eliminar**    Eliminar la fila. Este botón solo se muestra en páginas de
                                                       registro.

   ![](./operacion/media/image81.png)  **Descartar**   Descartar los cambios realizados a la fila al agregar o editar.
                                                       Este botón solo se muestra en páginas de registro.

   ![](./operacion/media/image82.png)  **Retornar**    Retornar la fila. Este botón solo se muestra en diálogos de
                                                       búsqueda, los cuales comienzan al tocar o clicar un [Botón
                                                       Buscar](#botones-agregar-buscar-ver-detalle-y-dar-un-vistazo).
  ---------------------------------------------------------------------------------------------------------------------

#### Páginas de presentación Árbol

Las páginas de consulta y/o registro jerárquico de la entidad, conocidas
como **Árboles de Consulta** y/o **Árboles de Registro**,
respectivamente, permiten visualizar los registros presentados de manera
jerárquica. Son páginas de formato Independiente.

La siguiente imagen muestra la página [Registro jerárquico de
Jurisdicciones]{.underline} de la aplicación showcase102. Es una página
de registro de presentación **Árbol**, que trabaja con registros de la
entidad **Jurisdiccion**.

![](./operacion/media/image83.png)

Los Árboles de Consulta y/o Registro, muestran solo propiedades que
permiten identificar el registro (en el ejemplo, el código y el nombre,
este último entre comillas dobles). Opcionalmente, los registros pueden
tener el botón ![](./operacion/media/image53.png) para mostrar su cuadro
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

+------------------------------------+--------------+----------------------------------------------------------------+
| **Botón**                          | **Nombre**   | **Función**                                                    |
+:==================================:+==============+================================================================+
| ![](./operacion/media/image84.png) | **Contraer** | Contraer el registro para ocultar sus registros subordinados.  |
|                                    |              | Solo aplica a registros expandidos con registros subordinados. |
|                                    |              |                                                                |
|                                    |              | El icono de registros no expandidos es                         |
|                                    |              | ![](./operacion/media/image85.png)                             |
|                                    |              |                                                                |
|                                    |              | El icono de registros expandidos con registros subordinados es |
|                                    |              | ![](./operacion/media/image86.png)\                            |
|                                    |              | El icono de registros expandidos sin registros subordinados es |
|                                    |              | ![](./operacion/media/image87.png)                             |
+------------------------------------+--------------+----------------------------------------------------------------+
| ![](./operacion/media/image88.png) | **Expandir** | Expandir el registro para mostrar sus registros subordinados,  |
|                                    |              | si existen. Solo aplica a registros no expandidos. Al expandir |
|                                    |              | un registro, su icono cambia. Al contraer un registro, su      |
|                                    |              | icono no cambia.                                               |
+------------------------------------+--------------+----------------------------------------------------------------+
| ![](./operacion/media/image89.png) | **Ocultar**  | Ocultar el registro (sin eliminarlo). Para mostrar nuevamente  |
|                                    |              | un registro oculto, expanda nuevamente su registro superior    |
|                                    |              | con el botón **Expandir**.                                     |
+------------------------------------+--------------+----------------------------------------------------------------+
| ![](./operacion/media/image82.png) | **Retornar** | Retornar el registro. Este botón solo se muestra en diálogos   |
|                                    |              | de búsqueda, los cuales comienzan al tocar o clicar un [Botón  |
|                                    |              | Buscar](#botones-agregar-buscar-ver-detalle-y-dar-un-vistazo). |
+------------------------------------+--------------+----------------------------------------------------------------+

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

La siguiente imagen muestra la página [Consulta detallada de
Clientes]{.underline} de la aplicación showcase102. Es una página de
consulta de formato Independiente y presentación **Forma**, que trabaja
con registros de la entidad **Cliente**.

![](./operacion/media/image90.png)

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

La siguiente imagen muestra el Asistente de la página [Registro
detallado de Clientes]{.underline}.

![](./operacion/media/image91.png)

### Consolas de Procesamiento

Para cada entidad de la aplicación se genera una página para la
ejecución de procesos de negocio y otros procesos, tales como generación
de informes, carga y descarga de archivos, etc. Estas páginas son
conocidas como **Consolas de Procesamiento**.

La siguiente imagen muestra la página [Procesamiento de
Clientes]{.underline} de la aplicación showcase102. Es una consola que
permite ejecutar procesos de negocios de la entidad **Cliente**.

![](./operacion/media/image92.png)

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

![](./operacion/media/image93.png)

Al escribir el código de usuario y tocar o clicar el botón del campo
**Usuario**, la página muestra las opciones de autenticación disponibles
para el usuario.

![](./operacion/media/image94.png)

Al tocar o clicar el botón **Iniciar con passkey**, el navegador abre un
cuadro de diálogo nativo del sistema operativo donde se puede iniciar la
sesión mediante el uso de biometría, como huella dactilar o
reconocimiento facial, o el PIN del dispositivo, eliminando así la
necesidad y el riesgo de introducir la contraseña. Alternativamente, al
tocar o clicar el vínculo **O con contraseña...**, la página muestra el
campo **Contraseña** y el botón para iniciar la sesión con la
contraseña.

![](./operacion/media/image95.png)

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

![](./operacion/media/image96.png)

Si la aplicación tiene habilitada la función de cambio de contraseñas
olvidadas, entonces la página **Error de autenticación** tiene un
hipervínculo para abrir la página **¿Olvidó su contraseña?** la cual
contiene los componentes y las instrucciones para obtener una nueva
contraseña. La siguiente imagen muestra la página **¿Olvidó su
contraseña?** de la aplicación showcase102.

![](./operacion/media/image97.png)

La siguiente imagen muestra la página **¿Olvidó su contraseña?** de la
aplicación showcase102 cuando es abierta con el hipervínculo incluido en
el mensaje enviado por correo electrónico.

![](./operacion/media/image98.png)

### Autenticación de dos fases

Cuando el usuario tiene habilitado un método de autenticación de dos
fases, si la autenticación tiene éxito, en lugar de comenzar la sesión
de trabajo y abrir la página de inicio, se abre la página para la
verificación del código de acceso correspondiente al método
seleccionado. En esa página, el usuario debe suministrar el código para
iniciar la sesión. La siguiente imagen muestra la página para verificar
códigos enviados por correo electrónico de la aplicación showcase102.

![](./operacion/media/image99.png)

### Autenticación de dos fases con el método Autenticador de Google

Para realizar la autenticación de dos fases con el método Autenticador
de Google, el usuario debe tener instalado [Google
Authenticator](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2&hl=es)
en su teléfono. La primera vez que el usuario inicie sesión después de
habilitada la autenticación con el método Autenticador de Google, la
aplicación mostrará un código QR en la pantalla. El usuario debe
escanear ese código con Google Authenticator en su teléfono, lo que
vincula su cuenta con el autenticador mediante una clave secreta. Luego,
debe ingresar el código de 6 dígitos que aparece en Google Authenticator
para confirmar que la vinculación fue exitosa. La siguiente imagen
muestra la página de la aplicación showcase102 para realizar la
autenticación por primera vez.

![](./operacion/media/image100.png)

Posteriormente, el usuario solo deberá ingresar los códigos generados
por Google Authenticator cada vez que inicie sesión. La siguiente imagen
muestra la página de la aplicación showcase102 para verificar códigos
provistos por Google Authenticator.

![](./operacion/media/image101.png)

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

![](./operacion/media/image102.png)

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

![](./operacion/media/image103.png)

## Favoritos

La página **Favoritos** es una [Tabla de
Registro](#páginas-de-presentación-tabular) especial que trabaja con
registros de la entidad **PaginaUsuario**, alias
[Favoritos]{.underline}. Las filas de la tabla contienen hipervínculos
que permiten abrir páginas de la aplicación. Al tocar o clicar sobre el
nombre de una página en una fila de la tabla, se abre la página
correspondiente.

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

![](./operacion/media/image104.png)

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
usuarios que \"pueden y deben\" ejecutar la operación. Además, al
notificar se toma en cuenta si la autorización es personalizada y/o
segmentada. Cuando el usuario recibe una notificación puede asumir la
responsabilidad de ejecutar la tarea. Automáticamente el gestor de
tareas oculta la notificación de los demás usuarios que \"pueden y
deben\" ejecutar la tarea. Si después de asumir una tarea, un usuario
determina que no puede ejecutarla, puede abandonarla. Automáticamente el
gestor de tareas vuelve a mostrar la notificación a todos los usuarios
que \"pueden y deben\" ejecutar la tarea. Además, si cuenta con la
autorización correspondiente, un usuario podrá asignar o quitar la
responsabilidad de ejecutar una tarea a otro usuario; y cancelar la
ejecución de una tarea cuando no sea posible o no sea necesario
realizarla. El gestor de tareas actualiza automáticamente la condición
de la tarea a \"ejecutada\" cuando se ejecuta exitosamente la
correspondiente operación.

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
**TareaUsuario**, alias [Notificaciones de Tareas]{.underline}, ejecutar
los procesos de negocio propios de la clase.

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
  al usuario actual; \"Asumible\" es un sub-estado de \"Disponible\",
  que se usa para determinar si las operaciones \"Asignar\" y \"Asumir\"
  están, o no, habilitadas.

- **Abandonable**: la tarea está asignada al usuario actual y la
  notificación está dirigida al usuario actual; \"Abandonable\" es un
  sub-estado de \"Asignada\", que se usa para determinar si las
  operaciones \"Relevar\" y \"Abandonar\" están, o no, habilitadas.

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
la entidad **TareaUsuario**, alias [Notificaciones de
Tareas]{.underline}.

La siguiente imagen muestra la página **Consulta de Tareas** de la
aplicación showcase102.

![](./operacion/media/image105.png)

El botón de acción ![](./operacion/media/image106.png) que se encuentra
después de la **función** abre la correspondiente [Consola de
Procesamiento](#consolas-de-procesamiento). El botón de acción
![](./operacion/media/image106.png) que se encuentra después del
**nombre del recurso** abre el correspondiente [Detalle de
Registro](#páginas-de-presentación-forma); o, si éste no existe, el
correspondiente [Detalle de Consulta](#páginas-de-presentación-forma).

#### Consulta detallada de Tareas

La página **Consulta detallada de Tareas** es un [Detalle de
Consulta](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **TareaUsuario**, alias [Notificaciones de
Tareas]{.underline}.

La siguiente imagen muestra la página **Consulta detallada de Tareas**
de la aplicación showcase102.

![](./operacion/media/image107.png)

El botón de acción ![](./operacion/media/image106.png) con la etiqueta
**página función**, abre la correspondiente [Consola de
Procesamiento](#consolas-de-procesamiento). El botón de acción
![](./operacion/media/image106.png) con la etiqueta **página recurso**,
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

![](./operacion/media/image108.png)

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

- [Cambiar correo](#cambiar-correo): cambiar la cuenta de correo
  electrónico que tiene registrada en la aplicación.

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

  - [Predeterminada]{.underline}: abre una página seleccionada por la
    aplicación. Si el usuario tiene notificaciones de tareas pendientes,
    ésta sería la página [Consulta de Tareas](#consulta-de-tareas); de
    lo contrario, la página [Menú de Inicio](#menú-de-inicio).

  - [Menú]{.underline}: abre la página [Menú de
    Inicio](#menú-de-inicio).

  - [Favoritos]{.underline}: abre la página [Favoritos](#favoritos).

  - [Tareas]{.underline}: abre la página [Consulta de
    Tareas](#consulta-de-tareas).

  - [Página del menú]{.underline}: abre la página que se especifica en
    el parámetro **página del menú**. Por lo general, esta sería una
    página generada que también se puede abrir desde el **Menú de
    Inicio** de la aplicación.

  - [Otra página]{.underline}: abre la página que se especifica en el
    parámetro **otra página**. Por lo general, esta sería una página
    especial (no generada), que no se puede abrir desde el **Menú de
    Inicio** de la aplicación.

- **página del menú**: página del menú que se ha de utilizar como página
  de inicio; se debe especificar si página de inicio es [Página del
  menú]{.underline}.

- **otra página**: página especial que se ha de utilizar como página de
  inicio; se debe especificar si página de inicio es [Otra
  página]{.underline}.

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

La siguiente imagen muestra la página **Personalización** de la
aplicación showcase102 al seleccionar la función **Cambiar
configuración**.

![](./operacion/media/image109.png)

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

![](./operacion/media/image110.png)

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
ejemplo: \"Laptop de la oficina\" o \"Móvil personal\"); el nombre le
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

![](./operacion/media/image111.png)

### Cambiar correo

Mediante la función **Cambiar correo** el usuario puede modificar la
cuenta de correo electrónico que tiene registrada en la aplicación.

Escriba su contraseña actual en el campo **contraseña**, y luego escriba
su nuevo correo dos veces, en los campos **nuevo correo** y
**confirmación del correo**. Finalmente toque o clique el botón
**Procesar** de la [Barra de Botones de
Acción](#barra-de-botones-de-acción).

La siguiente imagen muestra la página **Personalización** de la
aplicación showcase102 al seleccionar la función **Cambiar correo**.

![](./operacion/media/image112.png)

### Cambiar teléfonos

Mediante la función **Cambiar teléfonos** el usuario puede modificar los
números telefónicos que tiene registrados en la aplicación.

Escriba su contraseña actual en el campo **contraseña**, y luego escriba
sus números telefónicos, en los campos **número WhatsApp** y **número
SMS**. Finalmente toque o clique el botón **Procesar** de la [Barra de
Botones de Acción](#barra-de-botones-de-acción).

La siguiente imagen muestra la página **Personalización** de la
aplicación showcase102 al seleccionar la función **Cambiar teléfonos**.

![](./operacion/media/image113.png)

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

![](./operacion/media/image114.png)

### Cargar retrato

Mediante la función **Cargar retrato** el usuario puede cargar un
archivo de imagen para reemplazar el retrato que tiene registrado en la
aplicación.

Seleccione y cargue un archivo siguiendo las instrucciones que aparecen
en el campo **retrato**, y luego toque o clique el botón **Procesar** de
la [Barra de Botones de Acción](#barra-de-botones-de-acción).

La siguiente imagen muestra la página **Personalización** de la
aplicación showcase102 al seleccionar la función **Cargar retrato**.

![](./operacion/media/image115.png)

### Recortar retrato

Mediante la función **Recortar retrato** el usuario puede recortar el
retrato que tiene registrado en la aplicación.

Seleccione el área de la imagen en el campo **retrato**, y luego toque o
clique el botón **Recortar**. Finalmente, toque o clique el botón
**Procesar** de la [Barra de Botones de
Acción](#barra-de-botones-de-acción).

La siguiente imagen muestra la página **Personalización** de la
aplicación showcase102 al seleccionar la función **Recortar retrato**.

![](./operacion/media/image116.png)

### Tomar retrato

Mediante la función **Tomar retrato** el usuario puede tomar una
fotografía con la cámara de su dispositivo para reemplazar el retrato
que tiene registrado en la aplicación.

Primero toque o clique el botón **Fotografiar**. y luego en el botón
**Procesar** de la [Barra de Botones de
Acción](#barra-de-botones-de-acción).

La siguiente imagen muestra la página **Personalización** de la
aplicación showcase102 al seleccionar la función **Tomar retrato**.

![](./operacion/media/image117.png)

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

![](./operacion/media/image118.png)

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
**VistaFuncion**, alias [Vistas]{.underline}:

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
la entidad **VistaFuncion**, alias [Vistas]{.underline}.

La siguiente imagen muestra la página **Registro de Vistas** de la
aplicación showcase102.

![](./operacion/media/image119.png)

#### Registro detallado de Vistas

La página **Registro detallado de Vistas** es un [Detalle de
Registro](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **VistaFuncion**, alias [Vistas]{.underline}.

La siguiente imagen muestra la página **Registro detallado de Vistas**
de la aplicación showcase102.

![](./operacion/media/image120.png)

#### Procesamiento de Vistas

La página **Procesamiento de Vistas** es una [Consola de
Procesamiento](#consolas-de-procesamiento) que trabaja con registros de
la entidad **VistaFuncion**, alias [Vistas]{.underline}.

La siguiente imagen muestra la página **Procesamiento de Vistas** de la
aplicación showcase102.

![](./operacion/media/image121.png)

### Columnas de Vistas

La gestión de vistas incluye las siguientes [páginas de
registro](#páginas-de-consulta-y-registro) para la entidad
**VistaFuncionCol**, alias [Columnas de Vistas]{.underline}:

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
la entidad **VistaFuncionCol**, alias [Columnas de Vistas]{.underline}.

La siguiente imagen muestra la página **Registro de Columnas de Vistas**
de la aplicación showcase102.

![](./operacion/media/image122.png)

#### Registro detallado de Columnas de Vistas

La página **Registro detallado de Columnas de Vistas** es un [Detalle de
Registro](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **VistaFuncionCol**, alias [Columnas de Vistas]{.underline}.

La siguiente imagen muestra la página **Registro detallado de Columnas
de Vistas** de la aplicación showcase102.

![](./operacion/media/image123.png)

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
**FiltroFuncion**, alias [Filtros de Búsqueda]{.underline}:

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
la entidad **FiltroFuncion**, alias [Filtros de Búsqueda]{.underline}.

La siguiente imagen muestra la página **Registro de Filtros de
Búsqueda** de la aplicación showcase102.

![](./operacion/media/image124.png)

#### Registro detallado de Filtros de Búsqueda

La página **Registro detallado de Filtros de Búsqueda** es un [Detalle
de Registro](#páginas-de-presentación-forma) que trabaja con registros
de la entidad **FiltroFuncion**, alias [Filtros de
Búsqueda]{.underline}.

La siguiente imagen muestra la página **Registro detallado de Filtros de
Búsqueda** de la aplicación showcase102.

![](./operacion/media/image125.png)

#### Procesamiento de Filtros de Búsqueda

La página **Procesamiento de Filtros de Búsqueda** es una [Consola de
Procesamiento](#consolas-de-procesamiento) que trabaja con registros de
la entidad **FiltroFuncion**, alias [Filtros de Búsqueda]{.underline}.

La siguiente imagen muestra la página **Procesamiento de Filtros de
Búsqueda** de la aplicación showcase102.

![](./operacion/media/image126.png)

### Criterios de Filtros de Búsqueda

La gestión de filtros de búsqueda incluye las siguientes [páginas de
registro](#páginas-de-consulta-y-registro) para la entidad
**FiltroFuncionPar**, alias [Criterios de Filtros de
Búsqueda]{.underline}:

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
  ejemplo, [Es nulo]{.underline}, [Es verdadero]{.underline} y [Es
  falso]{.underline}, no necesitan (ni permiten) un valor, ya que el
  valor está implícito en el operador ([nulo]{.underline},
  [verdadero]{.underline} y [falso]{.underline}). Cuando la propiedad es
  una referencia a una entidad, el lugar de **Valor** se debe
  especificar el código de la entidad referenciada en la propiedad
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
de la entidad **FiltroFuncionPar**, alias [Criterios de Filtros de
Búsqueda]{.underline}.

La siguiente imagen muestra la página **Registro de Criterios de Filtro
de Búsqueda** de la aplicación showcase102.

![](./operacion/media/image127.png)

#### Registro detallado de Criterios de Filtro de Búsqueda

La página **Registro detallado de Criterios de Filtro de Búsqueda** es
un [Detalle de Registro](#páginas-de-presentación-forma) que trabaja con
registros de la entidad **FiltroFuncionPar**, alias [Criterios de
Filtros de Búsqueda]{.underline}.

La siguiente imagen muestra la página **Registro detallado de Criterio
de Filtros de Búsqueda** de la aplicación showcase102.

![](./operacion/media/image128.png)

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
quien puede y quien "puede y debe" ejecutar una función.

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
**GrupoUsuario**, alias [Grupos de Usuarios]{.underline}. Dado que la
única diferencia entre las páginas de consulta y las de registro es que
las primeras trabajan en modalidad **Solo Lectura** y las segundas en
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
la entidad **GrupoUsuario**, alias [Grupos de Usuarios]{.underline}.

La siguiente imagen muestra la página **Registro de Grupos de Usuarios**
de la aplicación showcase102.

![](./operacion/media/image129.png)

#### Registro detallado de Grupos de Usuarios

La página **Registro detallado de Grupos de Usuarios** es un [Detalle de
Registro](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **GrupoUsuario**, alias [Grupos de Usuarios]{.underline}.

La siguiente imagen muestra la página **Registro detallado de Grupos de
Usuarios** de la aplicación showcase102.

![](./operacion/media/image130.png)

#### Registro jerárquico de Grupos de Usuarios

La página **Registro jerárquico de Grupos de Usuarios** es un [Árbol de
Registro](#páginas-de-presentación-árbol) que trabaja con registros de
la entidad **GrupoUsuario**, alias [Grupos de Usuarios]{.underline}.

La siguiente imagen muestra la página **Registro jerárquico de Grupos de
Usuarios** de la aplicación showcase102.

![](./operacion/media/image131.png)

### Conjuntos de Segmentos

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**ConjuntoSegmento**, alias [Conjuntos de Segmentos]{.underline}. Dado
que la única diferencia entre las páginas de consulta y las de registro
es que las primeras trabajan en modalidad **Solo Lectura** y las
segundas en modalidad **Lectura y Escritura**, en este documento solo se
ilustran las páginas de registro. Estas son:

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
la entidad **ConjuntoSegmento**, alias [Conjuntos de
Segmentos]{.underline}.

La siguiente imagen muestra la página **Registro de Conjuntos de
Segmentos** de la aplicación showcase102.

![](./operacion/media/image132.png)

#### Registro detallado de Conjuntos de Segmentos

La página **Registro detallado de Conjuntos de Segmentos** es un
[Detalle de Registro](#páginas-de-presentación-forma) que trabaja con
registros de la entidad **ConjuntoSegmento**, alias [Conjuntos de
Segmentos]{.underline}.

La siguiente imagen muestra la página **Registro detallado de Conjuntos
de Segmentos** de la aplicación showcase102.

![](./operacion/media/image133.png)

#### Procesamiento de Conjuntos de Segmentos

La página **Procesamiento de Conjuntos de Segmentos** es una [Consola de
Procesamiento](#consolas-de-procesamiento) que trabaja con
procesamientos de la entidad **ConjuntoSegmento**, alias [Conjuntos de
Segmentos]{.underline}.

La siguiente imagen muestra la página **Procesamiento de Conjuntos de
Segmentos** de la aplicación showcase102.

![](./operacion/media/image134.png)

### Elementos de Conjuntos de Segmentos

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**ElementoSegmento**, alias [Elementos de Conjuntos de
Segmentos]{.underline}, una página de cada modalidad. Dado que la única
diferencia entre la página de consulta y la de registro es que la
primera trabaja en modalidad **Solo Lectura** y la segunda en modalidad
**Lectura y Escritura**, en este documento solo se ilustra la página de
registro. Esta es:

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
registros de la entidad **ElementoSegmento**, alias [Elementos de
Conjuntos de Segmentos]{.underline}.

La siguiente imagen muestra la página **Registro de Elementos del
Conjunto de Segmentos** de la aplicación showcase102.

![](./operacion/media/image135.png)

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

- UsuariosSupervisados: conjunto de los usuarios supervisados, directa e
  indirectamente, por el usuario actual. Este conjunto incluye todos los
  niveles de usuarios supervisados indirectamente y también incluye al
  usuario actual.

- UsuariosSupervisadosDirectamente: conjunto de los usuarios
  supervisados directamente por el usuario actual. Este conjunto también
  incluye al usuario actual.

- UsuariosSupervisadosIndirectamente: conjunto de los usuarios
  supervisados, directa e indirectamente, por el usuario actual, pero
  solo hasta el primer nivel de usuarios supervisados indirectamente.
  Este conjunto también incluye al usuario actual.

- UsuariosSupervisadosSinIncluirSupervisor: conjunto de los usuarios
  supervisados, directa e indirectamente, por el usuario actual. Este
  conjunto incluye todos los niveles de usuarios supervisados
  indirectamente pero no incluye al usuario actual.

- UsuariosSupervisadosDirectamenteSinIncluirSupervisor: conjunto de los
  usuarios supervisados directamente por el usuario actual. Este
  conjunto no incluye al usuario actual.

- UsuariosSupervisadosIndirectamenteSinIncluirSupervisor: conjunto de
  los usuarios supervisados, directa e indirectamente, por el usuario
  actual, pero solo hasta el primer nivel de usuarios supervisados
  indirectamente. Este conjunto no incluye al usuario actual.

- UsuariosUsuarioActual: conjunto unitario que contiene solo el usuario
  actual.

- UsuariosUsuarioOperacionesCalendarizadas: conjunto unitario que
  contiene solo el usuario que utiliza la aplicación para ejecutar
  procesos calendarizados.

#### Fabricadores de conjuntos de grupos de usuarios

- GrupoDelUsuarioActual: conjunto unitario que contiene solo el grupo al
  que pertenece el usuario actual.

- GrupoDelUsuarioActualConSusSubgrupos: conjunto que incluye el grupo al
  que pertenece el usuario actual y todos sus subgrupos directos o
  indirectos (subgrupos de los subgrupos).

- GrupoDelUsuarioActualConSusSubgruposDirectos: conjunto que incluye el
  grupo al que pertenece el usuario actual y todos sus subgrupos
  directos.

- SubgruposDelGrupoDelUsuarioActual: conjunto que incluye todos los
  subgrupos directos o indirectos (subgrupos de los subgrupos) del grupo
  al que pertenece el usuario actual. Este conjunto no incluye el grupo
  al que pertenece el usuario actual.

- SubgruposDirectosDelGrupoDelUsuarioActual: conjunto que incluye todos
  los subgrupos directos del grupo al que pertenece el usuario actual.
  Este conjunto no incluye el grupo al que pertenece el usuario actual.

- GruposDelConjuntoConSusSubgrupos: conjunto que incluye todos los
  grupos definidos como elementos del conjunto, y todos los subgrupos
  directos o indirectos (subgrupos de los subgrupos) de esos grupos.

- GruposDelConjuntoConSusSubgruposDirectos: conjunto que incluye todos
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

![](./operacion/media/image136.png)

#### Registro detallado de Roles

La página **Registro detallado de Roles** es un [Detalle de
Registro](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **Rol**.

La siguiente imagen muestra la página **Registro detallado de Roles** de
la aplicación showcase102.

![](./operacion/media/image137.png)

#### Procesamiento de Roles

La página **Procesamiento de Roles** es una [Consola de
Procesamiento](#consolas-de-procesamiento) que trabaja con registros de
la entidad **Rol**.

La siguiente imagen muestra la página **Procesamiento de Roles** de la
aplicación showcase102.

![](./operacion/media/image138.png)

### Filtros por Rol

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolFiltroFuncion**, alias [Filtros por Rol]{.underline}, una página de
cada modalidad. Dado que la única diferencia entre la página de consulta
y la de registro es que la primera trabaja en modalidad **Solo Lectura**
y la segunda en modalidad **Lectura y Escritura**, en este documento
solo se ilustra la página de registro. Esta es:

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
la entidad **RolFiltroFuncion**, alias [Filtros por Rol]{.underline}.

La siguiente imagen muestra la página **Registro de Filtros por Rol** de
la aplicación showcase102.

![](./operacion/media/image139.png)

### Funciones por Rol

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolFuncion**, alias [Funciones por Rol]{.underline}, una página de
cada modalidad. Dado que la única diferencia entre la página de consulta
y la de registro es que la primera trabaja en modalidad **Solo Lectura**
y la segunda en modalidad **Lectura y Escritura**, en este documento
solo se ilustra la página de registro. Esta es:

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
  "puede y debe" ejecutar una función. Solo aplica si la función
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
  los usuarios). Si la función está definida como [estrictamente
  personalizada]{.underline} solamente se puede autorizar con acceso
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
[privado]{.underline}, [público]{.underline}, [protegido]{.underline} o
[restringido]{.underline}. Las funciones con acceso
[privado]{.underline} no pueden ser ejecutadas directamente por los
usuarios del sistema. Son ejecutadas solo por otras funciones, a través
de la Interfaz de Programación (API). Las funciones con acceso
[público]{.underline}, [protegido]{.underline} y
[restringido]{.underline} si pueden ser ejecutadas directamente por los
usuarios del sistema, a través de la Interfaz de Usuario (UI). Las
funciones con acceso [público]{.underline} pueden ser ejecutadas por
todos los usuarios del sistema sobre todas las instancias de la entidad,
aun cuando no tengan autorización explícita para ello. Las funciones con
acceso [protegido]{.underline} pueden ser ejecutadas por usuarios
designados como súper-usuario o por usuarios explícitamente autorizados.
Al igual que las funciones con acceso protegido, las funciones con
acceso [restringido]{.underline} pueden ser ejecutadas por usuarios
designados como súper-usuario o por usuarios explícitamente autorizados;
pero, a diferencia de las funciones con acceso protegido, las funciones
*personalizables*, *supervisables* y *personalizables/segmentables* con
acceso restringido, también pueden ser ejecutadas por usuarios que no
tengan autorización explícita: las *personalizables* y
*personalizables/segmentables*, sobre las instancias de la entidad que
sean propiedad del usuario; y las *supervisables*, sobre las instancias
de la entidad que sean propiedad del usuario o de alguno de sus usuarios
supervisados directamente.

La siguiente tabla muestra los permisos otorgados para cada combinación
de esquema, conjunto y acceso personalizado.

+------------------+------------+-----------------+---------------------------------+
| **Esquema**      | **Con      | **Con Acceso\   | **Instancias (registros)        |
|                  | Conjunto** | Personalizado** | autorizadas**                   |
+:================:+:==========:+:===============:+:================================+
| Personalización  | No aplica  | Sí              | Públicas o propias del usuario  |
|                  |            +-----------------+---------------------------------+
|                  |            | No              | Todas                           |
+------------------+------------+-----------------+---------------------------------+
| Segmentación     | Sí         | No aplica       | Públicas o de algún segmento    |
|                  |            |                 | del conjunto                    |
|                  +------------+                 +---------------------------------+
|                  | No         |                 | Todas                           |
+------------------+------------+-----------------+---------------------------------+
| Supervisión\     | Si         | No aplica       | Públicas o de algún segmento    |
| (propietario y   |            |                 | del conjunto                    |
| segmento son la  |            |                 |                                 |
| misma propiedad) |            |                 |                                 |
|                  +------------+-----------------+---------------------------------+
|                  | No         | Sí              | Públicas o propias del usuario  |
|                  |            |                 | o de sus usuarios supervisados, |
|                  |            |                 | directa e indirectamente        |
|                  |            +-----------------+---------------------------------+
|                  |            | No              | Todas                           |
+------------------+------------+-----------------+---------------------------------+
| Personalización\ | Sí         | Si              | Públicas o propias del usuario  |
| y                |            |                 | que pertenezcan a algún         |
|                  |            |                 | segmento del conjunto           |
| Segmentación\    |            |                 |                                 |
| (propietario y   |            |                 |                                 |
| segmento son     |            |                 |                                 |
| propiedades      |            |                 |                                 |
| diferentes)      |            |                 |                                 |
|                  |            +-----------------+---------------------------------+
|                  |            | No              | Públicas o que pertenezcan a    |
|                  |            |                 | algún segmento del conjunto (de |
|                  |            |                 | cualquier usuario)              |
|                  +------------+-----------------+---------------------------------+
|                  | No         | Sí              | Públicas o propias del usuario  |
|                  |            |                 | (de cualquier segmento)         |
|                  |            +-----------------+---------------------------------+
|                  |            | No              | Todas                           |
+------------------+------------+-----------------+---------------------------------+

#### Autorizaciones implícitas de las funciones restringidas

Como se mencionó anteriormente, en los esquemas
[personalización]{.underline} y
[personalización/segmentación]{.underline}, las funciones restringidas
sin autorización explicita, tienen autorización implícita sobre los
registros propios del usuario; y en el esquema
[supervisión]{.underline}, sobre registros propios del usuario y de sus
usuarios supervisados directamente.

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
la entidad **RolFiltroFuncion**, alias [Funciones por Rol]{.underline}.

La siguiente imagen muestra la página **Registro de Funciones por Rol**
de la aplicación showcase102.

![](./operacion/media/image140.png)

### Parámetros de Funciones Por Rol

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolFuncionPar**, alias [Parámetros de Funciones por Rol]{.underline},
una página de cada modalidad. Dado que la única diferencia entre la
página de consulta y la de registro es que la primera trabaja en
modalidad **Solo Lectura** y la segunda en modalidad **Lectura y
Escritura**, en este documento solo se ilustra la página de registro.
Esta es:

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
de la entidad **RolFuncionPar**, alias [Parámetros de Funciones por
Rol]{.underline}.

La siguiente imagen muestra la página **Registro de Parámetros de
Funciones por Rol** de la aplicación showcase102.

![](./operacion/media/image141.png)

### Favoritos por Rol

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolPagina**, alias [Favoritos por Rol]{.underline}, una página de cada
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
la entidad **RolPagina**, alias [Favoritos por Rol]{.underline}.

La siguiente imagen muestra la página **Registro de Favoritos por Rol**
de la aplicación showcase102.

![](./operacion/media/image142.png)

### Páginas Especiales por Rol

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolPaginaEspecial**, alias [Páginas Especiales por Rol]{.underline},
una página de cada modalidad. Dado que la única diferencia entre la
página de consulta y la de registro es que la primera trabaja en
modalidad **Solo Lectura** y la segunda en modalidad **Lectura y
Escritura**, en este documento solo se ilustra la página de registro.
Esta es:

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
la entidad **RolPaginaEspecial**, alias [Páginas Especiales por
Rol]{.underline}.

La siguiente imagen muestra la página **Registro de Páginas Especiales
por Rol** de la aplicación showcase102.

![](./operacion/media/image143.png)

### Usuarios por Rol

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolUsuario**, alias [Usuarios por Rol]{.underline}, una página de cada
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
la entidad **RolUsuario**, alias [Usuarios por Rol]{.underline}.

La siguiente imagen muestra la página **Registro de Usuarios por Rol**
de la aplicación showcase102.

![](./operacion/media/image144.png)

### Vistas por Rol

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolVistaFuncion**, alias [Vistas por Rol]{.underline}, una página de
cada modalidad. Dado que la única diferencia entre la página de consulta
y la de registro es que la primera trabaja en modalidad **Solo Lectura**
y la segunda en modalidad **Lectura y Escritura**, en este documento
solo se ilustra la página de registro. Esta es:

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
la entidad **RolVistaFuncion**, alias [Vistas por Rol]{.underline}.

La siguiente imagen muestra la página **Registro de Vistas por Rol** de
la aplicación showcase102.

![](./operacion/media/image145.png)

### Disociaciones por Rol

Si, y solo si, el módulo de Control de Acceso compartido por múltiples
aplicaciones, éste incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolAplicacion**, alias [Disociaciones por Rol]{.underline}, una página
de cada modalidad. Dado que la única diferencia entre la página de
consulta y la de registro es que la primera trabaja en modalidad **Solo
Lectura** y la segunda en modalidad **Lectura y Escritura**, en este
documento solo se ilustra la página de registro. Esta es:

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
la entidad **RolAplicacion**, alias [Disociaciones por Rol]{.underline}.

De manera predeterminada, todos los roles están asociados con todas las
aplicaciones. Si hubiese roles que no deban ser utilizados por algunas
aplicaciones, sería necesario disociar esos roles de esas aplicaciones,
agregando disociaciones en esta página.

La siguiente imagen muestra la página **Registro de Disociaciones por
Rol** de la aplicación showcase102.

![](./operacion/media/image146.png)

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
    archivos de tipo \"Detalle\"; si es 0 el usuario no tiene límite.

  - **Límite archivo resumen**: límite de filas al guardar el resultado
    de la consulta, mediante vistas definidas por el usuario, en
    archivos de tipo \"Resumen\"; si es 0 el usuario no tiene límite.

  - **Límite informe detalle**: límite de filas al guardar el resultado
    de la consulta, mediante vistas definidas por el usuario, en
    informes de tipo \"Detalle\"; si es 0 el usuario no tiene límite.

  - **Límite informe resumen**: límite de filas al guardar el resultado
    de la consulta, mediante vistas definidas por el usuario, en
    informes de tipo \"Resumen\"; si es 0 el usuario no tiene límite.

  - **Límite informe gráfico**: límite de filas al guardar el resultado
    de la consulta, mediante vistas definidas por el usuario, en
    informes de tipo \"Gráfico\"; si es 0 el usuario no tiene límite.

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
    informes en formatos editables, tales como CSV, TSV, RTF, ODT, ODS,
    HTML, DOCX, PPTX y XLSX. Activando esta opción, el usuario solo
    podrá descargar y/o generar archivos en formatos no-editables, como
    PDF.

Los procesos de negocio de la entidad **Usuario** son:

- **Copiar**: copia un usuario con otro código y nombre; la copia
  incluye los roles del usuario, pero no el password.

- **Asignar password**: asigna una nueva contraseña a un usuario. Esta
  función solo está disponible cuando se utiliza el mecanismo de
  autenticación JDBC, el cual utiliza las credenciales almacenadas en la
  base de datos de la aplicación.

- **Designar súper-****auditor**: designa un usuario como súper-auditor.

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

![](./operacion/media/image147.png)

#### Registro detallado de Usuarios

La página **Registro detallado de Usuarios** es un [Detalle de
Registro](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **Usuario**.

La siguiente imagen muestra la página **Registro detallado de Usuarios**
de la aplicación showcase102.

![](./operacion/media/image148.png)

#### Registro jerárquico de Usuarios

La página **Registro jerárquico de Usuarios** es un [Árbol de
Registro](#páginas-de-presentación-árbol) que trabaja con registros de
la entidad **Usuario**.

La siguiente imagen muestra la página **Registro jerárquico de
Usuarios** de la aplicación showcase102.

![](./operacion/media/image149.png)

#### Procesamiento de Usuarios

La página **Procesamiento de Usuarios** es una [Consola de
Procesamiento](#consolas-de-procesamiento) que trabaja con registros de
la entidad **Usuario**.

La siguiente imagen muestra la página **Procesamiento de Usuarios** de
la aplicación showcase102.

![](./operacion/media/image150.png)

### Roles por Usuario

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**RolUsuario**, alias [Roles por Usuario]{.underline}, una página de
cada modalidad. Dado que la única diferencia entre la página de consulta
y la de registro es que la primera trabaja en modalidad **Solo Lectura**
y la segunda en modalidad **Lectura y Escritura**, en este documento
solo se ilustra la página de registro. Esta es:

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
la entidad **RolUsuario**, alias [Roles por Usuario]{.underline}.

La siguiente imagen muestra la página **Registro de Roles por Usuario**
de la aplicación showcase102.

![](./operacion/media/image151.png)

### Módulos por Usuario

El módulo de Control de Acceso incluye [páginas de consulta y
registro](#páginas-de-consulta-y-registro) para la entidad
**UsuarioModulo**, alias [Módulos por Usuario]{.underline}, una página
de cada modalidad. Dado que la única diferencia entre la página de
consulta y la de registro es que la primera trabaja en modalidad **Solo
Lectura** y la segunda en modalidad **Lectura y Escritura**, en este
documento solo se ilustra la página de registro. Esta es:

- [Registro de Módulos por Usuario](#registro-de-módulos-por-usuario)

La página permite agregar, editar y eliminar registros de la entidad
**UsuarioModulo**.

Las principales propiedades de la entidad **UsuarioModulo** son:

- **Módulo**: módulo al que se asocia el usuario.

- **Usuario**: usuario que se asocia al módulo.

#### Registro de Módulos por Usuario

La página **Registro de Módulos por Usuario** es una [Tabla de
Registro](#páginas-de-presentación-tabular) que trabaja con registros de
la entidad **UsuarioModulo**, alias [Módulos por Usuario]{.underline}.

La siguiente imagen muestra la página **Registro de Módulos por
Usuario** de la aplicación showcase102.

![](./operacion/media/image152.png)

### Passkeys

El módulo de Control de Acceso incluye una página tabular de consulta y
registro para la entidad **UsuarioPasskey**, alias
[Passkeys]{.underline}. Esta página permite, consultar, modificar y
eliminar registros de la entidad **UsuarioPasskey**. Para agregar se
debe utilizar la función **Cambiar/Agregar passkey** de la página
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
la entidad **UsuarioPasskey**, alias [Passkeys]{.underline}.

La siguiente imagen muestra la página **Registro de Passkeys** de la
aplicación showcase102.

![](./operacion/media/image153.png)

### Atributos Ajustables de la Aplicación

El módulo de Control de Acceso incluye una página de registro detallado
para la entidad **AtributoAplicacionAjustable**, alias [Atributos
Ajustables de la Aplicación]{.underline}.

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
alias [Atributos Ajustables de la Aplicación]{.underline}.

La siguiente imagen muestra la página **Registro detallado de Atributos
Ajustables de la Aplicación** de la aplicación showcase102.

![](./operacion/media/image154.png)

### Tipos de Accesos Anómalos

El módulo de Control de Acceso incluye una página de registro para la
entidad **TipoAccesoAnomalo**, alias [Tipos de Accesos
Anómalos]{.underline}.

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
la entidad **TipoAccesoAnomalo**, alias [Tipos de Accesos
Anómalos]{.underline}.

La siguiente imagen muestra la página **Registro de Tipos de Accesos
Anómalos** de la aplicación showcase102.

![](./operacion/media/image155.png)

### Asociaciones Usuario/Tipos de Accesos Anómalos

El módulo de Control de Acceso incluye una página de registro para la
entidad **UsuarioTipoAccesoAnomalo**, alias [Asociaciones Usuario/Tipos
de Accesos Anómalos]{.underline}. La página permite agregar, modificar y
eliminar registros de la entidad **UsuarioTipoAccesoAnomalo**. Los
cambios tienen efecto después que finaliza el período de monitoreo en
curso.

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
[Asociaciones Usuario/Tipos de Accesos Anómalos]{.underline}.

La siguiente imagen muestra la página **Registro de Asociaciones
Usuario/Tipos de Accesos Anómalos** de la aplicación showcase102.

![](./operacion/media/image156.png)

### Accesos Anómalos

El módulo de Control de Acceso incluye una página de consulta para la
entidad **AccesoAnomalo**, alias [Accesos Anómalos]{.underline}.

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

![](./operacion/media/image157.png)

### Páginas Especiales

El módulo de Control de Acceso incluye una página de consulta para la
entidad **PaginaEspecial**, alias [Páginas Especiales]{.underline}. Esta
página permite, además de consultar los registros de la entidad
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

![](./operacion/media/image158.png)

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
[Archivos Adjuntos]{.underline}.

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
la entidad **ArchivoAdjunto**, alias [Archivos Adjuntos]{.underline}.

La siguiente imagen muestra la página **Consulta de Archivos Adjuntos**
de la aplicación showcase102.

![](./operacion/media/image159.png)

#### Consulta detallada de Archivos Adjuntos

La página **Consulta detallada de Archivos Adjuntos** es un [Detalle de
Consulta](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **ArchivoAdjunto**, alias [Archivos Adjuntos]{.underline}.

La siguiente imagen muestra la página **Consulta detallada de Archivos
Adjuntos** de la aplicación showcase102.

![](./operacion/media/image160.png)

### Bitácora de Funciones

Puede ver los rastros de auditoría de la ejecución de operaciones de
registro y procesos de negocio, síncronos o asíncronos, en las páginas
[Consulta de Rastros de Auditoría de
Funciones](#consulta-de-rastros-de-auditoría-de-funciones) y [Consulta
detallada de Rastros de Auditoría de
Funciones](#consulta-detallada-de-rastros-de-auditoría-de-funciones).
Ambas páginas trabajan con instancias de la entidad **RastroFuncion**,
alias [Rastros de Función]{.underline}. Por otra parte, la página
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
alias [Parámetros de Rastro de Función]{.underline}. Por otra parte, la
página [Procesamiento de Rastros de Auditoría de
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
registros de la entidad **RastroFuncion**, alias [Rastros de
Función]{.underline}.

La siguiente imagen muestra la página **Consulta de Rastros de Auditoría
de Funciones** de la aplicación showcase102.

![](./operacion/media/image161.png)

#### Consulta detallada de Rastros de Auditoría de Funciones 

La página **Consulta detallada de Rastros de Auditoría de Funciones** es
un [Detalle de Consulta](#páginas-de-presentación-forma) que trabaja con
registros de la entidad **RastroFuncion**, alias [Rastros de
Función]{.underline}.

La siguiente imagen muestra la página **Consulta detallada de Rastros de
Auditoría de Funciones** de la aplicación showcase102.

![](./operacion/media/image162.png)

#### Procesamiento de Rastros de Auditoría de Funciones

La página **Procesamiento de Rastros de Auditoría de Funciones** es una
[Consola de Procesamiento](#consolas-de-procesamiento) que trabaja con
registros de la entidad **RastroFuncion**, alias [Rastros de
Función]{.underline}.

La siguiente imagen muestra la página **Procesamiento de Rastros de
Auditoría de Funciones** de la aplicación showcase102.

![](./operacion/media/image163.png)

#### Consulta de Rastros de Auditoría de Parámetros

La página **Consulta de Rastros de Auditoría de Parámetros** es una
[Tabla de Consulta](#páginas-de-presentación-tabular) que trabaja con
registros de la entidad **RastroFuncionPar**, alias [Parámetros de
Rastro de Función]{.underline}.

La siguiente imagen muestra la página **Consulta de Rastros de Auditoría
de Parámetros** de la aplicación showcase102.

![](./operacion/media/image164.png)

#### Consulta detallada de Rastros de Auditoría de Parámetros

La página **Consulta detallada de Rastros de Auditoría de Parámetros**
es un [Detalle de Consulta](#páginas-de-presentación-forma) que trabaja
con registros de la entidad **RastroFuncionPar**, alias [Parámetros de
Rastro de Función]{.underline}.

La siguiente imagen muestra la página **Consulta detallada de Rastros de
Auditoría de Parámetros** de la aplicación showcase102.

![](./operacion/media/image165.png)

#### Procesamiento de Rastros de Auditoría de Parámetros

La página **Procesamiento de Rastros de Auditoría de Parámetros** es una
[Consola de Procesamiento](#consolas-de-procesamiento) que trabaja con
registros de la entidad **RastroFuncionPar**, alias [Parámetros de
Rastro de Función]{.underline}.

La siguiente imagen muestra la página **Procesamiento de Rastros de
Auditoría de Parámetros** de la aplicación showcase102.

![](./operacion/media/image166.png)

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
alias [Rastros de Informe]{.underline}. Por otra parte, la página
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
de la entidad **RastroInforme**, alias [Rastros de Informe]{.underline}.

La siguiente imagen muestra la página **Consulta de Rastros de Auditoría
de Informes** de la aplicación showcase102.

![](./operacion/media/image167.png)

#### Consulta detallada de Rastros de Auditoría de Informes

La página **Consulta detallada de Rastros de Auditoría de Informes** es
un [Detalle de Consulta](#páginas-de-presentación-forma) que trabaja con
registros de la entidad **RastroInforme**, alias [Rastros de
Informe]{.underline}.

La siguiente imagen muestra la página **Consulta detallada de Rastros de
Auditoría de Informes** de la aplicación showcase102.

![](./operacion/media/image168.png)

#### Procesamiento de Rastros de Auditoría de Informes

La página **Procesamiento de Rastros de Auditoría de Informes** es una
[Consola de Procesamiento](#consolas-de-procesamiento) que trabaja con
registros de la entidad **RastroInforme**, alias [Rastros de
Informe]{.underline}.

La siguiente imagen muestra la página **Procesamiento de Rastros de
Auditoría de Informes** de la aplicación showcase102.

![](./operacion/media/image169.png)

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
alias [Rastros de Proceso]{.underline}.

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
de la entidad **RastroProceso**, alias [Rastros de Proceso]{.underline}.

La siguiente imagen muestra la página **Consulta de Rastros de Auditoría
de Procesos** de la aplicación showcase102.

![](./operacion/media/image170.png)

#### Consulta detallada de Rastros de Auditoría de Procesos

La página **Consulta detallada de Rastros de Auditoría de Procesos** es
un [Detalle de Consulta](#páginas-de-presentación-forma) que trabaja con
registros de la entidad **RastroProceso**, alias [Rastros de
Proceso]{.underline}.

La siguiente imagen muestra la página **Consulta detallada de Rastros de
Auditoría de Procesos** de la aplicación showcase102.

![](./operacion/media/image171.png)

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
alias [Rastros de Proceso Nativo]{.underline}.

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
[Rastros de Proceso Nativo]{.underline}.

La siguiente imagen muestra la página **Consulta de Rastros de Auditoría
de Procesos Nativos Activos** de la aplicación showcase102.

![](./operacion/media/image172.png)

#### Consulta detallada de Rastros de Auditoría de Procesos Nativos Activos

La página **Consulta detallada de Rastros de Auditoría de Procesos
Nativos Activos** es un [Detalle de
Consulta](#páginas-de-presentación-forma) que trabaja con registros de
la entidad **RastroProcesoNativo**, alias [Rastros de Proceso
Nativo]{.underline}.

La siguiente imagen muestra la página **Consulta detallada de Rastros de
Auditoría de Procesos Nativos Activos** de la aplicación showcase102.

![](./operacion/media/image173.png)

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

Representación informática de una "cosa", \"objeto\" o "evento" del
mundo real con existencia independiente, es decir, que se diferencia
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
