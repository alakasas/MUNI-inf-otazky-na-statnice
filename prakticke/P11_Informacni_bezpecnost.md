# P11 — Informační bezpečnost

> **Zadání:** Řízení identity a přístupu. Ochrana soukromí – koncepty a metody. Síťové útoky. Bezpečné programování a vývoj SW. Použitelná bezpečnost. *(PV080)*

---
## 1. Řízení identity a přístupu

### Identita

**Identita** = podmnožina atributů dostačující k jednoznačné identifikaci osoby v dané množině.

- Jedna osoba může mít **více identit** (pracovní, soukromá, online)

**Částečná identita** = výběr atributů relevantních pro konkrétní roli. Každý člověk má jednu celkovou identitu, ale v různých kontextech z ní ukazuje jen část — ostatní atributy jsou pro daný systém irelevantní a systém by je tím pádem neměl znát.

- _Příklad 1:_ u lékaře → relevantní: jméno, rodné číslo, diagnóza. Irelevantní: zaměstnavatel, koníčky.
- _Příklad 2:_ v práci → relevantní: jméno, pracovní pozice, přístupová oprávnění. Irelevantní: zdravotní stav, adresa.

### Autentizace vs. Autorizace

**Autentizace** = ověření *kdo jsi* → **Autorizace** = rozhodnutí *co smíš*. Autentizace vždy předchází autorizaci.

| | Autentizace | Autorizace |
|---|---|---|
| Otázka | Kdo jsi? | Co smíš dělat? |
| Příklad | Zadáš heslo | Systém povolí přístup k souboru |
| Selhání | Špatné heslo → login rejected | Správný login, ale přístup odepřen |

### Formy autentizace

Tři faktory — MFA kombinuje alespoň dva:

| Faktor | Co to je | Příklady |
|--------|---------|----------|
| **Znalost** | Něco víš | Heslo, PIN |
| **Vlastnictví** | Něco máš | OTP token, čipová karta, SMS kód |
| **Vlastnost** | Něco jsi | Otisk prstu, obličej (biometrika) |

**Hesla:** ukládají se jako `H(heslo + sůl)` — nikdy plaintext. Sůl je unikátní pro každého uživatele → brání rainbow table útokům. Jako $H$ se používá záměrně **pomalá** funkce (Argon2, bcrypt), aby bylo hádání hrubou silou drahé.

**OTP (One-Time Password):** jednorázový kód, platný omezenou dobu.
- TOTP = tajemství + aktuální čas (Google Authenticator)
- Odolný vůči replay útoku — kód je po použití nebo vypršení neplatný

**Biometrika:** nelze změnit po kompromitaci; tradeoff FAR (false acceptance) vs. FRR (false rejection).

### Challenge-Response autentizace

Klient prokáže znalost tajemství, aniž ho pošle po síti:

```
Server  →  náhodná výzva C  →  Klient
Klient vypočítá R = H(tajemství + C)
Klient  →  R  →  Server ověří
```

Proč je to lepší než heslo: tajemství po síti nikdy neteče; každá výzva C je unikátní → replay útok je k ničemu.
Příklady: SSH (privátní klíč), WebAuthn/FIDO2 (hardware klíč).

### Modely řízení přístupu

#### RBAC — Role-Based Access Control
Oprávnění jsou přiřazena **rolím**, uživatelé dostávají role, admin přiděluje a upravuje role.
```
uživatel Jan → role: editor → oprávnění: read, write (nikoli delete)
```
Výhoda: snadná správa (změna role = změna všech oprávnění najednou). Typické: CMS, firemní systémy.

Při samotné kontrole by se ale měla kontrolovat konkrétní oprávnění místo role uživatele (jinak by mohly nastávat problémy při upravování práv jednotlivých rolí). Role se využije jako propojení uživatele se souborem jeho oprávnění.

#### MAC — Mandatory Access Control
Přístup řídí **centrální politika** na základě bezpečnostních štítků (labels/clearance). Vlastník zdroje nemůže měnit pravidla.
```
dokument: TOP SECRET   uživatel: clearance SECRET  →  přístup ODEPŘEN
```
Typické: vojenské a vládní systémy.

#### DAC — Discretionary Access Control
Přístup řídí **vlastník zdroje** — sám rozhoduje, komu udělí oprávnění.
```
Alice vlastní dokument.txt → může dát přístup Bobovi
```
Typické: běžné OS (Unix soubory), Google Docs. Flexibilní, ale méně bezpečné.

