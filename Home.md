# Escapa como puedas 


![](https://github.com/aigora/twQ103_2122-escapa-como-puedas/blob/master/imagenes/logo.png)


"Escapa como puedas" es un juego con formato scape room, la historia esta ambienta, en cierta parte, en la situación actual que hemos vivido con el Covid-19. Para jugar a este scape room son necesarios dos equipos, dichos equipos podrán estar formados por el número de personas que deseemos. Estos dos equipos lucharan entre ellos, respondiendo una serie de preguntas y de esta manera acumulando el mayor número de puntos posibles, El ganador será el equipo que más puntos tenga y tendrá la opción de decidir el destino del mundo que no se revelara hasta la prueba final.


## Objetivos del trabajo

1. Poder formar dos equipos independientes y que en ambos equipos se puedan registrar los participantes del mismo.
2. Crear un juego interactivo y preguntas personalizadas para cada equipo.
3. Crear distintas opciones de juego para que los equipos puedan decidir en función de su evolución en el juego.
4. Tener distintos niveles de dificultad diferenciados con un sistema de puntos propio.
5. Que mantenga a los jugadores entretenidos y los haga pensar en todo momento.

## Funciones del programa

Como usuario de nuestro juego podrá realizar distintas funciones:
* Registrase como equipo 
    * Registrarse como miembro del equipo.

* Consultar las instrucciones de juego.

* Jugar una partida contra otro equipo. 

* Posibilidad de salir del juego.

## Instrucciones de juego 

El juego consta de tres niveles de dificultad: fácil, medio y difícil. Aparte tenemos las pruebas finales y como añadido unas preguntas comodín que permitirán a los equipos ganar más puntos o arriesgarse a perderlos.

#### Nivel Fácil

En el nivel fácil hay dos preguntas para cada equipo y el sistema de puntación es diferente dependiendo del tipo de pregunta.
Si es una pregunta con opciones de este nivel únicamente tenemos una oportunidad para responder, si respondemos correctamente sumaremos 5ptos.


![](https://github.com/aigora/twQ103_2122-escapa-como-puedas/blob/master/imagenes/preguntaOPCION.png)



Si se trata de una pregunta en la cual no tenemos opciones de respuesta el equipo dispone de 5 intentos para acertarla los puntos máximos que se pueden obtener son 5ptos, por cada intento se restara 1pto.


![](https://github.com/aigora/twQ103_2122-escapa-como-puedas/blob/master/imagenes/pregunta%20f%C3%A1cil.png)



Una vez superadas las dos preguntas por equipo del nivel fácil pasamos al siguiente nivel de dificultad.


#### Nivel Medio

En el nivel medio cambiamos el formato de puntuación y el de las preguntas, únicamente encontramos una pregunta para cada equipo, sin opciones, y tenemos dos intentos para responder. Podemos sumar un máximo de 8ptos y si fallamos se restaran 3ptos.

![](https://github.com/aigora/twQ103_2122-escapa-como-puedas/blob/master/imagenes/pregunta%20nivel%20medio.png)


#### Nivel Difícil

En este nivel se repite el formato de pregunta y el de puntuación del nivel medio. La diferencia esta obviamente en la dificultad y en que ambas preguntas respondemos con una cadena de texto por lo que cambia la programación y damos paso al uso de funciones que explicaremos en los siguientes apartados.

![](https://github.com/aigora/twQ103_2122-escapa-como-puedas/blob/master/imagenes/pregunta%20nivel%20dificil%C3%A7.png)

### Extras 

* COMODÍN 

  Una vez hemos superado los tres niveles tenemos la opción de contestar una pregunta comodín donde se podrán ganar 3ptos o perder 3ptos. Es totalmente opcional y cada equipo puede decidir si quiere arriesgarse o no. La programación de esta opción es la siguiente:

![](https://github.com/aigora/twQ103_2122-escapa-como-puedas/blob/master/imagenes/comodin.png)

* PREGUNTAS FINALES 

  Hay una pregunta final para cada equipo con un valor de 15ptos que consiste en resolver un texto encriptado. Tenemos dos intentos si respondemos en el primer intento obtendremos la puntuación completa si no se restaran 5ptos por intento.


## Recuento final de puntos


Una vez hemos superado todos los niveles y el duelo final llegamos a una pantalla final donde se realiza un recuento de los puntos de ambos equipos. En este momento se anuncia el equipo ganador y se le presentan dos opciones sobre el final del mundo.

* Situación en caso de empate 

  Si se diera la situación de que ambos equipos tuvieran el mismo número de puntos y por lo tanto estuvieran empatados. Hemos creado un desempate a           través de un juego de piedra, papel, tijera donde dos jugadores de ambos equipos se enfrentan por la victoria final.

![](https://github.com/aigora/twQ103_2122-escapa-como-puedas/blob/master/imagenes/piedra%2C%20papel%2C%20tijera.png)



## Programación 


En este apartado vamos a comentar tres aspectos de la programación que son: las estructuras, los ficheros y  las funciones utilizadas.

*Estructuras*

![](https://github.com/aigora/twQ103_2122-escapa-como-puedas/blob/master/imagenes/estructuras.png)

Utilizamos dos estructuras para el registro y la formación de los equipos. Aparte tenemos una estructura con todas las repuestas y otra de puntos para facilitar el recuento en cada pregunta.



*Funciones*

Hemos utilizado funciones para las preguntas que se contestan con cadenas de caracteres y de esta manera comparar la repuesta del jugador con la respuesta correcta. 

![](https://github.com/aigora/twQ103_2122-escapa-como-puedas/blob/master/imagenes/funciones.png)


*Ficheros*

El uso de ficheros esta aplicado a las instrucciones de juego en el propio menú y a los enunciados de distintas preguntas para que de esta manera ahorrar líneas de código y que quede más estructurado y limpio.

![](https://github.com/aigora/twQ103_2122-escapa-como-puedas/blob/master/imagenes/ficheros.png)






























 

