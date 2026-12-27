# P3 — Architektury

> **Zadání:** Číselné soustavy, vztahy mezi soustavami, zobrazení celého čísla v počítači, aritmetika. Kódy, vnitřní, vnější, detekční a opravné. Obvody a paměti: parametry, architektura. Procesor, programování, mikroprogramování. Architektury: RISC/CISC, vyrovnávací paměti. *(PB150 || PB151)*

---

## 1. Číselné soustavy
**Nepoziční soustava** — hodnota číslic nezávisí na jejich umístění (jedničková, římské číslice), zastaralé

**Poziční (polyadická) soustava** — hodnota čísla závisí na pozici číslice:
```
A = aₙ·zⁿ + aₙ₋₁·zⁿ⁻¹ + ... + a₁·z¹ + a₀·z⁰
```
kde `z` je základ (2, 8, 10, 16), `aᵢ` jsou číslice (0 až z−1).

### Převody

| Převod    | Metoda                                    |
| --------- | ----------------------------------------- |
| DEC → BIN | Opakované dělení 2, zbytky zezdola nahoru |
| BIN → DEC | Součet číslic × mocniny základu           |
| BIN ↔ OCT | Skupiny po 3 bitech zprava                |
| BIN ↔ HEX | Skupiny po 4 bitech zprava                |
| OCT ↔ HEX | Přes BIN                                  |

**Příklad — 189₁₀ → BIN:**
```
189 ÷ 2 = 94 zb. 1
 94 ÷ 2 = 47 zb. 0
 47 ÷ 2 = 23 zb. 1
 23 ÷ 2 = 11 zb. 1
 11 ÷ 2 =  5 zb. 1
  5 ÷ 2 =  2 zb. 1
  2 ÷ 2 =  1 zb. 0
  1 ÷ 2 =  0 zb. 1  ← MSB
Výsledek (zdola): 10111101₂
```

**Příklad — Cokoliv → DEC:**
```
1. prvni_cislice = x1 (nejvýznamnější)
2. x1 * zaklad + druha_cislice = x2
3. x2 * zaklad + treti_cislice = x3
...
```
Není nutné počítat vysoké mocniny základu.

**Příklad — BIN → OCT/HEX:**
```
10 111 101₂  =  275₈
1011 1101₂   =  BD₁₆
```

---

## 2. Zobrazení celých čísel

### Přehled kódů
| Kód                          | Záporné číslo           | Rozsah (8 b) | Nuly         | Výhody                                                          | Nevýhody                                                                                                        |
| ---------------------------- | ----------------------- | ------------ | ------------ | --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Přímý (přirozený)            | MSB=1, zbytek = hodnota | −127 až +127 | Dvě (+0, −0) | Intuitivní, snadné čtení                                        | Dvě nuly; složitá aritmetika (HW musí kontrolovat znaménka)                                                     |
| Inverzní (jednodoplněk)      | Invertuj všechny bity   | −127 až +127 | Dvě          | Snadná negace (inverze); odčítání = sčítání s negací            | Dvě nuly; nutný end-around carry při sčítání                                                                    |
| Doplňkový (dvojkový doplněk) | Invertuj vše + 1        | −128 až +127 | Jedna        | Přímé sčítání bez korekce; jedna nula; nejjednodušší HW         | Nesymetrický rozsah (jedno záporné číslo navíc)                                                                 |
| Aditivní (excess-N)          | Přičti konstantu (bias) | −128 až +127 | Jedna        | Přímé porovnávání kladných i záporných čísel; použit v IEEE 754 | Při sčítání dvou čísel se bias započítá dvakrát → nutná korekce; nevhodné jako obecná reprezentace celých čísel |
### Doplňkový kód — nejdůležitější

Záporné číslo = **inverze všech bitů + 1**. Zpět stejně.

```
+5 = 0000 0101
     1111 1010  ← inverze
     1111 1011  ← +1  =  −5 ✓
```

