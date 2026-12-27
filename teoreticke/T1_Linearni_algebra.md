# T1 — Lineární algebra

> **Zadání:** Gaussova eliminace. Determinanty a inverzní matice. Vektorové prostory, báze, souřadnice, skalární součin a ortogonalizace. Lineární transformace. Vlastní čísla a vektory, jejich geometrický význam. Iterované lineární procesy. *(MB151)*

---

## 1. Vektory a operace s nimi

**Vektor** $\vec{AB}$ je prvek vektorového prostoru — geometricky šipka z bodu $A$ do bodu $B$ (píšeme jako uspořádaná $n$-tice čísel). Má velikost, směr (pohyb po přímce - vodorovně/svisle/pod úhlem) a orientaci (nahoru/dolů/doleva/doprava).
**Vektorový prostor** je množina vektorů, na níž jsou definovány dvě základní operace: sčítání vektorů a násobení skalárem.

**Velikost:** $\|\mathbf{u}\| = \sqrt{u_1^2 + u_2^2 + \cdots + u_n^2}$

### Skalární součin

$$\langle \mathbf{u}, \mathbf{v} \rangle = u_1 v_1 + u_2 v_2 + \cdots + u_n v_n$$

**Geometrický smysl** — míra zarovnání dvou vektorů ve stejném směru. Formálně:

$$⟨u,v⟩=∥u∥⋅∥v∥⋅cos⁡α$$

Lze si představit jako délku průmětu $\mathbf{u}$  na směr $\mathbf{v}$, vynásobenou délkou $\mathbf{v}$. Z toho plyne vzorec pro úhel (pro odchylku dáme skalární součin do absolutní hodnoty):

$$\cos \alpha = \frac{\langle \mathbf{u}, \mathbf{v} \rangle}{\|\mathbf{u}\| \cdot \|\mathbf{v}\|}$$

- $= 0$ → vektory jsou **kolmé**
- $> 0$ → úhel **ostrý**
- $< 0$ → úhel **tupý**

**Příklad:** $\mathbf{u} = (1, 2, 3)$, $\mathbf{v} = (-2, 3, 1)$:
$\langle \mathbf{u}, \mathbf{v} \rangle = -2 + 6 + 3 = 7$, $\|\mathbf{u}\| = \|\mathbf{v}\| = \sqrt{14}$, $\cos\alpha = \tfrac{7}{14} = \tfrac{1}{2}$, tedy $\alpha = \tfrac{\pi}{3}$.

### Vektorový součin (jen v $\mathbb{R}^3$)

$$\mathbf{u} \times \mathbf{v} = (u_2 v_3 - u_3 v_2,\; u_3 v_1 - u_1 v_3,\; u_1 v_2 - u_2 v_1)$$

Výsledek je kolmý na oba vektory. Velikost = obsah rovnoběžníku. Používá se k nalezení kolmého vektoru zadané velikosti: spočítám $\mathbf{w} = \mathbf{u} \times \mathbf{v}$, pak vynásobím $\frac{\text{požadovaná velikost}}{\|\mathbf{w}\|}$. Určuje normálový vektor roviny (vektor kolmý na rovinu).

### Lineární kombinace a nezávislost

**Lineární kombinace** vektorů $\mathbf{v}_1, \ldots, \mathbf{v}_k$​ je libovolný výraz tvaru:

$$\alpha_1 \mathbf{v}_1 + \alpha_2 \mathbf{v}_2 + \cdots + \alpha_k \mathbf{v}_k, \quad \alpha_i \in \mathbb{K}$$

kde $\alpha_i$ jsou skaláry (koeficienty). Jde tedy o součet libovolných násobků vektorů.

**Lineárně nezávislé** vektory: jediným řešením $\alpha_1 \mathbf{v}_1 + \cdots + \alpha_k \mathbf{v}_k = \mathbf{0}$ je triviální ($\alpha_i = 0$ pro všechna $i$). Intuice: žádný z nich není kombinací ostatních.

**Jak testovat:** zapsat vektory jako řádky matice, eliminovat na schodovitý tvar. Nulový řádek = závislý vektor.

**Příklad:** $(1,2,3)$, $(2,4,6)$, $(1,0,1)$ — po eliminaci:

