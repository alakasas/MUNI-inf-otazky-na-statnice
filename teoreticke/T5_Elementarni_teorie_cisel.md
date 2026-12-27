# T5 — Elementární teorie čísel

> **Zadání:** Dělitelnost, Euklidův algoritmus, modulární operace, prvočíselnost a její testování, aplikace teorie čísel (RSA, DSA, lineární a polynomiální kódy). *(MB154)*

> **Nutné minimum** *(odhad podle zadání otázky, ne podle celého předmětu)*
> - dělitelnost, dělení se zbytkem, **Euklidův algoritmus** na konkrétních číslech, Bezoutova věta
> - kongruence, kdy existuje **inverze** a jak ji spočítat, rychlé modulární umocňování
> - prvočíslo, Fermatova a Eulerova věta, princip **Fermatova testu**
> - **RSA** s malými čísly a proč funguje; **DSA** jako princip (podpis, diskrétní logaritmus)
> - lineární a polynomiální kódy: co je $(n,k)$-kód, Hammingova vzdálenost, matice $G$ a $H$, syndrom
>
> Kvadratické zbytky, Jacobiho symbol, důkazy o primitivních kořenech a vytvořující funkce v zadání nejsou.

---

## 1. Dělitelnost

**Definice:** celé číslo $a$ **dělí** $b$ (píšeme $a \mid b$), pokud existuje $k\in\mathbb{Z}$ takové, že $b = a\cdot k$.

**Vlastnosti:**
- $a \mid b \land b\mid c \Rightarrow a \mid c$ (tranzitivita)
- $a\mid b \land a \mid c \Rightarrow a\mid (xb + yc)$ pro všechna $x,y\in\mathbb{Z}$ — na tom stojí Euklidův algoritmus

**Věta o dělení se zbytkem:** pro $a\in\mathbb{Z}$, $m\in\mathbb{N}$ existují **jednoznačně** určená $q, r$ tak, že $a = q\cdot m + r$ a $0 \leq r < m$.

> ⚠️ Zbytek je vždy nezáporný: $-7 = (-3)\cdot 3 + 2$, tedy $-7 \bmod 3 = 2$. Operátor `%` v C a Javě ale vrací $-1$.

**Největší společný dělitel** $\gcd(a,b)$ (v MB154 značený $(a,b)$, nejmenší společný násobek $[a,b]$) — největší přirozené číslo dělící $a$ i $b$. **Nejmenší společný násobek** $\mathrm{lcm}(a,b)$. Platí $\gcd(a,b)\cdot\mathrm{lcm}(a,b) = |a\cdot b|$.

**Nesoudělná čísla:** $\gcd(a,b) = 1$.

---

## 2. Euklidův algoritmus

**Princip:** $\gcd(a,b) = \gcd(b,\; a \bmod b)$. Kdo dělí $a$ i $b$, dělí i zbytek $a - qb$, a naopak.

```
gcd(a, b):
    while b ≠ 0:
        (a, b) = (b, a mod b)
    return a
```

**Složitost:** $O(\log \min(a,b))$ dělení — po každých dvou krocích klesne větší číslo aspoň na polovinu. Nejhorší vstup jsou sousední Fibonacciho čísla.

### Rozšířený Euklidův algoritmus a Bézoutova věta

**Bézoutova věta:** pro každá $a,b$ existují $x,y\in\mathbb{Z}$ taková, že $ax + by = \gcd(a,b)$.

Koeficienty najdeme zpětným dosazováním.

**Příklad** $\gcd(240, 46)$:

```
240 = 5·46 + 10          2 = 6 − 4
 46 = 4·10 + 6             = 6 − (10 − 6)        = 2·6 − 10
 10 = 1·6  + 4             = 2·(46 − 4·10) − 10  = 2·46 − 9·10
  6 = 1·4  + 2             = 2·46 − 9·(240 − 5·46)
  4 = 2·2  + 0             = 47·46 − 9·240
gcd = 2 (poslední nenulový zbytek)
```

Ověření: $47\cdot46 - 9\cdot240 = 2162 - 2160 = 2$ ✓

**K čemu je to dobré:** výpočet **inverze modulo** $m$ — klíčová operace v RSA i DSA.

---

