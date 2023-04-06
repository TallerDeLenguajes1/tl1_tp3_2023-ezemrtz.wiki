# Wiki Ezequiel Martinez TP3 - Taller de Lenguajes 1
## Respuestas
### Ejercicio 6.  
Una **wiki** es una colección de documentos web escritos en forma colaborativa. 
Se pueden utilizar para cualquier cosa, desde repositorios o listas de enlaces web debidamente organizados hasta la creación de enciclopedias. En el caso de **GitHub** sirven principalmente para compartir información detallada en forma completa acerca de tu proyecto.

### Ejercicio 7.
La diferencia entre la memoria dinámica y la estática es que la dinámica se reserva en el heap en el momento que se solicita la reserva, mientras que la estática se reserva en el stack en el momento del llamado de una función.

#### Características:
* Memoria dinámica: Se reserva y libera de forma explicita. Se reserva en el heap. Puede afectar al rendimiento del programa. Las variables pueden ser de tamaño desconocido.
* Memoria estática: Se reserva automáticamente en el llamado de una función y se libera al termino de la misma. Se reserva en el stack. Es de acceso rápido. El tamaño de las variables debe ser conocido.

La memoria dinámica se debe usar cuando no se conoce de antemano el tamaño o la cantidad de elemento con los que se va a trabajar.

La memoria estática es para datos que no cambian de tamaño, permite almacenar variables globales que son persistentes durante la ejecución de un programa.

