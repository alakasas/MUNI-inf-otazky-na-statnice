# P4 — Databáze

> **Zadání:** Relační model dat, relační schéma, klíče relačních schémat, relační algebra (projekce, selekce, agregace, přejmenování), spojování relací. Funkční závislosti, normální formy (1NF, 2NF, 3NF, Boyce-Coddova NF), vztahy mezi normálními formami. Dekompozice relačních schémat, normalizace schématu. *(PB154)*

---

## 1. Relační model a složení relace

**Relační model** reprezentuje všechna data jako relace (tabulky) — odtud název "relační". Relace je formálně definována jako **podmnožina kartézského součinu domén** D₁ × D₂ × … × Dₙ, tedy množina uspořádaných n-tic, kde i-tá složka n-tice pochází z domény Dᵢ. Je základem relačních databází.

> 💡 _Poznámka:_ Existuje i alternativní (Coddova) formalizace, kde je n-tice chápána jako funkce z jmen atributů do hodnot (atribut → hodnota) místo pozičního přístupu a relace množina těchto funkcí (zde pak na pořadí atributů v řádku nezáleží).

> 💡 _Proč "relace"?_ Relace r ⊆ D₁ × … × Dₙ je v matematickém slova smyslu opravdu relace mezi prvky domén D₁, …, Dₙ — n-tice (a₁,…,aₙ) ∈ r znamená, že hodnoty a₁,…,aₙ "k sobě patří" (popisují společně jednu entitu/fakt). To je ten "predikátová logika" základ relačního modelu: relace r je extenze nějakého predikátu P (např. "zaměstnanec s daným učem má dané jméno, katedru a plat") — n-tice v r jsou právě ty kombinace hodnot, pro které P platí.

Z čeho se skládá relace:

| Pojem                   | Co to je                                                         | Analogie                    |
| ----------------------- | ---------------------------------------------------------------- | --------------------------- |
| **Doména**              | Množina povolených hodnot atributu (`null` je vždy povoleno)     | Datový typ sloupce          |
| **Atribut**             | Pojmenovaná složka s doménou, hodnoty jsou atomické              | Sloupec                     |
| **N-tice**              | Jedna řada hodnot — jedna za každý atribut                       | Řádek                       |
| **Schéma relace**       | Název + seznam atributů s doménami: `R(A₁:D₁, …, Aₙ:Dₙ)`         | Záhlaví tabulky             |
| **Relace**              | Množina n-tic, podmnožina D₁ × D₂ × … × Dₙ                       | Celá tabulka                |
| **Relační schéma (DB)** | Soubor schémat všech relací databáze včetně integritních omezení | Struktura/definice DB (DDL) |

**Formálně:** `R ⊆ D₁ × D₂ × … × Dₙ`

Vlastnosti relace: žádné duplicitní n-tice, pořadí řádků není definováno, všechny hodnoty atomické.

### Schéma relace vs. instance relace vs. relační schéma

- **Schéma relace** popisuje _strukturu_ jedné tabulky — název a seznam atributů (s doménami). Nemění se při vkládání dat. Zápis: `R = (A₁, A₂, …, Aₙ)`, např. `zákazník-schéma = (jméno, ulice, město)`
- **Instance relace** (`r(R)`) je _konkrétní instance_ schématu R — aktuální množina n-tic v daném okamžiku. Mění se s každým INSERT/UPDATE/DELETE. Zápis: `zákazník(jméno, ulice, město)` nebo zkráceně `r(R)`
- **Relační schéma (celá DB)** je kolekce schémat všech relací dohromady, včetně cizích klíčů a integritních omezení mezi nimi.

Analogie: schéma relace = třída v OOP, instance relace = konkrétní objekty té třídy.

> ⚠️ **Pozor na terminologii:** "Relační schéma" ≠ "databáze se vším, co obsahuje". Relační schéma je jen _struktura_ — definice tabulek, sloupců, klíčů, omezení (to, co bys napsal v `CREATE TABLE`, bez `INSERT`). Aktuální data (instance r₁(R₁), …, rₙ(Rₙ) odpovídající tomuto schématu) se nazývají **instance databáze**. Stejně jako schéma relace bez n-tic je "tabulka bez řádků" (stále tabulka), relační schéma bez dat je "databáze bez dat" (stále databáze — jen prázdná).

