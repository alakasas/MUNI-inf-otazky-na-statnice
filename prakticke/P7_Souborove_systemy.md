# P7 — Souborové systémy

> **Zadání:** Blokové zařízení, bloková vrstva, I/O plánovač, RAID, šifrování disku. Obyčejné soubory, alokace volného místa, fragmentace. Adresářová struktura a její reprezentace na disku. Vstup a výstup mapovaný do paměti. *(PB152)*

---

## 1. Blokové zařízení

**Blokové zařízení** je fyzické nebo virtuální zařízení, které poskytuje rozhraní adresovatelného pole bloků pevné velikosti (512 B – 4 kB). Příklady fyzických: HDD, SSD, USB flash disk. Příklady virtuálních: RAID pole, dm-crypt (šifrovaná vrstva) — všechny se navenek tváří jako jedno blokové zařízení.

Klíčová vlastnost: přístup probíhá po celých blocích, nelze přečíst část bloku. Latenci přístupu skrývá **cache** (nejčastěji čtené bloky zůstávají v RAM).

**Bloková vrstva** OS pak poskytuje jednotné abstraktní rozhraní nad všemi blokovými zařízeními — souborový systém nikdy neví, jestli pod ním leží holý SSD, RAID pole nebo šifrovaná vrstva.

```
Fyzický disk:  [ blok 0 | blok 1 | blok 2 | ... | blok N ]
                   ↑ základní jednotka přenosu mezi RAM a diskem
```


---

## 2. Bloková vrstva

**Bloková vrstva** je část OS mezi souborovým systémem a blokovým zařízením. FS nemusí řešit specifika konkrétního zařízení — vždy komunikuje jen s blokovou vrstvou.

```
Souborový systém (ext4, NTFS…)
        ↓
  Bloková vrstva  ← I/O plánovač, cache, write buffer
        ↓
  Blokové zařízení (HDD, SSD, RAID…)
```

Základní operace blokové vrstvy jsou **asynchronní** — procesor odešle požadavek a čeká na potvrzení dokončení, mezitím dělá jinou práci.

**Cache a write buffer:**
- **Cache (čtecí mezipaměť):** pamatuje si naposledy čtené bloky; prefetch načítá bloky dopředu (video přehrávač).
- **Write buffer (zápisový buffer):** odkládá zápisy a posílá je na disk dávkově.

---

## 3. I/O plánovač

**I/O plánovač** přijímá požadavky na čtení/zápis a rozhoduje, v jakém pořadí je odešle na disk. Cíl: maximalizovat propustnost, minimalizovat seek time (pohyb hlavice HDD).

**Proč záleží na pořadí?** Sekvenční přístup je výrazně rychlejší než náhodný — u HDD kvůli pohybu mechanické hlavice, u SSD méně (seek time ≈ 0), ale stále záleží na slučování požadavků.

**Příklad:** 3 vlákna zapisují bloky A₁A₂A₃, B₁B₂B₃, C₁C₂C₃ prokládaně.
- Bez plánovače: 9 oddělených operací.
- S plánovačem: přeskupí na A₁A₂A₃ → B₁B₂B₃ → C₁C₂C₃ = 3 sekvenční zápisy.

**Hlavní algoritmy:**

**mq-deadline** udržuje pro každý směr (čtení/zápis) dvě fronty zároveň:

- **Dispatch queue** — seřazená podle adresy na disku → plánovač normálně zpracovává požadavky odtud, čímž minimalizuje pohyb hlavice.
- **Deadline queue** — seřazená podle času příchodu → každý požadavek dostane při příchodu časové razítko (čtení: 500 ms, zápis: 5 s). Pokud hrozí vypršení deadline, požadavek se předřadí.

Výsledek: disk pracuje efektivně (sekvenčně), ale žádný požadavek nečeká donekonečna — zabraňuje _hladovění_ (starvation). Vhodný pro SSD, kde sekvenční optimalizace není tak kritická, ale férové odbavování ano.

