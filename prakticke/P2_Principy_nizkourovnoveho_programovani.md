# P2 — Principy nízkoúrovňového programování

> **Zadání:** Paměťový model programu; správa paměti, dynamická alokace, práce s uživatelskými datovými strukturami. Nízkoúrovňová práce s pamětí, ukazatel, pole a ukazatelová aritmetika. Způsoby ladění programu (debugging). *(PB071, PB111)*

---

## 1. Paměťový model programu

Paměť je adresovatelná sekvence bajtů. Každá entita v paměti má adresu svého **prvního bajtu**. Délka adresy závisí na platformě: 32-bit → 4 B, 64-bit → 8 B.

Paměť běžícího programu je rozdělena do segmentů:

| Segment                             | Co se tam ukládá                                                                                                                                                              |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Text**                            | Zkompilované instrukce (read-only)                                                                                                                                            |
| **Stack (zásobník)**                | Lokální proměnné, parametry funkcí, návratové adresy                                                                                                                          |
| **Heap (halda)**                    | Dynamicky alokovaná paměť (`malloc` apod.)                                                                                                                                    |
| **Initialized data** (.data)        | Inicializované globální proměnné a statické proměnné (hodnoty obou se zachovávají po celou dobu programu, ale statické jsou přístupné jen z rozsahu, kde jsou definované)     |
| **BSS** (= Block Started by Symbol) | Neinicializované nebo nulované globální proměnné (nespotřebovává místo ve spustitelném souboru, víme jen kolik paměti budou potřebovat; alokované a nulované OS při spuštění) |

Stack roste od vysokých adres dolů, heap roste nahoru. Mezi nimi je volný prostor.

```
high │  stack ↓  │  ← roste dolů
     │           │
     │  heap  ↑  │  ← roste nahoru
     │  BSS      │
     │  data     │
low  │  text     │
```

### Stack frame

Při každém volání funkce vznikne na zásobníku **stack frame** s: návratovou adresou, uloženými registry, parametry funkce a lokálními proměnnými. Po návratu se frame zruší.

```c
int soucet(int a, int b) {
    int vysledek = a + b;  // lokální proměnná — na stacku
    return vysledek;
}
```

Stack má pevně daný limit (Linux: ~8 MB, Windows: ~1 MB). Halda je omezena jen dostupnou virtuální pamětí. Důvod: každé vlákno má vlastní stack, takže velké stacky by zabraly mnoho adresního prostoru; limit navíc včas zastaví nekonečnou rekurzi.

> ⚠️ **Stack overflow** — příliš hluboká rekurze přeteče stack → segmentation fault.

---

## 2. Ukazatele a ukazatelová aritmetika

V C pracujeme s pamětí **nízkoúrovňově** — pracujeme s adresami přímo přes ukazatele, bez abstrakcí jako garbage collector. Víme tedy, kde co přesně leží, a na adresy přistupujeme přímo.

**Ukazatel** je proměnná, jejíž hodnotou je adresa místa v paměti. Adresa vždy ukazuje na **začátek** daného bloku/proměnné.

```c
int x = 42;
int* px = &x;   // & vrátí adresu proměnné x
*px = 10;       // * dereferencuje — přistoupí k hodnotě na adrese
// x je nyní 10
```

Operátory:
- `&proměnná` → adresa proměnné (typ `T*`)
- `*ukazatel` → hodnota na adrese (dereference)

### Ukazatelová aritmetika

Přičtení `n` k ukazateli posune adresu o `n × sizeof(typ)` bajtů — ne o `n` bajtů!

```c
int arr[5] = {10, 20, 30, 40, 50};
int* p = arr;       // p ukazuje na arr[0]
p = p + 2;          // p ukazuje na arr[2] (posun o 2×4 = 8 bajtů)
int diff = p - arr; // rozdíl ukazatelů = počet prvků (= 2)
```

Výrazy `arr[i]` a `*(arr + i)` jsou ekvivalentní.

### Speciální ukazatele

- **`NULL`** (`#define NULL ((void*)0)`) — ukazatel na adresu 0; dereference → segfault. Inicializovat vždy jako `int* p = NULL;`.
- **`void*`** — ukazatel bez znalosti typu. Nelze dereferencovat ani s ním počítat (kompilátor nezná `sizeof` pointovaného typu). Velikost je stejná jako každý jiný ukazatel: 4 B (32-bit) nebo 8 B (64-bit).
- **Funkční ukazatel** — ukazatel na kód funkce, umožňuje předávat funkci jako parametr.

```c
int secti(int a, int b) { return a + b; }
int (*op)(int, int) = secti;
int vysledek = op(3, 4);  // volání přes funkční ukazatel
```

