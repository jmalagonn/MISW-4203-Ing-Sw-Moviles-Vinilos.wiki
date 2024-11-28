## Rendimiento
* Se encontraron zonas que se pintaban más de una vez, esto afecta el rendimiento dado que la aplicación debe cambiar pixeles más de una vez para un mismo propósito. En este caso el fondo ya se pintaba desde el tema configurado y no hacía falta declararlo en los layouts de los fragmentos. 

![image](https://github.com/user-attachments/assets/73ee99dd-64ed-476a-946b-adf9d7541c73)

**Antes:**

![image](https://github.com/user-attachments/assets/8d4b517d-cbb0-4e97-b59d-1f97ec3b7f1d)

**Después:**

![image](https://github.com/user-attachments/assets/88ee9b23-c4bf-4bad-99c4-b8a2c832a8df)

## Internacionalización
* Como buena práctica y para facilidad de manejar varios idiomas en el código se recomienda almacenar las cadenas de texto en Strings.xml.

**Antes:**

![image](https://github.com/user-attachments/assets/a5421e49-79dc-411d-839d-64148a548270)

**Después:**

![image](https://github.com/user-attachments/assets/61c6e7a5-a625-4418-927e-691dcb155abe)