Sčítání funguje přímo — přenos ze znaménkového bitu se ignoruje:
```
  0010  (+2)      0110  (+6)
+ 1100  (−4)    + 1011  (−5)
------           ------
  1110  (−2 ✓)    0001  (+1 ✓)
```

Odčítání: `A − B = A + (−B)`, kde −B = doplňkový kód B.
```
5 − 3:  0101 + (−3) = 0101 + 1101 = [1]0010 = +2 ✓
```

### Přetečení (overflow)

Nastane, když výsledek se nevejde do rozsahu. **Detekce u doplňkového kódu:**
> carry DO znaménkového bitu (MSB) ≠ carry ZE znaménkového bitu - jednoduchá operace (procesor podle ní po každé operaci nastavuje overflow flag).

```
+6 + +3 na 4 bitech:
  0110 + 0011:
  bit3: 0+0+carry_in(1) = 1, carry_out = 0
  carry_in ≠ carry_out  →  přetečení ⚠️  (výsledek 1001 = −7, správně +9)
```

### Aditivní kód

Uložená hodnota = skutečná hodnota + bias (posun). Pro 8bitový exponent v IEEE 754: bias = 127.
- Výhoda: čísla lze porovnávat přímo jako unsigned (při porovnávání reálných čísel se porovnává především právě exponent).

---

## 3. Reálná čísla — IEEE 754

Formát jednoduché přesnosti (32 bitů):
```
[ znaménko (1b) | exponent (8b) | mantisa (23b) ]
```
- **Znaménko:** 0 = kladné, 1 = záporné
- **Exponent:** aditivní kód s biasem 127
- **Mantisa:** přímý kód; implicitní vedoucí 1 (normalizovaný tvar `1.mantisa × 2^(exp−127)`)

**Příklad — zakóduj −6.5:**
```
6.5 = 110.1₂ = 1.101 × 2²
Znaménko: 1
Exponent: 2 + 127 = 129 = 10000001₂
Mantisa:  101 + nuly na 23 bitů

Výsledek: 1 10000001 10100000000000000000000
```

---

## 4. Kódy

### Vnitřní kódy
Kódy používané uvnitř systému pro reprezentaci dat při výpočtech — procesor s nimi přímo pracuje v ALU. Patří sem doplňkový kód (celá čísla), IEEE 754 (reálná čísla) a BCD.

**BCD (Binary Coded Decimal):** Každá desítková číslice = 4 bity (kód 8-4-2-1).
- Packed: 2 číslice na bajt. Unpacked: 1 číslice na bajt.
- Výhoda: žádné zaokrouhlovací chyby. Nevýhoda: větší spotřeba paměti.
- Použití: finanční výpočty, displeje, kalkulačky.

### Vnější kódy
Standardy pro výměnu textových dat mezi systémy.

| Kódování     | Vlastnost                                                                                                         |
| ------------ | ----------------------------------------------------------------------------------------------------------------- |
| ASCII        | 7 bitů, 128 znaků — pouze angličtina                                                                              |
| Windows-1250 | 8 bitů, 256 znaků — středoevropské jazyky (čeština aj.), prvních 128 = ASCII                                      |
| ISO-8859-2   | Alternativa k Win-1250, standard ISO, podobné ale ne totožné                                                      |
| Unicode      | Univerzální — přes 140 000 znaků, každý znak má unikátní kódový bod                                               |
| UTF-8        | Kódování Unicode, 1–4 bajty/znak, zpětně kompatibilní s ASCII, nejrozšířenější, weby                              |
| UTF-16       | 2–4 bajty na znak, není zpětně kompatibilní s ASCII (stejně jako UTF-32), Windows, Java, JavaScript                                       |
| UTF-32       | 4 bajty na znak, přímé indexování znaků (začátek na stejném místě), anglický text zabírá 4x více paměti než UTF-8 |