**BFQ** (= Budget Fair Queuing) přiděluje každému procesu "budget" v počtu bloků. Dokud proces budget nevyčerpá, disk obsluhuje výhradně jeho požadavky — hlavice se zbytečně nepřesouvá mezi procesy. Interaktivní procesy (editor, terminál) dostávají malý budget s vysokou prioritou → nízká latence. Procesy na pozadí (záloha, kompilace) dostávají velký budget → vysoká propustnost. Vhodný pro HDD a interaktivní desktop.

**CFQ** (= Completely Fair Queuing) rozděluje bandwidth spravedlivě mezi procesy. Starší algoritmus, na moderních systémech nahrazen BFQ.

> Na SSD se doporučuje `mq-deadline` nebo `none` — agresivní přeuspořádání nepomáhá.

---

## 4. RAID

**RAID** (*Redundant Array of Inexpensive Disks*) zapojuje více fyzických disků jako jedno logické zařízení. Řeší redundanci (odolnost vůči výpadku) a/nebo výkon.

- **Hardwarový RAID:** speciální řadič mimo OS; OS vidí jediný disk.
- **Softwarový RAID:** součást blokové vrstvy OS; OS distribuuje data sám.

**Klíčové levely:**

| Level       | Princip                              | Min. disků | Přežije výpadek  | Kapacita |
| ----------- | ------------------------------------ | ---------- | ---------------- | -------- |
| **RAID 0**  | Striping — bloky střídavě na disky   | 2          | Žádný disk       | 100 %    |
| **RAID 1**  | Mirroring — totéž na každý disk      | 2          | 1 disk           | 50 %     |
| **RAID 5**  | Striping + 1 paritní blok pro stripe | 3          | 1 disk           | (N−1)/N  |
| **RAID 6**  | Striping + 2 paritní bloky           | 4          | 2 disky          | (N−2)/N  |
| **RAID 10** | Striping přes zrcadlené páry         | 4          | 1 z každého páru | 50 %     |

**Proč RAID 0 je rychlý — mechanismus hlaviček:**
U HDD je nejpomalejší operace seek (pohyb hlavice). RAID 0 rozdělí soubor na stripy a zapisuje je paralelně na více disků — každá hlavice se pohybuje nezávisle, propustnost se násobí.

```
Soubor [A B C D]:
  Disk 1: A C          Disk 2: B D
          ↑ zároveň           ↑ zároveň
```

**RAID 0 vs. RAID 1 při čtení:**
- Sekvenční čtení: RAID 0 vede (oba disky čtou různé stripy).
- Náhodné čtení: RAID 1 může vést — řadič posílá každý požadavek na disk s bližší hlavicí; dvě nezávislé hlavice obsluhují souběžné požadavky.

**RAID 10 vs. RAID 01:**
- RAID 10 = nejdřív zrcadlené páry (RAID 1), přes ně striping (RAID 0). Odolnější: přežije výpadek jednoho disku z každého páru.
- RAID 01 = nejdřív dvě stripované sady (RAID 0), ty se zrcadlí (RAID 1). Výpadek 1 disku znefunkční celou jeho sadu, výpadek dalšího ve druhé sadě znamená ztrátu dat.

> Číslice čteme zleva jako postup **od disků nahoru**: RAID 10 = nejdřív 1 (mirroring), nad ním 0 (striping). V kořeni stromu je tedy poslední číslice.

**RAID 5 vs. RAID 6:**
- RAID 5 používá **1 paritní blok** na stripe (XOR všech datových bloků). Výpadek 1 disku → pole přežije a data se rekonstruují. Výpadek 2 disků → ztráta dat.
- RAID 6 přidává **druhý paritní blok** (Q, Reed-Solomon kódování). Dva nezávislé součty umožňují rekonstrukci i při výpadku 2 disků současně (při výpadku dvou datových jsme schopni bloky obnovit z paritních disků — dvě paritní kódování jsou v podstatě dvě různé rovnice o stejných dvou neznámých).
- Praktický rozdíl: při výpadku disku v RAID 5 probíhá náročná **rebuild** operace — ostatní disky jsou pod vysokou zátěží. Pokud v tu dobu selže druhý disk nebo se objeví nečitelný sektor, celé pole je ztraceno. RAID 6 tento scénář přežije.

