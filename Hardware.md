# Microcontolador

Para este proyecto se utilizó el microcontrolador DEMOQE128 
![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Imagenes%20Solindar/Hardware/DEMOQE128.PNG)

***


# Sensor infrarrojo
El sensor utilizado es el GP2Y0A21K, posee tres terminales, se alimenta con 5V y es de salida analógica.

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Imagenes%20Solindar/Hardware/Lidar.jpg)


***
# Sonar
El sensor ultrasonido utilizado es el SRF05, se alimenta con 5V y posee 5 terminales las cuales se usan 4:
* Vcc
* GND
* Trigger
* Echo

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Imagenes%20Solindar/Hardware/Ultrasonido.png)

Cada vez que se le envie un trigger al sensor este devolverá un echo el cual deberá ser capturado por el micro para medir el tiempo de este.

***
# Motor 
Se utilizó un motor de pasos y un driver con alimentación de 5V.
![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Imagenes%20Solindar/Hardware/Motor%20de%20pasos.PNG)
***

# Circuito de regulación y adquisición


## Alimentación Regulada
La parte de alimentación regulada es un regulador de 5V que se encarga de suplir los sensores Sonar e Infrarojo y el motor de pasos. 

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Imagenes%20Solindar/Hardware/Regulador.png)

## Acondicionamiento
La parte de acondicionamiento cuenta con:

* Un canal de bufer y divisor de voltaje para pasar la señal recibida por el sensor infrarojo analógico al microprocesador siempre con un voltaje menor a los 3V.
* Un canal de divisor de voltaje para regular a menos de 3V la señal enviada por el Sonar Digital al microprocesador.
![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Imagenes%20Solindar/Hardware/Regulador.png)

Las señales de control enviadas desde el microprocesador hacia el drive del motor de paso y los sensores utilizados no necesitaron de acondicionamiento. Por ello se pasaron de manera directa desde el micro a los componentes.
