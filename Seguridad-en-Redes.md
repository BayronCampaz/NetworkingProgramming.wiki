## Seguridad
En su forma más simple, se ocupa de garantizar que los curiosos no puedan leer, o peor aún, modificar en secreto
mensajes dirigidos a otros destinatarios.

Los problemas de seguridad de las redes se pueden dividir en términos generales en cuatro áreas interrelacionadas:

* _**Confidencialidad: **_ también conocida como secrecía, consiste en mantener la información fuera del alcance de usuarios
no autorizados

* _**Autentificacion:**_ se encarga de determinar con quién se está hablando antes de revelar información delicada o hacer un trato de negocios.

* _**No Repudio:**_ se encarga de las firmas.

* _**Control de la calidad:**_ tiene que ver con la forma en que podemos estar seguros de que un mensaje recibido realmente fue el que se envió, y no algo que un adversario malicioso modificó en el camino o ideó por su propia cuenta.

En la realidad es fácil diferenciar por ejemplo un cheque original de una copia, pero de forma electronica hay que usar otro tipos de soluciones. Para esto cada capa debe contribuir en algo por ejemplo:

* **En la capa física ** podemos protegernos contra la intervención de las líneas de transmisión  si las encerramos en tubos sellados que contengan un gas inerte a alta presión.

* **En la capa de enlace de datos**, los paquetes de una línea punto a punto se pueden encriptar cuando se envíen desde una máquina y desencriptarse cuando lleguen a otra.

* **En la capa de red** se pueden instalar firewalls para mantener los paquetes buenos e impedir que entren
los paquetes malos. La seguridad de IP también funciona en esta capa.

* **En la capa de transporte** se pueden encriptar conexiones enteras de un extremo a otro; es decir, de
proceso a proceso

* **La capa de aplicación** maneja la autentificacion de usuarios y el no repudio

# Criptografia
La palabra criptografía viene del griego y significa “escritura secreta”.

## Sistema de cifrado
Es una transformación carácter por carácter o bit por bit, sin importar la estructura lingüística del
mensaje.

## Sistema de código
Transforma una palabra con otra palabra o símbolo. (ya no se utiliza)

## Introducción a la criptografia
Históricamente, cuatro grupos han utilizado y contribuido al arte de la criptografía: los militares, el cuerpo diplomático, los redactores de los periódicos y los amantes. De éstos, la milicia ha tenido el papel más importante y ha moldeado el campo a través de los siglos.

## Texto plano
Es el es texto antes de encriptar

## Texto cifrado
Resultado del proceso de encriptacion

## Proceso de encriptacion
![](https://image.ibb.co/ey6NNK/encriptacion.png)

## Criptoanalisis
Arte de quebrantar los sistemas de cifrado.

## Notaciones
A menudo resulta útil tener una notación para relacionar el texto plano, el texto cifrado y las claves. Utilizaremos C = EK(P) para indicar que la encriptación del texto plano P mediante el uso de la clave K produce el texto cifrado C. Del mismo modo, P = DK(C ) representa la desencriptación de C para obtener el texto plano una vez más. Por lo tanto, DK(EK(P)) = P

## Principio de Kerckhoff
Todos los algoritmos deben ser públicos; sólo las claves deben ser secretas.

## El factor del trabajo
para descifrar el sistema mediante una búsqueda exhaustiva del espacio de clave crece exponencialmente con la longitud de la clave.

### El secreto...
radica en tener un algoritmo poderoso (pero público) y una clave larga.

## Variaciones del criptoanalisis
Solo texto cifrado: Cuando el criptoanalista cuenta con cierta cantidad de texto cifrado pero no tiene texto

Texto plano conocido: Cuando el criptoanalista cuenta con texto cifrado y el texto plano correspondiente.

Texto plano seleccionado: cuando el criptoanalista
tiene la capacidad de encriptar piezas de texto plano de su propia elección, tenemos el problema del texto plano seleccionado.

## Sistemas de cifrado por sustitución.
cada letra o grupo de letras se reemplazan por otra letra o grupo de letras para disfrazarla. Uno de los sistemas de cifrado más viejos conocido es el sistema de cifrado de César, atribuido a Julio César. En este método, a se vuelve D, b se vuelve E, c se vuelve F, ... , y z se vuelve C.

## el sistema de cifrado por sustitución monoalfabética
Es el sistema general de sustitución de símbolo por símbolo, siendo la clave la cadena de 26 letras correspondiente al alfabeto completo.

## IPsec

IPsec (abreviatura de Internet Protocol security) es un conjunto de protocolos cuya función es asegurar las comunicaciones sobre el Protocolo de Internet (IP) autenticando y/o cifrando cada paquete IP en un flujo de datos. IPsec también incluye protocolos para el establecimiento de claves de cifrado.