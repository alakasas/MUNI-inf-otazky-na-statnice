# T15 — Principy strojového učení

> **Zadání:** Učení s učitelem a bez učitele. Proces trénování modelů a vyhodnocování výsledků. Učení rozhodovacích stromů. Metoda k nejbližších sousedů. (Naivní) Bayesovský klasifikátor, logistická regrese. Detekce anomálií. *(IB031)*

> **Nutné minimum** *(odhad podle zadání otázky, ne podle celého předmětu)*
> - rozdíl **s učitelem / bez učitele** s příklady, klasifikace a regrese
> - trénovací, validační a testovací data, křížová validace, **přeučení**
> - matice záměn, accuracy, precision, recall, F1 a proč accuracy někdy klame
> - rozhodovací strom: algoritmus ID3, výběr atributu, prořezávání
> - kNN včetně volby $k$; naivní Bayes na malém příkladu; logistická regrese (sigmoida, lineární hranice)
> - detekce anomálií: co to je a **přehled přístupů** po jedné větě
>
> SVM, jádrové metody, ensemble metody a statistické testy z IB031 v zadání nejsou.

---

## 1. Co je strojové učení

**Strojové učení (ML)** — systém se zlepšuje v řešení úlohy na základě **dat (zkušenosti)**, místo aby mu programátor zadal explicitní pravidla.

```
Klasické programování:   data + pravidla  → výsledky
Strojové učení:          data + výsledky  → pravidla (model)
```

**Základní pojmy:**

| Pojem | Význam | Příklad (spam) |
|---|---|---|
| **Příklad (instance)** | jeden objekt popsaný příznaky | jeden e-mail |
| **Příznak (feature, atribut)** | měřitelná vlastnost | počet odkazů, výskyt slova „výhra" |
| **Cílová hodnota (label)** | to, co chceme předpovědět | spam / není spam |
| **Model** | funkce $h$: příznaky → predikce | rozhodovací strom |
| **Parametry** | hodnoty, které se model **naučí** | váhy $\vec w$ |
| **Hyperparametry** | hodnoty, které **nastavíme my** | $k$ u kNN, hloubka stromu |

**Typy příznaků:** numerické (věk), kategoriální/nominální (barva), ordinální (malý < střední < velký).

---

## 2. Učení s učitelem a bez učitele

| | S učitelem (supervised) | Bez učitele (unsupervised) |
|---|---|---|
| Data | dvojice $(\vec x, y)$ — známe správnou odpověď | jen $\vec x$ |
| Cíl | naučit se zobrazení $\vec x\mapsto y$ | najít strukturu v datech |
| Úlohy | **klasifikace** ($y$ je třída), **regrese** ($y$ je číslo) | **shlukování**, detekce anomálií, redukce dimenze |
| Algoritmy | rozhodovací stromy, kNN, naivní Bayes, logistická a lineární regrese, neuronové sítě | k-means, hierarchické shlukování, PCA |
| Vyhodnocení | porovnání se správnou odpovědí | obtížnější, není „správná" odpověď |

**Další typy:** *posilované učení (reinforcement)* — agent se učí z odměn za akce; *učení s částečným učitelem (semi-supervised)* — jen část dat má label.

> ⚠️ **Logistická regrese je klasifikace**, ne regrese, navzdory názvu.

---

## 3. Proces trénování

```
1. Sběr dat → 2. Předzpracování → 3. Rozdělení dat → 4. Trénování
        → 5. Validace, ladění hyperparametrů ⟲ → 6. Test → 7. Nasazení a sledování
```

### Předzpracování

- **Chybějící hodnoty** — vynechat řádek, nebo doplnit (průměr, medián, nejčastější hodnota)
- **Kategoriální příznaky** — one-hot kódování (barva → 3 binární sloupce)
- **Škálování** — min-max $x'=\frac{x-\min}{\max-\min}$, nebo standardizace $x'=\frac{x-\mu}{\sigma}$. Nutné pro kNN a metody s gradientním sestupem, stromy ho nepotřebují.

> ⚠️ **Únik dat (data leakage):** parametry předzpracování ($\mu$, $\sigma$, …) se počítají **jen z trénovací množiny**, na testovací se pouze použijí.

### Rozdělení dat

