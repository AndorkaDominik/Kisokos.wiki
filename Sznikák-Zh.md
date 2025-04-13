# 2023
## Teszt
### 1. Func (2p) AI
> Adott az alábbi függvény, mutasson tetszőleges (de egyszerű) példát a függvény meghívására, melynek során lambda kifejezést használjon: `void Process(Func<int, string> func) { ... }`
```cs
public class Program
{
    public static void Process(Func<int, string> func)
    {
        
        Console.WriteLine($"A lambda kifejezés eredménye: {func(10)}");
    }

    public static void Main(string[] args)
    {
        Process(x => $"{x * x}");
    }
}

egyszerűbb:
public class Program
{
    public static void Process(Func<int, string> func)
    {
        string result = func(10);
        Console.WriteLine($"A lambda kifejezés eredménye: {result}");
    }

    public static void Main(string[] args)
    {
        Process(x => $"A szám kétszerese: {x * 2}");
    }
}

// Ai
public class Program
{
    public static void Process(Func<int, string> func)
    {
        // A függvény belsejében a 'func' paraméter egy olyan delegált,
        // amely egy int-et vár bemenetként és egy string-et ad vissza.
        // Itt csak meghívjuk a delegáltat egy példa értékkel és kiírjuk az eredményt.
        string result = func(10);
        Console.WriteLine($"A lambda kifejezés eredménye: {result}");
    }

    public static void Main(string[] args)
    {
        // Példa a Process függvény meghívására lambda kifejezéssel:
        Process(x => $"A szám kétszerese: {x * 2}");

        // Egy másik példa:
        Process(y =>
        {
            if (y > 5)
            {
                return "Nagyobb, mint öt";
            }
            else
            {
                return "Nem nagyobb, mint öt";
            }
        });
    }
}
```

***


### 2. Igaz vagy hamis (10p) 10/10

*  **`I`** .NET-hez lehet NuGet csomagok formájában kiegészítő könyvtárakat letölteni.
* **`I`** A C# kódból a fordítás során - amikor a szerelvény létrejön - köztes kód keletkezik, vagyis a szerelvények köztes (IL) kódot tartalmaznak.
* **`I`** A DLL hell probléma elkerülésének egyik módja, ha az alkalmazás által használt dll-eket nem egy központi helyre, hanem az alkalmazás mappájába telepítjük (privát telepítés).
* **`H`** .NET nem támogatja a (managed) C++ nyelvet.
* **`H`** .NET Framework alapú konzol alkalmazások Linuxon is futnak.

---

### 3. Windows Forms 
> Egy Windows Forms alapú alkalmazásban a célunk egy olyan testreszabott, újrafelhasználható szövegdoboz vezérlő bevezetése, mely automatikusan speciális háttérszínnel jelzi, ha egy érvényes számnév gépet be a felhasználó. Mit használna ehhez? (2p) AI

* ✅ **UserControl származtatás**
* ☐ ReusableControl
* ☐ Form
* ☐ ColorTextbox
* ☐ Control származtatás
* ✅ **Textbox származtatás**
* ☐ Panel
* ☐ ColorTextbox
* ☐ Component származtatás

**Magyarázat:** A legmegfelelőbb megoldás egy meglévő `TextBox` vezérlőből származtatni egy új vezérlőt (`Textbox származtatás`), vagy egy üres `UserControl`ból kiindulva beágyazni egy `TextBox`ot és hozzáadni a szükséges logikát (`UserControl származtatás`). A `ColorTextbox` egy konkrét, nem általánosítható megoldás lenne. A `Form`, `Panel` és `Component` nem a megfelelő alaptípusok egy szövegdoboz vezérlőhöz. A `Control származtatás` túl általános, a `TextBox` a specifikusabb és jobb kiindulási pont.

***

### 4. Nem felügyelt erőforrások
> Mely fogalmak, nyelvi elemek hozhatók összefüggésbe költséges, nem felügyelt erőforrások életciklus menedzsmentjével kapcsolatban .NET környezetben? > Jelölje meg a helyes válaszokat, akárhány helyes válasz lehet! (2p) AI

* ☐ delete
* ✅ **IDisposable**
* ☐ INativeResource
* ☐ IDeletable
* ☐ destruktor
* ☐ NativeCollect
* ✅ **Dispose**
* ✅ **using**

**Magyarázat:** A nem felügyelt erőforrások (pl. fájlkezelők, hálózati kapcsolatok, COM objektumok) explicit felszabadítást igényelnek. A .NET-ben erre az `IDisposable` interfész és annak `Dispose()` metódusa szolgál. A `using` utasítás egy kényelmes módja az `IDisposable` interfészt implementáló objektumok automatikus felszabadítására. A destruktorok (.NET-ben finálizálók) is szerepet játszhatnak, de nem determinisztikus a futásuk, ezért az `IDisposable` a preferált mechanizmus. A `delete` és `IDeletable` nem standard .NET fogalmak. Az `INativeResource` nem egy általánosan használt interfésznév. A `NativeCollect` nem létezik a .NET erőforrás-kezelésében.

***

### 5. Igaz vagy hamis (10p) 8 pont ai nélkül