$$\begin{pmatrix}1&2&3\\2&4&6\\1&0&1\end{pmatrix} \to \begin{pmatrix}1&2&3\\0&0&0\\0&-2&-2\end{pmatrix} \to \begin{pmatrix}1&2&3\\0&-2&-2\\0&0&0\end{pmatrix}$$

Hodnost 2, nulový řádek → **závislé** ($(2,4,6) = 2\cdot(1,2,3)$).

### Normálový a směrový vektor přímky

Pro přímku $ax+by+c=0$ v $\mathbb{R}^2$:
- **Normálový vektor** (kolmý): $\mathbf{n} = (a, b)$
- **Směrový vektor** (rovnoběžný): $\mathbf{u} = (-b, a)$ — otočení $\mathbf{n}$ o 90°

Ověření: $\langle \mathbf{n},\mathbf{u}\rangle = a(-b)+ba = 0$ ✓

---

## 2. Matice

**Matice** je obdélníkové schéma čísel ($m$ řádků, $n$ sloupců). Reprezentuje lineární zobrazení (pro promítnutí vektoru do zobrazení vynásobíme matici s vektorem ve sloupcovém tvaru) — ale slouží i jako soustava rovnic, matice sousednosti grafu apod.

### Operace

**Násobení** $A \cdot B$: matice $k\times n$ krát $n\times p$ = výsledek $k\times p$.
$[AB]_{ij} = \sum_l a_{il} b_{lj}$ — $i$-tý řádek $A$ skalárně s $j$-tým sloupcem $B$.

$$\begin{pmatrix}1&2&3\\4&5&6\end{pmatrix} \cdot \begin{pmatrix}1&2\\3&4\\5&6\end{pmatrix} = \begin{pmatrix}22&28\\49&64\end{pmatrix}$$

Násobení je asociativní a distributivní, ale **obecně nekomutativní** ($AB \neq BA$).

**Transpozice** $A^T$: prohození řádků a sloupců. Platí $|A^T| = |A|$, $(A^T)^T = A$.

### Hodnost

**Hodnost** $\mathrm{rank}(A)$ = počet nenulových řádků po Gaussově eliminaci = počet lineárně nezávislých řádků. Pro $m\times n$ matici platí $\mathrm{rank}(A) \leq \min(m,n)$.

---

## 3. Gaussova eliminace

**K čemu slouží:** řešení soustav lineárních rovnic, výpočet inverzní matice, zjištění hodnosti, testování lineární nezávislosti (napsat všechny testované vektory řádkově do matice).

**Postup:** Soustavu zapíšeme jako rozšířenou matici $[A \mid \mathbf{b}]$ a elementárními řádkovými úpravami převedeme na schodovitý tvar, ze kterého zpětnou substitucí odečteme řešení.

**Elementární úpravy** (nemění hodnost ani řešení):
1. Záměna dvou řádků
2. Násobení řádku nenulovým číslem
3. Přičtení násobku jiného řádku

**Příklad** — soustava $x+2y+z=8$, $2x+y+z=7$, $x+y+2z=8$:

$$\left(\begin{array}{ccc|c}1&2&1&8\\2&1&1&7\\1&1&2&8\end{array}\right) \xrightarrow{R_2-2R_1,\,R_3-R_1} \left(\begin{array}{ccc|c}1&2&1&8\\0&-3&-1&-9\\0&-1&1&0\end{array}\right) \xrightarrow{R_3-\frac{1}{3}R_2} \left(\begin{array}{ccc|c}1&2&1&8\\0&-3&-1&-9\\0&0&\frac{4}{3}&3\end{array}\right)$$

Zpětnou substitucí: $z = \frac{9}{4}$, $y = \frac{9}{4}$, $x = \frac{5}{4}$.

### Tři možné výsledky

| Situace po eliminaci | Výsledek |
|---|---|
| Každá proměnná má pivot, $\mathrm{rank}(A) = \mathrm{rank}(A\mid\mathbf{b}) = n$ | **Jediné řešení** |
| Některá proměnná nemá pivot — $\mathrm{rank}(A) < n$, ale $\mathrm{rank}(A)=\mathrm{rank}(A\mid\mathbf{b})$ | **Nekonečně mnoho řešení** (volné proměnné) |
| Řádek $[0\ 0\ \cdots\ 0 \mid c\neq 0]$, tj. "$0 = c$" — spor | **Žádné řešení** |

