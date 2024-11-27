# Pruebas manuales E2E

## Inventario de casos de pruebas
Este enlace dirige al inventario de pruebas, donde se utiliza el formato establecido para su descripción y redirección a video de evidencia de cada prueba:
![image](https://github.com/user-attachments/assets/9d755a85-61a6-4782-b067-3887ea325951)

[-> Enlace a Inventario de Pruebas](https://uniandes-my.sharepoint.com/:x:/g/personal/mg_sanchezb1_uniandes_edu_co/EUDKhPJn8FNCof0B3SzhkLYBvzlM7F9JN3ePchGIE5H_zw?e=oLJfoR)

[-> Descarga inventario pruebas funcionales](https://github.com/user-attachments/files/17893713/inventario-pruebas-funcionales.-.Semana.7.xlsx)


# Pruebas automatizadas E2E

## Casos de prueba Espresso

ID | HU | Nombre de Prueba | Script
-- | -- | -- | --
1 | HU01 | Login fallido | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/LoginFailTest.kt)
2 | HU01 | Login exitoso para visitante | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/LoginSussesfulVisitor.kt)
3 | HU01 | Login exitoso para admin | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/LoginSussesfulAdmin.kt)
4 | HU01 | Login más visualización de álbumes | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/LoginViewAlbums.kt)
5 | HU01 | Login más filtro de álbum | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/LoginFilterAlbum.kt) 
6 | HU02 | Mostrar el detalle de un álbum   como usuario admin | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/ViewDetailAlbumAdmin.kt)
7 | HU02 | Mostrar el detalle de un álbum   como usuario visitante | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/ViewDetailAlbumVisitor.kt)
8 | HU02 | Validar que el botón de agregar   track sea visible para admin | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/AddTrackAdmin.kt)|
9 | HU02 | Validar que el botón de agregar   track no sea visible para visitante | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/AddTrackVisitor.kt) 
10 | HU02 | Volver al listado de álbumes con   el botón Volver | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/DetailAlbumBackButtom.kt) | 
11 | HU03 | Visualizar listado de artistas | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/LoginViewArtist.kt) | 
12 | HU03 | Realizar filtro de artista | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/LoginFilterArtist.kt) |
13 | HU04 | Visualizar detalle de un artista| [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/ViewDetailArtist.kt) |
14 | HU04 | Volver a listado de artista con botón volver | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/DetailArtistBackButtom.kt) |
15 | HU04 | Visualizar listado y detalle de un artista - Sin internet | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/LoginViewArtistOffline.kt) | 
16 | HU05 | Visualizar listado de coleccionista | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/LoginViewCollectors.kt) |
17 | HU05 | Realizar filtro de coleccionista | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/LoginFIlterCollector.kt)  |
17 | HU06 | Visualizar detalle de un coleccionista | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/LoginViewCollectorDetail.kt) |
17 | HU06 | Volver a listado de coleccionista con botón volver | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/GoBackToCollectorsList.kt) |
17 | HU06 | Visualizar listado y detalle de un coleccionista - Sin internet | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/LoginViewCollectorsOffline.kt) |
18 | HU07 | Validar estructura del formulario crear album | [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/CreateAlbumStructureForm.kt) |
19 | HU07 | Validar creación y actualización de lista de album| [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/CreateAlbumSussesful.kt) |
20 | HU08 | Validar estructura del formulario crear track| [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/CreateTrackStructureForm.kt) |
21 | HU08 | Validar creación y actualización de lista de track| [Script](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/blob/develop/app/src/androidTest/java/co/edu/uniandes/misw4203/proyectovinilos/CreateTrackSussesful.kt) |

## Resultados de pruebas
Al correr las pruebas se evidencia su correcta ejecución, a continuación, las evidencias:

