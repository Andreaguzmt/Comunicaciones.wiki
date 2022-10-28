# Descripción
Para el desarrollo de la guía numero cuatro la cual solicita la implementación de sistema RFID para tratamiento de datos se asocia al proyecto final del semestre el cual equivale al tratamiento y control tanto de entrada de personal a un centro hospitalario, así como el aforo de la cantidad de pacientes en sala de espera, también se cuanta con alarmas en caso de llegadas de ambulancia y por ultimo se cuenta con el control de medicamentos existentes en farmacia, el cual tendrá el control de fechas de vencimiento, cantidad de productos existentes, entre otros. 

Para iniciar el sistema de control de aforo de pacientes se realiza mediante un contador el cual lleva el conteo de las personas entrantes a la sala de espera, según la capacidad del recinto, se mostrara el numero de personas, y si esta a punto de llegar a su aforo máximo se tendrá una alarma, así como la proximidad de las ambulancias en caos de emergencia, eso se lleva a cabo mediante sensores de proximidad que estarán asociados a alarmas según la distancia que se encuentre esta al centro hospitalario, por otra parte para el control de ingreso de personal se cuanta con un detector mediante RFID, este hace una validación con un registro previo para el acceso del personal, la base de datos esta tanto el servidos de acceso, como en una red global.  

Para finalizar se tienen el sistema de control de medicamento, este también se realiza mediante RFID, para el cual cada medicamento tiene asociado un código con sus especificaciones, la base de datos del sistema se encuentra en udibots, la cual cuanta con alarmas mediante telegram a la persona encargada, por si se encuentra con escasez de medicamento, o estos llegan a su fecha de vencimiento. También se cuanta con interacción de entre el usuario, para verificar algunos requerimientos del sistema, cabe aclarar que este proceso también es realizado mediante telegram, para la consulta de estos, el proceso de adquisición de datos se realiza mediante la ESP32, mediante diferentes protocolos de transmisión de datos como serial RS232 o RS485, los datos son enviados a Udibot mediante protocolo http para tener una base de datos asequible desde cualquier dispositivo.

