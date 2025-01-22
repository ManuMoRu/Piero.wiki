# Simulación Pulso
Igual que para el bucle abierto, necesitaremos un modelo que nos permita obtener el comportamiento de los motores ante una entrada pulso: <br  /> <br />
![Imagen pulso](https://github.com/user-attachments/assets/fc404f13-ce5f-47ff-967a-651f5c40853f) <br /> <br />
Se he usado el bloque signal editor, el mismo que nos permitió la entrada en rampa, pero se ha quitado el interpolate data ya que no es necesario en este caso. El modelo es el siguiente: <br /> <br />
![Imagen Modelo PulsoMotores](https://github.com/user-attachments/assets/00e03f75-bfdc-4327-b024-b262ef33cb04) <br /> <br />
Vemos que el el mismo que el modelo RampaMotores mostrado en [Control en Bucle Abierto](https://github.com/ManuMoRu/Piero/wiki/Control-Bucle-Abierto) pero sustituyendo el tipo de señal como hemos comentado. 
# Control en Bucle Cerrado:
El modelo que usaremos será el siguiente: <br /> <br />
![Modelo BC](https://github.com/user-attachments/assets/e6ccc999-f240-4047-bcd5-2adfed6e7ae1) <br /> <br />
Se trata de un bucle cerrado típico de control, con su bloque de planta y su bloque de controlador, por ello, dividamos la explicación en estos dos bloques:
### Planta del Sistema: Piero
![Imagen Subsistema Piero](https://github.com/user-attachments/assets/644e5a9b-3f68-4a95-a5b4-9bb5c5f77892) <br /> <br />
Tenemos dos opciones de planta, una será activada durante la simulación y otra para el hardware. Esta elección se permite con el variant source configurado de la siguiente manera: <br /> <br />
![Imagen configuración variant source](https://github.com/user-attachments/assets/9f706ecf-f669-44ca-b39c-dab39badd8ff) <br /> <br />
Funciona de manera que el bloque seleccionará la entrada 1 en caso de que se simule (empleando el bloque de PieroModel) y la entrada 2 (Sub_PieroHW) cuando se genere el código para implementarlo en hardware. El bloque del camino dos, lo hemos comentado con el bucle abierto pero veamos el bloque del camino 1, el cual si es nuevo. <br /> <br />
![image](https://github.com/user-attachments/assets/d4a0477b-dc2d-4d54-a3ce-5b37bb687fe0) <br /> <br />
Este bloque solo contiene la función de transferencia de cada rueda que hemos realizado para nuestro modelo. Para realizar la función de transferencia hemos usado la extensión system identification con la ayuda de los datos obtenidos del modelo pulsomotor y que guardamos en un workspace. La configuración es la siguiente: <br /> <br />
![image](https://github.com/user-attachments/assets/2a8d67a6-0cce-4e40-b27c-cb5677b9db29) <br /> <br />
Introducimos los datos, la entrada es el PWM y la salida es la columna velocidad según la rueda que estemos tratando. Luego, recortamos estas señales para quedarnos con un único pulso de los dos (mediante un "preprocess-->Selec range"): <br /> <br /> 
![image](https://github.com/user-attachments/assets/d76ee675-88f2-4856-b8bd-3c78585d0054) 
![image](https://github.com/user-attachments/assets/b5f35c1c-896c-4d33-999c-305de1209295) <br /> <br />

Pasamos a realizar el modelo mediante "Estimate-->Transfer Function Model". Una vez seleccionada está opción, debemos de realizar la siguiente configuración: <br /> <br />
![image](https://github.com/user-attachments/assets/4d5aac60-9562-4b66-90a5-9cd082ddaa50) <br /> <br />
Probamos con varios tipos de sistema para ver cual realiza una mejor aproximación. Compararemos un polo, dos polos y dos polos con un cero: <br /> <br />
### RUEDA IZQUIERDA:
<img src="https://github.com/user-attachments/assets/d6ed7323-f91f-4706-bf32-79a2cf0437e6" alt="Imagen Fizq20" width="500"> 
<img src="https://github.com/user-attachments/assets/11540832-0579-421f-bc9f-b21826cde503" alt="Imagen Fizq20" width="500"> 
<img src="https://github.com/user-attachments/assets/41c9bcaf-51f3-4d6a-9587-f390a5ce019b" alt="Imagen Fizq20" width="500"> 
<img src="https://github.com/user-attachments/assets/4efcb5ac-1193-4475-a1d5-c92e82871629" alt="Imagen Fizq20" width="500"> <br /> <br />

### RUEDA DERECHA:
<img src="https://github.com/user-attachments/assets/242f3c32-08d8-4348-9bda-c0a00ca18022" alt="Imagen Fizq20" width="500"> 
<img src="https://github.com/user-attachments/assets/e1dd0afb-c3ce-458e-9d3e-a5edf9398385" alt="Imagen Fizq20" width="500"> 
<img src="https://github.com/user-attachments/assets/2182512c-139b-4403-b6fb-c8d2d621802c" alt="Imagen Fizq20" width="500"> 
<img src="https://github.com/user-attachments/assets/f80ddfc4-71aa-4abc-a27e-c48dae66cf79" alt="Imagen Fizq20" width="500"> <br /> <br />



Elegí quedarme con 2 polos (en ambas ruedas) y ningún 0 a pesar de que era un poco menos preciso (aún así es una aproximación bastante alta) que la función de transferencia con dos polos y un cero ya que luego vamos a introducir un PID y ese cero podría hacer más difícil el control. La opción de un solo polo la he descartado porque es menos precisa que la de dos polos. <br /> <br />

Tras realizar el mismo proceso con ambas ruedas pasamos esta aproximación a workspace, el cual nos indica los valores de su numerador y de su denominador. Para implementarlo en Simulink, usaremos el bloque discrete filter con los siguientes ajustes: <br /> <br />
<img src="https://github.com/user-attachments/assets/e9e94341-b22d-4a59-bd02-16f233204ae8" alt="Imagen Fizq definitiva" width="500"> 
<img src="https://github.com/user-attachments/assets/7d83efe6-aff6-4a15-b6e9-df2813093f0e" alt="Imagen Fdch definitiva" width="500"> 
### Controlador del Sistema: ControladorBC 
Una vez acabado con la parte equivalente a la planta, veamos nuestro controlador: <br /> <br />
![Imagen controlador](https://github.com/user-attachments/assets/c2e861c2-eec2-46d8-912e-e07d36f1ab6c) <br /> <br />
El modelo es muy simple ya que solo consta de dos PID, uno para cada rueda, que nos permite pasar de m/s a un PWM. Los ajustes de los controladores son los siguientes: <br /> <br />
![PIDizq](https://github.com/user-attachments/assets/dbe8842f-5c4d-4935-bbaf-0fade31499e7)
![PIDdch](https://github.com/user-attachments/assets/3d702522-7bb4-49c7-b8c3-829055dba485) <br /> <br />
Hemos conseguido en ambos casos un tiempo de subida de 0.5 segundos y una tiempo de establecimiento de 1 segundo, destacando una gran acción integral en ambos controladores (2130 y 2139 respectivamente) para corregir de manera bastante buena el error en régimen permanente. <br /> <br />
![Imagen simulación PID](https://github.com/user-attachments/assets/64ae2e70-4f30-4233-9d57-e905a020bed4) <br /> <br />
A la hora de simular, vemos que en un segundo aún no ha alcanzado la consigna por muy poco, pero a partir de 1.5 segundos esta se alcanza y permanece sin ningún error por lo que hemos comentado anteriormente de la acción integral. Este modelo es muy importante porque será el que usemos en todos los modelos de las trayectorias para transformar la velocidad de cada rueda en PWM y luego, mediante el modelo hecho o mediante los encoders (dependiendo de si estamos simulando o implementado en el hardware) saber cuál es la velocidad que se ha conseguido, permitiendo calcular el error con la consigna y deseada o calcular la pose de donde estamos (para ello usaremos unos bloques que permiten esté calculo, teniendo como entrada lo que le mande este bloque). 



https://github.com/user-attachments/assets/20e2f52d-fc03-4f2b-b32d-aacfb29b3dd4






https://github.com/user-attachments/assets/54faf4a6-6043-458a-a5a1-eda2660a1508


 















