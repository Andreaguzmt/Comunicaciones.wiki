# Descripcion.
Para dar desarollo a laguia numero tres de sistema IoT se plantea  un sistema agricola, el cual es un sistema de ciembre cerrado hermeticamente el cual cuanta con control de temperatura del hambiente, humedad tanto del suelo como del hambiente, y el control de luz qaue le inicden a estas drante el transcurso del dia, el control de la variables se puede realizar directamente en el sistema con una lcd, o de forma remota con el acceso a Udibots en donde la variables del sistema se encuantran en actualizacion ocntante, por otra parte el sistema tambien es capaz de interactuar con el ususario medinate un char de mensajeria el cual en este caso se utilizara la aplicacion de telegram, desde donde el usuario puede acceder a las lecturas de las diferentes variables que cuenta el sistema, como tmbien controlar algunos actuadores, como lo son Luces y agua simpre y cuando este lo vea necesario, ya que el sistema cuanta con diversos sensores, este es capaz de controlar todas estas variables dentor del sistema. pior la parte de sensorica se tienen un sensor de DHT11 el cual es un sensor tanto de temperatura como de humedad, asi como un sensor de humedad de suelo YL-69 y para finalizar un sensor de luz, en este caso una fotoresistencia, el sistema esta controlado medante la tarjeta ESP32 la cual a su vez controla los catuadores de luz y riego, esta esta conectada a wifi, para el control de las variables tanto en udibots, como la conexion a la interaccion del usuario. 