### AllSuiteTestHU01
![image](https://github.com/user-attachments/assets/fa5b1fda-f763-4edd-b5ec-4735f294ed3d)

### AllSuiteTestHU02
![image](https://github.com/user-attachments/assets/2c940d1a-8320-43fb-ad10-b0f66dc72236)

### AllSuiteTestHU03HU04
![image](https://github.com/user-attachments/assets/f8f96e80-cdfa-4526-8ce9-89da70433881)

### AllSuiteTestHU05HU06
![image](https://github.com/user-attachments/assets/a6714a34-56a0-4935-b5e8-64ee00e2bcaa)

### AllSuiteTestHU07
![image](https://github.com/user-attachments/assets/193eb95d-e436-4bb8-b1a1-7d3eb2679e08)

### AllSuiteTestHU08
![image](https://github.com/user-attachments/assets/8bf36e91-81f2-4302-b4fe-754cbbbf6b10)

# Pruebas de reconocimiento en Firebase TestLab
Se realizaron pruebas de reconocimiento con la plataforma de Google Firebase en cinco dispositivos distintos.

- Fecha: 23/11/2024
- Tipo de prueba: Robo
- Pruebas ejecutadas: 5

## Objetivo:
Identificar errores en los flujos de navegación de la aplicación.

Matriz de prueba | Dispositivo | API | Orientación | Resultado | Video recorrido | Gráfico de rastreo
-- | -- | -- | -- | -- | -- | --
matrix-2jagsd7j03og6 | Pixel 5 | 30 | Portrait | Error | [Video](https://drive.google.com/file/d/1y0mHBeyzBp2c5H9l8_MihSMhiD5d0VVE/view?usp=sharing) | [Gráfico rastreo](https://drive.google.com/file/d/1M3-r6i5a8geCNFrWj2jA1HalXTJbbGaZ/view?usp=drive_link)
matrix-1yrk2j45px0g2 | Medium Phone 6.4 inches (ARM) | 34 | Portrait | Error | [Video](https://drive.google.com/file/d/1ax26DG0CeI2jN5xuFj72D0tbgUPBMcYO/view?usp=drive_link) | [Gráfico rastreo](https://drive.google.com/file/d/11dhvViJrSMdZuEtrly6PV3mz4faAf69F/view?usp=drive_link)
matrix-66ft51u1wf9ya | Nexus 6P | 27 | Portrait | Error | [Video](https://drive.google.com/file/d/1WjITl00vcURxAivt4RyRVBOxzVUGfggz/view?usp=drive_link) | [Gráfico rastreo](https://drive.google.com/file/d/1D8iG6975pOur4FppV8m474lrKLyGp8oz/view?usp=drive_link)
matrix-66ft51u1wf9ya | Medium Phone 7 inches (ARM) | 34 | Portrait | Error | [Video](https://drive.google.com/file/d/19TBFOJoyKgl6xYYJPHgVrIZjMmG7hc02/view?usp=drive_link) | [Gráfico rastreo](https://drive.google.com/file/d/1ZfIJb5TndL8K_tKlKZTpedZC2_mYY1Sj/view?usp=drive_link)
matrix-66ft51u1wf9ya | Medium Tablet 10 inches | 34 | Portrait | Error | [Video](https://drive.google.com/file/d/1y0mHBeyzBp2c5H9l8_MihSMhiD5d0VVE/view?usp=sharing) | [Gráfico rastreo](https://drive.google.com/file/d/1WHMwWDMFrNGOpXvGRM7iD4wxQjNacMul/view?usp=drive_link)

## Resultados de las pruebas

En todas las pruebas de recorrido en los dispositivos empleados, hubo un error en el Fragment de Detalle de Coleccionista al oprimir sobre los últimos coleccionistas que han sido cargados en el backend de la aplicación. Esto debido a que la data cargada no hace match con los primeros coleccionistas cargados. 


![Screenshot 2024-11-26 at 6 39 49 PM](https://github.com/user-attachments/assets/2136afcb-9af7-46ed-af15-dcf955db41ff)


Se procede a dar solución al issue haciendo una validación extra en el archivo CollectorDetailFragment.kt en la línea 56 del collectorAvatar

 
<img width="1042" alt="Screenshot 2024-11-26 at 7 33 44 PM" src="https://github.com/user-attachments/assets/7688c636-f275-4f68-863e-93dc8a344006">







