# T17 — Umělá inteligence

> **Zadání:** Vymezení umělé inteligence, Turingův test. Prohledávání stavového prostoru - neinformované a heuristické. Problémy s omezujícími podmínkami. Hry a základní herní strategie v umělé inteligenci (minimax, alfa-beta, ohodnocovací funkce). *(PB016)*

> **Nutné minimum** *(odhad podle zadání otázky, ne podle celého předmětu)*
> - čtyři přístupy k vymezení AI, **Turingův test**
> - stavový prostor; BFS, DFS, podle ceny a postupné prohlubování: úplnost, optimálnost, složitost
> - heuristika, hladové prohledávání a **A\*** na malém grafu, **přípustnost**
> - co je **CSP**, backtracking a jeho heuristiky, dopředná kontrola
> - **minimax a alfa-beta** ručně na stromu, k čemu je ohodnocovací funkce
>
> AND/OR grafy, nedeterministické hry, MCTS, zpracování jazyka a hluboké učení z PB016 v zadání nejsou.

---

## 1. Vymezení umělé inteligence

Jednotná definice neexistuje. Přístupy se liší podle toho, zda hodnotíme **myšlení**, nebo **chování**, a zda je měřítkem **člověk**, nebo **racionalita**:

| | Jako člověk | Racionálně |
|---|---|---|
| **Myšlení** | kognitivní modelování — napodobit lidské myšlení | „zákony myšlení" — formální logika |
| **Chování** | **Turingův test** | **racionální agent** — dnes převládající přístup |

**Racionální agent** vnímá prostředí senzory a volí takové akce, které podle jeho znalostí **maximalizují očekávaný užitek**. Nemusí být vševědoucí, jen se rozhodovat nejlépe vzhledem k dostupným informacím.

**Slabá (úzká) AI** řeší konkrétní úlohu (šachy, překlad). **Silná (obecná) AI** by měla obecnou inteligenci srovnatelnou s člověkem.

---

## 2. Turingův test

Alan Turing (1950) nahradil otázku *„Mohou stroje myslet?"* měřitelným testem — **imitační hrou**.

```
              ┌──► člověk
tazatel ◄─────┤            (jen textová komunikace)
              └──► stroj
```

**Stroj projde**, pokud ho tazatel z textové konverzace nedokáže spolehlivě odlišit od člověka.

**Potřebné schopnosti:** zpracování přirozeného jazyka, reprezentace znalostí, automatické usuzování, strojové učení. *Totální* Turingův test přidává počítačové vidění a robotiku.

**Kritika:**
- Měří **napodobení**, ne porozumění. **Čínský pokoj** (Searle, 1980): člověk podle příručky skládá čínské odpovědi, aniž čínsky rozumí.
- Lze oklamat triky (program **ELIZA**, 1966, jen přeformulovával věty uživatele).
- Stroj musí skrývat své přednosti (příliš rychlé počítání by ho prozradilo).

> **CAPTCHA** je „obrácený" Turingův test: stroj ověřuje, že protějšek je člověk.

---

## 3. Stavový prostor

**Problém prohledávání** je určen:

| Složka | Příklad (Lišák — posuvná osmička) |
|---|---|
| Počáteční stav | zadané rozmístění kamenů |
| Akce / přechodová funkce | posun sousedního kamene na volné místo |
| Cílový test | kameny jsou seřazené |
| Cena cesty | počet tahů |

**Stavový prostor** je orientovaný graf (vrcholy = stavy, hrany = akce). **Řešení** = cesta z počátečního do cílového stavu, **optimální řešení** má nejnižší cenu.

**Rozdíl oproti T6:** graf bývá obrovský až nekonečný a není celý v paměti — generujeme ho **za běhu**.

**Obecné schéma:**
```
okraj (fringe) = {počáteční stav}
while okraj není prázdný:
    vyber uzel z okraje              ← strategie se liší jen tímto výběrem
    if je cílový: vrať řešení
    expanduj ho, následníky přidej do okraje
```

**Stromové prohledávání** si navštívené stavy nepamatuje (může se opakovat i zacyklit). **Grafové** udržuje množinu uzavřených stavů.

**Kritéria hodnocení:** **úplnost** (najde řešení, pokud existuje?), **optimálnost** (najde nejlevnější?), **časová** a **prostorová složitost**.
Značení: $b$ = faktor větvení, $d$ = hloubka nejmělčího řešení, $m$ = maximální hloubka.

---

