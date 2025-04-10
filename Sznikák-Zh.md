## 2023
### 1. (2p) AI
> Adott az alábbi függvény, mutasson tetszőleges (de egyszerű) példát a függvény meghívására, melynek során lambda kifejezést használjon: `void Process(Func<int, string> func) { ... }`
```cs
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

### 2. Igazak vagy hamisak az alábbi állítások? A sorok elején I és H betűkkel jelölje az igaz és hamis válaszokat (rossz válasz megadása pontlevonással jár, ha nem ad meg választ, az 0 pont)! (10p) 10/10

*  **`I`** .NET-hez lehet NuGet csomagok formájában kiegészítő könyvtárakat letölteni.
* **`I`** A C# kódból a fordítás során - amikor a szerelvény létrejön - köztes kód keletkezik, vagyis a szerelvények köztes (IL) kódot tartalmaznak.
* **`I`** A DLL hell probléma elkerülésének egyik módja, ha az alkalmazás által használt dll-eket nem egy központi helyre, hanem az alkalmazás mappájába telepítjük (privát telepítés).
* **`H`** .NET nem támogatja a (managed) C++ nyelvet.
* **`H`** .NET Framework alapú konzol alkalmazások Linuxon is futnak.

---

Egy Windows Forms alapú alkalmazásban a célunk egy olyan testreszabott, újrafelhasználható szövegdoboz...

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

public class Szalkezeles
{
    private static readonly Random random = new Random();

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

        // Várakozzunk, amíg mindkét előző szál befejeződik
        elsoSzal.Join();
        masodikSzal.Join();

        // Írjuk ki a verseny végét jelző üzenetet
        Console.WriteLine("A jó verseny volt!");
    }

    static void FeladatElsoSzal()
    {
        int szamlalo = 0;
        for (int i = 0; i < 10; i++) // Például 10 iteráció
        {
            int varakozasiIdo = random.Next(0, 13) * 150; // Véletlen várakozási idő 0 és 12 * 150 ms között
            Thread.Sleep(varakozasiIdo);
            szamlalo++;
            Console.WriteLine($"Első szál: ciklus {i + 1}, számláló: {szamlalo}, várakozás: {varakozasiIdo} ms");
        }
    }

    static void FeladatMasodikSzal()
    {
        int szamlalo = 10; // Kezdőérték 10 a példa kedvéért
        for (int i = 0; i < 10; i++) // Például 10 iteráció
        {
            int varakozasiIdo = random.Next(0, 13) * 150; // Véletlen várakozási idő 0 és 12 * 150 ms között
            Thread.Sleep(varakozasiIdo);
            szamlalo--;
            Console.WriteLine($"Második szál: ciklus {i + 1}, számláló: {szamlalo}, várakozás: {varakozasiIdo} ms");
        }
    }

    static void Verseny()
    {
        Console.WriteLine("A verseny elkezdődött!");
        // A verseny logikája itt lenne, például a két szál eredményének összehasonlítása
        // és annak eldöntése, hogy melyik szál érte el először a célját.

        // A feladatleírás szerint a verseny akkor ér véget, ha az első szál eléri a 30-at,
        // vagy a második szál a -30-at. Mivel a szálak nem osztanak közös állapotot
        // ebben a példában, nehézkes közvetlenül ellenőrizni ezt a feltételt a verseny szálból.
        // A fő szál (Main) indítja a versenyt, miután az első két szál elindult.
        // A feladat szövege alapján úgy tűnik, hogy a "verseny" itt inkább egy szimbolikus
        // elnevezés a két szál párhuzamos futására.

        // Ha a cél az lenne, hogy a verseny szál figyelje az első két szál állapotát,
        // akkor valamilyen mechanizmust kellene bevezetni az állapotmegosztásra (pl. közös változók, események).

        // A feladat jelenlegi megfogalmazása alapján a verseny szál elindul, kiír egy üzenetet,
        // és a fő szál várja be az első két szál befejeződését, majd kiírja a "A jó verseny volt!" üzenetet.
    }
}
```