| Množina | K čemu | Typicky |
|---|---|---|
| **Trénovací** | učení parametrů | 60–80 % |
| **Validační** | volba modelu a hyperparametrů | 10–20 % |
| **Testovací** | závěrečný odhad kvality, použije se **jednou** | 10–20 % |

**Proč nestačí jedna množina:** model hodnocený na datech, ze kterých se učil, může být „dokonalý" jen proto, že se je naučil nazpaměť. Zajímá nás **generalizace** — chování na nových datech.

**Křížová validace ($k$-fold):** data se rozdělí na $k$ částí; $k$krát trénujeme na $k-1$ částech a vyhodnotíme na zbylé, výsledky zprůměrujeme. Spolehlivější u malých dat, ale $k$krát dražší. **Stratifikace** zachová v každé části poměr tříd. **Leave-one-out** je krajní případ $k=n$.

```
4-fold:   [VAL][trn][trn][trn]
          [trn][VAL][trn][trn]
          [trn][trn][VAL][trn]
          [trn][trn][trn][VAL]
```

### Přeučení a podučení

| | Podučení (underfitting) | Přeučení (overfitting) |
|---|---|---|
| Příčina | model je příliš jednoduchý | model je příliš složitý, naučil se i šum |
| Chyba na trénovacích | vysoká | **nízká** |
| Chyba na validačních | vysoká | **vysoká** |
| Náprava | složitější model, více příznaků | více dat, regularizace, prořezávání, jednodušší model, early stopping |

```
chyba
  │\                          validační chyba
  │ \  \                   __/
  │  \  \__            ___/
  │   \    \____  ____/
  │    \        \/  ← optimum
  │     \________
  │              \__________   trénovací chyba
  └──────────────────────────→ složitost modelu
   podučení          přeučení
```

**Bias–variance tradeoff:** jednoduchý model má velké systematické zkreslení (bias), složitý velkou citlivost na konkrétní trénovací data (variance). Hledáme rovnováhu.

---

## 4. Vyhodnocování výsledků

### Matice záměn (confusion matrix)

| | Predikce: pozitivní | Predikce: negativní |
|---|---|---|
| **Skutečnost: pozitivní** | TP (true positive) | FN (false negative) |
| **Skutečnost: negativní** | FP (false positive) | TN (true negative) |

| Metrika | Vzorec | Otázka |
|---|---|---|
| **Accuracy** (správnost) | $\frac{TP+TN}{TP+TN+FP+FN}$ | Kolik predikcí je správně? |
| **Precision** (přesnost) | $\frac{TP}{TP+FP}$ | Když řeknu „pozitivní", jak často mám pravdu? |
| **Recall** (úplnost, senzitivita) | $\frac{TP}{TP+FN}$ | Kolik skutečně pozitivních jsem našel? |
| **Specificita** | $\frac{TN}{TN+FP}$ | Kolik negativních jsem správně poznal? |
| **F1** | $2\cdot\frac{P\cdot R}{P+R}$ | harmonický průměr precision a recall |

**Příklad:** $TP=40$, $FN=20$, $FP=10$, $TN=130$:
accuracy $=\frac{170}{200}=0{,}85$; precision $=\frac{40}{50}=0{,}8$; recall $=\frac{40}{60}\approx0{,}667$; F1 $\approx0{,}727$.

> ⚠️ **Accuracy klame u nevyvážených dat.** Je-li 99 % transakcí v pořádku, model „vždy v pořádku" má accuracy 99 %, ale recall 0 — neodhalí žádný podvod.

**Kdy co preferovat:** vysoký **recall**, když je drahé něco přehlédnout (screening nemoci). Vysoká **precision**, když je drahý falešný poplach (spamový filtr nesmí zahodit důležitý e-mail).

**ROC křivka** — závislost TPR (recall) na FPR ($=1-$specificita) při změně rozhodovacího prahu. **AUC** = plocha pod ní: 1 = dokonalý model, 0,5 = náhodné hádání.

**Metriky pro regresi:** MSE $=\frac1n\sum(y_i-\hat y_i)^2$, RMSE $=\sqrt{\text{MSE}}$, MAE $=\frac1n\sum|y_i-\hat y_i|$, koeficient determinace $R^2$.