**Dimenze prostoru řešení** (rank-nullity theorem):
$$\dim(\ker A) = n - \mathrm{rank}(A)$$

---

## 4. Inverzní matice

**Definice:** $A^{-1}$ je matice splňující $A \cdot A^{-1} = A^{-1} \cdot A = E$.

Existuje **právě tehdy, když** $\det(A) \neq 0$ (matice je regulární).

**Postup (Gauss-Jordan):** Sestavíme schéma $[A \mid E]$ a eliminujeme levou část na jednotkovou matici — pravá část se promění v $A^{-1}$.

**Příklad** pro $A = \begin{pmatrix}1&2\\2&3\end{pmatrix}$:

$$\left(\begin{array}{cc|cc}1&2&1&0\\2&3&0&1\end{array}\right) \xrightarrow{R_2-2R_1} \left(\begin{array}{cc|cc}1&2&1&0\\0&-1&-2&1\end{array}\right) \xrightarrow{-R_2,\;R_1-2R_2} \left(\begin{array}{cc|cc}1&0&-3&2\\0&1&2&-1\end{array}\right)$$

$$A^{-1} = \begin{pmatrix}-3&2\\2&-1\end{pmatrix}$$

Ověření: $A \cdot A^{-1} = \begin{pmatrix}1&2\\2&3\end{pmatrix}\begin{pmatrix}-3&2\\2&-1\end{pmatrix} = \begin{pmatrix}1&0\\0&1\end{pmatrix}$ ✓

---

## 5. Determinant

**Definice:** Skalár přiřazený každé čtvercové matici. Geometricky: $|\det(A)|$ je objem rovnoběžnostěnu tvořeného sloupci (řádky) matice.

- $2\times2$: orientovaný **obsah** rovnoběžníku
- $3\times3$: orientovaný **objem** rovnoběžnostěnu
- $\det > 0$: orientace zachována (rotace); $\det < 0$: orientace obrácena (zrcadlení); $\det = 0$: matice singulární (snižuje dimenzi)

**Determinant jako měřítko transformace:** $|\det(A)|$ říká, kolikrát transformace $A$ zvětší nebo zmenší objemy (plochy). Například $|\det(A)| = 2$ znamená, že každý útvar po transformaci má dvojnásobný obsah/objem.

- $|\det(A)| = 1$ — transformace zachovává objemy (rotace, zkosení)
- $|\det(A)| = 0$ — transformace „zploští" prostor do nižší dimenze; proto $\det = 0 \Rightarrow$ matice není invertibilní (= neexistuje pro ni inverzní matice).

**Příklad:** $A = \begin{pmatrix}2&0\\0&3\end{pmatrix}$ zobrazí jednotkový čtverec (obsah $1$) na obdélník $2\times3$. $\det(A) = 6$ = obsah výsledného obdélníku. ✓

### Výpočet $2\times2$

$$\det\begin{pmatrix}a&b\\c&d\end{pmatrix} = ad - bc \qquad \text{Př: } \det\begin{pmatrix}3&7\\1&-4\end{pmatrix} = -12-7 = -19$$

### Výpočet $3\times3$ — Sarrusovo pravidlo

```
  a b c | a b
  d e f | d e      (+) a·e·i + b·f·g + c·d·h
  g h i | g h      (−) c·e·g + a·f·h + b·d·i
```

### Laplaceův rozvoj (libovolný řád)

Rozvoj podle $i$-tého řádku: $\det(A) = \sum_j a_{ij}(-1)^{i+j} M_{ij}$, kde $M_{ij}$ je minor (det po odebrání řádku $i$ a sloupce $j$).

Znaménkový vzor: $\begin{pmatrix}+&-&+\\-&+&-\\+&-&+\end{pmatrix}$. Vybíráme řádek/sloupec s **nejvíce nulami**.

**Příklad** — $4\times4$ matice (ze zkouškového zadání):

