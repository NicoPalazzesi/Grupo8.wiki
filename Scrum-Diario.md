_El **objetivo** de esta reunión es facilitar la transferencia de información y la colaboración entre los miembros del equipo para aumentar su productividad, al poner de manifiesto puntos en que se pueden ayudar unos a otros._
_Cada miembro del equipo inspecciona el trabajo que el resto está realizando, para al finalizar la reunión poder hacer las adaptaciones necesarias._
 
_Cada miembro del equipo debe responder las siguientes **preguntas** en un timebox de cómo máximo 15 minutos:_

   * ¿Qué he hecho desde la última reunión? ¿Pude hacer todo lo que tenía planeado? ¿Cuál fue el problema?
   *  ¿Qué voy a hacer a partir de este momento?
   *  ¿Qué impedimentos tengo o voy a tener para cumplir mis compromisos en esta iteración y en el proyecto?


## Primer Sprint -- Scrum Master: Fico Franco


**2/11/16**
Se comienzan las historias de logros y de registro e inicio de sesión.
Problemas: Falta de conocimiento del lenguaje de programación, fallas al intentar abrir el servidor local.

**4/11/16**
Se crearon las tablas de Publicaciones y Logros. Se cargaron los logros iniciales indicados en la entrevista y una publicación de prueba. Se avanzó en el aspecto de diseño principal del sitio.
Problemas:Falta de conocimiento del lenguaje de programación, problemas al mostrar ciertas páginas en el servidor local, problemas con los scopes al intentar ordenar de cierta forma.

**5/11/16**
Se terminó la presentación de las publicaciones. Se intentó agregar campos a los usuarios. Se terminó con los módulos de altas, bajas y modificación de logros. 
Problemas: Al intentar sincronizar el proyecto mediante Github, se produjeron errores. Problemas con los formularios y sus estilos. Problemas al intentar realizar migraciones en rails.

**6/11/16**
Se corrigieron errores en la vista de las publicaciones y se agregó la página para mostrar los detalles de una publicación; se agregaron formularios, campos requeridos e inicio y cierre de sesión a los usuarios. Se agregaron notificaciones de errores.
Problemas: Al intentar sincronizar el proyecto mediante Github, se produjeron errores. Problemas con las rutas. 

**7/11/16**
Se terminó de corregir el diseño de la página principal y de las publicaciones, se terminaron los módulos de usuario, se juntaron los módulos de logros, publicaciones y usuarios. 
Problemas: Fallas al intentar utilizar PostgreSQL y Heroku. Problemas al intentar sincronizar el proyecto mediante GitHub.

**8/11/16**
Se solucionaron los problemas con PostgreSQL. Se resolvieron algunos inconvenientes ocasionados al intentar utilizar datos de usuario en publicaciones. 
Problemas: Inconvenientes al intentar subir la aplicación a Heroku, no fue posible actualizar el sitio a la ultima versión. 

## Segundo Sprint -- Scrum Master: Lanciotti Julieta
                     
**14/11/16** 
Se actualizó el formulario de editar perfil. Problemas: ninguno

**15/11/16**
Se comenzó la implementación del modelo para simular la compra de puntos. Problemas: validar los campos y actualizar los puntos del usuario. Problemas del lenguaje

**16/11/16** 
Se actualizó el formulario de registrarse para impedir el ingreso a personas menores de 18 años. Se finalizó la simulación de compra de puntos. Se realizó la barra de busqueda. Se comenzó a implementar el modelo de bajas y altas de publicaciones. Se generó el modelo de comentarios. Por otra parte se agregó la relación entre publicaciones, comentarios y usuarios. Se realizaron cambios en la vista de las publicaciones y por último se visualizó la sección de comentarios en las publicaciones. Problemas: el lenguaje. Errores a la hora de utilizar bootstrap.

**17/11/16**
Se realizó el modelo de calificación. Problemas: inconvenientes con el lenguaje. 

