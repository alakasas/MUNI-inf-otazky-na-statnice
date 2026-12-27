# P5 — SQL, transakce a zpracování dotazů

> **Zadání:** Syntaxe a sémantika příkazů. Příkazy pro dotazování a aktualizaci dat, agregační funkce, triggery a uložené procedury, definici dat, integritní omezení. Transakční zpracování, jeho vlastnosti. Základní principy vyhodnocování dotazů (náklady na vyhodnocení dotazu, využití indexování a hašování). *(PB154)*

---

## 1. Syntaxe a sémantika příkazů

### Co jsou syntaxe a sémantika

**Syntaxe** popisuje _tvar_ příkazu — pravidla zápisu, která musí být splněna, aby byl příkaz gramaticky správný. Pokud syntaxi porušíme, DB příkaz odmítne ještě před provedením.

**Sémantika** popisuje _význam_ příkazu — co příkaz způsobí, jaký bude mít efekt na data. Příkaz může být syntakticky správný, ale sémanticky nesmyslný (např. DELETE bez WHERE smaže všechna data z tabulky — syntaxe je v pořádku, ale efekt možná nebyl zamýšlený).

### SQL jako jazyk

**SQL** (Structured Query Language) je standardizovaný **deklarativní** (neprocedurální) jazyk pro relační databáze. Deklarativní znamená, že říkáme _co_ chceme, ne _jak_ to získat — o konkrétní způsob provedení (výběr algoritmu, pořadí operací) se stará DB systém sám prostřednictvím optimalizátoru.

Příkazy se dělí do skupin:

- **DML** (Data Manipulation Language) — práce s daty: `INSERT`, `UPDATE`, `DELETE`, `SELECT`
- **DDL** (Data Definition Language) — definice struktur: `CREATE`, `ALTER`, `DROP`
- **DCL** (Data Control Language) — databázová práva pro uživatele: `GRANT`, `REVOKE`, `DENY`
- **TCL** (Transaction Control Language) — správa transakcí: `COMMIT`, `ROLLBACK`

### Tříhodnotová logika (3VL) a NULL

SQL nepoužívá klasickou booleovskou logiku, ale **tříhodnotovou**: výrazy se vyhodnocují jako TRUE, FALSE, nebo **UNKNOWN**. UNKNOWN vzniká, když operace pracuje s hodnotou `NULL`.

`NULL` neznamená nulu ani prázdný řetězec — znamená _neznámou nebo chybějící hodnotu_. Z toho plynou neintuitivní důsledky:

```sql
NULL = NULL      -- výsledek: UNKNOWN (ne TRUE!)
NULL = 1         -- výsledek: UNKNOWN
NULL IS NULL     -- výsledek: TRUE  ← správný způsob porovnání s NULL

-- WHERE podmínka propustí pouze řádky, kde výraz je TRUE
-- řádky s UNKNOWN jsou zahozeny (jako by podmínka nebyla splněna)
SELECT * FROM instructor WHERE salary = NULL;   -- NIKDY nevrátí žádné řádky
SELECT * FROM instructor WHERE salary IS NULL;  -- správně
```

Tříhodnotová logika ovlivňuje WHERE, JOIN podmínky i CHECK omezení — porozumění NULL je proto základní sémantická vlastnost celého jazyka.

> Jediné výjimky, kdy se výraz s `NULL` nevyhodnotí na UNKNOWN, jsou `AND FALSE` a `OR TRUE` (a opačné pořadí), pro které k vyhodnocení stačí, že jen jedna z operací se vyhodnotí na `FALSE`, resp. `TRUE`. Ostatní kombinace se vyhodnotí na UNKNOWN.

---

## 2. Příkazy pro dotazování a aktualizaci dat

### SELECT — dotazování

**Sémantika:** vrací novou relaci (tabulku výsledků) — nemění data v DB. Výsledek může obsahovat duplicitní řádky (multiset - oproti množině dovoluje duplicity) — proto existuje `DISTINCT`.

Klauzule mají přímý ekvivalent v relační algebře: `FROM` = kartézský součin, `WHERE` = selekce (σ), `SELECT` = projekce (Π).

