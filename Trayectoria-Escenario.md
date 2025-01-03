# Modelo Cinemático con control de Velocidad Angular
Para comenzar, debemos de presentar el modelo que usaremos para que nuestro robot pueda ser controlado según a nuestra voluntad. El esquema es le siguiente: <br />  
![Imagen Control Vehículo](https://github.com/user-attachments/assets/45426349-f143-4208-953f-f300ec6fe977) <br /> <br />
En un primer instante hemos puesto como entrada unos valores constantes para la velocidad lineal y angular, más tarde, colocaremos distintos métodos para 
poder realizar nuestras trayectorias, pero todas ellas tendrán como base este modelo. Comencemos con la descripción de las distintas partes: <br /> <br />
![imagen MCI](https://github.com/user-attachments/assets/c02ca8f0-71e2-47b9-a62e-71205e1aed36) <br /> <br />
Este bloque es el modelo cinemático inverso, nos permite transformar la consigna de velocidad angular y velocidad lineal (velocidades cartesianas) en cada una de las velocidades articulares que le tenemos que dar a cada rueda de nuestro PIERO mediante el método del Jacobiano. Estas velocidades serán introducidas al bloque PieroControlado el cual se encarga del control como se ha comentado en páginas anteriores. <br /> <br />
![Imagen MCD](https://github.com/user-attachments/assets/7c3e3111-d52b-4375-be5b-3c7e8351f904) <br /> <br />
Además, tras salir del bloque de Simulink PieroControlado, las velocidades medidas por los encoders en cada rueda se mandan al bloque del modelo cinemático directo. Esta bloque se encarga de transformar estas velocidades articulares en velocidades cartesianas con el fin de que puedan introducirse al bloque odometría. Para que el modelo funcione, hemos establecido una constante llamada "d", que se refiere a la distancia entre ambas ruedas de nuestor robots en metros. Se declara de la siguiente manera en nuestro modelo. <br /> <br />
![Imagen Variable d](https://github.com/user-attachments/assets/3244dbf7-97a6-4ee8-8379-f2b8acd4685a) <br /> <br />
![Imagen Odometría](https://github.com/user-attachments/assets/63fac62b-681d-429d-a780-7350b2c588c6) <br /> <br />
El bloque odrometría se encarga de convertir las velodicades cartesianas que llegan desde los encoders en la posición x,y, además de su orientación. Esto nos permite realizar una estimación de la posición donde se encuentra el robot en el mundo real según se haya desplazado. La formula que usamos es la siguiente (obtenida de las diapositivas de cinemática diferencial del campus virtual): <br /> <br />
![imagen fórmula](https://github.com/user-attachments/assets/56894a7b-0294-49a7-9bb1-cb97c834814f) <br /> <br />
Como vemos en el bloque se simulink, se ha introducido un integrados para convertir las velocidades cartesianas en posición y orientación. Después de la explicación dada, veamos las demostraciones implementadas en nuestro robot real. Primeramente, mostraremos la respuesta ante la consigna mostrada en la primera figura de esta página. <br />



https://github.com/user-attachments/assets/0e2b853a-c042-41aa-8caa-0eae7ec17f4d

<br /> <br />
Podemos ver que realiza un buen desempeño para la tarea que se exige. Visto esto, podemos pasar a realizar la trayectoria con escenario: <br /> <br />
![Imagen Trayectoria con Scenario](https://github.com/user-attachments/assets/9f2c568d-fa41-4f8c-bf6f-7d27305187a4) <br /> <br />
La configuración del bloque signal editor realizada para cumplir con la trayectoria es: <br /> <br />
<img src="https://github.com/user-attachments/assets/2a25f036-5415-431b-b677-d5ffc09b065b" alt="Escenario V" width="600">
<img src="https://github.com/user-attachments/assets/67536101-1e32-4296-9aa7-c0fa4db72a3b" alt="Escenario w" width="600"> <br /> <br />
Vemos que el robot avanza a una velocidad de 0.2 m/s menos en los momentos en los que se gira. Para saber el tiempo que tiene que estar avanzando he calculado el número de baldosas (cada una de 40 cm) que quiero que haga mi trayectoria y lo he dividido por esa velocidad. En cuanto a los giros he establecido una velocidad angular de pi/4 para que el robot gire 90º en dos segundos. La trayectoria en este caso consta de 5 giros. La puesta en escena queda de la siguiente forma: <br /> <br />


 

![Imagen Diagrama de Estados VyW](https://github.com/user-attachments/assets/a03951f8-fd39-4967-9533-8de03d6dbeb4)
![Imagen Modelo Completo Con StateFlow](https://github.com/user-attachments/assets/1f72c92e-cc1d-4a70-b453-fc759f406d17)
![Imagen Test Para PD orientacion](https://github.com/user-attachments/assets/41c24970-c953-4534-9d68-d0468bf2e59b)
![Resultado PD ante consigna pi/2](https://github.com/user-attachments/assets/1e4dcea5-1b0b-4047-a15b-3d2d6e6836f5)
![Pure Pursuit con Orientación](https://github.com/user-attachments/assets/11d55b71-1539-4711-b200-ca8c7967805f)
![Resultado Pure Pursuit con Orientación](https://github.com/user-attachments/assets/487e4c00-3c71-46dc-9aa9-11bc0fcf010b)
![Pure Pursuit con W](https://github.com/user-attachments/assets/63184f97-afe3-4076-a445-c08920a1b8f6)
![Resultado Pure Pursuit con W](https://github.com/user-attachments/assets/3bb60482-5427-4013-8a60-5e990d9287f3)










