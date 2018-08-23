## Cliente/Servidor
Es una arquitectura en donde las tareas y el procesamiento se reparten entre los proveedores de servicios o recursos, llamados servidores,y los demandantes, llamados clientes. Cabe resaltar que el cliente y el servidor se conectan a través de una red.

## Proceso Cliente
Es el encargado de enviarle un mensaje al servidor solicitándole que realice una tarea. Ademas tiene la función de iniciar la ejecución de todo el proceso de prestación del servicio.

## Proceso Servidor
Es considerado el elemento pasivo de la comunicación, debido a que solo se ejecuta como respuesta a una solicitud de un cliente.

## Ejemplos de sistemas cliente/servidor
Servidores de impresion
Servidores de archivos
Servidores de bases de datos
Servidores web

## Tipos de arquitecturas Cliente/Servidor

### Arquitectura de dos niveles
Los tres elementos básicos de una aplicación: Presentación (Cliente), Procesamiento (Cliente - Servidor) y Datos (Servidor) generalmente se dividen entre dos entidades software:
* Código cliente de la Aplicación
* Servidor de Base de Datos 
Se usa normalmente para ambientes pequeños

### Arquitectura de tres niveles
Se introduce un agente entre el cliente y el servidor y se divide en tres capas:
* Capa de presentacion
* Capa de Funcionalidad
* Capa de Lógica de Datos
El agente limita el numero de solicitudes simultaneas a un servidor, recolecta resultados y retorna respuesta al cliente.

### Arquitectura de N-niveles
Los servicios requeridos por el cliente se encuentran dispersos en varios servidores, generalmente el cliente hace una sola solicitud a un servidor y este hace lo propio con otro servidor.

## Ventajas de cliente/servidor
* Sistema abierto: posibilidad de distribuir el procesamiento.
* Heterogeneidad: acorde con las necesidades de los usuarios.
* Interoperabilidad: sus componentes trabajan juntos
* Escalabilidad: crecimiento o disminucion.
* Adaptabilidad: puede incorporarse nueva tecnologia al sistema

## Desventajas de cliente/servidor
* Puede generar sistemas costosos de operar

## Mecanismos involucrados en 