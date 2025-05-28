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