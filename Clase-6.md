## Modelo de referencia OSI (Open System Interconnection)
Es un modelo de referencia para protocolos de red en la arquitectura de capas.
Este modelo consta precisamente de 7 capas las cuales son:
* Aplicacion
* Presentación
* Sesión
* Transporte
* Red
* Enlaces de datos
* Fisica

## Modelo de referencia TCP/IP 
Es un protocolo que provee conectividad de extremo a extremo especificando cómo los datos deberían ser formateados, direccionados, transmitidos, enrutados y recibidos por el destinatario. Este modelo consta de 4 capas:
* Aplicación
* Transporte
* Interred
* Enlace

## Comparación de los modelos de referencia OSI y TCP/IP
![](https://erikrz.files.wordpress.com/2010/09/tcp_ip_osi.jpg)
Hay tres conceptos básicos para el modelo OSI
**Servicios**: Indica lo que hace la capa. Define su semántica

**Interfaz**: Indica a los procesos superiores como pueden acceder a ella.

**Protocolos**: Indica las reglas que usa para comunicarse.

En el modelo TCP/IP al principio no se tenia una distinción clara entre los servicios, la interfaz y los protocolos, y apesar de que se ha tratado de hacerlo parecido al OSI, este ultimo tiene los protocolos ocultos de una mejor forma y ademas se puede reemplazar con mas facilidad.

Otra diferencia entre modelos radica en que el modelo OSI soporta comunicación con o sin conexion en la capa de red y el modelo TCP/IP soporta ambos solamente en la capa de transporte

## Critica al modelo y protocolo OSI
* Mala sincronización
* Mala tecnologia
* Malas implementaciones
* Mala politica

## Critica al modelo y protocolo TCP/IP
* Es muy general y no permite describir otra pila de protocolos que no sean TCP/IP

* La capa de enlaces en realidad no es una capa sino que es mas bien una interfaz.

*El modelo TCP/IP no distingue entre la capa física y la de enlace de datos.

![](http://utilidadespc.net/wp-content/uploads/2008/06/tabladeequivalencias.gif)
![](https://interpolados.files.wordpress.com/2017/03/114.png)