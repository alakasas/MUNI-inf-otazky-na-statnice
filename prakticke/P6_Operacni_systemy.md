# P6 — Operační systémy

> **Zadání:** Architektura operačního systému, architektura jádra, základní režimy procesoru. Programovací rozhraní, knihovny. Uživatel, přístupová práva, virtualizace. Virtuální paměť, proces a stránkové tabulky. Vlákno, plánování vláken a procesů. Souběžnost, uváznutí, přidělování zdrojů. Vznik procesu a spuštění programu v systémech POSIX, copy-on-write. *(PB152)*

---

## 1. Operační systém

**Operační systém** je software, který tvoří prostředníka mezi hardwarem a aplikacemi. Poskytuje aplikacím jednotné rozhraní k hardwaru — program nemusí vědět, na jakém konkrétním CPU nebo disku běží. Zároveň spravuje sdílené prostředky (paměť, procesorový čas, I/O) mezi více běžícími programy a zajišťuje, že se navzájem neovlivňují.

**Komponenty OS:**
- **Kernel** — jádro; běží v privilegovaném režimu; spravuje prostředky, vyřizuje systémová volání, zajišťuje izolaci procesů
- **Knihovny** — optimalizované funkce přístupné programům (např. `libc` — `printf`, `malloc`)
- **Daemony** — procesy na pozadí zajišťující údržbu (synchronizace času, systémové logování, síťová konfigurace…)
- **Shell / rozhraní** — CLI nebo GUI pro interakci s uživatelem

**Typy architektur OS:**

- **Kernel-based** — OS je organizován kolem jádra, které řídí všechny ostatní komponenty. Liší se tím, co jádro obsahuje — monolitické, mikrojádro, hybridní.
- **Vrstvená** — OS je rozdělen do hierarchických vrstev; každá vrstva komunikuje pouze s vrstvou bezprostředně pod sebou. Čistý design, ale špatně se definují hranice vrstev a mezivrstevní volání jsou pomalá.
- **Modulární** — komponenty OS jsou oddělené moduly s definovanými rozhraními; lze je vyměňovat bez dopadu na zbytek systému. Příklad: macOS.
- **Klient-server** — procesy se dělí na klienty (žádají o službu) a servery (poskytují službu); komunikace výměnou zpráv. Koreluje s mikrojádrovou architekturou.
- **Virtualizovaná** — OS běží ve virtuálním stroji nad hypervisorem (např. KVM, VMware).

---

## 2. Architektura jádra

**Jádro** je část OS zavedená do paměti jako první; řídí všechny ostatní komponenty.

| Typ             | Popis                                                                                                                                                                                                                               | Příklad   |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| **Monolitické** | Vše v privilegovaném režimu (FS, drivery, síť, šifrování). Efektivní — komponenty se volají přímo bez přepínání kontextu. Nevýhoda: bezpečnostní riziko, chyba v driveru může shodit celý systém.                                   | Linux     |
| **Mikrojádro**  | V privilegovaném režimu jen absolutní minimum: přerušení, plánování, MMU, IPC. Vše ostatní (FS, drivery, síť) jsou samostatné procesy-servery v user space. Pád serveru ≠ pád systému. Nevýhoda: komunikace přes IPC přidává režii. | Mach, QNX |
| **Hybridní**    | Kompromis — výkonnostně kritické části (FS) v jádru, méně kritické (ovladače) v user space.                                                                                                                                         | Windows   |

**Klíčový trade-off:** monolitické jádro je rychlejší (přímá volání uvnitř kernelu), mikrojádro je bezpečnější a stabilnější (izolace komponent). Hybridní se snaží vzít to nejlepší z obou.

**Architektura jádra určuje, kde leží hranice mezi jádrem a zbytkem OS** — tedy které komponenty běží v privilegovaném režimu a které v user space:

| Komponenta                          | Monolitické | Mikrojádro          |
| ----------------------------------- | ----------- | ------------------- |
| Správa paměti, přerušení, plánování | jádro       | jádro               |
| Drivery zařízení                    | jádro       | user space (server) |
| Filesystém                          | jádro       | user space (server) |
| Síťový stack                        | jádro       | user space (server) |
| Knihovny, daemony, shell            | user space  | user space          |

