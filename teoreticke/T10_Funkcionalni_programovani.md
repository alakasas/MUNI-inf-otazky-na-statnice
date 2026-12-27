# T10 — Funkcionální programování

> **Zadání:** Funkcionální programovací paradigma (princip výpočtu, redukční krok, redukční strategie a jejich vlastnosti, příklady). Funkce vyšších řádů a jejich využití. Nepojmenované funkce. Schopnost elementárního programování v Haskellu. *(IB015)*

---

## 1. Funkcionální paradigma

### Paradigmata programování
 
Programovací paradigmata se dělí na dvě hlavní větve:
 
- **Imperativní** — program popisuje *jak* výpočet provést: posloupnost příkazů, které mění stav. Příklady: C, Java, Python.
- **Deklarativní** — program popisuje *co* se má vypočítat, ne jak.
  - **Funkcionální** — výpočet jako vyhodnocování funkcí (Haskell)
  - **Logické** — výpočet jako odvozování z faktů a pravidel (Prolog)

### Funkcionální programování
 
Funkcionální programování je deklarativní paradigma, kde jsou **funkce** základními stavebními kameny. Důraz je kladen na **čisté funkce**, **imutabilitu** a **funkce vyšších řádů**.
 
Oproti imperativnímu přístupu:
 
| | Imperativní | Funkcionální (Haskell) |
|---|---|---|
| Základní jednotka | Příkaz (statement) | Výraz (expression) |
| Stav | Mutable proměnné | Immutable hodnoty |
| Řízení toku | Cykly (for, while) | Rekurze |
| Vedlejší efekty | Běžné | Oddělené typovým systémem |
| Vyhodnocování | Striktní | Líné |
 
### Princip výpočtu
 
Ve funkcionálním paradigmatu je **program výraz** a **výpočet je posloupnost redukčních kroků**, které výraz postupně zjednodušují, dokud nedosáhne **normální formy** (výsledku).
 
Základním krokem je **beta-redukce** — aplikace funkce na argument — argument se substituuje za formální parametr v těle funkce:
 
$$(\lambda x \to x + 1) \; 3 \;\rightsquigarrow\; 3 + 1 \;\rightsquigarrow\; 4$$
Kdy (a zda vůbec) se argument vyhodnotí závisí na redukční strategii.

Oproti imperativnímu modelu (kde výpočet = změna stavu paměti krok za krokem) zde neexistuje žádný globální stav — výsledek závisí výhradně na vstupních hodnotách. Totéž platí pro **čisté funkce**: pro stejné argumenty vždy vrátí stejný výsledek.

Funkcionální přístup se hodí zejména pro transformaci dat, paralelní výpočty (všechno jsou čisté funkce a nemáme žádný globální/sdílený stav) a situace, kde chceme vyloučit vedlejší efekty — imperativní je přirozenější pro systémové programování nebo tam, kde je sdílený stav nezbytný.

---

## 2. Redukce

**Výraz** je syntaktická konstrukce, která se vyhodnotí na hodnotu (vše v Haskellu je výraz).

**Redex** (*reducible expression*) je podvýraz, který *lze* zredukovat — typicky aplikace funkce na argument. Je to vstup do redukčního kroku.
 
**Redukční krok** = nahrazení redexu jednodušším výrazem. Ve výrazu může existovat více redexů najednou — například ve výrazu $f(g(3))$ jsou redexem jak $f(g(3))$, tak $g(3)$.

**Normální forma** = výraz, který již nelze redukovat (výsledná hodnota). Ne každý výraz normální formu má — výpočet může divergovat (zacyklit).

Příklad, kde $f(x) = x + 8$, $g(x) = x \cdot 5$:

$$f(g(3)) \;\rightsquigarrow\; g(3) + 8 \;\rightsquigarrow\; 3 \cdot 5 + 8 \;\rightsquigarrow\; 15 + 8 \;\rightsquigarrow\; 23$$

---

## 3. Redukční strategie

**Redukční strategie** je předpis určující, který redex se zredukuje v každém kroku. Ve výrazu může existovat více redexů současně — různé strategie vybírají různé, a tím se liší chováním. Pokud ale výpočet skončí, výsledek je dle Churchovy-Rosserovy věty stejný.

### Striktní (eager / call-by-value)
Vyhodnocuje **zevnitř ven** — nejprve argumenty, pak funkce. Používá: Java, Python, C.

$$f(g(3)) \rightsquigarrow f(3{\cdot}5) \rightsquigarrow f(15) \rightsquigarrow 23$$

**Problém:** Pokud argument diverguje, diverguje celý výpočet — i když funkce argument vůbec nepoužije.