---

## 5. Rozhodovací stromy

**Rozhodovací strom** klasifikuje posloupností otázek na příznaky: vnitřní uzel = test příznaku, větev = výsledek testu, list = třída.

```
            Počasí?
        /      |       \
   slunečno  zataženo   déšť
      │        │          │
  Vlhkost?    ANO       Vítr?
  /     \              /    \
vysoká normální     silný  slabý
  NE     ANO          NE    ANO
```

### Algoritmus ID3 (hladový, shora dolů)

```
ID3(příklady, příznaky):
    if všechny příklady mají stejnou třídu: vrať list s touto třídou
    if příznaky = ∅:                        vrať list s většinovou třídou
    A = příznak s největším poklesem nečistoty (viz níže)
    vytvoř uzel s testem A
    for každou hodnotu v příznaku A:
        S_v = příklady s A = v
        if S_v = ∅: list s většinovou třídou rodiče
        else:       podstrom ID3(S_v, příznaky \ {A})
```

### Výběr atributu — Giniho index

Chceme atribut, po jehož použití budou vzniklé skupiny co „nejčistší", ideálně s jedinou třídou. **V IB031 se počítá s Giniho indexem**, je na ruční výpočet jednodušší.

**Giniho index (nečistota)** množiny $D$, kde $p_c$ je podíl třídy $c$:
$$Gini(D)=1-\sum_cp_c^2$$
**Intuice:** pravděpodobnost, že dva nezávisle vybrané příklady patří do různých tříd. Jedna třída → $0$, dvě třídy půl na půl → $0{,}5$.

**Pokles nečistoty** při rozdělení podle atributu $A$:
$$ImpDec(D,A)=Gini(D)-\sum_{v}\frac{|D_v|}{|D|}\,Gini(D_v)$$
Vybereme atribut s **největším** poklesem.

**Příklad:** 14 dní, hrálo se 9×, nehrálo 5×: $Gini(D)=1-\left(\frac9{14}\right)^2-\left(\frac5{14}\right)^2\approx0{,}459$.

| Počasí | Hrálo / nehrálo | $Gini$ |
|---|---|---|
| slunečno | 2 / 3 | $1-0{,}4^2-0{,}6^2=0{,}48$ |
| zataženo | 4 / 0 | $0$ |
| déšť | 3 / 2 | $0{,}48$ |

$$ImpDec=0{,}459-\left(\tfrac5{14}\cdot0{,}48+\tfrac4{14}\cdot0+\tfrac5{14}\cdot0{,}48\right)\approx0{,}116$$

Pro vlhkost vyjde $\approx0{,}092$, pro vítr $\approx0{,}031$ → do kořene dáme **počasí**.

### Alternativa — entropie a informační zisk

Stejný postup, jen se nečistota měří **entropií** $H(D)=-\sum_cp_c\log_2p_c$ (jedna třída → 0, půl na půl → 1). Pokles entropie se nazývá **informační zisk**. V příkladu výše: $H(D)\approx0{,}940$, zisk počasí $\approx0{,}247$, větru $\approx0{,}048$ — vybere se tentýž atribut.

**Numerické příznaky:** test tvaru $x\leq t$; práh $t$ se vybírá z hodnot v datech stejným kritériem.

> ⚠️ Informační zisk zvýhodňuje příznaky s mnoha hodnotami (rodné číslo rozdělí data dokonale, ale nic neříká). C4.5 to řeší normalizací — **gain ratio**.

### Přeučení a prořezávání (pruning)

Strom rostoucí bez omezení se naučí trénovací data nazpaměť.
- **Pre-pruning** — zastavit růst včas (max. hloubka, min. počet příkladů v listu, min. zisk)
- **Post-pruning** — nechat vyrůst celý strom a pak nahrazovat podstromy listy, dokud se výsledek na **validační** množině zlepšuje. V praxi bývá úspěšnější, protože těžko předem poznáme, kdy růst zastavit.

**Výhody:** snadno interpretovatelný, nevyžaduje škálování, zvládá numerické i kategoriální příznaky, rychlá predikce. **Nevýhody:** sklon k přeučení, nestabilita (malá změna dat → jiný strom), hranice rovnoběžné s osami, hladová volba nezaručí optimální strom.

