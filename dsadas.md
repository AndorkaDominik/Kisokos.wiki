```cs
using System;


namespace HelloWorld
{

	public delegate void SusHandler(Area sender, double newValue);
    
	public class Area{
      private double terulet;
      
      public event SusHandler Sus;

      public double SquareMeter {get{return terulet;}
      	set{
        	if(value<terulet){
            	throw new ArgumentOutOfRangeException(nameof(value), "ADsd");
            }
            if(value >= 10000.0){
            	Sus?.Invoke(this, value);
            }
            terulet=value;
            
        }
      }

      public Area()
      {
		terulet = 0;
      }
  }


  public class Program{
      static void Main(){
          Area a = new Area();
          a.SquareMeter = 2.2;
          Console.Write($"Sq: {a.SquareMeter}");
          
          a.Sus += (sender, newValue) =>
            {
                Console.WriteLine($"Figyelem! A terület elérte vagy meghaladta a 10000-et: {newValue}");
            };

            a.SquareMeter = 15000.2;
      }
  }
}
```