## 4. Neinformované prohledávání

Nemá žádnou informaci o tom, jak daleko je cíl.

| Strategie | Vybírá | Úplná | Optimální | Čas | Prostor |
|---|---|---|---|---|---|
| **Do šířky (BFS)** | nejmělčí uzel (fronta) | ✅ | ✅ při stejných cenách | $O(b^{d+1})$ | $O(b^{d+1})$ |
| **Podle ceny (UCS)** | nejmenší $g(n)$ (prioritní fronta) | ✅ (ceny $\geq\varepsilon>0$) | ✅ | $O(b^{1+\lfloor C^*/\varepsilon\rfloor})$ | totéž |
| **Do hloubky (DFS)** | nejhlubší uzel (zásobník) | ❌ (nekonečné větve, cykly) | ❌ | $O(b^m)$ | $O(bm)$ |
| **S omezenou hloubkou** | DFS do hloubky $\ell$ | ❌ pro $\ell<d$ | ❌ | $O(b^\ell)$ | $O(b\ell)$ |
| **S postupným prohlubováním (IDS)** | DFS s limity 0, 1, 2, … | ✅ | ✅ při stejných cenách | $O(b^d)$ | $O(bd)$ |

($C^*$ = cena optimálního řešení; $b$ je konečné. U BFS se cíl testuje až při výběru uzlu z fronty, proto se stihne vygenerovat i další úroveň. S testem už při generování vychází $O(b^d)$.)

**IDS** spojuje malou paměť DFS s úplností BFS. Opakované procházení nevadí — většina uzlů leží v poslední vrstvě. Pro $b=10$, $d=5$ vygeneruje IDS 123 450 uzlů, zatímco BFS s testem až při výběru 1 111 100. I proti BFS s testem při generování (111 110 uzlů) je to jen asi o 11 % víc.

**Obousměrné prohledávání** — současně od startu i od cíle: $O(b^{d/2})$. Vyžaduje umět jít zpět a znát cílový stav.

---

## 5. Heuristické (informované) prohledávání

**Heuristika** $h(n)$ = **odhad** ceny nejlevnější cesty z $n$ do cíle. Platí $h(\text{cíl})=0$, $h(n)\geq0$.

Značení: $g(n)$ = cena cesty od startu do $n$ (známá), $h^*(n)$ = skutečná cena z $n$ do cíle (neznámá).

### Hladové prohledávání (greedy best-first)

Vybírá uzel s nejmenším $h(n)$ — co *vypadá* nejblíž cíli. Rychlé, ale **není optimální** (ignoruje, co už cesta stála) a stromová verze není úplná.

### A*

Vybírá uzel s nejmenším
$$f(n)=g(n)+h(n)$$
= odhad celkové ceny nejlevnějšího řešení **vedoucího přes $n$**.

**Podmínka optimálnosti — přípustná (admissible) heuristika:** $0\leq h(n)\leq h^*(n)$, tedy odhad **nikdy nenadhodnocuje**. Příklad: vzdálenost vzdušnou čarou při hledání cesty po silnici.

**Proč přípustnost stačí (stromová verze):** nechť je v okraji neoptimální cíl $G_2$ s cenou $g(G_2)>C^*$. Na optimální cestě je v okraji uzel $n$ s $f(n)=g(n)+h(n)\leq g(n)+h^*(n)=C^*<g(G_2)=f(G_2)$. A* tedy vybere $n$ dřív než $G_2$.

**Příklad:**

```
hrany:  S–A 1,  S–B 4,  A–B 2,  A–C 5,  B–C 2,  B–G 8,  C–G 3
h:      S=7, A=6, B=4, C=2, G=0
```

| Krok | Expanduji | Okraj po expanzi ($f=g+h$) |
|---|---|---|
| 1 | $S$ | $A$: $1+6=7$, $B$: $4+4=8$ |
| 2 | $A$ | $B$: $3+4=7$ (zlepšeno), $C$: $6+2=8$ |
| 3 | $B$ | $C$: $5+2=7$ (zlepšeno), $G$: $11+0=11$ |
| 4 | $C$ | $G$: $8+0=8$ (zlepšeno) |
| 5 | $G$ | **cíl**: $S\to A\to B\to C\to G$, cena **8** |

Hladové prohledávání by šlo $S\to B\to G$ (z $B$ má $G$ nejmenší $h$) s cenou **12**.

> ⚠️ Cílový test se provádí při **výběru** uzlu z okraje, ne při jeho vygenerování. V kroku 3 už byl $G$ nalezen, ale s cenou 11.

