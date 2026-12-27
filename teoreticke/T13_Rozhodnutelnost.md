# T13 — Rozhodnutelnost

> **Zadání:** Pojem algoritmického problému a algoritmu. Turingův stroj a problém zastavení. Rozhodnutelnost a částečná rozhodnutelnost, nerozhodnutelnost. Metoda redukce, diagonalizace. *(IB107)*

---

## 1. Základní pojmy

### Výpočetní problém

**Výpočetní problém** (= problém) je dvojice $(\mathcal{D}, \textit{out})$, kde:

- $\mathcal{D}$ je kolekce matematických objektů — **doména**; jednotlivé prvky jsou **instance** problému,
- $\textit{out}$ je funkce přiřazující každé instanci výstupní objekt.

```
Název problému
INPUT:  Popis prvků domény D
OUTPUT: Popis toho, jak vypadá out(x) pro x ∈ D
```

> V tomto kontextu jsou "výpočetní problém" a "problém" synonyma — oba odkazují na tutéž formální strukturu $(\mathcal{D}, \textit{out})$.

### Algoritmus

**Algoritmus** je konkrétní postup řešení — sekvence kroků, která popisuje _jak_ ze vstupu dostat výstup. Musí pro každý přípustný vstup **vždy zastavit** a vrátit správný výstup. (Výpočetní problém říká _co_ chceme — algoritmus říká _jak_ to dostat.)

>**Vztah k Turingovu stroji:** Konkrétní TS je formální _implementací_ algoritmu — realizuje jeho kroky jako přechody na pásce. Church-Turingova teze říká, že každý myslitelný algoritmus lze takto implementovat, tedy TS je nejobecnější možný model výpočtu.
### Algoritmický problém

**Algoritmický problém** je výpočetní problém, který je řešitelný algoritmem. Formálně: existuje algoritmus $A$ takový, že pro každou instanci $x \in \mathcal{D}$ algoritmus $A$ zastaví a vrátí $\textit{out}(x)$.

Problémy, pro které takový algoritmus **neexistuje**, nazýváme **algoritmicky neřešitelné** — a právě ty jsou **nerozhodnutelné**.

### Rozhodovací problém a problém příslušnosti

**Rozhodovací problém** je výpočetní problém, jehož výstupem je vždy $\text{True}$ nebo $\text{False}$ — rozhoduje o nějaké vlastnosti vstupního objektu (pozitivní a negativní instance).

Každý rozhodovací problém lze přeložit na **problém příslušnosti**: zafixujeme abecedu $\Sigma$ a jazyk $L \subseteq \Sigma^*$, kde $L$ obsahuje kódování těch instancí, pro které je odpověď True. Otázka pak zní:

$$\text{Patří slovo } w \in \Sigma^* \text{ do jazyka } L?$$

Tím přejdeme od obecné funkce $\textit{out}$ k binárnímu výstupu nad pevnou abecedou — a právě k rozhodování takových problémů slouží Turingův stroj.

---

## 2. Turingův stroj (TS)

### Intuice

Turingův stroj je myšlený stroj, který pracuje s nekonečnou páskou rozdělenou na políčka. Má čtecí/zapisovací hlavu, která se pohybuje po pásce, a konečnou řídicí jednotku (= konečný automat), která určuje, co udělat v závislosti na aktuálním stavu a přečteném znaku.

Páska slouží jako neomezeně velká paměť — to je klíčový rozdíl oproti konečnému automatu. TS tedy modeluje výpočet libovolného reálného počítače (dle Church-Turingovy teze).

```
  ┌───┬───┬───┬───┬───┬───┬───┬─────
  │ ▷ │ a │ b │ a │ b │ b │ ⊔ │ ⊔  ...   (nekonečná páska)
  └───┴───┴───┴───┴───┴───┴───┴─────
        ↑
   čtecí/zapisovací hlava
        │
   ┌────┴────────┐
   │  konečně    │
   │  stavová    │
   │  řídicí     │
   │  jednotka   │
   └─────────────┘
```

