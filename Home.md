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
Se espera el desarrollo del prototipo de un gabinete que permita modificar las condiciones del ambiente interno a las mas optimas para el buen cuidado de una planta impatiens hawkeri (Guinea), obteniendo cierto grado de control sobre variables como la humedad y temperatura del aire, humedad de la tierra y exposición a la luz solar y que se puedan expandir las funcionalidades del producto hacia varios tipos de plantas como ornamentales, medicinales y de consumo. 

## Umbrales de trabajo
Inicialmente se plantea que el sistema pueda lograr los siguientes umbrales de trabajo a través de los diferentes periféricos que lo compondrán.

### Sensores:
* Medición de la humedad del ambiente en el interior del gabinete.
* Medición de la temperatura en el interior del gabinete.
* Medición de la humedad de la tierra en el interior del gabinete.
* Medición de la radiación solar sobre el gabinete.
* Medición del nivel de agua en el tanque de suministro.

### Actuadores: 
* Control de la humedad del aire a través de un atomizador de agua y un sistema de ventilación.
* Control de la humedad del suelo a través de un sistema de riego.
* Control de temperatura en el gabinete a través de un sistema de ventilación.
* Regulación de la radiación solar sobre el cultivo a través de un sistema de alertas conectado a la interfaz de usuario.

### Interfaz de usuario: 
* Permitir al usuario la configuración local del gabinete para diferentes tipos de planta.
* Permitir al usuario el monitoreo de distintas variables como la humedad de ambiente, del suelo y la temperatura.
* Permitir al usuario la visualización de alertas sobre nivel de agua del tanque y el nivel de radiación solar.
 
## Prototipo general: 
Video explicativo (parte-1) del sistema general: 
https://user-images.githubusercontent.com/43111878/206087564-b2cf9b3a-3ebe-4e36-bb97-243ddab0cca1.mp4

Video explicativo (parte-2) del sistema general: 
https://user-images.githubusercontent.com/43111878/206089193-9be19d76-d4c8-4a51-a39f-7558be5790c3.mp4

Este prototipo esta pensado para una planta que no supere los 30cm de altura y 15cm de ancho.  El gabinete permitirá tener un control de variables ambientales usando sensores de humedad del suelo, del aire y temperatura integrados con un subsistema de riego y ventilación. De manera adicional cuenta con una pantalla que permite visualizar el estado actual de las diferentes variables medidas y por medio de una serie de botones es posible configurar las condiciones deseadas por el usuario. 
En la siguiente imagen se muestra el primer boceto de la idea de prototipo

