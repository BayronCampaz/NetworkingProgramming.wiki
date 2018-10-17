# TCP (Protocolo de Control de Transmisión)
TCP se definió formalmente en el RFC 793 en septiembre de 1981.
## El modelo del servicio TCP
Se obtiene al hacer que tanto el servidor como el receptor creen puntos terminales, llamados _**sockets**_;
### Inetd
Inetd es un demonio presente en la mayoría de sistemas tipo Unix, conocido como el "Super Servidor de Internet", ya que gestiona las conexiones de varios demonios.
### Full Duplex
Todas las conexiones TCP son full dúplex y de punto a punto. Full dúplex significa que el tráfico puede ir en ambas direcciones al mismo tiempo.
### Punto a punto
Significa que cada conexión tiene exactamente dos puntos terminales. TCP no soporta la multidifusión ni la difusión
### Datos Urgentes
Una aplicación emisora puede colocar cierta información de control en el flujo de datos y entregarla a TCP junto con la
bandera URGENT. Este evento hace que TCP deje de acumular datos y transmita de inmediato todo lo que tiene para esa conexión.

## El protocolo TCP
Una característica clave de TCP, y una que domina el diseño del protocolo, es que cada byte de una conexión TCP tiene su propio número de secuencia de 32 bits
### Segmento TCP
Consiste en un encabezado fijo de 20 bytes (más una parte opcional), seguido de cero o más bytes dedatos. El software de TCP decide qué tan grandes deben ser los segmentos. 

Cada segmento debe caber en la MTU (Maximum Transfer Unit) en el emisor y el receptor, de modo que se pueda enviar y recibir en un solo paquete sin fragmentar.
### Protocolo basico
El protocolo básico que utilizan las entidades TCP es el protocolo de ventana deslizante con untamaño dinámico de ventana. Cuando un emisor transmite un segmento, también inicia un temporizador. Cuando llega el segmento al destino, la entidad TCP receptora devuelve un segmento (con datos si existen,de otro modo sin ellos) que contiene un número de confirmación de recepción igual al siguiente número de secuencia que espera recibir, junto con el tamaño de la ventana remanente. Si el temporizador del emisor expira antes de recibir la confirmación de recepción, el emisor transmite de nuevo el segmento

