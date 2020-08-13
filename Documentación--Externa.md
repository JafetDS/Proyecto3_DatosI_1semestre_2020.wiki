# Breve descripción del problema.

En este proyecto se nos presenta como objetivo crear una aplicación para la compra y venta de boletos de tren, la cual sea capaz de simular las rutas entre cada estación por medio de una estructura de datos llamada Grafo (dicho grafo debe ser un grafo dirigido). Cada ruta posee un precio dependiendo del kilometraje de estación a estación en el caso de Existir una ruta que pasa por varias estaciones se debe sumar los precios.
De la misma manera deberíamos ser aptos de poder visualizar este grafo creado en dicha aplicación por medio de una página web. Además, tenemos que implementar un REST API que conecte la aplicación web a un servidor para lograr conectar las funciones del programa con la aplicación.
 En dicha aplicación el usuario deberá ser capaz de comprar boletos de un punto A a un punto B.
También el administrador del sitio deberá ser capaz de visualizar los diferentes boletos por fecha de compra, por usuario, o los boletos asociados a una ruta.
Por el lado del servidor el servidor debe guardar las rutas y usuarios en un archivo JSON e implementar el grafo a partir de él , al comprar el boleto al usuario se le asigna la ruta mas corta entre estaciones a través del algoritmo Dijkstra.


# Estructuras de Datos desarrolladas

## Grafo

Consiste en una serie de nodos conectados por Aristas o Edge que conectan dichos nodos las aristas representan la conección ente un nodo A y un nodo B y poseen un peso que representan el costo de pasar por esa ruta.
El grafo esta implementado con 2 listas simples una que contine los nodos con la información y otra que contiene las aristas con el ID de los nodos corresponmdientes a su source (fuente) y su target (objetivo).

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

