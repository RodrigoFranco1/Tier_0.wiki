# Historia

Muchos eventos llevaron a la creación del primer núcleo Linux y, en última instancia, el sistema operativo Linux (OS), comenzando con el lanzamiento del sistema operativo Unix por Ken Thompson y Dennis Ritchie (que ambos trabajaban para AT&T en ese momento) en 1970. 
Berkeley Software Distribution (BSD) fue lanzado en 1977, pero contenía el código de Unix propiedad de AT&T, lo que provocó una demanda que limitó el desarrollo de BSD. 

Richard Stallman comenzó el proyecto GNU en 1983 y su objetivo era crear un sistema operativo libre tipo Unix, y parte de su trabajo resultó en la creación de la Licencia Pública General de GNU (GPL), donde los proyectos de otros a lo largo de los años no dieron como resultado un núcleo libre que se adoptaría ampliamente hasta la creación del núcleo Linux.

Al principio, Linux fue un proyecto personal iniciado en 1991 por un estudiante finlandés llamado Linus Torvalds. Su objetivo era crear un nuevo núcleo de sistema operativo libre. A lo largo de los años, el núcleo Linux ha pasado de un pequeño número de archivos escritos en C bajo una licencia que prohibía la distribución comercial a la última versión con más de 23 millones de líneas de código fuente, licenciado bajo la Licencia Pública General GNU v2.

Actualmente Linux está disponible en más de 600 distribuciones (o un sistema operativo basado en el núcleo de Linux y el software y las bibliotecas de apoyo). Algunos de los más populares y conocidos son Ubuntu, Debian, Fedora, OpenSUSE, elementary, Manjaro, Gentoo Linux, RedHat y Linux Mint.

Linux se considera generalmente más seguro que otros sistemas operativos, y aunque ha tenido muchas vulnerabilidades del núcleo en el pasado, se está volviendo cada vez menos frecuente. 
Es menos susceptible al malware que los sistemas operativos Windows y se actualiza con mucha frecuencia. Linux también es muy estable y generalmente ofrece un rendimiento muy alto al usuario final. Sin embargo, puede ser más difícil de manipular para los principiantes y no tiene tantos controladores de hardware como Windows.

Dado que Linux es libre y de código abierto, el código fuente puede ser modificado y distribuido comercial o no por cualquier persona. Los sistemas operativos basados en Linux se ejecutan en servidores, mainframes, escritorios, sistemas integrados como enrutadores, televisores, consolas de videojuegos y más. 
El sistema operativo Android general que se ejecuta en teléfonos inteligentes y tabletas se basa en el núcleo de Linux, y debido a esto, Linux es el sistema operativo más ampliamente instalado.