# Esuqematico
## Implemencaion de Hardare
![image](https://user-images.githubusercontent.com/110694269/195079103-b0284f42-d921-4be1-8a21-6b9acb6e2d49.png)

## Implementacion de sistema Global
   ![image](https://user-images.githubusercontent.com/110694269/194984172-f8092105-dab8-4995-a062-148c15dceb60.png)

# Materiales
## Elementos de implementacion Hardware
* Microcontrolador ESp32
* Sensor YL-69
* Sensor DHT11
* Sensor Fotorresistor
* Modulo rele
* Bombilla
* Motor dc

## Implementos de implemetacionde Software
* IDE de arduino
* Platadorma Udibots
* Aplicacion de mensajeria Telegram.

# Conceptos
## Internet de las cosas

Este es un proceso que permite la comunicacion de dispositivos o elementos elertronicos fisicos, desde domotica, instrumentos de salud, dispositivos medicos, accesorios personales entre otras.

Este termino hace referencia a todo lo que puede trnamisitir y enviar datos atra ves de redes inalambricas, un ejemplo podria ser un termostato, el cual recibe la ubicacion de un automovil inteligente mientras conduce para ajustar la temperatura de casa antes de lleguar a su hogar.

el internet de las coasas tambien esta involucrado industrialemente pues las soluciones de loT  para las empresas permiten la mejor de la ciber seguridad, entablando  modelos comerciales mas optimizados entre os clientes y servidores, uno de los retos es intervenr en el porcesamiendo de datos conocidos como BIG DATA al igual que la seguirdad es demasido imporatne por ello se debe tener precaucion a la hora de diseñar estos sistemas 

### Protocolos de comunicacion IoT
Para la implementación de IoT  se trabajan diferentes protocolos de comunicación, tales como:

* De acceso de red suponen la capa inferior la cual permite la conexión entre dos máquinas, en la cual entran redes wifi, Ethernet, 3G, 5G entre otras.
* De transmisión:utilizado para codificar la información que es enviada a través de las redes mencionadas anteriormente. Dentro de estos se encuentran los protocolos IT y OT.
    - Los protocolos IT transmiten información a internet u otro dispositivo IoT.
    - Los protocolos oT (industrial) el cual permite la comunicación entre equipos industriales. 

Entre los protocolos de IoT no existe una estandarización, pero si se tienen algunas pautas de forma habitual. Los protocolos de comunicación entre los dispositivos IoT más habituales son, MQTT, CoAP y HTTP. Son altamente flexibles ya que están pensados para transmitir cualquier tipo de información.

### MQTT
MQ Telemetry Transport.
Sigue un modelo de publicación-suscripción, permitiendo la comunicación entre un gran número de dispositivos. Para su funcionamiento, un servidor central llamado broker se encarga de recibir los mensajes de los dispositivos emisores y distribuirlos entre los receptores. Los mensajes, además, se organizan por etiquetas de forma jerárquica.
![image](https://user-images.githubusercontent.com/110694269/195080594-f10d6151-0349-48d6-90b1-5f8a5708e092.png)

El funcionamiento del MQTT es un servicio de mensajería push con patrón publicador/suscriptor (pub-sub), este tipo de infraestructuras los clientes se conectan con un servidor central denominado broker.
Para filtrar los mensajes que son enviados a cada cliente los mensajes se disponen en topics organizados jerárquicamente. Un cliente puede publicar un mensaje en un determinado topic. Otros clientes pueden suscribirse a este topic, y el broker le hará llegar los mensajes suscritos.

Los clientes inician una conexión TCP/IP con el broker, el cual mantiene un registro de los clientes conectados. Esta conexión se mantiene abierta hasta que el cliente la finaliza.
Para ello el cliente envía un mensaje CONNECT que contiene información necesaria. El broker responde con un mensaje CONNACK, que contiene el resultado de la conexión, para enviar los mensajes el cliente emplea mensajes PUBLISH, que contienen el topic y el payload y para suscribirse y desuscribirse se emplean mensajes SUBSCRIBE y UNSUSCRIBE, que el servidor responde con SUBACK y UNSUBACK.
     ![image](https://user-images.githubusercontent.com/110694269/195081213-fb8d891b-ef9b-48d7-8018-e4b3702bace7.png)

* Escritura de mensajes.
Uno de los componentes más importantes del protocolo MQTT es la definición y tipología de los mensajes, ya que son una de las bases de la agilidad en la que radica su fortaleza. Cada mensaje consta de 3 partes:
     ![image](https://user-images.githubusercontent.com/110694269/195081357-249ba8dc-c06c-4c97-88a1-ca93011e3b72.png)
  
* Cabecera fija. Ocupa 2 a 5 bytes, obligatorio. Consta de un código de control, que identifica el tipo de mensaje enviado, y de la longitud del mensaje. La longitud se codifica en 1 a 4 bytes, de los cuales se emplean los 7 primeros bits, y el último es un bit de continuidad.
* Cabecera variable. Opcional, contiene información adicional que es necesaria en ciertos mensajes o situaciones.
* Contenido(payload). Es el contenido real del mensaje. Puede tener un máximo de 256 Mb aunque en implementaciones reales el máximo es de 2 a 4 kB.

- Tipos de mensajes y códigos de control para protocolo MQTT
![image](https://user-images.githubusercontent.com/110694269/195082365-b2a3d2ce-91ff-407e-9b25-8656f6dbd549.png)

## LoT y edge computing
Este complemento proporciona una mayor cobertura y potencia informatica , disminuyendo la latencia de comunicacion entre los dispostivos de lot y las redes de Ti centrales que se conectan. 

un modelo de cloud computing se especifica como, los servicios y los recursos informaticos  que estan concentrados en grandes centros de datos, a los cuales acceden los dispostivos de lot en el extremo de una red.

El modelo de edge computing distribuye los recursos informaticos a ese extremo de la red, mientras todos los demas se concentran en la nube. Esta ubiacion especfica ofrece informacion util en  poco tiempo por medio de los datos que requiren accion inmediata. 
un ejemplo industrial es una contruccion en la cual la empresara maneja su maquina atravez de bluetooh que envia los datos a traves de los telefonos inteligentes de los trabajodores, lo cual permite realizar un seguimiento del uso y la ubicacion del equipo.

# Resultados

# Conclusiones