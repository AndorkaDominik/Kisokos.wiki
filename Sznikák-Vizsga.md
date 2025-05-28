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
### 2020 1. Vizsga



### 2020 2. Vizsga

### 2020 3. Vizsga
Készítsen egy `NumberStore` nevű osztályt, mely egy egész érték tárolására szolgál! Az osztály egy int típusú, val nevű tagváltozóban egy számot tárol. A tagváltozó értéke egy Value nevű tulajdonságon (property) keresztül kérdezhető le és állítható be. A NumberStore osztály ezen kívül publikál még egy eseményt, mely akkor váltódik ki, amikor a val változóba 0 (nulla) érték kerül beállításra, és paraméterben átadja, hogy addig összesen hányszor került 0 érték beállításra (beleszámítva az aktuális esetet is). Az esemény ne váltódjon ki, ha a korábbi érték 0 volt.

Adja meg a NumberStore osztály teljes C# nyelvű forráskódját és egy pár soros példaprogramot, mely létrehoz egy példányt belőle, feliratkozik az eseményére, és annak minden kiváltódásakor kiírja az addigi 0 beállítások számát. A megvalósítás során nem használhatja a .NET keretrendszer beépített eseménytípusait.
```cs
using System;

public class NumberStore
{
    private int val;
    private int zeroSetCount = 0;

    public delegate void ZeroValueSetEventHandler(int currentZeroCount);

    public event ZeroValueSetEventHandler ZeroValueSet;

    public int Value
    {
        get { return val; }
        set
        {
            int oldValue = val;
            val = value;

            if (val == 0)
            {
                if (oldValue != 0)
                {
                    zeroSetCount++;
                    if (ZeroValueSet != null)
                    {
                        ZeroValueSet(zeroSetCount);
                    }
                }
            }
        }
    }

    public NumberStore()
    {
        val = 0;
        zeroSetCount = 1; // Kezdeti 0 érték miatt, ha az esemény nem várt lenne a konstruktorban
                          // Ha csak a *beállításkor* kell számolni, akkor 0 marad,
                          // és az első 0 beállításkor lesz 1.
                          // A feladat szerint "összesen hányszor került 0 érték beállításra",
                          // ez impliciten az inicializációra is vonatkozhat.
                          // De az "esemény ne váltódjon ki, ha a korábbi érték 0 volt" miatt
                          // valószínűleg csak a property setteren keresztül történő beállításokra.
                          // Így a konstruktorban 0-val inicializáljuk.
    }
}

public class Program
{
    public static void Main(string[] args)
    {
        NumberStore store = new NumberStore();

        store.ZeroValueSet += (count) =>
        {
            Console.WriteLine($"A nulla érték beállítása megtörtént. Eddigi 0 beállítások száma: {count}");
        };

        Console.WriteLine($"Kezdeti érték: {store.Value}");

        store.Value = 10;
        Console.WriteLine($"Érték beállítva: {store.Value}");

        store.Value = 0; // Esemény kiváltva, count: 1
        Console.WriteLine($"Érték beállítva: {store.Value}");

        store.Value = 5;
        Console.WriteLine($"Érték beállítva: {store.Value}");

        store.Value = 0; // Esemény kiváltva, count: 2
        Console.WriteLine($"Érték beállítva: {store.Value}");

        store.Value = 0; // Nem váltódik ki esemény, mert az előző is 0 volt
        Console.WriteLine($"Érték beállítva: {store.Value}");

        store.Value = 100;
        Console.WriteLine($"Érték beállítva: {store.Value}");

        store.Value = 0; // Esemény kiváltva, count: 3
        Console.WriteLine($"Érték beállítva: {store.Value}");

        Console.ReadKey();
    }
}
```


