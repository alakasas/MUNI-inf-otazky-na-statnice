# T6 — Grafy a jejich prohledávání

> **Zadání:** Typy grafů, stromy, stupně vrcholů, orientované grafy, reprezentace grafů. Algoritmy prohledávání grafu do hloubky a do šířky a jejich využití. Komponenty souvislosti. *(IB000, IB002)*

---

## 1. Graf

**Graf** $G = (V, E)$, kde $V$ je množina vrcholů a $E \subseteq \binom{V}{2}$ množina hran (množina dvouprvkových podmnožin $V$).

**Intuice:** Vrcholy jsou objekty, hrany jsou vztahy mezi nimi. Např. mapa měst (vrcholy) a silnic (hrany).

Vrcholy spojené hranou se nazývají **sousední**.
### Stupeň vrcholu

$d_G(v)$ = počet hran incidentních s $v$ (= hrana začíná nebo končí ve vrcholu $v$). $\Delta(G)$ = max stupeň, $\delta(G)$ = min stupeň.

**Věta (handshaking lemma):** $\displaystyle\sum_{v \in V} d_G(v) = 2|E|$ — každá hrana přispívá ke stupni dvou vrcholů.

### Orientovaný graf

$E \subseteq V \times V$ — hrany jsou **uspořádané** dvojice $(u, v)$. Hrana jde *z* $u$ *do* $v$.

- **In-degree** $d^-(v)$ = počet hran *do* $v$; **out-degree** $d^+(v)$ = počet hran *z* $v$.
- **Transpozice** $G^T$: obrátím orientaci všech hran.
- **Dosažitelnost:** z $u$ lze dosáhnout $v$, pokud existuje orientovaná cesta $u \to \cdots \to v$.

---

## 2. Typy grafů

| Typ                | Definice / klíčová vlastnost                                  |
| ------------------ | ------------------------------------------------------------- |
| **Úplný $K_n$**    | Každé dva vrcholy spojeny hranou; $\|E\| = \binom{n}{2}$      |
| **Bipartitní**     | Vrcholy rozděleny do dvou skupin $A, B$; hrany jen mezi nimi  |
| **Strom**          | Acyklický + souvislý; $\|E\| = \|V\| - 1$                     |
| **Kružnice $C_n$** | Uzavřená cesta; každý vrchol má stupeň 2                      |
| **Klika**          | Úplný *podgraf* — každé dva vrcholy v podmnožině jsou spojeny |
| **Rovinný**        | Lze nakreslit do roviny bez křížení hran                      |
| **Eulerovský**     | souvislý a každý vrchol má sudý stupeň                        |

**Bipartitní ↔ žádná kružnice liché délky** (pro neorientované grafy). Každý strom je bipartitní.

**Klika vs. $K_n$:** $K_n$ je celý úplný graf; klika je úplný *podgraf* jiného grafu (např. trojúhelník $\{u,v,w\}$ je klika velikosti 3 v libovolném grafu s těmito hranami).

---

## 3. Strom

**Strom** = souvislý acyklický graf. Ekvivalentní charakterizace — každá z níže uvedených podmínek je ekvivalentní s ostatními:

1. Souvislý + acyklický.
2. Mezi každými dvěma vrcholy vede **právě jedna** cesta.
3. $|E| = |V| - 1$ a graf je souvislý.
4. Je acyklický a přidáním libovolné chybějící hrany vznikne právě jedna kružnice.

**Kořenový strom:** jeden vrchol vybrán jako kořen → vzniká hierarchie (rodiče, děti, listy). Hloubka uzlu = počet hran od kořene. Výška stromu = hloubka nejhlubšího listu.

**Orientovaný strom:**
- *Out-tree (arborescence):* hrany orientovány od kořene k listům — z kořene lze dosáhnout každého vrcholu.
- *In-tree:* hrany orientovány od listů ke kořeni — z každého vrcholu lze dosáhnout kořen.

```
Out-tree:        In-tree:
    r                r
   / \              ▲ ▲
  ▼   ▼            /   \
  a   b            a     b
```

**Les** = acyklický, ne nutně souvislý graf; $|E| = |V| - \text{(počet komponent)}$.

---

## 4. Komponenty souvislosti

**Komponenta souvislosti** = maximální podmnožina vrcholů taková, že mezi každými dvěma vrcholy existuje cesta.