## 3. Modulární aritmetika

### Kongruence

$$a \equiv b \pmod m \iff m \mid (a-b) \iff a \text{ a } b \text{ mají stejný zbytek po dělení } m$$

Je to **ekvivalence**; její třídy se nazývají **zbytkové třídy** a tvoří množinu $\mathbb{Z}_m = \{0,1,\ldots,m-1\}$.

**Počítání s kongruencemi:** lze je sčítat, odčítat, násobit a umocňovat. Z $a\equiv b$, $c\equiv d \pmod m$ plyne $a+c\equiv b+d$ a $ac\equiv bd$.

> ⚠️ **Dělit nelze vždy!** $6\equiv 2\pmod 4$, ale $3\not\equiv 1\pmod 4$. Krátit číslem $c$ smíme, jen když $\gcd(c,m)=1$.

### Inverze modulo $m$

$a^{-1}$ je číslo splňující $a\cdot a^{-1}\equiv 1\pmod m$. **Existuje právě tehdy, když $\gcd(a,m)=1$.** Pokud $ax + my = 1$, pak $a^{-1} \equiv x$.

**Příklad:** $3^{-1}\bmod 20$: $20 = 6\cdot 3 + 2$, $3 = 2+1$ → $1 = 3 - 2 = 3-(20-6\cdot3) = 7\cdot3 - 20$ → $3^{-1} = 7$. ✓ ($3\cdot 7 = 21\equiv 1$)

### Lineární kongruence

$ax\equiv b\pmod m$ má řešení **právě když** $d = \gcd(a,m)$ dělí $b$. Pak má právě $d$ řešení modulo $m$.

**Příklad:** $6x\equiv 4\pmod{10}$: $d=2\mid4$, vydělíme: $3x\equiv2\pmod5$, $3^{-1}=2$, $x\equiv4\pmod5$ → řešení modulo 10 jsou $x\in\{4, 9\}$.

### Čínská zbytková věta

Jsou-li $m_1,\ldots,m_k$ **po dvou nesoudělná**, má soustava $x\equiv a_i\pmod{m_i}$ právě jedno řešení modulo $M = m_1\cdots m_k$.

**Příklad:** $x\equiv2\ (3)$, $x\equiv3\ (5)$, $x\equiv2\ (7)$. Postupné dosazování:
- z první $x = 2+3t$; do druhé: $2+3t\equiv3\ (5)$ → $3t\equiv1$ → $t\equiv2$ → $x\equiv8\ (15)$
- $x=8+15s$; do třetí: $8+15s\equiv2\ (7)$ → $1+s\equiv2$ → $s\equiv1$ → $x\equiv23\pmod{105}$ ✓

**Využití:** zrychlení dešifrování RSA (počítá se zvlášť modulo $p$ a $q$).

### Rychlé modulární umocňování

Výpočet $a^e\bmod m$ metodou „umocni na druhou a vynásob" — $O(\log e)$ násobení místo $e$:

```
power(a, e, m):
    r = 1
    while e > 0:
        if e je liché: r = r·a mod m
        a = a·a mod m
        e = e div 2
    return r
```

**Příklad:** $3^{13}\bmod 7$: $13 = 1101_2 = 8+4+1$; $3^1=3$, $3^2=2$, $3^4=4$, $3^8=16\equiv2$ → $3\cdot4\cdot2 = 24\equiv 3$.

---

## 4. Fermatova a Eulerova věta

**Malá Fermatova věta:** je-li $p$ prvočíslo a $p\nmid a$, pak
$$a^{p-1}\equiv1\pmod p$$

**Eulerova funkce** $\varphi(m)$ = počet čísel z $\{1,\ldots,m\}$ nesoudělných s $m$.
- $\varphi(p) = p-1$, $\varphi(p^k) = p^k - p^{k-1}$
- $\varphi(ab) = \varphi(a)\varphi(b)$ pro **nesoudělná** $a,b$
- Příklad: $\varphi(12) = \varphi(4)\varphi(3) = 2\cdot2 = 4$ (čísla 1, 5, 7, 11)

**Eulerova věta** (zobecnění): je-li $\gcd(a,m)=1$, pak
$$a^{\varphi(m)}\equiv1\pmod m$$

