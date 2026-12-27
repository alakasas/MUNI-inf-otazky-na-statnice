# T9 — Návrh algoritmů

> **Zadání:** Metoda rozděl a panuj, výhody a nevýhody použití rekurze, odstranění rekurze. Vysvětlení principů a implementace řadících rekurzivních algoritmů. Vztah rekurze a matematické indukce. *(IB002, IB015)*

---

## 1. Rekurze

**Definice:** Rekurze je definice funkce pomocí sebe sama. Rekurzivní algoritmus řeší problém tak, že volá sám sebe s menším vstupem, dokud nenarazí na **zarážku** — triviální případ se známým výsledkem. Každé volání se uloží na **zásobník volání** (*call stack*), ze kterého se po dosažení zarážky postupně vracíme.

### Typy rekurze

- **Přímá** — funkce volá přímo sebe sama (např. faktoriál)
- **Nepřímá** — funkce A volá B, B volá A
- **Tail rekurze (koncová)** — rekurzivní volání je **poslední operací** funkce; po jeho návratu funkce nic dalšího neprovádí → kompilátor může znovupoužít současný stack frame místo vytvoření nového (**TCO — tail call optimization**), čímž dosáhne konstantní paměti zásobníku. V praxi: GCC/Clang při `-O2`/`-O3`; Java TCO záměrně neprovádí (kvůli stack traces a výjimkám) — převod na iteraci musíš udělat ručně.

**Klíčová zkouška: je kód tail rekurzivní?**

```java
// NENÍ tail rekurze — po návratu factorial(n-1) se musí provést násobení n*
public static long factorial(int n) {
    if (n == 0) return 1;
    return n * factorial(n - 1);
}

// JE tail rekurze — volání je posledním příkazem, výsledek nese akumulátor
public static long factorialTail(int n, long acc) {
    if (n == 0) return acc;
    return factorialTail(n - 1, n * acc);
}
// Volání: factorialTail(5, 1)

// Iterativní verze (tail rekurze → cyklus)
public static long factorialIter(int n) {
    long result = 1;
    while (n > 0) { result *= n; n--; }
    return result;
}
```

### Výhody a nevýhody

|           | Rekurze                                       | Iterace            |
| --------- | --------------------------------------------- | ------------------ |
| Čitelnost | ✅ Přirozená pro stromy, grafy, Rozděl a panuj | ❌ Může být složitá |
| Paměť     | ❌ Zásobník roste — riziko **stack overflow**  | ✅ Konstantní       |
| Rychlost  | ❌ Overhead volání funkce                      | ✅ Rychlejší        |

**Fakt:** Každý rekurzivní algoritmus lze převést na iterativní.

### Odstranění rekurze

1. **Tail rekurze → cyklus** (přímá náhrada, viz příklad výše)
2. **Obecná rekurze → explicitní zásobník** — místo call stacku si vedeme vlastní datovou strukturu

```
// DFS s explicitním zásobníkem
function dfsIterative(graph, start):
    stack = [start]
    visited = {}
    while stack not empty:
        node = stack.pop()
        if node not in visited:
            visited.add(node)
            for neighbor in graph[node]: stack.push(neighbor)
```

---

## 2. Rozděl a Panuj (Divide and Conquer)

**Definice:** Rekurzivní metoda řešení problémů jejich rozdělením na menší podproblémy stejného druhu.

**Tři kroky:**
1. **Divide** — rozděl problém na podproblémy
2. **Conquer** — rekurzivně vyřeš každý podproblém (nebo přímo, je-li triviální)
3. **Combine** — zkombinuj výsledky do výsledku původního problému

**Výhody:** často nižší složitost (např. $n\log n$ místo $n^2$), paralelizovatelnost, dostatečně zmenšený podproblém se může celý vejít do cache a v ní vyřešit.
**Nevýhody:** Overhead rekurze, složitější ladění, pro malé vstupy může být horší než iterace (proto je možné vytvořit hybridní algoritmy, které malé vstupy řeší iterativně - zarážka je výše než u triviálního případu).

Příklady algoritmů: merge sort, quick sort, binární vyhledávání (to místo rozdělování na problémy daný problém zmenšuje, takže spíše "Sniž a Panuj" — "Decrease and Conquer").

---

## 3. Řadící algoritmy

Řadící algoritmus vezme posloupnost a vrátí ji seřazenou.

**Klíčové pojmy:**
- **Stabilní** — zachovává pořadí stejných prvků
- **In situ** — potřebuje jen $O(1)$ extra paměti

