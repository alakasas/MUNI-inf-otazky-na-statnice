# T4 — Popisná statistika

> **Zadání:** Popisná statistika, střední hodnota, medián, rozptyl, korelace. Odhady statistik a jejich spolehlivost. Distribuční funkce, rozdělení náhodných veličin a jejich příklady. *(MB153)*

---

## 1. Popisná statistika
 
**Statistika** je disciplína zabývající se sběrem, prezentací, analýzou a interpretací dat.
 
**Popisná statistika** je její část, která **kvantitativně popisuje hlavní vlastnosti** konkrétního datového souboru — bez zobecňování na širší populaci. Není to matematická disciplína, pracuje přímo s naměřenými daty.
 
- **Statistický soubor** — konečná neprázdná množina zkoumaných objektů (statistických jednotek)
- **Statistická jednotka** — jeden prvek souboru; nese **statistické znaky** (naměřené vlastnosti)
### Co popisná statistika popisuje
 
Popisná statistika charakterizuje soubor pomocí:

| Typ ukazatele        | Co popisuje              | Příklady                                                 |
| -------------------- | ------------------------ | -------------------------------------------------------- |
| **Míry polohy**      | Kde leží „střed" dat     | Výběrový průměr $\bar{x}$, medián, modus                 |
| **Míry variability** | Jak jsou data rozptýlená | Výběrový rozptyl $s^2$, výběrová směrodatná odchylka $s$ |
 
> ⚠️ **Pozor na symboly:** Popisná statistika pracuje s **výběrovými** charakteristikami ($\bar{x}$, $s^2$, $s$), které se počítají přímo z dat. Populační parametry ($\mu$, $\sigma^2$, $\sigma$) patří do pravděpodobnostního modelu — ty popisnou statistikou jen **odhadujeme**.

### Popisná vs. inferenční statistika

- **Popisná statistika** — popisuje jen konkrétní naměřená data (průměr třídy, rozptyl v souboru). Žádné zobecňování.
- **Inferenční (induktivní) statistika** — zobecňuje závěry z výběru na celou populaci, odhaduje parametry a testuje hypotézy (např. konfidenční intervaly).
### Propojení s pravděpodobností a náhodnými veličinami
 
Popisná statistika a teorie pravděpodobnosti spolu úzce souvisejí, ale jsou to dvě různé věci:
 
- **Průměr $\bar{x}$** je popisná statistika — počítá se z dat: $\bar{x} = \frac{1}{n}\sum x_i$
- **Střední hodnota $\mathrm{E}X$** je pravděpodobnostní koncept — počítá se z pravděpodobnostního modelu (rozdělení NV)

Průměr $\bar{x}$ je **odhadem** střední hodnoty $\mathrm{E}X$. Zákon velkých čísel říká, že pro velká $n$ se $\bar{x}$ blíží $\mathrm{E}X$. Stejně tak výběrový rozptyl $s^2$ je odhadem populačního rozptylu $\sigma^2$.

---

## 2. Střední hodnota

**Střední hodnota** $\mathrm{E}X$ je vážený průměr hodnot náhodné veličiny, kde vahou je pravděpodobnost výskytu. Počítá se z pravděpodobnostního modelu, **ne ze surových dat**.

> ⚠️ **Průměr $\bar{x}$** se počítá z naměřených dat. **Střední hodnota $\mathrm{E}X$** se počítá z rozdělení pravděpodobnosti. Průměr je odhadem střední hodnoty.

$$\mathrm{E}X = \begin{cases} \displaystyle\sum_{x_i} x_i \cdot P(X = x_i) & \text{diskrétní NV} \\[8pt] \displaystyle\int_{\mathbb{R}} x \cdot f(x)\, dx & \text{spojitá NV} \end{cases}$$

**Linearita:** $\mathrm{E}(aX + b) = a\,\mathrm{E}X + b$

> **Příklad:** Hod férovou kostkou. $\mathrm{E}X = 1\cdot\frac{1}{6} + 2\cdot\frac{1}{6} + \ldots + 6\cdot\frac{1}{6} = \frac{21}{6} = 3{,}5$
>
> Pokud $Y = 2X - 1$, pak $\mathrm{E}Y = 2 \cdot 3{,}5 - 1 = 6$.

---

## 3. Medián