**Příklad:**

```
jméno = {Novák, Starý, Coufal, Liška}
ulice  = {Hlavní, Severní, Sadová}
město  = {Hradec, Rájec, Polná}

Schéma:   zákazník-schéma = (jméno, ulice, město)
Instance: zákazník(jméno, ulice, město) — konkrétní tabulka níže
```

**Příklad** — instance relace zákazník:

|jméno|ulice|město|
|---|---|---|
|Novák|Hlavní|Hradec|
|Starý|Severní|Rájec|
|Coufal|Severní|Rájec|
|Liška|Sadová|Polná|

Tabulka Zaměstnanec s vyznačenými klíči (`Zaměstnanec(učo, jméno, katedra_id, plat)`):

| **učo** PK | jméno       | _katedra_id_ FK | plat  |
| ---------- | ----------- | --------------- | ----- |
| 1001       | Jana Oblá   | 3               | 25000 |
| 2222       | Petr Rychlý | 1               | 40000 |

---

## 2. Klíče

**Superklíč** — množina atributů jednoznačně identifikující každý řádek. Může být redundantní (atributů více než nutné). Příklad: `{učo, jméno}`.

**Kandidátní klíč** — minimální superklíč. Nelze odebrat žádný atribut. Může jich být více. Příklad: `{učo}`.

**Primární klíč (PK)** — jeden vybraný kandidátní klíč. Označuje se tučně nebo podtržením.

**Cizí klíč (FK)** — atribut, jehož hodnoty jsou kandidátním klíčem jiné relace. Definuje vazbu mezi relacemi.

```
Zaměstnanec.katedra_id  →  Katedra.katedra_id (PK)
```

---

## 3. Relační algebra + SQL ekvivalenty

Relační algebra je procedurální/imperativní dotazovací jazyk (popisujeme přesný proces, jakým se dotazujeme na data). Operace jsou **uzavřené** — berou relaci a vrací relaci.

### Selekce σ — výběr řádků

**Formálně:** `σ_P(r) = { t | t ∈ r ∧ P(t) }`

Vybírá řádky splňující podmínku P.

```
σ_{plat > 35000}(Zaměstnanec)   →   SELECT * FROM Zaměstnanec WHERE plat > 35000
```

### Projekce Π — výběr sloupců

**Formálně:** `Π_{A1,...,Ak}(r)`

Vybírá sloupce, umožňuje i výrazy.

```
Π_{jméno, plat}(Zaměstnanec)   →   SELECT jméno, plat FROM Zaměstnanec
```

### Přejmenování ρ — přejmenování relace/atributů

**Formálně:** `ρ_{nové_jméno(attr1, attr2,...)}(r)`

Používá se při kartézském součinu (zamezení konfliktů) nebo pro aliasy.

```
ρ_{Z(id, název)}(Zaměstnanec)   →   SELECT učo AS id, jméno AS název FROM Zaměstnanec
```

### Agregace G — seskupení a agregační funkce

**Formálně:** `_{seskupení} G_{funkce}(r)` — funkce: avg, min, max, sum, count

`count` vrací 0 pro null, ostatní vrací null pro null.

```
katedra_id G sum plat (Zaměstnanec)
→   SELECT katedra_id, SUM(plat) FROM Zaměstnanec GROUP BY katedra_id
```

### Další operace

| Operace          | Symbol | Podmínka              |
| ---------------- | ------ | --------------------- |
| Sjednocení       | r ∪ s  | stejná arita a domény |
| Rozdíl           | r − s  | stejná arita a domény |
| Kartézský součin | r × s  | —                     |
| Průnik           | r ∩ s  | stejná arita a domény |

---

## 4. Spojování relací (Joins)

### Natural Join ⋈

Spojí tabulky přes **společné atributy** (stejné jméno i typ). Duplikátní sloupce odstraní.

```sql
SELECT * FROM Employee NATURAL JOIN Dept
-- SQL bez NATURAL JOIN (USING odstraní duplicitní sloupce, ON ne):
SELECT e.*, d.Manager FROM Employee e JOIN Dept d ON e.DeptName = d.DeptName
```

### Outer Join — zachová řádky bez shody (doplní null)