#### Porovnání RBAC / MAC / DAC

| | RBAC | MAC | DAC |
|---|---|---|---|
| Kdo řídí přístup | Systém (role) | Centrální politika | Vlastník zdroje |
| Flexibilita | Střední | Nízká | Vysoká |
| Bezpečnost | Vysoká | Velmi vysoká | Nižší |
| Typické použití | Firmy, webové aplikace | Armáda, státní správa | OS, cloudové úložiště |
*RBAC vs MAC:* U RBAC může administrátor s rolemi a pravomocemi různě manipulovat. U MAC jsou pravomoce pevně dané centrální politikou a nikdo je nemůže obejít.
### ACL — Access Control List

ACL = seznam pravidel přiřazený **ke zdroji**; každé pravidlo má tvar `(subjekt, operace, povolení)`.

```
Soubor report.pdf:
  alice        → read, write  → ALLOW
  skupina:devs → read         → ALLOW
  ostatní      → *            → DENY
```

Firewall ACL příklad:
```
ALLOW  TCP  192.168.1.0/24 → server:443
ALLOW  TCP  any            → server:80
DENY   any  any            → any          ← implicit deny (default-deny princip)
```

ACL je mechanismus, DAC/RBAC/MAC jsou politiky — DAC typicky ACL používá jako implementaci.

### LDAP — Lightweight Directory Access Protocol

LDAP = protokol pro čtení a správu **adresářové služby** — centrální hierarchické databáze uchovávající záznamy o uživatelích, skupinách a počítačích v organizaci.

Data jsou organizována jako strom odrážející strukturu organizace (firma → oddělení → lidé):

```
dc=firma,dc=cz          ← kořen: doména firmy
├── ou=Users            ← organizational unit: kontejner pro uživatele
│   └── cn=Jan Novak    ← common name: konkrétní záznam (osoba)
└── ou=Groups
    └── cn=Admins
```

Každý záznam má unikátní adresu — **DN (Distinguished Name)** — celá cesta od záznamu ke kořeni: `cn=Jan Novak, ou=Users, dc=firma, dc=cz`

**Praktické použití:** Přihlásíš se k firemnímu PC → systém pošle dotaz na LDAP server → ten najde tvůj záznam, ověří heslo a vrátí tvé skupiny a oprávnění. Nejrozšířenější implementace je **Microsoft Active Directory**.

---

## 2. Ochrana soukromí — koncepty a metody

### Čtyři koncepty

| Koncept | Definice | Příklad |
|---------|----------|---------|
| **Anonymita** | Uživatel může systém používat bez odhalení identity | Tor, anonymní anketa |
| **Pseudonymita** | Uživatel vystupuje pod pseudonymem; identita je dohledatelná správcem | Reddit username |
| **Nespojitelnost** | Různé akce uživatele nelze propojit dohromady | Platba přes mixnet |
| **Nepozorovatelnost** | Ani existence akce není pozorovatelná ostatními | Anonymní broadcast |

> Anonymita je těžko dosažitelná — i „anonymní" data lze re-identifikovat kombinací atributů (věk + PSČ + pohlaví).

### Technické metody ochrany soukromí

**Pseudonymizace:** nahrazení identifikátorů pseudonymy. Reverzibilní (správce zná mapování). GDPR ji uznává jako bezpečnostní opatření, ale pseudonymizovaná data jsou stále osobní data.

**Anonymizace:** nevratné odstranění vazby na osobu. V praxi těžko dosažitelné — reidentifikační útoky jsou běžné.

**k-anonymita:** dataset je k-anonymní, pokud každý záznam sdílí kombinaci quasi-identifikátorů (věk, PSČ, pohlaví) s alespoň `k-1` dalšími záznamy. Při `k=3` nelze nikoho vyčlenit z trojice. Slabina: homogenita — pokud mají všichni v trojici stejnou diagnózu, anonymita je jen formální.

**Diferenciální soukromí:** mechanismus přidávající k výsledkům dotazů řízený náhodný šum. Parametr `ε` určuje míru soukromí: přítomnost jednoho záznamu změní pravděpodobnost libovolného výsledku nejvýše $e^ε$krát. **Menší `ε` → více šumu → lepší ochrana.** Chrání jednotlivce i při opakovaných dotazech.
```
Dotaz: "Kolik lidí v datasetu má cukrovku?"
Bez ochrany: 42
S DP (ε=1): 42 + šum ≈ 44   (útočník nezjistí, zda konkrétní osoba je v datasetu)
```
Používají: Apple a Google při sběru telemetrických dat.