```sql
SELECT sloupce
FROM tabulka
WHERE podminka;

-- Příklady
SELECT * FROM instructor;                          -- vše
SELECT DISTINCT dept FROM instructor;              -- bez duplicit
SELECT name, salary * 1.1 AS upraveny_plat        -- výraz + alias
FROM instructor
WHERE salary BETWEEN 30000 AND 60000;

-- JOIN: propojení tabulek
SELECT s.name, c.title
FROM student s
JOIN course c ON s.course_id = c.id;

-- Agregace: průměrný plat podle oddělení
SELECT dept, AVG(salary) AS prumer
FROM instructor
GROUP BY dept
HAVING AVG(salary) > 50000;
```

`WHERE` filtruje řádky **před** seskupením, `HAVING` filtruje skupiny **po** seskupení — proto v `HAVING` lze používat agregační funkce, ve `WHERE` ne.

### INSERT — vkládání

**Sémantika:** přidá jeden nebo více nových řádků do tabulky. Všechna integritní omezení (PK, FK, CHECK, NOT NULL) se ověří — při porušení se žádný řádek nevloží a DB vrátí chybu.

```sql
-- Se všemi atributy (musí odpovídat pořadí sloupců)
INSERT INTO instructor VALUES ('X001', 'Novák', 'CS', 45000);

-- Jen vybrané atributy — ostatní dostanou NULL nebo DEFAULT
INSERT INTO instructor (id, name, dept)
VALUES ('X001', 'Novák', 'CS');
```

### UPDATE — aktualizace

**Sémantika:** modifikuje hodnoty sloupců u všech řádků splňujících podmínku WHERE. Bez WHERE se příkaz aplikuje na **všechny řádky** tabulky — časté nechtěné chování.

```sql
UPDATE instructor
SET salary = salary * 1.05
WHERE dept = 'CS';
-- Bez WHERE: zvýší plat VŠEM instruktorům
```

### DELETE — mazání

**Sémantika:** odstraní všechny řádky splňující podmínku WHERE z tabulky. Bez WHERE smaže **všechna data z tabulky** (ale zachová její strukturu — na rozdíl od DROP TABLE).

```sql
DELETE FROM instructor
WHERE dept = 'lang';
-- Bez WHERE: smaže všechny řádky, tabulka zůstane prázdná
```

> vs `TRUNCATE table`:  Truncate nepodporuje `WHERE`, nespouští triggery, neloguje individuální řádky, je rychlejší.

---

## 3. Agregační funkce

Agregační funkce počítají hodnotu přes více řádků. Bez `GROUP BY` se celá tabulka bere jako jedna skupina.

|Funkce|Popis|Chování s NULL|
|---|---|---|
|`COUNT(*)`|Počet řádků|Počítá i NULL|
|`COUNT(sloupec)`|Počet ne-NULL hodnot|Ignoruje NULL|
|`SUM(sloupec)`|Součet|Ignoruje NULL|
|`AVG(sloupec)`|Průměr|Ignoruje NULL|
|`MIN` / `MAX`|Minimum / maximum|Ignoruje NULL|

**Důležité:** `COUNT` jako jediná funkce vrátí `0`, když nemá co počítat — ostatní vrátí `NULL`.

```sql
-- Počet instruktorů v každém oddělení s alespoň 3 členy
SELECT dept, COUNT(*) AS pocet
FROM instructor
GROUP BY dept
HAVING COUNT(*) >= 3;
```

---

## 4. Definice dat (DDL)

```sql
-- Vytvoření databáze a tabulky
CREATE DATABASE univerzita;

CREATE TABLE instructor (
  id       char(5)      PRIMARY KEY,
  name     varchar(20)  NOT NULL,
  dept     varchar(20),
  salary   numeric(8,2) CHECK (salary > 0),
  dept_id  int          REFERENCES department(id)  -- cizí klíč
);

-- Změna struktury
ALTER TABLE instructor ADD COLUMN email varchar(50);
ALTER TABLE instructor DROP COLUMN email;
ALTER TABLE instructor RENAME [COLUMN name] TO changed_name;

-- Smazání
DROP TABLE instructor;
```

---

## 5. Integritní omezení

