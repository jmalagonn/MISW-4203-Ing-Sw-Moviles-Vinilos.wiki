## Corutinas
* Con el uso de Corutinas en kotlin se logran varias mejoras, algunas de ellas son: 

    *  Evitar bloqueos en el hilo principal y errores de tipo ANR
    *  Se pueden cancelar tareas en progreso cuando ya no son necesarias y liberando recursos.
    *  Permiten la ejecución de múltiples tareas asíncronamente sin comprometer en gran medida el rendimiento o hilo principal de la aplicación.
    *  Código más sencillo de leer dado que se evita el uso de callbacks

En este caso se modificó la función del NetworkAdapter para la función de Crear álbumes

**Antes:**

![image](https://github.com/user-attachments/assets/ead78ad1-3bdd-47bb-aedc-d73c2bf4f238)

**Después:** 

![image](https://github.com/user-attachments/assets/aaa8f6bd-1b4e-4eaa-8576-93001cc4dce1)

También se transformó la función para agregar un Track a un Álbum 

**Antes:**

![image](https://github.com/user-attachments/assets/2a6c03fb-e68f-4012-9255-e0dfb476a1cf)


**Después:** 

![image](https://github.com/user-attachments/assets/b2e9c9e2-9b40-4cd0-bcda-e3926ea0f4ba)


## Rendimiento
* Se encontraron zonas que se pintaban más de una vez, esto afecta el rendimiento dado que la aplicación debe cambiar pixeles más de una vez para un mismo propósito. En este caso el fondo ya se pintaba desde el tema configurado y no hacía falta declararlo en los layouts de los fragmentos. 

![image](https://github.com/user-attachments/assets/73ee99dd-64ed-476a-946b-adf9d7541c73)

**Antes:**

![image](https://github.com/user-attachments/assets/8d4b517d-cbb0-4e97-b59d-1f97ec3b7f1d)

**Después:**

![image](https://github.com/user-attachments/assets/88ee9b23-c4bf-4bad-99c4-b8a2c832a8df)

* Se eliminan recursos que no son utilizados, en este caso Strings values

![image](https://github.com/user-attachments/assets/6e9e8081-dfe9-4107-b651-112a15581cdb)


## Internacionalización
* Como buena práctica y para facilidad de manejar varios idiomas en el código se recomienda almacenar las cadenas de texto en Strings.xml.

**Antes:**

![image](https://github.com/user-attachments/assets/a5421e49-79dc-411d-839d-64148a548270)

**Después:**

![image](https://github.com/user-attachments/assets/61c6e7a5-a625-4418-927e-691dcb155abe)

* En algunas regiones del mundo el contenido de texto se muestra de derecha a izquierda, para garantizar que la información se pueda mostrar correctamente en estas regiones se recomienda usar 'start' en vez de 'left' en algunas propiedades. 

**Antes:**

![image](https://github.com/user-attachments/assets/e4c20ea9-83fa-4cfc-959a-d2e620714ed3)

![image](https://github.com/user-attachments/assets/e0c8ce3b-b542-4e81-8e3c-7f0bd7b5c771)

**Después:**

![image](https://github.com/user-attachments/assets/2d547c84-3727-41ca-bacb-b741df5e61dd)

![image](https://github.com/user-attachments/assets/0f6dcb66-1003-4164-950d-8150975050ad)

