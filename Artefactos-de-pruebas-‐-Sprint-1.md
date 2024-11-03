# Pruebas manuales E2E

## Inventario de casos de pruebas
Este enlace dirige al inventario de pruebas, donde se utiliza el formato establecido para su descripción y redirección a video de evidencia de cada prueba:

[-> Enlace a Inventario de Pruebas](https://uniandes-my.sharepoint.com/:x:/g/personal/mg_sanchezb1_uniandes_edu_co/ESMqGQa3phlKv2u_kcoTP4oBm5oLkcuK03FdD51yveAuJg?e=nyf27o)

## Reporte de defectos
Al realizar las pruebas manuales, se identificaron algunos defectos, los cuales se detallan en el siguiente enlace:

[-> Enlace a Incidencias Encontradas](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/issues?q=in%3Atitle+%22Incidencia%22+sort%3Acreated-asc)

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


## Scripts de pruebas
Se crean archivos para ejecutar las pruebas de forma secuencial, llamados **AllTestSuiteHU01** y **AllTestSuiteHU02**. Para ejecutar las pruebas, haz clic derecho sobre uno de estos archivos y selecciona "Run".

### 1. Explicación de un Script
Se crearán scripts independientes para cada caso de prueba. A continuación, se explicará un script como ejemplo; los demás scripts siguen la misma estructura, adaptados específicamente para cada caso de prueba.

Con la etiqueta @rule, permite añadir comportamientos específicos a cada prueba de manera temporal. en este ejemplo utilizamos MainActivity, la cual permite lanzar el activity inicial de nuestra aplicación

![image](https://github.com/user-attachments/assets/9d598723-6700-436e-b518-c21516489183)

Con la etiqueta @test, para marcar un método de Java como inicio del escenario de prueba

![image](https://github.com/user-attachments/assets/088edae7-fee7-4ec4-b762-393246653fba)

Esta prueba en Espresso simula el inicio de sesión de un usuario visitante y luego verifica que el botón "Agregar Álbum" no esté visible en la pantalla. Primero, se localiza y se hace clic en el botón de "Ingresar como visitante". Luego, se comprueba que el botón "Agregar Álbum" no aparece, asegurando que el usuario visitante no tenga acceso a esta función.

Finalmente, para complmentar lo anterior, Esta función childAtPosition es un método auxiliar que permite encontrar una vista específica en una posición determinada dentro de un contenedor (como una lista o un grupo de vistas). Se utiliza para ubicar y verificar elementos en la interfaz de usuario que están dentro de una jerarquía de vistas, asegurando que coincide con la posición indicada en el contenedor padre especificado.

![image](https://github.com/user-attachments/assets/717d371e-ea86-4e4f-b69c-27675be7f934)


### 2. Resultados de pruebas
Al correr las pruebas se evidencia su correcta ejecución, a continuación, las evidencias:

#### 2.1 AllSuiteTestHU01
![image](https://github.com/user-attachments/assets/fa5b1fda-f763-4edd-b5ec-4735f294ed3d)

#### 2.2 AllSuiteTestHU02
![image](https://github.com/user-attachments/assets/2c940d1a-8320-43fb-ad10-b0f66dc72236)

