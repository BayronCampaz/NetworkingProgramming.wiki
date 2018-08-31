## Tipos de recursos
Diferentes clasificaciones.
* Físicos, no físicos.
* Compartidos, no compartidos.
Recursos físicos suelen ser no compartidos.
Recursos no físicos pueden ser de tanto compartidos como no compartidos.

## Gestión de procesos
El sistema operativo maneja una serie de operaciones que permiten definir y controlar la vida de un proceso, estas operaciones cambian el estado del proceso, entre los cuales tenemos:

* **Nuevo**: El proceso existe y el sistema lo conoce, pero aun no tiene los recursos para iniciar su ejecución.
* **Listo**: El proceso tiene todo lo necesario para ejecutarse, excepto el procesador, es decir debe esperar que el sistema le asigne un "turno de procesamiento".
* **En ejecución**: El proceso se ejecuta.}
* **En espera**: Durante su ejecución, el proceso tiene necesidad de algo mas de lo que le fue asignado. 
* **Terminado**: El proceso termino su ejecución, y esta en la tarea de devolver los recursos asignados.

## Gestión de memoria

* **ROM**: Es la memoria que contiene las instrucciones básicas que el computador puede realizar.

* **RAM** : Es la memoria de trabajo, en ella se guarda la información del software que se encuentra en ejecución

* **Memoria secundaria** : Son discos duros, disquetes, los cuales se caracterizan por tener una memoria que no es volátil dado que no se pierde al cortar la energía del computador.

## Multihilos
Implica multitareas o multiproceso que es la habilidad que tiene el sistema operativo para ejecutar varios programas simultaneamente.

## Multihilos en Java
Java hace uso de multiples hilos para:
*Activar el recolector de basura.
*Programar La GUI.

Para el uso de hilos Java cuenta con las clase Thread y la interfaz Runnable.






