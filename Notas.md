Para el funcionamiento de la aplicación debemos haber cubierto los siguientes requisitos:

- Crear base de datos con el script create_table.sql
- Cargar los examenes en el catalogo
- Configurar el acceso a la base de datos
- Colocar los archivos .xml de los examenes


## Creando la base de datos

Uno de los prerequisitos para el funcionamiento de la aplicacion es la creacion de la base de datos
Hay que ejecutar el script "create_table.sql" localizado en la carpeta "sql" del proyecto.

## Verificando catalogo de examenes

Uno de los prerequisitos para el funcionamiento de la aplicacion es la carga del catalogo de examenes.
En el script "create_table.sql" localizado en la carpeta "sql" del proyecto contamos con un ejemplo para realizar dicha tarea.
Para verificar que el catalogo se encuentra cargado podemos realizar una consulta sobre la tabla quiz.examenes

SELECT * FROM quiz.examenes;

NOTA: Los nombres de los examenes deben corresponderse con los nombres (sin sufijo) de los xml.

## Configurando el acceso a la base de datos

Para configurar el acceso a la base de datos debemos editar el archivo "dbConnection.properties",
originalmente ubicado en WEB-INF pero que puede ubicarse en alguna ruta externa al proyecto,  
y colocar los datos apropiados:

jdbc.driver=com.mysql.jdbc.Driver
jdbc.server=****
jdbc.port=****
jdbc.schema=quiz
jdbc.username=****
jdbc.password=****
jdbc.useUnicode=true
jdbc.useJDBCCompliantTimezoneShift=true
jdbc.useLegacyDatetimeCode=false
jdbc.serverTimezone=UTC

### Verificando el acceso a la base de datos

Para comprobar que hayamos configurado apropiadamente el acceso a la base de datos contamos con un JUnit 
DatabaseConnectionFactoryTest. Al ejecutarlo deberia de ejecutar satisfactoriamente.

## Archivos de examenes

Uno de los prerequisitos para el funcionamiento de la aplicacion es la colocacion de los archivos de examenes
Se deben preparar los archivo de examenes (XML) y colocarse en la ruta definida.
Se incluye en la carpeta sample-evaluaciones algunos archivos que pueden utilizarse como plantilla para esta labor.





## Retirando calificacion

Una vez que un usuario ha realizado un examen, 
se le asigna una calificación y no podrá tomar nuevamente el examen.
Si por algún motivo se requiere que el usuario tome nuevamente el examen,
o si acaso estamos realizando labores de desarrollo o pruebas, 
requeriremos retirar la calificación del usuario. Para ello, 
realizaremos un update sobre la tabla quiz.users filtrado por el email del usuario.

-- Update quiz.users SET calificacion=NULL where email='david@rengifo.mx';

SELECT * FROM quiz.users;


