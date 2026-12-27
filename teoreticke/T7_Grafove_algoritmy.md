# T7 — Grafové algoritmy

> **Zadání:** Ohodnocené grafy, definice nejkratší cesty, minimální kostry grafu, algoritmy pro hledání nejkratších cest (Dijkstrův, Bellman-Fordův algoritmus) a minimálních koster v grafu. *(IB000, IB002)*

---

## 1. Ohodnocený graf

Ohodnocený graf je trojice $(V, E, w)$, kde $w : E \to \mathbb{R}$ je váhová funkce přiřazující každé hraně reálné číslo.

Intuice: silniční síť, kde váha = délka úseku.

---

## 2. Nejkratší cesta

**Cesta** = posloupnost vrcholů $\langle v_0, v_1, \ldots, v_k \rangle$, kde každé dva sousední vrcholy jsou spojeny hranou. Pokud se vrcholy neopakují, jde o **jednoduchou cestu**.

> ⚠️ Terminologická past: někde se _cesta_ = _sled_ a _jednoduchá cesta_ = _cesta_. Při zkoušce si ujasněte, co komise myslí.

**Délka cesty** v ohodnoceném grafu = součet vah hran: $w(p) = \sum_{i=1}^{k} w(v_{i-1}, v_i)$.

**Nejkratší cesta** z $v_0$ do $v_k$ je cesta $p$ taková, že pro každou jinou cestu $\bar{p}$ platí $w(\bar{p}) \geq w(p)$.

**Nejkratší cesta mezi $u$ a $v$ existuje právě tehdy, když** $v$ je dosažitelný z $u$ a na žádné cestě z $u$ do $v$ není záporný cyklus.
 
Speciální případy:
- $v$ **nedosažitelný** z $u$ → vzdálenost $= +\infty$
- existuje **záporný cyklus** na cestě z $u$ do $v$ → vzdálenost $= -\infty$ (nejkratší cesta není definována)
- jinak → nejkratší cesta existuje a lze ji vždy najít jako jednoduchou.

**Klíčová vlastnost:** Každá podcesta nejkratší cesty je nejkratší cestou _(principle of optimality)_. Díky tomu fungují greedy a DP algoritmy.

---

## 3. Varianty problému nejkratší cesty

| Varianta                          | Poznámka                                         | Algoritmus                                                   |
| --------------------------------- | ------------------------------------------------ | ------------------------------------------------------------ |
| Z jednoho vrcholu do všech (SSSP) | Základní varianta                                | Dijkstra, Bellman-Ford                                       |
| Z jednoho vrcholu do jednoho cíle | Dijkstra zastavíme jakmile vybereme cíl z fronty | Dijkstra                                                     |
| Ze všech vrcholů do jednoho       | Transponujeme graf, pak SSSP ze stejného vrcholu | Dijkstra / Bellman-Ford                                      |
| Mezi všemi dvojicemi (APSP)       | Spustíme SSSP z každého vrcholu                  | $V\times$ Dijkstra / Bellman-Ford, Floyd-Warshall ($O(V^3)$) |

---

## 4. Relaxace hrany

Algoritmy Dijkstra a Bellman-Ford jsou postaveny na operaci **relaxace hrany** $(u, v)$:

```
RELAX(u, v, w):
    if v.d > u.d + w(u, v):
        v.d = u.d + w(u, v)
        v.π = u
```

Intuice: „Pokud se přes $u$ dostanu do $v$ levněji než dosud — aktualizuji." $v.d$ = aktuální nejlepší známá vzdálenost do $v$, $v.\pi$ = předchůdce na nejkratší cestě.

---

## 5. Dijkstrův algoritmus

**Co řeší:** SSSP (Single Source Shortest Path) — nejkratší cesty z jednoho zdroje do všech vrcholů. **Podmínka:** pouze **nezáporné váhy hran** ($w \geq 0$).

**Princip (greedy):** Udržuje množinu $S$ vrcholů s finální vzdáleností. V každém kroku vybere z prioritní fronty $Q$ vrchol $u$ s nejmenší vzdáleností, přidá ho do $S$ a relaxuje jeho sousedy.

