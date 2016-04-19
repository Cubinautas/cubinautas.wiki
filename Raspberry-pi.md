# ¿Es útil para los cubitos?
**No**, es útil para el proyecto.
* La Raspberry Pi tiene un gran tamaño, y la versión mas pequeña se encuentra agotada.
* Se corrompen los archivos cuando existe una desconexión brusca de energía teniendo que reinstalar todos los programas.
 
# Formas de operación

Forma 1.
Se le carga un Sistema Operativo y se le instala Python, se realiza el programa y posteriormente se hace booteable. Para utilizar los puertos de comunicación es necesario su activación, esto se hace entrando a la configuración del sistema y activar los puertos (Cuenta con 1 puerto SPI, 1 puertos i2c, 1 puerto UART ). Para el uso de puertos de entrada y salida digitales, es necesario descargar WiringPi y llamar la biblioteca en el programa principal.

![Raspi](http://www.instructables.com/files/orig/FN1/YEKZ/HN824U1E/FN1YEKZHN824U1E.jpg)

### Materiales

Para la Raspbery Pi, solo es necesario un cargador y disipadores de calor, ya que al estar en constante funcionamiento el microprocesador se calienta. 

### Consumo de Energía
**Modelo:** Raspberry Pi 2

**Voltaje de trabajo:** 5V

**Corriente** Depende el número de perifericos conectados, puede llegar a los 2A.

**Dimensiones:** 8.5cmX4.5cm

### Links
* [Preguntas frecuentes](https://www.raspberrypi.org/help/faqs/)
* [Proveedores](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/)
