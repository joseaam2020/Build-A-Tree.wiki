Server:
![](https://github.com/joseaam2020/Build-A-Tree/blob/main/Diagramas/Diagrama%20func%20server.png)
Agregar tambien que las clases del servidor, el generador de tokens, la clase de control y la de salida de mensajes utilizan el patron singleton para poder ser accesadas desde cualquier lugar como una unica instancia ya que son valores que se deben de mantener constantes siempre que el codigo se mantenga corriendo. Tambien decir que la clase control crea tantas instancias de la clase player como lo indica el mensaje que recibe y cada vez que tiene que verificar el token que alguno de los jugadores tomo, tambi'en verifica la condicion de victoria, ya que se tiene una cantidad de elementos para recoger por jugador dependiendo del challenge que se haya seleccionado de manera aleatoria. 

Cliente:

La función de tokenSpawner va a recibir un string que va a ser el tipo de token a usar y el dato que este va a contener, esta función va a tener otras funciones auxiliares directamente relacionadas a unity que en base a esos datos que recibe esta función generará en el mapa un objeto que puede ser tomado por los diferentes jugadores para agregarlo al árbol que corresponde.