---

## 3. Síťové útoky

**Pasivní útok** — útočník jen **odposlouchává** (porušuje důvěrnost, těžko se odhalí). **Aktivní útok** — data mění, vkládá nebo blokuje (porušuje integritu, autenticitu či dostupnost).

### Přehled podle vrstev

| Vrstva | Útok | Princip | Obrana |
|---|---|---|---|
| L2 | **ARP spoofing** | falešné ARP odpovědi přesměrují provoz LAN přes útočníka | Dynamic ARP Inspection, statické záznamy |
| L2 | **MAC flooding** | zaplnění MAC tabulky switche → rámce posílá na všechny porty | port security |
| L3 | **IP spoofing** | podvržená zdrojová IP adresa | ingress/egress filtrování, IPsec |
| L3 | **ICMP flood, Smurf** | záplava pingů; Smurf: ping na broadcast s IP oběti → odpoví všechny stanice | zákaz směrovaného broadcastu, rate limiting |
| L4 | **SYN flood** | mnoho SYN bez dokončení handshaku → zaplní se fronta polootevřených spojení | SYN cookies |
| L4 | **Skenování portů** | zjištění běžících služeb (`nmap`) — příprava útoku | firewall, vypnout nepotřebné služby |
| L7 | **DNS spoofing / cache poisoning** | podvržená odpověď → oběť jde na server útočníka | DNSSEC, náhodné porty a ID dotazů, TLS |
| L7 | **HTTP flood** | velké množství zdánlivě legitimních požadavků | rate limiting, CDN/WAF |

### DoS a DDoS

Cíl: znepřístupnit službu (**dostupnost**) vyčerpáním CPU, paměti nebo přenosové kapacity.

- **DoS** — z jednoho zdroje, lze zablokovat podle IP.
- **DDoS** — z mnoha napadených zařízení (**botnet**), nelze odlišit podle jediné adresy.
- **Reflexe a amplifikace** — útočník pošle malý dotaz s podvrženou IP oběti na veřejný server (DNS, NTP) a ten oběti pošle mnohem větší odpověď.

**Obrana:** rezervní kapacita, CDN, filtrování u poskytovatele, rate limiting.

### Man-in-the-Middle (MITM)

Útočník se vloží mezi dvě strany, čte a případně mění provoz.

```
Alice ◄────► Útočník ◄────► Bob      (oba si myslí, že mluví přímo spolu)
```

**Jak se tam dostane:** ARP spoofing, DNS spoofing, falešný Wi-Fi přístupový bod (*evil twin*).
**Obrana:** šifrování **s autentizací protistrany** — TLS s ověřením certifikátu, HSTS (brání snížení na HTTP), VPN. Samotné šifrování bez autentizace nestačí (viz neautentizovaný Diffie-Hellman v P10).

### Další útoky

- **Odposlech (sniffing)** — zachytávání paketů (Wireshark). Obrana: šifrování.
- **Replay** — zachycená platná zpráva se pošle znovu. Obrana: nonce, časové razítko, čítač.
- **Session hijacking** — krádež identifikátoru relace. Obrana: TLS, cookies s příznaky `Secure` a `HttpOnly`.
- **Phishing** — podvodná zpráva nebo stránka vyláká údaje; útočí na **člověka**. Obrana: školení, FIDO2/WebAuthn (klíč je vázán na doménu).

### Obranné prvky sítě

| Prvek | Funkce |
|---|---|
| **Paketový filtr** | rozhoduje podle IP adres, portů a protokolu |
| **Stavový firewall** | navíc sleduje navázaná spojení |
| **Aplikační firewall (WAF)** | rozumí obsahu L7 (HTTP) |
| **IDS** | útok **detekuje** a upozorní (podle signatur nebo anomálií) |
| **IPS** | navíc útok **blokuje** |
| **DMZ** | oddělená část sítě pro veřejně dostupné servery |

---

## 4. Bezpečné programování a vývoj SW

### Základní princip: Defense in Depth

Bezpečnost se vrství — pokud jedna vrstva selže, ostatní chrání dál.

```
Zdrojový kód  →  Testování  →  Kompilátor  →  Runtime  →  Lifecycle
```

**Zdrojový kód:**
- **Input validation** — ověřuj všechny vstupy; nikdy nedůvěřuj vstupu od uživatele
- **Parametrizované dotazy** — obrana proti SQL injection

