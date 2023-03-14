# Primeros Pasos. 

## **Introducción.**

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

## **El proceso del Pentesting.**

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
* No realizar pruebas en sistemas o redes que estén cubiertos por la Ley de Portabilidad y Responsabilidad de Seguros de Salud (HIPAA) sin la debida autorización.

### Análisis y Clasificación de Vulnerabilidades. 

Una evaluación de vulnerabilidades tiene como objetivo identificar y categorizar los riesgos para las debilidades de seguridad identificadas en los activos dentro de un entorno. 
Es importante señalar que hay poca o nula explotación manual durante este tipo de evaluación. Un análisis de vulnerabilidad también proporciona medidas correctivas para solucionar los problemas.

El propósito de este tipo de evaluación es entender, identificar y categorizar el nivel de riesgo de los problemas más aparentes presentes en un entorno sin realmente llegar a explotarlos. Dependiendo del alcance de la evaluación, algunos clientes pueden pedirnos que validemos tantas vulnerabilidades como sea posible realizando una explotación mínimamente invasiva para confirmar los hallazgos del escáner y descartar falsos positivos. 
Otros clientes solicitarán un informe de todos los hallazgos identificados por el escáner. 
Al igual que con cualquier evaluación, es esencial aclarar el alcance y la intención de la evaluación de la vulnerabilidad antes de comenzar. 
La gestión de vulnerabilidades es vital para ayudar a las organizaciones a identificar los puntos en su infraestructura, comprender el nivel de riesgo y calcular y priorizar las medidas correctivas.

También es importante tener en cuenta que las organizaciones siempre deben probar los parches y actualizaciones de seguridad antes de empujarlos a su entorno para evitar interrupciones o incompatibilidades que pudieran atentar contra la disponibilidad de sus servicios.

Las vulnerabilidades, las amenazas y los exploits juegan un papel en la medición del nivel de riesgo en las debilidades al determinar la probabilidad y el impacto de cada una de estas. 
Por ejemplo, las vulnerabilidades que tienen un código de explotación fiable (exploit) y es probable que se utilicen para acceder a la red de una organización relativamente fácil, aumentarían significativamente el riesgo de un problema debido al impacto. Si un atacante tiene acceso a la red interna, podría potencialmente ver, editar o eliminar documentos sensibles cruciales para las operaciones comerciales de la organización. 
Podemos utilizar una matriz de riesgo cualitativa para medir el riesgo basado en la probabilidad y el impacto con la tabla que se muestra a continuación.

Impact = Impacto en caso de ser explotada | Likelihood = Probabilidad de ser explotada por una amenaza

