# P1 — Strukturování a řízení běhu programu

> **Zadání:** Podprogramy, rozsahy jmen, předávání hodnot, výjimky. Objektově orientované programování. Zapouzdření, dědičnost, polymorfismus - principy, použití a implementace. Realizace v jazycích C#, C++ nebo Java (dle vlastní volby). *(PB006)*

---

## 1. Podprogramy

**Podprogram** je pojmenovaná část programu s vlastním kódem a rozsahem, která se volá z jiného místa. Odděluje logické celky, umožňuje znovupoužití.

- **Funkce** — vrací hodnotu (lze použít ve výrazu)
- **Procedura** — nevrací hodnotu, volá se jako příkaz (`void` v Javě)
- **Čistá funkce** — žádné vedlejší efekty, pro stejné vstupy vždy stejný výstup
- **Vedlejší efekt** — změna mimo rozsah podprogramu (zápis do souboru, modifikace globální proměnné)

Skládá se z **hlavičky** (jméno, parametry, návratový typ) a **těla**. Parametry a lokální proměnné žijí na zásobníku a zanikají po návratu.

```java
public int add(int a, int b) { return a + b; }        // funkce
public void log(String msg)  { System.out.println(msg); } // procedura (vedlejší efekt)
public double area(double r) { return Math.PI * r * r; }  // čistá funkce
```

---

## 2. Rozsahy jmen

**Rozsah (scope)** — část programu, ve které je entita (proměnná, funkce) viditelná. Hledání deklarace probíhá od vnitřního rozsahu k vnějšímu; vnitřní deklarace může překrýt vnější.

### Statický rozsah (lexikální)
Určen **při překladu** podle struktury kódu. Používá ho Java, C, Python a většina moderních jazyků.


```java
// Java — statický rozsah (napsat na tabuli)
int b = 5;

int foo() { return b + 5; }   // vidí globální b = 5

int bar() {
    int b = 2;                 // překryje globální b — ale jen uvnitř bar()
    return foo();              // foo() stále vidí globální b = 5!
}

// foo() → 10,  bar() → 10
```

### Dynamický rozsah
Určen **za běhu** podle pořadí volání — funkce vidí proměnné svého **volajícího**. Příklady: **Bash**, Emacs Lisp.

```bash
# Bash — dynamický rozsah
b=5
foo() { echo $((b + 5)); }  # vidí b volajícího
bar() { local b=2; foo; }   # foo vidí b=2 z bar()

foo   # → 10  (globální b=5)
bar   # → 7   (b=2 z bar — dynamický rozsah)
```

| | Statický (Java) | Dynamický (Bash) |
|---|---|---|
| `foo()` přímo | 10 | 10 |
| `foo()` z `bar()` | **10** (struktura kódu) | **7** (pořadí volání) |

---

## 3. Předávání parametrů

### Hodnotou — primitivní typy v Javě
Vytvoří se kopie. Změna uvnitř metody neovlivní originál.

```java
void increment(int x) { x++; }
int a = 5; increment(a);
System.out.println(a); // 5 — beze změny
```

**Jak změnit primitivní hodnotu přes parametr?** Zabalit do objektu:
```java
void increment(int[] x) { x[0]++; }
int[] a = {5}; increment(a);
System.out.println(a[0]); // 6
```

### Odkazem (sdílením) — objekty v Javě
Předává se odkaz na objekt. Stav objektu lze měnit; referenci samotnou přesměrovat nelze.