```java
// ŠPATNĚ:
String q = "SELECT * FROM users WHERE name='" + input + "'";

// SPRÁVNĚ:
PreparedStatement s = conn.prepareStatement("SELECT * FROM users WHERE name=?");
s.setString(1, input);
```

**SQL Injection** — útočník vloží SQL kód do vstupního pole:
```
username: admin'--
→ SELECT * FROM users WHERE name='admin'--' AND pwd='...'
→ Přihlášení bez hesla (zbytek dotazu zakomentován)
```

**Testování:**
- **Fuzzing** — posílání náhodných/neplatných vstupů; analyzují se crashe a chyby
- **Code review** — manuální kontrola (4 oči)

**Kompilátor:**
- **Stack canaries** — náhodná hodnota mezi lokální proměnné a return address; přepsání = detekce buffer overflow

**Runtime prostředí:**
- **ASLR** (Address Space Layout Randomization) — zásobník, halda a knihovny jsou na náhodných adresách → útočník nezná cíl
- **DEP/NX** — datové stránky paměti jsou nespustitelné → shellcode v zásobníku nelze spustit
- **Sandboxing** — izolace procesu (každá záložka prohlížeče = samostatný sandbox)

### Bezpečný vývoj SW (Secure SDLC)

**Security by design** — bezpečnost se řeší ve **všech fázích** vývoje, ne až před vydáním. Čím později se chyba najde, tím dražší bývá oprava (*shift left*).

| Fáze | Bezpečnostní aktivita |
|---|---|
| Požadavky | bezpečnostní požadavky, legislativa (GDPR), analýza rizik |
| Návrh | **modelování hrozeb**, bezpečná architektura |
| Implementace | pravidla bezpečného kódování, code review, statická analýza |
| Testování | dynamická analýza, fuzzing, penetrační testy |
| Nasazení | bezpečná konfigurace, správa tajemství (klíče nepatří do repozitáře) |
| Provoz | aktualizace, monitoring, reakce na incidenty |

**Modelování hrozeb** odpovídá na otázky: *Co stavíme? Co se může pokazit? Co s tím uděláme? Udělali jsme to dobře?* Metodika **STRIDE**:

| Hrozba | Porušuje | Typická obrana |
|---|---|---|
| **S**poofing (vydávání se za jiného) | autentizaci | MFA, certifikáty |
| **T**ampering (změna dat) | integritu | podpis, MAC |
| **R**epudiation (popření akce) | nepopiratelnost | podpis, auditní logy |
| **I**nformation disclosure (únik) | důvěrnost | šifrování, řízení přístupu |
| **D**enial of service | dostupnost | rate limiting, redundance |
| **E**levation of privilege | autorizaci | nejmenší oprávnění |

**Principy bezpečného návrhu:** nejmenší oprávnění, bezpečná výchozí nastavení, výchozí zákaz (default deny), malá plocha útoku, jednoduchost, nespoléhat na utajení návrhu.

**Závislosti:** chyba v cizí knihovně je i naše chyba (Log4Shell, 2021). Pomáhá sledování zranitelností (**CVE**), automatické aktualizace a seznam komponent (**SBOM**). **DevSecOps** začleňuje tyto kontroly do CI/CD.

**XSS (Cross-Site Scripting)** — útočník vloží do stránky vlastní JavaScript, který se spustí v prohlížeči oběti. Obrana: escapování výstupu, Content Security Policy. **CSRF** — cizí stránka zneužije přihlášení oběti k odeslání požadavku. Obrana: CSRF token, `SameSite` cookies.

### Statická vs. dynamická analýza

**Statická analýza** — bez spuštění kódu, analyzuje zdrojový kód nebo bytecode.
- Nástroje: **Cppcheck** (C/C++), **CodeQL** (GitHub)
- Výhoda: pokryje i nespustitelné větve; nevýhoda: false positives

**Dynamická analýza** — za běhu programu, zachycuje skutečné chyby.
- Nástroje: **Valgrind** (memory leaks), **AddressSanitizer/ASan** (přístupy mimo paměť)
- **Taint analysis** — sleduje, kam se dostanou „znečištěná" (uživatelská) data; alarm, když tainted data vstoupí do SQL dotazu nebo exec()

#### Porovnání statické vs. dynamické analýzy

