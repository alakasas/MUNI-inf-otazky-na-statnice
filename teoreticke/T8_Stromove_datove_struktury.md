# T8 — Stromové datové struktury

> **Zadání:** Binární vyhledávací stromy, B-stromy, červeno-černé stromy, haldy, související operace a jejich složitost. Typické implementace, příklady použití. *(IB002)*

---

## 1. Binární vyhledávací strom (BVS)

**Co to je:** Binární strom, kde pro každý uzel $x$ platí:
$$\text{všechny klíče v levém podstromu} < \text{klíč}(x) \leq \text{všechny klíče v pravém podstromu}$$

> ⚠️ Nestačí porovnat jen přímé potomky: podmínka platí pro **celé podstromy**.

Díky tomu lze hledat jako v telefonním seznamu — v každém uzlu se rozhodnu, jdu-li doleva nebo doprava.

**Hloubka a složitost:** Každá operace prochází jednu větev od kořene dolů — složitost je $O(h)$, kde $h$ je výška stromu.
- Vyvážený strom: každá úroveň zdvojí počet uzlů → $n \approx 2^h$ → $h \approx \log_2 n$ → operace $O(\log n)$
- Nevyvážený (seřazená posloupnost): degeneruje na seznam → $h = n-1$ → operace $O(n)$

```
Degenerace: insert 1,2,3,4 →     Vyvážený:
  1                                   2
   \                                 / \
    2                               1   3
     \                                   \
      3                                   4
       \
        4    ← O(n) search
```

**Operace:**

*Vyhledávání* — jdi doleva/doprava dle klíče, dokud nenajdeš nebo nenarazíš na NIL. $O(h)$.

*Vkládání* — najdi místo jako při hledání, vlož na první volné NIL. $O(h)$.

*Mazání — 3 případy:*
1. Uzel nemá potomky → prostě smaž
2. Uzel má jednoho potomka → potomek nahradí mazaný uzel
3. Uzel má oba potomky → nahraď **následníkem** (nejmenší v pravém podstromu), ten pak smaž rekurzivně (rekurzivní mazání jednoduché, protože daný uzel má maximálně 1 potomka).

```
Případ 3 — smazání 4, nahrazení následníkem 5:
  Před:       Po:
    4           5
   / \         / \
  2   6       2   6
     / \           \
    5   7           7
```

**Průchody stromem** (pro BVS vrací inorder seřazenou posloupnost):
- **Inorder**: levý → kořen → pravý
- **Preorder**: kořen → levý → pravý
- **Postorder**: levý → pravý → kořen

**Složitost:**

| Operace | Nevyvážený | Vyvážený |
|---------|-----------|---------|
| Search / Insert / Delete | $O(n)$ | $O(\log n)$ |

**Řešení problému nevyváženosti → samovyvažovací stromy** udržují $h = O(\log n)$ pomocí **rotací** po každé modifikaci. Rotace je lokální restrukturalizace zachovávající vlastnost BVS, složitost $O(1)$:

```
Pravá rotace kolem y:       Levá rotace kolem x:
      y                           x
     / \       <======>          / \
    x   γ                       α   y
   / \                             / \
  α   β                           β   γ
```

Příklady: **červeno-černé stromy**, AVL stromy.

---

## 2. Červeno-černý strom (RB strom)

**Co to je:** Samovyvažovací BVS, kde každý uzel má barvu (červená/černá). Barvy kódují informaci o vyvážení, která umožňuje efektivní opravu po modifikaci.

**Pravidla** (musíš umět všechna nazpaměť):
1. Každý uzel je červený nebo černý
2. Kořen je **černý**
3. Každý list (NIL sentinel) je **černý** a nenese hodnotu
4. Každý červený uzel má **černého rodiče** (žádné dvě červené za sebou)
5. Všechny cesty z libovolného uzlu dolů do listů mají **stejný počet černých uzlů** (= černá výška)

**Proč je výška $O(\log n)$?** Z pravidla 4 plyne, že červené uzly tvoří nejvýše polovinu uzlů na každé cestě. Z pravidla 5 plyne, že všechny cesty jsou stejně "černé". Dohromady: $h \leq 2 \cdot bh \leq 2\log_2(n+1)$. Minimum $\approx \log n$ (jen černé uzly) a maximum $\approx 2\log n$ (černé a červené uzly se střídají).