V každém kroku TS přečte znak pod hlavou, zapíše nový znak, posune hlavu doleva/doprava/na místě a přejde do nového stavu. Výpočet skončí, když TS vstoupí do akceptujícího nebo zamítajícího stavu.

### Formální definice — sedmice

$$\mathcal{T} = (Q, \Sigma, \Gamma, \delta, s, q_{\text{acc}}, q_{\text{rej}})$$

| Symbol                 | Význam                                                                                              |
| ---------------------- | --------------------------------------------------------------------------------------------------- |
| $Q$                    | Konečná množina kontrolních stavů                                                                   |
| $\Sigma$               | Vstupní abeceda                                                                                     |
| $\Gamma$               | Pásková abeceda: $\Gamma = \Sigma \cup \{\triangleright, \sqcup\}$ — levá zarážka a prázdné políčko |
| $\delta$               | Přechodová funkce (viz níže)                                                                        |
| $s \in Q$              | Počáteční stav                                                                                      |
| $q_{\text{acc}} \in Q$ | Akceptující stav                                                                                    |
| $q_{\text{rej}} \in Q$ | Zamítající stav; $q_{\text{acc}} \neq q_{\text{rej}}$                                               |

Levá zarážka $\triangleright$ označuje začátek pásky a **nikdy se nesmí přepsat**. Prázdné políčko $\sqcup$ vyplňuje zbytek pásky.

**Přechodová funkce (pro deterministický TS):** $$\delta : Q \setminus \{q_{\text{acc}}, q_{\text{rej}}\} \times \Gamma \longrightarrow Q \times \Gamma \times \{+1, -1, 0\}$$

Každý krok (přechod) je dán trojicí: (nový stav, znak zapsaný na pásku, pohyb hlavy). Například: $$\delta(q_1, a) = (q_2, b, +1)$$ znamená: ve stavu $q_1$, čtu $a$ → zapíšu $b$, posunu se doprava, přejdu do $q_2$.

### Konfigurace

**Konfigurace** zachycuje úplný okamžitý stav TS — trojice $(q, \alpha, i)$:

- $q \in Q$ — aktuální kontrolní stav,
- $\alpha \in \Gamma^*$ — aktuální obsah pásky (konečné slovo následované $\sqcup^\omega$),
- $i \in \{0,1,2,\ldots\}$ — aktuální pozice čtecí hlavy.

### Výpočet a akceptace

- Slovo **akceptováno** → TS vstoupí do $q_{\text{acc}}$
- Slovo **zamítnuto** → TS vstoupí do $q_{\text{rej}}$, nebo se zasekne (nedefinovaný přechod)
- **TS cyklí** → žádná z výše uvedených situací nikdy nenastane

**TS akceptuje jazyk** $L$, pokud akceptuje **právě** slova z $L$ (na ostatních může zamítnout i cyklit). **TS rozhoduje jazyk** $L$, pokud navíc každé $w \notin L$ zamítne, tedy vždy zastaví.

#### Úplný vs. parciální TS

|Typ|Definice|Vlastnost|
|---|---|---|
|**Úplný** TS|Pro každý vstup $w$ výpočet **vždy zastaví** (akceptuje nebo zamítá)|Rozhoduje jazyk — nikdy necyklí|
|**Parciální** TS|Pro některé vstupy může **cyklit**|Pouze rozpoznává jazyk — na záporných instancích nemusí zastavit|

### Přechodová tabulka (příklad)

Řádky = aktuální stavy, sloupce = čtené znaky, buňka = (nový stav, zapsaný znak, pohyb).

Jazyk $\{w \in \{a,b\}^* \mid w \text{ začíná písmenem } a\}$:

