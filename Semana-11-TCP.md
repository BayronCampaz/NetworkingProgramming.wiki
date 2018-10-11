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
 