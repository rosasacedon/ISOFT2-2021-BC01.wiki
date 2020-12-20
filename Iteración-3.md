Esta iteración la realizaron el grupo 1 (Sergio Cañadillas Pérez y Víctor Martín Alonso). Se deberían haber desarrollado la iteración 2 y 3 en la misma prioridad, pero se realizó primero esta iteración debido al retraso de la iteración 2.
Comenzamos antes de fecha la iteración debido a los dos compañeros de la iteración tenían más tiempo para dedicarse esa semana y no producir un retraso en las siguientes entregas.

Esta iteración la empezamos a desarrollar el 5 de Noviembre y finalizó el 9 de Noviembre, después de la tercera reunión y tras haber fijado una planificación. Se realizaron los diagramas de requisitos, casos de uso, análisis y diseño en sus correspondientes fechas y se subieron a la siguiente carpeta de Google Drive: https://drive.google.com/drive/folders/1n1bucA7EFIjuqg1ogbUJFFP_cwNZ2IkJ

## Fase de Requisitos

* Trabajadores: **Sergio Cañadillas Pérez y** **Víctor Martín Alonso**

**Diagrama de Requisitos:**

Se realizó después de la cuarta reunión, el día 5 de Noviembre se analizó la iteración 3 y se realizó el diagrama de requisitos. Se subió para que todos los/as integrantes del grupo vieran nuestra solución. Solo hubo una única versión, ya que todos los integrantes vieron que nuestra solución era la correcta.

Analizando las especificaciones mostradas en campus virtual, hemos encontrado dos requisitos funcionales que aparecen en el diagrama. Estos son los siguientes:

- Actualizar la base de datos de almacén.
- Aprovisionar el almacén.

Todo queda reflejado en el siguiente enlace: https://drive.google.com/file/d/11aGExv3P1GRZF20Nlafsw92YzZ48MWDE/view?usp=sharing

**Diagrama de Casos de Uso:**

Se subió el día 6 de Noviembre el diagrama de Casos de Uso. Se subió para que todos los/as integrantes del grupo vieran nuestra solución. Solo hubo una única versión, ya que todos los integrantes vieron que nuestra solución era la correcta.

Hemos encontrado 3 actores funcionales que aparecen en el diagrama. Estos son los siguientes:

- Almacén.
- Cocina.
- BBDD.

Hemos encontrado 4 casos de uso que lo realiza el sistema que aparecen en el diagrama. Estos son los siguientes:

- Actualizar almacén.
- Lanzar alarma.
- Actualizar bebida.
- Actualizar ingredientes.

Todo queda reflejado en el siguiente enlace: https://drive.google.com/file/d/11aGExv3P1GRZF20Nlafsw92YzZ48MWDE/view?usp=sharing

## Fase de Análisis

* Trabajadores: **Sergio Cañadillas Pérez y** **Víctor Martín Alonso**

**Diagrama clases de análisis:**

Se subió el día 7 de Noviembre el diagrama de Clases de Análisis. Se subió para que todos los/as integrantes del grupo vieran nuestra solución. Solo hubo una única versión, ya que todos los integrantes vieron que nuestra solución era la correcta.

Hemos encontrado 3 interfaces (boundary) que aparecen en el diagrama. Estas son las siguientes:

- IU_Camarero_Barra.
- IU_Cocina.
- IU_Almacén.

Hemos encontrado 2 controladores (control) que aparecen en el diagrama. Estos son los siguientes:

- Controlador_actualizar_bebidas.
- Controlador_actualizar_ingredientes.

Hemos encontrado 2 bases de datos (entity) que aparecen en el diagrama. Estas son las siguientes:

- Bebidas.
- Ingredientes.

Todo queda reflejado en el siguiente enlace: https://drive.google.com/file/d/1Ck_OUH33OUBMTRzCgWNa1a0xulj22OTR/view?usp=sharing

## Fase de Diseño

* Trabajadores: **Sergio Cañadillas Pérez y** **Víctor Martín Alonso**

**Diagrama de Clases de Diseño:**

