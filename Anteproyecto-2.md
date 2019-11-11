# Anteproyecto 2: 

Para la segunda etapa del laboratorio de Proyetos 3, se hará uso del montaje implementado durante la primera etapa para diseñar e implementar un circuito de comunicaciones cerrado.

Para ello, se añadirá un receptor al circuito para poder recibir los mensajes enviados. Adicionalmente, será necesario reprogramar el software y el firmware a fin de permitir una comunicación bidireccional entre la computadora y el m icroprocesador.

De manera general, el circuito de comunicación cerrado estará compuesto por varias torres, hasta un máximo de 5, que se encargarán de repetir cualquier mensaje enviado desde una de ellas hacia las siguientes hasta que el mensaje comlpete el circuito.

Cada torre será implementada por un equipo diferente y se probará el circuito con los primeros tres equipos en implementar su torre.

En particular, la torre que este grupo implementará estará compuesta por 3 etapas: 

* Hardware:
Esta etapa estará compuesta por el montaje del Sonar/Lidar con la adición del receptor de señal.

* Firmware:
Esta etapa se encargará de controlar el movimiento de la torre y los sensores en la misma, para localizar la ubicación del receptor de la siguiente torre en el circuito de comunicaciones. 

Adicionalmente, el código implementado en el microprocesador debe ser capaz de: recibir información desde el ordenador mediante comunicación serial, recibir los mensajes enviados por las demás torres y enviar los mensajes recibidos a la siguiente torre u ordenador según corresponda.

* Software:
Esta etapa estará compuesta por una aplicación capaz de enviar y recibir data mediante un puerto serial siguiendo un protocolo de comunicación preestablecido. La aplicación, será diseñada e implementada en una computadora.