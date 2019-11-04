# Firmware
## Descripción general
Para la codificación del microcontrolador se decidió realizarlo por etapas. Primeramente, se adquiere y filtra la data proveniente del sensor infrarrojo mediante el ADC del micro. Una vez guardada la data se cambia el estado mediante un flag indicando que ahora está listo para tomar la muestra del sonar cuando el flag y el flanco de bajada proveniente del PWM coincidan. Una vez tomada las muestras de ambos sensores se esperará al time interrupt para que cambie al siguiente estado donde finalmente se empaqueta y envia la data y luego se le indica al motor que debe moverse.

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Imagenes%20Solindar/Funcionamiento%20general.PNG)

***

## LIDAR

Para la adquisición de la data del sensor infrarrojo se utilizó el ADC del microcontrolador configurado a 12 bits. Para el filtrado de la data se decidió promediar la data cada tres muestras.

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Imagenes%20Solindar/Configuracion%20del%20ADC%20para%20el%20LIDAR.PNG)

```C
          if (flag == 0){ 
		  
		 for(i=0; i<3; i++){
		  	  AD1_GetValue(&lidar);
		  	  aux_lidar+= lidar;
		 }
		lidar = aux_lidar/3;
		aux_lidar = 0;
		flag = 1;
		 
		 
	     }

```


***
## SONAR

Para el funcionamiento del sensor de ultrasonido, se utilizó un generador de pulsos PWM configurado de la siguiente manera:

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Imagenes%20Solindar/Configuracion%20del%20PWM%20para%20el%20SONAR.PNG)

Para poder medir el tiempo del puslo recibido por el sensor se utilizó la función capture. Cada 35ms se estará enviando un trigger de ancho 100us, si para el momento en que el programa entra en la interrupción se encuentra en un flanco de subida, se reseteará el contador del pulso, de manera que en el flanco de bajada comience a medir correctamente.

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Imagenes%20Solindar/Funcionamiento%20Capture.PNG)


***
## Entramado de la data

Se conservó el mismo entramado propuesto en el anteproyecto, además se decidio dejar el escalamiento de la data de los sensores para la interfaz ya que el entremado lo permite y de esta forma se ahorra tiempo en procesamiento del microcontrolador.

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Anteproyecto/Entramado.png)


***
## Movimiento del motor

El motor se configuró para moverse a medio paso, para ello se definió un arreglo donde cada posición representa una secuencia del motor, con la ayuda de la función **Motorstep_PutVal** se puede enviar la secuencia del motor solo con recorrer el arreglo en la dirección correspondiente, cuando la posición del arreglo era la máxima, este invierte su recorrido o comienza desde el inicio, esto depende de la dirección en la que se esté moviendo el motor para ese momento

```C
    if(posicion == PASO_MAX | posicion < 2){
			
			direccion = direccion*-1;
			
		}
		
		if (i > 7) i=0;
		if (i < 0) i=7;
		
		
		Ledtest_PutVal(step[i]);		// Secuencia del motor en leds
		Motorstep_PutVal(step[i]);		// secuencia del motor 
		i = i + direccion;				
		posicion = posicion + direccion;
		
```
Una vez enviada la secuencia se actualiza la posición del motor y el sentido de la secuencia utilizando la variable **direccion**.

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Imagenes%20Solindar/Motor.PNG)