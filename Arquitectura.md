# Descripción

En el presente proyecto se presenta una aplicación móvil para dispositivos Android en su versión Lollipop que tiene como fin presentar a sus usuarios una interfaz en la cual se permita la consulta de información de artistas, álbumes y coleccionistas. Esta aplicación estará conectada a un servicio previamente desarrollado que será el encargado de proveer la información necesaria para garantizar que la aplicación móvil cumpla con las necesidades de los stackeholders.

# Tecnologías utilizadas
- Lenguaje de programación: Kotlin
- Android SDK
- IDE: Android Studio
- Pruebas: Espresso
- Material
- Volley

# Patrones de arquitectura
Para el desarrollo de la aplicación se utilizará el patrón de diseño **MVVM **con el cual es posible desacoplar los distintos módulos de la aplicación de acuerdo con su responsabilidad específica. De esta dorma se puede obtener la logica de negocio, la lógica de presentación y la interfaz de usuario separadas, esto favorece atributos como la mantenibilidad, la escalabilidad y pruebas en la aplicación. A grandes rasgoz, los componentes implementados con el patrón de diseño de arquitectura MVVM son:
- **Modelo**: tambien llamado capa de datos, es el eesponsable de manejar la lógica de negocio y la fuente de datos en la aplicación.
- **Vista**: capa de presentación, es responsable de mostrar al usuario la aplicación en sí junto con los datos ya previamente tratados, además también captura las interacciones que este realiza.
- **VistaModelo**: capa intermedia, es el encargado de realizar la conexión entre vista y modelo, gestiona el estado de la vista de acuerdo con la lógica realizada en la capa modelo.

Además de este patron, en la capa modelo se implemetará el patrón **repositorio**, por medio de este se busca obtener un nivel de abstracción adicional entre el la VistaModelo y el Modelo para que de esta forma se pueda gestionar de una mejor forma el acceso a los datos que tiene la capa VistaModelo. En primera instancia los datos serán provenientes siempre del servicio API REST que la aplicación móvil consume, pero conforme se avance en la implementación de las HUs, se implementarán también servicios de acceso a datos en caché gestionados desde la capa repositorio.

![image](https://github.com/user-attachments/assets/57da6ab2-6306-4274-9a57-97255e1bb848)

# Conexion con Backend

La aplicacion encargada de manejar y controlar la logica de negocio esta alojada en el siguiente repositorio: [Repositorio](https://github.com/[MISW-4104-Web/BackVynils](https://github.com/MISW-4104-Web/BackVynils/tree/master)/tree/master); esta expone una API Rest, la cual sera consumida por la aplicacion desarrollada en este proyecto.

# Estructura de archivos y componentes

La estructura de archivos implementada en el proyecto es de la siguiente forma:

```
/MISW-4203-Ing-Sw-Moviles_Vinilos
└──/src
   └──/main
      └──/proyectovinilos
         └──/models
         └──/network
         └──/ui
         └──/viemodels
      └──/res
         └──/drawable
         └──/font
         └──/layout
         └──/menu
         └──/navigation
         └──/values
         └──/xml
         └──/...         
```

# Componentes y modulos core

## Albumes

Este modulo está encargado de presentar los albumes y el detalle de cada uno provistos por el API Rest, a continuación se presenta su modelo de clases:

![image](https://github.com/user-attachments/assets/f50b8000-0cb8-4f76-b0ae-50f176354cc8)

## Artistas

Este modulo está encargado de presentar los artistas y el detalle de cada uno provistos por el API Rest, a continuación se presenta su modelo de clases:

## Coleccionistas

Este modulo está encargado de presentar los coleccionistas y el detalle de cada uno provistos por el API Rest, a continuación se presenta su modelo de clases:

## Diagrama de paquetes y componentes
![image](https://github.com/user-attachments/assets/b635262b-b981-473e-ac18-93c67604de49)


# Diagrama de navegación

A continuación se presenta la navegación interactiva de la aplicación: [Navegación interactiva](https://www.figma.com/proto/9l7a6MWyurYbWfM45iHVvX/MISO---Wireframe-Vinilos?node-id=605-4422&node-type=canvas&t=veQqS1uGXpGFL6bc-0&scaling=min-zoom&content-scaling=fixed&page-id=55%3A104&starting-point-node-id=605%3A4422)

# Librerias y dependencias

Para el desarrollo del proyecto se utilizan diferentes librerias y depencencias las cuales soportan funcionalidades core como:
- Core de Android y Kotlin
- Comunicacíon HTTP
- Navegación
- Maquetación de componentes visuales
- Testing
- entre otros.

Algunas de estas librerías son:
- Google Material
- Volley
- Espresso

# Estrategia de pruebas

La estrategia de pruebas se presenta en el siguiente enlace: [Estrategia de pruebas](Estrategia-de-pruebas)