---

## 3. Pole

Pole je **kontinuální blok paměti** pro prvky stejného typu. Velikost je známá při překladu; lokální pole leží na stacku, globální a statické v .data nebo BSS. **Meze nejsou hlídané** — přístup mimo pole je nedefinované chování.

```c
int arr[5] = {1, 2, 3, 4, 5};
// arr[i] == *(arr + i)  — ekvivalentní zápisy
```

Název pole bez indexu je adresa prvního prvku. Při předání funkci se pole „rozpadá" na ukazatel → délku musíme předat zvlášť.

```c
void print(int* arr, int size) { /* ... */ }
print(arr, 5);
```

### Vícerozměrná pole

Překladač ukládá vícerozměrné pole lineárně v paměti (row-major). Pro `int arr[R][C]`:

```
arr[i][j]  ==  *(&arr[0][0] + i*C + j)
```

### Řetězce

Řetězec je pole `char`ů ukončené **`'\0'`** (nulovým bajtem). Standardní funkce: `strlen`, `strcpy`, `strcat`, `strcmp` (`<string.h>`).

```c
char s[6] = "ahoj"; // 'a','h','o','j','\0','\0' — 4 znaky + terminátor, zbytek nuly
```

> ⚠️ `strcpy` nekontroluje délku → buffer overflow. Bezpečnější: `snprintf`, případně `strncpy` (pozor, nemusí doplnit koncovou `'\0'`).

`char *s = "ahoj"` je stringový literál, nejde přepisovat (read-only).

---

## 4. Dynamická paměť

Dynamická alokace umožňuje programu přizpůsobit spotřebu paměti **za běhu** (např. načíst soubor neznámé délky). Probíhá na **haldě**. Na rozdíl od stacku se paměť na haldě **neuvolňuje automaticky** — musíme ji spravovat ručně.

### Funkce pro alokaci

```c
// Alokuje n bajtů, neinicializovaných. Vrací void* nebo NULL při selhání.
void* malloc(size_t n);

// Alokuje n×sizeItem bajtů, inicializuje nulami. Vrací void* nebo NULL.
void* calloc(size_t n, size_t sizeItem);
// odpovídá p = malloc(n * sizeItem); + memset(p, 0, n * sizeItem);

// Změní velikost bloku, obsah zachová. Vrací void* (může být nová adresa!) nebo NULL.
// Pokud ptr == NULL, chová se jako malloc. Chování pro size = 0 závisí na implementaci (od C23 nedefinované), nespoléhat. Při selhání původní blok nezruší.
void* realloc(void* ptr, size_t size);

// Uvolní blok. Nemaže obsah, jen označí paměť jako volnou.
void free(void* ptr);
```

> 💡 **`sizeof` je operátor, ne funkce** — vyhodnocuje se při překladu, ne za běhu: `sizeof(int)`, nebo `sizeof x` (bez závorek u proměnné).

> 💡 **`malloc` vrací `void*`** — v C není nutné přetypovávat, ale je to možné: `int* p = (int*) malloc(n * sizeof(int));`

### Typické použití

```c
int n = 100;
int* pole = malloc(n * sizeof(int));
if (pole == NULL) { /* selhání — ošetřit! */ return -1; }

// ... práce s polem ...

free(pole);
pole = NULL;  // dobrý zvyk: zabrání use-after-free
```

### Rozšíření pole přes realloc

```c
int* tmp = realloc(pole, new_capacity * sizeof(int));
if (tmp == NULL) {
    free(pole);   // původní pole stále platí, uvolníme ho
    return -1;
}
pole = tmp;       // realloc mohl přesunout blok na nové místo
```

> ⚠️ Nikdy `pole = realloc(pole, ...)` — při selhání vrátí NULL a ztratíte původní ukazatel.

### Časté chyby

| Chyba                              | Důsledek                                                                 |
| ---------------------------------- | ------------------------------------------------------------------------ |
| Zapomenutý `free`                  | **Memory leak** — narůstá spotřeba RAM; OS uvolní až po ukončení procesu |
| Přístup po `free` (use-after-free) | Nedefinované chování, čtení cizích dat                                   |
| Double-free                        | Poškození interních struktur alokátoru → crash nebo nedefinované chování |
| `pole = realloc(...)` bez tmp      | Při selhání ztráta původního ukazatele → memory leak                     |
| Přístup mimo alokovaný blok        | Segfault (jiná stránka) nebo tiché přepsání cizích dat (stejná stránka)  |

---

## 5. Uživatelské datové struktury

