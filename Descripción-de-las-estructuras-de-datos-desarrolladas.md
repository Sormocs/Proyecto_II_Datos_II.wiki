Matriz 5x12: Se utilizó para la implementación del tablero en el primer video juego, donde gracias a dicha matriz se lograron aplicar los algoritmos para encontrar la ruta entre la pelota y la zona de anotación enemiga.

```
int A[5][12] =
        {
                { 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
                { 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
                { 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
                { 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0},
                { 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0}
        };
```

vector <data type>: Se utilizó para el desarrollo de algoritmos, donde dicho vector simula una lista, donde en el caso del pathfinding A* se almacenan los nodos en la lista cerrada y la lista abierta, para luego poder realizar los respectivos cálculos.

```

Node: 

vector<NodeAStar *> openList;
vector<NodeAStar *> closeList;

```
