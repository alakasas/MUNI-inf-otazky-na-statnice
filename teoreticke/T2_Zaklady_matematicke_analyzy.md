# T2 — Základy matematické analýzy

> **Zadání:** Relace a zobrazení, vlastnosti reálných funkcí, spojité funkce a limity, derivace, neurčitý a určitý integrál, geometrický význam. Diferenciální počet. Nekonečné řady. *(IB000, MB152)*

---

## 1. Relace a zobrazení

**Relace** mezi množinami $A_1, \ldots, A_k$ je libovolná podmnožina jejich kartézského součinu:
$$R \subseteq A_1 \times A_2 \times \cdots \times A_k$$
Speciálně: **binární relace** mezi množinami $A$ a $B$ je podmnožina $A \times B$ (uspořádané dvojice). $A$ a $B$ mohou být různé množiny — např. relace "je studentem na" mezi lidmi a univerzitami. Pokud $A = B = M$, hovoříme o binární relaci **na množině $M$** — teprve tehdy dávají smysl vlastnosti jako reflexivita nebo symetrie.
 
### Vlastnosti binární relace na množině $M$
 
- **Reflexivní:** $\forall x \in M: (x, x) \in R$ — každý prvek je v relaci sám se sebou
- **Symetrická:** $(x, y) \in R \Rightarrow (y, x) \in R$ — relace funguje oběma směry
- **Antisymetrická:** $(x,y) \in R \land (y,x) \in R \Rightarrow x = y$ — obousměrná relace implikuje totožnost
- **Tranzitivní:** $(x,y) \in R \land (y,z) \in R \Rightarrow (x,z) \in R$ — přes mezičlánek

**Ekvivalence** = reflexivní + symetrická + tranzitivní. Ekvivalence rozloží množinu na **třídy ekvivalence** — disjunktní podmnožiny, kde každé dva prvky jsou navzájem v relaci.
 
**Příklad ekvivalence — dosažitelnost v neorientovaném grafu:** Definujeme relaci $u \sim v \iff$ mezi vrcholy $u$ a $v$ existuje cesta. Tato relace je:
- *reflexivní* — z $u$ do $u$ vede cesta délky 0
- *symetrická* — cesta z $u$ do $v$ existuje $\Rightarrow$ existuje i z $v$ do $u$ (hrany jsou neorientované)
- *tranzitivní* — cesta $u \to v$ a cesta $v \to w$ lze spojit v cestu $u \to w$

Třídy ekvivalence této relace jsou přesně **komponenty souvislosti** grafu.
 
**Uspořádání** = reflexivní + antisymetrická + tranzitivní. Příklad: $\leq$ na $\mathbb{R}$.

### Zobrazení

**Zobrazení** $f: X \to Y$ je speciální případ binární relace — každému $x \in X$ přiřazuje **právě jeden** $y \in Y$ (u *parciálního* zobrazení nejvýše jeden). Obecná relace tuto podmínku jednoznačnosti mít nemusí.

Na číselných množinách říkáme zobrazení **funkce**.

**Vlastnosti zobrazení**

- **Injektivní (prosté):** každý prvek $Y$ má nejvýše jeden vzor — $f(x_1) = f(x_2) \Rightarrow x_1 = x_2$
- **Surjektivní:** každý prvek $Y$ má alespoň jeden vzor, tedy $H(f)=Y$ — $\forall y \in Y\ \exists x: f(x) = y$
- **Bijektivní:** injektivní + surjektivní (každý prvek $Y$ má právě jeden vzor)

**Totální** funkce je definována pro každý prvek $X$, tedy $D(f)=X$; **parciální** nemusí být.

**Inverzní funkce** $f^{-1}$ existuje právě tehdy, když je $f$ injektivní. Prohazuje $D(f)$ a $H(f)$; její graf je souměrný s grafem $f$ podle přímky $y = x$.

---

## 2. Vlastnosti reálných funkcí

Každou funkci popisují: **definiční obor** $D(f)$ (přípustné vstupy), **obor hodnot** $H(f)$ (možné výstupy), průsečíky s osami, body nespojitosti.

