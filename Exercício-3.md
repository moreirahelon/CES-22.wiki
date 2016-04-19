O polimorfismo no Java permite que um objeto receba uma referência de outro, desde de que haja uma hierarquia.

Por exemplo:
## Abaixo, as lista 1,2 e 3 são "cobertas" por List hierarquicamente. Com isso, pode-se usar imprimirList() com qualquer uma das listas como argumento.
--------------------------------------------------------------------------------------------------------------
import java.util.ArrayList;
import java.util.LinkedList;
import java.util.List;
 
 
public class Polimorfismo_parte1 {

 public static void main(String[] args) {
   
  ArrayList<string> lista1 = new ArrayList<string>();
  List<string> lista2 = new ArrayList<string>();
  List<string> lista3 = new LinkedList();
   
   
  lista1.add("Elemento 1");
  lista1.add("Elemento 2");
  lista1.add("Elemento 3");
   
   
  lista2.add("Elemento 1.1");
  lista2.add("Elemento 2.1");
  lista2.add("Elemento 3.1");
   
  lista3.add("Elemento 1.1.1");
  lista3.add("Elemento 2.1.1");
  lista3.add("Elemento 3.1.1");
   
  imprimirLista(lista1);
  imprimirLista(lista2);
  imprimirLista(lista3);
   
 }
  
 static void imprimirLista(final List<string> lista) {
   
  for (String itemLista : lista) {
   System.out.println(itemLista);
  }
   
 }