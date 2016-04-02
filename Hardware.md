Hardware
========

Para poder conectar la Raspberry Pi al 3pi primero necesitamos recaudar algunos datos del 3pi. Dado que no están disponibles los esquemáticos completos del mismo tuvimos que indagar por Google para encontrar lo que necesitábamos. En particular sirvió mucho que exista un módulo de extensión para agregar un mbed, del cual encontramos un esquemático viejo.

Información sobre 3PI
---------------------

### Fuente de alimentación

Para diseñar nuestra extensión necesitamos saber si la podemos alimentar desde el 3pi, o si su fuente no tiene la capacidad necesaria y debemos alimentar los agregados y el 3pi desde una nueva fuente.

El 3pi se alimenta de 4 pilas AAA, las cuales producen 6V cuando están a plena carga. Para mantener la tensión aplicada sobre los motores constante (y por consecuencia la velocidad), el auto cuenta con un circuito de regulación que primero eleva la alimentación de las pilas a 9.5V para luego poder regularla a 5V. Como dicho elevador es capaz de mantener la tensión de salida aún cuando la entrada disminuye as aseguran los 5V hasta que las pilas estén muy agotadas.

Pololu vende el elevador de tensión que usa el 3pi como un circuito independiente, de [ese producto](http://www.pololu.com/catalog/category/132) sacamos las especificaciones de la misma.

En este circuito el 3pi usa un elevador a 9.5V que puede entregar 2A de salida máxima. La entrada sabemos que debe ser inferior a la salida, que es un requerimiento de este tipo de circuitos. Como la corriente máxima de salida no es suficiente para alimentar el 3pi y los agregados, vamos a tener que poner una batería extra y de ésta alimentar la Raspberry Pi y el robot.

Para tal fin se usará una batería de dos celdas de litio-polimero de 7.4V, sacrificando capacidad por tamaño y peso.
Dicho pack más un circuito de regulación alimentará al 3pi y a la Raspberry Pi simultáneamente. Para alimentar el 3pi sin utilizar las pilas originales se utiliza el puerto *CHARGER*, que conecta la alimentación en paralelo con las baterías.

Otro detalle a tener en cuenta es que necesitamos prender el robot desde la placa de expansión, para ello se utiliza el *alternate power button connection* que provee el kit, de la misma forma que es usado en la extensión para mbed.

### Comunicación con el 3pi

El robot expone solamente el puerto USART para comunicarse con una expansión. El micro en el 3pi es en ATmega328P, del cuál PD0 y PD1 son dos lineas del micro abiertas para uso general y están conectadas a su interfaz serie. Estos son los únicos pines que necesitamos conectar para poder comunicar el 3pi con la expansión.

### Conector de expansión

[[https://raw.github.com/wiki/cdrfiuba/dostau/conector_expansion.jpg]]

Información sobre la RaspberryPi
--------------------------------

### Conector de expansión

Como era de esperar hay mucha documentación disponible sobre la rPi y como expandirla. El principal mecanismo de expansión es mediante un conector de I/O de propósito general, donde también se tiene acceso a periféricos como el puerto serie (que es lo que nos interesa en este caso).

El pinout, como las características eléctricas de dicho conector se encuentra en [elinux.org](http://elinux.org/RPi_Low-level_peripherals). Por suerte las lineas se manejan a 3.3V y no a 1.8V como en la Beagle, lo que facilita el uso. Sin embargo hay que tener en cuenta que la rPi no cuenta con ninguna protección detrás de este conector.

La gente de [Guzunty](https://github.com/Guzunty/Pi/wiki) provee el símbolo para Kicad de dicho conector con licencia CC BY\_SA 3.0.

### Alimentación

La rPi modelo B se alimenta con 5V y puede consumir, según especificaciones, hasta 1.2A. A esto hay que sumarle el consumo de los periféricos que le conectemos por USB, como una cámara. Estimamos que con una fuente de 5V 2A sería suficiente.

La alimentación se puede proveer mediante el header de expansión, aunque esta entrada está después de las protecciones propias de la rPi.

Placa de expansión
------------------

La placa de expansión debe:

* Conectar la Raspberry Pi al 3pi mediante los puertos USART (TX, RX, GND)
* Proveer alimentación tanto para el 3pi como para la rPi.
* Sujetar adecuadamente la batería, la rPi y una Webcam.
* Tener un switch de encendido general para el sistema.

Así mismo podría agregar:

* Acelerómetro, giróscopo.
* Sensores de proximidad.
* Leds indicadores para hacer un display POV mientras gira.
* Botones de usuario.

Consideraciones a tener en cuenta para prender el 3pi:
Se puede mantener en corto? Se puede hacer con un transistor? Se puede hacer con el raspberry pi?

Opciones de bateria
-------------------

Comprar x2:
http://www.hobbyking.com/hobbyking/store/uh\_viewItem.asp?idProduct=20419

Regulador de 5V
---------------

Se utilizará el regulador PTN78020 para regular la tensión de bateria a 5V. Este regulador soporta 6A, mas que necesarios para alimentar la rPi y el 3pi.

La tensión de salida se ajusta colocando un resistor entre los pines 4 y 7, el valor es obtenido de la hoja de datos y será de 21K

Hub
---

Al tener la rPi un limite de 140mA por salida USB, se hace necesario agregar un hub externo para conectar la cámara y el dongle wifi.

El hub elegido es el Plugable USB2-HUB-AG7 7-Port USB 2.0 Hub With 3A Power Adapter. El mismo tiene la ventaja de poder alimentar a la rPi y de poder ser alimentado por el regulador de 5V.

http://plugable.com/products/usb2-hub-ag7

Conversor de tensión
--------------------

La rPi trabaja con lógica de 0V a 3.3V (y los pines de I/O no están protegidos), mientras que el 3pi trabaja de 0 a 5V. Por esto se debe agregar un adaptador de tensión entre ambos.
El modelo elegido es el TXB0801. Al conectarlo hay que tener en cuenta que `1.1V≤VCCA≤3.6V`,`VCCA≤VCCB` y `1.65V≤VCCB≤5.5V`

Links
-----

Manual del 3PI http://www.pololu.com/docs/0J21
Manual del m3pi http://www.pololu.com/docs/0J48

Sensores de distancia
---------------------

Para poder ver si nos vamos a chocar con algo, incluimos 4 sensores de ultrasonido. HC-SR04. En este wiki está adjuntado la hoja de datos.

## Adjuntos

* [[https://raw.github.com/wiki/cdrfiuba/dostau/HCSR04.pdf]]
* [[https://raw.github.com/wiki/cdrfiuba/dostau/m3pi-schematic.pdf]]
* [[https://raw.github.com/wiki/cdrfiuba/dostau/ptn78020w.pdf]]
* [[https://raw.github.com/wiki/cdrfiuba/dostau/txb0108.pdf]]

## Primera prueba

* [[https://raw.github.com/wiki/cdrfiuba/dostau/prueba1.jpg]]
* [[https://raw.github.com/wiki/cdrfiuba/dostau/video_procesado.avi]]
