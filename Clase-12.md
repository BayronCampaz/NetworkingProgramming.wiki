## Conmutación de la capa de enlace de datos
Razones por las cuales una sola organización podría terminar trabajando con varias LAN.

* En primer lugar, muchas universidades y departamentos corporativos tienen sus propias redes LAN para conectar sus propias computadoras personales, servidores y dispositivos como impresoras.
* En segundo lugar, la organización puede estar distribuida geográficamente en varios edificios, separados
por distancias considerables. 
*En tercer lugar, tal vez sea necesario dividir lo que por lógica es una sola LAN en varias redes LAN
individuales (conectadas mediante puentes) para manejar la carga.

Dos redes LAN separadas tienen el doble de la capacidad de una sola LAN. Los puentes permiten unir redes LAN y mantener al mismo tiempo esta capacidad.

Aunque resulta sorprendente, en realidad es posible crear puentes que sean transparentes. Se utilizan dos algoritmos: un algoritmo de **_aprendizaje hacia atrás_** para detener el tráfico que se envía a donde no es necesario, y un algoritmo de _**árbol**_ de expansión para romper los ciclos que se pueden formar cuando los switches se conectan entre sí de manera no intencional.
