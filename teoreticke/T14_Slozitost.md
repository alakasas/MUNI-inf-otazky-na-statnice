# T14 — Složitost

> **Zadání:** Složitost algoritmu versus složitost problému. Složitostní třídy (P, NP, PSPACE) a vztahy mezi nimi, příklady problémů z jednotlivých tříd. Těžkost a úplnost problému v dané třídě, polynomiální redukce problémů, NP-úplné úlohy. *(IB107)*

---
## 1. Složitost algoritmu vs. složitost problému

**Složitost algoritmu** vyjadřuje náročnost *konkrétního algoritmu* na výpočetní zdroje. Vždy se bere **nejhorší případ** přes všechny vstupy dané délky $n$.
 
$$\mathrm{Time}_\mathcal{A}(n) = \max\{\text{délka výpočtu } \mathcal{A} \text{ na vstupu } x \mid |x| = n\}$$

**Složitost problému** je složitost *optimálního* algoritmu řešícího daný problém — tedy nejlepší, čeho lze vůbec dosáhnout.
 
> **Klíčový rozdíl:** Složitost algoritmu hodnotí jedno konkrétní řešení. Složitost problému říká, jak efektivně *lze* problém vůbec řešit. Pokud najdeme lepší algoritmus, složitost algoritmu klesne; složitost problému se nemění.
 
**Příklad — komparativní třídění:**
 
| | Časová složitost | Prostorová složitost |
|---|---|---|
| Insertion sort | $\mathcal{O}(n^2)$ | $\mathcal{O}(1)$ |
| Merge sort | $\mathcal{O}(n \log n)$ | $\mathcal{O}(n)$ |
| Heap sort | $\mathcal{O}(n \log n)$ | $\mathcal{O}(1)$ |
| **Složitost problému** | $\Theta(n \log n)$ | $\Theta(1)$ |
 
Časová dolní mez $\Omega(n \log n)$ platí pro *každý* komparativní algoritmus — vstup o velikosti $n$ má $n!$ možných permutací. Pro eliminaci všech špatných a dosáhnutí té správné musí rozhodovací strom mít hloubku $\ge \log_2(n!) = \Theta(n \log n)$. Heap sort obě meze (časovou i prostorovou) dosahuje.
 
> **Poznámka:** Časová a prostorová složitost problému se posuzují *nezávisle* — každá jako optimum přes všechny algoritmy zvlášť. Nemusí existovat jediný algoritmus, který dosahuje obou optim zároveň.


---

## 2. Asymptotická notace

Pro funkci $g : \mathbb{N} \to \mathbb{R}_0^+$:

$$\mathcal{O}(g) = \{f \mid \exists\, c > 0, n_0 : \forall n \ge n_0 :\ f(n) \le c \cdot g(n)\} \quad \text{(horní odhad)}$$

$$\Omega(g) = \{f \mid \exists\, c > 0, n_0 : \forall n \ge n_0 :\ f(n) \ge c \cdot g(n)\} \quad \text{(dolní odhad)}$$

$$\Theta(g) = \mathcal{O}(g) \cap \Omega(g) \quad \text{(těsný odhad)}$$

**Ekvivalentní definice přes limitu:**

$$f \in \mathcal{O}(g) \iff \limsup_{n\to\infty}\frac{f(n)}{g(n)} < \infty$$
$$\qquad f \in \Omega(g) \iff \liminf_{n\to\infty}\frac{f(n)}{g(n)} > 0$$
$$\qquad 0 < \lim_{n\to\infty}\frac{f(n)}{g(n)} < \infty \implies f \in \Theta(g)$$

(U $\Theta$ jen implikace: limita nemusí existovat, i když $f\in\Theta(g)$.)
 
$\limsup$ (limita superior) = největší hromadná hodnota posloupnosti, tj. $\lim_{n\to\infty} \sup_{k \ge n} a_k$. $\liminf$ (limita inferior) = nejmenší hromadná hodnota, tj. $\lim_{n\to\infty} \inf_{k \ge n} a_k$. Používáme je místo $\lim$, protože $\lim$ nemusí existovat (např. oscilující funkce — v takový případech bereme nejvyšší/nejmenší dosaženou hodnotu) — pro „rozumné" funkce jako polynomy platí $\limsup = \liminf = \lim$.


