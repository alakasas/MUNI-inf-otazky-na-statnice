# P9 — Síťové aplikace a bezpečnost

> **Zadání:** Základní aplikační protokoly: doručování pošty, přenos souborů, web, jmenná služba. Principy popisu a zajištění kvality služby, použití pro multimédia. Zabezpečení síťové komunikace, autentizace a šifrování, zabezpečení na jednotlivých protokolových vrstvách. *(PB156)*

---

## 1. Základní aplikační protokoly

### 1.1 Web — HTTP a HTTPS

**HTTP** (HyperText Transfer Protocol) — protokol aplikační vrstvy pro přístup k webovým zdrojům. Bezstavový, textový, klient posílá *request*, server vrací *response*. Přenáší HTML, ale přes MIME type (= media type) i soubory, audio, video.

- Port **80** (TCP), URL ve tvaru `schéma://host:port/cesta`
- Metody: `GET` (čtení), `POST` (odeslání dat), `PUT`/`DELETE` (REST operace)

**Příklad requestu:**

```
GET /index.html HTTP/1.1
Host: www.fi.muni.cz
User-Agent: Mozilla/5.0 (Windows NT 10.0) Chrome/120.0
Accept: text/html, application/json
Accept-Language: cs, en
Accept-Encoding: gzip, deflate
Connection: keep-alive
```

- **Host** — cílová doména (povinný v HTTP/1.1 — jeden server může hostovat více domén)
- **User-Agent** — identifikace klienta (prohlížeč, verze OS)
- **Accept** — jaké typy obsahu klient přijme (MIME typy)
- **Accept-Language** — preferovaný jazyk odpovědi
- **Accept-Encoding** — podporované kompresní algoritmy
- **Connection: keep-alive** — požadavek na udržení TCP spojení pro více requestů

U `POST` requestu přibývají hlavičky těla:

```
POST /login HTTP/1.1
Host: www.fi.muni.cz
Content-Type: application/json
Content-Length: 40

{"username": "novak", "password": "***"}
```

- **Content-Type** — formát těla requestu
- **Content-Length** — velikost těla v bajtech

**HTTPS** = HTTP + TLS. Port **443**. Zajišťuje:
- **Důvěrnost** — šifrovaný obsah
- **Integritu** — data nelze cestou změnit bez detekce
- **Autentizaci serveru** — certifikát potvrzuje identitu serveru

> HTTPS chrání data jen na cestě. Co server udělá s daty na svém konci, HTTPS neřeší.

---

### 1.2 DNS — jmenná služba

**DNS** (Domain Name System) překládá symbolická doménová jména na IP adresy (a zpět). Bez DNS bychom si museli pamatovat IP adresy.

**Hierarchická struktura** — invertovaný strom, čtený zprava:

```
.                    ← root (implicitní tečka na konci, většinou se nepíše)
├── com, org, cz     ← TLD — spravuje Registr (CZ.NIC pro .cz)
│   └── seznam.cz    ← doména 2. řádu — registrovaná u Registrátora (Wedos…)
│       └── www    ← subdoména — definuje ji majitel domény sám v DNS záznamech
│                

celý název: www.seznam.cz. = FQDN (Fully Qualified Domain Name)
```

**Typy TLD (= Top-Level Domain):** gTLD - generic (`.com`, `.org`), ccTLD - country code (`.cz`, `.de`), New gTLD (`.app`, `.xyz`, `.dev`), sTLD - sponsored (`.gov`, `.mil`, `.edu`).

**Správa domén — tři úrovně:**

- **ICANN** — globální nezisková organizace, koordinuje celý systém DNS a přiděluje TLD
- **Registr** — spravuje konkrétní TLD; vede databázi všech zaregistrovaných domén pod ní. Příklad: CZ.NIC spravuje `.cz`
- **Registrátor** — firma akreditovaná Registrem, která prodává domény koncovým uživatelům. Příklad: Wedos, Forpsi

_Chceš doménu `mujweb.cz`? Koupíš ji u Registrátora (Wedos), ten ji zapíše do databáze CZ.NIC._

**Překlad jména na IP adresu (rekurzivní dotaz):**