**Černá výška** $bh(x)$ = počet černých uzlů na cestě z $x$ do listu (uzel $x$ se nepočítá).

**Vkládání:** Vložíme jako v BVS, obarvíme **červeně**. Pokud otec černý → hotovo. Pokud otec červený → opravíme. Jsou 3 případy (pro případ, kdy otec je levé dítě; zrcadlová symetrie pro pravé - všude prohodit levou a pravou):

*Případ 1 — strýc je červený:* přebarvi otce a strýce na černou, praotce na červenou, pokračuj praotcem nahoru.
```
    c(B)              c(R) ← pokračuj
   / \      →        / \
 b(R) d(R)         b(B) d(B)
 /                  /
z(R)               z(R)
```

*Případ 2 — strýc černý, z je pravé dítě:* levá rotace kolem otce, přejdi na případ 3.
```
  c(B)          c(B)
 / \     →     / \
b(R) d(B)    z(R) d(B)
  \           /
  z(R)       b(R)
```

*Případ 3 — strýc černý, z je levé dítě:* pravá rotace kolem praotce + přebarvení.
```
    c(B)              b(B)
   / \       →       / \
 b(R) d(B)         z(R) c(R)
 /                        \
z(R)                       d(B)
```

**Složitost:**

| Operace | Složitost   | Poznámka         |
| ------- | ----------- | ---------------- |
| Search  | $O(\log n)$ | —                |
| Insert  | $O(\log n)$ | nejvýše 2 rotace |
| Delete  | $O(\log n)$ | nejvýše 3 rotace |
Na konci manipulace se stromem je kořen vždy přebarven načerno.

**Použití:** `std::map`, `std::set` v C++; `TreeMap`, `TreeSet` v Javě; plánovač procesů v Linuxu (CFS, novější EEVDF).

---

## 3. B-stromy a B+ stromy

### B-strom

**Motivace:** V BVS je výška $\log_2 n$ — pro miliardy záznamů stále desítky přístupů na disk (každý přístup k uzlu = jedno čtení z disku, trvá ms). B-strom řeší toto tím, že každý uzel pojme **tisíce klíčů** → výška klesne na jednotky → zlomek disk I/O.

**Definice:** B-strom minimálního stupně $t \geq 2$ splňuje:
1. Každý uzel (kromě kořene) má **nejméně $t-1$** klíčů, **nejvýše $2t-1$** klíčů
2. Kořen má nejméně 1 klíč
3. Uzel s $k$ klíči má přesně $k+1$ potomků (pokud není listem)
4. Klíče jsou seřazeny a vymezují intervaly pro potomky
5. Všechny **listy jsou na stejné hloubce**

```
B-strom, t=2 (každý uzel má 1–3 klíče, 2–4 potomky):

           [P]
          /   \
      [C G L]  [T X]
      /|  |\   /|\
   [AB][DE][JK][NO] [QRS][UV][YZ]
```

**Výška:** $h \leq \log_t \frac{n+1}{2}$. Pro $t=1000$ a $n=10^9$ je $h \leq 3$.

**Vyhledávání:** v každém uzlu lineárně (nebo binárně) prohledám klíče, pak sestoupím do správného potomka. Složitost: $O(t \cdot \log_t n)$.

**Vkládání:** Vkládá se **vždy do listu** — vnitřní uzly přijímají klíče pouze při štěpení. Při průchodu dolů se každý plný uzel ($2t-1$ klíčů) **preemptivně štěpí**: prostřední klíč jde do rodiče, uzel se rozdělí na dva.

**Mazání:** Klíč v listu smažeme přímo. Klíč ve vnitřním uzlu nahradíme předchůdcem/následníkem. Pokud by uzel měl méně než $t-1$ klíčů → buď **rotace** (vypůjčíme od sourozence přes rodiče), nebo **merge** (sloučíme dva uzly s klíčem z rodiče). Analogicky k preemptivnímu štěpení při vkládání lze při průchodu dolů **preemptivně mergovat** uzly s $t-1$ klíči, aby se opravy na cestě zpět nahoru vynechaly.