### Normální (call-by-name)
Vyhodnocuje **zvenku dovnitř** — nejprve funkce, argumenty až když jsou potřeba.

$$f(g(3)) \rightsquigarrow g(3)+8 \rightsquigarrow (3{\cdot}5)+8 \rightsquigarrow 15+8 \rightsquigarrow 23$$

**Výhoda:** Pokud funkce argument nepoužije, vůbec se nevyhodnotí → bezpečnější.  
**Nevýhoda:** Stejný argument může být vyhodnocen vícekrát (pokud ho funkce použije vícekrát).

### Líná (lazy / call-by-need) — Haskell
Normální strategie + **sdílení výsledků** (memoizace). Argument se vyhodnotí nejvýše jednou.

```
double (2*3)
-- normální:  (2*3)+(2*3) → 6+(2*3) → 6+6 → 12   [výpočet 2*3 proveden 2×]
-- líná:      (2*3)+(2*3) → 6+6 → 12              [výpočet 2*3 proveden 1×, výsledek sdílen]
```

Klíčová schopnost líné a normální strategie: práce s **nekonečnými datovými strukturami**.

### Příklad: striktní zacyklí, normální/líná ne

```haskell
const42 x = 42      -- x ignoruje

const42 loop        -- striktní: vyhodnoť loop → ∞ (zacyklení)
                    -- normální/líná: x se ignoruje → 42

-- obecně funkce const v Haskellu vrací vždy první hodnotu, druhou vždy zahodí
const :: a -> b -> a
const x y = x

const 1 undefined   -- ~~>* 1, druhý argument se nevyhodnotí
```

### Srovnání
| Strategie | Pořadí           | Bezpečnost       | Stejný argument použit vícekrát |
| --------- | ---------------- | ---------------- | ------------------------------- |
| Striktní  | zevnitř          | nejméně bezpečná |                                 |
| Normální  | zvenku           | nejbezpečnější   | vyhodnocen znovu pokaždé        |
| Líná      | zvenku + sdílení | nejbezpečnější   | vyhodnocen 1× (výsledek sdílen) |

---

## 4. Churchova-Rosserova věta

> Výsledek ukončeného výpočtu **nezávisí na redukční strategii** — pokud výpočet skončí, výsledek je vždy stejný.

Věta nevylučuje různou délku výpočtu ani zacyklení jedné strategie při skončení jiné.

**Perpetualita:** Pokud se výpočet zacyklí při *nějaké* strategii → zacyklí se i se striktní.  
**Normalizace:** Pokud výpočet skončí při *nějaké* strategii → skončí i s normální.

---

## 5. Funkce vyšších řádů

**Funkce vyšších řádů** jsou funkce, které berou jinou funkci jako argument nebo vrací funkci jako výsledek. Umožňují abstrakci a znovupoužití kódu.

Jsou možné proto, že ve funkcionálním programování jsou funkce **first-class values** — zachází se s nimi jako s jakoukoliv jinou hodnotou: lze je předat jako argument nebo vrátit jako výsledek nebo uložit do proměnné. Bez toho by nešlo napsat obecné funkce jako `map` nebo `filter` — museli bychom psát zvláštní verzi pro každý konkrétní případ (jednou pro zdvojení, jednou pro negaci, atd.). Funkce vyšších řádů tento opakující se vzor abstrahují do jedné obecné definice.

`foldl` a `foldr` jsou obzvlášť silné — jde o obecný vzor průchodu seznamem, ze kterého lze odvodit prakticky jakoukoliv akumulaci, včetně `map` a `filter`.
### `map`
Aplikuje funkci na každý prvek seznamu:

```haskell
map :: (a -> b) -> [a] -> [b]
map _ []     = []
map f (x:xs) = f x : map f xs

map (*2) [1,2,3]    -- ~~>* [2,4,6]
map even [3,4,5]    -- ~~>* [False,True,False]
```

### `filter`
Vrátí prvky splňující predikát:

```haskell
filter :: (a -> Bool) -> [a] -> [a]

filter odd [1,2,3]         -- ~~>* [1,3]
filter (>3) [1,2,3,4,5]   -- ~~>* [4,5]
```

### `foldl` / `foldr`
Skládají prvky seznamu do jedné hodnoty.

```haskell
foldl :: (b -> a -> b) -> b -> [a] -> b   -- skládá zleva
foldr :: (a -> b -> b) -> b -> [a] -> b   -- skládá zprava
```

