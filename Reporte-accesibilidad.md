## Talkback

Se realizaron ajustes en los archivos XML para incluir la etiqueta "contentDescription", que contiene el texto que será leído por TalkBack. En algunos casos, se detallaron cuidadosamente los "hint", que también cumplen con la función de lectura de texto mediante TalkBack. En la tabla a continuación, se presentan ejemplos de los cambios implementados en el desarrollo para álbumes, los cuales se replican al resto de los fragmentos. 

### [Video de demostración de TalkBack](https://uniandes-my.sharepoint.com/:v:/g/personal/mg_sanchezb1_uniandes_edu_co/ES5najENODNJniupjVBH9nkBRrd8oiHVGduBc5ItS40Xkw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=8TdrXm)
<br/>

| XML           | Cambios        | |
|--------------------|-------------|-------------|
| album_item.xml | <img src="https://github.com/user-attachments/assets/fa0aca7b-7143-489e-bb7d-bd01dc1dc34a" alt="image" width="270" /> | <img src="https://github.com/user-attachments/assets/b4cf0c05-14a5-4fa1-b59f-e3fe253f33bb" alt="image" width="250" /> |
| fragment_album.xml | <img src="https://github.com/user-attachments/assets/3d7e60b7-8cdb-4ae8-872a-126d68bb8ece" alt="image" width="270" /> | <img src="https://github.com/user-attachments/assets/950eeb01-78dc-446c-854a-698505523810" alt="image" width="250" /> | 
| fragment_album_detail.xml | <img src="https://github.com/user-attachments/assets/c7d9ac63-2d0f-4696-9df7-c292b57c84d0" alt="image" width="250" /> | <img src="https://github.com/user-attachments/assets/950eeb01-78dc-446c-854a-698505523810" alt="image" width="250" /> | 



# Accesibilidad

## Aplicación pruebas de accesibilidad 
Se llevó a cabo la instalación de la aplicación "Pruebas de accesibilidad", con el propósito de realizar un análisis detallado de la accesibilidad en cada una de las vistas. Durante este proceso, se identificaron diversos aspectos relevantes, incluyendo problemas relacionados con el contraste de los elementos visuales, ajustes en el texto, tamaños de las letras y dimensiones de los botones. A continuación, se presenta un resumen detallado de los resultados obtenidos en cada vista, destacando las sugerencias o cambios. 

| Vista              | Captura      | Reporte      |
|--------------------|--------------|--------------|
| Login              | <img src="https://github.com/user-attachments/assets/a6eacc7f-5d2d-42ac-86bc-4df98020cdd2" alt="image" width="250" /> | [Ver resultados y cambios](./resultados-login) |
| Listado Album      | <img src="https://github.com/user-attachments/assets/31630043-4e43-4142-87b4-a080bba2362b" alt="image" width="250" /> | [Ver resultados y cambios](./Resultados-Album) |
| Crear album        | <img src="https://github.com/user-attachments/assets/a1bf7c78-5fc8-4141-96ff-7c18e9b4c0ea" alt="image" width="250" /> | [Ver resultados y cambios](./Resultados-create-album) |
| Detalle album      |  <img src="https://github.com/user-attachments/assets/2711e52f-2411-4b64-8ad3-9a67eef0a19d" alt="image" width="250" /> | [Ver resultados y cambios](./Resultados-album-detail) |
| Agregar track      |  <img src="https://github.com/user-attachments/assets/7d7b0271-234b-40fa-bd84-e45d822d1715" alt="image" width="250" /> | [Ver resultados y cambios](./Resultados-create-track) |
| Listado de artistas| <img src="https://github.com/user-attachments/assets/9ff43e7a-824d-49d8-a234-9687139a65fd" alt="image" width="250" /> | [Ver resultados y cambios](./Resultados-artist) |
| Detalle artista    | <img src="https://github.com/user-attachments/assets/29cec951-6f61-417a-b310-16071b7ea79a" alt="image" width="250" /> | [Ver resultados y cambios](./Resultados-artist-detail) |
| Listado de coleccionista| <img src="https://github.com/user-attachments/assets/fa0104cc-1954-45eb-ba6e-4d94d8941a4b" alt="image" width="250" /> | [Ver resultados y cambios](./Resultados-collector) |
| Detalle coleccionista   | <img src="https://github.com/user-attachments/assets/5a3659a0-523e-461a-9b8e-ca056487c5fc" alt="image" width="250" /> | [Ver resultados y cambios](./Resultados-collector-detail) |

