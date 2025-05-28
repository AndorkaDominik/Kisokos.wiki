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
}
```



## Windows Form (Lehet hogy csak SAML lesz nem ennyire komlikált)
### 2022
Írjon az alábbi követelményeknek megfelelő C# nyelvű Windows Forms alapú alkalmazást!

* Indulás után jelenítsen meg egy kitöltetlen, kék színű folytonos vonallal rajzolt 10 pixel oldalhosszúságú négyzetet a 300, 300 koordinátán.
* Ezt követően bármikor, amikor a felhasználó lenyomja a "K" billentyűt, a négyzet váltson színnel kitöltötté. Ezt követően 1-5 másodperc közötti véletlenszerű idő múlva a négyzet legyen ismét kék színnel (ebben az időintervallumban az alkalmazás ne vegye figyelembe a "K" lenyomását).
* Az alkalmazás az 500, 500 koordinátán folyamatosan jelenítse meg az aktuális egérkoordinátákat, valamint valamilyen szöveges formában azt, hogy a négyzet aktuálisan ki van-e töltve, vagy nincs! A szöveg megjelenítését rajzolással oldja meg, nem használhat hozzá vezérlőt (pl. Label-t)!

Segítség

* Véletlen egész számok generálásához létre kell hozni egy Random típusú objektumot (ezt csak egyszer), ezt követően véletlen egész szám generálására ezen objektum Next(maximum_érték) művelete használható.
* Az egér mozgatásakor a MouseMove esemény váltódik ki, mely rendelkezik egy MouseEventArgs paraméterrel. A MouseEventArgs paraméter az X és Y tulajdonságokban tartalmazza az egér aktuális koordinátáit.
* A feladatban esetlegesen szereplő intervallum(ok) esetén szabadon választhat inkluzív és exkluzív megközelítést.

Megkötések

* Csak a megoldáshoz szorosan hozzátartozó kódrészleteket adja meg.
* Csak időzítő alapú megoldás fogadható el.
* Gondoskodjon valamennyi szükséges esemény kódból történő beregisztrálásáról.
* Gondoskodjon a felhasznált Timer objektum kódból történő létrehozásáról és felparaméterezéséről. Vagyis azt nem feltételezheti, hogy a Visual Studio felületén drag&droppal behúzásra kerül.
A megoldást alább, a feladatlapon, a következő oldaltól kezdve adja meg (illetve új lapon folytathatja, de azt jelezze a feladatlapon, ha külön lapon is használ)!

```cs
using System;
using System.Drawing;
using System.Windows.Forms;

public class Form1 : Form
{
    private const int SquareSize = 10;
    private const int SquareX = 300;
    private const int SquareY = 300;

    private const int TextX = 500;
    private const int TextY = 500;

    private bool isSquareFilled = false;
    private Timer colorChangeTimer;
    private Random random = new Random();
    private bool ignoreKKey = false;

    public Form1()
    {
        this.Text = "Négyzet és Egérkövető";
        this.Size = new Size(800, 600);
        this.DoubleBuffered = true;

        this.Paint += Form1_Paint;
        this.MouseMove += Form1_MouseMove;
        this.KeyDown += Form1_KeyDown;

        colorChangeTimer = new Timer();
        colorChangeTimer.Tick += ColorChangeTimer_Tick;
        colorChangeTimer.Stop();
    }

    private void Form1_Paint(object sender, PaintEventArgs e)
    {
        Graphics g = e.Graphics;

        if (isSquareFilled)
        {
            g.FillRectangle(Brushes.Blue, SquareX, SquareY, SquareSize, SquareSize);
        }
        else
        {
            g.DrawRectangle(Pens.Blue, SquareX, SquareY, SquareSize, SquareSize);
        }

        string mouseCoordsText = $"Egér koordináták: X={Cursor.Position.X - this.Location.X - 8}, Y={Cursor.Position.Y - this.Location.Y - 30}";
        string squareStatusText = $"Négyzet kitöltve: {(isSquareFilled ? "IGEN" : "NEM")}";

        g.DrawString(mouseCoordsText, SystemFonts.DefaultFont, Brushes.Black, TextX, TextY);
        g.DrawString(squareStatusText, SystemFonts.DefaultFont, Brushes.Black, TextX, TextY + SystemFonts.DefaultFont.Height);
    }

    private void Form1_MouseMove(object sender, MouseEventArgs e)
    {
        this.Invalidate(new Rectangle(TextX, TextY, 300, 50));
    }

    private void Form1_KeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.K && !ignoreKKey)
        {
            isSquareFilled = true;
            this.Invalidate(new Rectangle(SquareX, SquareY, SquareSize, SquareSize));

            int randomInterval = random.Next(1000, 5001);
            colorChangeTimer.Interval = randomInterval;
            colorChangeTimer.Start();
            ignoreKKey = true;
        }
    }

    private void ColorChangeTimer_Tick(object sender, EventArgs e)
    {
        colorChangeTimer.Stop();
        isSquareFilled = false;
        this.Invalidate(new Rectangle(SquareX, SquareY, SquareSize, SquareSize));
        ignoreKKey = false;
    }

    [STAThread]
    static void Main()
    {
        Application.EnableVisualStyles();
        Application.SetCompatibleTextRenderingDefault(false);
        Application.Run(new Form1());
    }
}
```