| Typ | Symbol | SQL | Co zachová |
|---|---|---|---|
| Left outer join | r ⟕ s | `LEFT JOIN` | Všechny řádky z **r** |
| Right outer join | r ⟖ s | `RIGHT JOIN` | Všechny řádky z **s** |
| Full outer join | r ⟗ s | `FULL OUTER JOIN` | Všechny řádky z **obou** |

**Příklad** — Left join osoba ⟕ adresa (Jan nemá adresu):

| id | jméno | město | ulice |
|---|---|---|---|
| 1 | Pavel | Brno | Jarní |
| 2 | Jan | *null* | *null* |
| 3 | Jana | Praha | Zelná |

> **Natural join vs. Full outer join:** Natural join vrátí jen řádky se shodou (vnitřní join). Full outer join vrátí všechny řádky z obou stran, chybějící hodnoty doplní null.

### Theta join

Obecné spojení přes **libovolnou podmínku** (=, <, >, <=, >=, !=). Definováno jako kartézský součin filtrovaný podmínkou:

```
r ⋈_θ s = σ_θ(r × s)
```

- **Equijoin** — theta join, kde podmínka je rovnost (=). Ve výsledku zůstanou **oba** porovnávané sloupce.
- **Natural join** — equijoin přes _všechny_ společné atributy, duplikáty sloupců automaticky odstraní.

**Příklad** — najdi dvojice zaměstnanců, kde první vydělává více než druhý:

```
σ_{e1.plat > e2.plat}(ρ_e1(Zaměstnanec) × ρ_e2(Zaměstnanec))
```

SQL ekvivalent:

```sql
SELECT e1.jméno, e2.jméno
FROM Zaměstnanec e1 JOIN Zaměstnanec e2 ON e1.plat > e2.plat
```

**Vztah mezi typy joinů (od nejobecnějšího):**

- Theta join — libovolná podmínka
    - Equijoin — podmínka je rovnost
        - Natural join — equijoin přes všechny společné atributy, bez duplikátů sloupců
---

## 5. Funkční závislosti

**Funkční závislost X → Y** znamená: žádné dva řádky se stejnou hodnotou X nemohou mít různou hodnotu Y. (Analogie: funkce — jeden vstup, jeden výstup.)

Slouží ke správné dekompozici a předcházení redundanci.

- **Částečná FD:** Y závisí jen na *části* kandidátního klíče: ∃γ ⊂ X: γ → Y
- **Tranzitivní FD:** Y závisí na X nepřímo přes mezičlánek: X → γ → Y (přičemž γ ↛ X)

**Uzávěr atributů X⁺** — množina všech atributů odvozených z X:

```
Algoritmus:
1. X⁺ = X
2. Pro každou FD α → β: pokud α ⊆ X⁺, přidej β do X⁺
3. Opakuj, dokud se X⁺ mění
```

**Příklad:** R = (A,B,C,D), FD: A→B, B→C, C→D. Spočti A⁺:
- Start: {A} → přidej B → {A,B} → přidej C → {A,B,C} → přidej D → **A⁺ = {A,B,C,D}**
- A⁺ = všechny atributy → A je superklíč (a kandidátní klíč).

---

## 6. Normální formy

Normalizace = přeměna schématu do normálních forem za účelem **snížení redundance a předcházení inkonzistenci**. Nezlepšuje výkon.

Hierarchie: **BCNF ⊂ 3NF ⊂ 2NF ⊂ 1NF**

### 1NF — atomické hodnoty

Všechny atributy musí být atomické (jedna hodnota v buňce).

❌ Porušení: sloupec `Telefony` obsahuje `"123; 456; 789"` nebo `Adresa` obsahuje celou adresu v jednom poli.  
✅ Oprava: rozdělit na samostatné atributy nebo tabulku.

### 2NF — žádná částečná závislost na klíči

Splňuje 1NF + každý neklíčový atribut závisí na **celém** kandidátním klíči.

❌ Porušení: klíč je `{výrobek_id, stroj_id}`, ale `název_stroje` závisí jen na `stroj_id`.  
✅ Oprava: oddělit `(stroj_id, název_stroje)` do samostatné tabulky.

### 3NF — žádná tranzitivní závislost

Splňuje 2NF + žádný neklíčový atribut nezávisí tranzitivně na klíči. Pro každou FD α → β platí alespoň jedno:
- β ⊆ α (triviální)
- α je superklíč
- každý atribut β je součástí nějakého kandidátního klíče

