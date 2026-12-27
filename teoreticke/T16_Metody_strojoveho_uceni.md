# T16 — Metody strojového učení

> **Zadání:** Lineární regrese a metoda nejmenších čtverců. Hierarchické shlukování, algoritmus k-means. Neuronové sítě: Model umělého neuronu, vícevrstvé sítě a jejich vyjadřovací schopnosti. Učení modelů pomocí gradientního sestupu. *(IB031)*

> **Nutné minimum** *(odhad podle zadání otázky, ne podle celého předmětu)*
> - lineární regrese: model, součet čtverců chyb, spočítat přímku pro tři body
> - **gradientní sestup**: vzorec, intuice, vliv rychlosti učení, lokální minima
> - **k-means** na malém příkladu a jeho slabiny; **hierarchické shlukování** a rozdíl single / complete / average
> - neuron (vzorec, geometrický význam), proč jeden neuron neumí **XOR** a jak ho zvládne síť
> - vyjadřovací schopnosti vícevrstvé sítě, princip **zpětné propagace** jako řetězového pravidla
>
> Obecné odvození backpropagace s indexy se hodí umět vysvětlit, ne nutně odvodit celé.

---

## 1. Lineární regrese

**Úloha:** předpovědět **číselnou** hodnotu $y$ z příznaků $\vec x$ (cena bytu z plochy). Učení **s učitelem**.

**Model:**
$$h(\vec x)=w_0+w_1x_1+\cdots+w_dx_d=\vec w\cdot\tilde{\vec x},\qquad\tilde{\vec x}=(1,x_1,\ldots,x_d)$$

$w_0$ je absolutní člen (**bias**), $w_i$ říká, o kolik se změní predikce, když $x_i$ vzroste o 1. Pro jeden příznak je grafem **přímka**, obecně nadrovina.

> Model je „lineární" ve **vahách**. Přidáme-li příznaky $x^2, x^3$, dostaneme polynomiální regresi stejnou metodou.

---

## 2. Metoda nejmenších čtverců

**Reziduum** = rozdíl predikce a skutečnosti. Hledáme váhy s nejmenším součtem čtverců reziduí:
$$E(\vec w)=\frac12\sum_{i=1}^n\left(h(\vec x_i)-y_i\right)^2$$

(Faktor $\frac12$ jen zjednoduší derivaci, polohu minima nemění.)

```
y │        ● 
  │      ┆ ／       ┆ = reziduum
  │   ／┆         (svislá vzdálenost bodu od přímky)
  │ ／ ●
  └──────────── x
```

**Proč čtverce:** kladné a záporné chyby se nevyruší, velké chyby jsou penalizovány víc, funkce je hladká a konvexní. Navíc odpovídá maximální věrohodnosti, má-li šum normální rozdělení. **Nevýhoda:** citlivost na odlehlé hodnoty.

### Řešení pro jeden příznak

Položením parciálních derivací rovných nule:
$$w_1=\frac{\sum(x_i-\bar x)(y_i-\bar y)}{\sum(x_i-\bar x)^2}=\frac{\mathrm{Cov}(x,y)}{\mathrm{Var}(x)},\qquad w_0=\bar y-w_1\bar x$$

**Příklad:** body $(1,2),(2,3),(3,5)$. $\bar x=2$, $\bar y=\frac{10}3$.
- čitatel: $(-1)(-\frac43)+0+(1)(\frac53)=3$, jmenovatel: $1+0+1=2$
- $w_1=1{,}5$, $w_0=\frac{10}3-3=\frac13$ → $\hat y=\frac13+1{,}5x$

### Obecné řešení — normální rovnice

$X$ je matice s řádky $\tilde{\vec x}_i$, $\vec y$ vektor cílových hodnot:
$$X^TX\vec w=X^T\vec y\qquad\Rightarrow\qquad\vec w=(X^TX)^{-1}X^T\vec y$$

Vzorec platí, má-li $X$ lineárně nezávislé sloupce. **Geometricky:** $X\vec w$ je kolmý průmět $\vec y$ na podprostor generovaný sloupci $X$ (viz ortogonální projekce v T1).

| | Normální rovnice | Gradientní sestup |
|---|---|---|
| Postup | přímý výpočet | iterativní |
| Složitost v počtu příznaků $d$ | $O(d^3)$ — pro velká $d$ nevhodné | levná iterace |
| Hyperparametry | žádné | rychlost učení $\varepsilon$ |
| Použitelnost | jen lineární regrese | obecně (logistická regrese, sítě) |