**Polynomiální složitost:** $\mathcal{O}(n^k)$ pro nějaké $k$ — považována za efektivní.
**Exponenciální složitost:** $\mathcal{O}(k^n)$ pro $k > 1$ — neefektivní.

---

## 3. Složitostní třídy
 
Všechny třídy jsou definovány pro **rozhodovací problémy** (výstup ano/ne).
 
| Třída | Model | Zdroj | Mez |
|---|---|---|---|
| **L** (LOGSPACE) | DTS | prostor (pracovní páska) | $\mathcal{O}(\log n)$ |
| **P** | DTS | čas | $\mathcal{O}(n^k)$ |
| **NP** | NTS | čas | $\mathcal{O}(n^k)$ |
| **PSPACE** | DTS | prostor | $\mathcal{O}(n^k)$ |
| **NPSPACE** | NTS | prostor | $\mathcal{O}(n^k)$ |
| **EXP** | DTS | čas | $\mathcal{O}(2^{n^k})$ |
| **EXPSPACE** | DTS | prostor | $\mathcal{O}(2^{n^k})$ |
**Formální definice ze šablony:** *"Problém $L$ patří do třídy $\mathcal{C}$, pokud existuje \[DTS/NTS\] $M$ (a konstanta $k$) takový, že $M$ rozhoduje $L$ a \[Time/Space\]$_M(n) \in$ \[mez\]."*
 
Příklad pro P: *"Existuje DTS $M$ a $k \in \mathbb{N}$ takové, že $M$ rozhoduje $L$ a $\mathrm{Time}_M(n) \in \mathcal{O}(n^k)$."*
 
> **Proč je EXP deterministické, přestože NP je nedeterministické?** EXP a NP jsou různé dimenze — NP je nedeterministický stroj s *polynomiálním* časem, EXP je deterministický stroj s *exponenciálním* časem. Nejde o protiklad: NTS s polynomiálním časem lze simulovat DTS s exponenciálním časem (prochází všechny větve postupně) — proto $NP \subseteq EXP$. Nedeterministická obdoba EXP je třída **NEXP** ($EXP \subseteq NEXP$, stejnou logikou jako $P \subseteq NP$).


> **Poznámka k L:** vstupní páska se do prostoru nezapočítává (je read-only) — jinak by každý problém spotřeboval $\Omega(n)$ prostoru jen na přečtení vstupu.
 
### Inkluze a vztahy
 
$$L \subseteq P \subseteq NP \subseteq PSPACE = NPSPACE \subseteq EXP \subseteq EXPSPACE$$
 
```
┌────────────────────────────────────┐
│  EXPSPACE                          │
│  ┌─────────────────────────────┐   │
│  │  EXP                        │   │
│  │  ┌────────────────────────┐ │   │
│  │  │  PSPACE = NPSPACE      │ │   │
│  │  │  ┌───────┐  ┌────────┐ │ │   │
│  │  │  │  NP   │  │ co-NP  │ │ │   │
│  │  │  │  ┌──┐ │  │        │ │ │   │
│  │  │  │  │P │ │  │        │ │ │   │
│  │  │  │  │┌┐│ │  │        │ │ │   │
│  │  │  │  │└L┘ │  │        │ │ │   │
│  │  │  │  └──┘ │  │        │ │ │   │
│  │  │  └───────┘  └────────┘ │ │   │
│  │  └────────────────────────┘ │   │
│  └─────────────────────────────┘   │
└────────────────────────────────────┘
```
 
$P$ leží v **průniku** $NP$ a co-$NP$ (diagram to zjednodušuje).

