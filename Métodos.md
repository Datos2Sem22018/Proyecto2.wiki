Árbol de expansión mínima (MST), es un árbol de expansión con un peso menor o igual al peso de cada árbol de expansión. El peso de un árbol de expansión es la suma de los pesos dados a cada borde del árbol de expansión y debe tener bordes (V-1) con V el número de vértices en el grafo dado.
### Kruskal
Es un algoritmo ávido. La opción es elegir el borde de peso más pequeño que no cause un ciclo en el MST construido hasta el momento. Por lo que va tomando las aristas que contengan el menor peso para añadirlo al MST. El algoritmo recibe el grafo que simboliza la matriz del tablero, y calcula el MST donde conecta todos los vértices sin formar un ciclo, y dando la ruta más eficaz conforme al peso.
### Prim
Comienza con un árbol de expansión vacío. La idea es mantener dos conjuntos de vértices. El primer conjunto contiene los vértices ya incluidos en el MST, el otro conjunto contiene los vértices aún no incluidos. En cada paso, considera todos los bordes que conectan los dos conjuntos y selecciona el borde de peso mínimo de estos bordes. Después de seleccionar el borde, mueve el otro punto final del borde al conjunto que contiene MST. 
Un grupo de bordes que conecta dos conjuntos de vértices en un gráfico se denomina corte en la teoría de gráficos. Por lo tanto, en cada paso del algoritmo de Prim, encontramos un corte (de dos conjuntos, uno contiene los vértices ya incluidos en MST y el otro contiene el resto de los vértices), selecciona el borde de peso mínimo del corte e incluye este vértice en el conjunto de MST (El conjunto que contiene los vértices ya incluidos). Se le da el grafo que simboliza la matriz del tablero, y por medio del MST que conecta todos los vértices en una ruta eficaz, se da el movimiento de un vértice a otro usando la mejor ruta según los pesos.
### Boruvka
En el algoritmo de Boruvka, los fragmentos del árbol de expansión mínimo se construyen gradualmente al unir los bordes mínimos salientes de cada fragmento.
1. Al comienzo del algoritmo, cada vértice es un fragmento separado.
2. En cada paso:

    -Para cada fragmento, se determina el borde saliente con el peso mínimo.

    -Los bordes mínimos se agregan al árbol de expansión mínimo y se combinan los fragmentos correspondientes.

3. El algoritmo termina cuando solo queda un fragmento o ningún fragmento tiene bordes salientes.
La búsqueda de bordes salientes mínimos se puede realizar de forma independiente para cada fragmento. Por lo tanto, esta etapa de cómputos puede ser paralelizada eficientemente (incluyendo el uso del paralelismo masivo de aceleradores gráficos).
La fusión de fragmentos también se puede implementar en paralelo utilizando la versión paralela del algoritmo Union-Find (sistema de conjuntos disjuntos, permite decidir cuál de los fragmentos ya construidos contiene un vértice dado de la gráfica).
Un conteo preciso del número de fragmentos activos permite terminar el algoritmo de Boruvka en un paso anterior en comparación con la descripción anterior:

 1. Al comienzo del algoritmo, el contador de fragmentos activos se pone a cero.
 2. En la etapa de búsqueda de bordes mínimos, el contador aumenta en uno para cada fragmento que tiene bordes salientes.

De esta manera, al igual que Prim y Kruskal, usa el MST para calcular una ruta sin ciclos y eficaz con respecto a los pesos para moverse de un vértice a otro.

### Dijkstra
El algoritmo de Dijkstra consiste en determinar la ruta más corta entre un nodo origen hacia los demás nodos, ya sea en un grafo o en un árbol. Para realizar este algoritmo, primero se marcan todos los vértices como no visitados. Se ingresa un vértice como el nodo origen, a partir de ese vértice todos los demás adyacentes se evalúan siguiendo un principio “greedy”, el cual asume que todos los caminos son óptimos. Entre todos los demás adyacentes, buscamos el más cercano a nuestro vértice origen, lo tomamos como punto intermedio y vemos si podemos llegar más rápido a través de este vértice a los demás. Después escogemos el siguiente más cercano con las distancias actualizadas y repetimos el proceso. Esto se repite hasta que el vértice no utilizado más cercano sea el destino. 

### Pathfinding
Es el algoritmo de búsqueda del camino más corto. Pathfinding es un algoritmo de búsqueda “a ciegas”, realizan la búsqueda del objetivo desde el nodo dado y recorre todos los nodos posibles hasta llegar al destino, este tipo de algoritmo tiene un tiempo de ejecución de O(V+E), donde V es el número de vértices y E el número de aristas entre los nodos. El método de Pathfinding es un algoritmo que se basa en la conjetura de la ruta más corta dentro de la teoría de grafos, por lo que tiene cierta relación con algoritmos como Dijkstra.