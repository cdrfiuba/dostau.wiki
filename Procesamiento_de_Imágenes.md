Procesamiento de Imágenes
=========================

Queremos que el robot pueda seguir lineas y resolver laberintos utilizando una webcam. Para ello tenemos que procesar el video y extraer la información necesaria.

Seguidor de lineas - Primera prueba.
------------------------------------

Normalmente los seguidores de lineas que usan cámaras para navegar tratan de detectar la linea dentro de la imagen y luego cambian su recorrido apuntando siempre a la linea. Nosotros, sin embargo, queremos que el robot sea capaz de simplificar el camino a recorrer, haciendo un uso más inteligente de la información de la cámara.

La biblioteca [LSD](http://www.ipol.im/pub/art/2012/gjmr-lsd/) busca todos los segmentos de rectas que hay dentro de una imagen y genera una lista con la información de cada segmento, principalmente, las coordenadas X Y de inicio y fin de cada uno de los segmentos. Como anda realmente bien, nos pareció una herramienta interesante para utilizar.

Actualmente, una vez capturada la imagen de la cámara, procesamos el cuadro con esta biblioteca y luego calculamos la mediana de todos los ángulos (con respecto a la vertical) de los segmentos encontrados. Usamos ese valor como estimación de la dirección general de la pista. Abajo se puede ver una captura de esta prueba, en donde la línea roja indica la dirección estimada:

![](prueba1.jpg)

Esta técnica de alguna forma simplifica el camino, ya que en tramos de zigzag, la seguidilla de curva y contra curva debería reducir la media de ángulo detectado.

El video original, como el que tiene superpuesta la linea de dirección están adjuntados en esta página.
