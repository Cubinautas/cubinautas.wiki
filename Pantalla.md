# ¿Es útil para los cubitos?
**Sí**, es útil.
* Tiene distintos colores como fondo de pantalla y se pueden realizar ciertas combinaciones.
* Es sencillo y agradable para la vista.
* La unica desventaja es que no se pueden mostrar imagenes con colores especificos o reproducciòn de videos.

# Formas de operación
## Forma 1
El uso de Arduino.
* Se descarga la biblioteca de desarrollo para la pantalla [ST6525](https://github.com/adafruit/ST7565-LCD)
* Se realiza la conexión y se procede a realizar el codigo del programa, en el siguiente link se muestra un ejemplo de programación para [Arduino](https://www.pjrc.com/teensy/td_libs_ST7565.html).

### Material
* 1 buffer CD4050 (Convertidor de voltaje de 5 V a 3V).
*Se recomienda el uso de un  regulador de voltaje [LM317](http://www.ti.com/lit/ds/symlink/lm117.pdf), con una resistencia de 270 Ohms y 470 Ohms que tambien sera utilizado para la iluminación de fondo.
* 10 Dupont hembra-macho
* 1 Dupont macho-macho
* 1 Resistencia de 100 Ohms

### Forma de Conexión
![Diagrama de Conexion](http://2.bp.blogspot.com/-pyEAVcM0ugE/ULphI3zJlTI/AAAAAAAAB0o/VGP75WRPNvA/s1600/arduino-st7565.png)

## Forma 2
Raspberry Pi.
* Se activa los puertos de comunicación SPI, con el comando 
```
    sudo raspi-config
```
. Cuando se active esta opción es necesario reiniciar.
* Para verificar si ha funcionado correctamente usa el comando 
```
    ls mod| grep spi
```
Y debe de regresar la linea spi_bcm2708 o una variante.
* La libreria de SPI en python requiere python 2.7  dev, el cual se descarga con:
```
sudo apt-get install python2.7-dev>
```
Y  se procede a realizar la instalación
```
cd~
git clone https://github.com/doceme/py-spidev.git
cd py-spidev
sudo python setup.py install
```
La bilbioteca para la LCD ST7565 puede ser descargado de la siguiente manera:
```
cd~
git clone https://github.com/rdagger/Pi-ST7565.git
```
* Se realiza la programación y desplegar distintas figuras en la LCD, para conocer las figuras básicas se puede consular el sitio [Rototron](http://www.rototron.info/raspberry-pi-graphics-lcd-display-tutorial/).

### Materiales
* 10 Dupont hembra-macho
* 3  Dupont macho-macho
* 3 Resistencia de 51 Ohms
### Forma de Conexión
![Diagrama de Conexión](http://www.rototron.info/wp-content/uploads/GLCD03.png)


### Consumo de Energía
**Modelo:**  LCD ST7565

**Voltaje de trabajo:** 3.3V

**Corriente** 

**Dimensiones:** 
### Links
[LCD con Arduino](https://www.pjrc.com/teensy/td_libs_ST7565.html)
[LCD con Raspberry Pi](http://www.rototron.info/raspberry-pi-graphics-lcd-display-tutorial/)
[Proveedor](https://www.adafruit.com/products/250)