```
DIJKSTRA((V, E), w, s):
    INIT-SSSP((V, E), s)      // s.d = 0, ostatní v.d = ∞
    S = ∅
    INSERT(Q, s)
    while Q ≠ ∅ do
        u = EXTRACT-MIN(Q)
        S = S ∪ {u}
        for each (u, v) ∈ E do
            if v.d == ∞ then INSERT(Q, v)
            if v.d > u.d + w(u, v) then
                RELAX(u, v, w)
                DECREASE-KEY(Q, v, v.d)
```

**Invariant:** Pro každý $u \in S$ je $u.d$ skutečnou nejkratší vzdáleností z $s$. Platí proto, že $u$ bylo vybráno jako minimum — cesta přes dosud nezpracovaný vrchol by musela být delší (všechny váhy ≥ 0).

**Proč selhává se zápornými hranami:**

```
s --10--> B
|         |
4        -10
|         ▼
+-------> A ---2--> C
```

Dijkstra vyřeší A s d=4, označí ho jako dokončené, pak C s d=6, a pak B s d=10. Po vstupu do B se A sice zrelaxuje správně na d=0, ale nebude už znovu vloženo do fronty a tím pádem se neopraví C.d.

**Složitost** (závisí na prioritní frontě):
 
Základ: `EXTRACT-MIN` se volá $V$-krát, `DECREASE-KEY` nejvýše $E$-krát. Kdybychom obě operace zvládli v $O(1)$, celková složitost by byla $O(V + E)$. Reálná složitost závisí na tom, jak draho tyto operace vyjdou:
 
| Fronta            | `EXTRACT-MIN` | `DECREASE-KEY` | Odvození                                | Celkem            |
| ----------------- | ------------- | -------------- | --------------------------------------- | ----------------- |
| Pole              | $O(V)$        | $O(1)$         | $V \cdot O(V) + E \cdot O(1)$           | $O(V^2)$          |
| Binární halda     | $O(\log V)$   | $O(\log V)$    | $V \cdot O(\log V) + E \cdot O(\log V)$ | $O((V+E) \log V)$ |
| Fibonacciho halda | $O(\log V)$   | $O(1)$ amort.  | $V \cdot O(\log V) + E \cdot O(1)$      | $O(V \log V + E)$ |
U složitosti pole se vynechá $+ E$, protože maximální možný počet hran pro $n$ vrcholů je pro orientované grafy $n(n - 1)$, což spadá pod $O(V^2)$.

Aby u prioritní fronty s binární haldou byl `DECREASE-KEY` $O(\log V)$, potřebujeme si uchovávat hash mapu s pozicemi všech uzlů v haldě (které musíme při každém prohození uzlů také prohodit).

Fibonacciho halda je výhodná, protože `DECREASE-KEY` trvá $O(1)$ amortizovaně (="průměrně") — Dijkstra ho volá $E$-krát, celkem tedy jen $O(E)$ na snižování klíčů.

---

## 6. Bellman-Fordův algoritmus

**Co řeší:** SSSP i při záporných hranách; navíc **detekuje záporné cykly**. **Složitost:** $O(V \cdot E)$ — pomalejší než Dijkstra, ale bez omezení na váhy.

**Princip:** Relaxuj _všechny_ hrany opakovaně $|V| - 1$ krát.

```
BELLMAN-FORD((V, E), w, s):
    INIT-SSSP((V, E), s)
    for i from 1 to |V| - 1 do
        for each (u, v) ∈ E do
            RELAX(u, v, w)
    for each (u, v) ∈ E do        // detekce záporného cyklu
        if v.d > u.d + w(u, v) then
            error "Graf obsahuje záporný cyklus dosažitelný z s"
```

**Proč $|V| - 1$ iterací?** Nejkratší jednoduchá cesta má nejvýše $|V| - 1$ hran. Po $i$ iteracích jsou správně spočítány vzdálenosti pro všechny cesty délky ≤ $i$ hran (invariant).