**Složitost operací:** $O(t \cdot \log_t n)$.

### B+ strom

**Co to je:** Modifikace B-stromu, kde **všechna data jsou výhradně v listech**. Vnitřní uzly obsahují jen kopie klíčů jako navigační separátory. Listy jsou navzájem propojeny do **spojového seznamu** a umožňují sekvenční procházení. Jelikož uzly obsahují jen ukazatele na potomky a ne kompletní data, můžeme mít větší parametr **t** (ukazatele zabírají méně místa) a tím pádem celkově menší výšku.

```
B+ strom:
         [13]__
        /      \_____
     [9 11]          [16]
    /  |   \        /    \
[1 4][9 10][11 12][13 15][16 20 25]
    ↔     ↔      ↔      ↔          ↔        ← listy propojeny
```

### B-strom vs. B+ strom — kdy použít který
 
| Aspekt                       | B-strom                                            | B+ strom                                                  |
| ---------------------------- | -------------------------------------------------- | --------------------------------------------------------- |
| Data                         | v každém uzlu                                      | jen v listech                                             |
| Bodové vyhledávání           | může skončit dříve (spíše teoretické - malá šance) | vždy až do listu                                          |
| Range query / sekvenční sken | složité                                            | $O(\log n + k)$: nalezení začátku + průchod listů         |
| Insert/Delete                | jednodušší                                         | složitější (správa pointerů)                              |
| Využití                      | filesystémy (ext4), embedded DB (SQLite)           | databázové indexy (PostgreSQL), filesystémy (NTFS, btrfs) |

---

## 4. Halda (Heap)

**Co to je:** Binární strom splňující dvě vlastnosti:
1. úplně vyvážený, nekompletní spodní vrstva se plní **zleva**
2. rodič $\geq$ oba synové (max-halda), nebo rodič $\leq$ oba synové (min-halda)

**Implementace polem** — bez ukazatelů, paměťově efektivní. Pro uzel na indexu $i$:
- Levý potomek: $2i+1$, pravý potomek: $2i+2$, rodič: $\lfloor(i-1)/2\rfloor$

```
Max-halda jako strom:         Jako pole:
        16                    [16, 14, 10, 8, 7, 9, 3]
       /  \                     0   1   2  3  4  5  6
      14   10
     / \  / \
    8   7 9   3
```

**Klíčové operace (pro max-haldu):** 
-  **Heapify-Down** (obnoví vlastnost haldy směrem dolů): porovná uzel s větším synem, prohodí, pokud je syn větší, a rekurzivně opraví směrem dolů. Složitost $O(\log n)$. Mnohem efektivnější varianta pro aplikaci na každý uzel - čím víc se zvyšuje vzdálenost od spodu haldy, tím méně uzlů je v této vzdálenosti.
- Heapify-Up (obnoví vlastnost směrem nahoru): porovná uzel s jeho rodičem, prohodí, pokud je rodič menší, a rekurzivně opraví směrem nahoru. Složitost $O(\log n)$.

**Insert** — přidej na konec, probublej nahoru (Heapify-Up): porovnávej s rodičem a prohazuj dokud vlastnost platí. Složitost $O(\log n)$.

```
Insert 15 do [11, 5, 8, 3, 4]:
  přidej na konec → [11, 5, 8, 3, 4, 15]
  15 > 8 → swap → [11, 5, 15, 3, 4, 8]
  15 > 11 → swap → [15, 5, 11, 3, 4, 8]  ✓
```

**Extract-Max/Min** — vezmi kořen, dej tam poslední prvek, zavolej Heapify-Down. Složitost $O(\log n)$.

**Build-Heap** — z libovolného pole vybuduj haldu v $O(n)$: procházej od středu pole doleva a volej Heapify-Down (dolní polovina jsou listy, na kterých nemá smysl volat Heapify-Down). Proč $O(n)$ a ne $O(n \log n)$? Uzly ve spodních patrech mají malou výšku — Heapify-Down na nich trvá $O(1)$ nebo $O(2)$; nákladné operace jsou jen u uzlů blízkých kořenu, kterých je málo. Odvozeno přes Taylorovu řadu.

