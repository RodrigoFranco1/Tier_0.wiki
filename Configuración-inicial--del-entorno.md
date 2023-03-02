
## **Capitulo 3 - Sobre el entorno Linux.**
Linux es el sistema operativo más utilizado para hacking o pruebas de intrusión. Por lo tanto, debemos estar muy familiarizados con él. Si tenemos que preparar un sistema operativo, lo mejor es desarrollar un cierto estándar para que siempre nos lleve a la misma configuración a la que estamos acostumbrados.
Supongamos que se nos pide realizar una prueba de penetración para probar la seguridad interna y externa de la red, si no hemos preparado un sistema de antemano, deberíamos hacerlo ahora a más tardar. De lo contrario, perderemos un tiempo valioso durante la prueba de penetración que podríamos haber utilizado para probar los diferentes componentes. 

### **Sistema y distribuciones Linux**

Podríamos ver al sistema y sus distribuciones como un padre con diferentes hijos, a pesar de tener la misma sangre, todos poseen características y propósitos diferentes. Donde Linux vendría a ser el padre y todos los sistemas operativos Linux un hijo diferente, exixten diversas distribuciones linux que están diseñadas específicamente para tareas de pruebas de intrusión y seguridad: 

* [Kali Linux](https://www.kali.org/get-kali/#kali-virtual-machines) 
* [Parrot Security](https://www.parrotsec.org/download/)
* [Black Arch](https://blackarch.org)

![kali](https://user-images.githubusercontent.com/115948997/220811980-1b40dd2b-a8db-4928-ba03-a5ff8bf9fcaf.PNG)

### **Instalación de Kali Linux en VMware**

Para efectos de este curso estaremos trabajando con la distribución Kali Linux, debido a que es una de las que mayor comunidad y soporte tiene actualmente, aunque siéntete con la libertad de probarlas todas, investigar sus pros y contras, encuentra la distribución con la que te sientas más cómodo. 

VM Setup
Antes de configurar nuestro sistema operativo Kali, necesitamos crear la (VM) Maquina Virtual, (en VMware Workstation en este curso). Para ello debemos dirigirnos a la [Pagina Oficial de VMWare](https://www.vmware.com/mx/products/workstation-pro/workstation-pro-evaluation.html) e ir a la sección de descargas del software oficial para descargar y ejecutar el instalador.

![vmware](https://user-images.githubusercontent.com/115948997/220812542-96d8fb33-aab1-4f28-bf2a-ef9082adc84e.PNG)

Al finalizar la instalación de VMWare Workstation Pro vamos a requerir una clave de activación de producto, deberías pagar una clave de este servicio pero de cualquier forma aquí de dejo un [repositorio](https://gist.github.com/PurpleVibe32/30a802c3c8ec902e1487024cdea26251) para ya sabes qué ;) "giño giño".  

![installed](https://user-images.githubusercontent.com/115948997/220813716-e3efa250-6eff-4963-9df9-b61b68af7d53.PNG)

Una vez que tengamos acceso a nuestro hipervisor (Vmware) podremos extraer la maquina kali del archivo comprimido desde nuestras descargas, e importarla en vmware haciendo doble click en el archivo de configuración. 


![extraction](https://user-images.githubusercontent.com/115948997/220814223-1197c2ce-c2fe-44d2-aa2f-b456728ae53e.PNG)

![import](https://user-images.githubusercontent.com/115948997/220814444-a04a6b28-38e6-4077-915b-28d97a23dcda.PNG)

Ahora que ya tenemos nuestra maquina virtual simplemente queda ejecutarla con el botón "run" ubicado en la parte superior de la barra de herramientas de VMWare. 

### **Configuraciones iniciales de Kali Linux**

Ahora que hemos instalado el sistema operativo, necesitamos actualizarlo. Para ello, utilizaremos una herramienta de gestión de paquetes llamada APT. Advanced Packaging Tool (APT) es un sistema de gestión de paquetes, esto significa que podemos buscar, actualizar e instalar paquetes de programas.

APT utiliza repositorios (fuentes de los paquetes), que se depositan en el directorio /etc/apt/sources.list (en nuestro caso para Kali Linux)

El comando que vamos a utilizar para actualizar el sistema e instalar los paquetes en esta primera ocasión (y cada 15 días por lo menos) será el siguiente: 
_________________________________________________________________________________________________________________________________________________
* **$> sudo apt update -y && sudo apt full-upgrade -y && sudo apt autoremove -y && sudo apt autoclean -y**                                        

![kaliupdate](https://user-images.githubusercontent.com/115948997/220852351-feffd84a-8ca3-48a4-9b4f-ef42c1e4f59e.PNG)
_________________________________________________________________________________________________________________________________________________
La linea anterior se encarga de ejecutar 4 comandos, uno después de otro, donde "apt update -y" buscará todos los paquetes que tienen actualizaciones pendientes, "apt full-upgrade -y" instalará todas las actualizaciones pendientes, "apt autoremove -y" eliminará los paquetes obsoletos o corruptos. 
Con esto tendremos listo el sistema de Kali linux para pleno uso. 

## **Capitulo 4 - Sobre el entorno Windows.**

Las computadoras Windows desempeñan un papel esencial como bancos de pruebas y víctimas de aspirantes a probadores de penetración como nosotros. Sin embargo, también puede ser una gran plataforma de pruebas de penetración. Hay algunas ventajas de usar Windows como nuestro controlador diario. Se mezclará en la mayoría de los entornos empresariales para que parezcamos física y virtualmente menos sospechosos. Es más fácil navegar y comunicarse con otros hosts en un dominio de Active Directory si usamos Windows versus Linux y algunas herramientas de Python.

Atravesar SMB y utilizar acciones es mucho más fácil de esta manera. Con esto en mente, puede ser beneficioso familiarizarse con Windows y establecer un estándar que garantice que tenemos una plataforma estable y efectiva para realizar nuestras acciones.

Construir nuestra plataforma de pruebas de penetración puede ayudarnos de varias maneras:

* Puesto que construimos e instalamos solo las herramientas necesarias, obtendremos una mejor comprensión de lo que está sucediendo bajo el capó . Esto también nos permite asegurarnos de que no tenemos ningún servicio innecesario en funcionamiento que podría ser un riesgo para nosotros y el cliente cuando estamos en un ejercicio.

* Nos proporciona la flexibilidad de tener múltiples tipos de sistemas operativos a nuestra disposición si es necesario. Estos mismos sistemas utilizados de forma ofensiva también pueden servir como banco de pruebas para cargas útiles y exploits antes de lanzarlos al cliente.

* Al construir y probar los sistemas nosotros mismos, sabemos que funcionarán según lo previsto durante la prueba de penetración y nos ahorraremos tiempo para solucionar problemas durante el ejercicio.

Afortunadamente para nosotros, hay muchas características nuevas con Windows que no estaban disponibles hace unos años. El subsistema de Windows para Linux (WSL) es un excelente ejemplo de esto. Permite que los sistemas operativos Linux se ejecuten junto con nuestra instalación de Windows. Esto nos puede ayudar al darnos un espacio para ejecutar herramientas desarrolladas para Linux dentro de nuestro host de Windows (sin la necesidad de un programa de hipervisor o instalación de una aplicación de terceros como VirtualBox o Docker).

Esta sección examinará e instalará los componentes principales que necesitaremos para obtener nuestros sistemas en "modo de ataque", como WSL2, Visual Studio Code, Python, Git y el Administrador de paquetes de Chocolatey. 

Dado que estamos utilizando esta plataforma para realizar funciones de prueba de penetración, también nos requerirá realizar cambios en la configuración de seguridad de nuestro host. Tenga en cuenta lo siguiente, las herramientas de explotación y sus códigos son precisamente eso, UTILIZADOS para la EXPLOTACIÓN y puede ser perjudicial para el usuario si no es cuidadoso. Tenga en cuenta lo que instalamos y ejecutamos.

Si no aislamos estas herramientas, es casi seguro que Windows Defender eliminará los archivos y aplicaciones detectados que considere dañinos, rompiendo nuestra configuración.

### Contenidos del software. 

A diferencia de la mayoría de las distribuciones de Linux, Windows es un producto con licencia, un gran lugar para comenzar es tomar una a VM de Windows para desarrollador [aqui](https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/). Podemos usar esto para comenzar a construir nuestra plataforma. 

Es una máquina virtual de prueba, por lo que tiene una fecha de vencimiento de 90 días. Tenga esto en cuenta al configurarla. Una vez que tengamos una máquina virtual configurada, tome un Snapshot.
La plataforma de evaluación de desarrolladores viene preconfigurada con:

* Window 11 Enterprise (Evaluation)
* Visual Studio 2022 Community Edition con UWP, .NET Desktop, Azure, y Windows App SDK para C# workloads habilitado
* Windows Subsystem for Linux 2 (WSL2) habilitada con ubuntu
* Terminal de Windows Instalada
* Modo desarrollador habilitado

![win](https://user-images.githubusercontent.com/115948997/220971218-0ba3820d-8499-4d90-b19f-c7eab2a8f4c2.PNG)

### Las políticas de ejecución de Powershell y la actualización del sistemas. 

Para mantener nuestro uso de línea de comandos en practica, trabajaremos en utilizar la línea de comandos siempre que sea posible.
Para comenzar a instalar actualizaciones en nuestro host, necesitaremos el módulo PSWindowsUpdate. Pero para poder adquirirlo primero requerimos configurar las políticas de ejecución de comandos del CLI de Powershell , abriremos una ventana de administrador de Powershell y emitiremos los siguientes comandos:

* **PS C:\Users\User> Get-ExecutionPolicy -List** 

![pw1](https://user-images.githubusercontent.com/115948997/221124585-8f7c9482-bfcc-49bb-8751-bf4904629514.PNG)

Con este comando le estaremos solicitando al sistema que nos muestre en formato de lista las configuraciones de la política de ejecución para los diferentes alcances del sistema, tras verificar nuestra Política de ejecución de sistemas para asegurarnos de que podemos descargar, cargar y ejecutar módulos y scripts. En nuestro caso, no queremos que este cambio sea permanente, por lo que solo cambiaremos la (ExecutionPolicy) para el alcance del Proceso (Process).

* **PS C:\htb> Set-ExecutionPolicy Unrestricted -Scope Process**

![pw2](https://user-images.githubusercontent.com/115948997/221125900-b6d65370-45c4-4124-9cb7-b19ec3b69a77.PNG)

Al cambiar la directiva de ámbito de proceso (con el comando anterior), nos aseguramos de que nuestro cambio sea temporal y solo se aplique al proceso actual de Powershell. 
Cambiarlo por cualquier otro ámbito modificará una configuración de registro y persistirá hasta que lo cambiemos de nuevo.
Ahora que tenemos nuestro conjunto (ExecutionPolicy), instalemos el módulo PSWindowsUpdate y apliquemos nuestras actualizaciones.

Podemos hacerlo con el siguiente comando:

* **PS C:\User> Install-Module PSWindowsUpdate** 

![pw3](https://user-images.githubusercontent.com/115948997/221126529-95329809-01b0-452e-859b-7f0ac8b47507.PNG)

Una vez completada la instalación del módulo, podemos importarlo y ejecutar nuestras actualizaciones: 
1. **PS C:\User> Import-Module PSWindowsUpdate**
2. **PS C:\User> Install-WindowsUpdate -AcceptAll**
3. **PS C:\User> Restart-Computer -Force**

![pw4](https://user-images.githubusercontent.com/115948997/221127409-48201d8f-dd47-4c85-969d-458f9bcb3b92.PNG)

### Instalación del Gestor de Paquetes "Chocolatey". 

Chocolatey es una solución de gestión de paquetes de software libre y abierto que puede gestionar la instalación y las dependencias de nuestros paquetes de software y scripts.
Chocolatey nos permitirá instalar las herramientas que necesitamos de una sola fuente en lugar de descargar e instalar cada herramienta individualmente desde Internet.

El siguiente comando es bastante largo así que se cuidadoso si planeas escribirlo a mano: 

* **PS C:\User> Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))**

![image](https://user-images.githubusercontent.com/115948997/221129638-5e2b755d-4ff4-45d8-b4e5-417d58dff9c2.png)

A continuación, actualizaremos chocolatey y comenzaremos a instalar paquetes. Para asegurarnos de que no surjan problemas, se recomienda reiniciar periódicamente nuestro host.

* **PS C:\User> choco upgrade chocolatey -y**

![image](https://user-images.githubusercontent.com/115948997/221130303-bbd2a9a8-c1b2-455e-a0d4-4ce19a96eff5.png)


Ahora que estamos seguros de chocolatey está al día vamos a ejecutar nuestros paquetes. Podemos usar choco para instalar paquetes emitiendo el comando choco install [pkg1] [pkg2] [pkg3] que lista el paquete que necesita uno por uno separado por espacios.

* **PS C:\user> choco install python vscode git wsl2 openssh openvpn**

![image](https://user-images.githubusercontent.com/115948997/221131130-2828348e-84d7-4029-920e-851b9fc54a12.png)

Podemos ver en el terminal de arriba que choco instaló los paquetes que solicitamos y sacó cualquier dependencia requerida. La emisión del comando refreshenv actualizará Powershell y cualquier variable de entorno que se haya aplicado. Hasta este punto, tenemos nuestras herramientas centrales instaladas. Estas herramientas permitirán nuestras operaciones en el entorno.

### Añadiendo exclusiones a Windows defender desde el CLI de Powershell. 

Configuraciones de seguridad y modificaciones de Defender
Dado que vamos a utilizar esta plataforma como un host de pruebas de penetración, podemos encontrarnos con algunos problemas con Windows Defender encontrando nuestras herramientas y su software indeseable. 

Windows Defender escaneará y pondrá en cuarentena o eliminará cualquier cosa que considere potencialmente dañina.
Para asegurarnos de que Defender no estropee nuestros planes, agregaremos algunas reglas de exclusión para garantizar que nuestras herramientas permanezcan en su lugar, por aquí te dejo 3 folder que deberías colocar en las exclusiones.

1. **C:\Users\your user here\AppData\Local\Temp\chocolatey\**
2. **C:\Users\your user here\Documents\git-repos\**
3. **C:\Users\your user here\Documents\scripts\**

Estas tres carpetas son solo un comienzo pero a medida que agregamos más herramientas y scripts es posible que tengamos que agregar más exclusiones. 
Para excluir estos archivos, ejecutaremos un comando de PowerShell: 

* **PS C:\User> Add-MpPreference -ExclusionPath "C:\Users\your user here\AppData\Local\Temp\chocolatey\"**

![image](https://user-images.githubusercontent.com/115948997/221132549-147b6c78-88aa-4bb2-b338-ce4a0072ed9c.png)

Repita los mismos pasos para cada carpeta que desee excluir. 