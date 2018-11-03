# Historias de Usuario, Características y Tareas 

### Niveles

* Característica 
	* Historia de Usuario 
		* Tarea

### Desarrollo
 
* Tablero 

	* Yo como jugador de LOG quiero un tablero que tenga una gema en la última casilla para finalizar la partida. 

		* Crear una interfaz que represente un tablero. (**Mariano**)
		* Mostrar la interfaz en la pantalla (**Mariano**)
		* Ubicar en el tablero un objeto que simbolice la gema. (**Mariano**)
		* Implementar una matriz de posiciones que represente el tablero, y que al mismo tiempo represente la matriz de adyacencia usada para los distintos tipos de búsqueda de rutas (**Mariano**)
	* Yo como jugador de LOG quiero un grupo de personajes que se muevan a través del tablero para interactuar con la interfaz.    
		* Crear objetos que pueda localizar en el tablero. (**Mariano**)
		* Hacer que los objetos puedan moverse a petición en el tablero. (**Daniel**)

	* Yo como jugador de LOG quiero obstáculos por superar en mi tablero para que haya un desarrollo incremental de dificultad. 

		* Crear objetos que simbolicen obstáculos que no se puedan mover. (**Mariano**)
		* Impedir a los demás objetos pasar por ese lugar del tablero cuando haya un obstáculo. (**Karla**)

	* Yo como jugador de LOG quiero que existan 5 tipos de tableros diferentes y que aumente su dificultad con el paso de niveles para que el juego sea más entretenido. 

		* Hacer que, en el primer tablero, el algoritmo de búsqueda de ruta use algún algoritmo ávido. (**Mariano**)
		* Usar el algoritmo Prim para la búsqueda de la mejor ruta para el movimiento del segundo tablero y que simbolice la primera gema a recoger. (**Karla**)
		* Implementar el algoritmo Kruskal para la búsqueda de la mejor ruta para el movimiento del tercer tablero y que simbolice la segunda gema a recoger. (**Karla**)
		* Desarrollar el algoritmo Dijkstra para la búsqueda de la mejor ruta para el movimiento del cuarto tablero y que simbolice la tercera gema a recoger. (**Daniel**)
		* Usar el algoritmo Pathfinding* para la búsqueda de la mejor ruta para el movimiento del quinto tablero y que simbolice la cuarta y última gema a recoger. (**Daniel**)

* Soldados 

	* Yo como jugador de LOG quiero tener 15 soldados aliados que inicien en el extremo izquierdo de la pantalla en su base para que cuando le dé las indicaciones empiece el juego. 

		* Crear 15 objetos que representen los soldados. (**Mariano**)
		* Hacer que los objetos que representan los soldados, se sitúen de manera predeterminada en el extremo izquierdo en cada uno de los tableros. (**Mariano**)

	* Yo como jugador de LOG quiero que cada uno de los soldados tenga su propio comportamiento para que el juego sea más interactivo. 
		
		* Hacer un hilo por cada soldado para que se comporte cada uno singularmente. (**Karla**)(**Daniel**)
	
	* Yo como jugador de LOG quiero que cada soldado ocupe su propio lugar en el tablero para que simbolice su presencia en el juego. 
		
		* Definir el espacio en el tablero del jugador (**Mariano**)
		* Mostrar de Forma gráfica cada jugador con una imagen (**Mariano**)
		* Cargar la imagen del Soldado (**Mariano**)

 	* Yo como jugador quiero que cada soldado tenga una barra de vida, que se disminuya con cada golpe recibido por parte del enemigo. 

		* Definir la vida del Soldado (**Karla**)
		* Hacer un método para modificar la barra de vida del jugador cuando este reciba un golpe por parte del enemigo (**Karla**)
		* Definir la muerte del soldado (**Daniel**)	
		* Eliminarlo de la interfaz (**Mariano**)	
		* Eliminarlo de la lógica del juego  (**Daniel**)

	* Yo como jugador de LOG quiero que cada vez que uno de mis soldados muera, se regenere para la siguiente pantalla. 

		* Cargar los soldados que hayan muerto en la pantalla anterior (**Mariano**)
		* Mostrar los soldados en pantalla (**Mariano**)