|     | $\triangleright$          | $a$                      | $b$                      | $\sqcup$                      |
| --- | ------------------------- | ------------------------ | ------------------------ | ----------------------------- |
| $s$ | $(s, \triangleright, +1)$ | $(q_{\text{acc}}, a, 0)$ | $(q_{\text{rej}}, b, 0)$ | $(q_{\text{rej}}, \sqcup, 0)$ |

Výpočet pro `ab`: $\triangleright$ → zůstanu v $s$, posun $+1$ → přečtu $a$ → $q_{\text{acc}}$ ✓ Výpočet pro `bab`: $\triangleright$ → $s$, posun $+1$ → přečtu $b$ → $q_{\text{rej}}$ ✓

### Churchova-Turingova teze

> Ke každému reálnému výpočetnímu zařízení existuje Turingův stroj, který je schopen
toto zařízení přesně simulovat.

Nedokazatelná, ale obecně přijímaná. Důsledek: pro důkaz rozhodnutelnosti stačí napsat pseudokód algoritmu, který vždy zastaví — C-T teze zaručuje existenci odpovídajícího TS.

### Nedeterministický Turingův stroj (NTS)

NTS se liší od DTS jen přechodovou funkcí, která je **nedeterministická**: $$\delta : Q \times \Gamma \longrightarrow 2^{Q \times \Gamma \times \{+1, -1, 0\}}$$

V každém kroku může existovat více možných přechodů — TS se „větví". Vstup je akceptován, pokud **alespoň jedna větev** výpočtu vede do $q_{\text{acc}}$.

V pseudokódu NTS využíváme instrukci $x \leftarrow \text{Oracle}({1,\ldots,n})$ — oracle si sám vybere větev (jako nedeterministický přechod).

**Klíčová věta:** Každý NTS lze simulovat vhodným DTS. NTS tedy **nerozšiřuje** třídu rozhodnutelných/částečně rozhodnutelných jazyků — jen umožňuje kompaktnější zápis algoritmů.

---

## 3. Rozhodnutelnost, částečná rozhodnutelnost, nerozhodnutelnost

### 3.1 Rozhodnutelný problém

**Definice:** Problém $L \subseteq \Sigma^*$ je **rozhodnutelný**, jestliže existuje **úplný** DTS $\mathcal{T}$ takový, že pro libovolné $w \in \Sigma^*$:

- pokud $w \in L$, pak $\mathcal{T}$ akceptuje $w$,
- pokud $w \notin L$, pak $\mathcal{T}$ zamítá $w$.

TS nesmí nad žádným vstupem cyklit. Říkáme, že $\mathcal{T}$ **rozhoduje** $L$. _(V literatuře také: rekurzivní jazyk.)_

**Příklady:**

- **Třídění pole** — existuje algoritmus (např. quicksort), který vždy zastaví a vrátí seřazené pole. Rozhodnutelné.
- **Prvočíselnost čísla** — je dané číslo $n$ prvočíslo? Formálně: $\{\langle n \rangle \mid n \text{ je prvočíslo}\}$. Existuje algoritmus, který vždy zastaví a odpoví. Rozhodnutelné.
- **Příslušnost slova k regulárnímu jazyku** — formálně: $\{\langle M, w \rangle \mid M \text{ je konečný automat a } w \in L(M)\}$. Simulace automatu na $w$ vždy zastaví. Rozhodnutelné.

### 3.2 Částečně rozhodnutelný problém

**Definice:** Problém $L \subseteq \Sigma^*$ je **částečně rozhodnutelný**, jestliže existuje DTS $\mathcal{T}$ takový, že:

- pokud $w \in L$, pak $\mathcal{T}$ akceptuje $w$,
- pokud $w \notin L$, pak $\mathcal{T}$ buď zamítá $w$, nebo **cyklí**.

TS tedy nemusí zastavit na záporných instancích. _(V literatuře také: rekurzivně spočetný jazyk.)_

Ekvivalentní charakterizace: $L$ je částečně rozhodnutelný $\iff$ existuje gramatika **typu 0**, která $L$ generuje.

**Příklady:**

