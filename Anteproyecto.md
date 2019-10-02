#   SOLINDAR
![image](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Anteproyecto/Solindar.png)

El proyecto consiste en la elaboración de un SONAR/LIDAR de dos dimensiones el cual debe cumplir con los siguientes requerimientos:

* Sensor de ultrasonido SRF04
* Sensor infrarrojo SHARP GP2Y0A21YK
* Motor de pasos AIRPAX
* Microcontrolador DEMOQE128
* Comunicación via bluetooth
* Interfaz que muestre un mapeo de los objetos medidos

La finalidad y funcionamiento de dicho dispositivo consiste en lograr que sea capaz de medir con la mejor presición posible las distancias de los objetos que tendrá cerca. El motor de pasos estará configurado por el microcontroaldor para que gire una cierta cantidad de grados e invierta su sentido de giro al llegar a su máxima rotación, siguiendo asi su funcionamiento de forma continua. Al mismo tiempo, sobre el motor estarán acoplados los dos sensores que se encargarán de tomar las medidas cada vez que el motor gire, la data será adquirida por el microcontrolador el cual se encargará de realizar el empaquetado y filtrado de la data, para que posteriormente sea enviada mediante bluetooth a una interfaz gráfica donde se mostrarán un mapeo de los puntos medidos por los sensores. El dispositivo debe ser capaz de funcionar tanto con los dos sensores a la vez como individualmente.

![image](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Anteproyecto/Diagrama%20general.png)


***

### Sensor de ultrasonido
El sensor a utilizar será el SRF04, el cual posee un rango de operación efectiva de aproximadamente 30 grados. 

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Anteproyecto/Rango%20sonar.JPG)

Para activarlo habrá que enviarle un pulso de disparo, el cual activará una rafaga sónica de 8 impulsos ultrasónicos. Al regresar la onda de eco la data será enviada al microcontrolador el cual se encargará de medir el tamaño del pulso de eco y escalar su valor a una medida en centímetros.

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Anteproyecto/Diagrama%20de%20tiempos%20SRF04.GIF)

***
### Sensor infrarrojo
El sensor a usar es el SHARP GP2Y0A21YK, este es un sensor analógico cuya salida es el valor en voltaje el cual habrá que escalar a su valor en distancia mediante la caracterización de la siguiente curva:


![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Anteproyecto/Curva%20de%20caracterizacion.PNG)

***

### Microcontrolador
En principio se estableció el siguiente diagrama como procedimiento a seguir para la codificación del microcontrolador:

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Anteproyecto/Proceso%20de%20la%20data.png)

Para el procesamiento de la data se debe tomar en cuenta que el sensor infrarrojo es analógico, por lo tanto la data sera adquirida mediante el ADC del microcontrolador y posteriormente aplicarle el filtrado de la data y guardado en memoria. Por otro lado el sonar envía un pulso de eco el cual deberá ser medido con unas de las funciones del micro. Luego, se realiza la conversión a distancia mediante la ecuación (tiempo de pulso)/58. El cual dará la medida en centimetros y de esta forma se reduce el tamaño de la data a enviar lo que facilita el entramado de la misma. Los sensores irán tomando muestras cada vez que el motor de un paso. 

Antes de relizar algun movimiento del motor, el microcontrolador deberá comprobar si éste a alcanzado su posición máxima para poder decidir si invertir el sentido de giro del motor. Cada vez que éste se mueva, se estará llevando un registro de su posición, ya que esta información es necesaria para llevar el registro de movimiento en la interfaz.

Para el entramado de la data se decidió utilizar 4 bytes de la siguiente manera:

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Anteproyecto/Entramado.png)

Se tomaron 6 bits para el posicionamiento del motor tomando como el caso donde se utilice la configuración de medio paso. Por otra parte, la data del sonar se estableció calculando la medida máxima confiable del dispositivo, siendo de 370cm aproximadamente. Finalmente, para el sensor infrarrojo se estableció como resolución del ADC a 12bits. 


***

### Motor
El motor a utilizar en el proyecto es un motor de paso o stepper de Thomson Airpax Mechatronics.
Este stepper puede rotar tanto en sentido horario como antihorario según sea necesario y es controlado mediante una serie de señales enviadas en una secuencia específica que indica el sentido del paso a tomar. A continuación se puede apreciar una tabla de la secuencia necesaria para hacer el motor rotar en incrementos de "Medios Pasos".

![Tabla de Control para Incrementos a Medio Paso](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Anteproyecto/Tabla%20de%20Control%20Motor%20Medio%20Paso.png)

Cada Paso del motor lo desplaza apróximadamente 7 grados por lo que un medio paso lo desplaza unos 3.5 grados. Sin embargo, los medios pasos no son tan estables como los pasos completos. Un paso completo toma aproximadamente 80 milisegundos en estabilizar el ángulo como se puede apreciar en la gráfica del dattasheet.

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Anteproyecto/Angulo%20por%20Paso.png)

Los medios pasos se dan en intercambio de medio paso fuerte seguido de medio paso débil debido a la manera en que el motor energiza sus embobinados.
***

### Interfaz

La data transferida a la computadora mediante Bluetooth/Serial pasa a ser procesada por una aplicación que será programada en Matlab. Esta aplicación se encargará de desentramar la data, calcular las posiciones de los objetos detectados y realizar un mapeo para poder visualizarlo. El diagrama general de la aplicación se puede apreciar en la siguiente figura.

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Anteproyecto/Diagrama%20General%20Aplicaci%C3%B3n.png)

En la siguiente figura se puede apreciar un diagrama simplificado de la relación de posición entre nuestro montaje observador (en amarillo) y un potencial objeto a detectar (circulo negro). 

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Anteproyecto/Diagrama%20Observador.png)

Los datos recibidos por serial son la Posición medida y la cuenta de pasos realizados por el motor de paso o stepper.
Por lo tanto, antes de graficar la posición del objeto es necesario calcular el valor del ángulo de posición y, posteriormente, utilizarlo para calcular los valores de posición x e y de nuestro objeto detectado. Las fórmulas tentativas para dichos calculos se diseñaron para desplazamientos de 3.5 grados por cada valor contado (utilizando una secuencia de 8 medios pasos) y se pueden apreciar en la siguiente figura.

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Anteproyecto/C%C3%A1lculo%20de%20Posici%C3%B3n.png)