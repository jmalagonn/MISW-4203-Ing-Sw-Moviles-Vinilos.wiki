# Perfilamiento Inicial
### Escenario:
* Para validar el comportamiento de la aplicación en el tiempo se realiza una navegación completa por toda la aplicación, se ingresa como visitante y en primer lugar se realiza una consulta de la pestaña de Álbumes, luego de que se carga la información se selecciona un Álbum para mostrar el detalle. El mismo flujo se repite para Artistas y Coleccionistas.

### Dispositivo físico:
* Huawei nova 9, RAM 8 GB, Procesador Qualcom Snapdragon 778G
### Herramienta: 
* Android Studio Profiler

![image](https://github.com/user-attachments/assets/d6aaef76-d90b-4121-a6d7-4d0d025eaa34)

### Resultados:
* **CPU Máximo:** 51 % - Se registró al seleccionar un álbum y mostrar su detalle
* **Memoria Máxima:** 204,6 MB
![image](https://github.com/user-attachments/assets/f8c89c73-7a04-4fdb-b84e-29a640c9839e)
* **Uso de Memoria:** Como se muestra en la siguiente imagen las Clases del proyecto que más almacenan espacios de memoria son las de Álbum, DataBiding de Álbum y el Adaptador de Álbum lo cual es coherente con la información obtenida desde el Backend.
![image](https://github.com/user-attachments/assets/ee1bcd21-55f5-4f01-9c15-360cc0854f7d)
En total se están usando 248660 espacios de memoria
![image](https://github.com/user-attachments/assets/3bd017ae-94fd-407d-941e-37431573235e)
* En el siguiente grafico se observa que la aplicación esta usando alrededor de 5606 espacios de memoria de los cuales se liberan 4617 gracias a el Garbage Collector 
![image](https://github.com/user-attachments/assets/572abe61-4718-4b03-9bfc-099c4e1a45a1)


# Perfilamiento Final
### Escenario:
* Mismo escenario, se consultan todas las pestañas de la aplicación, Álbumes, Artistas y Coleccionistas

### Dispositivo físico:
* Huawei nova 9, RAM 8 GB, Procesador Qualcom Snapdragon 778G
### Herramienta: 
* Android Studio Profiler

![image](https://github.com/user-attachments/assets/bbe49152-8659-46c7-9241-e521170b3027)

### Resultados:
* **CPU Máximo:** 49 % - Se registró al seleccionar un álbum y mostrar su detalle
* **Memoria Máxima:** 191,6 MB
![image](https://github.com/user-attachments/assets/7eedecb6-8ec4-4d3e-870f-f5da96a111b7)
* **Uso de Memoria:** En este caso las clases del proyecto que mas manejan espacios de memoria son los mismos pero en este ejercicio se puede notar una reducción en la cantidad de espacios de memoria.  
![image](https://github.com/user-attachments/assets/6deb4fac-6225-4c41-ba74-fe833a417cd0)
En total se están usando 151485 espacios de memoria
![image](https://github.com/user-attachments/assets/753cc51e-7bf0-44ad-8833-94f5de6f7386)
* En el siguiente grafico se observa que la aplicación esta usando alrededor de 8886 espacios de memoria de los cuales se liberan 7831 gracias a el Garbage Collector 
![image](https://github.com/user-attachments/assets/71a500f9-cb35-4896-abbc-d9de288a8805)