- **Problém příslušnosti pro TS (PP):** $PP = \{\langle M, w \rangle \mid \text{stroj } M \text{ akceptuje } w\}$. Částečně rozhodnutelný: simulujeme $M$ na $w$ — pokud akceptuje, odpovíme ANO; pokud cyklí, nevíme.
- **HALT** (viz sekce 4) — pro kladné instance umíme říct ANO, pro záporné nevíme.

### 3.3 Nerozhodnutelný problém

**Definice:** Problém $L$ je **nerozhodnutelný**, jestliže neexistuje žádný **úplný** DTS, který $L$ rozhoduje.

**Příklady:**

- **HALT** — zastaví TS $\mathcal{T}$ na vstupu $w$? Formálně: $\{\langle \mathcal{T}, w \rangle \mid \mathcal{T} \text{ zastaví na } w\}$. Nerozhodnutelný (viz sekce 4).
- **EMPTY** — je jazyk TS prázdný? Formálně: $\{\langle \mathcal{T} \rangle \mid L(\mathcal{T}) = \emptyset\}$. Nerozhodnutelný (důkaz redukcí v sekci 5).
- **CFG-EQUIVALENCE** — jsou dvě bezkontextové gramatiky ekvivalentní? Nerozhodnutelné pro bezkontextové gramatiky (pro regulární by rozhodnutelné bylo).
- **Postův korespondenční problém (PCP)** — pro danou sadu dlaždic, kde každá má horní a dolní řetězec: existuje posloupnost dlaždic (s opakováním) taková, že zřetězení horních řetězců = zřetězení dolních řetězců?

### 3.4 Vztahy mezi třídami

```
  ┌──────────────────────────────────────────────────────┐
  │                   Všechny jazyky                     │
  │                                                      │
  │   ┌──────────────────────────────────────────┐       │
  │   │     Částečně rozhodnutelné jazyky        │       │
  │   │                                          │       │
  │   │   ┌──────────────────────────────┐       │       │
  │   │   │    Rozhodnutelné jazyky      │       │       │
  │   │   │  (regulární, bezkont., ...)  │       │       │
  │   │   └──────────────────────────────┘       │       │
  │   └──────────────────────────────────────────┘       │
  └──────────────────────────────────────────────────────┘
```

**Klíčové vztahy:**

1. Každý rozhodnutelný jazyk je i částečně rozhodnutelný (ale ne naopak — např. HALT).
2. Doplněk rozhodnutelného jazyka je také rozhodnutelný.
3. **Doplněk částečně rozhodnutelného jazyka, který není rozhodnutelný, není ani částečně rozhodnutelný** (Postova věta).
    - _Proč:_ Mějme $L$ částečně rozhodnutelný ale nerozhodnutelný. Předpokládejme, že i $\overline{L}$ je částečně rozhodnutelný. Pak bychom pro libovolné $w$ spustili TS pro $L$ a TS pro $\overline{L}$ paralelně (tzv. dovetailing) — jeden z nich musí zastavit a říct ANO. Tím bychom rozhodli $L$ — spor.

**Intuice pro rozpoznání částečné rozhodnutelnosti a jejího doplňku:**
 
Částečně rozhodnutelný je ten problém, jehož **ANO instance lze doběhnout** — existuje postup, který ANO instanci potvrdí v konečném čase. NE instance nemusí nikdy skončit.
 