---

## 6. Metoda k nejbližších sousedů (kNN)

**Princip:** nový příklad dostane třídu, kterou má **většina z $k$ nejbližších** trénovacích příkladů. U regrese se bere průměr jejich hodnot.

**Líné učení (lazy):** trénování jen uloží data, veškerá práce probíhá při predikci. Naivně $O(n\cdot d)$ na jeden dotaz ($n$ příkladů, $d$ příznaků); urychlují k-d stromy.

**Metriky vzdálenosti:**

| Metrika | Vzorec | Použití |
|---|---|---|
| Eukleidovská | $\sqrt{\sum(x_i-y_i)^2}$ | výchozí pro numerická data |
| Manhattanská | $\sum\lvert x_i-y_i\rvert$ | mřížka, menší vliv odlehlých hodnot |
| Hammingova | počet lišících se pozic | kategoriální data |

**Příklad:** třída A: $(1,1),(2,1),(1,3)$; třída B: $(5,4),(6,5)$. Nový bod $(3,2)$, $k=3$.
Vzdálenosti: $(2,1)\to\sqrt2$; $(1,1)\to\sqrt5$; $(1,3)\to\sqrt5$; $(5,4)\to\sqrt8$; $(6,5)\to\sqrt{18}$. Tři nejbližší jsou všechny A → **A**.

**Volba $k$** (hyperparametr, volí se validací):
- malé $k$ → citlivé na šum, **přeučení** (pro $k=1$ je trénovací chyba 0)
- velké $k$ → vyhlazená hranice, **podučení** (pro $k=n$ vždy většinová třída)
- u dvou tříd volit **liché** $k$, aby nevznikla remíza

> ⚠️ **Škálování je nutné.** Příznak „plat" (desítky tisíc) by zcela přehlušil „věk" (desítky).

> ⚠️ **Prokletí dimenzionality:** ve vysoké dimenzi jsou si všechny body podobně vzdálené a pojem „nejbližší" ztrácí význam.

---

## 7. Bayesovský klasifikátor

**Princip:** vyber třídu s nejvyšší aposteriorní pravděpodobností (**MAP**):
$$\hat c=\arg\max_cP(c\mid\vec x)=\arg\max_c\frac{P(\vec x\mid c)P(c)}{P(\vec x)}=\arg\max_cP(\vec x\mid c)\,P(c)$$

Jmenovatel $P(\vec x)$ je pro všechny třídy stejný → pro rozhodnutí ho nepotřebujeme.

**Problém obecného Bayese:** odhadnout $P(x_1,\ldots,x_d\mid c)$ vyžaduje pravděpodobnost každé kombinace příznaků — pro $d$ binárních příznaků řádově $2^d$ parametrů na třídu.

### Naivní předpoklad

**Příznaky jsou podmíněně nezávislé při dané třídě:**
$$P(\vec x\mid c)=\prod_{i=1}^dP(x_i\mid c)\qquad\Rightarrow\qquad\hat c=\arg\max_cP(c)\prod_iP(x_i\mid c)$$

