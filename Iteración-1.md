Estamos en la primera iteración que se desarrolló. Tras varias reuniones en las que ha habido un gran debate sobre los diagramas que deberíamos de elaborar para el desarrollo del proyecto, hemos llegado a un consenso por mayoría en el que los diagramas más necesarios y útiles para poder desarrollar el proyecto son los siguientes:

    Fase de requisitos: diagrama de requisitos y diagrama de casos de uso .
    Fase de análisis: diagramas de análisis de la parte estática.
    Fase de diseño: diagrama de clases.


Empezamos a desarrollar la iteración el 2 de Noviembre, después de la tercera reunión y tras haber fijado una planificación. Para ello, leímos detalladamente las especificaciones del proyecto y, a su vez, realizamos un análisis textual del que fuimos extrayendo las palabras clave para poder encontrar tanto los actores como todas las acciones que se realizan. 
Todos los diagramas de requisitos, casos de uso, análisis y diseño se han podido desarrollar y mostrar a nuestros compañeros en las fechas establecidas en las reuniones. Éstos se subieron a un archivo de Google Drive en el que todos los demás equipos de trabajo (exactamente el equipo 1 y el 2) podrían subir las versiones que fueran necesarias para poder realizar un buen trabajo. El enlace a la carpeta donde se encuentra está iteración es el siguiente: https://drive.google.com/drive/folders/1jaoXweEGtaZASkMAMtolTE1sAuriNibP  
En la carpeta Drive vamos a encontrar dos subcarpetas <<versiones>> y <<diagramas definitivos>>. La carpeta <<versiones>> fue creada con el fin de ir subiendo todos los diferentes cambios que se iban a ir realizando hasta la fecha de entrega. Sin embargo, en la carpeta <<diagramas definitivos>>, como bien indica su nombre, hemos añadido el arhivo vpp del que hemos generado el código en java que se necesitaba en la iteración 4. 

A continuación, vamos a explicar detalladamente las diferentes fases con todo lo que se ha trabajado en ellas. 

## Requisitos

* Trabajadores: **Marta Gallego Adán y** **Rosa María Sacedón Ortega**

**Diagrama de Requisitos:**

Analizando las especificaciones mostradas en campus virtual, hemos encontrado cuatro requisitos funcionales que deben estar en el diagrama. Estos son los siguientes: 

      * _**Asignar mesa**_ -> el jefe de sala debe asignar una mesa cuando un cliente avisa para realizar una reserva.

      * _**Cancelación mesas**_ -> cuando el cliente no va a poder asistir a la comida/cena que había reservado, lo comunica.
   
      * **_Asignación camarero_** -> cuando un cliente realiza una reserva y se asigna una mesa, también se le asignará un camarero para que les tome nota y sirva la comanda. 

      * _**Gestión estado mesas**_ -> una mesa va a ir variando el estado en el que se encuentra, pasando de esta manera de reservada a ocupada, después pidiendo... 

Para poder entender los cambios de estados, se ha elaborado un diagrama de estados en el que se muestran todas las transiciones. 

**Diagrama de Casos de Uso:**

En el diagrama de casos de uso hemos declarado dos actores: _**Jefe de sala**_ y _**Camarero**_. El jefe de sala va a tener un caso de uso que se denomina **_asignar mesa_** y el cual tiene dos includes: uno a **_gestión estado mesas_** y otro a **_asignar camarero_**. Estos includes se han declarado porque para poder gestionar el estado en el que se cuentra una mesa y para poder asignar un camarero, primero se ha tenido que asignar una mesa para un cliente determinado.

Empezamos a desarrollar la primera versión después de la tercera reunión y manteniendo videollamadas entre nosotras para poder debatir y llegar a una solución más completa. Tras ver las modificaciones que realizaron Sergio y Víctor en la versión 1.0.1, nos dimos cuenta de los errores que habíamos comentido y los modificamos. Tras una tutoría que mantuvieron los miembros del equipo 1 (Sergio y Víctor) con Ismael, nos explicaron que todos los casos de uso deben de estar dentro de un sistema y, finalmente, quedó reflejado en el archivo vpp en el que se encuentran todos los diagramas unificados para poder generar el código. 
 
Todo queda reflejado en el siguiente enlace al archivo Drive: https://drive.google.com/drive/folders/1yiquaaDMgqjdK8xhhwPM2TVNgLLvNM4V

## Análisis 

* Trabajadores: **Marta Gallego Adán y** **Rosa María Sacedón Ortega**

**Diagrama de Análisis parte estática:**

Empezamos a trabajar en la elaboración del diagrama justo después de la cuarta reunión, ya que habíamos cambiado la planificación que teníamos. Entre todos los miembros del grupo se acordó hacer la versión estática de los diagramas de análisis. Por ello, empezamos a revisar los diagramas que se habían diseñado en la asignatura Ingeniería del Software I y diseñamos una primera versión en la que aparecen:

_**Entity**_

Cliente 
Jefe de sala
Dispositivo Hardware

_**Control**_

Asignar mesa
Asignar camarero
Gestionar estados mesa
Gestionar estado mesas

_**Boundary**_

Reservar mesa

_**Especificaciones**_

1 cliente reserva una mesa. Cuando se hace una reserva, se asigna una mesa al cliente y, después se asigna un camarero a esa mesa. 

El jefe de sala va a ser quien actualice el estado de la mesa a reservada cuando en un inicio estaba la mesa disponible y se ha asignado a un cliente.

