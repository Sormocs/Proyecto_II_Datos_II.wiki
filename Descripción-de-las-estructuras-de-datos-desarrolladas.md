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

***
## List

Es una lista enlazada básica que posee un inicio denominado como "first" y un atributo de su tamaño. Simplemente se puede añadir nodos al inicio, obtener un nodo con un índice y obtener el tamaño.

```
class List {
private:
    Node* first;
    int length;

public:
    void Add(Node* node);
    Node* At(int index);

    int Length();

    void Reset();
};
```

## GenList

Es una lista enlazada que hereda de la clase List descrita anteriormente. Es un vector o una matriz bidimensional que contiene de nx2 que guarda las posiciones del rompecabezas.

## GenMatrix

Es una lista enlazada que hereda de la clase List descrita anteriormente. Esta lista incluye nodos básicos enlazados a listas que representan las filas que incluyen vectores.
Esta matriz tridimensional almacena la posición con la que el algoritmo trabaja y la posición correcta. Cuando toda la matriz se acomoda, el algoritmo se detiene.


***

## Node

La clase nodo contiene los datos que se almacenan en las listas enlazadas. Contiene un atributo que es un puntero de tipo void que apunta a cualquier tipo de dato. Para obtener el dato adecuado, se hace un casting para convertirlo en el tipo de dato que se necesita.
* En este proyecto, el tipo nodo es usado para almacenar enteros, vectores y matrices.