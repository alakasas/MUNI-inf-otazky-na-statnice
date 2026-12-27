# T12 — Bezkontextové jazyky a jejich reprezentace

> **Zadání:** Varianty zásobníkových automatů (metody akceptování, determinismus a nedeterminismus, rozšířené zásobníkové automaty). Nedeterministická syntaktická analýza. Uzávěrové vlastnosti bezkontextových jazyků. *(IB005)*

> **Nutné minimum** *(odhad podle zadání otázky, ne podle celého předmětu)*
> - co je zásobníkový automat, sestrojit ho pro $\{a^nb^n\}$ a předvést výpočet
> - dva **způsoby akceptování** a proč jsou ekvivalentní
> - deterministický PDA je **slabší**, příklad jazyka
> - **rozšířený** PDA: čím se liší a že má stejnou sílu
> - syntaktická analýza **shora dolů a zdola nahoru** na malé gramatice
> - **uzávěrové vlastnosti** s protipříkladem pro průnik
>
> Důkazy vět ze skript, převody do normálních forem a lemma o vkládání v zadání nejsou; stručně jsou v Extra.

---

## 1. Bezkontextové gramatiky

**Bezkontextová gramatika (CFG)** je gramatika $G = (N,\Sigma,P,S)$, kde každé pravidlo má tvar
$$A\to\alpha,\qquad A\in N,\ \alpha\in(N\cup\Sigma)^*$$

Na levé straně je vždy **jediný neterminál** — přepisuje se bez ohledu na okolí, odtud „bezkontextová". Jazyk je **bezkontextový (CFL)**, pokud ho generuje nějaká CFG.

> Chomského hierarchie povoluje $\varepsilon$ jen v pravidle $S\to\varepsilon$. U CFG se běžně připouštějí $\varepsilon$-pravidla všude, protože je lze odstranit bez změny jazyka (až na slovo $\varepsilon$).

**Dvě ekvivalentní reprezentace CFL:** bezkontextové gramatiky a **nedeterministické zásobníkové automaty**.

**Typické jazyky:** $\{a^nb^n\}$, palindromy $\{ww^R\}$, správně uzávorkované výrazy, syntaxe programovacích jazyků.
**Nejsou CFL:** $\{a^nb^nc^n\}$, $\{ww\}$.

### Derivace a derivační strom

- **Levá derivace** — v každém kroku přepíšeme nejlevější neterminál. **Pravá derivace** — nejpravější.
- **Derivační strom** — kořen $S$, vnitřní uzly neterminály, listy čtené zleva dávají slovo. Zachycuje strukturu bez ohledu na pořadí přepisů. Každému stromu odpovídá právě jedna levá a jedna pravá derivace.

**Příklad:** $S\to aSb\mid ab$, slovo $aabb$: $S\Rightarrow aSb\Rightarrow aabb$

```
      S
    / | \
   a  S  b
     / \
    a   b
```

### Víceznačnost

Gramatika je **víceznačná**, pokud některé slovo má **dva různé derivační stromy** (≡ dvě levé derivace).

**Příklad:** $E\to E+E\mid E*E\mid i$. Slovo $i+i*i$ má dva stromy — jako $(i+i)*i$ a $i+(i*i)$.
**Oprava:** zavést priority do gramatiky: $E\to E+T\mid T$, $T\to T*F\mid F$, $F\to(E)\mid i$.

Jazyk, jehož každá gramatika je víceznačná, je **vnitřně (inherentně) víceznačný**, např. $\{a^ib^jc^k\mid i=j\ \lor\ j=k\}$. Problém, zda je CFG víceznačná, je **nerozhodnutelný**.

---

## 2. Zásobníkový automat (PDA)

**Intuice:** konečný automat + **zásobník** neomezené velikosti. Konečný automat neumí počítat bez omezení; zásobník si zapamatuje libovolně mnoho symbolů, ale vidí jen na vrchol (LIFO).

```
 vstup:  a a b b            ┌───┐
         ↑ (čte zleva)      │ A │ ← vrchol (jediné, co vidí)
   ┌───────────┐            │ A │
   │  řídicí   │ ─────────► │ Z │ ← dno
   │  jednotka │            └───┘
   └───────────┘
```

**Definice:** $\mathcal{M} = (Q,\Sigma,\Gamma,\delta,q_0,Z_0,F)$

