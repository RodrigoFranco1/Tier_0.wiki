# 1- Principios sobre la enumeración. 

Enumeración es un término ampliamente utilizado en la seguridad informática, este representa la recopilación de información mediante métodos activos (escaneos) y pasivos (uso de proveedores externos).La enumeración es un bucle en el que recopilamos repetidamente información basada en los datos que tenemos o ya hemos descubierto.

La información puede obtenerse de dominios, direcciones IP, servicios accesibles y muchas otras fuentes.

Una vez que hemos identificado objetivos en la infraestructura de nuestros clientes, necesitamos examinar los servicios y protocolos individuales.
En la mayoría de los casos, se trata de servicios que permiten la comunicación entre los clientes, la infraestructura, la administración y los empleados.

Si imaginamos que hemos sido contratados para investigar la seguridad informática de una empresa, comenzaremos a desarrollar una comprensión general de la funcionalidad de la empresa. Por ejemplo, necesitamos entender cómo está estructurada la empresa, qué servicios y proveedores de terceros utiliza, qué medidas de seguridad pueden estar en su lugar y más. Aquí es donde esta etapa puede ser un poco incomprendida porque la mayoría de la gente se centra en lo obvio y trata de forzar su camino en los sistemas de la empresa en lugar de entender cómo se establece la infraestructura y qué aspectos técnicos y servicios son necesarios para poder ofrecer una servicio específico.

**En esta fase nuestro objetivo no es atacara los sistemas, es  encontrar todas las formas de llegar a el.**

Los principios de enumeración se basan en algunas preguntas que facilitarán todas nuestras investigaciones en cualquier situación concebible. En la mayoría de los casos, el enfoque principal de muchos probadores de penetración es en lo que pueden ver y no en lo que no pueden ver.

Sin embargo, incluso lo que no podemos ver es relevante para nosotros y puede ser de gran importancia. La diferencia aquí es que empezamos a ver los componentes y aspectos que no son visibles a primera vista con nuestra experiencia.

* **¿Qué podemos ver?**
* **¿Qué razones existen para verlo?**
* **¿Qué significa el hecho de ver lo que vemos?**
* **¿Qué ganamos con ello?**
* **¿Cómo vamos a usarlo?**
* **¿Qué no podemos ver?**
* **¿Qué razones puede haber para que no veamos?**
* **¿Qué significa el hecho de no poder ver lo que buscamos?**

Un aspecto importante que no debe confundirse aquí es que siempre hay excepciones a las normas. Sin embargo, los principios no cambian. Otra ventaja de estos principios es que podemos ver en las tareas prácticas que no nos faltan habilidades de prueba de penetración sino comprensión técnica cuando de repente no sabemos cómo proceder porque nuestra tarea principal no es explotar las máquinas sino encontrar cómo pueden ser explotado.

Los principios de la enumeración son: 

**1. Hay más de lo que parece, considera varios puntos de vista.**
**2. Distinguir entre lo que vemos y lo que no vemos.**
**3. Siempre hay formas de obtener más información. **
**4. Comprende el objetivo.**

# 2- Enumeración con Nmap. 

