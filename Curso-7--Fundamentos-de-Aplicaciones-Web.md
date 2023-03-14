# Introducción a Aplicaciones Web

### Introducción

Las aplicaciones web son aplicaciones interactivas que se ejecutan en navegadores web, donde, generalmente adoptan una arquitectura cliente-servidor para ejecutar y manejar diferentes interacciones. 

Por lo general, tienen componentes frontales (es decir, la interfaz del sitio web, o "lo que el usuario puede ver") que se ejecutan en el lado del cliente ( en el navegador) y otros componentes back-end (como el código fuente de la aplicación web) que se ejecutan en el lado del servidor (servidores y bases de datos).

Esto permite a las organizaciones alojar aplicaciones potentes con un control casi completo en tiempo real sobre su diseño y funcionalidad, a la vez que es accesible en todo el mundo. 
Algunos ejemplos de aplicaciones web típicas incluyen servicios de correo electrónico en línea como Gmail, minoristas en línea como Amazon y procesadores de palabras en línea como Google Docs.

![image](https://user-images.githubusercontent.com/115948997/224885249-c982b856-4b78-441d-950f-95a9e16b8f1a.png)

Las aplicaciones web no son exclusivas de proveedores gigantes como Google o Microsoft, pueden ser desarrolladas por cualquier desarrollador web y alojadas en línea en cualquiera de los servicios de alojamiento comunes, para ser utilizados por cualquier persona en Internet, es por eso que hoy en día tenemos millones de aplicaciones web en todo el Internet, con miles de millones de usuarios que interactúan con ellos todos los días.

### Aplicaciones Web VS Sitios Web

En el pasado, interactuamos con sitios web que son estáticos y no se pueden cambiar en tiempo real. 
Esto significa que los sitios web tradicionales fueron creados estáticamente para representar información específica, y esta información no cambiaría con nuestra interacción. 
Para cambiar el contenido del sitio web, la página correspondiente debe ser editada manualmente por los desarrolladores. Estos tipos de páginas estáticas no contienen funciones y, por lo tanto, no producen cambios en tiempo real. Ese tipo de sitio web también se conoce como Web 1.0.

Por otro lado, la mayoría de los sitios web ejecutan aplicaciones web, o Web 2.0 que presenta contenido dinámico basado en la interacción del usuario. Otra diferencia significativa es que las aplicaciones web son completamente funcionales y pueden realizar varias funcionalidades para el usuario final, mientras que los sitios web carecen de este tipo de funcionalidad. 
Otras diferencias clave entre los sitios web tradicionales y las aplicaciones web incluyen:

* Diseño modular
* Funcionamiento en cualquier tamaño de pantalla
* Ejecución en cualquier plataforma sin optimización

![image](https://user-images.githubusercontent.com/115948997/224885628-6a42a7f8-e99f-44cd-b097-799b087551e6.png)

### Aplicaciones Web vs. Aplicaciones del sistema operativo

A diferencia de las aplicaciones nativas del sistema operativo (native OS), las aplicaciones web son independientes de la plataforma y pueden ejecutarse en un navegador en cualquier sistema operativo. 
Estas aplicaciones web no tienen que instalarse en el sistema de un usuario porque estas aplicaciones web y su funcionalidad se ejecutan de forma remota en el servidor remoto y, por lo tanto, no consumen espacio en el disco duro del usuario final.

Otra ventaja de las aplicaciones web sobre las aplicaciones nativas del sistema operativo es la unidad de versiones, todos los usuarios que acceden a una aplicación web utilizan la misma versión y la misma aplicación web, que pueden actualizarse y modificarse continuamente sin necesidad de enviar actualizaciones a cada usuario. 
Las aplicaciones web se pueden actualizar en una sola ubicación (servidor web) sin desarrollar diferentes versiones para cada plataforma, lo que reduce drásticamente los costos de mantenimiento y soporte eliminando la necesidad de comunicar los cambios a todos los usuarios individualmente.

Por otro lado, las aplicaciones nativas del sistema operativo tienen ciertas ventajas sobre las aplicaciones web, principalmente su velocidad de operación y la capacidad de utilizar bibliotecas nativas del sistema operativo y hardware local. 
A medida que las aplicaciones nativas se construyen para utilizar bibliotecas nativas del sistema operativo, son mucho más rápidas de cargar e interactuar, además, las aplicaciones nativas suelen ser más capaces que las aplicaciones web, ya que tienen una integración más profunda con el sistema operativo y no se limitan solo a las capacidades del navegador.

Sin embargo, las aplicaciones web híbridas y progresivas se están volviendo más comunes. Utilizan marcos modernos para ejecutar aplicaciones web utilizando capacidades y recursos nativos del sistema operativo, lo que los hace más rápidos que las aplicaciones web normales y más capaces.

### La distribución de las aplicaciones web
* * 
Hay muchas aplicaciones web de código abierto utilizadas por organizaciones de todo el mundo que se pueden personalizar para satisfacer las necesidades de cada organización. Algunas aplicaciones web de código abierto comunes incluyen:

* WordPress
* OpenCart
* Joomla

También hay aplicaciones web de 'código cerrado' propietarias, que generalmente son desarrolladas por una organización determinada y luego vendidas a otra organización o utilizadas por organizaciones a través de un modelo de plan de suscripción. 
Algunas aplicaciones web de código cerrado comunes incluyen:

* Wix
* Shopify
* DotNetNuke

### Riesgos de seguridad de las aplicaciones web

Los ataques a aplicaciones web son frecuentes y representan un desafío para la mayoría de las organizaciones con presencia web, independientemente del tamaño, después de todo, por lo general son accesibles desde cualquier país por todo el mundo mediante una conexión a Internet y un navegador web,  ofreciendo una amplia superficie de ataque. 

Hay muchas herramientas automatizadas para escanear y atacar aplicaciones web que, en las manos equivocadas, pueden causar daños significativos. 
A medida que las aplicaciones web se vuelven más complicadas y avanzadas, también lo hace la posibilidad de que las vulnerabilidades críticas se incorporen en su diseño.

Un ataque exitoso de aplicaciones web puede conducir a pérdidas significativas e interrupciones masivas en la operación del negocio. 
Dado que las aplicaciones web se ejecutan en servidores que pueden alojar otra información confidencial y a menudo también están vinculados a bases de datos que contienen datos confidenciales de usuarios o empresas, todos estos datos podrían verse comprometidos si un sitio web es vulnerado con éxito.

Esta es la razón por la que es fundamental para cualquier negocio que utiliza aplicaciones web probar adecuadamente estas aplicaciones y las posibles vulnerabilidades para que de ser necesario puedan parchear con prontitud mientras se comprueba que el parche corrige el defecto y no introduce inadvertidamente cualquier nuevos problemas.

Las pruebas de penetración de aplicaciones web son una habilidad cada vez más crítica para aprender, Cualquier organización que busque proteger sus aplicaciones web orientadas a Internet (e internas) debe someterse a pruebas frecuentes de aplicaciones web e implementar prácticas de codificación seguras en cada etapa del ciclo de vida del desarrollo. 
Para poder utilizar correctamente las aplicaciones web, necesitamos entender cómo funcionan, cómo se desarrollan y qué tipo de riesgo se encuentra en cada capa y componente de la aplicación dependiendo de las tecnologías que usan.

Siempre nos encontraremos con varias aplicaciones web que están diseñadas y configuradas de manera diferente. 
Uno de los métodos más actuales y ampliamente utilizados para probar aplicaciones web es la **Guía de pruebas de seguridad web de OWASP.**

Uno de los procedimientos más comunes es comenzar revisando los componentes del front-end de una aplicación web, como HTML, CSS y JavaScript (también conocido como el front-end trinity o la trinidad del front-end), e intentar encontrar vulnerabilidades como "Sensitive Data Exposure" y "Cross-Site Scripting (XSS)". 
Una vez que todos los componentes del front-end se prueban a fondo, normalmente revisaríamos la funcionalidad principal de la aplicación web y la interacción entre el navegador y el servidor web para enumerar las tecnologías que utiliza el servidor web y buscar fallas explotables. 

Normalmente evaluamos las aplicaciones web desde una perspectiva no autenticada y autenticada (si la aplicación tiene funcionalidad de inicio de sesión) para maximizar la cobertura y revisar cada posible escenario de ataque.

### Sobre atacar aplicaciones web

A día de hoy la mayoría de las empresas, sin importar el tamaño, tiene una o más aplicaciones web dentro de su perímetro externo. 
Estas aplicaciones pueden ser de todo, desde sitios web estáticos simples a blogs impulsados por un "Content Management Systems (CMS)", como WordPress, hasta aplicaciones complicadas con funcionalidad de registro/ inicio de sesión que admite varios roles de usuario, desde usuarios básicos hasta administradores. 

Hoy en día, no es muy común encontrar un host expuesto directamente vulnerable a través de un exploit público (como un servicio vulnerable o una vulnerabilidad de ejecución de código remoto de Windows (RCE), aunque sí llega a suceder). 
Las aplicaciones web proporcionan una gran superficie de ataque, y su naturaleza dinámica significa que están cambiando constantemente (y se pasa por alto) que un cambio en el código relativamente simple puede introducir una vulnerabilidad catastrófica o una serie de vulnerabilidades que pueden ser encadenadas para obtener acceso a datos sensibles o ejecución remota de código en el servidor web u otros hosts en el entorno, como servidores de bases de datos.

No es raro encontrar fallas que pueden conducir directamente a la ejecución de código, como un formulario de carga de archivos que permite la carga de código malicioso o una vulnerabilidad de inclusión de archivos que se puede aprovechar para obtener la ejecución remota de código. 
Una vulnerabilidad bien conocida que todavía es bastante frecuente en varios tipos de aplicaciones web es la inyección SQL (SQLi). 

Este tipo de vulnerabilidad surge del manejo inseguro de la información suministrada por el usuario y puede resultar en acceso a datos sensibles, lectura/escritura de archivos en el servidor de base de datos, e incluso ejecución remota de código.

A menudo encontramos vulnerabilidades de inyección SQL en aplicaciones web que utilizan Active Directory para la autenticación. Si bien, generalmente no podemos aprovechar esto para extraer contraseñas (ya que Active Directory las administra), a menudo podemos extraer la mayoría o todas las direcciones de correo electrónico de usuarios de Active Directory, que a menudo son las mismas que sus nombres de usuario. 

Estos datos se pueden utilizar para realizar un ataque de rociado de contraseñas (password spray) contra portales web que utilizan Active Directory para la autenticación, como VPN o Microsoft Outlook Web Access/ Microsoft 365. Un password spray exitoso a menudo puede resultar en acceso a datos confidenciales como correo electrónico o incluso un punto de acceso directamente en el entorno de la red corporativa.

Este ejemplo muestra el daño que puede surgir de una sola vulnerabilidad de aplicación web, especialmente cuando está "encadenada" para extraer datos de una aplicación que se puede utilizar para atacar otras partes de la infraestructura externa de una empresa. 

Un profesional de infosec completo debe tener un profundo conocimiento de las aplicaciones web y estar tan cómodo atacando aplicaciones web como realizando pruebas de penetración de red y ataques de Active Directory. 
Un probador de penetración con una base sólida en aplicaciones web a menudo puede diferenciarse de sus compañeros y encontrar defectos que otros pueden pasar por alto. 

Comience a familiarizarse con los ataques comunes de aplicaciones web y sus implicaciones. No te preocupes si alguno de estos términos suena extraño en este momento; se volverán más claros a medida que avances y apliques un enfoque iterativo al aprendizaje.

Es imperativo estudiar las aplicaciones web en profundidad y familiarizarse con la forma en que funcionan pilas de aplicaciones diferentes. Veremos ataques a aplicaciones web repetidamente durante nuestro viaje por el curso y en evaluaciones de la vida real. 
Vamos a sumergirnos y aprender la estructura/ función de las aplicaciones web para convertirnos en atacantes mejor informados, diferenciarnos de nuestros compañeros y encontrar defectos que otros puedan pasar por alto. 

# Diseño de Aplicaciones Web

--- Pendiente

# Introducción a Peticiones Web

Las peticiones web (también conocidas como solicitudes web o HTTP requests en inglés) son solicitudes que se envían desde un navegador web o una aplicación cliente a un servidor web con el fin de obtener algún tipo de recurso o contenido.

En términos simples, cuando un usuario ingresa una URL en un navegador web, el navegador envía una solicitud de esa página web al servidor que aloja esa página. El servidor procesa la solicitud y devuelve una respuesta, que puede ser la página web solicitada o algún otro recurso, como una imagen, un archivo de audio o video, etc.

### Principios de HTTP

**EL Protocolo de transferencia HyperText (HTTP)**

Hoy en día, la mayoría de las aplicaciones que utilizamos interactúan constantemente con Internet, tanto web como aplicaciones móviles, la mayoría de las comunicaciones por Internet se realizan con solicitudes web a través del protocolo HTTP. 

HTTP es un protocolo a nivel de aplicación utilizado para acceder a los recursos de la World Wide Web (WWW). El término hipertexto significa texto que contiene enlaces a otros recursos y texto que los lectores pueden interpretar fácilmente.

La comunicación HTTP consiste en un cliente y un servidor, donde el cliente solicita al servidor un recurso y el servidor procesa las solicitudes y devuelve el recurso solicitado. 

El puerto predeterminado para la comunicación HTTP es el puerto 80, aunque esto se puede cambiar a cualquier otro puerto, dependiendo de la configuración del servidor web. 
Las mismas solicitudes se utilizan cuando utilizamos Internet para visitar diferentes sitios web, ingresamos un Nombre de Dominio Completo (FQDN) como un Localizador Uniforme de Recursos (URL) para llegar al sitio web deseado, como www.github.com.

### La URL

Los recursos a través de HTTP se accede a través de una URL, que ofrece muchas más especificaciones que simplemente especificar un sitio web que queremos visitar. Veamos la estructura de una URL:

![image](https://user-images.githubusercontent.com/115948997/224878343-e08a7aad-a410-4a03-8451-d231973ccfeb.png)

Esto es lo que cada componente representa:

<html>
<body>
<!--StartFragment-->

Componente | Ejemplo| Descripción
-- | -- | --
Scheme | http:// https:// | Esto se utiliza para identificar el protocolo al que está accediendo el cliente, y termina con dos puntos y una barra doble (://)
Info del Usuario | admin:password@ | Este es un componente opcional que contiene las credenciales (separadas por dos puntos ':') utilizadas para autenticarse en el host, y se separa del host con un signo at (@)
Host | inlanefreight.com | El host significa la ubicación del recurso, puede ser un nombre de dominio o una dirección IP
Puerto | :80 |El puerto está separado del host por dos puntos (:). Si no se especifica ningún puerto, los esquemas http redireccionan por defecto al puerto 80 y https por defecto al puerto 443
Ruta | /dashboard.php | Esto apunta al recurso al que se está accediendo, que puede ser un archivo o una carpeta. Si no se especifica una ruta de acceso, el servidor devuelve el índice predeterminado (index.html).
Petición | ?login=true | La cadena de consulta comienza con un signo de interrogación (?), y consiste en un parámetro (p.e. login) y un valor (p.e. true). Múltiples parámetros pueden ser separados por un ampersand (&).
Fragmentos| #status | Los fragmentos son procesados por los navegadores en el lado del cliente para localizar secciones dentro del recurso primario (p. ej., un encabezado o sección en la página).

<!--EndFragment-->
</body>
</html>

No todos los componentes son necesarios para acceder a un recurso, los principales campos obligatorios son **el esquema y el host**, sin el cual la solicitud no tendría ningún recurso para solicitar.

### El flujo de HTTP

![image](https://user-images.githubusercontent.com/115948997/224881866-ffa5086d-a0fb-4e06-90eb-064e0dd3574f.png)

El diagrama anterior presenta la anatomía de una solicitud HTTP a un nivel muy alto. 

* La primera vez que un usuario ingresa la URL (inlanefreight.com) en el navegador, envía una solicitud a un servidor DNS (Resolución de nombre de dominio) para resolver el dominio y obtener su IP. 

* El servidor DNS busca la dirección IP para inlanefreight.com y la devuelve. Todos los nombres de dominio deben resolverse de esta manera, ya que un servidor no puede comunicarse sin una dirección IP.

**Nota super importante**: Nuestros navegadores suelen buscar primero los registros en el archivo local '/etc/hosts', y si el dominio solicitado no existe dentro de él, entonces se pondrían en contacto con otros servidores DNS. Podemos usar el '/etc/hosts' para agregar manualmente registros para la resolución de DNS, agregando la IP seguida del nombre de dominio.

* Una vez que el navegador obtiene la dirección IP vinculada al dominio solicitado, envía una solicitud GET al puerto HTTP predeterminado (por ejemplo: 80), pidiendo la ruta '/' root. 
* Luego, el servidor web recibe la solicitud y la procesa. De forma predeterminada, los servidores están configurados para devolver un archivo de índice cuando se recibe una solicitud del directorio raíz '/' .

* En este caso, el contenido de index.html es leído y devuelto por el servidor web como una respuesta HTTP. 

* La respuesta también contiene el código de estado http (ej. 200 OK), que indica que la solicitud se procesó correctamente. 
* Finalmente el navegador web muestra el contenido index.html y lo presenta al usuario.

### cURL 

En este módulo, estaremos enviando solicitudes web a través de dos de las herramientas más importantes para cualquier pentester, un navegador web, como Chrome o Firefox, y la herramienta de línea de comandos cURL.

cURL (URL del cliente) es una herramienta de línea de comandos y biblioteca que soporta principalmente HTTP junto con muchos otros protocolos, lo cual lo convierte en un buen candidato para scripts, así como la automatización, por lo que es esencial para el envío de varios tipos de solicitudes web desde la línea de comandos, que es necesario para muchos tipos de pruebas de penetración web.

Podemos enviar una solicitud HTTP básica a cualquier URL usándola como argumento para cURL, como el siguiente:

`$> curl dominio.com`

![image](https://user-images.githubusercontent.com/115948997/224883556-688302a6-2a89-428d-95a7-a4aceae03f8e.png)

Vemos que cURL no genera el código HTML/JavaScript/CSS, a diferencia de un navegador web, sino que lo imprime en su **formato raw**. 
Sin embargo, como probadores de penetración, estamos principalmente interesados en el contexto de solicitud y respuesta, que generalmente se vuelve mucho más rápido y más conveniente que un navegador web.


También podemos usar cURL para descargar una página o un archivo y mostrar el contenido en un archivo usando la bandera -O. 
Si queremos especificar el nombre del archivo de salida, podemos usar el parámetro -o y especificar el nombre, de lo contrario, podemos usar -O y cURL usará el nombre del archivo remoto, como el siguiente: 

`$> curl -O dominio.com/archivo.extensión`

![image](https://user-images.githubusercontent.com/115948997/224884289-d1bfd58f-3e31-4641-af82-8d0b71335421.png)

Como podemos ver, la salida no se imprimió esta vez, sino que se guardó en el archivo descargado como index.html. 
Notamos que cURL todavía imprimía algún estado mientras procesaba la solicitud. 
Podemos silenciar el estado con la opción -s, como la siguiente:

`$> curl -O -s dominio.com/archivo.extensión`

![image](https://user-images.githubusercontent.com/115948997/224884495-60a7d7cb-4fa9-4976-8e2f-63b704350181.png)

Esta vez, cURL no imprimió nada, ya que la salida se guardó en el archivo index.html. Finalmente, podemos usar la bandera -h para ver qué otras opciones podemos usar con cURL:

![image](https://user-images.githubusercontent.com/115948997/224884625-6788ec98-9356-41bd-8bab-00a5dc172a24.png)

Como se menciona en el mensaje anterior, podemos usar --help all para imprimir un menú de ayuda más detallado, o --help [opción] (e.g. -h http) para imprimir la ayuda detallada de una bandera específica. 
Si alguna vez necesitamos leer documentación más detallada, podemos usar man curl para ver la página completa del manual de cURL.

En las próximas secciones, cubriremos la mayoría de las opciones anteriores y veremos donde podríamos usar cada una de ellas.


Flaw	Real-world Scenario
[SQL injection](https://owasp.org/www-community/attacks/SQL_Injection)	Obtaining Active Directory usernames and performing a password spraying attack against a VPN or email portal.
[File Inclusion](https://owasp.org/www-project-web-security-testing-guide/v42/4-Web_Application_Security_Testing/07-Input_Validation_Testing/11.1-Testing_for_Local_File_Inclusion)	Reading source code to find a hidden page or directory which exposes additional functionality that can be used to gain remote code execution.
[Unrestricted File Upload](https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload)	A web application that allows a user to upload a profile picture that allows any file type to be uploaded (not just images). This can be leveraged to gain full control of the web application server by uploading malicious code.
[Insecure Direct Object Referencing (IDOR)](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)	When combined with a flaw such as broken access control, this can often be used to access another user's files or functionality. An example would be editing your user profile browsing to a page such as /user/701/edit-profile. If we can change the 701 to 702, we may edit another user's profile!
[Broken Access Control](https://owasp.org/www-project-top-ten/2017/A5_2017-Broken_Access_Control)	Another example is an application that allows a user to register a new account. If the account registration functionality is designed poorly, a user may perform privilege escalation when registering. Consider the POST request when registering a new user, which submits the data username=bjones&password=Welcome1&email=bjones@inlanefreight.local&roleid=3. What if we can manipulate the roleid parameter and change it to 0 or 1. We have seen real-world applications where this was the case, and it was possible to quickly register an admin user and access many unintended features of the web application.