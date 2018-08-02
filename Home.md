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
Es una secuencia de bits único de cada dispositivo conectado a la red.

## Puerto
Es el valor que se usa, en el modelo de la capa de transporte, para distinguir entre las múltiples aplicaciones que se pueden conectar al mismo host, o puesto de trabajo.