Obecně, pokud vytváříme objekt daného typu ve funkci a chceme pak využívat i mimo rámec funkce, je nutné objekt alokovat dynamicky (pokud má daný objekt i sám ukazatele na haldu, je třeba nejdřív zavolat `free` na ně, a až pak na daný object, jinak memory leak).

### struct

Datový typ s pojmenovanými položkami. Velikost je statická a zarovnaná (padding) → `sizeof(struct)` se nemusí nutně rovnat součtu jednotlivých složek.

```c
struct bod {
    int x;   // 4 B
    int y;   // 4 B
};           // sizeof == 8 B (žádný padding — stejné typy)

struct avatar {
    char nick[31]; // 31 B
    // 1 B padding
    int energy;    // 4 B
};                 // sizeof == 36 B
```

Přístup: `a.x` přes hodnotu, `p->x` přes ukazatel (ekvivalent `(*p).x`).

### Plytká vs. hluboká kopie

- **Plytká kopie** (přiřazení `=`): zkopíruje hodnoty polí struktury, ale ukazatele uvnitř struktury ukazují na stejná data (zkopírovaly se pouze adresy v ukazatelích).
- **Hluboká kopie** (`malloc` + `memcpy`): alokuje novou paměť a zkopíruje i pointovaná data.

```c
// Plytká — obě sdílí stejný nick buffer!
struct avatar b = a;

// Hluboká kopie ukazatele uvnitř struktury:
char* kopie = malloc(strlen(original) + 1);  // strlen vrací délku bez konc. \0
memcpy(kopie, original, strlen(original) + 1);
```

> ⚠️ Předání struktury funkcí hodnotou vytvoří plytkou kopii. Pokud struktura obsahuje ukazatel na haldu, obě kopie sdílí ta samá data → nebezpečí double-free.

### enum, union, typedef

```c
enum smer { SEVER, JIH, VYCHOD, ZAPAD };  // vnitřně int; SEVER=0, JIH=1...
enum smer s = SEVER;

union cislo {         // všechny položky na stejném místě v paměti
    int   i;          // velikost = max(sizeof položek)
    float f;
};

union byte_num {     // v C lze číst i jinou položku, než do které jsme zapsali:
	int     i;       // bajty se jen interpretují jako jiný typ.
	char    c[4];    // V C++ je to nedefinované chování.
};

typedef struct bod bod_t;  // alias pro typ
```

---

## 6. Způsoby ladění programu (debugging)

**Ladění** = nalezení a odstranění příčiny chybného chování programu.

**Postup:** (1) chybu spolehlivě **reprodukuj**, (2) **zmenši** vstup a kód, na kterém nastává, (3) najdi místo, kde se skutečný stav poprvé liší od očekávaného, (4) oprav **příčinu**, ne příznak, (5) přidej test, aby se chyba nevrátila.

**Přehled metod:**

| Metoda | Kdy | Omezení |
|---|---|---|
| **Varování překladače** (`-Wall -Wextra -Werror`) | vždy, chyby odhalí ještě před spuštěním | jen staticky zjistitelné |
| **Ladicí výpisy** (`fprintf(stderr, …)`) | rychlé ověření hypotézy, souběžné programy | nutná rekompilace; `stdout` je bufferovaný, výpis se před pádem nemusí objevit |
| **`assert(podmínka)`** | kontrola invariantů, pád co nejblíž příčině | vypne se makrem `NDEBUG`, nepatří na kontrolu vstupu |
| **Debugger** (gdb, lldb) | zkoumání stavu za běhu nebo po pádu | může změnit časování (*heisenbug*) |
| **Dynamická analýza** (Valgrind, sanitizery) | chyby práce s pamětí | zpomalení, vidí jen provedené cesty |
| **Statická analýza** (cppcheck, clang-tidy) | bez spuštění | falešné poplachy |

### Debugger gdb

Program je třeba přeložit s ladicími informacemi (`-g`) a ideálně bez optimalizací (`-O0`).

| Příkaz | Význam |
|---|---|
| `break main.c:42`, `break f if x > 10` | breakpoint, podmíněný breakpoint |
| `run`, `continue` | spustit, pokračovat |
| `next` / `step` / `finish` | další řádek / vstoupit do funkce / doběhnout do konce funkce |
| `print x`, `print *p` | hodnota výrazu |
| `backtrace` (`bt`) | zásobník volání — **první příkaz po pádu** |
| `watch x` | zastavit při změně hodnoty |
| `x/4xw p` | vypsat paměť od adresy `p` |

**Post-mortem ladění:** po pádu může OS uložit obraz paměti procesu (**core dump**), otevře se `gdb ./prog core`.