# Esquematico
## Esquematico general Global
![image](https://user-images.githubusercontent.com/110694269/198683740-6fc5b4e8-f8a4-4606-b7c9-a5b9965d061d.png)

En la imagen se ve las relaciones globales que se tienen para el proyecto, la recepción de datos es producida mediante RS-485, son recibidos mediante el uso de la ESP32, los datos son enviados a Udibots mediante protocolo http, en donde serán almacenados en una base de datos, para la recolección de alguna de las variables obtenidas, se realiza la lectura de esclavo maestro, las alarmas presentes en el sistema se encuentran de 3 tipos, un buzzer para la proximidad de emergencia entrantes mediante ambulancia, y alarmas personalizadas para el personal de farmacia mediante el uso de telegram,  por otro lado, también se cuenta con la integración de solicitud de información por parte de usuarios o personal administrativo, el cual contara con validación para estos, esta consulta de información se podrá realizar atreves de telegram para cualquier usuario, y mediante udibots para control de información especifica de personal y medicamentos.

# Materiales
## Hardware
* Microcontrolador ESp32 
* Lector RFID
* Sensor de peoximidad (Ultrasonico)
* Sensor 
* Leds
* Buzzer
* Tarjetas de proximidad
* LCD 

## Software
* IDE de Arduino
* Plataforma Ubibots
* Aplicación de mensajería Telegram.

# Conceptos

## Internet de las cosas (IoT).
Este es un proceso que permite la comunicación de dispositivos o elementos electrónicos físicos, desde domótica, instrumentos de salud, dispositivos médicos, accesorios personales entre otras.

Este término hace referencia a todo lo que puede transmitir y enviar datos atreves de redes inalámbricas, un ejemplo podría ser un termostato, el cual recibe la ubicación de un automóvil inteligente mientras conduce para ajustar la temperatura de casa antes de llegar a su hogar.

el internet de las cosas también está involucrado industrialmente pues las soluciones de loT para las empresas permiten la mejor de la ciber seguridad, entablando modelos comerciales más optimizados entre os clientes y servidores, uno de los retos es intervenir en el procesamiento de datos conocidos como BIG DATA al igual que la seguridad es demasiado importante por ello se debe tener precaución a la hora de diseñar estos sistemas
### Protocolos de comunicación IoT
Para la implementación de IoT se trabajan diferentes protocolos de comunicación, tales como:

De acceso de red suponen la capa inferior la cual permite la conexión entre dos máquinas, en la cual entran redes wifi, Ethernet, 3G, 5G entre otras.
De transmisión: utilizado para codificar la información que es enviada a través de las redes mencionadas anteriormente. Dentro de estos se encuentran los protocolos IT y OT.
Los protocolos IT transmiten información a internet u otro dispositivo IoT.
Los protocolos loT (industrial) el cual permite la comunicación entre equipos industriales.
Entre los protocolos de IoT no existe una estandarización, pero si se tienen algunas pautas de forma habitual. Los protocolos de comunicación entre los dispositivos IoT más habituales son, MQTT, CoAP y HTTP. Son altamente flexibles ya que están pensados para transmitir cualquier tipo de información.

## RFID
RFID es un sistema de identificación de productos, utiliza las ondas de radio para comunicarse con un microchip, que puede estar montado sobre gran cantidad de soportes, como por ejemplo un tag o etiqueta RFID, una tarjeta o un transpondedor. Cuentan con una gran capacidad de almacenamiento de datos, por lo que permitirán guardar mucha más información que las etiquetas de código de barras tradicional. Su tecnología hace que sean muy difíciles de duplicar lo que aumenta su seguridad y además, permiten realizar la lectura de forma prácticamente instantánea, a distancia y sin necesidad de línea de visión.

RFID permite identificar y transmitir la información sobre un objeto, a través de ondas de radiofrecuencia. Para hacerlo, se necesita una etiqueta RFID la cual permite almacenar, transmitir o identificar esos datos. Para la lectura de esos datos, se necesita un lector y una antena RFID, que identificará el Tag y leerá a distancia el contenido de la etiqueta inteligente pegada al objeto.

![image](https://user-images.githubusercontent.com/110694269/198690131-b6cf29c6-89ba-422b-bb59-cce4d9cc4dae.png)

Se puede realizar su aplicacion en varias areas, como es logistica, alimentacion, hospitales, tarjetas de credito, bibliotecas, ganaderia,  control de acceso, induatrial , tiendas entre otros.

## HTTP
El HTTP o HyperText Transfer Protocol es un protocolo de transferencia sobre el que se basa la red informática mundial (WWW). Funciona como base para los intercambios de datos realizados en la web, y mantiene una estructura basadas en los clientes y servidores y orientada a transacciones. Esta arquitectura implica los programas clientes, como opera, chrom entre otros los cuales establezcan conexión y realicen la petición de datos a programas del servidor. 

Este protocolo se apoyta sobre los servidores de conexion TCP/IP los cuales mantienen la comunicacion y garantiza el intercambio de datos correctamente sin errores despues de establecida la conexión. 

![image](https://user-images.githubusercontent.com/110694269/198691942-e0e307da-e7b4-4b6c-87c2-988af669955a.png)
![image](https://user-images.githubusercontent.com/110694269/198691835-d8b682c7-58cb-45e8-8ae3-dfe5c9cc87aa.png) 

Este protocolo implementa varios metodos de peticion los cuales cumplen diferentes funciones.

1. GET --> Solicita una representación de un recurso determinado, esta es solo utilizada para la recuperación de informacion, no se pueden incluir datos.

2. POST --> Envia datos para que sean procesados en un recurso especifico. 

3. PUT --> Reemplazar las representaciones que tenga el recurso de destino con la carga útil de la petición realizada.

4. CONNECT --> Establece un túnel hacia el servidor que haya sido identificado con el recurso.

5. DELETE --> Elimina los recursos especificados por el usuario.

6. OPTIONS --> Describe las opciones de comunicación de los recursos de destino.

## Ubidots
Ubidots una plataforma de IoT (Internet de las cosas) que habilita la toma de decisiones a empresas de integración de sistemas a nivel global. Esta aplicación permite enviar datos de sensores a la nube, configurar tableros y alertas, conectarse con otras plataformas, usar herramientas de analítica y arrojar mapas de datos en tiempo real.

![image](https://user-images.githubusercontent.com/110694269/198689871-31332db8-d63d-416a-9882-d413d4f158f0.png)


## Protocolos de comunicación WIFI
Es un conjunto de especificaciones para las redes de área local inalámbricas WLAN, wifi es la siglas de “WIRELESS FIDELITY”, con esta tecnología es posible implementar redes que conectan ordenadores y otros dispositivos, no se requiere uso de cables ya que se efectúa la comunicación por radio frecuencias, una de las ventajas que el usuario puede utilizar dentro del rango de la frecuencia para poder transmitir y recibir datos La primera versión del estándar 802.11 fue lanzada en 1997, después de 7 años de estudios, aproximadamente. Con el surgimiento de nuevas versiones (que serán abordadas más adelante), la versión original pasó a ser conocida como 802.11-1997 o 802.11 legacy. Por tratarse de una tecnología de transmisión por radiofrecuencia, el IEEE (Institute of Electrical and Electronic Engineers) determinó que el estándar pudiera operar en el rango de frecuencias de 2,4 GHz y 2.4835 GHz, una de las ya mencionadas bandas ISM. Las versiones de wifi son 802.11b, 802.11a, 802.11g, 802.11n, 802.11ac esta es la última versión su características de bandas en la velocidad de procesamiento de 433Mb/s pero pude ser superior a 6Gb/s se conoce como wifi 5Gtrabajndo a 5Ghz.

![image](https://user-images.githubusercontent.com/110694269/198689788-4d364d1e-a513-403e-a4fe-66fc6d60f788.png)


# Resultados
# Conclusiones