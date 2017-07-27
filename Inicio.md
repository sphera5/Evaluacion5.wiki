# Evaluacion5
Sistema Basico de Evaluacion

## Retirando calificacion

Una vez que un usuario ha realizado un examen, 
se le asigna una calificación y no podrá tomar nuevamente el examen.
Si por algún motivo se requiere que el usuario tome nuevamente el examen,
o si acaso estamos realizando labores de desarrollo o pruebas, 
requeriremos retirar la calificación del usuario. Para ello, 
realizaremos un update sobre la tabla quiz.users filtrado por el email del usuario.

-- Update quiz.users SET calificacion=NULL where email='david@rengifo.mx';

SELECT * FROM quiz.users;