Proč rekurzivní? Klient se ptá jen lokálního resolveru — ten za něj obíhá celou hierarchii NS (= Name Server) a vrátí hotovou odpověď.

```
Klient           Resolver         Root NS      TLD NS (.cz)   Autoritativní NS
   |                |                |               |                |
   |─ "seznam.cz?" →|                |               |                |
   |                |─ "kdo má .cz?"→|               |                |
   |                |←─ "zeptej se TLD NS"|          |                |
   |                |─ "seznam.cz?" ────────────────→|                |
   |                |←─ "zeptej se autoritativního NS seznam.cz"|     |
   |                |─ "seznam.cz?" ─────────────────────────────────→|
   |                |←─ "77.75.77.222" ───────────────────────────────|
   |←─ "77.75.77.222"|
```

Výsledek se uloží do **cache** po dobu **TTL** (Time To Live) — příště resolver nemusí obíhat celou hierarchii, vrátí uloženou odpověď.

**Klíčové typy DNS záznamů:**

| Typ | Funkce | Příklad |
|---|---|---|
| A | Jméno → IPv4 | `seznam.cz. A 77.75.77.222` |
| AAAA | Jméno → IPv6 | — |
| MX | Poštovní server domény | `seznam.cz. MX 10 mail.seznam.cz.` |
| CNAME | Alias → kanonické jméno | `www CNAME seznam.cz.` |
| NS | Autoritativní nameserver zóny | — |
| PTR | IP → jméno (reverzní) | `222.77.75.77.in-addr.arpa PTR seznam.cz.` |

---

### 1.3 Elektronická pošta

**Architektura — role komponent:**

| Komponenta | Zkratka | Co dělá |
|---|---|---|
| Mail User Agent | MUA | Klient (Thunderbird, webmail) — čtení a psaní |
| Mail Transfer Agent | MTA | Přeposílá zprávy mezi servery (SMTP) |
| Mail Delivery Agent | MDA | Doručí zprávu do schránky příjemce |

**Řetězec:** `MUA → MTA (SMTP) → [MTA …] → MDA → schránka → MUA`

**Pošta = obálka** (adresy odesílatele a příjemce) **+ zpráva** (hlavičky + tělo). MTA doručuje podle obálky, ne obsahu.

**SMTP** (Simple Mail Transfer Protocol) — přenos/přeposílání pošty:
- Port **25** (MTA ↔ MTA), port **587** (MUA → MTA, submission)
- Textový protokol; sekvence: `EHLO` → `MAIL FROM` → `RCPT TO` → `DATA` → `QUIT`
- Cílový MTA se najde přes **DNS MX záznam** domény příjemce

**POP3** (Post Office Protocol v3) — vyzvednutí pošty:
- Port **110** (plain), **995** (TLS)
- Zprávy se **stahují a mažou** ze serveru → vhodné pro jeden offline klient

**IMAP** (Internet Message Access Protocol v4) — vzdálený přístup ke schránce:
- Port **143** (plain), **993** (TLS)
- Zprávy **zůstávají na serveru**, klient synchronizuje stav (přečtená/složky)
- Vhodné pro více zařízení (telefon + PC + webmail)

**Srovnání POP3 vs IMAP:**

| | POP3 | IMAP |
|---|---|---|
| Zprávy | Stáhne a smaže | Na serveru |
| Offline | Ano | Omezeně |
| Více zařízení | Ne | Ano |
| Port | 110 / 995 | 143 / 993 |
**Push vs. Pull model:** Tyto pojmy popisují, kdo iniciuje přenos dat.

- **Push** — odesílatel sám doručí zprávu příjemci, bez vyžádání. **SMTP je push** — odesílající MTA se připojí na cílový MTA a zprávu aktivně doručí.
- **Pull** — příjemce se sám přihlásí a zprávy si vyzvedne. **POP3 a IMAP jsou pull** — klient se připojí na server a stáhne, co tam čeká.

_Analogie: push = doručovatel zazvoní a vhodí zásilku. Pull = sami dojdete na poštu a zásilku si vyzvednete._

---

### 1.4 Přenos souborů — FTP, FTPS, SFTP

