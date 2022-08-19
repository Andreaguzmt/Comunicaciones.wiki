<6# Comunicación serial Protocolo RS-232

## Descripción 
<p align="justify">
En el presente se ve evidenciado el desarollo de la guia uno del laboratorio correspondiente a, "Portocolo de comunicación", la cual planteaba como objetico el desarrollo un protocolo que permitiera la comunicación entre dos sistemas para el intercambio de datos de manera ordenada entre un computador y un sistema embebido, para poder realizar el intercambio de datos desde un microcontrolador a un computador se implementa el protocolo de comunicacion RS-232, por otra parte como sistema embebido se tarbajo el modulo ESP32 y para la visualizacionde datos en el computador se implemento una interfaz grafica realizada en Matlab. 
Para la parte de adquisicion de datos se implemento el uso de tres sensores analogicos, un sensor de posición "potenciometro", un sensor de distancia "sensor ultrasonico" y un sensor de humedad "sensor de humedad de suelo YL69", los cuales envian las lecturas relizadas al embebido (ESP32) y estas son procesadas, y por ultimo en la ingterfaz grafica se evidencia tanto el valor de lectura promedio de una muestra de datos segun el sensor, en un valor fijo, como el comportamiento del sensor, es decir la varioacion de lecturas en un determinasdo instangte de tiempo mediante graficas.  
</p>

## Esquematico y Materiales
<p align="justify">
A continuacion se encuantra el esquematico fisico implementado para el la comunicaion serial entre el embebido y el computador, sonde se evidencia las conexiones en el enbebido tanto  de los sensores utilizados (potenciometro, sensor ultrasonico y sensor YL69), como el modulo de conexion RS-232, este ultimo se evidencia como un conector tipo VGA, aunque en la implementación este fue reemplazado por un conector USB, tambien se encuentran las especificaciones de los sensores utilizados, y del conector, al ser la primera idea de implementación, esta tuvo ciertas modificaciones.
</p>

<center>
<a href="url"><img src="https://github.com/Andreaguzmt/Comunicaciones/blob/296912ac2ea838d9c28857eae6e559f2e6cd3734/esquematico.jpg" height="900" width="360" ></a>
</center>

<p align="justify">
Para la implementacion final se tuvo en cuanta el siguiente diagrama de cinexion, con el cambio tanto del conector del potocolo, y los pines utilizados para la conexion en el embebido.
</p>

### Pines de conexión:
<ol>
  <li>Conector RS-232: USB: </li>
  <li>Potenciometro: </li>
  <li>Sensor Ultrasonico: </li>
  <li>Sensor de humedad YL69: </li>
</ol>

## Conceptos 

### Transmision de datos.
<p align="justify">

</p>

### Protocolos de comunicación
<p align="justify">
La comunicacion serial se logra mediante el uso de dos principales protocolos, permitiendo la transferencia de datos asíncronicamente como sincronicamente.

<ol>
<li> Transferencia Asincrónica: El emisor debe proporcionar una señal sincrónica antes de realizar la transferencia de caulquier dato. esto se realiza antes del envio de cada mensaje transmitido. Se caracteriza por:
 <ol>
  <li> No es necesario una señal de reloj entre el remitente y el receptor.
  <li> Transmision de datos a mayores distancias.
  <li> Es mas confiable la transmision de datos.
 </ol>

Algunos de los protocolos que usan la transmision de datos de manera asincronica son, RS-232,, RS-422 o RS-485

<li> Transferencia Sincronica: Tanto el emisor como el receptor utilizan la misma señal de reloj durante la transferncia de datos. Se caracteriza por:
 <ol>
  <li> Esta admite una velocidad de transmision alta.
  <li> Se debe tener la comunicacion de la señal de reloj entre emisor y receptor.
  <li> Es requerido la configuracion maestro/esclavo para la implementacion de esta transmision de datos.
 </ol>
</ol>

Algunos de los protocolos que usan la transmision de datos de manera sincronica son, I2C (circuito inter-integrado), SPI (interfaz periférica en serie), CAN, USB, o Microwire
</p>

### Protocolo RS-232
<p align="justify">
El RS significa Estandar Recomendado, este protocolo  de transferencia de datos es de manera asincronica, diseñado para controlar la comunicación serial. Utilizado para la organizacion de datos los cuales fluyen desde una terminar de datos[2] DTE (Data Terminal Equipment)[3], como un terminal o transmisor., y un receptor u otro equipo de comunicacion de datos DCE (Data Comunication Equipment)[3].La velocidad de comunicacion es afectada por la distancia existente entre los dispositivos involucrados, esta permite una longitud de cable de 50ft, y porporciona medios de implementacion para full-duplex con velocidad hasta de 1Mbps.
</p>

