# Perfilamiento Inicial
### Escenario:
* Para revisar el rendimiento de toda la aplicación se capturaron todas las métricas mientras ingresábamos a cada una de las pestañas (Álbumes, Artistas, Coleccionistas) y por último se hacía un registro de un álbum a un artista para capturar el comportamiento de una petición POST.

### Dispositivo físico:
* Samsung Galaxy S24+, RAM 12 GB, Procesador Exynos 2400 3.2GHz x 1 / 2.9GHz x 2 / 2.6GHz x 3 / 1.95GHz x 4

### Herramienta:
* Android Studio Profiler
![image](https://github.com/user-attachments/assets/696cad2c-9e2e-42b1-9518-5c02da9959e0)


### Resultados:
* **CPU Máximo:** 30,9 % - Se registró al seleccionar un álbum y mostrar su detalle 

![image](https://github.com/user-attachments/assets/df0170cb-7637-4e82-ab89-5741260b6e2b)

* **Memoria Máxima:** 306 MB 
![image](https://github.com/user-attachments/assets/32a4c9d9-61ea-4c95-9f0a-9e31732046a7)

* **Uso de Memoria:** Las clases del proyecto que mas espacios de memoria usan son _Track_ y _Álbum_ lo cual es coherente dado que lo que mas almacena la aplicación son tracks y seguido álbumes.
![image](https://github.com/user-attachments/assets/08bd7795-a202-4308-bdf4-8e34a4db03f7)
En total se están usando 178524 espacios de memoria
![image](https://github.com/user-attachments/assets/15dcce00-0ca0-427b-b94d-5c56b7bef49e)

* En el siguiente grafico se observa que la aplicación está usando alrededor de 20.433 espacios de memoria de los cuales se liberan 16.462 gracias a el Garbage Collector
![image](https://github.com/user-attachments/assets/a11a360c-b49d-46c5-b5f3-3aec88ce1acb)

# Perfilamiento Final
### Escenario:
* Mismo escenario que perfilamiento inicial.

### Dispositivo físico:
* Samsung Galaxy S24+, RAM 12 GB, Procesador Exynos 2400 3.2GHz x 1 / 2.9GHz x 2 / 2.6GHz x 3 / 1.95GHz x 4
### Herramienta:
* Android Studio Profiler
![image](https://github.com/user-attachments/assets/ebfe7feb-4b8a-467b-9529-fac7e1ae2f4d)


### Resultados:
* CPU Máximo: 26,1 % - Se registró al seleccionar un álbum y mostrar su detalle
![image](https://github.com/user-attachments/assets/168d046e-0771-4c26-afbb-59eb7cb7bbb0)

* **Memoria Máxima:** 277,2 MB 
![image](https://github.com/user-attachments/assets/d777ef28-fd26-44ef-95a5-bac51895c658)

* **Uso de Memoria:** Las clases del proyecto que mas espacios de memoria usan son _Track_ y _Álbum_ lo cual es coherente dado que lo que mas almacena la aplicación son tracks y seguido álbumes.
![image](https://github.com/user-attachments/assets/1748d5d4-1c5d-44b0-b5e1-852e738ec8df)
En total se están usando 220.786 espacios de memoria
![image](https://github.com/user-attachments/assets/1c027760-3195-4ca3-a6f3-5f5f72dfabe3)

* En el siguiente grafico se observa que la aplicación está usando alrededor de 20.281 espacios de memoria de los cuales se liberan 16.207 gracias a el Garbage Collector
![image](https://github.com/user-attachments/assets/6ae2308f-968e-401f-a814-fb5a3b3743e2)


# Conclusiones
*