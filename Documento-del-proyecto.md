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
Desde que se desea implementar un cambio hasta que dicho cambio es integrado en producción se producen varias fases: Creación, Desarrollo, Integración y revisión grupal o general, estas fases dependen del repositorio en el que se encuentre en cada momento dicho cambio.

**Creación de solicitud de cambio**

Tanto para incidencias como para incrementos se usará como plantilla el tablero Kanban de Github y se seguirán las indicaciones que se encuentran en el apartado “Haciendo uso de plantilla” que se puede encontrar en la sección de la wiki [creación de issues](https://github.com/egc-veleta/decide/wiki/Creaci%C3%B3n-de-issues).

**Desarrollo del cambio**

Tanto si es para un cambio de código como si es para la documentación, se empezará moviendo la solicitud de cambio de la columna “To do” a la columna “In progress” del tablero Kanban. Tras esto, se creará una rama a partir de la rama develop. Dicha rama deberá respetar la política de nombres que se indica en la sección de la wiki [política de ramas](https://github.com/egc-veleta/decide/wiki/Pol%C3%ADtica-de-ramas).

Tras realizar el cambio y subirlo, se pondrá la issue en “Done” y comenzará su revisión.

**Integración y revisión grupal**

En esta fase se integra la rama creada para el cambio con la rama develop, ambas ramas pertenecientes al mismo repositorio. Antes los miembros de equipo se pondrán de acuerdo para que alguien la revise. Los revisores deberán comprobar en local que los cambios que se desean integrar son los adecuadas y que no generan conflictos con lo ya existente en el repositorio. Una vez realizada la revisión y aprobada dicha solicitud se unen las ramas a través de la opción de “merge”.

Para mergear develop en master antes tendrá que darse por finalizado el proyecto al completo.

**Integración y revisión general**

Para realizar la integración del repositorio con el repositorio general, se seguirán las indicaciones que aparecen en la sección de la wiki [proceso de integración de los repositorios](https://github.com/egc-veleta/decide/wiki/integraci%C3%B3n-entre-repositorios).

### Entorno de desarrollo

Se ha usado un sistema operativo Ubuntu, Python3 y un sistema de base de datos Postgres. También se ha desplegado el sistema en contenedores usando Docker y en máquinas virtuales usando Vagrant. Por último, se ha usado Heroku para desplegarlo en remoto y GitHub Actions para realizar la integración continua.

Los pasos para configurar el sistema en local se encuentran en la [siguiente guía](https://1984.lsi.us.es/wiki-egc/images/egc/8/8d/01-Decide-Install_2021.pdf), no obstante, a continuación mostraremos un resumen de estos pasos.

Se seguirán los siguientes pasos configurar el entorno de desarrollo:
1. Clonar el repositorio.
2. Crear un entorno virtual en python.
3. Instalar los requisitos del documento requirements.txt del repositorio clonado, de manera que se actualice el entorno virtual.
4. Entrar en el usuario de Postgres y crear tanto una base de datos como un owner para esta.
5. Configurar el documento local_settings.py para el despliegue en local con la base de datos creada anteriormente.
6. Migrar y arrancar el proyecto.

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