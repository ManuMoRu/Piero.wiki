# Navegación Reactiva Básica en Simulink:
En esta página veremos las características a llevar a cabo en simulink y en nuestro Piero para poder realizar un mecanismo básico de evitación de paredes. Para poder llevar a cabo este modelo, son necesarios 3 subprogramas que veremos a continuación:
1. Subsistema de Control de los Motores: <br /> <br />
![Imagen_Sub_Motores](https://github.com/user-attachments/assets/20a4ee16-19c7-4d05-b1ff-04eec1c9c805) <br /> <br />
Este subsistema permite el funcionamiento adecuado de los motores. Los pines de salida que vemos, se conectan al driver LN del motor. Vemos que los pines 8 y 13 son los Enables de cada motor, por lo que se activará siempre que le llegue un valor diferente de 0 (permitiendo que el resto de pines de entrada del LN sean considerados, si el Ena estuviera apagado, no se movería aunque mandáramos valores por el resto de pines). <br />
Los pines 9 y 11 se encargan de alimentar los pines del motor cuando se trate de un valor positivo. Para lograrlo usamos un bloque de simulink que nos permite pasar solo los valores de 0 a 255 (se trata de una señal PWM). <br />
Sin embargo, cuando queramos ir marcha atrás (para hacer que un motor DC cambie el sentido de giro debemos solamente de invertir la corriente de los polos, es decir, la patilla que usábamos como positivo, ahora la usamos como negativo y la que usábamos como negativa, ahora la usamos como positiva) usaremos los pines 10 y 12. Como en los pines positivos, se filtra mediante un bloque que solo entren los valores negativos desde 0 a -255. Además, como a un motor DC no se le dan valores negativos, tenemos un bloque que hace que el valor que ha pasado negativo se convierta en positivo, dejándolo totalmente preparado para que sea introducido en el motor. <br /> <br />
2. Subsistema de Leds: <br /> <br />
![Imagen_Subs_Leds](https://github.com/user-attachments/assets/73f58ed5-cb3a-40c2-8a74-f6108cefdce6) <br /> <br />
Este subsistema nos permite conocer el estado de los SONAR. Existen 4 estados, cada estado lo asociamos a un color. <br />
> Color Verde: indica que ambos sonar marcan una distancia mayor a 30 (este valor es  variable pero para mi robot es adecuado), significando que ambos están libres de ocupación. <br />
> Color Azul: indica que el SONAR derecho está detectando un objeto a menos de 30 cm, indicando que esta no está libre de ocupación y que habrá que realizar un giro a la izquierda. <br />
> 


3. Susbistema de Lógica Evita Paredes: <br /> <br />
![Imagen_Subs_Logica](https://github.com/user-attachments/assets/e647bf35-3257-45f0-b613-03c799f0f02d)
4. Creación del Modelo completo: <br /> <br />
![Imagen_Modelo](https://github.com/user-attachments/assets/86e12c81-e410-4af4-abd6-8c25cf044881) <br /> <br /> 
5. Demostración del funcionamiento: <br /> <br /> 

https://github.com/user-attachments/assets/48aca0f8-2f97-4c9a-a972-2ffb7836972b

<br /> En este vídeo, aún no tenía el led por lo que no use el subsistema led, además, tampoco tenía los sensores SONAR adecuados ya que en el momento del vídeo tenía los HC-SR04. Muestra un funcionamiento bastante correcto durante todo el vídeo quitando ese instante al final en el que la rueda roza un poco con la roda pies, pero que aún así, es capaz de sobreponerse a ello. 

https://github.com/user-attachments/assets/4456f1a1-61f3-4362-a520-07465dd4de8a

<br />En este vídeo mas reciente, ya si contamos con el led, usando en esta demostración todos los subsistemas mencionados. Además, en este vídeo ya se usan los SONAR US-016 en lugar de los HC-SR04. Podemos ver el funcionamiento esperado para la programación establecida hasta este momento.



 




