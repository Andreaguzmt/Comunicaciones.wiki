# Descripcion.
Para dar desarrollo a la guía número tres de sistema IoT se plantea  un sistema agrícola, el cual es un sistema de cultivo cerrado herméticamente, el cual cuenta con control de temperatura del ambiente, control de humedad tanto del suelo como del ambiente, y el control de luz que le inciden a ese durante el transcurso del día, el control de la variables se puede realizar directamente en el sistema con una LCD, o de forma remota con el acceso a Ubibots en donde la variables del sistema se encuentran en actualización constante, por otra parte el sistema también es capaz de interactuar con el usuario mediante un chat de mensajería el cual en este caso se utilizara la aplicación de telegram, desde donde el usuario puede acceder a las lecturas de las diferentes variables que cuenta el sistema, como también controlar algunos actuadores, como lo son Luces y agua siempre y cuando este lo vea necesario, ya que el sistema cuanta con diversos sensores, este es capaz de controlar todas estas variables dentro del sistema. Por la parte de sensorial se tienen un sensor de DHT11 el cual es un sensor tanto de temperatura como de humedad, así como un sensor de humedad de suelo YL-69 y para finalizar un sensor de luz, en este caso una foto resistencia, el sistema está controlado mediante la tarjeta ESP32 la cual a su vez controla los actuadores de luz y riego, esta está conectada a wifi, para el control de las variables tanto en ubibots, como la conexión a la interacción del usuario. 

