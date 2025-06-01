# Igaz-Hamis
- **`I`** A Document View architektúrában amikor a dokumentum megváltozik, a nézet megkapja a változást jelző függvény
paraméterében a megváltozott adatot.
- **`I`**  Az adathozzéférési réteg (Data Access Layer) a két és háromrétegű architektúrának is része.
- **`H`**  A Separation of Concerns elv egyik előnye, hogy támogatja a párhuzamos adatfeldolgozást.

# Kifejtős
Eseményvezérelt programozás és grafikus megjelenítés.
a) Definíálja a .NET UserControl fogalmát! Milyen két fontos szerepe van a fejlesztés során? (3p)
```
• A vezérlőelem maga is egy űrlap, tartalmazhat vezérlőelemeket: 
tipikusan együtt előforduló vezérlőelemek összekötése
• Tervezési időben vizuálisan elkészíthetjük összetett vezérlőelemeinket, 
pont úgy, ahogy egy formot is „összekattintanánk”.
```

b) Mikor készítsünk saját UserControl-t? Két cél:
> Újrafelhasználás
> Összetett felhasználói felület modularizálásának eszköze!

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
 
    }
}
```
### 2020 2. Vizsga
Készítsen egy Kitten nevű osztályt kisgicát reprezentál. A kiscicát meg lehet simogatni (Stroke művelet) és meg lehet etetni (Feed művelet). A Stroke művelet a kisica boldogságához 3, a Feed 4 egységgel járul hozzá. Amennyiben egy simogatás során a cica boldogsága meghaladja a 12-t, a kisica dorombolni kezd, amit a Purr nevű eseménnyel jelez, és paraméterben átadja a cica aktuális boldogságszámát.

A cica aktuális boldogságszáma a Count tulajdonsággal legyen lekérdezhető.

Adja meg a Kitten osztály teljes C# nyelvű forráskódját és egy pár soros példaprogramot, mely létrehoz egy példányt belőle, feliratkozik az eseményére, és annak minden kiváltódásakor kiírja a cica boldogságszámát a konzolra. A megvalósítás során nem használhatja a .NET keretrendszer beépített eseménytípusait.

A megoldását egy .cs kiterjesztésű mellékletben adja be.

```cs
using System;

public class Kitten
{
    private int happiness;

    public int Count
    {
        get { return happiness; }
        private set { happiness = value; }
    }

    public delegate void PurrEventHandler(int currentHappiness);

    public event PurrEventHandler Purr;

    public Kitten()
    {
        happiness = 0;
    }

    public void Stroke()
    {
        happiness += 3;
        if (happiness > 12)
        {
            if (Purr != null)
            {
                Purr(happiness);
            }
        }
    }

    public void Feed()
    {
        happiness += 4;
    }
}

