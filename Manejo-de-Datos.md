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

# Resultados
# Conclusiones