![image](https://user-images.githubusercontent.com/115948997/224353831-93dd5440-9f28-4eb5-ac9c-1c63cdd3ca04.png)


# Filosofía

**Linux sigue cinco principios básicos:**

* Todo es un archivo - Todos los archivos de configuración de los diversos servicios que se ejecutan en el sistema operativo Linux se almacenan en uno o más archivos de texto.
* Programas pequeños de un solo propósito - Linux ofrece muchas herramientas diferentes con las que vamos a trabajar, que se pueden combinar para trabajar juntos.
* Capacidad de encadenar programas para realizar tareas complejas - La integración y combinación de diferentes herramientas nos permite realizar muchas tareas grandes y complejas, como procesar o filtrar resultados de datos específicos.
* Evita las interfaces de usuario cautivas - Linux está diseñado para trabajar principalmente con el shell (o terminal), lo que le da al usuario un mayor control sobre el sistema operativo.
* Datos de configuración almacenados en un archivo de texto - Un ejemplo de tal archivo es el archivo /etc/passwd, que almacena todos los usuarios registrados en el sistema.

# Componentes

* Bootloader - Una pieza de código que se ejecuta para guiar el proceso de arranque para iniciar el sistema operativo. Parrot Linux utiliza el gestor de arranque GRUB.
* OS Kernel - El núcleo es el componente principal de un sistema operativo. Administra los recursos para los dispositivos de E/S del sistema a nivel de hardware.
* Demonios - Su propósito es asegurar que las funciones clave como la programación, impresión y multimedia funcionen correctamente. Estos pequeños programas se cargan después de arrancar o iniciar sesión en el equipo.
* Shell - El shell del sistema operativo o el intérprete de lenguaje de comandos (también conocido como la línea de comandos) es la interfaz entre el sistema operativo y el usuario. Esta interfaz permite al usuario decirle al sistema operativo qué hacer. Las conchas más utilizadas son Bash, Tcsh/ Csh, Ksh, Zsh y Fish.
* Servidor gráfico - Esto proporciona un subsistema gráfico (servidor) llamado "X" o "X-server" que permite que los programas gráficos se ejecuten local o remotamente en el sistema de ventanas X.
* Window Manager - También conocido como interfaz gráfica de usuario (GUI). Hay muchas opciones, incluyendo GNOME, KDE, MATE, Unity y Cinnamon. Un entorno de escritorio generalmente tiene varias aplicaciones, incluidos los navegadores web y de archivos. Estos permiten al usuario acceder y administrar las características y servicios esenciales y de acceso frecuente de un sistema operativo.
* Utilidades - Las aplicaciones o utilidades son programas que realizan funciones particulares para el usuario u otro programa.

# Arquitectura Linux

**El sistema operativo Linux se puede dividir en capas:**

* Hardware - Dispositivos periféricos como la RAM del sistema, el disco duro, la CPU y otros.
* Núcleo - El núcleo del sistema operativo Linux cuya función es virtualizar y controlar recursos comunes de hardware como CPU, memoria asignada, datos accedidos y otros. El kernel da a cada proceso sus propios recursos virtuales y previene/mitiga conflictos entre diferentes procesos.
* Shell - Una interfaz de línea de comandos (CLI), también conocida como shell en la que un usuario puede introducir comandos para ejecutar las funciones del núcleo.
* Utilidades - del sistema Pone a disposición del usuario toda la funcionalidad del sistema operativo.

![image](https://user-images.githubusercontent.com/115948997/224355576-5442f76f-c405-495c-b7a7-5baff88b87f8.png)

# **Jerarquía del Sistema de Archivos.**
El sistema operativo Linux está estructurado en una jerarquía tipo árbol y está documentado en el Filesystem Hierarchy Standard (FHS). Linux está estructurado con los siguientes directorios estándar de nivel superior:

* / - El directorio de nivel superior es el sistema de archivos raíz y contiene todos los archivos necesarios para arrancar el sistema operativo antes de montar otros sistemas de archivos, así como los archivos necesarios para arrancar los otros sistemas de archivos. Después del arranque, todos los demás sistemas de archivos se montan en puntos de montaje estándar como subdirectorios de la raíz.
* /bin - Contiene los comandos binarios esenciales.
* /boot - Consiste en el gestor de arranque estático, el ejecutable del kernel y los archivos necesarios para arrancar el sistema operativo Linux.
* /dev - Contiene archivos de dispositivos para facilitar el acceso a cada dispositivo de hardware conectado al sistema.
* /etc - Archivos de configuración del sistema local. Los archivos de configuración para aplicaciones instaladas también se pueden guardar aquí.
* /home - Cada usuario del sistema tiene un subdirectorio aquí para almacenamiento.
* /lib - Archivos de biblioteca compartida necesarios para el arranque del sistema.
* /media - Los dispositivos de medios extraíbles externos tales como unidades USB se montan aquí.
* /mnt - Punto de montaje temporal para sistemas de archivos normales.
* /opt - Los archivos opcionales como las herramientas de terceros se pueden guardar aquí.
* /root - El directorio de inicio para el usuario root.
* /sbin - Este directorio contiene ejecutables usados para la administración del sistema (archivos binarios del sistema).
* /tmp - El sistema operativo y muchos programas usan este directorio para almacenar archivos temporales. Este directorio generalmente se borra al arrancar el sistema y puede eliminarse en otros momentos sin previo aviso.
* /usr - Contiene ejecutables, bibliotecas, archivos man, etc.
* /var - Este directorio contiene archivos de datos variables como archivos de registro, buzones de correo electrónico, archivos relacionados con aplicaciones web, archivos cron y más.

![image](https://user-images.githubusercontent.com/115948997/224357676-aedc1134-87e7-47a8-ac05-9c544dede11d.png)

# Introducción a Shell

Es crucial aprender a usar el shell de Linux, ya que si queremos administrar alguno de estos sistemas en algún momento, nos veremos con la necesidad de saber utilizar el cli, además de que son mas comunes los servidores y herramientas en este sistema en los entornos empresariales y de desarrollo. 

Linux es menos propenso a errores en comparación con los servidores de Windows. Por ejemplo, los servidores web a menudo se basan en Linux. Saber cómo usar el sistema operativo para controlarlo efectivamente requiere comprender y dominar la parte esencial de Linux, el Shell. Cuando cambiamos de Windows a Linux por primera vez, se ve algo como esto:

![image](https://user-images.githubusercontent.com/115948997/224359905-71e40d71-04b7-46a5-a1c1-6d1483b4d2c7.png)

Un terminal Linux, también llamado shell o línea de comandos, proporciona una interfaz de entrada/salida (I/O) basada en texto entre los usuarios y el núcleo de un sistema operativo. El término consola también es típico pero no se refiere a una ventana sino a una pantalla en modo texto.

En la ventana de terminal, se pueden ejecutar comandos para controlar el sistema. Podemos pensar en una shell como una interfaz gráfica de usuario basada en texto en la que ingresamos comandos para realizar acciones como navegar a otros directorios, trabajar con archivos y obtener información del sistema, pero con muchas más funcionalidades.

El shell más utilizado en Linux es el Bourne-Again Shell **(BASH)**, y es parte del proyecto GNU. Todo lo que hacemos a través de una interfaz gráfica de usuario lo podemos hacer con la shell. 
El shell nos da muchas más posibilidades de interactuar con programas y procesos para obtener información más rápido, además, muchos procesos se pueden automatizar fácilmente con scripts pequeños o más grandes que hacen el trabajo manual mucho más fácil.
Además de Bash, también existen otras conchas como Tcsh/Csh, Ksh, Zsh, Fish shell y otros.

### Descripción del Prompt

El prompt es una cadena de caracteres que se muestra en la pantalla del terminal que indica que el sistema está listo para nuestra entrada de datos. Normalmente incluye información como el usuario actual, el nombre del equipo y el directorio de trabajo actual. El indicador se muestra generalmente en una nueva línea, y el cursor se coloca después del indicador, listo para que el usuario comience a escribir un comando.

Se puede personalizar para proporcionar información útil al usuario. El formato puede ser algo como esto:

![image](https://user-images.githubusercontent.com/115948997/224361575-ff644a86-1377-4777-b7d3-72095278c8b3.png)

Cuando nos encontremos en el directorio de inicio (home) para un usuario, el prompt estará marcado con una tilde <~> y será la carpeta predeterminada de trabajo al iniciar sesión.

![image](https://user-images.githubusercontent.com/115948997/224362177-a933eade-2d3b-4d77-92d7-53d6d80943ed.png)

También tendremos el signo de dólar, en este caso, significa un usuario en particular. Tan pronto como iniciamos sesión como usuario root, el carácter cambia de un <~> a un numeral <#> y se ve así:

![image](https://user-images.githubusercontent.com/115948997/224363390-7a236f93-8be9-42ad-bfa3-a25807099ca4.png)

Por ejemplo, cuando subimos y ejecutamos un shell en el sistema de destino, es posible que no veamos el nombre de usuario, el nombre de host y el directorio de trabajo actual. Esto puede deberse a que la variable PS1 del entorno no se ha configurado correctamente. En este caso, veremos las siguientes indicaciones:

**Shell Privilegiada**

![image](https://user-images.githubusercontent.com/115948997/224364042-1c1fa6b4-3e0c-4300-84ab-246e9f83aaaf.png)

**Shell Sin Privilegios**

![image](https://user-images.githubusercontent.com/115948997/224363954-dd82aded-4058-45df-ba2f-0b97da738f43.png)

Además de proporcionar información básica como el usuario actual y el directorio de trabajo, podemos personalizar el prompt para mostrar otra información en el indicador, como la fecha y la hora, la dirección IP, el estado de salida del último comando y más. 
Esto es especialmente útil para nosotros durante nuestras pruebas de penetración porque podemos utilizar diversas herramientas y posibilidades como el script o el archivo .bash_history para filtrar e imprimir todos los comandos que utilizamos y ordenarlos por fecha y hora. 

Por ejemplo, el indicador podría configurarse para mostrar la ruta completa del directorio de trabajo actual en lugar del nombre del directorio actual, que también puede incluir la dirección IP del destino si trabajamos organizados.
El prompt puede ser personalizado usando caracteres especiales y variables en el archivo de configuración del shell (.bashrc para el shell de Bash). 

Por ejemplo, podemos usar: el carácter /u para representar el nombre de usuario actual,  /h para el nombre de host, y /w para el directorio de trabajo actual.

* /d - Fecha (lun feb 6)
* /D{%Y-%m-%d} - Fecha (AAAA-MM-DD)
* /H - Nombre de host completo
* /j - Número de puestos de trabajo gestionados por el shell
* /n - Newline
* /r - Retorno en carruaje
* /s - Nombre de la concha
* /t - Tiempo actual 24 horas (HH:MM:SS)
* /T - Tiempo actual 12 horas (HH:MM:SS)
* /@ - Hora actual
* /u - Nombre de usuario actual
* /w - Ruta completa del directorio de trabajo actual

Personalizar el prompt puede ser una forma útil de hacer que su experiencia terminal sea más eficiente. También puede ser una herramienta útil para la solución de problemas, ya que puede proporcionar información importante sobre el estado del sistema en cualquier momento dado.

Además de personalizar el mensaje, podemos personalizar su entorno terminal con diferentes esquemas de color, fuentes y otros ajustes para hacer que su entorno de trabajo sea más atractivo visualmente y más fácil de usar.
El prompt de bash también se puede personalizar y cambiar a nuestras propias necesidades. El ajuste del prompt de bash está fuera del alcance de este módulo. 
Sin embargo, podemos ver el [bashrcgenerator](https://bashrcgenerator.com) y la [Powerline](https://github.com/powerline/powerline), que nos da la posibilidad de adaptar nuestra rapidez a nuestras necesidades.

# Comandos para conseguir ayuda

Siempre tropezaremos con herramientas cuyos parámetros no conocemos de memoria o herramientas que nunca hemos trabajado antes. 
Por lo tanto, es vital saber cómo podemos obtener una guía para familiarizarnos con esas herramientas. 

Las dos primeras formas son las páginas de manual y las funciones de ayuda, siempre es una buena idea familiarizarnos con la herramienta que queremos probar. También aprenderemos algunos trucos posibles con algunas de las herramientas que pensamos que no eran posibles.

### MAN 
En las páginas de manual, encontraremos explicaciones detalladas sobre la herramienta y sus argumentos.

`$> man <herramienta>`

![image](https://user-images.githubusercontent.com/115948997/224373690-272e447c-873b-4c4f-93ec-0f37e63d7ef1.png)

### --help
El argumento help, encontraremos explicaciones resumidas y ejemplos de uso sobre la herramienta y sus argumentos.

`$> <herramienta> --help`

![image](https://user-images.githubusercontent.com/115948997/224373993-362d2394-5bb7-4b8e-a4da-d9e2972926f5.png)

### -h

También tenemos una versión corta de esta opción con -h 

`$> <herramienta> -h`

![image](https://user-images.githubusercontent.com/115948997/224374953-60503d67-d1c1-405f-8e14-7cc6b2373b65.png)

# Comandos para Información del Sistema

Dado que vamos a trabajar con muchos sistemas Linux diferentes, necesitamos aprender la estructura y la información sobre el sistema, sus procesos, configuraciones de red, usuarios, directorios, configuraciones de usuario y los parámetros correspondientes.

### Lista de comandos

Aquí hay una lista de las herramientas necesarias que nos ayudarán a obtener la información anterior. La mayoría de ellas están instaladas por defecto.

* whoami - Muestra el nombre de usuario actual.
* id - Devuelve la identidad de los usuarios
* hostname - Establece o imprime el nombre del sistema host actual.
* uname - Imprime información básica sobre el nombre del sistema operativo y el hardware del sistema.
* pwd - Devuelve el nombre del directorio de trabajo.
* ifconfig - La utilidad ifconfig se utiliza para asignar o ver una dirección a una interfaz de red y/o configurar los parámetros de la interfaz de red.
* ip - Ip es una utilidad para mostrar o manipular enrutamiento, dispositivos de red, interfaces y túneles.
* netstat - Muestra el estado de la red.
* ss - Otra utilidad para investigar sockets.
* ps - Muestra el estado del proceso.
* who- muestra quién está conectado en el sistema.
* env - Imprime el entorno o establece y ejecuta el comando.
* lsblk - Lista los dispositivos de bloque.
* lsusb - Lista los dispositivos USB
* lsof - Listas de archivos abiertos.
* lspci - Lista los dispositivos PCI.

### HOSTNAME: 

`$> hostname`

El comando hostname es bastante autoexplicativo y solo imprimirá el nombre del equipo en el que estamos conectados

![image](https://user-images.githubusercontent.com/115948997/224376683-93d0b3a7-621e-4311-8af1-b986a0d579ac.png)

### WHOAMI: 

`$> Whoami`

Este comando rápido y fácil se puede utilizar en ambos sistemas Windows y Linux para obtener nuestro nombre de usuario actual. Durante una evaluación de seguridad, obtenemos acceso de shell inverso en un host, y uno de los primeros bits de conocimiento situacional que debemos hacer es averiguar qué usuario estamos ejecutando como. A partir de ahí, podemos averiguar si el usuario tiene privilegios especiales/ acceso.

![image](https://user-images.githubusercontent.com/115948997/224377022-01ad17c7-2e41-4f46-8ddb-bc9ae0a4fe87.png)

### ID: 

`$> id`

El comando id se expande en el comando whoami e imprime nuestro host e identificaciones de grupo. Esto puede ser de interés para los probadores de penetración que buscan ver qué acceso puede tener un usuario y administradores de sistemas que buscan los permisos de cuentas de auditoría y membresía de grupo. 

En la siguiente salida, el grupo hackthebox es de interés porque no es estándar, el grupo adm significa que el usuario puede leer archivos de registro en /var/log y potencialmente podría obtener acceso a información sensible, pertenencia en el grupo sudo es de particular interés ya que esto significa que nuestro usuario puede ejecutar algunos o todos los comandos como el usuario root. 

Los derechos de Sudo podrían ayudarnos a escalar los privilegios o podría ser un signo para un administrador de sistemas de que puede necesitar auditar los permisos y las membresías de grupo para eliminar cualquier acceso que no sea necesario para que un usuario determinado lleve a cabo sus tareas diarias.

![image](https://user-images.githubusercontent.com/115948997/224377923-16b16018-7775-4039-ab6c-c37061ed306e.png)

### UNAME: 

`$> uname`

Investiguemos el comando uname un poco más. Si escribimos man uname en nuestro terminal, mostraremos la página de manual del comando, que mostrará las posibles opciones que podemos ejecutar con el comando y los resultados.

![image](https://user-images.githubusercontent.com/115948997/224378353-1930e251-49e3-454b-a5ed-29ac851a8ff6.png)

Al ejecutar uname -a se imprimirá toda la información sobre la máquina en un orden específico: nombre del kernel, nombre de host, versión del kernel, hardware de la máquina y sistema operativo. La opción -a omitirá -p (tipo de procesador) y -i (plataforma de hardware) si estas son desconocidas. 

![image](https://user-images.githubusercontent.com/115948997/224378754-f830d1f4-5a2d-4156-9431-0a33d41d7e9f.png)

Desde el comando anterior, podemos ver que el nombre del kernel es Linux, el nombre del host es box, la versión del kernel es 4.15.0-99-generic, la versión del kernel es #100-Ubuntu SMP Wed Apr 22 20:32:56 UTC 2020, y así sucesivamente. 
Ejecutar cualquiera de estas opciones por su cuenta nos dará la salida de información específica que nos interesa.

# Comandos para Navegación por el Sistema

La navegación es esencial, es como trabajar con el ratón en Windows, con él, nos movemos a través del sistema y trabajamos en directorios y con archivos, que necesitamos y queremos. Por lo tanto, utilizamos diferentes comandos y herramientas para imprimir información sobre un directorio o un archivo y podemos utilizar opciones avanzadas para optimizar la salida a nuestras necesidades.

Una de las mejores maneras de aprender algo nuevo es experimentar con él, aquí cubrimos las secciones sobre navegar a través de Linux, crear, mover, editar y eliminar archivos y carpetas, encontrarlos en el sistema operativo, diferentes tipos de redirecciones y qué son los descriptores de archivos.
También encontraremos atajos para hacer nuestro trabajo con el shell mucho más fácil y cómodo.

Empecemos con la navegación. antes de pasear por el sistema, tenemos que averiguar en qué directorio nos encontramos. 
Podemos averiguar dónde estamos con el comando pwd.

### PWD: 

`$> pwd`

![image](https://user-images.githubusercontent.com/115948997/230877603-7dc8a146-92ef-47cd-90ee-be2ff32a84bd.png)

### LS: 

Solo se necesita el comando ls para listar todos los contenidos dentro de un directorio, este tiene muchas opciones adicionales que pueden complementar la visualización del contenido en la carpeta actual.

`$> ls`

![image](https://user-images.githubusercontent.com/115948997/230877804-adeb7184-3757-4598-b6b9-dbd057ef0d04.png)

Usarlo sin ninguna opción adicional mostrará los directorios y archivos solamente, sin embargo, también podemos añadir la opción -l para mostrar más información sobre esos directorios y archivos.

`$> ls -l`

![image](https://user-images.githubusercontent.com/115948997/230878034-df91392d-f4de-478f-8abc-00e8c594be90.png)

A continuación, vemos algunas columnas que están estructuradas de la siguiente manera:

<html>
<body>
<!--StartFragment-->

Columna Contenido | Descripción
-- | --
drwxr-xr-x | Tipo y permisos
2 | Numero de hard links al archivo/directorio
cry0l1t3 | Propietario del archivo/directorio
htbacademy | Grupo propietario del archivo/directorio
4096 | Tamaño del archivo en numero de bloques usados
Nov 13 17:37 | Fecha y Hora
Desktop | Nombre del directorio

<!--EndFragment-->
</body>
</html>

Sin embargo, no veremos todo lo que hay en esta carpeta. Un directorio también puede tener archivos ocultos que comienzan con un punto al principio de su nombre (por ejemplo, .bashrc o .bash_history). 

Por lo tanto, necesitamos usar el comando ls -la para listar todos los archivos de un directorio:

`$> ls -la`

![image](https://user-images.githubusercontent.com/115948997/230879067-87ff32fa-89a1-43b9-b23f-aedc9c459320.png)

Para enumerar el contenido de un directorio, no necesariamente necesitamos navegar allí primero. También podemos usar "ls" para especificar la ruta donde queremos conocer el contenido.

`$> ls -l /dir/dir/`

![image](https://user-images.githubusercontent.com/115948997/230879269-3f5de627-fd8b-4461-a021-cc8b804db263.png)

### CD: 

Podemos hacer lo mismo para navegar al directorio. Para movernos por los directorios, usamos el comando cd. Cambiemos al directorio /dev/shm. 

Por supuesto, podemos ir primero al directorio /dev y luego /shm. Sin embargo, también podemos entrar en el camino completo y saltar allí.

`$> cd /dir1/dir2/destino`

![image](https://user-images.githubusercontent.com/115948997/230879490-86440d19-2bc7-480d-8d52-58bdb3a03398.png)

El shell también nos ofrece la función de autocompletar, lo que facilita la navegación, si escribimos cd /dev/s y presionamos la tecla [TAB] dos veces, obtendremos todas las entradas comenzando con la letra "s" en el directorio /dev/.

![image](https://user-images.githubusercontent.com/115948997/230879720-0bb4bea6-eed0-4538-af3b-96c0c8f9632c.png)

# Trabajar con archivos y directorios

La principal diferencia entre trabajar con archivos en Linux y Windows es la forma en que podemos acceder a los archivos, por ejemplo, normalmente tenemos que abrir el Explorador para encontrar y editar archivos en Windows. En Linux, por otro lado, tenemos un terminal donde podemos acceder y editar archivos usando comandos, incluso podemos editar los archivos de forma interactiva sin usar un editor, como vim o nano.

El terminal en Linux es una herramienta más eficiente y rápida porque puede acceder a los archivos directamente con unos pocos comandos y editarlos y modificarlos selectivamente con expresiones regulares (regex). También puede ejecutar varios comandos simultáneamente y redirigir la salida a un archivo. Esto ahorra tiempo y es muy útil cuando queremos editar muchos archivos a la vez.

### Crear, mover y copiar

A continuación, vamos a trabajar con archivos y directorios y aprender a crear, cambiar el nombre, mover, copiar y eliminar. Primero, vamos a crear un archivo vacío y un directorio, podemos usar touch para crear un archivo vacío y mkdir para crear un directorio.

### TOUCH & MKDIR: 

`$> touch archivovacío`

`$> mkdir nuevoDirectorio`

![image](https://user-images.githubusercontent.com/115948997/230881756-08c6d089-3fba-4200-95ba-27250b9450c3.png)

![image](https://user-images.githubusercontent.com/115948997/230881797-dd286ca5-16e0-495d-9d0d-82e890bd9164.png)

Es posible que queramos tener directorios específicos en el directorio, y sería muy lento crear este comando para cada directorio, el comando mkdir tiene una opción marcada -p para agregar directorios primarios.

`$> mkdir -p /NewDir1/subDir2/subDir3/`

![image](https://user-images.githubusercontent.com/115948997/230881909-8d2d9918-d09a-4922-af7b-47aca14b650d.png)

Podemos ver toda la estructura después de crear los directorios primarios con la herramienta tree.

`$> tree`

![image](https://user-images.githubusercontent.com/115948997/230882206-29f88b18-115e-4a9b-b7a1-a618e050d9e5.png)

También podemos crear archivos directamente en los directorios especificando la ruta donde se debe almacenar el archivo.

El truco es usar el punto (.) para decirle al sistema que queremos comenzar desde el directorio actual, así que el comando para crear otro archivo vacío se ve así:

`$> touch ./NewDir1/subDir2/subDir3/archivo.txt`

![image](https://user-images.githubusercontent.com/115948997/230882741-13ddf047-e0b4-490e-b02f-97bc9d8f1a1d.png)

![image](https://user-images.githubusercontent.com/115948997/230882569-c8db5a93-1cce-451c-a564-35cefda0605a.png)

### MV: 

Con el comando mv, podemos mover y también renombrar archivos y directorios. La sintaxis para esto se ve así:

Primero, renombremos el archivo info.txt a information.txt y luego lo movemos al directorio Storage.

`$> mv <archivo/directorio> <nuevoNombre archivo/directorio>`

![image](https://user-images.githubusercontent.com/115948997/230884444-423a98e3-810f-4e36-8d47-7243c170a193.png)

`$> mv archivos.txt nuevaLocación/`

![image](https://user-images.githubusercontent.com/115948997/230884640-1d998d11-1329-44c3-bc15-a4c4af4f21c8.png)

### CP:

`$> cp dir/archivo.txt ruta1/ruta2/`

Supongamos que queremos tener el archivo readme.txt en el directorio local/ . Luego podemos copiarlos allí con las rutas especificadas.

![image](https://user-images.githubusercontent.com/115948997/230884937-4a389a0a-1a4b-4a1b-9a1c-52d634a14e0e.png)



