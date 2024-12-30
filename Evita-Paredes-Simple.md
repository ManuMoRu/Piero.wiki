# Navegación Reactiva Básica en Simulink:
En esta página veremos las características a llevar a cabo en simulink y en nuestro Piero para poder realizar un mecanismo básico de evitación de paredes. Para poder llevar a cabo este modelo, son necesarios 3 subprogramas que veremos a continuación:
1. Subsistema de Control de los Motores: <br /> <br />
![Imagen_Sub_Motores](https://github.com/user-attachments/assets/20a4ee16-19c7-4d05-b1ff-04eec1c9c805) <br /> <br />
Este subsistema permite el funcionamiento adecuado de los motores. Los pines de salida que vemos, se conectan al driver LN del motor. Vemos que los pines 8 y 13 son los Enables de cada motor, por lo que se activará siempre que le llegue un valor diferente de 0 (permitiendo que el resto de pines de entrada del LN sean considerados, si el Ena estuviera apagado, no se movería aunque mandáramos valores por el resto de pines). <br /> <br />
Los pines 9 y 11 se encargan de alimentar los pines del motor cuando se trate de un valor positivo. Para lograrlo usamos un bloque de simulink que nos permite pasar solo los valores de 0 a 255 (se trata de una señal PWM). <br /> <br />
Sin embargo, cuando queramos ir marcha atrás (para hacer que un motor DC cambie el sentido de giro debemos solamente de invertir la corriente de los polos, es decir, la patilla que usábamos como positivo, ahora la usamos como negativo y la que usábamos como negativa, ahora la usamos como positiva) usaremos los pines 10 y 12. Como en los pines positivos, se filtra mediante un bloque que solo entren los valores negativos desde 0 a -255. Además, como a un motor DC no se le dan valores negativos, tenemos un bloque que hace que el valor que ha pasado negativo se convierta en positivo, dejándolo totalmente preparado para que sea introducido en el motor. <br /> <br />
2. Subsistema de Leds: <br /> <br />
![Imagen_Subs_Leds](https://github.com/user-attachments/assets/73f58ed5-cb3a-40c2-8a74-f6108cefdce6) <br /> <br />
Este subsistema nos permite conocer el estado de los SONAR. Existen 4 estados, cada estado lo asociamos a un color. <br />
&emsp;a) Color Verde: indica que ambos sonar marcan una distancia mayor a 30 (este valor es  variable pero para mi robot es adecuado), significando que ambos están libres de ocupación. <br />
&emsp;b) Color Azul: indica que el SONAR derecho está detectando un objeto a menos de 30 cm, indicando que no está libre de ocupación y que habrá que realizar un giro a la izquierda. <br />
&emsp;c) Color Rojo Permanente: indica que el SONAR izquierdo está detectando un objeto a menos de 30 cm, indicando que no libre de ocupación y que habrá que realizar un giro a la derecha. <br />
&emsp;d) Color Rojo Parpadeante: indica que ambos SONAR están detectando un objeto a menos de 30 cm. 

3. Susbistema de Lógica Evita Paredes: <br /> <br />
![Imagen_Subs_Logica](https://github.com/user-attachments/assets/e647bf35-3257-45f0-b613-03c799f0f02d) <br /> <br />
En este subsistema se elabora el comportamiento del robot en cada situación según la distancia que marquen los SONAR. Se realiza la lógica mediante dos comparadores, varios bloques de switch y puertas AND. Los dos comparadores ponen un 1 a la salida siempre que tengan una distancia mayor a 30 cm. En caso de que ambos comparadores estén a 1, se manda un 128 a ambas ruedas, sim embargo, si uno de los dos comparadores está a 0, un switch cambia su selección y en lugar de 128 en ambas ruedas, mete 60 en cada una y con signo contrario dependiendo de hacia donde se deba realizar el giro. <br /> <br />

Para conocer hacia que lado hay que girar, el programa analiza mediante un comparador a los datos del SONAR izquierdo de manera que, si el último comparador está marcando que un 0 (debemos girar) pero el comparador del SONAR izquierdo esta a 1, significa que entonces el obstáculo está por la derecha (distancia <=30 ->0). Finalmente, si el robot detecta una distancia menor de 30 cm por ambos lados, todos los datos de los comparadores estarán a 0 y el robot girará hacia la  derecha. 

4. Creación del Modelo completo: <br /> <br />
![Imagen_Modelo](https://github.com/user-attachments/assets/86e12c81-e410-4af4-abd6-8c25cf044881) <br /> <br /> 
Para realizar el modelo funcional, a los 3 subsistemas comentados anteriormente, hemos añadido las entradas analógicas a las que hemos conectado la salida de los SONAR. Estos pines nos dan un valor en mV por lo que debemos aplicarle una ganancia para obtener su valor en cm. El valor elegido es de 300/1024. Una vez obtenido estos valores, se llevan a el subsistema led y al de la lógica evita paredes, el cual da los comandos de velocidad necesarios que ejecutará el subsistema de los motores. <br /> <br />
5. Demostración del funcionamiento: <br /> <br /> 

https://github.com/user-attachments/assets/48aca0f8-2f97-4c9a-a972-2ffb7836972b

<br /> En este vídeo, aún no tenía el led por lo que no use el subsistema led, además, tampoco tenía los sensores SONAR adecuados ya que en el momento del vídeo tenía los HC-SR04. Muestra un funcionamiento bastante correcto durante todo el vídeo quitando ese instante al final en el que la rueda roza un poco con la roda pies, pero que aún así, es capaz de sobreponerse a ello. 

https://github.com/user-attachments/assets/4456f1a1-61f3-4362-a520-07465dd4de8a

<br />En este vídeo mas reciente, ya si contamos con el led, usando en esta demostración todos los subsistemas mencionados. Además, en este vídeo ya se usan los SONAR US-016 en lugar de los HC-SR04. Podemos ver el funcionamiento esperado para la programación establecida hasta este momento.



 