![image](https://user-images.githubusercontent.com/115948997/221697486-1d28d29b-4d7e-4839-bc4d-250e573e8918.png)

Network Mapper (Nmap) es una herramienta de análisis de redes de código abierto y auditoría de seguridad escrita en C, C++, Python y Lua. 

Está diseñado para escanear redes e identificar qué hosts están disponibles en la red utilizando paquetes sin procesar, y servicios y aplicaciones, incluyendo el nombre y la versión, cuando sea posible. También puede identificar los sistemas operativos y las versiones de estos hosts. Además de otras características, Nmap también ofrece capacidades de escaneo que pueden determinar si los filtros de paquetes, firewalls o sistemas de detección de intrusiones (IDS) están configurados según sea necesario.

La herramienta es una de las herramientas más utilizadas por los administradores de redes y especialistas en seguridad informática. Se utiliza para:

* **Auditoría de los aspectos de seguridad de las redes**
* **Simular pruebas de penetración**
* **Compruebe los ajustes y configuraciones de firewall e IDS**
* **Tipos de conexiones posibles**
* **Cartografía de redes**
* **Análisis de respuesta**
* **Identificar los puertos abiertos**
* **Evaluación de la vulnerabilidad también.**

### 2.1 - Arquitectura de la herramienta Nmap
Nmap ofrece muchos tipos diferentes de escaneos que se pueden utilizar para obtener varios resultados sobre nuestros objetivos. Básicamente, Nmap se puede dividir en las siguientes técnicas de escaneo:

* **Descubrimiento del anfitrión**
* **Exploración de puertos**
* **Enumeración y detección de servicio**
* **Detección de SO**
* **Interacción con el servicio de destino (Nmap Scripting Engine)**

**Syntaxis General:**

`$> nmap [tipo de escaneo] [opciones] [objetivo]`

Nmap ofrece muchas técnicas de escaneo diferentes, haciendo diferentes tipos de conexiones y usando paquetes estructurados diferentes para enviar. Aquí podemos ver todas las técnicas de escaneo que ofrece Nmap:

TÉCNICAS DE ESCANEO:
* **-sS | Exploración TCP SYN**
* **-sT | Conecto()**
* **-sA | ACK**
* **-sW | Window**
* **-sM | Maimon**
* **-sU | análisis UDP**
* **-sN | TCP Null**
* **-sF | FIN**
* **-sX | escaneo xmass**
* **--scanflags <flags> | Personalizar banderas de escaneo TCP**
* **-sI <zombie host[:probeport]> | Exploración inactiva**
* **-sY | análisis SCTP INIT** 
* **-sZ | COOKIE-ECHO**
* **-sO | exploración del protocolo IP**
* **-b <FTP relay host> | FTP bounce scan**

Por ejemplo, el escaneo TCP-SYN (-sS) es una de las configuraciones por defecto a menos que hayamos definido lo contrario y también es uno de los métodos de escaneo más populares, este método de escaneo permite escanear miles de puertos por segundo. El escaneo TCP-SYN envía un paquete con la bandera SYN y, por lo tanto, nunca completa el handshake de tres vías, lo que resulta en no establecer una conexión TCP completa al puerto escaneado.

* **Si nuestro objetivo envía un paquete marcado SYN-ACK al puerto escaneado, Nmap detecta que el puerto está abierto.**
* **Si el paquete recibe un indicador RST, es un indicador de que el puerto está cerrado.**
* **Si Nmap no recibe un paquete de vuelta, lo mostrará como filtrado. Dependiendo de la configuración del firewall, ciertos paquetes pueden ser eliminados o ignorados por instrucción del firewall.**

**Veamos un ejemplo de este escaneo en la siguiente imagen: **

**`$> sudo nmap -sS [ip-objetivo]`**

![imagen](https://user-images.githubusercontent.com/115948997/227678416-1966a944-e6f1-4450-a7b9-0ea030a93266.png)

### 2.2- Descubrimiento de hosts en la red. 

Cuando necesitamos realizar una prueba de penetración interna para toda la red de una empresa, por ejemplo, entonces debemos, en primer lugar, obtener una visión general de qué sistemas están en línea con los que podemos trabajar. Para descubrir activamente estos sistemas en la red, podemos usar varias opciones de descubrimiento de host de Nmap. 

Hay muchas opciones que Nmap proporciona para determinar si nuestro objetivo está activo (live) o no. 
El método de descubrimiento de host más eficaz es utilizar solicitudes de eco ICMP, que vamos a examinar.

Siempre se recomienda almacenar cada escaneo, estos se pueden usar más tarde para el análisis, la documentación y los informes. Después de todo, usar diferentes herramientas pueden producir diferentes resultados y por lo tanto, puede ser beneficioso distinguir qué herramienta produce qué resultados.

**Ejemplo de descubrimiento de hosts.** 

`$> sudo nmap 10.129.2.0/24 -sn -oA tnet | grep for | cut -d" " -f5`

* **10.129.2.0/24 Rango de la red objetivo.**
* **-sn | Desactiva el escaneo de puertos en los activos (alive) encontrados.**
* **-oA tnet | Almacena los resultados en todos los formatos a partir del nombre 'tnet'.**

![image](https://user-images.githubusercontent.com/115948997/221775819-be1ed3f7-411e-4bc1-bb54-438f47e502f0.png)

Este método de escaneo funciona solo si los firewalls de los hosts lo permiten. De lo contrario, podemos usar otras técnicas de escaneo para averiguar si los hosts están activos o no.

### 2.3- Escaneando una lista con hosts

Durante una prueba de penetración interna, no es raro que nos proporcionen una lista de IP con los hosts que necesitamos probar, por ello, Nmap también nos da la opción de trabajar con listas y leer los hosts de esta lista en lugar de definirlos o escribirlos manualmente.

Tal lista podría verse algo como esto:

![imagen](https://user-images.githubusercontent.com/115948997/227680414-c371184c-2a4c-4b95-b0ce-c0d272dda6d3.png)

Si usamos la misma técnica de escaneo en la lista predefinida, el comando se verá así:

`$> sudo nmap -sn -oA tnet -iL hosts.txt | grep for | cut -d" " -f5`

![image](https://user-images.githubusercontent.com/115948997/221776386-cb6420ac-7d97-4a49-a244-f599d6c2c9ea.png)

* -iL Realiza escaneos definidos contra objetivos en la lista 'hosts.txt' proporcionada.

En este ejemplo, solo 3 de 7 hosts están activos. Recuerde, esto puede significar que los otros hosts ignoran las solicitudes de eco ICMP predeterminadas debido a sus configuraciones de firewall pero dado que Nmap no recibe una respuesta, marca esos hosts como inactivos.

### 2.4- Escaneo de múltiples IP's

También puede suceder que solo necesitemos escanear una pequeña parte de una red. Una alternativa al método que utilizamos la última vez es especificar varias direcciones IP.

**`$> sudo nmap -sn -oA tnet 10.129.2.18 10.129.2.19 10.129.2.20| grep for | cut -d" " -f5`**

![image](https://user-images.githubusercontent.com/115948997/221909818-a509c1ec-6cce-42ec-ba1a-341742cae8bc.png)

Si estas direcciones IP están una al lado de la otra, también podemos definir el rango en el octeto respectivo.

**`$> sudo nmap -sn -oA tnet 10.129.2.18-20| grep for | cut -d" " -f5`**

![image](https://user-images.githubusercontent.com/115948997/221910273-195fd5d1-d2a0-411a-bde5-cbfe08355681.png)
 
### 2.5- Escaneo de una sola dirección IP

Antes de escanear un solo host para puertos abiertos y sus servicios, primero tenemos que determinar si está vivo o no. Para esto, podemos usar el mismo método que antes.

**`$> sudo nmap [ip-objetivo] -sn -oA host`** 

![imagen](https://user-images.githubusercontent.com/115948997/227680939-a506ed26-5465-4ddf-87a5-0c81f1cb2230.png)

Si desactivamos el escaneo de puertos (-sn), Nmap automáticamente hace ping a escaneo con ICMP Echo Requests (-PE). 

Una vez que se envía una solicitud de este tipo, por lo general esperamos una respuesta ICMP si el host de ping está vivo, el hecho más interesante es que nuestros escaneos anteriores no hicieron eso porque antes de que Nmap pudiera enviar una solicitud de eco ICMP, enviaba un ping ARP, lo que resultaría en una respuesta ARP. 

Podemos confirmar esto con la opción "-packet-trace", para asegurarnos de que se envían peticiones de eco ICMP, también definimos la opción (-PE) para esto.

**`$> sudo nmap [ip-objetivo] -sn -oA host -PE --packet-trace`**

![imagen](https://user-images.githubusercontent.com/115948997/227681545-0eb142b1-af81-4630-8cb2-20895d7dc48d.png)

* 10.129.2.18 Define el objetivo al que se realiza el escaneo.
* -sn | Desactiva el escaneo de puertos.
* -oA | host Almacena los resultados en todos los formatos a partir del nombre 'host'.
* -PE | Realiza el escaneo de ping usando 'ICMP Echo requests' contra el objetivo.
* --packet-trace | Muestra todos los paquetes enviados y recibidos

Otra forma de determinar por qué Nmap marca como "alive" el objetivo es con la opción "reason".

**`$> sudo nmap [ip-objetivo] -sn -oA host -PE --reason`**

![imagen](https://user-images.githubusercontent.com/115948997/227681667-4e8f4267-b91a-4b79-9be1-f02732198886.png)

* --reason | Muestra la razón del resultado específico.

Aquí vemos que Nmap efectivamente detecta si el host está vivo o no a través de la solicitud ARP y la respuesta ARP simplemente. Para deshabilitar las solicitudes ARP y escanear nuestro objetivo con las solicitudes de eco ICMP deseadas, podemos deshabilitar los pings ARP estableciendo la opción **"-disable-arp-ping"**. Luego podemos escanear nuestro objetivo de nuevo y ver los paquetes enviados y recibidos.

**`$> sudo nmap [ip-objetivo] -sn -oA host -PE --packet-trace --disable-arp-ping`**

**Nota: Los valores TTL hacen referencia a tipos especificos de sistemas operativos, por ejemplo, el valor TTL inicial predeterminado para Linux/Unix es 64, y el valor TTL para Windows es 128**

Una solicitud de eco ICMP puede ayudarnos a determinar si nuestro objetivo está vivo e identificar su sistema, se pueden encontrar más estrategias sobre el descubrimiento de host en:

[https://nmap.org/book/host-discovery-strategies.html](https://nmap.org/book/host-discovery-strategies.html)

### 2.6- Estatus de los Puertos

Después de haber descubierto que nuestro objetivo está vivo, queremos obtener una imagen más precisa del sistema, la información que necesitamos incluye:

* Puertos abiertos y sus servicios
* Versiones de servicio
* Información que los servicios prestados
* Sistema operativo

Hay un total de 6 estados diferentes para un puerto escaneado que podemos obtener:

<html><body>
<!--StartFragment-->

Estado | Descripción
-- | --
open | Esto indica que se ha establecido la conexión con el puerto escaneado. Estas conexiones pueden ser conexiones TCP, datagramas UDP y asociaciones SCTP.
closed | Cuando el puerto se muestra como cerrado, el protocolo TCP indica que el paquete que recibimos contiene un indicador RST. Este método de exploración también se puede utilizar para determinar si nuestro objetivo está vivo o no.
filtered | Nmap no puede identificar correctamente si el puerto escaneado está abierto o cerrado porque no se devuelve ninguna respuesta del destino para el puerto o obtenemos un código de error del destino.
unfiltered | Este estado de un puerto solo ocurre durante el análisis TCP-ACK y significa que el puerto es accesible, pero no se puede determinar si está abierto o cerrado.
open\|filtered | Si no obtenemos una respuesta para un puerto específico, Nmap lo establecerá en ese estado. Esto indica que un firewall o filtro de paquetes puede proteger el puerto.
closed\|filtered | Este estado solo ocurre en los escaneos de IP ID inactivo e indica que era imposible determinar si el puerto escaneado está cerrado o filtrado por un firewall.

<!--EndFragment-->
</body>
</html>

### 2.7- Descubrir puertos TCP abiertos

Por defecto, Nmap escanea los 1000 puertos TCP superiores con el escaneo SYN (-sS), esta exploración SYN se establece solo por defecto cuando lo ejecutamos como root debido a los permisos de socket necesarios para crear paquetes TCP sin procesar, de lo contrario, el análisis TCP (-sT) se realiza por defecto. 

Esto significa que si no definimos puertos y métodos de escaneo, estos parámetros se establecen automáticamente, podemos definir los puertos uno por uno (-p 22,25,80,139,445), o por rango (-p 22-445), por puertos superiores (-top-ports=10) de la base de datos Nmap que han sido firmados como más frecuentes, escaneando todos los puertos (-p-) pero también definiendo un escaneo rápido de puertos, que contiene los 100 puertos superiores (-F).

**`$> sudo nmap 10.129.2.28 --top-ports=10`**

![imagen](https://user-images.githubusercontent.com/115948997/227688058-cbc20777-3f13-44f9-8191-3058d131a164.png)

* 10.129.2.28 | Escanea el objetivo especificado.
* --top-ports=10 | Escanea los puertos superiores especificados que se han definido como los más frecuentes.

Vemos que solo escaneamos los 10 puertos TCP principales de nuestro objetivo, y Nmap muestra su estado en consecuencia, si rastreamos los paquetes que Nmap envía, veremos el indicador RST en el puerto TCP 21 que nuestro objetivo nos envía. Para tener una vista clara del análisis SYN, deshabilitamos las solicitudes de eco ICMP (-Pn), la resolución DNS (-n) y el análisis de ping ARP (--disable-arp-ping).

**Trazado de paquetes**

**`sudo nmap 10.129.2.28 -p 21 --packet-trace -Pn -n --disable-arp-ping`**

![imagen](https://user-images.githubusercontent.com/115948997/227688923-0588efd3-fdc7-4ff1-9427-66dec7e6c30a.png)

* **10.129.2.28 Escanea el objetivo especificado.**
* **-p 21 Escanea solo el puerto especificado.**
* **--packet-trace Muestra todos los paquetes enviados y recibidos.**
* **-n Deshabilita la resolución DNS.**
* **--disable-arp-ping Desactiva el ping ARP.**

Podemos ver desde la línea SENT de la imagen que enviamos un paquete TCP con la bandera SYN (S) a nuestro objetivo (10.129.2.28). En la siguiente línea de RCVD, podemos ver que el destino responde con un paquete TCP que contiene las banderas RST y ACK (RA). 

Los indicadores RST y ACK se utilizan como recibo del paquete TCP (ACK) y para finalizar la sesión TCP (RST).

**Contenido de la petición.** 

<html>
<body>
<!--StartFragment-->

Mensaje | Descripción
-- | --
SENT (0.0429s) | Indica la operación SENT de Nmap, que envía un paquete al destino.
TCP | Muestra el protocolo que se está utilizando para interactuar con el puerto de destino.
10.10.14.2:63090 > | Representa nuestra dirección IPv4 y el puerto de origen, que será utilizado por Nmap para enviar los paquetes.
10.129.2.28:21 | Muestra la dirección IPv4 de destino y el puerto de destino.
S | Bandera SYN del paquete TCP enviado.
ttl=56 id=57322 iplen=44 seq=1699105818 win=1024 mss 1460 | Parámetros adicionales del encabezado TCP.

<!--EndFragment-->
</body>
</html>

**Contenido de la respuesta.** 

<html><body>
<!--StartFragment-->

Mensaje | Descripción
-- | --
RCVD (0.0573s) | Indica un paquete recibido del destino.
TCP | Muestra el protocolo que se está utilizando.
10.129.2.28:21 > | Representa la dirección IPv4 de los objetivos y el puerto de origen, que se utilizará para responder.
10.10.14.2:63090 | Muestra nuestra dirección IPv4 y el puerto al que se responderá.
RA | Banderas RA RST y ACK del paquete TCP enviado.
ttl=64 id=0 iplen=40 seq=0 win=0 | Parámetros adicionales del encabezado TCP.

<!--EndFragment-->
</body>
</html>

### 2.8 Escaneo de Conexión o Connect. 

El Nmap TCP Connect Scan (-sT) utiliza el handshake de tres vías TCP para determinar si un puerto específico en un host de destino está abierto o cerrado. El escaneo envía un paquete SYN al puerto de destino y espera una respuesta. Se considera abierto si el puerto de destino responde con un paquete SYN-ACK y cerrado si responde con un paquete RST.

El escaneo "Connect" es útil porque es la forma más precisa de determinar el estado de un puerto, y también es el más sigiloso. A diferencia de otros tipos de escaneos, como el escaneo SYN, el escaneo Connect no deja ninguna conexión sin terminar o paquetes sin desactivar en el host objetivo, lo que hace que sea menos probable que sea detectado por sistemas de detección de intrusión (IDS) o sistemas de prevención de intrusión (IPS). Es útil cuando queremos mapear la red y no queremos perturbar los servicios que se ejecutan detrás de ella, lo que causa un impacto mínimo y, a veces considerado un método de escaneo más educado.

También es útil cuando el host objetivo tiene un firewall personal que deja caer paquetes entrantes pero permite paquetes salientes. En este caso, un análisis de Connect puede evitar el firewall y determinar con precisión el estado de los puertos de destino. Sin embargo, es importante tener en cuenta que el escaneo de Connect es más lento que otros tipos de escaneos porque requiere que el escáner espere una respuesta del objetivo después de cada paquete que envíe, lo que podría tomar algún tiempo si el objetivo está ocupado o no responde.









# 3- Footprint de servicios FTP

El protocolo de transferencia de archivos (FTP) es uno de los protocolos más antiguos de Internet. El FTP se ejecuta dentro de la capa de aplicación de la pila de protocolos TCP/IP. 
Estos protocolos también funcionan con el apoyo de navegadores o clientes de correo electrónico para realizar sus servicios. 
También hay programas especiales de FTP para el protocolo de transferencia de archivos.

### 3.1- Funcionamiento 

Imaginemos que queremos subir archivos locales a un servidor y descargar otros archivos usando el protocolo FTP. En una conexión FTP, se abren dos canales. Primero, el cliente y el servidor establecen un canal de control a través del puerto TCP 21 (por lo regular).

El cliente envía comandos al servidor y el servidor devuelve los códigos de estado. Entonces ambos participantes de comunicación pueden establecer el canal de datos a través del puerto TCP 20. 
Este canal se utiliza exclusivamente para la transmisión de datos, y el protocolo vigila los errores durante este proceso. Si una conexión se interrumpe durante la transmisión, el transporte puede reanudarse después de restablecer el contacto.

FTP activo y pasivo: En la variante activa, el cliente establece la conexión descrita a través del puerto TCP 21 e informa al servidor a través del cual el servidor puede transmitir sus respuestas. Sin embargo, si un firewall protege al cliente, el servidor no puede responder porque todas las conexiones externas están bloqueadas. Para ello, se ha desarrollado el modo pasivo.

En el modo pasivo, el servidor anuncia un puerto a través del cual el cliente puede establecer el canal de datos. Dado que el cliente inicia la conexión en este método, el firewall no bloquea la transferencia (reverse shell).

![image](https://user-images.githubusercontent.com/115948997/221686021-78b9a1f2-8559-4871-9cc0-383217d32bcd.png)

El FTP conoce diferentes comandos y códigos de estado. No todos estos comandos se implementan consistentemente en el servidor. Por ejemplo, el lado del cliente instruye al lado del servidor para cargar o descargar archivos, organizar directorios o eliminar archivos. El servidor responde en cada caso con un código de estado que indica si el comando se implementó correctamente. Una lista de posibles códigos de estado se puede encontrar aquí.

Normalmente, necesitamos credenciales para usar FTP en un servidor. También necesitamos saber que FTP es un protocolo de texto claro que a veces puede ser "espiado" si las condiciones en la red son correctas.

Sin embargo, también existe la posibilidad de que un servidor ofrezca FTP anónimo, donde el operador del servidor permite a cualquier usuario cargar o descargar archivos a través de FTP sin usar credenciales. Dado que hay riesgos de seguridad asociados con un servidor FTP público, las opciones para los usuarios suelen ser limitadas en los perfiles anónimos.

### 3.2- Configuraciones peligrosas en un servidor FTP. 

Hay muchas configuraciones relacionadas con la seguridad que podemos hacer en cada servidor FTP. Estos pueden tener varios propósitos, como probar conexiones a través de los firewalls, probar rutas y mecanismos de autenticación.

Uno de estos mecanismos de autenticación es el usuario anónimo, esto se utiliza a menudo para permitir que todos en la red interna compartan archivos y datos sin acceder a los ordenadores de los demás. 
En el archivo de configuración de vsFTPd, la configuración opcional que se puede agregar para el inicio de sesión anónimo y sus interacciones se ven así:

* **anonymous_enable=YES Permite el inicio de sesión anónimo**
* **anon_upload_enable=YES Permite subir archivos de forma anónima**
* **anon_mkdir_write_enable=YES Permite a los anónimos crear nuevos directorios**
* **no_anon_password=YES No pedir una contraseña anónima**
* **anon_root=/home/username/ftp Directorio para anónimo.**
* **write_enable=YES Permitir el uso de comandos FTP: STOR, DELE, RNFR, RNTO, MKD, RMD, APPE y SITE**

![image](https://user-images.githubusercontent.com/115948997/221689513-9ae54694-c625-4041-b049-53ceb4b9c29c.png)


Con el cliente FTP estándar (ftp), podemos acceder al servidor FTP en consecuencia e iniciar sesión con el usuario anónimo si se han utilizado los valores mostrados anteriormente. 
El uso de la cuenta anónima puede ocurrir en entornos internos e infraestructuras donde todos los participantes son conocidos. El acceso a este tipo de servicio se puede configurar temporalmente o con la configuración para acelerar el intercambio de archivos.

Tan pronto como nos conectamos al servidor vsFTPd, el código de respuesta 220 se muestra con el banner del servidor FTP. A menudo este banner contiene la descripción del servicio e incluso la versión del mismo.

Una de las configuraciones más comunes de los servidores FTP es permitir el acceso anónimo, que no requiere credenciales legítimas, pero proporciona acceso a algunos archivos. 

**Incluso si no podemos descargarlos, a veces solo listar el contenido es suficiente para generar más ideas y anotar información que nos ayudará en otro enfoque.**

### 3.3 - Comandos para trabajar con FTP

* **connect - Establece el host remoto, y opcionalmente el puerto, para las transferencias de archivos.**
* **get - Transfiere un archivo o conjunto de archivos desde el host remoto al host local.**
* **put - Transfiere un archivo o conjunto de archivos desde el host local al host remoto.**
* **quit o exit - Sale de ftp.**
* **status -  Muestra el estado actual de ftp, incluyendo el modo de transferencia actual (ascii o binario), estado de conexión y así sucesivamente.**
* **verbose - Activa o desactiva el modo detallado, que muestra información adicional durante la transferencia de archivos.**

### Enumeración FTP - Login anónimo y enumeración del contenido. 

`$> ftp 10.129.14.136`

![image](https://user-images.githubusercontent.com/115948997/222853532-34177d5c-6ad1-4ee4-aba5-936757d11505.png)

Sin embargo, para obtener la primera visión general de la configuración del servidor, podemos usar el siguiente comando:

`ftp> status`

![image](https://user-images.githubusercontent.com/115948997/222859959-512746cd-eb08-460d-9b6d-817196d763ac.png)

Enlistar los archivos de forma recursiva también es un excelente método para explotar la mayor cantidad de directorios y archivos disponibles y lo podemos hacer con el siguiente comando: 

`ftp> ls -R`

![image](https://user-images.githubusercontent.com/115948997/222860522-844f5325-ffc0-4f36-9ad5-f75d9812924f.png)

### 3.4 - Enumeración FTP - Carga y Descarga de contenido. 

Descargar archivos desde un servidor FTP es una de las características principales, así como subir archivos creados por nosotros. Esto nos permite, por ejemplo, usar vulnerabilidades LFI para hacer que el host ejecute comandos del sistema. 

Aparte de los archivos, podemos ver, descargar e inspeccionar, esto es importante por que los ataques también son posibles con los registros FTP, lo que lleva a la ejecución remota de comandos (RCE). Esto se aplica a todos los servicios que podemos detectar durante nuestra fase de enumeración.

Para descargar un archivo en particular podemos ejecutar el siguiente comando: 

`ftp> get nombre-archivo.txt`

![image](https://user-images.githubusercontent.com/115948997/222861025-30b4a4c7-b609-4c6b-80a2-354dcb1f5a58.png)

Para descargar TODOS los archivos disponibles de un servidor ftp nos servimos de la utilidad wget dando como resultado el siguiente comando: 

`wget -m --no-passive ftp://[usuario]:[password]@[ip/server]`

![image](https://user-images.githubusercontent.com/115948997/222861785-cf41f921-e989-4b1b-8c19-7c027799461e.png)

Así como podemos descargar archivos en el servicio, también podemos cargar un archivo, acción que en el futuro nos podrías servir para explotar vulnerabilidades de File Inclusión:

`ftp> put archivo.txt`

![image](https://user-images.githubusercontent.com/115948997/223201523-eaa35230-5418-4183-922b-94492233d21a.png)

# 4 - Footprint de servicios SMB

El Server Message Block (SMB) es un protocolo cliente-servidor que regula el acceso a archivos y directorios completos y otros recursos de red como impresoras, enrutadores o interfaces liberados para la red.

El área de aplicación principal del protocolo ha sido la serie de sistemas operativos Windows en particular, cuyos servicios de red admiten SMB de manera compatible, lo que significa que los dispositivos con nuevas versiones pueden comunicarse fácilmente con los dispositivos que tienen un sistema operativo Windows más antiguo instalado. 

Gracias al proyecto de software libre Samba, también hay una solución que permite el uso de SMB en distribuciones Linux y Unix y, por lo tanto, es posible la comunicación multiplataforma a través de SMB.

El protocolo SMB permite al cliente comunicarse con otros usuarios en la misma red para acceder a los archivos o servicios compartidos con el, pero, es necesario que el otro sistema también disponga del protocolo de red y esté utilizando una aplicación de servidor SMB. 

![image](https://user-images.githubusercontent.com/115948997/223335637-5651f651-29bd-4487-892f-111cfe3e7e92.png)

Un servidor SMB puede proporcionar partes arbitrarias de su sistema de archivos local como recursos compartidos.
Por lo tanto, la jerarquía visible para un cliente SMB es "parcialmente" independiente de la estructura real del servidor. 

Los derechos de acceso están definidos por listas de control de acceso (ACL) yse pueden controlar de una manera detallada en base a atributos, tales como: ejecutar, leer y acceso completo, estos permisos pueden ser asignados tanto para usuarios individuales como para grupos de usuarios. 

Las ACL se definen en función de los recursos compartidos y, por lo tanto, no corresponden a los derechos asignados localmente en el servidor.

Como se mencionó anteriormente, hay una variante alternativa al servidor SMB, llamado Samba, desarrollado para el sistema operativo basado en Unix. Samba implementa el protocolo de red Common Internet File System (CIFS). 

En otras palabras, CIFS es una implementación del protocolo SMB, que fue creado por Microsoft. Esto le permite al servicio Samba comunicarse con los sistemas Windows que implementan SMB a esto generalmente se conoce como SMB/CIFS. 

Sin embargo, CIFS es la extensión del protocolo SMB. Así que cuando pasamos comandos SMB a través de Samba a un servicio NetBIOS más antiguo, por lo general este se conecta al servidor Samba a través de los puertos TCP 137, 138, 139, pero CIFS utiliza únicamente el puerto TCP 445.

Hay varias versiones de SMB, incluyendo versiones obsoletas que todavía se utilizan en infraestructuras específicas que han sufrido múltiples cambios con cada nueva versión.

* **CIFS Windows NT 4.0 - Comunicación a través de la interfaz NetBIOS**
* **SMB 1.0 Windows 2000 - Conexión directa vía TCP**
* **SMB 2.0 Windows Vista, Windows Server 2008 - Actualizaciones de rendimiento, firma de mensajes mejorada, función de almacenamiento en caché**
* **SMB 2.1 Windows 7, Windows Server 2008 R2 - Mecanismos de bloqueo**
* **SMB 3.0 Windows 8, Windows Server 2012 - Conexiones multicanal, cifrado de extremo a extremo, acceso de almacenamiento remoto**
* **SMB 3.0.2 Windows 8.1, Windows Server 2012 R2	**
* **SMB 3.1.1 Windows 10 - comprobación de integridad de Windows Server 2016, cifrado AES-128**

Con la versión 3 de SMB, el servidor Samba recibió la capacidad de ser miembro por defecto en los dominios de Active Directory y con la versión 4, Samba incluso proporciona un controlador de dominio de Active Directory. 

Samba posee varios deamons llamados para este propósito. El demonio de servidor SMB (smbd) perteneciente a Samba proporciona las dos primeras funcionalidades, mientras que el demonio de bloque de mensajes NetBIOS (nmbd) implementa las dos últimas funcionalidades.
 
Ahora que sabemos que Samba es adecuado para sistemas Linux y Windows. En una red, cada host participa en el mismo grupo de trabajo (WORKGROUP), un grupo de trabajo es un nombre de grupo que identifica una colección de equipos y sus recursos en una red SMB. 

Debes saber que puede haber varios grupos de trabajo en la red, de hecho, IBM desarrolló una interfaz de programación de aplicaciones (API) para equipos de red llamada Network Basic Input/Output System (NetBIOS), la API de NetBIOS proporcionó un plano de una aplicación para conectar y compartir datos con otros equipos. 

En un entorno NetBIOS, cuando una máquina se conecta, necesita un nombre, que se realiza a través del llamado "NetBIOS Name Server", donde cada equipo reserva su hostname en la red y el servidor de nombres NetBIOS (NBNS) se utiliza para su recaudación.

![image](https://user-images.githubusercontent.com/115948997/223337224-1017ff16-b909-4937-b864-1f0e65105609.png)


### 4.1 - Configuraciones por defecto. 

Como podemos imaginar, Samba ofrece una amplia gama de ajustes que podemos configurar. De nuevo, podemos definir la configuración a través de un archivo de texto donde podemos obtener una visión general de algunos de los ajustes.

Estas configuraciones se ven como las siguientes:

![image](https://user-images.githubusercontent.com/115948997/223326828-543f6d4d-05af-4622-a57f-eccfb34b2b54.png)

En la imagen podemos ver configuraciones globales y dos recursos compartidos que están destinados a impresoras. 

Los parámetros globales son la configuración del servidor SMB que se utiliza para todos los recursos compartidos existentes, sin embargo, la configuración global se puede sobrescribir, y con alta probabilidad de que sea incorrectamente. 

Veamos algunas de las configuraciones para entender cómo se configuran los recursos compartidos en Samba.

* **[sharename] - El nombre del recurso compartido de red.**
* **workgroup = WORKGROUP/DOMAIN - Grupo de trabajo que aparecerá cuando los clientes consulten.**
* **path = /ruta/aqui/  - El directorio al que se debe dar acceso al usuario.**
* **server string = STRING - Cadena que aparecerá cuando se inicie una conexión.**
* **unix password sync = yes - ¿Usa la contraseña del sistema como la contraseña de SMB?**
* **usershare allow guests = yes - ¿Permitir a usuarios no autenticados acceder a compartidos definidos?**
* **map to guest = bad user - ¿Qué hacer cuando una solicitud de inicio de sesión de usuario no coincide con un usuario válido de UNIX?**
* **browseable = yes - ¿Debería aparecer esta acción en la lista de acciones disponibles?**
* **guest ok = yes - ¿Permite conectarse al servicio sin usar una contraseña?**
* **read only = yes - ¿Permite a los usuarios leer solo archivos?**
* **create mask = 0700 - ¿Qué permisos se deben establecer para los archivos recién creados?**

### Configuraciones Peligrosas.

Algunos de los ajustes anteriores traen algunas opciones sensibles, sin embargo, supongamos que cuestionamos la configuración que aparece a continuación y nos preguntamos como podría beneficiar a los empleados de la organización. En ese caso, veremos qué ventajas y desventajas para la configuración.
Tomemos la configuración "browseable = yes" como ejemplo, si como administradores adoptamos esta configuración, los empleados de la compañía tendrán la comodidad de poder ver las carpetas individuales con el contenido ya que muchas carpetas se utilizan finalmente para una mejor organización y estructura. 

Si el empleado puede navegar a través de las acciones, el atacante también podrá hacerlo después de un acceso exitoso.

* **browseable = yes - Permitir la lista de acciones disponibles en la acción actual?**
* **read only = no - Prohibir la creación y modificación de archivos?**
* **writable = yes - Permite a los usuarios crear y modificar archivos**
* **guest ok = yes - Permite conectarse al servicio sin usar una contraseña**
* **enable privileges = yes - Privilegios asignados a un SID específico**
* **create mask = 0777 - ¿Qué permisos se deben asignar a los archivos recién creados?**
* **directory mask = 0777 - ¿Qué permisos se deben asignar a los directorios recién creados?**
* **logon script = script.sh - ¿Qué script necesita ser ejecutado en el inicio de sesión del usuario?**
* **magic script = script.sh - ¿Qué script debe ejecutarse cuando se cierra el script?**
* **magic output = script.out - ¿Dónde se debe almacenar la salida del script mágico?**

### Enumeración de SMB - Conexión y navegación por el servicio. 

Existen multiples herramientas con las cuales podemos interactuar con el servicio SMB, la primer interacción que podemos realizar con este servicio es probar enlistar los recursos compartidos (-L) mediante una conexión con inicio de sesión nulo (-N) usando la utilidad smbclient, esta sesión es un acceso anónimo que no requiere de usuarios existentes o contraseñas válidas.

`$> smbclient -N -L //[dirección-ip]`

![image](https://user-images.githubusercontent.com/115948997/223342724-33cbca55-d46c-4b8a-9488-504a68462bf7.png)

Podemos ver que ahora tenemos cinco opciones diferentes en el servidor Samba. Los recursos print$ y IPC$ ya están incluidos por defecto en la configuración básica, como ya hemos visto. 

Podemos acceder a los directorios que nos puedan parecer interesantes, vamos a iniciar sesión e inspeccionar alguno utilizando el mismo programa de smbclient. 
Si no estamos familiarizados con el programa, podemos usar el comando help en el inicio de sesión exitoso, enumerando todos los comandos posibles que podemos ejecutar.

`$> smbclient //10.129.14.128/recurso-interesante`

`smbclient> help`

![image](https://user-images.githubusercontent.com/115948997/223344061-e0a5de2f-efbe-4e91-83d9-ce9b1af173ba.png)

Una vez que hemos descubierto archivos o carpetas interesantes, podemos descargarlos usando el comando get, además, smbclient también nos permite ejecutar comandos de sistema usando un signo de exclamación al principio (![comando]). 

`smbclient> get archivo.txt `

`smbclient> ![comando]`

![image](https://user-images.githubusercontent.com/115948997/223345637-524fe019-487d-493a-9532-ed8182e81825.png)

Desde el punto de vista administrativo, podemos comprobar diferentes conexiones usando el comando smbstatus. 
Aparte de la versión del servicio, también podemos ver quién, desde qué host y qué recurso tenemos clientes conectados. 
Esto es especialmente importante una vez que hemos entrado en una subred (quizás incluso una aislada) a la que los demás pueden acceder.

Por ejemplo, con la seguridad a nivel de dominio, el servidor samba actúa como miembro de un dominio de Windows. Cada dominio tiene al menos un controlador de dominio (DC), generalmente un servidor Windows NT que proporciona autenticación de contraseña, este controlador de dominio proporciona al grupo de trabajo un servidor de contraseñas definitivo. 

Los controladores de dominio realizan un seguimiento de los usuarios y las contraseñas en su propio módulo de autenticación de seguridad (SAM) y autentican a cada usuario cuando inician sesión por primera vez y desean acceder al recurso compartido de otra máquina.

![image](https://user-images.githubusercontent.com/115948997/223346356-4f9efeef-262a-446d-8314-d1ef2a023c38.png)

### Enumeración de SMB - Recopilación de información.

Ahora vamos a recurrir a otras herramientas que nos permitan interactuar manualmente con SMB y enviar solicitudes específicas para la información. Una de las herramientas útiles para esto es rpcclient. Esta es una herramienta para realizar funciones MS-RPC.

La llamada de procedimiento remoto (RPC) es un concepto y, por lo tanto, también una herramienta central para realizar estructuras operativas y de trabajo compartido en redes y arquitecturas cliente-servidor. El proceso de comunicación a través de RPC incluye parámetros de paso y el retorno de un valor de función, usando el rpcclient también agregaremos el inicio de sesión nulo con -U "".

`$> rpcclient -U "" [ip-target]`

![image](https://user-images.githubusercontent.com/115948997/223347431-0590a193-b309-4577-8944-8146e5e3dc34.png)

rpcclient nos ofrece muchas peticiones diferentes con las que podemos ejecutar funciones específicas en el servidor SMB para obtener información y podemos encontrar una lista completa de todas estas funciones en la página de manual de rpcclient.

* **srvinfo - información del servidor.**
* **enumdomains - Enumera todos los dominios desplegados en la red.**
* **querydominfo - Proporciona información de dominio, servidor y usuario de dominios desplegados.**
* **netshareenumall - Enumera todas las acciones disponibles.**
* **netsharegetinfo [recurso] - Proporciona información sobre una acción específica.**
* **enumdomusers - Enumera todos los usuarios del dominio.**
* **queryuser [RID] - Proporciona información sobre un usuario específico.**

### Ejemplos de ejecución rpcclient. 

`rpcclient > srvinfo`

`rpcclient > enumdomains`

`rpcclient > querydominfo`

![image](https://user-images.githubusercontent.com/115948997/223348556-a5695469-e36f-48e3-b732-2845e191d350.png)

`rpcclient > netshareenumall`

`rpcclient > netsharegetinfo [recurso-compartido]`

![image](https://user-images.githubusercontent.com/115948997/223348628-5730b6f4-02b4-4fad-904e-e82afc084f1b.png)

Estos ejemplos nos muestran qué información puede filtrarse a los usuarios anónimos una vez que tiene acceso a un servicio de red, solo se necesita un error para darles permisos o demasiada visibilidad para poner toda la red en riesgo.

Lo que es más importante, el acceso anónimo dichos servicios también puede llevar al descubrimiento de otros usuarios, que pueden ser atacados con fuerza bruta. Los seres humanos son más propensos a errores que los procesos informáticos correctamente configurados, y la falta de conciencia de seguridad y la pereza a menudo conduce a contraseñas débiles que se pueden descifrar fácilmente. 

Veamos cómo podemos enumerar usuarios usando rpcclient.

`rpcclient > enumdomusers`

`rpcclient > queryuser [rid]`

![image](https://user-images.githubusercontent.com/115948997/223349387-38fcaf01-ca9f-44f8-bdde-ffbe38f3a51c.png)

A continuación, podemos utilizar los resultados para identificar el RID del grupo, que luego podemos utilizar para recuperar información de todo el grupo.

`rpcclient > querygroup [group_rid]`

![image](https://user-images.githubusercontent.com/115948997/223350231-a5910e82-6b8d-4153-96c7-2f5fd49e75d4.png)

### Herramientas alternativas para enumerar SMB

Sin embargo, también puede suceder que no todos los comandos estén disponibles para nosotros, y tenemos algunas restricciones basadas en el usuario que estamos usando para acceder. 

Sin embargo, la consulta del  "queryuser RID" está permitida mayormente si es basada en el RID. Así que podemos usar el rpcclient para forzar los RIDs a obtener información.

Debido a que probablemente no sepamos que RID corresponde a cada usuario, sabemos que obtendremos información al respecto tan pronto como consultemos un RID asignado. Hay varias formas y herramientas que podemos utilizar para esto. 

Para permanecer con la herramienta rpcclient, podemos crear un bucle For usando Bash Script donde enviamos un comando al servicio y filtrando los resultados.

El script debería verse algo así:  

`for i in $(seq 500 1100);do rpcclient -N -U "" [ip-target] -c "queryuser 0x$(printf '%x\n' $i)" | grep "User Name\|user_rid\|group_rid" && echo "";done`

![image](https://user-images.githubusercontent.com/115948997/223351968-8f8326dd-105a-4202-bbe1-00c17b176d88.png)

Una alternativa a esto sería un script en Python de Impacket llamado samrdump.py.

![image](https://user-images.githubusercontent.com/115948997/223352118-912a306e-75f8-4d97-a4a9-6fbda40f73c4.png)

La información que ya hemos obtenido con rpcclient también se puede obtener utilizando otras herramientas, como por ejemplo, las herramientas SMBMap y CrackMapExec también son ampliamente utilizadas y útiles para la enumeración de servicios SMB.

**SMBmap:**

`$> smbmap -H [ip-target]`

![image](https://user-images.githubusercontent.com/115948997/223352843-0696e5a6-e469-4317-8a47-ffa96debd9e6.png)

**CrackMapExec:**

`$> crackmapexec smb 10.129.14.128 --shares -u '' -p ''`

![image](https://user-images.githubusercontent.com/115948997/223353154-f15907c9-7ec3-446a-a8ca-62eb11f43fe9.png)

No debemos olvidarnos del basto repertorio de herramienta desarrolladas por la comunidad, una que vale la pena mencionar es la llamada enum4linux-ng, que se basa en una herramienta más antigua llamada enum4linux. 
Esta herramienta automatiza muchas de las consultas que mostramos en estas lecturas, (pero no todas), y puede devolver una gran cantidad de información útil.

Podemos instalar la herramienta usando github desde su [repositorio oficial](https://github.com/cddmp/enum4linux-ng.git). 

**Instalación del repo:**

`$> git clone https://github.com/cddmp/enum4linux-ng.git`

`$> cd enum4linux-ng`

`$> pip3 install -r requirements.txt`

![image](https://user-images.githubusercontent.com/115948997/223354136-e6eee64a-6951-4533-989a-19029c43a23e.png)

**Ejecución de la herramienta**

`$> ./enum4linux-ng.py 10.129.14.128 -A`

![image](https://user-images.githubusercontent.com/115948997/223354502-335b799a-31c0-4d4c-8c94-510623fc28b9.png)

# Footprint de servicios DNS

El Domain Name Service / Sistema de Nombres de Dominio (DNS), es una parte integral de Internet, mediante los nombres de dominio, como github.com o hackthebox.com, podemos llegar a los servidores web a los que el proveedor de alojamiento ha asignado una o más direcciones IP específicas. 

El DNS es un sistema para resolver nombres de computadoras en direcciones IP, Los servidores DNS distribuidos globalmente traducen los nombres de dominio a direcciones IP y por lo tanto controlan a qué servidor puede llegar un usuario a través de un dominio en particular. Simplificado, podemos imaginarlo como una biblioteca con muchas guías telefónicas diferentes donde no tenemos que memorizar cada numero, simplemente buscar la referencia por nombre de negocio o persona. 

![image](https://user-images.githubusercontent.com/115948997/223463022-203b06c3-5443-4133-8243-b5a49df42fcd.png)

Hay varios tipos de servidores DNS que se utilizan en todo el mundo:

* **DNS Root Server - Los servidores raíz del DNS son responsables de los dominios de nivel superior (TLD). Como última instancia, solo se solicitan si el servidor de nombres no responde. Por lo tanto, un servidor raíz es una interfaz central entre los usuarios y el contenido en Internet, ya que vincula el dominio y la dirección IP. **
* **El Internet Corporation for Assigned Names and Numbers (ICANN) coordina el trabajo de los servidores de nombres raíz y hay 13 servidores raíz de este tipo en todo el mundo.**

* **Authoritative Nameserver - Estos servidores tienen autoridad únicamente para una zona en particular. Solo responden a consultas de su área de responsabilidad, y su información es vinculante. Si un servidor de nombres autoritativo no puede responder a la consulta de un cliente, el servidor de nombres raíz toma el control en ese momento.**

* **Non-authoritative Nameserver - Estos servidores no son responsables de una zona DNS en particular. En simplemente recopilan información sobre zonas DNS específicas, que se realiza mediante consultas DNS recursivas o iterativas.**

* **Caching DNS Server - Los servidores DNS almacenan en caché información de otros servidores DNS durante un período especificado. El servidor de nombres autoritativo determina la duración de este almacenamiento.**

* **Forwarding Server - Estos realizan solo una función: reenvían consultas DNS a otro servidor DNS.**

* **Resolvers - Los Resolvers no son servidores DNS autoritativos, pero realizan la resolución de nombres localmente en el equipo o enrutador.**

El DNS está (por lo regular) sin cifrar. Por lo tanto, los dispositivos de la WLAN local y los proveedores de Internet pueden interactuar o espiar las consultas DNS. 

Dado que esto plantea un riesgo de privacidad, ahora hay algunas soluciones para el cifrado DNS. De forma predeterminada, los profesionales de seguridad de TI aplican DNS sobre TLS (DoT) o DNS sobre HTTPS (DoH) aquí, además, el protocolo de red NSCrypt también cifra el tráfico entre el equipo y el servidor DNS.

Sin embargo, el DNS no solo vincula nombres de equipo y direcciones IP. También almacena y produce información adicional sobre los servicios asociados con un dominio, por ejemplo, una consulta DNS también se puede utilizar para determinar qué equipo sirve como servidor de correo electrónico para el dominio en cuestión o cómo se llaman los servidores de nombres de dominio.

En la siguiente imagen podemos observar los diferentes niveles según el nivel de jerarquía de los servidores de domino.

![image](https://user-images.githubusercontent.com/115948997/223600272-c9fde228-9b65-4d86-b842-2b8a886385b6.png)

**Registros DNS**

Existen diferentes registros DNS que se utilizan para lanzar o estructurar peticiones a los servidores web que pueden resultar en diferentes tareas. 

* **A - Devuelve una dirección IPv4 del dominio solicitado como resultado.**
* **AAAA - Devuelve una dirección IPv6 del dominio solicitado.**
* **MX - Devuelve los servidores de correo responsables como resultado.**
* **NS - Devuelve los servidores DNS (servidores de nombres) del dominio.**
* **TXT - Este registro puede contener información diversa. El todoterreno se puede utilizar, por ejemplo, para validar la consola de búsqueda de Google o validar certificados SSL. Además, las entradas SPF y DMARC están configuradas para validar el tráfico de correo y protegerlo del spam.**
* **CNAME - Este registro sirve como alias. Si el dominio www.hackthebox.eu debe apuntar a la misma IP, y creamos un registro A para uno y un registro CNAME para el otro.**
* **PTR - El registro PTR funciona al revés (búsqueda inversa). Convierte direcciones IP en nombres de dominio válidos.**
* **SOA - Proporciona información sobre la zona DNS correspondiente y la dirección de correo electrónico del contacto administrativo.**

El registro SOA se encuentra en el archivo de zona de un dominio y especifica quién es responsable del funcionamiento del dominio y cómo se administra la información DNS para el dominio.

### Los archivos de zona. 

Los archivos de zona hacen referencia a archivos de texto plano utilizados por el sistema de nombres de dominio (DNS) **para almacenar información sobre un dominio en particular. Estos archivos contienen registros de recursos (RR) que especifican información sobre los nombres de host y las direcciones IP asociadas con un dominio.**

Un archivo de zona típico contiene registros para el nombre de dominio y todos sus subdominios, así como registros para los servidores de nombres autorizados que proporcionan información sobre el dominio. Los archivos de zona también pueden contener registros de recursos adicionales, como registros MX para el correo electrónico y registros TXT para la información de verificación de dominio.

Los archivos de zona se utilizan en conjunto con los servidores de nombres de dominio para resolver las consultas de DNS de los clientes. Cuando un cliente solicita la dirección IP de un nombre de dominio en particular, el servidor de nombres de dominio busca en los archivos de zona correspondientes para encontrar la información solicitada y devuelve la respuesta al cliente.

Los archivos de zona se pueden editar manualmente utilizando un editor de texto o una herramienta de edición de zona, o se pueden generar automáticamente utilizando herramientas de administración de DNS. Es importante asegurarse de que los archivos de zona sean precisos y estén actualizados para garantizar un funcionamiento adecuado del DNS y evitar problemas de resolución de nombres.

![image](https://user-images.githubusercontent.com/115948997/224075300-919422de-4f34-4e0a-8e27-a4316828d253.png)


### Uso de los registros DNS. 

Podemos utilizar la herramienta dig para realizar un DNS lookup utilizando los registros DNS para solicitar la información deseada al servidor: 

`$> dig [registro] [domino]`

![image](https://user-images.githubusercontent.com/115948997/223603262-7a2e0709-b19f-4b7e-a3e0-705cfcb8f68d.png)

### Configuraciones Peligrosas. 

Hay muchas maneras en que un servidor DNS puede ser atacado. Por ejemplo, una lista de vulnerabilidades dirigidas al servidor BIND9 se puede encontrar en  [SecurityTrails](https://securitytrails.com/blog/most-popular-types-dns-attacks) que proporciona una breve lista de los ataques más populares en los servidores DNS.

Algunas de las configuraciones que podemos ver a continuación conducen a estas vulnerabilidades, entre muchas otras. Debido a que el DNS puede volverse complicado y es fácil que los errores se introduzcan en este servicio, lo que obliga a un administrador a solucionar el problema hasta que encuentre una solución exacta. 
Esto a menudo lleva a que se liberen elementos para que partes de la infraestructura funcionen según lo planeado y deseado. En tales casos, la funcionalidad tiene mayor prioridad que la seguridad, lo que conduce a errores de configuración y diferentes vulnerabilidades.

* **allow-query - Define qué hosts pueden enviar solicitudes al servidor DNS.**
* **allow-recursion - Define qué hosts pueden enviar solicitudes recursivas al servidor DNS.**
* **allow-transfer - Define qué hosts pueden recibir transferencias de zona desde el servidor DNS.**
* **zone-statistics - Recopila datos estadísticos de zonas.**

### Enumeración del servicio - Recopilación de Información. 

La enumeración en los servidores DNS se realiza como resultado de las solicitudes que enviamos. Por lo tanto, en primer lugar, el servidor DNS puede ser consultado sobre qué otros servidores de nombres son conocidos. 

Hacemos esto usando el registro NS y la especificación del servidor DNS que queremos consultar usando el carácter @ . Esto se debe a que si hay otros servidores DNS, también podemos usarlos y consultar los registros. Sin embargo, otros servidores DNS pueden configurarse de manera diferente y, además, pueden ser permanentes para otras zonas.

**Petición NS por Query**

`$> dig ns [domain] @[ip-domain]`

![image](https://user-images.githubusercontent.com/115948997/224059237-6a286f25-aedc-423a-89fb-b1d1a717ff03.png)

A veces también es posible consultar la versión de un servidor DNS usando una consulta de clase CHAOS y tipo TXT. Sin embargo, esta entrada debe existir en el servidor DNS. Para ello, podríamos usar el siguiente comando:

**Petición de Versión por Query**

$> dig CH TXT version.bind [ip-domain]

![image](https://user-images.githubusercontent.com/115948997/224059712-ac8d0ed8-21f6-4e04-bfeb-9c880973e410.png)


**Todas las peticiones por Query**

Podemos usar la opción ANY para ver todos los registros disponibles. Esto hará que el servidor nos muestre todas las entradas disponibles que esté dispuesto a revelar. Es importante tener en cuenta que no se mostrarán las entradas de zonas.

`$> dig any [domain] @[ip-dominio]`

![image](https://user-images.githubusercontent.com/115948997/224067609-971b4878-ab29-4207-9a67-f561b109c4ba.png)

**Peticiones asincrónicas por query**

La transferencia de zona se refiere a la transferencia de zonas a otro servidor en DNS, que generalmente ocurre sobre el puerto TCP 53. Este procedimiento se abrevia Asynchronous Full Transfer Zone (AXFR). 

Dado que un fallo de DNS generalmente tiene graves consecuencias para una empresa, el archivo de zona se mantiene casi invariablemente idéntico en varios servidores de nombres.

Cuando se realicen cambios, se debe garantizar que todos los servidores tengan los mismos datos. La sincronización entre los servidores involucrados se realiza por transferencia de zona. Usando una clave secreta rndc-key, los servidores se aseguran de comunicarse con su propio maestro o esclavo. 

La transferencia de zona implica la mera transferencia de archivos o registros y la detección de discrepancias en los conjuntos de datos de los servidores involucrados.

Los datos originales de una zona se encuentran en un servidor DNS, que se llama el servidor de nombres principal de esta zona. Sin embargo, para aumentar la confiabilidad, realizar una distribución de carga simple, o proteger el primario de ataques, uno o más servidores adicionales se instalan en la práctica en casi todos los casos, que se llaman servidores de nombres secundarios para esta zona. Para algunos dominios de nivel superior (TLD), es obligatorio hacer accesibles los archivos de zona de los dominios de segundo nivel en al menos dos servidores.

Las entradas DNS generalmente solo se crean, modifican o eliminan en el primario. Esto se puede hacer editando manualmente el archivo de zona correspondiente o automáticamente mediante una actualización dinámica desde una base de datos. Un servidor DNS que sirve como fuente directa para sincronizar un archivo de zona se llama maestro. Un servidor DNS que obtiene datos de zona de un maestro se llama esclavo. Un primario es siempre un maestro, mientras que un secundario puede ser tanto un esclavo como un maestro.

El esclavo obtiene el registro SOA de la zona relevante del maestro a ciertos intervalos, el llamado tiempo de actualización, generalmente una hora, y compara los números de serie. Si el número de serie del registro SOA del maestro es mayor que el del esclavo, los conjuntos de datos ya no coinciden.

`$> dig axfr [domain] @[ip-domain]`

![image](https://user-images.githubusercontent.com/115948997/224069611-528c2c40-7bef-4b9f-a720-c0ed1b6275cb.png)

**Peticiones asincrónicas por query (desde segmento interno)**

`$> dig axfr [domain] @[ip-domain]`

![image](https://user-images.githubusercontent.com/115948997/224069953-fe4e0c34-9580-4f99-b754-3ae7f5212211.png)

**Uso de un script personalizado para enumerar dominios y subdominios**

Usando una de las listas de dominos de alto nivel más comunes tenemos el siguiente script que utiliza una lista de Seclists:

`for sub in $(cat /opt/useful/SecLists/Discovery/DNS/subdomains-top1million-110000.txt);do dig $[dominio u subdominio] @[ip-dominio]| grep -v ';\|SOA' | sed -r '/^\s*$/d' | grep $sub | tee -a subdomains.txt;done`

El script anterior, nos puede dar una salida similar a: 

![image](https://user-images.githubusercontent.com/115948997/224071172-60b624b7-03e1-4018-a095-98532b0ca44b.png)

**Usando una herramienta automatizada para enumerar subdominios**

DNSenum realiza una búsqueda de DNS inversa y una búsqueda de transferencia de zona para obtener una lista de nombres de subdominios y direcciones IP asociadas. También puede realizar búsquedas de registros DNS específicos, como registros de correo electrónico (MX) y registros de servidor de nombres (NS), y puede realizar ataques de fuerza bruta para descubrir nombres de subdominios ocultos.

`$> dnsenum --dnsserver [ip-domain] --enum -p 0 -s 0 -o subdomains.txt -f /opt/useful/SecLists/Discovery/DNS/subdomains-top1million-110000.txt [domain]`

![image](https://user-images.githubusercontent.com/115948997/224072022-6aa54340-4ae7-41fe-977b-15df77f012de.png)

# Footprint de servicios mysql

MySQL es un sistema de gestión de bases de datos relacionales SQL de código abierto desarrollado y apoyado por Oracle, recordemos que una base de datos es simplemente una colección estructurada de datos organizada para facilitar su uso y recuperación. 

La base de datos se controla utilizando el lenguaje de base de datos SQL. MySQL funciona según el principio cliente-servidor y consiste en un servidor MySQL y uno o más clientes MySQL. 
El servidor MySQL es el sistema real de administración de bases de datos. Se encarga del almacenamiento y distribución de datos. 
Los datos se almacenan en tablas con diferentes columnas, filas y tipos de datos. Estas bases de datos a menudo se almacenan en un solo archivo con la extensión de archivo .sql, por ejemplo, wordpress.sql.

**Clientes MySQL**

Los clientes MySQL pueden recuperar y editar los datos usando consultas estructuradas al motor de la base de datos, desde la inserción, eliminación, modificación y recuperación de datos se realiza utilizando el lenguaje de base de datos SQL. 

Por lo tanto, MySQL es adecuado para gestionar muchas bases de datos diferentes a las que los clientes pueden enviar múltiples consultas simultáneamente. Dependiendo del uso de la base de datos, el acceso es posible a través de una red interna o la Internet pública.

Uno de los mejores ejemplos de uso de la base de datos es el CMS WordPress, donde Wordpress almacena todos los mensajes creados, nombres de usuario y contraseñas en su propia base de datos, que solo es accesible desde el localhost. Sin embargo, también hay estructuras de base de datos que también se distribuyen en varios servidores.

**Bases de datos MySQL**

MySQL es ideal para aplicaciones como sitios web dinámicos, donde la sintaxis eficiente y la alta velocidad de respuesta son esenciales. A menudo se combina con un sistema operativo Linux, PHP y un servidor web Apache y también se conoce en esta combinación como LAMP (Linux, Apache, MySQL, PHP), o cuando se usa Nginx, como LEMP. 

En un alojamiento web con base de datos MySQL, esto sirve como una instancia central en la que se almacena el contenido requerido por los scripts PHP. Entre estos se encuentran:

* Encabezados - Textos - Meta tags - Formularios - Clientes - Nombres de usuario - Administradores - Moderadores
* Direcciones de correo electrónico - Información de usuario - Permisos - Contraseñas -Enlaces externos/internos
* Enlaces a archivos Contenidos específicos Valores

Los datos sensibles como contraseñas pueden ser almacenados en forma de texto plano por MySQL; sin embargo, generalmente están cifrados de antemano por los scripts PHP utilizando métodos seguros como One-Way-Encryption.

### Configuración por defecto

La gestión de bases de datos SQL y sus configuraciones es un tema muy amplio. Es tan grande que hay profesiones enteras, como administrador de bases de datos, donde no se ocupan de casi nada más que bases de datos. 

Estas estructuras se vuelven muy grandes rápidamente, y su planificación puede volverse complicada. Entre otras cosas, la gestión de bases de datos es una competencia básica para los desarrolladores de software, sino también analistas de seguridad de la información. 
Cubrir completamente esta área iría más allá del alcance de este módulo. Por lo tanto, recomiendo que pruebes a configurar una instancia MySQL o MariaDB para experimentar con las diversas configuraciones para entender mejor la funcionalidad disponible y las opciones de configuración.

Veamos la configuración por defecto de MySQL.

![image](https://user-images.githubusercontent.com/115948997/224586913-7facaed7-f339-43f5-ba88-0eea24a28022.png)

### Configuraciones Peligrosas. 

Muchas cosas se pueden configurar mal con MySQL. Podemos ver con más detalle la referencia MySQL para determinar qué opciones se pueden hacer en la configuración del servidor. 
Las principales opciones que son relevantes para la seguridad son:

* user - Establece con qué usuario se ejecutará el servicio MySQL.
* password - Establece la contraseña para el usuario MySQL.
* admin_address - La dirección IP en la que escuchar las conexiones TCP/IP en la interfaz de red administrativa.
* debug - Esta variable indica la configuración de depuración actual
* sql_warnings - Esta variable controla si las instrucciones INSERT de una sola fila producen una cadena de información si se producen advertencias.
* secure_file_priv - Esta variable se utiliza para limitar el efecto de las operaciones de importación y exportación de datos.

La configuración de usuario, contraseña y admin_address son relevantes para la seguridad porque las entradas se hacen en texto sin formato. A menudo, los derechos para el archivo de configuración del servidor MySQL no se asignan correctamente. 

Si obtenemos otra forma de leer archivos o incluso un shell, podemos ver el archivo y el nombre de usuario y contraseña para el servidor MySQL. Supongamos que no hay otras medidas de seguridad para evitar el acceso no autorizado. En ese caso, toda la base de datos y toda la información existente de los clientes, direcciones de correo electrónico, contraseñas y datos personales se pueden ver e incluso editar.

Los ajustes debug y sql_warnings proporcionan información detallada en caso de errores, que son esenciales para el administrador pero no deben ser vistos por otros. 
Esta información a menudo contiene contenido sensible, que podría ser detectado por ensayo y error para identificar nuevas posibilidades de ataque. Estos mensajes de error a menudo se muestran directamente en las aplicaciones web. En consecuencia, las inyecciones SQL podrían ser manipuladas incluso para que el servidor MySQL ejecute comandos del sistema.

### Enumeración del servicio - Recopilación de Información. 

Hay muchas razones por las que se puede acceder a un servidor MySQL desde una red externa. Sin embargo, está lejos de ser una de las mejores prácticas, y siempre podemos encontrar bases de datos a las que podamos llegar. 

A menudo, estos ajustes solo estaban destinados a ser temporales, pero fueron olvidados por los administradores. Esta configuración del servidor también podría usarse como solución temporal debido a un problema técnico. Por lo general, el servidor MySQL se ejecuta en el puerto TCP 3306, y podemos escanear este puerto con Nmap para obtener información más detallada.

### Escaneando el servicio con Nmap.

![image](https://user-images.githubusercontent.com/115948997/224591351-94d5394b-d4a6-4e8d-b4b3-473b7d0c64d9.png)

Como con todos nuestros escaneos, debemos tener cuidado con los resultados y confirmar manualmente la información obtenida porque parte de la información podría resultar ser un falso positivo. 
Este análisis es un excelente ejemplo de esto, ya que sabemos que el servidor MySQL de destino no usa una contraseña vacía para la raíz de usuario, sino una contraseña fija. Podemos probar esto con el siguiente comando:
 
### Conectandose con el servicio.

`$> mysql -u root -h 10.129.14.132`

`mysql -u <user> -p<password> -h <IP address> `

![image](https://user-images.githubusercontent.com/115948997/224591148-3e50b0c9-769f-4097-93b1-98ef530a4a5e.png)

Por ejemplo, si usamos una contraseña que hemos adivinado o encontrado a través de nuestra investigación, podremos iniciar sesión en el servidor MySQL y ejecutar algunos comandos.

### Interacción con la base de datos. 

`show databases; `

`use <database>; `

`show tables; `

![image](https://user-images.githubusercontent.com/115948997/224592482-520fa5cd-b0b3-4761-a9d1-71760b8eb42d.png)

Si miramos las bases de datos existentes, veremos que ya existen varias. Las bases de datos más importantes para el servidor MySQL son el esquema del sistema (sys) y el esquema de información (information_schema).
El esquema del sistema (ys) contiene tablas, información y metadatos necesarios para la gestión de la base de datos. Puede encontrar más información sobre esta base de datos en el manual de referencia de MySQL.

### Extracción de información. 

`show tables; `

`show columns from <table>; `

`select * from <table>;`

`select * from <table> where <column> = "<string>"; `

![image](https://user-images.githubusercontent.com/115948997/224592843-a1bf831f-6d21-4b03-86c9-b8351a571309.png)

Debemos saber cómo interactuar con diferentes bases de datos. Por lo tanto, recomendamos instalar y configurar un servidor MySQL en una de nuestras máquinas virtuales para la experimentación. También hay una sección de problemas de seguridad ampliamente cubierta en el [manual de referencia](https://dev.mysql.com/doc/refman/8.0/en/general-security-issues.html) que cubre las mejores prácticas para proteger los servidores MySQL. 

Deberíamos usar esto al configurar nuestro servidor MySQL para entender mejor por qué algo podría no funcionar.