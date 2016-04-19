Encapsulamento

Código modificado:

class time{
   private int hour;
   private int minute;

   public time(int hour, int minute){
      t.hour = hour;
      t.minute = minute;
}
   public time(){
      t.time(3,45);
}

   public void WhatHour(int hour){t.hour = hour;}
   public void WhatMinute(int minute){t. = minute;}
   public int HourNow(){return hour;}
   public int MinuteNow(){return minute;}

   public static void main (string arg[]){
      time t = new time();
      t.hour = 3;
      t.minute = 25;
      System.out.println("The time now is "+t.HourNow()+":"+t.MinuteNow());
}
}


A vantagem de trabalhar desta forma é que podemos modificar especificamente os métodos em cada classe. 
Ou seja, podemos adicionar uma validação para verificar se o tempo foi digitado corretamente, por exemplo, 
verificar se a hora é maior que zero. 
 