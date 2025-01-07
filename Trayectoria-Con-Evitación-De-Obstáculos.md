Finalmente, presentamos el modelo final: <br /> <br />
![imagen Modelo](https://github.com/user-attachments/assets/ac3d9a6a-d5c0-44af-ba37-f0cc50b74075) <br /> <br />
Se ha introducido el bloque de Pure Pursuit con control de velocidad para realizar la parte de la trayectoria ya que presenta un control de los giros más suave que con el control de la orientación. Para controlar la evitación de obstáculos se ha realizado el siguiente diagrama de estados: <br /> <br />
![imagen SF](https://github.com/user-attachments/assets/a5301c89-2fb3-4322-89c1-c0447da8f70c)
<br /> <br />
Consta de 4 estados:
1. Estado sin obstáculos, pone la salida control a 0 para que el switch exterior coja el camino para seguir la trayectoria. <br />
2. Estado con obstáculos por la izquierda (se accede cuando se detecta desde el estado anterior que hay un obstáculo por la izquierda). Ponemos el control a 1 para que el switch elija el camino adecuado, además, reducimos la velocidad lineal a 0.1 y ponemos una velocidad angular de -pi/4, realizando un giro a la derecha que nos permitirá esquivar el objeto. Si ha pasado un segundo y no se ha detectado un obstáculo por la derecha a menos de 30 cm, volveremos al estado 1, por el contario, si detectamos un objeto por la derecha, significará que tenemos un objeto de frente y entraremos en el estado 4.
3. Estado con obstáculo por la derecha, tiene el mismo funcionamiento que el estado 2 pero realizando un giro hacia la izquierda con una velocidad angular de pi/4. <br /> 
4. Obstáculo de frente: solo se entrará a este estado en caso de que se haya detectado una distancia menor de 30 por ambos lados. Este estado detiene completamente el robot y realiza un giro con una velocidad angular mayor (pi/2) a los otros estados debido a que está completamente parado, además pone la salida de control a 1. Una vez pasen 1.5 segundos sale de este estado y vuelve al estado 1, donde se reinicia el proceso de trabajo del robot para evitar colisiones. <br /> 
Para poder medir la distancia se ha usado el siguiente modelo para los Sonar: <br /> <br />
![imagen Sensores](https://github.com/user-attachments/assets/6c9b3aee-98ec-4397-a2e5-8e4d4af38137) <br /> <br />
Se trata de un modelo simple visto anteriormente donde usamos las entradas analógicas por donde recibimos el voltaje de los Sonar según la distancia que midan y se pasan a centímetros mediante la ganancia. Además se ha añadido un bloque para que la frecuencia de muestreo se adecue al del resto del sistema debido a que los sonar tienen un sample time más alto. <br />
Evidentemente, no tiene sentido realizar la simulación ya que la distancia que miden los sonar sería 0 ya que no están interactuando desde la simulación de simulink y la trayectoria que haría el robot es una especie de elipse. La implementación hardware queda:

https://github.com/user-attachments/assets/dec280f5-3290-4146-8723-7b270e8d0824



 



https://github.com/user-attachments/assets/e5f9172c-562e-4dd8-98a7-49b855905ff4





https://github.com/user-attachments/assets/2fe7d0c4-e4a4-455b-8eb2-6d5470b73e54

Estos son varios ejemplos de mi trayectoria evita obstáculos, en las cuales se han añadido o se han quitado objetos para analizar su comportamiento. En los casos en los que no había tantos obstáculos llega a los puntos marcados en la trayectoria y en los casos en los que hay más, es lo suficientemente eficiente para poder llegar al destino. Por tanto, y en conclusión, creo que desempeña un trabajo correcto para la labor que tenía como objetivo final ya que, además de ser capaz de salir por una habitación evitando obstáculos, es capaz de entrar a otra realizando numerosos giros por el camino.