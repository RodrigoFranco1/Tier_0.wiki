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

# **Jerarquía del Sistema de Archivos. **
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