Stačí $d$ parametrů na třídu. V praxi předpoklad většinou neplatí („naivní"), klasifikace přesto často funguje dobře — stačí, aby správná třída vyšla *největší*, pravděpodobnosti nemusí být přesné.

**Trénování** = spočítání relativních četností: $P(c)=\frac{n_c}{n}$, $P(x_i=v\mid c)=\frac{n_{c,v}}{n_c}$.

**Příklad — spam.** $P(S)=0{,}4$, $P(H)=0{,}6$ (H = běžná pošta).

| | spam | běžná pošta |
|---|---|---|
| $P(\text{„výhra"}\mid c)$ | 0,6 | 0,05 |
| $P(\text{„schůzka"}\mid c)$ | 0,1 | 0,5 |

E-mail obsahuje „výhra", neobsahuje „schůzka":
- spam: $0{,}4\cdot0{,}6\cdot(1-0{,}1)=0{,}216$
- běžná: $0{,}6\cdot0{,}05\cdot(1-0{,}5)=0{,}015$

→ **spam**, s pravděpodobností $\frac{0{,}216}{0{,}216+0{,}015}\approx0{,}935$.

**Praktické úpravy:**
- **Laplaceovo vyhlazení:** hodnota, která se v trénovacích datech u třídy nevyskytla, by celý součin vynulovala. Proto $P(x_i=v\mid c)=\frac{n_{c,v}+1}{n_c+|V_i|}$, kde $|V_i|$ je počet možných hodnot příznaku.
- **Logaritmy:** součin mnoha malých čísel podteče → maximalizujeme $\log P(c)+\sum\log P(x_i\mid c)$.
- **Spojité příznaky:** $P(x_i\mid c)$ modelujeme normálním rozdělením (Gaussian NB).

---

## 8. Logistická regrese

**Cíl:** binární klasifikace s výstupem **pravděpodobnost** třídy 1.

**Myšlenka:** lineární kombinace příznaků může být libovolné reálné číslo → „zmáčkneme" ji do $(0,1)$ **sigmoidou**:
$$P(y=1\mid\vec x)=\sigma(\vec w\cdot\vec x+w_0),\qquad\sigma(z)=\frac1{1+e^{-z}}$$

```
σ(z)
 1 |            _______
   |          /
0,5|- - - - -/          σ(0) = 0,5
   |        /
 0 |_______/
   +---------0---------> z
```

**Rozhodnutí:** třída 1, pokud $\sigma(z)\geq0{,}5$, tj. $\vec w\cdot\vec x+w_0\geq0$. Rozhodovací hranice je **nadrovina** → jde o **lineární klasifikátor**.

**Interpretace:** $\ln\frac{p}{1-p}=\vec w\cdot\vec x+w_0$ — logaritmus šance je lineární. Zvýšení $x_i$ o 1 vynásobí šanci číslem $e^{w_i}$.

**Příklad:** $P(\text{složí zkoušku})=\sigma(-3+h)$, $h$ = hodiny učení. Pro $h=4$: $\sigma(1)\approx0{,}73$; pro $h=3$: $\sigma(0)=0{,}5$.

### Trénování

Hledáme váhy s **maximální věrohodností** dat, což je totéž co minimalizace **křížové entropie** (log loss):
$$E(\vec w)=-\sum_{i=1}^n\left[y_i\ln p_i+(1-y_i)\ln(1-p_i)\right],\qquad p_i=\sigma(\vec w\cdot\vec x_i+w_0)$$

Vzorec pro minimum v uzavřeném tvaru neexistuje, ale $E$ je **konvexní** → gradientní sestup najde globální minimum:
$$\frac{\partial E}{\partial w_j}=\sum_i(p_i-y_i)\,x_{ij},\qquad\vec w\leftarrow\vec w-\varepsilon\nabla E$$

**Proč ne lineární regrese:** její výstup není omezen na $[0,1]$ a odlehlé body posunou hranici.

**Více tříd:** *one-vs-rest*, nebo **softmax** $P(c\mid\vec x)=\frac{e^{z_c}}{\sum_je^{z_j}}$.

---

## 9. Detekce anomálií

**Anomálie (outlier)** — příklad, který se výrazně odlišuje od většiny dat. Využití: podvodné platby, síťové útoky, poruchy strojů, chyby měření.

**Proč ne běžná klasifikace:** anomálií je velmi málo a nové typy předem neznáme. Většinou se proto učíme, jak vypadá **normální stav**, a hlásíme odchylky.

| Režim | Data |
|---|---|
| S učitelem | známe normální i anomální příklady → nevyvážená klasifikace |
| S částečným učitelem | jen normální příklady → model normálního stavu |
| Bez učitele | bez labelů, předpokládáme, že anomálií je málo |

**Přístupy k detekci bez učitele:**

| Přístup | Anomálie je bod, který… | Příklad metody | Slabina |
|---|---|---|---|
| **Statistický** | má malou pravděpodobnost v modelu dat | $z$-skóre $\left\lvert\frac{x-\mu}\sigma\right\rvert\geq c$, krabicový graf | musíme znát typ rozdělení |
| **Podle vzdálenosti** | má daleko ke svému $k$-tému nejbližšímu sousedovi | kNN skóre | nebere v úvahu různou hustotu dat |
| **Podle hustoty** | leží v **řidším** okolí než jeho sousedé | LOF | volba $k$ |
| **Shlukováním** | nepatří silně do žádného shluku | vzdálenost od centroidu v k-means | závisí na počtu shluků, anomálie shluky zkreslují |
| **Autoenkodér** | neuronová síť ho po kompresi špatně **zrekonstruuje** | velká rekonstrukční chyba | potřebuje hodně dat; vhodný pro obrázky a text |

**LOF (Local Outlier Factor)** = průměrná hustota okolí sousedů vydělená hustotou okolí bodu. $\approx1$ → podobná hustota jako u sousedů, výrazně $>1$ → anomálie.

**Autoenkodér** se skládá z *enkodéru* (zmenší vstup na krátkou reprezentaci) a *dekodéru* (obnoví původní vstup). Naučí se na normálních datech, neobvyklý vstup proto obnoví špatně.

**Příklad (IQR):** data $\{10,12,12,13,14,15,40\}$, $Q_1=12$, $Q_3=15$, $IQR=3$ → meze $[7{,}5;\ 19{,}5]$ → 40 je anomálie. *(Definice kvartilů se v literatuře mírně liší.)*

> ⚠️ Průměr a směrodatná odchylka jsou samy ovlivněny odlehlými hodnotami, u malých dat proto může $z$-skóre anomálii zamaskovat. Medián a IQR jsou robustní.

**Typy anomálií:** *bodová* (jedna platba 500 000 Kč), *kontextová* (30 °C je normální v červenci, ne v lednu), *kolektivní* (jednotlivě běžné události, dohromady podezřelé).

---

## 10. Srovnání klasifikátorů

| | Rozhodovací strom | kNN | Naivní Bayes | Logistická regrese |
|---|---|---|---|---|
| Trénování | střední | žádné | velmi rychlé | iterativní |
| Predikce | rychlá | **pomalá** | rychlá | rychlá |
| Hranice | po částech rovnoběžná s osami | libovolná | často lineární | lineární |
| Škálování příznaků | ne | **ano** | ne | doporučeno |
| Interpretovatelnost | vysoká | nízká | střední | vysoká (váhy) |
| Hlavní slabina | přeučení | velká data, dimenze | předpoklad nezávislosti | jen lineární hranice |

---

## Extra

### LOF podrobněji

$k\text{-}distance(B)$ = vzdálenost $B$ od jeho $k$-tého souseda; $reach_k(A,B)=\max\{k\text{-}distance(B),\,d(A,B)\}$. Lokální hustota $lrd_k(A)$ je převrácená hodnota průměrné dosažitelné vzdálenosti $A$ od jeho $k$ sousedů. $LOF_k(A)$ = průměr $lrd_k$ sousedů $/\ lrd_k(A)$.

**Příklad:** $A=5$, $B=2$, $C=1$, $D=0$, $k=2$: $lrd(A)=\frac27$, $lrd(B)=\frac23$, $lrd(C)=\frac12$, $lrd(D)=\frac23$ → $LOF(A)=\frac{(2/3+1/2)/2}{2/7}\approx2{,}04$, tedy anomálie. Pro $C$ vyjde $\frac{2/3}{1/2}\approx1{,}33$.

### Ensemble metody

- **Bagging** — mnoho modelů na náhodných výběrech dat (s vracením), rozhoduje hlasování; snižuje varianci. **Náhodný les** = bagging stromů + náhodný výběr příznaků v každém uzlu.
- **Boosting** — modely se učí postupně, každý opravuje chyby předchozích (AdaBoost, XGBoost).

### MLE a MAP

**MLE** hledá parametry maximalizující $P(\text{data}\mid\theta)$. **MAP** maximalizuje $P(\theta\mid\text{data})\propto P(\text{data}\mid\theta)P(\theta)$, přidává tedy apriorní znalost. Laplaceovo vyhlazení lze chápat jako apriorní předpoklad.

### Regularizace

K chybové funkci přidáme penalizaci velkých vah: **L2** (ridge) $\lambda\sum w_j^2$ váhy zmenšuje, **L1** (lasso) $\lambda\sum|w_j|$ některé vynuluje, a tím vybírá příznaky.

### No free lunch

Žádný algoritmus není nejlepší na všech úlohách. Proto se modely porovnávají na validačních datech konkrétního problému.