**Formálně:** Definujeme relaci $u \sim v \iff$ existuje cesta z $u$ do $v$. Tato relace je ekvivalence (reflexivní, symetrická, tranzitivní) a komponenty jsou její **třídy ekvivalence** (= podmnožiny, které vzniknou rozdělením původní množiny na základě zadané relace).

>⚠️ Pro **orientované grafy** symetrie neplyne automaticky — existence cesty $u \to v$ nezaručuje $v \to u$. Proto se definují dva pojmy: **slabé komponenty** (přes symetrizaci grafu — zapomeneme orientaci) a **silné komponenty** (relace  $u \approx v \iff$ existuje cesta $u \to v$ i $v \to u$; symetrie je vynucena explicitně). Silné komponenty jsou pak třídami ekvivalence této relace — viz §10.
### Silná vs. slabá souvislost (orientované grafy)

| | Definice |
|---|---|
| **Silně souvislý** | Z každého vrcholu lze dosáhnout každý jiný (i po orientovaných hranách) |
| **Slabě souvislý** | Souvislý po zapomenutí orientace hran |

```
Nesouvislý:   Slabě:         Silně:
  o   o        o──►o          o──►o
                              ▲   │
                              └───┘
```

---

## 5. Reprezentace grafů v počítači

### Matice sousednosti

Matice $A$ rozměrů $|V| \times |V|$, kde $a_{ij} = 1$ pokud $(i,j) \in E$, jinak $0$.

```
Graf 1-2, 1-3, 2-3:       A = | 0 1 1 |
                              | 1 0 1 |
                              | 1 1 0 |
```

### Seznam následníků

Pole $Adj$ velikosti $|V|$; $Adj[u]$ = seznam sousedů $u$.

```
1: [2, 3]
2: [1, 3]
3: [1, 2]
```

### Srovnání

| Operace | Matice sousednosti | Seznam následníků |
|---|---|---|
| Prostor | $\Theta(V^2)$ | $\Theta(V + E)$ |
| Test hrany $(u,v)$ | $\mathcal{O}(1)$ | $\mathcal{O}(\deg(u))$ |
| Výpis sousedů $u$ | $\mathcal{O}(V)$ | $\mathcal{O}(\deg(u))$ |
| Výpis všech hran | $\mathcal{O}(V^2)$ | $\mathcal{O}(V+E)$ |
| **Vhodné pro** | husté grafy | řídké grafy |

**Husté grafy** ($E \approx V^2$): matice je efektivnější v paměti i při iteraci hran. **Řídké grafy** ($E \ll V^2$, typicky v praxi): seznam šetří paměť i čas výpisu sousedů.

---

## 6. DFS — prohledávání do hloubky

**Princip:** Zanořuj se do hloubky, dokud to jde; pak se vrať (backtrack) a zkus další větev. Přirozeně implementováno rekurzí (implicitní zásobník).

**Složitost:** $\mathcal{O}(V + E)$

### Obarvování vrcholů

| Barva | Stav |
|---|---|
| Bílá | Neobjevený |
| Šedá | Právě zpracovávaný (na zásobníku) |
| Černá | Dokončený — celá větev prohledána |

Šedý vrchol v zásobníku = **cyklus** (nalezena zpětná hrana).

### Pseudokód

```
DFS(G):
  pro každý u ∈ V: u.color = BÍLÁ
  pro každý u ∈ V:
    pokud u.color == BÍLÁ: DFS-VISIT(u)

DFS-VISIT(u):
  u.color = ŠEDÁ
  pro každý v ∈ Adj[u]:
    pokud v.color == BÍLÁ: DFS-VISIT(v)
  u.color = ČERNÁ
  // zde zapsat u do post-order seznamu
```

### Časové známky

Volitelně: $u.d$ = čas objevení, $u.f$ = čas dokončení. Umožní topologické řazení a analýzu hran.

### Typy hran (DFS)

| Typ          | Kdy vznikne                                                                     |
| ------------ | ------------------------------------------------------------------------------- |
| **Stromová** | Do nového (bílého) vrcholu                                                      |
| **Zpětná**   | Do předka (šedého vrcholu) → **cyklus**                                         |
| **Dopředná** | Do potomka (černý uzel, discovery time potomka větší než rodiče)                |
| **Příčná**   | Do jiné větve (černý uzel, jiný strom, discovery time potomka menší než rodiče) |

