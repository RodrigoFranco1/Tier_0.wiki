# Curso 2 - Primeros Pasos. 

## **Capitulo 1 - Introducción.**

### **Sobre el hacking**

La idea del hacking puede conjurar imágenes estilizadas de vandalismo electrónico, espionaje, encapuchados con sudaderas negras y terminales con letras verdes al estilo de matrix, la mayor parte de la gente asocia el término hacking con romper la ley y asumir que todos los que están involucrados en actividades de hacking son criminales y aunque existe gente que se encuentra allá fuera utilizando técnicas de hacking para romper la ley, debemos entender que este no es el verdadero significado de esta ciencia.

En realidad, el hacking se trata más de entender las reglas y los procesos, más que de romperlos, la esencia del hacking es encontrar funciones y elementos que han sido pasados por alto o que quizás existen de manera involuntaria, esto, en diferentes situaciones o tecnologías que nos permitan usar estos hallazgos de manera innovadora para resolver problemas del mundo real.

Los hackers han estado resolviendo problemas creativamente desde los años 50 en el club de modelaje de rieles del MIT, el hacking se trata de utilizar la tecnología como una forma de expresión casi artística y a la computadora como un instrumento para hacer arte, se trata de el deseo de diseccionar y entender los comportamientos y los componentes para alcanzar una mayor apreciación de estos.

Este conocimiento de lo que eventualmente terminaría por ser llamado como la ética hacker, la apreciación de la lógica como arte y como una forma de promoción para el flujo libre de la información y el conocimiento con la simple meta de una mejor comprensión del mundo y los elementos que nos hacen mejorar hasta el progreso.

Esta sed por el conocimiento y la visión para beneficiarse de los productos que continuarán a través de la historia, desde Pitágoras a Alan Turing pasando por los hackers del MIT hasta los hackers modernos como Richard Stallman y Steve Wozniak. Esto es lo que podríamos llamar el legado del hacking real el que nos ha traído sistemas operativos modernos computadoras personales y muchísimas otras tecnologías que utilizamos todos los días. 