Zdůvodnění klíčových inkluzí:
- $L \subseteq P$: stroj s $\mathcal{O}(\log n)$ prostorem má jen $2^{\mathcal{O}(\log n)} = \mathrm{poly}(n)$ různých konfigurací (stav × pozice na páskách × obsah pracovní pásky). Pokud by navštívil stejnou konfiguraci dvakrát, cyklil by navždy (a tedy by nezastavil) — korektní algoritmus tedy každou konfiguraci navštíví nejvýš jednou, takže běží v polynomiálním čase.
- $P \subseteq NP$: deterministický TS je speciální případ nedeterministického TS — ten, který má v každém kroku jen jednu možnost přechodu. Pokud tedy $L$ rozhoduje nějaký DTS v čase $n^k$, ten samý stroj je triviálně i platný NTS, takže $L \in NP$. *(Netriviální a otevřený je opačný směr: $NP \subseteq P$?)*
- $NP \subseteq PSPACE$: v $k$ krocích výpočtu může stroj zapsat nejvýš $k$ nových buněk pásky, takže polynomiální čas implikuje nejvýš polynomiální prostor. Tím dostaneme $NP\subseteq NPSPACE$ a podle Savitche $NPSPACE=PSPACE$.
- **$NP \subseteq EXP$:** mějme $L \in NP$ — NTS $M$ rozhodující $L$ v čase $n^k$. V každém kroku má $M$ na výběr z konstantně mnoha ($b$) přechodů, takže za $n^k$ kroků vznikne strom výpočtu hloubky $n^k$ s až $b^{n^k}$ listy (větvemi). Deterministický stroj nemá možnost se „rozvětvit" — místo toho prochází všechny větve postupně (např. do hloubky, podobně jako backtracking). Celkový čas: $n^k \cdot b^{n^k} = \mathcal{O}(2^{n^{k'}})$ pro nějaké $k'$ — exponenciální, ale na deterministickém stroji. *Intuice: nedeterminismus = schopnost „uhodnout" správnou větev; determinismus to nahradí vyzkoušením všech větví, jejichž počet roste exponenciálně s počtem kroků.*
- $PSPACE = NPSPACE$: **dokázáno** Savitchovou větou (viz sekce 4).
- $EXP \subseteq EXPSPACE$: stejným argumentem jako $NP \subseteq PSPACE$ — v $k$ krocích lze zapsat nejvýš $k$ buněk, takže exponenciální čas implikuje nejvýš exponenciální prostor.


> **Otevřené otázky:** $P \overset{?}{=} NP$, $NP \overset{?}{=} EXP$ — obě nevyřešeny, víme jen $P \subseteq NP \subseteq EXP$. Naproti tomu $PSPACE = NPSPACE$ je **dokázané** — v prostorové složitosti nedeterminismus nepomáhá více než kvadraticky (Savitch).
 
### Třída NP — dvě ekvivalentní definice
 
**(1) Přes NTS:** $L \in NP$, pokud existuje NTS s polynomiální časovou složitostí, který $L$ rozhoduje.
 
**(2) Přes verifikátor:** $L \in NP$ právě tehdy, když existuje polynomiální algoritmus $V$ a polynom $p$ takové, že:
 
$$x \in L \iff \exists\, y,\, |y| \le p(|x|) : V(x, y) = \mathit{True}$$
 
Řetězec $y$ = **certifikát** (svědek). Intuice: *nevíme, jak řešení najít, ale umíme ho ověřit polynomiálně.*
 
### Příklady problémů podle třídy
 
| Třída                  | Příklady                                                         |
| ---------------------- | ---------------------------------------------------------------- |
| **L**                  | příslušnost slova k regulárnímu jazyku, rozhodnutí sudosti čísla |
| **P**                  | řazení, GCD, test prvočíselnosti, SSSP, minimální kostra         |
| **NP**                 | SUBSET-SUM, 3-SAT, CLIQUE, VERTEX-COVER, faktorizace (rozhodovací verze) |
| **NP-těžké** (mimo NP) | TSP optimalizační verze, Halting problem                         |
| **PSPACE**             | kvantifikované booleovské formule (QBF)                          |
| **EXP**                | šachy na $n \times n$ šachovnici                                 |
| **Nerozhodnutelné**    | Halting problem, CFG-Equality                                    |
 
**Certifikáty pro NP příklady:**
- SUBSET-SUM: podmnožina $X$ (sečteme v $\mathcal{O}(n)$)
- 3-SAT: ohodnocení proměnných (dosadíme v $\mathcal{O}(n)$)
- Faktorizace: seznam prvočinitelů (vynásobíme a ověříme prvočíselnost v polynomiálním čase)

**Regulární jazyky:** patří do $L \subseteq P \subseteq NP \subseteq PSPACE$. Simulace DFA potřebuje jen $\mathcal{O}(1)$ pracovního prostoru (uložit aktuální stav) — $\mathcal{O}(1) \subseteq \mathcal{O}(\log n)$ (prostor).

