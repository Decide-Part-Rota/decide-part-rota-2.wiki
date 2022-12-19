# Indicadores del proyecto
|       **Miembro del equipo**      | **Horas** | **Commits** | **LoC**    | **Test** | **Issues** | **Incremento**                                                                                                                                                                                         |
|:---------------------------------:|:---------:|-------------|------------|----------|------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Gestoso Torres, Alejandro Manuel  | 60        | 34          | 468        | 6        | 3          | Implementación de las tecnologías de react, js y css al apartado de autenticación (login, registro y página de bienvenida)                                                                             |
| Robledo Campa, Pablo José         | 61        | 34          | 580        | 6        | 6          | Implementación de las tecnologías de react, js y css a barra de navegación web responsive, adición de usuarios al censo y vista de votaciones públicas y privadas                                      |
| Sánchez Valenzuela, Pablo Aurelio | 59        | 19 (57)     | 210 (123)  | 6        | 1          | Intento de imprementacion de workflows, uno de GitHub actions para tests y otro para docker, ninguno subido en github, pero el de testing era funcional ya que otro grupo ya habia hecho el de testing |
| Stockwell Mendoza, Jaime          | 58        | 42          | 444        | 6        | 2          | Bot para listar y realizar votaciones en discord                                                                                                                                                       |
| Vázquez Monge, Francisco Javier   | 62        | 20          | 366        | 6        | 2          | Implementación de las tecnologías de react, js y css a la interfaz de votación                                                                                                                         |                                                                                                                         |

*Lo que va entre paréntesis consiste en lo que ha hecho nuestro compañero (Pablo Sánchez) que al final no se ha subido.

En el último commit, Pablo Robledo tuve que hacer un revert de la rama de develop, por tanto, usando git fame se puede ver que están todas las líneas de código anotadas para él, aunque los commits si están bien documentados.

