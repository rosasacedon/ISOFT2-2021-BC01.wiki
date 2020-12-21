[Todo el proyecto se junto en un único archivo .vpp. Más tarde terminamos de entender a lo que se refería Ismael y generamos, de manera separada los archivos .vpp correspondientes a cada una de las fases. Por ejemplo, para la fase de requisitos se ha generado un archivo vpp en el que se incluye el diagrama de requisitos y el diagrama de casos de uso.]

El desarrollo de esta iteración se lleva a cabo gracias al trabajo de todos los empleados y empleadas. 
El trabajo queda dividido de la siguiente manera:

    Fase de requisitos -> Diagrama de Requisitos y de Casos de Uso -> Equipo de trabajo 3 [Rosa y Marta]
    Fase de análisis -> Diagrama de Análisis -> Equipo de trabajo 2 [Ana y Guiomar]
    Fase de diseño -> Diagrama de Clases de Diseño ->Equipo de trabajo 1 [Sergio y Víctor]

Todos los diagramas quedan subidos a sus correspondientes carpetas de Google Drive antes del día 9 de Diciembre de 2020. 

## Fase de Requisitos

* Trabajadores: **Marta Gallego Adán y** **Rosa María Sacedón Ortega**

**Diagrama de Requisitos:**

Empezamos a trabajar el 14 de noviembre, justo después de la quinta reunión semanal. Para poder desarrollar el diagrama de requisitos, hemos leído detalladamente el documento publicado en campus virtual y, de esta forma, distinguimos cinco requisitos funcionales. 
   
   * Cerrar pedido. Para poder imprimir el ticket final, primero tenemos que cerrar el pedido.

   * Getión estado. Debemos controlar el paso de un estado a otro cuando se finaliza el pedido y se paga la cuenta; y así, poder empezar a preparar la mesa para los siguientes clientes.

   * Imprimir cuenta. Se pasará al cliente el ticket que contenga el total a pagar. 

   * Pagar la cuenta. Existen dos formas diferentes con las que el cliente puede pagar en el restaurante, en efectivo o tarjeta. 

   * Montar la mesa. Se recoge la mesa y se prepara para la siguiente reserva.

Cuando mostramos la solución a los compañeros les pareció que estaba todo correcto y por eso sólo hay una única versión del .vpp.
Toda queda reflejado en la siguiente carpeta de Google Drive: https://drive.google.com/drive/folders/1BY3QDl-Dlx0G-SsDcEimMJF27IYvsFY9

**Diagrama de Casos de Uso:**

Empezamos a trabajar justo al instante de acabar con el diagrama de Requisitos. Decidimos hacer estos dos diagramas el mismo día aunque nos llevase más tiempo, pero durante esa semana de entrega teníamos exámenes de otras asignaturas y más trabajos a entregar. 

Hemos diferenciado al actor <<camarero>> que se va a encargar de cerrar el pedido para poder imprimir la cuenta y va a terminar de montar la mesa. Por otro lado, tenemos el actor <<Clietes>> cuya única acción va a ser pagar la cuenta. Y, finalmente, tenemos el actor <<mesa>> quien va a ir cambiando de estado. 

Enlace: https://drive.google.com/drive/folders/1BY3QDl-Dlx0G-SsDcEimMJF27IYvsFY9 

Sólo hay una versión del diagrama de Casos de Uso porque cuando mostramos nuestro diagrama a los demás miembros del equipo, nos dieron su visto bueno.

## Fase de Análisis

* Trabajadores: **Ana Díaz Muñoz y** **Guiomar Pareja de Diego**

**Diagrama de Clases de Análisis de la parte estática:**

Comenzamos a trabajar el día 15 de noviembre en esta disciplina y finalmente entregamos el diagrama el día 16 de noviembre, cerrando con ello el issue correspondiente.

La realización fue la siguiente:

*IU_Camarero e IU_Cliente: realizan las funciones de las clases interfaces.

*Marcar_mesa_libre, Confirmar_pago, Imprimir_cuenta, Solicitar_cuenta, Marcar_mesa_preparando, Cerrar_pedido, Marcar_mesa_esperando_cuenta: realizan las funciones de las clases de control.

*Mesa y Cuenta: realizan las funciones de las clases entidades.

Podemos encontrar el diagrama de clases de análisis de la parte estática en el siguiente enlace: https://drive.google.com/drive/folders/19V458oNixTNuUPq_RToXeiMognWSZIjQ

## Fase de Diseño

* Trabajadores: **Sergio Cañadillas Pérez y** **Víctor Martín Alonso**

**Diagrama de Clases de Diseño:**

Se empezó a desarrollar el día 14 de Noviembre con el diagrama de Clases de Diseño. Se subió para que todos los/as integrantes del grupo vieran nuestra solución. Solo hubo una única versión, ya que todos los integrantes vieron que nuestra solución era la correcta.

Lo hemos divido en vista-modelo-controlador.

Hemos encontrado 1 interfaz en el paquete de presentación que aparecen en el diagrama. Esta es la siguiente:

- IU_camarero.

Hemos encontrado 5 clases en el paquete de dominio que aparecen en el diagrama. Estos son los siguientes:

- gestor_camarero.
- camarero.
- cliente.
- mesa.
- cuenta.

Hemos encontrado 1 base de datos en el paquete de persistencia que aparecen en el diagrama. Este es el siguiente:

- AgenteBBDD.

Todo queda reflejado en el siguiente enlace: https://drive.google.com/drive/folders/1FtJcul31dMVZo-ksnzs0IhXmpU5sQEON

El día 15 de Noviembre se cerró el issue, entregándose dentro del plazo establecido, aunque antes de fecha.

## Implementación

Empleados: **Sergio Cañadillas Pérez y** **Víctor Martín Alonso.**

El grupo de trabajo 1 en la reunión extraordinaria del día 15/12 comunicaron las clases y métodos que tenían que implementar.
Esta fase empezó el día 19/11 con la generación del código que genera el diagrama de clases de diseño del archivo .vpp y se subió al repositorio la primera versión del código generado por el módulo maven. Empezamos a comprobar qué teníamos y que nos faltaba para reutilizar clases ya existentes y el mismo día a lo largo del día subimos al repositorio la versión 1.0.0 del código. Después de un parón, seguimos trabajando con la versión 1.0.0 y subimos al repositorio la versión 1.0.1 del código. Seguimos trabajando con la versión 1.0.1 y subimos al repositorio la versión 1.0.2 del código. 
Hicimos otro parón y por la tarde seguimos trabajando con la versión 1.0.2 y subimos al repositorio la versión 1.0.3 del código. Por la noche seguimos trabajando con la versión 1.0.3 y acabamos la implementación, cerrando el issue.


## Testing

* Trabajadores: **Ana Díaz Muñoz** y **Guiomar Pareja De Diego**.

Comenzamos a realizar el testing el sábado 19, puesto que teníamos fecha de entrega ese mismo domingo. Por la mañana hicimos el pom y por la tarde me conecté (Ana) con Marta, ya que me pidió ayuda para hacer el testing de la iteración 1 y lo fuimos haciendo a la vez. Analizando el código de la iteración 4 me dí  cuenta de que había varias redundancias, como por ejemplo asignar una mesa a un camarero y a su vez asignar un camarero a una mesa. Aún así, realicé el testing de los setters y getters con JUnit, dejando lo demás puesto que no teníamos mucho tiempo. A la hora de ejecutar el Junit Test Case daba muchos fallos en el código de la implementación y al encontrarnos sin soluciones ni ayuda por parte del equipo que lo implementó decidimos dejarlo así.