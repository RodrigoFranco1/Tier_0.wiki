# Seguridad de la información (infosec).  
La seguridad de la información (infosec) es un campo extremadamente amplio. 
El campo ha crecido y evolucionado mucho en los últimos años, ofreciendo muchas especializaciones, que incluyen pero no se limitan a:

* Seguridad de redes e infraestructuras
* Seguridad de las aplicaciones
* Prueba de seguridad
* Auditoría de sistemas
* Planificación de la continuidad de las operaciones
* Forense digital
* Detección de incidentes y respuesta

En pocas palabras, infosec es la práctica de proteger los datos del acceso no autorizado, cambios, uso ilegal, interrupciones, etc. Los profesionales de infosec también toman medidas para reducir el impacto general de cualquier incidente de este tipo.

## El proceso de Gestión de Riesgos. 

La protección de datos debe centrarse en una aplicación de políticas eficiente pero eficaz sin afectar negativamente a las operaciones comerciales y la productividad de una organización. Para lograr esto, las organizaciones deben seguir un proceso llamado proceso de gestión de riesgos. Este proceso involucra los siguientes cinco pasos:

* Identificación del riesgo Identificación de los riesgos a los que está expuesta la empresa, como los riesgos legales, ambientales, de mercado, regulatorios y de otro tipo.
* Analizar el riesgo Analizar los riesgos para determinar su impacto y probabilidad. Los riesgos se deben asignar a las diversas políticas, procedimientos y procesos de negocio de la organización.
* Evaluar el riesgo Evaluar, clasificar y priorizar los riesgos. Luego, la organización debe decidir aceptar (inevitable), evitar (cambiar planes), controlar (mitigar) o transferir el riesgo (asegurar).
* Eliminar o contener los riesgos lo mejor posible. Esto se maneja mediante la interfaz directa con las partes interesadas para el sistema o proceso al que se asocia el riesgo.
* Todos los riesgos deben ser monitoreados constantemente. Los riesgos deben ser monitoreados constantemente para cualquier cambio de situación que pueda cambiar su puntuación de impacto, es decir, de bajo a medio o alto impacto.

Como se mencionó anteriormente, el principio central de infosec es el mantenimiento de la CIA de los datos y asegurarse de que no se compromete de ninguna manera, forma o forma cuando ocurre un incidente. Un riesgo podría ser un desastre natural, un mal funcionamiento del sistema o un incidente de seguridad.