U **modulárního** jádra (např. Linux s `lsmod`) zůstává jádro monolitické, ale komponenty jako drivery lze za běhu načítat a odebírat jako moduly — bez restartu systému.

Jádro je **namapováno do adresního prostoru každého procesu** — přepnutí do kernel mode při syscallu tak nevyžaduje výměnu stránkové tabulky, pouze změnu privilege levelu. Bez toho by každé systémové volání bylo výrazně dražší.

---

## 3. Režimy procesoru a systémová volání

**Privilegovaný režim (kernel mode):** neomezený přístup k HW, mapování paměti, I/O, práce s registry. Pouze pro kernel.

**Uživatelský režim (user mode):** omezené operace; běží v něm aplikace, knihovny, daemony.

x86 má 4 úrovně — tzv. **ringy** (Ring 0 = kernel, Ring 3 = aplikace).

**Jak funguje systémové volání (přechod user → kernel):**
1. Program předá parametry (číslo syscallu + argumenty) přes registry
2. Provede instrukci `syscall` / `int 0x80` — **trap**
3. CPU přepne do privilegovaného režimu a skočí na pevně daný vstupní bod v kernelu
4. Kernel provede operaci, přepne zpět do user mode, vrátí výsledek

> Bezpečnost: program nemůže skočit kamkoliv do kernelu — CPU ho vždy přesměruje na předem definovaný handler.

**Přerušení** jsou mechanismus, kterým CPU pozastaví aktuální instrukci a předá řízení handleru.
- **Hardwarová (vnější):** stisk klávesy, příchod paketu, tiknutí časovače (základ preemptivního plánování)
- **Trap** (záměrné SW): systémová volání
- **Fault** (opravitelná chyba): page fault — kernel chybu opraví, instrukce se zopakuje
  - Neumí-li kernel fault opravit (dělení nulou, neplatný přístup), pošle procesu signál (`SIGFPE`, `SIGSEGV`), což ho obvykle ukončí
- **Abort** (vážná neopravitelná chyba): selhání hardwaru, double fault

---

## 4. Programovací rozhraní a knihovny

**POSIX (Portable Operating System Interface)** — standard definující rozhraní mezi programy a OS: systémová volání a C API (`open`, `fork`, `pthread_create`…), chování procesů a vláken, shellové příkazy, strukturu souborového systému. Cíl: přenositelnost programů mezi UNIXovými systémy. Splňují: Linux, macOS, FreeBSD.

**`libc`** je implementace POSIXu v C — uvnitř volá systémová volání kernelu.

**API** (Application Programming Interface) — abstrakce definující jak program komunikuje s knihovnami nebo OS. Zajišťuje přenositelnost.

**ABI** (Application Binary Interface) — pravidla komunikace na úrovni strojového kódu (konvence volání funkcí, formát zásobníku). Program komunikuje s kernelem přes ABI.

**Statické vs. dynamické knihovny:**

| | Statické (`.a`) | Dynamické (`.so` / `.dll`) |
|-|-----------------|---------------------------|
| Linkování | Při kompilaci — kód se zkopíruje do binárky | Za běhu — kód zůstává v knihovně |
| Duplicita | Každý program má vlastní kopii | Sdílená jedna kopie v paměti |
| Upgrade | Nutná rekompilace | Stačí vyměnit soubor knihovny |
| Závislosti | Žádné za běhu | Knihovna musí být přítomna |

---

## 5. Program, proces, vlákno

**Program** — konečná posloupnost instrukcí a dat popisující výpočet. Jde o pasivní entitu — nemá stav, nevykonává se sám od sebe. Teprve jeho zavedením do paměti a spuštěním vzniká proces.

**Proces** — spuštěná instance programu. Má vlastní virtuální adresní prostor, zásobník, haldu, otevřené soubory. Vytvoření procesu je drahé. Složení: PID, kód, registry, zásobník, halda, proměnné prostředí, reakce na signály. Stav procesu udržuje **PCB (Process Control Block)**.

**Vlákno** — výpočetní jednotka uvnitř procesu. Sdílí adresní prostor procesu (kód, haldu, globální proměnné), ale má **vlastní zásobník a registry**. Levnější než proces. Stav vlákna udržuje **TCB (Thread Control Block)**.

> Vztah: Program → *(spuštění)* → Proces → *(vytvoření)* → Vlákna

**Sdílení paměti:** vlákna sdílí vše kromě zásobníku → nutná synchronizace přístupu ke sdíleným datům.

