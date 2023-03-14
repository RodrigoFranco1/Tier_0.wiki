# Introducción a Aplicaciones Web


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
Host | github.com | El host significa la ubicación del recurso, puede ser un nombre de dominio o una dirección IP
Puerto| :80 | The Port is separated from the Host by a colon (:). If no port is specified, http schemes default to port 80 and https default to port 443
Ruta| /dashboard.php | This points to the resource being accessed, which can be a file or a folder. If there is no path specified, the server returns the default index (e.g. index.html).
Query String | ?login=true | The query string starts with a question mark (?), and consists of a parameter (e.g. login) and a value (e.g. true). Multiple parameters can be separated by an ampersand (&).
Fragments | #status | Fragments are processed by the browsers on the client-side to locate sections within the primary resource (e.g. a header or section on the page).

<!--EndFragment-->
</body>
</html>