$$\text{foldl } f \; z \; [x_1,x_2,x_3] = f(f(f(z,x_1),x_2),x_3)$$
$$\text{foldr } f \; z \; [x_1,x_2,x_3] = f(x_1,f(x_2,f(x_3,z)))$$

```haskell
foldl (+) 0 [1,2,3]    -- ~~>* 6
foldl (-) 0 [2,3,2]    -- ~~>* -7   (((0-2)-3)-2)
foldr (-) 0 [2,3,2]    -- ~~>* 1    (2-(3-(2-0)))
```

`foldr` funguje na nekonečných seznamech; `foldl` na nekonečném seznamu vždy diverguje.

Funkce `foldl1` a `foldr1` narozdíl od `foldl` a `foldr` nevyžadují počáteční hodnotu, pouze funkci a seznam (který ale nesmí být v tomto případě prázdný).

`foldl'` a `foldr'` jsou verze `foldl` a `foldr`, které akumulátor vyhodnocují průběžně, místo aby hromadily nevyhodnocené výrazy.

**Map vyjádřený pomocí `foldl` a `foldr`:**
```haskell
mapL :: (a -> b) -> [a] -> [b]
mapL f xs = foldl (\x y -> x ++ [f y]) [] xs

mapR :: (a -> b) -> [a] -> [b]
mapR f xs = foldr (\x y -> f x : y) [] xs
```

---

## 6. Nepojmenované (lambda) funkce

**Lambda funkce** (anonymní funkce) jsou funkce bez jména, definované přímo v místě použití. Funkčně jsou identické s pojmenovanými funkcemi.

Jejich přínos je **lokálnost**: nevytváříme zbytečně pojmenovanou funkci, která by žila v celém scope programu, když ji potřebujeme jen na jednom konkrétním místě. Nejčastěji se používají právě v kombinaci s `map`, `filter` a `fold`, kde by pojmenování bylo zbytečné.

```haskell
-- syntaxe:
\parametry -> tělo

(\x -> x * x) 5              -- ~~>* 25
(\x y -> x + y) 3 4          -- ~~>* 7
map (\x -> x*x) [1,2,3]      -- ~~>* [1,4,9]
```

Lambda funkce existují i v Javě (od Java 8): `x -> x * x`.

---

## 7. Elementární Haskell

Haskell je **čistě funkcionální**, **silně a staticky typovaný** jazyk s **líným vyhodnocováním**.

### Základní syntaxe

```haskell
-- definice funkce:
factorial :: Integer -> Integer
factorial 0 = 1
factorial n = n * factorial (n - 1)

-- podmínka je výraz:
max' a b = if a > b then a else b

-- lokální definice:
circleArea r = let pi' = 3.14159 in pi' * r * r
```

### Typy

Základní typy: `Int`, `Integer` (neomezený), `Double`, `Bool`, `Char`, `String` (= `[Char]`). Typ celého výrazu můžeme získat v interaktivním prostředí GHC pomocí `:type vyraz`.

**Typové třídy** — rozhraní sdílené skupinou typů (analogie `interface` v Javě):

```haskell
odd  :: Integral a => a -> Bool
(+)  :: Num a => a -> a -> a
(==) :: Eq a => a -> a -> Bool
(>)  :: Ord a => a -> a -> Bool
```

| Třída | Operace |
|---|---|
| `Eq` | `==`, `/=` |
| `Ord` | `<`, `>` (rozšiřuje `Eq`) |
| `Num` | `+`, `-`, `*` |
| `Integral` | `div`, `mod` |
| `Show` | `show` (převod na String) |

**Polymorfní typy** — typová proměnná zastupuje libovolný typ:

```haskell
length :: [a] -> Int       -- funguje pro seznam čehokoli
fst    :: (a, b) -> a
```

### Seznamy a nekonečné struktury

```haskell
[1,2,3]          -- konečný seznam
1 : [2,3]        -- ~~>* [1,2,3]   (cons)
[1..]            -- nekonečná posloupnost
[1] ++ [2]       -- spojování seznamů

-- nekonečný seznam jedniček:
ones = 1 : ones           -- rekurzivní definice
ones = repeat 1           -- vestavěná funkce
ones = [1,1..]

take 5 ones       -- ~~>* [1,1,1,1,1]
take 3 [1..]      -- ~~>* [1,2,3]
```

Práce s nekonečnými seznamy je možná díky **líné strategii** — vyhodnocuje se jen tolik, kolik je potřeba.

**Intenzionální seznamy**

```haskell
[2*n | n <- [0..9]]                      -- [0,2,4,...,18]
[x | x <- [1..20], even x]               -- [2,4,...,20]
[(x,y) | x <- [1..3], y <- [1..3], x/=y] -- kartézský součin bez diagonály
```