❌ Porušení: klíč `stroj_id`, ale `Typ_stroje → Příkon` (Příkon závisí tranzitivně přes Typ).  
✅ Oprava: vydělit `(Typ_stroje, Příkon)` do samostatné tabulky.

### BCNF — přísnější než 3NF

Splňuje 3NF + pro každou FD α → β platí alespoň jedno:
- β ⊆ α (triviální)
- α je superklíč

Rozdíl od 3NF: 3NF povoluje FD, kde β je část kandidátního klíče; BCNF ne.

⚠️ **BCNF může zničit funkční závislosti** — pak je lepší zůstat u 3NF.

**Příklad konfliktu:** Výuka(Student, Předmět, Učitel), FD: Učitel→Předmět, {Student,Předmět}→Učitel.  
Učitel není superklíč → porušení BCNF. Dekompozice do BCNF ale ztratí závislost {Student,Předmět}→Učitel. → Zůstaneme u 3NF.

### Přehled

| Forma | Zakázáno |
|---|---|
| 1NF | Neatomické hodnoty |
| 2NF | Částečná závislost na kandidátním klíči |
| 3NF | Tranzitivní závislost neklíčového atributu |
| BCNF | Jakákoli FD, kde levá strana není superklíč |

---

## 7. Dekompozice schémat

**Dekompozice** = rozklad relace R na menší relace R1, R2, …

Dobrá dekompozice splňuje:

**1. Bezztrátovost (lossless join)** — přirozeným spojením R1 ⋈ R2 dostaneme zpět přesně R.

Test: dekompozice R → R1, R2 je bezztrátová, pokud platí funkční závislost:
- `(R1 ∩ R2) → R1`, nebo
- `(R1 ∩ R2) → R2`

(Průnik schémat musí být superklíčem alespoň jednoho z nich.)

**Příklad:** R=(A,B,C), R1=(A,B), R2=(B,C), FD: B→C  
R1 ∩ R2 = {B}, B⁺ = {B,C} = R2 → bezztrátová ✓

**2. Zachování FD** — žádná původní FD se nesmí ztratit:
`(F1 ∪ F2 ∪ … ∪ Fn)⁺ = F⁺`

### Normalizační postup (prakticky)

Zadání: schéma R s množinou FD. Cíl: dostat do 3NF nebo BCNF.

**Krok za krokem:**
1. Ověř 1NF (atomické hodnoty?) — pokud ne, rozděl.
2. Najdi kandidátní klíč (výpočet X⁺).
3. Ověř 2NF — existuje FD, kde levá strana je **část** klíče? → rozděl.
4. Ověř 3NF — existuje tranzitivní FD mezi neklíčovými atributy? → rozděl.
5. Ověř BCNF — existuje FD, kde levá strana není superklíč? → rozděl (pokud lze bez ztráty FD).

**Kompletní příklad:**

FD: `výrobek_id → název_výrobku`, `stroj_id → název_stroje, příkon, typ`, `typ → příkon`, `{výrobek_id, stroj_id} → výkon, cena`

```
R = (výrobek_id, název_výrobku, cena, stroj_id, název_stroje, příkon, typ, výkon)
Klíč: {výrobek_id, stroj_id}
```

Není v 2NF → `název_stroje` závisí jen na `stroj_id`. Rozděl:
```
R1 = (výrobek_id, název_výrobku)
R2 = (stroj_id, název_stroje, příkon, typ)
R3 = (výrobek_id, stroj_id, výkon, cena)
```

R2 není v 3NF → `typ → příkon` je tranzitivní. Rozděl:
```
R2a = (stroj_id, název_stroje, typ)
R2b = (typ, příkon)
```

Výsledek: R1, R2a, R2b, R3 jsou v **3NF i BCNF**. ✓

---

## 8. ER diagram

ER diagram je grafický nástroj pro návrh DB schématu před implementací. Zobrazuje entity, atributy a vztahy.

**Základní prvky:**
- **Entita** (obdélník) — objekt: Zaměstnanec, Katedra
- **Atribut** (ovál / u obdélníku) — vlastnost entity, PK je podtržený
- **Vztah** (čára / kosočtverec) — vazba mezi entitami

**Kardinalita:**

