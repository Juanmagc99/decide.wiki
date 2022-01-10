### Indicadores del proyecto
| Miembro del equipo                                         |     Horas     |   Commits  |  LoC  |  Test  |  Issues  |      Incremento      |
| ----------------------------------------------------       |    --------   |  --------  | ----- |  ----  |  ------  |   -----------------  |
| [de la Prada Prados, Francisco](https://github.com/galeon2098)       |     62    |     5     |  212  |    0   |     10    |   Implementación de las validaciones y el css de los templates. |
| [Rico Ostos, Daniel](https://github.com/danricost)  |     66    |     11     |  844  |    6   |     10    |   Implementación de registro, login, logout.

### Integración con otros equipos
No se ha podido realizar la integración con otros equipos debido a problemas con el driver psycopg2, que con django 2.0 con una base de datos Postgres da errores al hacer uso de usuarios.

## Resumen ejecutivo
El grupo egc-veleta-g4 se encarga de los subsistemas de autenticación y censo. El subsistema de censo se ha abandonado mientras que el de autenticación ha continuado su desarrollo aunque con algunas limitaciones (antes mencionadas) que no han permitido su despliegue en Heroku ni la integración continua con Github Actions.

En el repositorio de este equipo se ha subido nuestro proyecto el cual pretende dar solución o añadir funcionalidad a:
* 	Implementar login y logout
* 	Implementar cambio de contraseña
* 	Implementar registro con activación por correo
* 	Implementar reseteo de contraseña por correo


### Descripción del sistema

**Introducción**

El subsistema de autenticación podemos decir que es una parte esencial del sistema, ya que permite la gestión de los usuarios y por tanto la interacción de estos con las funcionalidades del sistema.

**Punto de vista arquitectónico**

Los usuarios podrán registrarse, hacer login y logout y reestablecer su contraseña en el módulo de autenticación.

**Punto de vista funcional**

Se han creado/modificado los ficheros de url, de modelos, de formularios, de vistas y de plantillas del módulo de autenticación.

### Visión global del proceso de desarrollo
Desde que se desea implementar un cambio hasta que dicho cambio es integrado en producción se producen varias fases: `Creación, Desarrollo, Integración y revisión grupal o general`, estas fases dependen del repositorio en el que se encuentre en cada momento dicho cambio.

**Creación de solicitud de cambio**

Tanto para incidencias como para incrementos se usará como plantilla el tablero Kanban de Github y se seguirán las indicaciones que se encuentran en el apartado “Haciendo uso de plantilla” que se puede encontrar en la sección de la wiki [creación de issues](https://github.com/egc-veleta/decide/wiki/Creaci%C3%B3n-de-issues).

**Desarrollo del cambio**

Tanto si es para un cambio de código como si es para la documentación, se empezará moviendo la solicitud de cambio de la columna “To do” a la columna “In progress” del tablero Kanban. Tras esto, se creará una rama a partir de la rama develop. Dicha rama deberá respetar la política de nombres que se indica en la sección de la wiki [política de ramas](https://github.com/egc-veleta/decide/wiki/Pol%C3%ADtica-de-ramas).

Tras realizar el cambio y subirlo, se pondrá la issue en “Done” y comenzará su revisión.

**Integración y revisión grupal**

En esta fase se integra la rama creada para el cambio con la rama `develop`, ambas ramas pertenecientes al mismo repositorio. Antes los miembros de equipo se pondrán de acuerdo para que alguien la revise. Los revisores deberán comprobar en local que los cambios que se desean integrar son los adecuadas y que no generan conflictos con lo ya existente en el repositorio. Una vez realizada la revisión y aprobada dicha solicitud se unen las ramas a través de la opción de “merge”.

Para mergear develop en master antes tendrá que darse por finalizado el proyecto al completo.

**Integración y revisión general**

En esta fase, se desea llevar a cabo la integración del repositorio del subgrupo con el repositorio general, para ello se debe seguir las indicaciones que aparecen en la sección de la wiki [integración entre repositorios](https://github.com/egc-veleta/decide/wiki/integraci%C3%B3n-entre-repositorios). En esta sección se describe que la integración debe hacerse desde la rama master del repositorio del subgrupo con la rama [feature/11-IntegracionRepositorios](https://github.com/egc-veleta/decide/tree/feature/11-Integraci%C3%B3nRepositorios) esta rama es una rama intermedia creada para corregir sobre ella los conflictos que puedan existir y para eliminar/modificar los archivos de configuración de docker o Heroku, ya que el archivo `.gitignore` no los detecta y debemos hacerlo mano.

Una vez está todo listo, se produce la integración de dicha rama anterior con la rama `develop`, ambas del repositorio general. Esta solicitud de integración necesita ser revisada por al menos cuatro miembros (comprobado de forma automática por GitHub). Los revisores deberán comprobar en local que los cambios que se desean integrar son los adecuadas y que no generan conflictos con lo ya existente en el repositorio, rechazándola en otro caso. 

Finalmente, se produce la etapa final de integración y que da lugar a que el cambio esté en producción. Se lleva a cabo la integración de la rama `develop` con la rama `master`, ambas del repositorio general. Esta solicitud de integración necesita ser revisada por al menos seis miembros (comprobado de forma automática por GitHub). Los revisores deberán comprobar en local que los cambios que se desean integrar son los adecuadas y que no generan conflictos con lo ya existente en el repositorio, rechazándola en otro caso.

**Corrección general (Opcional)**

Esta fase puede darse o no, y ocurre cuando en un cambio que se encuentra en el repositorio general y que parecía estar correcto aparecen errores no deseados. Surgen dos posibilidades:
* Quien detecta el error no es el desarrollador del cambio (lo más usual). En tal caso se crea una incidencia, comenzando de nuevo las fases de Creación, Desarrollo, Testeo e Integración y revisión grupal.
* Quien detecta el error es el propio desarrollador del cambio. En tal caso no sería necesario la creación de una incidencia y se comenzaría de nuevo las fases de Desarrollo, Testeo e Integración y revisión grupal.

### Entorno de desarrollo

Se ha usado un sistema operativo Ubuntu, Python3 y un sistema de base de datos Postgres. También se ha desplegado el sistema en contenedores usando Docker y en máquinas virtuales usando Vagrant. Por último, se ha usado Heroku para desplegarlo en remoto y GitHub Actions para realizar la integración continua.

Los pasos para configurar el sistema en local se encuentran en la [siguiente guía](https://1984.lsi.us.es/wiki-egc/images/egc/8/8d/01-Decide-Install_2021.pdf)

### Ejercicio de propuesta de cambio

Se seguirán los siguientes pasos:

1. Crear la issue en el tablero kanban y crear la rama asociada.
2. Clonar el repositorio.
3. Marcar la issue a In Progress e implementar la funcionalidad en la rama creada.
4. Subir los cambios al repositorio remoto.
5. Revisar la funcionalidad
6. Mergear la rama a develop y marcar la issue a Done.

### Conclusiones y trabajo futuro

Aunque el módulo de censo no esté concluido debido a problemas con los integrantes del grupo, el módulo de autenticación sí lo está.

El problema que tuvimos con psycopg2 es irremediable para la versión de django que traía el proyecto y por eso no funciona el despliegue en Heroku y da errores la integración continua con Github Actions. Debido a este motivo tampoco hemos podido mergear en el repositorio general.

Como trabajo futuro pretendemos buscar una solución al error provocado por psycopg2 y así acabar el trabajo no realizado antes mencionado.