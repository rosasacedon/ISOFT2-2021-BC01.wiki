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

Empleados: **Rosa María Sacedón Ortega** **Marta Gallego Adán.**

## Testing

Empleados: **Sergio Cañadillas Pérez y** **Víctor Martín Alonso.**