**Stavy procesu** a přechody mezi nimi:

```
         admit            (◄time-out, dispatch►)
  new ──────────► ready ◄───────────────────────► running ──► terminated
                    ▲                                 │
                    │    I/O done                     │
                    └────────── waiting ◄─────────────    interrupt
```

- **new** — proces byl právě vytvořen (alokace PCB, přidělení PID)
- **ready** — čeká ve frontě na přidělení procesoru
- **running** — právě se vykonává na CPU
- **waiting** — čeká na událost (dokončení I/O, uplynutí časovače…); procesor může dostat jiný proces
- **terminated** — skončil; PCB ještě existuje, dokud rodič nepřevezme návratový kód

**Přepínání kontextu:** při přepnutí OS uloží registry běžícího procesu do jeho PCB, vymění stránkovou tabulku, vyprázdní TLB (pokud CPU nerozlišuje záznamy podle procesu) a obnoví registry nového procesu z jeho PCB. Cache obsahuje data předchozího procesu, takže nový má zpočátku mnoho výpadků → proto je přepínání drahé.

---

## 6. Virtuální paměť a stránkování

OS **virtualizuje paměť** — každý proces vidí vlastní adresní prostor, i když fyzická paměť je sdílená. Důvody: izolace procesů, ochrana, řešení fragmentace.

**MMU (Memory Management Unit)** — součást CPU, překládá virtuální adresy na fyzické pomocí stránkové tabulky (každý proces má vlastní).

**Stránkování:** paměť je rozdělena na bloky pevné velikosti:
- **Stránka** = blok virtuální paměti (typicky 4 KB)
- **Rámec** = blok fyzické paměti stejné velikosti

Virtuální adresa se skládá z **čísla stránky** (index do stránkové tabulky) + **offsetu** (pozice v rámci stránky).

**Výpočet:** stránka velikosti 2ⁿ B → offset má **n bitů**, zbytek adresy je číslo stránky.
- Příklad: 32b adresní prostor, stránky 4 KB = 2¹² → offset = 12 bitů, číslo stránky = 20 bitů

**TLB (Translation Lookaside Buffer)** — cache posledních překladů; při přepnutí kontextu se vymaže (flush) → přepínání není zadarmo.

**Page fault** — CPU vyvolá výjimku, když proces přistoupí na adresu bez platného mapování:
- stránka odložena na disk (swap) → kernel načte zpět
- COW stránka → kernel vytvoří kopii
- neplatný přístup → segfault, ukončení procesu

---

## 7. Vznik procesu v POSIX a copy-on-write

**`fork()`** — vytvoří kopii aktuálního procesu. Zkopíruje se stránková tabulka, tabulka file descriptorů, env variables a alokuje se nový PCB. Rodič i dítě pokračují od stejného místa, liší se návratovou hodnotou (`0` = dítě, `>0` = rodič s PID dítěte).

**Copy-on-write:** `fork` nekopíruje fyzickou paměť okamžitě — místo toho obě stránkové tabulky ukazují na tatáž data označená READ-ONLY. Teprve při pokusu o zápis kernel vytvoří soukromou kopii té stránky. Zbytek fyzické paměti zůstává sdílený.

```c
pid_t pid = fork();
if (pid == 0) {
    // dítě
    execv("/bin/ls", args);  // nahradí paměť novým programem
} else {
    // rodič
    waitpid(pid, &status, 0);  // čeká na ukončení dítěte
}
```

**`exec()`** — přepíše celou paměť procesu novým programem. Spuštění nového programu = `fork` + `exec`.

**`waitpid()`** — rodič čeká na ukončení dítěte a převezme jeho návratový kód. Bez `waitpid` vznikají **zombie procesy** (PCB dítěte zůstává v kernelu).

**Vlákna v POSIX:**
```c
pthread_create(&tid, NULL, funkce, arg);  // vytvoří vlákno
pthread_join(tid, &retval);               // čeká na dokončení vlákna
pthread_exit(retval);                     // ukončí volající vlákno
```

V POSIXu je vše soubor — přístup přes **file descriptor** (index do tabulky otevřených souborů procesu).

---

## 8. Plánování (Scheduling)

**Plánovač (scheduler)** je součást kernelu. Rozhoduje, které vlákno dostane procesor. Cíl: maximální propustnost, férovost, minimální latence.

