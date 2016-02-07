Este comando tiene triple función:

* Mostrar el listado de características activadas.
* Activar una característica
* Desactivar una característica.

Tecleando **feature** y pulsando **enter**, muestra la lista de las que están activadas.

Tecleando **feature** y el **nombre de la característica** y pulsando **enter**, esta se activará si no lo estaba, o bien se desactivará si lo estaba.

Por ejemplo, para activar easing en el servo tilt:

* feature esaing

suponiendo que esté desactivada.

Para desactivarla:

* feature -esaing

**Efecto Easing en Servo Tilt**

* set easing=**1** para usar la función **out- quart**
* set easing=**2** para usar la función **out-circ**

Para desactivarlo basta con emplear el comando **featurea -easing**.