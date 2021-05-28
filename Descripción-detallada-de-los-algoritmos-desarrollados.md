Backtracing:

Consiste en una solución recursiva donde se encuentra la primera ruta posible desde 2 puntos en una matriz, aplicando el concepto de "backtracking rat in a maze", donde por medio de recursividad se examinará los caminos posibles hasta que llegue al objetivo, si avanza y queda atrapado, usará las soluciones pasadas para "devolverse". Dicho algoritmo está aplicado a una matriz 5x12.

'''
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

'''