**Integritní omezení** jsou pravidla, která databáze automaticky vynucuje, aby data zůstala konzistentní. Oprávněné změny nesmí vést ke ztrátě konzistence.

|Omezení|Popis|
|---|---|
|`NOT NULL`|Sloupec nesmí být prázdný|
|`UNIQUE`|Hodnoty musí být unikátní (ale může být NULL)|
|`PRIMARY KEY`|NOT NULL + UNIQUE; jednoznačná identifikace řádku|
|`FOREIGN KEY`|Hodnota musí existovat v odkazované tabulce — referenční integrita|
|`CHECK`|Hodnota musí splňovat podmínku: `CHECK (salary > 0)`|
|`DEFAULT`|Výchozí hodnota, pokud není zadána|

**Cizí klíč a referenční integrita:** Pokud tabulka `instructor` odkazuje na `department`, nesmí existovat instruktor v oddělení, které neexistuje. DB systém to vynucuje automaticky — při pokusu o vložení neexistujícího `dept_id` vrátí chybu.

```sql
-- Příklad porušení referenční integrity:
INSERT INTO instructor (id, name, dept_id) VALUES ('X1', 'Novák', 999);
-- Chyba: dept_id=999 neexistuje v tabulce department
```

---

## 6. Triggery

**Trigger (spouštěč)** je databázový objekt, který se automaticky spustí jako reakce na definovanou událost (INSERT, UPDATE, DELETE) na tabulce. Programátor nemusí trigger volat explicitně.

**K čemu se používají:** složitější validace dat, které nejdou vyjádřit CHECK omezením; automatická aktualizace závislých tabulek; auditní logy.

```sql
-- Trigger: před aktualizací tabulky users updatni updated_at
CREATE TRIGGER update_timestamp  
BEFORE UPDATE ON users  
FOR EACH ROW  
BEGIN  
    SET NEW.updated_at = CURRENT_TIMESTAMP;  
END;
```

Důležitá klíčová slova: `BEFORE`/`AFTER`/`INSTEAD OF` (kdy se spustí), `FOR EACH ROW` (pro každý dotčený řádek), `OLD`/`NEW` (hodnoty před/po změně).

**Pozor:** Triggery se liší mezi DB systémy (MySQL, PostgreSQL, Oracle mají různou syntaxi a sémantiku). Vzájemné volání triggerů může způsobit nekonečnou rekurzi — DB systémy to různě ošetřují.

---

## 7. Uložené procedury

**Uložená procedura** je pojmenovaná sekvence SQL příkazů uložená přímo v databázi. Na rozdíl od triggeru se musí volat explicitně.

```sql
-- PostgreSQL
CREATE PROCEDURE zvys_platy(oddeleni VARCHAR, procent NUMERIC)
LANGUAGE SQL AS $$
  UPDATE instructor
  SET salary = salary * (1 + procent/100)
  WHERE dept = oddeleni;
$$;

-- Volání
CALL zvys_platy('CS', 10);
```

**Výhody:** prováděcí plán se při prvním volání zkompiluje a cachuje → rychlejší opakované volání; lze přidělit právo spustit proceduru bez práva přímého přístupu k tabulce (další vrstva bezpečnosti).

---

### Porovnání: trigger vs. uložená procedura

|Vlastnost|Trigger|Uložená procedura|
|---|---|---|
|Spuštění|Automaticky při události|Explicitně voláním|
|Volání|Nelze volat přímo|`CALL` / `EXEC`|
|Typické použití|Automatická reakce na změnu dat|Opakovaně volaná business logika|
|Riziko|Skrytá logika, rekurze|Nutnost správy a dokumentace|
> Triggery by mly obsluhovat jen jednoduché operace, jinak mohou zpomalovat DML při každém zavolání (např. by neměly volat procedury).
---

## 8. Transakce a ACID

**Transakce** je posloupnost operací, která se tváří jako jedna nedělitelná jednotka. Buď proběhne celá, nebo vůbec. Typický příklad: bankovní převod — odečtení z účtu A a přičtení k účtu B musí být atomické.

### ACID vlastnosti