**Příklad použití:** poslední číslice $7^{222}$: $\varphi(10)=4$, $222 = 4\cdot55+2$ → $7^{222}\equiv7^2 = 49\equiv 9\pmod{10}$.

**Řád čísla** $a$ modulo $m$ — nejmenší $r\geq1$ s $a^r\equiv1$. Vždy dělí $\varphi(m)$. **Primitivní kořen (generátor)** modulo $m$ je číslo řádu $\varphi(m)$ — jeho mocniny projdou všechny nesoudělné zbytky. Modulo prvočíslo vždy existuje.

---

## 5. Prvočísla

**Prvočíslo** — přirozené číslo $p > 1$, jehož jediní kladní dělitelé jsou $1$ a $p$. Ostatní čísla větší než 1 jsou **složená**. Číslo 1 není ani jedno.

**Základní věta aritmetiky:** každé $n>1$ lze zapsat jako součin prvočísel **jednoznačně** až na pořadí. Příklad: $360 = 2^3\cdot3^2\cdot5$.

**Prvočísel je nekonečně mnoho** (Eukleidův důkaz sporem): kdyby byla všechna $p_1,\ldots,p_n$, pak číslo $N = p_1\cdots p_n+1$ dává po dělení každým z nich zbytek 1. Má tedy prvočinitele, který v seznamu není — spor.

**Prvočíselná věta:** počet prvočísel do $x$ je přibližně $\frac{x}{\ln x}$. Náhodné 1024bitové číslo je prvočíslem s pravděpodobností asi $\frac{1}{710}$ → velká prvočísla se hledají zkoušením náhodných čísel a testem.

---

## 6. Testování prvočíselnosti

| Test | Typ | Složitost | Poznámka |
|---|---|---|---|
| Zkusmé dělení | deterministický | $O(\sqrt n)$ dělení | **exponenciální** v počtu bitů $n$ |
| Eratosthenovo síto | deterministický | $O(n\log\log n)$ | najde všechna prvočísla do $n$ |
| **Fermatův test** | pravděpodobnostní | $O(k\log n)$ násobení | selhává na Carmichaelových číslech |
| **Millerův–Rabinův test** | pravděpodobnostní | $O(k\log n)$ násobení | v praxi standard, chyba $\leq 4^{-k}$ |
| AKS (2002) | deterministický | polynomiální v $\log n$ | dokazuje PRIMES ∈ P, v praxi pomalý |

**Zkusmé dělení** — stačí dělitelé do $\sqrt n$: je-li $n = ab$, je aspoň jeden z činitelů $\leq\sqrt n$.

### Fermatův test

Zvolíme náhodné $a$ a spočítáme $a^{n-1}\bmod n$. Pokud **nevyjde 1 → $n$ je určitě složené** ($a$ je *svědek* složenosti). Pokud vyjde 1 → $n$ je *možná* prvočíslo.

> ⚠️ **Carmichaelova čísla** (nejmenší $561 = 3\cdot11\cdot17$) jsou složená, ale projdou testem pro **všechna** $a$ nesoudělná s $n$.

### Zpřesnění Fermatova testu

Je-li $p$ liché prvočíslo, má rovnice $x^2\equiv1\pmod p$ jen řešení $\pm1$. Číslo $a^{\frac{p-1}2}$ je odmocninou z $a^{p-1}\equiv1$, takže musí platit
$$a^{\frac{p-1}2}\equiv\pm1\pmod p$$
Tuto podmínku splní méně složených čísel než původní test. Opakovaným odmocňováním vznikne **Millerův–Rabinův test** (postup v Extra), který se používá v praxi: pro $k$ náhodných $a$ má pravděpodobnost omylu nejvýše $4^{-k}$ a žádná „Carmichaelova čísla" pro něj neexistují.

> **Testování ≠ faktorizace.** Zjistit, že je číslo složené, jde rychle (polynomiálně). Najít jeho dělitele je (podle dnešních znalostí) těžké — na tomto rozdílu stojí RSA.

---

## 7. RSA

Asymetrické šifrování a podpis. Bezpečnost stojí na obtížnosti **faktorizace** $N = pq$.

