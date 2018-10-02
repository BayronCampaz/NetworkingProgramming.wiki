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
se diseñó para proporcionar un recurso que permitiera que las versiones subsiguientes del protocolo incluyeran información que no estuviera presente en el diseño original, para que los experimentadores puedan probar ideas nuevas y evitar la asignación de bits de encabezado a la información que se necesite muy poco.