**Preemptivní plánování** — OS může kdykoliv odebrat procesor bez souhlasu vlákna (timer interrupt). Programy nemohou zablokovat systém. Nejčastěji používané.

**Kooperativní plánování** — vlákno se samo vzdá procesoru. Efektivní, ale jeden špatný program zablokuje celý systém.

**Algoritmy:**

| Algoritmus | Princip | Výhoda | Nevýhoda |
|------------|---------|--------|----------|
| **FCFS / FIFO** | Pořadí příchodu | Jednoduché | Convoy effect (dlouhý job blokuje ostatní) |
| **Round Robin** | Každý dostane stejné časové kvantum dokola | Férovost, nízká latence | Není optimální pro různě dlouhé joby |
| **SJF** | Nejkratší job první | Minimální průměrná čekací doba | Starvation dlouhých jobů; nutno znát délku |

SJF může být **preemptivní** (přeruší běžící job, pokud přijde kratší) nebo **nepreemptivní** (běžící job doběhne).

**Příklad Round Robin** (kvantum = 20 ms), procesy P1(53 ms), P2(17 ms), P3(68 ms), P4(24 ms):

```
čas:   0   20   37   57   77   97  117  121  134  154  162
       │ P1 │ P2 │ P3 │ P4 │ P1 │ P3 │ P4 │ P1 │ P3 │ P3 │
běží:    20   17   20   20   20   20    4   13   20    8
```
- P2 skončí ve 37 ms (zbývalo jen 17 ms → nedočerpá kvantum)
- Který proces běží v čase 120 ms? → **P4** (začal ve 117, zbývaly mu 4 ms, skončí ve 121)
- Od času 134 zbývá jen P3, dostává proto procesor opakovaně až do konce ve 162 ms

**Přepínání kontextu** = uložení registrů do PCB, výměna stránkové tabulky, případně flush TLB, obnovení registrů z PCB nového procesu. Drahá operace.

---

## 9. Souběžnost a synchronizace

**Race condition** — nedeterministická chyba způsobená proložením instrukcí souběžných vláken při přístupu ke sdíleným datům.

**Kritická sekce** — část kódu, která nesmí být proložena instrukcemi jiného vlákna (přistupuje ke sdíleným datům). Realizujeme zámkem.

**Mutex** — zámek pro **vzájemné vyloučení** (mutual exclusion); přístup má vždy jen jedno vlákno; vlákno, které zamklo, musí samo odemknout.
```c
pthread_mutex_lock(&mutex);    // vstup do kritické sekce (blokující)
// ... kritická sekce ...
pthread_mutex_unlock(&mutex);  // výstup
```

**Semafor** — čítač; dovoluje přístup danému *počtu* vláken. Odemknout může **jakékoliv** vlákno (na rozdíl od mutexu). Inicializace s 0 slouží jako synchronizační signál (čekej, až nastane událost).
```c
sem_init(&sem, 0, N);  // N = počet vláken, která mohou vstoupit zároveň
sem_wait(&sem);        // odečti (vstup); blokuje při 0
sem_post(&sem);        // přičti (výstup)
```

**Podmínková proměnná** — blokuje vlákno, dokud jiné nezavolá `signal`; vždy se používá s mutexem. Podmínku kontrolujeme v cyklu.

**Bariéra** — zadržuje vlákna, dokud jich nedorazí požadovaný počet; pak všechna pustí najednou.

**Porovnání synchronizačních primitiv:**

| | Mutex | Semafor | Podmínková proměnná | Bariéra |
|-|-------|---------|---------------------|---------|
| Počet vláken | 1 | N | 1+ | přesně N |
| Kdo odemyká | jen zamykající | kdokoliv | kdokoliv (signal) | automaticky |
| Typické použití | kritická sekce | omezení kapacity, signalizace | čekání na podmínku | synchronizace fází |

**Problém producenta a konzumenta** — producent vkládá do fronty, konzument odebírá. Řešení semafory:
```c
sem_t empty;  // volná místa (init = N)
sem_t full;   // plná místa  (init = 0)
pthread_mutex_t m;

// Producent:              // Konzument:
sem_wait(&empty);          sem_wait(&full);
pthread_mutex_lock(&m);    pthread_mutex_lock(&m);
// vlož                    // odeber
pthread_mutex_unlock(&m);  pthread_mutex_unlock(&m);
sem_post(&full);           sem_post(&empty);
```

