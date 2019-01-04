
## Construción de imágenes y subida a Docker Hub

En nuestro grupo de trabajo se hace uso de Docker en dos ambitos, en desarrollo y en producción. Se ha creado una imagen de docker para desarrollar en nuestra máquina local y otra imagen para el despliegue.

La imagen del despliegue debe de ser construida en alguna parte, con el fin de que puedan ser lanzados los diferentes contenedores necesarios para que Decide funcione correctamente. Por lo que se ha creado un repositorio en [Docker Hub](https://hub.docker.com/r/danhidsan/decide_web), donde se almacenará nuestra imagen de Decide.  

Para construir dicha imagen se ha decidido utilizar Travis CI. Cada vez que se haga un commit a la rama "master" del repositorio y despues de que se pasen los test unitarios pertinentes, Travis CI ejecutará un script en bash que construirá una nueva versión de la imagen "decide_web" y la subirá a Docker Hub.

El script se llama "docker_push.sh" y tiene el siguiente contenido:

~~~bash
  #!/bin/bash
  echo "$DOCKER_HUB_PASS" | docker login "$DOCKER_HUB_USER" --password-stdin
  docker build ./docker
  docker tag decide_web danhidsan/decide_web
  docker push danhidsan/decide_web
~~~

Las variables $DOCKER_HUB_PASS Y $DOCKER_HUB_USER se encontrarán configuradas en la opción de almacenar variables que tiene Travis CI. 
