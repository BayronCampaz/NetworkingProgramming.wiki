# Clase ServerSocket
Este actúa escuchando las solicitudes por un puerto y abriendo puertos adicionales asociados a procesos hijos, para atender a cada uno de los clientes que lo contactan

## Establecimiento de la conexión por parte del servidor
Primero debe establecerse el **numero del puerto** por el cual el servidor va a escuchar las solicitudes, esto se hace al inicializar la clase, luego de esto se debe utilizar el **método accept()** para que el puerto seleccionado escuche las solicitudes que le hagan, de manera que cuando esta se efectué **cree un Socket** asociado a la misma. Luego hay que crear los **flujos** de entrada y salida que actuara como canal de comunicación, después el servidor debe **realizar el proceso** solicitado por el cliente, para finalmente **enviarle los resultados**.

## Establecimiento de la conexión por parte del cliente
1. Crear un socket asociado al servidor y al puerto en donde se encuentra el servicio requerido.
2. Crear los flujos de entrada y salida que actuaran como canal de comunicaciones del lado del cliente.
3. Enviar el servidor los datos que necesite para su solicitud.
4. Recibir la respuesta del servidor.

# La capa fisica
Es la base sobre la cual se construye la red