Problém jednobajtových kódování: vzájemně nekompatibilní — stejný bajt = různý znak v různých kódováních. Unicode tento problém řeší.

### Detekční kódy
Zavádí redundanci pro **odhalení** chyb.

- **Paritní bit:** 1 přidaný bit → sudý/lichý počet jedniček. Detekuje liché počty chyb.
- **Checksum:** inverze součtu přenášených hodnot, přidá se k datům. Přijemce spočítá součet, přičte přijatou checksum, a invertuje. Pokud výsledek není nula, nastala chyba.
- **CRC (= Cyclic Redundancy Check):** polynomiální dělení — detekuje shluky chyb (burst errors). Používá se v Ethernetu, ZIP, discích.

### Opravné kódy
Redundance dostatečná pro **opravu** chyb.

- **Hammingův kód:** paritní bity na pozicích mocnin 2 (1, 2, 4, ...). Každý paritní bit pokrývá podmnožinu datových bitů, jejichž pozice mají 1 na stejném řádu jako pozice paritního bitu (danou podmnožinu pak doplní na sudou/lichou paritu). Chyba → kombinace špatných paritních bitů (syndrom) ukáže přímo číslo chybné pozice. Minimální vzdálenost 3 → **buď** opravíme jednu chybu, **nebo** detekujeme až dvě. Obojí zároveň (SECDED) umí až rozšířený kód s dalším paritním bitem.

```
7 bitů (4 datové d1–d4, 3 paritní p1–p3):
Pozice:  1   2   3   4   5   6   7
Bit:     p1  p2  d1  p3  d2  d3  d4

p1 pokrývá: 1,3,5,7  →  p1, d1, d2, d4
p2 pokrývá: 2,3,6,7  →  p2, d1, d3, d4
p3 pokrývá: 4,5,6,7  →  p3, d2, d3, d4
```

- Reed-Solomon — CD/DVD, RAID 6
- LDPC (= Low-Density Parity Check) - bezchybný přenos dat přes rušené signály (5G)


**Hammingova vzdálenost:** min. počet bitů, ve kterých se liší dvě kódová slova.
- Detekce d chyb: vzdálenost ≥ d+1
- Oprava d chyb: vzdálenost ≥ 2d+1

---

## 5. Obvody

### Booleova algebra

Algebra na množině {0,1}: `(A, ∧, ∨, ¬, 1, 0)`. Klíčové zákony:

| Zákon | Vzorec |
|---|---|
| De Morgan | `¬(A∧B) = ¬A∨¬B`,  `¬(A∨B) = ¬A∧¬B` |
| Distributivita | `A∧(B∨C) = (A∧B)∨(A∧C)` |
| Absorpce | `A∨(A∧B) = A` |
| Dvojitá negace | `¬(¬A) = A` |
| Komplementarita | `A∧¬A = 0`,  `A∨¬A = 1` |

### Základní hradla

| Hradlo | Vzorec | Tabulka (klíčové řádky) |
|---|---|---|
| NOT | `Y = ¬A` | 0→1, 1→0 |
| AND | `Y = A∧B` | 1,1→1; jinak 0 |
| OR | `Y = A∨B` | 0,0→0; jinak 1 |
| NAND | `Y = ¬(A∧B)` | 1,1→0; jinak 1 — **funkcionálně úplné** |
| NOR | `Y = ¬(A∨B)` | 0,0→1; jinak 0 — **funkcionálně úplné** |
| XOR | `Y = A⊕B` | vstupy různé→1; stejné→0 |

### Parametry hradel

Hradla nejsou ideální — mají fyzikální omezení která přímo určují rychlost a strukturu procesoru:

- **Propagation delay:** čas než se změna vstupu projeví na výstupu. Hradla zapojená za sebou tato zpoždění sčítají — to určuje maximální frekvenci procesoru (takt musí být delší než nejdelší cesta signálu obvodem).
- **Fan-in / fan-out:** fan-in = max. počet vstupů hradla; fan-out = max. počet dalších hradel které může jeden výstup pohánět. Překročení fan-out degraduje signál.