Se realizó el día 8 de Noviembre con el diagrama de Clases de Diseño. Se subió para que todos los/as integrantes del grupo vieran nuestra solución. Solo hubo una única versión, ya que todos los integrantes vieron que nuestra solución era la correcta.

Lo hemos divido en vista-modelo-controlador.

Hemos encontrado 3 interfaces en el paquete de presentación que aparecen en el diagrama. Estas son las siguientes:

- IU_Camarero_Barra.
- IU_Cocina.
- IU_Almacén.

Hemos encontrado 7 clases en el paquete de dominio que aparecen en el diagrama. Estos son los siguientes:

- Gestor_almacén.
- Almacén.
- Gestor_cocina.
- Gestor_Camarero_Barra.
- Camarero_Barra.
- Cocina.
- Cocinero.

Hemos encontrado 1 base de datos en el paquete de persistencia que aparecen en el diagrama. Este es el siguiente:

- AgenteBBDD.

Todo queda reflejado en el siguiente enlace: https://drive.google.com/file/d/1HfqJczimwhtCpdgDy_IBsz3_gj8W_VUc/view?usp=sharing

El día 9 de Noviembre se cerraron los 3 issues, entregándose dentro del plazo establecido, aunque antes de fecha.


CAMBIOS REALIZADOS A DÍA 13 DE DICIEMBRE:

- Se ha añadido en la clase 'Gestor_almacén' el método 'Lanzar_alarma_bebidas' y se ha modificado el método que ya existía con anterioridad llamado 'lanzar_alarma' por 'lanzar_alarma_ingredientes'. Este cambio se ha realizado puesto que a la hora de realizar la implemenación de esta iteración, hemos decidido trabajarla basándonos en dos tablas totalmente distintas, una llamada 'ingredientes' y otra llamada 'bebidas', las cuales se encuentran en la base de datos. De esta forma resulta más cómodo acceder a las distintas tablas según la funcionalidad que se quiera efectuar.




## Fase de Implementación

* Trabajadoras: **Ana Díaz Muñoz y** **Guiomar Pareja de Diego**

Esta disciplina comenzó con la generación del código a través del diagrama de clases de diseño en Visual Paradigm que fue realizado por el equipo de trabajo 1. Esto se realizó el 27 de noviembre, día en el cual se subió el código generado a git.

El día 5 de Diciembre, se deja reflejado en el acta correspondiente a la reunión que comenzábamos con la implementación de esta iteración, la cual se entregó el día 13 de diciembre, a corde con la fecha prevista.

El código está dividido en las 3 capas correspondientes a Presentación, Dominio y Persistencia.

*En la capa de presentación nos encontramos con las 3 clases interfaces. Cada una de ellas tiene un método main que ejecuta los distintos métodos que se encuentran en los  gestores de la capa de dominio, según las funcionalidades necesarias para cada una de las interfaces.

*En la capa de dominio nos encontramos con las clases correspondientes a los gestores y a las entidades. En el gestor de almacén nos encontramos 4 métodos, uno para dar una alerta si faltan bebidas, otro para dar alerta si faltan ingredientes, otro para reponer el almacén de ingredientes y uno último para reponer el almacén de bebidas. En el gestor del camarero de barra nos encontramos un método que resta una bebida al stock correspondiente a la misma cuando se sirve. En el gestor de la cocina nos encontramos un método que resta un ingrediente al stock del mismo cuando se utiliza para cocinar.
Todos los datos se encuentran registrados en las tablas llamadas 'ingredientes' y 'bebidas' de la base de datos.

*En la capa de persistencia nada más que nos encontramos con la conexión a la base de datos del proyecto.



## Fase de Testing

* Trabajadoras: **Rosa María Sacedón Ortega y** **Marta Gallego Adán**

El grupo de trabajo 3 en la reunión ordinaria del día 13 de diciembre, empezaron a testear la implementación para el trabajo teórico 2 y para el laboratorio.
A día 20 de diciembre, aún no tienen la parte del testing correspondiente. Nos genera un error en el pom.xml cuando metemos el jacoco y el surfire para poder ejecutarlo. Estamos tratando de subsanarlo, pero no sabemos si nos va a dar tiempo a terminar el testing y realizar el mantenimiento. 



