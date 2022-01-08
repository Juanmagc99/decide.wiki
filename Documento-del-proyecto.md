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
* [egc-veleta-g1](https://github.com/egc-veleta-g1/decide): elección del tipo de recuento a la hora de realizar el tally. El grupo 1 implementó varios tipos de recuento (por paridad, por rango de edad...), y para que pudieran utilizarse, se necesitaba que nuestro equipo implementará un formulario intermedio para que el usuario pudiera elegir el que deseaba.
* [egc-veleta-g1](https://github.com/egc-veleta-g1/decide): se ha solicitado al grupo 1 que incluya en la página de inicio personalizada, un enlace al inicio de cabina creada por un miembro de nuestro equipo. De esta forma ya no solo es accesible por URL, por lo que se mejora la navegabilidad de la página.
* [egc-veleta-g4](https://github.com/Juanmagc99/decide) (cancelada): se necesitaba un login personalizado para que un usuario (independientemente del login del administrador) pueda iniciar sesión y ver las votaciones que ya ha realizado y las que tiene sin realizar, mejorando la funcionalidad de interfaz de inicio de cabina. Sin embargo, el grupo 4 (encargado de la autenticación) ha decidido no realizar la integración, por lo que nos hemos visto obligados a usar el login de administrador, limitando la funcionalidad a superusuarios.
* [egc-veleta-g1](https://github.com/egc-veleta-g1/decide): para realizar el recuento de las votaciones por orden de preferencia, es necesario implementar un algoritmo diferente al que ya existe. Esto se ha solicitado al grupo 1, que es el encargado del módulo de postprocesado, de forma que el proceso completo de esta funcionalidad pueda realizarse sin problema.

## Resumen ejecutivo
El grupo egc-veleta-g2 se encarga de los subsistemas de votaciones y cabina que a su vez está relacionado directamente con el subsistema de postprocesado, implementado por el grupo 1 ([egc-veleta-g1](https://github.com/egc-veleta-g1/decide))

En el repositorio de este equipo se ha subido nuestro proyecto el cual pretende dar solución o añadir funcionalidad a:
* 	Implementar votaciones dicotómicas con opción de elegir el tipo de respuesta junto a su interfaz.
* 	Implementar votación por orden de preferencia.
* 	Página que permita al usuario elegir entre los diferentes tipos de preguntas que se pueden crear.
* 	Url configurable para las diferentes votaciones.
* 	Interfaz de inicio de cabina.
* 	Implementar encuestas rápidas.
* 	Resetear votación.

Para llevar a cabo cada implementación hemos usado sistema operativo de Ubuntu, entorno de desarrollo Visual Studio Code, para el despliegue Docker entre otros (Phython, Postgres,etc).Cada funcionalidad se ha testeado con pruebas unitarias y de vista (selenium).
 
Cada issue descrita anteriormente ha sido creada dentro del proyecto con cuatro estados (To do, In progress, In review y Done)
Para la gestión de las ramas y commits se han hecho usando unas plantillas en común, así como la elaboración de incidencias. 
Las tareas o issues se han asignado individualmente, a excepción de la votación dicotómica que se asignó a una pareja.

Por problemas con el equipo egc-veleta-g3 y egc-veleta-g4 no hemos podido realizar la integración dada la falta de comunicación y el impedimento de la no realización de su trabajo a tiempo.
Dados los diversos problemas que hemos tenido, hemos decidido presentarnos como un equipo part con el grupo egc-veleta-g1, y no full como lo teníamos previsto al principio de la asignatura.



### Descripción del sistema

**Introducción**

Se realizará una explicación acerca del módulo de votaciones y el desarrollo requerido para cada implementación propuesta junto a las pruebas requeridas para ellas.

El subsistema de votación podemos decir que es una parte esencial del sistema, ya que gran parte de los módulo de la aplicación depende de éste. Este módulo tiene el objetivo de crear una votación,  donde aquellos usuarios que estén en el censo y tengan asociada dicha votación, puedan votar libremente y de forma totalmente anónima, permitiéndole modificar su votación si ésta aún no ha finalizado. Además, hay diferentes tipo de votaciones, dicotómicas (elección de SI/NO, Verdadero/Falso, Da acuerdo/En contra…), votaciones por defecto, donde a partir de una pregunta se permite añadir todas las posibles respuestas que desee, donde el usuario deberá de elegir una única respuesta,…

**Punto de vista arquitectónico**

Los procesos por los que pasa una votación es el siguiente: en un primer momento el usuario deberá de crear una pregunta, donde debe de elegir el tipo de pregunta que desea realizar, para luego rellenar el campo descripción y añadir las distintas respuestas si así lo permite el tipo de pregunta que ha elegido con anterioridad. Luego, se procede a la creación de la votación, donde se rellenará los campos de nombre y descripción, luego se añade la pregunta que se ha creado anteriormente, aunque se puede realizar el proceso de crear pregunta también desde esta página, además de introducir el auth, seleccionar poll si se quiere una encuesta rápida y url (este último es opcional y servirá por si queremos la url personalizada). Una vez realizada la votación, pasa por Cabina, donde los usuario podrán proceder a votar, después se dirige a la Mixnet, donde se realiza el encriptado del voto y se devuelve a Cabina, así finaliza el proceso de votación. Una vez finalizada esta parte, a través del módulo Store se guardan los votos, y con ayuda de la Mixnet, que desencripta los votos, se realiza el recuento de los votos. Finalmente, el módulo de Postprocesado, con los datos recibido anteriormente ya puede realizar las distintas operaciones para obtener estadísticas, diferentes tipos de recuentos …

**Punto de vista funcional**

Cambios realizados:
* Implementar votación dicotómicas con opción de elegir el tipo de respuesta junto a su interfaz
* Página que permita al usuario elegir entre los diferentes tipos de preguntas que se pueden crear
* Url configurable para las diferentes votaciones
* Interfaz de inicio de cabina
* Implementar encuestas rápidas
* Resetear votación
* Implementar votación por preferencia

La votación está formada por los siguientes atributos:
```python
class Voting(models.Model):
    name = models.CharField(max_length=200)
    desc = models.TextField(blank=True, null=True)
    question = models.ForeignKey(Question, related_name='voting', on_delete=models.CASCADE)

    start_date = models.DateTimeField(blank=True, null=True)
    end_date = models.DateTimeField(blank=True, null=True)
    url = models.CharField(max_length=100, unique=True, blank=True, null=True)
    poll = models.BooleanField(default=False, verbose_name="Quick poll")

    pub_key = models.OneToOneField(Key, related_name='voting', blank=True, null=True, on_delete=models.SET_NULL)
    auths = models.ManyToManyField(Auth, related_name='votings')

    tally = JSONField(blank=True, null=True)
    postproc = JSONField(blank=True, null=True)`
```
Se han añadido los atributos 'url', que serviría para la funcionalidad de url configurable, y 'poll', que serviría para la funcionalidad de encuesta rápida, los demás atributos han permanecidos tal y como estaban, debido a que ninguna de las funcionalidades que hemos implementado ha requerido ningún cambio más en esta clase y por tanto, la relación con ‘Question’ tampoco se ha visto modificada.

Para llevar a cabo la funcionalidad de votación dicotómica, se ha creado una clase llamada ‘forms.py’ donde se han creado los siguientes formularios:

```python
class dichotomyForm(forms.Form):

    choices = [('SI/NO','SI/NO'),('A favor/En contra','A favor/En contra'), ('Verdadero/Falso','Verdadero/Falso'), ('Bien/Mal','Bien/Mal')]
    question_desc = forms.CharField(label="Escriba una pregunta", widget=forms.Textarea, required=True)
    question_ratio = forms.ChoiceField(label=format_html("<br><br>{} ","Seleccione el tipo respuesta  "), widget=forms.RadioSelect, required=True,choices=choices)

class chooseTypeForm(forms.Form):
    choices = [('m','Pregunta multielección'),('d','Pregunta dicotómica')]
    type_ratio = forms.ChoiceField(label="Tipo:", widget=forms.RadioSelect, required=True,choices=choices)
```
La segunda se utiliza para elegir el tipo de ‘Question’ que se quiere realizar, ya sea Pregunta multielección o Pregunta dicotómica.
El primero se usaría para elegir el tipo de respuesta para una votación, ha este formulario llegaremos si elegimos anteriormente la opción de Pregunta dicotómicas en la vista de elegir el tipo de ‘Question’.
También se han añadido las siguientes url para que las funcionalidades sean accesible:
```python
urlpatterns = [
    path('', views.VotingView.as_view(), name='voting'),
    path('<int:voting_id>/', views.VotingUpdate.as_view(), name='voting'),
    path('type/', views.chooseTypeQuestion, name='voting'),
    path('dichotomy/', views.dichotomyQuestion, name='voting'),
]
```
Las dos primera url serían las que venían por defecto, para acceder a la vista de votación y para acceder a una votación en concreto. La tercera url se correspondería a la vista intermedia donde se elige el tipo de pregunta que se quiere realizar. La cuarta url sería para acceder al formulario de preguntas dicotómicas.

En en el ‘view.py’ por tanto, se han añadido dos funciones, una correspondiente a la página intermedia  de elección de tipo de pregunta, descrita anteriormente, y la de votación dicotómica:
```python
def chooseTypeQuestion(request):
    form = chooseTypeForm()
    type_ratio = None
    if request.method == 'POST':
        form = chooseTypeForm(request.POST)
        if form.is_valid():
            type_ratio = form.cleaned_data['type_ratio']
            if type_ratio == "m":
                return HttpResponseRedirect('/admin/voting/question/add/')
            elif type_ratio == "d":
                return HttpResponseRedirect('/voting/dichotomy')

    return render(request, 'typeform.html', {'form': form})

def dichotomyQuestion(request):
    form = dichotomyForm()
    question_desc = None
    question_ratio = None
    if request.method == 'POST':
        form = dichotomyForm(request.POST)
        if form.is_valid():
            question_ratio = form.cleaned_data['question_ratio']
            question_desc = form.cleaned_data['question_desc']
            question = Question(desc=question_desc)
            question.save()
            questions = question_ratio.split("/")
            yesanswer = QuestionOption(question=question, number=1, option=questions[0])
            yesanswer.save()
            notanswer = QuestionOption(question=question, number=2, option=questions[1])
            notanswer.save()

            return HttpResponseRedirect('/admin/voting/question')

    return render(request, 'dichotomyform.html', {'form': form})
```

Estas funciones serán las encargadas de realizar el proceso referente la creación de una votación.

Todos estos cambios serían los cambios necesarios en el módulo de ‘Voting’, ahora veremos los cambios referente al módulo de ‘Booth’.

Las funcionalidades por la que se ha requerido cambios en ese módulo son los de url configurable y la página de inicio de cabina.

Se ha añadido la segunda url, que haría referencia a acceder a una votación con la url personalizada y con la segunda url se accedería a la página de inicio de cabina.
```python
urlpatterns = [
    path('<int:voting_id>/', BoothView.as_view()),
    path('<voting_url>/', BoothUrlView.as_view()),
    path('', InicioView.as_view(), name="boothInicio")
]
```
En el ‘view.py’ de Booth se ha añadido diferentes funciones:
* La primera sería referente a la creación de una votación con una url personalizada, sería similar a la función de crear votación sin url, pero en este caso, se añadiría en la votación el atributo url  con el valor recogido en la vista:
```python
      class BoothUrlView(TemplateView):
          template_name = 'booth/booth.html'
      
          def get_context_data(self, **kwargs):
              context = super().get_context_data(**kwargs)
              vurl = kwargs.get('voting_url')
      
              v = get_object_or_404(Voting, url=vurl)
      
              context = obtener_votacion(self, context, v.id)
      
              return context
```
* Luego para el inicio de cabina se hace uno de dos funciones, debido que en esta vista se recogen las votaciones que un usuario ha realizado y aquellas votaciones o encuestas que no ha realizado todavía, siempre y cuando esté en el censo (en el caso de las encuesta no sería necesario estar en el censo)
Luego para el inicio de cabina se hace uno de dos funciones, debido que en esta vista se recogen las votaciones que un usuario ha realizado y aquellas votaciones o encuestas que no ha realizado todavía, siempre y cuando esté en el censo (en el caso de las encuesta no sería necesario estar en el censo)
```python
class InicioView(TemplateView):
    template_name = 'booth/inicio.html'


    def get_context_data(self,**kwargs):
        context = super().get_context_data(**kwargs)
        context['listVotados']= self.get_queryset()[0]
        context['listNoVotados']= self.get_queryset()[1]
        context['usuario'] = self.request.user

        return context


    def get_queryset(self):
        votaciones = Voting.objects.all()
        mis_votos = Vote.objects.filter(voter_id= self.request.user.id)
        mis_censos = Census.objects.filter(voter_id= self.request.user.id)

        list_votados = set()
        for v in votaciones:
            for voto in mis_votos:
                if voto.voting_id == v.id:
                    list_votados.add(v)

        list_noVotados = []
        for v in votaciones:
            for c in mis_censos:
                if v.id == c.voting_id and v not in list_votados:
                    list_noVotados.append(v)

        return list_votados, list_noVotados
```
Para la funcionalidad de resetear votación se ha visto modificada la vista de ‘admin.py’ de Voting, ya que además de añadir múltiples restricciones a la hora de comenzar,terminar o eliminar una votación, se ha añadido una nueva función, donde se recorre aquellas votaciones que han sido seleccionadas y se les “vacía” los campos de inicio y fin, para así dejarla reseteada.
```python
def reset(ModelAdmin, request, queryset):
    votaciones_reseteadas = ""
    for v in queryset.all():
        votaciones_reseteadas = votaciones_reseteadas + ", " + v.name
        v.start_date = None
        v.end_date = None
        Vote.objects.filter(voting_id=v.id).delete()
        v.save()
    messages.add_message(request, messages.INFO, 'Las votaciones [' + votaciones_reseteadas[2:] + "] han sido reseteadas correctamente")
```
Otro módulo que ha sido modificado ha sido el módulo de Store, que sería necesario para la funcionalidad de encuesta rápida. Para esta funcionalidad no sería necesaria la creación de nuevas clases o funciones, lo que se ha realizado es una modificación en la función post del ‘view.py’:
```python
if votacion.poll != True:
            if perms.status_code == 401:
                return Response({}, status=status.HTTP_401_UNAUTHORIZED)
 else:
            c, _ = Census.objects.get_or_create(voting_id=vid, voter_id=uid)
            c.save()
```
Esta trozo de código se encarga de hacer lo siguiente, comprueba si la votación que se ha enviado tiene seleccionado el campo poll, en caso de que no esté seleccionado, se procederá de forma habitual, no permitiéndole el acceso a votar, sin embargo, si el campo poll está seleccionado, significará que es una encuesta rápida y no necesita que el administrador lo añada manualmente, entonces, se añade de forma automática y se le permite votar al usuario.

### Visión global del proceso de desarrollo
El proceso desde que se desea implementar un cambio hasta que dicho cambio es integrado en producción se divide en varias fases claramente diferenciadas: `Creación, Desarrollo, Testeo, Integración y revisión grupal o general y Corrección grupal o general (Opcional)`, estas fases dependen del repositorio en el que se encuentre en cada momento dicho cambio.

Las fases `Creación, Desarrollo, Testeo, Integración y revisión grupal y Corrección grupal (Opcional)` se realizan estando el cambio en el repositorio del subgrupo encargado de su desarrollo, mientras que las fases `Integración y revisión general y Corrección general (Opcional)` se llevan a cabo estando el cambio en el [repositorio general](https://github.com/egc-veleta/decide). Cabe destacar que la fase de Creación difiere un poco dependiendo de si lo que se desea es una solicitud de cambio de alguna funcionalidad, documentación o configuración hacia algún subgrupo o subgrupos (incidencia) o si por el contrario lo que se desea es realizar un cambio para añadir alguna nueva funcionalidad, documentación o configuración (incremento).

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

**Testeo**

En esta fase ya se ha realizado el cambio correspondiente. Sin embargo, no hemos mencionado nada de las pruebas asociadas ha dichos cambios en caso de que fueran necesarios. Estas pruebas pueden ser unitarias o de interfaz gracias a la herramienta Selenium y se realizan en la misma rama en la que se ha realizado el cambio en la fase anterior, de hecho, puede que esta fase y la anterior se realicen en el mismo commit. 

Una vez se ha realizado el proceso de implementación de pruebas y está listo para subirse al repositorio remoto se realiza un commit. Dicho commit deberá contener un título y una descripción tal y como se indica en la plantilla que también se puede encontrar en la sección de la wiki [plantilla de commits](https://github.com/egc-veleta/decide/wiki/Plantilla-de-commits).

Finalmente, se mueve la issue a la columna “In review” del tablero Kanban.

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

**Ejemplo**
1. Creación de una issue en el tablero Kanban con:
* Título: Ampliación de las opciones de respuesta en votación dicotómica
* Labels: feature, low priority
* Asignada a: miembro que desarrollará el cambio 
2. Creación de la rama feature/23- NuevasOpcionesDicotomicas, suponemos que la ID de la issue es la 23.
3. Mover la issue a la columna “In progress” del tablero Kanban.
4. Se actualiza el repositorio en local y se cambia la rama. Se realiza todo el desarrollo del cambio y se sube un commit con:
* Título: feat : Añadir opciones dicotómicas #23
* Descripción: Añadida la opción 'De acuerdo/En desacuerdo' a las ya existentes en la creación de una pregunta dicotómica.\n\nCloses #23
5. Se realizan las pruebas unitarias o de interfaz correspondientes si las hay. En este caso no las hay por lo que se cierra la issue en el commit anterior.
6. Mover la issue a la columna “In review” del tablero Kanban.
7. Se realiza una solicitud de integración de la rama feature/23- NuevasOpcionesDicotomicas a la rama `develop` del mismo repositorio. Necesita 2 revisores para su aprobación.
8. Se realiza una solicitud de integración de la rama `develop` a la rama `master` del mismo repositorio. Necesita 4 revisores para su aprobación.
9. Se realiza una solicitud de integración de la rama `master` del repositorio del subgrupo a la rama [feature/11-IntegracionRepositorios](https://github.com/egc-veleta/decide/tree/feature/11-Integraci%C3%B3nRepositorios) del repositorio general. No necesita revisores para su aprobación.
10. Se realiza una solicitud de integración de la rama [feature/11-IntegracionRepositorios](https://github.com/egc-veleta/decide/tree/feature/11-Integraci%C3%B3nRepositorios) a la rama `develop`, ambas del repositorio general. Necesita 4 revisores para su aprobación.
11. Se realiza una solicitud de la rama `develop` a la rama `master`, ambas del repositorio general. Necesita 6 revisores para su aprobación.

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
Con esto, ya pudimos proceder al despliegue: git push heroku master


### Ejercicio de propuesta de cambio

Se propone como cambio, realizar una pequeña modificación en las votaciones SI/NO (dicotómicas) implementadas por el grupo, de forma que se añada como nueva opción a elegir en la respuesta de la votación las palabras "De acuerdo" y "En desacuerdo", las cuales son muy comunes en muchas votaciones.
Para ello se realizará un procedimiento especifico, siguiendo las pautas y las reglas preestablecidas para todos los equipos de egc-veleta:

**1. Creación de la tarea en el tablero Kanban.**

En primer lugar hay que crear la tarea para gestionar su estado y tener un identificador para el seguimiento. Para ello nos iremos al [repositorio de nuestro grupo](https://github.com/egc-veleta-g2/decide) y dentro del apartado "Projects" seleccionaremos el único proyecto existente. Tras ello, haremos click en el icono "+" dentro de la columna "To Do". Escribiremos el nombre de la tarea, que en este caso podría ser "Ampliación de las opciones de respuesta en votación dicotómica". La convertiremos en issue (click en los tres puntos y "convert to issue") para poder asignarle atributos. En primer lugar nos la asignaremos a nosotros mismos, luego le añadiremos la etiqueta de "feature" y la de "low priority", al tratarse de una funcionalidad de baja importancia en la aplicación. Por último debemos recordar el número de issue, ya que nos hará falta para crear la rama y mencionarlo en el mensaje de commit. En este ejemplo supondremos que es #23.

**2. Clonación de repositorio y creación de rama.**

Tras crear la issue, debemos clonar el repositorio en local. Para ello simplemente usaremos el comando de git siguiente:
```
git clone https://github.com/egc-veleta-g2/decide.git decide
```
De esta forma tendremos el repositorio en una carpeta llamada "decide". Luego entramos en esta carpeta por consola, y ejecutamos el siguiente comando para cambiarnos a la rama develop, desde la que crearemos nuestra rama de funcionalidad:
```
git switch develop
```
Tras esto ejecutamos el comando de git para la creación de rama:
```
git branch feature/23-NuevasOpcionesDicotomicas
```
Observamos que el nombre que asignamos a la rama es "feature/23-NuevasOpcionesDicotomicas", siguiendo el estilo definido por todos los grupos de egc-veleta. Con esto ya tendremos nuestra rama creada, nos aseguramos mediante el siguiente comando que nos encontramos en la rama recién creada:
```
git status
```
En caso de no encontrarnos en la nueva rama, simplemente ejecutamos el comando de cambio de rama:
```
git switch feature/23-NuevasOpcionesDicotomicas
```
Con esto ya podremos comenzar a realizar cambios en el código. Para ello se recomienda el uso de [Visual Studio Code](https://code.visualstudio.com/), en el que se puede abrir la carpeta "decide" y ya tendremos acceso al código y a los comandos de git por interfaz.

**3. Implementación del cambio.**

Para este cambio en concreto debemos cambiar el formulario que se encuentra dentro del módulo "voting". Por ello, entraremos en la carpeta "voting" y en el fichero "forms.py". Una vez nos encontremos en la clase "dichotomyForm", veremos que hay una lista de tuplas llamada "choices", con las distintas opciones que actualmente hay disponibles para las respuestas de la votación dicotómica. Añadiremos una nueva tupla, en la que tanto el nombre como el valor será "De acuerdo/En desacuerdo". El método por tanto quedará de la siguiente forma:
```python
class dichotomyForm(forms.Form):
    choices = [('De acuerdo/En desacuerdo','De acuerdo/En desacuerdo'),('SI/NO','SI/NO'),('A favor/En contra','A favor/En contra'),('Verdadero/Falso','Verdadero/Falso'),('Bien/Mal','Bien/Mal')]
    question_desc = forms.CharField(label="Escriba una pregunta", widget=forms.Textarea, required=True)
    question_ratio = forms.ChoiceField(label=format_html("<br><br>{} ","Seleccione el tipo respuesta  "), widget=forms.RadioSelect, required=True,choices=choices)
```
**4. Despliegue en local usando un entorno virtual de Python.**

Para comprobar que los cambios que se han implementado son correctos, normalmente se realizan pruebas unitarias. No obstante, debido a que esta nueva funcionalidad es simple, podemos comprobar por nosotros mismos que el cambio funciona correctamente mediante un despliegue en local. Para ello vamos a seguir los siguientes pasos:
1. Tras seguir la guía de la práctica 1 de la asignatura, se debería tener un entorno virtual correctamente creado, con los requisitos previos. En caso de no tenerlo, se debe revisar esta práctica.
2. Entraremos en la carpeta decide, y ejecutaremos el comando para crear un superusuario (si no se tiene aún):
```
python manage.py createsuperuser
```
3. Rellenamos los campos que se solicitan y luego desplegamos la aplicación con el comando siguiente:
```
python manage.py runserver
```
4. Tras ello, la página será accesible mediante la URL [localhost](http://localhost:8000), y podremos entrar a crear una pregunta dicotómica mediante su formulario. 
5. Finalmente, validamos que la nueva opción está disponible.

**5. Commit y push de la implementación.**

Antes que nada, tendremos que añadir el archivo modificado a la zona de preparación, ejecutando el siguiente comando:
```
git add .
```
Luego, para subir la implementación tenemos varias alternativas:
* Hacerlo todo por consola, de una forma rápida y sencilla. Para ello ejecutaremos el siguiente comando de git:
```
git commit -m "feat : Añadir opciones dicotómicas #23" -m "Añadida la opción 'De acuerdo/En desacuerdo' a las ya existentes en la creación de una pregunta dicotómica.\n\nCloses #23"
```
Con ello ya tendremos el mensaje de commit siguiendo la plantilla establecida por los grupos de egc-veleta, y tras esto haremos simplemente un push:
```
git push
```
* Hacerlo por consola, pero escribir el mensaje de commit en el editor de texto por defecto de nuestro sistema. Para ello, en lugar del comando de commit anterior, simplemente escribiremos:
```
git commit
```
Y con esto se nos abrirá una pestaña en el editor de texto, para escribir nuestro mensaje de commit de una forma más cómoda y visual (siempre siguiendo la plantilla establecida).
* Hacerlo mediante la interfaz que nos ofrece Visual Studio Code (o cualquier otro IDE o editor de código que tengamos). 

Buscaremos las opciones de git en la interfaz del entorno, y haremos los mismos pasos que se han mencionado anteriormente (añadir los cambios al stage, hacer commit de los cambios con el mensaje bien escrito y finalmente hacer push).

**6. Pull request a la rama develop.**

Para la integración del cambio con el resto de los miembros del grupo, se deberán subir los cambios a la rama develop, creando previamente un pull request. Para ello, nos iremos a la página del repositorio en github y solicitaremos pull request de forma que quede como rama de origen la nuestra (feature/23-NuevasOpcionesDicotomicas) y como destino la rama develop.

Una vez creado el pull request, comenzarán las tareas de integración continua, que comprobarán los tests de toda la aplicación y la calidad del código mediante Codacy. Si alguno de los dos procesos falla, debemos volver a atrás, volver a empezar con el paso 3 y corregir ese error.
Si todo va bien, deben aceptar estos cambios al menos 2 miembros del grupo tras una revisión de lo que se ha implementado.
Una vez realizado esto, se hará el merge de nuestra rama con develop.

**7. Pull request a master y despliegue en Heroku.**

De la misma forma que antes, se hará un pull request desde develop a master. La única diferencia es que ahora se necesitarán 4 miembros del grupo para aceptar dicho pull request. Tras el merge, se iniciará un proceso de integración continua adicional, que corresponde al despliegue automático en Heroku. Tras unos minutos, la aplicación actualizada estará corriendo en https://egc-veleta-g2.herokuapp.com/.


### Conclusiones y trabajo futuro

Nuestro grupo se ha centrado en los módulos de votación y cabina, de forma que hemos logrado implementaciones interesantes. Todo ello se ha conseguido siguiendo los conceptos de evolución y gestión del software vistos en la asignatura, con las técnicas, procesos y herramientas para un control eficiente del código. Mediante la integración con otros equipos se ha logrado un ambiente cercano al profesional, lo que nos ha ayudado a entender como podría ser un proyecto software real y los problemas y conflictos que suelen surgir debido a la dificultad de la integración colectiva.

Destacamos la capacidad de colaboración de nuestro equipo, en el que siempre que ha surgido alguna duda o algo no quedaba del todo claro, se ha recurrido a la comunicación para su resolución, haciéndolo todo mucho más fácil. Por ello, pensamos que se ha realizado una buena labor en general durante el tiempo de trabajo del grupo y que se han adquirido una serie de conocimientos muy valiosos para el mundo laboral.

Mejoras propuestas para el futuro:

* Implementar una interfaz general homogénea, que contemple todos las implementaciones realizadas y las funcionalidades ya existentes en decide, de forma que no se tenga que recurrir a la interfaz por defecto que tiene el administrador de django, ni se tengan páginas con diferente apariencia.

* Implementar votaciones con varias preguntas, de forma que se completen todos los tipos de votación planteados para añadir en el sistema de decide. Con ello se conseguiría una gran diversidad de votaciones en el sistema de forma que contemplen diferentes casos de uso.

* Añadir un login personalizado a decide, de forma que se pueda utilizar en el módulo de cabina para llevar un control de las votaciones de cada usuario, tal y como se pretendía integrar con el grupo 4. Sería muy interesante esta funcionalidad que actualmente está limitada únicamente a administradores de la página.

* Añadir cierta información a tiempo real en las votaciones, como el número de votantes o el resultado hasta el momento, si el que crea la votación desea  que sean datos públicos. Además, se podrían añadir nuevos atributos a una votación que puedan resultar relevantes, como una fecha de cierre predefinida, en la que una vez se llegue, se cierre y se haga el recuento de forma automática.