# En esta sección se detallan algunos errores del proyecto que no han sido resueltos
## Alineamiento de los datos tipo `char`:
Hay un bug que provoca que los tipos de datos char no se ubiquen de forma alineada con los demás espacios de memoria que han sido ocupados.
## Creación de objetos `struct`:
Al mandar la dirección de memoria en la que se ubica la estructura se nota que no es una dirección que forma parte del bloque reservado. Esto puede darse porque la asignación de atributos dentro del struct no se puede hacer de forma dinámica.
## El conteo de referencias:
De momento no se ha habilitado el correcto funcionamiento del conteo de referencias en un scope del código hecho en el IDE
## Garbage Collector:
No se implemento la función del garbage collector la cual permite guardar y liberar la memoria ya usada.