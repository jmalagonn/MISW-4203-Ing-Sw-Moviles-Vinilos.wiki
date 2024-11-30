# Aplicacion bajo pruebas
1. Nombre de la aplicación: Vinilos App
2. Version: 1.0.0
3. Descripción: Esta es una aplicación destinada a los amantes de la música, en ella los usuarios de dispositivos móviles Android podrán consultar sus Artistas, Álbumes e incluso los coleccionistas de música que prefiera. Es el lugar ideal para conocer y obtener información de calidad frente a la música en general.

## Funcionalidades core:
1. Módulo Albumes: 
- Consultar el catálogo de álbumes
- Consultar la información detallada de un álbum
- Crear álbumes
- Asociar canciones a un álbum
2. Módulo de artistas:
- Consultar el catálogo de artistas
- Consultar la información detallada de un artista
3. Módulo de coleccionistas:
- Consultar el catálogo de coleccionistas
- Consultar la información detallada de un coleccionista

## Arquitectura - Sprint 2

[Arquitectura de la solución - Sprint 3](Arquitectura-Sprint-3)

# Contexto de la estrategia de pruebas

## Objetivos

A continuación, se mencionan los objetivos acordados por el equipo para alcanzar unas pruebas de funcionamiento satisfactorias en la aplicación
1. Alcanzar una cobertura del 100% en los escenarios E2E manuales de las historias implementadas en cada sprint
2. Implementar pruebas automatizadas que verifiquen y validen el funcionamiento de las funcionalidades implementadas de las 8 historias de usuario que se desarrollaran a lo largo de los 3 sprints
3. Identificar, por medio de las pruebas realizadas, errores y fallos en la aplicación de forma temprana, con el fin de que estos puedan ser corregidos antes de llegar al usuario final
4. Abarcar el máximo de casos de prueba posibles en cuanto al funcionamiento en general de la aplicación y en cada una de las HU trabajadas para garantizar que, con cada nueva implementación, las funcionalidades existentes continúen trabajando de forma correcta
5. Realizar pruebas de regresión sobre la aplicación para validar el funcionamiento correcto de la misma

## Duración de la iteración de pruebas

La duración de la iteración de pruebas está ligada a la iteración de desarrollo, es decir, cada Sprint incluye tanto el desarrollo como la implementación y ejecución de las pruebas correspondientes a las historias de usuario trabajadas en dicha iteración.

## Presupuesto de pruebas

1. Recursos humanos
Cuatro ingeniero de software estarán encargados tanto del desarrollo de las 8HU durante el sprint, como de la implementación de las pruebas automatizadas como de las pruebas E2E manuales

2. Recursos computacionales
- Librerias y APIs enfocadas en pruebas automatizadas sobre aplicaciones móviles para dispositivos Android
- CPU con al menos 8Gb de memoria RAM, procesadores Core i5 o simulares para garantizar la ejecución de la aplicación bajo pruebas

3. Recursos económicos para la contratación de servicios/personal
Los ingenieros encargados de trabajar en las pruebas de la aplicación están igualmente encargados de aportar los recursos económicos necesarios para la ejecución exitosa de las pruebas a realizar sobre la aplicación. Lo anterior no quiere decir que se vayan a generar gastos o cobros, sino que en caso de que se den, son los ingenieros los que proveerán los recursos.

## TNT (Técnicas, Niveles y Tipos) de pruebas

|Nivel|Tipo|Técnica|Objetivo|
|-----|----|-------|--------|
|Sistema|Funcional|Diseñar e implementar el flujo necesario para la verificación y validación del funcionamiento de la HU01 (Consultar catálogo de albumes)|1,3
|Sistema|Funcional|Diseñar e implementar el flujo necesario para la verificación y validación del funcionamiento de la HU02 (Consultar detalle de albume)|1,3
|Sistema|Funcional|Diseñar e implementar el flujo necesario para la verificación y validación del funcionamiento de la HU03 (Consultar listado de artistas)|1,3
|Sistema|Funcional|Diseñar e implementar el flujo necesario para la verificación y validación del funcionamiento de la HU04 (Consultar detalle de artista)|1,3
|Sistema|Funcional|Diseñar e implementar el flujo necesario para la verificación y validación del funcionamiento de la HU05 (Consultar listado de colecccionista)|1,3
|Sistema|Funcional|Diseñar e implementar el flujo necesario para la verificación y validación del funcionamiento de la HU06 (Consultar detalle de coleccionista)|1,3
|Sistema|Funcional|Diseñar e implementar el flujo necesario para la verificación y validación del funcionamiento de la HU07 (Crear álbum)|1,3
|Sistema|Funcional|Diseñar e implementar el flujo necesario para la verificación y validación del funcionamiento de la HU08 (Asociar canciones a un album)|1,3
|Sistema|Funcional|Implementar las clases y métodos para realizar las pruebas automatizadas sobre la aplicación móvil desarrollada |2,3
|Sistema|Funcional|Implementar pruebas manuales de regresión sobre la aplicación en su funcionamiento general |4,5