| | Statická | Dynamická |
|---|---|---|
| Kdy běží | Před spuštěním | Za běhu |
| Co vidí | Celý kód | Jen spuštěné cesty |
| Typické chyby | Null deref, type errors, data flow | Memory leaks, race conditions, runtime errors |
| False positives | Více | Méně |
| Nástroje | Cppcheck, CodeQL | Valgrind, ASan, Taint analysis |

> Horší než false positive je **false negative** — nedetekovaná reálná chyba.

---

## 5. Použitelná bezpečnost (Usable Security)

### Základní princip

Bezpečnostní opatření, která jsou těžko použitelná, uživatelé **obcházejí nebo ignorují** — čímž se celková bezpečnost paradoxně sníží.

Příklad: Povinná rotace hesel každých 30 dní → uživatelé volí heslo1, heslo2… → slabší než jedno silné heslo.

### UX metriky v kontextu bezpečnosti

| Metrika | Co měří | Bezpečnostní příklad |
|---------|---------|----------------------|
| **Learnability** | Jak rychle se nový uživatel naučí systém | Srozumitelná chybová hláška při špatném hesle |
| **Memorability** | Jak snadno si vzpomene po pauze | Konzistentní umístění 2FA výzvy |
| **Efficiency** | Jak rychle plní úkoly zkušený uživatel | SSO místo N× přihlašování |

### Chybové hlášky — NEAT a SPRUCE

Špatná chybová hláška = uživatel neví, co se stalo ani co dělat → obchází bezpečnostní mechanismus.

**NEAT** — test nutnosti a kvality hlášky:
- **N**ecessary — je hláška vůbec nutná?
- **E**xplained — je chyba vysvětlena srozumitelně?
- **A**ctionable — má uživatel konkrétní kroky k řešení?
- **T**ested — je otestována na reálných uživatelích?

**SPRUCE** — co dobrá hláška obsahuje:
- **S**ource — odkud chyba pochází
- **P**rocess — co dělat
- **R**isk — co se stane, když nic neudělá
- **U**nique Knowledge — využij informaci, kterou má jen uživatel
- **C**hoices — nabídni možnosti, doporuč správnou
- **E**vidence — zvýrazni klíčové informace pro rozhodnutí

---

## Extra — pro in-depth otázky

### Common Criteria (pro otázky o standardech)

Standard pro certifikaci bezpečnosti produktů (ISO/IEC 15408):
- **TOE** = hodnocený produkt
- **TSF** = bezpečnostní funkce TOE (šifrování, autentizace)
- **TSC** (TSF Scope of Control) = rozsah interakcí, které TSF řídí

### eIDAS (pro otázky o elektronické identitě)

Tři úrovně elektronického podpisu:
1. **Electronic signature** — naskenovaný podpis
2. **Advanced** — certifikát jednoznačně vázaný na osobu
3. **Qualified** — eID/token, vydaný kvalifikovaným poskytovatelem; **právně = vlastnoruční podpis**

### GDPR (pro otázky o regulaci)

Osobní data = vše, co může vést k re-identifikaci (email, IP, kombinace atributů). Sankce: až 20 mil. EUR nebo 4 % celosvětového ročního obratu, podle toho, co je vyšší. Klíčové: princip minimalizace dat, právo na výmaz.

### SSO a OAuth 2.0 (pro otázky o správě identit)

**SSO:** jednou přihlášení → přístup k více systémům (MU IS, email, knihovna — jeden login).

**OAuth 2.0:** delegovaná autorizace — aplikace dostane token opravňující jednat za uživatele bez znalosti jeho hesla.
```
Uživatel → souhlas na Google → Google vydá token → Aplikace volá API s tokenem
```
**OIDC** = OAuth 2.0 + autentizace (přidá `id_token` s informací o uživateli).

### Konkrétní zranitelnosti (pro otázky o bezpečném programování)

**Buffer overflow:** zápis za hranici pole přepisuje return address.
```c
char buf[8];
strcpy(buf, input); // input delší než 8 → přepíše stack
```
Obrana: `strncpy`, stack canaries, ASLR, DEP.

**Use-After-Free:** přístup k paměti po `free()` → útočník mezitím alokuje stejnou oblast.
Obrana: smart pointery (C++), garbage collection.

**Race Condition (TOCTOU):** stav se změní mezi kontrolou a použitím.
```
Thread 1: zkontroluj(soubor) → OK
Thread 2: nahraď(soubor) symlinkem
Thread 1: použij(soubor) → přistoupí k symlinku útočníka
```
Obrana: atomické operace, mutexy.

