# Clase ServerSocket
Este actúa escuchando las solicitudes por un puerto y abriendo puertos adicionales asociados a procesos hijos, para atender a cada uno de los clientes que lo contactan

## Establecimiento de la conexion
Primero debe establecerse el **numero del puerto** por el cual el servidor va a escuchar las solicitudes, esto se hace al inicializar la clase, luego de esto se debe utilizar el **método accept()** para que el puerto seleccionado escuche las solicitudes que le hagan, de manera que cuando esta se efectué **cree un Socket** asociado a la misma. Luego hay que crear los **flujos** de entrada y salida que actuara como canal de comunicación, después el servidor debe **realizar el proceso** solicitado por el cliente, para finalmente **enviarle los resultados**.


