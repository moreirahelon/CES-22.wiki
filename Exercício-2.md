Exercício 2:
Conforme foi feito para as outras figuras geométricas:

class triangulo extends shape{
   private int base, altura;
      triangulo (String aName){
      base = 3;
      altura = 3;
   }

   public float calculateArea(){
   float area;
   area = (float) (base * altura * 0.5);
   return area;
   }
}
-----------------------------------------------------------
O uso de subclasses facilita a modificação de partes específicas de uma classe maior.
Com isso, é possível ver trabalhar com diferentes isoladamente e também coletivamente, 
uma vez que fazem parte de uma classe maior.