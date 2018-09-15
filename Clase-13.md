# Sistema cliente/Servidor Multihilo
Existe una mejora habitual en los servidores, que consiste en generar un nuevo hilo para manejar cada una de las solicitudes entrantes. Esto tiene tres grandes ventajas:

* El código fuente es menos desordenado, debido a que el procesamiento del servidor se escribe en una clase diferente.

* Manejando cada solicitud con un nuevo hilo, los clientes no tienen que esperar hasta que el servidor termine las solicitudes anteriores.

* Finalmente, hace que el servidor sea escalable: Puede aceptar nuevas solicitudes, independientemente de la velocidad a la que las atienda.
