# Aplicación
La aplicación cuenta con cuatro partes principales:  
* Declaración-Configuración de Variables.
* Interrupciones Generadas por los Botónes.
* Loop Principal de Control.
* Función de Cierre.

## Declaración y Configuración de Variables
La Declaración y Configuración de Variables ocurre durante la primera parte de la función de startup de la aplicación. Esta se ejecuta de manera automática y en ella se reserva la memoria y configuran los parámetros iniciales de cada variable a utilizar más adelante.

En particular, es importante notar que durante esta etapa se crea y configura el objeto puerto serial. Adicionalmente, durante esta etapa se crea el objeto “register” y se configuran los parámetros para cargar los datos recibidos al Data Log.
            
           
            %Data Log Configuration
            register = fopen('data_log.txt','wt');
            format = 'Position=%d | Sonar = %d | Lidar = %d | Fusion = %d]\n';

            %Port Creation
            global puerto;
            %Port Configuration
            puerto=serial('COM8','BaudRate',9600);
            puerto.InputBufferSize = 10000000;
            %Port Open
            fopen(puerto); 


## Interrupciones Generadas Por Botones
Las Interrupciones Generadas por Botónes son tres. Una para el botón de Sonar, una para el botón de Lidar y una para el botón de Fusion. Cada una cambia el valor de la variable global que le corresponde acorde al estado en el que queda el botón al ser pulsado permitiendo controlar la información a graficar durante el loop principal.

## Loop Principal de Control
La parte final de control, es el Loop Principal de Control. En esta etapa se recibe la data del puerto serial. Se sincroniza el lector con la trama recibida y se decodifica la misma para almacenarla, procesarla y graficarla como corresponda de acuerdo al estado de los botónes Sonar, Lidar y Fusion. 

Finalmente, tras la configuración de plot y stem de la data, se ejecuta el comando drawnow.

Este comando es especialmente importante porque es el responsable de hacer que la aplicación actualice los gráficos mostrados en los ejes y crea un pequeño espacio de tiempo para que las interrupciones o callbacks causados al pulsar los botónes de control se ejecuten.

## Función de Cierre
La última función es la Función de Cierre. Esta se ejecuta al solicitar el cierre de la aplicación mediante el botón de cierre en la parte superior derecha de la misma. 

        % Close request function: UIFigure
        function UIFigureCloseRequest(app, event)
            global App_on;
            App_on = 0;
            fclose(register);
            instrreset
            delete(app);
            
        end

Dicha pulsación, genera un callback a la función que se encarga de terminar el loop principal, cerrar los objetos puerto y register y resetear el estado de los instrumentos antes de eliminar el objeto aplicación de la memoria.