**FTP** (File Transfer Protocol) — přenos souborů přes TCP, **dvě oddělená spojení**:
- **Řídící** (port **21**) — příkazy, autentizace, parametry
- **Datové** (port **20**) — samotná data

Problém: přenáší hesla i data v **plaintextu** → odposlouchatelné. Řešení: FTPS nebo SFTP.

**FTPS** = FTP + TLS. Stejný protokol, šifrovaná komunikace. Varianty: *explicitní* (port 21, šifrování se zapne příkazem) a *implicitní* (port 990, TLS od začátku). Analogie: jako HTTPS vůči HTTP.

**SFTP** (SSH File Transfer Protocol) = **úplně jiný protokol** nad SSH. Nejde o FTP! Jedno šifrované TCP spojení (port **22**), podporuje i správu souborů (mazání, přejmenování).

**Srovnání:**

| | FTP | FTPS | SFTP |
|---|---|---|---|
| Základ | Původní protokol | FTP + TLS | Nový protokol nad SSH |
| Port | 21 + 20 | 21, nebo 990 | 22 |
| Spojení | 2 | 2 (šifrovaná) | 1 (šifrované) |
| Šifrování | Žádné | TLS | SSH |

---

## 2. QoS — Kvalita služby

**QoS** (Quality of Service) — sada mechanismů zajišťujících, že síť splní požadované vlastnosti přenosu pro daný tok. Bez QoS má IP síť model *best-effort* (žádné záruky).

**Parametry kvality:**
- **Bandwidth** — maximální propustnost
- **Latence** — zpoždění paketu (ms)
- **Jitter** — variabilita latence (klíčové pro audio/video)
- **Packet loss** — procento ztracených paketů

**Proč QoS pro multimédia?** Real-time audio/video potřebuje nízký jitter a latenci. TCP retransmise způsobují nepředvídatelné zpoždění → proto streaming používá **UDP**. Ztracený paket je lepší přeskočit než na něj čekat.

**RTP** (Real-time Transport Protocol) — přenáší audio/video přes UDP; přidává sekvenční čísla a časová razítka (umožňuje rekonstrukci pořadí a kompenzaci jitteru na přijímači).

### 2.1 Typy QoS

**Best-effort** — žádná QoS, co nejnižší režie (standard IP). Bez záruk.

**DiffServ** (Differentiated Services) — každý paket je označen prioritní třídou a směrovače s ním zacházejí podle ní. Nikdo nic předem nerezervuje — každý směrovač se jen snaží upřednostnit důležitější provoz. Škáluje dobře, záruky jsou ale jen relativní.

**IntServ** (Integrated Services) — aplikace před přenosem oznámí síti své požadavky. Síť buď kapacitu rezervuje, nebo přenos zamítne. Poskytuje absolutní záruky, ale směrovače musí udržovat stav každého aktivního toku → špatně škáluje na velké sítě.

**Srovnání DiffServ vs IntServ:**

|                  | DiffServ  | IntServ              |
| ---------------- | --------- | -------------------- |
| Rezervace zdrojů | Ne        | Ano                  |
| Škálovatelnost   | Dobrá     | Špatná (stav v síti) |
| Záruky           | Relativní | Absolutní            |

### 2.2 Řízení toku — Leaky Bucket vs Token Bucket

**Leaky Bucket** — vyhlazuje provoz na konstantní rychlost. Burst na vstupu → konstantní tok na výstupu. Přetečení → zahazování paketů. *„Děravý kýbl: voda teče pořád stejně, bez ohledu na přítok."*

**Token Bucket** — hromadí tokeny v době nečinnosti (max. do kapacity kbelíku). Za každý paket se spotřebuje jeden token. Umožňuje krátkodobé **bursts** (pokud jsou nastřádány tokeny), ale omezuje průměrnou rychlost.

**Rozdíl:** Leaky Bucket burst neumožňuje vůbec; Token Bucket burst do výše nastřádaných tokenů povoluje.

### 2.3 Prevence zahlcení

Bez aktivní prevence se pakety zahazují až když fronta přeteče úplně. V tu chvíli mnoho TCP spojení zjistí ztrátu _najednou_ — všechna zároveň sníží rychlost, síť se odlehčí, všechna zároveň zrychlí, fronta se zase zaplní... a cyklus se opakuje. Tomu se říká **globální synchronizace**.