* **`H`** .NET környezetben két folyamat közötti kölcsönös kizárás a `lock` utasítással megvalósítható.
* **`H -> AI`** Ha adott két objektum, és ezekre a `lock` utasítással eltérő sorrendben szerez zárat két szál, nem alakulhat ki holtpont.
* **`I`** .NET környezetben egy folyamat a kilépéskor bevárja az összes előtér szálat.
* **`I`** Amikor egy `AutoResetEvent` objektum jelzett lesz, a rá várakozó szálak közül csak egy szál futhat tovább.
* **`I`** Egy 32 bites szám típusú változónak történő egyszerű értékadás .NET környezetben atomi.

**Magyarázat:**
* A `lock` utasítás szálak közötti szinkronizációra szolgál ugyanazon a folyamaton belül, nem folyamatok között. Folyamatok közötti szinkronizációhoz más mechanizmusok szükségesek (pl. mutex).
* Holtpont kialakulhat, ha a szálak eltérő sorrendben próbálnak zárolni erőforrásokat (ebben az esetben a két objektumot).
* A .NET folyamat a kilépéskor csak az előtér szálakat várja be. A háttér szálak azonnal leállnak.
* Az `AutoResetEvent` valóban úgy működik, hogy a jelzés után csak egy várakozó szál ébred fel.
* Az egyszerű értékadás primitív típusokhoz (mint az `int`, ami 32 bites) általában atomi művelet a .NET-ben, ami azt jelenti, hogy nem szakítható meg más szálak által.

***
### 6. .NET szerelvények

a) Adja meg szóban, mit kell tenni az „A” szerelvényben/projektben, hogy az „A”-ban definiált típusokat a „B” szerelvényben/projektben használni lehessen.

**Válasz:** Az „A” szerelvényre **referenciát kell hozzáadni** a „B” szerelvény/projekt függőségeihez.

b) Adott egy .NET szerelvény, mely a szemantikus verziózást követi a kiadások során. Karikázza be a helyes verziószámot az alábbi számjegyben azt a számjegyet, melyet akkor kell növelni, ha olyan verziót adunk ki a szerelvényből, melynél a kompatibilitási szándék megvolt, csak bővült funkciókban: 2.**3**.0.0

**Válasz:** A **3**-as számjegyet kell növelni (a másodlagos verziószám).

7. .NET környezetben egy kiszolgáló oldali alkalmazást készítünk, melynek egyidőben nagyszámú kliens kiszolgálása (egy-egy kliens kiszolgálása rövid ideig tart). Adja meg annak a .NET fogalomnak/eszköznek a maximum egy-két szóval, amit ilyen esetben a legcélszerűbb használni a kliensek hatékony párhuzamos kiszolgálása érdekében.