| Typ | Příklad |
|---|---|
| 1 : 1 | Zaměstnanec — Pas |
| 1 : N | Katedra — Zaměstnanec (jedna katedra, mnoho zaměstnanců) |
| M : N | Student — Předmět |

```
[Zaměstnanec] N ----pracuje_v---- 1 [Katedra]
      učo(PK)                          kat_id(PK)
      jméno                            název
      plat
```

**M:N se implementuje vazební tabulkou:**
```
Student(stud_id PK, jméno)
Předmět(pred_id PK, název)
Zápis(stud_id FK, pred_id FK, rok, známka)  ← PK: {stud_id, pred_id}
```

---

## 9. Porovnání typů spojení (Joins)

| Join | Co vrátí | Kdy použít |
|---|---|---|
| **(Inner) Join / Natural Join** | Jen řádky se shodou v obou tabulkách | Chci jen záznamy s vazbou |
| **Left outer join** | Všechny řádky z levé + shody z pravé (null kde chybí) | Chci zachovat všechny záznamy z hlavní tabulky |
| **Right outer join** | Všechny řádky z pravé + shody z levé | Symetricky k left |
| **Full outer join** | Všechny řádky z obou (null kde chybí protějšek) | Chci vidět i nespárované záznamy z obou stran |
| **Theta join** | Jako inner join, ale s libovolnou podmínkou (ne jen =) | Porovnávání hodnot mezi tabulkami |

**Klíčový rozdíl natural join × full outer join:** Natural join = jen řádky se shodou. Full outer join = union s null výplní (vše z obou stran).

---

## Extra

### Armstrongovy axiomy (odvozování FD)

Používají se k výpočtu F⁺ (uzávěru množiny FD). Znát je užitečné pro zdůvodnění, proč platí odvozená FD.

| Axiom              | Pravidlo         |
| ------------------ | ---------------- |
| Reflexivita        | Y ⊆ X → X → Y    |
| Tranzitivita       | X→Y, Y→Z → X→Z   |
| Rozšíření          | X→Y, Z⊆A → XZ→YZ |
| Sjednocení         | X→Y, X→Z → X→YZ  |
| Dekompozice        | X→YZ → X→Y a X→Z |
| Pseudotranzitivita | X→Y, WY→Z → WX→Z |

### Algoritmus hledání kandidátních klíčů

1. Atributy, které se **nikde neobjevují na pravé straně** žádné FD, musí být v každém kandidátním klíči.
2. Spočítej X⁺ pro různé kombinace — pokud X⁺ = R, je X superklíč.
3. Nejmenší taková množina = kandidátní klíč.

### Proč normalizace nezlepšuje výkon?

Normalizace rozděluje tabulky → méně redundance, ale při dotazování je potřeba více joinů, což může být pomalejší. Proto se někdy v praxi používá **denormalizace** (záměrné porušení normálních forem pro rychlejší čtení).

### Uzávěr F⁺ vs. X⁺

- **X⁺** (uzávěr atributů) — jaké atributy lze odvodit z množiny atributů X. Používá se pro testování klíčů a NF.
- **F⁺** (uzávěr FD) — všechny FD, které lze odvodit z F pomocí Armstrongových axiomů. Používá se pro ověření zachování FD při dekompozici.

### BCNF vs. 3NF — kdy co použít?

| | BCNF | 3NF |
|---|---|---|
| Bezztrátovost | ✅ vždy | ✅ vždy |
| Zachování FD | ❌ ne vždy | ✅ vždy |
| Kdy použít | Když lze zachovat FD | Jako záloha, když BCNF zničí FD |
### Příklad postupné normalizace (0NF → BCNF)

Použijeme schéma **Výuka** — záznamy o tom, kdo co učí a kde.

#### Výchozí stav (0NF)

```
Výuka(student_id, student_jméno, předmět_kód, předmět_název, učitel_id, učitel_jméno, místnost)
```

Ukázková data:

|student_id|student_jméno|předmět_kód|předmět_název|učitel_id|učitel_jméno|místnost|
|---|---|---|---|---|---|---|
|1|Novák|PB154|Databáze|42|Dvořák|D105|
|1|Novák|IB000|Matematika|7|Procházka|A01|
|2|Černý|PB154|Databáze|42|Dvořák|D105|
|3|Liška|IB000|Matematika|55|Kratochvíl|B202|

