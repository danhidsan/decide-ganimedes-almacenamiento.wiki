En este documento explicaremos como vamos a gestionar internamente en nuestro equipo de trabajo la gestión de ramas, independientemente de como gestionemos los cambios en el repositorio general.

# Resumen del procedimiento

En nuestro equipo de trabajo se ha decidido crear ramas a partir de las incidencias que se vayan creando en el transcurso del proyecto. Una vez que la funcionalidad de estas ramas estén revisadas y probadas, se unirán con la rama principal del equipo de trabajo.

# Gestión de las ramas con Git

## **``git stash``** - Pasar cambios de una rama a otra sin hacer commit.

**Con esta función es posible mover los cambios entre ramas sin hacer commits y/o perder los cambios.**

Es una pila de ficheros que podemos usar para guardar ficheros con modificaciones de las que no queremos hacer commit.

		$ git stash --help
*Podemos acceder a una ayuda con todas las posibles opciones de la funcionalidad*

		$ git stash list 
*Veremos la lista de ficheros que hemos guardado en memoria con git stash*

		$ git stash save <nombre_stash>
*Guarda todos los ficheros en los que no hemos hecho commit dandole un nombre al stash*

		$ git stash show <nombre_stash>
*Muestra todos los ficheros que hay en un stash que hayamos guardado.*

		$ git stash pop 
*Recupera el ultimo stash y lo quita de la lista. Recuperará los cambios en la rama en la que nos encontremos.*

		$ git stash apply <nombre_stash> ó <número_index>
*Recupera el documento o el cambio especificado*

		$ git stash clear
*Borra todos los stash que hay en memoria*

		$ git stash drop -q <nombre_stash>
*Borra el stash indicado en el comando*


## Proceso para preparar la rama con la que trabajar a partir de la rama **```master```**.

**1.** Lo primero es actualizarse la estructura de las ramas:

		$ git fetch

**2.** Comprobamos en que estado estamos y nos cambios de rama sino nos encontramos en la rama **``master``**:
	
		$ git status
		$ git checkout master

**3.** Reseteamos la rama al último estado remoto:

		$ git reset --hard origin/master

**4.** Comprobamos cambios que se haya podido subir mientras este proceso:

		$ git pull origin master

**5.** Y por último, creamos la rama con un nombre corto y descriptivo que defina la nueva funcionalidad.

		$ git checkout -b <ejemplo_nombre_rama>

*Con esto nos aseguramos que partimos de la última version de la rama master.*


## Tarea de mergeo de la rama funcional con la rama **``master``**.

**1.** Realizamos los pasos hasta el nº **4** que vimos anteriormente para tener la última versión de ``master``:
	
		$ git fetch
		$ git reset --hard origin/master
		$ git pull origin master

**2.** Y ahora mergeamos nuestra rama sobre ``master`` (estando sobre la rama ``master``):
		
		$ git merge <ejemplo_nombre_rama>

**3.** Si existieran conflictos los resolvemos:
		
		$ git mergetool -t meld
***meld** o el editor de texto deseado.*

**4.** Borramos los archivos temporas/.orig creados en la resolución del conflicto:
	
		$ git clean -f

**5.** Hacemos commit sin mensaje ya **git** genera los commits de mergeo:
	
		& git commit
* una vez hecho el commit, salimos del editor de texto en el que entramos.*

**6.** Hasta aqui tendriamos mergeada la rama ``master``:

		$ git checkout <ejemplo_nombre_rama_unida_anteriormente>

**7.** Ahora como ya estamos en nuestra rama mergeamos con ``master``:
		
		$ git merge master

**8.** Ya está lista para subir nuestra rama con los cambios a una rama remota con el mismo nombre:
		
		$ git push origin <ejemplo_nombre_rama>


**9.** Por último, accedemos a **github** y pedimos el pull request desde nuestra rama recien subida a la rama ``master``. Esto dejará nuestra rama en un tablón en el que el encargado de revisar en ese momento podrá probar los cambios y a partir de ahí aprobar o rechazar el pull request. Si es aprobado, se unirán los cambios de esa rama con la rama ``master``.