A continuación se presenta la imagen del montaje del prototipo. 
![Prototipo del gabinete](https://github.com/JuanJesusRR/Proyecto_Embebidos-GabineteCultivo/blob/main/Images/prototipo%20general.jpeg)

El prototipo esta compuesto por tres compartimentos, el primero es en donde va la planta con los ventiladores, un sensor de iluminación, un sensor de humedad de la tierra y un sensor de humedad y temperatura del aire. El segundo compartimento es el tanque de agua, en donde esta la bomba que conecta por medio de una manguera el espacio donde esta la planta y tiene un sensor de ultrasonido para controlar el nivel de agua en el tanque. El tercer compartimento es en donde se encuentra alojada la placa, de esta sale el cableado de los diferentes dispositivos y tiene en su parte frontal la pantalla y botones. 
![Partes del prototipo 1](https://github.com/JuanJesusRR/Proyecto_Embebidos-GabineteCultivo/blob/main/Images/Prototipo%201.jpg)
![Partes del prototipo 2](https://github.com/JuanJesusRR/Proyecto_Embebidos-GabineteCultivo/blob/main/Images/Prototipo%202.jpg)
![Partes del prototipo 3](https://github.com/JuanJesusRR/Proyecto_Embebidos-GabineteCultivo/blob/main/Images/Prototipo%203.jpg)

## Requerimientos funcionales:

El sistema debe ser capaz como mínimo de satisfacer los siguientes requisitos funcionales:

* Medir y controlar variables ambientales como humedad del suelo, humedad del aire, temperatura del aire e iluminación para diferentes.
* Medir y brindar información al usuario del estado de las variables de iluminación y nivel de agua en el tanque. 
* Permitir el uso de configuraciones diferenciadas para distintas plantas y sus necesidades.
* Comunicarse con el usuario por medio de una interfaz intuitiva que le permita interactuar con el dispositivo y modificar su configuración.
* Controlar las condiciones de la planta por medio del sistema de riego automático y el sistema de ventilación. 

## Requerimientos no funcionales:

De igual forma, el sistema debe cumplir los siguientes requerimientos no funcionales:

* Cumplir las regulaciones y parámetros de seguridad establecidos.
* Ser claro e intuitivo en cuanto al uso del dispositivo.
* Funcionar correctamente estando conectado en la red eléctrica colombiana.

## Proceso de Diseño
En primer lugar se planteó un primer acercamiento a una estructura física que respondiera con los requerimientos técnicos el problema, tal cual se observa en la siguiente imagen:
![Captura](https://user-images.githubusercontent.com/43111878/206108753-005051ae-b697-43f4-990e-729253dc784a.PNG)
Posteriormente se fueron definiendo ideas cada vez mas puntuales, apoyándonos en los siguientes diagramas de bloques y flujo del sistema, que luego permitieron construir a través del diseño de PCB's, una solución práctica del problema. 
### Diagrama de bloques del sistema:
En el siguiente diagrama de bloques se presenta de forma general el funcionamiento del sistema, con sus respectivas particularidades y limitaciones.
![Proyecto Embebidos-Diagrama de Bloques drawio](https://user-images.githubusercontent.com/43111878/206095913-e17599f7-1485-4163-8c89-4949745cb46b.png)

### Diagramas de flujo del sistema:  
En el siguiente diagrama de flujos se presenta de forma general el paso a paso en el funcionamiento del sistema desde que el usuario lo inicia, hasta las acciones de control que tiene lugar en el gabinete.
![Proyecto Embebidos-Diagrama de Flujo drawio (1)](https://user-images.githubusercontent.com/43111878/206096352-a717f251-c144-4210-8f94-f45c08af8d85.png)


### Subsistemas (Descripción):
Los siguientes son los periféricos clasificados según su función en el sistema sensores (medición de variables ambientales), actuadores (control o regulación de variables ambientales) y pantalla+botones (visualización y configuración)
#### Sensores: 
##### Sensor DHT11 (humedad y temperatura ambiente): 
###### ¿Cómo funciona?
El sensor de humedad cuenta con dos microsensores calibrados en función de la humedad relativa del área o la zona. Las magnitudes medidas por el sensor de humedad se transforman en una señal eléctrica normalizada, cuya intensidad suele estar comprendida entre 4 y 20 mA. Un material semiconductor es el encargado de determinar con precisión los valores de humedad y temperatura que se corresponden con la señal emitida [2].
###### Especificaciones técnicas:
- Voltaje de Operación: 3V - 5.5V DC
- Rango de medición de humedad: De 20 a 90% RH
- Precisión de medición de humedad: 2% RH
- Resolución Humedad: 1%RH
- Tiempo de sensado: 30 seg
###### Especificaciones ambientales:
- Rango de medición de temperatura: 0°C a 50 °C
- Precisión de medición de temperatura: <±2 °C
- Resolución Temperatura: 1°C
##### Sensor hc-sr04 (Ultrasonido): 
###### ¿Cómo funciona?
Su función principal será medir la distancia entre el sensor y el agua permitiendo saber la cantidad de agua contenida en el tanque, así como en los tanques de fertilizante, así como la cantidad de fertilizante que se agrega a este [4].
###### Especificaciones técnicas:
- Voltaje de Operación: 5V DC
- Corriente de reposo: < 2mA
- Corriente de trabajo: 15mA
- Rango de medición: 2cm a 450cm
- Precisión: +- 3mm
- Ángulo de apertura: 15°
- Frecuencia de ultrasonido: 40KHz
- Duración mínima del pulso de disparo TRIG (nivel TTL): 10 μS
- Duración del pulso ECO de salida (nivel TTL): 100-25000 μS
- Dimensiones: 45*20*15 mm
- Tiempo mínimo de espera entre una medida y el inicio de otra 20ms (recomendable 50ms)
##### LDR (Sensor de Luz): 
###### ¿Cómo funciona?
Fotoresistencia LDR Fotocelda 7mm, es una resistencia que disminuye su valor al aumentar la intensidad de la luz que incide sobre ella. Dentro de la aplicaciones más populares para este sensor de luz tenemos: Sistemas de iluminación de acuarios o reservas de animales, sistemas de alumbrado, medidor de luz para flash, radio despertador, sistema de señalización en carretera, entre otros [6].
###### Especificaciones técnicas:
- Voltaje de Operación Máximo: 150V
- Potencia Máxima: 100mW
- Pico Espectral: 550nm
- Resistencia a 10 Lux: 10KΩ
- Resistencia en Oscuridad Máxima: 1MΩ
- Tiempo de Respuesta: 30ms (milisegundos)

#####  Sensor humedad del suelo (LM393): 
###### ¿Cómo funciona?
 Este módulo Sensor de Humedad del suelo Resistivo Higrómetro, está pensado para el control de humedad del suelo o tierra de plantas. Las puntas del sensor están tratadas para resistir mejor la oxidación y alargar su vida útil. Consiste en una sonda con dos terminales separados adecuadamente y un módulo que contiene un integrado comparador LM393 muy estable, un led de encendido y otro de activación de salida digital. Ideal para producir un dispositivo de riego automático, para que así las plantas en su jardín no tengan a personas administrándolas. Además, cuenta con sensibilidad ajustable por medio del potenciómetro [5].
###### Especificaciones técnicas:
- Modelo: Sensor de Humedad del Suelo (Tierra) Resistivo
- Voltaje de Alimentación DC (VCC): 3.3V ~ 5V
- Voltaje de salida: 0V ~ 4.2V
- Corriente: 35 mA
- A0: Salida analógica que entrega una tensión proporcional a la humedad. Puede ser medida directamente desde un puerto analógico en un Microcontrolador, Arduino, entre otros.
- D0: Salida digital; este módulo permite ajustar cuándo el nivel lógico en esta salida pasa de bajo a alto mediante el potenciómetro.

#### Actuadores: 
#####  Ventilador - 5V: 
###### ¿Cómo funciona?
Ventilador 5V, 50mm x 50mm x 10mm [8].
###### Especificaciones técnicas:
- Voltaje de funcionamiento: 5V
- Corriente nominal: 0.18A
- Dimensiones: 50mm x 50mm x 10mm
- Velocidad: 4500RPM
- Flujo de aire: 9.5CFM
- Nivel de ruido: 24dB
- Conector: Dupont
- Longitud del cable: 20cm
- Vida útil: 35000H
- Peso neto: 18g

#####  Bomba de agua - 5V: 
###### ¿Cómo funciona?
Es una de las bombas de agua sumergibles más pequeñas del mercado. Ideal para prototipos. Motobomba 5V [9]
###### Especificaciones técnicas:
- Voltaje de operación DC: 2.5V - 6V
- Flujo volumétrico: 80-120 L/h
- Elevación máxima: 40 - 110 cm
- Tamaño de salida: 7.5 mm
- Tamaño de entrada: 5 mm
- Longitud de cable: Aprox. 45 mm 
- Material: plástico

#####  Humidificador DONGKER: 
###### ¿Cómo funciona?
Es un humidificador micro USB de 108 KHz y 20 mm con controlador. Mantendrá el trabajo después de encendido [7].
###### Pasos de uso: 
Distinguir la parte delantera y trasera del atomizador. La parte delantera tiene anillo de cerámica piezoeléctrica blanca y almohadillas. Coloca el atomizador en la superficie del agua y no se puede colocar en agua. Superficie de agua de contacto en la parte trasera. Proporciona fuente de alimentación Micro USB. 
###### Especificaciones técnicas:
-Características: viene con un controlador, trabajo de gatillo de encendido, oscilador de alta frecuencia de 108 KHz, apertura de nivel de micrones, superficie acristalada de lámina atomizada
- Voltaje de trabajo: DC 4.5 V ~ 5.0 V
- Temperatura de trabajo: 0 ℃ ~ 85 ℃
- Humedad de trabajo: 10 % ~ 90 % RH

#### Otros: 
##### Botones:
###### ¿Cómo funciona?
Modulo de 5 teclas analógico, cada tecla tiene una tensión diferente, compatibles con Arduino. Modelo: WAN103081670 [10]
###### Especificaciones técnicas:
- 5 teclas en un solo puerto analógico.
- Cada botón tiene una tensión diferente.
- Compatible con Arduino 
- Módulos de 5 y 3.3V volts con pines de I/O.

##### Pantalla OLED:
###### ¿Cómo funciona?
Sin luz de fondo, la unidad de visualización puede ser auto-luminoso de alta resolución: 128 x 64 Ángulo de visión:> 160 ° es compatible con muchos chip de control: totalmente compatible con Arduino, 51, serie MSP430, STM32 / 2, chip de RSE, etc. baja Ultra-consumo de energía: 0.08W pantalla iluminada, 0.06W normal de visualización a pantalla completa de los caracteres chinos de apoyo ancha del voltaje: sin cualquier modificación. [11]
###### Especificaciones técnicas:
- Apoya directamente 3V ~ 5V DC 
- Temperatura de trabajo: -30 ° C ~ 70 ° C 
- Módulo de volumen (generoso): 27,0 x 27,0 x 4,1 mm 
- Ocupación mínima en exhibición puerto IO Tierra: la comunicación IIC / I2C, siempre y cuando la dos puertos IO serán capaces de conducir (tambien SPI)

### System On chip:
En el siguiente diagrama se enumera el hardware que fué útil y justicó la escogencia de la SP32, como unidad central de procesamiento en el sistema.
![Proyecto Embebidos-SOC drawio](https://user-images.githubusercontent.com/43111878/206095988-792946c7-930e-4a38-92ec-c0f6c764edf0.png)

### Circuitos: 
La elaboración del esquemático en Kicad se puede ver en la siguiente imagen, en la cual al lado izquierdo se muestran las conexiones del programador, la pantalla, el modulo de los botones y pines que quedaron libres para algún propósito de ser necesario. En la parte central se evidencia el subcircuito de las conexiones a los pines de la ESP32 y conexiones de alertas que fueron descartadas posteriormente al momento de realizar las pruebas físicas. Por ultimo, en el lado derecho se presentan tres subcircuitos correspondientes al esquema de alimentación de la tarjeta, sensores y actuadores. 

![Imagen del esquematico general](https://github.com/JuanJesusRR/Proyecto_Embebidos-GabineteCultivo/blob/main/Images/esquematico%20general.png)

Se presenta es esquematico de la esp32 como la recomienda el fabricante. 

![Imagen del esquematico esp32](https://github.com/JuanJesusRR/Proyecto_Embebidos-GabineteCultivo/blob/main/Images/esquematico%20esp32.png)

Para la alimentación se requirió de un LDO de 5 a 3.3 voltios para poder alimentar la esp32.

![Imagen del esquematico alimentacion](https://github.com/JuanJesusRR/Proyecto_Embebidos-GabineteCultivo/blob/main/Images/esquematico%20LDO.png)

En la parte izquierda de la siguiente imagen se presenta el subcircuito correspondiente a los sensores en donde se muestran los conectores para cada uno, y en la parte derecha esta el subcircuito para el sensor de iluminación que consta de un circuito comparador con una LDR. 

![imagen esquematico sensores](https://github.com/JuanJesusRR/Proyecto_Embebidos-GabineteCultivo/blob/main/Images/esquematico%20sensores.jpg)

En el subcircuito de los actuadores se muestra que tanto ventiladores como la bomba y el humidificador son controlador por activación de mosfet. 

![Imagen del esquematico actuadores](https://github.com/JuanJesusRR/Proyecto_Embebidos-GabineteCultivo/blob/main/Images/esquematico%20actuadroes.png)

En algunas imágenes presentadas anteriormente se ve un subcircuito llamado conversor, este es un convertidor de nivel lógico que funciona a base de la configuración de transistores mosfet mostrada en la siguiente imagen, fue necesario para poder comunicar algunos de los dispositivos que funcionaban a 5V con la esp32 que funciona a 3.3v. 

![Imagen del esquemático convertidor](https://github.com/JuanJesusRR/Proyecto_Embebidos-GabineteCultivo/blob/main/Images/esquematico%20convertidores.png)

### Diseño de PCB: 

Con el esquemático terminado se procedió a la asignación de huellas y ruteo de la PCB. En las siguientes imágenes se puede apreciar el ruteo de la cara superior el color rojo y de la inferior en color azul, ademas del modelo 3D de la placa. Partiendo del lado derecho, en el borde de la PCB se encuentra el conector de alimentación y los conectores de del modulo de botones, LDR, bomba de agua y las alarmas propuestas inicialmente. En el borde inferior están los conectores del sensor de ultra sonido y los ventiladores. En el borde del lado derecho se encuentran los conectores del sensor de temperatura DHT11, la pantalla y los pines que quedaron libres. 

![PCB roja](https://github.com/JuanJesusRR/Proyecto_Embebidos-GabineteCultivo/blob/main/Images/PCB%20roja.png)
![PCB azul](https://github.com/JuanJesusRR/Proyecto_Embebidos-GabineteCultivo/blob/main/Images/PCB%20azul.png)
![PCB 3D](https://github.com/JuanJesusRR/Proyecto_Embebidos-GabineteCultivo/blob/main/Images/PCB%203D.png)

## Pruebas de periféricos (Individual): 
En esta sección se presentan los videos referentes a las diferentes pruebas individuales hechas a cada uno de los periféricos del sistema.
### Sensores:
#### Prueba funcional del dht11 (Sensor de humedad y temperatura):
https://user-images.githubusercontent.com/43111878/206079865-4dac1eb2-cbb3-4e4b-9d40-6ef2776db6c3.mp4

#### Prueba funcional del hc-sr04 (Sensor ultrasonido):
https://user-images.githubusercontent.com/43111878/206082356-2fbd6e2c-d463-4aa7-9dde-67477f036140.mp4

#### Prueba funcional del lm393 (Sensor de humedad del suelo):
https://user-images.githubusercontent.com/43111878/206082649-c87fcc0e-18b5-4aca-9fd0-0d322d1d7d6c.mp4

#### Prueba funcional del ldr (Sensor de intensidad lumínica):
https://user-images.githubusercontent.com/43111878/206083331-97f3d0c1-c2b6-47ed-a65b-6e6d94b7f8e9.mp4

### Actuadores:
#### Prueba funcional bomba de agua:
https://user-images.githubusercontent.com/43111878/206084342-e25af1a5-c708-40f9-8929-79b59a0cac27.mp4

#### Prueba funcional ventilador 1:
https://user-images.githubusercontent.com/43111878/206084374-bdc90690-bdf9-47d1-ade0-df1a333331f8.mp4

#### Prueba funcional ventilador 2:
https://user-images.githubusercontent.com/43111878/206084395-8c4e548f-3936-4dd7-aa6c-3b775ce17b77.mp4

#### Prueba funcional humidificador:
https://user-images.githubusercontent.com/43111878/206084425-af217718-ea56-4519-bcc7-1ab8f3faac04.mp4


## Pruebas de integración: 
En esta sección se presentan los videos referentes a las diferentes pruebas de integración hechas entre los periféricos del sistema.
### Prueba funcional pantalla + botones:
Video explicativo - (parte 1):
https://user-images.githubusercontent.com/43111878/206090736-430133c7-edfc-4131-9f8c-35ed4018795a.mp4

Video explicativo - (parte 2):
https://user-images.githubusercontent.com/43111878/206091568-6fb860b1-eb5d-4c0c-8591-f0cc0241a4e1.mp4

### Prueba funcional - disminución de humedad ambiente con ventiladores:
Video explicativo - (parte 1):
https://user-images.githubusercontent.com/43111878/206093400-ece99ac9-abd5-4bbe-859b-e9259f564168.mp4

Video explicativo - (parte 2):
https://user-images.githubusercontent.com/43111878/206093523-562a5f42-86c3-4987-a009-1cfd61e1ea4a.mp4

### Prueba funcional - aumento de humedad ambiente con humidificador:
https://user-images.githubusercontent.com/43111878/206093847-47c4573e-2a80-4a3c-8259-c4933b566955.mp4

### Prueba funcional - aumento y disminución de humedad ambiente con humidificador y ventiladores:

https://user-images.githubusercontent.com/43111878/206094659-9b60d358-ceb5-4eba-835f-502a7afb1998.mp4

### Prueba funcional - integración de sensor de humedad suelo con bomba de agua:
Video explicativo - (parte 1):
https://user-images.githubusercontent.com/43111878/206095347-faa51217-9ecd-490a-bb51-63a0009b9038.mp4

Video explicativo - (parte 2):
https://user-images.githubusercontent.com/43111878/206095766-de0ba27a-a41f-49f6-8152-03e195f5fbc2.mp4



### Referencias
* [1] ESPRESSIF, "ESP32-WROOM-32". [Online] Disponible: https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32_datasheet_en.pdf
* [2] OSEPP Electronics, "DHT11". [Online] Disponible: https://www.mouser.com/datasheet/2/758/DHT11-Technical-Data-Sheet-Translated-Version-1143054.pdf¡
* [3] ONSEMI, "Low Offset Voltage Dual Comparators - LM393". [Online] Disponible: https://www.onsemi.com/pdf/datasheet/lm393-d.pdf
* [4] ELECFREAKS, "Ultrasonic Ranging Module HC - SR04". [Online] Disponible: https://www.electroschematics.com/wp-content/uploads/2013/07/HCSR04-datasheet-version-1.pdf
* [5] Ferretrónica, "Modulo Sensor de Humedad del suelo Resistivo Higrometro". [Online] Disponible: https://ferretronica.com/products/modulo-sensor-de-humedad-del-suelo-resistivo-higrometro?variant=27942235406429&currency=COP&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&utm_campaign=gs-2021-10-19&utm_source=google&utm_medium=smart_campaign&gclid=Cj0KCQiA7bucBhCeARIsAIOwr--lcNwvRxcVRxr2tQ2NvK12vXr9f7Y20zsXziXKhZf0gerRcjHxMMIaAgyZEALw_wcB
* [6] Ferretrónica, "Fotoresistencia LDR Fotocelda 7mm". [Online] Disponible: https://ferretronica.com/products/fotoresistencia-ldr-fotocelda-7mm?_pos=1&_sid=3b12e0400&_ss=r
* [7] DONGKER, "Módulo humidificador micro USB de 20 mm". [Online] Disponible: https://www.amazon.com.mx/humidificador-controlador-Ultras%C3%B3nico-Atomizador-atomizaci%C3%B3n/dp/B08MWDBRGS
* [8] DIDACTICA ELECTRÓNICA, "VENT-50X50X10". [Online] Disponible: https://www.didacticaselectronicas.com/index.php/elementos-electromecanicos/ventiladores/ventiladores-5v/ventilador-5v,-0-18a-50x50x10mm-ventiladores-fan-detail
* [9] FERRETRÓNICA, "Mini Bomba de Agua Sumergible 5VDC". [Online] Disponible: https://ferretronica.com/products/mini-bomba-de-agua-sumergible-5vdc?variant=12153111150685&currency=COP&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic
* [10] MACTRONICA, "MODULO JOYSTICK CONTROL 5 BOTONES". [Online] Disponible: https://www.mactronica.com.co/modulo-control-5-botones-arduino
* [11] MACTRONICA, "PANTALLA OLED 128X64 0,96 PULGADAS". [Online] Disponible: https://www.mactronica.com.co/lcd-oled-128x64-096-pulgadas