### Architektura — od hradel k procesoru

Hradla jsou stavební kameny, ale procesor z nich vzniká postupným skládáním:

**RS klopný obvod → D flip-flop → registr → ALU**

RS klopný obvod má zakázaný stav R=S=1. Řešení je jednoduché: zajistit, aby **R byl vždy negací S**, pak $R=S=1$ nenastane. To je přesně co dělá **D flip-flop** — má jediný vstup D, přičemž S=D a R=¬D:

```
D=0 → S=0, R=1 → reset (Q=0)
D=1 → S=1, R=0 → set (Q=1)
R=S=1 → nemožné, protože R a S jsou vždy navzájem opačné
```

Tím ale zmizel i stav R=S=0 (paměť), proto má D flip-flop navíc hodinový vstup CLK — hodnotu D zachytí pouze na hraně hodinového signálu, ne průběžně. To umožňuje synchronizovat celý procesor: všechny registry zachytí nové hodnoty ve stejný okamžik.

**Registr** = n D flip-flopů zapojených paralelně — zachytí n bitů najednou na hraně CLK. Registry v CPU jsou přesně toto.

**ALU** (aritmeticko-logická jednotka) = kombinační obvod složený z hradel, který provádí operace (sčítačky z polosčítaček, logické operace přímými hradly). ALU bere operandy z registrů a výsledek zapisuje zpět do registru — to je jádro každé instrukce typu ADD, AND, XOR.

| |Kombinační|Sekvenční|
|---|---|---|
|Paměť|Ne|Ano (vnitřní stav)|
|Výstup závisí na|Jen aktuálních vstupech|Vstupech + stavu|
|Příklady|Hradla, sčítačka, multiplexer|Klopné obvody, registry, čítače|
### Polosčítačka (Half Adder)

Sečte 2 bity, nemá carry in.

| A | B | S (součet) | C (přenos) |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

```
C = A ∧ B   (AND)
S = A ⊕ B   (XOR)
```

Úplná sčítačka (Full Adder) navíc přijímá carry in — složena ze dvou polosčítaček + OR carry-outů z obou polosčítaček.

### RS klopný obvod

Nejprimitivnější sekvenční obvod, pamatuje si 1 bit.

| R   | S   | Q              | ¬Q       | Popis             |
| --- | --- | -------------- | -------- | ----------------- |
| 0   | 0   | Q (beze změny) | ¬Q       | Paměť             |
| 0   | 1   | 1              | 0        | Set               |
| 1   | 0   | 0              | 1        | Reset             |
| 1   | 1   | ⚠️ zakázáno    | zakázáno | Nedefinovaný stav |

R=S=1 zakázáno: oba výstupy by byly 0, což porušuje Q = ¬(¬Q), a po návratu do R=S=0 je stav nepředvídatelný. Implementace z NOR/NAND hradel se zpětnou vazbou.

---

## 6. Paměti

### Typy a parametry

