
El proyecto cuenta con un circuito de alimentación regulada y acondicionamiento de señales para su correcto funcionamiento. 

## Alimentación Regulada
La parte de alimentación regulada es un regulador de 5V que se encarga de suplir los sensores Sonar e Infrarojo y el motor de pasos. 

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Montaje/Regulador_5V/Regulador.png)

## Acondicionamiento
La parte de acondicionamiento cuenta con:

* Un canal de bufer y divisor de voltaje para pasar la señal recibida por el sensor infrarojo analógico al microprocesador siempre con un voltaje menor a los 3V.
* Un canal de divisor de voltaje para regular a menos de 3V la señal enviada por el Sonar Digital al microprocesador.

Las señales de control enviadas desde el microprocesador hacia el drive del motor de paso y los sensores utilizados no necesitaron de acondicionamiento. Por ello se pasaron de manera directa desde el micro a los componentes.