---

## 3. Gradientní sestup

**Princip:** gradient $\nabla E$ ukazuje směr **nejrychlejšího růstu** funkce. Chceme-li chybu snížit, jdeme opačně. *Analogie: sestup z kopce v mlze — v každém místě nahmatám nejprudší směr dolů a udělám krok.*

$$\vec w^{(t+1)}=\vec w^{(t)}-\varepsilon\,\nabla E(\vec w^{(t)}),\qquad\nabla E=\left(\frac{\partial E}{\partial w_0},\ldots,\frac{\partial E}{\partial w_d}\right)$$

$\varepsilon>0$ je **rychlost učení (learning rate)**, v literatuře často značená $\eta$.

```
gradient_descent(E, ε):
    w = náhodná inicializace
    repeat:
        w = w − ε · ∇E(w)
    until změna je malá, nebo byl dosažen max. počet kroků
```

**Pro lineární regresi:** $\dfrac{\partial E}{\partial w_j}=\sum_i\left(h(\vec x_i)-y_i\right)x_{ij}$

**Příklad jednoho kroku** (body výše, start $\vec w=(0,0)$, $\varepsilon=0{,}05$):
- Predikce jsou 0, rezidua $-2,-3,-5$, chyba $E=\frac12(4+9+25)=19$.
- $\frac{\partial E}{\partial w_0}=-10$, $\frac{\partial E}{\partial w_1}=-2-6-15=-23$
- Nové váhy: $(0{,}5;\ 1{,}15)$, chyba klesne na $\approx0{,}63$.

### Volba rychlosti učení

- příliš **malá** → pomalá konvergence
- příliš **velká** → přeskakování minima, případně divergence
- v praxi se postupně snižuje, nebo se přizpůsobuje (momentum, Adam)

### Lokální minima

Pro **konvexní** $E$ (lineární a logistická regrese) je každé lokální minimum globální → sestup s vhodným $\varepsilon$ konverguje ke globálnímu minimu. Neuronové sítě mají **nekonvexní** $E$ → výsledek závisí na inicializaci, metoda může skončit v lokálním minimu nebo se zpomalit u sedlového bodu.

### Varianty podle množství dat v kroku

| Varianta | Gradient z | Vlastnosti |
|---|---|---|
| **Batch** | všech dat | přesný směr, drahý krok |
| **Stochastic (SGD)** | jednoho příkladu | levný, zašuměný krok; šum může pomoci opustit lokální minimum |
| **Mini-batch** | malé dávky (např. 32–256) | kompromis, standard v praxi, využije GPU |

**Epocha** = jeden průchod celou trénovací množinou.

---

## 4. Shlukování — úvod

**Shlukování (clustering)** — rozdělit data do skupin tak, aby si prvky **uvnitř** shluku byly podobné a prvky **různých** shluků odlišné. Učení **bez učitele**. Využití: segmentace zákazníků, komprese barev obrázku, seskupování dokumentů.

Podobnost se měří vzdáleností (typicky eukleidovskou) → **data je vhodné škálovat**.

---

## 5. Algoritmus k-means

**Cíl:** pro zadané $k$ rozdělit data do shluků $C_1,\ldots,C_k$ s minimálním součtem čtverců vzdáleností od středů (**centroidů**):
$$J=\sum_{j=1}^k\sum_{\vec x\in C_j}\|\vec x-\vec\mu_j\|^2$$

```
K-MEANS(data, k):
    zvol k počátečních centroidů (např. náhodné body dat)
    repeat:
        1. PŘIŘAZENÍ:  každý bod přiřaď nejbližšímu centroidu
        2. AKTUALIZACE: centroid = průměr bodů svého shluku
    until se přiřazení nezmění
```

**Příklad:** body $1,2,4,9,10,12$, $k=2$, počáteční centroidy $1$ a $2$.

| Iterace | Shluk 1 | Shluk 2 | Nové centroidy |
|---|---|---|---|
| 1 | $\{1\}$ | $\{2,4,9,10,12\}$ | $1;\ 7{,}4$ |
| 2 | $\{1,2,4\}$ | $\{9,10,12\}$ | $2{,}33;\ 10{,}33$ |
| 3 | $\{1,2,4\}$ | $\{9,10,12\}$ | beze změny → konec |

**Proč vždy skončí:** oba kroky hodnotu $J$ nezvýší a rozdělení do shluků je konečně mnoho.

