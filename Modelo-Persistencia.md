## Modelo Persistencia
Las clases de persistencia. en este caso tendremos una sola clase persistente: Cancion. La clase será básicamente un JavaBean con anotaciones para el mapeo de los atributos de la propia entidad y de las relaciones con el resto de entidades.

De acuerdo con lo anterior, se contempla el uso de MySQL para este proyecto. 

Partiendo del trabajo de análisis la información que asignamos a la entidad es la siguiente:

| Clase | Atributos definidos en las clases de persistencia |
|------|-----|
|Cancion | ID, Nombre, Autor, duración, nombre de álbum |
