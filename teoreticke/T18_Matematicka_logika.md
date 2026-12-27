# T18 — Matematická logika

> **Zadání:** Výroková logika, predikátová logika. Splnitelnost, pravdivost, dokazatelnost. Důkazové metody, rezoluční metoda. Reprezentace a vyvozování znalostí. *(IB000, PB016)*

> **Nutné minimum** *(odhad podle zadání otázky, ne podle celého předmětu)*
> - syntax a sémantika **výrokové** logiky, pravdivostní tabulka, převod do CNF
> - splnitelná formule, tautologie, kontradikce, **vyplývání**
> - **predikátová** logika: kvantifikátory a jejich negace, formalizace věty z češtiny, interpretace
> - dokazatelnost proti pravdivosti: **korektnost a úplnost**
> - druhy důkazů s krátkým příkladem (přímý, obměnou, sporem, indukcí)
> - **rezoluce** na malém příkladu
> - báze znalostí, Hornovy klauzule, dopředné a zpětné řetězení, sémantické sítě a rámce
>
> Axiomy Hilbertova systému a modální či temporální logiky z PB016 stačí jen znát jménem.

---

## 1. Co logika řeší

**Logika** formalizuje správné usuzování. Každý logický systém má dvě stránky:

| | Syntax | Sémantika |
|---|---|---|
| Otázka | Jak se formule **zapisují** a **odvozují**? | Co formule **znamenají**, kdy jsou pravdivé? |
| Klíčový pojem | **dokazatelnost** $T\vdash\varphi$ | **vyplývání** $T\models\varphi$ |
| Nástroj | axiomy, odvozovací pravidla | valuace, interpretace |

Obě stránky spojuje **korektnost** a **úplnost** (kapitola 5).

---

## 2. Výroková logika

**Výrok** — tvrzení, o němž má smysl říct, že je pravdivé, nebo nepravdivé („Brno je město" ✅, „Kolik je hodin?" ❌).

### Syntax

Formule jsou definovány induktivně:
1. Každá výroková proměnná ($A,B,C,\ldots$) je formule.
2. Jsou-li $\varphi,\psi$ formule, pak i $\neg\varphi$, $(\varphi\land\psi)$, $(\varphi\lor\psi)$, $(\varphi\Rightarrow\psi)$, $(\varphi\Leftrightarrow\psi)$ jsou formule.
3. Nic jiného formule není.

### Sémantika

**Valuace (ohodnocení)** přiřadí každé proměnné 0 nebo 1. Na formule se rozšíří podle tabulky:

| $A$ | $B$ | $\neg A$ | $A\land B$ | $A\lor B$ | $A\Rightarrow B$ | $A\Leftrightarrow B$ |
|---|---|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 0 | **1** | 1 |
| 0 | 1 | 1 | 0 | 1 | **1** | 0 |
| 1 | 0 | 0 | 0 | 1 | **0** | 0 |
| 1 | 1 | 0 | 1 | 1 | **1** | 1 |

> ⚠️ **Implikace je nepravdivá jen v případě $1\Rightarrow0$.** Z nepravdivého předpokladu plyne cokoli. „Když bude pršet, vezmu si deštník" neporuším, pokud neprší.

### Důležité ekvivalence

| Zákon | Ekvivalence |
|---|---|
| Implikace | $A\Rightarrow B\equiv\neg A\lor B$ |
| Negace implikace | $\neg(A\Rightarrow B)\equiv A\land\neg B$ |
| **Obměna** (kontrapozice) | $A\Rightarrow B\equiv\neg B\Rightarrow\neg A$ |
| De Morgan | $\neg(A\land B)\equiv\neg A\lor\neg B$, $\neg(A\lor B)\equiv\neg A\land\neg B$ |
| Distributivita | $A\lor(B\land C)\equiv(A\lor B)\land(A\lor C)$ |
| Dvojitá negace | $\neg\neg A\equiv A$ |

> ⚠️ **Obměna ≠ obrácení.** $A\Rightarrow B$ není ekvivalentní s $B\Rightarrow A$.

**Úplný systém spojek** stačí k vyjádření všech booleovských funkcí: $\{\neg,\land\}$, $\{\neg,\lor\}$, $\{\neg,\Rightarrow\}$, samotný NAND nebo NOR.