$$B = \begin{pmatrix}1&2&3&4\\1&2&3&0\\1&2&0&0\\1&0&0&0\end{pmatrix}$$

Rozvoj podle 4. řádku (tři nuly, jen $b_{41}=1$):
$\det(B) = 1\cdot(-1)^{4+1}\cdot\det\begin{pmatrix}2&3&4\\2&3&0\\2&0&0\end{pmatrix}$

Rozvoj $3\times3$ podle 3. řádku:
$= (-1)\cdot 2\cdot(-1)^{3+1}\cdot\det\begin{pmatrix}3&4\\3&0\end{pmatrix} = (-1)\cdot 2\cdot(0-12) = \mathbf{24}$

### Klíčové vlastnosti

- Přehození řádků: změní znaménko
- Násobení řádku $c$: det se násobí $c$ (musíme tedy determinant tím číslem vydělit).
- Přičtení násobku řádku: det se **nemění**
- $|E| = 1$, $|A^T| = |A|$, $|AB| = |A|\cdot|B|$
- $\det(A) \neq 0 \Leftrightarrow$ matice invertibilní $\Leftrightarrow$ soustava má jediné řešení

---

## 6. Vektorové prostory a podprostory

**Vektorový prostor** $V$ nad $\mathbb{K}$ — neprázdná množina vektorů s operacemi sčítání vektorů a násobení skalárem splňující 8 axiomů (asociativita součtu, komutativita součtu, existence nulového vektoru (= neutrální prvek), existence opačného vektoru (= inverzní prvek), distributivita skalárního násobku vůči součtu vektorů, distributivita vůči součtu skalárů ($(a+b)v=av+bv$), kompatibilita násobení skalárem ($(ab)v = a(bv)$), existence jednotkového skaláru ($1\cdot v = v$)).

Nejdůležitější důsledek: lineární kombinace prvků $V$ leží opět v $V$.

**Vektorový podprostor** $U \subseteq V$ — neprázdná podmnožina uzavřená na sčítání vektorů a násobení skalárem:
$$\forall a,b\in\mathbb{K},\;\forall v,w\in U:\; av + bw \in U$$
Ekvivalentně: $\mathbf{0}\in U$ (nulový vektor), uzavřenost na sčítání vektorů a na násobení skalárem.

Příklad podprostoru: množina všech vektorů v rovině $\mathbb{R}^2$ ($\mathbb{R}^2$ je zde celý vektorový prostor), které leží na jedné přímce **procházející počátkem**.

**Lineární obal** $\mathrm{span}(\mathbf{v}_1,\ldots,\mathbf{v}_k)$ — množina všech lineárních kombinací; nejmenší podprostor obsahující dané vektory.

**Jádro** $\ker(L) = \{\mathbf{v} \mid L(\mathbf{v}) = \mathbf{0}\}$ — prostor řešení homogenní soustavy $A\mathbf{x}=\mathbf{0}$. Platí věta o dimenzi: $\dim(\ker A) + \mathrm{rank}(A) = n$.

---

## 7. Báze a dimenze

**Báze** podprostoru $V$ — lineárně nezávislá množina vektorů, která $V$ generuje. Každý vektor z $V$ lze vyjádřit jako lineární kombinaci bázových vektorů **jediným způsobem** (jinak by bázové vektory nebyly lineárně nezávislé).

- **Dimenze** $\dim(V)$ = počet vektorů báze (= hodnost matice sestavené z generátorů)
- **Standardní báze** $\mathbb{R}^n$: $e_1=(1,0,\ldots),\, e_2=(0,1,\ldots),\ldots$ (= jednotková matice)
- Bázi najdeme Gaussovou eliminací — nenulové řádky ve schodovitém tvaru

**Souřadnice** vektoru $\mathbf{v}$ v bázi $B = (\mathbf{b}_1, \mathbf{b}_2, \mathbf{b}_3)$: koeficienty $(x,y,z)$ takové, že $\mathbf{v} = x\mathbf{b}_1 + y\mathbf{b}_2 + z\mathbf{b}_3$. Hledáme Gaussovou eliminací na $[\mathbf{b}_1\mid\mathbf{b}_2\mid\mathbf{b}_3\mid\mathbf{v}]$.