> ⚠️ RAID není záloha — nechrání před smazáním, ransomwarem ani požárem serveru.

---

## 5. Šifrování disku

**Šifrování disku** chrání data před neoprávněným čtením při fyzickém přístupu k disku (odcizený laptop, vytažený disk). Probíhá na **úrovni bloků** — transparentně pod souborovým systémem.

**Princip:** každý blok se při zápisu zašifruje symetrickou blokovou šifrou, při čtení dešifruje. FS o šifrování neví — vidí jen blokové zařízení jako každé jiné.

**AES** (_Advanced Encryption Standard_) je symetrická bloková šifra — stejný klíč šifruje i dešifruje. Operuje na blocích 128 bitů, klíč má 128, 192 nebo 256 bitů. Zachovává velikost dat (šifrovaný blok má stejnou velikost jako původní). Je hardwarově akcelerovaná na moderních procesorech (instrukce AES-NI) → šifrování disku má minimální výkonnostní dopad.

**V Linuxu — dm-crypt + LUKS:**

**dm-crypt** je vrstva blokového zařízení v jádře, která šifruje/dešifruje bloky za chodu pomocí AES. Sedí mezi fyzickým diskem a souborovým systémem.

**LUKS** (_Linux Unified Key Setup_) je standard pro správu klíčů nad dm-crypt. Klíčový princip: data jsou šifrována **hlavním klíčem** (master key), který je uložen na disku zašifrovaný uživatelským heslem. To umožňuje:

- Mít více hesel pro stejný oddíl (každé heslo dešifruje hlavní klíč)
- Změnit heslo bez přešifrování celého disku — stačí přešifrovat hlavní klíč
- Odvolat přístup smazáním jednoho hesla, aniž ostatní přestanou fungovat

```
Uživatelské heslo
      ↓ (dešifruje)
  Hlavní klíč (uložen v LUKS hlavičce)
      ↓ (šifruje/dešifruje)
  dm-crypt ← AES encrypt/decrypt každého bloku
      ↓
  Fyzický disk (uložena šifrovaná data)
```

**Na Windows — BitLocker:** ekvivalent dm-crypt + LUKS. Také šifruje na úrovni bloků (AES), klíč může být uložen v TPM čipu (automatické odemčení při startu na stejném hardware) nebo chráněn PINem.

|              | dm-crypt + LUKS | BitLocker                |
| ------------ | --------------- | ------------------------ |
| OS           | Linux           | Windows                  |
| Šifra        | AES             | AES                      |
| Správa klíčů | LUKS hlavička   | TPM / PIN / recovery key |
| Více hesel   | ✅               | ✅                        |
| Open source  | ✅               | ❌                        |

---

## 6. Obyčejné soubory a i-node

**Soubor** = pojmenovaná sekvence bajtů uložená v datových blocích + metadata v i-nodu. Abstrakce skrývá blokový charakter — aplikace vidí souvislý proud bajtů. Zápis za konec souboru (`write()` za EOF) jej automaticky prodlouží; FS přidělí nové bloky a aktualizuje i-node.

**I-node** je datová struktura reprezentující soubor (nebo adresář, symlink). Obsahuje metadata, ale **ne jméno** — jméno uchovává adresář.

Co i-node obsahuje:
- Typ (soubor, adresář, symlink)
- Vlastník (UID, GID), přístupová práva
- Časy: přístup (atime), změna dat (mtime), změna i-nodu (ctime — *není* to čas vytvoření; ten má ext4 navíc)
- Velikost, počet hardlinků
- Ukazatele na datové bloky (nebo extendy)

**Jak soubor najít:**
```
/home/alice/doc.txt
  ↓
Adresář "/" → i-node adresáře "home"
  ↓
Adresář "home" → i-node adresáře "alice"
  ↓
Adresář "alice" → i-node souboru "doc.txt"
  ↓
I-node → datové bloky s obsahem souboru
```

**Hardlink vs. symlink:**
- **Hardlink** — druhé jméno v adresáři pro tentýž i-node. Soubor existuje, dokud počet hardlinků > 0. Nemůže překročit hranici FS.
- **Symlink** — soubor obsahující cestu k jinému souboru. Může být dangling (cíl neexistuje). Funguje přes hranice FS.