![rail](https://user-images.githubusercontent.com/115948997/220802984-dc72445b-27a8-401c-bbb7-3e898e7d49b7.jpg)

### **Sobre el Pentesting**

Por otro lado, el Pentesting (Pruebas de Penetración o Pruebas de Intrusión) es un proceso de evaluación de la seguridad informática, que consiste en realizar pruebas controladas contra los sistemas, con el fin de identificar vulnerabilidades y debilidades en la seguridad y de esta manera mejorar la protección de los sistemas informáticos de una organización.

En este curso, desarrollaremos las habilidades necesarias y pondremos a prueba nuestros conocimientos para pondremos en el papel de un pentester, realizando pruebas controladas y sistemáticas de ataques para identificar vulnerabilidades y debilidades en la seguridad. Aprenderemos técnicas básicas e intermedias de explotación, exploraremos herramientas y tecnologías utilizadas en el pentesting, y conoceremos las mejores prácticas para llevar a cabo una evaluación de seguridad completa y efectiva.

## **Capitulo 2 - El proceso del Pentesting.**

### **Requerimientos para ejecutar un pentest** 

Todo el proceso de pre-engagement consiste en tres componentes esenciales:

*  Cuestionario de alcance
*  Reunión previa al acuerdo
*  Reunión inicial o kickoff 

Es vital determinar desde el principio del proceso quién tiene la autoridad signataria del contrato, los documentos de las Reglas de Compromiso y quién será el punto de contacto primario y secundario, el apoyo técnico y el contacto para escalar cualquier problema.

Esta etapa también requiere la preparación de varios documentos antes de que se pueda realizar una prueba de penetración que debe ser firmada por nuestro cliente y nosotros para que la declaración de consentimiento también pueda presentarse en forma escrita si es necesario. De lo contrario, la prueba de penetración podría violar la Ley de Uso Indebido de Computadoras. Estos documentos incluyen, pero no se limitan a:

1. Acuerdo de no divulgación (NDA)  
2. Cuestionario de alcance
3. Documento de alcance 
4. Propuesta de auditoría (contrato/ámbito de trabajo (SoW))  
5. Normas del ejercicio (ROE)   
6. Acuerdo de contratistas o terceras partes (evaluaciones físicas)   
7. Informes (técnicos, ejecutivos).

### **Las fases de un pentest**
El proceso de Pentesting se divide en varias fases, existen múltiples recursos y metodologías con sus propios esquemas de trabajo pero para fines de esta documentación nosotros utilizaremos el estandard PTES ([The Penetration Testing Execution Standard](http://www.pentest-standard.org/index.php/Main_Page)), el cual menciona las siguientes etapas:

* Recopilación de información: en esta fase se recolecta información sobre el sistema que se está evaluando, como los servicios, la arquitectura, sistema operativo, etc.
* Análisis de vulnerabilidades: se lleva a cabo la identificación y clasificación de las vulnerabilidades y debilidades en la seguridad del sistema.
* Explotación de vulnerabilidades: se realizan pruebas de penetración para comprobar si las vulnerabilidades identificadas pueden ser explotadas para acceder a los sistemas o datos sensibles.
* Reporte y recomendaciones: se documentan las vulnerabilidades identificadas y se entregan recomendaciones para solucionarlas y mejorar la seguridad del sistema.
* Verificación de la corrección: se realiza una verificación para comprobar si las recomendaciones entregadas han sido implementadas correctamente y si las vulnerabilidades identificadas han sido solucionadas.

![image](https://user-images.githubusercontent.com/115948997/222359328-81f37c19-cc87-4d55-b455-0290e8806d59.png)

1. Recopilación de información
La recopilación de información describe cómo obtenemos información sobre los componentes necesarios de varias maneras. Buscamos información sobre la empresa objetivo y el software y el hardware en uso para encontrar posibles brechas de seguridad que podamos aprovechar para afianzarnos.

2. Analisis de Vulnerabilidades
Una vez que llegamos a la etapa de Evaluación de Vulnerabilidades, analizamos los resultados de nuestra etapa de Recopilación de Información, buscando vulnerabilidades conocidas en los sistemas, aplicaciones y varias versiones de cada uno para descubrir posibles vectores de ataque. La evaluación de la vulnerabilidad es la evaluación de posibles vulnerabilidades, tanto manualmente como por medios automatizados. Esto se utiliza para determinar el nivel de amenaza y la susceptibilidad de la infraestructura de red de una empresa a los ataques cibernéticos.

3. Explotación
En la etapa de explotación, utilizamos los resultados para probar nuestros ataques contra los vectores potenciales y ejecutarlos contra los sistemas objetivo para obtener acceso inicial a esos sistemas.

4. Post-Exploitación
En esta etapa de la prueba de penetración, ya tenemos acceso a la máquina explotada y nos aseguramos de que todavía tenemos acceso a ella, incluso si se realizan modificaciones y cambios. Durante esta fase, podemos intentar escalar nuestros privilegios para obtener los derechos más altos posibles y buscar datos sensibles como credenciales u otros datos que el cliente se preocupa de proteger (saqueo). A veces realizamos post-explotación para demostrar a un cliente el impacto de nuestro acceso. Otras veces realizamos post-explotación como insumo al proceso de movimiento lateral descrito a continuación.

5. Movimiento Lateral
Movimiento lateral describe el movimiento dentro de la red interna de nuestra empresa objetivo para acceder a hosts adicionales en el mismo nivel de privilegios o un nivel superior. A menudo es un proceso iterativo combinado con actividades posteriores a la explotación hasta que alcanzamos nuestro objetivo. Por ejemplo, ganamos un punto de apoyo en un servidor web, escalamos privilegios y encontramos una contraseña en el registro. Realizamos una enumeración adicional y vemos que esta contraseña funciona para acceder a un servidor de base de datos como usuario administrador local. Desde aquí, podemos saquear datos sensibles de la base de datos y encontrar otras credenciales para ampliar nuestro acceso a la red. En esta etapa, utilizaremos típicamente muchas técnicas basadas en la información encontrada en el anfitrión o servidor explotado.

6. Prueba de concepto
En esta etapa, documentamos, paso a paso, los pasos que tomamos para lograr un compromiso de red o algún nivel de acceso. Nuestro objetivo es pintar un cuadro de cómo fuimos capaces de encadenar múltiples debilidades para alcanzar nuestro objetivo para que puedan ver un cuadro claro de cómo cada vulnerabilidad encaja y ayudar a priorizar sus esfuerzos de remediación. Si no documentamos bien nuestros pasos, es difícil para el cliente entender lo que pudimos hacer y, por lo tanto, hace que sus esfuerzos de remediación sean más difíciles. Si fuera posible, podríamos crear uno o más scripts para automatizar los pasos que tomamos para ayudar a nuestro cliente a reproducir nuestros hallazgos. Cubrimos esto en profundidad en el módulo de Documentación e Informes.

7. Post-Engagement
Durante el post-engagement, se prepara documentación detallada tanto para administradores como para la administración de la empresa cliente para entender la gravedad de las vulnerabilidades encontradas. En esta etapa, también limpiamos todos los rastros de nuestras acciones en todos los hosts y servidores. Durante esta etapa, creamos los entregables para nuestro cliente, llevamos a cabo una reunión informativa y, a veces, entregamos una presentación ejecutiva a los ejecutivos de la compañía objetivo o a su junta directiva. Por último, archivaremos nuestros datos de prueba según nuestras obligaciones contractuales y la política de la empresa. Por lo general, conservaremos estos datos durante un período determinado o hasta que realicemos una evaluación posterior a la remediación (nueva prueba) para probar las correcciones del cliente.

![image](https://user-images.githubusercontent.com/115948997/222349338-b3191aee-3699-4af3-944f-ec88b6126d03.png)

### Resumen de fases de un pentest

1. Acciones Previas  - 	 El primer paso es crear todos los documentos necesarios en la fase previa a la evaluación, discutir los objetivos de la evaluación y aclarar cualquier pregunta.
2. Recopilación de información - Una vez finalizadas las actividades de pre-engagement, investigamos el sitio web existente de la compañía que hemos sido asignados para evaluar. Identificamos las tecnologías en uso y aprendemos cómo funciona la aplicación web.
3. Análisis de vulnerabilidades	- Con esta información, podemos buscar vulnerabilidades conocidas e investigar características cuestionables que puedan permitir acciones no deseadas.
4. Explotación - Una vez que hemos encontrado vulnerabilidades potenciales, preparamos nuestro código de explotación, herramientas y entorno y probamos el servidor web para estas vulnerabilidades potenciales.
5. Post-Exploitation - Una vez que hemos explotado con éxito el objetivo, nos metemos en la recopilación de información y examinamos el servidor web desde el interior. Si encontramos información sensible durante esta etapa, intentamos escalar nuestros privilegios (dependiendo del sistema y las configuraciones).
6. Movimiento lateral - Si otros servidores y hosts de la red interna están en el alcance, intentamos movernos a través de la red y acceder a otros hosts y servidores utilizando la información que hemos recopilado.
7. Prueba de concepto -	 Creamos una prueba de concepto que demuestra que estas vulnerabilidades existen y potencialmente incluso automatizar los pasos individuales que desencadenan estas vulnerabilidades.
8. Por último, la documentación - Se completa y se presenta a nuestro cliente como un informe formal entregable. Después, podemos celebrar una reunión informativa para aclarar cualquier cosa sobre nuestras pruebas o resultados y proporcionar el apoyo necesario al personal encargado de remediar nuestros hallazgos.

### Las modalidades de un pentest
Existen varias modalidades de Pentesting, el usar una determinada metodología dependerá de los requerimientos y especificaciones del cliente, entre ellas destacan:

* Black Box: el pentester no tiene acceso a información previa sobre el sistema a evaluar, y debe realizar la búsqueda de vulnerabilidades a través de pruebas de penetración sin contar con ninguna información previa.
* White Box: el pentester tiene acceso a la información técnica del sistema que se está evaluando, como la infraestructura, la configuración, el software, usuarios, credenciales o privilegios.
* Gray Box: es una combinación de las dos anteriores, el pentester cuenta con una cantidad limitada de información sobre el sistema, lo suficiente para simular un ataque real.

### Ejercicios en sitio o remotos. 
Cada prueba de penetración es diferente en términos de alcance, resultados y entorno, dependiendo de la línea de servicio e infraestructura del cliente. Aparte de las diferentes etapas de prueba de penetración que podemos ejecutar (PTES), nuestras actividades pueden variar dependiendo del tipo de prueba de penetración, que puede ampliar o limitar nuestro entorno de trabajo y capacidades.

Las pruebas pueden realizarse de forma remota o en sitio, dependiendo de la necesidad del cliente. Si es remoto, normalmente les enviaremos un equipo con nuestra distribución de pruebas de penetración de elección preinstalada o les proporcionaremos una VM personalizada que llamará a nuestra infraestructura a través de OpenVPN o escritorio remoto. 

Habrá otros casos donde el cliente elegirá alojar una en el equipo que les hagamos llegar (donde debemos iniciar sesión y personalizar un poco el primer día) y darnos acceso SSH a través de una ACL de IP o acceso VPN directamente a su red. 

Algunos clientes preferirán no alojar ninguna imagen y proporcionar acceso VPN, en cuyo caso somos libres de probar desde nuestras propias máquinas virtuales locales de Linux y Windows.

Por esto, es esencial tener una máquina virtual Linux y Windows personalizadas y totalmente actualizadas. Ciertas herramientas funcionan mejor (o solo) en Linux, y tener una VM de Windows hace que las tareas específicas (como trabajar o auditar aplicaciones de Windows) sean mucho más fáciles y eficientes.
Independientemente de la configuración elegida, debemos guiar a nuestros clientes sobre los pros y los contras de cada una y ayudarles a guiarlos hacia la mejor solución posible en función de su red y requisitos.

Esta es otra área de pruebas de penetración en la que debemos ser versátiles y adaptables como expertos en la materia. Debemos asegurarnos de estar completamente preparados el día 1 de la evaluación con las herramientas adecuadas para proporcionar al cliente el mejor valor posible y una evaluación en profundidad. 

Cada entorno es diferente, y nunca sabemos lo que encontraremos una vez que comencemos a enumerar la red y descubrir problemas. Tenemos que compilar/ instalar herramientas o descargar scripts específicos a nuestra máquina virtual de ataque durante casi todas las evaluaciones que realizamos. 
Tener nuestras herramientas configuradas de la mejor manera posible asegurará que no perdamos tiempo en los primeros días de la evaluación, sino que solo tengamos que hacer cambios en nuestras máquinas virtuales de evaluación para escenarios específicos que encontremos durante la evaluación.

### Medidas de precaución durante las pruebas de penetración

Hemos preparado una lista de precauciones que recomendamos seguir durante cada prueba de penetración para evitar violar la mayoría de las leyes. Además, también debemos ser conscientes de que algunos países tienen regulaciones adicionales que se aplican a casos específicos, y debemos informarnos o preguntar a nuestro abogado.

Medidas Cautelares
* Obtener el consentimiento escrito del propietario o representante autorizado de la computadora o red que se está probando
* Realizar las pruebas dentro del ámbito del consentimiento obtenido únicamente y respetar las limitaciones especificadas
* Tomar medidas para evitar causar daños a los sistemas o redes que se están probando
* No acceder, utilizar o divulgar datos personales o cualquier otra información obtenida durante la prueba sin permiso
* No interceptar comunicaciones electrónicas sin el consentimiento de una de las partes en la comunicación
* No realizar pruebas en sistemas o redes que estén cubiertos por la Ley de Portabilidad y Responsabilidad de Seguros de Salud (HIPAA) sin la debida autorización

### Regulaciones Comúnes. 

Las empresas deben cumplir con las normas de seguridad de datos dependiendo del tipo de datos involucrados. Estos incluyen, pero no se limitan a:

* (NIST) - Instituto Nacional de Normas y Tecnología 	
* (CIS Controls) - Centro de Controles de Seguridad de Internet
* (ISO) - Organización Internacional de Normalización 	
* (PCI-DSS) - El estándar de seguridad de datos de la industria de tarjetas de pago
* (RGPD) - Reglamento General de Protección de Datos 	
* (COBIT) - Objetivos de Control para la Información y Tecnologías Relacionadas
* (FedRAMP) - El Programa Federal de Gestión de Riesgos y Autorizaciones 	
* (ITAR) - Reglamento de tráfico internacional de armas
* (AICPA) - Instituto Americano de Contadores Públicos 	
* (Estándares CIP de NERC) - Estándares de protección de infraestructura crítica de NERC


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
