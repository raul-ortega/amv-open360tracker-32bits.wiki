Para activar los puertos serie virtuales, debemos activar la característica softserial:

```
feature softserial

save
```

Al ejecutar el comando feature softserial y salvar, en el siguiente arranque se configuran y activan pines de propósito general de la controladora como puertos series virtuales.

Para comprobar el número de puerto correspondiente, tecleamos el comando:

```
serial
```

que muestra la lista completa de puertos disponibles. Dos puertos virtuales son añadidos junto a los puertos serial 0 (urat1) y srial 1 (uart2). En nuestro ejemplo, la lista completa es:

```
serial 0 1 9600 57600 0 115200

serial 1 2 115200 9600 0 115200

serial 30 256 115200 57600 9600 115200

serial 31 0 115200 57600 0 115200
```
El puerto serie 0 se asigna a la función 1 (telemetría de entrada) a 9600 baudios.

El puerto serie 1 se asigna a la función 2 (gps local) a 9600 baudios.

El puerto serie 30 se asigna a la función 256 (telemetría de salida MFD) a 9600 bauidos.

El puerto serie 31 está sin asignar, valor 0.