### **SelectionSort**
Es un algoritmo de ordenamiento que viaja de manera lineal por el vector a ordenar. Busca el elemento con menor valor de la lista y lo intercambia con el primer elemento. Luego, busca el siguiente valor mínimo y lo intercambia por el segundo elemento. En general, el algoritmo busca el mínimo elemento entre una posicion i y el final de la lista, para intercambiarlo con el elemento en la posición i.

![SelectionSortCode](https://github.com/AlvaroVargasM/GoS/blob/master/ImagesWiki/SelectionSort.png)

En este código, el elemento a ordenar es una _LinkedList_ de número enteros. Ese método desarrollado es capaz de ordenar la lista de manera ascendente o descendente por lo cual recibe un parámetro llamado _ascending_ que indica si la lista recibida debe de ser ordenar ascendentemente o no. En la linea 2 y 3, se inicializan dos ciclos _for_, donde node1 va a tener el dato en una posición i y el node2 tendrá el dato en la posicion i+1 inicialmente. Node2 iterará desde la posición i+1 hasta la posición final de la lista, buscando el valor mínimo. Cuando lo encuentre, verifica el orden en que los tiene que acomodar, ya sea ascendente o no, y envía el nodo en posicion i y el nodo con el valor mínimo al la función llamada _swapData_, que se encarga de intercambiar los datos entre los nodos. Repite este proceso hasta que i sea igual a el largoLista - 1.

Ejemplo de _SelectionSort_:

![SelectionSort Example](https://upload.wikimedia.org/wikipedia/commons/9/94/Selection-Sort-Animation.gif)

### **InsertionSort**
El algoritmo por inserción es una manera muy natural de ordenar un vector. El algoritmo por inserción inicia comparando una posición i con la posición i+1. Cuando ya hay n elementos ordenados de menor a mayor, se toma el elemento n+1 y se compara con todos los elementos ya ordenados, insertándolo después de un valor que sea menor a el, o al inicio del vector si no se encuentra un elemento menor.En este punto se inserta el elemento n+1, desplazando todos los demás.

Ejemplo del algoritmo _Insertion Sort_:

![InsertionSort](https://upload.wikimedia.org/wikipedia/commons/0/0f/Insertion-sort-example-300px.gif)

### **QuickSort**
Este algoritmo es, generalmente, más rápido y eficiente que los dos algoritmos anteriores. El funcionamiento de este algoritmo se basa en dividir el vector y el uso de un elemento en específico del vector, al que se puede llamar como pivote. 
El algoritmo escoge un elemento como pivote para luego, dividir la lista en este elemento. Es decir, el vector queda separado en dos sublistas, una conformada por los elementos a la izquierda del pivote y otra por los elementos a su derecha.
Este proceso se repote de forma recursiva para cada sublista, dividiéndolas en partes más pequeñas mientras contengan más de un elemento.

Ejemplo del algoritmo _QuickSort_:

![QuickSort Example](https://upload.wikimedia.org/wikipedia/commons/9/9c/Quicksort-example.gif)