| Symbol | Význam |
|---|---|
| $Q$ | konečná množina stavů |
| $\Sigma$ | vstupní abeceda |
| $\Gamma$ | zásobníková abeceda |
| $\delta: Q\times(\Sigma\cup\{\varepsilon\})\times\Gamma\to\mathcal{P}_{fin}(Q\times\Gamma^*)$ | přechodová funkce |
| $q_0\in Q$ | počáteční stav |
| $Z_0\in\Gamma$ | počáteční zásobníkový symbol |
| $F\subseteq Q$ | koncové stavy |

**Čtení přechodu** $(p,\gamma)\in\delta(q,a,Z)$: ve stavu $q$, se symbolem $a$ na vstupu a $Z$ na vrcholu zásobníku → přejdi do $p$, přečti $a$ a **nahraď $Z$ řetězcem $\gamma$** (vrchol píšeme vlevo).

- $\gamma=\varepsilon$ → **pop**
- $\gamma=XZ$ → **push** $X$
- $a=\varepsilon$ → **$\varepsilon$-krok**, nečte vstup

**Konfigurace:** $(q,w,\alpha)$ = (stav, nepřečtený vstup, obsah zásobníku). **Krok výpočtu:** $(q,aw,Z\beta)\vdash(p,w,\gamma\beta)$.

> ⚠️ Základní PDA musí v každém kroku přečíst symbol ze zásobníku. **S prázdným zásobníkem nelze pokračovat.**

---

## 3. Metody akceptování

| Způsob | Podmínka | Jazyk |
|---|---|---|
| **Koncovým stavem** | vstup přečten, automat je v $q\in F$, zásobník libovolný | $L(\mathcal{M}) = \{w\mid(q_0,w,Z_0)\vdash^*(q,\varepsilon,\alpha),\ q\in F\}$ |
| **Prázdným zásobníkem** | vstup přečten, zásobník prázdný, stav libovolný | $L_e(\mathcal{M}) = \{w\mid(q_0,w,Z_0)\vdash^*(q,\varepsilon,\varepsilon)\}$ |

**Věta:** pro **nedeterministické** PDA jsou oba způsoby **ekvivalentní**.

**Převod koncový stav → prázdný zásobník:**
1. Pod $Z_0$ vlož nové dno $\bot$ (nový počáteční stav), aby se zásobník nevyprázdnil omylem.
2. Z každého koncového stavu přidej $\varepsilon$-krok do stavu $q_e$, který vyprázdní celý zásobník.

**Převod prázdný zásobník → koncový stav:**
1. Pod $Z_0$ vlož nové dno $\bot$.
2. Kdykoli je na vrcholu $\bot$ (původní automat zásobník vyprázdnil), přejdi $\varepsilon$-krokem do nového koncového stavu.

### Příklad — PDA pro $\{a^nb^n\mid n\geq1\}$ (prázdným zásobníkem)

**Myšlenka:** za každé $a$ přidej $A$, za každé $b$ jedno $A$ odeber.

$$\begin{aligned}\delta(q_0,a,Z)&=\{(q_0,A)\} &\delta(q_0,a,A)&=\{(q_0,AA)\}\\ \delta(q_0,b,A)&=\{(q_1,\varepsilon)\} &\delta(q_1,b,A)&=\{(q_1,\varepsilon)\}\end{aligned}$$

**Výpočet na $aabb$:**
$$(q_0,aabb,Z)\vdash(q_0,abb,A)\vdash(q_0,bb,AA)\vdash(q_1,b,A)\vdash(q_1,\varepsilon,\varepsilon)\ ✓$$

Stav $q_1$ hlídá, že po prvním $b$ už nepřijde $a$.

---

## 4. Determinismus a nedeterminismus

**Deterministický PDA (DPDA)** má v každé konfiguraci **nejvýše jeden** možný krok:
1. $|\delta(q,a,Z)|\leq1$ pro všechna $q\in Q$, $a\in\Sigma\cup\{\varepsilon\}$, $Z\in\Gamma$.
2. Je-li $\delta(q,\varepsilon,Z)\neq\emptyset$, pak $\delta(q,a,Z)=\emptyset$ pro všechna $a\in\Sigma$ (nesmí vzniknout volba mezi čtením a $\varepsilon$-krokem).

Jazyky akceptované DPDA **koncovým stavem** = **deterministické bezkontextové jazyky (DCFL)**.

> ⚠️ **Klíčový rozdíl oproti konečným automatům:** DFA = NFA, ale **DPDA ⊊ PDA**. Determinizace neexistuje: podmnožinová konstrukce by si musela pamatovat více různých zásobníků současně.

$$\text{regulární}\subsetneq\text{DCFL}\subsetneq\text{CFL}$$