## El encabezado del segmento TCP
![](https://lordratita.files.wordpress.com/2012/06/5.jpg)
### Puerto origen (16 bits).  
Identifica el puerto emisor.
### Puerto destino (16 bits).
Identifica el puerto receptor.
### Número de secuencia (32 bits).
Identifica el byte del flujo de datos enviado por el emisor TCP al receptor TCP que representa el primer byte de datos del segmento.
### Número de confirmación de recepción (32 bits).
Contiene el valor del siguiente número de secuencia que el emisor del segmento espera recibir.
### Longitud de cabecera (4 bits).
Especifica el tamaño de la cabecera en palabras de 32 bits.

### NS (1 bit)
ECN-nonce concealment protection. Para proteger frente a paquetes accidentales o maliciosos que se aprovechan del control de congestión para ganar ancho de banda de la red.
### CWR (1bit)
Congestion Window Reduced. El flag se activa por el host emisor para indicar que ha recibido un segmento ### TCP con el flag ECE activado y ha respondido con el mecanismo de control de congestión.
### ECE (1 bit)
Para dar indicaciones sobre congestión.
### URG (1 bit)
Indica que el campo del puntero urgente es válido.
### ACK (1 bit)
Indica que el campo de asentimiento es válido. Todos los paquetes enviados después del paquete SYN inicial deben tener activo este flag.
### PSH (1 bit)
Push. El receptor debe pasar los datos a la aplicación tan pronto como sea posible, no teniendo que esperar a recibir más datos.
### RST (1 bit)
Reset. Reinicia la conexión, cuando falla un intento de conexión, o al rechazar paquetes no validos.
### SYN (1 bit)
Synchronice. Sincroniza los números de secuencia para iniciar la conexión.
### FIN (1 bit)
Para que el emisor (del paquete) solicite la liberación de la conexión.
###Tamaño de ventana o ventana de recepción (16 bits)
Tamaño de la ventana de recepción que especifica el número máximo de bytes que pueden ser metidos en el buffer de recepción o dicho de otro modo, el número máximo de bytes pendientes de asentimiento. Es un sistema de control de flujo.
### Suma de verificación (16 bits)
Checksum utilizado para la comprobación de errores tanto en la cabecera como en los datos.
### Puntero urgente (16 bits)
Cantidad de bytes desde el número de secuencia que indica el lugar donde acaban los datos urgentes.
### Opciones
Para poder añadir características no cubiertas por la cabecera fija.
### Relleno
Se utiliza para asegurarse que la cabecera acaba con un tamaño múltiplo de 32 bits.

## Establecimiento conexión TCP
En TCP las conexiones se establecen mediante el acuerdo de tres vías.
SERVIDOR ==> espera en forma pasiva (LISTEN y ACCEPT).
CLIENTE ==> (CONNECT) especifica la dirección y el puerto con el que se desea conectar, el tamaño máximo de segmento TCP que está dispuesto a aceptar y de manera opcional algunos datos de usuario (por ejemplo, una contraseña). La primitiva CONNECT envía un segmento TCP con el bit SYN encendido y el bit ACK apagado, y espera una respuesta.

Cuando este segmento llega al destino, la entidad TCP de ahí revisa si hay un proceso que haya ejecutado una primitiva LISTEN en el puerto que se indica en el campo Puerto de destino. Si no lo hay, envía una respuesta con el bit RST encendido para rechazar la conexión.

Si algún proceso está escuchando en el puerto, ese proceso recibe el segmento TCP entrante y puede entonces aceptar o rechazar la conexión. Si la acepta, se devuelve un segmento de confirmación de recepción. La secuencia de segmentos TCP enviados en el caso normal se muestra en la figura 6-37(a). Observe que un segmento SYN consume 1 byte de espacio de secuencia, por lo que se puede reconocer sin ambigüedades.


La primitiva CONNECT envía un segmento TCP con el bit SYN encendido y el bit ACK apagado, y espera una respuesta.

### Vulnerabilidad
Sin embargo, una vulnerabilidad al implementar el acuerdo de tres vías es que el proceso de escucha debe recordar su número de secuencia tan pronto como responde con su propio segmento SYN. Esto significa que un emisor malicioso puede ocupar los recursos en un host si envía un flujo continuo de segmentos SYN y nunca les da seguimiento para completar la conexión. A este ataque se le conoce como **inundación SYN** y logró inutilizar varios servidores web en la década de 1990.

Una manera de defenderse contra este ataque es mediante el uso de la técnica **SYN cookies**. En vez de recordar el número de secuencia, un host selecciona un número de secuencia generado en forma criptográfica, lo coloca en el segmento de salida y se olvida de él. Si se completa el acuerdo de tres vías, este número de secuencia (más 1) se devolverá al host. Así, para regenerar el número de secuencia correcto hay que ejecutar la misma función criptográfica, siempre y cuando se conozcan las entradas para esa función; por ejemplo, la dirección IP y puerto del otro host, además de un secreto local.

## Liberación de una conexión TCP
Cada conexión simplex se libera de manera independiente de su igual. Para liberar una conexión, cualquiera de las partes puede enviar un segmento TCP con el bit FIN establecido, lo que significa que no tiene más datos por transmitir. Al confirmarse la recepción de FIN, se apaga ese sentido para que no se transmitan nuevos datos. Sin embargo, lo datos
pueden seguir fluyendo de manera indefinida por el otro sentido. Cuando se apagan ambos sentidos, se libera la conexión.

## Modelado de administración de conexiones TCP
Los pasos requeridos para establecer y liberar conexiones se pueden representar en una máquina de estados finitos con los 11 estados que se listan en la figura. En cada estado son legales ciertos eventos. Al ocurrir un evento legal, debe emprenderse alguna acción. Si ocurre algún otro evento, se reporta un error.


 