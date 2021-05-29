## Backtracking:

Consiste en una solución recursiva donde se encuentra la primera ruta posible desde 2 puntos en una matriz, aplicando el concepto de "backtracking rat in a maze", donde por medio de recursividad se examinará los caminos posibles hasta que llegue al objetivo, si avanza y queda atrapado, usará las soluciones pasadas para "devolverse". Dicho algoritmo está aplicado a una matriz 5x12.

```
void Backtracking::CopyMatrix(int (*A)[12]) {

    for (int i = 0; i < 5; ++i){
        for (int j = 0; j < 12; ++j) {
            matriz[i][j] = A[i][j];
            path[i][j] = 1;
        }
    }

}

bool Backtracking::ItsPossible(int i, int j) {
    if(i < 5 && j < 12 && i >= 0 && j >= 0 && matriz[i][j] == 0){
        return true;
    } else{
        return false;
    }
}

bool Backtracking::FindPath(int i, int j, int fi, int fj, string direction) {

    if(i == fi && j == fj){
        path[i][j] = 0;
        return false;
    }

    if (ItsPossible(i,j)){

        path[i][j] = 0;

        if (direction != "up" && FindPath(i+1,j,fi,fj,"down") == 0){
            return false;
        }
        if (direction != "left" && FindPath(i,j+1,fi,fj,"right")== 0) {
            return false;
        }

        if (direction != "down" && FindPath(i-1,j,fi,fj,"up")== 0){
            return false;
        }
        if (direction != "right" && FindPath(i,j-1,fi,fj,"left")== 0) {
            return false;
        }

        path[i][j] = 1;
        return  true;
    }
    return  true;
}

```

## Pathfinding A*

Consiste en un método donde se encuentra la distancia más corta entre 2 puntos haciendo uso de la fórmula: F = G + H, donde G es el costo de moverse de una celda a otra y H el costo estimado del moviendo de una celda al punto final, se escogerá la ruta donde los nodos tengan el valor minimo de F. Dicho algoritmo fue utilizado para calcular la ruta más corta para que el jugador pueda anotar, aplicado sobre una matriz 5x12.

```
void Astar::search(NodeAStar* startPos, NodeAStar* endPos){
    if (startPos->x < 0 || startPos->x > row || startPos->y < 0 || startPos->y >col ||
        endPos->x < 0 || endPos->x > row || endPos->y < 0 || endPos->y > col)
        return;
    NodeAStar* current;
    this->startPos = startPos;
    this->endPos = endPos;
    openList.push_back(startPos);
    while (openList.size() > 0){
        current = openList[0];
        if (current->x == endPos->x && current->y == endPos->y){
            cout << "find the path" << endl;
            printMap();
            printPath(current);
            this->path = GetPath();
            openList.clear();
            closeList.clear();
            break;
        }
        NextStep(current);
        closeList.push_back(current);
        openList.erase(openList.begin());
        sort(openList.begin(), openList.end(), compare);
    }
}

void Astar::checkPoit(int x, int y, NodeAStar* father, int g){
    if (x < 0 || x > row || y < 0 || y > col)
        return;
    if (this->unWalk(x, y))
        return;
    if (isContains(&closeList, x, y) != -1)
        return;
    int index;
    if ((index = isContains(&openList, x, y)) != -1){
        NodeAStar *point = openList[index];
        if (point->g > father->g + g){
            point->father = father;
            point->g = father->g + g;
            point->f = point->g + point->h;
        }
    }
    else{
        NodeAStar * point = new NodeAStar(x, y, father);
        countGHF(point, endPos, g);
        openList.push_back(point);
    }
}

void Astar::NextStep(NodeAStar* current){
    checkPoit(current->x-1, current->y, current, WeightW);//Left
    checkPoit(current->x + 1, current->y, current, WeightW);//right
    checkPoit(current->x, current->y + 1, current, WeightW);//On
    checkPoit(current->x, current->y-1, current, WeightW);//Next
    checkPoit(current->x-1, current->y + 1, current, WeightWH);//top left
    checkPoit(current->x-1, current->y-1, current, WeightWH);//bottom left
    checkPoit(current->x + 1, current->y-1, current, WeightWH);//bottom right
    checkPoit(current->x + 1, current->y + 1, current, WeightWH);//top right
}

int Astar::isContains(vector<NodeAStar*>* Nodelist, int x, int y){
    for (int i = 0; i < Nodelist->size(); i++)
    {
        if (Nodelist->at(i)->x == x && Nodelist->at(i)->y == y)
        {
            return i;
        }
    }
    return -1;
}

void Astar::countGHF(NodeAStar* sNode, NodeAStar* eNode, int g){
    int h = (abs(sNode->x - eNode->x) + abs(sNode->y - eNode->y)) * WeightW;
    int currentg = sNode->father->g + g;
    int f = currentg + h;
    sNode->f = f;
    sNode->h = h;
    sNode->g = currentg;
}
```


***

## Genetic Algorithm

Busca la solución a un problema mediante la prueba de varias especies a través de generaciones que heredan las cualidades de las mejores especies. Las mejores especies son las que estuvieron más cerca de alcanzar el algoritmo.
A continuación se muestra el procedimiento utilizado para 

```
> List* gen = new List();

>     for (int i = 0; i < size; ++i) {

>         Node* temp = new Node();
>         temp->value = (void*) new GenNode();
>         ((GenNode*) temp->value)->SetInitVals(matSize, maxMoves, matrix);
>         gen->Add(temp);
>     }

>     Node* genNode = new Node();
>     genNode->value = (void*) gen;
>     genList->Add(genNode);
>     genNum++;
```