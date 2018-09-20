# Redes y Comunicacion
## Red
Una red es un conjunto de computadoras y otros dispositivos geográficamente dispersos que pueden enviar o recibir datos el uno del otro, aproximadamente en tiempo real.
## Elementos de una red.
**Físicos**: nodos y enlaces.

**Lógicos**: Control, configuración de la red, software básico de telecomunicaciones.

## Clasificación de las redes según la distancia geográfica.
Se pueden clasificar por:

**Redes de Área Local (LAN)**

**Redes de Área Amplia (WAN)**

**Redes Metropolitanas (MAN)**

## Topologia
Es la forma de configurar la red
## Estructura de red

**Host**: Computador completamente funcional conectado a una red

**Subred de Comunicaciones**: Interconecta los hosts transportando mensajes entre ellos.
## Topologías
Existen tres tipos de topologías básicas:

**Topología de Bus**: Es el método mas común y sencillo de red. Un solo cable llamado linea principal conecta todos los equipos a una linea de comunicaciones.

**Topología de estrella**: Los equipos se conectan mediante segmentos de cable a un componente central llamado concentrador que hace las veces de conmutador. Las señales se trasmiten desde el equipo que las envía, pasando por el concentrador hasta el equipo de destino.

**Topología de anillo**: Los equipos se conectan formando un circulo de cable. Los mensajes se mueven en una misma dirección y pasa por todos los equipos.

## Nodos 
Como ejemplos tenemos los computadores, las impresoras, concentradores, etc...

## Enlaces
Generalmente son cables, o señales de radio que van de un nodo a otro.
## Clasificación de las redes según su funcionamiento.
**Redes punto a punto**: 

* Todos los equipos son semejantes (Ninguno funciona como un servidor especializado)
* No existe administrador de los recursos que se comparten en la red.
* Cada usuario es administrador de su propio equipo.

Este tipo de redes resulta adecuada cuando:

* Hay menos de 10 usuarios.
* Todos los usuarios están ubicados en la misma área.
* La seguridad no es un problema.
* No se espera un crecimiento muy grande de la organización.

**Redes basadas en servidor**:

* Se caracterizar por que puede ser centralizada, controlada y fácil de administrar.
* La seguridad puede proporcionarse por un administrador.
* Es mas fácil hacer copias de seguridad.
* Soporta miles de usuarios.

## Interredes (Internetworking)
Es un sistema de comunicación entre redes de forma que se oculte los protocolos y las tecnologías que se usan para enlazar cada una de las redes individuales.

## Redes basadas en niveles
El intercambio de datos entre dos equipos es muy complejo por ende se puede dividir en tareas distintas como:
* Reconocer los datos.
* Dividir los datos en fragmentos manejables.
* Agregar información a cada fragmento de datos para determinar su ubicación e identificar el receptor.
* Agregar información para la comprobación de errores.
* Poner los datos sobre la red y enviarlos.

## Modelo de referencia
Es una visión o esquema que permite definir el alcance y la arquitectura de un sistema, es decir es una herramienta conceptual que ayuda a entender la estructura y  los mecanismos de un sistema. El mas utilizado es el [OSI](https://es.wikipedia.org/wiki/Modelo_OSI)

## Protocolo
Un protocolo es el conjunto de reglas que rigen el intercambio de información a través de una red de computadoras.

Entre las caracteristicas que se deben tener en cuenta al pensar en protocolos es que
* Existen muchos protocolos.
* Algunos protocolos funcionan en varios niveles OSI.
* Varios protocolos pueden funcionar juntos en lo que se conoce como una pila o conjunto de protocolos.

## Dirección
Es una secuencia de bits único de cada dispositivo conectado a la red. Se define mediante la identificación de la red y la identificación del host dentro de la misma.


## Puerto
Es el valor que se usa, en el modelo de la capa de transporte, para distinguir entre las múltiples aplicaciones que se pueden conectar al mismo host, o puesto de trabajo.

## Redes punto a punto
Las redes punto a punto son aquellas en el canal de datos de comunicación es solo entre dos nodos, en los que uno cumple el papel de emisor y el otro de receptor según sea el caso.

## Redes basadas en el servidor
Son los tipos de redes mas usadas en redes, como su nombre lo indica es una red que se sustenta en un equipo "servidor" que es un equipo optimizado de manera que responda rápidamente a las peticiones de los dispositivos clientes.

## Internet
Es un conjunto de redes interconectadas que utilizan la familia de protocolos TCP/IP.

## Firewall o cortafuegos
Es un sistema de hardware o software que sirve para gestionar o bloquear el acceso de comunicación entre dos redes o dos dispositivos de una misma red.

## Proxy Server
Es un servidor que hace las veces de intermediario en las peticiones de recursos entre dispositivos.

## Direcciones Classful
* Direcciones Clase A (Prefijo /8): numero muy grande de hosts 001. a 126. Sus primer bit es 0
* Direcciones Clase B (Prefijo /16) : redes medianas 128. a 191. Sus primeros bits son 10
* Direcciones Clase C (Prefijo /24) : redes LAN pequeñas 192. a 223. Sus primeros bits son 110
* Direcciones Clase D : Comunicaciones multicast 224. a 239 Sus primeros bits son 110
* Direcciones Clase E : Fines experimentales Sus primeros bits son 1111

## Direcciones Classless
Con este tipo de dirección pueden definirse diferentes longitudes para el prefijo de red

## Dirección de loopback
Las implementaciones TCP/IP soportan una interfaz virtual llamada interfaz de loopback que pertenece a un bloque reservado de 127.0.0.0 y 127.255.255.255.254 a esta interfaz tambien se le asigna el nombre de localhost.

## DNS: Domain Name System
Fue inventado en 1984 y permite a los usuarios de red utilizar nombres jerárquicos sencillos para comunicarse con otros equipos en vez de usar sus direcciones IP. Un cliente DNS, envía peticiones a un servidor de nombres, el servidor de nombres devuelve la información solicitada, dirige la solicitud a otro servidor de nombre o devuelve un mensaje de error si la petición no pudo ser resuelta.

## Domain Name Space
Es la base de datos DNS y se caracteriza por tener una estructura tipo "árbol"(Padre e hijos).

## Network Solutions
Es la empresa que administra los dominios
* .com
* .net
* .org
* .gov
* .edu
* .mil
Ademas de los dominios de paises

## InetAddress
**Factory Methods** : Las instancias de la clase InetAdress se realizan con estos métodos llamados "métodos de fabrica". Entre estos tenemos:

* **static InetAddress getLocalHost() throws UnknownHostException**
* **static InetAddress getByName() throws UnknownHostException**
* **static InetAddress[] getAllByName() throws UnknownHostException**

## Cluster de servidores
Conjunto de servidores con propia dirección IP asociados a un mismo nombre DNS.