```
Generování:   zvol velká prvočísla p, q;  N = p·q,  φ(N) = (p−1)(q−1)
              zvol e s gcd(e, φ(N)) = 1            → veřejný klíč (N, e)
              d = e⁻¹ mod φ(N)  (rozš. Euklides)   → soukromý klíč d
Šifrování:    C = M^e mod N
Dešifrování:  M = C^d mod N
Podpis:       s = H(M)^d mod N,   ověření: H(M) == s^e mod N
```

**Příklad:** $p=3$, $q=11$ → $N=33$, $\varphi=20$, $e=3$, $d=7$.
Zpráva $M=4$: $C = 4^3 = 64\equiv31\pmod{33}$. Dešifrování: $31^7\equiv(-2)^7 = -128\equiv4\pmod{33}$ ✓

**Proč to funguje:** $ed\equiv1\pmod{\varphi(N)}$, tedy $ed = 1+k\varphi(N)$. Pro $\gcd(M,N)=1$ z Eulerovy věty:
$$M^{ed} = M\cdot\left(M^{\varphi(N)}\right)^k\equiv M\cdot1^k = M\pmod N$$
(Pro soudělné $M$ to platí také, dokáže se přes čínskou zbytkovou větu zvlášť modulo $p$ a $q$.)

**Kde se využívá teorie z této otázky:**

| Krok | Nástroj |
|---|---|
| Nalezení $p,q$ | Millerův–Rabinův test |
| Výpočet $d$ | rozšířený Euklidův algoritmus |
| Šifrování | rychlé modulární umocňování |
| Správnost | Eulerova věta |
| Bezpečnost | obtížnost faktorizace |

---

## 8. Diskrétní logaritmus a DSA

**Problém diskrétního logaritmu:** z $g$, $p$ a $y = g^x\bmod p$ najít $x$. Umocnit je snadné, opačný směr je pro velká $p$ výpočetně neproveditelný. Stojí na něm Diffie-Hellman (viz P10), ElGamal i DSA.

### DSA (Digital Signature Algorithm)

Slouží **jen k podpisu**, nešifruje.

**Parametry:** prvočísla $p$, $q$, kde $q\mid(p-1)$; $g$ je prvek **řádu $q$** modulo $p$.
**Klíče:** soukromý $x\in\{1,\ldots,q-1\}$, veřejný $y = g^x\bmod p$.

```
Podpis zprávy M:                      Ověření (r, s):
  zvol náhodné tajné k, 0 < k < q       w  = s⁻¹ mod q
  r = (g^k mod p) mod q                 u₁ = H(M)·w mod q,   u₂ = r·w mod q
  s = k⁻¹·(H(M) + x·r) mod q            v  = (g^u₁ · y^u₂ mod p) mod q
  podpis je dvojice (r, s)              platný ⟺ v == r
```

**Proč ověření funguje:** ze vzorce pro $s$ plyne $k\equiv w(H(M)+xr) = u_1+x\,u_2\pmod q$, takže $g^{u_1}y^{u_2} = g^{u_1+xu_2}\equiv g^k\pmod p$.

> ⚠️ Číslo $k$ musí být pro každý podpis **nové a tajné**. Dva podpisy se stejným $k$ umožní dopočítat soukromý klíč $x$ (tak byl v roce 2010 získán podpisový klíč PlayStation 3, šlo o variantu ECDSA).

| | RSA | DSA |
|---|---|---|
| Těžký problém | faktorizace | diskrétní logaritmus |
| Šifrování | ✅ | ❌ |
| Podpis | ✅ | ✅ |
| Náhodnost při podpisu | není nutná | **nutná** (jedinečné $k$) |

---

## 9. Lineární kódy

**Cíl:** přidat ke zprávě nadbytečné bity tak, aby šlo chyby při přenosu odhalit nebo opravit.

**$(n,k)$-kód:** $k$ informačních bitů se zakóduje do slova délky $n$. **Lineární** (binární) kód je vektorový podprostor $\mathbb{Z}_2^n$ dimenze $k$ — součet (XOR) dvou kódových slov je opět kódové slovo.

**Hammingova vzdálenost** dvou slov = počet pozic, kde se liší. **Minimální vzdálenost** kódu $d$; u lineárního kódu je rovna **nejmenší váze** (počtu jedniček) nenulového kódového slova.

