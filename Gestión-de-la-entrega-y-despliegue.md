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

Figura 1
![Variables Travis](./images/travis2.png)

En la Figura 2 se muestra como se añaden las variables anteriormente comentadas a la configuración de nuestro Travis.

Por tanto, cada vez que hagamos algún cambio en la rama "master", Travis generará una entrega y la subirá a GitHub. En dicha entrega se generará un zip llamado "decide.zip" y nombrará una tag con el formato [$MILESTONE_TRAVIS].0.[$TRAVIS_BUILD_NUMBER]-[$YEAR], donde *$MILESTONE_TRAVIS* es una de las variables explicadas mas arriba y donce *$TRAVIS_BUILD_NUMBER* y *$YEAR* son variables propias de Travis CI.

Para acceder a los entregables generados se deberá acceder a la pestaña "release" de GitHub.

Figura 2
![Ejemplo ubicación release](./images/github.png)

## Gestión del Despliegue

Como se explica en el apartado de despliegue del documento de [Integración Continua](https://github.com/danhidsan/decide-ganimedes-almacenamiento/wiki/Integraci%C3%B3n-continua) de esta wiki, hacemos un despliegue automático por cada cambio que se haga en la rama "master".