### Unknown
```cs
public delegate void SpeedlsLimited(int n);

class SpeedLimiter
{
	public event SpeedlsLimited SL;
	private int speed = 0;
	private static int speedLimit = 90;
	
	public int Speed
	{
		get 
		{
			return speed;
		}
		set
		{
			if(value > speedLimit)
			{
			    speed = speedLimit;
				SL(value);
			}
			else
			    speed = value;
		}
	}
}

class Program
{
	static void Main(string[] args)
	{
		SpeedLimiter s = new SpeedLimiter();
		s.SL += eventHandler;
		s.Speed = 70;
		s.Speed = 30;
		s.Speed = 120;
		Console.ReadKey();
	}
	
	static void eventHandler(int n)
	{
		Console.WriteLine($"{n}");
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

## Eseményvezérelt
### 2020 1. Vizsga

### 2020 2. Vizsga

### 2020 3. Vizsga
Eseményvezérelt programozás és grafikus megjelenítés

Írjon az alábbi követelményeknek megfelelő C# nyelvű Windows Forms alapú alkalmazást!

A feladat egy kör rajzolására és két mérő alkalmazás elkészítése:

Indulás után véletlenszerű (0-7 másodperc között) jelenítsen meg egy 2 pixel vastag, kék színű vonallal rajzolt kitöltetlen 100 pixel oldalhosszúságú négyzetet az 100, 100 koordinátán.
Ezt követően arra számítunk, hogy a felhasználó lenyomja az „x” billentyűt vagy lenyomja a valamelyik egérgombot.
Amint a felhasználó lenyomta a billentyűt „x”, vagy lenyomta az egérrel, az alkalmazás írja ki az ablak 100, 100 pozíciójában a négyzet megjelenése és a billentyűlenyomás/egérkattintás között eltelt időt tizedes formában. A szöveg megjelenítését rajzolással oldja meg, nem használhat hozzá vezérlőt (pl. Label-t)!
Segítség

Az aktuális idő lekérdezéséhez a DateTime.Now használható, ami egy DateTime típusú objektumot ad vissza. Két DateTime objektum különbségének meghatározására ki kell vonni egymásból két DateTime objektumot. A szokásos TimeSpan objektumot kapja eredményül.
Egy új véletlen szám generálásához new Random().Next(maximum_érték) alkalmazható.
Az egér lenyomásakor a MouseDown esemény váltódik ki, mely rendelkezik egy MouseEventArgs paraméterrel. A MouseEventArgs paraméter az X és Y tulajdonságokban tartalmazza az egér aktuális koordinátáit.
A feladatban esetlegesen szereplő intervallum(ok) esetén szabadon választhat inkluzív és exkluzív megközelítést.
Megkötések

Csak a megoldáshoz szorosan hozzátartozó kódrészleteket adja meg.
Csak időzítő alapú megoldás fogadható el.
Gondoskodjon valamennyi szükséges esemény kódból történő beregisztrálásáról.
Gondoskodjon a felhasznált Timer objektum kódból történő létrehozásáról és felparaméterezéséről. Vagyis azt nem feltételezheti, hogy a Visual Studio felületén drag&droppal behúzásra kerül.
A megoldását egy .cs kiterjesztésű mellékletben adja be.
```cs
using System;
using System.Drawing;
using System.Windows.Forms;

public class Form1 : Form
{
    private const int SquareSize = 100;
    private const int LineWidth = 2;
    private const int FixedSquareX = 100; // A feladat szerint a négyzet az 100, 100 koordinátán
    private const int FixedSquareY = 100; // jelenjen meg indulás után
    private const int TextDisplayX = 100;
    private const int TextDisplayY = 100;

    private Rectangle squareRect;
    private DateTime squareDisplayTime;
    private Timer initialDisplayTimer;
    private bool measurementActive = false;
    private TimeSpan elapsedTime;
    private Random random = new Random();

    public Form1()
    {
        this.Text = "Időmérő alkalmazás";
        this.Size = new Size(800, 600);
        this.DoubleBuffered = true;

        this.Paint += Form1_Paint;
        this.KeyDown += Form1_KeyDown;
        this.MouseDown += Form1_MouseDown;

        initialDisplayTimer = new Timer();
        initialDisplayTimer.Tick += InitialDisplayTimer_Tick;
        initialDisplayTimer.Stop();

        StartInitialDisplayTimer();
    }

