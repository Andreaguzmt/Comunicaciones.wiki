# Comunicación serial Protocolo RS-232

## Descripción 
<p align="justify">
En el presente se ve evidenciado el desarollo de la guia uno del laboratorio correspondiente a, "Portocolo de comunicación", la cual planteaba como objetico el desarrollo un protocolo que permitiera la comunicación entre dos sistemas para el intercambio de datos de manera ordenada entre un computador y un sistema embebido, para poder realizar el intercambio de datos desde un microcontrolador a un computador se implementa el protocolo de comunicacion RS-232, por otra parte como sistema embebido se tarbajo el modulo ESP32 y para la visualizacionde datos en el computador se implemento una interfaz grafica realizada en Matlab. 
Para la parte de adquisicion de datos se implemento el uso de tres sensores analogicos, un sensor de posición "potenciometro", un sensor de distancia "sensor ultrasonico" y un sensor de humedad "sensor de humedad de suelo YL69", los cuales envian las lecturas relizadas al embebido (ESP32) y estas son procesadas, y por ultimo en la ingterfaz grafica se evidencia tanto el valor de lectura promedio de una muestra de datos segun el sensor, en un valor fijo, como el comportamiento del sensor, es decir la varioacion de lecturas en un determinasdo instangte de tiempo mediante graficas.  
</p>

## Esquematico y Materiales
<p align="justify">
A continuacion se encuantra el esquematico fisico implementado para el la comunicaion serial entre el embebido y el computador, sonde se evidencia las conexiones en el enbebido tanto  de los sensores utilizados (potenciometro, sensor ultrasonico y sensor YL69), como el modulo de conexion RS-232, este ultimo se evidencia como un conector tipo VGA, aunque en la implementación este fue reemplazado por un conector USB, tambien se encuentran las especificaciones de los sensores utilizados, y del conector, al ser la primera idea de implementación, esta tuvo ciertas modificaciones.
<p align="justify">

<center>
<a href="url"><img src="https://github.com/Andreaguzmt/Comunicaciones/blob/296912ac2ea838d9c28857eae6e559f2e6cd3734/esquematico.jpg" height="900" width="360" ></a>
</center>

<p align="justify">
Para la implementacion final se tuvo en cuanta el siguiente diagrama de cinexion, con el cambio tanto del conector del potocolo, y los pines utilizados para la conexion en el embebido.
<p align="justify">

### Pines de conexión:
<ol>
  <li>Conector RS-232: USB: </li>
  <li>Potenciometro: </li>
  <li>Sensor Ultrasonico: </li>
  <li>Sensor de humedad YL69: </li>
</ol>

## Conceptos 

### Intercambio de datos 
<p align="justify">

<p align="justify">

### Protocolos de comunicación
<p align="justify">
<p align="justify">

### Protocolo RS-232
<p align="justify">
Este protocolo es una normativa de comunicación serial el cual define especificaciones tanto mecánicas, eléctricas, asi como la regulación de transmision de los datos ademas del cableado, las señales eléctricas y los conceptos en los que debe basarse[2].
<p align="justify">

<center>
<a href="url"><img src="https://github.com/Andreaguzmt/Comunicaciones/blob/296912ac2ea838d9c28857eae6e559f2e6cd3734/rs2321.jpg" height="900" width="360" ></a>
</center>
### Especificaciones:
<ul>
<li> Mecánicas:</li>
<p align="justify">
Consiste en un conector tipo DB-25 el cual cuenta con 25 pines, aunque tambien se puede utilizar el conector DB-9 el cual cuenta con 9 pines. 
Este peotocolo tambien define que el conector hembra sera situado en los DCE (Data Comunication Equipment), es to quiere decir que es situado en el equipo de comunicaccion de datos y esta conectado al computador [3] y el conector macho, en los DTE (Data Terminal Equipment), en otras palabras al equipo de terminal de datos y en un equipo que convierte información en señales y vicevesa[3]. 
<p align="justify">
<li> Eléctricas: </li>
<p align="justify">

<p align="justify">
<li> Lógicas </li>
</ul>

### Sitema embebido
<p align="justify">
<p align="justify">

### Matlab
<p align="justify">
<p align="justify">

### Sensores analogicos
<p align="justify">
<p align="justify">

## Resultados
<p align="justify">

<p align="justify">

## Conclusiones
<p align="justify">

<p align="justify">

## Bibliografia
<p>[1] <span itemprop="publisher">Universidad Militar Nueva Granada </span>, <time itemprop="datePublished">2022</time>. [Cajica-Cundinamarca]. <cite itemprop="name">Guia de Laboratorio, Protocolo de comunicación </cite>. </p>

<p>[2] <cite itemprop="name"> Caicedo M. Steven, Parede C. Jeanneth y Ponguillo I. Ronald</cite> <span itemprop="publisher"> Espol </span>, <time itemprop="datePublished"> 04 de junio de 2014 </time> <cite itemprop="name"> Analizador de protocolo RS-232, FFGA y NIOS II </cite>. http://www.dspace.espol.edu.ec/bitstream/123456789/25488/1/Resumen%20de%20Tesis%20SCaicedo%2c%20JParedes%2c%20director%20de%20tesis%20Msig.%20Ronald%20Ponguillo%20I.%2021%20feb%202014.pdf </p>

<p>[3] <span itemprop="publisher">Schneider Electronic </span>, <time itemprop="datePublished"> 28 de Septiembre de 2021 </time>. <cite itemprop="name"> Cual es la diferencia entre dispositivos DTE y DCE </cite>. https://www.se.com/co/es/faqs/FA300859/</p>

<p>[4] <span itemprop="publisher"> </span>, <time itemprop="datePublished"> </time>. <cite itemprop="name"> </cite>. </p>
<p>[5] <span itemprop="publisher"> </span>, <time itemprop="datePublished"> </time>. <cite itemprop="name"> </cite>. </p>