## Memoria
* Modificar el ciclo de procesamiento de la respuesta del servidor, se modifica el uso de la variable Item para hacer un solo espacio de memoria y evitar la creación de variables por cada iteración. Este cambio aplica para las funciones GetAlbums, GetArtists y GetCollectors

**Antes:**

![image](https://github.com/user-attachments/assets/90f11a22-05da-4158-9387-9a739ed03673)

**Después:**

![image](https://github.com/user-attachments/assets/633c126e-79f3-4dee-ade1-817c3465a3b9)


## Rendimiento
* Ruta del vector muy larga (1070 caracteres), lo que afecta negativamente al rendimiento. Se reduce el vector del icono para que no afecte el rendimiento.

**Antes:**

![image](https://github.com/user-attachments/assets/a9e21d2a-2f5e-4732-98f2-d55826d3b744)


**Después:** 

![image](https://github.com/user-attachments/assets/914d24b8-0737-4be4-b834-3e7533b5e7df)

* Eliminación de Namespaces redundantes.

**Antes:**

![image](https://github.com/user-attachments/assets/e9382094-6108-4762-9458-8474030c52d8)

**Después:** 

![image](https://github.com/user-attachments/assets/990c4f37-ea9c-481e-ba57-0a43d45cab4a)

* Eliminación de Recursos no utilizados: 

![image](https://github.com/user-attachments/assets/610c9c7b-e125-47f5-8c79-773e4ce8422c)

