Tras haber visto el resultado de la trayectoria con el signal editor vamos a realizar esta misma trayectoria pero usando diagramas de estado, gracias al paquete stateflow y al curso realizado durante el cuatrimestre para aprender a usar esta herramienta. La trayectoria resultante es la siguiente: <br /> <br />
![Imagen Diagrama de Estados VyW](https://github.com/user-attachments/assets/a03951f8-fd39-4967-9533-8de03d6dbeb4)
<br /> <br />
Como vemos, la principal diferencia con el caso anterior es que, en lugar de usar el tiempo para saber a que velocidad cartesiana tenemos que estar en cada momento, usaremos la pose que nos realimenta según las mediciones de los encoders (en el caso anterior estos datos se usaban para representar la gráfica en simulación pero no se usaban con el robot ya que, como hemos dicho, el singal editor no lo necesitaba). El esquema que usaremos será el siguiente: <br /> <br />
![Imagen Modelo Completo Con StateFlow](https://github.com/user-attachments/assets/1f72c92e-cc1d-4a70-b453-fc759f406d17) <br /> <br />
Como se puede apreciar, es el mismo modelo que el caso anterior pero sustituyendo el signal editor por el bloque stateflow, que alberga la trayectoria mostrada anteriormente. Como este método es poco preciso, vamos a realizar un control de orientación con la ayuda del mencionado stateflow. <br />
En primer lugar, debemos de configurar nuestro controlador, para ello, usaremos una consigna pi/2 para el ajuste: <br /> <br />
![Imagen Test Para PD orientacion](https://github.com/user-attachments/assets/41c24970-c953-4534-9d68-d0468bf2e59b) <br /> <br />
En velocidad lineal situamos un bloque de constante 0 y un bloque de scope para representar como actúa la el controlador para un consigna escalón de pi/2. En el tiempo de simulación usé 4s, más que suficientes para quela planta alcance el régimen estacionario. El ajuste fue el siguiente: <br /> <br />
<img src="https://github.com/user-attachments/assets/422b7266-687f-4242-bc73-7274b41d6103" alt="Parametros PD" width="600">
<img src="https://github.com/user-attachments/assets/69541dc2-39a9-4fe8-b41a-7634927f5fd2" alt="Comportamiento PD" width="600"> <br /> <br />
Nota: En la figura de la derecha la columna que representa nuestro comportamiento es la derecha, correspondiente a block, la otra columna está generada por los parámetros que te da aleatorios al abrir el bloque, pero no han sido implantados evidentemente en el modelo. <br />
En nuestro caso, hemos usado un PD debido a que no se hacía muy lento usando un controlador tipo P. Además, el efecto derivativo, aunque es pequeño, nos ayuda a hacer la planta mas rápida y nos corrige el régimen transitorio. El resultado al simular es el siguiente: <br /> <br />
![Resultado PD ante consigna pi/2](https://github.com/user-attachments/assets/1e4dcea5-1b0b-4047-a15b-3d2d6e6836f5) <br /> <br />
La planta alcanza los 90 grados sobre los 2 segundos sin sobreoscilar. <br /> <br />

![Pure Pursuit con Orientación](https://github.com/user-attachments/assets/11d55b71-1539-4711-b200-ca8c7967805f)
![Resultado Pure Pursuit con Orientación](https://github.com/user-attachments/assets/487e4c00-3c71-46dc-9aa9-11bc0fcf010b)
![Pure Pursuit con W](https://github.com/user-attachments/assets/63184f97-afe3-4076-a445-c08920a1b8f6)
![Resultado Pure Pursuit con W](https://github.com/user-attachments/assets/3bb60482-5427-4013-8a60-5e990d9287f3)
![Modelo Mfunction](https://github.com/user-attachments/assets/75f7b251-e3dd-4229-bbec-8f6d83b21eee)
![Código Mfunction](https://github.com/user-attachments/assets/d63eb15f-a2a5-48e5-8734-426f1455e8c3)
![Trayectoria Mfunction](https://github.com/user-attachments/assets/4ff234b5-5c27-406f-b540-d89801ac0ae6)