public class Program
{
    public static void Main(string[] args)
    {
        Kitten kitten = new Kitten();

        kitten.Purr += (currentHappiness) =>
        {
            Console.WriteLine($"A cica dorombol! Aktuális boldogságszám: {currentHappiness}");
        };

        Console.WriteLine($"Kezdeti boldogság: {kitten.Count}");

        kitten.Feed();
       
        kitten.Stroke(); // Boldogság 4+3=7 (nincs dorombolás)
    }
}
```

### 2020 3. Vizsga
Készítsen egy `NumberStore` nevű osztályt, mely egy egész érték tárolására szolgál! Az osztály egy int típusú, val nevű tagváltozóban egy számot tárol. A tagváltozó értéke egy Value nevű tulajdonságon (property) keresztül kérdezhető le és állítható be. A NumberStore osztály ezen kívül publikál még egy eseményt, mely akkor váltódik ki, amikor a val változóba 0 (nulla) érték kerül beállításra, és paraméterben átadja, hogy addig összesen hányszor került 0 érték beállításra (beleszámítva az aktuális esetet is). Az esemény ne váltódjon ki, ha a korábbi érték 0 volt.

Adja meg a NumberStore osztály teljes C# nyelvű forráskódját és egy pár soros példaprogramot, mely létrehoz egy példányt belőle, feliratkozik az eseményére, és annak minden kiváltódásakor kiírja az addigi 0 beállítások számát. A megvalósítás során nem használhatja a .NET keretrendszer beépített eseménytípusait.
```cs
public class NumberStore
    {
        public delegate void SetToZeroDelegate(int n);
        public event SetToZeroDelegate onSetToZero;

        private int setToZeroCount = 0;
        private int val;
        public int Val {
            get { return val; }
		    set 
		    {
			    if(value == 0 && val != 0) 
			    {
				    onSetToZero?.Invoke(++setToZeroCount);
                }

                val = value;
		    }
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

### 2018
```cs
namespace vizsga1
{
    public delegate void CourseChangingDelegate(string name, int numberOfCourse);

    class Course
    {
        List<string> list = new List<string>();
        public event CourseChangingDelegate CourseChanged;

        public void Register(string name)
        {
            list.Add(name);
            if (CourseChanged != null)
            {
                CourseChanged(name, StudentCount);
            }
        }

        public int StudentCount
        {
            get
            {
                return list.Count;
            }
        }
    }

    class Program
    {
        public static void Main(string[] args)
        {
            Course course = new Course();
            course.CourseChanged += WriteCourse;
            course.Register("Janos");
            course.Register("Ferenc");
            course.Register("Adam");
            Console.ReadKey();
        }

        public static void WriteCourse(string name, int numberOfCourse)
        {
            Console.WriteLine(name);
        }
    }
}
```

## Eseményvezérelt
### 2020 2. Vizsga
Eseményvezérelt programozás és grafikus megjelenítés

Írjon az alábbi követelményeknek megfelelő C# nyelvű Windows Forms alapú alkalmazást!

Az alkalmazás a 300, 300 koordinátán jelenítsen meg egy zöld színű kitöltött 50 pixel oldalhosszúságú négyzetet. A négyzetet a kurzorbillentyűkkel lehessen az négy irányba léptetni: a jobbra nyíl 50 pixellel jobbra lépteti a négyzetet, a balra nyíl balra, stb. A léptetés nem azonnal, hanem fokozatos: a négyzet 1 másodperc alatt fokozatosan, állandó sebességgel mozogjon át az új helyére egy lépés során. Ha a felhasználó a léptetés közben nyom meg egy kurzorbillentyűt, azt hagyja figyelmen kívül. A léptetés mind a négy irányba valósítsa meg. Tíz lépés után a négyzet színe változzon meg pirosra.

Az alkalmazás a 100, 100 koordinátán jelenítse meg az aktuális egérkoordinátákat.

Segítség

A kurzorbillentyűk virtuális billentyűkódjai: Keys.Up, Keys.Down, Keys.Left, Keys.Right
Az egér mozgatásakor MouseMove esemény váltódik ki, mely rendelkezik egy MouseEventArgs paraméterrel. MouseEventArgs paraméter az X és Y tulajdonságokban tartalmazza az egér aktuális koordinátáit.
A feladatban esetlegesen szereplő intervallum(ok) esetében szabadon választ hat inkluzív és exkluzív megközelítést.
Megkötések

Csak a megoldáshoz szorosan hozzátartozó kódrészeket adja meg.
Csak időzítő alapú megoldás fogadható el.
Gondoskodjon valamennyi szükséges esemény kódból történő beregisztrálásáról, a felhasznált Timer objektum kódból történő létrehozásáról és felparaméterezéséről (vagyis azt nem feltételezheti, hogy a Visual Studio felületén drag&droppal behúzásra kerül).
A megoldását egy .cs kiterjesztésű mellékletben adja be.
```cs
using System;
using System.Drawing;
using System.Windows.Forms;

public class Form1 : Form
{
    private const int SquareSize = 50;
    private const int StepDistance = 50;
    private const int AnimationDurationMs = 1000;
    private const int AnimationIntervalMs = 10;
    private const int StepsToRed = 10;

    private Rectangle squareRect;
    private Brush squareColor = Brushes.Green;
    private int stepCount = 0;

    private Timer animationTimer;
    private Point targetLocation;
    private Point startLocation;
    private int animationStepsRemaining;
    private int totalAnimationSteps;
    private bool isAnimating = false;

    public Form1()
    {
        this.Text = "Négyzet mozgató és egérkövető";
        this.Size = new Size(800, 600);
        this.DoubleBuffered = true;
        this.SetStyle(ControlStyles.AllPaintingInWmPaint | ControlStyles.UserPaint | ControlStyles.OptimizedDoubleBuffer, true);
        this.UpdateStyles();

        squareRect = new Rectangle(300, 300, SquareSize, SquareSize);

        this.Paint += Form1_Paint;
        this.KeyDown += Form1_KeyDown;
        this.MouseMove += Form1_MouseMove;

        animationTimer = new Timer();
        animationTimer.Interval = AnimationIntervalMs;
        animationTimer.Tick += AnimationTimer_Tick;
        animationTimer.Stop();
    }

    private void Form1_Paint(object sender, PaintEventArgs e)
    {
        Graphics g = e.Graphics;
        g.FillRectangle(squareColor, squareRect);

        string mouseCoordsText = $"Egér koordináták: X={Cursor.Position.X - this.Location.X - 8}, Y={Cursor.Position.Y - this.Location.Y - 30}";
        g.DrawString(mouseCoordsText, SystemFonts.DefaultFont, Brushes.Black, 100, 100);
    }

    private void Form1_KeyDown(object sender, KeyEventArgs e)
    {
        if (isAnimating) return;

        Point newTargetLocation = squareRect.Location;
        bool keyHandled = true;

        switch (e.KeyCode)
        {
            case Keys.Up:
                newTargetLocation.Y -= StepDistance;
                break;
            case Keys.Down:
                newTargetLocation.Y += StepDistance;
                break;
            case Keys.Left:
                newTargetLocation.X -= StepDistance;
                break;
            case Keys.Right:
                newTargetLocation.X += StepDistance;
                break;
            default:
                keyHandled = false;
                break;
        }

        if (keyHandled)
        {
            StartAnimation(newTargetLocation);
        }
    }

    private void Form1_MouseMove(object sender, MouseEventArgs e)
    {
        this.Invalidate(new Rectangle(100, 100, 200, 20));
    }

    private void StartAnimation(Point newTarget)
    {
        startLocation = squareRect.Location;
        targetLocation = newTarget;
        totalAnimationSteps = AnimationDurationMs / AnimationIntervalMs;
        animationStepsRemaining = totalAnimationSteps;
        isAnimating = true;
        animationTimer.Start();
    }

    private void AnimationTimer_Tick(object sender, EventArgs e)
    {
        if (animationStepsRemaining > 0)
        {
            double progress = (double)(totalAnimationSteps - animationStepsRemaining) / totalAnimationSteps;

            int currentX = (int)(startLocation.X + (targetLocation.X - startLocation.X) * progress);
            int currentY = (int)(startLocation.Y + (targetLocation.Y - startLocation.Y) * progress);

            squareRect.Location = new Point(currentX, currentY);
            this.Invalidate(squareRect);
            animationStepsRemaining--;
        }
        else
        {
            animationTimer.Stop();
            squareRect.Location = targetLocation;
            isAnimating = false;
            this.Invalidate(squareRect);

            stepCount++;
            if (stepCount >= StepsToRed)
            {
                squareColor = Brushes.Red;
                this.Invalidate(squareRect);
            }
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
partial class Form2 : Form
    {
        private bool showRect = false;
        private bool rectDrawn = false;
        private bool reacted = false;
        private DateTime rectShownAt;
        private DateTime reactedAt;

        public Form2()
        {
            KeyDown += keyInteractionHandler;
            MouseDown += mouseInteractionHandler;
            System.Windows.Forms.Timer t = new System.Windows.Forms.Timer();
            t.Interval = new Random().Next(7000);
            t.Tick += showRectFn;
            t.Start();

            InitializeComponent();
        }

        private void showRectFn(object? sender, EventArgs e)
        {
            if (showRect) return;
            showRect = true;
            Invalidate();
        }

        private void keyInteractionHandler(object? sender, KeyEventArgs e)
        {
            if (!rectDrawn || reacted || e.KeyCode != Keys.X) return;
            reacted = true;
            reactedAt = DateTime.Now;
            Invalidate();
        }

        private void mouseInteractionHandler(object? sender, MouseEventArgs e)
        {
            if (!rectDrawn || reacted) return;
            reacted = true;
            reactedAt = DateTime.Now;
            Invalidate();
        }

        protected override void OnPaint(PaintEventArgs e)
        {
            if (!showRect) return;

            Pen p = new Pen(Color.Red);
            p.Width = 2;
            e.Graphics.DrawRectangle(p, 200, 200, 100, 100);

            if (!rectDrawn)
            {
                rectDrawn = true;
                rectShownAt = DateTime.Now;
            }

            if (reacted)
            {
                String str = (reactedAt - rectShownAt).ToString();
                SolidBrush b = new SolidBrush(Color.Black);
                e.Graphics.DrawString(str, Font, b, 100, 100);
            }
        }
    }
```


## Szálkezelés
## 2025 zh
Készítsen az alábbiaknak megfelelő C# nyelvű konzul alkalmazást.

Az alkalmazás fő szála (ez maga a Main függvényt hívó szál) először indítson el egy Generatort, egy Monitor alkalmazást.

A Generator szál az indulását követően végtelen ciklusban dolgozik. Minden ciklusiterációban generál egy véletlen számot 0 és 50 között, ezt egy közös változóban "átadja" a fő szál számára, majd vár fél másodpercet.

A fő szál a két munkaszál indítását követően egy ciklusban dolgozik. Minden iterációban bevárja, hogy a Generator szál adatot küldjön neki a közös változóban (a várakozásnál hatékony megoldásra törekedjen, kerülje az aktív, valamint a felesleges várakozást), és a kapott adatot a "Data arrived: " sztringhez fűzve kiírja a kimenetre. A fő szál 8 adat fogadását és kiírását követően fejezze be a futását. Azzal a valószínűtlön esettel nem kell foglalkoznia, amikor fő szál esetleg nem áll még készen az adat fogadására, amikor a Generator adatot küld neki.

A Monitor szál feladata a Generator szál által generált adatok ellenőrzése. Ezt egy végtelen ciklusban teszi. Minden iterációban vár 0 és 3 másodperc között véletlenszerű ideig, majd végrehajtja az ellenőrzést, mely két lépésből áll:

1.  Kiírja az "Analyzing value" szöveget, hozzáfűzve a Generator által generált utolsó számot (ami a közös változóban van)
2.  Vár 10 ezredmásodpercet

Lényeges, hogy amíg az ellenőrzés tart (fenti két lépés), addig a Generator nem generálhat új számot a közös változóba ("megzavarhatná" a monitort).

Lényeges, hogy amikor a fő szál befejezi a futását, az alkalmazás a lehető leghamarabb fejezze be a futását (ezt a lehető legegyszerűbb technikával oldja meg).

A feladatban szereplő intervallumok esetében szabadon választhat inkluzív és exkluzív megközelítést.

Segítség: Véletlen számok generálásához a Random.Shared.Next(maximum_érték) művelet használható.

```cs
using System;
using System.Threading;

class Program
{
    static int sharedValue;
    static readonly object lockObject = new object();
    static bool running = true;

    static void Main()
    {
        Thread generatorThread = new Thread(Generator);
        Thread monitorThread = new Thread(Monitor);
        
        generatorThread.Start();
        monitorThread.Start();

        for (int i = 0; i < 8; i++)
        {
            int value;
            lock (lockObject)
            {
                Monitor.Wait(lockObject);
                value = sharedValue;
            }
            Console.WriteLine($"Data arrived: {value}");
        }

        running = false;
    }

    static void Generator()
    {
        while (running)
        {
            lock (lockObject)
            {
                sharedValue = Random.Shared.Next(0, 51);
                Monitor.Pulse(lockObject);
            }
            Thread.Sleep(500);
        }
    }

    static void Monitor()
    {
        while (running)
        {
            Thread.Sleep(Random.Shared.Next(0, 3001));
            
            lock (lockObject)
            {
                Console.WriteLine($"Analyzing value {sharedValue}");
                Thread.Sleep(10);
            }
        }
    }
}
```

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
Többszálú alkalmazások

Készítsen az alábbiaknak megfelelő C# nyelvű konzol alkalmazást! Ennek során a lehető legegyszerűbb kódszerkezetre törekedjen (lehetőleg egy, esetleg két osztály, minimális számú saját függvény bevezetésével).

Az alkalmazás fő szála (ez maga a Main függvényt hívó szál) először egy listába rakjon be 50 darab 0..50 közötti véletlen számot, majd indítson el két munkaszálat. A munkaszálak indítását követően írják ki a "Felkészültem" szöveget. Miután mindkét munkaszál kiírta ezt a szöveget (de csak azután!) a fő szál írja ki a "Mindenki felkészült" szöveget.

A két munkaszál feladata hogy a fő szál által előállított listában levő elemek átlagát "közös erőfeszítéssel", párhuzamosan futva kiszámolják. Ezt úgy oldják meg, hogy mindaddig, amíg a lista ki nem ürül, folyamatosan kiolvassák és eltávolítják a lista utolsó elemét, és ezt hozzáadják egy közös összeghez. Az alábbi kódrészlet (feltéve, hogy a numbers egy List<int> objektum) kiolvasása és eltávolítja a lista utolsó elemét, ezt a kódrészletet felhasználhatja a megoldás során:

int last = numbers[numbers.Count - 1];
numbers.RemoveAt(numbers.Count - 1);

A munkaszálak, miután végeztek, fejezzék be a futásukat. Miután a munkaszálak befejezték a futásukat (miután kiléptek!), a fő szál írja ki az átlagot (közös összeg double-re castolva osztva a kezdeti elemszám).

A megoldásában a várakozások esetén hatékony megoldásra törekedjen, kerülje az aktív, valamint a felesleges várakozásokat.

A feladatban szereplő esetleges intervallumok esetében szabadon választhat inkluzív és exkluzív megközelítést.

Segítség: Véletlen egész számok generálásához egy Random osztálybeli objektumot kell létrehozni (ezt csak egyszer), és Next(maximum_érték) művelettel az egyes számokat generálni.

A megoldását egy .cs kiterjesztésű mellékletben adja be.

```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;

public class Program
{
    private static List<int> numbers = new List<int>();
    private static long totalSum = 0;
    private static int initialCount;
    private static object listLock = new object();
    private static CountdownEvent readySignal = new CountdownEvent(2);

    public static void Main(string[] args)
    {
        Random random = new Random();
        for (int i = 0; i < 50; i++)
        {
            numbers.Add(random.Next(51)); // 0..50 közötti számok
        }
        initialCount = numbers.Count;

        Thread worker1 = new Thread(WorkerTask);
        Thread worker2 = new Thread(WorkerTask);

        worker1.Start();
        worker2.Start();

        Console.WriteLine("Felkészültem");

        readySignal.Wait();

        Console.WriteLine("Mindenki felkészült");

        worker1.Join();
        worker2.Join();

        double average = (double)totalSum / initialCount;
        Console.WriteLine($"A listaelemek átlaga: {average:F2}");
    }

    private static void WorkerTask()
    {
        long workerLocalSum = 0;
        int value;

        readySignal.Signal();

        while (true)
        {
            lock (listLock)
            {
                if (numbers.Count > 0)
                {
                    value = numbers[numbers.Count - 1];
                    numbers.RemoveAt(numbers.Count - 1);
                }
                else
                {
                    break;
                }
            }
            workerLocalSum += value;
        }

        Interlocked.Add(ref totalSum, workerLocalSum);
    }
}
```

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
public class q3
    {
        private object syncObject = new object();
        private List<int> list = new List<int>();
        private int commonValue = 0;
        private ManualResetEvent onWorker1Ready = new ManualResetEvent(false);
        private ManualResetEvent onWorker2Ready = new ManualResetEvent(false);
        public q3()
        {
            Random r = new Random();
            for (int i = 0; i < 500; i++)
            {
                list.Add(r.Next(8));
            }
            Thread t1 = new Thread(worker1Thread);
            Thread t2 = new Thread(worker2Thread);

            t1.Start();
            t2.Start();

            onWorker1Ready.WaitOne();
            onWorker2Ready.WaitOne();

            Console.WriteLine("Mindenki felkészült");

            t1.Join();
            t2.Join();

            Console.WriteLine($"Átlag: {((double)commonValue) / 50}");
        }

        private void worker1Thread()
        {
            Console.WriteLine("Felkészültem");
            onWorker1Ready.Set();

            while (true)
            {
                lock (syncObject)
                {
                    if (list.Count == 0) break;
                    int last = list[list.Count - 1];
                    list.RemoveAt(list.Count - 1);
                    commonValue += last * last;
                }
            }
        }
        private void worker2Thread()
        {
            Console.WriteLine("Felkészültem");
            onWorker2Ready.Set();

            while (true) 
            {
                lock (syncObject)
                {
                    if (list.Count == 0) break;
                    int last = list[list.Count - 1];
                    list.RemoveAt(list.Count - 1);
                    commonValue += last;
                }
            }
        }
    }
```

### 2018
```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;

class Processor
{
    static List<int> values = new List<int>();
    private static AutoResetEvent wh = new AutoResetEvent(false);

    static void Main(string[] args)
    {
        Thread t = new Thread(WorkerFunction);
        t.Start();

        values.Add(5);
        wh.Set();

        t.Join();
        Console.ReadKey();
    }

    static void WorkerFunction()
    {
        wh.WaitOne();
        int n = values.ElementAt(0);
        values.RemoveAt(0);
        Console.WriteLine(n);
    }

    static int GetCount()
    {
        object syncObject = new object();
        lock (syncObject)
        {
            return values.Count;
        }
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

### 2020 2.vizsga
Tervezési minták

Készítsen az alábbi specifikációhoz UML osztálydiagramot! Alkalmazza a tanult tervezési mintákat, ahol szükséges! Nevezze a tervezés során felhasznált tervezési mintákat, és röviden térjen ki rá, megoldásában mely osztályok felelnek meg a minta egyes szereplőinek. Döntéseit, ahol szükséges, rövid szöveges indoklással egészítse ki! Törekedjen rá, hogy a modell minél kifejezőbb legyen! Ahol szükséges, a tervezési minták szempontjából lényeges műveleteknél adjon meg pszeudokódot! A feladatra egyes részén csak akkor adható pont, ha a megfelelő tervezési minta a megoldásban alkalmazásra kerül. A feladatot olvassa végig, mielőtt hozzákezd a megoldáshoz!

A megoldását papíron rajzolja le, majd szkennelje be/fényképezze le és mellékelje. Valamennyi széles körben használt kép formátum és pdf is elfogadott.

A Byton egy újgenerációs kínai elektromos önvezető autó, a feladatunk a navigációs szoftver elkészítése. Adott a start és a cél koordinátája: ezek alapján történik az útvonaltervezés és maga a navigáció.

Az adott start és cél koordinátákra többféle útvonaltervező algoritmust alkalmazhatunk, amelyek visszaadnak egy kiszámított útvonalat, ami koordinátákat tartalmaz. Jelenleg a gyors és a gazdaságos tervezés támogatott, de ezek pontos belső működésével kapcsolatban nincsenek további információink (nem kell modellezni).
A navigálásnál két opció van: szimuláció vagy a valódi navigáció. Mindkét navigáció egy adott útvonalat kap, amin dolgozik. Lehetőség van a navigációt léptetni, vagy egyben lefuttatni.
A cégnél szeretnénk használni az előző két opción túl a Tesla navigációt is, de sajnos az ottani navigációs szoftver stringként kódolt GPS koordinátapárok listáját várja bemenetként, nem útvonalat. Fontos kiemelni, hogy a Tesla navigáció egy külső könyvtár formájában áll rendelkezésre, annak forráskódján nem lehet módosítani: jelen formájában szükséges megoldani az általunk készített kódba illesztést.

A Bytonnak kiemelten fontos, hogy a tervezett szoftver minél könnyebben kiterjeszthető legyen!

**`Startegy Adapter Factory method`**
![image](https://github.com/user-attachments/assets/83721b21-688c-4316-97d0-95b742ec58ca)

### **1. Strategy Pattern (Stratégia minta)**  
**Hol használom?**  
- **Útvonaltervező algoritmusoknál** (`FastRoutePlanner`, `EconomicRoutePlanner`).  
- A `NavigationSystem` nem tudja, hogy épp melyik algoritmus fut, csak a `RoutePlanner` interfészt használja.  

**Miért jó itt?**  
- Ha új algoritmust (pl. `ScenicRoutePlanner`) akarunk hozzáadni, csak egy új osztályt kell írni, a rendszer többi része nem változik.  

---

### **2. Adapter Pattern (Adapter minta)**  
**Hol használom?**  
- **Tesla külső könyvtár integrálásánál** (`TeslaNavigationAdapter`).  
- A Tesla `String`-ként várja az útvonalat, mi viszont `Route` objektummal dolgozunk.  

**Miért jó itt?**  
- Átalakítja a mi `Route`-unkat Tesla-formátumra, így a külső könyvtár **illeszkedik a saját rendszerünkbe** anélkül, hogy módosítanunk kellene rajta.  

---

### **3. Factory Method Pattern (Gyártó metódus minta)**  
**Hol használom?**  
- **Navigációs módok és útvonaltervezők létrehozásánál** (pl. `SimulationNavigation`, `RealNavigation`, `TeslaNavigationAdapter`).  
- Példányosítást külön metódus (vagy osztály) kezeli.  

**Miért jó itt?**  
- Ha új navigációs módot (pl. `AugmentedRealityNavigation`) adunk hozzá, csak a gyártó metódust kell bővíteni, ahol döntünk, melyik implementáció jön létre.  

---

### **Összefoglaló táblázat**  
| Tervezési minta  | Felhasználás                                                          | Példa                          |  
|------------------|-----------------------------------------------------------------------|--------------------------------|  
| **Strategy**     | Útvonaltervezés (különböző algoritmusok)                              | `FastRoutePlanner` vs. `EconomicRoutePlanner` |  
| **Adapter**      | Külső komponens (Tesla) illesztése                                    | `TeslaNavigationAdapter`       |  
| **Factory Method** | Objektumok (pl. navigációs módok) dinamikus létrehozása              | `NavigationModeFactory.create("tesla")` |  

**Gyakorlatban:**  
- A `NavigationSystem` **stratégiaként** használ egy `RoutePlanner`-t.  
- Ha Teslát akarunk, az **adapteren** keresztül kapcsolódik.  
- A **gyártó metódus** pedig eldönti, hogy épp melyik navigációs mód (`Simulation`, `Real`, `Tesla`) indul el.  

Így a rendszer **rugalmas, karbantartható, és könnyen bővíthető** új algoritmusokkal vagy külső szolgáltatásokkal. 🛠️🚗

### 2020 3.vizsga
Tervezési minták

Készítsen az alábbi specifikációhoz UML osztálydiagramot! Alkalmazza a Singleton tervezési mintát, ahol szükséges! Nevezze a tervezés során felhasznált tervezési mintákat és röviden térjen ki rá, megoldásában mely osztályok felelnek meg a minták egyes szereplőinek, Döntéseit ahol szükséges, rövid szöveges indoklással magyarázza. Törekedjen rá, hogy a modell minél kifejezőbb legyen! Ahol szükséges, a tervezési minták szempontjából lényeges műveleteknél adjon meg pszeudokódot! A feladatra egyes részén csak akkor adható pont, ha a megfelelő tervezési minta a megvalósításban is felhasználásra kerül. A feladatot olvassa végig, mielőtt hozzákezd a megoldáshoz! A megoldását papíron vázolja le, majd szkennelje be/fényképezze le és mellékelje. Valamennyi szépen körbemasszált kép formátum és pdf is elfogadott.

Egy fájlkezelő alkalmazás megvalósítását prototípusát tervezzük. Az alkalmazásnak támogatnia kell a könyvtárhierarchia memóriabeli reprezentálását: a könyvtárak tartalmazhatnak fájlokat és további alkönyvtárakat is. A fájlok vonatkozásában a fájl nevét és méretét kell nyilvántartani, a könyvtáraknál nevét. Az alkalmazás tervezésénél fontos szempont, hogy a név és a méret egységes formában legyen lekérdezhető a fájlokra és könyvtárakra vonatkozóan. A könyvtárak nem tárolhatnak méretet, hiszen azt mindig le kell kérdezni a frissen ki kell számolni (a könyvtárak esetében a méret a könyvtárakban és az alkönyvtárakban elhelyezkedő fájlt (valamennyi fájlt) méretének összegét adja vissza).

A fájlkezelő alkalmazásban lehetőség van adott könyvtár/fájl felvételére vagy eltávolítására. Ezek a műveletek a könyvtárhoz kerülnek bevezetésre. Az egyes könyvtárak változásairól (amikor fájlt vagy alkönyvtárat vesznek fel bele, vagy törölnek belőle) a fájlkezelő alkalmazás felületénél jelenítenek meg információt a felhasználó számára. Jelenleg két szekrényből álló, melyek folyamatosan értesülnek egy könyvtár változásairól egy hierarchikus nézetet és egy statisztikai nézetet. A hierarchikus nézet a könyvtárban lévő fájlok és könyvtárak nevét jeleníti meg, a statisztikai nézet pedig a könyvtár tartalmának méretét mutatja. Nem használhat C# eseményeket a megvalósítás során! Ügyeljen arra, hogy minél egységesebb legyen az új típusú nézeteket az alkalmazásba!
![image](https://github.com/user-attachments/assets/544844df-94c7-460c-958b-e577a49546bd)

### **1. Composite minta (Összetett minta)**
#### **Szereplők:**
- **Component (Komponens):**  
  `FileSystemElement` (absztrakt osztály)  
  *Definiálja az egységes interfészt minden elemre (fájlokra és könyvtárakra).*

- **Leaf (Levél):**  
  `File` (konkrét fájl implementáció)  
  *A hierarchia legkisebb elemei, nem tartalmaznak más komponenseket.*

- **Composite (Összetett elem):**  
  `Directory` (könyvtár)  
  *Tartalmazhat más `FileSystemElement`-eket (fájlokat vagy alkönyvtárakat).*

#### **Alkalmazás:**
- **Egységes kezelés:**  
  A `FileSystemElement` biztosítja a közös műveleteket (`getName()`, `getSize()`), így a klienseknek nem kell különbséget tenniük fájl és könyvtár között.  
  ```java
  FileSystemElement file = new File("document.txt", 100);
  FileSystemElement folder = new Directory("Downloads");
  System.out.println(file.getName());  // "document.txt"
  System.out.println(folder.getSize()); // Méret rekurzívan számolva
  ```

- **Rekurzív méretszámítás:**  
  A `Directory` a `getSize()` metódusban végigmegy az összes gyermekén és összegzi a méreteket.  
  ```java
  // Pszeudokód Directory osztályban:
  public int getSize() {
      int totalSize = 0;
      for (FileSystemElement child : children) {
          totalSize += child.getSize(); // Rekurzív hívás
      }
      return totalSize;
  }
  ```

#### **Előnyök:**
- Új fájl- vagy könyvtártípusok hozzáadása nem befolyásolja a meglévő kódot.  
- A kliensek egyszerűen kezelhetik a hierarchiát anélkül, hogy ismernék a belső szerkezetet.

---

### **2. Observer minta (Megfigyelő minta)**
#### **Szereplők:**
- **Subject (Alany):**  
  `FileSystem` (Singleton osztály)  
  *Tartja nyilván az observer-eket és értesíti őket változásokról.*

- **Observer (Megfigyelő):**  
  `View` (interfész)  
  *Definiálja az `update()` metódust, amit a nézetek implementálnak.*

- **ConcreteObservers (Konkrét megfigyelők):**  
  `HierarchicalView`, `StatisticalView`  
  *Reagálnak a változásokra (pl. frissítik a megjelenítést).*

#### **Alkalmazás:**
- **Értesítés változásról:**  
  Amikor egy könyvtárhoz új elemet adnak (`addChild()`), a `FileSystem` értesíti a nézeteket:  
  ```java
  // Pszeudokód Directory osztályban:
  public void addChild(FileSystemElement element) {
      children.add(element);
      FileSystem.getInstance().notifyObservers(this); // "this" = a módosított könyvtár
  }
  ```

- **Nézetek frissítése:**  
  Minden nézet saját logika szerint jeleníti meg az adatokat:  
  - `HierarchicalView`: Könyvtárszerkezetet mutat (fák szerkezete).  
  - `StatisticalView`: Összméretet és statisztikákat számol.  

#### **Előnyök:**
- A nézetek függetlenek a fájlrendszer implementációjától.  
- Új nézetek (pl. `GraphicalView`) hozzáadhatóak anélkül, hogy módosítani kellene a `FileSystem`-t.  

---

### **3. Singleton minta (Egyke minta)**
#### **Szereplők:**
- **Singleton:**  
  `FileSystem` osztály  
  *Csak egy példány létezhet belőle az alkalmazásban.*

#### **Alkalmazás:**
- **Példányosítás szabályozása:**  
  A konstruktor privát, és a `getInstance()` biztosítja az egyetlen példányt:  
  ```java
  public class FileSystem {
      private static FileSystem instance;
      private FileSystem() {} // Privát konstruktor

      public static FileSystem getInstance() {
          if (instance == null) {
              instance = new FileSystem();
          }
          return instance;
      }
  }
  ```
#### **Indoklás:**
- A fájlrendszer központi kezeléséhez elengedhetetlen, hogy ne legyen több példány (pl. konzisztens adatokért).  
- Könnyen hozzáférhető bárhonnan az alkalmazásban.  

---

### **Összefoglaló táblázat**
| Tervezési minta | Feladat                                            | Kulcsosztályok                          |
|----------------|---------------------------------------------------|----------------------------------------|
| **Composite**  | Fájl-könyvtár hierarchia kezelése                | `FileSystemElement`, `File`, `Directory` |
| **Observer**   | Nézetek automatikus frissítése változás esetén    | `FileSystem`, `View`, `HierarchicalView` |
| **Singleton**  | Egyetlen fájlrendszer-példány biztosítása        | `FileSystem` (privát konstruktorral)    |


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