**Složitost:** $O(n\cdot k\cdot d)$ na iteraci, iterací bývá málo. Najít **globálně** optimální rozdělení je ale NP-těžké, algoritmus je heuristika.

**Vlastnosti:**
- ✅ jednoduchý, rychlý, vhodný pro velká data
- ❌ $k$ musíme zadat předem
- ❌ najde jen **lokální** minimum, závisí na inicializaci → spustit vícekrát, nebo použít **k-means++** (centroidy voleny daleko od sebe)
- ❌ předpokládá zhruba kulové, podobně velké shluky
- ❌ citlivý na odlehlé hodnoty (průměr)

**Volba $k$:** **metoda lokte** — vykreslíme $J$ podle $k$ a hledáme zlom, kde další shluky přestanou výrazně pomáhat. Nebo **silueta** (viz Extra).

> ⚠️ $J$ s rostoucím $k$ klesá a pro $k=n$ je nulové, proto nelze jednoduše vybrat $k$ s nejmenším $J$.

> ⚠️ **k-means ≠ kNN.** k-means je shlukování bez učitele ($k$ = počet shluků), kNN klasifikace s učitelem ($k$ = počet sousedů).

---

## 6. Hierarchické shlukování

Místo jednoho rozdělení vytvoří celou **hierarchii** shluků, kterou zobrazuje **dendrogram**. Počet shluků zvolíme až dodatečně „řezem".

- **Aglomerativní (zdola nahoru)** — začne s $n$ jednoprvkovými shluky a opakovaně **spojuje dva nejbližší**. Běžnější.
- **Divizní (shora dolů)** — začne jedním shlukem a dělí.

```
AGLOMERATIVNÍ(data):
    každý bod = samostatný shluk
    while počet shluků > 1:
        najdi dva nejbližší shluky a spoj je
        zapiš vzdálenost spojení (= výška v dendrogramu)
```

### Vzdálenost mezi shluky (linkage)

| Typ | Vzdálenost shluků $A,B$ | Chování |
|---|---|---|
| **Single** | **nejmenší** vzdálenost dvojice bodů | umí protáhlé tvary, hrozí **řetězení** |
| **Complete** | **největší** vzdálenost dvojice bodů | kompaktní shluky, citlivé na odlehlé body |
| **Average** | průměr přes všechny dvojice | kompromis |

**Příklad:** body $1,2,5,7,14$, **single linkage**:

| Krok | Spojení | Vzdálenost |
|---|---|---|
| 1 | $\{1\}+\{2\}$ | 1 |
| 2 | $\{5\}+\{7\}$ | 2 |
| 3 | $\{1,2\}+\{5,7\}$ | 3 (= $5-2$) |
| 4 | $\{1,2,5,7\}+\{14\}$ | 7 (= $14-7$) |

```
výška
 7 │      ┌──────────┐
   │      │          │        ← řez ve výšce 5 → 2 shluky:
 3 │   ┌──┴──┐       │          {1,2,5,7} a {14}
 2 │   │   ┌─┴─┐     │
 1 │ ┌─┴─┐ │   │     │
   └─1───2─5───7─────14
```

U **complete linkage** by kroky 3 a 4 nastaly ve výškách $6$ (= $7-1$) a $13$ (= $14-1$).

**Složitost:** paměť $O(n^2)$ na matici vzdáleností, čas naivně $O(n^3)$, s lepšími strukturami $O(n^2\log n)$ → nevhodné pro velká data.

### k-means vs. hierarchické shlukování

| | k-means | Hierarchické |
|---|---|---|
| Počet shluků | zadat předem | zvolit až z dendrogramu |
| Výstup | jedno rozdělení | celá hierarchie |
| Determinismus | závisí na inicializaci | deterministické (až na shody) |
| Velká data | ✅ | ❌ |
| Tvar shluků | kulový | podle linkage |
| Oprava rozhodnutí | body se mohou přesouvat | spojení je **nevratné** |

---

## 7. Model umělého neuronu

Inspirován biologickým neuronem: přijímá vstupy, váží je a vydá výstup.

```
x₁ ──w₁──┐
x₂ ──w₂──┤►  Σ ──ξ──► σ(ξ) ──► y
x₃ ──w₃──┘   ▲
             w₀ (bias, vstup x₀ = 1)
```

$$\xi=w_0+\sum_{i=1}^nw_ix_i\quad\text{(vnitřní potenciál)},\qquad y=\sigma(\xi)$$

**Geometricky:** rovnice $\xi=0$ určuje **nadrovinu**, neuron rozlišuje, na které straně vstup leží. $\vec w$ je její normálový vektor.