| Jazyk | DPDA? | Proč |
|---|---|---|
| $\{a^nb^n\}$ | ✅ | první $b$ prozradí, kdy začít odebírat |
| $\{wcw^R\mid w\in\{a,b\}^*\}$ | ✅ | $c$ označuje střed |
| $\{ww^R\mid w\in\{a,b\}^*\}$ | ❌ | střed je nutné **uhodnout** |
| $\{a^nb^n\}\cup\{a^nb^{2n}\}$ | ❌ | předem nevíme, zda odebírat po každém $b$, nebo po každém druhém |

**Prázdný zásobník u DPDA je slabší.** DPDA po vyprázdnění nemůže pokračovat, takže akceptuje jen jazyky s **prefixovou vlastností** (žádné slovo jazyka není vlastním prefixem jiného; skripta říkají *bezprefixový* jazyk). Neumí tak ani konečný jazyk $\{a,aa\}$. Řešení: přidat za vstup koncovou značku.

**Význam v praxi:** DCFL lze analyzovat v **lineárním čase** a mají jednoznačnou gramatiku → proto jsou syntaxe programovacích jazyků navrhovány jako (téměř) deterministické.

---

## 5. Rozšířený zásobníkový automat

**Rozšířený PDA** může v jednom kroku přečíst z vrcholu zásobníku **celý řetězec** (i prázdný), nejen jeden symbol:
$$\delta: Q\times(\Sigma\cup\{\varepsilon\})\times\Gamma^*\to\mathcal{P}_{fin}(Q\times\Gamma^*)$$
kde $\delta$ je definována neprázdně jen pro konečně mnoho trojic.

**Rozdíly:** může číst více symbolů naráz a díky čtení $\varepsilon$ **může pokračovat i s prázdným zásobníkem**.

**Věta:** rozšířené PDA mají **stejnou vyjadřovací sílu** jako obyčejné PDA.

**Myšlenka převodu na obyčejný PDA:** nechť $m$ je délka nejdelšího čteného řetězce. Nový automat si v **řídicím stavu** drží horních $m$ symbolů zásobníku (konečně mnoho možností) a zbytek na skutečném zásobníku. Krok rozšířeného automatu provede nad touto vyrovnávací pamětí, kterou pak $\varepsilon$-kroky doplní. Na dno přidá pomocné symboly, aby měl vždy co číst.

**K čemu se hodí:** přirozeně zapisuje **redukci** při analýze zdola nahoru (kapitola 6).

---

## 6. Nedeterministická syntaktická analýza

**Syntaktická analýza** = pro gramatiku $G$ a slovo $w$ rozhodnout, zda $w\in L(G)$, a najít jeho derivaci (strom).

**Věta:** ke každé CFG $G$ lze sestrojit PDA $\mathcal{M}$ s $L_e(\mathcal{M}) = L(G)$, a naopak. Důkaz směru CFG → PDA dává přímo dva analyzátory.

### Analýza shora dolů

Automat **simuluje levou derivaci** na zásobníku. Stačí jeden stav, akceptuje prázdným zásobníkem, $Z_0=S$:

1. **Expanze:** pro každé pravidlo $A\to\alpha$ přidej $(q,\alpha)\in\delta(q,\varepsilon,A)$ — neterminál na vrcholu přepiš pravou stranou.
2. **Srovnání (match):** pro každé $a\in\Sigma$ je $\delta(q,a,a) = \{(q,\varepsilon)\}$ — terminál na vrcholu porovnej se vstupem.

**Příklad:** $G$: $S\to aSb\mid ab$, vstup $aabb$ (vrchol zásobníku vlevo):

| Zbývá na vstupu | Zásobník | Akce |
|---|---|---|
| $aabb$ | $S$ | expanze $S\to aSb$ |
| $aabb$ | $aSb$ | srovnání $a$ |
| $abb$ | $Sb$ | expanze $S\to ab$ |
| $abb$ | $abb$ | srovnání $a$ |
| $bb$ | $bb$ | srovnání $b$ |
| $b$ | $b$ | srovnání $b$ |
| $\varepsilon$ | $\varepsilon$ | akceptuj ✓ |

Strom se staví od kořene k listům. Nedeterminismus je ve **volbě pravidla** při expanzi.

### Analýza zdola nahoru

Automat **simuluje pravou derivaci pozpátku**: načítá vstup na zásobník a pravé strany pravidel nahrazuje levými. Je to **rozšířený PDA** (zásobník se zde píše s vrcholem **vpravo**, aby byla vidět souvislost s větnou formou):

