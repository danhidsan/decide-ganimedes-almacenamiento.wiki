En esta pagina se irá añadiendo el diario del grupo, con los acontecimientos mas importantes que vayan ocurriendo durante el desarrollo del proyecto.

* [17-11-2018] Se ha seleccionado por parte del equipo de trabajo cuales serán las modificaciones que se le van a aplicar al sistema. En principio las primeras modificaciones serán las siguientes:
  
  * [Panel de control de control general, con información en tiempo real, por sexo, por IP, por región, etc. Esto estará relacionado con el subsistema de censo](https://github.com/danhidsan/decide-ganimedes-almacenamiento/issues/3).
  * [Edición del voto por parte de los votantes](https://github.com/danhidsan/decide-ganimedes-almacenamiento/issues/2).
  * [Realización de backups de votaciones](https://github.com/danhidsan/decide-ganimedes-almacenamiento/issues/1).
  * Definir despliegue con docker para desarrollo y producción

* [23-11-2018] Se ha decidido como será el proceso de gestión del código fuente, tanto a nivel interno del equipo de trabajo,como a nivel general del sub-grupo Decide-Ganímedes. La documentación de como se llevará a cabo dicho proceso se encuentra en la wiki de nuestro proyecto. Documentación generada por [Daniel Hidalgo](https://github.com/danhidsan).

* [24-11-2018] Reunión interna del equipo de trabajo. En dicha reunión se han tratado los siguientes temas:
  
  * Se han aceptado las propuestas de cambio sobre el sistema que se había hablado con anterioridad. Ademas se ha dejado claro que será posible introducir nuevas propuestas de cambio.
  * Se ha planificado la defensa del Milestone 1 que tendrá lugar el martes 27 de noviembre

* [27-11-2018] El equipo de trabajo ha asistido a la revisión del Milestone 1

  * El profesor ha validado la documentación que se dispone en la wiki del equipo de trabajo para la gestión de la configuración.
  * El profesor ha validado las modificaciones que se han propuesto sobre el sistema, pero no ve clara la edición de votos en el sistema. También ha comentado que es posible que necesitemos implementar mas funcionalidad para que podamos alcanzar los requerido en la asignatura.

* [02-12-2018] Terminada la [funcionalidad de modificación de un voto por parte del votante](https://github.com/danhidsan/decide-ganimedes-almacenamiento/issues/2). Cambio realizado por [Daniel Hidalgo](https://github.com/danhidsan). Se ha hecho el pull request. En la revisión de dicho pull request se ha detectado por parte del equipo de trabajo que dicha funcionalidad no era necesario, puesto que en el sistema actual ya era posible realizar dicha acción. Se ha rechazado la funcionalidad.

* [08-12-2018] Se ha creado un entorno de desarrollo con Docker para el equipo de trabajo. En principio, este entorno no estará subido en el repositorio del equipo, con el fin de incluir ficheros que no son necesarios en el repositorio general. Este entorno de desarrollo constará de 2 ficheros, un fichero "Dockerfile" y otro "docker-compose.yml". La persona que crea conveniente utilizar un entorno de desarrollo con Docker, tendrá que acceder al [repositorio del entorno de desarrollo](https://github.com/danhidsan/decide-docker-dev-enviroment) clonarlo y seguir las instrucciones detalladas en dicho repositorio.
  
* [10-12-2018] Se ha propuesto una nueva funcionalidad: [Envio de notificación cuando se ha almacenado el voto](https://github.com/danhidsan/decide-ganimedes-almacenamiento/issues/13). Dicha nueva funcionalidad fue propuesta por [María Jiménez](https://github.com/marjimveg1) y [Julia García](https://github.com/julgargal), y aceptada por los demas integrantes del equipo de trabajo. La incidencia será asignada a [María Jiménez](https://github.com/marjimveg1) y [Julia García](https://github.com/julgargal). Se ha pensado en dos alternativa:
  * Enviar la notificación por correo electrónico. Para esta opción habría que comprobar que se almacena el email del usuario.
  * Enviar la notificación a través del panel de django.

* [10-12-2018] Terminada y añadidos los cambios a la rama "master" de la [funcionalidad que permite hacer backups de votaciones](https://github.com/danhidsan/decide-ganimedes-almacenamiento/issues/1). Dicha funcionalidad ha sido implementada por [Daniel Hidalgo](https://github.com/danhidsan). Se detalla en el siguiente [Pull request](https://github.com/danhidsan/decide-ganimedes-almacenamiento/pull/12) 

* [16-12-2018] Se ha propuesto una nueva funcionalidad para [compartir por tus redes sociales que se ha participado en una votación](https://github.com/danhidsan/decide-ganimedes-almacenamiento/issues/17). Dicha nueva funcionalidad fue propuesta por [María Jiménez](https://github.com/marjimveg1) y [Julia García](https://github.com/julgargal), y aceptada por los demas integrantes del equipo de trabajo. La incidencia será asignada a [María Jiménez](https://github.com/marjimveg1) y [Julia García](https://github.com/julgargal).

* [21-12-2018] El equipo de trabajo ha asistido a la revisión del Milestone 2.

  * El profesor ha validado las implementaciones que tenemos hechas hasta el momento, haciendo incapié en que es demasiado poca funcionalidad para alcanzar el objetivo de la asignatura.
  * El profesor nos ha marcado como ensencial la integración con los demas equipos de trabajo de ganímedes lo antes posible.
  * Por ultimo nos ha incidido en que deberíamos hacer mas uso de la integración continua, tanto con Docker Hub como con Travis. Además nos ha pedido que utilicemos algun mecanismo de despliegue distinto a Heroku.

* [21-12-2018] El equipo de trabajo analiza el feedback obtenido de la revisión del milestone 2 y decide implementar una nueva funcionalidad con el fin de alcanzar el objetivo de la asignatur.
  * Añadir [Base de Datos no relacional MongoDB al subsistema de almacenamiento de votos](https://github.com/danhidsan/decide-ganimedes-almacenamiento/issues/19).

La nueva funcionalidad se ha asignado a [Joaquin Pérez](https://github.com/joaquinperez94).

* [22-12-2018] Desde el repositorio general se nos genera una [incidencia](https://github.com/decide-ganimedes/decide-ganimedes/issues/18) que tiene que ver con nuetro subsistema. Esta incidencia tiene que ver con el almacenamiento de varios votos de forma simultanea. En primera instancia esta funcionalidad va a ser desarrollada por [María Jiménez](https://github.com/marjimveg1).

* [22-12-2018] Terminadas todas las implementaciones relacionada con la [incidencia del panel de control en tiempo de votación](https://github.com/danhidsan/decide-ganimedes-almacenamiento/issues/3). Se han implementado las llamadas a la API de almacenamiento que eran requeridas por el sub-sistema de visualización. Esta funcionalidad has sido implementada al completo por [Joaquin Pérez](https://github.com/joaquinperez94). Se puede comprobar en el [Pull request 1](https://github.com/danhidsan/decide-ganimedes-almacenamiento/pull/14) y [Pull request 2](https://github.com/danhidsan/decide-ganimedes-almacenamiento/pull/18)

* [23-12-2018] Se han hecho cambios en la integración continua del proyecto. Ahora se hace uso de Docker Hub integrandolo en Travis CI, de forma que cada vez que se hace un cambio en la rama master se sube una construcción de la imagen decide_web a Docker Hub. Cambio realizado por [Daniel Hidalgo](https://github.com/danhidsan).

* [24-12-2018] Se ha completado la nueva funcionalidad de una [incidencia](https://github.com/decide-ganimedes/decide-ganimedes/issues/18) del repositorio padre. En dicha funcionalidad era necesario poder almacenar varios votos de forma simultanea. Esta funcionalidad fue empezada por [María Jiménez](https://github.com/marjimveg1) y posteriormente terminada por [Daniel Hidalgo](https://github.com/danhidsan). Se detalla en el siguiente [Pull request](https://github.com/danhidsan/decide-ganimedes-almacenamiento/pull/23)

* [30-12-2018] El [cordinador de nuestro grupo de trabajo](https://github.com/danhidsan), ha tenido una reunión con los cordinadores de los demás grupos de Ganímedes con el fin crear una hoja de ruta para la solución de varios problemas obtenidos de la integración entre todos los grupos. Una vez terminada la reunión se ha integrado todos los cambios que hay en el repositorio padre en la rama master de nuestro repositorio decide-ganimedes-almacenamiento.

* [03-01-2018] Se ha desplegado el sistema Decide en una instancia de Amazon EC2. El despliegue por el momento se hace de forma manual con docker con intención de automatizarlo con Travis CI. Cambio realizado por [Daniel Hidalgo](https://github.com/danhidsan).

* [12-01-2019] Se ha terminado la [implementación de la base de datos no relacional en el subsistema de almacenamiento de votos](https://github.com/danhidsan/decide-ganimedes-almacenamiento/issues/19). Ahora los votos se almacenarán en una base de datos MongoDB. Esta implementación ha sido realizada por [Joaquin Pérez](https://github.com/joaquinperez94). Se detalla en el siguiente [Pull request](https://github.com/danhidsan/decide-ganimedes-almacenamiento/pull/28).

* [12-01-2018] Se ha decidido que la construcción de imagenes de Docker, se haga directamente en Docker Hub. Cada vez que se hac una subida a la rama "master" de nuestro repositorio, comienza en Docker Hub una nueva construcción de la imagen llamada "danhidsan/decide_web". Anteriormente esta construcción se realizaba usando Travis CI, pero debido a varios problemas se investigó una solución mas sencilla. Cambio realizado por [Daniel Hidalgo](https://github.com/danhidsan).

* [12-01-2018] Como hemos comentado anteriormente, se ha intentado automatizar el despligue de Decide en una instancia EC2 de Amazon AWS. Por falta de tiempo no ha sido posible llevar a cabo dicha automatización, por lo que el equipo ha decidido hacer el despliegue de Decide con Heroku y la automatización del despliegue se ha configurado con las herramientas que proporciona GitHub para integrase con Heroku. Conclusión, el sistema esta desplegado en Heroku, pero como mejora futura se ha pensado implementar este despliegue en una instancia de Amazon AWS. La configuración del despliegue has sido realizado por [Daniel Hidalgo](https://github.com/danhidsan).

* [12-01-2018] Se ha configurado la creación de releases automáticas desde Travis CI. Dicha configuración ha sido realizada por [Daniel Hidalgo](https://github.com/danhidsan).