**Detekce záporného cyklu:** Po $|V| - 1$ iteracích by měly být vzdálenosti stabilní. Pokud lze stále relaxovat, existuje záporný cyklus (vzdálenost lze snižovat donekonečna).

---

## 7. Dijkstra vs. Bellman-Ford

|Vlastnost|Dijkstra|Bellman-Ford|
|---|---|---|
|Záporné hrany|❌|✅|
|Detekce záp. cyklů|❌|✅|
|Složitost|$O(V \log V + E)$|$O(V \cdot E)$|
|Princip|Greedy|Dynamické programování|
|Kdy použít|Nezáporné váhy, záleží na rychlosti|Záporné váhy nebo potřeba detekce cyklů|

---

## 8. Minimální kostra (MST)

**Kostra** grafu $G$ je podgraf $T \subseteq G$ takový, že $T$ je strom a $V(T) = V(G)$ — propojuje všechny vrcholy, má přesně $|V| - 1$ hran a neobsahuje cyklus (tj. **minimální souvislý podgraf**).

**Minimální kostra (MST = Minimum Spanning Tree)** = kostra s nejmenším součtem vah hran: $$T_{min} = \arg\min_{T \text{ je kostra}} \sum_{e \in E(T)} w(e)$$

Využití: stavba sítí (elektrických, dopravních, počítačových) s minimálním nákladem materiálu.

> ⚠️ MST ≠ nejkratší cesty. Cesta v MST mezi dvěma vrcholy nemusí být nejkratší cestou v původním grafu.

U problému minimální kostry nevadí záporné hrany ani záporné cykly. Záporná váha je jen číslo, které může vyhrát v porovnání, a cykly jsou z minimální kostry jakožto stromu vyloučeny.

---

## 9. Kruskalův algoritmus

**Princip (greedy):** Přidávej globálně nejlevnější hrany, pokud nevytvářejí cyklus.

**Postup:**

1. Seřaď všechny hrany vzestupně podle váhy.
2. Pro každou hranu $(u, v)$: pokud $u$ a $v$ jsou v různých komponentách, přidej hranu do MST a sluč komponenty.

V případě grafu o více nesouvislých komponentách, algoritmus hledá minimální kostru každé komponenty (tj. les minimálních koster).

Pro sledování komponent slouží **Union-Find**: `MAKE-SET`, `FIND-SET`, `UNION`.

```
KRUSKAL(G):
    A = ∅
    for each v ∈ G.V: MAKE-SET(v)
    for each (u, v) ∈ G.E  // vzestupně dle váhy
        if FIND-SET(u) ≠ FIND-SET(v):
            A = A ∪ {(u, v)}
            UNION(u, v)
    return A
```

**Složitost:** $O(E \log E)$; seřazení hran je nejnáročnější operace, množinové operace mají s optimalizacemi složitost prakticky $O(1)$ (ve skutečnosti je to inverzní Ackermannova funkce aplikovaná na $V$, která ale roste tak pomalu, že pro všechny praktické vstupy je $\leq 4$).

**Příklad** — graf {A,B,C,D}:

```
A ---1--- B
|  \      |
4    3    2
|      \  |
D ---5--- C
```

Hrany seřazené: $(A,B)=1$, $(B,C)=2$, $(A,C)=3$, $(A,D)=4$, $(C,D)=5$

|Hrana|Akce|Důvod|
|---|---|---|
|$(A,B)=1$|✅ přidat|$\{A\} \neq \{B\}$|
|$(B,C)=2$|✅ přidat|$\{A,B\} \neq \{C\}$|
|$(A,C)=3$|❌ přeskočit|$A,C$ ve stejné komponentě — cyklus|
|$(A,D)=4$|✅ přidat|$\{A,B,C\} \neq \{D\}$|

**MST:** hrany $(A,B), (B,C), (A,D)$, celková váha $= 7$.

---

## 10. Jarníkův (Primův) algoritmus