**Funkční závislosti (FD):**

```
student_id → student_jméno
předmět_kód → předmět_název
učitel_id → učitel_jméno
{student_id, předmět_kód} → učitel_id         (student má pro daný předmět jednoho učitele)
{učitel_id, předmět_kód} → místnost           (učitel učí předmět vždy ve stejné místnosti)
učitel_id → předmět_kód                       (každý učitel učí jen jeden předmět)
```

**Kandidátní klíče:**

- `{student_id, předmět_kód}` — z FD: určuje učitele, ten určuje místnost ✓
- `{student_id, učitel_id}` — učitel určuje předmět, ten + student určuje místnost ✓

---

#### 1NF ✅

Všechny hodnoty jsou atomické → výchozí tabulka **splňuje 1NF**.

---

#### 2NF — odstraň částečné závislosti

Neklíčový atribut nesmí záviset na **části žádného** kandidátního klíče. Porušení:

- `student_id → student_jméno` — `student_id` je část obou klíčů
- `předmět_kód → předmět_název` — část klíče `{student_id, předmět_kód}`
- `učitel_id → učitel_jméno` — část klíče `{student_id, učitel_id}`
- `učitel_id → místnost` — plyne z `učitel_id → předmět_kód` a `{učitel_id, předmět_kód} → místnost`, opět část klíče `{student_id, učitel_id}`

**Dekompozice do 2NF:**

```
Student(student_id PK, student_jméno)
Předmět(předmět_kód PK, předmět_název)
Učitel(učitel_id PK, učitel_jméno, místnost)
Zápis(student_id FK, předmět_kód FK, učitel_id FK)
      ↑ PK: {student_id, předmět_kód}
```

Redundance se výrazně snížila — jméno studenta, předmětu i učitele je uloženo jen jednou.

> ⚠️ Kdybychom kontrolovali jen klíč `{student_id, předmět_kód}`, vypadala by místnost jako tranzitivní závislost přes učitele (problém 3NF). 2NF se ale posuzuje vůči **všem** kandidátním klíčům.

---

#### 3NF — odstraň tranzitivní závislosti

Schéma z předchozího kroku už **3NF splňuje**:

- Student, Předmět, Učitel: na levé straně každé FD je klíč
- Zápis: `učitel_id → předmět_kód` má vlevo neklíč, ale `předmět_kód` je součástí kandidátního klíče → 3NF to povoluje

Zachované FD: všechny ✅  
Bezztrátová: ✅

---

#### BCNF — přísnější kontrola

Zkontroluj tabulku `Zápis(student_id, předmět_kód, učitel_id)`:

Kandidátní klíče: `{student_id, předmět_kód}` a `{student_id, učitel_id}`

FD: `učitel_id → předmět_kód`  
→ `učitel_id` **není superklíč** (neurčuje student_id) → **porušení BCNF!**

**Dekompozice do BCNF:**

```
UčitelPředmět(učitel_id PK, předmět_kód)     ← zachytí: učitel učí jeden předmět
ZápisBCNF(student_id FK, učitel_id FK)        ← PK: {student_id, učitel_id}
```

**⚠️ Ztracená FD:** `{student_id, předmět_kód} → učitel_id`

Tato závislost se nedá ověřit na žádné z dílčích tabulek samostatně — museli bychom joinovat, abychom zjistili, zda student nemá pro jeden předmět dva různé učitele. **BCNF tedy zničilo tuto FD.**

---

#### Shrnutí celého příkladu

|Fáze|Schémata|Zachované FD|Bezztrátová|
|---|---|---|---|
|**0NF**|1 velká tabulka|✅ (vše v jedné)|—|
|**1NF**|beze změny (data byla atomická)|✅|✅|
|**2NF**|Student, Předmět, Učitel (i s místností), Zápis|✅|✅|
|**3NF**|beze změny (schéma už 3NF splňuje)|✅|✅|
|**BCNF**|UčitelPředmět, ZápisBCNF|❌ ztracena `{st,př}→učitel`|✅|

**Závěr:** 3NF je v tomto případě **lepší volba** — zachová všechny FD a stále odstraní redundanci. BCNF je formálně čistší, ale za cenu ztráty ověřitelnosti integrity.