![image](https://user-images.githubusercontent.com/115948997/224866015-a8bc3887-c200-4fb3-8b95-866453763a49.png)

En este ejemplo, podemos ver que una vulnerabilidad con baja probabilidad de ser explotada y bajo impacto de explotación sería el nivel de riesgo más bajo, mientras que una vulnerabilidad con una alta probabilidad de ser explotada y capaz de causar el mayor impacto en una organización representaría el mayor riesgo y deberá ser priorizada la remediación.

### Common Vulnerability Scoring System (CVSS) 

Hay varias maneras de calificar o calcular las calificaciones de gravedad de las vulnerabilidades. 
El Common Vulnerability Scoring System (CVSS) es un estándar internacional de la industria para realizar estos cálculos. 

Muchas herramientas de escaneo aplicarán estas puntuaciones a cada hallazgo como parte de los resultados del escaneo, pero es importante que entendamos cómo se derivan estas puntuaciones en caso de que necesitemos calcular una a mano o justificar la puntuación aplicada a una vulnerabilidad dada.

El CVSS se utiliza a menudo junto con el llamado Microsoft DREAD. DREAD es un sistema de evaluación de riesgos desarrollado por Microsoft para ayudar a los profesionales de seguridad de TI a evaluar la gravedad de las amenazas y vulnerabilidades de seguridad. 
Se utiliza para realizar un análisis de riesgos utilizando una escala de 10 puntos para evaluar la gravedad de las amenazas y vulnerabilidades de seguridad. Con esto, calculamos el riesgo de una amenaza o vulnerabilidad en base a cinco factores principales:

* Daño Potencial
* Facilidad de reprodución
* Explotabilidad
* Usuarios afectados
* Detectabilidad

El modelo es esencial para la estrategia de seguridad de Microsoft y se utiliza para supervisar, evaluar y responder a las amenazas y vulnerabilidades de seguridad en los productos de Microsoft. También sirve como referencia para que los profesionales y administradores de seguridad de TI realicen su evaluación de riesgos y prioricen las amenazas y vulnerabilidades de seguridad.

### Puntación o Calificación de Riesgo. 

El sistema CVSS ayuda a categorizar el riesgo asociado con un problema y permite a las organizaciones priorizar los problemas en función de la calificación.

Las mediciones del CVSS consisten en: Facilidad de explotación e impacto a la organización, la explotabilidad o facilidad de explotación se evalúa en base a los parámetros: 

* AV - Access Vector - Vector de Acceso - Medio por el cual la vulnerabilidad se ataca
* AC - Access Complexity - Complejidad de Acceso - Dificultad de la explotación 
* A - Authentication - Autenticación - Permisos requeridos para explotar la vulnerabilidad

![image](https://user-images.githubusercontent.com/115948997/224871091-07ead270-411b-4bec-99f5-fffa38169df1.png)

Las métricas de impacto consisten en la triada de la CIA, incluyendo confidencialidad, integridad y disponibilidad.
Las métricas de explotabilidad son una forma de evaluar los medios técnicos necesarios para explotar el problema utilizando las métricas siguientes:

* Vector de ataque
* Complejidad de Ataque
* Privilegios necesarios
* Interacción del usuario

### ### Madurez del código de explotación 

La métrica Exploit Code Maturity representa la probabilidad de que se explote un problema basado en la facilidad de las técnicas de explotación. Hay varios valores métricos asociados con esta métrica, incluyendo No Definido, Alto, Funcional, Prueba de Concepto y No Probado.

Un valor 'No definido' se refiere a saltarse esta métrica en particular. Un valor 'Alto' representa un exploit trabajando constantemente para el problema y es fácilmente identificable con herramientas automatizadas. Un valor funcional indica que hay código de explotación disponible para el público. Una prueba de concepto demuestra que un código de explotación PoC está disponible, pero requeriría cambios para que un atacante explote el problema con éxito.

### Nivel de Renediación
El nivel de Remediación se utiliza para identificar la priorización de una vulnerabilidad. Los valores métricos asociados con esta métrica incluyen No definido, No disponible, Solución temporal y Corrección oficial.

Un valor 'No definido' se refiere a saltarse esta métrica en particular. Un valor 'No disponible' indica que no hay parche disponible para la vulnerabilidad. Un valor 'Solución alternativa' indica una solución no oficial lanzada hasta un parche oficial por el proveedor. Un 'Arreglo Temporal' significa que un proveedor oficial ha proporcionado una solución temporal, pero no ha lanzado un parche para el problema. Una 'Corrección Oficial' indica que un proveedor ha lanzado un parche oficial para el problema para el público.

### Informe Confianza
Report Confidence representa la validación de la vulnerabilidad y la precisión de los detalles técnicos de la cuestión. Los valores métricos asociados con esta métrica incluyen No definido, Confirmado, Razonable y Desconocido.

Un valor 'No definido' se refiere a saltarse esta métrica en particular. Un valor 'Confirmado' indica que hay varias fuentes con información detallada que confirma la vulnerabilidad. Un valor 'razonable' indica que las fuentes han publicado información sobre la vulnerabilidad. Sin embargo, no hay total confianza en que alguien lograría el mismo resultado debido a la falta de detalles de la reproducción de la hazaña para el problema.

En el siguiente link puedes obtener una lista detallada de cada uno de los valores disponibles:
[CVSS Index](https://nvd.nist.gov/vuln-metrics/cvss/v3-calculator) 


### Regulaciones Comunes. 

![image](https://user-images.githubusercontent.com/115948997/224872066-7945c33b-d04c-4ede-9eb8-8df758b2b350.png)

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

### Sobre los reportes y entregables del cliente 

Antes de completar la evaluación y desconectar de la red interna del cliente o enviar correos electrónicos de notificación "stop" para señalar el final de las pruebas (lo que significa que no habrá más interacción con los hosts del cliente), debemos asegurarnos de tener la documentación adecuada para todos los hallazgos que planeamos incluir en nuestro informe. 

Esto incluye la salida de comandos, capturas de pantalla, una lista de hosts afectados y cualquier otra cosa específica para el entorno o la búsqueda del cliente. También debemos asegurarnos de haber recuperado toda la salida de escaneo y registro si el cliente alojó una VM en su infraestructura para una prueba de penetración interna y cualquier otro dato que pueda incluirse como parte del informe o como documentación complementaria. No debemos conservar ninguna Información Personal Identificable (PII), información potencialmente incriminatoria u otros datos confidenciales que hayamos encontrado durante las pruebas.

Ya deberíamos tener una lista detallada de los hallazgos que incluiremos en el informe y todos los detalles necesarios para adaptar los hallazgos al entorno del cliente. Nuestro informe entregable (que se cubre en detalle en el módulo de Documentación e Informes) debe consistir en lo siguiente:


* Una cadena de ataque (en caso de compromiso interno total o externo al acceso interno) detallando las medidas adoptadas para lograr el compromiso

* Un resumen ejecutivo fuerte que una audiencia no técnica puede entender

* Hallazgos detallados específicos para el entorno del cliente que incluyen una calificación de riesgo, detección de impacto, recomendaciones de remediación y referencias externas de alta calidad relacionadas con el tema

* Pasos adecuados para reproducir cada hallazgo para que el equipo responsable de la remediación pueda entender y probar el problema mientras pone las correcciones en su lugar

* Recomendaciones a corto, medio y largo plazo específicas para el medio ambiente

* Apéndices que incluyen información como el alcance del objetivo, datos OSINT (si son relevantes para el compromiso), análisis de descifrado de contraseñas (si es relevante), puertos descubiertos/ servicios, hosts comprometidos, cuentas comprometidas, archivos transferidos al clientesistemas de propiedad, cualquier creación de cuenta/ modificaciones del sistema, un análisis de seguridad de Active Directory (si es pertinente), datos de exploración relevantes/ documentación complementaria, y cualquier otra información necesaria para explicar un hallazgo o recomendación específica
