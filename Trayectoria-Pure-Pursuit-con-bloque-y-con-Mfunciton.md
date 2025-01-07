# Bloque Pursuit
![Pure Pursuit con Orientación](https://github.com/user-attachments/assets/11d55b71-1539-4711-b200-ca8c7967805f) <br /> <br />
Tras la trayectoria hecha con stateflow y con control de orientación, vamos a implementar el bloque Pure Pursuit que nos da la librería Robotics System Toolbox. Este bloque nos permite realizar una trayectoria dándole una matriz de dos columnas (posición en x, posición en y) y realimentado la pose del robot estimada mediante la odometría. Además, en este bloque debemos configurar parámetros como el lookahead (distancia más adelante en la que se fija para realizar los cálculos), la velocidad linear deseada y la máxima velocidad angular que deseas.  <br /> <br />
![image](https://github.com/user-attachments/assets/79db3bbd-bac9-4f6a-b125-d74622da2dcc) <br /> <br />
Se realizó esta configuración para el bloque, aunque se probó con distintos valores para el lookahead: <br /> <br />
![image](https://github.com/user-attachments/assets/0a083116-d5e6-4971-9509-493aae977156) <br />
LA: 0.1 <br /> <br />
![Resultado Pure Pursuit con Orientación](https://github.com/user-attachments/assets/487e4c00-3c71-46dc-9aa9-11bc0fcf010b) <br />
LA: 0.3 <br /> <br />
El resultado obtenido es bastante pésimo usando la opción de la orientación del bloque, a pesar de usar el control establecido en el apartado anterior. 
De hecho, probando a usar sencillamente la salida del bloque, sin pasarla por el control de orientación, queda de la siguiente forma: <br /> <br />
![image](https://github.com/user-attachments/assets/bb720198-7cd6-4f6d-8e0e-35a8f6aa667e) <br /> <br />
Vemos que sin pasar por el control de orientación, obtenemos una salida más cercana a la deseada, aunque igualmente sigue siendo mala debido a la cantidad de oscilaciones que tiene y el error en las coordenadas x e y. <br />
Ante esta situación, se realizará el control de la trayectoria mediante la velocidad angular:
![Pure Pursuit con W](https://github.com/user-attachments/assets/63184f97-afe3-4076-a445-c08920a1b8f6)
![Resultado Pure Pursuit con W](https://github.com/user-attachments/assets/3bb60482-5427-4013-8a60-5e990d9287f3) <br /> <br />
El resultado obtenido en simulación con este método es medianamente aceptable, por ello, la implementación en el hardware queda así:

https://github.com/user-attachments/assets/06899c3d-66dc-4e80-b7d9-679a85de595e

El primer giro y el tercero los realiza de forma adecuada, el problema ocurre en el segundo giro en el cuál gira demasiado y tiene que volver hacia atrás. Prácticamente hace que el segundo giro continuo al tercero. Además, no era capaz de realizar el cuarto y el quinto giro ya que se desviaba demasiado. <br /> <br />
# Trayectoria MFunction
Finalmente, pasamos con el último método de trayectorias antes de implementar la evitación de obstáculos: <br /> <br />
![Modelo Mfunction](https://github.com/user-attachments/assets/75f7b251-e3dd-4229-bbec-8f6d83b21eee) <br /> <br />
Este método intenta replicar el funcionamiento del bloque Pure Pursuit con orientación mediante código, para ello, usaremos una Matlab Function. El código es el siguiente: <br /> <br />
![Código Mfunction](https://github.com/user-attachments/assets/d63eb15f-a2a5-48e5-8734-426f1455e8c3) <br /> <br />
El resultado de la simulación es el siguiente: <br /> <br />
![Trayectoria Mfunction](https://github.com/user-attachments/assets/4ff234b5-5c27-406f-b540-d89801ac0ae6)
Es un resultado es bastante sorprendente viendo el funcionamiento que tenía el bloque pure pursuit con control de orientación. La trayectoria es bastante precisa, quitando que tiene una pequeña sobre oscilación en los giros. Además, también presenta el problema del final de la trayectoria del bloque. El resultado de la implementación queda de la siguiente forma:
  



https://github.com/user-attachments/assets/2eaf68e9-13cb-4b8c-88e5-07774bcecb3e