### Normální formy

- **Literál** — proměnná nebo její negace. **Klauzule** — disjunkce literálů.
- **CNF (KNF)** — konjunkce klauzulí: $(A\lor\neg B)\land(B\lor C)$
- **DNF** — disjunkce konjunkcí literálů: $(A\land\neg B)\lor(B\land C)$

Každou formuli lze převést do obou tvarů. **Převod do CNF:** (1) odstranit $\Leftrightarrow$ a $\Rightarrow$, (2) negace k proměnným (De Morgan), (3) roznásobit distributivitou.

**Příklad:** $\neg(A\Rightarrow B)\lor C\equiv(A\land\neg B)\lor C\equiv(A\lor C)\land(\neg B\lor C)$

---

## 3. Splnitelnost, pravdivost, vyplývání

| Pojem | Definice | Příklad |
|---|---|---|
| **Splnitelná** | pravdivá při **aspoň jedné** valuaci | $A\land B$ |
| **Tautologie** (platná, logicky pravdivá) $\models\varphi$ | pravdivá při **všech** valuacích | $A\lor\neg A$ |
| **Kontradikce** (nesplnitelná) | nepravdivá při všech valuacích | $A\land\neg A$ |

**Model** množiny formulí $T$ = valuace, při níž jsou pravdivé všechny formule z $T$.

**Logické vyplývání (důsledek)** $T\models\varphi$: $\varphi$ je pravdivá v **každém** modelu $T$, tedy $M(T)\subseteq M(\varphi)$, kde $M$ značí množinu modelů.

**Klíčové vztahy:**
- $\varphi$ je tautologie $\iff\neg\varphi$ je nesplnitelná
- $\psi\models\varphi\iff\psi\Rightarrow\varphi$ je tautologie
- $T\models\varphi\iff T\cup\{\neg\varphi\}$ je **nesplnitelná** ← princip **důkazu sporem i rezoluce**

> ⚠️ Z nesplnitelné množiny vyplývá **každá** formule (nemá model, který by ji vyvrátil).

**Rozhodnutelnost:** splnitelnost výrokové formule je rozhodnutelná pravdivostní tabulkou ($2^n$ řádků). SAT je **NP-úplný** (viz T14), problém tautologie co-NP-úplný.

---

## 4. Predikátová logika 1. řádu

**Proč nestačí výroková:** z „Každý člověk je smrtelný" a „Sókratés je člověk" nelze ve výrokové logice odvodit „Sókratés je smrtelný" — vidí jen tři nesouvisející výroky. Predikátová logika popisuje **objekty, jejich vlastnosti a vztahy**.

### Syntax

| Prvek | Příklad |
|---|---|
| Proměnné | $x,y,z$ |
| Konstanty | $\mathit{sokrates}$, $0$ |
| **Funkční symboly** (s aritou) — vrací **objekt** | $\mathit{otec}(x)$, $x+y$ |
| **Predikátové symboly** (s aritou) — vrací **pravdivostní hodnotu** | $\mathit{Clovek}(x)$, $x<y$ |
| Kvantifikátory | $\forall$, $\exists$ |

- **Term** — označuje objekt: proměnná, konstanta, nebo $f(t_1,\ldots,t_n)$.
- **Atomická formule** — $P(t_1,\ldots,t_n)$.
- **Formule** — z atomických pomocí spojek a kvantifikátorů $\forall x\,\varphi$, $\exists x\,\varphi$.

**Vázaný výskyt** proměnné je v dosahu kvantifikátoru, jinak je **volný**. **Uzavřená formule (sentence)** nemá volné proměnné. V $\forall x\,P(x,y)$ je $x$ vázané, $y$ volné.

### Sémantika

**Interpretace (struktura)** $\mathcal{I}$ určuje:
1. neprázdnou množinu objektů — **univerzum (doménu)**,
2. pro každou konstantu prvek, pro každý funkční symbol funkci a pro každý predikátový symbol relaci na univerzu.

Pravdivost závisí na interpretaci: $\forall x\exists y\,(y<x)$ je pravdivá v $\mathbb{Z}$, ale nepravdivá v $\mathbb{N}$.

- **Splnitelná** — pravdivá v **některé** interpretaci (která je jejím **modelem**)
- **Logicky pravdivá (platná)** — pravdivá ve **všech** interpretacích, např. $\forall x\,P(x)\Rightarrow\exists x\,P(x)$