---

## 4. Savitchova věta

$$NSPACE(f(n)) \subseteq SPACE(f(n)^2) \quad \text{pro každou prostorově konstruovatelnou funkci } f(n) \ge \log n$$

**Důsledek:** $PSPACE = NPSPACE$ (kvadrát polynomu je stále polynom).

**Proč kvadraticky?** Důkaz stojí na rekurzivním půlení: chceme zjistit, zda NTS dojde z konfigurace $C_1$ do $C_2$ v $t$ krocích. DTS zkouší všechny mezikonfigurace $C_{mid}$ a rekurzivně ověřuje obě poloviny:

```
reach(C_start, C_end, t):
    if t == 1: zkontroluj přímo
    for každou C_mid (velikost f(n)):
        if reach(C_start, C_mid, t/2) AND reach(C_mid, C_end, t/2): True
    return False
```

Hloubka rekurze je $\mathcal{O}(f(n))$ (každé volání halvuje $t \le 2^{O(f(n))}$). Na každé úrovni zásobníku je $\mathcal{O}(f(n))$ prostoru. Celkem: $\mathcal{O}(f(n)) \times \mathcal{O}(f(n)) = \mathcal{O}(f(n)^2)$.

---

## 5. Polynomiální redukce

Obyčejná redukce zanedbává výpočetní náročnost převodu — nestačí pro porovnávání složitosti.

**Definice:** Funkce $f : \Sigma_1^* \to \Sigma_2^*$ je **polynomiální redukcí** $L_1 \le_p L_2$, pokud:
1. $f$ je počítána DTS s polynomiální časovou složitostí,
2. $\forall w : w \in L_1 \iff f(w) \in L_2$.

```
instance L1 --[f, polynomiální čas]--> instance L2
odpověď pro L1                  <==    odpověď pro L2
```

**Klíčová vlastnost:** Pokud $L_2 \in P$ a $L_1 \le_p L_2$, pak $L_1 \in P$.
*(Algoritmus pro $L_1$: spočítej $f(w)$ + spusť algoritmus pro $L_2$; složení polynomů je polynom.)*

**Tranzitivita:** $L_1 \le_p L_2$ a $L_2 \le_p L_3 \Rightarrow L_1 \le_p L_3$.

---

## 6. NP-těžkost a NP-úplnost
 
### Obecná těžkost a úplnost
 
Pojmy těžkosti a úplnosti se vztahují ke **konkrétní třídě $\mathcal{C}$** a jsou definovány přes polynomiální redukci:
 
**$\mathcal{C}$-těžký:** Problém $L$ je $\mathcal{C}$-těžký, pokud $\forall L' \in \mathcal{C} : L' \le_p L$ — každý problém třídy se na něj polynomiálně redukuje. Samotný $L$ nemusí být v $\mathcal{C}$.
 
**$\mathcal{C}$-úplný:** Problém $L$ je $\mathcal{C}$-úplný, pokud je $\mathcal{C}$-těžký a zároveň $L \in \mathcal{C}$.
 
> Příklad: **PSPACE-úplný** problém je v PSPACE a každý PSPACE problém se na něj polynomiálně redukuje. Příkladem je QBF (kvantifikovaná booleovská formule = booleovská formule + $\forall, \exists$).
 
### NP-těžkost a NP-úplnost konkrétně
 
**NP-těžký:** $\forall L' \in NP : L' \le_p L$. Může být i nerozhodnutelný (např. Halting problem).
 
**NP-úplný:** NP-těžký a zároveň $L \in NP$.
 
**Důsledek:** Pokud by jakýkoli NP-úplný problém byl v P, pak $P = NP$.
 
### Jak dokazovat NP-úplnost
 
1. Ukázat $L \in NP$: exhibovat polynomiální verifikátor.
2. Ukázat $L' \le_p L$ pro nějaký **již známý** NP-úplný problém $L'$.

Z tranzitivity: stačí jedna redukce z jednoho NP-úplného problému, nepotřebujeme redukovat ze všech.
 
**Cookův-Levinův teorém:** **SAT** je NP-úplný — historicky první takový výsledek, startovní bod celého řetězu redukcí.