**File descriptor:** při `open()` jádro přidělí procesu celé číslo (index do tabulky otevřených souborů). Operace `read(fd, ...)` / `write(fd, ...)` pracují s tímto deskriptorem, ne přímo s cestou.

> ⚠️ Lze zaplnit disk i-nody dříve, než dojde místo v datových blocích — nastane při milionech malých souborů.

---

## 7. Adresářová struktura a její reprezentace na disku

**Adresář** je speciální soubor — jeho obsah je seznam dvojic `(jméno → číslo i-nodu)`. Hierarchie adresářů se na disku realizuje přes tři vrstvy: superblok a skupinové struktury, i-node tabulku a datové bloky.

### Fyzické rozložení na disku (ext4)

Disk je rozdělen do **alokačních skupin** (block groups). Každá skupina obsahuje:

```
[ Superblock* | Group Descriptor | Block Bitmap | Inode Bitmap | Inode Table | Data Blocks ]
  * jen v některých skupinách (kopie)
```

- **Superblock** — globální metadata FS: počet bloků, velikost bloku, UUID, verze. Více kopií = ochrana před korupcí.
- **Group Descriptor** — metadata této konkrétní alokační skupiny: kde v ní leží Block Bitmap, Inode Bitmap a Inode Table (jejich blokové adresy). Bez něj by jádro nevědělo, kde v dané skupině hledat.
- **Block Bitmap** — 1 bit = 1 datový blok; říká, které bloky jsou volné.
- **Inode Bitmap** — 1 bit = 1 i-node slot; říká, které i-nody jsou obsazené.
- **Inode Table** — pole i-nodů (každý 128–256 B); každý soubor i adresář má právě jeden i-node.
- **Data Blocks** — sem ukazují i-nody; pro soubor obsahují data, pro adresář obsahují seznam záznamů `(jméno → i-node číslo)`.

**Adresář je tedy i-node v Inode Table, jehož datové bloky v Data Blocks obsahují záznamy mapující jména na čísla i-nodů dalších souborů a adresářů.**

### Implementace adresáře

Záznamy v datových blocích adresáře mohou být organizovány třemi způsoby:

|Typ|Princip|Složitost|Poznámka|
|---|---|---|---|
|**Lineární seznam**|Netříděný seznam záznamů|O(n)|Pomalé pro velké adresáře|
|**Hash tabulka**|Hash(jméno) → blok|O(1)|ext4 výchozí (HTree)|
|**B+ strom**|Jména jako klíče stromu|O(log n)|btrfs, NTFS|

**Formát záznamu v adresáři (ext4):**

```
[ inode# (4B) | rec_len (2B) | name_len (1B) | file_type (1B) | name ]
```

Každý adresář vždy obsahuje `.` (sám na sebe) a `..` (rodič).

**B+ strom v FS** — souborové systémy preferují B+ strom před B-stromem:

- Data jen v listech → vnitřní uzly jsou menší → větší větvení → méně čtení z disku.
- Listy propojeny seznamem → výpis adresáře je sekvenční průchod listů (bez návratu do kořene).

### Jak se soubor najde na disku

Celý proces od cesty k datům:

```
/home/alice/doc.txt
        ↓
Superblok → kde jsou alokační skupiny, velikost bloku
        ↓
Group Descriptor → kde v této skupině leží Inode Table a Data Blocks
        ↓
Root i-node (číslo 2) z Inode Table → jeho Data Blocks = záznamy adresáře "/"
        ↓
Záznam "home" → i-node číslo X → jeho Data Blocks = záznamy adresáře "home"
        ↓
Záznam "alice" → i-node číslo Y → jeho Data Blocks = záznamy adresáře "alice"
        ↓
Záznam "doc.txt" → i-node číslo Z → jeho Data Blocks = obsah souboru
```

Každý krok = přečíst i-node z Inode Table → přečíst jeho Data Blocks z disku.

---

## 8. Alokace volného místa

FS musí vědět, které bloky jsou volné. Tři přístupy:

