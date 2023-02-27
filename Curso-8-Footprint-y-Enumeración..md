# Principios sobre la enumeración. 

Enumeración es un término ampliamente utilizado en la seguridad informática, este representa la recopilación de información mediante métodos activos (escaneos) y pasivos (uso de proveedores externos).La enumeración es un bucle en el que recopilamos repetidamente información basada en los datos que tenemos o ya hemos descubierto.

La información puede obtenerse de dominios, direcciones IP, servicios accesibles y muchas otras fuentes.

Una vez que hemos identificado objetivos en la infraestructura de nuestros clientes, necesitamos examinar los servicios y protocolos individuales.
En la mayoría de los casos, se trata de servicios que permiten la comunicación entre los clientes, la infraestructura, la administración y los empleados.

Si imaginamos que hemos sido contratados para investigar la seguridad informática de una empresa, comenzaremos a desarrollar una comprensión general de la funcionalidad de la empresa. Por ejemplo, necesitamos entender cómo está estructurada la empresa, qué servicios y proveedores de terceros utiliza, qué medidas de seguridad pueden estar en su lugar y más. Aquí es donde esta etapa puede ser un poco incomprendida porque la mayoría de la gente se centra en lo obvio y trata de forzar su camino en los sistemas de la empresa en lugar de entender cómo se establece la infraestructura y qué aspectos técnicos y servicios son necesarios para poder ofrecer una servicio específico.

**En esta fase nuestro objetivo no es atacara los sistemas, es  encontrar todas las formas de llegar a el.**

Los principios de enumeración se basan en algunas preguntas que facilitarán todas nuestras investigaciones en cualquier situación concebible. En la mayoría de los casos, el enfoque principal de muchos probadores de penetración es en lo que pueden ver y no en lo que no pueden ver.

Sin embargo, incluso lo que no podemos ver es relevante para nosotros y puede ser de gran importancia. La diferencia aquí es que empezamos a ver los componentes y aspectos que no son visibles a primera vista con nuestra experiencia.

* ¿Qué podemos ver?
* ¿Qué razones existen para verlo?
* ¿Qué significa el hecho de ver lo que vemos?
* ¿Qué ganamos con ello?
* ¿Cómo vamos a usarlo?
* ¿Qué no podemos ver?
* ¿Qué razones puede haber para que no veamos?
* ¿Qué significa el hecho de no poder ver lo que buscamos?

Un aspecto importante que no debe confundirse aquí es que siempre hay excepciones a las normas. Sin embargo, los principios no cambian. Otra ventaja de estos principios es que podemos ver en las tareas prácticas que no nos faltan habilidades de prueba de penetración sino comprensión técnica cuando de repente no sabemos cómo proceder porque nuestra tarea principal no es explotar las máquinas sino encontrar cómo pueden ser explotado.

Los principios de la enumeración son: 

1. Hay más de lo que parece, considera varios puntos de vista.
2. Distinguir entre lo que vemos y lo que no vemos.
3. Siempre hay formas de obtener más información. 
4. Comprende el objetivo.

## Enumeración con Nmap. 

