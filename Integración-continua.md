
## Construción de imágenes y subida a Docker Hub

En nuestro grupo de trabajo se hace uso de Docker en ambito del desarrollo tal y como se detalla en el apartado del entorno de desarrollo. Aunque en la actualidad no lo usamos para un despliegue en producción, pensando en que en un futuro si se podría realizar los despliegues con Docker, se ha decididio subir nuestra imagen de Decide un repositorio de Docker Hub.

[Enlace a Docker Hub](https://hub.docker.com/r/danhidsan/decide_web)

Una imagen de docker de Docker debe ser construida en alguna máquina para su posterior subida a nuestro repositorio de Docker Hub. Existen varias alternativas como, usar Travis CI para construir la imagen, usar Jenkins o tener nuestra propia máquina para construir las imagenes para su posterior subida a Docker Hub.

En primera instancia el equipo de trabajo decidió utilizar Travis CI para generar las imagenes de Docker. Cada vez que se hacía un commit a la rama "master" del repositorio y despues de que se pasen los test unitarios pertinentes, Travis CI ejecutaría un script en bash que creaba una nueva versión de la imagen "decide_web" y la subía a Docker Hub. Debido a que encontramos diversos problemas para realizar esta automatización decidimos explorar otra vías mas sencillas.

Por tanto, tras un tiempo de investigación descubrimos que el propio repositorio de Docker Hub tiene una herramienta de automatización mediante la que podemos programar construcciones de imagenes según se hangan cambios en nuestro repositorio.

![Captura 1 Docker Hub](./images/dockerhub1.png)                                                                         *Figura 1: Linea temporal de construcciones*
![Captura 2 Docker Hub](./images/dockerhub2.png)                                                                         *Figura 2: Configuración de construcciones*
![Captura 3 Docker Hub](./images/dockerhub3.png)                                                                         *Figura 3: Historial de construcciones*

Tal y como se muestra las tres Figuras anteriores, hemos creado una construcción automática del código que se encuentra alojado en nuestro repositorio de GitHub. GitHub se comunica con Docker Hub a través de un "web hook", por lo que hemos configurado en que cada vez que se haga un cambio en la rama "master" se haga una construcción de la imagen de Docker de Decide.

## Ejecución de test unitarios

Una parte importante del desarrollo software es el desarrollo de test unitarios para comprobar fallos a nivel de código que puedan producirse durante el desarrollo del software. Con el fin de que el desarrollo entre los integrantes del equipo de trabajo sea mas seguro, cada vez que se haga un cambio del código en el repositorio, se deben ejecutar los test pertinentes para asegurarnos de que todo funciona correctamente.

Este proceso de ejecución de los test se ha automatizado usando la herramienta de integración continua Travis CI, de forma que cada vez que hacemos un cambio en la rama "master" de nuestro repositorio, GitHub notifica a Travis a través de un "web hook" y Travis ejecuta los test que hemos definido previamente en el código.

![Ejemplo test de Travis](./images/travis1.png)                                                                          *Figura 4: Ejemplo de tests ejecutados en Travis*

En la Figura 4 se detalla un conjunto de test ejecutados por Travis que son finalizados con éxito. Una vez finalizados los test, Travis notificarará a GitHub tanto si los test han sido buenos como si han sido malos.

## Despliegue automatizado

En los dos apartados anteriores hemos comentado dos herramientas que se pueden conectar con GitHub a través de "web hook", para el despliegue también hemos utilizado una herramienta que tiene la posibilidad de conectarse con GitHub, y esta es Heroku. 

Heroku nos permite conectarnos con GitHub. En nuestro caso hemos configurado que cada vez que se haga un cambio en la rama "master" de nuestro repositorio y estos cambios hayan pasado todos los tests ejecutados por Travis, se realice un construcción del proyecto y un despliegue en Heroku.

![Conexión Heroku-GitHub](./images/heroku.png)
*Figura 5: Muestra de la conexión entre Heroku y GitHub*

En la Figura 5 se detalla como Heroku se ha conectado a nuestro repositorio del proyecto.