### Přehled
| Algoritmus     | Nejhorší           | Průměrný           | Stabilní | In situ | Prostorová složitost              |
| -------------- | ------------------ | ------------------ | -------- | ------- | --------------------------------- |
| Insertion sort | $\Theta(n^2)$      | $\Theta(n^2)$      | ✅        | ✅       | $O(1)$                            |
| Selection sort | $\Theta(n^2)$      | $\Theta(n^2)$      | ❌        | ✅       | $O(1)$                            |
| Merge sort     | $\Theta(n \log n)$ | $\Theta(n \log n)$ | ✅        | ❌       | $O(n)$ - stačí jedno pomocné pole |
| Quick sort     | $\Theta(n^2)$      | $\Theta(n \log n)$ | závisí   | závisí  | zásobník $O(\log n)$ průměrně, $O(n)$ nejhůř |
| Heap sort      | $\Theta(n \log n)$ | $\Theta(n \log n)$ | ❌        | ✅       | $O(1)$                            |
| Counting sort* | $\Theta(k+n)$      | $\Theta(k+n)$      | ✅        | ❌       | $O(k + n)$                        |
*\* Counting sort není komparativní algoritmus (při třídění neporovnává jednotlivé prvky mezi sebou), proto prolomí dolní hranici složitosti komparativních algoritmů.*
### Merge sort — Rozděl a Panuj

Rozdělí pole na dvě poloviny, každou rekurzivně seřadí, pak **sleje** dvě seřazené části.

```
function mergeSort(A):
    if len(A) <= 1: return A             // zarážka
    mid = len(A) / 2
    left  = mergeSort(A[0..mid-1])      // Divide + Conquer
    right = mergeSort(A[mid..end])      // Divide + Conquer
    return merge(left, right)           // Combine

function merge(L, R):
    result = []; i = 0; j = 0
    while i < len(L) and j < len(R):
        if L[i] <= R[j]: result.append(L[i]); i++
        else:             result.append(R[j]); j++
    result += L[i:]; result += R[j:]    // zbytek
    return result
```

**Vizualizace (n = 8):**
```
[5 3 8 1 4 2 7 6]
       ↓ rozděl
[5 3 8 1] | [4 2 7 6]
       ↓ rekurzivně seřaď
[1 3 5 8] | [2 4 6 7]
       ↓ slij
[1 2 3 4 5 6 7 8]
```

**Vlastnosti:** Stabilní ✅, není in situ ❌ (potřebuje $O(n)$ extra paměti pro merge).

**Složitost — důkaz přes rekurzivní strom:**

Rekurence: $T(n) = 2T(n/2) + \Theta(n)$, kde $\Theta(n)$ je cena merge.

```
Úroveň 0:           cn            → cn
                   /    \
Úroveň 1:       cn/2   cn/2       → cn
                / \     / \
Úroveň 2:    cn/4 ...  ... cn/4   → cn
...
Úroveň log₂n:  c  c  c ... c      → cn
```

- Výška stromu: pole se vždy půlí → **$\log_2 n$ úrovní**
- Práce na každé úrovni: $2^i$ podproblémů velikosti $n/2^i$ → $2^i \cdot c \cdot n/2^i = cn$
- **Celkem:** $cn \cdot (\log_2 n + 1) = \Theta(n \log n)$

### Quick sort — Rozděl a Panuj

Zvolí **pivot**, přeskupí pole tak, aby vlevo byly menší prvky a vpravo větší, pak rekurzivně seřadí obě části.

```
function quickSort(A, l, r):
    if l >= r: return
    // pro zvolení pivotu, např. na náhodném indexu, provést swap(A[i], A[r])
    p = partition(A, l, r)   // vrátí finální pozici pivotu
    quickSort(A, l, p-1)
    quickSort(A, p+1, r)

function partition(A, l, r):   // pivot = A[r]
    i = l // vždy ukazuje na první prvek pravé části - invariant
    for j = l to r-1:
        if A[j] < A[r]: swap(A[i], A[j]); i++
    swap(A[i], A[r])
    return i
```

**Složitost závisí na výběru pivotu:**
- **Nejhorší případ $\Theta(n^2)$:** pivot je vždy min/max (seřazené pole + první prvek jako pivot) → hloubka rekurze $n$
- **Průměrný případ $\Theta(n \log n)$:** pivot blízký mediánu → vyvážené rozdělení

| Strategie            | Složitost nejhorší          | Poznámka                                                                                                   |
| -------------------- | --------------------------- | ---------------------------------------------------------------------------------------------------------- |
| První/poslední prvek | $\Theta(n^2)$               | Špatné na seřazeném vstupu                                                                                 |
| Náhodný prvek        | $\Theta(n^2)$ s niz. pravd. | Bezpečné v praxi                                                                                           |
| Medián z tří         | $\Theta(n^2)$ v extrému     | Dobrý kompromis                                                                                            |
| Introsort            | $\Theta(n \log n)$ vždy     | Quicksort + přepnutí na heapsort při velké hloubce + insertion sort pro malá pole; používá C++ `std::sort` |


**Vlastnosti závisí na implementaci** — standardní varianty (Lomuto, Hoare) nejsou stabilní, jsou in situ. Stabilní varianta potřebuje $O(n)$ extra paměti (místo swapování používá pomocná pole pro partition části) → přestane být in situ.

### Porovnání merge sort vs. quick sort

