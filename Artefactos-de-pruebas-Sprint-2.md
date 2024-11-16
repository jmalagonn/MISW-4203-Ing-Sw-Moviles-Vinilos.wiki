# Pruebas manuales E2E

## Inventario de casos de pruebas
Este enlace dirige al inventario de pruebas, donde se utiliza el formato establecido para su descripción y redirección a video de evidencia de cada prueba:
![image](https://github.com/user-attachments/assets/bdbd69f8-931b-468b-adc1-052fcebe7ea6)

[-> Enlace a Inventario de Pruebas](https://uniandes-my.sharepoint.com/:x:/g/personal/mg_sanchezb1_uniandes_edu_co/EXCxSeGnj7ZDs6vt9WFujHgBc1961ErdOQJJF6SU_VT_Ag?e=BIFkOc)

[-> Archivo XLSX](https://github.com/user-attachments/files/17739684/inventario-pruebas-funcionales.-.Semana.6.xlsx)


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
11 | HU03 | Mostrar listado de artistas | | 
12 | HU04 | Mostrar Detalle de artistas | |
13 | HU04 | Mostrar listado y detalle de artistas sin internet | |
14 | HU05 | Mostrar listado de coleccionistas | |
15 | HU06 | Mostrar detalle de coleccionistas | | 
16 | HU06 | Mostrar listado y detalle de artistas sin internet| |
17 | HU07 | Mostrar listado y detalle de álbumes sin internet| |




