> Pro dokázání NP-těžkosti stačí provést krok 2, tj. ukázat polynomiální redukci nějakého známého NP-úplného problému na náš problém.
### Příklad polynomiální redukce: CLIQUE $\le_p$ VERTEX-COVER
 
**Konstrukce:** Mějme instanci CLIQUE — graf $G = (V, E)$ a číslo $k$ (ptáme se: existuje klika velikosti $k$?). Sestrojíme instanci VERTEX-COVER takto:
 
- Graf zůstává stejný, ale přejdeme k **doplňkovému grafu** $\overline{G}$: $\overline{G} = (V, \overline{E})$, kde $\overline{E} = \{(u,v) \mid u \ne v,\ (u,v) \notin E\}$ (hrana je v $\overline{G}$ právě tehdy, když v $G$ **nebyla**).
- Cílové číslo: $k' = |V| - k$.
Otázka VERTEX-COVER zní: existuje v $\overline{G}$ vrcholové pokrytí velikosti $|V| - k$?
 
**Důkaz korektnosti** ($G$ má kliku velikosti $k$ $\iff$ $\overline{G}$ má vrcholové pokrytí velikosti $|V|-k$):
 
Klíčové pozorování: množina $S \subseteq V$ je klika v $G$ $\iff$ $V \setminus S$ je vrcholové pokrytí v $\overline{G}$.
 
- ($\Rightarrow$) Nechť $S$ je klika v $G$, $|S| = k$. Vezměme libovolnou hranu $(u,v) \in \overline{E}$. Pak $(u,v) \notin E$, takže $u,v$ nemohou být **oba** v $S$ (jinak by $S$ nebyla klika — chyběla by jim hrana). Tedy alespoň jeden z $u, v$ je ve $V \setminus S$ — hrana je pokryta. $V \setminus S$ je vrcholové pokrytí velikosti $|V| - k$.
- ($\Leftarrow$) Nechť $C = V \setminus S$ je vrcholové pokrytí $\overline{G}$, $|C| = |V|-k$ (tedy $|S|=k$). Vezměme libovolné dva vrcholy $u, v \in S$. Kdyby $(u,v) \in \overline{E}$, pak by tato hrana musela mít konec v $C$ — ale $u,v \notin C$, spor. Tedy $(u,v) \notin \overline{E}$, čili $(u,v) \in E$. Platí to pro každou dvojici v $S$, takže $S$ je klika.

**Polynomialita:** Sestrojení $\overline{G}$ vyžaduje projít všechny dvojice vrcholů — $\mathcal{O}(|V|^2)$, polynomiální.
 
**Příklad:** $G$ s vrcholy $\{1,2,3,4\}$ a hranami $\{1\text{-}2, 2\text{-}3, 1\text{-}3\}$ (trojúhelník na $1,2,3$), $k=3$.
 
$\overline{G}$ má hrany: vše, co v $G$ chybělo $\Rightarrow \{1\text{-}4, 2\text{-}4, 3\text{-}4\}$ (hvězda kolem vrcholu 4).
 
Hledáme ve $\overline{G}$ vrcholové pokrytí velikosti $|V|-k = 4-3 = 1$: stačí vrchol $\{4\}$ — pokrývá všechny tři hrany hvězdy ✓.
 
Odpovídající klika v $G$: $V \setminus \{4\} = \{1,2,3\}$ — skutečně trojúhelník, tedy klika velikosti 3 ✓.
 
---
 
## 7. NP-úplné problémy — příklady
 
**3-SAT**
- Vstup: booleovská formule v konjunktivní normální formě, každá klauzule má 3 literály.
- Otázka: existuje ohodnocení proměnných, při němž je formule pravdivá?
- Certifikát: ohodnocení (dosadíme a zkontrolujeme v $\mathcal{O}(n)$).
- Příklad: $(x_1 \vee \neg x_2 \vee x_3) \wedge (\neg x_1 \vee x_2 \vee x_3)$ — splnitelná pro $x_1 = x_2 = x_3 = 1$.

**SUBSET-SUM**
- Vstup: konečná množina $M$ celých čísel, číslo $t$.
- Otázka: existuje $X \subseteq M$ taková, že $\sum_{x \in X} x = t$?
- Certifikát: podmnožina $X$ (sečteme v $\mathcal{O}(|M|)$).