**Princip (greedy):** Roste od jednoho počátečního vrcholu — v každém kroku přidává nejlevnější hranu, která vede z rostoucí komponenty ven.

**Postup:**

1. Zvol libovolný počáteční vrchol, přidej do $U$.
2. Opakuj dokud $U \neq V$: vyber nejlevnější hranu $(u, v)$ kde $u \in U$, $v \notin U$; přidej do MST, přidej $v$ do $U$.

```
PRIM((V, E), w, s):
    for each u ∈ V: u.key = ∞, u.π = null
    s.key = 0
    Q = V                    // prioritní fronta dle key
    while Q ≠ ∅:
        u = EXTRACT-MIN(Q)
        for each v ∈ Adj[u]:
            if v ∈ Q and v.key > w(u, v):  // jen porovnání, neprobíhá relaxace
                v.π = u
                v.key = w(u, v)
                DECREASE-KEY(Q, v, v.key)
```

**Složitost:** $O(E + V \log V)$ s Fibonacciho haldou; u binární haldy je nutné mít buď extra pole indexované vrcholem, kde si budeme uchovávat informaci o přítomnosti ve frontě, nebo každému vrcholu přidělit extra příznak.

**Příklad** — stejný graf, start od $A$:

|$U$|Vybraná hrana|Proč|
|---|---|---|
|$\{A\}$|$(A,B)=1$|nejlevnější z $A$|
|$\{A,B\}$|$(B,C)=2$|nejlevnější z $\{A,B\}$ ven|
|$\{A,B,C\}$|$(A,D)=4$|nejlevnější ven ($(C,D)=5$ dražší)|

**MST:** stejná jako u Kruskala — $(A,B), (B,C), (A,D)$, váha $= 7$.

---

## 11. Kruskal vs. Prim

|Vlastnost|Kruskal|Prim|
|---|---|---|
|Přístup|Globální — seřadí všechny hrany|Lokální — roste od vrcholu|
|Datová struktura|Union-Find|Prioritní fronta|
|Složitost|$O(E \log E)$|$O(E + V \log V)$|
|Vhodné pro|Řídké grafy|Husté grafy|
|Záporné hrany|✅ nevadí|✅ nevadí|

---

## Extra

### Varianty SSSP — speciální případy

- **Neohodnocený graf** → BFS, složitost $O(V + E)$.
- **DAG** → relaxace hran v topologickém pořadí, $O(V + E)$. Funguje i pro záporné hrany (záporné cykly v DAG neexistují).
- **APSP — všechny dvojice** → $V\times$ Dijkstra ($O(V^2 \log V + VE)$) nebo Floyd-Warshall ($O(V^3)$, jednodušší implementace, funguje i pro záporné hrany).

### Invariant Dijkstry — formálněji

Na začátku každé iterace while-cyklu: pro každý $u \in S$ je $u.d$ skutečnou nejkratší vzdáleností ze zdroje $s$. Důkaz sporem: kdyby existovala kratší cesta do $u$ přes vrchol $x \notin S$, pak $x.d \geq u.d$ (protože $u$ bylo minimum fronty), ale nezáporné váhy zaručují, že cesta přes $x$ nemůže být kratší.

### Proč hladové algoritmy pro MST fungují

MST splňuje dvě vlastnosti zaručující správnost greedy přístupu:

- **Cut property:** Nejlevnější hrana přes libovolný řez grafu patří do nějaké MST.
- **Cycle property:** Hrana, která je na nějakém cyklu **ostře** nejdražší, nepatří do žádné MST.

Kruskal využívá cycle property (přeskakuje hrany tvořící cyklus), Prim využívá cut property (vždy bere nejlevnější hranu přes řez mezi $U$ a $V \setminus U$).

### Fibonacciho halda — proč je výhodná

Umožňuje `DECREASE-KEY` v amortizovaném $O(1)$ (odkládá restrukturalizaci). Dijkstra volá `DECREASE-KEY` až $E$-krát a `EXTRACT-MIN` $V$-krát → celkem $O(E \cdot 1 + V \log V) = O(V \log V + E)$.