|                      | Merge sort                                                                        | Quick sort                                                                                                                                             |
| -------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Složitost — nejhorší | $\Theta(n \log n)$ vždy                                                           | $\Theta(n^2)$ (špatný pivot)                                                                                                                           |
| Složitost — průměr   | $\Theta(n \log n)$                                                                | $\Theta(n \log n)$                                                                                                                                     |
| Stabilní             | ✅                                                                                 | závisí                                                                                                                                                 |
| In situ              | ❌ (potřebuje $O(n)$)                                                              | ✅ (standardně)                                                                                                                                         |
| Praxe                | Výborný pro linked listy (přepojování ukazatelů je in situ), garantuje $n \log n$ | Rychlejší v praxi díky malé konstantě (nemusí kopírovat prvky a alokovat paměť) a cache lokalitě (pracuje stále v jednom poli a jen posouvá ukazatele) |

### Nekomparativní algoritmy

Neporovnávají prvky přímo → prolomí dolní mez $\Omega(n \log n)$ komparativního řazení.

- **Counting sort** — počítá výskyty každé hodnoty; funguje pro celá čísla v $[0, k]$; $\Theta(n+k)$
- **Radix sort** — třídí číslici po číslici od nejméně signifikantní; $\Theta(d(n+k))$
- **Bucket sort** — rozdělí do přihrádek, každou seřadí zvlášť; průměr $\Theta(n)$, nejhorší $\Theta(n^2)$

**Podmínka použití:** vstup musí splňovat specifické omezení (celá čísla, omezený rozsah, rovnoměrné rozložení rozdělování do přihrádek). Nefungují na libovolné porovnatelné objekty.

---

## 4. Vztah rekurze a matematické indukce

**Matematická indukce** je technika důkazu tvrzení $T(n)$ pro všechna $n \geq k_0$:
1. **Báze:** dokáže $T(k_0)$
2. **Indukční krok:** z předpokladu $T(k)$ dokáže $T(k+1)$

**Analogie s rekurzí:**

| | Indukce | Rekurze |
|---|---|---|
| Výchozí bod | Báze $T(k_0)$ | Zarážka |
| Přechod | $T(k) \Rightarrow T(k+1)$ | $f(n)$ volá $f(n-1)$ |
| Směr | Zdola nahoru | Shora dolů |

Indukce je standardní nástroj pro **důkaz správnosti rekurzivních algoritmů**: zarážka = báze, rekurzivní krok = indukční krok.

### Důkaz správnosti — merge sort

**Tvrzení:** `mergeSort(A)` vrátí seřazenou permutaci $A$ pro každé pole délky $n \geq 0$.

*(Předpoklad: `merge(L, R)` pro dvě seřazená pole vrátí seřazené pole všech prvků — dokazatelné invariantem cyklu.)*

**Důkaz indukcí podle délky $n$:**

- **Báze** ($n \leq 1$): pole délky 0 nebo 1 je seřazeno, funkce ho vrátí beze změny ✅
- **Indukční předpoklad:** `mergeSort` správně seřadí každé pole délky $< n$
- **Indukční krok** ($n \geq 2$): funkce rozdělí na části délky $\lfloor n/2 \rfloor$ a $\lceil n/2 \rceil$ — obě $< n$. Z IP jsou obě seřazeny. Z předpokladu o `merge` dostaneme seřazené pole všech prvků ✅

---

## Extra

### Formální vlastnosti algoritmu
*(Může padnout jako follow-up ke korektnosti.)*

- **Vstupní podmínka** — vymezuje vstupy, pro které je algoritmus definován
- **Invariant cyklu** — tvrzení platící před a po každé iteraci; slouží k důkazu správnosti cyklů
- **Výstupní podmínka** — jak má výstup odpovídat vstupu
- **Parciální korektnost** — pokud výpočet skončí, výsledek je správný
- **Konvergence** — výpočet vždy skončí
- **Totální korektnost** = parciální korektnost + konvergence

### Asymptotická notace — formální definice
*(Pokud padne dotaz na přesnou definici O/Ω/Θ.)*

$$\mathcal{O}(g) = \{ f \mid \exists c > 0, n_0 : \forall n \geq n_0 : f(n) \leq c \cdot g(n) \}$$
$$\Omega(g) = \{ f \mid \exists c > 0, n_0 : \forall n \geq n_0 : f(n) \geq c \cdot g(n) \}$$
$$\Theta(g) = \mathcal{O}(g) \cap \Omega(g)$$

Posloupnost: $O(1) < O(\log n) < O(n) < O(n \log n) < O(n^2) < O(k^n) < O(n!)$

### Master theorem
*(Rychlá alternativa k rekurzivnímu stromu pro standardní tvary.)*

Pro $T(n) = aT(n/b) + \Theta(n^c)$:

$$T(n) \in \begin{cases} \Theta(n^c) & a < b^c \\ \Theta(n^c \log n) & a = b^c \\ \Theta(n^{\log_b a}) & a > b^c \end{cases}$$

Merge sort: $a=2, b=2, c=1$ → $a = b^c$ → $\Theta(n \log n)$

### Dolní mez komparativního řazení
*(Proč merge sort a heap sort jsou optimální.)*

Každý komparativní algoritmus potřebuje rozlišit $n!$ permutací. Strom rozhodnutí má hloubku $\geq \log_2(n!) = \Theta(n \log n)$. Proto žádný komparativní algoritmus nemůže být asymptoticky rychlejší než $\Theta(n \log n)$.