![image](https://user-images.githubusercontent.com/115948997/221325603-21e5d3e5-985a-4512-863b-db04bf6c2e50.png)

## Red Team & Blue Team.

En infosec, solemos escuchar los términos equipo rojo y equipo azul; En términos simples, el equipo rojo juega el papel de los atacantes, mientras que el equipo azul juega el papel de los defensores.

Los teamers rojos suelen jugar un papel de atacante en la irrupción en la organización para identificar posibles debilidades que los atacantes reales pueden utilizar para romper las defensas de la organización. La tarea más común en el lado rojo es la prueba de penetración, la ingeniería social y otras técnicas ofensivas similares.

Por otro lado, el equipo azul constituye la mayoría de los trabajos de infosec. Es responsable de fortalecer las defensas de la organización mediante el análisis de los riesgos, la elaboración de políticas, la respuesta a amenazas e incidentes, y el uso eficaz de herramientas de seguridad y otras tareas similares. 

![image](https://user-images.githubusercontent.com/115948997/221325510-6ce23b29-05cc-477d-a060-349355473593.png)

## El rol de los pentesters

Un evaluador de seguridad (probador de penetración de red, probador de penetración de aplicaciones web, red teammer, etc.) ayuda a una organización a identificar riesgos en sus redes externas e internas. Estos riesgos pueden incluir vulnerabilidades de redes o aplicaciones web, exposición a datos sensibles, errores de configuración o problemas que podrían conducir a un daño reputacional.
Un buen tester puede trabajar con un cliente para identificar los riesgos para su organización, proporcionar información sobre cómo reproducir estos riesgos y orientación para mitigar o remediar los problemas identificados durante las pruebas.

Las evaluaciones pueden tomar muchas formas, desde una prueba de penetración de caja blanca contra todos los sistemas y aplicaciones dentro del alcance para identificar tantas vulnerabilidades como sea posible, hasta una evaluación de phishing para evaluar el riesgo o la conciencia de seguridad de los empleados, a una evaluación de equipo rojo específica construida alrededor de un escenario para emular a un actor de amenaza en el mundo real.

## Usando una VPN

Usar una red privada virtual (VPN) podría tener diferentes propósitos y beneficios, particularmente nosotros nos interesaremos por sus caracteristicas de conectividad y seguridad. 

Nos permite conectarnos a una red privada (interna) y acceder a hosts y recursos como si estuviéramos conectados localmente a la red privada objetivo.

Además, es un canal de comunicaciones seguro que puede aislar y encriptar el contenido de todo el trafico de red que navega mediante este canal, por ejemplo, (Un empleado que se conecta remotamente a la red corporativa de su empresa desde su hogar). Las VPN proporcionan un grado de privacidad y seguridad al cifrar las comunicaciones a través del canal para evitar el espionaje y el acceso a los datos que atraviesan el canal.

![image](https://user-images.githubusercontent.com/115948997/221326273-dc1c2aaa-f21e-42fa-a136-25d989d4a35c.png)

Hablando en un alto nivel, la VPN funciona enrutando la conexión a Internet de nuestro dispositivo a través del servidor privado de la VPN objetivo en lugar de nuestro proveedor de servicios de Internet (ISP). 
Cuando se conecta a una VPN, los datos se originan desde el servidor VPN en lugar de nuestro equipo y parecerán originarse de una dirección IP pública distinta de la nuestra.

Hay dos tipos principales de VPN de acceso remoto: 
* VPN basada en el cliente y VPN SSL.
* VPN SSL utiliza el navegador web como cliente VPN.

La conexión se establece entre el navegador y una pasarela VPN SSL se puede configurar para permitir solo el acceso a aplicaciones web como sitios de correo electrónico e intranet, o incluso la red interna, pero sin la necesidad de que el usuario final instale o use ningún software especializado. 

La VPN basada en cliente requiere el uso de software cliente para establecer la conexión VPN. Una vez conectado, el host del usuario funcionará principalmente como si estuviera conectado directamente a la red de la empresa y podrá acceder a cualquier recurso (aplicaciones, hosts, subredes) permitidos por la configuración del servidor. 

Algunas VPN corporativas proporcionarán a los empleados acceso completo a la red corporativa interna, mientras que otras colocarán a los usuarios en un segmento específico reservado para trabajadores remotos.

## ¿Por qué usar una VPN?

Podemos usar un servicio VPN como NordVPN o Private Internet Access y conectarnos a un servidor VPN en otra parte de nuestro país u otra región del mundo para ocultar nuestro tráfico de navegación o disfrazar nuestra dirección IP pública. 

Esto nos puede proporcionar algún nivel de seguridad y privacidad. Aún así, dado que nos estamos conectando al servidor de una empresa, siempre existe la posibilidad de que los datos se registren o que el servicio VPN no siga las mejores prácticas de seguridad o las características de seguridad que anuncian. 

El uso de un servicio VPN conlleva el riesgo de que el proveedor no esté haciendo lo que está diciendo y registre todos los datos. El uso de un servicio VPN no garantiza el anonimato o la privacidad, pero es útil para evitar ciertas restricciones de red/ firewall o cuando se conecta a una posible red hostil (es decir, una red inalámbrica de aeropuerto público). 

Un servicio VPN nunca debe usarse con la idea de que nos protegerá de las consecuencias de realizar actividades ilícitas. 

# Términos Comunes. 

A lo largo de nuestro aprendizaje encontraremos innumerables tecnologías a lo largo de nuestras carreras. Estos son algunos de los términos y tecnologías más comunes que nos encontraremos repetidamente y debemos tener una comprensión firme de. Esta no es una lista exhaustiva, pero es suficiente para empezar con módulos fundamentales y ataques sencillos.

## ¿Qué es una shell? 
Shell es un término muy común que escucharemos una y otra vez durante el estudio y la practica y tiene varios significados. 

En un sistema Linux, el shell es un programa que toma la entrada del usuario a través del teclado y pasa estos comandos al sistema operativo para realizar una función específica. 

En los primeros días de la informática, el shell era la única interfaz disponible para interactuar con los sistemas. Desde entonces, han surgido muchos más tipos y versiones de sistemas operativos junto con la interfaz gráfica de usuario (GUI) para complementar las interfaces de línea de comandos (shell), como la terminal Linux, la línea de comandos de Windows (cmd.exe) y Windows PowerShell.

La mayoría de los sistemas Linux usan un programa llamado Bash (Bourne Again Shell) como un programa de shell para interactuar con el sistema operativo. Bash es una versión mejorada de sh, el programa de shell original de los sistemas Unix. Aparte de bash también hay otras conchas, incluyendo pero no limitado a Zsh, Tcsh, Ksh, concha de pescado, etc.

![image](https://user-images.githubusercontent.com/115948997/221327407-8255d4e7-48c2-4f43-93a0-2a8e06ac54d3.png)


A menudo vamos a leer sobre o escuchar a otros hablando de "conseguir una shell" en un ataque. Esto significa que el host objetivo ha sido explotado, y hemos obtenido acceso a nivel de shell (normalmente bash o sh) y podemos ejecutar comandos interactivamente como si estuviéramos conectados al host. 

* Un shell se puede obtener mediante la explotación de una aplicación web o vulnerabilidad de red/ servicio o la obtención de credenciales y el inicio de sesión en el host de destino de forma remota. Hay tres tipos principales de conexiones de shell:

* Shell Inversa - Apertura un puerto en nuesto host atacante para que el objetivo haga la conexión a nosotros. 
* Bind shell - "Escoge" un puerto específico en el host objetivo y espera una conexión desde nuestro cuadro de ataque.

* Web Shell - Ejecuta comandos de sistema operativo através del navegador web, por lo general no es interactivo o semi-interactivo. También se puede utilizar para ejecutar comandos individuales (es decir, aprovechar una vulnerabilidad de carga de archivos y subir un script PHP para ejecutar un solo comando.

Cada tipo de shell tiene su caso de uso, y de la misma manera hay muchas maneras de obtener un shell, el programa ayudante que utilizamos para obtener un shell se puede escribir en muchos idiomas (Python, Perl, Go, Bash, Java, awk, PHP, etc). 

Estos pueden ser pequeños scripts o programas más grandes y complejos para facilitar una conexión desde el host objetivo de vuelta a nuestro sistema de ataque y obtener acceso "shell". El acceso al shell se discutirá en profundidad en una sección posterior.

## ¿Qué es un puerto? 
Un puerto puede ser pensado como una ventana o puerta en una casa (la casa es un sistema remoto), si una ventana o puerta se deja abierta o no se bloquea correctamente, a menudo podemos obtener acceso no autorizado a una casa. 

Esto es similar en computación. Los puertos son puntos virtuales donde las conexiones de red comienzan y terminan. Se basan en software y son administrados por el sistema operativo host. Los puertos están asociados con un proceso o servicio específico y permiten a los equipos diferenciar entre diferentes tipos de tráfico (flujos de tráfico SSH a un puerto diferente que las solicitudes web para acceder a un sitio web, aunque las solicitudes de acceso se envíen a través de la misma conexión de red).

A cada puerto se le asigna un número, y muchos están estandarizados en todos los dispositivos conectados a la red (aunque se puede configurar un servicio para ejecutarse en un puerto no estándar). Por ejemplo, los mensajes HTTP (tráfico del sitio web) suelen ir al puerto 80, mientras que los mensajes HTTPS van al puerto 443, a menos que se haya configurado de otro modo. 

Nos encontraremos con aplicaciones que se ejecutan en puertos no estándar, pero normalmente los encontramos en los puertos establecidos. Los números de puerto nos permiten acceder a servicios o aplicaciones específicos que se ejecutan en los dispositivos de destino. En un nivel muy alto, los puertos ayudan a las computadoras a entender cómo manejar los diversos tipos de datos que reciben.

Hay dos categorías de puertos, Protocolo de control de transmisión (TCP) y Protocolo de datagrama de usuario (UDP).

* TCP está orientado a la conexión, lo que significa que debe establecerse una conexión entre un cliente y un servidor antes de enviar los datos. El servidor debe estar en un estado de escucha en espera de las solicitudes de conexión de los clientes.

* UDP utiliza un modelo de comunicación sin conexión. No hay "apretón de manos" y por lo tanto introduce una cierta cantidad de falta de fiabilidad, ya que no hay garantía de entrega de datos. UDP es útil cuando la corrección/ comprobación de errores no es necesaria o es manejada por la propia aplicación; UDP es adecuado para aplicaciones que ejecutan tareas sensibles al tiempo, ya que soltar paquetes es más rápido que esperar paquetes retrasados debido a la retransmisión, como es el caso de TCP y puede afectar significativamente a un sistema en tiempo real.


## Puertos y servicios comunes
Hay 65.535 puertos TCP y 65.535 puertos UDP diferentes, cada uno denotado por un número. Algunos de los puertos TCP y UDP más conocidos se enumeran a continuación:

*   Puerto(s)   /   Protocolo     

*   20/21           (TCP)   FTP (File Transference Protocol / Protocolo de Transferencia de archivos)
*   22              (TCP)   SSH    (Secure Shell/ Shell Segura)
*   23              (TCP)   Telnet  (Telnet Protocol)
*   25              (TCP)   SMTP   (Simple Mail Transference Protocol / Protocolo de transferencia simple de correo)
*   80              (TCP)   HTTP  (Hypertext Transfer Protoco / Protocolo de transferencia de hipertexto)
*   161         (TCP/UDP)   SNMP  (Simple Network Management Protocol / Protocolo simple de administración de red)
*   389         (TCP/UDP)   LDAP  (Lightweight Directory Access Protocol / Protocolo ligero de acceso a directorios)
*   443         (TCP)       SSL/TLS (HTTPS)  (Hypertext Transfer Protocol Secure /Protocolo seguro de transferencia de hipertexto)
*   445             (TCP)   SMB    (Server Message Block / Protocolo del Bloque de mensajes del servidor)
*   3389            (TCP)   RDP    (Remote Desktop Protocol / Protocolo de escritorio remoto)
*   1433            (TCP)   TDS     (Tabular Data Stream (Databases))

## ¿Qué es un Servidor Web?

Un servidor web es una aplicación que se ejecuta en un servidor en segundo plano, que maneja todo el tráfico HTTP desde el navegador del lado del cliente, lo enruta a las páginas de destino de las solicitudes y, finalmente, responde al navegador del lado del cliente. Los servidores web generalmente se ejecutan en los puertos TCP 80 o 443, y son responsables de conectar a los usuarios finales a varias partes de la aplicación web, además de manejar sus diversas respuestas: 

Como las aplicaciones web tienden a estar abiertas para la interacción pública y frente a Internet, pueden conducir a que el servidor de back-end se vea comprometido si sufren de alguna vulnerabilidad. Las aplicaciones web pueden proporcionar una gran superficie de ataque, convirtiéndolas en un objetivo de alto valor para los atacantes y pentésteres.

## Estandares populares para la clasificación de vulnerabilidades.

### OWASP

Muchos tipos de vulnerabilidades pueden afectar a las aplicaciones web. A menudo escucharemos o veremos referencias al OWASP Top 10. 

Esta es una lista estandarizada de las 10 principales vulnerabilidades de aplicaciones web (solo aplicaciones web) mantenidas por el Open Web Application Security Project (OWASP). Esta lista se considera la parte superior 10 vulnerabilidades más peligrosas y no es una lista exhaustiva de todas las posibles vulnerabilidades de aplicaciones web. Las metodologías de evaluación de la seguridad de las aplicaciones web a menudo se basan en el top 10 de la OWASP como punto de partida para las principales categorías de defectos que un evaluador debe verificar. La lista actual de OWASP Top 10 se puede consultar en el siguiente [Link](https://owasp.org/Top10/es/)

### CVE 

El Common Vulnerabilities and Exposures (CVE, Vulnerabilidades y exposiciones comunes), es una lista de información registrada sobre vulnerabilidades conocidas, en la que cada referencia tiene un número de identificación CVE-ID, descripción de la vulnerabilidad, que versiones del software están afectadas, posible solución al fallo (si existe) o como configurar para mitigar la vulnerabilidad y referencias a publicaciones o entradas de foros o blog donde se ha hecho pública la vulnerabilidad o se demuestra su explotación.

Además suele también mostrarse un enlace directo a la información de la base de datos de vulnerabilidades del (NIST) en la que pueden conseguirse más detalles de la vulnerabilidad y su valoración. 

### Amenaza

Una amenaza es cualquier evento o circunstancia que tiene el potencial de causar daño o comprometer la seguridad de un sistema o una organización. Las amenazas pueden provenir de fuentes internas o externas, y pueden ser intencionales o no intencionales.

### Vulnerabilidad

Una vulnerabilidad es una debilidad o defecto en un sistema o software que puede ser explotado para comprometer su seguridad. Las vulnerabilidades pueden ser explotadas por atacantes para realizar acciones maliciosas, como acceder a información confidencial o tomar el control del sistema.

### Malware

Malware es un término genérico que se refiere a cualquier software malicioso diseñado para dañar, comprometer o controlar un sistema informático sin el conocimiento o consentimiento del usuario. Los tipos comunes de malware incluyen virus, troyanos, gusanos y spyware.

### Exploit

Un exploit es un código o técnica que aprovecha una vulnerabilidad en un software o sistema para lograr un comportamiento no deseado o malicioso. Los exploits a menudo se utilizan para comprometer la seguridad de un sistema y permitir que un atacante gane acceso no autorizado.

### Payload 

Un payload es la parte maliciosa de un ataque que realiza una acción no deseada en el sistema objetivo. Los payloads pueden incluir una amplia variedad de acciones maliciosas, desde la extracción de datos hasta la instalación de puertas traseras para un acceso futuro no autorizado.

### Script 

Un script es un conjunto de instrucciones o comandos que se escriben en un lenguaje de programación para realizar una tarea específica en un sistema informático. 
Los scripts pueden automatizar tareas repetitivas, procesar datos o realizar operaciones complejas.