| Typ             | Volatilita  | Přístupová doba | Typická velikost | Umístění                                                  | Popis                                                                                                                   |
| --------------- | ----------- | --------------- | ---------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Registry        | Volatilní   | < 1 ns          | desítky–stovky B | Přímo na čipu CPU                                         | Nejrychlejší paměť; uchovává právě zpracovávané operandy a adresy; součást instrukčního setu (nelze indexovat jako RAM) |
| L1 cache (SRAM) | Volatilní   | 1–3 ns          | 32–64 KB         | Na čipu CPU, per-jádro                                    | Dělena na instrukční (L1i) a datovou (L1d); drží kopie nejčastěji používaných dat z RAM                                 |
| L2 cache (SRAM) | Volatilní   | 3–10 ns         | 256 KB – 1 MB    | Dnes typicky na čipu CPU (historicky mimo čip), per-jádro | Zachytí přístupy co minuly L1 (L1 miss); větší, ale pomalejší než L1                                                    |
| L3 cache (SRAM) | Volatilní   | 10–40 ns        | 4–64 MB          | Na čipu CPU (historicky mimo čip), sdílená všemi jádry    | Poslední úroveň cache před RAM; typicky několik MB                                                                      |
| RAM (DRAM)      | Volatilní   | 50–100 ns       | 4–128 GB         | Fyzické moduly na základní desce                          | Hlavní operační paměť; drží běžící programy a jejich data                                                               |
| SSD             | Nevolatilní | 50–200 µs       | 256 GB – 4 TB    | Interní slot (M.2, SATA) nebo externí                     | Flash paměť; rychlé trvalé úložiště                                                                                     |
| HDD             | Nevolatilní | 5–20 ms         | 500 GB – 20 TB   | Interní nebo externí                                      | Magnetické plotny; pomalé, ale kapacitní a levné                                                                        |
**Technologie buněk:**
- **DRAM** (Dynamic RAM): 1 tranzistor + 1 kondenzátor. Kondenzátor se vybíjí → nutné periodické obnovování (refresh). Přístup probíhá přes matici řádků a sloupců — nejdřív se vybere řádek (RAS — Row Address Strobe), pak sloupec (CAS — Column Address Strobe). Tato dvoustupňová adresace způsobuje latenci a je důvodem proč je DRAM pomalejší než SRAM. Levná a hustá — používá se pro RAM.
- **SRAM** (Static RAM): klopný obvod (4–6 tranzistorů). Drží data bez refreshe dokud je napájená, rychlejší, ale dražší a objemnější — používá se pro cache.

### Typy pamětí podle účelu

- **RAM (RWM):** čtení i zápis, volatilní — hlavní operační paměť
- **ROM:** jen čtení, nevolatilní — firmware, mikroinstrukce. EPROM: mazání UV světlem. EEPROM: elektrické mazání (základ flash).
- **CAM (= Content-addressable memory; asociativní):** na rozdíl od RAM kde zadáš adresu a dostaneš data, u CAM zadáš data (nebo jejich část) a dostaneš adresu kde jsou uložena. Každý řádek paměti má vlastní komparátor který porovnává hledanou hodnotu s uloženým obsahem — všechny řádky porovnávají paralelně. Rychlé, ale drahé a energeticky náročné. Použití: cache (hledání podle adresy), síťové směrovače (hledání záznamu pro IP adresu).

### Endianita

Pořadí bajtů vícebajtového čísla v paměti:

- **Little-Endian:** LSB na nejnižší adrese. `0x12345678` → `78 56 34 12`. Používá: x86.
- **Big-Endian:** MSB na nejnižší adrese. `0x12345678` → `12 34 56 78`. Používá: síťové protokoly.

---

## 7. Cache (vyrovnávací paměti)

Cache je rychlá SRAM paměť mezi CPU a RAM. Ukládá kopie často používaných dat.

### Hierarchie

```
[CPU jádro]
  └─ L1 (~4 cykly, ~32 KB, dělena na L1i instrukce + L1d data)
  └─ L2 (~12 cyklů, ~256 KB, většinou per-jádro)
[Všechna jádra sdílí]
  └─ L3 (~40 cyklů, několik MB)
[RAM — 50–100 ns]
```

- **Cache hit:** data nalezena v cache → rychlé
- **Cache miss:** data chybí → načtení z RAM, uložení do cache

### Eviction policies (při zaplnění co vyhodit)

| Algoritmus | Pravidlo |
|---|---|
| LRU (Least Recently Used) | Vyhazuje nejdéle nepoužitá data |
| LFU (Least Frequently Used) | Vyhazuje nejméně přistupovaná data |
| FIFO | Vyhazuje nejstarší data |

