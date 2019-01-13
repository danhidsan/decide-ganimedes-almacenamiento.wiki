## Gestión de la entrega

La gestión de las entregas se ha automatizado por completo con la herramienta de integración continua Travis CI. Para realizar dicho proceso se han cogido los cambios realizados por *decide-ganimedes-autenticación* en *decide-ganimedes* en el fichero .travis.yml.

A parte de los cambios del travis.yml también se han aplicacdo los cambios necesarios en la configuración de Travis para que hiciera el despliegue de la entrega en GitHub. Se han añadido las siguientes variables en la configuración de Travis:

- DEPLOY_TRAVIS: 0 para desactivar la automatización o 1 para activarla. 
- USER_TRAVIS: Nombre de usuario del coordinador en GitHub.
- EMAIL_TRAVIS: Correo electrónico del coordinador en GitHub.
- MILESTONE_TRAVIS: Número del milestone actual.
- NOMBRE_ZIP: Nombre que se le dará al .zip asociado a la entrega.
- RAMA_TRAVIS: Rama del repositorio desde la que se creará la entrega al hacer push.
- TOKEN_TRAVIS: Token personal del coordinador.

![Variables Travis](./images/travis2.png)                                                                                *Figura 1: Variables configuradas en Travis*

En la Figura 2 se muestra como se añaden las variables anteriormente comentadas a la configuración de nuestro Travis.

Por tanto, cada vez que hagamos algún cambio en la rama "master", Travis generará una entrega y la subirá a GitHub. En dicha entrega se generará un zip llamado "decide.zip" y nombrará una tag con el formato [$MILESTONE_TRAVIS].0.[$TRAVIS_BUILD_NUMBER]-[$YEAR], donde *$MILESTONE_TRAVIS* es una de las variables explicadas mas arriba y donce *$TRAVIS_BUILD_NUMBER* y *$YEAR* son variables propias de Travis CI.

Para acceder a los entregables generados se deberá acceder a la pestaña "release" de GitHub.

![Ejemplo ubicación release](./images/github.png)                                                                        *Figura 2: Ubicación de releases*

## Gestión del Despliegue

Como se explica en el apartado de despliegue del documento de [Integración Continua](https://github.com/danhidsan/decide-ganimedes-almacenamiento/wiki/Integraci%C3%B3n-continua) de esta wiki, hacemos un despliegue automático por cada cambio que se haga en la rama "master".

Para la realización del despliegue se ha utilizada la configuración subida por los compañeros de *decide-ganimedes-autenticacion* a *decide-ganimedes*, y en nuestro grupo de trabajo hemos tenido que hacer las siguientes modificaciones para adpatarlo a nuestra solución:

1. Añadir el comando de "migrate" para nuestra base de datos Mongo al archivo "Procfile" tal y como se muestra en la Figura 3.

  ![Procfile heroku](./images/procfile.png)                                                                              *Figura 3: Ejemplo de procfile*

2.Añadir un nuevo "addon" de MongoDB a la configuración de Heroku, tal y como se muestra en la Figura 4

  ![Addon Heroku](./images/heroku2.png)                                                                                  *Figura 4: Muestra del nuevo addon de heroku*

3.Configurar el archivo "local_settings_heroku" con la configuración de nuestra base de datos de MongoDB tal y como se muestra en la Figura 5.

  ![local settings heroku](./images/local_settings.png)                                                                  *Figura 5: Muestra del local settings para Heroku*