| Problém                                              | ANO instance                                                                     | NE instance                                                            | Závěr                      |
| ---------------------------------------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | -------------------------- |
| **HALT** (zastaví $\mathcal{T}$ na $w$?)             | Simulujeme $\mathcal{T}$, zastaví → ANO ✓                                        | $\mathcal{T}$ cyklí, nikdy nevíme → ✗                                  | Částečně rozhodnutelný     |
| **co-HALT** (nezastaví $\mathcal{T}$ na $w$?)        | $\mathcal{T}$ cyklí, nikdy to nepotvrdíme → ✗                                    | $\mathcal{T}$ zastaví, to potvrdí NE ✓                                 | Ani částečně rozhodnutelný |
| **EMPTY** (je $L(\mathcal{T}) = \emptyset$?)         | Musíme ověřit všechna slova — nekonečně mnoho, každé potenciálně donekonečna → ✗ | Paralelně zkoušíme všechna slova (dovetailing), jedno akceptuje → NE ✓ | Ani částečně rozhodnutelný |
| **co-EMPTY** (akceptuje $\mathcal{T}$ nějaké slovo?) | Paralelně zkoušíme všechna slova, jedno akceptuje → ANO ✓                        | Žádné slovo nikdy neakceptuje → ✗                                      | Částečně rozhodnutelný     |

> **Poznámka:** U HALT a EMPTY je vždy aspoň jedna strana (problém nebo jeho doplněk) částečně rozhodnutelná. Existují ale problémy, kde **ani jedna strana** částečně rozhodnutelná není — např. $EQ_{TM} = \{\langle M_1, M_2 \rangle \mid L(M_1) = L(M_2)\}$ (mají dva TS stejný jazyk?). Ani potvrzení rovnosti, ani potvrzení nerovnosti nelze obecně v konečném čase doběhnout — oba jazyky jsou nekonečné objekty, jejichž úplné porovnání vyžaduje nekonečně mnoho kroků. Takové problémy leží zcela mimo hierarchii RE jazyků (nelze je generovat žádnou gramatikou typu 0, a to ani jejich doplněk).

### 3.5 Spojení s Chomského hierarchií

Chomského hierarchie třídí jazyky podle typu gramatiky. Každý typ odpovídá třídě rozhodnutelnosti a modelu výpočtu:

|Typ|Gramatika|Třída jazyků|Rozhodnutelnost|Model|
|:-:|---|---|---|---|
|3|Regulární|Regulární|Rozhodnutelný|Konečný automat|
|2|Bezkontextová|Bezkontextové|Rozhodnutelný|Zásobníkový automat|
|1|Kontextová|Kontextové|Rozhodnutelný|Lineárně omezený TS|
|0|Neomezená|Částečně rozhodnutelné|Pouze čás. rozhodnutelný|Turingův stroj|
|—|—|Mimo typ 0|Nerozhodnutelný|Žádný TS nestačí|

_Proč se to tak mapuje:_ Typy 3, 2, 1 mají gramatiky s omezeními (délka pravé strany pravidla ≥ délce levé, nebo ještě přísnější). Tato omezení zaručují, že odvozování vždy skončí — lze simulovat konečným modelem s omezenou pamětí, který vždy zastaví. Typ 0 nemá žádné omezení na pravidla → výpočet může trvat libovolně dlouho nebo vůbec neskončit → odpovídá TS, který nemusí zastavit.

---

## 4. Diagonalizace
 
**Diagonalizace** je technika pro přímý důkaz nerozhodnutelnosti — bez odkazu na jiný nerozhodnutelný problém. Vychází z Cantorovy diagonální metody.
 
**Princip:** Seřadíme všechny TS $M_0, M_1, \ldots$ do řádků a všechna slova $w_0, w_1, \ldots$ do sloupců. Buňka $(i,j) = 1$, pokud $M_i$ akceptuje $w_j$, jinak $0$.
 
```
        w_0  w_1  w_2  w_3 ...
M_0  [  [1]    0     1    0  ...]
M_1  [   0    [1]    1    0  ...]
M_2  [   1     0    [0]   0  ...]
...          ↑ diagonála
```
 
Zkonstruujeme **anti-diagonální stroj** $D$: pro vstup $w_i$ udělá opak $M_i(w_i)$ — akceptuje, pokud $M_i$ neakceptuje, a naopak. Stroj $D$ se tak liší od každého $M_i$ na diagonální pozici $(i, w_i)$, přesto by musel být v tabulce (tabulka obsahuje všechny TS) — spor.
 