### Strategie zápisu

| Strategie     | Popis                                      | Trade-off                         |
| ------------- | ------------------------------------------ | --------------------------------- |
| Write-through | Zapisuje do cache i RAM zároveň            | Konzistentní, pomalejší           |
| Write-back    | Zapisuje jen do cache; do RAM při vyhození | Rychlejší, složitější konzistence |

**Buffer vs. cache:** Buffer drží data čekající na zápis (řeší pomalý cíl). Cache drží kopie čtených dat (řeší pomalý zdroj). RAM a cache plní obě role.

---

## 8. Procesor

Procesor je část hardware která řídí celkový běh programů a provádí výpočty — vykonává instrukce definované v instrukčním setu (RISC nebo CISC). S čísly pracuje interně v doplňkovém kódu.

### Klíčové pojmy

- **Slovo:** největší datová jednotka zpracovatelná naráz (32/64 bitů)
- **Takt:** základní časová jednotka procesoru (frekvence v GHz)
- **Instrukce:** operační kód + operandy (adresy nebo hodnoty)

### Klíčové registry

| Registr | Popis |
|---|---|
| PC (Program Counter) | Adresa **následující** instrukce (po Fetch se zvýší) |
| SP (Stack Pointer) | Vrchol zásobníku |
| FLAGS | Příznaky po operaci: C (carry), Z (zero), S (sign), V (overflow) |
| Obecné registry | Pracovní registry (A, B, C, ... nebo r0–r31 u RISC) |

### Fáze instrukčního cyklu

1. **Fetch** — načti instrukci z paměti (adresa z PC, PC++)
2. **Decode** — dekóduj operační kód, načti operandy z registrů
3. **Execute** — proveď v ALU
4. **Memory** — přistup do paměti (pouze u LOAD/STORE; u ostatních instrukcí se přeskočí)
5. **Write-back** — zapiš výsledek do registru

Pořadí odpovídá RISC: u LOAD se v Execute spočítá adresa a v Memory se z ní čte. Má-li ale aritmetická instrukce operand v paměti, musí se nejdřív načíst a teprve potom počítat. RISC takové operandy zakazuje — do paměti chodí jen LOAD/STORE, takže pipeline je pro všechny instrukce stejná. CISC instrukce jako `ADD r1, [0x1000]` mají různé pořadí fází, což pipelining komplikuje.

### Způsoby adresování

Instrukce musí specifikovat kde jsou její operandy — způsob adresování určuje jak to dělá:

| Způsob             | Příklad        | Popis                                |
| ------------------ | -------------- | ------------------------------------ |
| Okamžité           | `MOV A, #5`    | Hodnota přímo v instrukci            |
| Přímé              | `LDA 0x1000`   | Adresa v instrukci, hodnota v paměti |
| Nepřímé            | `LDA (0x1000)` | V instrukci je adresa adresy         |
| Registrové         | `MOV A, B`     | Operand je v registru                |
| Registrové nepřímé | `LDA (HL)`     | Registr obsahuje adresu operandu     |
| Indexované         | `LDA base(IX)` | Adresa = základ + index (pro pole)   |
| Relativní          | `JMP +5`       | Adresa relativní k PC (pro skoky)    |

### Zásobník

Call stack = spojitá oblast paměti. Při volání funkce se uloží návratová adresa, parametry a lokální proměnné (stack frame). `CALL` pushuje adresu, `RET` ji popuje.

```asm
; Součet 1..10

CALL sum
HLT

sum:
    MOV A, 0
    MOV B, 1
    MOV C, 11
loop:
    ADD A, B
    INC B
    CMP B, C
    JNZ loop
    STA 0x2000
    RET
```

---

## 9. Přerušení

Mechanismus, kdy procesor přeruší aktuální práci a obslouží vnější/vnitřní událost.

