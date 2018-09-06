## Grupos de hilos.
Java proporciona la clase ThreadGroup para manejar grupos de hilos simultáneamente, ademas de agruparlos por funciones.

## Propiedades de los hilos 
De forma predeterminada un hilo hereda la prioridad de su padre. Las prioridades se pueden definir con setPriority(), donde** MIN_PRIORITY** es 1, NORM_PRIORITY es 2 y MAX_PRIORITY es 5. Ahora bien, se hay varios hilos con la misma prioridad el programador de hilos seleccionara alguno de forma arbitraria. El método Join(), espera que todos los hilos terminen su ejecución antes de hacer una actividad siguiente.

## Sincronizacion
La idea es evitar el acceso simultaneo a un objeto compartido. En Java si se quiere sincronizar se debe usa el método synchronized Ejm: Public synchronized void setValorCuenta(int numCuenta, int valor){ . . } Cuando un hilo llama a un método sincronizado, se garantiza que otro hilo no pueda ejecutar cualquier método sincronizado, sobre ese mismo objeto.