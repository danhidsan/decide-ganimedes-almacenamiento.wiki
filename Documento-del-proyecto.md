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

## Miembros del grupo:

- García Gallego, Julia:
- Hidalgo Sanchez-Noriega, Daniel: 5
- Jiménez Vega, María:
- Rodriguez Pérez, Jose Joaquin: 4

## Enlaces de interés
* Presentación exlicativa sistema decide: [presentación](https://1984.lsi.us.es/wiki-egc/images/egc/6/6e/00-Decide1718.pdf)

* Repositorio del grupo: [repositorio](https://github.com/danhidsan/decide-ganimedes-almacenamiento)

## 1. Resumen
En el trabajo llevado a cabo por Decide Ganimedes Almacenamiento se ha gestionado todo lo relacionado con la base de datos que ya estaba implementada en el sistema, así como la nueva base de datos que ha sido implementada.
Se han llevado a cabo mejoras como:
* La implementación de llamadas API por la que se realizan consultas mediante el método GET al modulo store y se devuelve los datos solicitados.
* Se ha implementado la funcionalidad de poder realizar backups de la base de datos.
* Implementación de una nueva base de datos NoSQL como es MongoDB trabajando simultáneamente con PostgreSQL.
* Se ha desplegado el sistema en Amazon AWS.

## 2. Introducción y contexto
Los sistemas de almacenamiento  cada vez cobran más importancia debido a la gran cantidad de datos que se generan. Los dos tipos principales de base de datos en la actualidad son SQL y NoSQL, este último con una tendencia al alza debido a su gran escalabilidad y rendimiento que ofrecen frente a las base de datos SQL.
Es por ello que se ha decido implementar en el sistema decide, una base de datos NoSQL como es mongoDB, así conseguiremos aumentar el rendimiento del sistema y, además, será un sistema mucho más flexible a la hora de almacenar votos.
Como cambiar la estructura de un sistema completo ya implementado para todos sus módulos en lo que a sistema de almacenamiento se refiere era una tarea muy compleja, se decidió implementar mongoDB para un sólo módulo, así, el sistema trabajaría con mongoDB(NoSQL) y postgreSQL(SQL) simultáneamente.
Las copias de seguridad de base de datos también son un punto muy importante en la actualidad, ya que los datos tienen un gran valor y no se debe de minimizar el riesgo a la pérdida por completo de ellos. Es por ello que se ha implementado la posibilidad de realizar backups de la base de datos para, en caso de pérdida de datos u otros errores que nos hicieran perder la información, pudiésemos recuperarla.

## 3. Descripción del sistema
Decide Ganimedes Almacenamiento es una aplicación web desarrollada en lenguaje Python bajo el framework de Django enfocado a realizar votaciones. La aplicación se constituye por varios módulos independientes interconectados entre sí.
![image](https://i.imgur.com/jlC7VmX.jpg)
* Base: Implementa funcionalidades comunes.
* Authentication: Mediante el que los usuarios pueden autenticarse.
* Census: Relacionado con el módulo de authentication y guarda quién puede votar y quién ha votado.
* Voting: Implementa la definición de las votaciones.
* Booth: Cabina de votación donde entrará el votante para emitir su voto.
* Mixnet: Encargada de la parte de criptografía.
* Postprocesado: Con los números obtenidos en el recuento se genera un resultado coherente.
* Visualización: Visualizador de los datos emitidos por postprocesado.

## 4. Planificación del proyecto
Con respecto a la planificación se han tenido en cuenta las distintas ponderaciones que cada integrante del grupo había elegido para el proyecto:  

| Integrante        | Nivel Implicación |
| ----------------- | ----------------- |
| [Hidalgo Sánchez Noriega, Daniel](https://github.com/danhidsan)        | 70% |
| [Rodríguez Pérez Jośe Joaquín](https://github.com/joaquinperez94)      | 65% |
| [Jiménez Vega María](https://github.com/marjimveg1)                    | 55% |
| [RGarcía Gallego Júlia](https://github.com/julgargal)                  | 55% |

Una vez sabíamos qué implicación tenía cada integrante, el reparto de tareas se ha ido usando es el propio [tablero Kanban](https://github.com/danhidsan/decide-ganimedes-almacenamiento/projects/1) que nos proporciona github y en donde se pueden observar varias columnas:
* To Do: Columna donde se encuentra todas las tareas por realizar.
* In Progress: Especifica aquellas tareas que se encuentran en proceso.
* Pending Revision: Una vez una tarea se finaliza pasa a esta columna donde debe de ser revisada por al menos un miembro del equipo.
* Done: Si una tarea pasa la revisión pasa a finalizada.
* Archived: Contiene tareas que no se han podido implementar o se decidió que no se implementasen.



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

<<<<<<< HEAD
### Entorno de ejecución en local
La ejecución del código de Decide mientras este se encontraba en desarrollo se ha podido hacer de dos formas a elegir por el desarrollador, ejecutando un entorno de desarrollo con Docker o simplemente usando el entorno de ejecución que te proporciona Django. A continuación detallamos los dos entornos comentados:

#### Entorno de ejecución con Docker
Durante el comienzo del proyecto algunos integrantes del grupo tuvieron bastantes problemas para instalar y ejecutar las herramientas necesarias para ejecutar el sistema Dicide. Para solucionar esta problemática se decidió crear un entorno de desarrollo en Docker con docker-compose. De esta formar, con solo ejecutar un comando, los integrantes del equipo de desarrollo podían tener los diferentes componentes necesarios para ejecutar Decide instalados y ejecutados en el momento, sin tener que preocuparse de instalarlos y configurarlos uno a uno.

Como este entorno de desarrollo iba a ser utilizada a elección del desarrollador, no se ha incluido en el repositorio de código de Decide, con el fin de evitar conflictos a la hora de integrarnos con los demas grupos. Por tanto, se decidió subir el entorno a un repositorio a parte llamado [decide-docker-dev-enviroment](https://github.com/danhidsan/decide-docker-dev-enviroment).

![Repositorio Entorno de desarrollo](./images/docker-dev.png)

Este repositorio se compone de dos ficheros:

- **Dockerfile:** El fichero Dockerfile es el encargado de la construcción de la imagen de Decide, instalando todas las dependencias necesarias.
- **docker-compose.yml:** Para la ejecución de nuestro sistema de decide era necesario la ejecución de dos bases de datos, a parte de la ejecución del código fuente. Con el fín de no estar gestionando cada imagen y cada contenedor por separado, se decidió utilizar docker compose, de forma que podíamos orquestar los contenedores necesarios de una forma mas simple.
- **README.md:** En este documento se detallará información de ejecución de los contenedores y de estructura de los ficheros comentados anteriormente.

#### Entorno de ejecución con Django


###  Instalación PyCharm 2018.3 (Professional Edition)
=======
###  5.1 Instalación PyCharm 2018.3 (Professional Edition)
>>>>>>> c7dc64b9ad1b78cc31b413efcae3ec863dc82ee7
Para la instalación de PyCharm seleccionamos download en el link de descarga [Link Descarga](https://www.jetbrains.com/pycharm/download/#section=linux) de la versión profesional como se ve en la imágen:
![image](https://i.imgur.com/Z9BIJTV.jpg)

Una vez descargado lo extraemos con el comando:   
`tar -xvzf pycharm-professional-2018.3.3.tar.gz`

Tras extraerlo instalamos el archivo deb que queda al descomprimirlo con el comando:  
`sudo dpkg -i nombre_paquete.deb`

Sólo queda seguir los pasos del instalador hasta que finalice su instalación. 
Para ejecutar PyCharm ejecutamos el comando:  
`sudo su charm`

###  5.2 Instalación licencia PyCharm 2018.3 (Professional Edition)
Lo primero será obtener una licencia con la cuenta de la universidad de Sevilla para poder usar PyCharm en su versión Professional rellenando este formulario:

![image](https://i.imgur.com/35Uqum7.jpg)

Revisamos el correo para confirmar nuestro registro:
![image](https://i.imgur.com/z2SA4gP.jpg)

Una vez que confirmamos el registro nos logeamos en nuestra cuenta de PyCharm para obtener la licencia pinchando en el botón download.
![image](https://i.imgur.com/0UZAMYv.jpg)

Cuando tenemos nuestra licencia abrimos PyCharm para introducirla y registrar nuestro producto.En la pestaña Help, luego en Register y ya tendríamos el producto registrado.
![image](https://i.imgur.com/pjK8A7Q.jpg)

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
