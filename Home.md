# Bienvenido al Gabinete de Cultivo Interactivo !

## Objetivo General
Desarrollar un sistema embebido que permita generar un ambiente controlado para cultivo de plantas de difícil cuidado o que no sean endémicas de la región de estudio. 
## Objetivos Específicos
* Diseñar un sistema embebido que permita la medición y el control de variables ambientales como la humedad, la temperatura y la radiación solar sobre el cultivo.
* Implementar una placa electrónica que permita integrar los sensores y actuadores involucrados en el funcionamiento del sistema embebido.
* Construir un gabinete que contenga el cultivo y el sistema embebido integrándolo en un producto terminado.
* Proporcionar al usuario una interfaz intuitiva que le permita interactuar con el dispositivo, teniendo la posibilidad de modificar su configuración y obtener datos de interés relacionados con el cultivo.
* Propiciar una relación pedagógica entre el dispositivo y el usuario, dando información e indicaciones de interés relacionados con el proceso de cultivo.

## Alcance
Se espera que a partir de un prototipo desarrollado con la planta impatiens hawkeri (Guinea), se puedan expandir las funcionalidades del producto hacia varios tipos de plantas como ornamentales, medicinales y de consumo. 

## Umbrales de trabajo

### Sensores:
* Medición de la humedad del aire, de la tierra y de la temperatura en el interior del gabinete.
* Medición de la radiación solar en el gabinete.
* Medición del nivel de agua en el tanque de suministro.

### Actuadores: 
* Control de la humedad del aire a través de un atomizador de agua y un sistema de ventilación.
* Control de la humedad del suelo a través de un sistema de riego por goteo.
* Control de temperatura en el gabinete a través de un sistema de calefacción y uno de ventilación.
* Regulación de la radiación solar sobre el cultivo a través de un sistema de alertas conectado a la interfaz de usuario.

### Interfaz de usuario: 
* Crear una base de datos con la información del estado actual de la planta y su histórico.
* Permitir al usuario la configuración remota del gabinete.
* Proporcionar al usuario información didáctica correspondiente al cultivo de diferentes plantas de acuerdo a sus necesidades. 

## Medición de insumos
(Pendiente)
### Sensores Datasheet
[555](https://www.ti.com/lit/ds/symlink/lm555.pdf)

[DHT22 DataSheet](https://www.sigmaelectronica.net/manuals/DHT22.pdf)

El sensor de luz utiliza una fotorresistencia y un modulo LM393 como comparador [Datasheet LM393](https://pdf1.alldatasheet.com/datasheet-pdf/view/3068/MOTOROLA/LM393.html)

Datos sensor de nivel de agua

Voltaje de funcionamiento: DC3-5V

Corriente de funcionamiento: menos de 20mA

Tipo de sensor: Analogico

area de deteccion: 40 mm x 16 mm

Proceso de produccion: FR4 de doble cara HASL

Temperatura de funcionamiento: 10-30

Humedad: 10% -90% sin condensacion

Dimensiones del producto: 62 mm x 20 mm x 8 mm