Git fame de develop:
![Git fame grupo](https://user-images.githubusercontent.com/72874297/208321300-9ce9d935-1f35-4433-a4ba-248fb5023ee4.jpg)

Ahora procedo a subir las imágenes de gitfame para cada miembro de grupo, utilizando la última rama en la que han trabajado, para así se pueda ver sus líneas de código:

Git fame de Alejandro Manuel Gestoso Torres (Alejandro Gestoso):
![Git fame alex](https://user-images.githubusercontent.com/72874297/208321448-47e75d69-f045-44ad-a05c-19995cd5a2a4.jpg)

Git fame de Pablo José Robledo Campa (Pablo José Robledo Campa y Pablo Jose Robledo Campa ):
![Git fame robledo](https://user-images.githubusercontent.com/72874297/208321547-44aabf57-f1a6-469a-acf0-3f4c7cd79d63.jpg)

A este compañero hay que reducirle 80 líneas de código (en la tabla presentada ya se le han quitado) debido a que el usuario experimentó un problema mergeando código con un compañero de otro subgrupo de Rota, así que tuvo que resubirlas manualmente él, pero la autoría de esas líneas le pertenece a ese otro compañero.

Git fame de Pablo Aurelio Sánchez Valenzuela (Pablosancval):
![Git fame pablo](https://user-images.githubusercontent.com/72874297/208321507-2e2a9ecb-8ecf-4612-a544-8f830c901652.jpg)

Git fame de Jaime Stockwell Mendoza (jstockwell y James Stockwell Mendoza):
![Git fame james](https://user-images.githubusercontent.com/72874297/208321491-b0a4f1c6-424c-419f-bd82-5b0555e10cbf.jpg)

Git fame de Francisco Javier Vázquez Monge (javiervaz01 y Francisco Javier Vázquez Monge):
![Git fame vazquez](https://user-images.githubusercontent.com/72874297/208321582-de28e741-6795-404b-8856-23c11ec4d634.jpg)

*En cada git fame salvo en el de Alejandro Gestoso, en el resto de compañeros pueden aparecer con varios nombres, por ejemplo, su nombre y su uvus y cosas del estilo. Se puede ver entre paréntesis los diferentes nombres que han usado.


# Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:
* Decide-Part-Rota-1: Posibilidad de crear encuestas públicas, traducción de páginas y el github actions.
* Decide-Part-Rota-2: Aplicado react, js y css a toda la página, testing en selenium, bot de discord para votaciones.
* Decide-Part-Rota-3: Creado un servicio de autenticación en la página y la posibilidad de logearte con google, facebook y github.

# Resumen ejecutivo
En este proyecto se ha decidido trabajar en la mejora de la plataforma de votaciones decide junto con un par de grupos, formando el grupo Decide-Part-Rota. Este proyecto se trata de forma modular, es decir, que cada grupo se encarga de un módulo diferente que tendrá de cohesionarse con los otros 2, siendo nosotros el grupo Decide-Part-rota-2, que sería el encargado del módulo de cabina de votaciones. Los otros grupos serían Decide-Part-rota-1, que se encargaría del módulo de Censo y Decide-Part-rota-3, que se encargarían del módulo de Autenticación.

Nuestras tareas como módulo de Cabina consistieron en hacer un bot de Discord para poder votar en diversas votaciones mediante emojis y encargarnos de todo el apartado visual de la página, mediante tecnologías de React, JS y CSS.

Para este proyecto, a parte de las tecnologías implementadas habladas anteriormente, se ha utilizado el framework Django de Python y HTML para las vistas básicas de las páginas.

La cooperación con otros grupos ha consistido en peticiones entre los mismos para que hagan funcionalidades que nosotros necesitaríamos para luego desarrollar nuestras partes del trabajo. Algunas de las funcionalidades son las siguientes:
* Para los compañeros de censo (grupo Decide-Part-Rota-1): Se les ha encomendado la tarea de traducir toda la aplicación y que nos permitan la posibilidad de crear votaciones públicas, este grupo también se encargó de hacer tareas de GitHub Actions.
* Para los compañeros de autenticación (grupo Decide-Part-Rota-3): Se les encomendó la tarea de que se permita hacer login en diferentes plataformas, por ejemplo, Google, Facebook y GitHub. Este grupo se encargó de hacer todo el apartado de lógica interna de las autenticaciones con dichos servicios.

Como fruto del esfuerzo de ambos grupos junto con el nuestro, hemos podido alterar la interfaz del proyecto Decide original con un rediseño nuevo que permite una apariencia con diversos colores y formas, dando una sensación de una página con una estética renovada, agradable y, sobre todo, profesional.

Hablando un poco más en detalle sobre qué ha desarrollado este grupo en concreto y cual ha sido su incremento sobre la aplicación de Decide original, el grupo ha realizado las siguientes tareas:

* Se ha rediseñado la interfaz del apartado de login, creando, a partir del HTML básico una nueva versión que usa React y JS, dónde el formulario para iniciar sesión queda insertado en el propio HTML usando JS. A partir de esta página de inicio de sesión, se puede hacer login también desde Google, Facebook y GitHub, y también, poder acceder al formulario de registro.
* El formulario de registro también ha recibido un cambio de versión, ya que su interfaz es renovada aplicando los colores que se van a usar a lo largo de la página, y desde aquí, quien quiera registrarse podrá introducir sus datos y se le enviará un correo electrónico a la dirección que ha escrito, y tras verificarla, podrá iniciar sesión como usuario de la página.
* La página de bienvenida para el usuario que haya podido iniciar sesión correctamente también tiene una interfaz nueva, en este caso habrá una barra de navegación que permitirá navegar por las votaciones tanto públicas como privadas, así como la posibilidad de hacer logout. A parte de la barra de navegación (que persistirá en toda la aplicación), también aparecerá un mensaje de bienvenida para saludar al usuario que haya iniciado sesión y un botón que le permitirá acceder a las funcionalidades de administrador.
* También se han incluido vistas a las votaciones tanto públicas como privadas, comprobando antes de acceder a la votación si este usuario se ha logeado o no y si esta incluido o no en el censo de la propia votación.
* Dentro de la votación, se podrá ver tanto el título de la votación, como la descripción de la misma, y si iniciaste sesión, se podrán seleccionar las opciones para votar, y en caso de que no se esté logeado, aparecerá una pequeña pantalla de login.
* También hemos implementado un bot de Discord, el cual podrá listar todas las votaciones (tanto públicas cómo privadas) que dicho usuario tenga acceso y podrá obtener una en concreto para poder votar mediante el envío de un emoji hacia dicho bot.

Estas funcionalidades han sido todas las implementadas en el código final por el grupo Rota-2, que ya se explicarán en mayor detalle en los siguientes apartados.


## Descripción del sistema
Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico y hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de los subsistemas. Habrá una sección que enumera explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

La aplicación de decide es un proyecto organizado en varios paquetes o módulos interconectados. Estos incluyen: Autenticación, cabina, censo, visualización y votación.

Cada uno de estos módulos presta funcionalidades al resto de manera limitada, en nuestro proyecto, se ha estado trabajando con los módulos de autenticación, censo y cabina.

El módulo de autenticación ha añadido funcionalidades como añadir cuenta de discord o facebook así como vinculación con servicios de google. Esto nos ha repercutido en la capacidad de vincular un bot de discord con la aplicación capaz de ver las votaciones disponibles (públicas por motivos de seguridad) en un listado, eligiendo una de estas por un el ID de la votación y dar una respuesta con emoticonos de reacciones al mensaje que nos proporciona.

Adicionalmente este módulo ha sido instrumental a censo para preparar las susodichas votaciones públicas, para las que un usuario puede añadirse a sí mismo al censo de la votación. En este tipo de votaciones hace falta estar logueado, pero dadas sus características diferentes a las votaciones standard hemos decidido que sería conveniente preparar una pestaña a parte en la que estas fueran listadas a la que hemos llamado “boothList.html” y hemos diferenciado el listado de las votaciones standard o “privadas” dándoles una lista propia también llamada “boothListPrivate.html”. Ambas listas pueden ser encontradas en la ruta decide/booth/templates/booth

Por parte del grupo de censo nos hemos coordinado para habilitar las votaciones públicas que ya se había mencionado en el párrafo anterior, ellos han sido los encargados de traducir también al inglés la página, así como también han sido los desarrolladores de los workflows de github actions de testing/codacy y despliegue que al final han formado parte del proyecto Part Rota general.

Por nuestra parte también se han incluido vistas como un nuevo login y registro que entraría en contacto con el módulo de autenticación, las listas de votaciones que incluyen las que hemos mencionado públicas y por lo tanto están conectadas con el módulo de censo y de manera más independiente tenemos también una vista nueva de la votación en sí. Todo nuestro código de frontend ha sido testeado por diversas pruebas de selenium en las que hemos aplicado conocimientos de las prácticas para adaptar los autogenerados por la extensión de navegador al framework de django.

En una enumeración más directa de las tareas completadas por el equipo para el incremento funcional de la aplicación en el sector de cabina se han llevado a cabo las siguientes:
* Implementación de una nueva barra de navegación para la página elaborada en react
* Utilización de css para adaptar el estilo de la página
* Creación de la lista de votaciones privadas de la aplicación
* Creación de la lista de votaciones públicas de la aplicación
* Implementación de react para adaptar el login de la página
* Implementación de react para adaptar el sign up de la página
* Implementación de react para adaptar la página de cabina de la aplicación
* Creación de un bot de discord capaz de leer las listas de votaciones y que puede votar en ellas si una cuenta válida está vinculada al mismo.
* Testeo de todas y cada una de las vistas nuevas o retocadas del frontend de la página que se han contemplado en el incremento planteado por el equipo

También se contemplaba la compleción del workflow de github actions del proyecto, pero debido a problemas con el mismo y falta de comunicación con los otros grupos era una tarea que se estaba haciendo en duplicado. Esta tarea se dejó de lado por este motivo para evitar trabajo desperdiciado.


## Visión global del proceso de desarrollo
De cara al proceso de desarrollo, es de funcionaría de la siguiente manera. Uno de los subgrupos del Part desea que el Rota2 desarrolle una funcionalidad relacionada con la cabina. En este caso el miembro de este hipotético subgrupo debería de desplazarse hasta la pestaña de issues del fork principal de la organización. Una vez dentro éste deberá crear una issue siguiendo la plantilla propuesta para seguir dentro de la organización.

		Título: RotaY-XXX (Siendo Y el subgrupo que inicia la issue XXX el número de issue que le corresponda)
		Tags:
			Tipo: Bug, Question, Enhancement
			Prioridad: Low, Medium, Urgent
		Descripción a utilizar atendiendo al tipo de Issue:
			Tipo Bug:
				Entorno en el que se provoca el error
				Descripción del error
				Pasos para replicar dicho error
				Posibles soluciones a intentar (opcional)
			Tipo Question:
				Contexto de la pregunta
				Enunciado de la pregunta
			Tipo Enhancement:
				Descripción de la nueva Funcionalidad
				Módulos Afectados
				Cambios introducidos

Está Issue será vista por uno de los miembros del grupo de Rota2, y creará una réplica de la misma dentro del fork específico de Rota2, y añadiendo una tarjeta con la Issue asociada al Tablero Kanban bajo la columna de “To Do”. Tras esto la Issue se asigna a uno de los miembros del grupo y se crea una rama usando develop como base y utilizando el título de la Issue como nombre de la rama.

Cuando el desarrollo de la tarea comience la tarjeta creada dentro del tablero de Kanban se pasará a la columna “In Progress”. Y cuando el encargado de la misma finalice la tarea y los test asociados a las mismas, realizará un commit de los cambios al repositorio utilizando la plantilla propuesta por la organización, siendo esta:

		[type]: [description]
		[optional body]
		Tipos de [type]: Fix, feat, test
		[description]: Resumen corto y útil sobre el trabajo realizado en el commit
		[body]: Una descripción más en detalle de la nueva funcionalidad

Una vez se suba el commit la configuración establecida de Github Actions realizará un trabajo para buildear el proyecto, otro para ejecutar los test desarrollados y uno último para analizar el código mediante el uso de Codacy. Si el todos los trabajos se finalizan satisfactoriamente entonces se desplazará la tarjeta de la tarea de la columna “In Progress” a la columna “In Review” dentro del Tablero Kanban y el desarrollador asociado creará un Pull Request para mover los incrementos desarrollados a la rama de develop. La Pull Request creada deberá de ajustarse a la plantilla establecida como estándar:

		Título: Rota2-ZZZ (ZZZ es el número de la pr)
		Descripción: 
			Descripción de la funcionalidad implementada
			Resumen de los cambios introducidos y el impacto que pueda tener en otros módulos
			Listado de los cambios introducidos
			Notas Adicionales (Opcional)

Esta Pull Request será revisada por parte de otro miembro del equipo de desarrollo, comprobando no solo que Github Actions haya realizado el los trabajos correctamente, sino que también probará a mano la funcionalidad implementada. Si todo es correcto, la tarjeta de la actividad asociado se moverá de la columna “In Review” a la columna  “Done”, la Pull Request se acepta y los cambios se añaden a develop

Tras esto los cambios son enviados a la rama main  generando la específica Pull Request necesaria y cuando esta se acepte tras la revisión y sus cambios se encuentren en main. Podremos crear nuevamente una Pull Request en esta ocasión para la rama develop del Fork Principal de la organización. Esta Pull Request se revisará por parte de miembros de los otros dos Parts y si pasa tanto los trabajos de Github Actions como el revisión sus cambios, se añaden los cambios a la rama.

Una vez todas las funcionalidades se añadan a develop una última Pull Request se abrirá, siendo esta para pasar el incremento total de develop a main del fork principal. Si esta pasa todas las revisión por partes de miembros de todos los grupos y se acepta. Se lanzará una workflow de Github Actions nuevo que automáticamente creará la imagen de despliegue en Docker. La cual se puede descargar y utilizar para desplegar la aplicación en local.


## Entorno de desarrollo (800 palabras aproximadamente)
Entrando en el tema del entorno de desarrollo del proyecto, en primer lugar, cabe decir que todos y cada uno de los integrantes del grupo hemos usado el mismo entorno de desarrollo ya que, obviamente, hemos contribuido a la misma aplicación, por tanto tenemos que disponer de todas las herramientas para poder ejecutar correctamente el proyecto.
Todos los miembros del equipo hemos usado Visual Studio Code, ya que, aparte de ser el IDE recomendado por la asignatura, es en el que más cómodo trabajamos cada uno.

Para poder usar usar la aplicación en local en primer lugar es necesario clonar el repositorio con el comando ‘git clone’, seguido de la url del repositorio. A continuación, para que funcione todo el entorno del proyecto, es necesario realizar la instalación de todos los requerimientos del proyecto, los cuales se encuentran en el archivo requirements.txt. Para instalarlo es tan simple como ejecutar el comando ‘pip install -r requirements.txt’ en el directorio donde se encuentra este archivo, por supuesto.
A continuación, para realizar la creación de una base de datos en postgres, es necesario realizar los comandos que nos han sido proporcionados por parte de los profesores de la asignatura: 
‘sudo su - postgres’ para inicializar el entorno de postgres
‘psql -c “create user deide with password ‘decide’”’ para crear un usuario.
‘psql -c “create database decide owner decide’ para crear la base de datos

Una vez que ya se ha creado la base de datos y el usuario con permisos para acceder a ella es necesario realizar algunos ajustes en el archivo local_settings.py, que se encuentra en la carpeta raíz del proyecto, con los datos tanto de la base de datos como del usuario creados.

Una vez que estos pasos anteriores han sido realizados y no hay problemas se puede desplegar la aplicación. Para ello hay que lanzar en primer lugar 3 comandos, para que se realicen las migraciones del proyecto y se lance:
‘./manage.py makemigrations’
‘./manage.py migrate’
‘./manage.py runserver’
Tras esto, el sistema debería estar corriendo y podemos acceder a él mediante la url que aparece en la propia consola de comandos, o localhost:8000.

Por otra parte, para ejecutar el proyecto con docker, el principal de los 3 grupos que estamos trabajando en conjunto, se puede hacer de dos formas distintas. Por una parte, tras situarse en la carpeta de docker del proyecto, ejecutar el comando ‘docker compose up’, y tras haberse creado las imágenes, lanzar los contenedores. Así, se puede acceder mediante la misma url que antes, en localhost:8000. Si, en otro caso, se quiere entrar en un contenedor activo, simplemente es necesario realizar el comando ‘docker exec -it nombre /bin/bash’.
Por otra parte, se puede lanzar tras descargarse las imagenes que están subidas al repositorio remoto de DockerHub (https://hub.docker.com/repository/docker/decidepartrota/decide_part_rota), con ‘docker pull decidepartrota/decide_part_rota, y cambiando los tags correspondientes a decide_web, decide_nginx y decide_postgres, y ejecutarlas con ‘docker run’.

Por último, si se desea usar vagrant, basta con, tras acceder a la carpeta de vagrant del proyecto, ejecutar el comando ‘vagrant up’, y accediendo a la misma url que ya se ha comentado anteriormente, localhost:8000. También se puede acceder al interior de la máquina virtual mediante el comando ‘vagrant ssh’. Por último, para pararla, simplemente es necesario realizar el comando ‘vagrant halt’.


## Ejercicio de propuesta de cambio
En el caso de que se quiera introducir un cambio en el proyecto debemos seguir los paso enumerados a continuación:
1. Creación de la Issue en el fork específico del grupo ya sea en el del grupo 2  o en el principal para los otros.

		Título: Rota2-XXX (Siendo XXX el número de issue que le corresponda)
		Tags: 
			Tipo: Bug,Question, Enhancement
			Prioridad: Low, Medium, Urgent
		Descripción a utilizar atendiendo al tipo de Issue:
			Tipo Bug:
				Entorno en el que se provoca el error
				Descripción del error
				Pasos para replicar dicho error
				Posibles soluciones a intentar (opcional)
			Tipo Question:
				Contexto de la pregunta
				Enunciado de la pregunta
			Tipo Enhancement:
				Descripción de la nueva Funcionalidad
				Módulos Afectados
				Cambios introducidos 

2. Adición de la Issue al Tablero Kanban y posterior asignación de la tarea a un miembro del equipo
3. Desplazamiento de la tarea en Tablero de Kanban a “In Progress” y creación de una rama de feature desde develop utilizando como nombre de la rama el título de la Issue, es decir Rota2-XXX.
4. Desarrollo del incremento funcional dentro la rama de la feature.
5. Commitear el cambio realizado utilizando la plantilla propuesta, siendo esta:

		[type]: [description]
		[optional body]
		Tipos de [type]: Fix, feat, test
		[description]: Resumen corto y útil sobre el trabajo realizado en el commit
		[body]: Una descripción más en detalle de la nueva funcionalidad

6. Creación de Pull Request para el traslado de los cambios desde la rama de feature hasta la rama develop, la Pull Request debe seguir la plantilla escogida siendo esta:

		Título: Rota2-ZZZ (ZZZ es el número de la pr)
		Descripción: 
			Descripción de la funcionalidad implementada
			Resumen de los cambios introducidos y el impacto que pueda tener en otros módulos
			Listado de los cambios introducidos
			Notas Adicionales (Opcional)	

7. Revisión de los cambios por parte de un compañero e introducción de los mismo en develop. Para la revisión el encargado verá que el workflow especificado se complete correctamente, incluyendo esto los test.  Adicionalmente este también probará personalmente que la funcionalidad funciona.

8. Creación de Pull Request a la rama principal una vez todas las funcionalidades se acaben utilizando la misma plantilla que la presentada en el paso 6

9. Aceptación de la Pull Request tras su comprobación

10. Creación de una Pull Request para la rama develop del fork principal siguiendo la plantilla descrita en el paso 6

11. Comprobación de los cambios introducidos por miembros de los otros subgrupos y Posterior rechazo o aceptación

12. Creación de una Pull Request para trasladar los cambios de la rama develop a la rama principal (main) del fork principal

13. Comprobación de la Pull Request descrita en paso 12 por parte de los miembros de todos los grupos

14. Aceptación de dicha Pull Request y creación automatizada de la imagen de Docker por medio de GithubActions. 



## Conclusiones y trabajo futuro
Durante el desarrollo de este trabajo han acontecido múltiples problemas tales como falta de tiempo, mala comunicación entre algunos subgrupos de trabajo y, por supuesto, múltiples problemas relacionados con la configuración del proyecto. Para afrontar estos desafíos el equipo de desarrollo ha tenido que invertir mucho tiempo y esfuerzo, lo cual bajo nuestro punto de vista, ha resultado en un incremento útil sobre el código base de la aplicación. 

No obstante, de cara a futuros proyectos de este calibre el equipo de trabajo tiene como objetivo con mejor con un entendimiento de la estructura del proyecto y las tecnologías que este implementa, así como la creación de una estrategia de ramificación útil que permita trabajar sin que se cree  cuello de botella. Estos dos cambios deberían de resolver casi en su totalidad todos los problemas presentados en este desarrollo y por ello se tomarán muy en cuenta.

A pesar de los problemas encontrados el equipo considera fructífero el desarrollo acontecido, dado que se han aprendido múltiples lecciones sobre el desarrollo de proyectos software a una mayor escala. Por ello creemos que aunque se necesitan corregir ciertos aspectos tales como la planificación del tiempo, ha sido un desarrollo que realmente ha sido útil para nuestro desarrollo 
