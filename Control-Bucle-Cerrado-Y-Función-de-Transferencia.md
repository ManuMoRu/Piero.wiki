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
![Imagen Subsistema Piero](https://github.com/user-attachments/assets/644e5a9b-3f68-4a95-a5b4-9bb5c5f77892)
Tenemos dos opciones de planta, una será activada durante la simulación y otra para el hardware. Esta elección se permite con el variant source configurado de la siguiente manera: <br /> <br />
![Imagen configuración variant source](https://github.com/user-attachments/assets/9f706ecf-f669-44ca-b39c-dab39badd8ff) <br /> <br />
Funciona de manera que el bloque seleccionará la entrada 1 en caso de que se simule (empleando el bloque de PieroModel) y la entrada 2 (Sub_PieroHW) cuando se genere el código para implementarlo en hardware. El bloque del camino dos, lo hemos comentado con el bucle abierto pero veamos el bloque del camino 1, el cual si es nuevo. <br /> <br />
![image](https://github.com/user-attachments/assets/d4a0477b-dc2d-4d54-a3ce-5b37bb687fe0) <br /> <br />
Este bloque solo contiene la función de transferencia de cada rueda que hemos realizado para nuestro modelo. Para realizar la función de transferencia hemos usado la extensión system identification con la ayuda de los datos obtenidos del modelo pulsomotor y que guardamos en un workspace. La configuración es la siguiente: <br /> <br />
![image](https://github.com/user-attachments/assets/78dcd5f8-0133-4a9c-a9ef-03c2033eb486) <br /> <br />
Introducimos los datos, la entrada es el PWM y la salida es la columna velocidad según la rueda que estemos tratando. Luego, recortamos estas señales para quedarnos con un único pulso de los dos (mediante un "preprocess-->Selec range") y ya pasamos a realizar el modelo mediante "Estimate-->Transfer Function Model". Una vez seleccionada está opción, debemos de realizar los siguientes ajustes: <br /> <br />
![image](https://github.com/user-attachments/assets/4d5aac60-9562-4b66-90a5-9cd082ddaa50)
En mi caso, tras probar con varios tipos de sistemas, elegí quedarme con 2 polos y ningún 0 a pesar de que era un poco menos preciso (aún así es una aproximación bastante alta) que la función de transferencia con dos polos y un cero ya que luego vamos a introducir un PID y ese cero podría hacer más difícil el control. <br /> <br />
![image](https://github.com/user-attachments/assets/4fa0ef6b-a6de-4495-aa8d-3dab689b80da)
![image](https://github.com/user-attachments/assets/0fa11ebc-faea-4eea-933c-66a91055daf3)