Cuando subimos este diagrama, los miembros del equipo 1 solicitaron una reunión extra a los miembros del equipo 3 y realizamos unos cambios que vimos oportunos en el diagrama, generando así la versión 1.0.1. En esta nueva versión aparecen los siguientes cambios.

1. Añadimos la interfaz de usuario del jefe de sala con el siguiente nombre y stereotype. Esta clase se relaciona directamente con todas las clases de control mencionadas en el siguiente punto. 

   **_IU_JefeSala _**| Boundary

2. Se asignaron sólo tres clases tipo control con los siguientes nombres.

   **_control_asignar_mesa_** |
   **_control_gestión_estado_mesa_** |
   **_control_gestión_asignar_camarero_**

3. Finalmente, la base de datos la asignamos como un entity al que llegan todas las clases de control. 

Todo queda reflejado en la siguiente carpeta de Google Drive. https://drive.google.com/drive/folders/1Q9n-sf1YoDREKbAg_A4S0UaVcPIpJbNQ 
Esta sería la versión definitiva del diagrama de análisis. 

## Diseño 

* Trabajadores: **Marta Gallego Adán y** **Rosa María Sacedón Ortega**

**Diagrama de Clases:**

Empezamos a diseñar el diagrama el mismo día que el de análisis. Tras una primera versión de lluvia de ideas que realizamos tanto Marta como Rosa, decimos que no disponíamos del material necesario de la asignatura ISO I, y por eso realizamos la versión 1.0.0 en la que sólo dejamos reflejado los acuerdos a los que habíamos llegado. Pensando que íbamos a tener más tiempo hasta la próxima reunión para poder realizar el diagrama, Sergio y Víctor nos comunicaron que ya habían subido una versión del diagrama que habíamos publicado y nos pareció correcto dejar la versión 1.0.1 porque ya estaba todo completo. A continuación se muestra el enlace en el que se encuentra.

Este diagrama contiene tres carpetas diferenciadas en _persistencia_, _presentación_ y _dominio_. En la carpeta _Presentación_ podemos encontrar la interfaz de usuario correspondiente al jefe de sala, **_IU_Jefe_de_Sala_**. En el _Dominio_ encontramos la clase mesa, que tiene una relación de asociacion con **_Cliente_** y **_Camarero_**, y, además vemos la clase **_Jefe_de_Sala_** en la que podemos ver como mantiene una relación con su correspondiente gestor: **_gestor_Jefe_de_Sala_**. Finalmente, en la carpeta _Persistencia_ podemos encontrar la base de datos en la que vamos a realizar todas las consultas que sean necesarias. 

Todo queda reflejado en la siguiente carpeta de Google Drive: https://drive.google.com/drive/folders/1NIuLJekUaA79cEGdRUY3n834ypwL5NAg

***
Como la parte de generar el código JAVA corresponde al equipo 1 (Sergio y Víctor) han decidido modificar el diagrama de clases porque les generaba inconsistencias en Eclipse. Al cambiarlo, todo ha ido correctamente!
Enlace: https://drive.google.com/drive/folders/1-mQbuHomLgr6ZR9TONOtAVWyM3IVPqcM

Cambios realizados: En presentaciñón se han puesto bien los métodos ya que los paréntesis estaban mal. Al poner de que tipos eran los atributos, no se había puesto el espacio entre los ":" y, en el tipo, ahora se han añadido esos espacios. Por último, las carpetas que no se generaban y se han tenido que cambiar a package, por lo que ahora si se generan los paquetes.

## Archivo .vpp con todos los diagramas definitivos de la iteración

Tras la reunión del pasado 10 de Noviembre, se mostraron los diagramas a todos los integrantes del proyecto para que nos dieran su versión final y realizar un único archivo .vpp y desde el que poder generar código desde Visual Paradigm. 
Enlace a la carpeta Drive:  https://drive.google.com/drive/folders/1-mQbuHomLgr6ZR9TONOtAVWyM3IVPqcM  

## Implementación

Empleados: **Sergio Cañadillas Pérez y** **Víctor Martín Alonso.**

El grupo de trabajo 1 en la reunión ordinaria del día 05/12 le comunicaron las clases y métodos que iban a implementar para que el grupo de trabajo 2 hiciera el testing correspondiente.
Esta fase empezó el día 18/11 con la generación del código que genera el diagrama de clases de diseño del archivo .vpp y se subió al repositorio la primera versión del código generado por el módulo Maven. 
El día 19/11 subimos el código generado por el diagrama de clases de diseño en un módulo maven la versión 1.0.0 del código.
Entre el día 19/11 y 27/11 seguimos trabajando con la versión 1.0.0 y el día 27/11 subimos al repositorio la versión 1.0.1 del código.
Entre el día 27/11 y 4/12 seguimos trabajando con la versión 1.0.1 y el día 4/12 subimos al repositorio la versión 1.0.2 del código.
Entre el día 4/12 y 7/12 seguimos trabajando con la versión 1.0.2 y el día 7/12 subimos al repositorio la versión 1.0.3 del código.
Entre el día 7/12 y 8/12 seguimos trabajando con la versión 1.0.3 y el día 8/12 acabamos la implementación con la versión 1.0.4 y cerramos el issue.

## Testing

Empleados: **Ana Díaz Muñoz y** **Guiomar Pareja de Diego.**