**Ortogonální báze** — báze, jejíž vektory jsou vzájemně kolmé:
$$\langle \mathbf{u}_i, \mathbf{u}_j \rangle = 0 \quad \text{pro } i \neq j$$
Výhoda: souřadnice vektoru v ortogonální bázi lze počítat přímo přes skalární součiny, bez soustavy rovnic:
$$x_i = \frac{\langle \mathbf{v}, \mathbf{u}_i \rangle}{\langle \mathbf{u}_i, \mathbf{u}_i \rangle}$$
${\langle \mathbf{u}_i, \mathbf{u}_i \rangle}$ odpovídá druhé mocnině velikosti vektoru $\mathbf{u}_i$.

**Ortonormální báze** — ortogonální báze, kde navíc každý vektor má délku 1: $\|\mathbf{u}_i\| = 1$. Vzorec pro souřadnice se zjednoduší (jmenovatel je 1):
$$x_i = \langle \mathbf{v}, \mathbf{u}_i \rangle$$
Standardní báze $\mathbb{R}^n$ je ortonormální. Převod ortogonální → ortonormální: každý vektor vydělíme jeho normou $\hat{\mathbf{u}}_i = \mathbf{u}_i / \|\mathbf{u}_i\|$.

### Ortogonalizace — Gramův–Schmidtův proces

**Co dělá:** převede libovolnou bázi $(v_1,v_2,v_3)$ na **ortogonální** bázi téhož prostoru.

**Princip:** od každého dalšího vektoru odečteme jeho **kolmé průměty** na už hotové vektory — zbyde jen složka, která je na ně kolmá.

Průmět $v$ na $u$: $\mathrm{proj}_u(v)=\dfrac{\langle v,u\rangle}{\langle u,u\rangle}u$

$$u_1 = v_1, \quad u_2 = v_2 - \frac{\langle v_2,u_1\rangle}{\langle u_1,u_1\rangle}u_1, \quad u_3 = v_3 - \frac{\langle v_3,u_1\rangle}{\langle u_1,u_1\rangle}u_1 - \frac{\langle v_3,u_2\rangle}{\langle u_2,u_2\rangle}u_2$$

**Příklad:** $v_1=(1,1,0)$, $v_2=(1,0,1)$:
- $u_1=(1,1,0)$
- $\langle v_2,u_1\rangle=1$, $\langle u_1,u_1\rangle=2$ → $u_2=(1,0,1)-\frac12(1,1,0)=\left(\frac12,-\frac12,1\right)$
- Kontrola: $\langle u_1,u_2\rangle=\frac12-\frac12+0=0$ ✓
- Směr je důležitý, délka ne → pro další počítání lze vzít $(1,-1,2)$. Ortonormální báze: $\frac1{\sqrt2}(1,1,0)$, $\frac1{\sqrt6}(1,-1,2)$.

> ⚠️ Odečítá se průmět na **už zortogonalizované** vektory $u_i$, ne na původní $v_i$.

**Ortogonální projekce na podprostor:** s ortogonální bází je průmět $v$ součtem průmětů na jednotlivé $u_i$. Je to nejbližší bod podprostoru k $v$ — na tom stojí metoda nejmenších čtverců (T16).

---

## 8. Lineární transformace

**Definice:** Zobrazení $L: V\to W$ z vektorového prostoru $V$ do $W$ je lineární, pokud:
- **Aditivita:** $L(\mathbf{x}+\mathbf{y}) = L(\mathbf{x}) + L(\mathbf{y})$
- **Homogenita:** $L(\alpha\mathbf{x}) = \alpha L(\mathbf{x})$

Zkráceně: $L(\alpha\mathbf{x}+\beta\mathbf{y}) = \alpha L(\mathbf{x})+\beta L(\mathbf{y})$ (zachovává operace sčítání vektorů a násobení skalárem). Vždy platí $L(\mathbf{0}) = \mathbf{0}$.

**Příklady:** rotace, zrcadlení, projekce, škálování, zkosení — vše jsou lineární transformace.

