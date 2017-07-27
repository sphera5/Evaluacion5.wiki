Para el funcionamiento de la aplicación debemos haber cubierto los siguientes requisitos:

- Crear base de datos con el script create_table.sql
- Cargar los examenes en el catalogo
- Configurar el acceso a la base de datos
- Colocar los archivos .xml de los examenes

## Creando la base de datos

Uno de los prerequisitos para el funcionamiento de la aplicacion es la creacion de la base de datos

## Archivos de examenes

Uno de los prerequisitos para el funcionamiento de la aplicacion es la colocacion de los archivos de examenes
Se deben preparar los archivo de examenes (XML) y colocarse en la ruta definida.
Se incluye en la carpeta sample-evaluaciones algunos archivos que pueden utilizarse como plantilla para esta labor.

## Verificando catalogo de examenes

Uno de los prerequisitos para el funcionamiento de la aplicacion es la carga del catalogo de examenes
Para verificar que el catalogo se encuentra cargado podemos realizar una consulta sobre la tabla quiz.examenes

SELECT * FROM quiz.examenes;

NOTA: Los nombres de los examenes deben corresponderse con los nombres (sin sufijo) de los xml

