## Inspiración.
Llevo varios años trabajando como tutor en la UOC, específicamente, como tutor del máster de Inteligencia de Negocio y Big Data, y unos de las cosas que más me llamó la atención fué que no existiese un sistema BI, que facilitase el análisis de la actividad de los alumnos. Dentro de este análisis, uno de los temas más preocupantes es el **abandono**, teniendo en cuenta que existen indicadores, muy conocidos, para detectar el abandono, como son:
* Largos periodos sin conectarse al campus.
* Retrasos en las PECs.
* Suspensos en las PECs.

Sin embargo, detectar alumnos con estas características, es muy complicado. Por ejemplo, personalmente, cada semestre, suelo tener más de 100 alumnos, y estos suelen cursar 4 asignaturas, Por lo que para recabar esta información es necesario realizar más de 500 consultas en la web de la UOC. Y este es un seguimiento que para realizarse correctamente, debería ser semanal.
Por otro lado, este tipo de alumnos, no suelen revisan el correo electrónico de la UOC, por lo que utilizar el correo alternativo del alumno, puede marcar la diferencia a la hora de ayudar a un alumno. Pero este dato, no es fácil de gestionar con las herramientas facilitadas por la UOC.

Por tanto son básicos los siguientes datos:
* Email externo
* Última conexión al Campus.
* PECs

### Cuestiones:
* **¿Por qué es interesante este conjunto de datos?:** 

  Es interesante porque unifica en un único lugar, toda la información necesaria para la monitorización de los estudiantes.
* **¿Qué preguntas le gustaría responder la comunidad?:** 
1. La principal pregunta con la que responder con estos datos es _"qué alumnos están en peligro de abandono"_, además permite el contacto con estos usuarios al facilitar el correo electrónico personal de estudiante.
2. Otra interesante cuestión, es cómo poder enviar mensajes personalizados a los estudiantes según sus patrones de comportamiento y otros datos de su perfil. Teniendo esta información es posible realizar segmentaciones, por notas, por retrasos, por frecuencia de conexión, por asignaturas, por país,.... Una vez segmentados, es fácil enviar un mensaje personalizado a cada grupo: Felicitando por notas, preocupándose por retrasos, ....

## Agradecimientos.
Todos estos datos son propiedad de la UOC. Están organizados por medio de las herramientas facilitadas al tutor, una serie de webs, que concentran listados de alumnos con enlaces a:
* Ficha del estudiante.
* Seguimiento académico del estudiante.
* Seguimiento de la actividad del estudiante.

Sin estas herramientas sería imposible el correcto seguimiento del alumno.

### Análisis Anteriores:
He participado activamente en un grupo para _"La mejora de herramientas y espacios de tutoría"_, no tengo constancia de la existencia de análisis previos ni por parte de la UOC, ni de terceros, ni de otros tutores, siquiera, a título personal, de ningún sistema ,web scraping, para mejorar el acceso a la información de UOC, enfocada a las necesidades de los tutores.

Por otra parte, hace ya algunos años, cree un sistema de web scraping, sobre estos mismos datos, desarrollado en VBA, mediante macros en excel. Al poco tiempo el sistema quedó inservible, debido a los cambios en la seguridad y sobretodo a la inclusión de HTML generado en tiempo de ejecución por código Java Script (JS-Rendered).


## LICENCIAS:

* El **Software** (código) está protegido por _"MIT License"_, que básicamente permite cualquier uso sin restricciones: 
  [Software LICENSE](https://github.com/jgomezgar/Tutor-UOC/blob/master/CODIGO/LICENSE)
  - Aunque existe una limitación impuesta por el propio portal web, que ya requiere usuario, contraseña y permisos de Tutor en el campus de la UOC, la motivación principal de este tipo de Licenciamiento es que cualquier persona (tutor UOC) pueda utilizar, mejorar y compartir libremente este código.
* Los **datasets** están protegidos por "_CC0 1.0 Universal_", que no limita el uso de estos datos:  [Dataset LICENSE](https://github.com/jgomezgar/Tutor-UOC/blob/master/CSV/LICENSE_DataSets)
  - El motivo de este tipo de licenciamiento "Universal", es debido a que por un lado, la anonimización de datos sensibles y la falta de resultados PEC, debido al momento inicial del curso, ofrecen pocas posibilidades frente a la generación de los datos personalizados para cada tutor.