| Vlastnost                       | Definice                                         | Příklad (převod 500 Kč: A→B)                            |
| ------------------------------- | ------------------------------------------------ | ------------------------------------------------------- |
| **Atomičnost** (= Atomicity)    | Vše nebo nic                                     | Selže-li odečtení z A, B se nezmění                     |
| **Konzistence** (= Consistency) | Před i po transakci platí všechna omezení        | Součet A+B zůstane stejný                               |
| **Izolovanost** (= Isolation)   | Transakce si navzájem nevidí do rozdělaných změn | Jiná transakce neuvidí A snížené, ale B ještě nezvýšené |
| **Trvalost** (= Durability)     | Potvrzené změny přežijí i pád systému            | Po COMMIT se data neztratí ani při výpadku              |

### COMMIT a ROLLBACK

```sql
BEGIN;
  UPDATE ucet SET zustatek = zustatek - 500 WHERE id = 'A';
  UPDATE ucet SET zustatek = zustatek + 500 WHERE id = 'B';
COMMIT;   -- potvrzení: obě změny se trvale uloží

-- nebo při chybě:
ROLLBACK; -- zrušení: databáze se vrátí do stavu před BEGIN
```

`ROLLBACK` interně funguje přes **UNDO log** — DB přečte záznamy logu pozpátku a pomocí před-obrazů hodnot obrátí všechny operace transakce.

### Implementace atomičnosti a trvalosti

**Stínová databáze:** Pointer ukazuje na konzistentní kopii; změny se dělají v kopii; při úspěchu se kopie stane hlavní, při chybě se zahodí. Nevhodné pro DB (kopie celé DB je příliš drahá).

**Write-Ahead Log (WAL):** Praktický mechanismus. Před každou změnou dat se zapíše záznam do logu (`<transakce, operace, stará_hodnota, nová_hodnota>`). Při pádu systému:

- **REDO** — přehraj log dopředu pro commitnuté transakce (jejich data se nestihla zapsat na disk)
- **UNDO** — přehraj log pozpátku pro necommitnuté transakce (vrátí je do výchozího stavu)

### Úrovně izolace

Plná izolace (Serializable) je drahá. DB systémy nabízejí nižší úrovně s různými kompromisy:

|Úroveň|Dirty Read|Non-Repeatable Read|Phantom Read|
|---|---|---|---|
|Read Uncommitted|✅ možný|✅ možný|✅ možný|
|Read Committed|❌|✅ možný|✅ možný|
|Repeatable Read|❌|❌|✅ možný|
|Serializable|❌|❌|❌|

- **Dirty read:** čtu data, která jiná transakce ještě nepotvrdila (a může je vrátit)
- **Non-repeatable read:** stejný SELECT vrátí v rámci transakce různé výsledky pro jeden řádek (jiná transakce mezitím commitla UPDATE)
- **Phantom read:** stejný SELECT vrátí různý počet řádků (jiná transakce mezitím commitla INSERT/DELETE)

---

## 9. Vyhodnocování dotazů a indexování

### Jak DB zpracovává dotaz

1. **Parsing** — ověření syntaxe, přeložení do interní reprezentace (relační algebra)
2. **Optimalizace** — nalezení nejlevnějšího plánu (využívá statistiky z DB katalogu)
3. **Vyhodnocení** — provedení plánu a vrácení výsledku

**DB katalog** uchovává statistiky o každé tabulce (počet řádků, počet bloků, počet unikátních hodnot, histogramy). Optimalizátor tyto statistiky používá k odhadu nákladů různých plánů a výběru nejlevnějšího — proto je důležité katalog pravidelně aktualizovat (`ANALYZE` v PostgreSQL).
### Náklady na vyhodnocení dotazu

Náklady se měří primárně v **počtu diskových přístupů** (čtení/zápis bloků na disku), protože disk je řádově pomalejší než RAM — přístup do RAM trvá nanosekundy, přístup na disk milisekundy. CPU čas je oproti tomu zanedbatelný.

**Bez indexu — lineární průchod:** DB musí přečíst každý blok tabulky, aby našla vyhovující záznamy. Pro tabulku o `n` blocích to znamená `n` diskových přístupů — tedy O(n). U milionů řádků je to nepřijatelně pomalé.