1. **Přesun (čtení, shift):** přečti $a$ ze vstupu a vlož na zásobník: $\delta(q,a,\varepsilon)=\{(q,a)\}$.
2. **Redukce (reduce):** je-li na vrcholu pravá strana $\alpha$ pravidla $A\to\alpha$, nahraď ji $A$: $(q,A)\in\delta(q,\varepsilon,\alpha)$.
3. **Akceptuj** přechodem do koncového stavu $r$, je-li na zásobníku jen kořen: $\delta(q,\varepsilon,\bot S)=\{(r,\varepsilon)\}$.

Právě krok 2 vyžaduje rozšířený PDA — čte ze zásobníku celý řetězec $\alpha$ najednou.

| Zásobník (vrchol vpravo) | Zbývá na vstupu | Akce |
|---|---|---|
| $\bot$ | $aabb$ | přesun |
| $\bot a$ | $abb$ | přesun |
| $\bot aa$ | $bb$ | přesun |
| $\bot aab$ | $b$ | redukce $S\to ab$ |
| $\bot aS$ | $b$ | přesun |
| $\bot aSb$ | $\varepsilon$ | redukce $S\to aSb$ |
| $\bot S$ | $\varepsilon$ | akceptuj ✓ |

Nedeterminismus: kdy **přesunout** a kdy **redukovat**, případně podle kterého pravidla.

### Srovnání

| | Shora dolů | Zdola nahoru |
|---|---|---|
| Simuluje | levou derivaci | pravou derivaci pozpátku |
| Strom staví | od kořene k listům | od listů ke kořeni |
| Operace | expanze, srovnání | přesun, redukce |
| Automat | obyčejný PDA, jeden stav | rozšířený PDA |
| Problém | **levá rekurze** ($A\to A\alpha$) může expandovat donekonečna | konflikty přesun/redukce a redukce/redukce |
| Deterministická verze | LL($k$), rekurzivní sestup | LR($k$), generátory yacc a bison |

**Jak nedeterminismus realizovat na počítači:**
- **Backtracking** — zkoušíme větve postupně; v nejhorším případě exponenciální.
- **CYK** — dynamické programování nad gramatikou v CNF, $O(n^3)$ pro **libovolnou** CFG.
- **Deterministická analýza** — omezíme třídu gramatik (LL, LR), $O(n)$; volbu určí výhled na vstup.

---

## 7. Uzávěrové vlastnosti

| Operace | CFL | DCFL | Zdůvodnění pro CFL |
|---|:---:|:---:|---|
| Sjednocení | ✅ | ❌ | nové $S\to S_1\mid S_2$ |
| Zřetězení | ✅ | ❌ | $S\to S_1S_2$ |
| Iterace $L^*$ | ✅ | ❌ | $S\to S_1S\mid\varepsilon$ |
| Zrcadlový obraz $L^R$ | ✅ | ❌ | obrátit pravé strany pravidel |
| Substituce, homomorfismus | ✅ | ❌ | terminály nahradit počátečními neterminály |
| **Průnik** | ❌ | ❌ | protipříklad níže |
| **Průnik s regulárním jazykem** | ✅ | ✅ | produkt PDA × DFA |
| **Doplněk** | ❌ | ✅ | plyne z De Morganova pravidla |
| Rozdíl | ❌ | ❌ | $\overline{L}=\Sigma^*\setminus L$ |

(Neterminály obou gramatik musí být disjunktní, jinak je přejmenujeme.)

**Proč ne průnik** — oba jazyky jsou CFL:
$$L_1=\{a^nb^nc^m\},\quad L_2=\{a^mb^nc^n\},\qquad L_1\cap L_2=\{a^nb^nc^n\}\notin\text{CFL}$$
Intuice: průnik by vyžadoval sledovat **dva zásobníky** současně (a automat se dvěma zásobníky už má sílu Turingova stroje).

**Proč ne doplněk** — sporem: CFL jsou uzavřené na sjednocení. Kdyby byly uzavřené i na doplněk, pak by díky $L_1\cap L_2=\overline{\overline{L_1}\cup\overline{L_2}}$ byly uzavřené na průnik, což nejsou.

**Proč průnik s regulárním ano:** konečný automat nepotřebuje zásobník → produktový automat má stavy $Q_1\times Q_2$ a jediný zásobník PDA.