**Vlastnosti:**
- Vnější přerušení se obslouží **mezi instrukcemi**; výjimka (např. page fault) vzniká během instrukce, která se po obsluze může zopakovat
- Běží v **privilegovaném režimu**
- IF (Interrupt Flag) — bit povolující/zakazující přerušení
- Po zahájení obsluhy se IF zakáže; obsluha ho může explicitně znovu povolit → umožňuje **zanořování přerušení**

**Typy:**

| Typ | Zdroj | Příklad |
|---|---|---|
| Vnější (HW) | Periferie | Stisk klávesy, příchozí paket |
| Vnitřní (výjimka) | Sám procesor | Dělení nulou, page fault |
| Softwarové | Instrukce v kódu | Systémové volání (syscall) |

**Průběh:** signál → dokončení instrukce → uložení stavu na zásobník → obsluha (ISR - Interrupt Service Routine) → obnovení stavu → návrat z přerušení (IRET).

IVT (Interrupt Vector Table) — tabulka adres ISR (u x86 256 položek).

---

## 10. Mikroprogramování

Technika implementace instrukčního setu pomocí **mikroinstrukcí** uložených v mikroprogramové paměti (microcode).

Každá strojová instrukce = sekvence mikroinstrukcí na HW úrovni:
```
ADD A B → read_A, read_B, ALU_add, write_result
```

**Jak to funguje:** Mikroprogramový řadič přečte operační kód instrukce a použije ho jako adresu do mikroprogramové paměti (ROM). Tam najde sekvenci mikroinstrukcí pro danou instrukci — každá mikroinstrukce pak přímo řídí řídicí signály procesoru (co dělá ALU, které registry číst/zapisovat, jestli přistupovat do paměti). Fáze instrukčního cyklu (Fetch/Decode/Execute) jsou tedy přímo implementovány těmito mikroinstrukcemi.

**Vztah k RISC/CISC:** CISC instrukce jsou složité právě proto, že jsou implementovány mikroprogramově — přidat novou instrukci znamená přidat sekvenci mikroinstrukcí bez změny HW. RISC mikroprogramování minimalizuje nebo vynechává úplně — instrukce jsou tak jednoduché, že řadič je implementuje přímo v HW (hardwired control), což je rychlejší.

**Výhoda:** složité instrukce bez změny HW; možnost opravit chyby CPU aktualizací mikrokódu. Základ CISC architektury.

---

## 11. Architektury

### Von Neumannova architektura

5 modulů: **ALU, Řadič, Operační paměť, Vstupní zařízení, Výstupní zařízení**.

Principy: instrukce i data sdílí tutéž paměť; instrukce se vykonávají sekvenčně; ke změně pořadí slouží skoky.

**Platí dnes?** Ano — ale jen jako základ (jeden procesor, jeden program). Moderní počítače ji rozšiřují: multitasking, více procesorů, DMA (přístup do paměti bez CPU), virtuální paměť, lazy loading programů (načítání až v případě potřeby), zařízení se vstupem i výstupem.

### RISC (Reduced Instruction Set Computer) vs. CISC (Complex Instruction Set Computer)

| Vlastnost | RISC | CISC |
|---|---|---|
| Instrukční set | Malý, jednoduchý | Velký, složitý |
| Délka instrukce | Pevná | Proměnná |
| Práce s pamětí | Pouze LOAD/STORE | Přímo v instrukcích |
| Počet registrů | Více | Méně |
| Pipelining | Snadný | Obtížný |
| Kompilátor | Složitější | Jednodušší |
| Mikroprogramování | Ne (nebo minimálně) | Ano |
| Příklady | ARM, RISC-V, MIPS | Intel x86, AMD64 |

```
Sečtení X a Y:
RISC:  LOAD  r1, X        CISC:  ADD r1, [Y]
       LOAD  r2, Y               (operand přímo z paměti)
       ADD   r3, r1, r2
```

RISC → více kódu, jednodušší HW, rychlejší (pipelining). CISC → kompaktní kód, složitější HW.