## Distribución de esfuerzo

Cada uno de los cuatro ingenieros tiene 2 de las historias de usuario que se realizarán a lo largo de los 3 sprints de desarrollo, durante ese tiempo cada ingeniero estará encargado de velar por que las pruebas tanto E2E manuales, como las automatizadas se realicen probando los criterios de aceptación de la historia de usuario que tiene asignada

## Horas de ejecución

A continuación se presenta un esquema general de esfuerzo para la implementación de las pruebas E2E y automatizadas para cada HU

|Horas|Descripción de actividad
|-----|--------------------------------------------------------
|  4  |Implementación de pruebas E2E y pruebas automatizadas para la HU01
|  4  |Implementación de pruebas E2E y pruebas automatizadas para la HU02
|  4  |Implementación de pruebas E2E y pruebas automatizadas para la HU03
|  4  |Implementación de pruebas E2E y pruebas automatizadas para la HU04
|  4  |Implementación de pruebas E2E y pruebas automatizadas para la HU05
|  4  |Implementación de pruebas E2E y pruebas automatizadas para la HU06
|  4  |Implementación de pruebas E2E y pruebas automatizadas para la HU07
|  4  |Implementación de pruebas E2E y pruebas automatizadas para la HU08

Con respecto al Sprint 1, en el cual se trabajarán las historias de usuario HU01 y HU02 la distribución detallada es la siguiente:

|HU|Actividades|Horas
|--|-----------|------
|[HU01](HU01)|Prueba de verificación y validación manual en la cual se evidencia que al acceder a la sección de álbumes la lista correspondiente es mostrada en una grilla de 3 columnas|1
||Implementación de los escenarios necesarios para la verificación y validación automatizada por medio de Esperesso, además incluyendo cada uno de los criterios de aceptación definidos en la HU|2
||Validación de resultados y, de ser necesario se corregirán los casos fallidos para garantizar la completitud de la HU|1
|[HU02](HU02)|Prueba de verificación y validación manual en la cual se evidencia que al acceder a la sección de álbumes y luego a un álbum en específico, el detalle del mismo se muestra en le pantalla|1
||Implementación de los escenarios necesarios para la verificación y validación automatizada por medio de Esperesso, además incluyendo cada uno de los criterios de aceptación definidos en la HU|2
||Validación de resultados y, de ser necesario se corregirán los casos fallidos para garantizar la completitud de la HU|1
|[HU03](HU03)|Prueba de verificación y validación manual en la cual se evidencia que al acceder a la sección de artistas la lista correspondiente es mostrada en una grilla de 3 columnas|1
||Implementación de los escenarios necesarios para la verificación y validación automatizada por medio de Esperesso, además incluyendo cada uno de los criterios de aceptación definidos en la HU|2
||Validación de resultados y, de ser necesario se corregirán los casos fallidos para garantizar la completitud de la HU|1
|[HU04](HU04)|Prueba de verificación y validación manual en la cual se evidencia que al acceder a la sección de artistas y luego a un artista en especifico, el detalle del mismo se muestra en le pantalla|1
||Implementación de los escenarios necesarios para la verificación y validación automatizada por medio de Esperesso, además incluyendo cada uno de los criterios de aceptación definidos en la HU|2
||Validación de resultados y, de ser necesario se corregirán los casos fallidos para garantizar la completitud de la HU|1
|[HU05](HU05)|Prueba de verificación y validación manual en la cual se evidencia que al acceder a la sección de coleccionistas la lista correspondiente es mostrada en una grilla de 3 columnas|1
||Implementación de los escenarios necesarios para la verificación y validación automatizada por medio de Esperesso, además incluyendo cada uno de los criterios de aceptación definidos en la HU|2
||Validación de resultados y, de ser necesario se corregirán los casos fallidos para garantizar la completitud de la HU|1
|[HU06](HU06)|Prueba de verificación y validación manual en la cual se evidencia que al acceder a la sección de coleccionistas y luego a un coleccionista en específico, el detalle del mismo se muestra en le pantalla|1
||Implementación de los escenarios necesarios para la verificación y validación automatizada por medio de Esperesso, además incluyendo cada uno de los criterios de aceptación definidos en la HU|2
||Validación de resultados y, de ser necesario se corregirán los casos fallidos para garantizar la completitud de la HU|1
|[HU07](HU07)|Prueba de verificación y validación manual en la cual se evidencia que al ingresar la información relacionada al artista, este puede ser creado exitosamente|1
|[HU08](HU08)|Prueba de verificación y validación manual en la cual se evidencia un track puede ser asociado a un album desde la vista de detalle de este|1