![image](https://user-images.githubusercontent.com/115948997/221697486-1d28d29b-4d7e-4839-bc4d-250e573e8918.png)


Network Mapper (Nmap) es una herramienta de análisis de redes de código abierto y auditoría de seguridad escrita en C, C++, Python y Lua. 

Está diseñado para escanear redes e identificar qué hosts están disponibles en la red utilizando paquetes sin procesar, y servicios y aplicaciones, incluyendo el nombre y la versión, cuando sea posible. También puede identificar los sistemas operativos y las versiones de estos hosts. Además de otras características, Nmap también ofrece capacidades de escaneo que pueden determinar si los filtros de paquetes, firewalls o sistemas de detección de intrusiones (IDS) están configurados según sea necesario.

La herramienta es una de las herramientas más utilizadas por los administradores de redes y especialistas en seguridad informática. Se utiliza para:

* Auditoría de los aspectos de seguridad de las redes
* Simular pruebas de penetración
* Compruebe los ajustes y configuraciones de firewall e IDS
* Tipos de conexiones posibles
* Cartografía de redes
* Análisis de respuesta
* Identificar los puertos abiertos
* Evaluación de la vulnerabilidad también.

### Arquitectura de Nmap
Nmap ofrece muchos tipos diferentes de escaneos que se pueden utilizar para obtener varios resultados sobre nuestros objetivos. Básicamente, Nmap se puede dividir en las siguientes técnicas de escaneo:

Descubrimiento del anfitrión
Exploración de puertos
Enumeración y detección de servicio
Detección de SO
Interacción con el servicio de destino (Nmap Scripting Engine)

### Syntaxis General: 

* **$> nmap <tipo de escaneo> <opciones> <objetivo>**

## Footprint de servicios FTP

El protocolo de transferencia de archivos (FTP) es uno de los protocolos más antiguos de Internet. El FTP se ejecuta dentro de la capa de aplicación de la pila de protocolos TCP/IP. 
Estos protocolos también funcionan con el apoyo de navegadores o clientes de correo electrónico para realizar sus servicios. 
También hay programas especiales de FTP para el protocolo de transferencia de archivos.

### Funcionamiento 

Imaginemos que queremos subir archivos locales a un servidor y descargar otros archivos usando el protocolo FTP. En una conexión FTP, se abren dos canales. Primero, el cliente y el servidor establecen un canal de control a través del puerto TCP 21 (por lo regular).

El cliente envía comandos al servidor y el servidor devuelve los códigos de estado. Entonces ambos participantes de comunicación pueden establecer el canal de datos a través del puerto TCP 20. 
Este canal se utiliza exclusivamente para la transmisión de datos, y el protocolo vigila los errores durante este proceso. Si una conexión se interrumpe durante la transmisión, el transporte puede reanudarse después de restablecer el contacto.

FTP activo y pasivo: En la variante activa, el cliente establece la conexión descrita a través del puerto TCP 21 e informa al servidor a través del cual el servidor puede transmitir sus respuestas. Sin embargo, si un firewall protege al cliente, el servidor no puede responder porque todas las conexiones externas están bloqueadas. Para ello, se ha desarrollado el modo pasivo.

En el modo pasivo, el servidor anuncia un puerto a través del cual el cliente puede establecer el canal de datos. Dado que el cliente inicia la conexión en este método, el firewall no bloquea la transferencia (reverse shell).

![image](https://user-images.githubusercontent.com/115948997/221686021-78b9a1f2-8559-4871-9cc0-383217d32bcd.png)


El FTP conoce diferentes comandos y códigos de estado. No todos estos comandos se implementan consistentemente en el servidor. Por ejemplo, el lado del cliente instruye al lado del servidor para cargar o descargar archivos, organizar directorios o eliminar archivos. El servidor responde en cada caso con un código de estado que indica si el comando se implementó correctamente. Una lista de posibles códigos de estado se puede encontrar aquí.

Normalmente, necesitamos credenciales para usar FTP en un servidor. También necesitamos saber que FTP es un protocolo de texto claro que a veces puede ser "espiado" si las condiciones en la red son correctas.

Sin embargo, también existe la posibilidad de que un servidor ofrezca FTP anónimo, donde el operador del servidor permite a cualquier usuario cargar o descargar archivos a través de FTP sin usar credenciales. Dado que hay riesgos de seguridad asociados con un servidor FTP público, las opciones para los usuarios suelen ser limitadas en los perfiles anonimos.

### Comandos para trabajar con FTP

* connect - Establece el host remoto, y opcionalmente el puerto, para las transferencias de archivos.
* get - Transfiere un archivo o conjunto de archivos desde el host remoto al host local.
* put - Transfiere un archivo o conjunto de archivos desde el host local al host remoto.
* quit o exit - Sale de ftp.
* status -  Muestra el estado actual de ftp, incluyendo el modo de transferencia actual (ascii o binario), estado de conexión y así sucesivamente.
* verbose - Activa o desactiva el modo detallado, que muestra información adicional durante la transferencia de archivos.

### Configuraciones peligrosas en un servidor FTP. 

Hay muchas configuraciones relacionadas con la seguridad que podemos hacer en cada servidor FTP. Estos pueden tener varios propósitos, como probar conexiones a través de los firewalls, probar rutas y mecanismos de autenticación.

Uno de estos mecanismos de autenticación es el usuario anónimo, esto se utiliza a menudo para permitir que todos en la red interna compartan archivos y datos sin acceder a los ordenadores de los demás. 
En el archivo de configuración de vsFTPd, la configuración opcional que se puede agregar para el inicio de sesión anónimo y sus interacciones se ven así:

* anonymous_enable=YES Permite el inicio de sesión anónimo
* anon_upload_enable=YES Permite subir archivos de forma anónima
* anon_mkdir_write_enable=YES Permite a los anónimos crear nuevos directorios
* no_anon_password=YES No pedir una contraseña anónima
* anon_root=/home/username/ftp Directorio para anónimo.
* write_enable=YES Permitir el uso de comandos FTP: STOR, DELE, RNFR, RNTO, MKD, RMD, APPE y SITE

![image](https://user-images.githubusercontent.com/115948997/221689513-9ae54694-c625-4041-b049-53ceb4b9c29c.png)


Con el cliente FTP estándar (ftp), podemos acceder al servidor FTP en consecuencia e iniciar sesión con el usuario anónimo si se han utilizado los valores mostrados anteriormente. 
El uso de la cuenta anónima puede ocurrir en entornos internos e infraestructuras donde todos los participantes son conocidos. El acceso a este tipo de servicio se puede configurar temporalmente o con la configuración para acelerar el intercambio de archivos.

Tan pronto como nos conectamos al servidor vsFTPd, el código de respuesta 220 se muestra con el banner del servidor FTP. A menudo este banner contiene la descripción del servicio e incluso la versión del mismo.

Una de las configuraciones más comunes de los servidores FTP es permitir el acceso anónimo, que no requiere credenciales legítimas, pero proporciona acceso a algunos archivos. 

**Incluso si no podemos descargarlos, a veces solo listar el contenido es suficiente para generar más ideas y anotar información que nos ayudará en otro enfoque.**

