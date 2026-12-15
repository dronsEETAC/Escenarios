# Escenarios   
## Presentación     

En este repositorio se describen diferentes escenarios para el desarrollo de aplicaciones de drones que puedan demostrarse en el DroneLab.    

Los escenarios toman en consideración diferentes situaciones. Por ejemplo, hay escenarios adecuados para el caso de ausencia de conexión a internet o 
para el caso de que el dron tenga un computador abordo.    

Los escenarios en modo producción están pensados para aplicaciones que trabajen con el dron real, en el DroneLab. Cada escenario en producción tiene una versión en modo simulación, que permite desarrollar y poner a punto la aplicación antes de ponerla en marcha en producción.     
 
En el repositorio también se hace una breve descripción del rol que juegan diferentes protocolos para la comunicación entre los actores implicados en los escenarios.   

En varios puntos del reposotorio se formulan preguntas a modo de ejercicios.    


## Símbolos   

Para cada escenario, además de una breve descripción, se aporta un esquema gráfico que pretende ser suficientemente clarificador. En los diferentes esquemas se utilizan los símbolos gráficos que se recopilan en la imagen siguiente:    

<img width="600" height="350" alt="simbolos" src="https://github.com/user-attachments/assets/2e389e7b-4bd1-4186-98ec-9e703ef060f0" />    

<br>
<br>
      
## Escenario local en producción     

Las características de este escenario son:
1. No hay internet.
2. El dron se controla con la emisora de radio.
3. El dron también puede controlarse desde el portátil, mediante la radio de telemetría.
4. El dron tiene una cámara que envía el stream de video a través del enlace de vídeo. El receptor está conectado por USB al portátil.
5. En el portátil se ejecuta Mission Planner y nuestras estaciones de tierra propias (no necesariamente las dos simultáneamente).
6. Nuestra estación de tierra en Python usa la librería DronLink.
7. Nuestra estación de tierra en C# usa la librería csDronLink.
8. Cualquiera de las dos estaciones de tierra puede recibir el stream de video de dron y también el stream de video de la cámara integrada en el portátil.
9. MAVProxy permite a Mission Planner y a nuestras estaciones de tierra enviar comandos y recibir datos del dron a través de la radio de telemetría.
10. Un ejemplo de aplicación para ese escenario sería hacer volar el dron con la emisora sobre objetos de colores y cuando la estación de tierra detecta en el stream de video un objeto de un color determinado envía la orden de aterrizar a través del enlace de telemetría. El dron también puede aterrizarse pulsando un botón en cualquiera de las dos estaciones de tierra o incluso desde Mission Planner.

  <img width="600" height="350" alt="local_produccion" src="https://github.com/user-attachments/assets/5f6e6ce7-5832-4f53-89fc-4f2fe02430c9" />   

   
<br>
<br>

## Escenario local en simulación    
Caracterísiticas:   

1. En el portátil tenemos ejecutándose el SITL, que admite hasta tres aplicaciones conectadas simultáneamente (Mission Planner y nuestras dos estaciones de tierra).
2. La emisora de radio se simula mediante un Joystick. Las librerías DronLink y csDronLink tienen funciones que permiten enviar al dron valores de (Throttle, Yaw, Pitch y Roll) exactamente igual que enviaría la emisora de radio. Esos valores serían obtenidos por la estación de tierra leyendo los datos del Joystick, que está conectado por USB al portátil.
3. La cámara del dron se simula mediante una webcam extra conectada al portátil por USB.    
<img width="600" height="350" alt="local_simulation" src="https://github.com/user-attachments/assets/e80b56b0-22d6-415e-8904-cae9579136b0" />
 
<br>
<br>

## Escenario local con computación a bordo en producción    
Características:   

