# T11 — Regulární jazyky

> **Zadání:** Chomského hierarchie formálních jazyků. Regulární jazyky, jejich reprezentace a převody mezi nimi. Varianty konečných automatů. Nedeterminismus a determinizace automatů. Uzávěrové vlastnosti regulárních jazyků. *(IB005)*

---

## 1. Základní pojmy

**Abeceda** $\Sigma$ — konečná neprázdná množina symbolů (např. $\{a, b\}$, $\{0,1\}$). $\varepsilon$ není součástí abecedy.

**Slovo** — konečná posloupnost symbolů abecedy. Prázdné slovo $\varepsilon$, délka $|w|$.

**Formální jazyk** — libovolná množina slov nad $\Sigma$: $L \subseteq \Sigma^*$.

- Zápis: $L = \{a^n b^n \mid n \geq 1\}$, nebo $L = \{w \mid \#_a(w) = 2\}$
- Doplněk: $\overline{L} = \Sigma^* \setminus L$

**Klíčové operace:** sjednocení $L_1 \cup L_2$, průnik $L_1 \cap L_2$, rozdíl $L_1 \setminus L_2$, zřetězení $L_1 \cdot L_2$, iterace $L^*$ ($L^0 = \{\varepsilon\}$, zahrnuje $\varepsilon$ vždy), pozitivní iterace $L^+$ (bez $\varepsilon$, pokud $\varepsilon \notin L$).

> ⚠️ **Záludnost:** $L^+ = L^* \setminus \{\varepsilon\}$ platí jen pokud $\varepsilon \notin L$. Obecně ne.

---
## 2. Gramatika — formální definice

**Gramatika** je uspořádaná čtveřice $G = (N, \Sigma, P, S)$:

- $N$ — konečná množina **neterminálů** (přepisovatelné symboly, $N \cap \Sigma = \emptyset$)
- $\Sigma$ — konečná množina **terminálů**
- $P$ — konečná množina **přepisovacích pravidel** $\alpha \to \beta$
- $S \in N$ — **počáteční neterminál**

**Jazyk gramatiky:** $\mathcal{L}(G) = \{w \in \Sigma^* \mid S \Rightarrow^* w\}$

**Příklad — regulární gramatika** pro slova začínající $a$ a končící $b$ nad $\{a,b\}$: $$S \to aA, \quad A \to aA \mid bB \mid b, \quad B \to aA \mid bB \mid b$$

---

## 3. Chomského hierarchie
 
Chomského hierarchie je primárně **hierarchie gramatik** — každý typ definuje, jaká pravidla gramatika smí používat. Z toho plyne hierarchie **jazyků**: jazyk je typu $k$, pokud existuje alespoň jedna gramatika typu $k$, která ho generuje.
 
Když říkáme „třída regulárních jazyků je podmnožinou třídy bezkontextových jazyků", **nemyslíme** tím, že pravidla regulární gramatiky jsou podmnožinou pravidel bezkontextové — ta mají jiný formát a nedají se přímo porovnávat. Myslíme tím, že **každý jazyk generovatelný nějakou regulární gramatikou je také generovatelný nějakou bezkontextovou gramatikou** (ne nutně tou stejnou).
 
Vnořené jsou tedy **třídy jazyků**, nikoliv gramatiky samotné. Každá třída je **striktní nadmnožinou** třídy pod ní — existují jazyky typu 2, které nejsou typu 3, atd.
 
```
┌─────────────────────────────────────────┐
│  Typ 0: Frázové                         │
│  ┌───────────────────────────────────┐  │
│  │  Typ 1: Kontextové                │  │
│  │  ┌─────────────────────────────┐  │  │
│  │  │  Typ 2: Bezkontextové       │  │  │
│  │  │  ┌───────────────────────┐  │  │  │
│  │  │  │  Typ 3: Regulární     │  │  │  │
│  │  │  └───────────────────────┘  │  │  │
│  │  └─────────────────────────────┘  │  │
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘
```
 
### Typ 3 — Regulární gramatiky
 
**Tvar pravidel:** $A \to a$ nebo $A \to aB$, kde $A, B$ jsou neterminály a $a$ je terminál.
- Levá strana: vždy právě **jeden neterminál**.
- Pravá strana: jeden terminál, nebo terminál + jeden neterminál (na konci — *pravolineární*).
- Povoleno také $S \to \varepsilon$, ale jen pokud se $S$ nikdy nevyskytuje napravo.
- **Levolineární** ($Ba$ místo $aB$) je také regulární, ale nesmíme kombinovat oba styly v jedné gramatice.

**Příklad** — jazyk $L = \{a^nb \mid n \geq 0\} = \{b, ab, aab, \ldots\}$:
$$S \to aS \mid b$$
 
**Odpovídající automat:** konečný automat (DFA nebo NFA).
 
**Typické jazyky:** všechna slova s lichým počtem $a$, slova končící $b$, binární čísla dělitelná $k$.
 
---
 
### Typ 2 — Bezkontextové gramatiky
 
**Tvar pravidel:** $A \to \gamma$, kde $A$ je jeden neterminál a $\gamma$ je libovolný řetězec terminálů a neterminálů.
- Levá strana: vždy právě **jeden neterminál** (stejně jako typ 3).
- Pravá strana: libovolný řetězec — **bez omezení struktury** (na rozdíl od typu 3).
- Neterminál se přepisuje **nezávisle na kontextu** — nezáleží, co je vlevo a vpravo od něj.
**Příklad** — jazyk $L = \{a^nb^n \mid n \geq 1\}$:
$$S \to aSb \mid ab$$
 
Derivace: $S \Rightarrow aSb \Rightarrow aaSbb \Rightarrow aaabbb$
 
**Odpovídající automat:** zásobníkový automat (PDA — pushdown automaton).
 
**Typické jazyky:** syntaxe programovacích jazyků, správně uzávorkované výrazy, $\{a^nb^n\}$.
 
---
 
### Typ 1 — Kontextové gramatiky
 
**Tvar pravidel:** $\alpha A \beta \to \alpha \gamma \beta$, kde $A$ je jeden neterminál, $\alpha, \beta$ jsou řetězce terminálů a neterminálů (mohou být prázdné), $\gamma$ je **neprázdný** řetězec.
- Neterminál $A$ se přepisuje na $\gamma$, ale **jen v kontextu** $\alpha$ vlevo a $\beta$ vpravo.
- Klíčová podmínka: $|\text{levá strana}| \leq |\text{pravá strana}|$ — odvozování slova $w$ o délce $n$ nikdy nemůže projít přes řetězec s délkou $\gt n$. Tím pádem existuje jen konečně mnoho řetězců nad danou abecedou (s délkou $\leq n$).
- Povoleno $S \to \varepsilon$, pokud se $S$ nevyskytuje napravo.
**Příklad** — jazyk $L = \{a^nb^nc^n \mid n \geq 1\}$:
 
Pravidla (zkráceně): $S \to aSBC \mid aBC$, pak pravidla přesouvající $B$ a $C$ do správné pozice pomocí kontextových pravidel jako $CB \to BC$, $aB \to ab$, $bB \to bb$, $bC \to bc$, $cC \to cc$.
 
**Odpovídající automat:** lineárně omezený Turingův stroj (LBA).
 
**Typické jazyky:** $\{a^nb^nc^n\}$, jazyky vyžadující „trojitou shodu".
 
---
 
### Typ 0 — Frázové (neomezené) gramatiky
 
**Tvar pravidel:** $\alpha \to \beta$, kde $\alpha$ obsahuje alespoň jeden neterminál; $\beta$ je libovolný řetězec (může být i kratší nebo prázdný).
- Žádné omezení na strukturu pravidel.
- Jsou **nejobecnější** — každý jazyk typů 1–3 je také jazykem typu 0.

**Odpovídající automat:** Turingův stroj.
 
**Typické jazyky:** rekurzivně spočetné jazyky — jazyk přijímaný nějakým Turingovým strojem. Příklad: $L = \{(\langle M \rangle, w) \mid \text{TM } M \text{ přijme vstup } w\}$ (jazyk akceptace) — odpovídá částečně rozhodnutelným problémům.

---

### Srovnávací tabulka
 
| Typ | Název         | Tvar pravidla                                                      | Automat             | Příklad jazyka                                        |
| --- | ------------- | ------------------------------------------------------------------ | ------------------- | ----------------------------------------------------- |
| 3   | Regulární     | $A \to a$ nebo $A \to aB$                                          | Konečný automat     | $\{a^nb \mid n \geq 0\}$                              |
| 2   | Bezkontextový | $A \to \gamma$ (libovolný  řetězec)                                | Zásobníkový automat | $\{a^nb^n\}$                                          |
| 1   | Kontextový    | $\alpha A \beta \to \alpha \gamma \beta$, levá délka ≤ pravá délka | Lineárně omezený TM | $\{a^nb^nc^n\}$                                       |
| 0   | Frázový       | $\alpha \to \beta$ (aspoň 1 neterminál vlevo)                      | Turingův stroj      | $\{(\langle M \rangle, w) \mid M \text{ přijme } w\}$ |

### Vztahy mezi typy

Klíčový fakt: **každý regulární jazyk je bezkontextový, každý bezkontextový je kontextový** atd. — třídy jsou vnořené.

**Jak poznat, do které třídy jazyk patří:**

1. Lze ho popsat regexem nebo konečným automatem? → **Typ 3**
2. Vyžaduje párování (závorky, $a^nb^n$)? → pravděpodobně **Typ 2**, ne Typ 3
3. Vyžaduje trojitou nebo vícenásobnou shodu ($a^nb^nc^n$)? → pravděpodobně **Typ 1**, ne Typ 2
4. Nic z výše uvedeného nestačí? → **Typ 0**

**Důkaz, že jazyk nepatří do nižší třídy:**

- Typ 3 → Pumping lemma pro regulární jazyky
- Typ 2 → Pumping lemma pro bezkontextové jazyky (jiné znění)

**Převod gramatiky na automat** (a naopak) — každý typ má odpovídající třídu automatů:

```
Typ 3: Regulární gramatika       ←→  DFA / NFA
Typ 2: Bezkontextová gramatika   ←→  Zásobníkový automat (PDA)
Typ 1: Kontextová gramatika      ←→  Lineárně omezený TM
Typ 0: Frázová gramatika         ←→  Turingův stroj
```

---

## 4. Konečné automaty

### 4.1 DFA — Deterministický konečný automat

**Formální definice:** $\mathcal{A} = (Q, \Sigma, \delta, s, F)$

- $Q$ — konečná neprázdná množina **stavů**
- $\Sigma$ — vstupní abeceda
- $\delta : Q \times \Sigma \to Q$ — **totální** přechodová funkce (pro každý stav a symbol existuje přechod)
- $s \in Q$ — **počáteční stav**
- $F \subseteq Q$ — množina **koncových akceptujících stavů**

**Výpočet:** Pro slovo $w = w[1]\cdots w[n]$ jde automat posloupností stavů $q_0, q_1, \ldots, q_n$, kde $q_0 = s$ a $\delta(q_{i-1}, w[i]) = q_i$. Slovo je **akceptováno**, pokud $q_n \in F$.

**Jazyk:** $\mathcal{L}(\mathcal{A}) = \{w \in \Sigma^* \mid \hat{\delta}(s,w) \in F\}$

**Totálnost je klíčová:** automat se nikdy nezasekne — neznámý vstup vede do chybového (mrtvého) stavu.

### 4.2 NFA — Nedeterministický konečný automat

Stejná pětice $(Q, \Sigma, \delta, s, F)$, ale přechodová funkce je **nedeterministická**: $$\delta : Q \times \Sigma \to 2^Q$$

Pro každý (stav, symbol) může být žádný, jeden nebo více následujících stavů.

**Výpočet:** Strom výpočtů — automat se paralelně větví. Slovo je akceptováno, pokud **alespoň jedna** větev skončí v koncovém stavu.

**Jazyk:** $\mathcal{L}(\mathcal{A}) = \{w \in \Sigma^* \mid \hat{\delta}(s,w) \cap F \neq \emptyset\}$

Pokud $\delta(q,a) = \emptyset$, větev se zasekne — to není chyba, ostatní pokračují. Přechodová funkce **nemusí být totální**.

### 4.3 ε-NFA

Rozšíření NFA: $\delta : Q \times (\Sigma \cup \{\varepsilon\}) \to 2^Q$

$\varepsilon$-přechod = přechod bez čtení symbolu. Jde o „syntaktický cukr" — ε-NFA nepřidává vyjadřovací sílu, ale usnadňuje konstrukci (napojení automatů, Thompson. konstrukce).

**Epsilon-okolí** $D_\varepsilon(q)$ = množina stavů dosažitelných z $q$ jen přes $\varepsilon$-kroky (včetně $q$).

### 4.4 DFA vs. NFA — srovnání

|Vlastnost|DFA|NFA|
|---|---|---|
|Přechodová funkce|$Q \times \Sigma \to Q$ (totální)|$Q \times \Sigma \to 2^Q$|
|Počet následujících stavů|právě 1|0, 1 nebo více|
|Akceptace|skončí v $F$|alespoň 1 větev skončí v $F$|
|Vyjadřovací síla|= NFA|= DFA|
|Počet stavů|až $2^n$ při konverzi z $n$-stavového NFA|typicky menší|
|ε-přechody|✗|✓ (ε-NFA)|

> **Klíčový fakt:** DFA a NFA akceptují přesně stejnou třídu jazyků — regulární jazyky.

---

## 5. Determinizace NFA → DFA

**Podmnožinová konstrukce:** Každý stav DFA odpovídá jedné podmnožině stavů NFA.

**Algoritmus:**

1. Počáteční stav DFA = $\{s_{NFA}\}$
2. Pro každý stav DFA (= množinu $S \subseteq Q_{NFA}$) a každý symbol $a$: $\delta_{DFA}(S, a) = \bigcup_{q \in S} \delta_{NFA}(q, a)$
3. Stav DFA je **koncový** $\Leftrightarrow$ obsahuje alespoň jeden koncový stav NFA
4. Opakuj pro nové stavy, dokud se neobjevují nové

**Maximální počet stavů: $2^n$** — protože stavy DFA jsou podmnožiny $Q_{NFA}$ a potenční množina $n$-prvkové množiny má přesně $2^n$ prvků. V praxi bývá dosažitelných stavů mnohem méně, ale nejhorší případ je skutečně exponenciální (příklad: NFA rozpoznávající slova, jejichž $n$-tý symbol od konce je $1$, má $n+1$ stavů, ale ekvivalentní DFA potřebuje $2^n$ stavů).

**Odstranění ε-kroků** (před podmnožinovou konstrukcí): Pro přechod z $q$ přes $a$ vypočítáme:

1. $\text{Next}_1$ = stavy dosažitelné z $q$ jen po $\varepsilon$-krocích
2. $\text{Next}_2$ = stavy dosažitelné z $\text{Next}_1$ po symbolu $a$
3. $\text{Next}_3$ = stavy dosažitelné z $\text{Next}_2$ jen po $\varepsilon$-krocích → výsledný přechod do množiny stavů

Stav $q$ bude koncový, pokud je z něj po $\varepsilon$-krocích dosažitelný některý původní koncový stav.

Realizace výpočtu tabulkou:

| $\delta_{NEXT}$ | $NEXT_1$ | $NEXT_2$ | $NEXT_3$ |
| --------------- | -------- | -------- | -------- |
| ($q_1$, $a$)    | {...}    | {...}    | {...}    |
| ($q_1$, $b$)    | {...}    | {...}    | {...}    |

**Miniaturní příklad** — NFA s 3 stavy $\{p, q, r\}$, $\Sigma = \{0,1\}$, počáteční $p$, koncový $r$:
**NFA:**

| Stav            | 0           | 1           |
| --------------- | ----------- | ----------- |
| $p$ (počáteční) | $\{q, r\}$  | $\{q\}$     |
| $q$             | $\{r\}$     | $\{q, r\}$  |
| $r$ (koncový)   | $\emptyset$ | $\emptyset$ |
 
**DFA (podmnožinová konstrukce):**
 
| Stav DFA | 0 | 1 | Koncový? |
|---|---|---|---|
| $\{p\}$ (počáteční) | $\{q,r\}$ | $\{q\}$ | ne |
| $\{q,r\}$ | $\{r\}$ | $\{q,r\}$ | **ano** (obsahuje $r$) |
| $\{q\}$ | $\{r\}$ | $\{q,r\}$ | ne |
| $\{r\}$ | $\emptyset$ | $\emptyset$ | **ano** (obsahuje $r$) |
| $\emptyset$ | $\emptyset$ | $\emptyset$ | ne (mrtvý stav) |

---

## 6. Regulární jazyky a jejich reprezentace

**Formální (induktivní) definice:** Třída regulárních jazyků nad abecedou $\Sigma$ je definována rekurzivně:
 
1. $\emptyset$ je regulární jazyk.
2. Pro každé $a \in \Sigma$ je $\{a\}$ regulární jazyk.
3. Je-li $A$ regulární jazyk, pak $A^*$ je regulární jazyk. (Z toho plyne, že $\{\varepsilon\} = \emptyset^*$ je také regulární.)
4. Jsou-li $A$ a $B$ regulární jazyky, pak $A \cup B$ a $A \cdot B$ jsou regulární jazyky.
5. Žádné jiné jazyky nad $\Sigma$ regulární nejsou.

Tato definice říká přesně to samé jako regulární výrazy — je to jen jiný pohled na totéž.
 
**Ekvivalentní reprezentace** — jazyk je regulární právě tehdy, když ho lze popsat některou z těchto forem (všechny jsou navzájem převoditelné):
- DFA nebo NFA
- regulární gramatika (typ 3)
- regulární výraz


### Regulární výrazy

**Kleeneho věta:** Regulární výraz má stejnou vyjadřovací sílu jako konečný automat.

Regulární výraz se skládá z: symbolů $a \in \Sigma$, $\bar\varepsilon$, $\bar\emptyset$, a operací sjednocení $(E+F)$, zřetězení $(E \cdot F)$, iterace $E^*$.

| Výraz (syntaxe)     | Jazyk (sémantika)                     |
| ------------------- | ------------------------------------- |
| $a \in \Sigma$      | $\{a\}$                               |
| $\bar{\varepsilon}$ | $\{\varepsilon\}$                     |
| $\bar{\emptyset}$   | $\emptyset$                           |
| $E + F$             | $\mathcal{L}(E) \cup \mathcal{L}(F)$  |
| $E \cdot F$         | $\mathcal{L}(E) \cdot \mathcal{L}(F)$ |
| $E^*$               | $\mathcal{L}(E)^*$                    |

**Příklady:**

- $b^*ab^*$ — slova nad $\{a,b\}$ s právě jedním $a$
- $(a+b)^*b$ — slova končící $b$
- $(0+1)^*1(0+1)(0+1)$ — slova, jejichž třetí symbol od konce je $1$

---

## 7. Uzávěrové vlastnosti regulárních jazyků

Regulární jazyky jsou uzavřeny na tyto operace — výsledek je vždy opět regulární:

| Operace                    | Jak dokázat                                                                   | Poznámka                  |
| -------------------------- | ----------------------------------------------------------------------------- | ------------------------- |
| Sjednocení $L_1 \cup L_2$  | Produktový automat, $F = (F_1 \times Q_2) \cup (Q_1 \times F_2)$              | nebo ε-NFA                |
| Průnik $L_1 \cap L_2$      | Produktový automat, $F = F_1 \times F_2$                                      |                           |
| Rozdíl $L_1 \setminus L_2$ | Produktový automat, $F = F_1 \times (Q_2 \setminus F_2)$                      | plyne z průniku + doplňku |
| Doplněk $\overline{L}$     | V DFA prohodit $F$ a $Q \setminus F$                                          | DFA musí být totální!     |
| Zřetězení $L_1 \cdot L_2$  | ε-NFA: ε-přechody z konc. stavů $\mathcal{A}_1$ do poč. stavu $\mathcal{A}_2$ |                           |
| Iterace $L^*$              | ε-NFA: ε-smyčka zpět na počáteční stav + ε pro $\varepsilon$                  |                           |
| Reverze $L^R$              | Obrátit směr šipek v NFA, prohodit poč. a konc. stavy                         |                           |

### Produktový automat (paralelní synchronní kompozice)

Klíčový nástroj pro průnik, sjednocení a rozdíl. Formálně:

$$\mathcal{A}_1 \times \mathcal{A}_2 = (Q_1 \times Q_2,\ \Sigma,\ \delta,\ (s_1, s_2),\ F)$$

kde $\delta\bigl((q_1, q_2), a\bigr) = \bigl(\delta_1(q_1, a),\ \delta_2(q_2, a)\bigr)$.

Oba automaty čtou **stejný** vstup **synchronně** — v každém kroku oba přejdou o jeden symbol. Výsledný stav je vždy dvojice aktuálních stavů. Volbou $F$ určujeme operaci:

- Průnik: oba v koncovém → $F_1 \times F_2$
- Sjednocení: alespoň jeden v koncovém → $(F_1 \times Q_2) \cup (Q_1 \times F_2)$
- Rozdíl: první ano, druhý ne → $F_1 \times (Q_2 \setminus F_2)$

**Podmínka:** automaty musí sdílet abecedu $\Sigma$.

**Doplněk:** Pokud máme DFA s totální přechodovou funkcí (u DFA vždy), doplněk sestrojíme prostým prohozením koncových a nekoncových stavů. U NFA to nelze takto přímo — nejprve musíme determinizovat.

**Důsledky uzavřenosti:**

1. Lze stavět složité jazyky z jednoduchých.
2. Lze zjednodušovat důkazy neregulárnosti (průnik regulárního s testovaným).

---

## 8. Převody mezi reprezentacemi


| Z | Na | Metoda |
|---|---|---|
| Regulární gramatika | NFA | Každý neterminál = stav, každé pravidlo = přechod |
| NFA | Regulární gramatika | Každý stav = neterminál, každý přechod = pravidlo |
| NFA / ε-NFA | DFA | Podmnožinová konstrukce (+ odstranění ε-kroků) |
| DFA | Regulární výraz | Eliminace stavů |
| Regulární výraz | ε-NFA | Thompsonova konstrukce |
 
Převody, které nejsou v tabulce přímo, se provedou vícekrokem — např. regulární výraz → DFA = nejprve Thompson (regex → ε-NFA), pak determinizace (ε-NFA → DFA).

### Regulární gramatika → NFA

Pro $G = (N, \Sigma, P, S)$ sestrojíme NFA $\mathcal{A} = (N \cup \{\text{fin}\}, \Sigma, \delta, S, F)$:

- $F = \{\text{fin}\}$ (nebo $\{\text{fin}, S\}$ pokud $S \to \varepsilon \in P$)
- Pravidlo $A \to aB$: přidáme $B$ do $\delta(A, a)$
- Pravidlo $A \to a$: přidáme $\text{fin}$ do $\delta(A, a)$

### NFA → Regulární gramatika (obráceně)

- Neterminály = stavy NFA
- Pravidlo $q \to at$ pro **každý** přechod $t \in \delta(q,a)$ (i když je $t$ koncový, výpočet z něj může pokračovat)
- Je-li $t$ koncový, navíc pravidlo $q \to a$
- Pokud počáteční stav je koncový: přidáme nový $S$ s pravidly $S \to \varepsilon$ a kopií pravidel $s$

### DFA → Regulární výraz (eliminace stavů)

1. Přidáme **start** (ε → původní $s$) a **fin** (ε z každého $f \in F$)
2. Postupně odstraňujeme vnitřní stavy. Při odstranění $q$: pro každou dvojici $(p, r)$ takovou, že $p \xrightarrow{r_1} q \xrightarrow{r_2} r$ (a smyčka $r_q$ na $q$), přidáme hranu $p \xrightarrow{r_1 \cdot r_q^* \cdot r_2} r$
3. Výraz na hraně start → fin je výsledek

**Příklad — 3stavový DFA** (stavy 1, 2, 3; počáteční 1, koncový 3; $\Sigma=\{a,b\}$):

```
Přechodová tabulka:       Diagram:
  Stav | a | b            1 --a--> 2 --b--> 3
  -----+---+---           1 --b--> 1 (smyčka)
    1  | 2 | 1            2 --a--> 2 (smyčka)
    2  | 2 | 3            3 --a--> 2
    3  | 2 | 1            3 --b--> 1
```

Eliminace stavu 2 (smyčka $a$, příchozí z 1 přes $a$ a z 3 přes $a$, odchozí do 3 přes $b$):

- hrana $1 \to 3$: $a \cdot a^* \cdot b = aa^*b$
- hrana $3 \to 3$: $a \cdot a^* \cdot b = aa^*b$

Ze stavu 3 navíc zůstává hrana $3 \to 1$ přes $b$.

Eliminace stavu 1 (smyčka $b$, příchozí ze startu přes $\varepsilon$ a ze 3 přes $b$, odchozí do 3 přes $aa^*b$):

- hrana start $\to 3$: $b^*aa^*b$
- hrana $3 \to 3$: $aa^*b + bb^*aa^*b$

$$\text{Výsledek: } b^*aa^*b\,(aa^*b + bb^*aa^*b)^*$$

Kontrola: automat přijímá právě slova končící na $ab$ a výraz je ekvivalentní s $(a+b)^*ab$.

### Regulární výraz → ε-NFA (Thompsonova konstrukce)

- Atom $a$: $\bigcirc \xrightarrow{a} \bigcirc$
- $E + F$: nový start s ε do startů $E$, $F$; ε z konců $E$, $F$ do nového konce
- $E \cdot F$: ε z konce $E$ na start $F$
- $E^*$: ε-smyčka zpět na start $E$; ε přeskočení pro $\varepsilon$

### Minimalizace DFA

Každý regulární jazyk má **jedinečný minimální DFA**. Minimalizace:

1. Odstraníme nedosažitelné stavy
2. Iterativně rozdělujeme stavy do tříd ekvivalence: začneme rozdělením $F$ vs. $Q \setminus F$
3. V každé iteraci: pokud dva stavy ve stejné třídě mají přechody přes $a$ do různých tříd, rozdělíme třídu
4. Opakujeme dokud se rozklad nemění; každá třída = jeden stav min. DFA

**Kanonizace:** stavy přejmenujeme BFS pořadím od počátečního stavu. Výsledný kanonický DFA je **jedinečný** → test ekvivalence dvou DFA = test identity jejich kanonických forem.

---

## 9. Pumping lemma (Lemma o vkládání)

Nástroj pro **důkaz neregulárnosti** jazyka.

**Intuice:** DFA má $n$ stavů — při zpracování slova delšího než $n$ musí nutně projít jedním stavem dvakrát, tedy projít cyklem. Část slova v tomto cyklu lze libovolně opakovat a automat ji stále akceptuje.

**Formální znění:**

> Nechť $L$ je regulární. Pak existuje $n \geq 1$ (pumping konstanta) taková, že pro každé $w \in L$ s $|w| \geq n$ existuje rozklad $w = xyz$, kde:
> 
> 1. $|xy| \leq n$
> 2. $|y| \geq 1$
> 3. $\forall k \geq 0: xy^kz \in L$

**Postup důkazu neregulárnosti** (sporem):

1. Předpokládej, že $L$ je regulární → existuje $n$
2. **Ty** si zvol $w \in L$ s $|w| \geq n$ (strategicky!)
3. Pro **libovolný** rozklad $w = xyz$ splňující (1) a (2) najdi $k$, že $xy^kz \notin L$
4. Spor → $L$ není regulární

> ⚠️ Asymetrie: **ty** volíš $w$, ale protivník volí rozklad $xyz$ — musíš vyvrátit každý možný rozklad. ⚠️ Pumping lemma je pouze **nutná** podmínka — nelze ho použít k důkazu regulárnosti.

**Příklad:** $L = \{a^nb^n \mid n \geq 0\}$ není regulární.

Zvolme $w = a^nb^n$, $|w| = 2n \geq n$. Libovolný rozklad s $|xy| \leq n$ dá $y = a^j$ ($j \geq 1$), protože $xy$ leží celé v $a^n$. Pro $k=0$: $xy^0z = a^{n-j}b^n \notin L$ (různé počty $a$ a $b$). Spor. $\square$

---

## 10. Příklad — automat pro lichý počet $a$

> Typická zkoušková úloha: _„Nakreslete DFA rozpoznávající slova s lichým počtem výskytů $a$."_

**Intuice:** Stačí sledovat paritu — 2 stavy.

$$\mathcal{A} = (\{q_0, q_1\},\ \{a,b\},\ \delta,\ q_0,\ \{q_1\})$$

|Stav|$a$|$b$|Význam|
|---|---|---|---|
|$q_0$|$q_1$|$q_0$|sudý počet $a$ (počáteční)|
|$q_1$|$q_0$|$q_1$|lichý počet $a$ (**koncový**)|

```
          b              b
       ┌──┴──┐        ┌──┴──┐
 ─────>( q0  )───a──>((q1  ))
       └─────┘<──a───└─────┘
```

**Ověření:** $bab$: $q_0 \xrightarrow{b} q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_1 \in F$ ✓ (1 výskyt $a$)

**Odpovídající regulární výraz:** $b^*(ab^*ab^*)^*ab^*$

---

## Extra

### Myhill-Nerodova věta

Alternativní (silnější) nástroj pro důkaz neregulárnosti.

Definujeme relaci $\sim_L$ na $\Sigma^*$: $u \sim_L v \Leftrightarrow \forall z: (uz \in L \Leftrightarrow vz \in L)$.

> **Věta:** $L$ je regulární $\Leftrightarrow$ $\sim_L$ má konečný počet tříd ekvivalence.

Navíc: počet tříd = počet stavů minimálního DFA.

**Výhoda oproti pumping lemmatu:** je to ekvivalentní podmínka — zachytí i jazyky, kde pumping lemma nestačí.

**Příklad:** $\{a^nb^n\}$ — pro každé $m \neq n$ jsou $a^m$ a $a^n$ v různých třídách (liší je $z = b^n$ resp. $b^m$) → tříd je nekonečně → jazyk není regulární.

### Přehled ekvivalentních reprezentací regulárních jazyků

|Reprezentace|Definuje jazyk pomocí...|
|---|---|
|DFA|totální přechodová funkce, stavová paměť|
|NFA|nedeterministické větve výpočtu|
|ε-NFA|NFA s přechody zadarmo|
|Regulární gramatika|přepisovací pravidla (pravolineární nebo levolineární)|
|Regulární výraz|algebraický popis pomocí $+$, $\cdot$, ${}^*$|

Všechny jsou navzájem převoditelné. DFA ↔ NFA ↔ ε-NFA ↔ gramatika ↔ regex.

### Záludnosti u zkoušky

- **Doplněk NFA** nelze sestrojit pouhým prohozením stavů — nejprve je nutné NFA determinizovat.
- **$\varepsilon$ v $L^*$:** $\varepsilon \in L^*$ vždy (protože $L^0 = \{\varepsilon\}$), ale $\varepsilon \in L^+$ jen pokud $\varepsilon \in L$.
- **Počet stavů při determinizaci:** $2^n$ v nejhorším případě, ale typicky méně (většina podmnožin není dosažitelná).
- **Pumping lemma ≠ důkaz regulárnosti:** existují neregulární jazyky, které pumping lemma splňují.
- **Nesmíme kombinovat** pravolineární a levolineární pravidla v jedné gramatice.