**Medián** je hodnota, která rozděluje seřazený soubor přesně na dvě stejně velké části — pod mediánem leží 50 % hodnot, nad ním také 50 %. Jde o 50. percentil (= 2. kvartil).

$$\text{medián} = \begin{cases} x_{\frac{n+1}{2}} & n \text{ liché} \\[4pt] \dfrac{x_{n/2} + x_{n/2+1}}{2} & n \text{ sudé} \end{cases}$$

**Klíčová vlastnost:** Medián **není ovlivněn odlehlými hodnotami** (outliers), na rozdíl od průměru.

> **Příklad:** Data $\{1, 2, 3, 100\}$ — průměr = 26,5, medián = $\frac{2+3}{2} = 2{,}5$.
> Hodnota 100 průměr zásadně zkreslila, medián zůstal reprezentativní.

---

## 4. Rozptyl a směrodatná odchylka

**Rozptyl** $\sigma^2$ měří průměrnou vzdálenost hodnot od střední hodnoty (v kvadrátu). Říká, jak moc jsou hodnoty „rozptýlené".

$$\sigma^2(X) = \mathrm{E}(X - \mathrm{E}X)^2 = \mathrm{E}(X^2) - [\mathrm{E}(X)]^2$$

Pro diskrétní NV: $\mathrm{Var}\,X = \sum_{x_i}(x_i - \mathrm{E}X)^2 \cdot P(X = x_i)$

**Směrodatná odchylka** $\sigma = \sqrt{\mathrm{Var}\,X}$ — druhá odmocnina rozptylu. Má stejné jednotky jako data, intuitivnější.

> **Příklad výpočtu:** Data $\{1, 3, 5\}$, $\mathrm{E}X = 3$.
> $$\mathrm{Var}\,X = \frac{(1-3)^2 + (3-3)^2 + (5-3)^2}{3} = \frac{4+0+4}{3} = \frac{8}{3} \approx 2{,}67$$
> $$\sigma = \sqrt{8/3} \approx 1{,}63$$

> ⚠️ **Výběrový rozptyl** (z dat, ne z modelu) dělíme $(n-1)$, ne $n$ — Besselova korekce. Důvod: průměr $\bar{x}$ je odhadnutý ze stejných dat, čímž „spotřebuje" 1 stupeň volnosti. Dělení $n-1$ dává nestranný odhad: $\mathrm{E}(s^2) = \sigma^2$.
> $$s^2 = \frac{1}{n-1}\sum_{i=1}^n (x_i - \bar{x})^2$$

---

## 5. Korelace

**Korelace** měří sílu a směr **lineární** závislosti mezi dvěma náhodnými veličinami.

Nejprve **kovariance** — vyjadřuje směr závislosti, ale není normalizovaná:
$$\mathrm{Cov}(X, Y) = \mathrm{E}(XY) - \mathrm{E}X \cdot \mathrm{E}Y$$

**Pearsonův korelační koeficient** — normalizovaná kovariance, $\rho \in [-1, 1]$:
$$\rho_{X,Y} = \frac{\mathrm{Cov}(X,Y)}{\sqrt{\mathrm{Var}(X)} \cdot \sqrt{\mathrm{Var}(Y)}}$$
> ⚠️ Pro náhodné veličiny s nulovým rozptylem (výsledný graf dvou náhodných veličin je rovnoběžný s osou $x$ nebo $y$) není Pearsonův korelační koeficient definován (dělení nulou).

| $\rho$ | Interpretace |
|---|---|
| $+1$ | Dokonalá přímá lineární závislost |
| $\approx +0{,}9$ | Silná pozitivní závislost |
| $\approx 0$ | Žádná lineární závislost |
| $\approx -0{,}9$ | Silná negativní závislost |
| $-1$ | Dokonalá nepřímá lineární závislost |

**Jak odhadnout $\rho$ z grafu:** Podívej se, jak úzký je pás bodů a jakým směrem jde.

```
Úzký pás ↗       Střední pás ↗      Mrak bodů
ρ ≈ +0,9–1        ρ ≈ +0,5–0,7      ρ ≈ 0

 · · ·             ·   ·              · ·  ·
· · ·             · · · ·            ·   · ·
```

> ⚠️ **Pozor:** $\rho = 0$ neznamená žádnou závislost — pouze žádnou *lineární* závislost. Body na parabole mají $\rho \approx 0$, přestože jsou dokonale závislé. A korelace ≠ kauzalita.