**Válasz:** **Aszinkron műveletek** vagy **Async-Await** vagy **Task-ok**. (Bármelyik egy-két szavas megnevezés elfogadható.)
***
## Nagy Feladatok
### 1. Modern nyelvi eszközök
> Készítsen egy Area nevű osztályt, mellyel területeket lehet reprezentálni. Az osztály egy double típusú, Terulet nevű változóban tárolja a területet. A tagváltozó értéke egy SquareMeter nevű tulajdonságon (property) keresztül kérdezhető le és állítható be (írásnál kisebb érték esetén dobjon kivételt!).
> Az osztály ezen felül tartalmaz egy SuspiciousValueSet eseményt (C# event). Az esemény akkor váljon ki, amikor a SquareMeter-nek 10.000-nél nagyobb érték kerül megadásra, és paraméterként adja át a SquareMeter új értékét.
> Adja meg az Area osztály teljes C# forráskódját és egy pár soros példaprogramot, mely létrehoz egy példányt belőle, feliratkozik a SuspiciousValueSet eseményre, és az esemény bekövetkezésekor kiírja a konzolra, hogy mennyivel változik a terület. A megvalósítás során nem használhatja a .NET beépített eseménytípusait (EventHandler, Func, Action és hasonlók)! A megoldást külön lapon adja meg!

```cs
using System;

public delegate void SuspiciousValueSetEventHandler(Area sender, double newValue);

public class Area
{
    private double _terulet;

    public event SuspiciousValueSetEventHandler SuspiciousValueSet;

    public double Terulet
    {
        get { return _terulet; }
        set
        {
            if (value > 10000)
            {
                if (SuspiciousValueSet != null)
                {
                    SuspiciousValueSet(this, value);
                }
            }
            _terulet = value;
        }
    }

    public Area(double kezdoTerulet)
    {
        Terulet = kezdoTerulet;
    }
}

public class Program
{
    public static void Main(string[] args)
    {
        Area a = new Area(500);

        // Feliratkozás a SuspiciousValueSet eseményre egy névtelen metódussal
        a.SuspiciousValueSet += delegate (Area sender, double newValue)
        {
            Console.WriteLine($"Figyelmeztetés: A terület értéke túllépte a 10000-et! Új érték: {newValue}");
            Console.WriteLine($"A terület megváltozott {newValue - sender.Terulet} értékkel.");
        };

        Console.WriteLine($"Kezdeti terület: {a.Terulet}");

        a.Terulet = 12000; // Kiváltja az eseményt
        Console.WriteLine($"Aktuális terület: {a.Terulet}");

        a.Terulet = 9000; // Nem váltja ki az eseményt
        Console.WriteLine($"Aktuális terület: {a.Terulet}");

        a.Terulet = 15000; // Újra kiváltja az eseményt
        Console.WriteLine($"Aktuális terület: {a.Terulet}");
    }
}
``` 

### 2. Windows Forms alapú alkalmazást
Írjon az alábbi követelményeknek megfelelő C# nyelvű Windows Forms alapú alkalmazást!
> * Indulás után, amikor a felhasználó először kattint valamelyik egérgombbal, akkor helyezzen el egy folytonos vonallal rajzolt kitöltetlen 20 pixel oldalhosszúságú négyzetet úgy, hogy a négyzet bal felső kattintáskori aktuális egérpozícióban legyen. A négyzet ezt követően mindaddig ebben a pozícióban marad látható, amíg 2-4 másodperc közötti véletlenszerű idő le nem telik: ekkor a négyzet helyeződjön át a 200, 200 koordinátába.
> * Amikor a felhasználó megnyomja a „C” billentyűt, a négyzet tűnjön el (ha még a négyzet megjelenítésre vár, akkor ennek semmi hatása nincs, a későbbi megjelenítésre sem).
> * Az alkalmazás az 50, 100 koordinátában a „Látható” vagy „Nem látható” szöveget jelenítse meg annak függvényében, hogy a négyzet aktuálisan látható-e. A szöveg megjelenítését rajzolással oldja meg, nem használ hozzá vezérlőt (pl. Label)!
> Segítség
> * Egy véletlen egész szám generálásához a `new Random().Next(minimum_érték, maximum_érték)` utasítás használható.
> * Az egér lenyomásakor a `MouseDown` esemény váltódik ki, mely rendelkezik egy `MouseEventArgs` koordinátákat tartalmazó paraméterrel. A `MouseEventArgs` paraméternek tartalmazza az egér kattintáskori X és Y tulajdonságban tartalmazza az egér koordinátáit.
> * A feladatban szereplő intervallum(ok) esetében szabadon választhat inkluzív és exkluzív megközelítést.
> Megkötések
> * Csak a megköveteléshez szorosan hozzátartozó kódrészeket adja meg.
> * Csak időzítő alapú megoldás fogadható el.
> * Gondoskodjon valamennyi szükséges esemény kódjában történő beregisztrálásról.
> * Gondoskodjon a felhasznált Timer objektum kódjában történő létrehozásáról és felparaméterezéséről. Vagyis azt nem feltételezheti, hogy a Visual Studio felületén drag and drop behúzásra kerül.
> * A megoldást alább, a feladatlapon adja meg (illetve új lapon folytathatja, de azt jelezze a feladatlapon, ha külön lapot is használ).

```cs
using System;
using System.Drawing;
using System.Windows.Forms;

public class MainForm : Form
{
    private Point squareLocation;
    private bool squareVisible = false;
    private bool firstClick = true;
    private Timer timer;
    private Random random = new Random();

    public MainForm()
    {
        this.Text = "Négyzet Rajzoló";
        this.Size = new Size(600, 400);
        this.BackColor = Color.White;
        this.MouseDown += MainForm_MouseDown;
        this.KeyDown += MainForm_KeyDown;
        this.Paint += MainForm_Paint;

        // Timer létrehozása és konfigurálása
        timer = new Timer();
        timer.Tick += Timer_Tick;
        timer.Interval = 3000; // Kezdeti érték, a tényleges intervallum a kattintáskor lesz beállítva
        timer.Enabled = false;
    }

    private void MainForm_MouseDown(object sender, MouseEventArgs e)
    {
        if (firstClick)
        {
            squareLocation = new Point(e.X, e.Y);
            squareVisible = true;
            firstClick = false;

            // Véletlenszerű idő beállítása a timerhez
            timer.Interval = random.Next(2000, 4001);
            timer.Enabled = true;

            Invalidate(); // Újrarajzolás kérése
        }
    }

    private void MainForm_KeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.C)
        {
            squareVisible = false;
            Invalidate(); // Újrarajzolás kérése
        }
    }

    private void MainForm_Paint(object sender, PaintEventArgs e)
    {
        using (Graphics g = e.Graphics)
        using (Pen pen = new Pen(Color.Black))
        using (SolidBrush brush = new SolidBrush(Color.Black))
        {
            if (squareVisible)
            {
                g.DrawRectangle(pen, squareLocation.X, squareLocation.Y, 20, 20);
            }

            string visibilityText = squareVisible ? "Látható" : "Nem látható";
            g.DrawString(visibilityText, Font, brush, 50, 100);
        }
    }

    private void Timer_Tick(object sender, EventArgs e)
    {
        squareLocation = new Point(200, 200);
        timer.Enabled = false;
        Invalidate(); // Újrarajzolás kérése az új pozícióban
    }

    [STAThread]
    static void Main()
    {
        Application.EnableVisualStyles();
        Application.SetCompatibleTextRenderingDefault(false);
        Application.Run(new MainForm());
    }
}
```

### 3. Szálkezelés (23p) AI
> Készítsen az alábbiaknak megfelelő C# nyelvű konzol alkalmazást.
> Az alkalmazás fő szála először indítson el két szálat, várjon 2,5 másodpercet, majd indítsa el a versenyt (a verseny leírását lásd alább). A sorrend fontos!
> A két szál először várjon a verseny elindítására (a várakozásnál hatékony megoldást törekedjen, kerülje az aktív, valamint a felesleges várakozást). Miután a fő szál elindítja a versenyt, a két szál egy „közös”, kezdőértékű számlálót tartalmazó ciklusban növeli, illetve csökkenti a számláló értékét. Minden iterációban adjon hozzá egy véletlen számot 0..12 között majd várakozzon 150 ms-ot.
> * Az első szál egy ciklusban növelje a számláló értékét. Minden iterációban adjon hozzá egy véletlen számot 0..12 között majd várakozzon 150 ms-ot.
> * A második szál egy ciklusban csökkentse a számláló értékét. Minden iterációban vonjon ki belőle egy véletlen számot 0..12 között majd várakozzon 150 ms-ot.
> Ha az első szál eléri a 30-at, vagy a második szál a -30-at, a verseny véget ér (a feltételt maguk a versenyző szálak ellenőrizzék minden iterációban). Egy szál akkor is megnyeri a versenyt, ha 0 értékű véletlen számot generál az adott iterációban. A győztes írja ki a „Győztem” szöveget a konzolra. Kulcsfontosságú, hogy csak egy győztes lehet, ezt a megoldásnak garantálnia kell! Miután kiderült, hogy van győztes, mindkét szál fejezze be a futását (ha éppen várakozik, akkor nem kell félbeszakítani, ezt ki lehet várni).
> A fő szál a szálak elindítása után várja meg (hatékony és a lehető legegyszerűbb módon), míg a versenyző szálak befejezik a futásukat, majd ezt követően írja ki a „A jó verseny volt!” szöveget a konzolra, ezután pedig fejezze be a futását.
> Segítség
> * Véletlen egész számok generálásához hozzon létre egy Random osztálybeli objektumot (ezt szálanként csak egyszer), és a Next(maximum\_érték) művelettel generáljon.
> * A feladatban szereplő intervallumok esetében a szabadon választhat inkluzív és exkluzív megközelítés!
> * A megoldást külön lapon adja meg!

### Megoldás
```cs
using System;
using System.Threading;
using System.Threading.Tasks;

public class Program
{
    private static int szamlalo = 0;
    private static Random veletlen1;
    private static Random veletlen2;
    private static bool versenyIndult = false;
    private static bool versenyVege = false;
    private static string gyoztes = null;
    private static readonly object lockObj = new object();
    private static ManualResetEvent versenyStartEvent = new ManualResetEvent(false);

    static void Main(string[] args)
    {
        veletlen1 = new Random();
        veletlen2 = new Random();

        Thread szal1 = new Thread(NöveloSzal);
        Thread szal2 = new Thread(CsökkentőSzal);

        szal1.Start();
        szal2.Start();

        Thread.Sleep(2500);
        versenyIndult = true;
        versenyStartEvent.Set(); // Verseny indításának jelzése

        Task.WaitAll(Task.Run(() => szal1.Join()), Task.Run(() => szal2.Join())); // Hatékony várakozás a szálak befejezésére

        Console.WriteLine("A jó verseny volt!");
    }

    static void NöveloSzal()
    {
        versenyStartEvent.WaitOne(); // Várakozás a verseny indulására

        while (!versenyVege)
        {
            int növekedes = veletlen1.Next(13); // 0 és 12 közötti véletlen szám
            lock (lockObj)
            {
                if (!versenyVege)
                {
                    szamlalo += növekedes;
                    Console.WriteLine($"Növelő szál: Számláló: {szamlalo}, Növekedés: {növekedes}");

                    if (növekedes == 0)
                    {
                        GyoztesHirdetes("Növelő szál");
                        versenyVege = true;
                    }
                    else if (szamlalo >= 30)
                    {
                        GyoztesHirdetes("Növelő szál");
                        versenyVege = true;
                    }
                }
            }
            Thread.Sleep(150);
        }
    }

    static void CsökkentőSzal()
    {
        versenyStartEvent.WaitOne(); // Várakozás a verseny indulására

        while (!versenyVege)
        {
            int csökkenes = veletlen2.Next(13); // 0 és 12 közötti véletlen szám
            lock (lockObj)
            {
                if (!versenyVege)
                {
                    szamlalo -= csökkenes;
                    Console.WriteLine($"Csökkentő szál: Számláló: {szamlalo}, Csökkenés: {csökkenes}");

                    if (csökkenes == 0)
                    {
                        GyoztesHirdetes("Csökkentő szál");
                        versenyVege = true;
                    }
                    else if (szamlalo <= -30)
                    {
                        GyoztesHirdetes("Csökkentő szál");
                        versenyVege = true;
                    }
                }
            }
            Thread.Sleep(150);
        }
    }

    static void GyoztesHirdetes(string nyertesSzal)
    {
        lock (lockObj)
        {
            if (gyoztes == null)
            {
                gyoztes = nyertesSzal;
                Console.WriteLine($"{gyoztes} győztem!");
            }
        }
    }
}
```

```cs
using System;
using System.Threading;

public class Szalkezeles
{
    private static readonly Random random = new Random();
    private static int kozosSzamlalo = 0;
    private static bool versenyVege = false;
    private static string gyoztes = null;
    private static readonly object lockObj = new object();
    private static EventWaitHandle versenyStartEvent = new ManualResetEvent(false);

    public static void Main(string[] args)
    {
        Console.WriteLine("A szálkezelés első feladata.");

        // Indítsuk el az első szálat
        Thread elsoSzal = new Thread(FeladatElsoSzal);
        elsoSzal.Start();

        // Indítsuk el a második szálat
        Thread masodikSzal = new Thread(FeladatMasodikSzal);
        masodikSzal.Start();

        // Várakozzunk 2,5 másodpercet (2500 milliszekundum)
        Thread.Sleep(2500);

        // Indítsuk el a versenyt (harmadik szál)
        Thread versenySzal = new Thread(Verseny);
        versenySzal.Start();

        // Jelezzük a verseny kezdetét a várakozó szálaknak
        versenyStartEvent.Set();

        // Várakozzunk, amíg mindkét előző szál befejeződik
        elsoSzal.Join();
        masodikSzal.Join();

        // Írjuk ki a verseny végét jelző üzenetet
        Console.WriteLine("A jó verseny volt!");
    }

    static void FeladatElsoSzal()
    {
        // Várakozzunk a verseny kezdetére
        versenyStartEvent.WaitOne();

        while (!versenyVege)
        {
            int veletlenSzam = random.Next(0, 13);
            int varakozasiIdo = 150;
            Thread.Sleep(varakozasiIdo);

            lock (lockObj)
            {
                if (!versenyVege)
                {
                    kozosSzamlalo += veletlenSzam;
                    Console.WriteLine($"Első szál: hozzáadott {veletlenSzam}, új számláló: {kozosSzamlalo}");

                    if (veletlenSzam == 0)
                    {
                        gyoztes = "Első szál";
                        versenyVege = true;
                        Console.WriteLine("Első szál: Győztem!");
                    }
                    else if (kozosSzamlalo >= 30)
                    {
                        gyoztes = "Első szál";
                        versenyVege = true;
                        Console.WriteLine("Első szál: Elértem a 30-at, győztem!");
                    }
                }
            }
        }
    }

    static void FeladatMasodikSzal()
    {
        // Várakozzunk a verseny kezdetére
        versenyStartEvent.WaitOne();

        while (!versenyVege)
        {
            int veletlenSzam = random.Next(0, 13);
            int varakozasiIdo = 150;
            Thread.Sleep(varakozasiIdo);

            lock (lockObj)
            {
                if (!versenyVege)
                {
                    kozosSzamlalo -= veletlenSzam;
                    Console.WriteLine($"Második szál: kivont {veletlenSzam}, új számláló: {kozosSzamlalo}");

                    if (veletlenSzam == 0)
                    {
                        gyoztes = "Második szál";
                        versenyVege = true;
                        Console.WriteLine("Második szál: Győztem!");
                    }
                    else if (kozosSzamlalo <= -30)
                    {
                        gyoztes = "Második szál";
                        versenyVege = true;
                        Console.WriteLine("Második szál: Elértem a -30-at, győztem!");
                    }
                }
            }
        }
    }

    static void Verseny()
    {
        Console.WriteLine("A verseny elkezdődött!");
        // A verseny maga nem csinál aktívan semmit, csak jelzi a kezdetét.
        // A győzelem feltételeit a két versenyző szál ellenőrzi.
    }
}
```


# 2022 Full AI
## Teszt

### Igaz-hamis
1. **`I`** .Net környezet folyamat kilépésekor bevárja az összes előtér szálat.
2. **`I`** Amikor egy AutoResetEvent objektum jelzett lesz, a rá várakozó szálak közül csak 1 futhat tovább.
3. **`H`** Egy 32 bites számmal történő egyszerű értékadás .NET környezetben mindig atomi.
4. **`H`** .NET környezetben 2 folyamat között kölcsönös kizárás a lock utasítással megvalósítható.
5. **`H`** Ha adott két objektum és ezekre a lock utasítással eltérő sorrendben szerez zárat két szál, nem alakulhat ki holtpont.
6. **`I`** .NET több nyelvet is támogat.
7. **`I`** .NET NuGet csomagok formájában lehet kiegészítő könyvtárakat letölteni.
8. **`H`** .NET Framework alapú konzol alkalmazások Linuxon is futnak.
9. **`I`** .JIT köztes kódot fordítja natív gépi kódra.
10. **`H`** A közös dll-ek egy központi mappába történő telepítésének egyik előnye, hogy így minden esetben elkerülhető dll kell probléma.

## **Kisfeladatok**

### 1) horganyzás 
> **Mit értünk horganyzás (anchor) fogalmán Windows Forms alkalmazások esetén?**
   Horganyzás (Anchor) fogalmán Windows Forms alkalmazások esetén azt értjük, hogy egy vezérlő melyik oldalához (felső, alsó, bal, jobb) vagy oldalaihoz van rögzítve a szülő konténerének a méretváltozásakor. A horgonyzás határozza meg, hogy a vezérlő mérete vagy pozíciója hogyan változik a szülő konténerének átméretezésekor.

### 2) saját vezérlő
> **Adja meg egy mondatban, Windows Forms környezetben milyen megközelítést érdemes választani egy olyan saját vezérlő készítéséhez, mely maga is több vezérlőt tartalmaz!**
   Windows Forms környezetben egy olyan saját vezérlő készítéséhez, mely maga is több vezérlőt tartalmaz, érdemes a **UserControl** megközelítést választani.

### 3) újrafelhasználható vezérlő
> **Egy Windows Forms alapú alkalmazásban a célunk egy összetett (több vezérlőből álló), újrafelhasználható vezérlő kialakítása. Mit használna ehhez?**
   Egy Windows Forms alapú alkalmazásban egy összetett (több vezérlőből álló), újrafelhasználható vezérlő kialakításához a **UserControl** vezérlőt használnám.

## Nagyfeladatok
> 1. News Server 
> News Server hírszervert reprezentál. Egy új hírt a PublicNews, a művelet kivételekkel jelzi, ha valami
> null. Adja meg a NewsServer osztály teljes C# forráskódját, amely létrehoz egy példányt, feliratkozik az
> eseményre, majd kiírja az esemény paramétereit a konzolra.
```cs
using System;
using System.Collections.Generic;

public delegate void NewNewsEventHandler(NewsServer sender, NewsEventArgs args);

public class NewsEventArgs : EventArgs
{
    public string Category { get; }
    public string Title { get; }
    public string Content { get; }
    public DateTime PublicationDate { get; }

    public NewsEventArgs(string category, string title, string content, DateTime publicationDate)
    {
        Category = category;
        Title = title;
        Content = content;
        PublicationDate = publicationDate;
    }
}

public class NewsServer
{
    private List<string> _validCategories = new List<string> { "Sport", "Politika", "Gazdaság", "Kultúra" };

    public event NewNewsEventHandler NewNewsPublished;

    public void PublicNews(string category, string title, string content)
    {
        if (string.IsNullOrEmpty(category) || string.IsNullOrEmpty(title) || string.IsNullOrEmpty(content))
        {
            throw new ArgumentNullException("A kategória, cím és tartalom nem lehet null vagy üres.");
        }

        if (!_validCategories.Contains(category, StringComparer.OrdinalIgnoreCase))
        {
            throw new ArgumentException($"Érvénytelen kategória: {category}. Elfogadott kategóriák: {string.Join(", ", _validCategories)}");
        }

        DateTime publicationDate = DateTime.Now;
        NewsEventArgs args = new NewsEventArgs(category, title, content, publicationDate);

        OnNewNewsPublished(args);
    }

    protected virtual void OnNewNewsPublished(NewsEventArgs args)
    {
        NewNewsPublished?.Invoke(this, args);
    }
}

public class Program
{
    public static void Main(string[] args)
    {
        NewsServer server = new NewsServer();

        // Feliratkozás a NewNewsPublished eseményre egy névtelen metódussal
        server.NewNewsPublished += (sender, args) =>
        {
            Console.WriteLine($"Új hír érkezett!");
            Console.WriteLine($"Kategória: {args.Category}");
            Console.WriteLine($"Cím: {args.Title}");
            Console.WriteLine($"Tartalom: {args.Content}");
            Console.WriteLine($"Közzététel dátuma: {args.PublicationDate}");
            Console.WriteLine(new string('-', 30));
        };

        try
        {
            server.PublicNews("Sport", "Izgalmas meccs eredménye", "A hazai csapat nyert 3-2-re.");
            server.PublicNews("Politika", "Új törvényjavaslat benyújtva", "A kormány új javaslatot terjesztett a parlament elé.");
            server.PublicNews("Gazdaság", "Növekedés a tőzsdén", "A vezető indexek emelkedést mutattak a nap végén.");
            server.PublicNews("Kultúra", "Bemutatták az új kiállítást", "Megnyílt a kortárs művészeti tárlat a múzeumban.");

            // Kivételt fog okozni érvénytelen kategória miatt
            // server.PublicNews("Bűnügy", "Letartóztatások a városban", "A rendőrség több embert őrizetbe vett.");

            // Kivételt fog okozni null érték miatt
            // server.PublicNews("Sport", null, "...");
        }
        catch (ArgumentNullException ex)
        {
            Console.WriteLine($"Hiba: {ex.Message}");
        }
        catch (ArgumentException ex)
        {
            Console.WriteLine($"Hiba: {ex.Message}");
        }

        Console.ReadKey();
    }
}
```

***

> ### 2. (50,50) koordináta
> Az (50,50) koordinátában zöld színű 1 pixel vastag folytonos vonallal rajzolt, kitöltetlen, 100 pixel
> oldalhosszúságú négyzet megjelenítése. “X” billentyű lenyomására a négyzet vonalának színe 10
> másodperc alatt fokozatosan menjen át kékbe! Csak időzítő (Timer) alapú megoldás elfogadható!

```cs
using System;
using System.Drawing;
using System.Windows.Forms;

public class MainForm : Form
{
    private Point squareLocation = new Point(50, 50);
    private const int squareSize = 100;
    private Color currentColor = Color.Green;
    private Color targetColor = Color.Blue;
    private Timer colorChangeTimer;
    private int totalSteps = 100; // Finomabb átmenet
    private int currentStep = 0;

    public MainForm()
    {
        this.Text = "Színváltó Négyzet";
        this.Size = new Size(300, 300);
        this.BackColor = Color.White;
        this.Paint += MainForm_Paint;
        this.KeyDown += MainForm_KeyDown;

        colorChangeTimer = new Timer();
        colorChangeTimer.Interval = 100; // 10 másodperc / 100 lépés = 100 ms lépésenként
        colorChangeTimer.Tick += ColorChangeTimer_Tick;
        colorChangeTimer.Enabled = false;
    }

    private void MainForm_Paint(object sender, PaintEventArgs e)
    {
        using (Graphics g = e.Graphics)
        using (Pen pen = new Pen(currentColor, 1))
        {
            g.DrawRectangle(pen, squareLocation.X, squareLocation.Y, squareSize, squareSize);
        }
    }

    private void MainForm_KeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.X && !colorChangeTimer.Enabled)
        {
            colorChangeTimer.Enabled = true;
            currentStep = 0;
        }
    }

    private void ColorChangeTimer_Tick(object sender, EventArgs e)
    {
        currentStep++;
        if (currentStep <= totalSteps)
        {
            float progress = (float)currentStep / totalSteps;
            int red = (int)(currentColor.R + (targetColor.R - currentColor.R) * progress);
            int green = (int)(currentColor.G + (targetColor.G - currentColor.G) * progress);
            int blue = (int)(currentColor.B + (targetColor.B - currentColor.B) * progress);
            currentColor = Color.FromArgb(red, green, blue);
            Invalidate(); // Újrarajzolás a megváltozott színnel
        }
        else
        {
            colorChangeTimer.Enabled = false;
        }
    }

    [STAThread]
    static void Main()
    {
        Application.EnableVisualStyles();
        Application.SetCompatibleTextRenderingDefault(false);
        Application.Run(new MainForm());
    }
}
```

***

> ### 3. Thread kezelés
> Készítsen az alábbiaknak megfelelő C# nyelvű konzol alkalmazást!
> Tegye fel, hogy egy már megírt kód szálakat indít (vagyis a szálak indításával nem kell foglalkoznia).
> Mutasson elegáns, hatékonyan működő C# nyelvű Console – vagyis mem Windows Forms – alapú
> megoldást a következőre: Egy folyamatosan futó termelő szál egytől kezdve (kb.) másodpercenként egy
> eggyel növekvő egész számot ír egy gyűjteménybe. A folyamatosan futó és várakozó fogyasztó szálak közül
> - ezekből többet is indíthat a környezet, akár egymással párhuzamosan - a legelső, mely értesül arról, hogy
> a gyűjtemény elemszáma elérte a 30-at, mielőbb írja ki a " megtelt" szöveget a konzolra, törölje az
> elemeket a gyűjteményből, majd lépjen ki. Az egyes szálak indulási sorrendjével kapcsolatban nem tehet
> fel semmit! Írjon egy olyan függvényt is, mellyel a rendszerben futó bármelyik szál bármikor lekérdezheti
> a gyűjtemény aktuális elemszámát!
> Írja meg a termelő és fogyasztó szál kódját, valamint egyéb szükséges változókat, inicializálásokat - a szálak
> indításának kivételével. A megvalósítás során felhasználhatja a .NET keretrendszer List<T> osztályát (Add,
> Count és Clear műveletek)

```cs
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

public class Program
{
    private static List<int> gyujtemeny = new List<int>();
    private static readonly object lockObj = new object();
    private static ManualResetEvent megteltEvent = new ManualResetEvent(false);

    // Függvény a gyűjtemény aktuális elemszámának lekérdezéséhez
    public static int GetGyujtemenyElemSzam()
    {
        lock (lockObj)
        {
            return gyujtemeny.Count;
        }
    }

    // Termelő szál kódja
    public static void TermeloSzal()
    {
        int szam = 1;
        while (true)
        {
            Thread.Sleep(1000); // Kb. másodpercenként

            lock (lockObj)
            {
                gyujtemeny.Add(szam++);
                Console.WriteLine($"Termelő: Hozzáadva {szam - 1}, elemszám: {gyujtemeny.Count}");
                if (gyujtemeny.Count >= 30)
                {
                    megteltEvent.Set(); // Jelzi a fogyasztóknak, hogy a gyűjtemény megtelt
                }
            }
        }
    }

    // Fogyasztó szál kódja
    public static void FogyasztoSzal()
    {
        Console.WriteLine($"{Thread.CurrentThread.ManagedThreadId} fogyasztó várakozik...");
        megteltEvent.WaitOne(); // Várakozás, amíg a gyűjtemény eléri a 30 elemet

        lock (lockObj)
        {
            if (gyujtemeny.Count >= 30)
            {
                Console.WriteLine($"{Thread.CurrentThread.ManagedThreadId} fogyasztó: A gyűjtemény megtelt!");
                gyujtemeny.Clear();
                Console.WriteLine($"{Thread.CurrentThread.ManagedThreadId} fogyasztó: A gyűjtemény törölve. Új elemszám: {gyujtemeny.Count}");
                // A fogyasztó kilép a ciklusból és befejeződik
                return;
            }
        }
    }

    public static void Main(string[] args)
    {
        Console.WriteLine("Alkalmazás indult.");

        // A feladat szerint a szálak indításával nem kell foglalkozni,
        // de itt demonstrációképpen elindítunk egy termelő és két fogyasztó szálat.

        Thread termelo = new Thread(TermeloSzal);
        Thread fogyaszto1 = new Thread(FogyasztoSzal);
        Thread fogyaszto2 = new Thread(FogyasztoSzal);

        termelo.Start();
        fogyaszto1.Start();
        fogyaszto2.Start();

        // A fő szál itt futhat tovább, vagy várhat a többi szál befejezésére.
        // A fogyasztó szálak kilépnek, a termelő szál pedig folyamatosan fut.
        // A demonstráció kedvéért a fő szál vár egy ideig, majd kilép.
        Thread.Sleep(10000);
        Console.WriteLine("Fő szál befejeződik.");
    }
}
```

# 2022 PPZH Full ai Feladat leírások X
## Feleletválasztós rész: 
1) 
v1 = "valami"
v2 = 2