---

## 10. Uváznutí (Deadlock) a přidělování zdrojů

**Deadlock** nastane, když dvě nebo více vláken čekají navzájem na uvolnění zdrojů, které drží to druhé — žádné nemůže pokročit.

```
Vlákno 1: lock(A) → čeká na B
Vlákno 2: lock(B) → čeká na A   ← cyklus = deadlock
```

**Coffmanovy podmínky** — deadlock může nastat jen pokud platí *všechny 4*:

1. **Vzájemné vyloučení** — zdroj může být držen nejvýše jedním vláknem
2. **Hold and Wait** — vlákno drží zdroj a čeká na další
3. **Neodnímatelnost** — zdroj nelze vláknu násilně odebrat
4. **Kruhové čekání** — existuje cyklus závislostí (RAG obsahuje cyklus)

**Řešení deadlocku:**
- **Prevence:** porušit jednu z Coffmanových podmínek (např. vždy zamykat ve stejném pořadí → žádné kruhové čekání)
- **Detekce pomocí RAG:** RAG = orientovaný graf (uzly = vlákna + zdroje; hrana P→R = čeká, R→P = přiděleno); má-li každý zdroj jedinou instanci, deadlock ↔ cyklus v RAG; při více instancích je cyklus jen nutná podmínka
- **Pštrosí algoritmus:** ignorovat deadlocky, pokud jsou vzácné (používáno v praxi)

**Starvation** — vlákno není nikdy naplánováno, přestože systém běží normálně. Systém jako celek funguje, ale dané vlákno nedostává příležitost (typicky u priority scheduling).

**Livelock** — vlákna aktivně reagují na sebe navzájem, ale žádné nepokročí (vytěžují CPU).

**Spinlock** — aktivní čekání. Vlákno se v cyklu dokola snaží získat zámek místo toho, aby bylo uspáno. Efektivní při čekání zlomku milisekundy, jinak vytěžuje CPU.

---

## 11. Uživatel, přístupová práva

**Uživatel** je abstrakce vlastníka — každý proces běží pod nějakým uživatelem a má jeho práva. Každý soubor patří uživateli. Root má výjimku z ověřování.

**Přístupová práva v UNIXu:** `rwxr-x---` (9 bitů = 3 pro vlastníka, 3 pro skupinu, 3 pro ostatní)
- `r` = čtení, `w` = zápis, `x` = spuštění; v osmičkové soustavě (např. `750`)
- **DAC** (Discretionary): vlastník rozhoduje; **MAC** (Mandatory): centrální autorita

**Jak číst práva:**
```
 rwx      r-x      ---
  │        │        │
vlastník  skupina  ostatní
4+2+1=7   4+0+1=5  0         → celkem 750

(r = 4, w = 2, x = 1)
```

**Praktické příkazy:**
```bash
chmod 750 soubor        # vlastník rwx, skupina r-x, ostatní ---
chmod u+x soubor        # přidej vlastníkovi právo spuštění
chmod o-r soubor        # odeber ostatním právo čtení
ls -l soubor            # zobraz práva: -rwxr-x--- 1 user group 1234 ...

chown jan soubor # změň vlastníka na jan
chown jan:vyvoj soubor # změň vlastníka na jan a skupinu na vyvoj
chgrp vyvoj soubor # změň pouze skupinu na vyvoj
```

Kernel ověřuje práva při každém systémovém volání (`open`, `exec`…) — proces nemůže obejít kontrolu.

**Principle of least privilege** — každý subjekt dostane jen práva, která nezbytně potřebuje.

---
## 12. Virtualizace OS

Bez virtualizace platí: jeden fyzický stroj = jeden běžící OS. Virtualizace toto boří — umožňuje spustit více OS na jednom fyzickém stroji zároveň, přičemž každý si myslí, že má hardware jen pro sebe.

Zajišťuje to **hypervisor** — software stojící mezi fyzickým hardwarem a virtualizovanými systémy. Každý virtualizovaný OS (tzv. **guest**) dostane virtualizované prostředky: virtuální CPU, virtuální paměť, virtuální disk.

### Typy hypervisorů

