Para la segunda etapa del laboratorio de Proyetos 3, se hará uso del montaje implementado durante la primera etapa para diseñar e implementar un circuito de comunicaciones cerrado.

Para ello, se añadirá un receptor al circuito para poder recibir los mensajes enviados. Adicionalmente, será necesario reprogramar el software y el firmware a fin de permitir una comunicación bidireccional entre la computadora y el microprocesador.

De manera general, el circuito de comunicación cerrado estará compuesto por varias torres, hasta un máximo de 4, que se encargarán de repetir cualquier mensaje enviado desde una de ellas hacia las siguientes hasta que el mensaje comlpete el circuito.
![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Anteproyecto%202/Captura.PNG)

Cada torre será implementada por un equipo diferente, a medida de que se pase un mensaje de una torre a otra, se estará realizando un mapeo por las zonas las cuales se ha enviado el mensaje, es decir, unaa vez que se verifique que se ha pasado por las 4 zonas significa que el mensaje ya llego a su destino final por lo que será mostrado en la interfaz para verificar si llegó correctamente.

En particular, la torre que este grupo implementará estará compuesta por 3 etapas: 

* Hardware:
Esta etapa estará compuesta por el montaje del Sonar/Lidar con la adición del receptor de señal.

* Firmware:
Esta etapa se encargará de controlar el movimiento de la torre y los sensores en la misma, para localizar la ubicación del receptor de la siguiente torre en el circuito de comunicaciones. 
Adicionalmente, el código implementado en el microprocesador debe ser capaz de: recibir información desde el ordenador mediante comunicación serial, recibir los mensajes enviados por las demás torres y enviar los mensajes recibidos a la siguiente torre u ordenador según corresponda.

* Software:
Esta etapa estará compuesta por una aplicación capaz de enviar y recibir data mediante un puerto serial siguiendo un protocolo de comunicación preestablecido. La aplicación, será diseñada e implementada en una computadora.

Además el protocolo de comunicación entre las torres establecido es el siguiente:

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/docs/Anteproyecto%202/Entramado.PNG)

Donde MH y ML son los bits correspondientes al mensaje a enviar y Z1,Z2,Z3,Z4 representa la zona a la cual se deberá dirigir la torre correspondiente.

