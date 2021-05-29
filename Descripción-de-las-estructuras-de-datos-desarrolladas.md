## Matriz 5x12
Se utilizó para la implementación del tablero en el primer video juego, donde gracias a dicha matriz se lograron aplicar los algoritmos para encontrar la ruta entre la pelota y la zona de anotación enemiga.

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

## Vector <data type>

 Se utilizó para el desarrollo de algoritmos, donde dicho vector simula una lista, donde en el caso del pathfinding A* se almacenan los nodos en la lista cerrada y la lista abierta, para luego poder realizar los respectivos cálculos.

```

Node: 

vector<NodeAStar *> openList;
vector<NodeAStar *> closeList;

```

## PlayersList

Corresponde a la lista enlazada que se utiliza para generar y guardar los obstaculos del primer juego, almacena tanto al jugador como a la posición que este posee en la matriz descrita previamente, y luego lo que se hace es acceder a la misma para ir dibujando cada sprite que contenga la lista mediante el siguiente ciclo while:

```
Player* temp = obst->GetStart();
        while (temp != nullptr){
            win->draw(*temp->GetObj());
            temp = temp->GetNext();
        }
```

En la cual win corresponde a la ventana del juego. La lista permite accedder a los nodos siguientes como previos, por lo que se puede considerar como una lista doblemente enlazada que sirve idoneamente para lo requerido por parte de los jugadores en la interfaz.