> V neorientovaném grafu existují jen stromové a zpětné hrany.

### Příklad — DFS s časovými známkami

Graf: $A \to B \to D \to E$, $A \to C \to E$

```
A ──► B ──► D ──► E
│                 ▲
└──► C ───────────┘
```

DFS z $A$ (sousedi abecedně):

| Vrchol | d | f |
|---|---|---|
| A | 1 | 10 |
| B | 2 | 7 |
| D | 3 | 6 |
| E | 4 | 5 |
| C | 8 | 9 |

**Post-order** (pořadí dokončení): $E, D, B, C, A$
**Topologické uspořádání** = obrácený post-order: $A, C, B, D, E$

### Využití DFS

- Detekce cyklu (zpětná hrana)
- **Topologické uspořádání** DAGu — obrácený post-order
- Hledání silně souvislých komponent (Kosaraju-Sharir)
- Backtracking, prohledávání stavového prostoru

### Průchody stromem

| Pořadí | Zpracování uzlu | Typické využití |
|---|---|---|
| Pre-order | Před rekurzí do potomků | Kopírování, serializace |
| In-order | Mezi levým a pravým | Výpis BST seřazeně |
| **Post-order** | **Po rekurzi do potomků** | Mazání, výpočet závislostí, topologie |

---

## 7. BFS — prohledávání do šířky

**Princip:** Prozkoumej vrchol, pak všechny jeho sousedy, pak jejich sousedy — po vrstvách. Implementováno frontou (FIFO).

**Složitost:** $\mathcal{O}(V + E)$

### Pseudokód

```
BFS(G, s):
  pro každý u ≠ s: u.visited = False, u.dist = ∞
  s.visited = True, s.dist = 0
  Q = fronta; vlož s
  dokud Q není prázdná:
    u = vyber z Q
    pro každý v ∈ Adj[u]:
      pokud not v.visited:
        v.visited = True
        v.dist = u.dist + 1
        vlož v do Q
```

### Příklad — BFS s frontou

Graf: $S-A$, $S-B$, $A-C$, $A-D$, $B-D$, $C-E$

```
S — A — C — E
|   |
B — D
```

| Fronta (před krokem) | Zpracovávaný | Nově přidáno | dist |
|---|---|---|---|
| [S] | S | A, B | S=0 |
| [A, B] | A | C, D | A=1 |
| [B, C, D] | B | — (D znám) | B=1 |
| [C, D] | C | E | C=2 |
| [D, E] | D | — | D=2 |
| [E] | E | — | E=3 |

BFS vždy najde **nejkratší cestu** (min. počet hran) v neohodnoceném grafu.

### Detekce cyklů pomocí BFS

BFS detekuje cyklus, pokud při zpracování vrcholu $u$ narazí na souseda $v$, který je již navštívený a **není přímý rodič** $u$ v BFS stromu. Pro realizaci není nutné, aby vrchol měl atribut s ukazatelem na rodiče. Stačí do fronty dávat dvojice uzel+rodič.

```
Graf 1-2-3-1 (trojúhelník):
BFS z 1: zpracuj 1 → přidej 2, 3
         zpracuj 2 → soused 3 je již navštívený a není rodič 2 → CYKLUS
```

> V orientovaném grafu je BFS detekce cyklů spolehlivá hůře — pro orientované grafy preferuj DFS.
> Příklad orientovaného grafu, na kterém detekce cyklů BFS selže (nerozezná zpětné a příčné hrany):
> ```
> A ──► B
> │     ▲
> ▼     │
> C ──► D  // B je objevený, není rodič uzlu D, ale cyklus to není
> ```

### Využití BFS

- **Nejkratší cesta** v neohodnoceném grafu
- Ověření bipartitity (2-barvení)
- Základ Dijkstrova algoritmu (BFS + prioritní fronta)

---

## 8. DFS vs. BFS — srovnání

