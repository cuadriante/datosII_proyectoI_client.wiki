## ServerListener 
Algoritmo de `listening` utilizado para esperar mensajes provenientes de los clientes. CUando llega un mensaje, revisa sus contenidos y toma distintas acciones. Funciona mediante un socket conectado al puerto `4050` y ip local. 
## Client 
Algoritmo de listening utilizado para esperar mensajes provenientes del server. Se inicializa cuando se crea el `GameWindow`. Se conecta al puerto `4050` y ip local. 
## Client GameLoop 
El `GameLoop` en el cliente se utiliza para realizar las acciones necesarias para la visualizacion del juego en la pantalla. Se encarga de recibir los mensajes provenientes del `server` mediante la clase `Command` y traducirlos en acciones visibles en el `GameWindow`. 
![ClientGameLoop](https://github.com/cuadriante/datosII_proyectoI_client/blob/master/Wiki/GameLoopExampleCLient.jpeg)
## Server GameLoop 
EL `GameLoop` en el server se encarga de actualizar la posicion de la bola cada cierta cantidad de milisegundos, ademas de revisar si ha intersecado con bloques, los limites de la ventana de juego o la barra del jugador. 

## GameModeSettings 
![GameLoopServer](https://github.com/cuadriante/datosII_proyectoI_client/blob/master/Wiki/GameLoopExampleServer.jpeg)