* Movimiento de Soldados 

	* Yo como jugador de LOG quiero que cada soldado llegue, usando el camino más corto, hacia el destino que he marcado para que cada uno dure el menor tiempo. 
		
		* Aplicar el algoritmo correspondiente previamente desarrollado a cada soldado, para que donde este busque la mejor ruta desde donde está. (**Karla**)
	
	* Yo como jugador de LOG quiero que los soldados, cuando encuentren un enemigo, lo ataquen para eliminarlos y poder llegar al final del mapa. 

		* Programar un método que localice los enemigos próximos a la posición actual del aliado (**Mariano**)
		* Programar un método que baje la vida del aliado y del enemigo según la cantidad de golpes que recibe (**Daniel**)
		* Eliminar el enemigo cuando su vida llegue a 0, eliminarlo tanto de la lógica como de la interfaz (**Mariano**)
		* Habilitar el espacio donde el enemigo muere (**Mariano**)

	* Yo como jugador de LOG quiero que los soldados sean capaces de usar poderes que escoja para atacar a los enemigos y obtener la gema para avanzar al siguiente nivel. 

		* Diseñar una barra de ataques, para que el usuario pueda seleccionar el poder que va a utilizar (**Daniel**)
		* Implementar el método que hace que reacciones el soldado según el poder seleccionado (**Daniel**)

	* Yo como jugador de LOG quiero que los enemigos no se puedan desplazar y solo estén protegiendo la gema, para poder atacarlos por sorpresa. 
		
		* Hacer una "barrera de enemigos" que protejan la gema del ataque aliado. (**Mariano**)

	

* Enemigos 

	* Yo como jugador de LoG quiero que exista un nivel de juego Fácil, que tenga como mínimo 5 enemigos, para que no sea tan difícil ganar 
		
		* Programar el nivel Fácil (**Mariano**)

	* Yo como jugador de LoG quiero que exista un nivel de juego Medio, que tenga como mínimo 10 enemigos, para que no sea tan fácil ganar. 
	
		* Programar el nivel Medio (**Karla**)

	* Yo como jugador de Log quiero que exista un nivel de juego Difícil, que tenga como mínimo 20 jugadores, para que ganar resulte verdaderamente retador. 

		* Programar el nivel Difícil (**Daniel**)

	* Yo como jugador quiero que los enemigos no se muevan por el mapa, sino que estén siempre en la base de la gema para poder localizarlos más fácilmente 

		* Colocar los enemigos en la interfaz para que sean visibles para el jugador (**Mariano**)

	* Yo como jugador de LOG quiero que los enemigos solo puedan atacar en vertical y horizontal. 

		* Crear un método que ataque a los aliados una vez los encuentre cerca de él (**Karla**)

	* Yo como jugador de LOG quiero que cada enemigo tenga una barra de vida, que disminuya con los ataques de los soldados. 

		* Disminuir la barra de vida, y que cuando llegue a 0 se elimine el enemigo (**Daniel**)

	* Yo quiero que los enemigos sean creados mediante algún sistema que combine a los enemigos que sobrevivieron y cree nuevos enemigos más fuertes para tener más variedad de atacantes 

		* Programar Algoritmos Genéticos (**Daniel**)
		* Implementar el Algoritmo Genético (**Daniel**)(**Mariano**)
* Barra de ataques 

	* Yo como jugador de LOG quiero tener habilidades o ataques para los soldados aliados, que se desbloqueen con el paso de los niveles, para poder enfrentar a los enemigos del nivel actual 
		
		* Programar un contador que permita desbloquear los ataques según el nivel (**Karla**)
		* Diseñar y Programar las diferentes habilidades de los aliados (**Mariano**)

	* Yo como jugador de LOG quiero que se desbloquen dos habilidades más por cada nivel que haya superado, para tener una variedad de ataques. 

* LOG de Movimientos  

	* Yo como jugador de LOG quiero poder visualizar que algoritmo se está usando para guiar los soldados a través del mapa, para obtener intimación relevante al juego 
		
		* Diseñar y Crear un minimapa, y visualizar los algoritmos de ruta que se están usando en el momento (**Karla**)
	
	* Yo como jugador de LOG quiero que cuando los soldados están cerca de un mismo punto, se imprima una leyenda que indique que los soldados están reunidos. 
	
		* Programar un método que indique si los soldados están reunidos (**Mariano**)
                * Mostrar al leyenda en Pantalla "Aliados Reunidos" (**Mariano**)

	* Yo como jugador de LOG quiero que, si los soldados logran detectar enemigos cerca, esto se me avisará por medio de la pantalla. 
		
		* Programar un método de proximidad que cumpla requerimientos anteriores (**Daniel**)