### Práce s kvantifikátory

| Pravidlo | |
|---|---|
| Negace | $\neg\forall x\,\varphi\equiv\exists x\,\neg\varphi$, $\neg\exists x\,\varphi\equiv\forall x\,\neg\varphi$ |
| Stejné kvantifikátory lze prohodit | $\forall x\forall y\,\varphi\equiv\forall y\forall x\,\varphi$ |
| **Různé ne** | $\exists y\forall x\,\varphi\Rightarrow\forall x\exists y\,\varphi$, opačně obecně neplatí |

**Příklad:** $\forall x\exists y\,\mathit{Miluje}(x,y)$ = každý někoho miluje. $\exists y\forall x\,\mathit{Miluje}(x,y)$ = existuje někdo, koho milují všichni.

> ⚠️ **Typická chyba při formalizaci:** „Každý student je chytrý" je $\forall x\,(S(x)\Rightarrow C(x))$, **ne** $\forall x\,(S(x)\land C(x))$ (to by znamenalo, že všichni jsou studenti). Naopak „Některý student je chytrý" je $\exists x\,(S(x)\land C(x))$.

### Porovnání

| | Výroková | Predikátová 1. řádu |
|---|---|---|
| Popisuje | celá tvrzení | objekty, vlastnosti, vztahy |
| Ohodnocení | valuace proměnných | interpretace nad univerzem |
| Logická pravdivost | **rozhodnutelná** | **nerozhodnutelná**, jen částečně rozhodnutelná |

---

## 5. Dokazatelnost

**Formální (odvozovací) systém** = axiomy + odvozovací pravidla. Pracuje **čistě se symboly**, bez ohledu na význam.

**Důkaz** formule $\varphi$ z předpokladů $T$ je konečná posloupnost formulí končící $\varphi$, kde každá je axiom, prvek $T$, nebo plyne z předchozích odvozovacím pravidlem. Píšeme $T\vdash\varphi$.

Nejznámější odvozovací pravidlo je **modus ponens**: z $\varphi$ a $\varphi\Rightarrow\psi$ odvoď $\psi$.

**Věta o dedukci:** $T\cup\{\varphi\}\vdash\psi\iff T\vdash\varphi\Rightarrow\psi$ (pro predikátovou logiku s $\varphi$ uzavřenou).

### Korektnost a úplnost

| Vlastnost | Zápis | Význam |
|---|---|---|
| **Korektnost** (v PB016 *bezespornost* inference) | $T\vdash\varphi\Rightarrow T\models\varphi$ | co dokážu, to platí |
| **Úplnost** | $T\models\varphi\Rightarrow T\vdash\varphi$ | co platí, to lze dokázat |

**Gödelova věta o úplnosti (1930):** predikátová logika 1. řádu má korektní a úplný odvozovací systém, tedy $T\models\varphi\iff T\vdash\varphi$.

> ⚠️ **Neplést s Gödelovou větou o neúplnosti (1931):** v každé bezesporné, algoritmicky zadané teorii obsahující dostatečnou aritmetiku existují tvrzení, která v ní nelze **dokázat ani vyvrátit**. Netýká se samotné logiky, ale konkrétních teorií.

**Důsledek úplnosti:** logicky pravdivé formule lze systematicky vyjmenovat generováním důkazů → problém je částečně rozhodnutelný. Rozhodnutelný ale není (Church, Turing 1936).

---

## 6. Důkazové metody v matematice

| Metoda | Postup pro $A\Rightarrow B$ | Příklad |
|---|---|---|
| **Přímý důkaz** | předpokládej $A$, odvoď $B$ | $n$ sudé ⟹ $n^2$ sudé: $n=2k$, $n^2=2(2k^2)$ |
| **Nepřímý (obměnou)** | dokaž $\neg B\Rightarrow\neg A$ | $n^2$ sudé ⟹ $n$ sudé: pro liché $n=2k+1$ je $n^2=4k^2+4k+1$ liché |
| **Sporem** | předpokládej $A\land\neg B$, odvoď spor | $\sqrt2$ je iracionální |
| **Indukcí** | báze + indukční krok | $\sum_{i=1}^ni=\frac{n(n+1)}2$ |
| **Rozborem případů** | pokryj všechny možnosti | $n^2+n$ je sudé: zvlášť $n$ sudé a liché |
| **Konstrukcí** | pro $\exists x$ najdi konkrétní $x$ | — |
| **Protipříkladem** | vyvrácení $\forall x$ | „všechna prvočísla jsou lichá": 2 |

