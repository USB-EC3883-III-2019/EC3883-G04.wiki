# Interfaz de Envío y Recepción de Mensajes

El software para el segundo proyecto consiste en una interfáz para usuarios que permite editar y enviar un byte y muestra la información a enviar o recibida por el ordenador. Esta interfaz fue programada utilizando el editor para aplicaciones de matlab o "AppDesigner" y se puede descargar en la sección de software correspondiente al [Segundo Proyecto.](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/software/Proyecto%202/App4_R2017a.mlapp)

![](https://github.com/USB-EC3883-III-2019/EC3883-G04/blob/master/software/Proyecto%202/api.png)

La aplicación cuenta con las siguientes partes:

* Un panel para ingresar el mensaje a enviar identificado con "Message".
* Un display de texto que muestar el mensaje a enviar identificado con "To Send".
* Un selector del número de torres que formarán parte del circuito de comunicaciones cerrado identificado con "#Torres".
* Un selector de la zona en que cada torre enviará el mensaje para completar el circuito identificado con "Torre" y el número correspondiente a dicha torre.
* Un display de los mensajes recibidos por serial identificado con "Received".
* Un Selector que permite al usuario la manera de escritura del mensaje a enviar y la forma en que este se mostrará. El selector permite escoger entre ASCII, Binario(Binary) y Decimal.

El código de la aplicación se divide en 5 partes principales:

## Interrupción por solicitud de cierre de aplicación.
Al solicitar el cierre de la aplicación presionando el botón de cerrar ubicado en la parte superior derecha de la aplicación, se entra en el callback o interrupción de cierre. 

En esta interrupción, se cambia a 0 el valor de condición "running" para terminar el loop principal de lectura de datos, se cierran todos los puertos abiertos y se elimina la aplicación en ese orden.

## Función de configuración e inicio.
Esta función se ejecuta al iniciar la aplicación. En ella se crea y configura el objeto puerto serial, se configura a 1 el valor de "running" que mantendrá la aplicación checkeando constantemente la cantidad de bytes disponibles en el buffer seriial de entrada y, de haber 4 o más bytes disponibles, se leen y desentraman para actualizar los mensajes de llegada en el display "Received".

## Interrupción de cambio en el modo de display.
Esta interupción se activa al cambiar el estado del selector de "Display" actualiza la información mostrada en el display de mensaje a enviar "To Send" de acuerdo a la opción seleccionada. Adicionalmente, la misma actualzia el valor o "value" del selector de dropdown al estado correspondiente entre ASCII, Binary o Decimal.
 
## Interrupción por cambio en el texto o mensaje a enviar.
Esta se activa al tener marcada la ventana de ingresar texto "Message" y presionar la tecla "Enter". Esto 


## Interrupción al presionar el botón de enviar.