**Vlastnosti A\*:** úplný (konečné $b$, ceny $\geq\varepsilon>0$), optimální při splnění podmínek; čas v nejhorším případě **exponenciální**; hlavní problém je **paměť** — drží všechny vygenerované uzly. Řešení: **IDA\*** (postupné prohlubování podle $f$).

A* expanduje všechny uzly s $f(n)<C^*$, některé s $f(n)=C^*$ a žádné s $f(n)>C^*$.

**Speciální případy:** $h=0$ → UCS (Dijkstra). Jen $h$ bez $g$ → hladové prohledávání.

### Jak najít dobrou heuristiku

**Relaxace problému** — vynecháme některá omezení, cena řešení jednoduššího problému je přípustná heuristika původního.

Pro osmičku:
- $h_1$ = počet kamenů na špatném místě (kámen smí skočit kamkoli)
- $h_2$ = součet **manhattanských vzdáleností** kamenů od cíle (kameny se smí překrývat)

$h_2\geq h_1$ pro všechny stavy → $h_2$ **dominuje** a A* s ní neexpanduje víc uzlů (až na shody $f$). Z přípustných heuristik je lepší ta **větší**; maximum přípustných heuristik je opět přípustné.

**Kvalitu** heuristiky měří **efektivní faktor větvení** $b^*$ — faktor větvení ideálního stromu se stejným počtem vygenerovaných uzlů a hloubkou řešení. Čím blíž k 1, tím lépe.

---

## 6. Problémy s omezujícími podmínkami (CSP)

**Definice:** trojice $(X,D,C)$ — **proměnné** $X_1,\ldots,X_n$, jejich **domény** $D_1,\ldots,D_n$ a **omezení** $C$ určující povolené kombinace hodnot.

**Řešení** = **úplné** (všechny proměnné mají hodnotu) a **konzistentní** (neporušuje žádné omezení) přiřazení.

**Příklady:** barvení mapy, sudoku, $N$ dam, rozvrhování, SEND + MORE = MONEY.

**Rozdíl oproti obecnému prohledávání:** stav má vnitřní strukturu → lze použít **obecné** algoritmy a heuristiky nezávislé na konkrétním problému.

**Typy omezení:** unární ($X\neq$ červená), binární ($X\neq Y$), vyšší řád (*all-different*), měkká (preference). **Graf podmínek:** vrcholy = proměnné, hrany = binární omezení.

### Backtracking

DFS, které přiřazuje **jednu proměnnou v každém kroku** a při porušení podmínky se vrací:

```
BACKTRACK(přiřazení):
    if přiřazení je úplné: return přiřazení
    X = vyber nepřiřazenou proměnnou
    for každou hodnotu v z domény X:
        if X = v je konzistentní s přiřazením:
            výsledek = BACKTRACK(přiřazení ∪ {X = v})
            if výsledek ≠ neúspěch: return výsledek
    return neúspěch
```

Na pořadí přiřazování nezáleží (komutativita) → listů je nejvýše $d^n$ místo $n!\cdot d^n$. V nejhorším případě stále exponenciální — CSP je obecně **NP-úplný** (zahrnuje 3-SAT i barvení grafu).

### Heuristiky pro backtracking

| Rozhodnutí | Heuristika | Proč |
|---|---|---|
| Která proměnná? | **nejomezenější proměnná** (MRV) — nejméně zbývajících hodnot | narazit na neúspěch co nejdřív |
| Při shodě | **nejvíce omezující proměnná** — nejvíc omezení na nepřiřazené | nejvíc zúží zbytek |
| Která hodnota? | **nejméně omezující hodnota** (LCV) | nechat sousedům co nejvíc možností |

### Propagace omezení

**Dopředná kontrola (forward checking):** po přiřazení $X=v$ odstraň neslučitelné hodnoty z domén sousedů. Prázdná doména → okamžitý návrat.

**Propagace omezení:** navíc kontroluje nekonzistence **mezi zbývajícími proměnnými** a neslučitelné hodnoty dál odstraňuje. Nejznámější je hranová konzistence (algoritmus AC-3, viz Extra).

**Příklad:** barvení mapy barvami {Č, Z, M}; sousedí $A$–$B$, $A$–$C$, $B$–$C$, $C$–$D$.
1. Všechny proměnné mají 3 hodnoty, rozhodne nejvíce omezující proměnná: $C$ (3 sousedé): $C=$ Č.
2. Dopředná kontrola: $A,B,D\in\{Z,M\}$.
3. $A=Z$ → $B\in\{M\}$ → $B=M$, $D=Z$. Hotovo bez návratu.