|                    | DFS                | BFS                                        |
| ------------------ | ------------------ | ------------------------------------------ |
| Datová struktura   | Zásobník / rekurze | Fronta (FIFO)                              |
| Nejkratší cesta    | ❌                  | ✅ (neohodnocený)                           |
| Detekce cyklu      | ✅ (zpětná hrana)   | ✅ (navštívený ne-rodič, jen neorientované) |
| Topologické řazení | ✅                  | ❌                                          |
| Silné komponenty   | ✅ (Kosaraju)       | ❌                                          |
| Složitost          | $\mathcal{O}(V+E)$ | $\mathcal{O}(V+E)$                         |
DFS i BFS jsou na řidkých grafech asymptoticky rychlejší se seznamem následníků místo matice sousednosti. 

---

## 9. Topologické uspořádání

Lineární sekvence vrcholů DAGu taková, že pro každou hranu $(u,v)$ je $u$ před $v$.

- Existuje jen v **acyklickém orientovaném grafu (DAG)**.
- Algoritmus: spusť DFS, seřaď vrcholy **sestupně podle finish time** (= obrácený post-order).

---

## 10. Silně souvislé komponenty — Kosaraju-Sharir

**Silně souvislá komponenta (SCC)** = maximální podmnožina vrcholů orientovaného grafu taková, že z každého vrcholu lze dosáhnout každý jiný (po orientovaných hranách).

**Intuice:** "Ostrovy" vzájemné dosažitelnosti v orientovaném grafu.

**Algoritmus Kosaraju-Sharir**, složitost $\mathcal{O}(V+E)$:

1. Spusť **DFS na $G$**, zaznamenávej finish time $f$.
2. Seřaď vrcholy **sestupně podle $f$** (nejvyšší finish time první).
3. **Transponuj graf** — vytvoř $G^T$ obrácením všech hran.
4. Spouštěj **DFS na $G^T$** v pořadí z kroku 2; každý DFS strom = jedna SCC.

> Pro získání sestupného seřazení podle finish time je možné vkládat vrcholy po zpracování do zásobníku.

**Proč to funguje:** Vrchol s nejvyšším finish time leží v SCC, **do které nevede hrana z jiné SCC** (zdrojová komponenta). V $G^T$ jsou hrany mezi SCC otočené, takže z ní žádná hrana nevede ven a DFS z tohoto vrcholu dosáhne právě jeho SCC.

### Příklad

```
Graf G:                Graf G^T (transponovaný):
A ──► B ──► C          A ◄── B ◄── C
▲     │                │     ▲
└─────┘                └─────┘
```

- SCC grafu $G$: $\{A, B\}$ (vzájemně dosažitelné), $\{C\}$ (nelze se dostat zpět).
- DFS na $G$ → finish time např.: $C=4, B=5, A=6$
- Pořadí pro $G^T$: $A, B, C$
- DFS na $G^T$ z $A$: dosáhne $A$ a $B$ → SCC $\{A,B\}$
- DFS na $G^T$ z $C$: dosáhne jen $C$ → SCC $\{C\}$

---

## Extra

### Rovinné grafy

Graf, který lze nakreslit do roviny bez křížení hran. Eulerova formule: $V - E + F = 2$ (F = počet stěn vč. vnější). Z toho plyne $|E| \leq 3|V| - 6$ pro $|V| \geq 3$. $K_5$ a $K_{3,3}$ nejsou rovinné (Kuratowského věta).

### Eulerovský vs. Hamiltonovský graf

- **Eulerovský:** Existuje tah procházející každou hranou právě jednou ↔ graf je souvislý a každý vrchol má sudý stupeň. Rozpoznatelný v $\mathcal{O}(V+E)$.
- **Hamiltonovský:** Existuje kružnice procházející každým vrcholem právě jednou. Rozpoznání je NP-úplný problém.

### Izomorfismus grafů

Bijekce $f: V(G) \to V(H)$ zachovávající hrany. Nutné podmínky (ne postačující): stejný počet vrcholů, hran, stejná degree sequence. Ověření izomorfismu je v praxi obtížné (není znám polynomiální algoritmus pro obecné grafy).

### Detekce cyklu — přehled metod

| Metoda | Typ grafu | Princip |
|---|---|---|
| DFS (zpětná hrana) | orientovaný i neorientovaný | šedý vrchol při DFS-VISIT |
| BFS (navštívený ne-rodič) | neorientovaný | soused znám a není rodič |
| Union-Find | neorientovaný | při přidání hrany $(u,v)$: jsou ve stejné komponentě? |
