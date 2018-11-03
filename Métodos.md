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