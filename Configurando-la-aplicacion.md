## Configurando la aplicacion

La aplicacion no esta preparada para ser configurada de manera dinamica. 
Las configuraciones deben realizarse previas a la compilacion, empaquetado y despliegue,
ajustando los valores en la clase: mx.rengifo.evaluacion.util.Constante

### Configurando el Inicio

La aplicacion permite configurar el URL o enlace que deseamos utilizar como inicio.
Solo hay que ajustar el valor de la constante URL

### Configurando el Background

La aplicacion permite configurar el background a utilizar. 
Puede elegir entre dos opciones: white | gray

Solo hay que ajustar el valor de la constante BACKGROUND

NOTA: Para incorporar otra opcion debe contarse con una imagen background-{color}.jpg
     en la carpeta images/background

### Configurando el Titulo

La aplicacion permite configurar el titulo a utilizar. 

Solo hay que ajustar el valor de la constante TITLE_GRAL

### Configurando el Sufijo a utilizar

La aplicacion permite configurar el sufijo utilizado en el nombrado de las evaluaciones
Los archivos xml de las evaluciones deben nombrarse con este sufijo

Solo hay que ajustar el valor de la constante SUFFIX

### Configurando la ubicacion del archivo properties

La aplicacion permite configurar la ubicacion del archivo properties donde se configura el acceso a la base de datos

Solo hay que ajustar el valor de la constante PATH_PROPERTIES

Nota: Debe incluir '\\' al final

### Configurando la ubicacion de los archivos de las evaluaciones

La aplicacion permite configurar la ubicacion de los archivos de las evaluaciones

Solo hay que ajustar el valor de la constante PATH_EVALUATIONS

Nota: Debe incluir '\\' al final

### Habilitando / Deshabilitando el log de las excepciones manejadas

La aplicacion permite habilitar el log de las excepciones manejadas para labores de revisión,
o deshabilitarlo para ambientes productivos.

Solo hay que ajustar el valor de la constante DEBUG_ENABLED