- detekuje až $t$ chyb ⟺ $d\geq t+1$
- opraví až $t$ chyb ⟺ $d\geq 2t+1$

### Generující matice a matice kontroly parity

Slova píšeme jako **sloupcové** vektory a **kontrolní bity dáváme na začátek** (konvence MB154).

- **Generující matice** $G=\begin{pmatrix}P\\E_k\end{pmatrix}$ typu $n\times k$; zprávě $u$ odpovídá kódové slovo $v=G\cdot u=\begin{pmatrix}Pu\\u\end{pmatrix}$ — nejdřív kontrolní bity $Pu$, pak samotná zpráva
- **Matice kontroly parity** $H=(E_{n-k}\mid P)$; platí: $v$ je kódové slovo $\iff H\cdot v=0$
- **Syndrom** přijatého slova $v'=v+e$ je $s=Hv'=He$ — závisí **jen na chybě $e$**, ne na zprávě

**Oprava jedné chyby:** chyba na $i$-té pozici dá syndrom rovný $i$-tému sloupci $H$ → najdeme ho a bit převrátíme.

**Příklad — $(6,3)$-kód:**
$$P=\begin{pmatrix}1&1&0\\1&0&1\\0&1&1\end{pmatrix},\quad G=\begin{pmatrix}P\\E_3\end{pmatrix},\quad H=\begin{pmatrix}1&0&0&1&1&0\\0&1&0&1&0&1\\0&0&1&0&1&1\end{pmatrix}$$

- Zpráva $u=101$: $Pu=(1,0,1)$ → kódové slovo $v=101\,101$.
- Převrátí se 5. bit: přijato $101\,111$. Syndrom $Hv'=(1,0,1)^T$ = **5. sloupec $H$** → opravíme 5. bit ✓
- Sloupce $H$ jsou nenulové a navzájem různé → minimální vzdálenost je aspoň 3 → kód opraví každou jednu chybu.

**Nejjednodušší kódy:** *kontrola parity* — jeden bit navíc, odhalí lichý počet chyb, neopraví nic; *opakování* $(3,1)$ — bit pošleme třikrát, opraví jednu chybu.

**Hammingův kód** má jako sloupce $H$ *všechny* nenulové vektory délky $r$: $n=2^r-1$, $k=n-r$, např. $(7,4)$, viz P3.

---

## 10. Polynomiální kódy

Zprávu $b_0b_1\ldots b_{k-1}$ chápeme jako polynom $m(x)=b_0+b_1x+\cdots+b_{k-1}x^{k-1}$ nad $\mathbb{Z}_2$. Sčítání je XOR, tedy $x+x=0$.

**Polynomiální $(n,k)$-kód generovaný polynomem $p(x)$** stupně $n-k$ (s nenulovým absolutním členem): kódová slova jsou právě polynomy stupně menšího než $n$ **dělitelné $p(x)$**. Je to lineární kód a syndrom je **zbytek po dělení $p(x)$**.

**Kódování:**
1. Zprávu vynásobíme $x^{n-k}$ — uvolní se místo pro kontrolní bity.
2. Spočítáme zbytek $r(x)$ po dělení $x^{n-k}m(x)$ polynomem $p(x)$.
3. Odešleme $v(x)=r(x)+x^{n-k}m(x)$, což je dělitelné $p(x)$.

**Příklad:** $(7,4)$-kód, $p(x)=1+x+x^3$, zpráva $1011\leftrightarrow1+x^2+x^3$.

Zbytky mocnin získáme postupným násobením $x$ a nahrazením $x^3\to1+x$:

| $x^3$ | $x^4$ | $x^5$ | $x^6$ |
|---|---|---|---|
| $1+x$ | $x+x^2$ | $1+x+x^2$ | $1+x^2$ |

(Koeficienty těchto zbytků jsou právě sloupce matice $P$.)

$x^3m(x)=x^3+x^5+x^6$ → zbytek $(1+x)+(1+x+x^2)+(1+x^2)=1$ → kontrolní bity $100$ → odešleme $100\,1011$.