| Vlastnost | Definice | Geometricky |
|-----------|----------|-------------|
| **Sudá** | $f(-x) = f(x)$ | souměrná podle osy $y$ |
| **Lichá** | $f(-x) = -f(x)$ | souměrná podle počátku |
| **Periodická** | $f(x+p) = f(x)$ | opakuje se s periodou $p$ |
| **Omezená shora** | $\exists A: f(x) \leq A\ \forall x \in D(f)$ | graf má strop |
| **Omezená zdola** | $\exists A: f(x) \geq A\ \forall x \in D(f)$ | graf má podlahu |

### Monotonie a extrémy

Funkce je **rostoucí** tam, kde $f'(x) > 0$, **klesající** kde $f'(x) < 0$. Body kde $f'(x) = 0$ jsou **stacionární** — dělí rostoucí/klesající úseky.

V stacionárním bodě $x_0$:
- $f''(x_0) < 0$ → **lokální maximum**
- $f''(x_0) > 0$ → **lokální minimum**
- $f''(x_0) = 0$ → neprůkazné

### Konvexnost, konkávnost, inflexní body

- $f''(x) > 0$ → **konvexní** (prohnutá nahoru, "miska")
- $f''(x) < 0$ → **konkávní** (prohnutá dolů, "kopec")
- **Inflexní bod:** místo kde se mění konvexnost na konkávnost (nebo obráceně); nutná podmínka: $f''(x_0) = 0$ (pokud $f''(x_0)$ existuje)

### Asymptoty

- **Svislá** $x = a$: $\lim_{x \to a^\pm} f(x) = \pm\infty$
- **Vodorovná** $y = c$: $\lim_{x \to \pm\infty} f(x) = c$
- **Šikmá** $y = ax + b$: $a = \lim_{x \to \pm\infty} \frac{f(x)}{x}$, pak $b = \lim_{x \to \pm\infty}(f(x) - ax)$

**Příklad:** $f(x) = \frac{x^2}{x-1}$ — svislá $x=1$, šikmá $y = x+1$.

---

## 3. Limity

**Intuice:** limita $L$ funkce $f$ v bodě $x_0$ — hodnota, ke které se $f(x)$ libovolně přibližuje, když $x \to x_0$.

**Formální definice ($\varepsilon$-$\delta$):**
$$\lim_{x \to x_0} f(x) = L \quad \stackrel{\text{def}}{\iff} \quad \forall \varepsilon > 0\ \exists \delta > 0\ \forall x \in D_f: 0 < |x - x_0| < \delta \implies |f(x) - L| < \varepsilon$$
$\varepsilon$ - tolerance na výstupu (jak blízko k $L$ chceme, aby $f(x)$ bylo)
$\delta$ - tolerance na vstupu (jak blízko k $x_0$​ musíme $x$ vzít, aby to fungovalo)
$0 < |x - x_0| < \delta$ - $x$ leží v prstencovém/ryzím okolí bodu $x_0$ (okolí bez samotného $x_0$)

> Pro **libovolně malou** toleranci výstupu $\varepsilon$ dokážu najít toleranci vstupu $\delta$ takovou, že: kdykoli je $x$ do vzdálenosti $\delta$ od $x_0$ (ale $x \neq x_0$), je $f(x)$ do vzdálenosti $\varepsilon$ od $L$.

Geometricky: pro libovolně úzký vodorovný pás šířky $2\varepsilon$ kolem $L$ existuje okolí $\delta$ bodu $x_0$, z něhož $f(x)$ pro všechna $x$ budou uvnitř tohoto pásu.

Limita existuje $\iff$ obě jednostranné limity existují a rovnají se:
$$\lim_{x \to x_0} f(x) = L \iff \lim_{x \to x_0^+} f(x) = \lim_{x \to x_0^-} f(x) = L$$

### Neurčité výrazy a jak je řešit

| Tvar                          | Postup                                |
| ----------------------------- | ------------------------------------- |
| $0/0$, $\infty/\infty$        | l'Hospital                            |
| $\infty - \infty$             | převést na zlomek                     |
| $0^0$, $1^\infty$, $\infty^0$ | přepsat přes $e^{\ln}$                |
| $0 \cdot \infty$              | přepsat na $0/0$ nebo $\infty/\infty$ |