**Vztah k maticím:** Každá lineární transformace $L:\mathbb{R}^n\to\mathbb{R}^m$ je reprezentována maticí $A$ tvaru $m\times n$ tak, že $L(\mathbf{v}) = A\mathbf{v}$.

### Matice rotace

$$R_\phi = \begin{pmatrix}\cos\phi & -\sin\phi \\ \sin\phi & \cos\phi\end{pmatrix}$$

Pro $\phi = 90°$: $R_{90°} = \begin{pmatrix}0&-1\\1&0\end{pmatrix}$

**Příklad:** $R_{90°}\cdot\begin{pmatrix}3\\1\end{pmatrix} = \begin{pmatrix}-1\\3\end{pmatrix}$ — délka se zachová, otočí se o 90° doleva.

**Matice zrcadlení** podle $y=x$: $\begin{pmatrix}0&1\\1&0\end{pmatrix}$, $\det = -1$ (orientace se obrátí).

---

## 9. Matice zobrazení

**Matice zobrazení** $A_L$ reprezentuje lineární transformaci $L:V\to W$ vůči standardní bázi.

**Jak sestavit přímo:** zobrazíme standardní bázové vektory $e_1, e_2, \ldots$ a obrazy zapíšeme jako **sloupce** matice:

$$A_L = \bigl[L(e_1) \mid L(e_2) \mid \cdots \mid L(e_n)\bigr]$$

Pak $L(\mathbf{v}) = A_L \cdot \mathbf{v}$ (vektory jsou sloupcové, násobí se zprava).

### Sestavení matice ze zadaných obrazů (zkoušková úloha)

Zadáno: $f(v_1)=w_1$, $f(v_2)=w_2$, $f(v_3)=w_3$. Hledáme matici $A$.

**Postup:**
1. Zapíšeme vstupní vektory a obrazy **řádkově** do rozšířené matice.
2. Eliminujeme levou část na jednotkovou matici $E$.
3. Pravou část **transponujeme** → matice zobrazení.

*(Transpozice je nutná: eliminací jsme dostali obrazy bázových vektorů jako řádky, ale v $A_L$ musí být jako sloupce.)*

**Příklad** — $f:\mathbb{R}^3\to\mathbb{R}^2$, $f(1,-1,1)=(-3,0)$, $f(1,2,-1)=(0,4)$, $f(0,2,1)=(2,5)$:

$$\left(\begin{array}{ccc|cc}1&-1&1&-3&0\\1&2&-1&0&4\\0&2&1&2&5\end{array}\right) \to \cdots \to \left(\begin{array}{ccc|cc}1&0&0&-2&1\\0&1&0&1&2\\0&0&1&0&1\end{array}\right)$$

$$A = \begin{pmatrix}-2&1\\1&2\\0&1\end{pmatrix}^T = \begin{pmatrix}-2&1&0\\1&2&1\end{pmatrix}$$

Ověření: $A\cdot(1,-1,1)^T = (-3,0)^T$ ✓

---

## 10. Vlastní čísla a vlastní vektory

**Definice:** $\lambda$ je **vlastní číslo** a $\mathbf{v}\neq\mathbf{0}$ je příslušný **vlastní vektor** matice $A$, pokud:
$$A\mathbf{v} = \lambda\mathbf{v}$$

**Geometrický smysl:** vlastní vektor nemění svůj směr po transformaci — pouze se natáhne nebo zkrátí o faktor $\lambda$.

| $\lambda$ | Geometrický efekt |
|---|---|
| $\lambda > 1$ | natažení ve směru $\mathbf{v}$ |
| $0 < \lambda < 1$ | zkrácení ve směru $\mathbf{v}$ |
| $\lambda = 1$ | vektor se nemění |
| $\lambda = -1$ | zrcadlení ve svém směru |
| $\lambda = 0$ | vektor se zobrazí na $\mathbf{0}$; matice je **singulární** |

**Příklad:** Zrcadlení $\mathbb{R}^3$ podle roviny $x=y$ — vektory v rovině mají $\lambda=1$ (zůstanou), normálový vektor $(1,-1,0)$ má $\lambda=-1$ (obrátí se).

### Postup výpočtu