Diagonalizace se používá pro důkaz nerozhodnutelnosti základních problémů jako PP a HALT. Ostatní nerozhodnutelné problémy se pak dokazují **redukcí** z těchto základních případů.

---

## 5. Problém zastavení (Halting Problem)

**Definice:** $$\textit{HALT} = \{\langle \mathcal{T}, w \rangle \mid \text{TS } \mathcal{T} \text{ zastaví na vstupu } w\}$$

- **INPUT:** Kódování TS $\mathcal{T}$ a slovo $w$ nad jeho vstupní abecedou.
- **OUTPUT:** True, pokud $\mathcal{T}$ zastaví (akceptuje nebo zamítá) nad $w$; False, pokud cyklí.

**Proč je částečně rozhodnutelný:** Simulujeme $\mathcal{T}$ na $w$ krok po kroku. Pokud $\mathcal{T}$ zastaví, odpovíme ANO. Pokud cyklí, simulace nikdy neskončí — nemůžeme s jistotou říct NE.

**Proč je nerozhodnutelný — úplný důkaz sporem:**

**Předpoklad opaku:** Předpokládejme, že existuje úplný TS $H$ se vstupní abecedou $\{0,1\}$, který rozhoduje HALT. Tedy pro libovolné $\langle \mathcal{T}, x \rangle$:

- $H$ akceptuje, pokud $\mathcal{T}$ zastaví na $x$,
- $H$ zamítá, pokud $\mathcal{T}$ nezastaví na $x$.

(Bez újmy na obecnosti: neexistující přechody $H$ vedou do $q_{\text{rej}}$, takže $H$ nikdy necyklí.)

**Konstrukce stroje $D$:** Definujeme nový TS $D$, který na vstupu $x$ (kódování TS $T_x$) provede:

1. Spusť $H$ na vstupu $\langle T_x, x \rangle$.
2. Pokud $H$ akceptuje ($T_x$ zastaví na $x$) → $D$ **cyklí donekonečna**.
3. Pokud $H$ zamítá ($T_x$ nezastaví na $x$) → $D$ **zastaví** (akceptuje).

**Paradox:** Spustíme $D$ na jeho vlastní kódování $\langle D \rangle$:

- Pokud $H$ řekne, že $D$ zastaví na $\langle D \rangle$ → $D$ podle definice **cyklí** — spor.
- Pokud $H$ řekne, že $D$ nezastaví na $\langle D \rangle$ → $D$ podle definice **zastaví** — spor.

Oba případy vedou ke sporu → $H$ nemůže existovat → **HALT je nerozhodnutelný**. $\blacksquare$

> **Poznámka:** Tento důkaz je přímou aplikací diagonalizace. Stroj $D$ je anti-diagonální stroj z Cantorovy metody — je zkonstruován tak, aby se choval opačně než $M_i$ na vstupu $\langle M_i \rangle$ (diagonální pozice). Spuštění $D$ na $\langle D \rangle$ je přesně narážka na diagonálu, která vede k paradoxu.

> **Jak diagonalizace napojuje na HALT:** Diagonalizační matice je jen vizualizace — formálně je důkaz sporem. Tabulka obsahuje *všechny* TS, tedy i hypotetický $H$ (který HALT rozhoduje) i náš $D$ musí být někde na řádku $k$. Předpokládat existenci $H$ znamená předpokládat, že umíme celou matici zastavení vyplnit. Konstruovat $D$ jako anti-diagonální stroj znamená vzít anti-diagonálu té matice a z ní postavit TS. Spustit $D(\langle D \rangle)$ znamená podívat se na diagonální políčko $(k, w_k)$ — a dostat spor, protože $D$ se musí lišit od sebe sama.

---

## 6. Metoda redukce

**Redukce** $L_1 \leq L_2$ říká, že $L_1$ je převoditelný na $L_2$ — řešení $L_2$ lze použít k řešení $L_1$. Pokud $L_1$ nelze rozhodnout, pak ani $L_2$ nelze rozhodnout.

