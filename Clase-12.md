## Conmutación de la capa de enlace de datos
Razones por las cuales una sola organización podría terminar trabajando con varias LAN.

* En primer lugar, muchas universidades y departamentos corporativos tienen sus propias redes LAN para conectar sus propias computadoras personales, servidores y dispositivos como impresoras.
* En segundo lugar, la organización puede estar distribuida geográficamente en varios edificios, separados
por distancias considerables. 
*En tercer lugar, tal vez sea necesario dividir lo que por lógica es una sola LAN en varias redes LAN
individuales (conectadas mediante puentes) para manejar la carga.

**_Un puente_** es el dispositivo de interconexión de redes de computadoras que opera en la capa 2 (nivel de enlace de datos) del modelo OSI. Se encarga de interconectar segmentos de red  haciendo la transferencia de datos de una red hacia otra con base en la dirección física de destino de cada paquete.

Dos redes LAN separadas tienen el doble de la capacidad de una sola LAN. Los puentes permiten unir redes LAN y mantener al mismo tiempo esta capacidad.

## Puentes de aprendizaje
Dos redes LAN  se unen mediante una estación especial (el puente) que se sitúa entre ambas redes LAN

Aunque resulta sorprendente, en realidad es posible crear puentes que sean transparentes. Se utilizan dos algoritmos: un algoritmo de **_aprendizaje hacia atrás_** para detener el tráfico que se envía a donde no es necesario, y un algoritmo de _**árbol**_ de expansión para romper los ciclos que se pueden formar cuando los switches se conectan entre sí de manera no intencional.

Para conectar redes LAN multiderivación con puentes, se agrega un puente como una nueva estación en cada LAN multiderivación

**¿ Como funcionan los puentes ?**
Cada puente opera en modo promiscuo; es decir, acepta cada una de las tramas que transmiten las estaciones conectadas a cada uno de sus puertos.

El puente debe decidir si va a reenviar o desechar cada trama y, en caso de que sea la primera opción, también
debe decidir por qué puerto enviar la trama. Esta decisión se basa en la dirección de destino.

Una forma simple de implementar este esquema es mediante una gran tabla **(hash)** dentro del puente. La tabla
puede listar cada posible destino y a qué puerto de salida pertenece. 

Cuando se conectan por primera vez los puentes, todas las tablas de hash están vacías. Ninguno de los puentes sabe dónde se encuentran los destinos, por lo que utilizan un algoritmo de inundación: todas las tramas que llegan con un destino desconocido se envían por todos los puertos a los que está conectado el puente, excepto por el que llegaron. Con el paso del tiempo, los puentes aprenden dónde están los destinos. Una vez conocido un destino, las tramas destinadas para él se colocan sólo en el puerto apropiado; no se inundan.

Los puertos pueden ver todas las tramas que se envían por cualquiera de sus puertos. Al analizar las direcciones de origen, pueden saber cuáles máquinas están disponibles en cuáles puertos. 

La topología puede cambiar conforme las máquinas y los puentes se enciendan y apaguen, o cuando se trasladan de un sitio a otro. Para manejar topologías dinámicas, siempre que se realiza una entrada en una tabla de hash se registra en la entrada la hora de llegada de una trama. Cada vez que llega una trama cuyo origen ya está en la tabla, su entrada se actualiza con la hora actual. Así, la hora asociada a cada entrada indica la última vez que se registró una trama proveniente de esa máquina.

El **procedimiento de enrutamiento** para una trama entrante depende del puerto por el que llegue (el
puerto de origen) y de la dirección a la cual está destinada (la dirección de destino). El procedimiento se
muestra a continuación.
1. Si el puerto para la dirección de destino es el mismo que el puerto de origen, se desecha la trama.
2. Si el puerto para la dirección y el puerto de origen son diferentes, se reenvía la trama por el puerto
de destino.
3. Si se desconoce el puerto de destino, se recurre a la inundación y envía la trama por todos los
puertos excepto el de origen

## Puentes con árbol de expansión 

Es un protocolo de red de nivel 2 del modelo OSI (capa de enlace de datos). Su función es la de gestionar la presencia de bucles en topologías de red debido a la existencia de enlaces redundantes (necesarios en muchos casos para garantizar la disponibilidad de las conexiones). El protocolo permite a los dispositivos de interconexión activar o desactivar automáticamente los enlaces de conexión, de forma que se garantice la eliminación de bucles. STP es transparente a las estaciones de usuario.

Para construir el árbol de expansión, los puentes ejecutan un algoritmo distribuido. Cada puente difunde en forma periódica un mensaje de configuración a través de todos sus puertos hacia sus vecinos y procesa los mensajes que recibe de otros puentes, como veremos a continuación. Estos mensajes no se reenvían, ya que su propósito es construir el árbol y usarlo para los reenvíos.

Los puentes primero tienen que escoger una conexión que sea la raíz del árbol de expansión. Para hacer esta elección, cada uno incluye un identificador basado en su dirección MAC en el mensaje de configuración, junto con el identificador del puente que creen que es la raíz. El fabricante instala las direcciones MAC, que tienen la garantía de ser únicas en todo el mundo, por lo cual son identificadores convenien-tes y únicos. Los puentes seleccionan la conexión con el menor identificador para que sea la raíz. Después de haber intercambiado suficientes mensajes para esparcir las noticias, todos los puentes se pondrán de acuerdo en cuál será la raíz.

El algoritmo para construir el árbol de expansión fue inventado por Radia Perlman. 

## Repetidores, hubs, puentes, switches, enrutadores y puertas de enlace (gateways)

Enrutador ------Capa de red.

Puente , Switch ----- Enlace de datos.

Repetidor, Hub ----- Capa Fisica
