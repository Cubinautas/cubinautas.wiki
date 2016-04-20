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

# Formas de programación
## Opción 1
Python es un lenguaje de programación interpretado cuya filosofía hace hincapié en una sintaxis que favorezca un código legible.Se trata de un lenguaje de programación multiparadigma, ya que soporta orientación a objetos, programación imperativa y, en menor medida, programación funcional. Es un lenguaje interpretado, usa tipado dinámico y es multiplataforma [ 1 ](https://es.wikipedia.org/wiki/Python).

Es muy recomendable este programa debido a su facilidad de programación y la gran cantidad de documentación, foros y video tutoriales para poder resolver una gran cantidad de dudas.

## Opción 2
Qt Creator es un IDE (entorno de desarrollo integrado) multiplataforma que se ajusta a las necesidades de los desarrolladores Qt[ 2 ](https://wiki.qt.io/Category:Tools::QtCreator_Spanish). Con Qt Creator se puede desarrollar una interfaz grafica amigable, se puede reproducir musica, videos, activar los puertod de comunicación e inclusive hacer booteable la app creada.

Sin embargo la documentación es limitada y para la tarjeta Raspberry no se encuentra mucha ayuda, igualmente la comunicación Serial, i2c y SPI incrementa de dificultad al programarlo en esta plataforma.

### Consumo de Energía
**Modelo:** Raspberry Pi 2

**Voltaje de trabajo:** 5V

**Corriente** Depende el número de periféricos conectados, puede llegar a los 2A.

**Dimensiones:** 8.5cmX4.5cm

### Links
* [Preguntas frecuentes](https://www.raspberrypi.org/help/faqs/)
* [Proveedores](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/)
* [Otra opción de programación PyQt](https://wiki.python.org/moin/PyQt)
* [Otra opción de programación Tkinter](https://docs.python.org/2/library/tkinter.html)