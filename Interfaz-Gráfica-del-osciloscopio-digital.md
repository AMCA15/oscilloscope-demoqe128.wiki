# Contenido:
* [Código interfaz gráfica](https://github.com/AMCA15/oscilloscope-demoqe128/blob/develop/Scope.mlapp)
* [Diagrama de flujo interfaz gráfica PC](#Diagrama-de-flujo-interfaz-gráfica-pc)
* [Decodificación de la trama](#Decodificación-de-la-trama)
* [Callbacks](#Callbacks)
* [Ejecución de la GUI](#Ejecución-de-la-GUI)


### Diagrama de flujo interfaz gráfica PC

Para la interfaz gráfica se utilizo la siguiente metodología, para las funciones de recopilación de la data del puerto serial y demás funciones dentro de esta.  

![Diagrama de flujo GUI](images/Matlab_GUI.jpg)
_Diagrama de flujo GUI_

Podemos observar que una vez que incia el programa, primero se configura el puerto serial a utilizar, con la tasa de velocidad (igual en el microcontrolador), tambien se configuran los diferentes callbacks que actuan como condicionales para funciones como la modificación de amplitud y tiempo, la selección del canal que se desea visualizar, el tipo de acople (AC/DC), ademas que algunos de los mas importantes como lo son los callbacks para llenado de buffer y selección de data a graficar. Por último si la data es recibida, se selecciona el canal se decodifica y procesa el dato y por ultimo actualiza la función de graficación.

### Decodificación de la trama

La decodificación de la trama es un aspecto muy importante, debido a que si no es recibida la data en el orden correcto y si tampoco es decodificada en el orden correcto, podemos obtener lecturas erróneas o errores en la grafica bastantes notables. Para sincronizar la data que llega directamente del buffer, se utiliza el algoritmo mostrado a continuación.

![](images/Diagrama_de_Flujo_sincronizacion.jpg)
_Diagrama de flujo sincronización_

luego de obtener la data sincronizada se procede a separar esta en cada byte, para luego extraer los canales digitales de los bytes 1 y 3 según la convención utilizada en el protocolo. Por último se realiza una mascara para extraer los 6 bits (high y low) para los canales 1 y 2, correspondiente a los bytes 0 y 1 para el canal 1 y 2 y 3 para el canal 2.


### Callbacks



### Ejecución de la GUI
![Ejecución](images/ScopeJPG.jpg)
_Prueba de la Interfaz Gráfica_