**Debugger** umožňuje program přerušit, krokovat instrukci po instrukci a zkoumat hodnoty proměnných, obsah zásobníku i haldy.

Typy breakpointů: **běžný** (zastaví vždy), **podmíněný** (zastaví jen při splnění podmínky), **watchpoint** (zastaví při změně dané adresy v paměti, vyžaduje HW podporu).

| Nástroj | Jak se použije | Co zachytí | Nevýhody |
|---|---|---|---|
| **Valgrind** | `valgrind --leak-check=full ./prog` — bez rekompilace | Memory leaky, use-after-free, čtení neinicializované paměti | 10–50× pomalejší |
| **AddressSanitizer (ASan)** | `-fsanitize=address` při kompilaci | Buffer overflow, use-after-free, double-free | Vyžaduje rekompilaci, ~2× pomalejší |
| **UBSan** | `-fsanitize=undefined` při kompilaci | Integer overflow, NULL dereference, špatné zarovnání | Vyžaduje rekompilaci |

```bash
gcc -g -o prog prog.c && valgrind --leak-check=full ./prog
gcc -g -fsanitize=address,undefined -o prog prog.c && ./prog
```

---

## Extra

### Stránkování a jak ho interně využívá malloc

OS spravuje paměť po **stránkách** (typicky 4 KB). Mapování virtuálních stránek na fyzické rámce RAM zajišťuje stránkovací tabulka — díky tomu jsou procesy od sebe izolovány a fyzická RAM nemusí být kontiguální.

`malloc` nevolá syscall pro každou alokaci (bylo by pomalé). Místo toho si od OS vyžádá větší bloky stránek přes `brk`/`mmap` a ty sám dělí. `free` vrátí paměť alokátoru (ne nutně OS) — proto `free` nemusí zmenšit paměťový otisk procesu.

### Paměťový aliasing a strict aliasing

**Paměťový aliasing**: na stejné místo v paměti ukazuje více ukazatelů různých typů. Každý si paměť interpretuje jinak → možná ztráta přesnosti nebo nečekané hodnoty.

**Strict aliasing**: pravidlo C standardu — dvě proměnné různého typu nesmí ukazovat na stejné místo (výjimka: `char*`). Umožňuje kompilátoru optimalizace. Lze vypnout: `gcc -fno-strict-aliasing`.

### Bitové operátory a flagy

Bitové operátory (`&`, `|`, `^`, `~`, `<<`, `>>`) umožňují ukládat sadu booleovských příznaků do jediného integeru:

```c
#define FLAG_READ    0x01
#define FLAG_WRITE   0x02
int prava = FLAG_READ | FLAG_WRITE;
if (prava & FLAG_READ) { /* čtení povoleno */ }
```

### const a jeho obejití

`const` říká překladači, že se hodnota nemění — přidává statickou kontrolu, ne HW ochranu. Lze obejít přes ukazatel bez kvalifikátoru (nedefinované chování):

```c
void foo(const int* p) {
    int* q = (int*)p; // warning
    *q = 42;          // technicky UB, ale projde
}
```

### Datové typy v C

Standardní (základní) typy a jejich typická velikost na běžných 64-bitových platformách. Přesná velikost závisí na platformě a kompilátoru — garantována jsou jen minima standardu.

| Typ | Typická velikost | Rozsah (signed) | Poznámka |
|---|---|---|---|
| `char` | 1 B | −128 až 127 | Může být signed nebo unsigned dle platformy |
| `short` | 2 B | −32 768 až 32 767 | |
| `int` | 4 B | −2 147 483 648 až 2 147 483 647 | |
| `long` | 4 B (Win) / 8 B (Linux) | závisí na platformě | Pozor na rozdíl Windows vs. Linux! |
| `long long` | 8 B | −2⁶³ až 2⁶³−1 | |
| `float` | 4 B | ~±3.4 × 10³⁸ | IEEE 754, ~7 platných číslic |
| `double` | 8 B | ~±1.8 × 10³⁰⁸ | IEEE 754, ~15 platných číslic |
| `bool` | 1 B | 0 nebo 1 | `#include <stdbool.h>` |
| `void*` | 4 B / 8 B | — | Stejná velikost jako každý jiný ukazatel |

**Modifikátory:** `signed` / `unsigned` mění interpretaci znaménka (ne velikost). `short` / `long` / `long long` mění velikost.

```c
unsigned int x = 4294967295u;  // max hodnota unsigned int (2³²−1)
signed char  c = -1;           // −1 jako signed char
```

Pro platformně nezávislý kód: `<stdint.h>` nabízí typy s garantovanou velikostí: `int8_t`, `int16_t`, `int32_t`, `int64_t` (a jejich `uint` varianty).