**Bitmapa:** 1 bit = 1 blok. Flipování bitu je atomické. Blok bitmapy (4 kB) pokryje 32 768 bloků = 128 MB úložiště.

**Extendy (extent-based alokace):** místo seznamu bloků ukládá i-node rozsahy — dvojice `(začátek, délka)`.
```
Soubor na blocích 100–199 a 300–349:
  Bez extentů: 150 záznamů (jeden za každý blok)
  S extendy:   2 záznamy: (100, 100) a (300, 50)
```
ext4 ukládá až 4 extendy přímo v i-nodu; pokud je soubor víc fragmentovaný, použije strom extentů.

**B+ strom volného místa:** klíče jsou adresy bloků, podstromy tvoří intervaly volných rozsahů. Používá btrfs (= B-tree file system).

Při alokaci se FS snaží přidělit **sousední bloky** → méně fragmentace, rychlejší sekvenční čtení.

### Alokační strategie

Obecné strategie výběru volného místa jsou first fit (první dostatečně velký rozsah), best fit (nejmenší vyhovující rozsah) a next fit (first fit začínající od posledního přidělení). V praxi je ale důležitější _kde_ na disku bloky leží, nejen že jsou volné.

**Block group alokace (ext4):** při vytvoření souboru se ext4 snaží alokovat jeho datové bloky ve stejné alokační skupině jako jeho i-node. Soubor tak leží fyzicky blízko svých metadat — čtení souboru nevyžaduje přeskakování mezi vzdálenými částmi disku. Obdobně se nové soubory v adresáři alokují do stejné skupiny jako adresář samotný, takže obsah adresáře bývá fyzicky pohromadě.

```
Alokační skupina 3:
  [ ... | Inode Table | ... | Data Blocks          ]
              ↑                    ↑
          i-node "doc.txt"    datové bloky "doc.txt"
          (metadata)          (obsah souboru)
          → ve stejné skupině → méně seeků při čtení
```

---

## 9. Fragmentace

**Fragmentace** = roztříštěnost dat nebo volného místa na disku.

**Vnější fragmentace:** soubory nejsou uloženy v souvislém rozsahu bloků — jsou rozházeny po disku. Čtení souboru vyžaduje přeskakování hlavice → zpomalení (hlavně u HDD).

**Vnitřní fragmentace:** poslední blok souboru není plně využit (soubor 100 B v bloku 4 kB → 3 996 B ztraceno).

**Defragmentace:** přesune bloky tak, aby soubory ležely v souvislých rozsazích.
- Na HDD: výrazně zlepší výkon.
- Na SSD: zbytečné a škodlivé (opotřebovává buňky flash paměti; SSD má interní wear leveling).

---

## 10. Vstup a výstup mapovaný do paměti (mmap)

**Problém se standardním I/O (`read`/`write`):**
Při `read(fd, buf, n)` jádro zkopíruje data z page cache do uživatelského bufferu — zbytečná kopie navíc. Při každém volání dochází k přepnutí režimu procesoru (user → kernel → user).

**Memory-mapped I/O (`mmap`):** soubor se namapuje přímo do virtuálního adresního prostoru procesu — stránky souboru jsou stránky procesu.

```c
// Příklad použití mmap
int fd = open("soubor.txt", O_RDONLY);
char *ptr = mmap(NULL, size, PROT_READ, MAP_SHARED, fd, 0);
// ptr[0] až ptr[size-1] → přímo obsah souboru, bez kopírování
munmap(ptr, size);
```

**Jak funguje:**
1. `mmap()` vytvoří mapování — žádná data se ještě nenačítají (líné načítání).
2. Proces přistoupí na adresu → **page fault** → jádro načte příslušnou stránku z disku.
3. Více procesů může sdílet tentýž soubor v page cache.

**Praktický příklad — sdílení kódu knihoven:** když 100 procesů používá `libc.so`, jádro ji načte do page cache jen jednou. Každý proces ji namapuje do svého adresního prostoru přes `mmap` — sdílejí tutéž fyzickou stránku v RAM, žádné kopírování. Bez mmap by každý proces musel mít vlastní kopii v paměti.