**Formální definice:** Říkáme, že $L_1$ se redukuje na $L_2$ ($L_1 \leq L_2$), jestliže existuje funkce $f$, která:

1. je počítána algoritmem, který **vždy zastaví**,
2. pro každé $x$: $x \in L_1 \iff f(x) \in L_2$.

Intuice: $f$ překládá instance $L_1$ na instance $L_2$ tak, že zachovává odpověď (ANO→ANO, NE→NE). Kdybych uměl rozhodnout $L_2$, stačilo by mi na každý vstup $x$ aplikovat $f$ a pak rozhodnout $f(x)$ v $L_2$.

**Co z $L_1 \leq L_2$ plyne:**

|Předpoklad|Závěr|
|---|---|
|$L_2$ je rozhodnutelný|$L_1$ je rozhodnutelný|
|$L_1$ je **nerozhodnutelný**|$L_2$ je **nerozhodnutelný** ← _nejčastější použití_|
|$L_2$ je částečně rozhodnutelný|$L_1$ je částečně rozhodnutelný|
|$L_1$ **není** částečně rozhodnutelný|$L_2$ **není** částečně rozhodnutelný|

> Redukce **není symetrická**: $L_1 \leq L_2$ neznamená $L_2 \leq L_1$. Problémy, kde platí obojí, jsou **výpočetně ekvivalentní**.

### Obecný postup důkazu nerozhodnutelnosti redukcí

Chceme dokázat, že $L_2$ je nerozhodnutelný. Postup:

1. Zvolíme **již známý** nerozhodnutelný problém $L_1$ (typicky HALT nebo PP).
2. Navrhneme transformaci $f$: pro libovolnou instanci $\langle \mathcal{T}, w \rangle$ z $L_1$ zkonstruujeme instanci $f(\langle \mathcal{T}, w \rangle)$ pro $L_2$.
3. Dokážeme, že $f$ zachovává odpověď: $\langle \mathcal{T}, w \rangle \in L_1 \iff f(\langle \mathcal{T}, w \rangle) \in L_2$.
4. Argument: pokud by $L_2$ byl rozhodnutelný, pak bychom pomocí $f$ rozhodli i $L_1$ — spor.

### Příklad: důkaz nerozhodnutelnosti EMPTY
 
**Tvrzení:** $\textit{EMPTY} = \{\langle \mathcal{T} \rangle \mid L(\mathcal{T}) = \emptyset\}$ je nerozhodnutelný.
 
**Strategie:** Redukujeme HALT na $\textit{co-EMPTY} = \{\langle \mathcal{T} \rangle \mid L(\mathcal{T}) \neq \emptyset\}$, čímž dokážeme, že co-EMPTY je nerozhodnutelný. Z toho plyne nerozhodnutelnost EMPTY — kdyby byl EMPTY rozhodnutelný, byl by rozhodnutelný i co-EMPTY (doplněk rozhodnutelného je rozhodnutelný) — spor.
 
**Důkaz redukcí** $\textit{HALT} \leq \textit{co-EMPTY}$:
 
Definujeme redukční funkci $f$: pro každou instanci $\langle \mathcal{T}, w \rangle$ HALTu zkonstruujeme nový TS $\mathcal{T}'$ a položíme $f(\langle \mathcal{T}, w \rangle) = \langle \mathcal{T}' \rangle$. Funkce $f$ vždy zastaví — $\mathcal{T}'$ je jen popis stroje, ne jeho spuštění.
 
