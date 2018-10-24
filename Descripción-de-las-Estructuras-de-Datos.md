### **Linked List:**
Es una estructura lineal y dinámica muy básica, donde cada elemento de esta lista es un objeto. Este objeto, llamado **_LinkedListNode_**, es un nodo que está compuesto principalmente por dos atributos, el dato que se desea almacenar y una referencia a un siguiente nodo. La función de la lista es tener un atributo que es una referencia a la cabeza de la lista, es decir, el primer nodo de la lista, el cual como defecto es nulo cuando la lista se encuentra vacía. Una vez que se van insertando nodos, se agrega el primer nodo como cabeza, para luego ir referenceando el atributo al siguiente nodo del último elemento de la lista.

### **Binary Search Tree**
Es una estructura dinámica, donde sus datos cumplen con un orden jerárquico. La característica principal de un árbol binario es que cada nodo de la estructura tiene dos punteros a objetos nodo, identificados como un hijo izquierdo y un hijo derecho. Para cumplir con la función de un árbol de búsqueda, un nodo padre tendrá como hijo izquierdo a un nodo con un valor menor al padre, mientras que el hijo derecho tendrá un valor mayor. El árbol se encarga de, mediante un atributo, apuntar al primer nodo, conocido como nodo raíz y de esta manera, tener acceso a toda la estructura mediante el uso de los punteros de los nodos.
Para la inserción de un nuevo dato, se verifica desde el primer nodo si el dato es mayor o menor a este, para poder saber si viajar por el subárbol izquierdo o derecho.

### **AVL Tree**
Cumple con todas las características de un árbol binario de búsqueda, agregando que es un árbol balanceado. Al estar siempre equilibrado, para cada nodo la altura del subárbol izquierdo del árbol nunca difiere en más de una unidad a la altura del subárbol derecho. Así, cada nodo tiene un factor de equilibro que se obtiene de la siguiente manera: Factor Equilibrio = Altura Subárbol Derecho - Altura Subárbol Izquierdo. Los únicos valores permitidos para el factor de equilibrio son -1, 0 y 1. Si en algún momento, al insertar o eliminar un nodo del árbol esta regla se rompe, se reestablece el equilibrio con rotaciones.
![AVL Rotations](https://upload.wikimedia.org/wikipedia/commons/c/c4/Tree_Rebalancing.gif)

### **B-Tree**
Este árbol se diferencia en que no es un árbol binario, si no que es un árbol m-ario, cumpliendo las siguientes características:
* Si el nodo raíz no es una hoja, debe de tener un máximo de m hijos, pero no menos de dos hijos.
* Todos los nodos que no son hijos (excepto la raíz) tienen entre m/2 y m hijos.
* Un nodo que no es hoja con n-1 datos debe de tener n cantidad de hijos.
* Todos los nodos, excepto la raíz, tienen que tener al menos (m/2)-1 datos y un máximo de m-1 datos.
* Todos los datos en un nodo deben de estar en orden ascendente.
* Todos los nodos hoja deben de estar al mismo nivel.

Un ejemplo de un _B-Tree_
![B-Tree Example](https://cis.stvincent.edu/html/tutorials/swd/btree/btree1.gif)