**Struktura problému:** je-li graf podmínek **strom**, lze CSP vyřešit v čase $O(n\cdot d^2)$.

---

## 7. Hry

Prohledávání v přítomnosti **protihráče**. Klasické předpoklady: dva hráči se střídají, hra je **deterministická**, s **úplnou informací** a **nulovým součtem** (zisk jednoho = ztráta druhého). Příklady: šachy, dáma, piškvorky.

**Složky:** počáteční stav, hráč na tahu, povolené tahy, test konce, **užitková funkce** (utility) koncových stavů (+1 výhra, 0 remíza, −1 prohra). **Herní strom:** uzly = pozice, hrany = tahy.

**Řešením není cesta, ale strategie** — tah pro každou možnou odpověď soupeře.

---

## 8. Minimax

Hráč **MAX** maximalizuje užitek, **MIN** ho minimalizuje. Předpokládáme, že **oba hrají optimálně**.

$$\mathrm{minimax}(s)=\begin{cases}\mathrm{utility}(s)&\text{koncový stav}\\\max_a\mathrm{minimax}(\mathrm{result}(s,a))&\text{na tahu MAX}\\\min_a\mathrm{minimax}(\mathrm{result}(s,a))&\text{na tahu MIN}\end{cases}$$

**Příklad:**

```
MAX                    3
              /        |        \
MIN         3          2          1
          / | \      / | \      / | \
         3  5  9    2  7  4    6  1  8
```

MIN vybere v každém podstromu minimum (3, 2, 1), MAX z nich maximum → **3**, tah doleva.

**Vlastnosti:** prochází do hloubky; čas $O(b^m)$, prostor $O(bm)$. Optimální proti optimálnímu soupeři. Pro šachy ($b\approx35$, partie okolo 80 půltahů) je úplné prohledání nemožné → alfa-beta a ohodnocovací funkce.

---

## 9. Alfa-beta prořezávání

**Princip:** vynech větve, které **nemohou ovlivnit** výsledek. Vrátí **stejnou hodnotu kořene jako minimax**.

- $\alpha$ = nejlepší hodnota, kterou už má na cestě ke kořeni zaručenou **MAX** (začíná na $-\infty$)
- $\beta$ = nejlepší hodnota, kterou už má zaručenou **MIN** (začíná na $+\infty$)
- **Prořež, jakmile $\alpha\geq\beta$**

```
ALPHABETA(s, α, β, hráč):
    if s je koncový: return utility(s)
    if hráč == MAX:
        v = −∞
        for každého následníka s':
            v = max(v, ALPHABETA(s', α, β, MIN))
            α = max(α, v)
            if α ≥ β: break          // MIN by sem hru nepustil
        return v
    else:
        v = +∞
        for každého následníka s':
            v = min(v, ALPHABETA(s', α, β, MAX))
            β = min(β, v)
            if α ≥ β: break          // MAX má jinde lepší možnost
        return v
```

**Příklad na stejném stromu (zleva doprava):**
1. Levý MIN: listy 3, 5, 9 → hodnota 3. Kořen: $\alpha=3$.
2. Prostřední MIN: první list 2 → $\beta=2\leq\alpha$ → listy **7 a 4 prořezány**.
3. Pravý MIN: list 6 → $\beta=6$, pokračuj; list 1 → $\beta=1\leq\alpha$ → list **8 prořezán**.
4. Výsledek 3, navštíveno 6 z 9 listů.

**Závisí na pořadí tahů:**

| Pořadí | Složitost |
|---|---|
| Nejhorší | $O(b^m)$ — nic se neprořeže |
| Ideální (nejlepší tah první) | $O(b^{m/2})$ → za stejný čas **dvojnásobná hloubka** |

Pořadí se zlepšuje heuristikami (nejdřív braní figur) a výsledky z menší hloubky.

---

## 10. Ohodnocovací funkce

Ke koncovým stavům se u reálných her nedostaneme → v **omezené hloubce** nahradíme užitek **odhadem** $\mathrm{eval}(s)$.

**Požadavky:** v koncových stavech odpovídá pořadí užitkové funkce, rychle se počítá a koreluje se skutečnou šancí na výhru.