Důkaz **ekvivalence** $A\Leftrightarrow B$ = dva důkazy implikací.

**Příklad sporem — $\sqrt2$ je iracionální:** nechť $\sqrt2=\frac pq$ je zlomek v základním tvaru. Pak $p^2=2q^2$ → $p$ je sudé, $p=2r$ → $4r^2=2q^2$ → $q^2=2r^2$ → $q$ je sudé. Zlomek tedy nebyl v základním tvaru — spor. $\square$

**Příklad indukcí — $\sum_{i=1}^ni=\frac{n(n+1)}2$:**
- *Báze* $n=1$: $1=\frac{1\cdot2}2$ ✓
- *Krok:* platí-li pro $n$, pak $\sum_{i=1}^{n+1}i=\frac{n(n+1)}2+(n+1)=\frac{(n+1)(n+2)}2$ ✓

**Silná indukce** předpokládá tvrzení pro všechna menší čísla, ne jen pro předchozí. Souvislost s rekurzí viz T9.

---

## 7. Rezoluční metoda

Strojově vhodný důkaz **sporem**: chceme-li $T\models\varphi$, ukážeme, že $T\cup\{\neg\varphi\}$ je nesplnitelná.

### Rezoluce ve výrokové logice

**Rezoluční pravidlo** — dvě klauzule s opačným literálem:
$$\frac{A\lor p\qquad B\lor\neg p}{A\lor B}$$

Výsledek (**rezolventa**) z obou klauzulí vyplývá. Prázdná klauzule $\square$ = **spor**.

**Postup:**
1. Převeď $T\cup\{\neg\varphi\}$ do CNF, klauzule zapiš jako množiny literálů.
2. Opakovaně aplikuj rezoluci.
3. Odvodíš-li $\square$ → nesplnitelná → $T\models\varphi$ ✓. Nelze-li vytvořit novou klauzuli → $T\not\models\varphi$.

**Příklad:** Z „Prší ⟹ mokro" a „mokro ⟹ kluzko" a „prší" dokaž „kluzko".

```
Klauzule:   1. {¬P, M}     2. {¬M, K}     3. {P}     4. {¬K}  ← negace závěru
Rezoluce:   5. {M}   z 1, 3
            6. {K}   z 2, 5
            7. □     z 4, 6    → spor, závěr platí ✓
```

> ⚠️ Rezoluje se vždy přes **jediný** literál. Z $\{p,q\}$ a $\{\neg p,\neg q\}$ **nelze** odvodit $\square$, jen tautologii $\{q,\neg q\}$.

**Vlastnosti:** korektní a **úplná pro vyvrácení** (*refutation complete*): z každé nesplnitelné množiny klauzulí lze odvodit $\square$. Výroková verze vždy skončí (klauzulí nad danými proměnnými je konečně mnoho).

### Rezoluce v predikátové logice

**Převod do klauzulárního tvaru:**

1. Odstraň $\Leftrightarrow$, $\Rightarrow$.
2. Přesuň negace k atomům.
3. Přejmenuj proměnné, aby každý kvantifikátor vázal jinou.
4. **Skolemizace** — odstraň $\exists$: proměnnou nahraď novou **funkcí** proměnných, které jsou před ní kvantifikovány $\forall$ (není-li žádná, **konstantou**).
5. Vynech $\forall$ (všechny proměnné chápeme jako univerzálně kvantifikované).
6. Převeď do CNF, zapiš klauzule a v každé použij jiné proměnné.

**Skolemizace:** $\exists y\,P(y)\to P(c)$; $\forall x\exists y\,R(x,y)\to R(x,f(x))$.

> Skolemizace **nezachovává ekvivalenci**, jen **splnitelnost** — a to pro důkaz sporem stačí.

**Unifikace** — najít substituci, po níž jsou dva výrazy shodné; hledá se **nejobecnější unifikátor (mgu)**.

