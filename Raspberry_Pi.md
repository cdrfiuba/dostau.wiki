Raspberry Pi
============

El núcleo del proyecto es el software que va a correr en la Raspberry Pi. Los objetivos iniciales son:

-   Poder controlar el 3pi mediante USART desde la rPi, ver \[\[Hardware\]\].
-   Conectar una webcam a la rPi, ver [camaras que funcionan](http://elinux.org/RPi_VerifiedPeripherals#USB_Webcams).
-   Instalar ROS en la rPi, ver [como instalar ROS](http://www.ros.org/wiki/groovy/Installation/Raspbian/Source)

También nos gustaría tener WiFi en la placa, aunque para conectar la cámara necesitaríamos un hub USB en el auto y aumentar bastante el consumo. Si no es extremadamente necesario (en principio se podría usar un cable Ethernet largo) se podría no poner hasta que migremos de una webcam al módulo de cámara propio para rPi.

Primeros pasos
--------------

1.  Una vez construida la placa de expansión, podemos probar la interfaz del robot usando pyserial.
2.  Una vez instalado ROS, hacemos un nodo que maneje la comunicación serie y escuche los topics necesarios. Repetimos las pruebas anteriores.

