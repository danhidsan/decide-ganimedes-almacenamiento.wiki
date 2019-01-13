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

- García Gallego, Julia:
- Hidalgo Sanchez-Noriega, Daniel: 5
- Jiménez Vega, María:
- Rodriguez Pérez, Jose Joaquin: 4

## Enlaces de interés

-Presentación exlicativa sistema decide: [presentación](https://1984.lsi.us.es/wiki-egc/images/egc/6/6e/00-Decide1718.pdf)

-Repositorio del grupo: [repositorio](https://github.com/danhidsan/decide-ganimedes-almacenamiento)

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

Decide Ganimedes Almacenamiento es una aplicación web desarrollada en lenguaje Python bajo el framework de Django enfocado a realizar votaciones. La aplicación se constituye por varios módulos independientes interconectados entre sí.
![image](https://i.imgur.com/jlC7VmX.jpg)
-Base: Implementa funcionalidades comunes.
-Authentication: Mediante el que los usuarios pueden autenticarse.
-Census: Relacionado con el módulo de authentication y guarda quién puede votar y quién ha votado.
-Voting: Implementa la definición de las votaciones.
-Booth: Cabina de votación donde entrará el votante para emitir su voto.
-Mixnet: Encargada de la parte de criptografía.
-Postprocesado: Con los números obtenidos en el recuento se genera un resultado coherente.
-Visualización: Visualizador de los datos emitidos por postprocesado.

## 4. Planificación del proyecto

Con respecto a la planificación se han tenido en cuenta las distintas ponderaciones que cada integrante del grupo había elegido para el proyecto:  

| Integrante        | Nivel Implicación |
| ----------------- | ----------------- |
| [Hidalgo Sánchez Noriega, Daniel](https://github.com/danhidsan)        | 70% |
| [Rodríguez Pérez Jośe Joaquín](https://github.com/joaquinperez94)      | 65% |
| [Jiménez Vega María](https://github.com/marjimveg1)                    | 55% |
| [RGarcía Gallego Júlia](https://github.com/julgargal)                  | 55% |

Una vez sabíamos qué implicación tenía cada integrante, el reparto de tareas se ha ido usando es el propio [tablero Kanban](https://github.com/danhidsan/decide-ganimedes-almacenamiento/projects/1) que nos proporciona github y en donde se pueden observar varias columnas:
-To Do: Columna donde se encuentra todas las tareas por realizar.
-In Progress: Especifica aquellas tareas que se encuentran en proceso.
-Pending Revision: Una vez una tarea se finaliza pasa a esta columna donde debe de ser revisada por al menos un miembro del equipo.
-Done: Si una tarea pasa la revisión pasa a finalizada.
-Archived: Contiene tareas que no se han podido implementar o se decidió que no se implementasen.

## 5. Entorno de desarrollo

Como el entorno de trabajo de los integrantes del equipo de trabajo es algo mas gusto de cada desarrollador, hemos propuesto diferentes alternativas en las herramientas que hemos utilizado.

### Sistema operativo

Los diferentes sistemas operativos que hemos utilizado en el proyecto se detallan en la tabla de abajo:

| Integrante        | Sistema Operativo |
| ----------------- | ----------------- |
| [Hidalgo Sánchez Noriega, Daniel](https://github.com/danhidsan)            | macOS Mojave 10.14.2 |
| [Rodríguez Pérez Jośe Joaquín](https://github.com/joaquinperez94)          | Kubuntu 18.10              |
| [Jiménez Vega María](https://github.com/marjimveg1)         | Ubuntu 18.04.1 LTS              |
| [RGarcía Gallego Júlia](https://github.com/julgargal)         | Ubuntu 18.04.1 LTS              |

### Entorno de ejecución en local

La ejecución del código de Decide mientras este se encontraba en desarrollo se ha podido hacer de dos formas a elegir por el desarrollador, ejecutando un entorno de desarrollo con Docker o simplemente usando el entorno de ejecución que te proporciona Django. A continuación detallamos los dos entornos comentados:

#### Entorno de ejecución con Docker

Durante el comienzo del proyecto algunos integrantes del grupo tuvieron bastantes problemas para instalar y ejecutar las herramientas necesarias para ejecutar el sistema Dicide. Para solucionar esta problemática se decidió crear un entorno de desarrollo en Docker con docker-compose. De esta formar, con solo ejecutar un comando, los integrantes del equipo de desarrollo podían tener los diferentes componentes necesarios para ejecutar Decide instalados y ejecutados en el momento, sin tener que preocuparse de instalarlos y configurarlos uno a uno.

Como este entorno de desarrollo iba a ser utilizada a elección del desarrollador, no se ha incluido en el repositorio de código de Decide, con el fin de evitar conflictos a la hora de integrarnos con los demas grupos. Por tanto, se decidió subir el entorno a un repositorio a parte llamado [decide-docker-dev-enviroment](https://github.com/danhidsan/decide-docker-dev-enviroment).

![Repositorio Entorno de desarrollo](./images/docker-dev.png)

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
**2.** **Visual Studio Code:** Visual Studio Code es un editor de código fuente desarrollado por Microsoft para Windows , Linux y macOS. Incluye soporte para la depuración, control integrado de Git , resaltado de sintaxis, finalización inteligente de código, fragmentos y refactorización de código. Además, es un IDE muy personalizable, pudiendo instalar diferentes temas y plugins desarrollados por la comunidad de desarrollo. Para mas información sobre la herramienta y su descarga acceder a la [pagina oficial]([pagina oficial](https://code.visualstudio.com/) de Visual Studio Code.

### Entorno para la gestión de las bases de datos

Aunque la gestión de las bases de datos también debe ir ajustada a las preferencias del desarrollador, desde nuestro equipo de trabajo se han selecionado 2 herramientas como recomendación.

**1.** **Robo3T:** Para la gestión de bases de datos MongoDB. Anteriormente llamado RoboMongo, Robo3T es una gestor visual de bases de datos no relacionales con MongoDB, en el cual vamos a poder manipular todas nuestras colecciones y documentos. Para mas información sobre la herramienta y su descarga acceder a la [pagina oficial]([pagina oficial](https://robomongo.org/) de Robo3T

**1.** **DataGrip:** Para la gestión de bases de datos relacionales. Es un IDE unicamente dedicado a la gestión de bases de datos relacionales, creado por la empresa JetBrains para los profesionales de las bases de datos SQL.  Para mas información sobre la herramienta y su descarga acceder a la [pagina oficial]([pagina oficial](https://www.jetbrains.com/datagrip/) de JetBrains.

## 6. Gestión de incidencias

YA HECHO

## 7. Gestión de depuración

## 8. Gestión del código fuente

YA HECHO

## 9. Gestión de la construcción e integración continua

YA HECHO

## 10. Gestión de liberaciones, despliegue y entregas

## 11. Mapa de herramientas

![imagen](./images/tools.jpg)

Para explicar el mapa de herramientas, empezaremos por referirnos a los artefactos que estan mas en local y terminaremos explicando los artefactos que usamos en el Cloud.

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
El primer paso para resolver el ejercicio será crear una incidencia donde quede reflejado lo que se va hacer y además se deberán de añadir etiquetas como:
* **Assignes:** Deberemos de asignarnos a nosotros la issue además quien vaya a realizarnos el seguimiento.
* **Labels:** Elegir la etiqueta mejora al ser una mejora.
* **Projects:** Elegimos nuestro proyecto.
* **Milestone:** Elegimos M3.

![imagen](https://i.imgur.com/6oYTclD.png)

Una vez creada la incidencia habrá que añadirla al tablero kanban de gitHub para más tarde establecerla como en proceso.
Para añadirla al tablero tendremos que irnos a la pestaña Projects, en esta pestaña veremos una opción de **Add cards** , donde podremos ver nuestra issue creada y tendremos que arrastrarla a la columna **In Progress** .

![imagen](https://i.imgur.com/voRqBIC.png)

#### Paso 2. Implementación de la solución
Una vez la issue se encuentra en la columna **In Progress** ya podemos empezar a trabajar en su solución y lo primero que tendremos que hacer es crearnos una rama nueva a partir de la de master.
Para asegurarnos de ello ejecutamos los comandos:

**************************** REFERENCIAR COMO PREPARAR UNA RAMA A PARTIR DE MASTER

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
La primera vez que lo abrimos tendremos que crear la conexión con los datos:
* Name: localhost
* Address: localhost:27017

![imagen](https://i.imgur.com/J46A938.png)

Cuando ya tenemos creada la conexión deberemos de crear nuestra base de datos en mongoDB. Click derecho sobre localhost y seleccionamos **Create Database** y donde tendremos que especificar solo el nombre de la base de datos. Como nombre ponemos **mongo**.
Robo3T debería de quedar como se muestra en la imágen.

![imagen](https://i.imgur.com/E7DbDEz.png)

**4.** Instalamos conector djongo.

    pip install djongo

**5.** Clase Router
Para implementar mongoDB simultáneamente con postgreSQL, tendremos que configurar un router para que atienda todas las llamadas que se hagan al modulo store, mientras los demás módulos seguirán trabajando con postgreSQL.
Crear clase **dbRouter.py** dentro del módulo sotore.

`import datetime
import random
from authentication.models import User
from django.utils import timezone
from django.test import TestCase
from rest_framework.test import APIClient
from rest_framework.test import APITestCase

from .models import Vote
from .serializers import VoteSerializer
from base import mods
from base.models import Auth
from base.tests import BaseTestCase
from census.models import Census
from mixnet.models import Key
from voting.models import Question
from voting.models import Voting
from postproc.models import PostProcType


class StoreTextCase(BaseTestCase):

    def setUp(self):
        super().setUp()
        self.voting = Voting(pk=5001,
                             name='voting example',
                             postproc_type=PostProcType.IDENTITY,
                             start_date=timezone.now(),
                             )
        self.voting.save()
        self.question = Question(desc='qwerty', voting=self.voting)
        self.question.save()



    def tearDown(self):
        super().tearDown()

    def gen_voting(self, pk):
        voting = Voting(pk=pk, name='v1', postproc_type=PostProcType.IDENTITY,
                        start_date=timezone.now(), end_date=timezone.now() + datetime.timedelta(days=1))
        voting.save()
        q = Question(desc='qwerty', voting=voting)
        q.save()

    def get_or_create_user(self, pk):
        user, _ = User.objects.get_or_create(pk=pk)
        user.email = 'user{}@gmail.com'.format(pk)
        user.set_password('qwerty')
        user.save()
        return user

    def gen_votes(self):
        votings = [random.randint(1, 5000) for i in range(10)]
        users = [random.randint(3, 5002) for i in range(50)]
        for v in votings:
            a = random.randint(2, 500)
            b = random.randint(2, 500)
            self.gen_voting(v)
            random_user = random.choice(users)
            user = self.get_or_create_user(random_user)
            self.login(user=user.email)
            census = Census(voting_id=v, voter_id=random_user)
            census.save()
            data = {
                "voting": v,
                "voter": random_user,
                "votes": [{"a": a, "b": b}]
            }
            response = self.client.post('/store/', data, format='json')
            self.assertEqual(response.status_code, 200)

        self.logout()
        return votings, users

    def test_gen_vote_invalid(self):
        data = {
            "voting": 1,
            "voter": 1,
            "vote": { "a": 1, "b": 1 }
        }
        response = self.client.post('/store/', data, format='json')
        self.assertEqual(response.status_code, 401)

    def test_store_vote(self):
        VOTING_PK = 345
        CTE_A = 96
        CTE_B = 184
        census = Census(voting_id=VOTING_PK, voter_id=1)
        census.save()
        self.gen_voting(VOTING_PK)
        data = {
            "voting": VOTING_PK,
            "voter": 1,
            "votes": [
                {"a": CTE_A, "b": CTE_B},
                {"a": CTE_A, "b": CTE_B},
                {"a": CTE_A, "b": CTE_B}
            ]
        }
        user = self.get_or_create_user(1)
        self.login(user=user.email)
        response = self.client.post('/store/', data, format='json')
        self.assertEqual(response.status_code, 200)

        self.assertEqual(Vote.objects.filter(voting_id=VOTING_PK).count(), 3)
        self.assertEqual(Vote.objects.filter(voting_id=VOTING_PK).first().voting_id, VOTING_PK)
        self.assertEqual(Vote.objects.filter(voting_id=VOTING_PK).first().voter_id, 1)
        self.assertEqual(Vote.objects.filter(voting_id=VOTING_PK).first().a, CTE_A)
        self.assertEqual(Vote.objects.filter(voting_id=VOTING_PK).first().b, CTE_B)

    def test_vote(self):
        self.gen_votes()
        response = self.client.get('/store/', format='json')
        self.assertEqual(response.status_code, 401)

        self.login(user='noadmin@gmail.com')
        response = self.client.get('/store/', format='json')
        self.assertEqual(response.status_code, 403)

        self.login()
        response = self.client.get('/store/', format='json')
        self.assertEqual(response.status_code, 200)
        votes = response.json()

        self.assertEqual(len(votes), Vote.objects.count())
        self.assertEqual(votes[0], VoteSerializer(Vote.objects.all().first()).data)

    def test_filter(self):
        votings, voters = self.gen_votes()
        v = votings[0]

        response = self.client.get('/store/?voting_id={}'.format(v), format='json')
        self.assertEqual(response.status_code, 401)

        self.login(user='noadmin@gmail.com')
        response = self.client.get('/store/?voting_id={}'.format(v), format='json')
        self.assertEqual(response.status_code, 403)

        self.login()
        response = self.client.get('/store/?voting_id={}'.format(v), format='json')
        self.assertEqual(response.status_code, 200)
        votes = response.json()

        self.assertEqual(len(votes), Vote.objects.filter(voting_id=v).count())

        v = voters[0]
        response = self.client.get('/store/?voter_id={}'.format(v), format='json')
        self.assertEqual(response.status_code, 200)
        votes = response.json()

        self.assertEqual(len(votes), Vote.objects.filter(voter_id=v).count())

    def test_hasvote(self):
        votings, voters = self.gen_votes()
        vo = Vote.objects.first()
        v = vo.voting_id
        u = vo.voter_id

        response = self.client.get('/store/?voting_id={}&voter_id={}'.format(v, u), format='json')
        self.assertEqual(response.status_code, 401)

        self.login(user='noadmin@gmail.com')
        response = self.client.get('/store/?voting_id={}&voter_id={}'.format(v, u), format='json')
        self.assertEqual(response.status_code, 403)

        self.login()
        response = self.client.get('/store/?voting_id={}&voter_id={}'.format(v, u), format='json')
        self.assertEqual(response.status_code, 200)
        votes = response.json()

        self.assertEqual(len(votes), 1)
        self.assertEqual(votes[0]["voting_id"], v)
        self.assertEqual(votes[0]["voter_id"], u)

    def test_voting_status(self):
        data = {
            "voting": 5001,
            "voter": 1,
            "votes": [{ "a": 30, "b": 55 }]
        }
        census = Census(voting_id=5001, voter_id=1)
        census.save()
        # not opened
        self.voting.start_date = timezone.now() + datetime.timedelta(days=1)
        self.voting.save()
        user = self.get_or_create_user(1)
        self.login(user=user.email)
        response = self.client.post('/store/', data, format='json')
        self.assertEqual(response.status_code, 401)

        # not closed
        self.voting.start_date = timezone.now() - datetime.timedelta(days=1)
        self.voting.save()
        self.voting.end_date = timezone.now() + datetime.timedelta(days=1)
        self.voting.save()
        response = self.client.post('/store/', data, format='json')
        self.assertEqual(response.status_code, 200)

        # closed
        self.voting.end_date = timezone.now() - datetime.timedelta(days=1)
        self.voting.save()
        response = self.client.post('/store/', data, format='json')
        self.assertEqual(response.status_code, 401)

    def test_get_voters_success(self):
        # Generating votes
        votings, voters = self.gen_votes()

        response = self.client.get('/store/users/voting/{}/'.format(votings[2]))

        # assert response
        self.assertEqual(response.status_code, 200)
    
    def test_get_votings_success(self):
        VOTING_PK = 1994
        USER_PK   =46

        # Generate user
        user = self.get_or_create_user(46)

        #Generate voting
        voting=self.gen_voting(VOTING_PK)

        #Add user to census
        census = Census(voting_id=VOTING_PK, voter_id=46)
        census.save()

        #Generate vote
        a1 = random.randint(2, 500)
        b1 = random.randint(2, 500)
        vote=Vote(voting_id=VOTING_PK,voter_id=46,a=a1,b=b1)
        vote.save()

        response = self.client.get('/store/voting/voter/{}/'.format(46))

        # assert response
        self.assertEqual(response.status_code, 200)`

## 13. Conclusiones y trabajo futuro

Como conclusiones por parte de los integrantes del grupo de trabajo durante el desarrollo podemos decir que:
* Nunca hemos tenido que gestionar código de manera organizada y siguiendo unas pautas, es por ello que al principio nos costó dejar los hábitos de malas prácticas adoptados durante todos estos años en la carrera.
* El nivel de git de la mayoría de los integrantes era nulo, siempre se había trabajado con herramientas visuales la gestión de código, por tanto,se ha encontrado la dificultad en, una vez realizada la mejora de un método,subirla a gitHub mediante la herramienta git.
* Nunca habíamos trabajado en un proyecto ya desarrollado y que no fuera por nosotros,y tampoco en la tecnología django, entonces se han necesitado muchas horas de trabajo a la lectura de documentación acerca de django y sobre todo en entender como funcionaba el sistema decide.
* Todos los integrantes ya hemos realizado trabajos en grupos prácticamente desde primer curso del grado, entonces no nos ha resultado complicado gestionarnos y comunicarnos entre nosotros.

Como trabajo futuro se propone la realización de las siguientes funcionalidades:
* Integración por completo en el sistema de una base de datos NoSQL como es mongoDB. 
* Enviar notificación al usuario cuando se almacene su voto. (No realizada por falta de tiempo).  
    [Link Issue](https://github.com/danhidsan/decide-ganimedes-almacenamiento/issues/13)
* Comparte tu voto por las redes sociales. (No realizada por falta de tiempo).   
    [Link Issue](https//github.com/danhidsan/decide-ganimedes-almacenamiento/issues/17)