| Dvojice | mgu |
|---|---|
| $P(x,a)$, $P(b,y)$ | $\{x/b,\ y/a\}$ |
| $P(x,f(x))$, $P(a,y)$ | $\{x/a,\ y/f(a)\}$ |
| $P(a)$, $P(b)$ | neexistuje (různé konstanty) |
| $P(x)$, $P(f(x))$ | neexistuje (*occurs check*: $x$ se vyskytuje ve svém nahrazení) |

(Zápis $x/t$: proměnnou $x$ nahraď termem $t$.)

**Příklad — Sókratés:** $\forall x\,(C(x)\Rightarrow S(x))$, $C(\mathit{sok})$; dokaž $S(\mathit{sok})$.

```
1. {¬C(x), S(x)}     2. {C(sok)}     3. {¬S(sok)}  ← negace závěru
4. {¬C(sok)}   z 1, 3   mgu {x/sok}
5. □           z 2, 4   ✓
```

**Úplnost:** rezoluce (s faktorizací) je pro predikátovou logiku úplná pro vyvrácení, ale pokud závěr **neplyne**, výpočet nemusí skončit — soulad s částečnou rozhodnutelností.

---

## 8. Reprezentace a vyvozování znalostí

**Znalostní agent** má **bázi znalostí (KB)** — množinu tvrzení ve formálním jazyce — a dvě operace: **TELL** (přidej znalost) a **ASK** (vyplývá dotaz z KB?).

$$\text{ASK}(KB,\varphi):\quad KB\models\varphi\ ?$$

**Výhoda oproti kódu:** oddělení **znalostí** od **odvozovacího mechanismu** — nové pravidlo přidáme bez změny programu (deklarativní přístup).

### Hornovy klauzule

Klauzule s **nejvýše jedním pozitivním literálem**. $\{\neg A,\neg B,C\}$ je pravidlo $A\land B\Rightarrow C$.

| Typ | Tvar | Prolog |
|---|---|---|
| Fakt | $C$ | `c.` |
| Pravidlo | $A\land B\Rightarrow C$ | `c :- a, b.` |
| Cíl (dotaz) | $\neg A\lor\neg B$ | `?- a, b.` |

**Proč jsou důležité:** ve výrokové logice se u nich vyplývání rozhodne v **lineárním čase**, zatímco obecně je problém co-NP-úplný.

### Dopředné a zpětné řetězení

**Dopředné (forward chaining)** — řízené **daty**: z faktů odvozuj vše, dokud nedostaneš dotaz.
**Zpětné (backward chaining)** — řízené **cílem**: hledej pravidla se závěrem = cíl a dokazuj jejich předpoklady.

**Příklad:** pravidla $A\land B\Rightarrow C$, $C\Rightarrow D$; fakta $A,B$; dotaz $D$.
```
Dopředně:  A, B  →  C  →  D ✓
Zpětně:    D?  →  potřebuji C?  →  potřebuji A? ✓ a B? ✓  →  D ✓
```

| | Dopředné | Zpětné |
|---|---|---|
| Řízení | data | cíl |
| Nevýhoda | odvodí i nepotřebné | může se zacyklit, opakovat práci |
| Použití | monitorování, produkční systémy | Prolog, diagnostika |

Obě metody jsou pro výrokové Hornovy klauzule korektní a úplné (zpětné s kontrolou cyklů).

**Prolog** = Hornovy klauzule + rezoluce (**SLD**) + prohledávání **do hloubky** s backtrackingem:
```prolog
rodic(jan, eva).
rodic(eva, petr).
predek(X, Y) :- rodic(X, Y).
predek(X, Y) :- rodic(X, Z), predek(Z, Y).
?- predek(jan, petr).     % true
```

### Formalismy reprezentace

| Formalismus | Princip | Příklad |
|---|---|---|
| **Logika** | formule a odvozování | Prolog |
| **Produkční pravidla** | IF podmínka THEN akce | expertní systémy (MYCIN) |
| **Sémantické sítě** | graf: uzly = pojmy, hrany = vztahy *is-a*, *part-of*; dědění vlastností | WordNet |
| **Rámce (frames)** | struktury s položkami a výchozími hodnotami; předchůdce OOP | rámec „Pták": létá = ano |
| **Ontologie** | formální popis pojmů oblasti a jejich vztahů | OWL, sémantický web |
| **Bayesovské sítě** | orientovaný acyklický graf náhodných veličin a podmíněných pravděpodobností | diagnostika |

