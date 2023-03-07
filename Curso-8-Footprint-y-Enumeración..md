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

# Enumeración con Nmap. 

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

* **$> nmap [tipo de escaneo] [opciones] [objetivo]**

Nmap ofrece muchas técnicas de escaneo diferentes, haciendo diferentes tipos de conexiones y usando paquetes estructurados diferentes para enviar. Aquí podemos ver todas las técnicas de escaneo que ofrece Nmap:

TÉCNICAS DE ESCANEO:
*   -sS/sT/sA/sW/sM: exploraciones TCP SYN/Connect()/ACK/Window/Maimon
*   -sU: análisis UDP
*   -sN/sF/sX: escaneos TCP Null, FIN y Xmas
*   --scanflags <flags>: Personalizar banderas de escaneo TCP
*   -sI <zombie host[:probeport]>: Exploración inactiva
*   -sY/sZ: análisis SCTP INIT/COOKIE-ECHO
*   -sO: exploración del protocolo IP
*   -b <FTP relay host>: FTP bounce scan

Por ejemplo, el escaneo TCP-SYN (-sS) es una de las configuraciones por defecto a menos que hayamos definido lo contrario y también es uno de los métodos de escaneo más populares. Este método de escaneo permite escanear varios miles de puertos por segundo. El escaneo TCP-SYN envía un paquete con la bandera SYN y, por lo tanto, nunca completa el handshake de tres vías, lo que resulta en no establecer una conexión TCP completa al puerto escaneado.

* Si nuestro objetivo envía un paquete marcado SYN-ACK al puerto escaneado, Nmap detecta que el puerto está abierto.
* Si el paquete recibe un indicador RST, es un indicador de que el puerto está cerrado.
* Si Nmap no recibe un paquete de vuelta, lo mostrará como filtrado. Dependiendo de la configuración del firewall, ciertos paquetes pueden ser eliminados o ignorados por el firewall.

### Descubrimiento de Hosts: 

Cuando necesitamos realizar una prueba de penetración interna para toda la red de una empresa, por ejemplo, entonces debemos, en primer lugar, obtener una visión general de qué sistemas están en línea con los que podemos trabajar. Para descubrir activamente estos sistemas en la red, podemos usar varias opciones de descubrimiento de host de Nmap. 

Hay muchas opciones que Nmap proporciona para determinar si nuestro objetivo está vivo o no. El método de descubrimiento de host más eficaz es utilizar solicitudes de eco ICMP, que vamos a examinar.
Siempre se recomienda almacenar cada escaneo. Esto se puede usar más tarde para la comparación, la documentación y los informes. Después de todo, diferentes herramientas pueden producir diferentes resultados. Por lo tanto, puede ser beneficioso distinguir qué herramienta produce qué resultados.

* **$> sudo nmap 10.129.2.0/24 -sn -oA tnet | grep for | cut -d" " -f5**

* 10.129.2.0/24 Rango de la red objetivo.
* -sn | Desactiva el escaneo de puertos.
* -oA tnet | Almacena los resultados en todos los formatos a partir del nombre 'tnet'.

