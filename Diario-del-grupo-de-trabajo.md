En esta pagina se irá añadiendo el diario del grupo, con los acontecimientos mas importantes que vayan ocurriendo durante el desarrollo del proyecto.

* [17-11-2018] Se ha seleccionado por parte del equipo de trabajo cuales serán las modificaciones que se le van a aplicar al sistema. En principio las primeras modificaciones serán las siguientes:
  
  * Panel de control de control general, con información en tiempo real, por sexo, por IP, por región, etc. Esto estará relacionado con el subsistema de censo.
  * Edición del voto por parte de los votantes.
  * Realización de backups de votaciones.
  * Definir despliegue con docker para desarrollo y producción

* [23-11-2018] Se ha decidido como será el proceso de gestión del código fuente, tanto a nivel interno del equipo de trabajo,como a nivel general del sub-grupo Decide-Ganímedes. La documentación de como se llevará a cabo dicho proceso se encuentra en la wiki de nuestro proyecto.

* [24-11-2018] Reunión interna del equipo de trabajo. En dicha reunión se han tratado los siguientes temas:
  
  * Se han aceptado las propuestas de cambio sobre el sistema que se había hablado con anterioridad. Ademas se ha dejado claro que será posible introducir nuevas propuestas de cambio.
  * Se ha planificado la defensa del Milestone 1 que tendrá lugar el martes 27 de noviembre

* [27-11-2018] El equipo de trabajo ha asistido a la revisión del Milestone 1

  * El profesor ha validado la documentación que se dispone en la wiki del equipo de trabajo para la gestión de la configuración.
  * El profesor ha validado las modificaciones que se han propuesto sobre el sistema, pero no ve clara la edición de votos en el sistema. También ha comentado que es posible que necesitemos implementar mas funcionalidad para que podamos alcanzar los requerido en la asignatura.

* [08-12-2018] Se ha creado un entorno de desarrollo con Docker para el equipo de trabajo
  
* [10-12-2018] Se ha propuesto una nueva funcionalidad: Envio de notificación cuando se ha almacenado el voto. Se ha pensado en dos alternativa:
  *  Enviar la notificación por correo electrónico. Para esta opción habría que comprobar que se almacena el email del usuario.
  *  Enviar la notificación a través del panel de django.

* [13-12-2018] Se ha validado el entorno de desarrollo creado con Docker para el equipo de trabajo

* [16-12-2018] Se ha empezado a trabajar en la funcionalidad de enviar una notificación cuando se ha almacenado el voto.

* [16-12-2018] Se ha propuesto una nueva funcionalidad para compartir por tus redes sociales que se ha participado en una votación.

* [21-12-2018] El equipo de trabajo ha asistido a la revisión del Milestone 2.

  * El profesor ha validado las implementaciones que tenemos hechas hasta el momento, haciendo incapié en que es demasiado poca funcionalidad para alcanzar el objetivo de la asignatura.
  * El profesor nos ha marcado como ensencial la integración con los demas equipos de trabajo de ganímedes lo antes posible.
  * Por ultimo nos ha incidido en que deberíamos hacer mas uso de la integración continua, tanto con Docker Hub como con Travis. Además nos ha pedido que utilicemos algun mecanismo de despliegue distinto a Heroku.

* [23-12-2018] Se han hecho cambios en la integración continua del proyecto. Ahora se hace uso de Docker Hub integrandolo en Travis CI, de forma que cada vez que se hace un cambio en la rama master se sube una construcción de la imagen decide_web a Docker Hub.

* [30-12-2018] Se ha tenido una reunión con los cordinadores de los demás grupos de Ganímedes con el fin crear una hoja de ruta para la solución de varios problemas obtenidos de la integración entre todos los grupos. Una vez terminada la reunión se ha integrado todos los cambios que hay en el repositorio padre en la rama master de nuestro repositorio decide-ganimedes-almacenamiento

* [03-01-2018] Se ha desplegado el sistema Decide en una instancia de Amazon EC2. El despliegue por el momento se hace de forma manual con docker con intención de automatizarlo con Travis CI. 