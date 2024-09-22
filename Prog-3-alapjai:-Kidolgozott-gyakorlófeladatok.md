# 1. labor
## Simple tasks
### 1. feladat
> Írjon Java alkalmazást, ami a szabványos bemenetről beolvasott egész számról eldönti, hogy a szám tökéletes szám-e! A tökéletes számok olyan számok, amelyeknek a valódi osztóinak összege azonos a számmal. Pl. 6 osztói 1,2,3 és 6 = 1+2+3; 28 osztói 1,2,4,7,14 és 28=1+2+4+7+14; 10 osztói 1,2,5 és 10 != 1+2+5. Tehát 6 és 28 tökéletesek, 10 nem az.

```java 
import java.util.Scanner;

public class PerfectNumberChecker {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Bemenet beolvasása
        System.out.print("Adjon meg egy egész számot: ");
        int number = scanner.nextInt();

        // Tökéletes szám vizsgálata
        if (isPerfectNumber(number)) {
            System.out.println(number + " tökéletes szám.");
        } else {
            System.out.println(number + " nem tökéletes szám.");
        }

        scanner.close();
    }

    // Függvény a tökéletes szám ellenőrzéséhez
    public static boolean isPerfectNumber(int number) {
        if (number < 1) {
            return false; // Nincs értelme negatív vagy nulla számra vizsgálni
        }

        int sum = 0;

        // Osztók keresése és összegzése
        for (int i = 1; i <= number / 2; i++) {
            if (number % i == 0) {
                sum += i;
            }
        }

        // Ha az osztók összege megegyezik a számmal, akkor tökéletes
        return sum == number;
    }
}

```
<br /><br />
### 2. feladat
> Írjon Java alkalmazást, ami a szabványos bemenetről beolvas egy egész számot (n), és kiírja 1 és n között az összes tökéletes számot!

```java 
import java.util.Scanner;

public class PerfectNumbersInRange {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Bemenet beolvasása
        System.out.print("Adjon meg egy egész számot: ");
        int n = scanner.nextInt();

        // Tökéletes számok keresése és kiírása 1 és n között
        System.out.println("Tökéletes számok 1 és " + n + " között:");
        for (int i = 1; i <= n; i++) {
            if (isPerfectNumber(i)) {
                System.out.println(i);
            }
        }

        scanner.close();
    }

    // Függvény a tökéletes szám ellenőrzéséhez
    public static boolean isPerfectNumber(int number) {
        if (number < 1) {
            return false;
        }

        int sum = 0;

        // Osztók keresése és összegzése
        for (int i = 1; i <= number / 2; i++) {
            if (number % i == 0) {
                sum += i;
            }
        }

        return sum == number;
    }
}

```
<br /><br />
### 3. feladat
> Írjon Java alkalmazást, ami a szabványos bemenetről beolvasott két db. egész számról eldönti, hogy a számok barátságos számok-e! Két szám akkor barátságos, ha a valódi osztóik összege a másik számmal egyenlő. Pl: 220 és 284 barátságosak, mert 220 osztói 1, 2, 4, 5, 10, 11, 20, 22, 44, 55 és 110 (összeg 284); 284 osztói 1, 2, 4, 71 és 142 (összeg 220).

```java 
import java.util.Scanner;

public class FriendlyNumbers {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Bemenet beolvasása
        System.out.print("Adja meg az első számot: ");
        int num1 = scanner.nextInt();
        System.out.print("Adja meg a második számot: ");
        int num2 = scanner.nextInt();

        // Barátságos számok vizsgálata
        if (areFriendlyNumbers(num1, num2)) {
            System.out.println(num1 + " és " + num2 + " barátságos számok.");
        } else {
            System.out.println(num1 + " és " + num2 + " nem barátságos számok.");
        }

        scanner.close();
    }

    // Függvény a barátságos számok ellenőrzéséhez
    public static boolean areFriendlyNumbers(int num1, int num2) {
        // Osztók összegeinek kiszámítása
        int sumOfDivisors1 = sumOfDivisors(num1);
        int sumOfDivisors2 = sumOfDivisors(num2);

        // Ha az egyik szám osztóinak összege a másik szám, akkor barátságosak
        return sumOfDivisors1 == num2 && sumOfDivisors2 == num1;
    }

    // Függvény egy szám valódi osztóinak összegzéséhez
    public static int sumOfDivisors(int number) {
        int sum = 0;

        // Valódi osztók keresése és összegzése
        for (int i = 1; i <= number / 2; i++) {
            if (number % i == 0) {
                sum += i;
            }
        }

        return sum;
    }
}
```
<br /><br />
### 4. feladat
>  Írjon Java alkalmazást, ami a szabványos bemenetről beolvas egy egész számot (n), és kiírja 1 és n között az összes barátságos számpárt!

```java
 import java.util.Scanner;

public class FriendlyNumbersInRange {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Bemenet beolvasása
        System.out.print("Adjon meg egy egész számot: ");
        int n = scanner.nextInt();

        System.out.println("Barátságos számpárok 1 és " + n + " között:");
        for (int i = 1; i <= n; i++) {
            for (int j = i + 1; j <= n; j++) {  // Az i < j feltétel miatt csak egyszer vizsgálunk egy párt
                if (areFriendlyNumbers(i, j)) {
                    System.out.println(i + " és " + j + " barátságos számpár.");
                }
            }
        }

        scanner.close();
    }

    // Függvény a barátságos számok ellenőrzéséhez
    public static boolean areFriendlyNumbers(int num1, int num2) {
        // Osztók összegeinek kiszámítása
        int sumOfDivisors1 = sumOfDivisors(num1);
        int sumOfDivisors2 = sumOfDivisors(num2);

        // Ha az egyik szám osztóinak összege a másik szám, akkor barátságosak
        return sumOfDivisors1 == num2 && sumOfDivisors2 == num1;
    }

    // Függvény egy szám valódi osztóinak összegzéséhez
    public static int sumOfDivisors(int number) {
        int sum = 0;

        // Valódi osztók keresése és összegzése
        for (int i = 1; i <= number / 2; i++) {
            if (number % i == 0) {
                sum += i;
            }
        }

        return sum;
    }
}

```
<br /><br />
### 5. feladat
> Írjon Java alkalmazást, amely a szabványos bementről olvas egy stringet és egy egész számot (n), és kiírja a stringben ábrázolt szám decimális értékét, ha a számrendszer alapja n. Pl: "123" és 8 esetén a kimenet 83; "1110" és 2 esetén a kimenet 14; "f3" és 16 esetén a kimenet 243.

