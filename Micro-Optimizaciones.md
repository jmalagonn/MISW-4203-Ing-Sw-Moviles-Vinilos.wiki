## Corutinas
* Con el uso de Corutinas en kotlin se logran varias mejoras, algunas de ellas son: 

    *  Evitar bloqueos en el hilo principal y errores de tipo ANR
    *  Se pueden cancelar tareas en progreso cuando ya no son necesarias y liberando recursos.
    *  Permiten la ejecución de múltiples tareas asíncronamente sin comprometer en gran medida el rendimiento o hilo principal de la aplicación.
    *  Código más sencillo de leer dado que se evita el uso de callbacks

En este caso se utilizan corutinas para el uso de solicitudes HTTPS

![image](https://github.com/user-attachments/assets/054547a3-b6ac-46fd-83ed-bf10451fd569)

## Caché
* Para garantizar una experiencia Offline en caso de que se tengan problemas de red utilizamos Room de Jetpack que proporciona una capa de abstracción
sobre SQLite la cual nos permite almacenar datos estructurados en Caché. Para mantener la información actualizada en primera instancia se consulta la
API del backend y en caso no obtener respuesta o tener algún error de red, se consulta los datos almacenados en Caché, para ello se implemento el siguiente código.

![image](https://github.com/user-attachments/assets/21861fc9-ec03-4877-8901-511a4ee52d8a)
 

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

![image](https://github.com/user-attachments/assets/f9ec6c05-e5ad-40ce-bdfb-282c30fb58da)


## Internacionalización
* Como buena práctica y para facilidad de manejar varios idiomas en el código se recomienda almacenar las cadenas de texto en Strings.xml

**Antes:**

![image](https://github.com/user-attachments/assets/5002b4d1-2951-4c3f-80a1-0af1c89a4d9d)

**Después:**

![image](https://github.com/user-attachments/assets/1dbc661d-a188-4f0e-be8e-108b40dc3e93)

* Los objetos deben guardar simetría, cuando se usa la etiqueta paddingStart se recomienda también agregar paddingEnd y manejar la simetría desde el código.

![image](https://github.com/user-attachments/assets/0603b966-9732-4d06-9267-50687cd2e335)

Se agrega paddingEnd a todos los objetos señalados:

![image](https://github.com/user-attachments/assets/b750e99e-6acf-4537-a723-b9178a6338d7)

* Para facilitar la traducción de texto de la aplicación no se debe concatenar texto directamente en el código, todo texto debe ser almacenado en Strings.xml y se pueden usar marcadores de posición (%s) para concatenar alguna variable en tiempo de ejecución. 

**Antes:** 

![image](https://github.com/user-attachments/assets/da7f1d96-ea2b-458c-a642-5217b443c3e2)

**Después:**

![image](https://github.com/user-attachments/assets/d024a7bf-7341-4679-999b-074696927cf9)

![image](https://github.com/user-attachments/assets/8a10462d-d755-4227-bce0-e76e41f98e76)

Se aplica este cambio para los siguientes elementos: 

![image](https://github.com/user-attachments/assets/80952e3d-ce23-4533-bdaa-d86cf0cf8138)

 