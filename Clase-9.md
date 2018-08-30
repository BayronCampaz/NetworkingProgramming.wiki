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

*Un tercer método de comunicación con una banda más ancha es la comunicación **_UWB (Banda Ultra-Ancha)_**. La UWB envía una serie de pulsos rápidos, los cuales varían sus posiciones para comunicar la información. Las transiciones rápidas conducen a una señal que se dispersa finamente sobre una banda de frecuencia muy amplia. UWB se define como señales que tienen un ancho de banda de por lo menos 500 MHz o de al menos 20% de la frecuencia central de su banda de frecuencia. Se utiliza en redes PAN inalámbricas que operan hasta a 1 Gbps, también se puede usar para tomar imágenes a través de objetos
sólidos (suelo, paredes y cuerpos) o como parte de los sistemas de ubicación precisos.
 
## Radio Transmisión
Las ondas de radio frecuencia (RF) son fáciles de generar, pueden recorrer distancias largas y penetrar edificios con facilidad, de modo que son muy utilizados en la comunicación, tanto en interiores como en exteriores. Las ondas de radio también son **_omnidireccionales_**, lo cual significa que viajan en todas direcciones desde la fuente, por lo que el transmisor y el receptor no tienen que estar alineados físicamente.
  
**Pérdida de trayectoria**: Es la atenuación que le ocurre a las ondas de radio cuando estas se alejan de la fuente.

A bajas frecuencias, las ondas de radio cruzan bien los obstáculos, pero produce perdida de trayectoria. A frecuencias altas las ondas de radio tienden a viajar en línea recta y rebotan en los obstáculos. 

Es interesante comparar la atenuación de las ondas de radio con la de las señales en los medios guiados. Con la fibra, el cable coaxial y el par trenzado, la señal se reduce en la misma fracción por distancia de unidad. Este comportamiento indica que las ondas de radio pueden recorrer grandes distancias y, en consecuencia, la interferencia entre usuarios es un problema. Por esta razón, es común que los gobiernos regulen estrictamente el uso de los radiotransmisores.

En las bandas **VLF** (Very Low Frecuency) , **LF** (Low Frecuency) y **MF** (Medium Frecuency) las ondas de radio siguen la curvatura de la Tierra. La difusión de radio AM utiliza la banda MF; las ondas de radio en estas bandas pasan por los edificios fácilmente, razón por la cual los radios portátiles funcionan en interiores. El principal problema al usar estas bandas para la comunicación de datos es su bajo ancho de banda.

## Transmisión por microondas
Por encima de los 100 MHz, las ondas viajan en línea recta y en consecuencia, se pueden enfocar en un haz estrecho. Al concentrar toda la energía en un pequeño haz por medio de una antena parabólica se obtiene una relación señal-ruido mucho más alta, pero las antenas transmisora y receptora deben estar alineadas entre sí con precisión. 

La comunicación por microondas se utiliza tanto para la comunicación telefónica de larga distancia, los teléfonos móviles, la distribución de la televisión y otros usos, que ha provocado una escasez de espectro. Esta tecnología tiene varias ventajas clave respecto a la fibra. La principal es que no se necesita derecho de paso para tender los cables. Con sólo comprar un pequeño terreno cada 50 km y construir en él una torre de microondas, se puede pasar por alto el sistema telefónico en su totalidad. 

## Las políticas del espectro electromagnético
Para evitar el caos total, existen acuerdos nacionales e internacionales en cuanto a quién puede usar ciertas frecuencias. Como todos quieren una tasa más alta de transferencia de datos, todos quieren más espectro. Los gobiernos nacionales 
asignan el espectro para la radio AM y FM, la televisión y los teléfonos móviles, así como para las compañías telefónicas, la policía, las comunicaciones marítimas, la navegación, el ejército, el gobierno y muchos otros usuarios competidores.

A la hora de decidir que empresas podían usar que frecuencias en el pasado se usaban tres métodos, **_ concurso de méritos_** , **_sorteo_** y **_subasta_**. Una metodología distinta es  a la asignación de frecuencias es la de no asignarlas en lo absoluto. En vez de ello hay que dejar que todos transmitan a voluntad, pero que regulen la potencia utilizada de modo que las estaciones tengan un rango tan corto que no interfieran entre sí. En consecuencia, la mayoría de los gobiernos han separado ciertas bandas de frecuencia, llamadas bandas ISM (Industriales, Científicas, Médicas) para un uso sin necesidad de licencia.

## Transmisión Infrarroja
Las ondas infrarrojas no guiadas se usan mucho para la comunicación de corto alcance. El control remoto
de los televisores, grabadoras de vídeo y estéreos utilizan comunicación infrarroja, pero esta tienen un gran problema y es que: no atraviesan objetos sólidos.
## Transmisión por ondas de luz
Una aplicación más moderna es conectar las redes LAN de dos edificios mediante láser montados en sus azoteas. La señalización óptica mediante láser es de naturaleza unidireccional, por lo que  cada extremo necesita su propio láser y su propio fotodetector.






