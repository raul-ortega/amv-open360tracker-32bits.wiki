# amv-open360tracker 32 bits version

### Instalación
- [Manual de montaje del Kit](https://github.com/raul-ortega/amv-open360tracker-32bits/blob/master/docs/Manual-de-Montaje-del-Kit-aleman.pdf)
- [Esquema de conexiones](https://github.com/raul-ortega/amv-open360tracker-32bits/wiki/Esquema-de-conexiones)
- [Preparación](https://github.com/raul-ortega/amv-open360tracker-32bits/wiki/Preparaci%C3%B3n)
- [Parámetros de configuración](https://github.com/raul-ortega/amv-open360tracker-32bits/wiki/Par%C3%A1metros-de-configuraci%C3%B3n)
- [Carga del firmware](https://github.com/raul-ortega/amv-open360tracker-32bits/wiki/Carga-del-firmware)
- [Secuencia de inicio](https://github.com/raul-ortega/amv-open360tracker-32bits/wiki/Secuencia-de-inicio)

## Configuración
- [Iniciar el modo CLI](https://github.com/raul-ortega/amv-open360tracker-32bits/wiki/Entrar-en-modo-CLI)
- [Ajustar el valor de pan0](https://github.com/raul-ortega/amv-open360tracker-32bits/wiki/Ajustar-pan0)
- [Calibración](https://github.com/raul-ortega/amv-open360tracker-32bits/wiki/Calibraci%C3%B3n-del-magnet%C3%B3metro)
- [Ajustar OFFSET](Este paso podríamos hacerlo después del ajuste de PIDs.

Cuando entramos en modo CLI, el tracker intenta apuntar a los 0 grados (norte). Si no lo hace, y ajustastes convenientemente los parámetros y calibraste, tendrás que ajustar el offset.

Si montaste la controladora con el magnetómetro alineado con el norte, es posible que no necesites tocar este parámetro, salvo que desees ajustarlo aún mejor.

Pero si montaste la controladora en una posición distinta, porque necesitabas sacar el conector micro usb hacia un lado de la caja del tracker, entonces necesitas ajustar este parámetro.

```
1.- Entrar al modo CLI
2.- Ejecutar comando set offset=90 (si giraste la controladora 90 grados, por ejemplo).
3.- Guardamos con save 
```

Nos queda ajustar los PIDs.)
- [Ajustar PID]()

## Telemetría de entrada
- Configuración del puerto serie 0 (UART1)
- Selección del protocolo

## El modo CLI
- Entrar al modo CLI
- Modificar parámetros
- Salvar los cambios
- Configuración por defecto
- Activar/desactivar características
- Ayuda
- Lista completa de parámetros

## DISPLAY OLED
- Instalación
- Configuración
- Página de inicio
- Página de datos telemetría
- Página de estado del GPS
- Página de esatdo de la batería

## GPS LOCAL
- Instalación
- Configuración
- Proveedores soportados
- HOME automático
- HOME manual
- HOME reset

## Telemetría de salida: conversión de protocolos
- Protocolos soportados
- Controlar otrs mecánicas: FMD
- Conectar con app Android: Mavlink

## Puertos serie virtuales
- Pines de conexión
- Activar softserial
- Asignación de funciones

## Botones
- Calibración
- Home