```java
import java.util.Scanner;

public class BaseToDecimalConverter {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Bemenet beolvasása
        System.out.print("Adja meg a számot (string formátumban): ");
        String number = scanner.nextLine();
        System.out.print("Adja meg a számrendszer alapját (egész szám): ");
        int base = scanner.nextInt();

        // A string átalakítása decimális értékké
        try {
            int decimalValue = Integer.parseInt(number, base);
            System.out.println("A " + number + " decimális értéke a " + base + "-es számrendszerben: " + decimalValue);
        } catch (NumberFormatException e) {
            System.out.println("Hiba: A megadott szám nem érvényes a " + base + "-es számrendszerben.");
        }

        scanner.close();
    }
}

```
<br /><br />
### 6. feladat
> Írjon Java alkalmazást, amely sorokat olvas a szabványos bemenetről amíg üres sort nem kap, és kiírja a sorokat a szóközök nélkül.

```java
import java.util.Scanner;

public class RemoveSpaces {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.println("Adjon meg sorokat (nyomjon Entert üres sorhoz a befejezéshez):");

        while (true) {
            // Bemeneti sor beolvasása
            String line = scanner.nextLine();

            // Üres sor esetén kilép a ciklusból
            if (line.isEmpty()) {
                break;
            }

            // Szóközök eltávolítása a sorból
            String lineWithoutSpaces = line.replaceAll(" ", "");

            // Sor kiírása szóközök nélkül
            System.out.println(lineWithoutSpaces);
        }

        scanner.close();
    }
}

```
<br /><br />
### 7. feladat
>  Írjon Java alkalmazást, amely sorokat olvas a szabványos bemenetről amíg üres sort nem kap, és kiírja a sorokat a szóközök nélkül.

```java
import java.util.Scanner;

public class RemoveSpacesFromLines {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.println("Adjon meg sorokat (Enter-rel üres sor a befejezéshez):");

        while (true) {
            // Sor beolvasása
            String line = scanner.nextLine();

            // Üres sor esetén kilép a ciklusból
            if (line.isEmpty()) {
                break;
            }

            // Szóközök eltávolítása
            String lineWithoutSpaces = line.replace(" ", "");

            // Sor kiírása szóközök nélkül
            System.out.println(lineWithoutSpaces);
        }

        scanner.close();
    }
}

```
<br /><br />
### 8. feladat
> Írjon Java alkalmazást, amely a szabványos bemenetről beolvas két egész számot (x és n), és kiírja x értékét az n alapú számrendszerben. Tipp: Javaban érvényes a char+String és a String+char művelet, ami Stringet ad vissza. 