**RED** (Random Early Detection) tento problém řeší tím, že začne pakety zahazovat _náhodně_ už při částečném zaplnění fronty — každé spojení dostane signál ke zpomalení v jiný čas. Pravděpodobnost zahození roste se zaplněností fronty. Fronta tak nikdy nepřeteče úplně a provoz zůstává stabilní.

**WRED** = RED + priorita — pakety nižší priority (označené přes DiffServ/DSCP) se zahazují dříve než pakety vyšší priority při stejném zaplnění fronty.

### 2.4 Jak to funguje dohromady:

Multimediální tok (VoIP = Voice over Internet Protocol, videokonference) potřebuje hlavně nízký jitter a latenci — ne nutně velkou šířku pásma. V praxi se kombinují mechanismy:

- **DiffServ** označí pakety VoIP vysokou prioritou (DSCP EF — Expedited Forwarding) → směrovače je zpracují přednostně
- **Token Bucket** omezí průměrnou rychlost toku, ale povolí krátkodobé bursts — přirozený charakter hlasového/video streamu
- **WRED** při zahlcení zahazuje pakety nízké priority (např. stahování souborů) dříve než VoIP

Výsledek: VoIP paket projde sítí s předvídatelným zpožděním i při zatíženém provozu.

---

## 3. Zabezpečení síťové komunikace

### 3.1 Bezpečnostní vlastnosti

Bezpečná komunikace musí zajistit:
- **Důvěrnost** — nikdo nepovolený nemůže přečíst obsah (šifrování)
- **Integrita** — obsah nebyl po cestě změněn (hash/MAC)
- **Autentizace** — obě strany jsou kdo tvrdí, že jsou (certifikát, klíč, heslo)
- **Nepopiratelnost** — odesílatel nemůže popřít, že zprávu odeslal (digitální podpis)

### 3.2 Kryptografie

#### Symetrická kryptografie
Jeden klíč pro šifrování i dešifrování. Rychlá, vhodná pro velká data.  
**Problém:** jak bezpečně předat klíč příjemci?

Algoritmy: **DES** (56b, prolomen 1999 — nepoužívat), **3DES** (DES 3×, pomalý), **AES** (128/192/256b, aktuální standard).

#### Asymetrická kryptografie
Dvojice klíčů: **veřejný** (lze volně sdílet) + **privátní** (tajný).  
- Šifrování veřejným → dešifrování privátním (důvěrnost)
- Podpis privátním → ověření veřejným (autentizace, nepopiratelnost)

Výhoda: nevadí, že veřejný klíč vidí kdokoliv. Nevýhoda: 100–1000× pomalejší než symetrická.

Algoritmy: **RSA** (faktorizace), **Diffie-Hellman** (výměna klíčů, diskrétní logaritmus).

#### Hybridní šifrování
Kombinuje výhody obou: asymetrika bezpečně předá symetrický klíč, symetrika šifruje samotná data.

**Postup:**
1. Odesílatel vygeneruje náhodný **session klíč** (AES)
2. Session klíč zašifruje **veřejným klíčem** příjemce (RSA) → přenese bezpečně
3. Data šifruje rychlou **symetrickou šifrou** (AES) session klíčem
4. Příjemce svým **privátním klíčem** dešifruje session klíč → pak data

Používá to TLS, SSH, PGP — prakticky vše v praxi.

#### Diffie-Hellman výměna klíčů
Umožňuje dohodnout se na sdíleném tajném klíči přes nezabezpečený kanál — klíč nikdy neprochází sítí.

Princip: Alice i Bob mají privátní `x` a `y` a veřejně sdílejí čísla G a N. Alice pošle `G^x mod N`, Bob pošle `G^y mod N`. Oba vypočtou `G^(xy) mod N` — sdílený klíč. Útočník nezná x ani y → nemůže klíč odvodit (problém diskrétního logaritmu).

#### Certifikáty a CA
Certifikát váže veřejný klíč k identitě (jméno, platnost, podpis CA). **Certifikační autorita (CA)** — důvěryhodná třetí strana, která certifikát vydává a podepisuje. Klient ověří podpis CA a tím důvěřuje veřejnému klíči serveru. Např. Let's Encrypt pro webové stránky.

