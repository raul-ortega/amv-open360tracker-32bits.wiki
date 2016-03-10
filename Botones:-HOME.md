El botón HOME tiene las siguientes funciones:

* Establecer/Resetear la posición HOME del tracker.
* Seleccionar opciones en el menú de configuración.
* Incrementar el valor de trimado del offset.

**ESTABLECER/RESETEAR LA POSICIÓN HOME**

Para obtener información sobre como establecer y resetar la posición de HOME del tracker, consulte la sección: [ESTABLECER POSICIÓN HOME](https://github.com/raul-ortega/amv-open360tracker-32bits/wiki/GPS-local:-posici%C3%B3n-HOME)

**SELECCIONAR OPCIONES DEL MENÚ DE CONFIGURACIÓN**

Cuando se está visualizando el menú de configuración en el display, mediante una pulsación corta de un segundo o menos del botón HOME, se seleccionará la opción activa.

Para obtener más información sobre como acceder al menú de configuración, consulte la sección [Botón MENU](https://github.com/raul-ortega/amv-open360tracker-32bits/wiki/Botones:-MEN%C3%9A)

En el siguiente vídeo tutorial se explica como usar los botones MENU y HOME con el menú de configuración:

[![ScreenShot](http://i.ytimg.com/vi/FiNri-kZMuA/mqdefault.jpg)](https://www.youtube.com/watch?v=FiNri-kZMuA)

**TRIMAR EL VALOR DEL OFFSET**

Cuando se rebasa la distáncia mínima a partir de la cual se inicia el seguimiento, el botón HOME pasa a tener la función de **incremento** del valor de trimado del offset.

El trimado del offset permite ajustar entre -20º y 20º la dirección hacia la que apunta la antena. Esto permite un mejor ajuste en el caso de que al montar la antena esta haya quedado un poco desviada.

Conviene ajustarlo cuando el avión está volando lejos, con cada pulsación del botón HOME se suma un grado a la dirección (heading) hacia la que en ese momento apunta la antena.

En la página de telemetría del display OLED, se muestra con encabezado Of: el valor actual del parámetro offset_trim.

Para **decrementar** el valor se usa el **botón MENÚ**. 

El valor del parámetro offset_trim es guardado en memoria de forma permanente, aunque reiniciemos el tracker el valor no se reiniciado, recordándose el último valor guardado.

**SALIR DEL MODO TRIMADO DE OFFSET**

Una se haya tirmado el offset, para salir del modo trimado realizar una pulsación larga (2 segundos o más) en el botón HOME, de este modo los botones vuelvan a tener las funciones de fijar páginas del display, de menú de configuración y de reseteo de la posición HOME.