**Heapsort** — Build-Heap ($O(n)$) + n-krát Extract-Max/Min ($n \times O(\log n)$). Celkem $O(n \log n)$, in-situ, **není stabilní**.

**Složitost:**

| Operace | Složitost |
|---------|-----------|
| Build-Heap | $O(n)$ |
| Get-Max/Min | $O(1)$ |
| Insert | $O(\log n)$ |
| Extract-Max/Min | $O(\log n)$ |
| Search | $O(n)$ |

**Použití:**
- **Prioritní fronta** — operace insert a extract-min/max v $O(\log n)$; `PriorityQueue` (Java), `heapq` (Python), `priority_queue` (C++)
- **Dijkstrův algoritmus** — min-halda pro výběr uzlu s nejmenší vzdáleností → $O((V+E)\log V)$
- **Jarníkův–Primův algoritmus** (minimální kostra) — min-halda pro výběr nejlehčí hrany → $O((V+E)\log V)$ místo $O(V^2)$
- **Heapsort**

### Fibonacciho halda

Alternativní implementace haldy s amortizovaně $O(1)$ pro insert a decrease-key (oproti $O(\log n)$ u binární haldy). Díky tomu Dijkstrův algoritmus běží v $O(V\log V + E)$. V praxi se málo používá kvůli vysokým konstantám.

---

## 5. Srovnání struktur

| Struktura        | Search         | Insert         | Delete         | Kdy použít                                                     |
| ---------------- | -------------- | -------------- | -------------- | -------------------------------------------------------------- |
| BVS (nevyvážený) | $O(n)$         | $O(n)$         | $O(n)$         | nikdy v praxi sám o sobě                                       |
| RB strom         | $O(\log n)$    | $O(\log n)$    | $O(\log n)$    | obecná seřazená mapa/množina v RAM                             |
| B-strom          | $O(t\log_t n)$ | $O(t\log_t n)$ | $O(t\log_t n)$ | data na disku, filesystémy (obecně ale lepší použít B+ stromy) |
| B+ strom         | $O(t\log_t n)$ | $O(t\log_t n)$ | $O(t\log_t n)$ | databázové indexy, range queries                               |
| Binární halda    | $O(n)$         | $O(\log n)$    | $O(\log n)$    | prioritní fronta, Dijkstra, Prim                               |

> **Intuice pro výběr:** Potřebuješ seřazené data v paměti → RB strom. Data na disku → B/B+ strom (B+ pro range queries). Potřebuješ jen min/max rychle → halda.

---

## Extra

### E1. AVL stromy (detail)

AVL strom je starší samovyvažovací BVS: pro každý uzel $|h(\text{levý}) - h(\text{pravý})| \leq 1$. Výška $\leq 1{,}44\log_2 n$ — přísněji vyvážený než RB. Výsledek: rychlejší vyhledávání, ale více rotací při insert/delete. Dnes se v praxi preferují RB stromy pro jejich lepší konstanty u zápisů.

### E2. Odvození výšky RB stromu

Podstrom uzlu s černou výškou $bh$ obsahuje alespoň $2^{bh} - 1$ vnitřních uzlů (důkaz indukcí). Tedy $n \geq 2^{bh} - 1$, tj. $bh \leq \log_2(n+1)$. Protože z pravidla 4 je $h \leq 2 \cdot bh$, dostaneme $h \leq 2\log_2(n+1)$.

### E3. Mazání z RB stromu (detail)

Mazání je analogické BVS. Pokud odstraněný (nebo přesunutý) uzel byl černý, vznikne deficit černé výšky — tzv. "double black" uzel. Opravují ho 4 symetrické případy kombinací přebarvení a rotací, vždy v $O(\log n)$ celkem a nejvýše 3 rotacemi.

### E4. Proč Build-Heap přesně trvá $O(n)$

$$T = \sum_{h=0}^{\lfloor\log n\rfloor} \left\lceil \frac{n}{2^{h+1}} \right\rceil \cdot O(h) = O\!\left(n \sum_{h=0}^{\infty} \frac{h}{2^h}\right) = O(n \cdot 2) = O(n)$$

Geometrická řada $\sum_{h=0}^{\infty} h/2^h = 2$.

