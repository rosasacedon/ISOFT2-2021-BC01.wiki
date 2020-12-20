Empleadas: Ana Díaz Muñoz y Guiomar Pareja de Diego.

Para realizar la iteración 2 hemos leído varias veces el proyecto para tener una idea clara sobre el mismo. 
Además hemos realizado numerosas reuniones que nos han permitido llegar a un consenso con el resto de miembros del grupo, y hemos analizado la iteración 1 para tener una idea clara de la metodología que se ha usado anteriormente. En esta iteración nos han ayudado miembros de los grupos de trabajo 1 y 3 a entregar las modificaciones correctamente y a tiempo que se comentaban en las reuniones ordinarias y se han encargado de revisar el trabajo del grupo de trabajo 2.

Los diagramas que se decidieron hacer al igual que en la iteración 1 son:
 * Fase de requisitos: diagrama de requisitos.
 * Fase de análisis: diagrama de casos de uso y diagramas de análisis de la parte estática.
 * Fase de diseño: diagrama de clases.
 
Esta iteración la empezamos a desarrollar el 8 de noviembre, después de haber revisado la iteración 1, como hemos explicado antes. Fue subida al drive del equipo el día 9 de noviembre y la documentación quedó reflejada un día después.
Los diagramas que se realizaron se subieron a Google Drive y se pueden encontrar en: https://drive.google.com/drive/u/0/folders/1DLR_Tx43WDoQLgcQpzCy_Fe4nBOUjq-3


***
###  **DIAGRAMA DE REQUISITOS**

 En el diagrama de requisitos establecimos los siguiente:


*  Gestionar mesa.
*  Seleccionar el número de mesa.
*  Anotar comanda.
*  Validar comanda.
*  Avisar a camarero desde cocina.
*  Avisar a camarero desde barra.

Todo ello fue finalmente decidido en las reuniones, donde debatimos diferentes puntos de vista.


### DIAGRAMA DE CDU Y ANÁLISIS DE LA PARTE ESTÁTICA

 Después de haber realizado el diagrama de requisitos, procedimos a realizar el diagrama de casos de uso, en el que tuvimos diferentes opiniones y llegamos a un consenso, estableciendo finalmente:

* Camarero(actor): Anotarían el número de mesa que a su vez conlleva anotar la comanda y finalmente validarla.
* Cocina(actor): Recibe los platos y además avisa para servir.
* Barra(actor): Recibe la bebida y también avisa para servir.

Y después de llegar a una solución del diagrama que hemos explicado con anterioridad, pensamos en realizar un diagrama de análisis de comunicación, porque nos parecía que podría ser una mejor aproximación al resultado final, pero debido a algunos problemas al realizar ese diagrama en otra iteración nuestro equipo decidió que realizaríamos un diagrama de análisis de la parte estática.

En él encontramos 3 partes:
* La interfaz del camarero, que mediante la clase control 'registrar hora de inicio de estado', el sistema registra en la clase entidad 'mesa' la hora de inicio en la que el camarero empieza a atender una mesa específica.
La clase interfaz del camarero, también se relaciona con la clase control 'avisar' y, a trevés de la misma, con la clase entidad comanda. Esta clase control realizará la acción de avisar a la cocina sobre la comanda solicitada por una mesa específica.
Por último, la clase interfaz del camarero, 'comprueba ingredientes del almacén' que es la clase control, se relaciona con la entidad llamada 'almacén'. Esta funcionalidad comprobará los ingredientes para los siguientes platos solicitados por la mesa, puesto que si no se dispone en el almacén de ingredientes suficientes para cierto plato, no estará permitido por el sistema añadir dicho plato a la comanda. 

* La interfaz de la cocina, que mediante la clase control 'avisar' relacionada con la clase entidad llamada 'platos', simplemente se encargará de avisar al camarero de mesa correspondiente sobre los platos ya preparados y listos para servir.

* La interfaz de la barra, correspondiente a los camareros que se encuentran en la barra preparando las bebidas, mediante la clase control 'avisar' relacionada con la clase entidad llamada 'bebidas', simplemente se encargará de avisar al camarero correspondiente sobre las bebidas que se encuentren ya preparadas y listas para servir.


### DIAGRAMA DE CLASES
 
