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

```cs
using System; 

namespace AreaF{

public delegate void susevebnhandler(Area sender, double newVal);

public class Area{
	public Area(double t){
    	Terulet = t;
    }

	private double Terulet;
    
    public event susevebnhandler SusEvent;
    
    public double SquareMeter{
    	get{ 
        	return Terulet;
           }
        set{
        	if(Terulet>value){
            	throw new ArgumentException("Kisebb érték");
            }

			if(value > 10000.0){
            	SusEvent?.Invoke(this, value);
            }
            
            Terulet=value;
        }
    }
}

public class App{
	static void Main(){
    	Area a = new Area(3.0);
         a.SquareMeter = 5.0;
        
        a.SusEvent += 
         (sender, newVal) => 
        { Console.Write($"A val változott{a.SquareMeter - newVal}");};
       a.SquareMeter=10001.0;
    }
}

}
```