**CLIQUE**
- Vstup: neorientovaný graf $G$, číslo $k$.
- Otázka: existuje $k$ vrcholů, kde každé dva jsou spojeny hranou?
- Certifikát: množina vrcholů (zkontrolujeme všechny hrany v $\mathcal{O}(k^2)$).

**VERTEX-COVER**
- Vstup: neorientovaný graf $G = (V, E)$, číslo $k$.
- Otázka: existuje $k$ vrcholů takových, že každá hrana inciduje s alespoň jedním (= každá hrana je přímo napojena na alespoň jeden z těchto vrcholů)?
- Certifikát: množina vrcholů $C$ (ověříme v $\mathcal{O}(|E|)$, že každá hrana má konec v $C$).
- Příklad: graf s hranami $\{1\text{-}2,\ 2\text{-}3,\ 3\text{-}4\}$, $k=2$. Množina $\{2, 3\}$ pokrývá všechny hrany ✓.

---
 
## Extra
 
### Korektnost algoritmu a invariant cyklu
*(Přesahuje T14, ale může padnout jako follow-up v kontextu algoritmů.)*
 
**Totální korektnost** = **parciální korektnost** (pokud skončí, výsledek je správný) + **konvergence** (vždy skončí).
 
**Invariant cyklu** — tvrzení platící před každou iterací i po ní. Dokazuje se třemi kroky:
1. *Inicializace:* platí před první iterací.
2. *Udržení:* pokud platilo před iterací, platí i po ní.
3. *Ukončení:* po skončení cyklu z invariantu + negace podmínky odvodíme postcondition.

**Příklad — selection sort:** Invariant: po $i$ iteracích je $A[0..i-1]$ seřazeno a obsahuje $i$ nejmenších prvků. Po $n-1$ iteracích → celé pole seřazeno. ✓
 
**Merge sort** se dokazuje indukcí podle délky pole (báze $n \le 1$, krok: obě poloviny seřazeny z IP, `merge` je sloučí).
 
### co-NP
$L \in \text{co-NP}$ právě tehdy, když $\overline{L} \in NP$ — negativní instance mají polynomiálně verifikovatelný certifikát. Příklad: TAUTOLOGIE (certifikát pro „ne": protipříklad). Neví se, zda $NP = \text{co-NP}$.
 
### Savitch — intuice bez detailů
Pokud by se DTS pokoušel simulovat NTS prohledáváním celého stromu větvení naráz, potřeboval by exponenciální prostor. Savitch místo toho prochází strom rekurzivně do hloubky — v paměti drží vždy jen jednu větev, tedy zásobník hloubky $O(f(n))$ s $O(f(n))$ na úrovni.
 
### Proč faktorizace není NP-úplná
Faktorizace je v NP (certifikát: prvočinitelé), ale není o ní dokázáno, že je NP-úplná — ani že je v P. Na tomto „prostoru nevědění" stojí bezpečnost RSA.
 
### Redukce 3-SAT $\le_p$ CLIQUE (princip)
Pro formuli $\varphi = C_1 \wedge \cdots \wedge C_m$ (3 literály na klauzuli) sestrojíme graf: vrchol pro každý literál, hrana mezi vrcholy z *různých* klauzulí, jejichž literály *nejsou navzájem negací*. $\varphi$ je splnitelná $\iff$ graf má kliku velikosti $m$ (vyberme po jednom splněném literálu z každé klauzule — nejsou kontradikce, tedy jsou spojeny). Je to historicky důležitá redukce (ukazuje NP-úplnost CLIQUE), ale konstrukce je složitější než CLIQUE↔VERTEX-COVER v sekci 6.

### Redukce 3-SAT $\le_p$ SUBSET-SUM (princip)
Každé proměnné $x_i$ odpovídají dvě čísla $t_i$ (pro $x_i = \mathit{True}$) a $f_i$ (pro $x_i = \mathit{False}$) — zapsaná tak, že jejich cifry kódují výskyty literálů v klauzulích. Cílová suma $t$ je zvolena tak, aby součet odpovídal splnění každé klauzule. Splnění formule $\iff$ existence podmnožiny se součtem $t$. Detailní konstrukce je složitá, ale převod je polynomiální ($\mathcal{O}(n \cdot m)$ číslic).