---

## 6. Distribuční funkce a hustota pravděpodobnosti

### Náhodná veličina

**Náhodná veličina** $X$ je funkce přiřazující každému elementárnímu jevu (= nejjednodušší výsledek náhodného pokusu) reálné číslo:
$$X: \Omega \to \mathbb{R}$$

Existují dva typy: **diskrétní** (nabývá konečně nebo spočetně mnoha hodnot, např. celých čísel) a **spojitá** (nabývá nespočetně mnoha hodnot z intervalu).

### Distribuční funkce (dále DF)

$$F(x) = P(X \leq x), \quad F: \mathbb{R} \to [0, 1]$$

**Vlastnosti:**
- Neklesající a zprava spojitá
- $F(-\infty) = 0$, $F(+\infty) = 1$
- Jednoznačně určuje rozdělení NV
- **Skok** v bodě $x_0$ nastane právě tehdy, když $P(X = x_0) > 0$

```
Diskrétní DF (schodiště):    Spojitá DF (hladká křivka):

F(x)                         F(x)
 1|       o------              1|          ___---
  |   o---'                    |      _---
  |o--'                        |  _---
  +----------> x               +-----------> x
```

### Hustota pravděpodobnosti (jen pro spojité NV)

Hustota $f(x)$ popisuje „koncentraci pravděpodobnosti" v okolí bodu $x$.