**Typicky vážený součet příznaků:**
$$\mathrm{eval}(s)=w_1f_1(s)+w_2f_2(s)+\cdots+w_nf_n(s)$$

Šachy: $f_1$ = rozdíl počtu dam (váha 9), věží (5), střelců a jezdců (3), pěšců (1), dále bezpečnost krále, kontrola středu. Váhy lze ručně nastavit nebo naučit strojovým učením.

V deterministických hrách záleží jen na **pořadí** ohodnocení, ne na konkrétních hodnotách: libovolná rostoucí transformace funkce eval vede ke stejnému tahu.

**Problémy omezené hloubky:**
- **Neklidné pozice** — zastavíme-li uprostřed výměny figur, odhad je zavádějící → *quiescence search*: prohledávej dál, dokud pozice není klidná.
- **Efekt horizontu** — program odsouvá nevyhnutelnou ztrátu za hranici, kam vidí.

---

## Extra

### Lokální prohledávání

Když nás zajímá jen **výsledný stav**, ne cesta (rozvrh, 8 dam). Pamatujeme si jen aktuální stav a přecházíme k sousedům → konstantní paměť, ale bez záruky optima.

| Metoda | Princip |
|---|---|
| **Hill climbing** | jdi vždy k nejlepšímu sousedovi; uvázne v lokálním optimu, na plošině či hřebeni |
| **Random restart** | opakuj hill climbing z náhodných stavů |
| **Simulované žíhání** | zhoršení o $\Delta E>0$ přijmi s pravděpodobností $e^{-\Delta E/T}$, teplota $T$ postupně klesá |
| **Genetické algoritmy** | populace stavů, křížení, mutace, výběr |

### Hranová konzistence

**Hranová konzistence (AC-3):** hrana $X\to Y$ je konzistentní, pokud pro každou hodnotu $x\in D_X$ **existuje** povolená hodnota $y\in D_Y$. Nevyhovující $x$ odstraníme. Zmenší-li se $D_X$, znovu zkontrolujeme hrany vedoucí **do** $X$.

```
AC-3:
    fronta = všechny hrany (X, Y) v obou směrech
    while fronta není prázdná:
        (X, Y) = vyjmi z fronty
        odstraň z D_X hodnoty bez podpory v D_Y
        if se D_X změnila:
            if D_X = ∅: return neúspěch
            přidej (Z, X) pro všechny sousedy Z ≠ Y
```

Složitost $O(c\cdot d^3)$ pro $c$ omezení a doménu velikosti $d$.

> ⚠️ Hranová konzistence **nezaručuje** řešení: trojúhelník obarvovaný 2 barvami je hranově konzistentní, a přesto neřešitelný. Proto se kombinuje s backtrackingem.

### Konzistentní heuristika

$h(n)\leq c(n,n')+h(n')$ pro každého následníka $n'$ (trojúhelníková nerovnost). Zaručuje optimálnost A* i při **grafovém** prohledávání, které uzavřené uzly znovu neotevírá. Konzistentní ⟹ přípustná, opačně ne.

### Hry s náhodou — expectiminimax

U her s kostkou (vrhcáby) přidáme **uzly náhody**, jejichž hodnota je vážený průměr: $\sum_rP(r)\cdot\mathrm{expectiminimax}(\mathrm{result}(s,r))$. Na rozdíl od minimaxu záleží i na konkrétních hodnotách eval, nejen na jejich pořadí.

### Monte Carlo Tree Search (MCTS)

Místo ohodnocovací funkce **simuluje** mnoho partií do konce a rozvíjí nadějné tahy: *výběr → expanze → simulace → zpětná propagace*. Vhodné pro go ($b\approx250$). AlphaGo (2016) spojil MCTS s neuronovými sítěmi.

### Typy prostředí agenta

Plně/částečně pozorovatelné, deterministické/stochastické, epizodické/sekvenční, statické/dynamické, diskrétní/spojité, s jedním/více agenty. Šachy: plně pozorovatelné, deterministické, sekvenční, diskrétní, dva agenti.

### AND/OR grafy

Rozklad problému na podproblémy: v **OR** uzlu stačí vyřešit jednoho následníka, v **AND** uzlu všechny. Řešením je podstrom, ne cesta. Herní strom je speciální případ (můj tah = OR, soupeřův = AND).

### Milníky

1950 Turingův test · 1956 konference v Dartmouthu (název „artificial intelligence") · 1997 Deep Blue porazil Kasparova v šachu · 2016 AlphaGo porazil Lee Sedola v go