**Typy mapování:**
- `MAP_SHARED` — změny jsou viditelné ostatním procesům a zapíší se do souboru (`msync` vynutí flush).
- `MAP_PRIVATE` — copy-on-write: změny jsou soukromé, disk se nezmění.

**Porovnání Standard I/O vs. mmap:**

| Vlastnost | `read`/`write` | `mmap` |
|---|---|---|
| Kopírování dat | Page cache → uživatelský buffer (2×) | Přímo mapováno (0–1×) |
| Přepnutí do jádra | Každé volání | Jen při page fault |
| Sdílení mezi procesy | Složité | Přirozené (sdílená stránka) |
| Vhodné pro | Sekvenční streaming | Read-heavy, random access, sdílení |
| Nevýhoda | Extra kopie | Page fault overhead; správa mapování |

> Oba mechanismy řídí **procesor** — na rozdíl od DMA, kde data přenáší zařízení přímo do RAM.

---

## 11. Porovnání souborových systémů

| Vlastnost | FAT32 | ext3 | ext4 | NTFS |
|---|---|---|---|---|
| Použití | USB, SD karty | Starší Linux | Moderní Linux | Windows |
| Žurnálování | ❌ | ✅ metadata | ✅ metadata (+ data) | ✅ metadata |
| Extendy | ❌ | ❌ | ✅ | ✅ (runs) |
| Přístupová práva | ❌ | POSIX | POSIX | ACL |
| Max. velikost souboru | 4 GB | 2 TB | 16 TB | ~16 EB |
| Fragmentace | Silná | Střední | Nízká | Nízká |
| B+ strom adresáře | ❌ | ❌ | ✅ (HTree) | ✅ (MFT indexy) |

**FAT32:** (=File Allocation Table) jednoduchá tabulka alokace — každý cluster odkazuje na další v řetězci. Přenositelný, ale bez žurnálování a práv.

**ext3 → ext4:** ext4 přidalo extendy, delayed allocation (bloky se přidělují až při skutečném zápisu → méně fragmentace), HTree adresáře a větší limity.

**NTFS:** (=New Technology File System) místo i-node tabulky používá MFT (Master File Table) — každý záznam 1 kB, malá data souboru mohou být uložena přímo v záznamu MFT (resident data).

---

## Extra — méně pravděpodobné, ale možné otázky

**Žurnálování — 3 módy ext4:**
- `data=journal` — žurnálují se metadata i data; nejbezpečnější, nejpomalejší.
- `data=ordered` *(výchozí)* — žurnálují se jen metadata; data se zapíší na disk před commitem → soubor může být po havárii zkrácen, ale nebude obsahovat "smetí".
- `data=writeback` — žurnálují se jen metadata; data mohou být na disku ještě z dřívějška → nejrychlejší, nejméně bezpečný.

**Hammingův kód (RAID 2):** lineární kód, který opraví 1 chybný bit, nebo detekuje až 2 (viz P3). RAID 2 je historický, v praxi se nepoužívá.

**TRIM (SSD + šifrování):** TRIM informuje SSD o volných blocích, aby je mohl vymazat dopředu. Při kombinaci se šifrováním TRIM prozradí, které bloky jsou prázdné → bezpečnostní kompromis. Řešení: TRIM na šifrovaném zařízení nepovolit (dm-crypt ho ve výchozím stavu blokuje), nebo tento únik vědomě přijmout kvůli výkonu a životnosti SSD.

**Snapshoty:** kopie stavu FS v čase. Využívají copy-on-write — ukládají jen změny oproti předchozímu stavu (jako git commits). Podporuje btrfs, ZFS.

**DMA vs. PIO:**
- PIO: procesor čte/zapisuje data sám (aktivní čekání) — rychlé pro malé objemy.
- DMA: zařízení zapisuje přímo do RAM bez účasti CPU; CPU dostane přerušení po dokončení.
- IO-MMU: chrání před tím, aby DMA zařízení přepsalo kód jádra (překlad adres, izolace).

**RAID 11** (akademický): zrcadlení dvou RAID 1 polí → přežije výpadek až 3 disků, ale využití kapacity jen 25 %.