$$\boxed{f(x) = F'(x)} \qquad \Longleftrightarrow \qquad \boxed{F(x) = \int_{-\infty}^x f(t)\,dt}$$

**Hustota je derivací DF; DF je integrálem hustoty.**

$$P(a \leq X \leq b) = \int_a^b f(x)\,dx = F(b) - F(a)$$

Vlastnosti: $f(x) \geq 0$, $\int_{-\infty}^{+\infty} f(x)\,dx = 1$. Pozor: $f(x)$ **není pravděpodobnost** — může být $> 1$.

### Smíšené náhodné veličiny

DF může kombinovat skoky (diskrétní body) i spojité části.

> **Příklad:** NV, která s pravděpodobností 0,5 leží rovnoměrně na $(0,1)$ a s pravděpodobností 0,5 je přesně rovna 4:
>
> ```
> F(x)
>  1|                    o------
>   |                    ↑ skok 0,5 v x=4
> 0,5|     o-------------'
>   |    /  ← lineární růst (uniform hustota na (0,1))
>  0|---o
>   +---+---+---+---+---> x
>       0   1   2   4
> ```

---

## 7. Rozdělení náhodných veličin

### Diskrétní rozdělení

| Název                                 | Intuice                                        | $P(X=x)$                           | $\mathrm{E}X$   | $\mathrm{Var}\,X$ |
| ------------------------------------- | ---------------------------------------------- | ---------------------------------- | --------------- | ----------------- |
| **Alternativní** (Bernoulli)          | 1 pokus, úspěch/neúspěch                       | $p^x(1-p)^{1-x}$, $x\in\{0,1\}$    | $p$             | $p(1-p)$          |
| **Binomické** $\mathrm{Bi}(n,p)$      | Počet úspěchů v $n$ nezáv. pokusech            | $\binom{n}{x}p^x(1-p)^{n-x}$       | $np$            | $np(1-p)$         |
| **Geometrické** $\mathrm{Ge}(p)$      | Počet neúspěchů před 1. úspěchem               | $p(1-p)^x$, $x\geq 0$              | $\frac{1-p}{p}$ | $\frac{1-p}{p^2}$ |
| **Poissonovo** $\mathrm{Po}(\lambda)$ | Počet jevů za čas/prostor, intenzita $\lambda$ | $\frac{e^{-\lambda}\lambda^x}{x!}$ | $\lambda$       | $\lambda$         |
| **Rovnoměrné** $\mathrm{Ro}(n)$       | Všechny hodnoty stejně pravděp.                | $\frac{1}{n}$                      | $\frac{n+1}{2}$ | $\frac{n^2-1}{12}$ |

> **Příklad — Binomické:** 10 hodů mincí, $p=0{,}5$. Pravděpodobnost přesně 3 líců:
> $$P(X=3) = \binom{10}{3}(0{,}5)^3(0{,}5)^7 = 120 \cdot \frac{1}{1024} \approx 0{,}117$$

> **Příklad — Poissonovo:** Průměrně 3 e-maily/hod ($\lambda=3$). Pravděpodobnost přesně 5:
> $$P(X=5) = \frac{e^{-3}\cdot 3^5}{5!} = \frac{0{,}0498 \cdot 243}{120} \approx 0{,}101$$

### Spojitá rozdělení

| Název                                     | Intuice                                           | Hustota $f(x)$                                                  | $\mathrm{E}X$       | $\mathrm{Var}\,X$     |
| ----------------------------------------- | ------------------------------------------------- | --------------------------------------------------------------- | ------------------- | --------------------- |
| **Normální** $N(\mu,\sigma^2)$            | Součet/průměr mnoha malých nezávislých jevů (CLV) | $\frac{1}{\sqrt{2\pi\sigma^2}}e^{-\frac{(x-\mu)^2}{2\sigma^2}}$ | $\mu$               | $\sigma^2$            |
| **Exponenciální** $\mathrm{Exp}(\lambda)$ | Čekací doba na 1. Poissonův jev                   | $\lambda e^{-\lambda x}$, $x>0$                                 | $\frac{1}{\lambda}$ | $\frac{1}{\lambda^2}$ |

#### Normální rozdělení — proč „normální"?

Název pochází z latinského *norma* (pravidlo, vzor). Je to rozdělení, které se v přírodě vyskytuje jako **pravidlo**, ne výjimka — Gauss a Laplace ukázali, že chyby měření mají tento tvar. Centrální limitní věta (CLV) pak říká: rozdělení (normovaného) součtu mnoha nezávislých stejně rozdělených veličin s konečným rozptylem se blíží normálnímu, ať je původní rozdělení **jakékoli**. Proto se mu říká i **Gaussovo rozdělení**.

```
Hustota N(μ, σ²):        DF N(μ, σ²) — sigmoidní křivka:

f(x)                     F(x)
  |      ___               1|               ___---
  |    _/   \_              |           _---
  |  _/       \_          0,5|. . . .__/. . . .  ← F(μ) = 0,5
  |_/           \__          |     _/
  +--+--+--+--+-->x          |____/
   μ-2σ μ-σ  μ  μ+σ         +----+--+--+----> x
                                 μ-σ μ μ+σ

Pravidlo 68–95–99,7 %:
  68 % hodnot v (μ−σ, μ+σ)
  95 % hodnot v (μ−2σ, μ+2σ)
```

#### DF rovnoměrného diskrétního rozdělení — hod kostkou $\mathrm{Ro}(\{1,\ldots,6\})$:

```
F(x)
  1|                    o------
5/6|                o---'
4/6|            o---'
3/6|        o---'
2/6|    o---'
1/6|o---'
  0+--+--+--+--+--+--+------> x
     1  2  3  4  5  6
Každý skok má výšku 1/6.
```

---

## 8. Odhady statistik a jejich spolehlivost

Pokud nemáme celou populaci, odhadujeme parametry z výběru.

| Parametr populace | Symbol | Výběrový odhad |
|---|---|---|
| Střední hodnota $\mu$ | — | $\bar{x} = \frac{1}{n}\sum x_i$ |
| Rozptyl $\sigma^2$ | — | $s^2 = \frac{1}{n-1}\sum(x_i-\bar{x})^2$ |

**Bodový odhad** — jedno číslo (např. $\bar{x}$). Neříká nic o přesnosti.

**Intervalový odhad** — interval, ve kterém leží skutečný parametr s danou pravděpodobností. Lepší, protože vyjadřuje nejistotu.

### Konfidenční interval

Dvojice $(L, U)$ taková, že:
$$P(L \leq \theta \leq U) = 1 - \alpha$$

kde $\theta$ je odhadovaný parametr a $\alpha$ je **hladina významnosti** (typicky $\alpha = 0{,}05$).

**Interpretace 95% CI:** Kdybychom experiment opakovali mnohokrát, přibližně 95 % takto zkonstruovaných intervalů by skutečnou hodnotu obsahovalo. Čím **užší** interval, tím přesnější odhad.

> **Spolehlivost odhadu závisí na:** velikosti výběru $n$ (větší $n$ → užší interval), variabilitě dat $\sigma$, a zvolené hladině spolehlivosti $1-\alpha$.

---

## Extra

### E1. Pravděpodobnostní základ (podrobně v T3)

Pravděpodobnostní prostor je trojice $(\Omega, \mathcal{A}, P)$: $\Omega$ = všechny možné výsledky, $\mathcal{A}$ = jevové pole, $P$ = pravděpodobnostní míra ($P(\Omega)=1$, $\sigma$-aditivita).

**Podmíněná pravděpodobnost:** $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$

**Bayesova věta:** $P(A \mid B) = \frac{P(B \mid A) \cdot P(A)}{P(B)}$ — obrácená podmíněná pravděpodobnost.

**Zákon velkých čísel:** $\frac{1}{n}\sum X_i \to \mu$ s.j. pro $n \to \infty$ — průměr mnoha pokusů konverguje ke střední hodnotě.

**CLV:** Průměr $n$ nezávislých stejně rozdělených veličin s konečným rozptylem má pro velká $n$ přibližně rozdělení $N(\mu, \sigma^2/n)$. Zdůvodňuje všudypřítomnost normálního rozdělení.

### E2. Kovarianční matice

Pro vícerozměrný dataset — matice kovariancí mezi všemi páry proměnných. Na diagonále jsou rozptyly ($\mathrm{Cov}(X_i, X_i) = \mathrm{Var}(X_i)$), mimo diagonálu kovariance. Matice je symetrická.

$$\boldsymbol{\Sigma}_{ij} = \mathrm{Cov}(X_i, X_j)$$

Používá se v mnohorozměrné statistice, PCA, Gaussových procesech apod.

### E3. Další diskrétní rozdělení

**Hypergeometrické $\mathrm{HyperGeom}(N, K, n)$:** počet bílých koulí při tahu $n$ koulí z urny s $K$ bílými a $N-K$ černými **bez vracení**. Na rozdíl od binomického se složení populace mění každým tahem.

$$P(X=x) = \frac{\binom{K}{x}\binom{N-K}{n-x}}{\binom{N}{n}}$$

**Negativně binomické $\mathrm{NegBin}(k,p)$:** počet neúspěchů před $k$-tým úspěchem. Zobecnění geometrického ($k=1$).

### E4. Gamma rozdělení

Zobecnění exponenciálního — čekací doba na $\alpha$-tý výskyt Poissonova jevu.

$$f(x) = \frac{\beta^\alpha}{\Gamma(\alpha)} x^{\alpha-1} e^{-\beta x}, \quad x > 0$$

$\mathrm{E}X = \alpha/\beta$, $\mathrm{Var}\,X = \alpha/\beta^2$. Pro $\alpha=1$ jde o exponenciální rozdělení.

### E5. Metoda maximální věrohodnosti (MLE)

Způsob odhadování parametrů rozdělení z dat. Hledáme parametry $\theta$, které maximalizují věrohodnostní funkci $L(\theta) = \prod_i f(x_i, \theta)$. V praxi se maximalizuje log-věrohodnost $l = \sum_i \ln f(x_i, \theta)$ (derivace, rovno nule, vyjádření $\hat\theta$).

### E6. Smíšená NV — druhý příklad DF

NV se skokem 0,5 v bodě 0 a uniformní na $[1,2]$:

```
F(x)
  1|                 o------
   |                /  ← lineární (uniform na [1,2])
0,5|  o-------------o
   |  ↑ skok 0,5
  0|--'
   +-+---+---+---+---> x
     0   1   2
```

### E7. Modus a kvantily

**Modus** — nejčastěji se vyskytující hodnota (hodnota s nejvyšší pravděpodobností/četností).

**Kvartily:** $Q_1$ = 25. percentil, $Q_2$ = medián = 50. percentil, $Q_3$ = 75. percentil.
**IQR** = $Q_3 - Q_1$ — mezikvartilové rozpětí, robustní míra variability (neovlivněna odlehlými hodnotami).

### E8. Kombinatorika (podrobně v T3)

| | Bez opakování | S opakováním |
|---|---|---|
| Variace (uspořádaná k-tice) | $\frac{n!}{(n-k)!}$ | $n^k$ |
| Kombinace (neuspořádaná k-tice) | $\binom{n}{k}$ | $\binom{n+k-1}{k}$ |
| Permutace (všechny prvky) | $n!$ | $\frac{n!}{k_1!\cdots k_m!}$ |

Příklad: anagramy slova BANANA = $\frac{6!}{3!\cdot 2!\cdot 1!} = 60$.