```java
import java.util.Scanner;

public class DecimalToBaseConverter {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Bemenet beolvasása
        System.out.print("Adja meg a decimális számot (x): ");
        int x = scanner.nextInt();
        System.out.print("Adja meg a számrendszer alapját (n): ");
        int base = scanner.nextInt();

        // Szám átalakítása a megadott számrendszerbe
        String result = convertToBase(x, base);
        System.out.println("A " + x + " értéke a " + base + "-es számrendszerben: " + result);

        scanner.close();
    }

    // Függvény a szám átalakítására a megadott számrendszerbe
    public static String convertToBase(int number, int base) {
        if (base < 2 || base > 36) {
            throw new IllegalArgumentException("A számrendszer alapja 2 és 36 között kell legyen.");
        }

        // Speciális eset: 0 decimális érték mindig "0" bármilyen számrendszerben
        if (number == 0) {
            return "0";
        }

        String result = "";
        int absNumber = Math.abs(number);

        // Szám átalakítása az n alapú számrendszerbe
        while (absNumber > 0) {
            int remainder = absNumber % base;

            // Maradékot karakterré alakítjuk (0-9, A-Z)
            char digit = (char) (remainder < 10 ? '0' + remainder : 'A' + (remainder - 10));
            result = digit + result; // Új számjegy hozzáfűzése a stringhez

            absNumber /= base;
        }

        // Ha a szám negatív volt, előre rakjuk a mínusz jelet
        if (number < 0) {
            result = "-" + result;
        }

        return result;
    }
}
```
<br /><br />
## Objektumok
### 1. feladat
> Írjon polinomok reprezentálására alkalmas osztályt! A polinomnak van fokszáma (a legnagyobb nem nulla együtthatóhoz tartozó hatvány), és együtthatói. Valósítsa meg az adott X értékhez tartozó helyettesítő érték kiszámítását, polinomok összeadását és szorzását! 
```java
import java.util.Arrays;

public class Polinom {
    private int degree;           // Polinom fokszáma
    private double[] coefficients; // Polinom együtthatói

    // Konstruktor, amely megadott fokszámú polinomot hoz létre
    public Polinom(int degree) {
        this.degree = degree;
        this.coefficients = new double[degree + 1];
    }

    // Konstruktor, amely egy tömbből hozza létre a polinomot
    public Polinom(double[] coefficients) {
        this.degree = coefficients.length - 1;
        this.coefficients = Arrays.copyOf(coefficients, coefficients.length);
    }

    // Együtthatók beállítása
    public void setCoefficient(int exponent, double value) {
        if (exponent > degree || exponent < 0) {
            throw new IllegalArgumentException("Érvénytelen hatvány.");
        }
        coefficients[exponent] = value;
    }

    // Polinom helyettesítési értékének kiszámítása adott X-re
    public double evaluate(double x) {
        double result = 0;
        for (int i = 0; i <= degree; i++) {
            result += coefficients[i] * Math.pow(x, i);
        }
        return result;
    }

    // Polinomok összeadása
    public Polinom add(Polinom other) {
        int maxDegree = Math.max(this.degree, other.degree);
        Polinom result = new Polinom(maxDegree);

        for (int i = 0; i <= maxDegree; i++) {
            double thisCoef = (i <= this.degree) ? this.coefficients[i] : 0;
            double otherCoef = (i <= other.degree) ? other.coefficients[i] : 0;
            result.setCoefficient(i, thisCoef + otherCoef);
        }

        return result;
    }

    // Polinomok szorzása
    public Polinom multiply(Polinom other) {
        int resultDegree = this.degree + other.degree;
        Polinom result = new Polinom(resultDegree);

        for (int i = 0; i <= this.degree; i++) {
            for (int j = 0; j <= other.degree; j++) {
                result.coefficients[i + j] += this.coefficients[i] * other.coefficients[j];
            }
        }

        return result;
    }

    // Polinom sztringként való megjelenítése
    @Override
    public String toString() {
        StringBuilder sb = new StringBuilder();
        for (int i = degree; i >= 0; i--) {
            if (coefficients[i] != 0) {
                if (sb.length() > 0 && coefficients[i] > 0) {
                    sb.append(" + ");
                } else if (coefficients[i] < 0) {
                    sb.append(" - ");
                }

                double absCoef = Math.abs(coefficients[i]);
                if (i == 0 || absCoef != 1) {
                    sb.append(absCoef);
                }
                if (i > 0) {
                    sb.append("x");
                    if (i > 1) {
                        sb.append("^").append(i);
                    }
                }
            }
        }
        return sb.length() > 0 ? sb.toString() : "0";
    }

    // Fokszám lekérdezése
    public int getDegree() {
        return degree;
    }
}

```
<br /><br />
### 2. feladat
> Írjon régi angol pénznemben kifejezett pénzösszeget tároló és kezelő osztályt! A régi angol pénzben az alap a penny volt, 12 penny egy shilling, 20 shilling egy font. (https://en.wikipedia.org/wiki/%C2%A3sd). Kiíratásnál a 3 font, 12 shilling, 5 penny így néz ki: "£3.12s.5d." Lehessen összeadni, kivonni, osztani (maradékosan), maradékot képezni, illetve borravalót számolni (szorzás olyan egésszel, ami százalékot képvisel).
```java
public class OldEnglishMoney {
    private int pounds;  // Font
    private int shillings; // Shilling
    private int pennies;   // Penny

    // Konstansok a számoláshoz
    private static final int PENNIES_PER_SHILLING = 12;
    private static final int SHILLINGS_PER_POUND = 20;

    // Konstruktor
    public OldEnglishMoney(int pounds, int shillings, int pennies) {
        this.pounds = pounds;
        this.shillings = shillings;
        this.pennies = pennies;
        normalize();
    }

    // Normál formátumra hozza a pénzösszeget (átváltja a penny-ket shilling-re, a shilling-eket font-ra)
    private void normalize() {
        if (pennies >= PENNIES_PER_SHILLING) {
            shillings += pennies / PENNIES_PER_SHILLING;
            pennies = pennies % PENNIES_PER_SHILLING;
        }

        if (shillings >= SHILLINGS_PER_POUND) {
            pounds += shillings / SHILLINGS_PER_POUND;
            shillings = shillings % SHILLINGS_PER_POUND;
        }

        if (pennies < 0 || shillings < 0 || pounds < 0) {
            throw new IllegalArgumentException("Az összeg nem lehet negatív.");
        }
    }

    // Összeadás
    public OldEnglishMoney add(OldEnglishMoney other) {
        int newPounds = this.pounds + other.pounds;
        int newShillings = this.shillings + other.shillings;
        int newPennies = this.pennies + other.pennies;
        return new OldEnglishMoney(newPounds, newShillings, newPennies);
    }

    // Kivonás
    public OldEnglishMoney subtract(OldEnglishMoney other) {
        int totalPennies1 = toTotalPennies();
        int totalPennies2 = other.toTotalPennies();
        if (totalPennies1 < totalPennies2) {
            throw new IllegalArgumentException("A kivonás eredménye nem lehet negatív.");
        }
        return fromTotalPennies(totalPennies1 - totalPennies2);
    }

    // Maradékos osztás
    public OldEnglishMoney divide(int divisor) {
        int totalPennies = toTotalPennies();
        return fromTotalPennies(totalPennies / divisor);
    }

    // Maradék képzés
    public OldEnglishMoney remainder(int divisor) {
        int totalPennies = toTotalPennies();
        return fromTotalPennies(totalPennies % divisor);
    }

    // Borravaló (szorzás százalékkal, amit egész számként adunk meg)
    public OldEnglishMoney tip(int percentage) {
        int totalPennies = toTotalPennies();
        int tipAmount = totalPennies * percentage / 100;
        return fromTotalPennies(totalPennies + tipAmount);
    }

    // Összes penny kiszámítása
    private int toTotalPennies() {
        return pounds * SHILLINGS_PER_POUND * PENNIES_PER_SHILLING + shillings * PENNIES_PER_SHILLING + pennies;
    }

    // Létrehozás teljes penny-ből
    private static OldEnglishMoney fromTotalPennies(int totalPennies) {
        int pounds = totalPennies / (SHILLINGS_PER_POUND * PENNIES_PER_SHILLING);
        int remainingPennies = totalPennies % (SHILLINGS_PER_POUND * PENNIES_PER_SHILLING);
        int shillings = remainingPennies / PENNIES_PER_SHILLING;
        int pennies = remainingPennies % PENNIES_PER_SHILLING;
        return new OldEnglishMoney(pounds, shillings, pennies);
    }

    // Formázott kiíratás: £pounds.shillingss.penniesd
    @Override
    public String toString() {
        return "£" + pounds + "." + shillings + "s." + pennies + "d.";
    }

    // Tesztelés
    public static void main(String[] args) {
        // Pénzösszegek létrehozása
        OldEnglishMoney money1 = new OldEnglishMoney(3, 12, 5); // £3.12s.5d.
        OldEnglishMoney money2 = new OldEnglishMoney(1, 19, 11); // £1.19s.11d.

        // Összeadás
        OldEnglishMoney sum = money1.add(money2);
        System.out.println("Összeadás: " + sum); // £5.12s.4d.

        // Kivonás
        OldEnglishMoney difference = money1.subtract(money2);
        System.out.println("Kivonás: " + difference); // £1.12s.6d.

        // Osztás
        OldEnglishMoney division = money1.divide(2);
        System.out.println("Osztás: " + division); // £1.16s.2d.

        // Maradék képzés
        OldEnglishMoney remainder = money1.remainder(2);
        System.out.println("Maradék: " + remainder); // £0.0s.1d.

        // Borravaló (10%)
        OldEnglishMoney tip = money1.tip(10);
        System.out.println("Borravaló (10%): " + tip); // £3.13s.7d.
    }
}

```
<br /><br />
### 3. feladat
> Írjon GPS koordinátákat nyilvántartó osztályt! Legyen setter-getter a koordinátákhoz, lehessen decimális (fokok tizedes formátumban, pl N17.345 E11.543) és fokalapú (fok, perc, másodperc, pl N17°32'12.43" W11°54'32.76") alakú String reprezentációt kérni, illetve ki lehessen számolni, hogy két GPS koordinátapár között mekkora távolság van. Ez utóbbihoz használhatjuk az alábbi függvényt:
```java
double dist1(double lat1, double lon1, double lat2, double lon2) { //fokok tizedesben
            double R = 6371000; // meter
            double phi1 = Math.toRadians(lat1);
            double phi2 = Math.toRadians(lat2);
            double dphi = phi2-phi1;
            double dl = Math.toRadians(lon2-lon1);
            double a = Math.sin(dphi/2) * Math.sin(dphi/2) +

                    Math.cos(phi1) * Math.cos(phi2) *
                    Math.sin(dl/2) * Math.sin(dl/2);
            double c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
            double d = R * c;
            return d;
      } 
```
> megoldás
```java
public class GPSCoordinates {
    private double latitude;  // Szélesség tizedes formátumban
    private double longitude; // Hosszúság tizedes formátumban

    // Konstruktor tizedes fokban megadott koordinátákhoz
    public GPSCoordinates(double latitude, double longitude) {
        this.latitude = latitude;
        this.longitude = longitude;
    }

    // Setter a szélességhez
    public void setLatitude(double latitude) {
        this.latitude = latitude;
    }

    // Setter a hosszúsághoz
    public void setLongitude(double longitude) {
        this.longitude = longitude;
    }

    // Getter a szélességhez
    public double getLatitude() {
        return latitude;
    }

    // Getter a hosszúsághoz
    public double getLongitude() {
        return longitude;
    }

    // Tizedes fokban lévő koordináták formátuma
    public String toDecimalString() {
        String latDirection = latitude >= 0 ? "N" : "S";
        String lonDirection = longitude >= 0 ? "E" : "W";
        return String.format("%s%.6f %s%.6f", latDirection, Math.abs(latitude), lonDirection, Math.abs(longitude));
    }

    // Fok, perc, másodperc (DMS) formátumban lévő koordináták
    public String toDMSString() {
        String latDirection = latitude >= 0 ? "N" : "S";
        String lonDirection = longitude >= 0 ? "E" : "W";

        String latDMS = convertToDMS(latitude);
        String lonDMS = convertToDMS(longitude);

        return String.format("%s%s %s%s", latDirection, latDMS, lonDirection, lonDMS);
    }

    // Konvertálás fok, perc, másodperc formátumra (DMS)
    private String convertToDMS(double decimalDegree) {
        int degrees = (int) decimalDegree;
        double fractional = Math.abs(decimalDegree - degrees);
        double minutes = fractional * 60;
        int wholeMinutes = (int) minutes;
        double seconds = (minutes - wholeMinutes) * 60;
        return String.format("%d°%d'%2.2f\"", Math.abs(degrees), wholeMinutes, seconds);
    }

    // Távolság számítása két GPS koordináta között (méterben)
    public double distanceTo(GPSCoordinates other) {
        return dist1(this.latitude, this.longitude, other.getLatitude(), other.getLongitude());
    }

    // A megadott földrajzi távolság függvény
    private double dist1(double lat1, double lon1, double lat2, double lon2) {
        double R = 6371000; // Föld sugara méterben
        double phi1 = Math.toRadians(lat1);
        double phi2 = Math.toRadians(lat2);
        double dphi = phi2 - phi1;
        double dl = Math.toRadians(lon2 - lon1);
        double a = Math.sin(dphi / 2) * Math.sin(dphi / 2) +
                Math.cos(phi1) * Math.cos(phi2) *
                Math.sin(dl / 2) * Math.sin(dl / 2);
        double c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
        double d = R * c;
        return d;
    }

    // Tesztelés
    public static void main(String[] args) {
        // Koordináták létrehozása
        GPSCoordinates coord1 = new GPSCoordinates(17.345, 11.543); // N17.345 E11.543
        GPSCoordinates coord2 = new GPSCoordinates(14.123, 12.345); // N14.123 E12.345

        // Tizedes formátumú kiíratás
        System.out.println("Koordináta 1 (decimális): " + coord1.toDecimalString());
        System.out.println("Koordináta 2 (decimális): " + coord2.toDecimalString());

        // Fok-perc-másodperc (DMS) formátumú kiíratás
        System.out.println("Koordináta 1 (DMS): " + coord1.toDMSString());
        System.out.println("Koordináta 2 (DMS): " + coord2.toDMSString());

        // Távolság számítása két koordináta között
        double distance = coord1.distanceTo(coord2);
        System.out.println("Távolság a két koordináta között: " + distance + " méter");
    }
}
```



# 2. labor
## Simple tasks
<br /><br />
### 1. feladat
> Írjon programot, amely az alábbi fájlt (neptun.txt) bementként megkapva kiírja a neptunkódokat (a zárójelben levő 6 karakteres stringeket). <br />
> <br />
> ----8<-----8<-----<br />
> Gipsz Jakab (A1B2C3)<br />
> Szőke Barna (B4RN41)<br />
> Karácsonyi Ajándék Sugárka (123456)<br />
> Sándor József Benedek (QWERTZ)<br />
> ----8<-----8<-----<br />

```java 
import java.io.*;
import java.util.regex.*;

public class NeptunCodeExtractor {
    public static void main(String[] args) {
        String fileName = "neptun.txt";

        try (BufferedReader br = new BufferedReader(new FileReader(fileName))) {
            String line;
            // A regex a zárójelben levő 6 karakteres stringek megtalálásához
            Pattern pattern = Pattern.compile("\\((\\w{6})\\)");

            while ((line = br.readLine()) != null) {
                Matcher matcher = pattern.matcher(line);
                if (matcher.find()) {
                    System.out.println(matcher.group(1)); // A megtalált Neptun kód kiírása
                }
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

```

<br /><br />
### 2. feladat
>Írjon verem-számológépet! A program soronként olvas egy-egy stringet. Ha a string egy szám (számjeggyel vagy - jellel kezdődik), akkor számmá alakítva egy verem tetejére teszi. Ha utasítás, akkor végrehajtja az utasítást a verem tetején levő értékekkel, amiket levesz a veremről. Az esetleges eredményt a verem tetejére helyezi. 
A verem megvalósításához használjon 100 elemű double tömböt!
Az elfogadott utasítások: 
  - add: összeadja a verem tetején levő két számot, az eredményt a veremre teszi
  - sub: kivonja egymásból a verem tetején levő két számot (a fölsőt az alatta levőből), az eredményt a veremre teszi
  - mult: összeszorozza a verem tetején levő két számot, az eredményt a veremre teszi
  - div: elosztja a verem tetején levő két számot egymással (a fölsőt az alatta levővel), az eredményt a veremre teszi
  - top: kiírja a verem tetején levő számot, de nem törli a veremről
  - pop: törli a verem tetején levő számot
  - dup: a verem tetején levő számot leveszi a veremről és kétszer teszi vissza
  - list: a verem tartalmát kilistázza
  - exit: kilép a programból.
Például egy üres verem esetén az alábbi utasítások hatására a tartalom így alakul:
> 1 --> 1
> 2 --> 1,2
> 3 --> 1,2,3
> 4 --> 1,2,3,4
> 5 --> 1,2,3,4,5
> add  -->  1,2,3,9
> div   -->  1,2,3
> dup --> 1,2,3,3
> mult --> 1,2,9
> mult --> 1,18
> sub --> 17
> 3 --> 17,3
> sub --> -14

```java
import java.util.Scanner;

public class StackCalculator {
    private static double[] stack = new double[100];
    private static int top = -1; // Verem mutató (üres állapotban -1)

    // Szám a verem tetejére helyezése
    private static void push(double value) {
        if (top < 99) {
            stack[++top] = value;
        } else {
            System.out.println("Hiba: A verem tele van.");
        }
    }

    // Szám kivétele a verem tetejéről
    private static double pop() {
        if (top >= 0) {
            return stack[top--];
        } else {
            System.out.println("Hiba: A verem üres.");
            return Double.NaN; // Hibás érték
        }
    }

    // Verem tetején lévő szám lekérése (anélkül, hogy kivennénk)
    private static double peek() {
        if (top >= 0) {
            return stack[top];
        } else {
            System.out.println("Hiba: A verem üres.");
            return Double.NaN; // Hibás érték
        }
    }

    // Verem tartalmának kilistázása
    private static void list() {
        if (top >= 0) {
            System.out.print("Verem tartalma: ");
            for (int i = 0; i <= top; i++) {
                System.out.print(stack[i] + " ");
            }
            System.out.println();
        } else {
            System.out.println("A verem üres.");
        }
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.println("Verem-számológép indult. Írj be utasításokat:");

        while (true) {
            String input = scanner.nextLine().trim();

            // Exit utasítás kezelése
            if (input.equalsIgnoreCase("exit")) {
                System.out.println("Kilépés.");
                break;
            }

            // Szám kezelése
            try {
                double number = Double.parseDouble(input);
                push(number);
                list();
            } catch (NumberFormatException e) {
                // Műveletek kezelése
                switch (input) {
                    case "add": {
                        if (top >= 1) {
                            double a = pop();
                            double b = pop();
                            push(a + b);
                            list();
                        } else {
                            System.out.println("Hiba: Nincs elég szám a művelethez.");
                        }
                        break;
                    }
                    case "sub": {
                        if (top >= 1) {
                            double a = pop();
                            double b = pop();
                            push(b - a);
                            list();
                        } else {
                            System.out.println("Hiba: Nincs elég szám a művelethez.");
                        }
                        break;
                    }
                    case "mult": {
                        if (top >= 1) {
                            double a = pop();
                            double b = pop();
                            push(a * b);
                            list();
                        } else {
                            System.out.println("Hiba: Nincs elég szám a művelethez.");
                        }
                        break;
                    }
                    case "div": {
                        if (top >= 1) {
                            double a = pop();
                            double b = pop();
                            if (a != 0) {
                                push(b / a);
                                list();
                            } else {
                                System.out.println("Hiba: Nullával való osztás.");
                                push(b);
                                push(a); // Visszatesszük a számokat, ha nem sikerült az osztás
                            }
                        } else {
                            System.out.println("Hiba: Nincs elég szám a művelethez.");
                        }
                        break;
                    }
                    case "top": {
                        if (top >= 0) {
                            System.out.println("Verem tetején: " + peek());
                        } else {
                            System.out.println("A verem üres.");
                        }
                        break;
                    }
                    case "pop": {
                        if (top >= 0) {
                            pop();
                            list();
                        } else {
                            System.out.println("A verem üres.");
                        }
                        break;
                    }
                    case "dup": {
                        if (top >= 0) {
                            double value = pop();
                            push(value);
                            push(value);
                            list();
                        } else {
                            System.out.println("A verem üres.");
                        }
                        break;
                    }
                    case "list": {
                        list();
                        break;
                    }
                    default:
                        System.out.println("Ismeretlen parancs: " + input);
                }
            }
        }

        scanner.close();
    }
}

```

# 3. labor
## Simple tasks
<br /><br />
### 1. feladat
>  Írjon verem-számológépet kollekció segítségével! A program soronként olvas egy-egy stringet. Ha a string egy szám (számjeggyel vagy - jellel kezdődik), akkor számmá alakítva egy verem tetejére teszi. Ha utasítás, akkor végrehajtja az utasítást a verem tetején levő értékekkel, amiket levesz a veremről. Az esetleges eredményt a verem tetejére helyezi. 
A verem megvalósításához használjon LinkedList<Double> típusú kollekciót!
Az elfogadott utasítások: 
  - add: összeadja a verem tetején levő két számot, az eredményt a veremre teszi
  - sub: kivonja egymásból a verem tetején levő két számot (a fölsőt az alatta levőből), az eredményt a veremre teszi
  - mult: összeszorozza a verem tetején levő két számot, az eredményt a veremre teszi
  - div: elosztja a verem tetején levő két számot egymással (a fölsőt az alatta levővel), az eredményt a veremre teszi
  - top: kiírja a verem tetején levő számot, de nem törli a veremről
  - pop: törli a verem tetején levő számot
  - dup: a verem tetején levő számot leveszi a veremről és kétszer teszi vissza
  - list: a verem tartalmát kilistázza
  - exit: kilép a programból.
```java
import java.util.LinkedList;
import java.util.Scanner;

public class StackCalculatorWithCollection {
    private static LinkedList<Double> stack = new LinkedList<>();

    // Szám a verem tetejére helyezése
    private static void push(double value) {
        stack.push(value);
    }

    // Szám kivétele a verem tetejéről
    private static double pop() {
        if (!stack.isEmpty()) {
            return stack.pop();
        } else {
            System.out.println("Hiba: A verem üres.");
            return Double.NaN;
        }
    }

    // Verem tetején lévő szám lekérése (anélkül, hogy kivennénk)
    private static double peek() {
        if (!stack.isEmpty()) {
            return stack.peek();
        } else {
            System.out.println("Hiba: A verem üres.");
            return Double.NaN;
        }
    }

    // Verem tartalmának kilistázása
    private static void list() {
        if (!stack.isEmpty()) {
            System.out.println("Verem tartalma: " + stack);
        } else {
            System.out.println("A verem üres.");
        }
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.println("Verem-számológép indult. Írj be utasításokat:");

        while (true) {
            String input = scanner.nextLine().trim();

            // Exit utasítás kezelése
            if (input.equalsIgnoreCase("exit")) {
                System.out.println("Kilépés.");
                break;
            }

            // Szám kezelése
            try {
                double number = Double.parseDouble(input);
                push(number);
                list();
            } catch (NumberFormatException e) {
                // Műveletek kezelése
                switch (input) {
                    case "add": {
                        if (stack.size() >= 2) {
                            double a = pop();
                            double b = pop();
                            push(a + b);
                            list();
                        } else {
                            System.out.println("Hiba: Nincs elég szám a művelethez.");
                        }
                        break;
                    }
                    case "sub": {
                        if (stack.size() >= 2) {
                            double a = pop();
                            double b = pop();
                            push(b - a);
                            list();
                        } else {
                            System.out.println("Hiba: Nincs elég szám a művelethez.");
                        }
                        break;
                    }
                    case "mult": {
                        if (stack.size() >= 2) {
                            double a = pop();
                            double b = pop();
                            push(a * b);
                            list();
                        } else {
                            System.out.println("Hiba: Nincs elég szám a művelethez.");
                        }
                        break;
                    }
                    case "div": {
                        if (stack.size() >= 2) {
                            double a = pop();
                            double b = pop();
                            if (a != 0) {
                                push(b / a);
                                list();
                            } else {
                                System.out.println("Hiba: Nullával való osztás.");
                                push(b);
                                push(a); // Visszatesszük a számokat, ha nem sikerült az osztás
                            }
                        } else {
                            System.out.println("Hiba: Nincs elég szám a művelethez.");
                        }
                        break;
                    }
                    case "top": {
                        if (!stack.isEmpty()) {
                            System.out.println("Verem tetején: " + peek());
                        } else {
                            System.out.println("A verem üres.");
                        }
                        break;
                    }
                    case "pop": {
                        if (!stack.isEmpty()) {
                            pop();
                            list();
                        } else {
                            System.out.println("A verem üres.");
                        }
                        break;
                    }
                    case "dup": {
                        if (!stack.isEmpty()) {
                            double value = pop();
                            push(value);
                            push(value);
                            list();
                        } else {
                            System.out.println("A verem üres.");
                        }
                        break;
                    }
                    case "list": {
                        list();
                        break;
                    }
                    default:
                        System.out.println("Ismeretlen parancs: " + input);
                }
            }
        }

        scanner.close();
    }
}

```

# 4. labor
## Simple tasks
<br /><br />
### 1. feladat
>  Írjon metódust, ami egy stringet kap paraméterül, és visszaadja a string egy olyan változatát, amiben nincsenek szóközök. Használjon StringBuffer-t!
```java
public class RemoveSpaces {

    public static String removeSpaces(String input) {
        // Létrehozunk egy üres StringBuffer-t, ami a szóköz nélküli karaktereket fogja tartalmazni
        StringBuffer result = new StringBuffer();

        // Végigmegyünk az input karakterein
        for (int i = 0; i < input.length(); i++) {
            char c = input.charAt(i);
            // Ha a karakter nem szóköz, hozzáadjuk a StringBuffer-hez
            if (c != ' ') {
                result.append(c);
            }
        }

        // Visszatérünk a szóközök nélküli stringgel
        return result.toString();
    }

    public static void main(String[] args) {
        // Teszteljük a metódust
        String input = "Ez egy példa string";
        String output = removeSpaces(input);
        System.out.println("Eredeti: \"" + input + "\"");
        System.out.println("Szóközök nélkül: \"" + output + "\"");
    }
}
```
### 2. feladat
>  Készítsen Java alkalmazást, ami a paraméterlistán megadott év és hónap naptári alakját írja ki: hetekre bontva megjelenik az adott hónap. Tegye lehetővé, hogy ha a hónapot nem adjuk meg, akkor az adott év összes hónapja íródjon ki! Használja a LocalDate osztályt, használja a GregorianCalendar osztályt.
```java
import java.time.LocalDate;
import java.time.format.TextStyle;
import java.util.GregorianCalendar;
import java.util.Locale;

public class CalendarApp {

    // Metódus az adott hónap naptárának kiírásához
    public static void printMonthCalendar(int year, int month) {
        // Az adott hónap első napja
        LocalDate firstDayOfMonth = LocalDate.of(year, month, 1);

        // A hónap neve
        String monthName = firstDayOfMonth.getMonth().getDisplayName(TextStyle.FULL, Locale.ENGLISH);
        System.out.println("\n" + monthName + " " + year);
        System.out.println("Mon Tue Wed Thu Fri Sat Sun");

        // A hónap napjainak száma
        int daysInMonth = firstDayOfMonth.lengthOfMonth();

        // Az első nap, mint hét napja (1: hétfő, 7: vasárnap)
        GregorianCalendar cal = new GregorianCalendar(year, month - 1, 1);
        int dayOfWeek = cal.get(GregorianCalendar.DAY_OF_WEEK);
        int startDay = (dayOfWeek == GregorianCalendar.SUNDAY) ? 7 : dayOfWeek - 1;

        // Üres helyek az első héten
        for (int i = 1; i < startDay; i++) {
            System.out.print("    ");
        }

        // A hónap napjainak kiírása
        for (int day = 1; day <= daysInMonth; day++) {
            System.out.printf("%3d ", day);

            // Új sor, ha vége a hétnek
            if ((startDay + day - 1) % 7 == 0) {
                System.out.println();
            }
        }
        System.out.println();
    }

    // Metódus az adott év naptárának kiírásához
    public static void printYearCalendar(int year) {
        for (int month = 1; month <= 12; month++) {
            printMonthCalendar(year, month);
        }
    }

    public static void main(String[] args) {
        // Ellenőrizzük a bemeneti paramétereket
        if (args.length == 1) {
            // Csak év van megadva, kiírjuk az év összes hónapját
            int year = Integer.parseInt(args[0]);
            printYearCalendar(year);
        } else if (args.length == 2) {
            // Év és hónap is meg van adva, csak az adott hónapot írjuk ki
            int year = Integer.parseInt(args[0]);
            int month = Integer.parseInt(args[1]);
            printMonthCalendar(year, month);
        } else {
            // Ha nincs megfelelő bemenet, hibaüzenet
            System.out.println("Használat: java CalendarApp <év> [hónap]");
        }
    }
}
```
### 3. feladat
>   Írjon alkalmazást, amely megadja, hogy az elkövetkező 10 évben mikor lesz péntek 13-a (lista). Használja a LocalDate osztályt.
```java
import java.time.LocalDate;
import java.time.Month;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.List;

public class Friday13App {

    // Metódus a következő 10 év péntek 13-áit kiszámításához
    public static List<LocalDate> findNextTenYearsFriday13s() {
        List<LocalDate> friday13s = new ArrayList<>();

        // A mai dátumot kapjuk meg
        LocalDate today = LocalDate.now();
        int currentYear = today.getYear();

        // Vizsgáljuk az elkövetkező 10 év minden hónapját
        for (int year = currentYear; year < currentYear + 10; year++) {
            for (Month month : Month.values()) {
                // Létrehozzuk az adott hónap 13. napját
                LocalDate thirteenth = LocalDate.of(year, month, 13);

                // Ha az nap péntek, hozzáadjuk a listához
                if (thirteenth.getDayOfWeek().getValue() == 5) {
                    friday13s.add(thirteenth);
                }
            }
        }
        return friday13s;
    }

    public static void main(String[] args) {
        // Péntek 13-ak listája
        List<LocalDate> friday13s = findNextTenYearsFriday13s();

        // Dátum formázás a kiíráshoz
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd");

        // Eredmény kiírása
        System.out.println("Az elkövetkező 10 év péntek 13-ai:");
        for (LocalDate date : friday13s) {
            System.out.println(date.format(formatter));
        }
    }
}
```

### 4. feladat
>   Írjon alkalmazást, amely megadja, hogy az elkövetkező 10 évben mikor lesz péntek 13-a (lista). Használja a GregorianCalendar osztályt.
```java
import java.util.Calendar;
import java.util.GregorianCalendar;

public class Friday13App {

    // Metódus a következő 10 év péntek 13-áit kiszámításához
    public static void findNextTenYearsFriday13s() {
        // Ma dátumát kapjuk meg
        GregorianCalendar today = new GregorianCalendar();
        int currentYear = today.get(Calendar.YEAR);

        System.out.println("Az elkövetkező 10 év péntek 13-ai:");

        // Az elkövetkező 10 év vizsgálata
        for (int year = currentYear; year < currentYear + 10; year++) {
            // Vizsgáljuk az adott év minden hónapját
            for (int month = Calendar.JANUARY; month <= Calendar.DECEMBER; month++) {
                // Létrehozzuk az adott hónap 13. napját
                GregorianCalendar calendar = new GregorianCalendar(year, month, 13);

                // Ellenőrizzük, hogy a nap péntekre esik-e
                if (calendar.get(Calendar.DAY_OF_WEEK) == Calendar.FRIDAY) {
                    // Dátum kiírása
                    System.out.printf("%tF%n", calendar.getTime());
                }
            }
        }
    }

    public static void main(String[] args) {
        // Meghívjuk a metódust, hogy kiírja a péntek 13-ákat
        findNextTenYearsFriday13s();
    }
}

```

### 5. feladat
>  A fenti megoldások (4,5) bármelyikét bővítse azzal, hogy a listát hónapok szerint rendezi: először a januári péntek 13-ák jelenjenek meg (évszám szerint növekvő sorrendben), aztán a februáriak, stb.
```java
import java.util.ArrayList;
import java.util.Calendar;
import java.util.GregorianCalendar;
import java.util.List;

public class Friday13App {

    // Péntek 13-ak tárolására szolgáló osztály
    static class Friday13Date {
        int year;
        int month;

        Friday13Date(int year, int month) {
            this.year = year;
            this.month = month;
        }

        @Override
        public String toString() {
            return String.format("%d-%02d-13", year, month + 1); // formázott dátum
        }
    }

    // Metódus a következő 10 év péntek 13-áit kiszámításához és rendezéséhez
    public static List<Friday13Date> findNextTenYearsFriday13s() {
        List<Friday13Date> friday13s = new ArrayList<>();
        GregorianCalendar today = new GregorianCalendar();
        int currentYear = today.get(Calendar.YEAR);

        // Az elkövetkező 10 év vizsgálata
        for (int year = currentYear; year < currentYear + 10; year++) {
            for (int month = Calendar.JANUARY; month <= Calendar.DECEMBER; month++) {
                GregorianCalendar calendar = new GregorianCalendar(year, month, 13);
                if (calendar.get(Calendar.DAY_OF_WEEK) == Calendar.FRIDAY) {
                    friday13s.add(new Friday13Date(year, month));
                }
            }
        }
        return friday13s;
    }

    public static void main(String[] args) {
        List<Friday13Date> friday13s = findNextTenYearsFriday13s();

        // Rendezzük a hónapok szerint
        friday13s.sort((date1, date2) -> {
            if (date1.month != date2.month) {
                return Integer.compare(date1.month, date2.month);
            } else {
                return Integer.compare(date1.year, date2.year);
            }
        });

        // Eredmény kiírása
        System.out.println("Az elkövetkező 10 év péntek 13-ai (hónap szerint rendezve):");
        for (Friday13Date date : friday13s) {
            System.out.println(date);
        }
    }
}

```
### 6. feladat
>  Írjon Java metódust, amely egy LocalTime-ra visszaadja stringként, hogy szövegesen mennyi az idő. Pl 19:12 bemenő paraméterre visszaadja, hogy "3 perc múlva negyed nyolc".
```java
import java.time.LocalTime;
import java.time.temporal.ChronoUnit;

public class TimeDescription {

    public static String describeTime(LocalTime time) {
        // Kerek órák és negyedek
        LocalTime nextHour = time.withMinute(0).plusHours(1);
        LocalTime nextQuarter = time.withMinute(15).withSecond(0).withNano(0);
        
        // Időeltérések
        long minutesToNextHour = ChronoUnit.MINUTES.between(time, nextHour);
        long minutesToNextQuarter = ChronoUnit.MINUTES.between(time, nextQuarter);
        
        // Kerek órák szöveges megjelenítése
        String hourString = getHourString(nextHour.getHour());
        String nextTimeDescription;

        if (minutesToNextQuarter <= minutesToNextHour) {
            if (minutesToNextQuarter == 1) {
                nextTimeDescription = "1 perc múlva negyed " + hourString;
            } else {
                nextTimeDescription = minutesToNextQuarter + " perc múlva negyed " + hourString;
            }
        } else {
            if (minutesToNextHour == 1) {
                nextTimeDescription = "1 perc múlva " + hourString;
            } else {
                nextTimeDescription = minutesToNextHour + " perc múlva " + hourString;
            }
        }

        return nextTimeDescription;
    }

    private static String getHourString(int hour) {
        switch (hour % 12) {
            case 0: return "tizenkettő";
            case 1: return "egy";
            case 2: return "kettő";
            case 3: return "három";
            case 4: return "négy";
            case 5: return "öt";
            case 6: return "hat";
            case 7: return "hét";
            case 8: return "nyolc";
            case 9: return "kilenc";
            case 10: return "tíz";
            case 11: return "tizenegy";
            default: return "";
        }
    }

    public static void main(String[] args) {
        LocalTime time = LocalTime.of(19, 12); // Példa bemeneti idő
        String result = describeTime(time);
        System.out.println(result); // Kimenet: "3 perc múlva negyed nyolc"
    }
}
```

### 7. feladat
>  A laboron megismert kaszinós példát bővítse klónozással: lehessen a játékosokat klónozni! Asztalt is klónozhassunk, ekkor az asztalnál ülő játékosoknak is a klónjai álljanak elő! A játékosok klónozás esetén a nevük után kapjanak egy C karaktert.
```java
Labor feladat kiegészítés még nincs meg
```
