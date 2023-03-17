![image](https://user-images.githubusercontent.com/115948997/225791585-55899cbc-a5b1-4d6b-a382-3858f83d5db1.png)

# ¿Qué es un CTF?

CTF es el acrónimo de "Capture The Flag" (Capturar la Bandera, en español), un tipo de competencia de ciberseguridad en la que los participantes se enfrentan a diversos desafíos relacionados con la seguridad informática y el hacking ético. Estos desafíos pueden incluir tareas como encontrar vulnerabilidades, explotar sistemas, realizar ingeniería inversa, criptografía, análisis forense, entre otros.

Los CTFs suelen dividirse en dos categorías principales:

* Jeopardy-style: Los desafíos se organizan en categorías y se asigna una puntuación a cada uno, generalmente basada en la dificultad. Los equipos o individuos ganan puntos al resolver los desafíos y el ganador es quien acumula más puntos al final del evento.

* Attack-Defense: En este estilo de CTF, cada equipo tiene su propio conjunto de sistemas o servicios que deben proteger, mientras intentan atacar y explotar los sistemas de otros equipos. El objetivo es capturar "banderas" de los sistemas de los equipos oponentes, proteger las propias y mantener los servicios en funcionamiento. Los equipos ganan puntos al capturar banderas de otros equipos y mantener sus propios sistemas seguros.

Los CTFs son populares en la comunidad de ciberseguridad, ya que ofrecen una forma práctica y competitiva de aprender y mejorar habilidades de seguridad informática, además de fomentar el trabajo en equipo y la colaboración.

# Herramientas Básicas. 

### SSH
Secure Shell (SSH) es un protocolo de red que se ejecuta en el puerto 22 de forma predeterminada y proporciona tanto a los usuarios, como los administradores del sistema, una forma segura de acceder a un equipo de forma remota. 

SSH se puede configurar con autenticación de contraseña o sin contraseña utilizando la autenticación de claves, utilizando un par de llaves públicas/ privadas SSH. 
SSH se puede utilizar para acceder remotamente a sistemas en la misma red, o, a través de Internet, facilitar las conexiones a recursos en otras redes mediante el reenvío de puertos/ proxying, y cargar/ descargar archivos desde y hacia sistemas remotos.

SSH utiliza un modelo cliente-servidor, conectando un usuario que ejecuta una aplicación cliente SSH como OpenSSH a un servidor SSH. 
Al atacar una caja o durante una evaluación del mundo real, a menudo obtenemos credenciales de texto claro o una clave privada SSH que se puede aprovechar para conectarse directamente a un sistema a través de SSH. 

Una conexión SSH suele ser mucho más estable que una conexión de shell inversa y a menudo se puede utilizar como un "host de salto" para enumerar y atacar a otros hosts en la red, podemos usar SSH para iniciar sesión remotamente en el servidor usando el nombre de usuario @ la IP del servidor remoto, de la siguiente manera:

`ssh user@[ip]`

![image](https://user-images.githubusercontent.com/115948997/225792570-a7f5138c-3b92-4306-84c9-a34266979c16.png)

También es posible leer claves privadas locales almacenadas en un sistema comprometido o agregar nuestra clave pública para obtener acceso SSH a un usuario específico, pero esto lo veremos en la sección de escalada de privilegios. 

Como podemos ver, SSH es una excelente herramienta para conectarse de forma segura a una máquina remota. 
También proporciona una forma de asignar puertos locales en la máquina remota a nuestro localhost, que puede ser útil a veces.

### SSH
