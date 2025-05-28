# Igaz-Hamis
- **`I`** A Document View architektúrában amikor a dokumentum megváltozik, a nézet megkapja a változást jelző függvény
paraméterében a megváltozott adatot.
- **`I`**  Az adathozzéférési réteg (Data Access Layer) a két és háromrétegű architektúrának is része.
- **`H`**  A Separation of Concerns elv egyik előnye, hogy támogatja a párhuzamos adatfeldolgozást.

# Nagyfeladatok
## Nyelvi eszközök
### 2022
Készítsen egy `Aggregate `nevű osztályt, mely egy összegzőt valósít meg!

* Az osztály egy int típusú, sum nevű tagváltozóban tárol egy aktuális összértéket. A tagváltozó értéke egy Sum nevű tulajdonságon (property) keresztül állítható be (6000-nél nagyobb érték esetén dobjon kivételt), a lekérdezésére nincs lehetőség!
* Az osztálynak van egy IncludeValue nevű művelete, mely egy int paraméterrel rendelkezik, és ezt hozzáadja a sum tagváltozó értékéhez.
* Amennyiben az IncludeValue művelet hívásakor a sum értéke páros szám lesz, akkor az osztály süssön el egy IsEven eseményt, paraméterben megadva, hogy az adott pillanatig összesen hányszor került az IncludeValue művelet meghívásra az adott objektumon.

Adja meg az Aggregate osztály teljes C# nyelvű forráskódját és egy pár soros példaprogramot, mely létrehoz egy példányt belőle, feliratkozik az eseményére, és annak minden kiváltásakor kiírja a konzolra az esemény paraméterét. A megvalósítás során nem használhatja a .NET keretrendszer beépített eseménytípusait (EventHandler, Func, Action és hasonlókat).
```cs
using System;

public class Aggregate
{
    private int sum;

    public int Sum
    {
        get { return sum; }
        set
        {
            if (value > 6000)
            {
                throw new ArgumentOutOfRangeException("Sum", "Az összeg nem lehet nagyobb, mint 6000.");
            }
            sum = value;
        }
    }

    public delegate void IsEvenEventHandler(int callCount);

    public event IsEvenEventHandler IsEven;

    private int includeValueCallCount = 0;

    public Aggregate()
    {
        sum = 0;
    }

    public void IncludeValue(int value)
    {
        includeValueCallCount++;

        try
        {
            int newSum = sum + value;
            Sum = newSum;

            if (sum % 2 == 0)
            {
                if (IsEven != null)
                {
                    IsEven(includeValueCallCount);
                }
            }
        }
        catch (ArgumentOutOfRangeException ex)
        {
            Console.WriteLine($"Kivétel történt az IncludeValue metódusban: {ex.Message}");
        }
    }
}

public class Program
{
    public static void Main(string[] args)
    {
        Console.WriteLine("Aggregate osztály példa futtatása:");

        Aggregate agg = new Aggregate();

        agg.IsEven += (callCount) =>
        {
            Console.WriteLine($"Esemény kiváltva! Az összeg páros. IncludeValue hívások száma eddig: {callCount}");
        };

        Console.WriteLine("\n--- 1. példa: Normál hozzáadás, esemény kiváltása ---");
        try
        {
            Console.WriteLine($"Kezdeti összeg: {agg.Sum}");
            agg.IncludeValue(10);
            Console.WriteLine($"Jelenlegi összeg: {agg.Sum}");
            agg.IncludeValue(5);
            Console.WriteLine($"Jelenlegi összeg: {agg.Sum}");
            agg.IncludeValue(5);
            Console.WriteLine($"Jelenlegi összeg: {agg.Sum}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Váratlan kivétel: {ex.Message}");
        }


        Console.WriteLine("\n--- 2. példa: Kivétel kezelése a 6000-es korlát miatt ---");
        try
        {
            agg.Sum = 5990;
            Console.WriteLine($"Jelenlegi összeg: {agg.Sum}");
            agg.IncludeValue(50);
            Console.WriteLine($"Jelenlegi összeg (nem változott): {agg.Sum}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Váratlan kivétel: {ex.Message}");
        }

        Console.WriteLine("\n--- 3. példa: Sum property közvetlen beállítása kivétellel ---");
        try
        {
            Console.WriteLine($"Kezdeti összeg: {agg.Sum}");
            agg.Sum = 6001;
        }
        catch (ArgumentOutOfRangeException ex)
        {
            Console.WriteLine($"Kivétel történt a Sum property beállításánál: {ex.Message}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Váratlan kivétel: {ex.Message}");
        }

        Console.WriteLine("\n--- 4. példa: Több IncludeValue hívás ---");
        Aggregate agg2 = new Aggregate();
        agg2.IsEven += (callCount) =>
        {
            Console.WriteLine($"AGG2 esemény kiváltva! Az összeg páros. IncludeValue hívások száma eddig: {callCount}");
        };
        agg2.IncludeValue(1);
        agg2.IncludeValue(1);
        agg2.IncludeValue(1);
        agg2.IncludeValue(1);
        agg2.IncludeValue(1);
        agg2.IncludeValue(1);

        Console.ReadKey();
    }
}```