![image](https://user-images.githubusercontent.com/115948997/221775819-be1ed3f7-411e-4bc1-bb54-438f47e502f0.png)

Este método de escaneo funciona solo si los firewalls de los hosts lo permiten. De lo contrario, podemos usar otras técnicas de escaneo para averiguar si los hosts están activos o no.

### Escaneando multiples hosts
Si usamos la misma técnica de escaneo en la lista predefinida, el comando se verá así:

* **$> sudo nmap -sn -oA tnet -iL hosts.lst | grep for | cut -d" " -f5**

![image](https://user-images.githubusercontent.com/115948997/221776386-cb6420ac-7d97-4a49-a244-f599d6c2c9ea.png)

* -iL Realiza escaneos definidos contra objetivos en la lista 'hosts.lst' proporcionada.

En este ejemplo, solo 3 de 7 hosts están activos. Recuerde, esto puede significar que los otros hosts ignoran las solicitudes de eco ICMP predeterminadas debido a sus configuraciones de firewall. Dado que Nmap no recibe una respuesta, marcando esos hosts como inactivos.

### Escaneo de múltiples 

También puede suceder que solo necesitemos escanear una pequeña parte de una red. Una alternativa al método que utilizamos la última vez es especificar varias direcciones IP.

![image](https://user-images.githubusercontent.com/115948997/221909818-a509c1ec-6cce-42ec-ba1a-341742cae8bc.png)

Si estas direcciones IP están una al lado de la otra, también podemos definir el rango en el octeto respectivo.

![image](https://user-images.githubusercontent.com/115948997/221910273-195fd5d1-d2a0-411a-bde5-cbfe08355681.png)
 
# Footprint de servicios FTP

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

Sin embargo, también existe la posibilidad de que un servidor ofrezca FTP anónimo, donde el operador del servidor permite a cualquier usuario cargar o descargar archivos a través de FTP sin usar credenciales. Dado que hay riesgos de seguridad asociados con un servidor FTP público, las opciones para los usuarios suelen ser limitadas en los perfiles anónimos.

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

### Comandos para trabajar con FTP

* connect - Establece el host remoto, y opcionalmente el puerto, para las transferencias de archivos.
* get - Transfiere un archivo o conjunto de archivos desde el host remoto al host local.
* put - Transfiere un archivo o conjunto de archivos desde el host local al host remoto.
* quit o exit - Sale de ftp.
* status -  Muestra el estado actual de ftp, incluyendo el modo de transferencia actual (ascii o binario), estado de conexión y así sucesivamente.
* verbose - Activa o desactiva el modo detallado, que muestra información adicional durante la transferencia de archivos.

### Enumeración FTP - Login anónimo y enumeración del contenido. 

* **$> ftp 10.129.14.136**

![image](https://user-images.githubusercontent.com/115948997/222853532-34177d5c-6ad1-4ee4-aba5-936757d11505.png)

Sin embargo, para obtener la primera visión general de la configuración del servidor, podemos usar el siguiente comando:

* **ftp> status** 

![image](https://user-images.githubusercontent.com/115948997/222859959-512746cd-eb08-460d-9b6d-817196d763ac.png)

Enlistar los archivos de forma recursiva también es un excelente método para explotar la mayor cantidad de directorios y archivos disponibles y lo podemos hacer con el siguiente comando: 

* **ftp> ls -R**

![image](https://user-images.githubusercontent.com/115948997/222860522-844f5325-ffc0-4f36-9ad5-f75d9812924f.png)

### Enumeración FTP - Carga y Descarga de contenido. 

Descargar archivos desde un servidor FTP es una de las características principales, así como subir archivos creados por nosotros. Esto nos permite, por ejemplo, usar vulnerabilidades LFI para hacer que el host ejecute comandos del sistema. 

Aparte de los archivos, podemos ver, descargar e inspeccionar, esto es importante por que los ataques también son posibles con los registros FTP, lo que lleva a la ejecución remota de comandos (RCE). Esto se aplica a todos los servicios que podemos detectar durante nuestra fase de enumeración.

Para descargar un archivo en particular podemos ejecutar el siguiente comando: 

* **ftp> get nombre-archivo.txt**

![image](https://user-images.githubusercontent.com/115948997/222861025-30b4a4c7-b609-4c6b-80a2-354dcb1f5a58.png)

Para descargar TODOS los archivos disponibles de un servidor ftp nos servimos de la utilidad wget dando como resultado el siguiente comando: 

`* **wget -m --no-passive ftp://[usuario]:[password]@[ip/server]**`

![image](https://user-images.githubusercontent.com/115948997/222861785-cf41f921-e989-4b1b-8c19-7c027799461e.png)

Así como podemos descargar archivos en el servicio, también podemos cargar un archivo, acción que en el futuro nos podrías servir para explotar vulnerabilidades de File Inclusión:

* **ftp> put archivo.txt** 

![image](https://user-images.githubusercontent.com/115948997/223201523-eaa35230-5418-4183-922b-94492233d21a.png)

# Footprint de servicios SMB

El Server Message Block (SMB) es un protocolo cliente-servidor que regula el acceso a archivos y directorios completos y otros recursos de red como impresoras, enrutadores o interfaces liberados para la red.
