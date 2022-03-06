_**SUSTENTACIÓN**_

***

* Función **getArray**:
1.  Con **parr->size** se le determino el tamaño de **parr**
2. A través del **malloc** se le determina el espacio de la memoria de **parr** en el **heap**
3. Se genera un ciclo que recorre **parr** en su espacio de memoria, en la cual en cada iteración se pide el valor a ingresar y se guarda en este mismo lugar

***

* Función **arrayCommon**:
1. con **arrOut->size** se determina el tamaño del **arrOut** en el **malloc**
2. El tamaño de la memoria se inicializa en 0
3. Se crea un ciclo para **arrIn1->size**, en el cual también se genera otro ciclo adentro de este para **arrIn2->size**
4. En estos ciclos se realiza una comparación entre **arrIn1->size** y **arrIn2->size** para verificar si estos dos son comunes entre si
5. Si resulta que no son comunes entre si, el ciclo continua, pero si resulta que estos dos son comunes, deben pasar a una comparación donde se pueda verificar que no se encuentra una repetición en el **arrOut**, si se encuentra una repetición, se agrega el elemento común del **arrOut**, el cual aumenta de tamaño.
6. Después de dar por finalizados los dos ciclos, se continua colocando el tamaño que es en el **arrOut->size** y a la vez se guarda el espacio de memoria para el **arrOut**
7. Al tener un espacio reservado anteriormente, se utiliza un **realloc**  para cambiar el espacio de memoria por el nuevo.