#### Digitální podpis
Podepsaný **hash** zprávy privátním klíčem odesílatele. Zajišťuje integritu, autentizaci i nepopiratelnost.

**Postup:**
1. Hash zprávy (SHA-256 → 32 bajtů)
2. Zašifrovat hash **privátním klíčem** → podpis
3. Odeslat: zpráva + podpis
4. Příjemce: dešifrovat podpis veřejným klíčem → hash₁; spočítat hash₂ ze zprávy; `hash₁ == hash₂` → OK

**Proč hash a ne celá zpráva?** Asymetrické šifrování je pomalé. Hash má vždy pevnou délku (32 B), takže podpis je řádově rychlejší než šifrování celé (potenciálně gigabajtové) zprávy.

### 3.3 Autentizace

**Základní metody:**

| Metoda | Princip | Bezpečnost |
|---|---|---|
| Heslo | Sdílené tajemství | Nízká (odposlech, útok hrubou silou) |
| Klíčový pár (SSH) | Prokázání znalosti privátního klíče | Vysoká |
| Certifikát (TLS) | Podpis CA potvrzuje identitu | Vysoká (závisí na CA) |
| Challenge-response | Server pošle výzvu, klient podepíše | Vysoká, odolná vůči replay |

**PGP** (Pretty Good Privacy) — zabezpečení e-mailu na L7. Hybridní šifrování + digitální podpis. Místo CA používá **Web of Trust** — uživatelé navzájem podepisují klíče (pokud A věří B a B podepsal klíč C, A může věřit C). Decentralizované, ale náročnější na správu.

---

## 4. Zabezpečení na jednotlivých vrstvách

| Vrstva                    | Protokol     | Co zajišťuje                                                  |
| ------------------------- | ------------ | ------------------------------------------------------------- |
| L3 Síťová                 | **IPSec**    | Autentizace, šifrování IP paketů — transparentní pro aplikace |
| L5–L6 Relační/Prezentační | **TLS**      | Šifrovaný kanál pro konkrétní TCP spojení (HTTPS, IMAPS, …)   |
| L7 Aplikační              | **PGP, SSH** | Zabezpečení na úrovni konkrétní aplikace                      |

### 4.1 IPSec (L3)

Kolekce protokolů pro bezpečnou komunikaci na síťové vrstvě — transparentní vůči aplikacím.

**Komponenty:**
- **AH** (Authentication Header) — autentizace odesílatele + integrita celého paketu včetně neměnných polí IP hlavičky; **nešifruje obsah**
- **ESP** (Encapsulating Security Payload) — šifrování + autentizace obsahu (vnější IP hlavičku nechrání)
- **IKE** (Internet Key Exchange) — správa klíčů

**Dva režimy:**
- **Transportní** — IPSec hlavička vložena mezi IP header a data; původní IP adresy viditelné; end-to-end komunikace
- **Tunelovací** — celý původní paket zabalen do nového; nový IP header; pro **VPN** (gateway ↔ gateway)

### 4.2 TLS (L5/L6)

**TLS (Transport Layer Security)** sedí mezi TCP (L4) a aplikačním protokolem (L7) — vytváří šifrovaný tunel pro konkrétní TCP spojení. Je nástupcem **SSL** (deprecated od 2015), jehož název přežívá jen historicky (např. "SSL certifikát"). Protokoly jako HTTP, SMTP nebo FTP samy o sobě nešifrují — pokud běží nad TLS, vznikne jejich zabezpečená varianta (HTTPS, SMTPS, FTPS). Písmeno S v názvu značí právě TLS. Dnes se používá **TLS 1.3**.

**Co TLS zajišťuje:**

- **Důvěrnost** — symetrické šifrování obsahu (AES)
- **Integritu** — MAC zajišťuje, že data nebyla cestou změněna
- **Autentizaci serveru** — certifikát podepsaný CA potvrzuje identitu serveru
- (volitelně) **Autentizaci klienta** — klientský certifikát

**TLS Handshake** — proběhne jednou před přenosem dat, dohodne session klíč:

