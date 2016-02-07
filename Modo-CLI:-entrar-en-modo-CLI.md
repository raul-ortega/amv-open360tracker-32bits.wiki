Si ya ha configurado el puerto serial 0 (UART1), debe tener en cuenta el parámetro de baudrate que indicó en el comando serial para volver a entra en modo CLI.

Para entrar en modo CLI realice los siguientes pasos:

```
1.- Iniciamos del programa Hércules
2.- Seleccionamos los parámetros de comunicaciones:

    Name(Puerto): COM8
    Baud: baudrate de telemetría de entrada
	Data size: 8
    Parity: none
    Handshake: OFF
    Mode: Free

3.- Pulsamos Open

    Debería aparecer el mensaje "Serial por COM opened" en color verde.

4.- Tecleamos 3 VECES la letra R (en mayúsculas) y pulsamos enter.

    Aparecerá el mensaje Entering CLI Mode, type 'exit' to return, or 'help'.
	¡Enhorabuena, ya has entrado al modo CLI!.