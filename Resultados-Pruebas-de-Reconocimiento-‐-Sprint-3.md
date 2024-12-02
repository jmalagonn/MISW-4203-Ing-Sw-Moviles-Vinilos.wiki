# Pruebas de reconocimiento en Firebase TestLab - Semana 8
Se realizaron pruebas de reconocimiento con la plataforma de Google Firebase en cinco dispositivos distintos.

- Fecha: 01/12/2024
- Tipo de prueba: Robo
- Pruebas ejecutadas: 6

## Objetivo:
Identificar errores en los flujos de navegación de la aplicación.

Matriz de prueba | Dispositivo | API | Orientación | Resultado | Video recorrido | Gráfico de rastreo
-- | -- | -- | -- | -- | -- | --
matrix-1lq4qwetpa1zk | Galaxy S22 Ultra, físico | 33 | Portrait | Correcto | [Video](https://drive.google.com/file/d/1ZuK9RTs7i9IFD7Wb9L6SQGQKnwmA2-ec/view?usp=sharing) | [Gráfico rastreo](https://drive.google.com/file/d/1L6Sh7vxNJsssgKgmCIvqzKgvEDEhhZUn/view?usp=sharing)
matrix-1lq4qwetpa1zk | Low-resolution MDPI phone | 30 | Portrait | Correcto | [Video](https://drive.google.com/file/d/1PLjOkLinGmkXO_32wt_cnFXBo4VHBYS-/view?usp=sharing) | [Gráfico rastreo](https://drive.google.com/file/d/1fOyxFJctJ-dGOVIrXCRPea4rqFKWuOPH/view?usp=sharing)
matrix-1lq4qwetpa1zk | Medium Tablet, 10in/25cm (Arm) | 34 | Portrait | Correcto | [Video](https://drive.google.com/file/d/11clwA83fVO_IXTbj3J_jWJynmN2tGvng/view?usp=sharing) | [Gráfico rastreo](https://drive.google.com/file/d/1me-4CcGRfqYDUefiN_g5NBM59VaX4WoE/view?usp=sharing)
matrix-1lq4qwetpa1zk | Nexus 6P | 27 | Portrait | Error | [Video](https://drive.google.com/file/d/1ziK1WPcMDJsFM_yG2YmQS6fYbz_jL56H/view?usp=sharing) | [Gráfico rastreo](https://drive.google.com/file/d/1zt84lMQbl9rFaMYpTJNZtcqSugqvhvX_/view?usp=sharing)
matrix-1lq4qwetpa1zk | Galaxy A10, físico | 29 | Portrait | Correcto | [Video](https://drive.google.com/file/d/18Opgg3Azlcvjdm8Wtuwz9HB3fBkJoMAT/view?usp=sharing) | [Gráfico rastreo](https://drive.google.com/file/d/1WHMwWDMFrNGOpXvGRM7iD4wxQjNacMul/view?usp=drive_link)
matrix-1lq4qwetpa1zk | Medium Phone, 6.4in/16cm (Arm) | 34 | Portrait | Correcto | [Video](https://drive.google.com/file/d/16fOH7OWx-GXlZ7ZwMTpj_i_LVl5PVeaV/view?usp=sharing) | [Gráfico rastreo](https://drive.google.com/file/d/1OJBuD76pUBJVvwtbPYXQpBg2lFLqRiZ7/view?usp=sharing)



## Resultados de las pruebas

En todas las pruebas de recorrido en los dispositivos empleados, hubo un error en el Fragment de Detalle de Coleccionista al oprimir sobre los últimos coleccionistas que han sido cargados en el backend de la aplicación. Esto debido a que la data cargada no hace match con los primeros coleccionistas cargados. 


![Screenshot 2024-11-26 at 6 39 49 PM](https://github.com/user-attachments/assets/2136afcb-9af7-46ed-af15-dcf955db41ff)


Se procede a dar solución al issue haciendo una validación extra en el archivo CollectorDetailFragment.kt en la línea 56 del collectorAvatar

 
<img width="1042" alt="Screenshot 2024-11-26 at 7 33 44 PM" src="https://github.com/user-attachments/assets/7688c636-f275-4f68-863e-93dc8a344006">


# Pruebas de reconocimiento en Firebase TestLab - Semana 7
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