**l'Hospitalovo pravidlo** (pro $0/0$ nebo $\infty/\infty$):
$$\lim_{x \to a} \frac{f(x)}{g(x)} = \lim_{x \to a} \frac{f'(x)}{g'(x)}$$
(pokud limita vpravo existuje)

**Úprava přes $e^{\ln}$** — pro tvary $f(x)^{g(x)}$:
$$\lim_{x \to a} f(x)^{g(x)} = e^{\lim_{x \to a}\, g(x) \cdot \ln f(x)}$$
Exponent pak má tvar $0 \cdot \infty$, který převedeme na $0/0$ nebo $\infty/\infty$ a použijeme l'Hospital.

**Příklad** ($0^0$): $\lim_{x \to 0^+} x^x = e^{\lim_{x\to 0^+} x \ln x} = e^{\lim_{x\to 0^+} \frac{\ln x}{1/x}} \stackrel{\text{l'H}}{=} e^{\lim_{x\to 0^+}(-x)} = e^0 = 1$

**Příklad** ($1^\infty$): $\lim_{x \to \infty}\!\left(1+\tfrac{1}{x}\right)^x = e^{\lim_{x\to\infty} x\ln(1+1/x)} \stackrel{\text{l'H}}{=} e^1 = e$

### Základní limitní vzorce

$$\lim_{x \to 0} \frac{\sin x}{x} = 1, \qquad \lim_{x \to 0} \frac{e^x-1}{x} = 1, \qquad \lim_{x \to 0} \frac{\ln(1+x)}{x} = 1, \qquad \lim_{n\to\infty}\!\left(1+\tfrac{1}{n}\right)^n = e$$

---

## 4. Spojitost

**Definice:** $f$ je spojitá v $x_0$, pokud:
$$\lim_{x \to x_0} f(x) = f(x_0)$$
(limita existuje, funkce je v bodě definována, a obě hodnoty se rovnají)

**Geometrický význam:** spojitou funkci lze na daném intervalu nakreslit jedním tahem bez zvednutí tužky — graf nemá díry, skoky ani svislé asymptoty.
### Typy nespojitosti

**Odstranitelná nespojitost:** obě jednostranné limity existují a jsou si rovny, ale funkční hodnota se liší nebo není definována — lze "opravit" dodefinováním.

**Nespojitost 1. druhu (skok):** obě jednostranné limity existují jako vlastní čísla, ale jsou různé: $\lim_{x\to a^+} f(x) \neq \lim_{x \to a^-} f(x)$.

**Nespojitost 2. druhu:** alespoň jedna jednostranná limita je nevlastní ($\pm\infty$) nebo neexistuje.

---

## 5. Derivace

**Intuice:** směrnice tečny ke grafu — jak rychle funkce roste nebo klesá v daném bodě.

**Definice:**
$$f'(x_0) = \lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0}$$

> Má-li funkce v bodě derivaci, je tam i **spojitá** (opačně neplatí — příklad: $f(x) = |x|$ v $x=0$).

**Geometrický význam:** $f'(x_0)$ je směrnice tečny v bodě $x_0$. Rovnice tečny:
$$y = f(x_0) + f'(x_0)\cdot(x - x_0)$$

**Příklad:** $f(x) = x^2$, $x_0 = 2$: $f'(2) = 4$, tečna: $y = 4 + 4(x-2) = 4x - 4$.

**Fyzikální příklad:** rychlost $=$ derivace dráhy, zrychlení $=$ derivace rychlosti.

### Základní pravidla derivování

| Funkce      | Derivace         | Poznámka              |
| ----------- | ---------------- | --------------------- |
| $c$         | $0$              | konstanta             |
| $x^n$       | $nx^{n-1}$       |                       |
| $e^x$       | $e^x$            |                       |
| $\ln x$     | $1/x$            | $x > 0$               |
| $\sin x$    | $\cos x$         |                       |
| $\cos x$    | $-\sin x$        |                       |
| $\tan x$    | $1/\cos^2 x$     | $x \neq \pi/2 + k\pi$ |

**Kombinace:**
- $(f \pm g)' = f' \pm g'$
- $(f \cdot g)' = f'g + fg'$
- $(f/g)' = (f'g - fg')/g^2$
- $(f(g(x)))' = f'(g(x)) \cdot g'(x)$ — **řetězové pravidlo**

**Příklad (řetězové pravidlo):** $(\sin(x^2))' = \cos(x^2) \cdot 2x$

**Příklad (podíl):** $\left(\dfrac{x^2+1}{x^2-1}\right)' = \dfrac{2x(x^2-1) - (x^2+1)\cdot 2x}{(x^2-1)^2} = \dfrac{-4x}{(x^2-1)^2}$

### Parciální derivace
Je-li $f$ funkcí více proměnných, parciální derivace $\partial f/\partial x$ derivuje jen podle $x$, ostatní proměnné považuje za konstanty. Příklad: $f(x,y) = x^2 y + y^3 \Rightarrow \partial f/\partial x = 2xy$.

**Gradient** $\nabla f = \left(\frac{\partial f}{\partial x}, \frac{\partial f}{\partial y}\right)$ je vektor parciálních derivací, ukazuje směr nejrychlejšího růstu funkce. V lokálním extrému diferencovatelné funkce je $\nabla f = \mathbf{0}$ (nutná podmínka). Využití: gradientní sestup, viz T16.

---

## 6. Integrální počet

### Neurčitý integrál

**Definice:** neurčitý integrál $\int f(x)\,\mathrm{d}x$ je množina všech **primitivních funkcí** $F$, kde $F'(x) = f(x)$:
$$\int f(x)\,\mathrm{d}x = F(x) + C$$
Integrál je **inverzní operace k derivaci**. Výsledek je třída funkcí lišící se o konstantu $C$.

**Geometrický význam:** primitivní funkce $F(x)$ vyjadřuje "nakumulovanou plochu" pod grafem $f$ od libovolně zvoleného počátku — konkrétní počátek určuje konstanta $C$. Různé hodnoty $C$ posouvají graf $F$ svisle, aniž by měnily jeho tvar.
### Určitý integrál a Newton-Leibnizova věta

**Geometrický význam:** určitý integrál $\int_a^b f(x)\,\mathrm{d}x$ je **orientovaná plocha** mezi grafem $f$ a osou $x$ na intervalu $[a,b]$. Plocha nad osou $x$ je kladná, pod osou $x$ záporná.

```
  y
  |   ++++        ← kladná plocha (f > 0)
  |+++++++
──+────────────→ x
   a   b
```

**Newton-Leibnizova věta** (jak se integrál počítá):
$$\int_a^b f(x)\,\mathrm{d}x = F(b) - F(a)$$

**Postup:** najdi primitivní funkci $F$, dosaď meze, odečti.

**Příklad:** $\int_0^1 x^2\,\mathrm{d}x = \left[\frac{x^3}{3}\right]_0^1 = \frac{1}{3} - 0 = \frac{1}{3}$

**Příklad — integrál roven nule:** Lichá funkce na symetrickém intervalu má integrál 0 (kladná a záporná plocha se vyruší):
$$\int_{-\pi}^{\pi} \sin x\,\mathrm{d}x = [-\cos x]_{-\pi}^{\pi} = (-\cos\pi)-(-\cos(-\pi)) = 1 - 1 = 0$$

**Plocha mezi dvěma křivkami**

Je-li $f(x) \geq g(x)$ na $[a,b]$: $S = \int_a^b (f(x) - g(x))\,\mathrm{d}x$

### Integrační metody

#### Per partes
$$\int u'(x) \cdot v(x)\,\mathrm{d}x = u(x)\cdot v(x) - \int u(x)\cdot v'(x)\,\mathrm{d}x$$

Kdy použít: součin funkce a její "antiderivace páru" — typicky polynom × (sin/cos/ln/e).

**Příklad:** $\int x\cos x\,\mathrm{d}x$ — zvol $u' = \cos x \Rightarrow u = \sin x$; $v = x \Rightarrow v' = 1$:
$$= x\sin x - \int \sin x\,\mathrm{d}x = x\sin x + \cos x + C$$

#### Substituce
$$\int f(\varphi(x))\cdot\varphi'(x)\,\mathrm{d}x \stackrel{t=\varphi(x)}{=} \int f(t)\,\mathrm{d}t$$

Kdy použít: složená funkce, kde vnitřní funkce má derivaci jako součinitel.

**Příklad:** $\int \frac{2x}{(x^2+1)^2}\,\mathrm{d}x$ — substituce $t = x^2+1$, $\mathrm{d}t = 2x\,\mathrm{d}x$:
$$= \int t^{-2}\,\mathrm{d}t = -\frac{1}{t} + C = -\frac{1}{x^2+1} + C$$

---

## 7. Vyšetření průběhu funkce (praktická dovednost)

Postup, který examinátor může vyžádat na konkrétní funkci:

1. **Definiční obor** — kde je funkce definována
2. **Nulové body** — $f(x) = 0$
3. **Symetrie** — sudá/lichá?
4. **Asymptoty** — svislé, vodorovné, šikmé
5. **Monotonie** — $f'(x)$, stacionární body, znaménko $f'$
6. **Extrémy** — ověřit přes $f''$
7. **Konvexnost/inflexní body** — $f''(x)$, kde mění znaménko

**Příklad:** $f(x) = \dfrac{x^2-1}{x}$

1. $D(f) = \mathbb{R}\setminus\{0\}$
2. Nulové body: $x = \pm 1$
3. $f(-x) = -f(x)$ → lichá
4. Svislá asymptota $x = 0$; šikmá $y = x$ (protože $f(x) = x - 1/x$)
5. $f'(x) = 1 + 1/x^2 > 0$ vždy → rostoucí na obou intervalech
6. Žádné extrémy
7. $f''(x) = -2/x^3$: pro $x<0$ konvexní, pro $x>0$ konkávní

---

## 8. Nekonečné řady

**Nekonečná řada** $\sum_{n=1}^{\infty}a_n$ je formální součet členů posloupnosti. Její hodnotu definujeme přes **částečné součty** $s_N=a_1+\cdots+a_N$:
$$\sum_{n=1}^\infty a_n=\lim_{N\to\infty}s_N$$

- limita existuje a je vlastní → řada **konverguje** a limita je její **součet**
- limita je $\pm\infty$ nebo neexistuje → řada **diverguje**

**Nutná podmínka konvergence:** konverguje-li $\sum a_n$, pak $\lim_{n\to\infty}a_n=0$.

> ⚠️ Podmínka **není postačující**: harmonická řada $\sum\frac1n$ diverguje, ačkoli $\frac1n\to0$. Používá se opačně: $a_n\not\to0$ ⟹ řada diverguje.

### Důležité řady

| Řada | Konverguje | Součet |
|---|---|---|
| **Geometrická** $\sum_{n=0}^\infty q^n$ | $\lvert q\rvert<1$ | $\dfrac1{1-q}$ |
| **Harmonická** $\sum\frac1n$ | ❌ diverguje | $+\infty$ |
| $\sum\frac1{n^p}$ | $p>1$ | pro $p=2$ je to $\frac{\pi^2}6$ |
| **Alternující harmonická** $\sum\frac{(-1)^{n+1}}n$ | ✅ | $\ln2$ |

**Odvození geometrické řady:** $s_N=1+q+\cdots+q^N$, odečteme $q\cdot s_N$: $s_N(1-q)=1-q^{N+1}$ → $s_N=\frac{1-q^{N+1}}{1-q}\to\frac1{1-q}$ pro $|q|<1$.

**Příklad:** $0{,}999\ldots=\sum_{n=1}^\infty\frac9{10^n}=\frac{9/10}{1-1/10}=1$.

**Proč harmonická diverguje:** členy seskupíme $1+\frac12+(\frac13+\frac14)+(\frac15+\cdots+\frac18)+\cdots$, každá závorka je aspoň $\frac12$.

### Kritéria konvergence

Pro řady s **nezápornými** členy (u podílového a odmocninového kladnými):

| Kritérium | Postup | Závěr |
|---|---|---|
| **Srovnávací** | $0\leq a_n\leq b_n$ pro velká $n$ | $\sum b_n$ konverguje ⟹ $\sum a_n$ konverguje; $\sum a_n$ diverguje ⟹ $\sum b_n$ diverguje |
| **Podílové** (d'Alembertovo) | $L=\lim\frac{a_{n+1}}{a_n}$ | $L<1$ konverguje, $L>1$ diverguje, $L=1$ **nerozhodne** |
| **Odmocninové** (Cauchyho) | $L=\lim\sqrt[n]{a_n}$ | totéž |
| **Integrální** | $f$ kladná nerostoucí, $f(n)=a_n$ | řada konverguje $\iff\int_1^\infty f(x)\,\mathrm{d}x$ konverguje |

Pro **alternující** řady $\sum(-1)^na_n$, $a_n\geq0$ — **Leibnizovo kritérium**: je-li $a_n$ nerostoucí a $a_n\to0$, řada konverguje.

**Příklad (podílové):** $\sum\frac n{2^n}$: $\frac{(n+1)/2^{n+1}}{n/2^n}=\frac{n+1}{2n}\to\frac12<1$ → **konverguje**.

**Příklad (podílové):** $\sum\frac{2^n}{n!}$: $\frac{2}{n+1}\to0<1$ → **konverguje**.

**Příklad (srovnávací):** $\sum\frac1{n^2+n}$: $\frac1{n^2+n}\leq\frac1{n^2}$ → **konverguje**.

**Jak volit:** faktoriály a mocniny $q^n$ → podílové; vše umocněné na $n$ → odmocninové; racionální výrazy v $n$ → srovnání s $\frac1{n^p}$.

### Absolutní konvergence

Řada **konverguje absolutně**, konverguje-li $\sum|a_n|$. Absolutní konvergence ⟹ konvergence, opačně ne. Řada, která konverguje, ale ne absolutně, konverguje **relativně (neabsolutně)** — např. $\sum\frac{(-1)^{n+1}}n$.

### Mocninné řady

$$\sum_{n=0}^\infty a_n(x-x_0)^n$$
Každá má **poloměr konvergence** $R\in[0,\infty]$: pro $|x-x_0|<R$ konverguje absolutně, pro $|x-x_0|>R$ diverguje, krajní body se ověřují zvlášť. Pokud limita existuje:
$$R=\lim_{n\to\infty}\left|\frac{a_n}{a_{n+1}}\right|$$

Uvnitř intervalu konvergence lze řadu **derivovat a integrovat člen po členu**.

**Příklad:** $\sum_{n=1}^\infty\frac{x^n}n$: $R=\lim\frac{n+1}n=1$. V $x=1$ harmonická řada → diverguje; v $x=-1$ alternující → konverguje. Obor konvergence je $[-1,1)$.

### Taylorova řada

**Taylorův polynom** stupně $N$ aproximuje $f$ v okolí $x_0$ — má tam stejnou hodnotu i prvních $N$ derivací:
$$T_N(x)=\sum_{n=0}^N\frac{f^{(n)}(x_0)}{n!}(x-x_0)^n$$

Pro $N\to\infty$ dostaneme **Taylorovu řadu**, pro $x_0=0$ **Maclaurinovu**:

| Funkce | Řada | Platí pro |
|---|---|---|
| $e^x$ | $1+x+\frac{x^2}{2!}+\frac{x^3}{3!}+\cdots$ | $x\in\mathbb{R}$ |
| $\sin x$ | $x-\frac{x^3}{3!}+\frac{x^5}{5!}-\cdots$ | $x\in\mathbb{R}$ |
| $\cos x$ | $1-\frac{x^2}{2!}+\frac{x^4}{4!}-\cdots$ | $x\in\mathbb{R}$ |
| $\ln(1+x)$ | $x-\frac{x^2}2+\frac{x^3}3-\cdots$ | $x\in(-1,1]$ |
| $\frac1{1-x}$ | $1+x+x^2+\cdots$ | $\lvert x\rvert<1$ |

**Příklad:** $e\approx1+1+\frac12+\frac16+\frac1{24}\approx2{,}708$ (přesně $2{,}718\ldots$).

**Využití:** výpočet hodnot funkcí v počítači, aproximace složitých funkcí, limity.

---

## Extra

Následující informace přesahují základní rozsah, ale mohou se objevit jako doplňující otázky.

### Rolleova věta
Je-li $f$ spojitá na $[a,b]$, diferencovatelná na $(a,b)$ a $f(a) = f(b)$, pak $\exists c \in (a,b): f'(c) = 0$. Intuice: funkce se vrátí na stejnou výšku, takže někde "otočí" — tečna musí být vodorovná.

### Definice okolí a ryzího okolí
**Okolí** bodu $x_0$: otevřený interval $(x_0 - \delta, x_0 + \delta)$ pro nějaké $\delta > 0$. **Ryzí okolí:** totéž bez samotného bodu $x_0$. Toto je jazyk, ve kterém se formálně definuje limita.

### Supremum a infimum
**Supremum** množiny $A$: nejmenší horní závora (nemusí být prvkem $A$). **Infimum**: největší dolní závora. Závorou je číslo větší/menší než všechny prvky množiny. Příklad: $\sup(0,1) = 1$, ale $1 \notin (0,1)$.

### Střední hodnota funkce
$$\bar{f} = \frac{1}{b-a}\int_a^b f(x)\,\mathrm{d}x$$
Geometricky: výška obdélníku se základnou $[a,b]$ a plochou rovnou integrálu.

### Vztah derivace a spojitosti (přesněji)
Derivovatelnost $\Rightarrow$ spojitost, ale ne naopak. Protipříklad: $f(x) = |x|$ je spojitá v $x=0$, ale není tam derivovatelná (levá a pravá derivace jsou $-1$ a $+1$).

### Goniometrické hodnoty (rychlý přehled)

| $x$    | $0$ | $\pi/6$              | $\pi/4$              | $\pi/3$              | $\pi/2$   | $\pi$ |
| ------ | --- | -------------------- | -------------------- | -------------------- | --------- | ----- |
| $\sin$ | $0$ | $\frac{1}{2}$        | $\frac{\sqrt{2}}{2}$ | $\frac{\sqrt{3}}{2}$ | $1$       | $0$   |
| $\cos$ | $1$ | $\frac{\sqrt{3}}{2}$ | $\frac{\sqrt{2}}{2}$ | $\frac{1}{2}$        | $0$       | $-1$  |
| $\tan$ | $0$ | $\frac{1}{\sqrt{3}}$ | $1$                  | $\sqrt{3}$           | není def. | $0$   |

### Bonus: Diferenciální rovnice
Rovnice obsahující derivaci neznámé funkce. Řád = nejvyšší derivace. Nejjednodušší metoda: **separace proměnných** — odděl $x$ a $y$ na různé strany, integruj.

Příklad: $y' = -2y,\ y(0)=3 \Rightarrow \frac{dy}{y} = -2\,dx \Rightarrow \ln|y| = -2x + C \Rightarrow y = 3e^{-2x}$

### Polynomy a Hornerovo schéma

**Polynom:** $P(x) = a_n x^n + \cdots + a_1 x + a_0$, kde $a_n \neq 0$, operace jen +, −, ×.

**Kořen:** $x$ takové, že $P(x) = 0$. Geometricky: kořeny jsou **průsečíky grafu polynomu s osou x**.

Násobnost kořene určuje chování grafu v tom bodě:

- **Jednoduchý kořen** (násobnost 1) → graf osu **x** kříží (přechází na druhou stranu)
- **Dvojnásobný kořen** (násobnost 2) → graf osy **x** se jen dotkne a vrátí se (tečný bod)

**Příklad:** $P(x) = (x-1)(x+2)^2$ — v $x=1$ graf kříží osu, v $x=−2$ se jen dotkne.

Rozklad: $x^2 - 1 = (x-1)(x+1)$.
**Hornerovo schéma — hledání kořenů**

Celočíselné kořeny jsou jen dělitelé $a_0$. Testujeme je Hornerovým schématem:

**Příklad:** $P(x) = x^3 - 2x^2 - x + 2$, kandidáti: $\pm 1, \pm 2$

```
  | 1  -2  -1   2
1 | 1  -1  -2   0   → 1 je kořen, zbytek je x² - x - 2
```

$x^2 - x - 2 = (x-2)(x+1)$, tedy kořeny jsou $x \in \{1, 2, -1\}$.

> Pokud zbytek $\neq 0$, číslo kořenem není.
