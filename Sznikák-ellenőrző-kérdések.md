## .NET vizsga kidolgozás (kérdés-válasz formában)

### 1. Ismertesse a felügyelt futtatókörnyezetek fontosabb jellemzőit!
**Válasz:**
- A felügyelt futtatókörnyezet (Managed Runtime, pl. CLR) biztonságosabb, stabilabb programfuttatást biztosít.
- Jellemzői:
  - Automatikus memóriakezelés (garbage collection)
  - Típusellenőrzés
  - Futásidejű hibakezelés (exception handling)
  - Kódverifikáció
  - Platformfüggetlenség köztes nyelv (IL) használatával
  - Több nyelv támogatása (pl. C#, VB.NET, F#)

### 2. Ismertesse röviden a .NET verziók jellemzőit! (Framework, Core, .NET 8, Mono, Standard)
**Válasz:**
- **.NET Framework**: Windows-specifikus, régebbi alkalmazásokhoz, WPF, Windows Forms, ASP.NET WebForms.
- **.NET Core**: Modern, moduláris, cross-platform, konzolos és webes appokhoz.
- **.NET 5-8**: Egyesített platform, a .NET jövője, egységesítés a Core és Framework között.
- **Mono**: Mobil (Xamarin) és Unity fejlesztéshez, korábban Linux támogatás.
- **.NET Standard**: Közös API felület a különböző .NET platformok között.

### 3. Ismertesse a .NET futtatókörnyezet főbb jellemzőit! (CLR, többnyelvűség stb.)
**Válasz:**
- **CLR (Common Language Runtime)** a .NET motorja.
- Fő funkciók:
  - IL kód futtatása (JIT fordítóval)
  - Garbage Collection
  - Exception handling
  - Biztonság (kódverifikáció, sandboxing)
- Többnyelvűség: Különböző nyelvek közös IL-re fordulnak, interoperabilitás biztosított.

### 4. Ismertesse a .NET „Felügyelt adat”-ra vonatkozó szolgáltatásait!
**Válasz:**
- Felügyelt adat: CLR által kezelt objektumok.
- Szolgáltatások:
  - Automatikus memóriafelszabadítás
  - Típusellenőrzés
  - Ciklikus referenciák kezelése
  - Biztonságos hozzáférés és null-check támogatás

### 5. Ismertesse a .NET szemétgyűjtő működésének alapjait!
**Válasz:**
- A Garbage Collector automatikusan eltávolítja a nem használt objektumokat.
- Generációs modell:
  - Gen 0: új objektumok
  - Gen 1: közepes élettartamú objektumok
  - Gen 2: hosszú életű objektumok
- Alapja a "mark and sweep" elv, optimalizálásokkal.

### 6. Ismertesse a .NET „Felügyelt kód”-ra vonatkozó szolgáltatásait!
**Válasz:**
- Felügyelt kód: CLR által futtatott kód.
- Szolgáltatásai:
  - Típus- és kódverifikáció
  - Exception kezelés
  - Biztonsági szolgáltatások (kódszintű engedélyek)
  - JIT fordítás

### 7. Ismertesse a fordítás és végrehajtás lépéseit!
**Válasz:**
1. Forráskód lefordítása IL-re (Intermediate Language)
2. IL kód tárolása szerelvényben (.exe/.dll)
3. CLR JIT fordítója futásidőben natív gépi kóddá fordítja
4. Program futása a CLR felügyelete alatt

### 8. Ismertesse a .NET szerelvény fogalmát!
**Válasz:**
- A szerelvény (.exe vagy .dll) a .NET alkalmazás alapegysége.
- Tartalmaz IL kódot, metainformációkat (manifeszt), erőforrásokat.
- Egy szerelvény lehet önállóan futtatható vagy könyvtár.

### 9. Jellemezze a .NET IL kódot!
**Válasz:**
- IL = Intermediate Language
- Platformfüggetlen, CLR által értelmezett köztes nyelv
- Stack-alapú utasításkészlet
- Emberek által is olvasható (ildasm vagy ILSpy segítségével)

### 10. Ismertesse a szerelvény referenciák/hivatkozások koncepcióját és főbb szabályait!
**Válasz:**
- Egy szerelvény más szerelvényekre hivatkozhat (pl. könyvtárakra)
- A referencia a nevet, verziót, kultúrát, nyilvános kulcsot tartalmazhat
- Erős névvel (strong name) rendelkező szerelvények biztosítják az egyértelmű azonosítást

### 11. Mondjon egy példát többkomponensű (több szerelvényből álló) alkalmazásra, illetve ismertesse, milyen forráskódszerkezet tartozik hozzá!
**Válasz:**
- Példa: Webalkalmazás, amely egy fő .exe-ből és több .dll-ből áll (pl. adatkezelő, logika, UI külön szerelvényben)
- Forráskódszerkezet:
  - Külön projekt mindegyik rétegnek
  - Projekt referencia a közös függőségekre

### 12. Ismertesse a .NET szerelvények verziókezelésének alapjait, és a szematikus verziózás legfontosabb elveit!
**Válasz:**
- Verziószám felépítése: `major.minor.build.revision`
- Szemantikus verziózás:
  - Major változik inkompatibilis változásoknál
  - Minor új funkcióknál, kompatibilisen
  - Build/Revision: hibajavítások
- A CLR képes kezelni különböző verziójú szerelvényeket (side-by-side execution)

### 13. Ismertesse a többkomponensű alkalmazások telepítésének, kapcsolódó könyvtárak használatának lehetőségeit!
**Válasz:**
- GAC (Global Assembly Cache) használata erős nevű szerelvények esetén
- Alkalmazásközeli könyvtárak (bin mappa)
- NuGet csomagok
- Önálló alkalmazásként való közzététel (self-contained deployment)

### 14. Ismertesse a DLL Hell problémát, és hogy milyen megoldást nyújt erre a .NET!
**Válasz:**
- DLL Hell: különböző verziójú DLL-ek ütközése, nehéz karbantartani
- Megoldás:
  - Erős névvel rendelkező szerelvények
  - Verzióazonosítás
  - Side-by-side futtatás
  - NuGet csomagkezelő

### 15. Ismertesse a NuGet fontosabb koncepcióit röviden!
**Válasz:**
- NuGet: .NET csomagkezelő rendszer
- Könyvtárak, eszközök, konfigurációs fájlok kezelésére
- Manifest (`.nuspec`), dependency management
- Automatikus letöltés, frissítés, telepítés
- Csomagtárolók (pl. nuget.org, privát feed)