    private void StartInitialDisplayTimer()
    {
        int randomInterval = random.Next(0, 7001); // 0-7 másodperc között, milliszekundumban
        initialDisplayTimer.Interval = randomInterval;
        initialDisplayTimer.Start();
    }

    private void InitialDisplayTimer_Tick(object sender, EventArgs e)
    {
        initialDisplayTimer.Stop();
        squareRect = new Rectangle(FixedSquareX, FixedSquareY, SquareSize, SquareSize);
        squareDisplayTime = DateTime.Now;
        measurementActive = true;
        this.Invalidate();
    }

    private void Form1_Paint(object sender, PaintEventArgs e)
    {
        Graphics g = e.Graphics;

        if (squareRect != Rectangle.Empty)
        {
            using (Pen bluePen = new Pen(Color.Blue, LineWidth))
            {
                g.DrawRectangle(bluePen, squareRect);
            }
        }

        if (!measurementActive && elapsedTime != TimeSpan.Zero)
        {
            string timeText = $"Eltelt idő: {elapsedTime.TotalSeconds:F2} másodperc";
            g.DrawString(timeText, SystemFonts.DefaultFont, Brushes.Black, TextDisplayX, TextDisplayY + SquareSize + 10);
        }
    }

    private void Form1_KeyDown(object sender, KeyEventArgs e)
    {
        if (measurementActive && (e.KeyCode == Keys.X))
        {
            RecordTimeAndDisplay();
        }
    }

    private void Form1_MouseDown(object sender, MouseEventArgs e)
    {
        if (measurementActive)
        {
            RecordTimeAndDisplay();
        }
    }

