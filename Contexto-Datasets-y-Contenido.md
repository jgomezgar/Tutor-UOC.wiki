## Contexto
Este script desarrollado en python 3 (leer [README](https://github.com/jgomezgar/Tutor-UOC#tutor-uoc)), recorre _las webs de herramientas de tutoría_, produciendo una serie de conjuntos de datos relacionados, que **incorporan la información que necesita un tutor de la UOC para el seguimiento de sus alumnos tutorizados**, estos conjuntos de datos son:

* [Planes Tutorizados](https://github.com/jgomezgar/Tutor-UOC/wiki/Contexto-Datasets-y-Contenido#planes-tutorizados).
* [Ficha simple de Alumno](https://github.com/jgomezgar/Tutor-UOC/wiki/Contexto-Datasets-y-Contenido#Ficha-simple-de-Alumno).
* [Última Conexión al Campus](https://github.com/jgomezgar/Tutor-UOC/wiki/Contexto-Datasets-y-Contenido#-).
* [Asignaturas Cursadas en el semestre](https://github.com/jgomezgar/Tutor-UOC/wiki/Contexto-Datasets-y-Contenido#Asignaturas-Cursadas-en-el-semestre).
* [Fechas y calificaciones de PECs](https://github.com/jgomezgar/Tutor-UOC/wiki/Contexto-Datasets-y-Contenido#Fechas-y-calificaciones-de-PECs).

_Las webs de herramientas de tutoría_: Presentan varias dificultades para web scraping directo:
1. Protegidas por usuario y contraseña.
2. Necesidad de un token de sesión válido.
3. Código HTML generado por JS durante la ejecución de la web.
4. Acceso solo mediante perfil de tutor.

Ha sido necesario usar selenium y el driver de Chrome para poder gestionar estas dificultades.


## Contenido por Dataset:

###  Planes Tutorizados:
> > **Dataset:** [PLANES.csv](https://github.com/jgomezgar/Tutor-UOC/blob/master/CSV/PLANES.csv).
> > 
> > **Periodo de Validez:** Semestral, coincidiendo con el curso lectivo.
> > 
> > **Frecuencia/Momento de actualización:** Al inicio del semestre Lectivo.
> > 
> > **Campos:**
> > * PLAN : único campo, contiene los código de los planes tutorizados.

### Ficha simple de Alumno.
> > **Dataset** anonimizado: [ALUMNOS.csv](https://github.com/jgomezgar/Tutor-UOC/blob/master/CSV/ALUMNOS-anonimizado-.csv).
> > 
> > **Periodo de Validez:** Semestral, coincidiendo con el curso lectivo.
> > 
> > **Frecuencia/Momento de actualización:** Al inicio del semestre Lectivo. Debido a incorporaciones tardías, es posible que se necesiten varias actualizaciones en los primeros meses del curso.
> > 
> > **Campos:**
> > * Ficha_code: Código del Alumno, identificador principal del alumno.
> > * Semestre: Semestre cursado.
> > * Plan_code: Código del plan cursado en el Semestre.
> > * Alt_email: email alternativo (anonimizado debido al carácter público de este dataset).
> > * email: email facilitado por la UOC (anonimizado debido al carácter público de este dataset).
> > * Ap_Nom: Apellidos y Nombre (anonimizado debido al carácter público de este dataset).
> > * Ingreso: Semestre de Ingreso en el Plan.
> > * Nuevo: Flag con valor 1 si es nueva incorporación en el semestre.
### -
### Última Conexión al Campus.
> > Dataset: [CONEXIONES.csv](https://github.com/jgomezgar/Tutor-UOC/blob/master/CSV/CONEXIONES.csv).
> > 
> > **Periodo de Validez:** Semanal.
> > 
> > **Frecuencia/Momento de actualización:** Semanal, despues del fin de semana. El comportamiento habitual de nuestros estudiantes es aprovechar el fin de semana para ponerse al día con sus estudios.
> > 
> > **Campos:**
> > * Ficha_code: Código del Alumno, identificador principal del alumno.
> > * Ultima_Conex: Momento (Fecha y hora) de la última conexión al Campus Virtual.
> > * Ultima_Accion: Momento (Fecha y hora) de la última acción/desconexión al Campus Virtual.

### Asignaturas Cursadas en el semestre.
> > Dataset anonimizado: [ASIGNATURAS.csv](https://github.com/jgomezgar/Tutor-UOC/blob/master/CSV/ASIGNATURAS-anonimizado-.csv).
> > 
> > **Periodo de Validez:** Semestral, coincidiendo con el curso lectivo.
> > 
> > **Frecuencia/Momento de actualización:** Al inicio del semestre Lectivo. Debido a incorporaciones tardías, es posible que se necesiten varias actualizaciones en los primeros meses del curso.
> > 
> > **Campos:**
> > * Ficha_code: Código del Alumno, identificador principal del alumno.
> > * User_Id: Identificador alternativo del alumno.
> > * Semestre: Semestre cursado.
> > * Asign_Nom: Nombre de la Asignatura.
> > * Asig_Code: Código de la Asignatura.
> > * Aula: Número de aula de la Asignatura.
> > * Asign_Prof: Profesorado del aula (anonimizado debido al carácter público de este dataset).

### Fechas y calificaciones de PECs.
> > Dataset: [PECS.csv](https://github.com/jgomezgar/Tutor-UOC/blob/master/CSV/PECS.csv).
> > 
> > **Periodo de Validez:** Semanal.
> > 
> > **Frecuencia/Momento de actualización:** Semanal, despues del fin de semana. Atendiendo a las fechas de PECs, las fechas de entrega y publicación de Evaluaciones, se suelen fijar entre la última hora del Fin de semana y los primeros días de semana.
> > 
> > **Campos:**
> > * Ficha_code: Código del Alumno, identificador principal del alumno.
> > * User_Id: Identificador alternativo del alumno.
> > * Semestre: Semestre cursado.
> > * Asig_Code: Código de la Asignatura.
> > * Aula: Número de aula de la Asignatura.
> > * PEC: Nombre de la Prueba de Evaluación Continua.
> > * PEC_Fecha: Fecha tope de entrega de PEC.
> > * PEC_Entrega: Fecha real de entrega de PEC.
> > * PEC_Nota: Calificación de PEC.
> > * PEC_Publicacion: Fecha de publicación de calificaciones de la PEC.