**Co kód odhalí:** chyba $e(x)$ projde neodhalena, právě když $p(x)\mid e(x)$.
- jednoduché chyby: $p(x)$ nesmí dělit $x^i$ — splněno pro každé $p$ s nenulovým absolutním členem stupně aspoň 1
- $(1+x)\mid p(x)$ → odhalí každý **lichý** počet chyb
- shluk chyb délky nejvýše $n-k$ odhalí vždy

**Využití:** **CRC** (Ethernet, ZIP, disky) je polynomiální kód. Příbuzné Reedovy–Solomonovy kódy pracují nad většími tělesy (QR kódy, CD, RAID 6).

---

## Extra

### Millerův–Rabinův test

Zpřesnění: modulo prvočíslo má rovnice $x^2\equiv1$ jen řešení $\pm1$.

1. Zapiš $n-1 = 2^s\cdot d$, $d$ liché.
2. Zvol náhodné $a$, spočítej $x = a^d\bmod n$. Je-li $x = 1$ nebo $x = n-1$ → *možná prvočíslo*.
3. Nejvýše $(s-1)$krát umocni $x = x^2\bmod n$. Vyjde-li $n-1$ → *možná prvočíslo*.
4. Jinak je $n$ **složené**.

**Příklad:** $n=561$, $560 = 2^4\cdot35$, $a=2$: $2^{35}\equiv263$, $263^2\equiv166$, $166^2\equiv67$, $67^2\equiv1$. Hodnota $560$ se neobjevila → **složené**, ač Fermatův test s $a=2$ projde.

### DSA — číselný příklad

**Příklad:** $p=23$, $q=11$, $g=4$, $x=3$, $y=4^3\equiv18$. Podepisujeme $H(M)=7$ s $k=6$:
- $r = (4^6\bmod23)\bmod11 = 2$; $k^{-1}=6^{-1}\equiv2$; $s = 2\cdot(7+3\cdot2) = 26\equiv4\pmod{11}$
- Ověření: $w=4^{-1}\equiv3$, $u_1=21\equiv10$, $u_2=6$, $v = (4^{10}\cdot18^6\bmod23)\bmod11 = 2 = r$ ✓

### Další systémy a pojmy z MB154

- **Rabinův kryptosystém:** $C=M^2\bmod pq$. Jeho prolomení je prokazatelně stejně těžké jako faktorizace (u RSA to dokázáno není). Dešifrování dá čtyři kandidáty.
- **Eliptické křivky (ECDH, ECDSA):** stejné protokoly nad jinou grupou, srovnatelná bezpečnost s mnohem kratšími klíči.
- **Wilsonova věta:** $n>1$ je prvočíslo $\iff(n-1)!\equiv-1\pmod n$. Jako test je nepoužitelná, faktoriál neumíme rychle spočítat.
- **Primitivní polynom** stupně $m$ dává kód délky až $2^m-1$, který odhalí všechny jednoduché a dvojité chyby.

### Diffie-Hellman a ElGamal

**DH:** veřejné $p, g$; Alice pošle $g^a$, Bob $g^b$, společný klíč je $g^{ab}\bmod p$.
**ElGamal:** šifrování nad týmž principem. Veřejný klíč $y=g^x$, šifra zprávy $M$ je dvojice $(g^k,\; M\cdot y^k)$, dešifrování $M = c_2\cdot(c_1^x)^{-1}$.

### Kvantové počítače

**Shorův algoritmus** řeší faktorizaci i diskrétní logaritmus v polynomiálním čase — dostatečně velký kvantový počítač by prolomil RSA, DSA i DH. Proto vzniká postkvantová kryptografie (např. mřížkové schéma ML-KEM).

### Důkaz malé Fermatovy věty

Čísla $a,2a,\ldots,(p-1)a$ dávají modulo $p$ navzájem různé nenulové zbytky, jsou to tedy čísla $1,\ldots,p-1$ v jiném pořadí. Součiny se rovnají: $a^{p-1}(p-1)!\equiv(p-1)!$, a protože $p\nmid(p-1)!$, lze krátit.

### Kritéria dělitelnosti přes kongruence

$10\equiv1\pmod9$, tedy $10^k\equiv1$ → číslo je kongruentní se svým ciferným součtem modulo 9 (i 3). $10\equiv-1\pmod{11}$ → střídavý ciferný součet.