Hemos realizado el diagrama de clases de la iteración 2, para ello hemos divido la iteración en 3 capas: Presentación, dominio y persistencia.

* En la capa de **Presentación** encontramos la interfaz de Camarero y de Cocina, a partir de la cual el usuario interactuará con la capa de dominio.
* La capa de **Dominio** constará de Mesa, Gestor_Camarero_Sala, Camarero (Sala y Barra), Cocina, Gestor_Cocina, Platos, Bebida y finalmente Comanda, que es la que se relacionará con la capa de persistencia.
* En la capa de **Persistencia** se relacionará la Comanda con la BBDD. 

### ARCHIVO .VPP CON TODOS LOS DIAGRAMAS DEFINITIVOS DE LA ITERACIÓN
 
Hemos hecho una recopilación de todos los diagramas definitivos de la iteración 2, que los podemos encontrar en 
https://drive.google.com/drive/folders/1DLR_Tx43WDoQLgcQpzCy_Fe4nBOUjq-3 

## Implementación

Empleados: **Rosa María Sacedón Ortega y** **Marta Gallego Adán.**

El grupo de trabajo 3 nos reunimos con el equipo 1 para comunicarles los métodos que se iban a implementar y, de los cuales, ellos harían las correspondientes pruebas de testing. En esta fase empezamos a trabajar el día 27 de Noviembre en el que se generó el código desde el propio programa Visual Paradigm y lo subimos a nuestra rama del repositorio generando así la versión 1.0.0. El viernes 4 de diciembre subimos el código generado por el diagrama de clases de diseño en un módulo maven la versión 1.0.1 del código. Lo subimos una semana más tarde debido a la gran carga de trabajo que teníamos las integrantes del equipo 3. A partir del día 4, tuvimos otro gran parón hasta el día 9 de diciembre en el que mantuvimos la reunión con los integrantes del equipo 1 mencionada anteriormente. Entre el día 10 y el 13 de diciembre estuvimos generando los diferentes métodos, teniendo así disponible la versión 1.0.2. Esperamos a que el domingo 13 de diciembre todos los equipos de trabajo nos dieran el visto bueno, pero teníamos que introducir la consulta de los ingredientes para no generar dependencia con la implementación de la iteración 3. Por tanto, ese mismo día empezamos a trabajar en ello. En ese momento fue cuando Eclipse nos empezó a dar problemas y se lo comunicamos a nuestros compañeros y compañeras. El equipo 1 nos solicitó una llamada para ver cuál era el problema y estuvimos intentando solucionar el problema a lo largo del día 14. Finalmente, se pudo finalizar y esa misma noche se subió al repositorio generando de esta manera la versión 1.0.3. Sin embargo, el día 19 de diciembre, hemos tenido que subir la versión 1.0.4 en la que hemos modificado el agente de la base de datos para conseguir una conexión estable y, así tenerlo igual en todas las iteraciones.

Los métodos que hemos implementado son: 
* _**anotarComanda()**_ Se encuentra en la clase Gestor_Camarero_Sala y, gracias a una serie de switch-case, se han podido ir estableciendo las peticiones del menú del día que el camarero anotará. 
* _**RegistrarMesa()**_ Se encuentra en la clase Gestor_Camarero_Sala y, a través de unos System.out.println y la recogida de datos con los get() correspondientes, el camarero podrá registrar el id de la mesa y el número de comesales.
* _**ConsultarIngredientes()**_ Método que hemos introducido en Gestor_Camarero_Sala para poder generar la consulta a la base de datos. 
* _**MandarAvisoServir()**_ Se encuentra en la clase Gestor_Cocina y, gracias a una estrutura if-else, se imprimirá por pantalla el mensaje "El pedido está listo". 

## Testing

Empleados: **Sergio Cañadillas Pérez y** **Víctor Martín Alonso.**

Se realizó después de la reunión del 13 de Diciembre, nos pusimos en contacto con el grupo 3 y nos explicaron el código y la implementación. Realizamos el testing de los métodos de la clase Gesto_Caramarero_Sala. Realizamos el método anotarComanda para el trabajo teórico 2. Acabamos el testing el día 17 de Diciembre, comunicándolo por el repositorio. En la reunión del día 20 de Diciembre mostramos al resto del grupo nuestro trabajo.


