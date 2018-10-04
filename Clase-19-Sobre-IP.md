## Capa de red
En la capa de red, la Internet puede verse como un conjunto de redes, o Sistemas Autónomos (AS) interconectados. No hay una estructura real, pero existen varias redes troncales **(backbones)** principales.

## IP
El pegamento que mantiene unida a Internet es el protocolo de capa de red, IP (Protocolo de Internet,
del inglés Internet Protocol)

# Protocolo IP version 4
Un datagrama IPv4 consiste en dos partes: el **encabezado** y el **cuerpo** o carga útil. El **encabezado** tiene una parte fija de 20 bytes y una parte opcional de longitud variable.
![](https://i.imgur.com/6plEyQb.png)

### Versión
El campo Versión lleva el registro de la versión del protocolo al que pertenece el datagrama.  (0100) o (0110).

### IHL
Indica la longitud del encabezado en palabras es decir indica el tamaño de cabecera.

### Servicio diferenciado
Se usa para distinguir entre las diferentes clases de servicios.

### Longitud Total
Es el tamaño total, en octetos del datagrama, incluyendo tamaño de cabecera y el de los datos.

### Identificación
Es necesario para que el host de destino determine a qué paquete pertenece un fragmento recién llegado.

### Tres bits
El primero es un bit sin uso. El siguiente esta relacionado con la fragmentacion, el bit DF (Don't Fragment) Y finalmente el bit MF (More Fragment).

### Desplazamiento del fragmento
indica a qué parte del paquete actual pertenece este fragmento. Todos los fragmentos excepto el último del datagrama deben ser un múltiplo de 8 bytes, que es la unidad de fragmentos elemental.

### TtL (Tiempo de vida)
Es un contador que se utiliza para limitar el tiempo de vida de un paquete.

### Protocolo
El campo Protocolo le indica a cuál proceso de transporte debe entregar el paquete. TCP es una posibilidad, pero también están UDP y otros más.

### Suma de verificación del encabezado
Es útil para detectar errores mientras el paquete viaja por la red Se recalcula cada vez que algún nodo cambia alguno de sus campos (por ejemplo, el Tiempo de Vida).

### Dirección de origen
Indica la dirección IP de las interfaces de red de la fuente.

### Dirección de destino
Indica la dirección IP de las interfaces de red del destino.

### Opciones
Se diseñó para proporcionar un recurso que permitiera que las versiones subsiguientes del protocolo incluyeran información que no estuviera presente en el diseño original, para que los experimentadores puedan probar ideas nuevas y evitar la asignación de bits de encabezado a la información que se necesite muy poco.

### Sobre Direcciones IP.
Es importante tener en cuenta que una dirección IP en realidad no se refiere a un host, sino a una interfaz de red, por lo que si un host está en dos redes, debe tener dos direcciones IP. Sin embargo, en la práctica la mayoría de los hosts están en una red y, por ende, tienen una dirección IP. En contraste, los enrutadores tienen varias interfaces y, por lo tanto, múltiples direcciones IP.

## Prefijo
A diferencia de las direcciones Ethernet, las direcciones IP son jerárquicas. A una red le corresponde un bloque de espacio de direcciones IP, este bloque se llama prefijo.

Las direcciones IP se escriben en notación decimal con puntos. En este formato, cada uno de los 4 bytes se escribe en decimal, de 0 a 255. Por ejemplo, la dirección hexadecimal 80D00297 de 32 bits se escribe como 128.208.2.151.En nuestro ejemplo, si el prefijo contiene 28 direccciones y, por lo tanto, deja 24 bits para la porción de red, se escribe como 128.208.0.0/24. ”. La longitud del prefijo corresponde a una máscara binaria de 1s en la porción de red. Cuando se escribe de esta forma, se denomina máscara de subred.

### Ventajas
La ventaja clave de los prefijos es que los enrutadores pueden reenviar paquetes con en base en la porción de red de la dirección, siempre y cuando cada una de las redes tenga un bloque de direcciones único. Esto hace que las tablas de enrutamiento sean mucho más pequeñas de lo que podrían ser con cualquier otro método.

### Desventajas
Aunque el uso de una jerarquía permite a Internet escalar, tiene dos desventajas. En primer lugar, la dirección IP de un host depende de su ubicación en la red. Cada dirección IP pertenece a una red específica, por lo que los enrutadores
sólo podrán entregar paquetes destinados a esa dirección en la red.  La segunda desventaja es que la jerarquía desperdicia direcciones a menos que se administre con cuidado. Si se asignan direcciones a las redes en bloques (muy) grandes, habrá (muchas) direcciones que se asignen pero no se utilicen.

## Subredes
Para evitar conflictos, los números de red se administran a través de una corporación sin fines de lucro
llamada ICANN (Corporación de Internet para la Asignación de Nombres y Números, del inglés Internet Corporation for Assigned Names and Numbers.

Se hace necesario dividir el bloque de direcciones en varias partes para uso interno en forma de múltiples redes, de manera que se pueda actuar como una sola red para el mundo exterior. A estas partes de la red se les llama **subredes**. 

## CIDR: Enrutamiento Interdominio sin Clases

### Super Red
Una superred o supernet es una red IP que está formada por la combinación de dos o más redes o subredes con un prefijo CIDR común. El prefijo de enrutado de la superred comprende los prefijos de las redes que la constituye. No debe contener prefijos de otras redes que no estén en el mismo camino de enrutado. El proceso de formar una superred es denominado **supernetting o agregación** de rutas.

## NAT: Traducción de Dirección de Red
La traducción de direcciones de red, también llamado enmascaramiento de IP o NAT (del inglés Network Address Translation), es un mecanismo utilizado por routers IP para intercambiar paquetes entre dos redes que asignan mutuamente direcciones incompatibles. Consiste en convertir, en tiempo real, las direcciones utilizadas en los paquetes transportados. También es necesario editar los paquetes para permitir la operación de protocolos que incluyen información de direcciones dentro de la conversación del protocolo.

La idea básica detrás de NAT es que el ISP asigne a cada hogar o negocio una sola dirección IP (o a lo más, una pequeña cantidad de éstas) para el tráfico de Internet. Dentro de la red del cliente, cada computadora obtiene una dirección IP única, la cual se utiliza para enrutar el tráfico interno. Sin embargo, justo antes de que un paquete salga de la red del cliente y vaya al ISP, la dirección IP única interna se traduce a la dirección IP pública compartida. 

# IP Versión 6

**Internet Engineering Task Force (IETF)** (en español, Grupo de Trabajo de Ingeniería de Internet1​) es una organización internacional abierta de normalización, que tiene como objetivos el contribuir a la ingeniería de Internet, actuando en diversas áreas, como transporte, encaminamiento, seguridad. 

Primero que nada, IPv6 tiene direcciones más largas que IPv4. Son de 128 bits, lo cual resuelve el problema deseado: proporcionar un suministro efectivamente ilimitado de direcciones de Internet.

La segunda mejora importante de IPv6 es la simplificación del encabezado. Sólo contiene siete campos
(en comparación con los 13 de IPv4). Este cambio permite a los enrutadores procesar los paquetes
con más rapidez y, por ende, mejora la velocidad de transmisión real y el retardo. 

La tercera mejora importante es un soporte mejorado para las opciones. Este cambio era esencial con el nuevo encabezado, ya que los campos que antes eran requeridos ahora son opcionales (debido a que no se utilizan con tanta frecuencia)

Una cuarta área en la que IPv6 representa un gran avance es la seguridad.

### Encabezado IPv6
![](https://docs.oracle.com/cd/E19957-01/820-2981/images/HeaderFormat.gif)

### Versión
Número de versión de 4 bits del protocolo de Internet = 6.

### Clase de tráfico
Campo de clase de tráfico de 8 bits.

### Etiqueta de flujo 
Campo de 20 bits.

### Tamaño de carga útil 
Entero sin signo de 16 bits, que representa el resto del paquete que sigue al encabezado de IPv6, en octetos.

### Encabezado siguiente
Selector de 8 bits. Identifica el tipo de encabezado que va inmediatamente después del encabezado de IPv6. Emplea los mismos valores que el campo de protocolo IPv4.

### Límite de salto
Entero sin signo de 8 bits. Disminuye en uno cada nodo que reenvía el paquete. El paquete se desecha si el límite de salto se reduce a cero.

### Dirección de origen
128 bits. Dirección del remitente inicial del paquete.

### Dirección de destino: 128 bits. 
Dirección del destinatario previsto del paquete. El destinatario previsto no es necesariamente el destinatario si existe un encabezado de enrutamiento opcional.

Se ha desarrollado una nueva notación para escribir direcciones de 16 bytes, las cuales se escriben como ocho grupos de cuatro dígitos hexadecimales, separando los grupos por dos puntos, como el siguiente ejemplo:

8000:0000:0000:0000:0123:4567:89AB:CDEF

Ya que muchas direcciones tendrán muchos ceros en ellas, se han autorizado tres optimizaciones. Primero, se pueden omitir los ceros a la izquierda dentro de un grupo, por lo que es posible escribir 0123 como 123. Segundo, se pueden reemplazar uno o más grupos de 16 bits cero por un par de signos de dos puntos. Por lo tanto, la dirección anterior se vuelve ahora

8000::123:4567:89AB:CDEF

Por último, las direcciones IPv4 se pueden escribir como un par de signos de dos puntos y un número decimal anterior separado por puntos, por ejemplo:

::192.31.20.46

### Extensión de encabezado
Estos encabezados se pueden usar para proporcionar información adicional, pero codificada de una manera eficiente. 

# Protocolos de control en Internet
Además el IP que se utiliza para la transferencia de datos, Internet tiene varios protocolos de control
complementarios que se utilizan en la capa de red, como ICMP, ARP y DHCP

## ICMP: Protocolo de Mensajes de Control en Internet
El 'Protocolo de Mensajes de Control de Internet' o ICMP (por sus siglas en inglés de Internet Control Message Protocol) es el sub protocolo de control y notificación de errores del Protocolo de Internet (IP). Como tal, se usa para enviar mensajes de error, indicando por ejemplo que un router o host no puede ser localizado. También puede ser utilizado para transmitir mensajes ICMP Query.

## ARP: Protocolo de Resolución de Direcciones
El protocolo de resolución de direcciones (ARP, del inglés Address Resolution Protocol) es un protocolo de comunicaciones de la capa de enlace, responsable de encontrar la dirección de hardware (Ethernet MAC) que corresponde a una determinada dirección IP. Para ello se envía un paquete (ARP request) a la dirección de difusión de la red (broadcast, MAC = FF FF FF FF FF FF) que contiene la dirección IP por la que se pregunta, y se espera a que esa máquina (u otra) responda (ARP reply) con la dirección Ethernet que le corresponde.

## DHCP: el Protocolo de Configuración Dinámica de Host
El protocolo de configuración dinámica de host (en inglés: Dynamic Host Configuration Protocol, también conocido por sus siglas de DHCP) es un protocolo de red de tipo cliente/servidor mediante el cual un servidor DHCP asigna dinámicamente una dirección IP y otros parámetros de configuración de red a cada dispositivo en una red para que puedan comunicarse con otras redes IP.