**Využití v důkazech:** $L=\{w\in\{a,b,c\}^*\mid\#_a(w)=\#_b(w)=\#_c(w)\}$ není CFL, protože $L\cap a^*b^*c^*=\{a^nb^nc^n\}$ (až na $\varepsilon$ pro $n=0$) není CFL.

### Srovnání s regulárními jazyky

| | Regulární | Bezkontextové |
|---|---|---|
| Automat | DFA = NFA | PDA (DPDA slabší) |
| Uzavřené na průnik a doplněk | ✅ | ❌ |
| Příslušnost slova | $O(n)$ | $O(n^3)$ (CYK) |
| Prázdnost | rozhodnutelná | rozhodnutelná |
| Ekvivalence dvou reprezentací | rozhodnutelná | **nerozhodnutelná** |

---

## Extra

### Lemma o vkládání (pumping lemma) pro bezkontextové jazyky

Nástroj pro důkaz, že jazyk **není** bezkontextový.

> Je-li $L$ CFL, pak existuje $n\geq1$ takové, že každé $z\in L$ s $|z|\geq n$ lze zapsat jako $z=uvwxy$, kde:
> 1. $vx\neq\varepsilon$
> 2. $|vwx|\leq n$
> 3. $\forall i\geq0:\ uv^iwx^iy\in L$

**Intuice:** dost dlouhé slovo má vysoký derivační strom, takže se na některé cestě **zopakuje neterminál** $A$. Část stromu mezi oběma výskyty lze vynechat nebo opakovat, pumpují se proto **dvě** místa najednou ($v$ a $x$).

**Příklad:** $L=\{a^nb^nc^n\mid n\geq1\}$ není CFL.
Pro dané $n$ zvolme $z=a^nb^nc^n$. Protože $|vwx|\leq n$, zasahuje $vwx$ nejvýše do dvou druhů písmen (nemůže obsahovat $a$ i $c$). Pro $i=2$ přibude aspoň jeden, ale nejvýše dva druhy písmen → počty se rozejdou → $uv^2wx^2y\notin L$. Spor. $\square$

> ⚠️ Stejně jako u regulárních jazyků jde jen o **nutnou** podmínku. Lemma neslouží k důkazu, že jazyk je bezkontextový.

*(Skripta IB005 mají ve znění dvě konstanty $p,q$: slova s $|z|>p$ a $|vwx|\leq q$. Stačí vzít $n$ větší než obě.)*

### PDA → CFG (myšlenka)

Neterminály jsou trojice $\langle q,Z,p\rangle$ generující právě ta slova, při jejichž čtení automat přejde ze stavu $q$ do $p$ a přitom ze zásobníku celkově odebere symbol $Z$.

### Chomského normální forma (CNF)

Pravidla jen tvaru $A\to BC$ nebo $A\to a$ (a případně $S\to\varepsilon$, není-li $S$ na pravé straně). Každou CFG lze převést:
1. odstranit nepoužitelné symboly, 2. odstranit $\varepsilon$-pravidla, 3. odstranit jednoduchá pravidla $A\to B$, 4. terminály v delších pravidlech nahradit pomocnými neterminály, 5. dlouhé pravé strany rozdělit na dvojice.

Derivace slova délky $n\geq1$ má v CNF přesně $2n-1$ kroků.

### Greibachové normální forma (GNF)

Pravidla tvaru $A\to a\alpha$, $\alpha\in N^*$. Každý krok vygeneruje jeden terminál → gramatika nemá levou rekurzi, analyzátor shora dolů vždy skončí.

### Algoritmus CYK

Pro gramatiku v CNF a slovo $w=w_1\cdots w_n$ počítá množiny $T_{i,j}$ = neterminály generující podslovo délky $j$ od pozice $i$. Začne délkou 1 ($A\to w_i$), delší podslova skládá ze dvou kratších podle $A\to BC$. Slovo patří do jazyka $\iff S\in T_{1,n}$. Čas $O(n^3)$, prostor $O(n^2)$.

### Rozhodnutelné a nerozhodnutelné problémy pro CFG

- **Rozhodnutelné:** příslušnost slova, prázdnost ($L=\emptyset$), konečnost.
- **Nerozhodnutelné:** ekvivalence, univerzalita ($L=\Sigma^*$), prázdnost průniku, víceznačnost, zda je jazyk regulární.

### Záludnosti u zkoušky

- Doplněk CFL *může* být CFL (např. doplněk každého DCFL), jen to není zaručeno.
- Každý regulární jazyk je CFL — stačí PDA, který zásobník nepoužívá.
- Doplněk $\{a^nb^nc^n\}$ i doplněk $\{ww\}$ **jsou** bezkontextové, samotné jazyky ne.
- Slovo je akceptováno jen po přečtení **celého** vstupu.
