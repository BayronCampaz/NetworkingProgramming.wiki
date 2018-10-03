## Capa de red
En la capa de red, la Internet puede verse como un conjunto de redes, o Sistemas Autónomos (AS) interconectados. No hay una estructura real, pero existen varias redes troncales **(backbones)** principales.

## IP
El pegamento que mantiene unida a Internet es el protocolo de capa de red, IP (Protocolo de Internet,
del inglés Internet Protocol)

## Protocolo IP version 4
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

### Prefijo
A diferencia de las direcciones Ethernet, las direcciones IP son jerárquicas. A una red le corresponde un bloque de espacio de direcciones IP, este bloque se llama prefijo.

Las direcciones IP se escriben en notación decimal con puntos. En este formato, cada uno de los 4 bytes se escribe en decimal, de 0 a 255. Por ejemplo, la dirección hexadecimal 80D00297 de 32 bits se escribe como 128.208.2.151.En nuestro ejemplo, si el prefijo contiene 28 direccciones y, por lo tanto, deja 24 bits para la porción de red, se escribe como 128.208.0.0/24. ”. La
longitud del prefijo corresponde a una máscara binaria de 1s en la porción de red. Cuando se escribe de esta forma, se denomina máscara de subred