Z podmínky $(A-\lambda E)\mathbf{v}=\mathbf{0}$ plyne (nenulové řešení existuje právě když):
$$\det(A - \lambda E) = 0 \quad \text{(charakteristický polynom)}$$

1. Sestavit a vyřešit charakteristický polynom → kořeny jsou vlastní čísla $\lambda_i$.
2. Pro každé $\lambda_i$ vyřešit soustavu $(A-\lambda_i E)\mathbf{v}=\mathbf{0}$ → vlastní vektory.

**Příklad** — $A = \begin{pmatrix}3&-1\\2&0\end{pmatrix}$:

$$\det(A-\lambda E) = \det\begin{pmatrix}3-\lambda&-1\\2&-\lambda\end{pmatrix} = \lambda^2-3\lambda+2 = (\lambda-1)(\lambda-2) = 0$$

$\lambda_1=1$: $(A-E)\mathbf{v}=\begin{pmatrix}2&-1\\2&-1\end{pmatrix}\mathbf{v}=\mathbf{0}$ → $\mathbf{v}_1=\begin{pmatrix}1\\2\end{pmatrix}$

$\lambda_2=2$: $(A-2E)\mathbf{v}=\begin{pmatrix}1&-1\\2&-2\end{pmatrix}\mathbf{v}=\mathbf{0}$ → $\mathbf{v}_2=\begin{pmatrix}1\\1\end{pmatrix}$

---

## 11. Iterované lineární procesy

**Iterovaný (diskrétní) lineární proces** popisuje vývoj systému v krocích, kde je další stav lineární funkcí předchozího:
$$\mathbf{x}_{k+1}=A\,\mathbf{x}_k\qquad\Rightarrow\qquad\mathbf{x}_k=A^k\mathbf{x}_0$$

**Otázka:** co se stane se stavem pro $k\to\infty$? Odpověď dávají **vlastní čísla**.

### Řešení pomocí vlastních vektorů

Má-li $A$ bázi z vlastních vektorů $\mathbf{v}_1,\ldots,\mathbf{v}_n$, rozložíme počáteční stav a každá složka se vyvíjí samostatně:
$$\mathbf{x}_0=c_1\mathbf{v}_1+\cdots+c_n\mathbf{v}_n\quad\Rightarrow\quad\mathbf{x}_k=c_1\lambda_1^k\mathbf{v}_1+\cdots+c_n\lambda_n^k\mathbf{v}_n$$

**Maticově (diagonalizace):** $A=PDP^{-1}$, kde sloupce $P$ jsou vlastní vektory a $D$ má na diagonále vlastní čísla. Pak $A^k=PD^kP^{-1}$, protože prostřední dvojice $P^{-1}P$ se vyruší, a $D^k$ jen umocní čísla na diagonále.

### Dlouhodobé chování

Rozhoduje **dominantní vlastní číslo** — to s největší absolutní hodnotou (má-li $\mathbf{x}_0$ v jeho směru nenulovou složku):

| $\lvert\lambda_{max}\rvert$ | Chování |
|---|---|
| $<1$ | proces **zaniká**, $\mathbf{x}_k\to\mathbf{0}$ |
| $=1$ (a ostatní menší) | pro $\lambda=1$ se **ustálí** ve směru příslušného vlastního vektoru |
| $>1$ | proces **roste**, v každém kroku zhruba $\lvert\lambda_{max}\rvert$krát |

Směr stavu se přitom blíží směru dominantního vlastního vektoru.

### Příklad 1 — růst populace (Leslieho model)

Populace má dvě věkové skupiny (mladí $m$, dospělí $d$). Každý mladý má průměrně 1 potomka, každý dospělý 4; polovina mladých se dožije dospělosti:
$$\begin{pmatrix}m_{k+1}\\d_{k+1}\end{pmatrix}=\begin{pmatrix}1&4\\\frac12&0\end{pmatrix}\begin{pmatrix}m_k\\d_k\end{pmatrix}$$

- Charakteristický polynom: $(1-\lambda)(-\lambda)-2=\lambda^2-\lambda-2=(\lambda-2)(\lambda+1)$ → $\lambda_1=2$, $\lambda_2=-1$
- Vlastní vektor k $\lambda_1=2$: $(4,1)$