Process ((v1, v2) => { return new string(v1, v2)})

2) 
- Másodikhoz X.

3) 
- Dockolás (ragasztás)

4) 
- Modálisan.

5) 
- TextBox leszármaztatást.

## Nagy Feladatok

### 1) Modern nyelvi eszközök

```cs
public delegate void Delegation(double old, double new);

public class Price
{
	public event Delegation AmountChanged;
	private double price, price2;
	
	public Price(double price)
	{
		this.price = price;
	}
	
	public double Amount()
	{	
		get
		{
			return price;
		}
		set
		{
			AmountChanged(price, price2);
		}
	}
}

class Program
{
	static void Main(string[] args)
	{
		Price p = new Price(2022.5);
		p.AmountChanged += EventHandler();
		p.Amount = 2023.5;
	}
	
	static void EventHandler(double old, double new)
	{
		Console.WriteLine("The old price: {0}\n", old);
		Console.WriteLine("The new price: {0}\n", new);
	}

}
```

### 2) C# Windows Forms
```cs
Public partial class Forms:Form{

	bool start = false;
	Timer tim;
	private int mX, mY;
	
	public Forms()
	{
		tim = new Timer();
		
		this.KeyDown += new KeyEventHandler(KeyPush);
		tim.Tick += new EventHandler(TimTick);	
		tim.Start();
		
		InitializeComponent();

		public void KeyPush(KeyEventArgs e)
		{
			if(e.KeyCode && !start == Keys.S)
			{
				start = true; //...
			}
		}
		
		protected override void MouseMove(MouseEventArgs e)
		{
			base.MouseMove(e);
			mX = e.X;
			mY = e.Y;
		}
		
		public void TimTick(EventArgs e)
		{
			int i = 50;
			
			if(i < 200 && start)
				i += 1;
				
			Invalidate();
		}

		protected override void OnPaint(PaintEventArgs e)
		{
			Strings mmoves = mX.ToString() + mY.ToString();
			
			base.OnPaint(e);
			e.Graphics.DrawRectangle(Brushes.Green, 50, 50, 30, 30);
			e.Graphics.DrawStrings(mmoves, Brushes.Green, 500, 500);
		}
	}

}
```

### 3) Szálkezelés
```cs
class Program
{
	private static long item = 0;
	private static Random rnd;
	private static object sync;
	private static ManualResetEvent w = new ManualResetEvent();
	
	static void Main(string[] args)
	{
		Thread t1 = new Thread(T1Run);
		Thread t2 = new Thread(T2Run);
		rnd = new Random();
		sync = new object();
		
		t1.Start();
		t2.Start();
		t1.Join();
		t2.Join();
		
		while(t1.ThreadState == ThreadState.Running && t2.ThreadState == ThreadState.Running)
		{
			private static void T1Run()
			{
				lock(sync)
				{
					item = rnd.Next(1000)+1;
					w.Set();
				}
			}
		
			private static void T2Run()
			{
				lock(sync)
				{
					ConsoleReadLine(item);
					ConsoleWriteLine("{0}", item);
					w.Set();
				}
			}	
		
			public long getItem()
			{
				lock(sync)
				{
					return item;
				}
			}	
		}
		
		Console.WriteLine("Mindenki végzett!");
	}
}
```

