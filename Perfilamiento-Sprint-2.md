# Perfilamiento Inicial
### Escenario:
* Para validar el comportamiento de la aplicación en el tiempo se realiza una navegación completa por toda la aplicación, se ingresa como visitante y en primer lugar se realiza una consulta de la pestaña de Álbumes, luego de que se carga la información se selecciona un Álbum para mostrar el detalle. El mismo flujo se repite para Artistas y Coleccionistas.

### Dispositivo:
* Huawei nova 9, RAM 8 GB, Procesador Qualcom Snapdragon 778G
### Herramienta: 
* Android Studio Profiler

![image](https://github.com/user-attachments/assets/d6aaef76-d90b-4121-a6d7-4d0d025eaa34)

### Resultados:
* **CPU Máximo:** 51 % - Se registró al seleccionar un álbum y mostrar su detalle
* **Memoria Máxima:** 204,6 MB
![image](https://github.com/user-attachments/assets/f8c89c73-7a04-4fdb-b84e-29a640c9839e)


# Perfilamiento Final