<center>
<a href="url"><img src="https://github.com/Andreaguzmt/Comunicaciones/blob/7589eaf766d2bc39cc006d9858cad3e041f57f42/imagen_2022-08-18_062213189.png" height="150" width="250" ></a>
</center>

<p align="justify">
La comunicacion serial puede establecerse de dos modos, duplex o semiduplex.
<ol>
<li> Duplex: permite que el en vio y recepcion de los datos se realice simultaneamente, mediante el uso de diferentes hilos para la transmision y la recepción. 
<ol>

<li> Half - Duplex: Cuando los datos circulan en una sola dirección por vez, la transmisión se denomina half-duplex. En la transmisión half-duplex, el canal de comunicaciones permite alternar la transmisión en dos direcciones, pero no en ambas direcciones simultáneamente.

Un ejemplo so las radios bidireccionales, como las de emergencias o policias cuando xse presiona el botón del micrófono para transmitir, no se puede oír a la persona que se encuentra en el otro extremo. Si las personas en ambos extremos intentan hablar al mismo tiempo, no se establece ninguna de las transmisiones.

<li> Full - Duplex: Cuando los datos fluyen en ambas direcciones al mismo tiempo, la transmisión se denomina full-dúplex. Aunque los datos viajan en ambas direcciones, el ancho de banda se mide en una sola dirección. La tecnología de red dual mejora el rendimiento de la red al permitir envía y recibe datos al mismo tiempo.

Un ejemplo de comunicación bidireccional es una conversación telefónica. En donde ambas partes pueden hablar y escuchar al mismo tiempo.
</ol>

<li> Semiduplex: También denominado unidireccional, es una transmisión única, de una sola dirección. Esta utiliza solamente una linea tanto para la transmision y la recepcion de los datos, edando como resultado una operacion limitada, esta solo se puede configurar ya sea para la transmision o la recepcion de datos, mas no para la dos al tiempo.

Un ejemplo de transmisión semiduplex es la señal que se envía de una estación de TVa la TV de su casa.
</ol> 
</p >


### Sitema embebido
<p align="justify">
</p >

### Matlab
<p align="justify">
</p >

### Sensores analogicos
<p align="justify">
</p >

## Resultados
<p align="justify">

</p >

## Conclusiones
<p align="justify">

</p >

## Bibliografia
<p>[1] <span itemprop="publisher">Universidad Militar Nueva Granada </span>, <time itemprop="datePublished">2022</time>. [Cajica-Cundinamarca]. <cite itemprop="name">Guia de Laboratorio, Protocolo de comunicación </cite>. </p>

<p>[2] <span itemprop="author"><span style="text-transform:uppercase;">Weis</span>, Olga</span> <span itemprop="publisher"> Virtual Serial Port </span>, <time itemprop="datePublished"> 20 de octubre de 2020 </time> <cite itemprop="name"> Diferencia entre RS232 y RS485 - casos de uso y tecnología. </cite>. https://www.virtual-serial-port.org/es/article/what-is-serial-port/rs232-vs-rs485.html#RS232</p>

<p>[3] <span itemprop="publisher">Schneider Electronic </span>, <time itemprop="datePublished"> 28 de Septiembre de 2021 </time>. <cite itemprop="name"> Cual es la diferencia entre dispositivos DTE y DCE </cite>. https://www.se.com/co/es/faqs/FA300859/</p>

<p>[4] <span itemprop="author"><span style="text-transform:uppercase;">Weis</span>, Olga</span> <span itemprop="publisher"> Serial Port Monitor </span>, <time itemprop="datePublished">  10 de febrero de 2020</time>. <cite itemprop="name"> Protocolos de comunicación. Principales tipos de transferencia serie </cite>. https://www.serial-port-monitor.org/es/articles/serial-communication/types-of-serial-protocols/ </p>

<p>[5] <span itemprop="publisher"> Cisco </span>. <cite itemprop="name"> Transmisión de datos en la red </cite>. http://www.cca.org.mx/profesores/abc/pdfs/cisco/cisco_0.pdf </p>

<p>[5] <span itemprop="publisher">  </span>, <time itemprop="datePublished"> </time>. <cite itemprop="name"> </cite>. </p>
<p>[5] <span itemprop="publisher"> </span>, <time itemprop="datePublished"> </time>. <cite itemprop="name"> </cite>. </p>
<p>[5] <span itemprop="publisher"> </span>, <time itemprop="datePublished"> </time>. <cite itemprop="name"> </cite>. </p>