# Instituto Tecnológico de Costa Rica
# Proyecto 3 de algoritmos y estructuras de datos I

### Profesor:

* Diego Noguera Mena

### Especificaciones del proyecto: 

* [Proyecto 3](https://tecdigital.tec.ac.cr/dotlrn/classes/IDC/CE1103/S-1-2020.CA.CE1103.1/file-storage/view/Proyectos%2FCE1103_-_Proyecto_%233_-_Railspot.pdf)

### Estudiantes:

* Jafet Dixon Solano
* Kenneth Fuentes Martínez

### WORKING PROGRESS

* [Lucid Chart-Diagrama de clases](https://app.lucidchart.com/invitations/accept/2abd4f11-448c-4714-88a5-3e310cbdbd56)
* [Jira-Planeamiento del proyecto](https://dixon.atlassian.net/secure/RapidBoard.jspa?rapidView=5&projectKey=P3&view=planning.nodetail&selectedIssue=P3-7&issueLimit=100)
* [GitHub-Controlador de versiones](https://github.com/JafetDS/Proyecto3_DatosI_1semestre_2020)

# Documentación Externa

## **Breve descripción del problema.**

En este proyecto se nos presenta como objetivo crear una aplicación para la compra y venta de boletos de tren, la cual sea capaz de simular las rutas entre cada estación por medio de una estructura de datos llamada Grafo (dicho grafo debe ser un grafo dirigido). Cada ruta posee un precio dependiendo del kilometraje de estación a estación en el caso de Existir una ruta que pasa por varias estaciones se debe sumar los precios.
De la misma manera deberíamos ser aptos de poder visualizar este grafo creado en dicha aplicación por medio de una página web. Además, tenemos que implementar un REST API que conecte la aplicación web a un servidor para lograr conectar las funciones del programa con la aplicación.
 En dicha aplicación el usuario deberá ser capaz de comprar boletos de un punto A a un punto B.
También el administrador del sitio deberá ser capaz de visualizar los diferentes boletos por fecha de compra, por usuario, o los boletos asociados a una ruta.
Por el lado del servidor el servidor debe guardar las rutas y usuarios en un archivo JSON e implementar el grafo a partir de él , al comprar el boleto al usuario se le asigna la ruta mas corta entre estaciones a través del algoritmo Dijkstra.


## **Estructuras de Datos desarrolladas.** 

## Grafo

Consiste en una serie de nodos conectados por Aristas o Edge que conectan dichos nodos las aristas representan la conexión ente un nodo A y un nodo B y poseen un peso que representan el costo de pasar por esa ruta.

El grafo esta implementado con 2 listas simples una que contiene los nodos con la información y otra que contiene las aristas con el ID de los nodos correspondientes a su source (fuente) y su target (objetivo).

### Nodo:
`
public class Node T {
    
    private T object;    
    private String ID;
    private String label;
    private Integer x;
    private Integer y;
    private Integer size=3;

    public Node(String ID, String label, T object) {
        this.ID = ID;
        this.label = label;
        this.object = object;
    }

    public Node() {
        x=null;
        y=null;
    }
}
`
###  Edge

`
public class Edge T {

    private T source;   
    private T target; 
    private String ID;
    private Integer cost;



    public Edge(T source, T target, String ID, Integer cost) {
        this.source = source;
        this.target = target;
        this.ID = ID;
        this.cost = cost;
    }
}`

### Grafo

`
public class Graph n,e {

    private ListaSimple<Node<n>> nodeList;
    private ListaSimple<Edge<e>> edgeList;

    public Graph() {
        this.nodeList = new ListaSimple<>();
        this.edgeList = new ListaSimple<>();
    }
}
    `

Insertar Nodo:

`    public void addNode(n data){

        Node<n> node = new Node<>(data);
        this.nodeList.addFirst(node);
    }`

Insertar Arista

`    public void addEdge(e source,e target,String ID,Integer cost){

        e source = source;
        e target = edge;
        if (this.ifExistEdge(source, target)||ifExistEdge(target, source)){ 
            System.out.print("This edge already exists ");
        }else{
            Edge<e> edge = new Edge(source,target,ID,cost);
            this.edgeList.addFirst(edge);
        }
        
    }

`
Recuperar Nodo: Se toma un nodo recorriendo la lista y buscándolo por su ID o Nombre

`    public Node<n> getNode(String ID){

	NodoListasimple<Node<n>> aux= this.nodeList.getHead();
        while(aux!=null){
	    Node<n> node = aux.getData();	
            if (node.getID().equals(ID)) {
                return node;
            }
	    aux = aux.getNext();
        }
        return null;
    }`

Recuperar Arista : Se busca la Arista por su Su Source y Target

`   
public Edge<e> getEdge(e Source, e Target){
	NodoListasimple<Edge<e>> aux= this.edgeList.getHead();
        while(aux!=null){
	    Edge<e> edge = aux.getData();
            if (edge.getSource().equals(Source) && edge.getTarget().equals(Target)){
                return edge;
            }
	    aux = aux.getNext();

        }
        System.out.print("The edge not exist");
        return null;  
    }
`
## Lista Simple

Creamos una Lista simple, que es un conjunto de nodos colocados en una solo dirección, por lo tanto solo cuenta con head, y funciona como pila o sea, primero que entra, ultimo que sale. Se uso para varias funciones, ya que funcionan como arrays.

### Nodo
Cuenta con un nodo.

`public class NodoListasimple<T> extends Nodo<T>{

    private T data;
    private NodoListasimple<T> next;

    /**
     * Constructor del Nodo vacio
     */
    public NodoListasimple(){
        next=null;
    }

    /**
     * Método del constructor del Nodo con un dato
     * @param data
     */
    public NodoListasimple(T data){
        this.next=null;
        this.data=data;
    }
    
    /**
     * Método para obtener el dato almacenado en el Nodo
     * @return
     */
    public T getData(){
        return this.data;

    }
    
    /**
     * Método para establecer el nodo siguiente
     * @param Next
     */
    public void setNext(NodoListasimple<T> Next){
        this.next= Next;

    }

    @Override
    public void setData(T data) {
        this.data = data;
    }

    /**
     * @return next
     */
    @Override
    public NodoListasimple<T> getNext() {
        return next;
    }
    
}`

### GetNodo
`public NodoListasimple<T> getNodo(int pos){

        NodoListasimple<T> aux=this.head;
        int cont=0;
        while(aux!=null){

            if(cont==pos){

                return aux;
            }

            aux=aux.getNext();
            cont++;
        }

        return null;
    }`

### AddFirst
`public void addFirst(T dato){

        if (this.head==null){

            this.head= new NodoListasimple<>(dato);
        }

        else{

            NodoListasimple<T> temp= this.head;
            this.head= new NodoListasimple<>(dato);
            this.head.setNext(temp);
        }

        len++;
    }`

### Remove
`public void remove(int pos){

        if (pos==0){

            removeFirst();
        }

        if (pos>len){

            System.out.println("indice inexistente");
            return;
        }

        int cont=1;
        NodoListasimple<T> aux=this.head;
        while (cont<pos){

            cont++;
            aux= aux.getNext();
        }

        if (aux.getNext().getNext() == null){
            aux.setNext(null);
        }

        len--;
    }`

# Descripción detallada de los algoritmos desarrollado:
## Dijktra

El algoritmo Dijkstra corresponde a la manera de encontrar la ruta mas corta que existe para llegar de un nodo A a un nodo B se puede implementar de muchas formas la forma implementada en esta ocasión es generando una Lista con nodos que poseen la información del peso actual (X)y el peso optimo  (Y)

### Pasos:

### Crea una lista que cada nodo contiene nodos que cumplen la función de celdas en una Matriz dichos nodos  en "X" se almacenan la suma de pesos actuales y en "Y" el peso optimo 

`
    public LinkedList<String> getBestWay(String Source,String Target){

        ArrayList<Node<String>> shells = shells();
        getShell(Source,shells).setX(0);
        getShell(Source,shells).setY(0);
        
        LinkedList<String> Way = new LinkedList<>();
        Way.add(Source);
        
        getBestWayAux(Source,Target,shells,Way);
        if (Way.getLast().equals(Target)){
            return Way;
        }
        return null;
        
    }
   

`
### Crea las celdas y las prepara con el nombre y el peso de cada Arista 
`    public ArrayList<Node<String>> shells(){

        ArrayList<Node<String>> list = new ArrayList<>();
        for (Node<Users> node: this.graph.getNodeList()){
            Node<String> gnode = new Node<>();
            gnode.setLabel(node.getLabel());
            gnode.setX(null);
            gnode.setY(null);
            list.add(gnode);
            
        }
        return list;
    }`

### Toma el valor de una celda en especifico
`   public Node<String> getShell(String name, ArrayList<Node<String>> shells ){

        for(Node<String> shell: shells){
            if (shell.getLabel().equals(name)){
                return shell;
            }
        }
        return null;
    }`
### Actualiza el valor de una celda dependiendo del peso optimo
`   public void setShellValue(String Source,ArrayList<Edge<String>> nodeEdges,ArrayList<Node<String>> shells){

        
        for(Edge<String> auxedge: nodeEdges){
            String auxtarget = auxedge.getConnection(Source);
            Node<String> shell = getShell(auxtarget,shells);
            if (shell.getX() == null){
                int temporalcost =this.getEdgeCost(Source, auxtarget)+ getShell(Source,shells).getX();
                
                if (shell.getY()==null){
                    shell.setY(temporalcost);
                }
                else if (temporalcost>shell.getY()){
                    shell.setY(temporalcost);
                }                
            }
        }
    }`
### Toma el Nombre de la menor ruta actual.

`    public String getMinShell(ArrayList<Node<String>> shells){

        int Min = -1;
        String maxName=" ";
        for(Node<String> shell: shells){
            if (shell.getX()==null && shell.getY()!=null && shell.getY()<Min){
                Min = shell.getY();
                minName = shell.getLabel();
            }   
        }
        return minName;
    }`


### Ejecuta todos los comandos y construlle la lista con los nodos que conforman la lista de la ruta mas corta de un punta A a B
`   
 public void getBestWayAux(String Source,String Target,ArrayList<Node<String>> shells,LinkedList<String> Way){

        ArrayList<Edge<String>> nodeEdges = this.graph.allrelationNodes(Source);
        setShellValue(Source,nodeEdges,shells);
        String minShellName = getMinShell(shells);
        
        if(minShellName.equals(" ")){
            System.out.println("The way not exist");
            
        }
        getShell(minShellName,shells).setX( getShell( maxShellName,shells ).getY()  );
        Way.add(minShellName);
        if (!minShellName.equals(Target)){
          //  System.out.println(maxShellName);
            getBestWayAux(maxShellName,Target,shells,Way);           
        }   
    }`

# Problemas encontrados en forma de bugs

## Grafo

Se tuvo problemas a la hora de crear el grafo, ya que la mayoria de los ejemplos de grafos en internet usan 2 Linked List (de Java), entonces tuvimos muchos problemas al adaptar el grafo a nuestras Listas Simples, mayormente con los metodos usados para sacar Datos o información de los nodos del grafo.
