Se utilizó Jira Software para manejar de forma remota la planificación y administración del proyecto entre los integrantes del grupo. Se pueden visualizar los siguientes datos [aquí](https://anthonymoro08.atlassian.net/jira/software/c/projects/PIDII/boards/2/roadmap)

* Lista de características: Las características que presenta la aplicacion se representaron por medio de epics de Jira.
Los _features_ considerados son:<Br/>
-Editor de C!<Br/>
-_Standard output_ <Br/>
-_Application log_ <Br/>
-_RAM Live View_<Br/>
-Comunicación con Sockets para serialización en formato JSON<Br/>
-Administración de memoria en el servidor<Br/>
* Historias de usuario distribuidas por criticalidad:<Br/>
-Lista de historias de usuario:
1. Yo como usuario quiero un editor de texto que permita ingresar el código C!
2. Yo como usuario quiero un botón "run" con el que se ejecute el código
3. Yo como usuario quiero el tipo de dato _reference _para el lenguaje C! soporte el operador "_getValue_"
4. Yo como usuario quiero que los tipos de datos con excepción de los tipo _reference _soporten el operador "_getAddr_"
5. Yo como usuario quiero una sección bajo el editor que cumpla la función de _standard output_
6. Yo como usuario quiero que cuando haya un error este se muestre en el stdout.
7. Yo como usuario quiero que se muestre en el log del IDE todo lo que ocurre internamente en el programa.
8. Yo como usuario quiero una sección donde se vea en tiempo real el estado de la RAM conforme cada línea se ejecuta.
9. Yo como usuario quiero que C! se conecte a un servidor para cumplir con las funciones del programa.
10. Yo como usuario quiero que el servidor interprete peticiones de C! para ejecutar las operaciones requeridas.
11. Yo como usuario quiero un servidor que reserve una cantidad de memoria para usar el Lenguaje C!
12. Yo como usuario quiero que el servidor ejecute el garbage collector automáticamente para liberar memoria.
13. Yo como usuario quiero que el servidor tenga un mapa del bloque de memoria para el control del offsets.
* A continuación se muestra una tabla con las historias de usuario divididas según su prioridad en la implementación del proyecto.

| Media | Alta  |
| ------------- | ------------- |
| Historia de usuario 3  | Historia de usuario 1 |
| Historia de usuario 4  | Historia de usuario 2  |
| Historia de usuario 5  | Historia de usuario 8  |
| Historia de usuario 6  | Historia de usuario 9|
| Historia de usuario 7  | Historia de usuario 10  |
| Historia de usuario 12  | Historia de usuario 11  |
|    | Historia de usuario 13  |
* Hoja de ruta En la siguiente imagen se puede observar cómo se distribuyó a lo largo del tiempo la implementación de las diferentes características de la aplicación.
![HojaRuta](https://i.ibb.co/8bMmzxR/Screenshot-2021-04-27-230123.png)
* Tareas secundarias Las características principales mostradas al inicio fueron divididas en múltiples tareas secundarias que forman cada característica.
![epic1](https://i.ibb.co/DDFpbRh/Screenshot-2021-04-27-180253.png)![epic2](https://i.ibb.co/MRjQrGy/Screenshot-2021-04-27-180626.png)![epic3](https://i.ibb.co/bXd7wGr/Screenshot-2021-04-27-180802.png)![epic4](https://i.ibb.co/6JWxrP6/Screenshot-2021-04-27-180917.png)![epic5](https://i.ibb.co/mJNNQ13/Screenshot-2021-04-27-181136.png)![epic6](https://i.ibb.co/GFCw5wL/Screenshot-2021-04-27-181107.png)
