El botón de configuración tiene las siguietnes funciones:

* Fijar páginas en el display.
* Entrar en el menú de configuración.
* Navegar por las opciones del menú de configuración.
* Trimar (decrementar) el valor del offset trim durante el eguimiento.

**FIJAR PÁGINAS EN EL DISPLAY**

Si desea observar con detenimientO la información de alguna de las páginas, pulsando el botón de configuración podemos fijar la página que deseemos:

```
1a pulsación: fija la página de datos de telemetría.
2a pulsación: fija la página estado del GPS (si está activada la característica).
3a pulsación: fija la página de estado de la batería (si está activada la característica).
4a pulsación: vuelve a la paginación cíclica.
```

Si alguna característica no está activa, por ejemplo solo tenemos telemetría y gps, el número de pulsaciones a realizar es menor.

Cuando se da por primera vez la primera pulsación, si en ese momento ya estábamos en telemetría , la página parpadea una vez, y se queda fijada.

Y si estábamos visualiando otra página, por ejemplo GPS, al dar la primera pulsación se pasa a la página de telemetría directamente, y se queda fija.

**ENTRAR EN EL MENÚ DE CONFIGURACIÓN**

El sistema antena tracker provee un menú de configuración en el display OLED, a través de cual podrá realizar taréas básicas de configuración:

* Activar/desactivar características (monitorización de batería, gsp, puertos virtuales...).
* Seleccionar parámetros de comunicaciones (protocolo de telemetría, baudrate, etc...)
* Calibrar sensores (magentómetro, etc.).

Para entrar en el menú de configuración debe mantener pulsado el botón de configuración durante algo más de un segundo y medio. Al soltarlo se mostrará la página principal del menú de configuración.

**SALIR DEL MENÚ DE CONFIGURACIÓN**

Para salir del menú, si no desea aplicar ninguna configuación, vuelva a pulsar el botón de configuración durante algo más de un segundo y medio.

**NAVEGAR POR LAS OPCIONES DEL MENÚ DE CONFIGURACIÓN**

Mediante pulsaciones cortas de un segundo o menos, las opciones del menú de configuración irán desplazándose hacia arriba.

Las opciones se van desplazando de forma cíclilca, una vez que se alcanza la última opción, la siguiente pulsación mostrará en primera posición la primera de las opciones.

**SELECCIONAR UNA OPCIÓN DE MENÚ**

Para seleccionar la opción de menú activa, realice una pulsación corta con el botón HOME.

El siguiente vídeo tutorial muestra como funciona el menú de configuración:

[![ScreenShot](http://i.ytimg.com/vi/FiNri-kZMuA/mqdefault.jpg)](https://www.youtube.com/watch?v=FiNri-kZMuA)

**TRIMAR EL VALOR DEL OFFSET**

Cuando se rebasa la distáncia mínima a partir de la cual se inicia el seguimiento, el botón MENÚ pasa a tener la función de **decremento** del valor de trimado del offset.

El trimado del offset permite ajustar entre -20º y 20º la dirección hacia la que apunta la antena. Esto permite un mejor ajuste en el caso de que al montar la antena esta haya quedado un poco desviada.

Conviene ajustarlo cuando el avión está volando lejos, con cada pulsación del botón MENÚ se resta un grado a la dirección (heading) hacia la que en ese momento apunta la antena.

En la página de telemetría del display OLED, se muestra con encabezado Of: el valor actual del parámetro offset_trim.

Para **incrementar** el valor se usa el **botón HOME**. 

El valor del parámetro offset_trim es guardado en memoria de forma permanente, aunque reiniciemos el tracker el valor no se reiniciado, recordándose el último valor guardado.

**SALIR DEL MODO TRIMADO DE OFFSET**

Una se haya tirmado el offset, para salir del modo trimado realizar una pulsación larga (2 segundos o más) en el botón HOME, de este modo los botones vuelvan a tener las funciones de fijar páginas del display, de menú de configuración y de reseteo de la posición HOME.