## Linea de tiempo Sprint 1

![image](https://github.com/user-attachments/assets/be99d0ad-cbe9-4a74-9906-04764f3daf06)

 
## Resultados

En el siguiente link se encontrará la matriz de pruebas manuales y las evidencias y scripts de pruebas automatizadas
[Resultados de pruebas - Sprint 3](https://github.com/jmalagonn/MISW-4203-Ing-Sw-Moviles-Vinilos/wiki/Artefactos-de-pruebas-Sprint-3)

|HU|Resultados obtenidos
|--|--------------------------------------------------------
|[HU01](HU01)|En cuanto a las pruebas manuales, se logró obtener la lista de albumes desde la API Rest para ser finalmente mostrada en la pantalla de Albumes, por lo tanto se considera una prueba exitosa|
||Para las pruebas E2E, de igual forma las aserciones realizadas en la implementación de la prueba para validar y verificar el flujo que se debe seguir para listar los albumes fueron exitosas|
|[HU02](HU02)|En cuanto a las pruebas manuales, se logró obtener el detalle del album, la información en este caso no proviene directamente del API Rest, sino que se tiene de la lista ya obtenida en la vista anterior, de igual forma se considera esta como una prueba exitosa|
||Para las pruebas E2E, aunque hubo una dependencia con el módulo desarrollado en la HU01, de igual forma el acceso a la información se logró como se esperaba, el resultado también se considera exitoso|
|[HU03](HU03)|En cuanto a las pruebas manuales, se logró obtener la lista de artistas desde la API Rest para ser finalmente mostrada en la pantalla de Artistas, por lo tanto se considera una prueba exitosa|
||Para las pruebas E2E, de igual forma las aserciones realizadas en la implementación de la prueba para validar y verificar el flujo que se debe seguir para listar los artistas fueron exitosas|
|[HU04](HU04)|En cuanto a las pruebas manuales, se logró obtener el detalle del artista, la información en este caso no proviene directamente del API Rest, sino que se tiene de la lista ya obtenida en la vista anterior, de igual forma se considera esta como una prueba exitosa|
||Para las pruebas E2E, aunque hubo una dependencia con el módulo desarrollado en la HU03, de igual forma el acceso a la información se logró como se esperaba, el resultado también se considera exitoso|
|[HU05](HU05)|En cuanto a las pruebas manuales, se logró obtener la lista de coleccionistas desde la API Rest para ser finalmente mostrada en la pantalla de Artistas, por lo tanto se considera una prueba exitosa|
||Para las pruebas E2E, de igual forma las aserciones realizadas en la implementación de la prueba para validar y verificar el flujo que se debe seguir para listar los coleccionistas fueron exitosas|
|[HU06](HU06)|En cuanto a las pruebas manuales, se logró obtener el detalle del coleccionista, la información en este caso no proviene directamente del API Rest, sino que se tiene de la lista ya obtenida en la vista anterior, de igual forma se considera esta como una prueba exitosa|
||Para las pruebas E2E, aunque hubo una dependencia con el módulo desarrollado en la HU05, de igual forma el acceso a la información se logró como se esperaba, el resultado también se considera exitoso|
|[HU07](HU07)|La implementación de la HU se realizó de manera exitosa, los resultados de las pruebas realizadas a la HU tambien funcionaron satisfacoriamente, la creación de un album se puede realizar adecuadamente desde la vista de albumes|
|[HU08](HU08)|La implementación de la HU se realizó de manera exitosa, los resultados de las pruebas realizadas a la HU tambien funcionaron satisfacoriamente, se corroboró que un track puede ser asociado a un album|