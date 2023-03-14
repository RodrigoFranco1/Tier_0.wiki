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

