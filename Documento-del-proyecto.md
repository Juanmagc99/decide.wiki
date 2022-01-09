### Indicadores del proyecto
| Miembro del equipo                                         |     Horas     |   Commits  |  LoC  |  Test  |  Issues  |      Incremento      |
| ----------------------------------------------------       |    --------   |  --------  | ----- |  ----  |  ------  |   -----------------  |
| [Barba Sigüenza, Jesús](https://github.com/Jesusjbs)       |     [1-10]    |     17     |  621  |    6   |     5    |   Implementación de la interfaz de inicio de cabina y encuestas rápidas. |
| [Esqueen Saavedra, Lizseth](https://github.com/lizesqsaa)  |     [1-10]    |     18     |  445  |    6   |     2    |   Implementación de la votación con orden de preferencia. |
| [Hernández Quesada, Fernando](https://github.com/ferherque)|     [1-10]    |     17     |  490  |    6   |     5    |   Implementación de la votación SI/NO (dicotómica), interfaz de votación SI/NO y reseteo de votaciones. |
| [Ibañez Montero, Julia](https://github.com/julibamon)      |     [1-10]    |      5     |  231  |    2   |     0    |   Implementación de la URL personalizada para cada votación.  |
| [Moguer Villalba, Manuel](https://github.com/manmogvil)    |     [1-10]    |     45     |  415  |    6   |     5    |   Implementación de la votación SI/NO (dicotómica) e interfaz de votación SI/NO. |
|                          TOTAL                             |     [1-10]    |      x     |   x   |    x   |     x    |   Implementación de nuevos tipos de votación y cambios en la interfaz tanto en el módulo de votación como en el de cabina.

Las horas de cada miembro se han estimado según el trabajo realizado en el propio proyecto y a las reuniones que se han tenido, ya que no se ha utilizado una herramienta específica para su medición. En cuanto a los incrementos, hay tareas que se han realizado por pares, por lo que aparecen en dos miembros.
Para el recuento de commits y número de lineas de código, se usa el siguiente comando personalizado a partir de los datos que nos ofrece el comando git log:
```
git log --all --numstat --pretty="%H" --author="author" --since=1.year | awk 'NF==3 {plus+=$1; minus+=$2} NF==1 {total++} END {printf("lines added: +%d\nlines deleted: -%d\ntotal commits: %d\n", plus, minus, total)}'
```

### Integración con otros equipos
No se ha podido realizar la integración con otros equipos debido a problemas con el driver psycopg2, que con django 2.0 con una base de datos Postgres da errores al hacer uso de usuarios.

## Resumen ejecutivo
El grupo egc-veleta-g4 se encarga de los subsistemas de autenticación y censo. El subsistema de censo se ha abandonado mientras que el de autenticación ha continuado su desarrollo aunque con algunas limitaciones que no han permitido su despliegue en Heroku ni la integración continua con Github Actions.

En el repositorio de este equipo se ha subido nuestro proyecto el cual pretende dar solución o añadir funcionalidad a:
* 	Implementar login y logout
* 	Implementar cambio de contraseña
* 	Implementar registro con activación por correo
* 	Implementar reseteo de contraseña por correo

Para llevar a cabo cada implementación hemos usado sistema operativo de Ubuntu, entorno de desarrollo Visual Studio Code, para el despliegue Docker entre otros (Phython, Postgres,etc).Cada funcionalidad se ha testeado con pruebas unitarias.
 
Cada issue descrita anteriormente ha sido creada dentro del proyecto con tres estados (To do, In progress y Done)
Para la gestión de las ramas y commits se han hecho usando unas plantillas en común, así como la elaboración de incidencias.



### Descripción del sistema

**Introducción**

Se realizará una explicación acerca del módulo de autenticación.

El subsistema de autenticación podemos decir que es una parte esencial del sistema, ya que permite la gestión de los usuarios y por tanto la interacción de estos.

**Punto de vista arquitectónico**

Los usuarios podrán registrarse, hacer login y logout y reestablecer su contraseña en el módulo de autenticación.

**Punto de vista arquitectónico**
Se han creado/modificado los ficheros de url, de modelos, de formularios, de vistas y de plantillas del módulo de autenticación.

### Visión global del proceso de desarrollo
El proceso desde que se desea implementar un cambio hasta que dicho cambio es integrado en producción se divide en varias fases claramente diferenciadas: `Creación, Desarrollo, Integración y revisión grupal o general y Corrección grupal o general (Opcional)`, estas fases dependen del repositorio en el que se encuentre en cada momento dicho cambio.

Las fases `Creación, Desarrollo, Integración y revisión grupal y Corrección grupal (Opcional)` se realizan estando el cambio en el repositorio del subgrupo encargado de su desarrollo, mientras que las fases `Integración y revisión general y Corrección general (Opcional)` se llevan a cabo estando el cambio en el [repositorio general](https://github.com/egc-veleta/decide). Cabe destacar que la fase de Creación difiere un poco dependiendo de si lo que se desea es una solicitud de cambio de alguna funcionalidad, documentación o configuración hacia algún subgrupo o subgrupos (incidencia) o si por el contrario lo que se desea es realizar un cambio para añadir alguna nueva funcionalidad, documentación o configuración (incremento).

**Creación de solicitud de cambio (Incidencia)**

Esta fase es la que da comienzo al proceso de desarrollo de un cambio. En esta fase se debe crear una issue a través de la plantilla de incidencias y siguiendo las indicaciones que se encuentran en el apartado “Haciendo uso de plantilla” que se puede encontrar en la sección de la wiki [creación de issues](https://github.com/egc-veleta/decide/wiki/Creaci%C3%B3n-de-issues). Aquí aparecen cuatro casos:
* La incidencia está dirigida hacia el mismo subgrupo al que pertenece la persona que crea dicha petición de cambio. En tal caso se debe crear en el repositorio de dicho subgrupo.
* La incidencia está dirigida a varios subgrupos. En tal caso se debe crear en el repositorio general.
* La incidencia está dirigida a un subgrupo distinto del que pertenece la persona que crea dicha petición de cambio y el problema se encuentra en el repositorio general. En tal caso se debe crear en el repositorio general.
* La incidencia está dirigida a un subgrupo distinto del que pertenece la persona que crea dicha petición de cambio y el problema se encuentra aún en el repositorio de dicho subgrupo. En tal caso se debe crear en el repositorio de dicho subgrupo.
Esta solicitud de cambio se deberá trasladar a través de las distintas columnas existentes en el tablero Kanban según avance en las fases.

**Creación de solicitud de cambio (Incremento)**

Esta fase es la que da comienzo al proceso de desarrollo de un cambio. En esta fase se debe crear una issue siguiendo las indicaciones que se encuentran en el apartado “Sin plantilla” que se puede encontrar en la sección de la wiki [creación de issues](https://github.com/egc-veleta/decide/wiki/Creaci%C3%B3n-de-issues).
Esta solicitud de cambio se deberá trasladar a través de las distintas columnas existentes en el tablero Kanban según avance en las fases.

**Desarrollo del cambio**

Esta fase comienza moviendo la solicitud de cambio de la columna “To do” a la columna “In progress” del tablero Kanban. Tras esto, se creará una rama a partir de la rama develop. Dicha rama deberá respetar la política de nombres que se indica en la sección de la wiki [política de ramas](https://github.com/egc-veleta/decide/wiki/Pol%C3%ADtica-de-ramas).
Una vez creada se da el proceso de desarrollo del código o de la documentación y aparecen dos casos:
* El cambio es de documentación. En tal caso, como toda la documentación del proyecto se encuentra en la wiki del repositorio general se editará la sección correspondiente.
* El cambio es de una funcionalidad o de configuración. En tal caso se detalla en el siguiente párrafo.

Siendo el cambio de funcionalidad o de configuración es normal que se tengan que modificar varios archivos y por tanto que se haga en local en un entorno de desarrollo integrado. Para ello surgen varias posibilidades:
* Se tiene el repositorio ya clonado en local, pero no actualizado con la creación de la rama. En tal caso se realiza un `git pull` para actualizar en local los cambios que hayan surgido en el repositorio remoto y se puede comenzar a trabajar.
* Se tiene el repositorio ya clonado en local y actualizado con la creación de la rama. En tal caso se está listo para realizar la implementación correspondiente.
* Se tiene el repositorio ya clonado en local y actualizado, pero se está en otra rama que no es la nueva. En tal caso se realiza un `git checkout ‘nueva_rama’` o `git switch ‘nueva_rama’` y se puede comenzar a trabajar. Si no se tiene actualizado realizar el primer punto antes.
* No se tiene el repositorio clonado en local. En tal caso se realiza un `git clone ‘url_repositorio’` para clonar el repositorio remoto en local, luego se realiza un `git checkout ‘nueva_rama’` o `git switch ‘nueva_rama’` y se puede comenzar a trabajar.

Una vez se ha realizado el proceso de implementación de código o de configuración, se ha desplegado en local el sistema y se ha comprobado que el cambio está listo para subirse al repositorio remoto se realiza un commit. Dicho commit deberá contener un título y una descripción tal y como se indica en la plantilla que también se puede encontrar en la sección de la wiki [plantilla de commits](https://github.com/egc-veleta/decide/wiki/Plantilla-de-commits).

**Integración y revisión grupal**

En esta fase se integra la rama creada para el cambio con la rama `develop`, ambas ramas pertenecientes al mismo repositorio. Esta solicitud de integración debe ser revisada por al menos dos miembros del subgrupo (comprobado de forma automática por GitHub), y ninguno de estos puede ser el desarrollador/a del cambio. Los revisores deberán comprobar en local que los cambios que se desean integrar son los adecuadas y que no generan conflictos con lo ya existente en el repositorio. 

Una vez realizada la revisión y aprobada dicha solicitud se unen las ramas a través de la opción de “merge”.

Esta fase no se da por finalizada, pues habría que realizar el mismo proceso para integrar la rama `develop` con la rama `master`, ambas pertenecientes al mismo repositorio. De nuevo, esta solicitud de integración debe ser revisada, pero esta vez por al menos cuatro miembros del subgrupo (comprobado de forma automática por GitHub), y ninguno de estos puede ser el desarrollador/a del cambio, además el cambio debe haber pasado por otra rama antes de llegar a la rama `master` (comprobado de forma automática por GitHub). Los revisores deberán comprobar en local que los cambios que se desean integrar son los adecuadas y que no generan conflictos con lo ya existente en el repositorio. 
Una vez realizada la revisión y aprobada dicha solicitud se unen las ramas a través de la opción de “merge”, y se procede a ver el comportamiento del sistema desplegado en Heroku, si está bien se da por concluida está fase y se mueve la issue a la columna “Done” del tablero Kanban, en caso contrario surge la fase de corrección grupal.
Cabe mencionar, que durante todo el proceso de integración, la integración contínua de GitHub Actions deberá ser satisfactoria, en caso contrario no se podrá continuar y se deberá resolver.

**Corrección grupal (Opcional)**

Esta fase puede darse o no, y ocurre cuando en un cambio que se encuentra en el repositorio del subgrupo y que parecía estar correcto aparecen errores no deseados. Surgen dos posibilidades:
* Quien detecta el error no es el desarrollador del cambio (lo más usual). En tal caso se crea una incidencia, comenzando de nuevo las fases de Creación, Desarrollo, Testeo e Integración y revisión grupal.
* Quien detecta el error es el propio desarrollador del cambio. En tal caso no sería necesario la creación de una incidencia y se comenzaría de nuevo las fases de Desarrollo, Testeo e Integración y revisión grupal.

**Integración y revisión general**

En esta fase, se desea llevar a cabo la integración del repositorio del subgrupo con el repositorio general, para ello se debe seguir las indicaciones que aparecen en la sección de la wiki [integración entre repositorios](https://github.com/egc-veleta/decide/wiki/integraci%C3%B3n-entre-repositorios). En esta sección se describe que la integración debe hacerse desde la rama master del repositorio del subgrupo con la rama [feature/11-IntegracionRepositorios](https://github.com/egc-veleta/decide/tree/feature/11-Integraci%C3%B3nRepositorios) esta rama es una rama intermedia creada para corregir sobre ella los conflictos que puedan existir y para eliminar/modificar los archivos de configuración de docker o Heroku, ya que el archivo `.gitignore` no los detecta y debemos hacerlo mano.

Una vez está todo listo, se produce la integración de dicha rama anterior con la rama `develop`, ambas del repositorio general. Esta solicitud de integración necesita ser revisada por al menos cuatro miembros (comprobado de forma automática por GitHub). Los revisores deberán comprobar en local que los cambios que se desean integrar son los adecuadas y que no generan conflictos con lo ya existente en el repositorio, rechazándola en otro caso. 

Finalmente, se produce la etapa final de integración y que da lugar a que el cambio esté en producción. Se lleva a cabo la integración de la rama `develop` con la rama `master`, ambas del repositorio general. Esta solicitud de integración necesita ser revisada por al menos seis miembros (comprobado de forma automática por GitHub). Los revisores deberán comprobar en local que los cambios que se desean integrar son los adecuadas y que no generan conflictos con lo ya existente en el repositorio, rechazándola en otro caso. 

Tras hacer el “merge” se comprueba el sistema desplegado en Heroku para confirmar que se ejecuta de la forma esperada, en caso contrario se abre la fase de corrección general. Cabe mencionar, que durante todo el proceso de integración, la integración contínua de GitHub Actions deberá ser satisfactoria, en caso contrario no se podrá continuar y se deberá resolver.

**Corrección general (Opcional)**

Esta fase puede darse o no, y ocurre cuando en un cambio que se encuentra en el repositorio general y que parecía estar correcto aparecen errores no deseados. Surgen dos posibilidades:
* Quien detecta el error no es el desarrollador del cambio (lo más usual). En tal caso se crea una incidencia, comenzando de nuevo las fases de Creación, Desarrollo, Testeo e Integración y revisión grupal.
* Quien detecta el error es el propio desarrollador del cambio. En tal caso no sería necesario la creación de una incidencia y se comenzaría de nuevo las fases de Desarrollo, Testeo e Integración y revisión grupal.

### Entorno de desarrollo
Antes de empezar a desarrollar cambios en la aplicación decide, todos los miembros han tenido que configurar sus equipos. Para poder ejecutar la aplicación e instalar las correspondientes herramientas, es necesario tener Ubuntu en el equipo. Algunos de los miembros del grupo han optado por hacer una partición de disco y tener paralelamente Windows y Ubuntu, otros miembros han optado por tener una máquina virtual en Windows e instalar Ubuntu dentro de la máquina (esta opción es mucho menos recomendable ya que las máquinas virtuales no tienen tanta capacidad y pueden dar fallos al instalar algunas herramientas, además, suele ejecutarse todo mucho más lento). 

Una vez todos teníamos Ubuntu en el equipo, decidimos utilizar el entorno de desarrollo integrado (IDE) Visual Studio Code, ya que ha sido una herramienta recomendada por la asignatura, que los miembros del equipo manejaban con soltura y que ofrece una configuración y uso fácil. Con Visual Studio se puede ejecutar la aplicación desde la propia consola de la herramienta y hacer uso de git de manera fácil y visual (commits con o sin comandos, sistema intuitivo para moverse entre ramas, etc).

Decide, en uso del framework Django, se despliega dentro del entorno virtual de Python. Se han instalado los paquetes de Python3 con el siguiente comando en la consola de Linux:
	sudo apt-get install python3 python3-venv python3-pip postgresql libpq-dev
Para poder desarrollar dentro de este entorno ha sido necesario en primer lugar crear desde la consola un espacio virtual mediante el siguiente comando:
python3 -m venv <myenvname> 
Siendo <myenvname> el nombre que cada miembro haya elegido llamar a su espacio virtual.  Para poder desarrollar y hacer uso con éxito de las herramientas de desarrollo, todo miembro del equipo ha trabajado siempre dentro de este espacio virtual, activándolo con el siguiente comando cada vez que iba a empezar con el desarrollo:
	source <myenvname>/bin/activate 

Una vez todo lo anterior estaba preparado, se ha procedido a configurar decide dentro de nuestro ordenador para poder desplegarla aplicación y empezar con el desarrollo. Los pasos a seguir han sido clonar el repositorio de github con comandos de git (git clone https://github.com/EGCETSII/decide.git), al igual que se hizo en la primera práctica. Para clonar el repositorio creamos una carpeta nueva para diferenciarla de la carpeta creada en las prácticas. Dentro de esta carpeta hemos ejecutado lo aprendido en prácticas como el requirements.txt o creado el usuario y la base de datos para el nuevo proyecto:
	pip install requirements.txt
	sudo su – postgres (para entrar en postgres)
	psql -c “create user decide with password ‘password’” (para crear el usuario)
	psql -c “create database decidebd owner decide” (para crear la base de datos)

Tras configurar decide en nuestro nuevo proyecto hemos creado el test de selenium visto en prácticas y comprobado que corrían los test de selenium y de cada módulo. 
Una vez los tests corrían sin problema pudimos empezar con el desarrollo ya que todo estaba configurado correctamente y no tuvimos ningún problema para ejecutar decide desde nuestra nueva carpeta de proyecto, sólo tuvimos que configurar bien el archivo local_settings.py para indicar el puerto que queríamos usar. Así, hemos podido ejecutar la aplicación desde el localhost con el comando python3 ./manage.py runserver.
Como otra herramienta de despliegue hemos querido usar Docker, que es un proyecto de código abierto que automatiza el despliegue de aplicaciones dentro de contenedores de software. 
Para instalar Docker hemos seguido los pasos de las prácticas:
1.	Desinstalar versiones antiguas con sudo apt-get remove docker docker-engine docker.io containerd runc
2.	Instalar dependencias con sudo apt-get update y sudo apt get install \ apt-transport-https \ ca-certificates \ curl \ gnupg \ lsb-release
3.	Instalar llave de cifrado con curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
4.	Añadir el repositorio con echo \ "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \ $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
5.	Instalar Docker con sudo apt-get update y sudo apt-get install docker-ce docker-ce-cli containerd.io 
6.	Instalar docker compose con sudo apt-get install docker-compose
7.	Añadir nuestro usuario al grupo docker con sudo usermod -aG docker <user>, siendo <user> el usuario. 

Una vez instalamos docker, nos movimos al directorio docker dentro de la carpeta de nuestro proyecto decide y realizamos los cambios necesarios para configurar docker a nuestro proyecto y así poder ejecutar la aplicación. Estos cambios son dentro de docker-compose.yml, de Dockerfile, de requirements.txt y de docker-settings.py. Con estos cambios definimos una versión para la imagen, para la imagen de partida, una versión binaria para psycopg2, definimos el parámetro postgres_password y añadimos el parámetro PASSWORD  a la url. 

Una vez hicimos toda esta configuración pudimos ejecutar decide con docker entrando en el directorio docker dentro de nuestro proyecto y ejecutando el comando docker-compose up.

También hemos desplegado la aplicación usando la herramienta Heroku. Para desplegar decide, al igual que con docker, hemos tenido que hacer algunas configuraciones e instalaciones para poder ejecutar decide con éxito usando Heroku.
Para ello, hemos añadido el import de Heroku en el settings.py de decide con el siguiente comando:
		import django_heroku y activado con django_heroku.settings(locals())
Tuvimos que indicar la BASEURL como nuestra applicación en Heroku, además de definir la propiedad "APIS".
Tuvimos que modificar el archivo Procfile de Heroku. En primer lugar preparamos el repositorio poniendo en el release: sh -c ‘cd decide && Python manage.py migrate’ y especificamos el comando para lanzar decide en web: sh -c ‘cd decide && gunicorn decide.wsgi –log-file –‘.
En último lugar, nos conectamos a Heroku y creamos un super usuario con el comando:
heroku run -a YOUR APP NAME “sh -c ‘cd decide && Python manage.py createsuperuser’”
Con esto, ya pudimos proceder al despliegue: git push heroku master.