En este documento describiremos de que forma va a organizar el código el grupo de trabajo, Decide-Ganímedes-Almacenamiento.

## Cómo hacer los commits

### Estructura del mensaje

El mensaje de un commit debe constar de 3 partes separadas por una línea en blanco, un título, un cuerpo opcional y un pie opcional.

La estructura del commit deber ser parecido al siguiente esquema:

~~~

  type: subject

  body

  footer

~~~

Como se puede observar el título del commit consta de 2 partes, el tipo de cambio que se ha hecho en el código y el asunto del mensaje.

### Type/Tipo

El tipo dentro del mensaje del commit, se refiere al tipo de cambio que se ha realizado sobre el código. Se utilizarán los siguientes tipos:

* feat: Incluir una nueva caracaterítica al sistema desarrollado.
* fix: Se ha solucionado un bug en el código
* docs: Se ha añadido o realizado cambios sobre la documentación.
* style: Se han aplicado cambios de formato en el código.
* refactor: Se han hecho cambios de refactorización en el código.
* test: Se han creado tests o aplicado cambios sobre los mismos.
* chore: Configuración de tareas de build, configuración y empaquetado.

### Subject/Asunto del commit

El asunto deber ser claro y conciso. No debería contener mas de 50 caracteres. Debe iniciar con una letra mayúscula y no terminar con un punto. Una buena práctica sería escribir el asunto del commit en inglés, pero para mantener una consistencia entre todos los commits del grupo, todo se escribirá en castellano.

### Body/Cuerpo del commit

Los commits que vamos a generar no siempre serán lo suficientemente complejos como para generar un cuerpo dentro del commit. Unicamente lo escribiremos en el caso de que requiera una explicación y un contexto. 

Debemos usar el cuerpo de commit unicamente para el explicar el "Qué" y el "Por qué" del cambio. No deberemos explicar el "Cómo" dentro del cuerpo de un commit.

Para escribir un cuerpo requeriremos una linea en blanco entre el título y el cuerpo, además deberemos limitar a 72 el numero de caracteres que de cada linea del cuerpo del commit.

### Footer/Pie del commit

El pie del commit será opcional. En esta parte deben aparecer los IDs de las incidencias que estan relacionadas con el commit en cuestión.


## Gestión del los Pull Request

Una vez se haya terminado una nueva funcionalidad en una rama de funcionalidad, se tendrá que solicitar un pull request para que dicho cambio sea revisado por un encargado. Dicho pull request tendrá que llevar un formato.

Para crear una plantilla de pull request de nuestro grupo de trabajo se ha hecho uso de las facilidades que da Github para generar este tipo de plantilla. Github permite crear un directorio llamado ".github", en el que añadir nuestras plantillas. 

En el caso de los pull request nuestro equipo de trabajo ha añadido un archivo markdown llamado ["pull_request_template.md"](https://github.com/danhidsan/decide-ganimedes-almacenamiento/blob/master/.github/pull_request_template.md). Con este archivo conseguimos que a la hora de realizar un pull request, GitHub nos muestre la plantilla que nosotros hemos generado en la descripción del pull request tal y como se muestra en esta imagen.

![Captura pull request](./images/captura_pull_request.png)

Cada vez que hagamos un pull request, deberemos añadir tambien, a uno o varios revisores, añadir una o mas etiquetas, un proyecto en el caso de que lo hubiera y un milestone en el caso de que lo hubiera.

Una vez que el pull request ha sido revisado y a pasado todos los test pertinentes, el coordinador del grupo de trabajo debe unir los cambios con la rama "master" con el botón "Merge" que proporciona GitHub.


### Referencias

- [Commit message style guide](http://udacity.github.io/git-styleguide/)