### Pipelining

Různé fáze různých instrukcí probíhají **souběžně** — jako výrobní linka:
```
Takt:    1      2      3      4      5
Instr1:  Fetch  Decode Exec   Mem    Write
Instr2:         Fetch  Decode Exec   Mem   Write
Instr3:                Fetch  Decode Exec  Mem   Write
```
Ideálně: 1 instrukce dokončena za takt. RISC to umožňuje (pevná délka instrukcí). CISC komplikuje (moderní x86 překládá CISC → RISC mikro-ops interně).

**Hazardy:**

| Typ | Příčina | Řešení |
|---|---|---|
| Datový | Instrukce čeká na výsledek předchozí | Forwarding, stall |
| Řídící | Podmíněný skok — neznáme další instrukci | Branch prediction |
| Strukturální | Dvě instrukce sdílí stejný HW | Zdvojení zdrojů (L1i + L1d) |

---

## Extra

### Váhový kód a BCD konverze

**Váhový kód:** jiné váhy bitů než standardní 8-4-2-1. Komplementární kód: čísla inverzní ke zbytku do 9 (kód 3-1-3-2: číslo 4 = `1100`, číslo 5 = `0011`, součet = 9).

**BCD → BIN (algoritmus posuvů):** posouváme BCD registr doprava do BIN registru. Po každém posunu: pokud je BCD skupina ≥ 8, odečti 3. Opakuj 4× počet BCD číslic.

```
Příklad: BCD 243 (0010 0100 0011) → BIN

Start:  BCD: 0010|0100|0011   BIN: 00000000
Posuv1 (LSB=1): BCD: 0001|0010|0001   BIN: 10000000
Posuv2 (LSB=1): BCD: 0000|1001|0000   BIN: 11000000
  → 2.skupina 1001=9≥8, odečti 3: 0110
        BCD: 0000|0110|0000
Posuv3 (LSB=0): BCD: 0000|0011|0000   BIN: 01100000
Posuv4 (LSB=0): BCD: 0000|0001|1000   BIN: 00110000
  → 3.skupina 1000=8≥8, odečti 3: 0101
        BCD: 0000|0001|0101
Posuv5 (LSB=1): BCD: 0000|0000|1010   BIN: 10011000
  → 3.skupina 1010=10≥8, odečti 3: 0111
        BCD: 0000|0000|0111
Posuv6 (LSB=1): BCD: 0000|0000|0011   BIN: 11001100
Posuv7 (LSB=1): BCD: 0000|0000|0001   BIN: 11100110
Posuv8 (LSB=1): BCD: 0000|0000|0000   BIN: 11110011

Výsledek: 11110011₂ = 243 ✓
```

### Minimalizace logických funkcí

**K-mapa (Karnaughova mapa):** grafická metoda. Minitermy (kde funkce=1) se zapisují do tabulky se sousedními buňkami lišícími se v 1 proměnné (Grayův kód). Skupiny velikosti mocnin 2, větší skupiny = jednodušší výraz.

```
        BC
   A  | 00 | 01 | 11 | 10 |
   ---+----+----+----+----+
    0 |  0 |  1 |  1 |  0 |
    1 |  1 |  1 |  1 |  1 |

Skupiny: spodní řádek (A=1) → term A
         sloupce 01+11 (C=1) → term C
Výsledek: F = A + C
```

**Quine-McCluskey:** tabulková algoritmická alternativa K-map pro více proměnných nebo strojové zpracování.

### Inverzní kód — sčítání (end-around carry)

Pokud vznikne carry ze znaménkového bitu, přičte se zpět jako +1 (end-around carry):
```
+6 + (−5):  0110 + 1010 = 10000 → carry=1 → 0000+1 = 0001 = +1 ✓
```
Přetečení rozsahu (R=−7 až +7 pro 4 bity) nelze opravit.