### Aktivační funkce

| Funkce | Vzorec | Poznámka |
|---|---|---|
| Ostrá nelinearita (skok) | $1$ pro $\xi\geq0$, jinak $0$ | perceptron; derivace je 0 → nelze použít gradient |
| **Sigmoida** | $\frac1{1+e^{-\xi}}$ | derivace $\sigma(1-\sigma)$; výstup jako pravděpodobnost |
| **tanh** | $\tanh\xi$ | výstup $(-1,1)$ |
| **ReLU** | $\max(0,\xi)$ | dnes výchozí ve skrytých vrstvách |
| Lineární | $\xi$ | výstupní neuron pro regresi |

Neuron se sigmoidou je přesně **logistická regrese** (T15), lineární neuron je **lineární regrese**.

### Perceptron a jeho omezení

Jeden neuron se skokovou aktivací realizuje jen **lineárně separabilní** funkce:
- AND: $x_1+x_2-1{,}5\geq0$; OR: $x_1+x_2-0{,}5\geq0$; NOT: $-x_1+0{,}5\geq0$
- **XOR nelze** — žádná přímka neoddělí $\{(0,1),(1,0)\}$ od $\{(0,0),(1,1)\}$

**Perceptronové učení:** po špatné klasifikaci $\vec w\leftarrow\vec w+\varepsilon(y-\hat y)\vec x$. Pro lineárně separabilní data v konečně mnoha krocích skončí.

---

## 8. Vícevrstvé sítě

**Vícevrstvý perceptron (MLP)** — neurony ve vrstvách, každý je spojen se všemi neurony následující vrstvy, bez cyklů (**dopředná** síť).

```
vstupní      skrytá       výstupní
  x₁ ○ ─────► ○ ─────►
       ╲   ╱  ○   ╲     ○ → y
  x₂ ○ ─────► ○ ─────►
```

**Dopředný výpočet:** po vrstvách $\vec h^{(l)}=\sigma\left(W^{(l)}\vec h^{(l-1)}+\vec b^{(l)}\right)$.

- **Architektura** — počet vrstev a neuronů (hyperparametry)
- **Aktivita** — výpočet výstupu ze vstupu
- **Učení** — nastavení vah

### XOR dvouvrstvou sítí (umět na tabuli)

Skokové neurony, $\text{XOR}=\text{OR}\land\neg\text{AND}$:
- $h_1=[x_1+x_2-0{,}5\geq0]$ (OR)
- $h_2=[x_1+x_2-1{,}5\geq0]$ (AND)
- $y=[h_1-h_2-0{,}5\geq0]$

| $x_1$ | $x_2$ | $h_1$ | $h_2$ | $y$ |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | **0** |
| 0 | 1 | 1 | 0 | **1** |
| 1 | 0 | 1 | 0 | **1** |
| 1 | 1 | 1 | 1 | **0** |

### Vyjadřovací schopnosti

**Sítě se skokovou aktivací** (počítáme vrstvy neuronů bez vstupní):

| Vrstev | Co umí oddělit |
|---|---|
| 1 | poloprostor |
| 2 | mimo jiné každou konvexní oblast ohraničenou konečně mnoha nadrovinami (průnik poloprostorů) |
| 3 | sjednocení takových oblastí → dostatečně velká síť aproximuje libovolný rozumný tvar |

- **Booleovské funkce:** každou lze realizovat dvouvrstvou sítí (podle DNF: skrytá vrstva = AND, výstup = OR), může ale potřebovat exponenciálně mnoho neuronů.
- **Cybenkova věta (o univerzální aproximaci):** síť s **jednou skrytou vrstvou** a vhodnou nelineární aktivací (např. sigmoida) dokáže s libovolnou přesností aproximovat každou **spojitou funkci** na omezené uzavřené množině, má-li dost neuronů.

> ⚠️ Věta zaručuje jen **existenci** vah. Neříká, kolik neuronů je potřeba, ani že je učení najde. V praxi bývají hlubší sítě úspornější než jedna obrovská vrstva.

> ⚠️ **Nelinearita je nutná.** Složení lineárních vrstev $W_2(W_1\vec x)=(W_2W_1)\vec x$ je opět jen lineární funkce — síť by nebyla silnější než jediná vrstva.

---

## 9. Učení neuronové sítě — zpětná propagace

**Chybová funkce:** pro regresi součet čtverců, pro klasifikaci křížová entropie. Minimalizuje se **gradientním sestupem** (v praxi mini-batch).