```
Klient                                           Server
  |── Client Hello (verze, cipher suites) ─────────→|
  |←─ Server Hello (výběr) + Certifikát ────────────|
  |   [klient ověří certifikát přes CA]             |
  |←─ Diffie-Hellman (podepsané DH parametry) ──────|
  |── Diffie-Hellman (DH parametry) ───────────────→|
  |   [obě strany nezávisle vypočtou session klíč]
  |── Finished (MAC ověření handshaku) ────────────→|
  |←─ Finished ─────────────────────────────────────|
  |══ Šifrovaná komunikace (AES session klíčem) ════|
```

> Zjednodušený průběh podle TLS 1.2. V **TLS 1.3** pošle klient svou část DH už v Client Hello → stačí jeden oběh (1-RTT) a certifikát jde šifrovaně.

Proč hybridní schéma? DH/RSA (asymetrika) bezpečně dohodne session klíč přes nezabezpečený kanál — ale je pomalý. Samotná data pak šifruje rychlý AES (symetrika) tímto klíčem. Session klíč je dočasný — po skončení spojení se zahodí (**forward secrecy**: kompromitace privátního klíče serveru neodhalí minulé komunikace; platí při dočasném DH, ne při starší výměně klíče přes RSA).

### 4.3 VPN

**VPN** (Virtual Private Network) — šifrovaný tunel přes veřejnou síť; vzdálení účastníci komunikují, jako by byli v privátní síti.

Technické realizace:
- **IPSec VPN** (tunelovací mód) — L3, site-to-site propojení poboček
- **TLS VPN** (OpenVPN) — L4/L5, remote-access, snáze prochází firewally (port 443)

**Srovnání IPSec vs TLS VPN:**

| | IPSec VPN | TLS VPN |
|---|---|---|
| Vrstva | L3 | L4/L5 |
| Typické použití | Site-to-site | Remote access |
| Průchod NAT/FW | Obtížnější | Snadné (port 443) |
| Konfigurace | Složitější | Jednodušší |

### 4.4 SSH (L7)

**SSH** (Secure Shell) — kryptografický protokol aplikační vrstvy pro bezpečnou vzdálenou správu systémů a přenos dat. Nahradil nešifrované alternativy jako Telnet a rsh. Pracuje na portu **22** (TCP).

**Co SSH zajišťuje:**
- **Důvěrnost** — šifrovaný kanál (AES)
- **Integritu** — MAC zabraňuje modifikaci dat
- **Autentizaci serveru** — klient ověří otisk (*fingerprint*) veřejného klíče serveru při prvním připojení (*TOFU — Trust On First Use*)
- **Autentizaci klienta** — heslem, nebo klíčovým párem (privátní klíč klienta; veřejný klíč je uložen na serveru v `~/.ssh/authorized_keys`)

**Typické použití:**
- Vzdálený přístup k příkazové řádce serveru (`ssh user@host`)
- **SFTP** — přenos souborů přes SSH (viz sekce 1.4)
- **SSH tunelování (port forwarding)** — šifrovaný tunel pro libovolný TCP provoz; lze přes něj zabezpečit i nešifrované protokoly

**Klíčový rozdíl oproti TLS:** TLS chrání konkrétní aplikační protokol (HTTP → HTTPS); SSH je sám o sobě plnohodnotnou aplikací i transportem — autentizuje obě strany a nevyžaduje PKI/CA infrastrukturu. Místo certifikátů podepsaných CA se spoléhá na přímou znalost veřejného klíče serveru.

---

## 5. Klíčové porty — přehled

| Protokol | Port | Poznámka |
|---|---|---|
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP, HTTP + TLS |
| FTP řídící / data | 21 / 20 | TCP |
| SFTP | 22 | TCP, přes SSH |
| SSH | 22 | TCP |
| SMTP | 25 | TCP, MTA↔MTA |
| SMTP submission | 587 | TCP, MUA→MTA |
| POP3 / POP3S | 110 / 995 | TCP / TLS |
| IMAP / IMAPS | 143 / 993 | TCP / TLS |
| DNS | 53 | UDP (primárně) / TCP |
| DHCP | 67/68 | UDP |

---

## Extra — pro hloubkové otázky

