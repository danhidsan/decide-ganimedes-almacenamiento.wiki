# Decide Ganímedes, Subsistema de Almacenamiento

## Índice

**1.** Resumen  
**2.** Introducción y contexto  
**3.** Descripción del sistema  
**4.** Planificación del proyecto  
**5.** Entorno de desarrollo  
**6.** Gestión de incidencias  
**7.** Gestión de depuración  
**8.** Gestión del código fuente  
**9.** Gestión de la construcción e integración continua  
**10.** Gestión de liberaciones, despliegue y entregas  
**11.** Mapa de herramientas  
**12.** Ejercicio de propuesta de cambio  
**13.** Conclusiones y trabajo futuro  

## Grupo 1

## ID de Opera: 122

## Miembros del grupo

- García Gallego, Julia: 3
- Hidalgo Sanchez-Noriega, Daniel: 5
- Jiménez Vega, María: 3
- Rodriguez Pérez, Jose Joaquin: 4

## Enlaces de interés

- Presentación exlicativa sistema decide: [presentación](https://1984.lsi.us.es/wiki-egc/images/egc/6/6e/00-Decide1718.pdf)

- Repositorio del grupo: [repositorio](https://github.com/danhidsan/decide-ganimedes-almacenamiento)

## 1. Resumen

En el trabajo llevado a cabo por Decide Ganimedes Almacenamiento se ha gestionado todo lo relacionado con la base de datos que ya estaba implementada en el sistema, así como la nueva base de datos que ha sido implementada.
Se han llevado a cabo mejoras como:
-La implementación de llamadas API por la que se realizan consultas mediante el método GET al modulo store y se devuelve los datos solicitados.
-Se ha implementado la funcionalidad de poder realizar backups de la base de datos.
-Implementación de una nueva base de datos NoSQL como es MongoDB trabajando simultáneamente con PostgreSQL.
-Se ha desplegado el sistema en Amazon AWS.

## 2. Introducción y contexto

Los sistemas de almacenamiento  cada vez cobran más importancia debido a la gran cantidad de datos que se generan. Los dos tipos principales de base de datos en la actualidad son SQL y NoSQL, este último con una tendencia al alza debido a su gran escalabilidad y rendimiento que ofrecen frente a las base de datos SQL.
Es por ello que se ha decido implementar en el sistema decide, una base de datos NoSQL como es mongoDB, así conseguiremos aumentar el rendimiento del sistema y, además, será un sistema mucho más flexible a la hora de almacenar votos.
Como cambiar la estructura de un sistema completo ya implementado para todos sus módulos en lo que a sistema de almacenamiento se refiere era una tarea muy compleja, se decidió implementar mongoDB para un sólo módulo, así, el sistema trabajaría con mongoDB(NoSQL) y postgreSQL(SQL) simultáneamente.
Las copias de seguridad de base de datos también son un punto muy importante en la actualidad, ya que los datos tienen un gran valor y no se debe de minimizar el riesgo a la pérdida por completo de ellos. Es por ello que se ha implementado la posibilidad de realizar backups de la base de datos para, en caso de pérdida de datos u otros errores que nos hicieran perder la información, pudiésemos recuperarla.

## 3. Descripción del sistema

Decide Ganimedes Almacenamiento es una aplicación web desarrollada en lenguaje Python bajo el framework de Django enfocado a realizar votaciones. La aplicación se constituye por varios módulos independientes interconectados entre sí como se puede ver en la _Figura 1_.
![image](https://i.imgur.com/jlC7VmX.jpg)  
_Figura 1: Esquema de los módulos del sistema Decide_   

- Base: Implementa funcionalidades comunes.
- Authentication: Mediante el que los usuarios pueden autenticarse.
- Census: Relacionado con el módulo de authentication y guarda quién puede votar y quién ha votado.
- Voting: Implementa la definición de las votaciones.
- Booth: Cabina de votación donde entrará el votante para emitir su voto.
- Mixnet: Encargada de la parte de criptografía.
- Postprocesado: Con los números obtenidos en el recuento se genera un resultado coherente.
- Visualización: Visualizador de los datos emitidos por postprocesado.

### Principales cambios realizados

Aunque todas las tareas principales y segundarias se encuentran detalladas en las columnas de nuestro tablero kanban, detallamos las principales tareas que se han llevado a cabo en nuestro proyecto a modo de interaciones funcionales.

**1.** **Implementación de una base de datos no relacional MongoDB:** Se ha realizado la implementación de una base de datos MongoDB unicamente en el sub-sistema de almacenamiento de votos. Ahora, los votos se almacenan en una base de datos MongoDB, mientras que los demas datos de nuestro sistema siguen almacenandose en una base de datos PostgreSQL. Funcionalidad implementada por [Joaquín Pérez](https://github.com/joaquinperez94). [Link de la incidencia](https://github.com/danhidsan/decide-ganimedes-almacenamiento/issues/19)

**2.** **Realización de backups de las votaciones:** Se ha implementando una funcionalidad en la interfaz de administración de Django mediante la cual, es posible descargar un zip con la votaciones que se han seleccionado en el listado de las mismas. Funcionalidad implementada por [Daniel Hidalgo](https://github.com/danhidsan). [Link de la incidencia](https://github.com/danhidsan/decide-ganimedes-almacenamiento/issues/1)

**3.** **Cambios necesarios en la API para implementar un panel de control en tiempo de votación:** Acordamos con el sub-sistema de visualización los cambios que eran necesarios en nuestra API con el fin de poder implementar el panel de administración mencionado. Se han implementado varias llamadas nuevas a nuestra API que proporcionan los datos necesarios al sub-sistema de visualización. Funcionalidad implementada por [Joaquín Pérez](https://github.com/joaquinperez94). [Link de la incidencia](https://github.com/danhidsan/decide-ganimedes-almacenamiento/issues/3)

**4.** **Implementación de la votación múltiple en el sistema:** Desde el sub-sistema de cabina de votación se nos comunicó que era necesario un cambio en nuestra API para desarrollar esta funcionalidad. Dicho cambio consistía en hacer que fuera posible el almacenamiento de varios votos de forma simultanea. Funcionalidad implementada por [Daniel Hidalgo](https://github.com/danhidsan). [Link de la incidencia](https://github.com/danhidsan/decide-ganimedes-almacenamiento/issues/20)

## 4. Planificación del proyecto

Con respecto a la planificación se han tenido en cuenta las distintas ponderaciones que cada integrante del grupo había elegido para el proyecto:  

| Integrante        | Nivel Implicación |
| ----------------- | ----------------- |
| [Hidalgo Sánchez Noriega, Daniel](https://github.com/danhidsan)        | 70% |
| [Rodríguez Pérez Jośe Joaquín](https://github.com/joaquinperez94)      | 65% |
| [Jiménez Vega María](https://github.com/marjimveg1)                    | 55% |
| [RGarcía Gallego Júlia](https://github.com/julgargal)                  | 55% |

Para el reparto de tareas se ha usado las propias "issues" que nos proporciona GitHub. Además,por haber utilizado el sistema de incidencias de GitHub, este te proporciona otra herramienta para gestionar las incidencias en forma de tablero kanban.

[Tablero del proyecto](https://github.com/danhidsan/decide-ganimedes-almacenamiento/projects/1).

El tablero contendrá las siguiente columnas para organizar las incidencias:

- To Do: Columna donde se encuentra todas las incidencias a realizar.

- In Progress: Especifica aquellas incidencias que se encuentran en proceso.

- Pending Revision: Una vez una incidencia se finaliza pasa a esta columna donde debe de ser revisada por al menos un miembro del equipo.

- Done: Si la incidencia pasa la revisión debe ser pasada a finalizada.

- Archived: Contiene las incidencias que no se han podido implementar o se ha decidido no implementar.

### Planificación de los entregables

**Milestone 1:** Se deben haber definido todos los cambios funcionales que queremos realizar sobre nuestro sub-sistema. Además en caso de que sea posible entragar algún cambio funcional de los que se han propuesto.

**Milestone 2:** Entregar practicamente todos los cambios funcionales propuesto en el Milestone 1 y planificar en caso de que hiciera falta, mas cambios funcionales al sistema.

**Milestone 3:** Entrega de todos los cambios funcionales propuestos durante la realización del proyecto.

## 5. Entorno de desarrollo

Como el entorno de trabajo de los integrantes del equipo de trabajo es algo mas gusto de cada desarrollador, hemos propuesto diferentes alternativas en las herramientas a utilizar.

### Sistema operativo

Los diferentes sistemas operativos que hemos utilizado en el proyecto se detallan en la tabla de abajo:

| Integrante        | Sistema Operativo |
| ----------------- | ----------------- |
| [Hidalgo Sánchez Noriega, Daniel](https://github.com/danhidsan)            | macOS Mojave 10.14.2 |
| [Rodríguez Pérez Jośe Joaquín](https://github.com/joaquinperez94)          | Kubuntu 18.10              |
| [Jiménez Vega María](https://github.com/marjimveg1)         | Ubuntu 18.04.1 LTS              |
| [García Gallego Júlia](https://github.com/julgargal)         | Ubuntu 18.04.1 LTS              |

### Entorno de ejecución en local

La ejecución del código de Decide mientras este se encontraba en desarrollo se ha podido hacer de dos formas a elegir por el desarrollador, ejecutando un entorno de desarrollo con Docker o simplemente usando el entorno de ejecución que te proporciona Django. A continuación detallamos los dos entornos comentados:

#### Entorno de ejecución con Docker

Durante el comienzo del proyecto algunos integrantes del grupo tuvieron bastantes problemas para instalar y ejecutar las herramientas necesarias para ejecutar el sistema Dicide. Para solucionar esta problemática se decidió crear un entorno de desarrollo en Docker con docker-compose. De esta formar, con solo ejecutar un comando, los integrantes del equipo de desarrollo podían tener los diferentes componentes necesarios para ejecutar Decide instalados y ejecutados en el momento, sin tener que preocuparse de instalarlos y configurarlos uno a uno.

Como este entorno de desarrollo iba a ser utilizada a elección del desarrollador, no se ha incluido en el repositorio de código de Decide, con el fin de evitar conflictos a la hora de integrarnos con los demas grupos. Por tanto, se decidió subir el entorno a un repositorio a parte llamado [decide-docker-dev-enviroment](https://github.com/danhidsan/decide-docker-dev-enviroment).

![Repositorio Entorno de desarrollo](./images/docker-dev.png)  
_Figura 2. Estructura repositorio llamado decide-docker-dev-enviroment._    

Este repositorio se compone de dos ficheros:

- **Dockerfile:** El fichero Dockerfile es el encargado de la construcción de la imagen de Decide, instalando todas las dependencias necesarias.
- **docker-compose.yml:** Para la ejecución de nuestro sistema de decide era necesario la ejecución de dos bases de datos, a parte de la ejecución del código fuente. Con el fín de no estar gestionando cada imagen y cada contenedor por separado, se decidió utilizar docker compose, de forma que podíamos orquestar los contenedores necesarios de una forma mas simple.
- **README.md:** En este documento se detallará información de ejecución de los contenedores y de los posibles comandos a ejecutar despues de ejecutar los diferentes contenerdores del entorno de de desarrollo.

#### Entorno de ejecución con Django

Como segunda opción para ejecutar el sistema de Decide, es posible utilizar el servidor de desarrollo que proporciona Django. Este proceso es un poco mas largo pero es igualmente válido para el desarrollo en nuestra máquina local. Para ejecutar el sistema de Decide habrá que seguir los siguientes pasos.

##### 1. Instalar las bases de datos

En nuestro caso tendremos que instalar dos bases de datos, una base de datos PostgreSQL y otra base de datos MongoDB.

- **MongoDB:** Para instalar MongoDB en los diferentes sistemas operativos existentes, habrá que consultar la documentación oficial que provee MongoDB. [Instalación de MongoDB](https://docs.mongodb.com/manual/installation/)
- **PostgreSQL:** Para instalar PostgreSQL en los diferentes sistemas operativos consultar la documentación que proporciona PostgreSQL. [Instalación de PostgreSQL](https://www.postgresql.org/download/)

##### 2. Ejecutar los comandos necesarios

Una vez instaladas las dos bases de datos necesarias, habrá que ejecutar los siguientes comandos para poder desplegar nuestro sistema de Decide en local:

Será necesario instalar las dependencias del proyecto, las cuales están en el
fichero requirements.txt:

    pip install -r requirements.txt

Tras esto tendremos que crearnos nuestra base de datos con PostgreSQL:

    sudo su - postgres
    psql -c "create user decide with password 'decide'"
    psql -c "create database decide owner decide"

Entramos en la carpeta del proyecto (cd decide) y realizamos la creación de las migraciones:

    ./manage.py makemigrations

Situados en el mismo directorio decide, ejecutamos las migraciones para nuestra base de datos de PostgreSQL:

    ./manage.py migrate

Además habrá que hacer tambien las migraciones de MongoDB:

    ./manage.py migrate --database=mongo

Por último, ya podremos ejecutar el módulos o módulos seleccionados en la configuración de la
siguiente manera:

    ./manage.py runserver

Para poder acceder a la administración del sistema tendremos que crearnos un usuario administrador de la siguiente forma:

    ./manage.py createsuperuser

Para ejecutar los test unitarios de nuestra aplicación habrá que ejecutar el siguiente comando:

    ./manage.py test

### Entorno de edición de código fuente

Para la edición del código fuente no se han seleccionado ninguna herramienta en concreto, y se ha dejado a elección del desarrollador. Aunque no nos hayamos decantado por alguna herramienta, si que se ha recomendado dos herramientas para desarrollar en Python.

**1.** **PyCharm:** Es uno de los entornos de desarrollo más completos para Python. Es parte del suite de herramientas de programación ofrecidas por JetBrains, que cuenta con entornos para construir código en distintos idiomas como PHP, Ruby, C y Java. Para mas información sobre la herramienta y su Descargar entrar en la [pagina oficial](https://www.jetbrains.com/pycharm/) de JetBrains.

**2.** **Visual Studio Code:** Visual Studio Code es un editor de código fuente desarrollado por Microsoft para Windows , Linux y macOS. Incluye soporte para la depuración, control integrado de Git , resaltado de sintaxis, finalización inteligente de código, fragmentos y refactorización de código. Además, es un IDE muy personalizable, pudiendo instalar diferentes temas y plugins desarrollados por la comunidad de desarrollo. Para mas información sobre la herramienta y su descarga acceder a la [pagina oficial](https://code.visualstudio.com/) de Visual Studio Code.

### Entorno para la gestión de las bases de datos

Aunque la gestión de las bases de datos también debe ir ajustada a las preferencias del desarrollador, desde nuestro equipo de trabajo se han selecionado 2 herramientas como recomendación.

**1.** **Robo3T:** Para la gestión de bases de datos MongoDB. Anteriormente llamado RoboMongo, Robo3T es una gestor visual de bases de datos no relacionales con MongoDB, en el cual vamos a poder manipular todas nuestras colecciones y documentos. Para mas información sobre la herramienta y su descarga acceder a la [pagina oficial](https://robomongo.org/) de Robo3T

**1.** **DataGrip:** Para la gestión de bases de datos relacionales. Es un IDE unicamente dedicado a la gestión de bases de datos relacionales, creado por la empresa JetBrains para los profesionales de las bases de datos SQL.  Para mas información sobre la herramienta y su descarga acceder a la [pagina oficial](https://www.jetbrains.com/datagrip/) de JetBrains.

## 6. Gestión de incidencias

Para consultar toda la información relacionada con la gestión de las incidencias, acceder al Documento de [Gestion de Incidencias](https://github.com/danhidsan/decide-ganimedes-almacenamiento/wiki/Gesti%C3%B3n-de-incidencias) que se encuentra en el menú de la parte superior derecha de esta wiki.

## 7. Gestión de depuración

En cuanto a la gestión de depuración no se ha establecido explícitamente dicha gestión, sino que cada integrante, cuando trabajaba en su mejora, debía de tener una issue creada como ya se ha explicado en el apartado [gestion de las incidencias](https://github.com/danhidsan/decide-ganimedes-almacenamiento/wiki/Gesti%C3%B3n-de-incidencias). Una vez creada, el integrante ya podía trabajar en la mejora que hacía referencia dicha issue.
Si el integrante se encontraba con algún error en su implementación o necesitaba ayuda, lo escribía en dicha issue para informar al resto del equipo y que supiesen el estado de la tarea o los problemas con los que se encontraba.
Una vez el equipo era consciente de problema que tenía el integrante, ya podían darle feedback al respecto y así ayudar a la implementación de la mejora.

En la _Figura 3_ se puede ver un ejemplo de una conversación en una issue:
![imagen](https://i.imgur.com/LEPlpnE.png)  
_Figura 3. Conversación mantenida en una issue durante su desarrollo_

## 8. Gestión del código fuente

Para consultar toda la información relacionada con la gestión del código fuente, acceder al Documento de [Gestión del código](https://github.com/danhidsan/decide-ganimedes-almacenamiento/wiki/Gesti%C3%B3n-del-c%C3%B3digo) que se encuentra en el menú de la parte superior derecha de esta wiki.

## 9. Gestión de la construcción e integración continua

Para consultar toda la información relacionada con la gestión de la construcción e integración continua, acceder al documento de [Integración Continua](https://github.com/danhidsan/decide-ganimedes-almacenamiento/wiki/Integraci%C3%B3n-continua) que se encuentra en el menú de la parte superior derecha de esta wiki.

## 10. Gestión de liberaciones, despliegue y entregas

Para consultar toda la información realacionada con la gestión del despliegue y entregas, acceder a documento de [Gestion de la entrega y el despliegue](https://github.com/danhidsan/decide-ganimedes-almacenamiento/wiki/Gesti%C3%B3n-de-la-entrega-y-despliegue)

## 11. Mapa de herramientas

![imagen](./images/tools.jpg)  
_Figura 4. Estructura del mapa herramientas_    

Para explicar el mapa de herramientas( _Figura 4_ ), empezaremos por referirnos a los artefactos que estan en local y terminaremos explicando los artefactos que usamos en el Cloud.

- **Codigo fuente de Decide:** es la carpeta local en la que se encuentra nuestro código fuente almacenado dentro de nuestro equipo.
- **Entorno de desarrollo con Docker:** Con este entorno tendríamos una de las formas para ejecutar nuestro código en local. Este entorno de desarrollo se utilizaría tal y como se explica en el apartado "Entorno de desarrollo" de este documento.
- **Entorno de desarrollo con Django:** Sería la segunda forma de ejecutar el código de Decide en nuestra máquina local. Este entorno se usaría tal y como se explica en el apartado "Entorno de desarrollo" de este documento.
- **Entorno de desarrollo local:** Con este artefacto nos referimos a los IDEs o herramientas que hemos usado para escribir el código de Decide. Según la preferencia del desarrollador, hemos elgido dos IDEs, Visual Studio Code y PyCharm.
- **GitHub:** El código del equipo de trabajo es compartido en "GitHub" usando la herramienta "Git". La forma en la que se comparte este código se explica en el apartado "Gestión del código fuente" de este documento.
- **Travis CI:** Travis ha sido usado para dos propósitos. El primero, ejecutar los test unitarios generados por equipo de trabajo y en segundo lugar, para generar las release de nuestro proyecto y subirlas a GitHub. Travis esta conectado GitHub a través de un "web hook", de esta forma, cada vez que hacemos "push" en nuestra rama "master" GitHub avisa a Travis y este ejecuta de forma automatica los test y despliega la nueva release en GitHub.
- **Docker Hub:** Aunque no hacemos uso de Docker en producción, se ha decidido utilizar Docker Hub para tener alojada una imagen de Decide. Al igual que Travis, Docker Hub esta conectado con GitHub a través de un "webhook", de forma que cada vez que hacemos un cambio en la rama "master" se genera una nueva imagen de Decide en Docker Hub.
- **Heroku:** Heroku es utilizado para desplegar el sistema. Como las demas herramientas, esta relacionado con GitHub a través de un "web hook". Como se ha mencionado antes, al haber un cambio en "master" Heroku realiza un despliegue en producción de nuestro sistema.


## 12. Ejercicio de propuesta de cambio
Para la ejecución del ejercicio propuesto será necesario tener configurado el entorno de desarrollo tal y como se explica en dicho apartado.

### Ejercicio propuesto
Implementar en el sistema base de decide el almacenamiento de votos en una base de datos NoSQL como es mongoDB.

#### Paso 1. Abrir una incidencia y ponerla en proceso.
El primer paso para resolver el ejercicio será crear una incidencia como se puede ver en la _Figura 5_ , donde quede reflejado lo que se va hacer y además se deberán de añadir etiquetas como:
* **Assignes:** Deberemos de asignarnos a nosotros la issue además quien vaya a realizarnos el seguimiento.
* **Labels:** Elegir la etiqueta mejora al ser una mejora.
* **Projects:** Elegimos nuestro proyecto.
* **Milestone:** Elegimos M3.

![imagen](https://i.imgur.com/6oYTclD.png)  
_Figura 5. Creación de una issue_    

Una vez creada la incidencia habrá que añadirla al tablero kanba de gitHub como se puede ver en la _Figura 6_ para más tarde establecerla como en proceso.
Para añadirla al tablero tendremos que irnos a la pestaña Projects, en esta pestaña veremos una opción de **Add cards** , donde podremos ver nuestra issue creada y tendremos que arrastrarla a la columna **In Progress** .

![imagen](https://i.imgur.com/voRqBIC.png)  
_Figura 6. Tablero kanban de github_    

#### Paso 2. Implementación de la solución
Una vez la issue se encuentra en la columna **In Progress** ya podemos empezar a trabajar en su solución y lo primero que tendremos que hacer es crearnos una rama nueva a partir de la de master, tal y como se explica en el apartado de crear una rama a partir de master del [documento de gestión de ramas](https://github.com/danhidsan/decide-ganimedes-almacenamiento/wiki/Gesti%C3%B3n-de-ramas).

Cuando ya tenemos nuestra rama creada podemos empezar a trabajar en la solución.  
**1.** Descargamos mongodb desde la página oficial.  

    [https://www.mongodb.com/download-center/community](url)  

**2.** Extraemos mongoDB y lo instalamos.  

    tar -zxvf robo3t-1.2.1-linux-x86_64-3e50a65.tar.gz  
    dpkg -i mongodb-org-server_4.0.5_amd64.deb

Una vez instalado podemos comprobar que este correctamente funcionando con el comando:  

    systemctl status mongodb

Debería de salirnos por pantalla:  
```
● mongodb.service - An object/document-oriented database
   Loaded: loaded (/lib/systemd/system/mongodb.service; enabled; vendor preset: enabled)
   Active: active (running) since Fri 2018-12-28 15:31:35 WET; 1h 21min ago
     Docs: man:mongod(1)
 Main PID: 1234 (mongod)
    Tasks: 35 (limit: 4915)
   CGroup: /system.slice/mongodb.service
           └─1234 /usr/bin/mongod --unixSocketPrefix=/run/mongodb --config /etc/mongodb.conf
dic 28 15:31:35 joaquin-SATELLITE-L850-1RZ systemd[1]: Started An object/document-oriented database.

```
-Para comprobar el puerto donde está ejecutándose mongo: 
 
    mongo --eval 'db.runCommand({ connectionStatus: 1 })'

**3.** Instalamos interfaz gráfica
Descargamos robo3T desde su pagina oficial.

    [https://robomongo.org/download](url)

Una vez descargado dentro de la carpeta bin ejecutamos el programa **robo3t** haciendo doble click.
La primera vez que lo abrimos nos encontramos una pantalla como aparece en la _Figura 7_ tendremos que crear la conexión con los datos:
* Name: localhost
* Address: localhost:27017

![imagen](https://i.imgur.com/J46A938.png)  
_Figura 7. Creación de la conexión en robo3T_    

Cuando ya tenemos creada la conexión deberemos de crear nuestra base de datos en mongoDB. Click derecho sobre localhost y seleccionamos **Create Database** y donde tendremos que especificar solo el nombre de la base de datos. Como nombre ponemos **mongo**.
Robo3T debería de quedar como se muestra en la _Figura 8_ .

![imagen](https://i.imgur.com/E7DbDEz.png)  
_Figura 8. Estructura base de datos en mongo_    

**4.** Instalamos conector djongo.

    $ pip install djongo

**5.** Clase Router
Para implementar mongoDB simultáneamente con postgreSQL, tendremos que configurar un router para que atienda todas las llamadas que se hagan al modulo store, mientras los demás módulos seguirán trabajando con postgreSQL.
Crear clase **dbRouter.py** dentro del módulo sotore.

```python
class StoreDBRouter(object):
    def db_for_read(self, model, **hints):
        """
        Attempts to read auth models go to auth_db.
        """
        if model._meta.app_label == 'store':
            return 'mongo'
        return None

    def db_for_write(self, model, **hints):
        """
        Attempts to write auth models go to auth_db.
        """
        if model._meta.app_label == 'store':
            return 'mongo'
        return None

    def allow_relation(self, obj1, obj2, **hints):
        """
        Allow relations if a model in the auth app is involved.
        """
        if obj1._meta.app_label == 'store' or \
                obj2._meta.app_label == 'store':
            return True
        return None

    def allow_migrate(self, db, app_label, model_name=None, **hints):
        """
        Make sure the auth app only appears in the 'auth_db'
        database.
        """
        if app_label == 'store':
            return db == 'mongo'
        return None
```

**6.** Configuración ficheros settings
En settings.py añadimos la base de datos MongoDB además de la de postreSQL:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    },
    'mongo': {
        'ENGINE': 'djongo',
        'NAME': 'mongo',
    }
```

Además debemos de añadir:

```python
DATABASE_ROUTERS = ['store.dbRouter.StoreDBRouter']
```

En local_settings.py también ponemos lo que hemos puesto en el settings.py

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    },
    'mongo': {
        'ENGINE': 'djongo',
        'NAME': 'mongo',
    }
```

**7.** Realizamos la migración de la base datos:

    $ python3 manage.py makemigrations
    $ python3 manage.py migrate

Para migrar la base de datos en una base de datos específica además de los comandos anteriores hay que usar un comando específico:

    $ python manage.py migrate --database=mongo

Una vez que hemos migrado ambas bases de datos, desde robo3T debería de quedarnos como se muestra en la _Figura 9_ :

![imagen](https://i.imgur.com/E7Efs8L.png)  
_Figura 9. Esquema base de datos en mongo una vez migrada la base de datos _    

**8.** Creamos un usuario para poder logearnos en el panel admin de Django.

    $ python3 manage.py createsuperuser

**9.** Testeamos que el sistema funcione correctamente
Nos logeamos en el panel de administrador de django.

    $ python manage.py runserver

Desde el panel de administración de django creamos:
* Un usuario.
![imagen](https://i.imgur.com/yPb5W2j.png)  
_Figura 10. Formulario creación usuario_    

* Creamos una pregunta (_Figura 11_) y para una pregunta será necesario una votación(_Figura 12_).

![imagen](https://i.imgur.com/MsxvFyz.png)  
_Figura 11. Formulario creación de una pregunta_    

![imagen](https://i.imgur.com/Apy47PZ.png)  
_Figura 12. Formulario creación de una votación_    

Una vez creada la votación la damos a **start voting** como se ve en la _Figura 13_ para así empezar la votación.
![imagen](https://i.imgur.com/HlvYxRV.png)  
_Figura 13. Pantalla para listar votaciones y donde se gestionan_    

* Añadimos usuario creado al censo desde el formulario de creación de censo como se ve en la _Figura 14_
![imagen](https://i.imgur.com/9pEGpTm.png)  
_Figura 14. Formulario de creación de censo_    

Cuando ya hemos creado todos los registros votamos accediendo a la url:

    http://localhost:8000/booth/1/

Realizamos voto desde la pantalla de votación como se ve en la _Figura 15_
![imagen](https://i.imgur.com/1FW5LFy.png)  
_Figura 15. Pantalla de votación_    

Ahora solo nos queda ir a robo3T para comprobar que el voto se ha guardado correctamente en la base de datos MongoDB, mientras que por ejemplo los usuarios no, ya que estos se siguen almacenando en postgreSQL.
Pinchamos dos veces sobre la colección **store_vote** que es donde se almacenan los votos como se puede ver en la _Figura 16_ .

![imagen](https://i.imgur.com/V3pNGKY.png)  
_Figura 16. Colección de votos almacenados_    

Comprobamos por ejemplo que la colección **auth_user** continua vacía como se puede ver en la _Figura 17_ ya que los usuarios como se ha mencionado anteriormente se almacenan en postgreSQL.

![imagen](https://i.imgur.com/fqNtcxS.png)  
_Figura 17. Colección de usuarios almacenados_    

**10.** Mergear rama con master, tal y como se explica en el apartado de la union de nuestros cambios con master del [documento de gestión de ramas](https://github.com/danhidsan/decide-ganimedes-almacenamiento/wiki/Gesti%C3%B3n-de-ramas).

**10.** Creación del pull request 
Esto es necesario ara que el coordinador testee la issue y así pueda comprobar que funciona correctamente para luego mergearla con master y así subirla al repositorio padre.
Una vez mergeada nuestra rama con master nos situamos sobre la pestaña **Pull requests** y seleccionamos **New pull request** y nos saldrá una pantalla como se ve en la _Figura 18_ . 
Donde seleccionaremos las opciones:
* base fork: danhidsan/decide-ganimedes-almacenamiento
* base: master
* head fork: danhidsan/decide-ganimedes-almacenamiento
* compare: nombre_rama

![imagen](https://i.imgur.com/os2MpEk.png)  
_Figura 18. Esquema para crear pull request_    

Una vez seleccionado pinchamos en **Create pull request** y aquí tendremos que seguir la plantilla de creación de pull request. 

```
#### ¿Que hace este pull request?

[Link de la incidencia](LINK_TO_STORY)

##### ¿Por que estas haciendo el pull request?. Contexto del pull request.

#### ¿Por dónde debe empezar el revisor?

#### Pasos para la realización de pruebas

#### Capturas de pantalla

---

#### Cambios en la base de datos

#### Instrucciones de despliegue

#### Nuevas variables de entorno
```

Quedaría como se muestra en la _Figura 19_ :

![imagen](https://i.imgur.com/y16jlAn.png)  
_Figura 19. Petición de pull request_    

Sólo quedaría que nuestro coordinador aceptase este pull request para así subirlo al repositorio padre.

## 13. Conclusiones y trabajo futuro

Como conclusiones por parte de los integrantes del grupo de trabajo durante el desarrollo podemos decir que:

- Nunca hemos tenido que gestionar código de manera organizada y siguiendo unas pautas, es por ello que al principio nos costó dejar los hábitos de las malas prácticas adoptados durante todos los años del grado.
- El nivel en herramientas como Git de la mayoría de los integrantes era casi nulo, siempre se había trabajado con herramientas visuales para la gestión del código, por tanto ha sido dificil la adaptación al uso de consola de comandos, que es lo mas recomendado para hacer uso Git.
- Nunca se había trabajado por parte de algunos integrantes del equipo, en un proyecto ya desarrollado y ademas con Django. Por tanto, han sido necesarias muchas horas de investigación tanto para saber como funciona el código ya desarrollado de Decide como para aprender Django.
- Todos los integrantes del equipo de trabajo tenemos ya un buen hábito de trabajo en equipo a raíz de todos los años en el grado, por lo que ha sido bastante fácil comunicarnos entre nosotros.
- Se han cogido habítos para ponerse de acuerdo con diferentes grupos de trabajo, ya que ha sido necesaria la integración con funcionalidades de otro sub-sistema de Decide.
- Hemos aprendido a trabajar de manera mas autonóma, investigando y tomando nuestras propias decisiones siempre siguiendo las pautas mínimas que se nos indica desde la asignatura. 

Como trabajo futuro se propone la implementación de las siguientes funcionalidades:

- Implementación de MongoDB en el sistema completo.
- Enviar notificación al usuario cuando se almacene su voto.  
    [Enlace de la incidencia](https://github.com/danhidsan/decide-ganimedes-almacenamiento/issues/13)
- Comparte tu voto por las redes sociales.
    [Enlace de la incidencia](https//github.com/danhidsan/decide-ganimedes-almacenamiento/issues/17)
- Despliegue del sistema Decide en una instancia EC2 de Amazon AWS.
- Automatización del Despliegue en Amazon con Docker y herramientas de CI como pueden ser Travis CI, GitLab CI o Jenkins.
