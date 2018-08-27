## Lineas eléctricas
El uso de las líneas eléctricas para la comunicación de datos es una idea antigua, basada en la sobreposicion de señales de datos en la señal eléctrica de baja frecuencia , ya que ambas señales usan el cableado al mismo tiempo, esto acarrea una serie de inconvenientes relacionados con la atenuación de frecuencias, la irradiación y la recolección de señales externas.
Sin embargo, es práctico enviar por lo menos 100 Mbps a través del cableado eléctrico en el hogar, eso si teniendo un esquema que le haga frente a los errores e inconvenientes anteriormente planteados.

## Fibra Optica
La fibra óptica es un medio de transmisión que consiste en un hilo muy fino de material transparente, (generalmente vidrio) por el que se envían pulsos de luz que representan los datos a transmitir. El haz de luz queda completamente confinado y se propaga por el interior de la fibra con un ángulo de reflexión por encima del ángulo límite de reflexión total, en función de la ley de Snell. La fuente de luz puede ser un láser o también diodo led.

Las fibras se pueden conectar de tres maneras distintas.

* Pueden terminar en conectores e insertarse en clavijas de fibra. Los conectores pierden entre un 10 y 20% de la luz.

* Se pueden empalmar en forma mecánica. Los empalmes mecánicos simplemente acomodan los dos extremos cortados con cuidado, se produce una perdida de luz del 10%.

* Se pueden fusionar (fundir) dos piezas de fibra para formar una conexión sólida. Un empalme por fusión es casi tan bueno como una sola fibra, aun así se produce una pequeña atenuación.

Por lo general se utilizan dos tipos de luz para producir la señal: Los LED´s y Láseres semiconductores, las diferencias entre uno y otro se detallan en la siguiente tabla:
![](http://odont.info/facultad-de-ciencia-y-tecnologia-carrera-ingenieria-de-telecom/15603_html_3ed79eac.png)

El extremo receptor de una fibra óptica consiste en un fotodiodo, el cual emite un pulso eléctrico cuando lo golpea la luz. El tiempo de respuesta de los fotodiodos, que convierten la señal óptica en eléctrica, limita la tasa de datos a cerca de 100 Gbps.

# Transmisión inalambrica
## Espectro electromagnetico
Cuando los electrones se mueven, crean ondas electromagnéticas que se pueden propagar por el espacio (incluso en el vacío) ademas, al conectar una antena del tamaño apropiado a un circuito eléctrico, las ondas electromagnéticas se
pueden difundir de manera eficiente y un receptor las puede captar a cierta distancia. Toda la comunicación
inalámbrica se basa en este principio. 
## Frecuencia (f)
Es el número de oscilaciones por segundo de una onda. Se mide en Hz.
## Longitud de onda (λ)
Es la distancia entre dos máximos (o mínimos) consecutivos. Se designa mediante la letra griega λ (lambda)

### La relación fundamental entre f, λ y c (en el vacío) es λf = c

## Bandas de frecuencia
La mayoría de las transmisiones utilizan una banda de frecuencia relativamente estrecha. Concentran sus señales en esta banda estrecha para usar el espectro con eficiencia y obtienen tasas de datos razonables al transmitir con suficiente potencia. Pero en algunos casos se utiliza una banda ancha, con tres variaciones.

* La primera se basa en el **_espectro disperso con salto de frecuencia_** en la cual el transmisor salta de frecuencia en frecuencia cientos de veces por segundo. Es popular en la comunicación militar, ya que hace a las transmisiones difíciles de detectar y casi imposibles de bloquear. Y un ejemplo de esta en el ámbito comercial es Bluetooth.

* Por otro lado tenemos el **_espectro disperso de secuencia directa_**, la cual utiliza una secuencia de códigos para dispersar los datos sobre una banda de frecuencia ancha. Su uso comercial es muy popular como una forma espectralmente eficiente de permitir que múltiples señales compartan la misma banda de frecuencia. Estas señales pueden recibir distintos códigos, un método conocido como CDMA (Acceso Múltiple por División de Código) forma la base de las redes de **telefonía móvil 3G** y también se utiliza en sistemas **GPS** . Incluso con códigos distintos, el espectro disperso de secuencia directa (al igual que el espectro disperso de salto de frecuencia) puede tolerar la interferencia de banda estrecha y el desvanecimiento multitrayectoria, ya que sólo se pierde una fracción de la señal deseada. Se utiliza para desempeñar esta función en las redes LAN inalámbricas 802.11b anteriores.