**Typ 1 — bare-metal:** hypervisor běží přímo na hardwaru bez hostitelského OS. Nižší režie, lepší výkon a izolace. Použití: datová centra, servery. Příklady: VMware ESXi, Xen.

**Typ 2 — hosted:** hypervisor běží jako aplikace na hostitelském OS. Jednodušší instalace, ale vyšší režie (dvě vrstvy OS). Příklady: VirtualBox, QEMU.

### Typy virtualizace

**Nativní (plná) virtualizace** — guest OS běží beze změn; instrukce se spouštějí přímo na HW s podporou procesoru (Intel VT-x / AMD-V). Hypervisor zachytí privilegované instrukce a emuluje je. Nejběžnější přístup dnes.

**Paravirtualizace** — guest OS je upraven tak, aby věděl, že běží ve virtuálním prostředí, a spolupracoval s hypervisorem přímo (místo privilegovaných instrukcí volá hypervisor explicitně). Výsledek je téměř nativní rychlost, ale vyžaduje modifikaci guest OS.

**Emulace** — hypervisor interpretuje každou instrukci softwarově (bez HW podpory). Umožňuje virtualizovat úplně jiný HW, než je k dispozici fyzicky (např. spustit ARM binárku na x86). Výrazně pomalejší než ostatní přístupy.

**Kontejner** (např. Docker) — není plná virtualizace; nespouští vlastní jádro, ale sdílí jádro hostitele. Izolace je zajištěna linuxovými mechanismy: **namespaces** (izoluje PID, síť, filesystém, uživatele) a **cgroups** (omezuje prostředky: CPU, paměť, I/O). Výrazně lehčí než VM, ale s nižší mírou izolace.

### Porovnání

| |VM — plná virtualizace|Paravirtualizace|Kontejner|
|---|---|---|---|
|Vlastní jádro|✓|✓|✗|
|Úprava guest OS|Ne|Ano|Ne|
|Výkon|Vysoký s HW podporou, bez ní nízký|Vysoký|Téměř nativní|
|Izolace|Silná|Silná|Slabší|
|Typické použití|Různé OS, silná izolace|Servery vyžadující výkon|Mikroservisy, CI/CD|

---

## Extra

### Detailní mechanismus COW (page fault při zápisu)
1. `fork()` → kernel zkopíruje stránkovou tabulku, označí všechny sdílené stránky READ-ONLY + COW příznak
2. Zápis → page fault → kernel vytvoří soukromou kopii té stránky pro zapisující proces, nastaví R/W
3. Ostatní stránky zůstávají sdílené

### Výpočet offsetu — postup
Stránka velikosti S bajtů → offset = log₂(S) bitů. Číslo stránky = zbývající bity adresy.
Příklad: 64b adresní prostor, stránky 4 KB → offset = 12 b, číslo stránky = 52 b.

### Zombie proces
Proces skončil, ale rodič nezavolal `waitpid` → PCB zůstává v kernelu. Řešení: vždy volat `waitpid`, nebo nastavit handler pro `SIGCHLD`.

### Banker's algorithm
Algoritmus **vyhýbání se** deadlocku (*avoidance*) pro systémy se známými maximálními požadavky. Před každou alokací simuluje, zda výsledný stav je **bezpečný** (existuje pořadí, v němž všechny procesy doběhnou). V praxi málo používaný — nutno znát maxima předem.

### Petersonův algoritmus
Softwarové řešení vzájemného vyloučení pro 2 vlákna bez HW podpory. Vyžaduje, aby CPU a překladač nepřeházely paměťové operace — na moderních CPU jsou proto nutné paměťové bariéry.

### Typy virtualizace
- **Nativní:** instrukce přímo na HW (Intel VT-x / AMD-V)
- **Paravirtualizace:** guest OS upraven pro spolupráci s hypervisorem; téměř nativní rychlost
- **Emulace:** interpretace instrukcí (JIT); umožňuje virtualizovat jiný HW (staré konzole)

### Detached threads
Vlákno označené jako detached nelze joinovat — prostředky se uvolní automaticky při ukončení. Vhodné pro fire-and-forget úlohy.

### Přepínání kontextu — co přesně se ukládá
Uloží se: registry (GPR, PC, SP, příznaky), odkaz na stránkovou tabulku. Neukládá se obsah cache a TLB → nový proces má zpočátku mnoho výpadků → proto je přepínání drahé.
