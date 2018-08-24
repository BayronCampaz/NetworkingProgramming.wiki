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
Es la base sobre la cual se construye la red, por ende tiene como propósito transportar bits de una máquina a otra
Existen tres tipos de medios de transmisión: guiados (cable de cobre y fibra óptica), inalámbricos (radio terrestre) y satélite. 

## ## Medios magneticos
Una de las formas más comunes para transportar datos de una computadora a otra es almacenarlos en cinta
magnética o medios removibles (por ejemplo, DVD regrabables), transportar físicamente la cinta o los
discos a la máquina de destino y leerlos de nuevo.

Una cinta Ultrium estándar puede guardar 800 gigabytes.
El costo aproximado de enviar 800 Tb es de $5 000. Esto representa enviar un gigabyte por un poco más de medio centavo

## ## Par trenzados
Un par trenzado consta de dos cables de cobre aislados, por lo general de 1 mm de grosor. Los cables están trenzados en forma helicoidal, justo igual que una molécula de ADN. Los pares trenzados se pueden usar para transmitir la información analógica o digital. El ancho de banda depende del grosor del cable y de la distancia que recorre, pero en muchos casos se pueden lograr varios megabits/seg durante pocos kilómetros.  Los enlaces que se pueden utilizar en ambas direcciones al mismo tiempo, como un camino con dos carriles, se llaman enlaces **full-dúplex**. En contraste, los enlaces que se pueden utilizar en cualquier dirección, pero sólo una a la vez, como una vía de ferrocarril de un solo sentido, se llaman enlaces **half-dúplex**. Hay una tercera categoría que consiste en enlaces que permiten tráfico sólo en una dirección, como una calle de un solo sentido. A éstos se les conoce como enlaces **simplex**. A los tipos de cables hasta la categoría 6 se les conoce como **UTP (Par Trenzado sin Blindaje, del inglés Unshielded Twisted Pair)**

## ## Cable Coaxial
Este cable tiene mejor blindaje y mayor ancho de banda que los pares trenzados sin blindaje, por lo que puede abarcar mayores distancias a velocidades más altas. Un cable coaxial consiste en alambre de cobre rígido como núcleo, rodeado por un material aislante.




## ## La ADSL
(Línea Asimétrica de Suscriptor Digital) que provee acceso a Internet a través de líneas telefónicas
comunes, utiliza un ancho de banda de aproximadamente 1 MHz.