**Závěr:** populace se dlouhodobě v každém období **zdvojnásobuje** a poměr mladých a dospělých se ustálí na $4:1$.

### Příklad 2 — Markovův řetězec

**Markovův proces:** stav je vektor pravděpodobností, další stav závisí **jen na aktuálním**. Matice přechodu je **stochastická**: prvky nezáporné, součet každého **sloupce** je 1. Prvek $a_{ij}$ = pravděpodobnost přechodu ze stavu $j$ do $i$.

Počasí (slunečno, déšť): po slunečném dni je slunečno s pravděpodobností 0,9, po deštivém 0,5.
$$A=\begin{pmatrix}0{,}9&0{,}5\\0{,}1&0{,}5\end{pmatrix}$$

- Stochastická matice má vždy vlastní číslo $\lambda=1$; druhé je zde $0{,}4$.
- **Stacionární rozdělení** = vlastní vektor k $\lambda=1$ se součtem složek 1: $(A-E)\mathbf{v}=\mathbf{0}$ → $-0{,}1s+0{,}5d=0$ → $s=5d$ → $\left(\frac56,\frac16\right)$.

**Závěr:** dlouhodobě je slunečno asi 83 % dní, **bez ohledu na počáteční počasí**. Odchylka od rovnováhy se každý den násobí $0{,}4$.

> **Perronova–Frobeniova věta:** má-li některá mocnina stochastické matice všechny prvky kladné, stacionární rozdělení je jediné a proces k němu konverguje z libovolného počátku. Na tomto principu stojí **PageRank**.

### Příklad 3 — Fibonacciho posloupnost

Lineární rekurenci převedeme na proces tak, že si ve stavu pamatujeme dva členy:
$$\begin{pmatrix}F_{k+1}\\F_k\end{pmatrix}=\begin{pmatrix}1&1\\1&0\end{pmatrix}\begin{pmatrix}F_k\\F_{k-1}\end{pmatrix},\qquad\lambda_{1,2}=\frac{1\pm\sqrt5}2$$

Dominantní vlastní číslo je **zlatý řez** $\varphi\approx1{,}618$ → podíl sousedních členů se mu blíží. Explicitně $F_k=\frac{\lambda_1^k-\lambda_2^k}{\sqrt5}$.

---

## Extra

### Ortogonální matice

$A$ je ortogonální, pokud $A\cdot A^T = E$ (neboli $A^{-1} = A^T$). Ortogonální transformace zachovávají délky a úhly (izometrie). $\det = +1$ → rotace, $\det = -1$ → zrcadlení.

### Operace s podprostory

**Součet** $U+W$: generátory obou podprostorů dáme jako řádky do jedné matice, eliminujeme → nenulové řádky tvoří bázi součtu.

**Průnik** $U\cap W$: hledáme $\mathbf{x} = \alpha_1 u_1 + \alpha_2 u_2 = \beta_1 w_1 + \beta_2 w_2$, tj. $\alpha_1 u_1 + \alpha_2 u_2 - \beta_1 w_1 - \beta_2 w_2 = \mathbf{0}$. Vyřešíme, koeficienty $\alpha_i$ dosadíme zpět.

### Euklidovský prostor — vzdálenosti

**Vzdálenost bodu $A$ od roviny** $ax+by+cz=d$:
$$d = \frac{|ax_A + by_A + cz_A - d|}{\sqrt{a^2+b^2+c^2}}$$

Nebo: pata kolmice $B = A + t\mathbf{n}$ kde $\mathbf{n}=(a,b,c)$, dosadíme do rovnice roviny, najdeme $t$, vzdálenost $= |t|\cdot\|\mathbf{n}\|$.

### Afinní transformace vs. lineární transformace

| | Lineární | Afinní |
|---|---|---|
| Tvar | $T(\mathbf{x}) = A\mathbf{x}$ | $T(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$ |
| Zachovává $\mathbf{0}$? | Ano ($L(\mathbf{0})=\mathbf{0}$) | Ne (pokud $\mathbf{b}\neq\mathbf{0}$) |
| Zachovává lin. kombinace? | Ano | Ne (jen afinní kombinace) |
| Příklad | rotace, projekce | posunutí + rotace |