1. El dron tiene conectada a bordo una Raspberry Pi (RPi) con una cámara.
2. La RPi tiene un Access point WIFI al que puede conectarse el portátil.
3. El módulo Camera service captura el stream de video de la cámara.
4. El módulo Autopilot service usa DronLink para enviar ordenes al dron y recibir datos de telemetría.
5. La comunicación entre la estación de tierra (en Python o en C#) y los módulos abordo (Camera service y Autopilot service) puede hacerse utilizando una variedad de protocolos. Todos ellos necesitan algún módulo de soporte que no se muestra en la figura por simplicidad, pero que se describen más adelante.
6. Ahora el dron puede controlarse con la emisora, desde Mission Planner o la estación de tierra a través del enlace de telemetría o desde la estación de tierra a través del Access point con la intermediación del Autopilot service.
7. La estación de tierra puede recibir hasta 3 streams de video: el de la cámara del portátil, el de la cámara del dron y el de la cámara de la RPi.
8. Un ejemplo de aplicación sería volar el dron con la cámara de la RPi dirigida hacia el suelo y con la cámara del dron dirigida al frente.  En cuanto el Camera service detecte un objeto de color rojo en el stream de video de la cámara de la RPi indica al Autopilot Service que hay que aterrizar inmediatamente, sin que tenga que intervenir la estación de tierra. Si el objeto de color rojo lo detecta la estación de tierra en el stream de vídeo que llega de la cámara del dron, envía un comando de aterrizaje a través del enlace de telemetría. La estación de tierra también envía ese comando de aterrizaje si detecta una mano haciendo el signo de OK en el stream de video que viene de la webcam del portátil.

<img width="600" height="350" alt="local_onboard_produccion" src="https://github.com/user-attachments/assets/a1de50b5-272a-452c-ba1d-bdf1657e18b9" />

<br>
<br>
           

## Escenario local con computación a bordo en simulación    

Características:    

1. Todos los módulos (incluidos el Camera service y el Autopilot service) se ejecutan ahora en el portátil.
2. El protocolo de comunicación entre módulos que se use se ejecuta en modo “localhost”.
3. La cámara de la RPi se simula mediante una segunda webcam externa, conectada por USB.



<img width="600" height="400" alt="local_onboard_simulacion" src="https://github.com/user-attachments/assets/9f81c470-b86f-4d75-81d9-6d19d58865d2" />     

**Pregunta #1**: ¿Qué falta en el dibujo para que la simulación sea correcta y completa?    
<br>
<br>

## Escenario global en producción    

Características:    
 
1. Hay conexión a internet.
2. En el portátil se ejecuta el Camera service que ahora se encarga de recibir el stream de video de la cámara del dron y distribuirlo por internet (usando alguno de los protocolos previstos). 
3. En el portátil también se ejecuta el Autopilot service que recibe órdenes a través de internet y las envía al dron por el enlace de telemetría. También recibe los datos de telemetría y los envía por internet.
4. En un ordenador de sobremesa conectado a internet y que puede estar lejos del DroneLab se ejecuta la estación de tierra que recibe por internet el stream de video y los datos de telemetría y envía por internet las órdenes que indique el usuario. El ordenador puede tener su propia cámara web.
5. El portátil también puede tener ejecutándose Mission Planner, siempre que tengamos en marcha MAVProxy (esos elementos no aparecen en el esquema).
6. Un ejemplo de aplicación sería controlar el dron desde un despacho alejado del droneLab. El usuario está viendo en su ordenador de sobremesa el stream de video de la cámara del dron  y en cuanto vea algo extraño hace aterrizar al dron pulsando un botón o haciendo un gesto con las manos delante de la cámara conectada al ordenador. Naturalmente, alguien está en el DroneLab preparado para tomar el control con la emisora o para aterrizar mediante Mission Planner, en caso de emergencia.

<img width="600" height="350" alt="global_produccion" src="https://github.com/user-attachments/assets/65ffdbc3-05f8-45b5-bc3b-30aa5cc1aa50" />   
  
<br>
<br>
   
## Escenario global en simulación    

Caaracterísticas:   

 
1. Camera service, Autopilot service y SITL se ejecutan en el portátil, conectado a internet.
2. La comunicación con la estación de tierra del ordenador de sobre mesa, también conectada a internet, se realiza usando cualquiera de los protocolos disponibles.

<img width="600" height="350" alt="global_simulation" src="https://github.com/user-attachments/assets/59353184-b7f4-49b6-80ff-76c3014dd14d" />    

<br>
<br>

## Escenario global con computación a bordo en producción     

Características:   

1. La RPi, el portátil y el ordenador de sobremesa están conectados a internet.
2. La estación de tierra del ordenador de sobremesa puede controlar directamente el dron enviando comandos al Autopilot service. Además recibe directamente a través de internet el stream de vídeo de la cámara de la RPi. También recibe por internet el stream de video de la cámara del dron, que le envía la estación de tierra que se ejecuta en el portátil.
 
<img width="600" height="350" alt="global_onboard_produccion" src="https://github.com/user-attachments/assets/f07f721e-2f32-468d-aa99-bc7c6c553c3e" />     
 

<br>
<br>

## Escenario global con computación a bordo en simulación     

**Pregunta #2:** ¿Cuál sería el esquema?     

<br>
<br>
   

## Escenario global con web app en producción     

Características:     
 
1. Tenemos un servidor web con IP pública conectado a internet.
2. Cualquier dispositivo móvil con un navegador y conectado a internet puede conectarse a la página web en la que recibe el stream de video del dron.
3. La página web tiene botones para enviar órdenes al dron, a través del Autopilot service.
4. La web app debe usar HTTPS en el caso de que queramos controlar el dron usando datos de los sensores del móvil (por ejemplo, el micrófono, la cámara del móvil o su localización).

<img width="600" height="350" alt="global_webapp_produccion" src="https://github.com/user-attachments/assets/ea4b0611-7b8e-418d-a1cc-39feceb681ee" />     
<br>
<br>

## Escenario global con web app en simulación     

Características:    
 
1. En realidad en este escenario no se necesita internet.
2. El servidor web se ejecuta en el portátil.
3. El dispositivo móvil debe estar conectado a la misma LAN que el portátil para que el navegador pueda conectarse a la IP del portátil dentro de la LAN.

<img width="600" height="350" alt="global_webapp_simulacion" src="https://github.com/user-attachments/assets/0c445175-2170-4e63-8cc0-45b36d5e515f" />     
 
<br>
<br>

   
## Escenario global con web app y computación abordo, en producción y simulación     

   
**Pregunta #3**: ¿Cuáles serían los esquemas?     
   
**Pregunta #4**: ¿Cuál sería un ejemplo de aplicación interesante?    
<br>
<br> 

## Protocolos   

Veamos ahora el rol de diferentes protocolos de comunicación.

### HTTP y MQTT    

<img width="600" height="350" alt="HTTP_MQTT_1" src="https://github.com/user-attachments/assets/5f05d731-1a0f-4f5e-872f-1e04e7f0e99e" />     

1. El cliente web se conecta al servidor web y hace un GET de HTTP para recibir la página web.
2. Cuando pulsa botones se generan peticiones POST que pueden llevar información (por ejemplo, la altura del despegue).
3. Las peticiones las recibe el servidor web, que las envía al Autopilot service por MQTT, que usa el mecanismo de publicación-subscripción.
4. MQTT requiere de la intermediación de un bróker, que gestiona las suscripciones y las publicaciones. Existen brokers públicos y gratuitos.

<br>
<br>  

   <img width="600" height="350" alt="HTTP_MQTT_2" src="https://github.com/user-attachments/assets/b97e7f97-a488-44d9-ac9a-b7cd704ea49e" />
<br>
<br>   

5. El servidor web se suscribe a los datos de telemetría, que publica el Autopilot service periódicamente. El cliente web tiene que pedirle esos datos al servidor web mediante peticiones web de tipo GET, también periódicamente.

<br>
<br>  
  <img width="600" height="350" alt="HTTP_MQTT_3" src="https://github.com/user-attachments/assets/281583de-dee5-4bc0-bad9-74847981edac" />

6. El cliente web puede hacer las publicaciones y las suscripciones en el bróker directamente, de manera que la información no pasa por el servidor web. Solo se usa HTTP para obtener la página web (index.html).    

<br>
<br>

### Websockets     

 <img width="600" height="350" alt="websockets" src="https://github.com/user-attachments/assets/3ef838ff-8ef4-4731-b0ec-dae7caab6c92" />   
 

1. Las peticiones del cliente web al Autopilot service pueden enviarse mediante websocket, a través del servidor web. 
2. Tanto el cliente web como el Autopilot service se conectan al websocket que ofrece el servidor web, que simplemente reencamina de un lado al otro los mensajes que recibe. De esta manera se evita la necesidad de un bróker y además se consigue más rapidez, porque se evita la sobrecarga debida a la gestión de suscripciones y publicaciones.  

<br>
<br>

### WebRTC    

 
En el caso particular de la transmisión de vídeo un protocolo más adecuado es WebRTC, porque envía el stream de vídeo por UDP y no por TCP, tal y como ocurre en el caso de MQTT o Websockets. El protocolo TCP incurre en sobrecargas de trabajo debido a los mecanismos de control de flujo que implemente para garantizar que no se pierden datos durante la transmisión, cosa que es imprescindible si lo que se envían son comandos al dron, por ejemplo. El protocolo UDP es más ligero porque no incurre en esa sobrecarga, a costa de aceptar la pérdida de algunos datos. Cuando se transmite el stream de vídeo no es crítico perder algún frame de vez en cuando. Lo importante es que la transmisión sea fluida y sin retardos.    
<img width="600" height="350" alt="webRTC_1" src="https://github.com/user-attachments/assets/b95ad666-49e3-4565-bcd1-720058aa6527" />    

1. La comunicación se inicia con un proceso de señalización en el que el emisor y el receptor se intercambian información sobre su localización en internet.
2. El emisor envía una oferta y el receptor la acepta. Ese intercambio se realiza por websockets a través del servidor web.
3. La oferta y la aceptación contiene información sobre la localización de emisor y receptor en internet, de manera que con esa información es posible organizar ya el flujo UDP directo de uno a otro.
4. En otros escenarios en los que no hay servidor web sería necesario un servidor de señalización que haría simplemente de puente para reencaminar los mensajes de un lado al otro.
5. En el caso particular en el que emisor y receptor pertenecen a la misma LAN no es necesario el servidor de señalización porque cada uno es accesible directamente por el otro dentro de esa LAN y puede crearse un websocket que los comunique directamente para el intercambio de ofertas y aceptaciones.
<br>
<br>  
   
<img width="600" height="350" alt="webRTC_2" src="https://github.com/user-attachments/assets/44da2efb-84eb-4f1a-a85a-c5162abff91e" />     

   
6. En algunas ocasiones la información que contiene la oferta y la aceptación no es suficiente para establecer el flujo de emisor a receptor. En esos caso es necesario el apoyo de un servidor STUN que proporciona a emisor y receptor información sobre cómo pueden ser accedidos desde internet (a través de qué IP pública).
7.  Esa información, que se denominan candidatos (puede haber varios caminos de acceso para cada dispositivo), se incluye en ofertas y aceptaciones. Permite, ahora sí, establecer el flujo UDP entre emisor y receptor.
<br>
<br>  

 <img width="600" height="350" alt="webRTC_3" src="https://github.com/user-attachments/assets/8c085dbf-bbc4-42d1-8849-98843ac35cb8" />     

8.  En el caso de que emisor o receptor estén en redes con altos niveles de seguridad, es posible que ni siquiera la ayuda del servidor STUN sea suficiente para establecer el flujo UDP.
9.  En esos casos es necesario la intermediación de un servidor TURN, que también envía candidatos tanto al emisor como al receptor pero ahora para que el flujo UDP se encamine a través del propio servidor TURN, a costa, naturalmente, de un mayor retardo en la transmisión.

<br>
<br>

## El reto    

La imagen muestra la configuración de un escenario que incorpora muchos de los elementos presentados y que puede ponerse en funcionamiento en el DroneLab.    

<img width="1200" height="700" alt="reto" src="https://github.com/user-attachments/assets/4a438a95-25f0-4aa3-9a38-1f964bcaab8c" />.    

<img width="3913" height="2478" alt="Imagen1" src="https://github.com/user-attachments/assets/020b8e02-3ace-4f50-8edc-a0b929460509" />


1. Los tres portátiles están conectados a internet a través de la Wifi del droneLab.
2. En el portátil 1 tenemos en marcha MAVProxy que nos permite controlar en dron de forma directa desde la estación de tierra local (en Python), desde Mission Planner o desde el Autopilot service, que recibirá peticiones desde estaciones externas, a través de internet.
3. En ese portátil también está el Camera service que recibe el stream de vídeo del dron.
4. En el portátil 2 tenemos una segunda estación de tierra en Python, pero que actúa de forma global, enviando las órdenes a través de internet.
5. En ese portátil también tenemos el servidor web (que puede actuar también de servidor de señalización).
6. En el portátil 3 tenemos una tercera estación de tierra, en C#, que también actúa de forma global.
7. El usuario puede conectarse a la webapp (conociendo la IP del portátil 2) para recibir el stream de vídeo del dron y para enviar comandos pulsando botones o con su voz (en cuyo caso el servidor web debe usar HTTPs).
8. El sistema puede apoyarse en un bróker y un servidor TURN disponible en un servidor de campus, accesible a través de los responsables académicos.





