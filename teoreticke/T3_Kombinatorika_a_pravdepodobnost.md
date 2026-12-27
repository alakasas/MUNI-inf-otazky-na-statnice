# T3 — Kombinatorika a pravděpodobnost

> **Zadání:** Elementární kombinatorika (kombinace, permutace, variace), řešení jednoduchých kombinatorických úloh. Pravděpodobnost, podmíněná pravděpodobnost (Bayesova věta). *(IB000, MB153)*

> **Nutné minimum** *(odhad podle zadání otázky, ne podle celého předmětu)*
> - šest vzorců (permutace, variace, kombinace, s opakováním i bez) a umět poznat, který použít
> - vyřešit jednoduchou úlohu včetně obratu „aspoň jeden = doplněk"
> - klasická pravděpodobnost, podmíněná pravděpodobnost, nezávislost
> - odvodit Bayesovu větu a spočítat příklad s testem na nemoc
>
> Vytvořující funkce, rekurence a Catalanova čísla z MB154 v zadání nejsou.

---

## 1. Základní pravidla počítání

**Kombinatorika** odpovídá na otázku *„kolika způsoby?"* — počítá prvky konečných množin, aniž bychom je museli vypisovat.

| Pravidlo | Kdy | Výpočet |
|---|---|---|
| **Součtu** | Možnosti se navzájem vylučují („buď, nebo") | $\lvert A \cup B\rvert = \lvert A\rvert + \lvert B\rvert$ pro disjunktní $A, B$ |
| **Součinu** | Volby jsou na sobě nezávislé („a zároveň") | $\lvert A \times B\rvert = \lvert A\rvert \cdot \lvert B\rvert$ |
| **Doplňku** | Snáze se počítá opak | $\lvert A\rvert = \lvert\Omega\rvert - \lvert\overline{A}\rvert$ |

**Příklad (součin):** 3 trička a 4 kalhoty → $3 \cdot 4 = 12$ kombinací oblečení.

**Příklad (doplněk):** Kolik 4místných PINů obsahuje aspoň jednu nulu? Všech je $10^4$, bez nuly $9^4$ → $10000 - 6561 = 3439$.

> ⚠️ Slovo **„aspoň"** v zadání je téměř vždy signál pro doplněk.

---

## 2. Permutace, variace, kombinace

Tři otázky, které rozhodnou o vzorci:
1. **Vybírám všechny prvky, nebo jen část?** Všechny → permutace.
2. **Záleží na pořadí?** Ano → variace. Ne → kombinace.
3. **Mohou se prvky opakovat?** Určí variantu vzorce.

| | Bez opakování | S opakováním |
|---|---|---|
| **Permutace** (pořadí všech prvků) | $n!$ | $\dfrac{n!}{k_1! \cdots k_m!}$ |
| **Variace** (uspořádaná $k$-tice) | $\dfrac{n!}{(n-k)!}$ | $n^k$ |
| **Kombinace** (neuspořádaná $k$-tice) | $\dbinom{n}{k} = \dfrac{n!}{k!\,(n-k)!}$ | $\dbinom{n+k-1}{k}$ |

### Odkud vzorce plynou

**Permutace:** na 1. místo $n$ možností, na 2. zbývá $n-1$, … → $n \cdot (n-1) \cdots 1 = n!$.

**Permutace s opakováním:** z $n!$ pořadí jsou nerozlišitelná ta, která se liší jen prohozením stejných prvků → dělíme $k_i!$ pro každou skupinu.

**Variace:** stejná úvaha jako u permutace, ale skončíme po $k$ krocích: $n(n-1)\cdots(n-k+1)$.

**Kombinace:** je to variace, u které zapomeneme pořadí. Každá $k$-prvková množina byla ve variacích započítána $k!$krát → dělíme $k!$.

**Kombinace s opakováním (tyčky a kuličky):** vybíráme $k$ kusů z $n$ druhů. Zakreslíme $k$ kuliček a $n-1$ přepážek mezi druhy, vybíráme pozice kuliček mezi $n+k-1$ místy:

```
Druhy: vanilka | čokoláda | jahoda      (n = 3, k = 4 kopečky)
  ●●|●|●   = 2× vanilka, 1× čokoláda, 1× jahoda
  |●●●●|   = 4× čokoláda
Počet: C(3+4−1, 4) = C(6,4) = 15
```

### Příklady na všech šest typů

| Úloha | Typ | Výsledek |
|---|---|---|
| Pořadí 5 lidí ve frontě | permutace | $5! = 120$ |
| Přesmyčky slova BANANA | permutace s opak. ($3\times$A, $2\times$N, $1\times$B) | $\frac{6!}{3!\,2!\,1!} = 60$ |
| Medaile (zlato, stříbro, bronz) mezi 10 běžců | variace | $10\cdot 9\cdot 8 = 720$ |
| Hesla délky 4 z 26 písmen | variace s opak. | $26^4 = 456\,976$ |
| Trojčlenný výbor z 10 lidí | kombinace | $\binom{10}{3} = 120$ |
| 4 kopečky zmrzliny ze 3 druhů | kombinace s opak. | $\binom{6}{4} = 15$ |

---

## 3. Kombinační čísla

**Vlastnosti:**
- **Symetrie:** $\binom{n}{k} = \binom{n}{n-k}$ — vybrat $k$ prvků je totéž jako vybrat $n-k$, které vynechám.
- **Pascalovo pravidlo:** $\binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}$ — zvolený prvek ve výběru buď je, nebo není.
- $\sum_{k=0}^{n}\binom{n}{k} = 2^n$ — počet všech podmnožin $n$-prvkové množiny.

```
Pascalův trojúhelník:
        1
       1 1
      1 2 1
     1 3 3 1
    1 4 6 4 1     ← řádek n = 4: C(4,0) … C(4,4)
```

**Binomická věta:**
$$(a+b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^k$$

**Příklad:** $(x+2)^3 = x^3 + 3\cdot 2x^2 + 3\cdot 4x + 8 = x^3 + 6x^2 + 12x + 8$.

---

## 4. Princip inkluze a exkluze

Když se množiny překrývají, prostý součet započítá průnik vícekrát:

$$|A \cup B| = |A| + |B| - |A \cap B|$$
$$|A \cup B \cup C| = |A|+|B|+|C| - |A\cap B| - |A\cap C| - |B\cap C| + |A\cap B\cap C|$$

**Příklad:** Kolik čísel od 1 do 100 je dělitelných 2 nebo 3?
$\lfloor 100/2\rfloor + \lfloor 100/3\rfloor - \lfloor 100/6\rfloor = 50 + 33 - 16 = 67$.

---

## 5. Řešené kombinatorické úlohy

**1. Výbor s podmínkou.** Ze 6 mužů a 4 žen vybíráme čtyřčlenný výbor s aspoň jednou ženou.
Všechny: $\binom{10}{4} = 210$, bez žen: $\binom{6}{4} = 15$ → $210 - 15 = 195$.

**2. Lidé vedle sebe.** 5 lidí v řadě, Alice a Bob musí sedět vedle sebe.
Dvojici slepíme do jednoho „bloku" → 4 objekty, $4!$ pořadí, uvnitř bloku 2 pořadí: $4! \cdot 2 = 48$.

**3. Kruhový stůl.** 6 lidí kolem kulatého stolu (otočení nerozlišujeme): $\frac{6!}{6} = 5! = 120$.

**4. Cesty v mřížce.** Z levého dolního do pravého horního rohu mřížky $4 \times 3$ jen kroky doprava a nahoru. Každá cesta má 7 kroků, z toho 3 nahoru: $\binom{7}{3} = 35$.

**5. Rozdělení stejných předmětů.** 10 stejných bonbonů mezi 3 děti = počet řešení $x_1+x_2+x_3 = 10$ v $\mathbb{N}_0$: $\binom{12}{2} = 66$. Má-li každé dostat aspoň jeden, rozdáme po jednom předem a dělíme zbylých 7: $\binom{9}{2} = 36$.

**6. Poker.** Kolik pětic karet z 52 obsahuje právě dvě esa? $\binom{4}{2}\cdot\binom{48}{3} = 6 \cdot 17\,296 = 103\,776$.

---

## 6. Pravděpodobnost

### Pravděpodobnostní prostor

Trojice $(\Omega, \mathcal{A}, P)$:
- $\Omega$ — **základní prostor**, množina všech možných výsledků (elementárních jevů)
- $\mathcal{A}$ — **jevové pole**, systém podmnožin $\Omega$, kterým přiřazujeme pravděpodobnost ($\sigma$-algebra; u konečného $\Omega$ obvykle všechny podmnožiny)
- $P: \mathcal{A} \to [0,1]$ — **pravděpodobnostní míra**

**Jev** je podmnožina $A \subseteq \Omega$. Nastane, pokud výsledek pokusu patří do $A$.

**Kolmogorovovy axiomy:**
1. $P(A) \geq 0$
2. $P(\Omega) = 1$
3. Pro po dvou neslučitelné (disjunktní) jevy: $P\left(\bigcup_i A_i\right) = \sum_i P(A_i)$

### Klasická pravděpodobnost

Pokud je $\Omega$ konečná a všechny výsledky jsou **stejně pravděpodobné**:
$$P(A) = \frac{|A|}{|\Omega|} = \frac{\text{počet příznivých výsledků}}{\text{počet všech výsledků}}$$

**Zde se napojuje kombinatorika** — slouží ke spočítání čitatele i jmenovatele.

**Příklad:** Součet 7 na dvou kostkách: příznivé dvojice $(1,6),(2,5),\ldots,(6,1)$ je 6 z 36 → $P = \frac{1}{6}$.

> ⚠️ Podmínka stejné pravděpodobnosti je zásadní. Součtů na dvou kostkách je 11 (2 až 12), ale nejsou stejně pravděpodobné, proto $P(\text{součet }7) \neq \frac{1}{11}$. Za elementární jevy bereme uspořádané dvojice.

### Počítání s pravděpodobností

| Pravidlo | Vzorec |
|---|---|
| Doplněk | $P(\overline{A}) = 1 - P(A)$ |
| Sjednocení | $P(A\cup B) = P(A) + P(B) - P(A\cap B)$ |
| Rozdíl | $P(A \setminus B) = P(A) - P(A \cap B)$ |
| Monotonie | $A \subseteq B \Rightarrow P(A) \leq P(B)$ |

**Příklad (doplněk):** Aspoň jedna šestka ve 4 hodech: $1 - \left(\frac{5}{6}\right)^4 \approx 0{,}518$.

---

## 7. Podmíněná pravděpodobnost

**Definice:** pravděpodobnost $A$, když víme, že nastal $B$ (pro $P(B) > 0$):
$$P(A \mid B) = \frac{P(A \cap B)}{P(B)}$$

**Intuice:** informace „nastal $B$" zmenší svět z $\Omega$ na $B$. Ptáme se, jakou část tohoto menšího světa zabírá $A$.

**Příklad:** Hod kostkou, $A$ = padla šestka, $B$ = padlo sudé číslo.
$P(A\mid B) = \frac{1/6}{1/2} = \frac{1}{3}$ (ze tří sudých čísel je jedno šestka).

**Řetězové pravidlo (věta o násobení):**
$$P(A\cap B) = P(A \mid B)\cdot P(B), \qquad P(A\cap B\cap C) = P(A)\cdot P(B\mid A)\cdot P(C\mid A\cap B)$$

**Příklad:** Dvě esa po sobě bez vracení: $\frac{4}{52}\cdot\frac{3}{51} = \frac{1}{221} \approx 0{,}0045$.

### Nezávislost jevů

$A$ a $B$ jsou **nezávislé**, pokud $P(A\cap B) = P(A)\cdot P(B)$. Ekvivalentně (pro $P(B)>0$) $P(A\mid B) = P(A)$ — informace o $B$ nic nemění.

> ⚠️ **Nezávislé ≠ neslučitelné.** Neslučitelné jevy ($A\cap B=\emptyset$) s nenulovou pravděpodobností jsou naopak **závislé**: nastal-li jeden, druhý určitě nenastal.

> ⚠️ **Nezávislost po dvou nestačí** k nezávislosti celé skupiny. Dva hody mincí, $A$ = první je líc, $B$ = druhý je líc, $C$ = oba hody stejné: každá dvojice je nezávislá, ale $P(A\cap B\cap C) = \frac14 \neq \frac18$.

---

## 8. Úplná pravděpodobnost a Bayesova věta

### Věta o úplné pravděpodobnosti

Tvoří-li $H_1,\ldots,H_n$ **úplný systém jevů** (navzájem disjunktní, sjednocení je $\Omega$, $P(H_i)>0$):
$$P(A) = \sum_{i=1}^n P(A\mid H_i)\cdot P(H_i)$$

**Intuice:** rozdělím svět na případy a udělám vážený průměr přes ně.

### Bayesova věta

$$P(H_i\mid A) = \frac{P(A\mid H_i)\cdot P(H_i)}{\sum_{j} P(A\mid H_j)\cdot P(H_j)}$$

| Člen | Název | Význam |
|---|---|---|
| $P(H)$ | **apriorní** pravděpodobnost | co jsme věděli před pozorováním |
| $P(A\mid H)$ | **věrohodnost** | jak dobře hypotéza vysvětluje pozorování |
| $P(H\mid A)$ | **aposteriorní** pravděpodobnost | aktualizovaný názor po pozorování |

**K čemu slouží:** *obrací* směr podmínky. Známe $P(\text{důsledek}\mid\text{příčina})$, zajímá nás $P(\text{příčina}\mid\text{důsledek})$.

**Odvození (umět na tabuli):** $P(A\cap H) = P(A\mid H)P(H) = P(H\mid A)P(A)$, vydělíme $P(A)$ a jmenovatel rozepíšeme úplnou pravděpodobností.

### Příklad 1 — diagnostický test

Nemoc má 1 % populace. Test zachytí 99 % nemocných, ale u 5 % zdravých vyjde falešně pozitivní. Test vyšel pozitivní, jaká je pravděpodobnost nemoci?

$$P(N\mid +) = \frac{0{,}99\cdot 0{,}01}{0{,}99\cdot 0{,}01 + 0{,}05\cdot 0{,}99} = \frac{0{,}0099}{0{,}0594} = \frac16 \approx 16{,}7\ \%$$

**Totéž na 10 000 lidech:**
```
10 000 lidí
├── 100 nemocných  → 99 pozitivních
└── 9 900 zdravých → 495 falešně pozitivních
P(nemocný | pozitivní) = 99 / (99 + 495) = 99/594 = 1/6
```

> ⚠️ Výsledek je malý proto, že nemoc je vzácná: zdravých je tolik, že i malé procento falešných poplachů převáží. Ignorování apriorní pravděpodobnosti se nazývá **base rate fallacy**.

### Příklad 2 — tři stroje

Stroje A, B, C vyrábějí 50 %, 30 % a 20 % produkce se zmetkovostí 1 %, 2 % a 5 %.

- Úplná pravděpodobnost: $P(Z) = 0{,}5\cdot0{,}01 + 0{,}3\cdot0{,}02 + 0{,}2\cdot0{,}05 = 0{,}021$
- Bayes: $P(C\mid Z) = \frac{0{,}2\cdot0{,}05}{0{,}021} = \frac{0{,}010}{0{,}021} \approx 0{,}476$

Stroj C vyrábí jen pětinu kusů, ale zodpovídá za téměř polovinu zmetků.

**Využití Bayese v informatice:** spamové filtry (naivní Bayesovský klasifikátor, viz T15), diagnostika, bayesovské sítě (viz T18).

---

## Extra

### Montyho Hallův problém

Tři dveře, za jedněmi výhra. Vyberu si, moderátor (který ví, kde výhra je) otevře jiné prázdné dveře a nabídne změnu. **Vyplatí se změnit:** původní volba byla správná s pravděpodobností $\frac13$, takže výhra je za druhými dveřmi s pravděpodobností $\frac23$. Klíčové je, že moderátor neotvírá náhodně.

### Narozeninový paradox

Pravděpodobnost, že mezi $n$ lidmi mají aspoň dva narozeniny ve stejný den: $1 - \frac{365\cdot364\cdots(365-n+1)}{365^n}$. Pro $n = 23$ je to už $\approx 50{,}7\ \%$. Na stejném principu stojí **birthday attack** na hashovací funkce (viz P10): kolizi $n$-bitového hashe čekáme po $\approx 2^{n/2}$ pokusech.

### Dirichletův (přihrádkový) princip

Rozdělíme-li $n+1$ předmětů do $n$ přihrádek, v některé jsou aspoň dva. Příklad: mezi 13 lidmi jsou dva narození ve stejném měsíci.

### Geometrická pravděpodobnost

Pro nekonečné $\Omega$ s rovnoměrným rozložením místo počtů porovnáváme délky, obsahy či objemy: $P(A) = \frac{\text{obsah}(A)}{\text{obsah}(\Omega)}$. Příklad: bod náhodně zvolený ve čtverci o straně 2 padne do vepsaného kruhu s pravděpodobností $\frac{\pi}{4}$ (základ odhadu $\pi$ metodou Monte Carlo).

### Počet zobrazení mezi konečnými množinami

Pro $|A| = k$, $|B| = n$: všech funkcí $A\to B$ je $n^k$, injektivních $\frac{n!}{(n-k)!}$ (pro $k\le n$), bijekcí $n!$ (pro $k=n$), podmnožin množiny $A$ je $2^k$, relací na $A$ je $2^{k^2}$.