> ⚠️ Přesně vzato Java předává **vždy hodnotou**: u objektů se předá **kopie odkazu**. Skutečné předání odkazem (C++ `&`, C# `ref`) by dovolilo přesměrovat i proměnnou volajícího.

```java
void addItem(List<String> list) { list.add("hello"); } // ✅ modifikuje originál

void reassign(List<String> list) { list = new ArrayList<>(); } // ❌ jen lokální kopie odkazu
```

### Ostatní způsoby (pro kontext)
- **Jménem** — výraz se vyhodnotí až při použití (lazy), oproti **call-by-need**, kterou využívá Haskell, se hodnota vyhodnotí při každém použití; simulace v Javě přes `Supplier<T>`
- **Výsledkem (out)** — hodnota se zkopíruje zpět; C# `out` parametry; Java přímou podporu nemá
- **Hodnotou-výsledkem (in-out)** — kombinace obou

| Způsob | Kopie dovnitř | Kopie ven | Java |
|---|---|---|---|
| Hodnotou | ✅ | ❌ | ✅ primitivy |
| Odkazem | ✅ odkaz | — | ✅ objekty |
| Výsledkem | ❌ | ✅ | ❌ |
| Hodnotou-výsledkem | ✅ | ✅ | ❌ |

---

## 4. Výjimky

**Výjimka** je objekt nesoucí informace o chybě za běhu. Odděluje chybovou logiku od hlavní logiky a umožňuje propagaci chyby nahoru po call-stacku.

**Výhody:** robustnější kód, čistší oddělení chyb. **Nevýhody:** obsluha je relativně drahá.

### Checked vs. Unchecked

| | Checked | Unchecked |
|---|---|---|
| Dědí z | `Exception` (mimo `RuntimeException`) | `RuntimeException` |
| Kompilátor vyžaduje | `throws` nebo try-catch | nic |
| Kdy použít | předvídatelné chyby (soubor, síť) | programátorské chyby (null, index) |

```java
// Vlastní checked výjimka
public class InsufficientFundsException extends Exception {
    public InsufficientFundsException(double missing) {
        super("Chybí: " + missing + " Kč");
    }
}

public class BankAccount {
    private double balance;
    public BankAccount(double b) { this.balance = b; }

    public void withdraw(double amount) throws InsufficientFundsException {
        if (amount > balance) throw new InsufficientFundsException(amount - balance);
        balance -= amount;
    }
}

// Použití
try {
    account.withdraw(150.0);
} catch (InsufficientFundsException e) {
    System.out.println(e.getMessage());
} finally {
    System.out.println("Provede se vždy."); // i při výjimce
}
```

**Propagace:** výjimka vznikne hluboko v call-stacku, JVM prochází zásobník nahoru a hledá první `catch`. Pokud nenajde, program selže.

---

## 5. OOP — třída, objekt, paměť

**OOP** je paradigma modelující systémy jako objekty komunikující voláním metod. Kód je přidružen k datům (metody jsou zapouzdřeny v objektech).
**Čtyři principy:** abstrakce, zapouzdření, dědičnost, polymorfismus.

### Třída vs. objekt

**Třída** = šablona/typ; definuje strukturu a chování. Existuje jednou (v Metaspace JVM). Obsahuje atributy, metody, konstruktory (+ eventy v C#).

**Objekt** = konkrétní instance třídy; má vlastní stav; žije na **haldě (heap)**. Z jedné třídy lze vytvořit libovolně instancí.

```java
public class Dog {
    String name;           // instanční atribut — každý objekt má vlastní (na heap)
    static int count = 0;  // statický atribut — sdílený všemi instancemi

    public Dog(String name) { this.name = name; count++; }
}

Dog rex  = new Dog("Rex");   // na heap: {name="Rex"}
Dog fifi = new Dog("Fifi");  // na heap: {name="Fifi"}
System.out.println(Dog.count); // 2 — přístup přes třídu, ne instanci
```

**Stack** drží reference na objekty (a primitivní lokální proměnné). **Heap** drží samotné objekty. **Metaspace** drží definice tříd (metadata, kód metod). Hodnoty statických atributů jsou od Javy 8 na haldě.

### Static metoda
Patří třídě, ne instanci. **Nemá přístup k `this`** ani instančním atributům.

```java
public static int max(int a, int b) { return a > b ? a : b; }
MathUtils.max(3, 7); // volání bez instance
```

### Co se děje při `new Dog("Rex")`
1. Alokace paměti na heapu
2. Inicializace atributů výchozími hodnotami (`0`, `null`, `false`)
3. Volání konstruktoru
4. Vrácení reference (uloží se na stack)

### Konstruktor
Speciální metoda — stejné jméno jako třída, žádný návratový typ. Volá se při `new`.

```java
public class Person {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age  = age;
    }

    public Person(String name) { this(name, 0); } // delegace na jiný konstruktor
}
```

Konstruktor potomka nejdřív volá `super(...)`. Nenapíšeme-li ho, kompilátor doplní `super()`, což projde, jen má-li rodič bezparametrický konstruktor.

---

## 6. Zapouzdření

**Zapouzdření** spojuje data a operace pod jedním jménem a **skrývá implementační detaily**. Okolní kód komunikuje jen přes definované veřejné rozhraní (metody).

### Modifikátory přístupu

| Modifikátor        | Vlastní třída | Stejný balíček | Potomek (jiný bal.) | Kdekoliv |
| ------------------ | ------------- | -------------- | ------------------- | -------- |
| `private`          | ✅             | ❌              | ❌                   | ❌        |
| bez mod. - package | ✅             | ✅              | ❌                   | ❌        |
| `protected`        | ✅             | ✅              | ✅                   | ❌        |
| `public`           | ✅             | ✅              | ✅                   | ✅        |

```java
public class BankAccount {
    private double balance;      // jen tato třída
    protected String owner;      // tato třída + potomci + stejný balíček
    public String accountNumber; // kdekoliv

    public double getBalance() { return balance; } // kontrolovaný přístup

    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Musí být kladné");
        balance += amount;
    }
}

// Potomek v jiném balíčku:
public class PremiumAccount extends BankAccount {
    public void info() {
        System.out.println(owner);         // ✅ protected
        // System.out.println(balance);    // ❌ private — ani potomek
        System.out.println(getBalance());  // ✅ přes public metodu
    }
}
```

---

## 7. Dědičnost

**Dědičnost** umožňuje definovat novou třídu na základě existující — potomek přebírá `public` a `protected` členy rodiče. Tvoří stromovou hierarchii.

```java
public class Animal {
    protected String name;
    public Animal(String name) { this.name = name; }
    public void speak() { System.out.println(name + " vydává zvuk."); }
}

public class Dog extends Animal {
    public Dog(String name) {
        super(name);   // zde povinné — Animal nemá bezparametrický konstruktor
    }

    @Override          // přepíše metodu rodiče
    public void speak() { System.out.println(name + " štěká."); }
}
```

### Overriding vs. Overloading

| | Overriding (přepisování) | Overloading (přetěžování) |
|---|---|---|
| Signatura | stejná | různé parametry |
| Kdy se vybírá | **za běhu** (dynamická vazba) | **při překladu** |
| Vztah tříd | rodič–potomek | tatáž třída |
| Anotace | `@Override` | — |

```java
// Overloading — stejná třída, různé parametry
void print(String s) { ... }
void print(int n)    { ... }

// Overriding — potomek přepisuje
Animal a = new Dog("Rex");
a.speak(); // → "Rex štěká." (Dog.speak, ne Animal.speak)
```

### LSP — Liskov Substitution Principle
Potomka musím moci použít všude, kde se používá rodič, bez narušení chování.

```java
// Porušení LSP: Square rozšiřuje Rectangle, ale mění jeho kontrakt
Rectangle r = new Square();
r.setWidth(5); r.setHeight(3);
r.area(); // očekáváme 15, dostaneme 9 → LSP porušeno
```

### Vícenásobná dědičnost a diamond problém
Java zakazuje dědičnost z více tříd — třída může dědit jen z **jedné** třídy, ale implementovat **více rozhraní**.

---

## 8. Polymorfismus a dynamická vazba

**Polymorfismus** umožňuje volání různých implementací metody v závislosti na skutečném typu objektu.

### Druhy
- **Ad-hoc (přetěžování)** — různé parametry, výběr při překladu
- **Podtypový (přepisování)** — potomek přepisuje metodu, výběr za běhu — typický OOP polymorfismus
- **Parametrický (generika)** — kód funguje pro libovolný typ

### Virtuální metody a dynamická vazba
V Javě jsou **všechny metody kromě statických, finálních a privátních virtuální** — JVM vždy volá implementaci odpovídající skutečnému typu objektu (ne deklarovanému). V C++ je nutné `virtual` explicitně.

```java
Animal a = new Dog("Rex"); // deklarovaný typ: Animal, skutečný typ: Dog
a.speak();                 // → Dog.speak() — JVM rozhoduje za běhu (vtable)
```

Každý objekt nese odkaz na **vtable** své třídy — tabulku s ukazateli na správné implementace metod.

```java
// Polymorfismus v praxi
List<Animal> zoo = List.of(new Dog("Rex"), new Cat("Micka"));
for (Animal a : zoo) {
    a.speak(); // každý zavolá svoji implementaci
}
// Rex štěká.
// Micka mňouká.
```

---

## 9. Abstraktní třída a rozhraní

### Abstraktní třída
Označena `abstract` — **nelze instanciovat**. Může mít abstraktní metody (bez těla) i konkrétní. Potomek musí implementovat všechny abstraktní metody.

```java
public abstract class Shape {
    protected String color;
    public Shape(String color) { this.color = color; }

    public abstract double area();   // potomek musí implementovat

    public void describe() {         // sdílená implementace
        System.out.printf("%s: plocha=%.2f%n", getClass().getSimpleName(), area());
    }
}

public class Circle extends Shape {
    private double radius;
    public Circle(double r, String c) { super(c); this.radius = r; }

    @Override
    public double area() { return Math.PI * radius * radius; }
}

Shape s = new Circle(5, "red"); // ✅
// new Shape("red");            // ❌ nelze instanciovat
s.describe();                   // Circle: plocha=78.54
```

### Rozhraní
Čistá smlouva — definuje **co** objekt umí, ne jak. Třída může implementovat více rozhraní.

```java
public interface Drawable {
    void draw();                           // implicitně public abstract
    default String getType() { return "?"; } // default — má implementaci, lze přepsat
    static void info() { ... }             // static — nelze přepsat
}

public class Circle extends Shape implements Drawable, Resizable {
    @Override public void draw() { System.out.println("Kreslím kruh."); }
    @Override public double area() { return Math.PI * radius * radius; }
}
```

### Srovnání: abstraktní třída vs. rozhraní

| | Abstraktní třída | Rozhraní |
|---|---|---|
| Stav (atributy) | ✅ | ❌ jen konstanty |
| Konstruktor | ✅ | ❌ |
| Vícenásobná dědičnost | ❌ | ✅ |
| Kdy použít | „je druh X" — sdílený stav | „umí X" — smlouva bez stavu |

---

## 10. Generické typy

**Generika** umožňují psát kód nezávislý na konkrétním datovém typu. Typy se kontrolují **při překladu** a dosadí se při použití.

```java
public class Stack<T> {
    private List<T> items = new ArrayList<>();
    public void push(T item) { items.add(item); }
    public T pop() {
        if (items.isEmpty()) throw new RuntimeException("Prázdný zásobník");
        return items.remove(items.size() - 1);
    }
}

Stack<String>  ss = new Stack<>(); ss.push("hello");
Stack<Integer> si = new Stack<>(); si.push(42);
// Bez generik by pop() vracel Object a bylo by nutné explicitní castování
```

### Bounds a wildcards

```java
// Upper bound — T musí být Number nebo potomek; umožňuje čtení
public static <T extends Number> double sum(List<T> list) {
    return list.stream().mapToDouble(Number::doubleValue).sum();
}
sum(List.of(1, 2, 3));   // ✅
sum(List.of(1.5, 2.5));  // ✅

// Wildcard — pro čtení (? extends) nebo zápis (? super)
void print(List<? extends Number> list) { ... }     // čte — Producer Extends
void fill(List<? super Integer> list)   { list.add(1); } // zapisuje — Consumer Super
```

**Důležitá past:** `List<Integer>` **není** podtypem `List<Number>`. Wildcard `? extends Number` to řeší.

**Type erasure:** za běhu jsou `Stack<String>` i `Stack<Integer>` jen `Stack` — generický typ existuje pouze při překladu.

---

## Extra

### SOLID principy (stručně)
Pět principů návrhu OOP kódu. Nejčastěji zkoušené:

- **S** — Single Responsibility: třída má jeden důvod ke změně
- **O** — Open/Closed: otevřeno pro rozšíření, uzavřeno pro modifikaci (přidej třídu, neupravuj existující)
- **L** — Liskov Substitution: potomek neporuší kontrakt rodiče (viz Square/Rectangle)
- **I** — Interface Segregation: raději více malých rozhraní než jedno velké, třída by neměla využívat jen část metod z rozhraní
- **D** — Dependency Inversion: závisej na abstrakcích, ne na konkrétních implementacích (dependency injection), např. při CRUD operacích pracovat s abstraktní Database interface/abs. třídou místo přímo s konkrétní implementací

### Event-driven programming
Tok programu řídí **události** (klik, příchod zprávy, timer). Události se řadí do fronty, zpracovávají je **listenery** mimo hlavní vlákno — aplikace nezamrzá.

```java
button.addActionListener(e -> System.out.println("Kliknuto!"));
```

Eventy jsou také **členem třídy** (zejm. C#) — mechanismus pro oznámení odběratelům o změně stavu.

### Virtuální metody v C++ vs. Java
V C++ jsou metody výchozně **nevirtualní** — `virtual` musíš napsat explicitně. V Javě jsou virtuální automaticky všechny kromě statických, finálních a privátních. `final` v Javě zabrání přepisování.

### Wildcards — PECS
**Producer Extends, Consumer Super** — mnemotechnická pomůcka:
- Čteš z kolekce (produkuješ hodnoty) → `? extends T`
- Píšeš do kolekce (konzumuješ hodnoty) → `? super T`

### Boxing / Autoboxing
Automatická konverze mezi primitivním typem a jeho objektovým obalem (`int` ↔ `Integer`). Potřebné pro generika (kolekce pracují jen s objekty).

### Garbage collector a destruktory
Java nemá destruktory — paměť uvolňuje GC automaticky. C++ má explicitní destruktory volané při zániku objektu. `finalize()` v Javě je deprecated a nespolehlivé — nepoužívat.