*Co chceme:* $f$ musí zachovat odpověď:
$$\langle \mathcal{T}, w \rangle \in \textit{HALT} \iff \langle \mathcal{T}' \rangle \in \textit{co-EMPTY}$$
$$\text{tj. } \mathcal{T} \text{ zastaví na } w \iff L(\mathcal{T}') \neq \emptyset$$
 
*Konstrukce $\mathcal{T}'$:* Definujeme $\mathcal{T}'$ tak, aby na libovolném vstupu $x$:
$$\mathcal{T}'(x)\;:\;\text{ignoruj } x;\;\text{spusť } \mathcal{T} \text{ na } w;\;\text{pokud zastaví, akceptuj.}$$
 
*Ověření správnosti $f$ — rozbor případů:*
- **Případ 1:** $\mathcal{T}$ zastaví na $w$. Pak $\mathcal{T}'$ pro libovolný vstup $x$ doběhne simulaci $\mathcal{T}$ a akceptuje → $L(\mathcal{T}') = \Sigma^* \neq \emptyset$ → $\langle \mathcal{T}' \rangle \in \textit{co-EMPTY}$. ✓
- **Případ 2:** $\mathcal{T}$ nezastaví na $w$. Pak $\mathcal{T}'$ pro libovolný vstup $x$ uvízne v simulaci $\mathcal{T}$ a nikdy neakceptuje → $L(\mathcal{T}') = \emptyset$ → $\langle \mathcal{T}' \rangle \notin \textit{co-EMPTY}$. ✓

*(Poznámka: toto je rozbor případů z pohledu důkazu — ne algoritmus. My jako autoři důkazu jen ověřujeme, že $f$ zachovává odpověď, aniž bychom sami HALT rozhodovali.)*
 
*Závěr:* Ukázali jsme $\textit{HALT} \leq \textit{co-EMPTY}$ — tedy co-EMPTY je nerozhodnutelný. Kdyby byl EMPTY rozhodnutelný, byl by rozhodnutelný i co-EMPTY — spor. Tedy **EMPTY je nerozhodnutelný**. $\blacksquare$


---

## Extra

### Vlastnosti algoritmu (obecná definice)

V obecném pojetí má algoritmus čtyři povinné vlastnosti:

1. **Rezultativnost** — vždy vydá nějaký výsledek.
2. **Finitnost (konečnost)** — vždy skončí po konečném počtu kroků.
3. **Elementárnost** — popsán konečným počtem základních instrukcí, které neumožňují žádný nejednoznačný výklad.
4. **Determinovanost (jednoznačnost)** — průběh závisí pouze na popisu algoritmu a vstupu, ne na náhodě nebo svobodné vůli.

V kontextu rozhodnutelnosti jsou klíčové zejména **rezultativnost a finitnost** — právě ty odlišují rozhodnutelné problémy od částečně rozhodnutelných (kde TS nemusí zastavit na záporných instancích). Elementárnost je v modelu TS implicitně zaručena definicí přechodové funkce. Determinovanost je zajímavá v kontextu NTS — NTS ji porušuje, ale výpočetně je ekvivalentní DTS.

### Riceův teorém

> Každá **netriviální sémantická** vlastnost TS je nerozhodnutelná.

**Sémantická vlastnost** závisí na _jazyce_ TS (ne na struktuře). **Netriviální** = není splněna pro všechny TS ani pro žádný TS.

Příklady nerozhodnutelných vlastností: „Je $L(\mathcal{T})$ prázdný?", „Je $L(\mathcal{T})$ regulární?", „Akceptuje $\mathcal{T}$ slovo $w$?"

Naopak „Má $\mathcal{T}$ méně než 10 stavů?" je **syntaktická** vlastnost → na Rice se nevztahuje → rozhodnutelná.

### Uzávěrové vlastnosti

| Třída                  | Sjednocení | Průnik | Rozdíl | Doplněk |
| ---------------------- | :--------: | :----: | :----: | :-----: |
| Rozhodnutelné          |     ✓      |   ✓    |   ✓    |    ✓    |
| Částečně rozhodnutelné |     ✓      |   ✓    |   ✗    |    ✗    |

Uzávěrová vlastnost říká: provede-li se daná operace na jazycích třídy, zůstane výsledek ve stejné třídě? Slouží k rychlému odvozování příslušnosti bez konstrukce nového algoritmu.