### Scheduling (plánování front) — QoS detail
- **FIFO** — jednoduché, best-effort, riziko vyhladovění důležitých toků
- **Priority Queuing** — pakety v prioritních třídách; vyšší třída vždy dřív; vyhladovění nižších tříd možné
- **Weighted Fair Queuing (WFQ)** — každý tok dostává časová okna dle váhy (Round-Robin); spravedlivé, bez vyhladovění

### TCP Congestion Control
TCP má vlastní mechanismus řízení zahlcení (doplňuje QoS na straně sítě):
- **Slow Start** — cwnd začíná na 1 MSS, exponenciálně roste, dokud nedosáhne ssthresh
- **Congestion Avoidance** — nad ssthresh lineární růst (+1 MSS/RTT)
- **Timeout** → reset cwnd = 1, Slow Start znovu
- **3 duplicitní ACK** → Fast Retransmit + Fast Recovery (méně agresivní, cwnd = ssthresh)

### Autentizace na L7 — detail
Aplikace mají vlastní autentizaci nezávisle na TLS:
- **HTTP Basic Auth** — `user:heslo` v Base64 v hlavičce; bez šifrování čitelné → pouze přes HTTPS
- **Session + cookie** — server vytvoří session ID po přihlášení; stavová; riziko session hijacking, CSRF
- **OAuth 2.0** — delegovaná autorizace ("přihlásit přes Google"); vydá access token; neřeší identitu (to řeší OpenID Connect)
- **JWT** — podepsaný token (header.payload.signature); bezstavový; riziko při krádeži tokenu (nelze odvolat před expirací)

### Zpracování multimediálních dat
- **Vzorkování** — odečítání hodnot signálu v pravidelných intervalech (Nyquistův teorém: f_vzork ≥ 2× f_max)
- **Kvantování** — zaokrouhlení na diskrétní úroveň intenzity
- **Komprese** — ztrátová (MP3, H.264) nebo bezztrátová (FLAC, PNG)

### Typy WWW dokumentů
- **Statické** — HTML soubory na serveru, pevný obsah
- **Dynamické** — generovány na základě požadavku (PHP, CGI)
- **Aktivní** — aplikace běží na straně klienta (JavaScript)

### TLS — možné problémy
- Kompromitovaná CA může vydat falešný certifikát pro libovolnou doménu
- Starší šifrovací sady (RC4, DES) mohou být povoleny → musí být zakázány
- HTTPS chrání jen přenos, ne uložení dat na serveru

### PGP vs S/MIME
| | PGP | S/MIME |
|---|---|---|
| Model důvěry | Web of Trust (decentralizovaný) | Hierarchická CA |
| Správa klíčů | Ruční / key servery | CA vydá certifikát |
| Integrace v klientech | Plugin | Zabudováno (Outlook, iOS Mail) |

### FTP — aktivní vs. pasivní mód

Problém: FTP používá **dvě oddělená TCP spojení**. Řídící spojení vždy iniciuje klient (port 21 na serveru). Datové spojení se liší podle módu — a to způsobuje problémy s firewally a NAT.

**Aktivní mód (PORT)**
1. Klient otevře řídící spojení na server (port 21)
2. Klient řekne serveru: „připoj se na mě na port X" (příkaz `PORT`)
3. Server **sám iniciuje** datové spojení z portu 20 na klientův port X

Problém: klient je za NAT nebo firewallem → server se na něj nemůže připojit (příchozí spojení je blokováno).

**Pasivní mód (PASV)**
1. Klient otevře řídící spojení na server (port 21)
2. Klient řekne serveru: „řekni mi, kam se mám připojit" (příkaz `PASV`)
3. Server oznámí klientovi náhodný port Y → **klient sám iniciuje** datové spojení na server:port Y

Výhoda: klient vždy iniciuje obě spojení → průchod NAT/firewallem bez problémů.

**Srovnání:**

| | Aktivní mód | Pasivní mód |
|---|---|---|
| Kdo iniciuje datové spojení | Server → klient | Klient → server |
| Příkaz | `PORT` | `PASV` |
| Problém s NAT/FW | Ano (blokuje příchozí) | Ne |
| Moderní použití | Výjimečně | Standardně |