**Backpropagation** = efektivní výpočet gradientu $\frac{\partial E}{\partial w}$ pro všechny váhy pomocí **řetězového pravidla**, od výstupu ke vstupu.

1. **Dopředný průchod** — spočítej výstupy všech neuronů a chybu.
2. **Zpětný průchod** — od výstupní vrstvy počítej, jak chyba závisí na výstupu $y_j$ každého neuronu. Pro výstupní neuron a kvadratickou chybu je to $y_j-d_j$ (skutečný minus požadovaný výstup), pro skrytý neuron
$$\frac{\partial E}{\partial y_j}=\sum_{r\in j^{\to}}\frac{\partial E}{\partial y_r}\,\sigma'(\xi_r)\,w_{rj}$$
kde $j^\to$ jsou neurony následující vrstvy, do nichž vede hrana z $j$.
3. **Gradient váhy** $w_{ji}$ (hrana **z** neuronu $i$ **do** $j$):
$$\frac{\partial E}{\partial w_{ji}}=\frac{\partial E}{\partial y_j}\,\sigma'(\xi_j)\,y_i$$
4. **Aktualizace** $w\leftarrow w-\varepsilon\frac{\partial E}{\partial w}$.

**Efektivita:** oba průchody mají složitost lineární v počtu vah. Počítat derivaci každé váhy zvlášť by stálo celý průchod na každou z nich.

**Příklad:** $x=1$, sigmoidní skrytý neuron s $w_1=0{,}5$, lineární výstup s $w_2=2$ (bez biasů), cíl $t=1$, $E=\frac12(y-t)^2$.
- Dopředně: $h=\sigma(0{,}5)\approx0{,}622$; $y=2h\approx1{,}245$; $E\approx0{,}030$
- Zpětně: $\frac{\partial E}{\partial y}=y-t\approx0{,}245$
- $\frac{\partial E}{\partial w_2}=0{,}245\cdot h\approx0{,}152$
- $\frac{\partial E}{\partial w_1}=0{,}245\cdot w_2\cdot h(1-h)\cdot x\approx0{,}115$

Obě derivace jsou kladné → obě váhy se zmenší → výstup klesne blíž k cíli.

**Praktické problémy:**

| Problém | Příčina | Náprava |
|---|---|---|
| **Mizející gradient** | $\sigma'\leq\frac14$, násobí se přes mnoho vrstev | ReLU, vhodná inicializace, reziduální spojení |
| **Symetrie** | stejné počáteční váhy → neurony se učí totéž | **náhodná** inicializace |
| **Přeučení** | mnoho parametrů | více dat, L2 regularizace, dropout, early stopping |

---

## Extra

### Další druhy vzdálenosti shluků

**Centroid linkage** — vzdálenost centroidů. **Wardova metoda** — spojí dvojici s nejmenším nárůstem součtu čtverců, cílem je podobná k-means.

### Odvození vzorce pro $w_0, w_1$

$\frac{\partial E}{\partial w_0}=\sum(w_0+w_1x_i-y_i)=0\Rightarrow w_0=\bar y-w_1\bar x$ (přímka prochází bodem $(\bar x,\bar y)$). Dosazením do $\frac{\partial E}{\partial w_1}=\sum(w_0+w_1x_i-y_i)x_i=0$ vyjde vzorec pro $w_1$.

### Koeficient determinace

$R^2=1-\frac{\sum(y_i-\hat y_i)^2}{\sum(y_i-\bar y)^2}$ — jakou část variability $y$ model vysvětluje. $1$ = dokonalé, $0$ = stejné jako předpovídat vždy průměr.

### Silueta

Pro bod: $a$ = průměrná vzdálenost k bodům vlastního shluku, $b$ = nejmenší průměrná vzdálenost k jinému shluku. $s=\frac{b-a}{\max(a,b)}\in[-1,1]$, blízko 1 = dobře zařazený bod. Průměr přes data slouží k volbě $k$.

### DBSCAN

Shlukování podle **hustoty**: shluk je souvislá oblast, kde má bod v okolí $\varepsilon$ aspoň *minPts* bodů. Nepotřebuje počet shluků, zvládá libovolné tvary a osamocené body označí jako šum.

### Typy sítí

- **Konvoluční (CNN)** — sdílené lokální filtry, obraz
- **Rekurentní (RNN, LSTM)** — cykly, sekvence
- **Transformer** — mechanismus pozornosti (attention), základ jazykových modelů