**S B+ stromem:** DB sestoupí stromem z kořene do listu — typicky 3–4 úrovně i pro miliony záznamů. Každá úroveň = jeden diskový přístup, celkově O(log n). Rozdíl může být tisícinásobný.

**S hašovacím indexem:** Ideálně jeden diskový přístup pro přesnou shodu — O(1). Ale nefunguje pro rozsahové dotazy.

```
Příklad: tabulka s 1 000 000 řádků, 10 řádků/blok → 100 000 bloků

Bez indexu:         až 100 000 čtení
S B+ stromem:       ~4 čtení (výška stromu) + 1 čtení bloku se záznamem
S hašovacím indexem: ~1 čtení (přesná shoda)
```

### Indexování

**Index** je pomocná datová struktura, která umožňuje rychle najít záznamy podle hodnoty atributu — podobně jako rejstřík v knize. Indexový soubor obsahuje záznamy `(vyhledávací klíč, ukazatel na záznam)`.

**Kompromis:** index zrychluje čtení (`SELECT`, kontroly referenční integrity), ale zpomaluje zápis (`INSERT`, `UPDATE`, `DELETE`), protože index se musí udržovat aktuální.

#### Hustý vs. řídký index

||Hustý index|Řídký index|
|---|---|---|
|**Co obsahuje**|Záznam pro každou hodnotu klíče|Záznam jen pro některé hodnoty (typicky pro každý blok)|
|**Rychlost hledání**|Rychlejší|Pomalejší (+ sekvenční prohledávání)|
|**Velikost**|Větší|Menší|
|**Kdy použitelný**|Vždy|Jen pokud jsou data seřazena (primární index)|

#### Primární vs. sekundární index

- **Primární (clustering):** vyhledávací klíč určuje fyzické pořadí dat na disku. Může být řídký i hustý.
- **Sekundární (non-clustering):** data jsou uložena v jiném pořadí než klíč indexu. Musí být vždy hustý (jinak nelze najít všechny záznamy).

---

## 10. B+ stromy

**B+ strom** je nejpoužívanější indexová struktura v databázích. Je to vyvážený n-ární strom, kde všechna data jsou v listech a vnitřní uzly slouží jen jako navigační klíče.

**Proč je vhodný pro databáze:**

- **Vyvážený** → přístupová doba je vždy O(log n), žádný „špatný případ"
- **Listy propojeny spojovým seznamem** → efektivní range queries (`WHERE salary BETWEEN ...`)
- **Automatická reorganizace** při vkládání/mazání (jen lokální změny uzlu, případně štěpení)
- **Vysoký stupeň větvení** → strom je mělký, málo diskových přístupů

```
Příklad B+ stromu (n=3) pro hodnoty 10, 20, 30, 40, 50:

         [30]
        /    \
    [20]     [40|50]
   /    \   /  |   \
[10] [20] [30][40] [50]
  ↓    ↓    ↓   ↓    ↓  (ukazatele na záznamy)
  └────┴────┴───┴────┘  (listy propojeny →)
```

**Podmínky (pro řád n):**

- Každý vnitřní uzel (kromě kořene) má ⌈n/2⌉ až n potomků
- Listový uzel má ⌈(n-1)/2⌉ až n-1 klíčů
- Všechny cesty kořen→list jsou stejně dlouhé

---

## 11. Hašování pro indexování

**Hašovací index** mapuje vyhledávací klíč přes hašovací funkci `h(klíč) → adresa kyblíku`. Kyblík (bucket) je základní úložná jednotka (obvykle jeden diskový blok).

**Výhoda:** přesná shoda v O(1) průměrně. **Nevýhoda:** nedokáže efektivně zpracovat rozsahové dotazy (`WHERE salary > 5000`) — nemůže najít dolní hranici a lineárně procházet, musí projít vše.

**Proč se nepoužívají MD5/SHA1:** kryptografické hashe se počítají zbytečně dlouho. Pro indexování potřebujeme rychlou funkci, která klíče rozděluje rovnoměrně — odolnost proti útočníkovi zde nevyužijeme.

### Proč přesně hašování nezvládá range queries