    private void RecordTimeAndDisplay()
    {
        if (measurementActive)
        {
            elapsedTime = DateTime.Now - squareDisplayTime;
            measurementActive = false;
            this.Invalidate(new Rectangle(TextDisplayX, TextDisplayY + SquareSize, 300, 50)); // Csak a szöveg területét érvénytelenítjük
        }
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


## Szálkezelés
### 2022
3. Szálkezelés - Írjon az alábbiaknak megfelelő C# nyelvű konzol alkalmazást. (20p)

Az alkalmazás fő szála (ez maga a Main függvényt hívó szál) indítson el két azonos módon viselkedő (lásd következő pont) munkaszálat.

Egy munkaszál az indítás után egy ciklusban generáljon véletlen számokat 0...100 között, és ezeket írja bele egy közös stack (típusa Stack) gyűjteménybe a Push művelet felhasználásával. A munkaszál a ciklusból akkor lépjen ki és fejezze be a futását, amikor a generált véletlen szám értéke 99.

A fő szál a munkaszálak indítása után egy ciklusban folyamatosan olvassa ki a munkaszálak által a közös stackbe írt véletlen számokat (Pop művelet) és ezeket írja ki a konzolra. Tartsa szem előtt, hogy ekkor a munkaszálak még futhatnak! A fő szál munkaszálak által stackbe írt számokat a lehető leghamarabb írja ki (hatékony megoldásra törekedjen, kerülje az aktív, valamint a felesleges várakozásokat)! Azt, hogy a stack üres-e, a Count property/tulajdonság segítségével tudja ellenőrizni.

A fő szál akkor fejezze be az adatok feldolgozását, amikor a munkaszálak kiléptek és a stack már kiürült. Némiképp kevesebb pontszámért olyan megoldást is választhat, mely nem gondoskodik arról, hogy a munkaszálak kilépését követően a stackben levő adatok feldolgozásra kerüljenek.

A feladatban szereplő intervallumok esetén szabadon választhat inkluzív és exkluzív megközelítést.
Segítség: Véletlen egész számok generálásához egy Random osztálybeli objektumot kell létrehozni (ezt csak egyszer), és a Next(maximum_érték) művelettel az egyes számokat generálni.

```cs
using System;
using System.Collections.Generic;
using System.Threading;

public class Program
{
    private static Stack<int> sharedStack = new Stack<int>();
    private static object stackLock = new object();
    private static Random random = new Random();
    private static int activeWorkerThreads = 0;

    public static void Main(string[] args)
    {
        Console.WriteLine("Main thread started. Starting worker threads...");

        Interlocked.Increment(ref activeWorkerThreads);
        Thread worker1 = new Thread(WorkerThreadMethod);
        worker1.Start();

        Interlocked.Increment(ref activeWorkerThreads);
        Thread worker2 = new Thread(WorkerThreadMethod);
        worker2.Start();

        while (true)
        {
            int number = -1;
            bool popped = false;

            lock (stackLock)
            {
                if (sharedStack.Count > 0)
                {
                    number = sharedStack.Pop();
                    popped = true;
                }
                else if (activeWorkerThreads == 0)
                {
                    break;
                }
            }

            if (popped)
            {
                Console.WriteLine($"Main thread read: {number}");
            }
            else
            {
                Thread.Sleep(10);
            }
        }

        Console.WriteLine("Main thread finished processing.");
    }

    private static void WorkerThreadMethod()
    {
        Console.WriteLine($"Worker thread {Thread.CurrentThread.ManagedThreadId} started.");
        
        while (true)
        {
            int generatedNumber;
            lock (random)
            {
                generatedNumber = random.Next(0, 101);
            }

            lock (stackLock)
            {
                sharedStack.Push(generatedNumber);
                Monitor.Pulse(stackLock);
            }

            if (generatedNumber == 99)
            {
                break;
            }

            Thread.Sleep(1);
        }

        Interlocked.Decrement(ref activeWorkerThreads);
        lock (stackLock)
        {
            Monitor.Pulse(stackLock);
        }
        Console.WriteLine($"Worker thread {Thread.CurrentThread.ManagedThreadId} finished.");
    }
}
```
### 2020 1.vizsga

### 2020 2.vizsga

### 2020 3.vizsga
Többszálú alkalmazások

Készítsen az alábbi követelményeknek megfelelő C# nyelvű konzol alkalmazást! Ennek során a lehető legegyszerűbb kódszerkezetre törekedjen (lehetőleg egy, esetleg két osztály, minimális számú saját függvény bevezetésével).

Az alkalmazás fő szála (ez maga a Main függvényt hívó szál) először egy listába rakjon be 500 darab 0..8 közötti véletlen számot, majd indítson el két munkaszálat. A munkaszálak indítását követően írják ki a "Felkészültem" szöveget. Miután mindkét munkaszál kiírta ezt a szöveget (de csak azután!) a fő szál írja ki a "Mindenki kész" szöveget.

A két munkaszál feladata hogy a fő szál által előállított listában levő elemeket négyzetösszeggel, párhuzamosan futva kiszámolják. Ezt úgy oldják meg, hogy mindaddig, amíg a lista ki nem ürül, folyamatosan kiolvassák és eltávolítják a lista utolsó elemét, és ennek négyzetét hozzáadják az addigi közös négyzetösszeghez. Az alábbi kódrészlet (feltéve, hogy a numbers egy List<int> objektum) kiolvasása és eltávolítja a lista utolsó elemét, ezt felhasználhatja a megoldás során:

int last = numbers[numbers.Count - 1];
numbers.RemoveAt(numbers.Count - 1);

A munkaszálak, miután végeztek, fejezzék be a futásukat. Miután a munkaszálak befejezték a futásukat (miután kiléptek!), a fő szál írja ki az eredményt.

A megoldásában a várakozások esetén hatékony megoldásra törekedjen, kerülje az aktív, valamint a felesleges várakozásokat.

A feladatban szereplő esetleges intervallumok esetében szabadon választhat inkluzív és exkluzív megközelítést.

Segítség: Véletlen egész számok generálásához egy Random osztálybeli objektumot kell létrehozni (ezt csak egyszer), és Next(maximum_érték) művelettel az egyes számokat generálni.

A megoldását egy .cs kiterjesztésű mellékletben adja be.
```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Collections.Concurrent;

public class Program
{
    private static ConcurrentBag<int> numbers = new ConcurrentBag<int>();
    private static long totalSquareSum = 0;
    private static CountdownEvent readySignal = new CountdownEvent(2);
    private static int activeWorkers = 0;

    public static void Main(string[] args)
    {
        Random random = new Random();
        for (int i = 0; i < 500; i++)
        {
            numbers.Add(random.Next(9)); // 0..8 közötti számok
        }

        Thread worker1 = new Thread(WorkerTask);
        Thread worker2 = new Thread(WorkerTask);

        Interlocked.Increment(ref activeWorkers);
        Interlocked.Increment(ref activeWorkers);

        worker1.Start();
        worker2.Start();

        Console.WriteLine("Felkészültem");

        readySignal.Wait();

        Console.WriteLine("Mindenki kész");

        worker1.Join();
        worker2.Join();

        Console.WriteLine($"Végső négyzetösszeg: {Interlocked.Read(ref totalSquareSum)}");
    }

    private static void WorkerTask()
    {
        long workerSquareSum = 0;
        int value;

        readySignal.Signal();
        
        while (numbers.TryTake(out value))
        {
            workerSquareSum += (long)value * value;
        }

        Interlocked.Add(ref totalSquareSum, workerSquareSum);
        Interlocked.Decrement(ref activeWorkers);
    }
}
```

## Tervezési minták
### 2022
4. Tervezési minták (20p)

Jellemezze röviden az "Adapter" tervezési mintát, annak object adapter variánsát! Mire ad megoldást a "Adapter" tervezési minta? Mutassa be általánosságában vagy a minta egy alkalmazásán keresztül (elég az egyik) a minta működését! Ezen belül rajzolja fel a minta osztálydiagramját, valamint röviden adja meg a mintában szereplő osztályok szerepét! Az osztálydiagramon a minta működésének szempontjából kritikus metódusok esetében pszeudokódot is adjon meg!

```
Az Adapter tervezési minta (design pattern) célja, hogy összeegyeztethetetlen interfészeket 
működésképesen összekapcsoljon, azaz egy meglévő osztály interfészét úgy alakítja át, 
hogy az egy másik elvárt interfész szerint használható legyen.

🔧 Mire ad megoldást az Adapter minta?
Gyakran előfordul, hogy egy meglévő osztály (például egy régi könyvtár) funkcionalitása 
hasznos lenne, de annak interfésze nem kompatibilis az új rendszerrel. Az Adapter minta 
lehetővé teszi, hogy ezt a régi osztályt változtatás nélkül integráljuk az új rendszerbe.

🧩 Object Adapter variáns
Az object adapter a meglévő osztály egy példányát (objektumát) használja, nem örökléssel
adaptál, hanem kompozícióval. Ez rugalmasabb, mert lehetővé teszi többféle célosztály 
adaptálását, és futásidőben is cserélhető a célobjektum.

📘 Példa: Média lejátszó adapter
Cél:
Van egy új lejátszó rendszer, ami MediaPlayer interfészt használ, de egy régi könyvtár 
AdvancedMediaPlayer interfésszel működik. Adapterrel össze lehet őket hangolni.

      +-------------------+
      |    MediaPlayer    |<-------------------+
      +-------------------+                    |
      | +play(audioType, fileName): void       |
      +-------------------+                    |
                      ▲                        |
                      |                        |
              +------------------+             |
              | AudioPlayer      |             |
              +------------------+             |
              | +play(audioType, fileName):void|             +------------------------+
              +------------------+             |             | AdvancedMediaPlayer    |
                                               |             +------------------------+
                                               |             | +playVlc(file): void   |
                                               |             | +playMp4(file): void   |
                                               |             +------------------------+
                                               |                         ▲
                                               |                         |
                                     +-------------------+     +---------------------+
                                     | MediaAdapter      |     | VlcPlayer           |
                                     +-------------------+     +---------------------+
                                     | - advancedPlayer  |     | +playVlc(file): void|
                                     +-------------------+     +---------------------+
                                     | +play(audioType, file): void                 |
                                     +-------------------+                         |
                                                                                   |
                                                                          +---------------------+
                                                                          | Mp4Player           |
                                                                          +---------------------+
                                                                          | +playMp4(file): void|
                                                                          +---------------------+
```

### 2020 3.vizsga
Tervezési minták

Készítsen az alábbi specifikációhoz UML osztálydiagramot! Alkalmazza a Singleton tervezési mintát, ahol szükséges! Nevezze a tervezés során felhasznált tervezési mintákat és röviden térjen ki rá, megoldásában mely osztályok felelnek meg a minták egyes szereplőinek, Döntéseit ahol szükséges, rövid szöveges indoklással magyarázza. Törekedjen rá, hogy a modell minél kifejezőbb legyen! Ahol szükséges, a tervezési minták szempontjából lényeges műveleteknél adjon meg pszeudokódot! A feladatra egyes részén csak akkor adható pont, ha a megfelelő tervezési minta a megvalósításban is felhasználásra kerül. A feladatot olvassa végig, mielőtt hozzákezd a megoldáshoz! A megoldását papíron vázolja le, majd szkennelje be/fényképezze le és mellékelje. Valamennyi szépen körbemasszált kép formátum és pdf is elfogadott.

Egy fájlkezelő alkalmazás megvalósítását prototípusát tervezzük. Az alkalmazásnak támogatnia kell a könyvtárhierarchia memóriabeli reprezentálását: a könyvtárak tartalmazhatnak fájlokat és további alkönyvtárakat is. A fájlok vonatkozásában a fájl nevét és méretét kell nyilvántartani, a könyvtáraknál nevét. Az alkalmazás tervezésénél fontos szempont, hogy a név és a méret egységes formában legyen lekérdezhető a fájlokra és könyvtárakra vonatkozóan. A könyvtárak nem tárolhatnak méretet, hiszen azt mindig le kell kérdezni a frissen ki kell számolni (a könyvtárak esetében a méret a könyvtárakban és az alkönyvtárakban elhelyezkedő fájlt (valamennyi fájlt) méretének összegét adja vissza).

A fájlkezelő alkalmazásban lehetőség van adott könyvtár/fájl felvételére vagy eltávolítására. Ezek a műveletek a könyvtárhoz kerülnek bevezetésre. Az egyes könyvtárak változásairól (amikor fájlt vagy alkönyvtárat vesznek fel bele, vagy törölnek belőle) a fájlkezelő alkalmazás felületénél jelenítenek meg információt a felhasználó számára. Jelenleg két szekrényből álló, melyek folyamatosan értesülnek egy könyvtár változásairól egy hierarchikus nézetet és egy statisztikai nézetet. A hierarchikus nézet a könyvtárban lévő fájlok és könyvtárak nevét jeleníti meg, a statisztikai nézet pedig a könyvtár tartalmának méretét mutatja. Nem használhat C# eseményeket a megvalósítás során! Ügyeljen arra, hogy minél egységesebb legyen az új típusú nézeteket az alkalmazásba!

```
1. Composite minta
Cél: Lehetővé teszi, hogy fájlok és könyvtárak egységesen kezelhetők legyenek, mint Component objektumok.

Component: FileSystemElement (absztrakt osztály vagy interfész, pl. getName(), getSize())

Leaf: File (tárol nevet és méretet)

Composite: Directory (tartalmaz fájlokat vagy könyvtárakat, add(), remove())

2. Observer minta
Cél: A nézetek automatikus értesítése, ha egy könyvtár változik.

Subject: Directory (regisztrálja és értesíti a nézeteket)

Observer: View (absztrakt), HierarchyView, StatisticsView

3. Singleton minta
Cél: Csak egyetlen példány legyen az alkalmazás fájlkezelőjéből.

Singleton: FileManager (kezeli a fájlrendszert, példányosítása privát konstruktorral és getInstance() metódussal)

          <<abstract>>
       +--------------------+
       | FileSystemElement  |
       +--------------------+
       | +getName(): String |
       | +getSize(): int    |
       +--------------------+
              ▲      ▲
              |      |
  +-----------+      +-------------+
  |                            |   |
+---------+         +----------------------+
|  File   |         |     Directory        |
+---------+         +----------------------+
| - name  |         | - name               |
| - size  |         | - children[]         |
+---------+         | - observers[]        |
| +getSize()        +----------------------+
| +getName()        | +add(FileSystemElem) |
+---------+         | +remove(elem)        |
                    | +getSize()           |
                    | +notifyObservers()   |
                    +----------------------+
                              |
                              v
                  <<abstract>> View
                          /     \
                         /       \
                        v         v
               HierarchyView  StatisticsView

              Singleton:
              +-----------------+
              |  FileManager    |
              +-----------------+
              | - instance      |
              | +getInstance()  |
              +-----------------+

```

## Imsc
### 2022
IMSc (opcionális)

Amennyiben a feladatot megoldja, tegyen egy csillagot a dolgozat fejlécébe az „IMSc pont” cella mellé!

Írjon egy, a következő követelményeknek megfelelő aszinkron függvényt C# nyelven:

A bemenete egy szövegfájl útvonala, és visszaadja, hogy hány darab 'a' karakter van a fájlban.
A megvalósítás során használja fel a .NET File.ReadAllTextAsync aszinkron statikus műveletet, mely bemenete egy szövegfájl útvonala, „kimenete” pedig a fájl tartalma string formában (ezen művelet visszatérési típusa nem string, hanem a .NET aszinkron függvények konvenciójának megfelelő olyan típus, mely egy string típusú eredményt szolgáltat).
A megvalósítás során a modern .NET platform eszköztárára és mechanizmusaira építsen, ill. kövesse a kapcsolódó ajánlásokat.
Azt feltételezheti, hogy a feldolgozandó fájlok rövidek, csak a fájl I/O korlátoz (a CPU nem), vagyis a karakterek megszámolása nagyon gyorsan megtörténik (a karakterek számolását nem kell külön threadpool szálon végeznie).

```cs
using System;
using System.IO;
using System.Linq;
using System.Threading.Tasks;

public class FileProcessor
{
    public static async Task<int> CountOccurrencesOfAAsync(string filePath)
    {
        string content = await File.ReadAllTextAsync(filePath);
        return content.Count(c => c == 'a' || c == 'A');
    }

    public static async Task Main(string[] args)
    {
        string testFilePath = "testfile.txt";

        await File.WriteAllTextAsync(testFilePath, "Ez egy teszt szöveg, amelyben sok a karakter van, és nagy A is.");

        int aCount = await CountOccurrencesOfAAsync(testFilePath);
        Console.WriteLine($"A 'a' és 'A' karakterek száma a fájlban: {aCount}");

        await File.WriteAllTextAsync(testFilePath, "Nincs 'a' itt.");
        aCount = await CountOccurrencesOfAAsync(testFilePath);
        Console.WriteLine($"A 'a' és 'A' karakterek száma a fájlban: {aCount}");

        try
        {
            await CountOccurrencesOfAAsync("nonexistentfile.txt");
        }
        catch (FileNotFoundException)
        {
            Console.WriteLine("Hiba: A fájl nem található.");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Váratlan hiba: {ex.Message}");
        }
    }
}
```