### Rekurze

Hlavní způsob iterace místo cyklů. Vzor: bázový případ + rekurzivní případ.

```haskell
-- délka seznamu:
myLength :: [a] -> Int
myLength []     = 0
myLength (_:xs) = 1 + myLength xs

-- druhý prvek:
second :: [a] -> a
second (_:x:_) = x
```

**Tail rekurze a líné vyhodnocování.** Klasická optimalizace rekurze je tail rekurze s akumulátorem — rekurzivní volání je poslední operace, takže není nutné udržovat zásobník volání. V Haskellu ale líné vyhodnocování způsobuje, že se akumulátor nevyhodnocuje průběžně, ale hromadí se jako řetězec nevyhodnocených výrazů (**thunků**) na haldě:

```haskell
sumList xs = go xs 0
  where
    go []     acc = acc
    go (x:xs) acc = go xs (acc + x)

-- go [1,2,3] 0  ~~>  go [2,3] (0+1)  ~~>  go [3] ((0+1)+2)
-- ~~>  go [] (((0+1)+2)+3)  ~~>  6
-- akumulátor se vyhodnotí až na samém konci
```

Řešením je vynutit okamžité vyhodnocení akumulátoru pomocí `seq`, nebo použít `foldl'` (striktní varianta `foldl` z `Data.List`):

```haskell
-- seq: vyhodnoť acc, pak pokračuj
go []     acc = acc
go (x:xs) acc = acc `seq` go xs (acc + x)

-- nebo jednoduše:
import Data.List (foldl')
sumList = foldl' (+) 0
```
### Currying a částečná aplikace

Všechny funkce jsou unární — víceparametrové funkce jsou řetězec unárních funkcí.
Currying je transformace funkce více argumentů na řetězec unárních funkcí.

```haskell
add :: Int -> Int -> Int    -- ve skutečnosti: Int -> (Int -> Int)
add x y = x + y

add5 = add 5               -- částečná aplikace: fixuje první argument
add5 3                     -- ~~>* 8
```

### Merge Sort

```haskell
mergeSort :: Ord a => [a] -> [a]
mergeSort [] = []
mergeSort (x:[]) = [x]
mergeSort xs = let (left, right) = splitAt (length xs `div` 2) xs
               in merge (mergeSort left) (mergeSort right)
  where
    merge [] ys = ys
    merge xs [] = xs
    merge (x:xs) (y:ys) = if x <= y then x : merge xs (y:ys)
							   else y : merge (x:xs) ys
```

---

## 8. Srovnání redukčních strategií

| | Striktní | Normální | Líná (Haskell) |
|---|---|---|---|
| Pořadí | argumenty první | funkce první | funkce první |
| Sdílení výsledků | — | ne | ano |
| Nekonečné struktury | ✗ | ✓ | ✓ |
| Zacyklení | nejčastěji | nejméně | nejméně |
| Příklad jazyka | Java, Python, C | — | Haskell |

---

## Extra

### Churchova-Rosserova věta — formálně

Je-li $M \twoheadrightarrow N_1$ a $M \twoheadrightarrow N_2$, pak existuje $N_3$ takové, že $N_1 \twoheadrightarrow N_3$ a $N_2 \twoheadrightarrow N_3$ (konfluence).

### Perpetualita a normalizace — přesná formulace

- **Perpetualita:** $\exists$ strategie, s níž $M$ diverguje $\Rightarrow$ $M$ diverguje i se striktní strategií.
- **Normalizace:** $\exists$ strategie, s níž $M$ konverguje $\Rightarrow$ $M$ konverguje i s normální strategií.

### Skládání funkcí a `$`

```haskell
(f . g) x = f (g x)              -- kompozice
(not . even) 4  -- ~~>* True

map (*2) $ filter even [1..10]    -- $ odstraňuje závorky
```

### `Maybe` typ

```haskell
data Maybe a = Nothing | Just a

safeDiv :: Int -> Int -> Maybe Int
safeDiv _ 0 = Nothing
safeDiv x y = Just (x `div` y)
```

### `foldl` vs `foldr` — kdy co

- `foldr` umí pracovat s nekonečnými seznamy; `foldl` ne.
- Pro velké konečné seznamy: `foldl'` (striktní varianta) je efektivnější než líný `foldl`.


### `flip`, `curry`, `uncurry`

```haskell
flip f x y = f y x                -- prohodí pořadí argumentů
curry f x y = f (x,y)             -- tuple → curried
uncurry f (x,y) = f x y           -- curried → tuple
```