**Dědičnost s výjimkami:** vlastnost třídy platí i pro podtřídy a instance, platí ale hodnota **nejblíž objektu**. Pták umí létat (vzor), tučňák ne (výjimka) → tučňák Pingu nelétá.

**Expertní systém** = báze pravidel IF–THEN zachycující znalosti odborníka + inferenční stroj. Rozšíří se přidáním pravidla beze změny zbytku. Použití: diagnóza, návrh konfigurace, plánování.

**Příklad sémantické sítě:**
```
Kanár ──is-a──► Pták ──is-a──► Živočich
  │              │
barva: žlutá   umí: létat     → Kanár umí létat (zděděno)
```

### Předpoklad uzavřeného světa

**CWA (closed world assumption):** co nelze odvodit, považujeme za **nepravdivé** (databáze, Prolog — *negation as failure*). **OWA (open world):** co nelze odvodit, je **neznámé** (klasická logika, OWL).

### Nemonotónní a neurčité znalosti

Klasická logika je **monotónní** — nová znalost nikdy nezneplatní dřívější závěr. Lidské usuzování takové není: „Ptáci létají", ale „tučňák je pták a nelétá". Řeší to **nemonotónní logiky** (výchozí pravidla s výjimkami). **Neurčitost** zachycují dva odlišné přístupy:
- **pravděpodobnost** — tvrzení je pravdivé, nebo ne, jen to nevíme jistě. Bayesovou větou odvodíme příčinu z následku: $P(\text{příčina}\mid\text{následek})$, viz T3.
- **fuzzy logika** — tvrzení je pravdivé **do určité míry** z $[0,1]$: „Brno je velké město" na 0,7.

---

## Extra

### Hilbertovský odvozovací systém

**Hilbertovský systém pro výrokovou logiku:**
- (A1) $A\Rightarrow(B\Rightarrow A)$
- (A2) $(A\Rightarrow(B\Rightarrow C))\Rightarrow((A\Rightarrow B)\Rightarrow(A\Rightarrow C))$
- (A3) $(\neg B\Rightarrow\neg A)\Rightarrow(A\Rightarrow B)$
- jediné pravidlo **modus ponens**: $\dfrac{\varphi\quad\varphi\Rightarrow\psi}{\psi}$

Pro predikátovou logiku se přidávají axiomy pro kvantifikátory a pravidlo **generalizace** (z $\varphi$ odvoď $\forall x\,\varphi$).

### Další logiky

**Modální** (operátory „nutně" $\Box$ a „možná" $\Diamond$), **temporální** (pravdivost závisí na čase), **vyšších řádů** (kvantifikace přes predikáty).

### Negace složeného výroku krok za krokem

„Každý student zná aspoň jeden jazyk": $\forall x\,(S(x)\Rightarrow\exists y\,(J(y)\land Z(x,y)))$.
Negace: $\exists x\,(S(x)\land\forall y\,(J(y)\Rightarrow\neg Z(x,y)))$ — „existuje student, který nezná žádný jazyk".

### Prenexní tvar

Všechny kvantifikátory na začátku formule: $Q_1x_1\cdots Q_nx_n\,\psi$, kde $\psi$ je bez kvantifikátorů. Každou formuli lze převést (po přejmenování vázaných proměnných).

### Kompaktnost

Množina formulí je splnitelná právě tehdy, když je splnitelná **každá její konečná podmnožina**.

### Logika vyšších řádů

V logice 1. řádu kvantifikujeme jen přes objekty. Logika 2. řádu dovoluje i kvantifikaci přes predikáty a funkce, např. princip indukce $\forall P\,(P(0)\land\forall n(P(n)\Rightarrow P(n+1))\Rightarrow\forall n\,P(n))$. Úplný odvozovací systém pro ni (při standardní sémantice) neexistuje.

### SAT solvery

Praktická alternativa k tabulce: algoritmus **DPLL** = backtracking + *jednotková propagace* (klauzule s jediným literálem vynutí jeho hodnotu) + *čisté literály*. Moderní solvery (CDCL) se navíc učí nové klauzule z konfliktů.
