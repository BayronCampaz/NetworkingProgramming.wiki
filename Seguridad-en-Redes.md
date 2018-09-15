## Seguridad
En su forma más simple, se ocupa de garantizar que los curiosos no puedan leer, o peor aún, modificar en secreto
mensajes dirigidos a otros destinatarios.

Los problemas de seguridad de las redes se pueden dividir en términos generales en cuatro áreas interrelacionadas:

* _**Confidencialidad: **_también conocida como secrecía, consiste en mantener la información fuera del alcance de usuarios
no autorizados

* _** Autentificacion:**_ se encarga de determinar con quién se está hablando antes de revelar información delicada o hacer un trato de negocios.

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