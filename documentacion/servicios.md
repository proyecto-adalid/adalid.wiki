Proyecto Adalid, Plataforma jee2, versión 7.0\
Uso de Servicios en la Nube
==============================================

# Tabla de Contenido

[Uso de Google reCAPTCHA](#uso-de-google-recaptcha)

[Generación y Refinación de la
Aplicación](#generación-y-refinación-de-la-aplicación)

[Configuración del Servidor de
Aplicaciones](#configuración-del-servidor-de-aplicaciones)

[Uso de Google Maps Embed](#uso-de-google-maps-embed)

[Generación y Refinación de la
Aplicación](#generación-y-refinación-de-la-aplicación-1)

[Configuración del Servidor de
Aplicaciones](#configuración-del-servidor-de-aplicaciones-1)

[Uso de Google Sign-In (Acceso con
Google)](#uso-de-google-sign-in-acceso-con-google)

[Generación y Refinación de la
Aplicación](#generación-y-refinación-de-la-aplicación-2)

[Configuración del Servidor de
Aplicaciones](#configuración-del-servidor-de-aplicaciones-2)

[Uso de Google Authenticator (Autenticador de
Google)](#uso-de-google-authenticator-autenticador-de-google)

[Generación y Refinación de la
Aplicación](#generación-y-refinación-de-la-aplicación-3)

[Configuración del Servidor de
Aplicaciones](#configuración-del-servidor-de-aplicaciones-3)

[Uso de Google Cloud Storage](#uso-de-google-cloud-storage)

[Generación y Refinación de la
Aplicación](#generación-y-refinación-de-la-aplicación-4)

[Configuración del Servidor de
Aplicaciones](#configuración-del-servidor-de-aplicaciones-4)

[Uso de Telemo SMS](#uso-de-telemo-sms)

[Generación y Refinación de la
Aplicación](#generación-y-refinación-de-la-aplicación-5)

[Configuración del Servidor de
Aplicaciones](#configuración-del-servidor-de-aplicaciones-5)

[Uso de Twilio SMS](#uso-de-twilio-sms)

[Instalación de Twilio SMS](#instalación-de-twilio-sms)

[Generación y Refinación de la
Aplicación](#generación-y-refinación-de-la-aplicación-6)

[Configuración del Servidor de
Aplicaciones](#configuración-del-servidor-de-aplicaciones-6)

# Uso de Google reCAPTCHA

## Generación y Refinación de la Aplicación

Para utilizar [Google
reCAPTCHA](https://developers.google.com/recaptcha?hl=es-419) en una
aplicación generada con la plataforma **jee2** de Adalid, es necesario:

- Obtener el par de claves de reCAPTCHA para su sitio. El par consta de
  una clave de sitio y una clave secreta (en inglés: *site key* y
  *secret key*, respectivamente). La clave de sitio se utiliza para
  mostrar el *widget* en su sitio. La clave secreta autoriza la
  comunicación entre sus aplicaciones y el servidor de reCAPTCHA para
  verificar la respuesta del usuario. La clave secreta debe mantenerse
  protegida por motivos de seguridad. Para más información sobre cómo
  obtener las claves de reCAPTCHA, consulta la página [Guía para
  desarrolladores](https://developers.google.com/recaptcha/intro?hl=es-419).

- Generar la aplicación indicando que requiere acceso a internet y a
  Google reCAPTCHA. Para ello utilice los métodos
  **setInternetAccessAllowed**, **setProjectRecaptchaEnabled** y,
  opcionalmente, **setProjectRecaptchaSiteVerificationEnabled**, en el
  método **configureGenerator** del proyecto Maestro, como se muestra a
  continuación:

``` java
setInternetAccessAllowed(true);
setProjectRecaptchaEnabled(true);
setProjectRecaptchaSiteVerificationEnabled(true);
```

- Generar la aplicación indicando la clave de sitio de Google reCAPTCHA
  previamente obtenida para su sitio. En caso de no especificar la clave
  de sitio, se utilizará la clave de sitio de prueba de reCAPTCHA
  `(6LeIxAcTAAAAAJcZVRqyHh71UMIEGNQ_MXjiZKhI)`, la cual se puede
  utilizar en combinación con la clave secreta de prueba (vea
  [Configuración del Servidor de
  Aplicaciones](#configuración-del-servidor-de-aplicaciones) más
  adelante). Con las claves de prueba el widget nunca presenta un
  desafío (CAPTCHA) y todas las solicitudes de verificación son
  aprobadas. Por favor utilice esas claves solo para pruebas.\
  \
  Para establecer la clave de sitio utilice el método
  **setGoogleRecaptchaSiteKey**, en el método **configureGenerator** del
  proyecto Maestro, como se muestra a continuación:

``` java
setGoogleRecaptchaSiteKey("6LeIxAcTAAAAAJcZVRqyHh71UMIEGNQ_MXjiZKhI");
```

## Configuración del Servidor de Aplicaciones

Para utilizar Google reCAPTCHA en una aplicación generada con la
plataforma **jee2** de Adalid, también es necesario configurar el
servidor de aplicaciones en el que se ejecuta la aplicación.

Primero, e independientemente del servidor de aplicaciones, si habilitó
la verificación del servidor al utilizar Google reCAPTCHA (ejecutando
setProjectRecaptchaSiteVerificationEnabled(true) en el proyecto
Maestro), es necesario suministrar su clave secreta. Para ello debe
escoger una de las siguientes opciones:

- Añadir la propiedad **google.recaptcha.secret.key** a las propiedades
  del sistema del servidor de aplicaciones; el valor de la propiedad
  sería su clave secreta.

<!-- -->

- Almacenar su clave secreta en un archivo ubicado en un directorio al
  cual el servidor de aplicaciones tenga acceso, y añadir la propiedad
  **google.recaptcha.secret.key.file** a las propiedades del sistema del
  servidor de aplicaciones; el valor de la propiedad sería la ruta
  absoluta del archivo.

- Almacenar su clave secreta en un archivo llamado
  **google.recaptcha.secret.key**, en un directorio al que el servidor
  de aplicaciones tenga acceso. La ruta del archivo se determina de esta
  manera: si la propiedad del sistema **credentials.dir** está definida
  y contiene la ruta de un directorio legible, se utiliza esa ruta; de
  lo contrario, se utiliza la ruta del subdirectorio **credenciales**
  del directorio de trabajo del usuario (*user working directory*) del
  servidor de aplicaciones. En Java, El directorio de trabajo del
  usuario corresponde al valor de la propiedad del sistema `user.dir`;
  su valor por defecto es propio del servidor de aplicaciones:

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

Dado que la clave secreta debe mantenerse protegida por motivos de
seguridad, es conveniente restringir el acceso al archivo que la
contiene. Esto aplica a cualquiera de las opciones anteriores, ya que
las propiedades del sistema del servidor de aplicaciones se almacenan en
un archivo del directorio de configuración del servidor.

En el subdirectorio **setup/config/google** del directorio
**management** de la aplicación generada se encuentra un archivo
**google.recaptcha.secret.key** que contiene la clave secreta de prueba
de reCAPTCHA `(6LeIxAcTAAAAAGG-vFI1TnRWxMZNFuojJ4WifJWe)`, la cual se
puede utilizar en combinación con la clave de sitio de prueba de
reCAPTCHA. Con las claves de prueba el *widget* nunca presenta un
desafío (CAPTCHA) y todas las solicitudes de verificación son aprobadas.
<u>Utilice esas claves solo para pruebas</u>.

# Uso de Google Maps Embed

## Generación y Refinación de la Aplicación

Para utilizar el API de [Google Maps
Embed](https://developers.google.com/maps/documentation/embed/get-started?hl=es-419)
en una aplicación generada con la plataforma **jee2** de Adalid, es
necesario:

- Obtener una clave del API para su aplicación. Para más información
  sobre cómo obtener una clave de el API de Google Maps Embed, consulta
  la página [Use API
  Keys](https://developers.google.com/maps/documentation/embed/get-api-key).

- Generar la aplicación indicando que requiere acceso a internet. Para
  ello utilice el método **setInternetAccessAllowed** en el método
  **configureGenerator** del proyecto Maestro, como se muestra a
  continuación:

> `setInternetAccessAllowed(true);`

## Configuración del Servidor de Aplicaciones

Para utilizar el API de Google Maps Embed en una aplicación generada con
la plataforma **jee2** de Adalid, también es necesario configurar el
servidor de aplicaciones en el que se ejecuta la aplicación. La
configuración consiste en suministrar su clave del API. Para ello debe
escoger una de las siguientes opciones:

- Añadir la propiedad **google.maps.embed.api.key** a las propiedades
  del sistema del servidor de aplicaciones; el valor de la propiedad
  sería su clave del API.

<!-- -->

- Almacenar su clave del API en un archivo ubicado en un directorio al
  cual el servidor de aplicaciones tenga acceso, y añadir la propiedad
  **google.maps.embed.api.key.file** a las propiedades del sistema del
  servidor de aplicaciones; el valor de la propiedad sería la ruta
  absoluta del archivo.

- Almacenar su clave del API en un archivo llamado
  **google.maps.embed.api.key**, en un directorio al que el servidor de
  aplicaciones tenga acceso. La ruta del archivo se determina de esta
  manera: si la propiedad del sistema **credentials.dir** está definida
  y contiene la ruta de un directorio legible, se utiliza esa ruta; de
  lo contrario, se utiliza la ruta del subdirectorio **credenciales**
  del directorio de trabajo del usuario (*user working directory*) del
  servidor de aplicaciones. En Java, el directorio de trabajo del
  usuario corresponde al valor de la propiedad del sistema `user.dir`;
  su valor por defecto es propio del servidor de aplicaciones.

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

Dado que la clave del API debe mantenerse protegida por motivos de
seguridad, es conveniente restringir el acceso al archivo que la
contiene. Esto aplica a cualquiera de las opciones anteriores, ya que
las propiedades del sistema del servidor de aplicaciones se almacenan en
un archivo del directorio de configuración del servidor. Aún más
importante que restringir el acceso al archivo que contiene la clave, es
restringir sus opciones de uso. Para más información sobre cómo
restringir su clave del API, consulta la página [Google Maps Platform
best practices: Restricting API
keys](https://cloud.google.com/blog/products/maps-platform/google-maps-platform-best-practices-restricting-api-keys).

# Uso de Google Sign-In (Acceso con Google)

## Generación y Refinación de la Aplicación

Para utilizar el API de [Google
Sign-In](https://developers.google.com/identity/sign-in/web/sign-in?hl=es-419)
en una aplicación generada con la plataforma **jee2** de Adalid, es
necesario:

- Obtener el ID del Cliente OAuth 2.0 definido para su proyecto en la
  consola de [Google Cloud](https://cloud.google.com/?hl=es-419).

- Generar la aplicación indicando que requiere acceso a internet. Para
  ello utilice el método **setInternetAccessAllowed** en el método
  **configureGenerator** del proyecto Maestro, como se muestra a
  continuación:

> `setInternetAccessAllowed(true);`

- Generar la aplicación indicando que permite acceso con Google. Para
  ello utilice el método **setGoogleSignInEnabled** en el método
  **configureGenerator** del proyecto Maestro, como se muestra a
  continuación:

> `setGoogleSignInEnabled(true);`
>
> Una aplicación permite acceso con Google solo si su tipo de dominio de
> seguridad es JDBC.

## Configuración del Servidor de Aplicaciones

Para utilizar el API de Google Sign-In en una aplicación generada con la
plataforma **jee2** de Adalid, también es necesario configurar el
servidor de aplicaciones en el que se ejecuta la aplicación. La
configuración consiste en suministrar el ID del Cliente OAuth 2.0 de su
proyecto. Para ello debe escoger una de las siguientes opciones:

- Añadir la propiedad **google.sign.in.client.id** a las propiedades del
  sistema del servidor de aplicaciones; el valor de la propiedad sería
  el ID del Cliente.

<!-- -->

- Almacenar el ID del Cliente en un archivo ubicado en un directorio al
  cual el servidor de aplicaciones tenga acceso, y añadir la propiedad
  **google.sign.in.client.id.file** a las propiedades del sistema del
  servidor de aplicaciones; el valor de la propiedad sería la ruta
  absoluta del archivo.

- Almacenar el ID del Cliente en un archivo llamado
  **google.sign.in.client.id**, en un directorio al que el servidor de
  aplicaciones tenga acceso. La ruta del archivo se determina de esta
  manera: si la propiedad del sistema **credentials.dir** está definida
  y contiene la ruta de un directorio legible, se utiliza esa ruta; de
  lo contrario, se utiliza la ruta del subdirectorio **credenciales**
  del directorio de trabajo del usuario (*user working directory*) del
  servidor de aplicaciones. En Java, el directorio de trabajo del
  usuario corresponde al valor de la propiedad del sistema `user.dir`;
  su valor por defecto es propio del servidor de aplicaciones.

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

Dado que el ID del Cliente debe mantenerse protegido por motivos de
seguridad, es conveniente restringir el acceso al archivo que lo
contiene. Esto aplica a cualquiera de las opciones anteriores, ya que
las propiedades del sistema del servidor de aplicaciones se almacenan en
un archivo del directorio de configuración del servidor.

Adicionalmente, se puede definir la propiedad del sistema
**google.sign.in.timeout**. Esta propiedad permite especificar el tiempo
de espera (timeout) de conexión al servidor de autenticación, expresado
en segundos. Su valor por omisión es de 60 segundos.

# Uso de Google Authenticator (Autenticador de Google)

## Generación y Refinación de la Aplicación

Para que una aplicación generada con la plataforma **jee2** de Adalid
permita la autenticación de dos fases, utilizando [Google
Authenticator](https://support.google.com/accounts/answer/1066447?hl=es-419&co=GENIE.Platform%3DAndroid)
para obtener códigos de verificación, es necesario:

- Generar la aplicación indicando que permite la autenticación de dos
  fases utilizando Google Authenticator. Para ello utilice el método
  **setGoogleAuthenticatorEnabled** en el método **configureGenerator**
  del proyecto Maestro, como se muestra a continuación:

> `setGoogleAuthenticatorEnabled(true);`

## Configuración del Servidor de Aplicaciones

Para permitir la autenticación de dos fases utilizando Google
Authenticator, también es necesario configurar el servidor de
aplicaciones en el que se ejecuta la aplicación. La configuración
consiste en suministrar la clave requerida por el algoritmo AES-GCM para
cifrar y descifrar los códigos de verificación provistos por Google
Authenticator. Para ello debe escoger una de las siguientes opciones:

- Almacenar la clave AES-GCM en un archivo ubicado en un directorio al
  cual el servidor de aplicaciones tenga acceso, y añadir la propiedad
  **aes.key.file** a las propiedades del sistema del servidor de
  aplicaciones; el valor de la propiedad sería la ruta absoluta del
  archivo.

- Almacenar la clave AES-GCM en un archivo llamado ***alias*.aes.key**,
  donde ***alias*** corresponde al alias del proyecto, en un directorio
  al que el servidor de aplicaciones tenga acceso. La ruta del archivo
  se determina de esta manera: si la propiedad del sistema
  **credentials.dir** está definida y contiene la ruta de un directorio
  legible, se utiliza esa ruta; de lo contrario, se utiliza la ruta del
  subdirectorio **credenciales** del directorio de trabajo del usuario
  (*user working directory*) del servidor de aplicaciones. En Java, el
  directorio de trabajo del usuario corresponde al valor de la propiedad
  del sistema `user.dir`; su valor por defecto es propio del servidor de
  aplicaciones:

<!-- -->

- GlassFish: **GLASSFISH_HOME/domains/domain1/config**

- WildFly: **JBOSS_HOME/bin**

Las propiedades **aes.key.file** y **credentials.dir** se pueden definir
para un proyecto específico o para una suite de proyectos, utilizando el
prefijo ***alias*** o ***suite***, respectivamente; también para todos
los proyectos en el servidor de aplicaciones, omitiendo el prefijo o
utilizando el prefijo **application**. Por ejemplo:

- ***alias*.**<!-- -->**aes.key.file**, donde ***alias*** corresponde al
  alias del proyecto.

- ***suite*.**<!-- -->**aes.key.file**, donde ***suite*** corresponde al
  código de la suite a la que pertenece el proyecto.

- **aes.key.file** o **application.**<!-- -->**aes.key.file**, para
  todos los proyectos.

Dado que las claves AES-GCM deben mantenerse protegidas por motivos de
seguridad, es conveniente restringir el acceso al archivo que las
contiene.

Además, la hora del servidor donde se ejecuta la aplicación debe estar
sincronizada con la hora de los smartphones que utilizan Google
Authenticator; los smartphones pueden sincronizar automáticamente su
hora con los servidores de la red telefónica, los cuales a su vez
normalmente están sincronizados con relojes atómicos. Por consiguiente,
**es necesario que el servidor mantenga su hora actualizada** mediante
el uso de NTP (Network Time Protocol) o un servicio de sincronización
horaria equivalente, que utilice servidores confiables, sincronizados
con relojes atómicos, a fin de garantizar la precisión requerida para la
validación de los códigos de verificación generados por Google
Authenticator.

### Generación del archivo con la clave AES-GCM

Si no dispone de un archivo con una clave AES-GCM, puede utilizar Java
para generarlo. Por ejemplo:

``` java
public class AESKeyGenerator {
    public static void main(String[] args) throws Exception {
        KeyGenerator keyGen = KeyGenerator.getInstance("AES");
        keyGen.init(256);
        SecretKey secretKey = keyGen.generateKey();
        String base64Key =
            Base64.getEncoder().encodeToString(secretKey.getEncoded());
        Path path = Paths.get("aes.key");
        Files.write(path, base64Key.getBytes());
        System.out.println("Clave AES generada y guardada en " + path);
    }
}
```

# Uso de Google Cloud Storage

## Generación y Refinación de la Aplicación

Para utilizar el API de [Google Cloud
Storage](https://cloud.google.com/storage/docs/introduction?hl=es-419)
en una aplicación generada con la plataforma **jee2** de Adalid, es
necesario:

- Obtener el archivo JSON de la [clave de cuenta de
  servicio](https://cloud.google.com/iam/docs/keys-create-delete?hl=es-419#creating)
  para su proyecto en la consola de [Google
  Cloud](https://cloud.google.com/?hl=es-419).

- Generar la aplicación indicando que requiere acceso a internet. Para
  ello utilice el método **setInternetAccessAllowed** en el método
  **configureGenerator** del proyecto Maestro, como se muestra a
  continuación:

> `setInternetAccessAllowed(true);`

- Generar la aplicación indicando que permite almacenar archivos en
  Google Cloud Storage. Para ello utilice el método
  **setGoogleCloudStorageEnabled** en el método **configureGenerator**
  del proyecto Maestro, como se muestra a continuación:

> `setGoogleCloudStorageEnabled(true);`

- Opcionalmente, especificar el nombre del [bucket de Cloud
  Storage](https://cloud.google.com/storage/docs/buckets?hl=es-419).
  Para ello utilice el método **setGoogleCloudStorageBucket** en el
  método **configureGenerator** del proyecto Maestro; por ejemplo:

> `setGoogleCloudStorageBucket("c2bfd017-62cf-be4e-34cc-97b9769b4238");`

Si no se especifica, el nombre del bucket será generado, dando formato
de UUID al hash MD5 del alias del proyecto. Si no existe el bucket con
el nombre especificado o generado, la aplicación lo creará cuando sea
necesario. Sin embargo, para mayor control sobre su configuración, se
recomienda crear el bucket utilizando la consola de Google Cloud y
especificar su nombre para generar la aplicación.

## Configuración del Servidor de Aplicaciones

Para utilizar el API de Google Cloud Storage en una aplicación generada
con la plataforma **jee2** de Adalid, también es necesario configurar el
servidor de aplicaciones en el que se ejecuta la aplicación. La
configuración consiste en suministrar el archivo JSON que contiene la
clave de cuenta de servicio de su proyecto. Para ello debe escoger una
de las siguientes opciones:

- Almacenar el archivo JSON en un directorio al cual el servidor de
  aplicaciones tenga acceso, y añadir la propiedad
  **google.cloud.storage.api.key.json** a las propiedades del sistema
  del servidor de aplicaciones; el valor de la propiedad sería la ruta
  absoluta del archivo.

- Almacenar el archivo JSON con el nombre
  **google.cloud.storage.api.key.json**, en un directorio al que el
  servidor de aplicaciones tenga acceso. La ruta del archivo se
  determina de esta manera: si la propiedad del sistema
  **credentials.dir** está definida y contiene la ruta de un directorio
  legible, se utiliza esa ruta; de lo contrario, se utiliza la ruta del
  subdirectorio **credenciales** del directorio de trabajo del usuario
  (*user working directory*) del servidor de aplicaciones. En Java, el
  directorio de trabajo del usuario corresponde al valor de la propiedad
  del sistema `user.dir`; su valor por defecto es propio del servidor de
  aplicaciones:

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

Dado que las claves de cuenta de servicio deben mantenerse protegidas
por motivos de seguridad, es conveniente restringir el acceso al archivo
JSON que las contiene.

# Uso de Telemo SMS

## Generación y Refinación de la Aplicación

Para utilizar Telemo SMS en una aplicación generada con la plataforma
**jee2** de Adalid, es necesario generar la aplicación indicando que
ésta requiere acceso a internet y a un servidor de mensajería de texto,
y que Telemo Group será el proveedor predeterminado del servicio. Para
ello utilice los métodos **setInternetAccessAllowed**,
**setProjectTextingEnabled** y **setDefaultSMSProvider** en el método
**configureGenerator** del proyecto Maestro, como se muestra a
continuación:

`setInternetAccessAllowed(true);`

setProjectTextingEnabled(true);

setDefaultSMSProvider(ShortMessageServiceProvider. TELEMO_GROUP);

## Configuración del Servidor de Aplicaciones

Para utilizar Telemo SMS en una aplicación generada con la plataforma
**jee2** de Adalid, también es necesario configurar el servidor de
aplicaciones en el que se ejecuta la aplicación. Como primer paso, e
independientemente del servidor de aplicaciones, debe obtener las
credenciales de Telemo SMS para su sitio. Las credenciales constan de
una clave de sitio y una clave encriptada. Estas credenciales son
utilizadas para establecer la comunicación entre sus aplicaciones y el
servidor de Telemo SMS. Las credenciales deben mantenerse protegidas por
motivos de seguridad. Para más información sobre cómo obtener sus
credenciales, consulte la página de [Telemo
Group](https://www.telemogroup.com/). Luego, es necesario suministrar
sus credenciales a sus aplicaciones. Para ello debe escoger una de las
siguientes opciones:

- Añadir la propiedad **telemo.sms.credentials** a las propiedades del
  sistema del servidor de aplicaciones; el valor de la propiedad sería
  su clave de sitio y su clave encriptada, separadas por una barra
  oblicua (/); por ejemplo: `XYZ/f47bb98d6ba744e98106f47225f32290`.

<!-- -->

- Almacenar sus credenciales, en el formato descrito en el punto
  anterior, en un archivo ubicado en un directorio al cual el servidor
  de aplicaciones tenga acceso, y añadir la propiedad
  **telemo.sms.credentials.file** a las propiedades del sistema del
  servidor de aplicaciones; el valor de la propiedad sería la ruta
  absoluta del archivo.

- Almacenar sus credenciales, en el formato descrito en el primer punto,
  en un archivo llamado **telemo.sms.credentials**, en un directorio al
  que el servidor de aplicaciones tenga acceso. La ruta del archivo se
  determina de esta manera: si la propiedad del sistema
  **credentials.dir** está definida y contiene la ruta de un directorio
  legible, se utiliza esa ruta; de lo contrario, se utiliza la ruta del
  subdirectorio **credenciales** del directorio de trabajo del usuario
  (*user working directory*) del servidor de aplicaciones. En Java, el
  directorio de trabajo del usuario corresponde al valor de la propiedad
  del sistema `user.dir`; su valor por defecto es propio del servidor de
  aplicaciones:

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

Dado que las credenciales deben mantenerse protegidas por motivos de
seguridad, es conveniente restringir el acceso al archivo que las
contiene. Esto aplica a cualquiera de las opciones anteriores, ya que
las propiedades del sistema del servidor de aplicaciones se almacenan en
un archivo del directorio de configuración del servidor. A continuación,
compruebe que el valor de la opción **-Duser.country** de la JVM del
servidor de aplicaciones sea el código de su país. Este valor también es
utilizado al enviar mensajes por WhatsApp.

# Uso de Twilio SMS

## Instalación de Twilio SMS

Para instalar Twilio SMS en su computador, consulte la documentación del
proveedor. La página [Programmable Messaging Quickstart for
Java](https://www.twilio.com/docs/sms/quickstart/java) es un buen punto
de partida.

Durante la instalación, tome nota del número telefónico obtenido, del
identificador de su cuenta y el correspondiente token de autenticación.
Todos ellos son necesarios para la configuración del Servidor de
Aplicaciones.

Las aplicaciones generadas con la plataforma jee2 utilizan Maven para
obtener la librería Java de Twilio, de modo que no es necesario ejecutar
el paso *Download the standalone Twilio Java helper library*.

## Generación y Refinación de la Aplicación

Para utilizar Twilio SMS en una aplicación generada con la plataforma
**jee2** de Adalid, es necesario generar la aplicación indicando que
ésta requiere acceso a internet y a un servidor de mensajería de texto,
y que Twilio será el proveedor predeterminado del servicio. Para ello
utilice los métodos **setInternetAccessAllowed**,
**setProjectTextingEnabled** y **setDefaultSMSProvider** en el método
**configureGenerator** del proyecto Maestro, como se muestra a
continuación:

`setInternetAccessAllowed(true);`

setProjectTextingEnabled(true);

setDefaultSMSProvider(ShortMessageServiceProvider.TWILIO);

## Configuración del Servidor de Aplicaciones

Para utilizar Twilio SMS en una aplicación generada con la plataforma
**jee2** de Adalid, también es necesario configurar el servidor de
aplicaciones en el que se ejecuta la aplicación.

Twilio le permite obtener un número telefónico, y genera un
identificador de cuenta (Account String Identifier) y un token de
autenticación (Auth token) cuando crea una cuenta. Estas credenciales
son, para todos los efectos, una clave maestra que se puede utilizar
para realizar cualquier función disponible en la API de Twilio. Las
credenciales deben mantenerse protegidas por motivos de seguridad.

Como parte de la configuración del servidor, es necesario suministrar
sus credenciales a sus aplicaciones. Para ello debe escoger una de las
siguientes opciones:

- Añadir la propiedad **twilio.sms.credentials** a las propiedades del
  sistema del servidor de aplicaciones; el valor de la propiedad sería
  el número telefónico, el identificador de su cuenta y el token de
  autenticación, separados por una barra oblicua (/). Por ejemplo:\
  \
  `19036647850/AC53db671c190a0d9966f63d13a216b2a6/f47bb98d6ba744e98106f47225f32290`.\
  \
  El número telefónico debe ser un número que tenga entre 8 y 15
  dígitos, comenzando con un código de país (de 1 a 3 dígitos), seguido
  de un número de suscriptor global (de 7 a 14 dígitos).

<!-- -->

- Almacenar sus credenciales, en el formato descrito en el punto
  anterior, en un archivo ubicado en un directorio al cual el servidor
  de aplicaciones tenga acceso, y añadir la propiedad
  **twilio.sms.credentials.file** a las propiedades del sistema del
  servidor de aplicaciones; el valor de la propiedad sería la ruta
  absoluta del archivo.

- Almacenar sus credenciales, en el formato descrito en el primer punto,
  en un archivo llamado **twilio.sms.credentials**, en un directorio al
  que el servidor de aplicaciones tenga acceso. La ruta del archivo se
  determina de esta manera: si la propiedad del sistema
  **credentials.dir** está definida y contiene la ruta de un directorio
  legible, se utiliza esa ruta; de lo contrario, se utiliza la ruta del
  subdirectorio **credenciales** del directorio de trabajo del usuario
  (*user working directory*) del servidor de aplicaciones. En Java, el
  directorio de trabajo del usuario corresponde al valor de la propiedad
  del sistema `user.dir`; su valor por defecto es propio del servidor de
  aplicaciones:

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

Dado que las credenciales deben mantenerse protegidas por motivos de
seguridad, es conveniente restringir el acceso al archivo que las
contiene. Esto aplica a cualquiera de las opciones anteriores, ya que
las propiedades del sistema del servidor de aplicaciones se almacenan en
un archivo del directorio de configuración del servidor.

Finalmente, compruebe que el valor de la opción **-Duser.country** de la
JVM del servidor de aplicaciones sea el código de su país. Este valor
también es utilizado al enviar mensajes por WhatsApp.
