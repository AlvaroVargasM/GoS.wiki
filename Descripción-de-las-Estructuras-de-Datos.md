### **LinkedList:**
Es una estructura lineal y dinámica muy básica, donde cada elemento de esta lista es un objeto. Este objeto, llamado **_LinkedListNode_**, es un nodo que está compuesto principalmente por dos atributos, el dato que se desea almacenar y una referencia a un siguiente nodo. La función de la lista es tener un atributo que es una referencia a la cabeza de la lista, es decir, el primer nodo de la lista, el cual como defecto es nulo cuando la lista se encuentra vacía. Una vez que se van insertando nodos, se agrega el primer nodo como cabeza, para luego ir referenceando el atributo al siguiente nodo del último elemento de la lista.

### **Binary Search Tree**
Es una estructura dinámica, donde sus datos cumplen con un orden jerárquico. La característica principal de un árbol binario es que cada nodo de la estructura tiene dos punteros a objetos nodo, identificados como un hijo izquierdo y un hijo derecho. Para cumplir con la función de un árbol de búsqueda, un nodo padre tendrá como hijo izquierdo a un nodo con un valor menor al padre, mientras que el hijo derecho tendrá un valor mayor. El árbol se encarga de, mediante un atributo, apuntar al primer nodo, conocido como nodo raíz y de esta manera, tener acceso a toda la estructura mediante el uso de los punteros de los nodos.
Para la inserción de un nuevo dato, se verifica desde el primer nodo si el dato es mayor o menor a este, para poder saber si viajar por el subárbol izquierdo o derecho.

### **AVL Tree**