Hašovací funkce je navržena, aby **rozptýlila** podobné klíče do různých kyblíků — sousední hodnoty klíče (např. 30000 a 30001) mohou skončit v naprosto odlišných kyblících. Hašování **nezachovává uspořádání**.

Důsledek: pro `WHERE salary BETWEEN 30000 AND 60000` neexistuje způsob, jak zjistit "ve kterém kyblíku je další hodnota v pořadí" — neexistuje souvislost mezi pořadím hodnot a umístěním kyblíků. Nelze tedy přeskočit na první relevantní kyblík a pak postupovat sousedy (jako u B+ stromu).

**Musí se projít všechny kyblíky** a u každého zkontrolovat, zda některý z jeho klíčů spadá do hledaného rozsahu. Pokud má hašovací tabulka `b` kyblíků (typicky `b ≈ n`, kde `n` je počet bloků dat), náklady jsou **O(b) ≈ O(n)** — srovnatelné s lineárním průchodem celé tabulky, ne s B+ stromem O(log n).

Pro srovnání u **B+ stromu**: sestoupíš stromem k první relevantní hodnotě (O(log n)) a pak lineárně procházíš spojový seznam listů, dokud nepřekročíš horní hranici rozsahu — náklady O(log n) + (počet relevantních bloků), ne O(n) celé tabulky.

### Dynamické hašování

Statické hašování má pevný počet kyblíků — problém při růstu DB. **Rozšiřitelné hašování** dynamicky mění počet kyblíků: používá prefix délky _i_ bitů z hashe jako adresu; při přeplnění se kyblík rozdělí, a pokud na něj ukazovala jediná položka adresáře, zvýší se _i_ o 1 (adresář se zdvojnásobí).

---

## 12. Porovnání: B+ strom vs. hašovací index

|Vlastnost|B+ strom|Hašovací index|
|---|---|---|
|Přesná shoda|✅ O(log n)|✅ O(1) průměrně|
|Rozsahový dotaz|✅ (listy jsou spojový seznam)|❌|
|Třídění výsledků|✅|❌|
|Vložení / smazání|O(log n), lokální přeorganizace|O(1) průměrně|
|Praktické využití|Výchozí v PostgreSQL, MySQL, Oracle|Speciální případy (equi-join v paměti)|

---

## Extra

### Serializovatelnost transakcí

Plán souběžných transakcí je **konfliktově serializovatelný**, pokud je konfliktově ekvivalentní nějakému sériovému plánu (transakce jdou striktně za sebou). Ověřuje se **precedenčním grafem**: pokud operace transakce Tᵢ předchází konfliktní operaci Tⱼ (obě pracují se stejným objektem, alespoň jedna píše), přidej hranu Tᵢ→Tⱼ. Plán je konfliktově serializovatelný ⟺ graf neobsahuje cyklus.

### JOIN algoritmy (jak DB provádí spojení)

- **Nested Loop Join:** pro každý řádek levé tabulky projdi celou pravou. Jednoduché, ale pomalé pro velké tabulky.
- **Hash Join:** hašuj menší tabulku do paměti, pak pro každý řádek větší tabulky vyhledej shodu. Efektivní pro equi-join.
- **Sort-Merge Join:** seřaď obě tabulky podle spojovacího atributu, pak lineárně prochází. Výhodné, pokud jsou data již seřazena.

### Optimalizace dotazů

Optimalizátor transformuje výraz relační algebry pomocí heuristik: _selekce co nejdříve_ (omez data před JOINem), _projekce co nejdříve_ (odstraň nepotřebné atributy), _optimální pořadí JOINů_. Využívá statistiky z DB katalogu (počet řádků, histogramy hodnot).

### Pohledy (VIEW)

Pojmenovaný dotaz uložený v DB. Chová se jako tabulka, ale data fyzicky neuchovává — přepočítává se při každém dotazu. Slouží k abstrakci, bezpečnosti (uživatel vidí jen část dat) a zjednodušení složitých dotazů. Aktualizovatelný pouze pokud je postaven nad jedinou tabulkou bez agregací.

```sql
CREATE VIEW cs_instrukteri AS
SELECT id, name, salary FROM instructor WHERE dept = 'CS';
```