# Esquemático
## Implementaron de Hardware
![image](https://user-images.githubusercontent.com/110694269/195079103-b0284f42-d921-4be1-8a21-6b9acb6e2d49.png)

## implementación de sistema Global
   ![image](https://user-images.githubusercontent.com/110694269/194984172-f8092105-dab8-4995-a062-148c15dceb60.png)

# Materiales
## Elementos de implementación Hardware
* Microcontrolador ESp32
* Sensor YL-69
* Sensor DHT11
* Sensor Fotorresistor
* Modulo relé
* Bombilla
* Motor DC

## Implementos de implementaciones Software
* IDE de Arduino
* Plataforma Ubibots
* Aplicación de mensajería Telegram.

# Conceptos
## Internet de las cosas

Este es un proceso que permite la comunicación de dispositivos o elementos electrónicos físicos, desde domótica, instrumentos de salud, dispositivos médicos, accesorios personales entre otras.

Este término hace referencia a todo lo que puede transmitir y enviar datos atreves de redes inalámbricas, un ejemplo podría ser un termostato, el cual recibe la ubicación de un automóvil inteligente mientras conduce para ajustar la temperatura de casa antes de llegar a su hogar.

el internet de las cosas también está involucrado industrialmente pues las soluciones de loT para las empresas permiten la mejor de la ciber seguridad, entablando modelos comerciales más optimizados entre os clientes y servidores, uno de los retos es intervenir en el procesamiento de datos conocidos como BIG DATA al igual que la seguridad es demasiado importante por ello se debe tener precaución a la hora de diseñar estos sistemas 

### Protocolos de comunicación IoT
Para la implementación de IoT se trabajan diferentes protocolos de comunicación, tales como:

* De acceso de red suponen la capa inferior la cual permite la conexión entre dos máquinas, en la cual entran redes wifi, Ethernet, 3G, 5G entre otras.
* De transmisión: utilizado para codificar la información que es enviada a través de las redes mencionadas anteriormente. Dentro de estos se encuentran los protocolos IT y OT.
    - Los protocolos IT transmiten información a internet u otro dispositivo IoT.
    - Los protocolos loT (industrial) el cual permite la comunicación entre equipos industriales. 

Entre los protocolos de IoT no existe una estandarización, pero si se tienen algunas pautas de forma habitual. Los protocolos de comunicación entre los dispositivos IoT más habituales son, MQTT, CoAP y HTTP. Son altamente flexibles ya que están pensados para transmitir cualquier tipo de información.

### MQTT
MQ Telemetry Transport.
Sigue un modelo de publicación-suscripción, permitiendo la comunicación entre un gran número de dispositivos. Para su funcionamiento, un servidor central llamado broker se encarga de recibir los mensajes de los dispositivos emisores y distribuirlos entre los receptores. Los mensajes, además, se organizan por etiquetas de forma jerárquica.
![image](https://user-images.githubusercontent.com/110694269/195080594-f10d6151-0349-48d6-90b1-5f8a5708e092.png)

El funcionamiento del MQTT es un servicio de mensajería push con patrón publicador/suscriptor (pub-sub), este tipo de infraestructuras los clientes se conectan con un servidor central denominado broker.
Para filtrar los mensajes que son enviados a cada cliente los mensajes se disponen en topics organizados jerárquicamente. Un cliente puede publicar un mensaje en un determinado topic. Otros clientes pueden suscribirse a este topic, y el broker le hará llegar los mensajes suscritos.

Los clientes inician una conexión TCP/IP con el broker, el cual mantiene un registro de los clientes conectados. Esta conexión se mantiene abierta hasta que el cliente la finaliza.
Para ello el cliente envía un mensaje CONNECT que contiene información necesaria. El broker responde con un mensaje CONNACK, que contiene el resultado de la conexión, para enviar los mensajes el cliente emplea mensajes PUBLISH, que contienen el topic y el payload y para suscribirse y describirse se emplean mensajes SUBSCRIBE y UNSUSCRIBE, que el servidor responde con SUBACK y UNSUBACK.
     ![image](https://user-images.githubusercontent.com/110694269/195081213-fb8d891b-ef9b-48d7-8018-e4b3702bace7.png)

* Escritura de mensajes.
Uno de los componentes más importantes del protocolo MQTT es la definición y tipología de los mensajes, ya que son una de las bases de la agilidad en la que radica su fortaleza. Cada mensaje consta de 3 partes:
     ![image](https://user-images.githubusercontent.com/110694269/195081357-249ba8dc-c06c-4c97-88a1-ca93011e3b72.png)
  
* Cabecera fija. Ocupa 2 a 5 bytes, obligatorio. Consta de un código de control, que identifica el tipo de mensaje enviado, y de la longitud del mensaje. La longitud se codifica en 1 a 4 bytes, de los cuales se emplean los 7 primeros bits, y el último es un bit de continuidad.
* Cabecera variable. Opcional, contiene información adicional que es necesaria en ciertos mensajes o situaciones.
* Contenido(payload). Es el contenido real del mensaje. Puede tener un máximo de 256 Mb aunque en implementaciones reales el máximo es de 2 a 4 kB.

- Tipos de mensajes y códigos de control para protocolo MQTT
![image](https://user-images.githubusercontent.com/110694269/195082365-b2a3d2ce-91ff-407e-9b25-8656f6dbd549.png)

# Ubidots
Ubidots una plataforma de IoT (Internet de las cosas) que habilita la toma de decisiones a empresas de integración de sistemas a nivel global. Esta aplicación permite enviar datos de sensores a la nube, configurar tableros y alertas, conectarse con otras plataformas, usar herramientas de analítica y arrojar mapas de datos en tiempo real.

![image](https://user-images.githubusercontent.com/111143703/195755537-67cfae2d-4af4-467b-bb34-1e1244fe703c.png)

# Nodo-Red
Es una herramienta de programación para conectar dispositivos de hardware, AAPI y servicios en línea de formas nuevas e interesantes, esta aplicación es demasiado interactivo pues para realizar la programación y de más conexiones mencionadas maneja conexiones por diagramas deflujo mediante la amplia gama de nodos de la paleta que se pueden implementar en su tiempo de ejecución con un solo clic, utilizando JavaScript se pueden crear dentro del editor utilizando un editor de texto enriquecido, cuanta con mas de 225000 módulos en el repositorio de paquetes de Node, para lograr utilizar al máximo sus capacidades.

![image](https://user-images.githubusercontent.com/111143703/195847409-296ce47b-4388-4abc-936b-e5c2641a63ef.png)

# Protocolos de comunicación WIFI
Es un conjunto de especificaciones para las redes de área local inalámbricas WLAN, wifi es la siglas de “WIRELESS FIDELITY”, con esta tecnología es posible implementar redes que conectan ordenadores y otros dispositivos, no se requiere uso de cables ya que se efectúa la comunicación por radio frecuencias, una de las ventajas que el usuario puede utilizar dentro del rango de la frecuencia para poder transmitir y recibir datos 
La primera versión del estándar 802.11 fue lanzada en 1997, después de 7 años de estudios, aproximadamente. Con el surgimiento de nuevas versiones (que serán abordadas más adelante), la versión original pasó a ser conocida como 802.11-1997 o 802.11 legacy.
Por tratarse de una tecnología de transmisión por radiofrecuencia, el IEEE (Institute of Electrical and Electronic Engineers) determinó que el estándar pudiera operar en el rango de frecuencias de 2,4 GHz y 2.4835 GHz, una de las ya mencionadas bandas ISM. Las versiones de wifi son 802.11b, 802.11a, 802.11g, 802.11n, 802.11ac esta es la última versión su características de bandas en la velocidad de procesamiento de 433Mb/s pero pude ser superior a 6Gb/s se conoce como wifi 5Gtrabajndo a 5Ghz

![image](https://user-images.githubusercontent.com/111143703/195845197-f1df2900-a7d8-4e64-a0bd-5441fa8a154a.png)



# LoT y edge computing
Este complemento proporciona una mayor cobertura y potencia informática, disminuyendo la latencia de comunicación entre los dispositivos de lot y las redes de Ti centrales que se conectan. 

un modelo de cloud computing se especifica como, los servicios y los recursos informáticos que están concentrados en grandes centros de datos, a los cuales acceden los dispositivos de lot en el extremo de una red.

El modelo de edge computing distribuye los recursos informáticos a ese extremo de la red, mientras todos los demás se concentran en la nube. Esta ubicación especifica ofrece información útil en poco tiempo por medio de los datos que requieren acción inmediata. 
un ejemplo industrial es una construcción en la cual la empresaria maneja su máquina atreves de bluetooh que envía los datos a través de los teléfonos inteligentes de los trabajadores, lo cual permite realizar un seguimiento del uso y la ubicación del equipo.

# Resultados
para el presente informe se mostrará los resultados del montaje tanto físico para el sistema de control para el cultivo y su parte eletronica-digtial
se empezará con el montaje físico el cual es el siguiente

![image](https://user-images.githubusercontent.com/111143703/195907151-5de56f0f-16ac-4cdb-9773-0d92b8c671b3.png)
![image](https://user-images.githubusercontent.com/111143703/195907223-54dabd31-4cac-43b4-a7bc-407a9274fdee.png)

esta es una plataforma de madera en donde se tiene el cultivo con los diferentes tipos de sensores para medir las variables a controlar como se observa en las anteriores figuras sensores de humedad y temperatura y control de humedad de la tierra, ahora bien, se mostrar el circuito con los diferentes microcontroladores que transmitirán información y recibirán de udidots y Nodo-RED

![image](https://user-images.githubusercontent.com/111143703/195911652-7b37da5f-3560-4e56-bc33-3322202893dd.png)

ahora bien, se mostrar la plataforma de ubidots personalizada es de tener en unta que el sistema de cultivo hermético se comunica por MQTT el cual esta descrita en las secciones de arriba

![image](https://user-images.githubusercontent.com/111143703/195912043-6b8b9c18-4feb-4285-a8b8-7a3b4caa0082.png)

Cómo se observa se tiene los graficas de las diferentes variables a medir en el sistema mencionada y su botón de encendió comienzo de comunicación con el microcontrolador o ESP32

![image](https://user-images.githubusercontent.com/111143703/197261498-fe6ff27e-adf7-4d23-807a-e1a58b73bb02.png)
En la siguiente imagen se observa la programación  del botón para generar la conexión desde el modulo wifi al host el cual es un ordenador portátil, el cual es conectado dese nodo red por vía internet que a su vez esta conectado a la aplicación telegram por medio de un Bot este envía mensajes y se comunica con nodo red para posterior envió y recepción de datos de la ESP32 a unidots

![image](https://user-images.githubusercontent.com/111143703/197262485-7e58b01c-587c-40c5-8331-392a117af7a4.png)

Se observa la interfaz de telegram en donde se utiliza el Bot para la comunicación de la ESP32

# Conclusiones
En el prOyecto del cultivo controlado se tiene diferENtes inconvientes con las conexiones de node-red y ubidots, uno en particular se refleja en la sigueinte figura.

![image](https://user-images.githubusercontent.com/110694269/197271809-e0b8c06a-c214-445f-b724-cd2221b2bc45.png)

cómo se observa ubidots no permite el registro de más de 4000 datos despues de este rango la aplicación de ubidots se satura y no permite el ingreso por ende la aplicación se bloquea y no funciona ya que es una prueba gratuita.