**Parámetros de configuración**

Inicialmente estos son los parámetros a tener en cuenta para su correcto funcionamiento:

* **feature GPS** para activar la característica GPS

* **set gps_baud=valor** para configurar los baudios (tecleando el comando help podemos ver la lista de valores y los baudios que le corresponden).

* **set gps_provider=protocolo** para configurar el formato de tramas, que puede ser NMEA o UBLOX.

* **set home_min_sats=valor** asegura tener un número de satélites mínimo a partir del cual se establece la posición HOME. Si el número de satélites es menor que ese número, no se activará la posición HOME.

Los protocolos GPS soportados son NMEA y UBLOX. Para más información sobre los modelos de GPS soportados, consulte la información reportada por los usuarios de nuestra comunidad: [http://www.aeromodelismovirtual.com/showthread.php?t=34530](http://www.aeromodelismovirtual.com/showthread.php?t=34530)