**18/11/16**
Se solucionaron algunos problemas con Postgre. Se agregó una migración para eliminar la tabla ofrecimientos existente ya que se había generado un conflicto en la base de datos local. Se realizaron cambios en el seed para agregar un user_id a una publicación y así evitar errores a la hora de subir la aplicación al servidor. Se realizaron cambios en la vista show de las publicaciones para agregar la sección de ofrecimientos (asi como el botón para ofrecerse, un campo para la correspondiente descripción y la fecha de realización). Se realizaron también todas las validaciones correspondientes sobre el tema. Además se realizaron cambios en las vistas de nuevo ofrecimiento. Se continuó con el modelo de calificar.
Problemas: Falta de conocimiento sobre como realizar la realacion entr los ofrecimientos y los usuarios. Problemas con el lenguaje.

**19/11/16**
Se finalizó la alta de los ofrecimientos. Se realizaron cambios en las vistas de las publicaciones para que el usuario pueda aceptar a otro. Se tuvieron en cuenta todas las validaciones correspondientes. Se continuó con el modelo de calificar.
Problemas: Inconvenientes al realizar relación entre el usuario y los logros. Problemas con el lenguaje.

**21/11/16**
Se realizaron las modificaciones correspondientes referidas a las validaciones de los formularios. Se implementó el ver perfil de los usuarios. Problemas: inconvenientes con el lenguaje.

**22/11/16**
Se agregó un acceso para ver el perfil de uno mismo. Se corrigieron validaciones de formularios. Se subió la aplicación a Heroku. Problemas con el lenguaje y Heroku.


## Tercer Sprint -- Scrum Master: Palazzesi Nicolás

**24/11/16**
Se soluciono un inconveniente que no restaba un punto al momento de crear una publicación. Se realizo una investigación sobre el comandos del lenguaje.
Problemas: sintaxis de algunos comandos del lenguaje.

**26/11/16**
Se agrego las funciones de reportes al sistema quedando pendiente una cuestión de diseño que será tratada junto al cliente. También se agregaron listados en el perfil de los usuarios para que estos puedan ver un listado con las publicaciones que realizaron así como las publicaciones a las que se han ofrecido. Se avanzo en la sección de comentarios de las publicaciones. Por ultimo se debatieron diferentes posibles soluciones a un problema con los logros. Problemas: El lenguaje de programación.

**27/11/16**
Se agregaron carteles de confirmación a la hora de eliminar un logro o una publicación. Se intento avanzar con el problema relacionado a los logros. Problemas: el lenguaje de programación.

**28/11/16**
Se intento avanzar con el problema relacionado a los logros. Se corrigió un problema en el perfil de los usuarios. Problemas: el lenguaje de programación.

**30/11/16**
Se finalizaron los cambios pedidos por el cliente en el segundo sprint para la compra de puntos. Se arreglaron inconvenientes relacionados a dejar un comentario. Se realizaron cambios a los detalles de las publicaciones. Se realizaron algunas relaciones entre modelos. Se avanzo con el borrado de los logros.
Problemas: el lenguaje de programación.

**01/12/16**
Se agrego la posibilidad de responder a un comentario.

**02/12/16**
Se agrego una funcionalidad que permite a cada usuario visualizar sus gauchadas. Se avanzo en el borrado de los logros.
Problemas: el lenguaje de programación, postgre y git.

**03/12/16**
Se agregaron carteles en la sección de logros con el fin de facilitar su uso por parte del cliente y se realizaron algunos cambios visuales en la misma sección.

**04/12/16**
Se realizaron pruebas a los logros en busqueda de errores. Se analizaron distintos casos y se fueron corrigiendo errores al respecto. Se soluciono un problema relacionados a las compra que impedia que los reportes de las ganancias se realizara correctamente. Se agregaron mensajes informativos y un boton para volver a la pagina principal luego de realizar una busqueda. Se modifico la vista de las publicaciones para que cuando el usuario que realizo la publicacion acepte un ofrecimiento solo se vea el ofrecimiento aceptado. Se soluciono un problema que no dejaba visualizar algunas publicaciones. Se agrego una validación extra al codigo de seguridad en la sección de compras.

**06/12/16**