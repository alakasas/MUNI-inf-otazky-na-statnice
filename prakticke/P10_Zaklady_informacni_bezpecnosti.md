# P10 — Základy informační bezpečnosti

> **Zadání:** Základní bezpečnostní funkce a jejich zajištění – důvěrnost, integrita, dostupnost, nepopiratelnost původu. Kryptografická primitiva, protokoly. Řízení rizik, audit, bezpečnostní operace, standardy, hodnocení bezpečnosti. *(PV080)*

---

## 1. Základní bezpečnostní funkce

Čtyři klíčové funkce + tři podpůrné:

| Funkce                     | Definice                                                                               | Jak se zajišťuje                                                                            |
| -------------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **Důvěrnost**              | Informace jsou přístupné pouze oprávněným subjektům                                    | Šifrování                                                                                   |
| **Integrita**              | Data nebyla neoprávněně změněna ani poškozena                                          | Hash, MAC, digitální podpis                                                                 |
| **Dostupnost**             | Systémy, služby a data jsou přístupné oprávněným uživatelům tehdy, kdy je potřebují    | Zálohy (RPO/RTO), redundance (RAID, clustering), ochrana před DoS (rate limiting, firewall) |
| **Nepopiratelnost původu** | Původce akce ji nemůže věrohodně popřít — nezávislá třetí strana může pravost prokázat | Digitální podpis                                                                            |
| _Autenticita_              | Data nebo zpráva pochází od toho, od koho se tvrdí, a nebyla podvržena                 | Digitální podpis, MAC                                                                       |
| _Autentizace_              | Ověření, že subjekt je tím, za koho se vydává                                          | Hesla, certifikáty, Kerberos                                                                |
| _Autorizace_               | Určení, jaké operace smí ověřený subjekt provádět                                      | ACL, RBAC                                                                                   |

**Pořadí:** vždy nejdřív autentizace, pak autorizace — nelze říct „co smíš", dokud nevím „kdo jsi".

> **Napětí CIA:** Vysoká dostupnost (více replik) může snižovat důvěrnost (více míst k odposlechu). Bezpečnost je vždy kompromis.

---

## 2. Kryptografická primitiva

Základní stavební bloky: symetrické šifrování, asymetrické šifrování, hashování, MAC, digitální podpis, PRNG.

**Kerckhoffs' principle:** Bezpečnost závisí na utajení **klíče**, ne algoritmu. Proto jsou AES, RSA, SHA veřejné.

### Symetrické šifrování

Stejný klíč pro šifrování i dešifrování. Základ: XOR.

- ✅ Rychlé (krátké klíče 128–256 bit, HW akcelerace)
- ❌ Problém distribuce klíče — obě strany ho musí bezpečně sdílet

**Proudová šifra** — šifruje bit po bitu, XOR s keystreamem. Rychlá, vhodná pro streamy.
- ⚠️ Opakování klíče = katastrofa (XOR dvou ciphertextů odkryje XOR plaintextů).
- Příklad: ChaCha20.
- Režimy blokové šifry jako CTR a OFB dokáží fungovat jako proudové šifry, jelikož nepotřebují padding posledního bloku a můžeme si pomocí nich předgenerovat keystream.

**Bloková šifra** — šifruje po blocích pevné délky, vyžaduje padding.

| Šifra | Klíč | Blok | Status |
|-------|------|------|--------|
| DES | 56 bit | 64 bit | ❌ Prolomeno |
| 3DES | 112 bit | 64 bit | ⚠️ Pomalé, legacy |
| **AES** | 128/192/256 bit | 128 bit | ✅ Standard |

**AES** (Rijndael): data se rozdělí do matice 4×4 bajtů (tzv. _state_). Tato matice pak prochází 10–14 koly transformací (podle délky klíče), přičemž každé kolo ji postupně „zamíchá" čtyřmi způsoby (v posledním kole je vynecháno MixColumns):

1. **SubBytes** (= substitute all bytes) — každý bajt se nahradí jiným podle pevně dané nelineární substituční tabulky (S-box). Tím se zavádí _nelinearita_ — bez ní by šlo šifrování popsat jedinou rovnicí a algebraicky prolomit.
2. **ShiftRows** — hodnoty v řádcích matice se cyklicky posunou ve svém řádku doleva (1. řádek o 0, 2. o 1, 3. o 2, 4. o 3 pozice). Bajty z různých sloupců se tak „promíchají" napříč matici.
3. **MixColumns** — každý sloupec matice se lineárně transformuje tak, že každý vstupní bajt ovlivní všechny 4 výstupní bajty. Po dvou kolech tak závisí každý výstupní bit na každém vstupním bitu celého bloku (_full diffusion_). Tento krok se vynechá v posledním kole.
4. **AddRoundKey** — matice se XORuje s rundovým klíčem odvozeným z hlavního klíče. Tím se do procesu zapracuje tajemství — bez znalosti klíče nelze správně zrekonstruovat rundové klíče a dešifrování selže.

Intuice: SubBytes nahrazováním bajtů rozbíjí linearitu a tím pádem brání šifru proti algebraickým útokům (ostatní operace jsou lineární). MixColumns+ShiftRows zajišťují, že změna jediného bajtu vstupu ovlivní celý výstupní blok. AddRoundKey je místo, kde do procesu vstupuje klíč — všechny operace jsou veřejně známé a invertovatelné, ale bez správného klíče nelze rundové klíče zrekonstruovat a dešifrování selže.

**Režimy blokové šifry** — jak zašifrovat data delší než jeden blok. Každý režim řeší jinak problém závislosti bloků na sobě. Inicializační vektor (= IV) se typicky připojuje na začátek šifrované zprávy — nepovažuje se za tajný.

**ECB**

- Šifrování: `C_i = E_K(P_i)` — každý blok nezávisle
- Dešifrování: `P_i = D_K(C_i)` — každý blok nezávisle
- ✅ Plně paralelní oběma směry, jednoduché
- ❌ Stejný plaintext → stejný ciphertext — útočník vidí vzory, může bloky přeuspořádat
- ❌ Nikdy nepoužívat pro více než jeden blok strukturovaných dat (např. při šifrování obrázku pomocí ECB by se sice pixely zašifrovaly na jiné barvy, ale obrys obrázku by byl stále viditelný)

**CBC**

- Šifrování: `C_i = E_K(P_i ⊕ C_{i-1})`, `C_0 = IV` — sekvenční, každý blok závisí na předchozím ciphertextu
- Dešifrování: `P_i = D_K(C_i) ⊕ C_{i-1}` — paralelní (C_{i-1} je známý)
- ✅ Stejný plaintext → různý ciphertext (díky řetězení)
- ❌ Šifrování nelze paralelizovat; chyba v C_i poškodí dešifrování P_i a P_{i+1}
- Použití: šifrování souborů, disků (historicky); dnes nahrazován AEAD režimy

**CTR**

- Šifrování: `C_i = P_i ⊕ E_K(nonce || i)`
- Dešifrování: `P_i = C_i ⊕ E_K(nonce || i)` — totožný postup, D_K se nepoužije
- ✅ Plně paralelní oběma směry; keystream lze předgenerovat; nevyžaduje padding
- ✅ Chyba v ciphertextu ovlivní jen odpovídající bit plaintextu (bez šíření)
- ⚠️ Nonce se nesmí opakovat se stejným klíčem — jinak XOR dvou ciphertextů odhalí XOR plaintextů
- Použití: síťová komunikace, TLS (v kombinaci s GCM → AEAD)

**OFB**

- Šifrování: keystream `S_i = E_K(S_{i-1})`, pak `C_i = P_i ⊕ S_i`
- Dešifrování: stejný keystream `S_i = E_K(S_{i-1})`, pak `P_i = C_i ⊕ S_i`
- ✅ Keystream nezávisí na plaintextu/ciphertextu → lze předgenerovat offline
- ✅ Bitová chyba v ciphertextu ovlivní jen odpovídající bit (bez šíření do dalších bloků)
- ❌ Nelze paralelizovat (každý S_i závisí na předchozím) — možná paralelizace pouze pokud se předgeneruje keystream pro všechny bloky
- Použití: satelitní komunikace a prostředí s vysokou bitovou chybovostí

**CFB**

- Šifrování: `C_i = P_i ⊕ E_K(C_{i-1})`, `C_0 = IV`
- Dešifrování: `P_i = C_i ⊕ E_K(C_{i-1})` — dešifrování paralelní (C_{i-1} je známý)
- ✅ Funguje jako proudová šifra — lze šifrovat data kratší než délka bloku
- ❌ Šifrování nelze paralelizovat; chyba v C_i se šíří do P_i a P_{i+1}
- Použití: šifrování datových proudů, starší síťové protokoly

**Souhrnná tabulka:**

|Režim|Paralelní šifr.|Paralelní dešifr.|Dešifr. volá|Padding|Šíření chyby|
|---|---|---|---|---|---|
|ECB|✅|✅|D_K|✅|Žádné (ale vzory!)|
|CBC|❌|✅|D_K|✅|2 bloky|
|CTR|✅|✅|E_K|❌|Jen 1 bit|
|OFB|❌|❌|E_K|❌|Jen 1 bit|
|CFB|❌|✅|E_K|❌|2 bloky|

ECB a CBC dešifrují přes `D_K` (inverzní AES) — implementace potřebuje obě sady transformací. CTR/OFB/CFB dešifrují přes `E_K` — výhoda pro embedded HW (stačí jen enkrypční cesta).

### Asymetrické šifrování

Dva matematicky propojené klíče: veřejný (šifrování, ověření podpisu) + soukromý (dešifrování, podepisování). Z veřejného nelze soukromý odvodit.

- ❌ Pomalé (klíče 2048–4096 bit)
- ✅ Řeší distribuci klíčů

**Hybridní šifrování** (TLS, PGP): asymetrická kryptografie jen na výměnu symetrického klíče → pak rychlá symetrická šifra.

**RSA** — bezpečnost stojí na obtížnosti **faktorizace** velkých čísel: znát N = p·q nestačí, rozložit ho zpět na prvočísla p, q je pro velká čísla výpočetně neproveditelné. Soukromý klíč d se odvozuje z p a q — bez nich ho nelze spočítat ani ze znalosti veřejného klíče.

```
Generování:  N = p·q,  φ(N) = (p-1)(q-1)
             e: gcd(e, φ(N)) = 1        → veřejný klíč (N, e)
             d = e⁻¹ mod φ(N)           → soukromý klíč d

Šifrování:   C = m^e mod N              (kdokoli s veřejným klíčem)
Dešifrování: m = C^d mod N              (jen držitel soukromého klíče)
Podpis:      s = hash(m)^d mod N        (jen držitel soukromého klíče)
Ověření:     hash(m) == s^e mod N       (kdokoli s veřejným klíčem)
```

Příklad (malá čísla, ne bezpečná): p=17, q=7 → N=119, φ=96, e=5, d=77. Zpráva m=65: `65^5 mod 119 = 46`, `46^77 mod 119 = 65` ✓. Hodnotu d dostaneme rozšířeným Euklidovým algoritmem: `1 = 96 − 19·5`, tedy `5·(−19) ≡ 1 (mod 96)`, a `−19 mod 96 = 77`.

**Certifikáty**

**Certifikáty** řeší problém důvěry ve veřejné klíče — bez nich může útočník podstrčit vlastní klíč a vydávat se za někoho jiného. Certifikát váže veřejný klíč k identitě a je podepsán certifikační autoritou (CA). Obsahuje: Subject, Issuer, platnost (od–do), veřejný klíč a podpis CA.

Prohlížeč certifikát ověří tak, že dešifruje podpis CA veřejným klíčem CA a porovná ho s hashem certifikátu, zkontroluje platnost a zda CA je v předinstalovaném seznamu důvěryhodných autorit. CA tvoří hierarchii Root CA → Intermediate CA → certifikát serveru; Root CA jsou offline, aby jejich kompromitace nezneplatnila celou infrastrukturu. Certifikát lze před vypršením odvolat — CA vede seznam odvolaných certifikátů (CRL), případně lze stav ověřit dotazem přímo na CA (OCSP). Self-signed certifikát (podepsaný vlastním klíčem bez CA) prohlížeče automaticky odmítají — chybí důvěryhodná třetí strana.

### Hashovací funkce

Jednosměrný převod libovolného vstupu na výstup pevné délky (digest). Zajišťuje **integritu**.

| Vlastnost | Definice |
|-----------|----------|
| Deterministická | Stejný vstup → vždy stejný hash |
| Jednosměrnost | Z hashe nelze rekonstruovat vstup |
| Avalanche efekt | Změna 1 bitu → změna přibližně 50 % bitů výstupu |
| **Slabá bezkoliznost** (2nd preimage resistance) | Při daném x nelze najít x' ≠ x s H(x)=H(x') |
| **Silná bezkoliznost** (collision resistance) | Nelze najít žádnou dvojici x ≠ x' s H(x)=H(x') |

Birthday attack na silnou bezkoliznost: ~2^(n/2) pokusů pro n-bitový hash — nemusíme najít přesnou shodu pro jeden konkrétní vstup, místo toho generujeme velké množství vstupů a hledáme jakoukoliv shodu mezi nimi.

Příklady: MD5 (❌ prolomen), SHA-1 (❌ prolomen 2017), **SHA-256** (✅), SHA-3 (✅).

**Je f(x) = 0 hashovací funkce?** Technicky ano (deterministická, pevná délka) — ale porušuje všechny bezpečnostní vlastnosti: každá dvojice je kolize, žádný avalanche efekt. Formální definice ≠ kryptografická použitelnost.

### Digitální podpis

Zajišťuje autenticitu, integritu a **nepopiratelnost**. Princip:

```
Podepisování:  hash(zpráva) → zašifrovat SOUKROMÝM klíčem → podpis
Ověření:       dešifrovat podpis VEŘEJNÝM klíčem → porovnat přijatý hash zprávy
		      s hashem, který si ze zprávy vypočítal příjemce
```

Podepisování celé zprávy by bylo pro objemná data náročná operace, proto se zpráva nejdříve zahashuje a podepíše se až samotný hash.

Na rozdíl od MAC poskytuje nepopiratelnost — třetí strana může ověřit bez sdíleného tajemství (MAC můžou vypočítat jen vlastníci symetrického klíče).

### MAC (Message Authentication Code)

Ověřuje integritu a autenticitu (jen v rámci dané dvojice) pomocí **sdíleného symetrického klíče**. Odesílatel i příjemce vypočítají MAC ze zprávy + klíče a porovnají.

- ✅ Rychlejší než digitální podpis
- ❌ Neposkytuje nepopiratelnost (obě strany znají klíč)

Implementace: **HMAC** (hash + symetrický klíč, doporučeno), **CMAC** (bloková šifra, NIST standard), CBC-MAC (⚠️ bezpečný jen pro fixní délku zpráv).

**Kombinace MAC a šifrování:**

| Přístup          | Pořadí                            | Použití      | Bezpečnost                |
| ---------------- | --------------------------------- | ------------ | ------------------------- |
| Encrypt-then-MAC | zašifruj → MAC z ciphertextu      | IPsec        | ✅ nejbezpečnější          |
| MAC-then-Encrypt | MAC z plaintextu → zašifruj vše   | TLS (starší) | ⚠️ POODLE útok            |
| Encrypt-and-MAC  | obě nezávisle                     | SSH          | ❌ MAC může prozradit info |
| **AEAD**         | počítáme šifrování a MAC najednou | TLS 1.3      | ✅✅ moderní standard       |

**Srovnání digitální podpis vs. MAC:**

| | Digitální podpis | MAC |
|---|---|---|
| Kryptografie | Asymetrická | Symetrická |
| Nepopiratelnost | ✅ | ❌ |
| Rychlost | Pomalejší | Rychlejší |
| Potřeba sdílet klíč | Ne | Ano |

### PRNG (Pseudo-Random Number Generator)

Generátor pseudonáhodných čísel je algoritmus, který produkuje sekvenci čísel, jež se jeví jako náhodná, ale jsou deterministická — dána počátečním stavem (seed). PRNG je skrytě přítomen téměř ve všech ostatních primitivech: generuje soukromé klíče a prvočísla p, q v RSA; tajná čísla a, b v Diffie-Hellman; nonce a IV pro blokové šifry; a keystream v proudových šifrách. Slabý PRNG proto podkopává bezpečnost celého systému — i při perfektním algoritmu šifrování.

Běžné PRNG (jako Mersenne Twister) nejsou pro kryptografii vhodné — jejich výstup lze předpovědět z dostatečného množství pozorování. Kryptografie vyžaduje **CSPRNG** (Cryptographically Secure PRNG), jehož výstup je výpočetně nerozlišitelný od skutečné náhody. Příklady: `/dev/urandom` v Linuxu, ChaCha20-DRBG. Reálný dopad špatného PRNG ukázal útok z roku 2012, kdy ~0,2 % RSA klíčů na internetu sdílelo prvočíselné faktory kvůli chybě v generátoru — klíče šlo prolomit za sekundy výpočtem největšího společného dělitele.

---

## 3. Protokoly

### Diffie-Hellman (DH)

Umožňuje dohodnutí sdíleného klíče přes nezabezpečený kanál. Bezpečnost: obtížnost **diskrétního logaritmu**.

```
Veřejné: prvočíslo p, generátor g
Alice: zvolí a,  pošle A = g^a mod p
Bob:   zvolí b,  pošle B = g^b mod p
Sdílený klíč: s = B^a mod p = A^b mod p = g^(ab) mod p
```

Příklad: p=23, g=5, a=4, b=3 → A=4, B=10, s=18 (obě strany) ✓

⚠️ Základní DH je zranitelný vůči **Man-in-the-Middle** — řeší STS (digitální podpisy) nebo certifikáty.

**Forward secrecy** (dopředná utajenost): ephemeral DH generuje nový klíč pro každou relaci → kompromitace dlouhodobého klíče neodhalí minulou komunikaci.

### TLS (Transport Layer Security)

Protokol zajišťující důvěrnost, integritu a autentizaci na transportní vrstvě (HTTPS). Nástupce SSL.

Tři fáze handshaku:
1. **Dohoda na algoritmech** (ClientHello / ServerHello — seznam šifer, verze)
2. **Výměna klíčů + autentizace** (certifikát serveru, DH nebo RSA výměna klíčů)
3. **Symetrická komunikace** (ChangeCipherSpec, Finished — přechod na sdílený session key)

### Kerberos

Autentizační protokol pro sítě s centrální správou identit. Problém, který řeší: jak se bezpečně přihlásit ke stovce různých firemních služeb bez toho, aby každá služba znala tvoje heslo?

Intuice: představ si hotelový systém. Na recepci (AS) se prokážeš pasem → dostaneš klíčovou kartu (TGT). S klíčovou kartou pak odemkneš pokoj, bazén, restauraci (služby) — bez toho, aby recepce pokaždé znovu kontrolovala pas. Klíčová karta má omezenou platnost a funguje jen v tomto hotelu (KDC).

Tři fáze:

1. **Přihlášení** — klient pošle jméno na AS (Authentication Service). AS vrátí TGT (Ticket-Granting Ticket) zašifrovaný klíčem KDC a session key zašifrovaný heslem uživatele. Heslo nikdy neopustí klienta — slouží jen k dešifrování session key.
2. **Žádost o službu** — klient pošle TGT na TGS (Ticket-Granting Service) a řekne, ke které službě chce přistoupit. TGS vrátí Service Ticket zašifrovaný klíčem dané služby.
3. **Přístup ke službě** — klient předloží Service Ticket službě. Služba ho dešifruje svým klíčem a ověří identitu klienta. Hotovo.

Klíčová vlastnost: heslo se použije jen jednou na začátku, dál se pracuje jen s tikety s omezenou platností.

### SSH (Secure Shell)

Zabezpečený kanál pro vzdálený terminál — náhrada za nešifrovaný telnet. SSH funguje ve třech vrstvách, kde každá staví na předchozí:

Nejnižší vrstva (**Transport Layer**) zajistí, že komunikace je šifrovaná a server je ten, za koho se vydává — proběhne výměna klíčů a autentizace serveru. Teprve na tomto zabezpečeném kanálu proběhne druhá vrstva (**User Authentication**), kde se klient prokáže serveru — heslem, veřejným klíčem nebo Kerberos ticketem. Nad tím vším pak třetí vrstva (**Connection**) umožňuje přes jedno SSH spojení provozovat více kanálů najednou — terminál, přenos souborů (SCP), nebo přesměrování grafického rozhraní (X11).

Při prvním připojení k serveru SSH nezná jeho veřejný klíč — uživatel musí ručně potvrdit fingerprint serveru (TOFU: Trust On First Use). Při dalších připojeních se fingerprint porovnává automaticky a SSH varuje, pokud se změní.

---

## 4. Řízení rizik

Identifikace, hodnocení a minimalizace bezpečnostních rizik.

**Identifikace:** aktiva (co chránit) → hrozby (co může nastat) → zranitelnosti (kde jsou slabiny).

**Hodnocení rizika:** `R = P × V × C` (Probability × Vulnerability × Cost)

**Kvalitativní metoda** — analytik ohodnotí každé riziko slovně nebo bodově na základě zkušenosti a úsudku. Typicky se určí pravděpodobnost (nízká/střední/vysoká) a dopad (nízký/střední/vysoký), z čehož vznikne výsledná třída rizika. Výhodou je rychlost a srozumitelnost pro management; nevýhodou je subjektivita — dva analytici mohou stejné riziko ohodnotit jinak.

**Kvantitativní metoda (ALE)** — riziko se vyjádří v penězích pomocí historických dat:

- **SLE** (Single Loss Expectancy) — kolik nás jeden incident stojí
- **ARO** (Annual Rate of Occurrence) — kolikrát ročně k incidentu dojde
- **ALE** (Annual Loss Expectancy) = SLE × ARO — roční očekávaná ztráta

Příklad: útok ransomwarem stojí 500 000 Kč (SLE) a proběhne průměrně jednou za 5 let (ARO = 0,2) → ALE = 100 000 Kč/rok. To pak lze porovnat s cenou bezpečnostního opatření — pokud ochrana stojí 30 000 Kč/rok, investice se vyplatí.

---

## 5. Audit bezpečnosti

Systematické hodnocení, zda bezpečnostní opatření splňují požadavky.

**Co auditor zkoumá:** přístupová práva, logy, konfiguraci systémů, záplaty, kryptografii, fyzickou bezpečnost, procesy a politiky, zálohy.

**Kroky** (dle ISO 19011 / ISO 27007):

1. **Plánování** — stanovení cílů, rozsahu, metodiky a výběr testů s ohledem na testovaný systém
2. **Sběr dat** — shromáždění informací o bezpečnostních opatřeních, procesech a konfiguracích
3. **Analýza a hodnocení** — porovnání skutečného stavu s normami a politikami, identifikace slabin
4. **Zpráva** — dokumentace zjištění včetně doporučení pro zlepšení
5. **Nápravná opatření** — implementace doporučení a monitoring jejich účinnosti

| | Interní audit | Externí audit |
|---|---|---|
| Kdo | Vlastní zaměstnanci | Nezávislá třetí strana |
| Cíl | Průběžné zlepšování | Certifikace, ověření pro třetí strany |
| Důvěryhodnost | Nižší | Vyšší |

---

## 6. Standardy a hodnocení bezpečnosti

Standardy řeší otázku: _jak poznat, že je něco bezpečné?_ Každý standard odpovídá na trochu jinou otázku.

**ISO/IEC 27001** odpovídá na: _„Řídí tato organizace bezpečnost správně?"_ Certifikuje celou organizaci — její procesy, politiky a management bezpečnosti. Systém, kterým to organizace dělá, se nazývá **ISMS (Information Security Management System)**. Organizace musí průběžně plánovat opatření, zavádět je, měřit výsledky a nápravu opakovat (PDCA cyklus). Výsledkem je certifikát, který říká zákazníkům a partnerům: „tato firma bere bezpečnost vážně a systematicky."

**Common Criteria (ISO/IEC 15408)** odpovídá na: _„Je tento konkrétní produkt bezpečně implementován?"_ Certifikuje konkrétní produkt — operační systém, čipovou kartu, firewall. Výsledkem je EAL úroveň (1–7), která říká, jak hluboce byl produkt otestován a ověřen. Vyšší EAL neznamená nutně bezpečnější produkt — znamená, že ověření bylo důkladnější.

**BCP (Business Continuity Planning)** odpovídá na: _„Co se stane, když nás zasáhne útok nebo výpadek?"_ Jde o plán obnovy, nikoli certifikaci. Klíčové jsou dvě metriky: RPO (Recovery Point Objective) — o kolik dat maximálně přijdeme, tedy jak starou zálohu budeme obnovovat; a RTO (Recovery Time Objective) — jak dlouho maximálně smí trvat, než je služba znovu funkční.

| Standard        | Otázka                              | Co certifikuje    | Výstup            |
| --------------- | ----------------------------------- | ----------------- | ----------------- |
| ISO 27001       | Řídí organizace bezpečnost správně? | Organizace        | Certifikát        |
| Common Criteria | Je produkt bezpečně implementován?  | Konkrétní produkt | EAL úroveň 1–7    |
| BCP             | Jak přežijeme incident?             | Plán obnovy       | RPO a RTO metriky |
### Hodnocení bezpečnosti (metody)

| Metoda | Co dělá | Příklad nástroje |
|--------|---------|-----------------|
| **Penetrační testování** | Simuluje útočníka, aktivně zneužívá zranitelnosti | Kali Linux, Metasploit |
| **Vulnerability Assessment** | Systematický soupis zranitelností, bez aktivního zneužití | Nessus, OpenVAS |
| **Bezpečnostní audit** | Ověření shody s normami a politikami | Viz sekce 5 |

**SecOps:** koordinace bezpečnostních a provozních týmů — monitoring sítě, reakce na incidenty, snižování rizika. SOC (Security Operations Center) = dedikovaný tým 24/7.

---

## Extra

### Proč je CBC-MAC nebezpečný pro proměnnou délku zpráv?
Útočník zná MAC(M). Sestaví zprávu `M || (M ⊕ MAC(M))` — její CBC-MAC bude znovu MAC(M). Útočník tak může obejít autentizaci bez znalosti klíče. CMAC to řeší speciální derivací klíče pro poslední blok.

### Vnitřek AES rundu podrobněji
SubBytes: každý ze 16 bajtů state projde S-boxem (nelineární substituční tabulka). ShiftRows: řádek 0 se neposouvá, řádek 1 o 1, řádek 2 o 2, řádek 3 o 3 bajty doleva. MixColumns: každý sloupec se vynásobí fixní maticí v GF(2⁸) — po 2 rundech závisí každý výstupní bit na každém vstupním bitu (full diffusion). Dešifrování AES není totožné se šifrováním — aplikuje inverzní operace v opačném pořadí (InvShiftRows, InvSubBytes, InvMixColumns).

### DH a diskrétní logaritmus
Útočník vidí g, p, A=g^a mod p, B=g^b mod p. Aby spočítal sdílený klíč, potřebuje zjistit a nebo b ze znalosti g^a mod p — to je problém diskrétního logaritmu, výpočetně neřešitelný pro dostatečně velká p (2048+ bitů).

### SecOps do hloubky

**SecOps** = integrace bezpečnostních praktik do každodenního provozu IT. Cíl: zkrátit dobu detekce a reakce na incidenty.

**SOC (Security Operations Center)** — tým (nebo služba) zajišťující monitoring 24/7. Typická struktura:
- **Tier 1:** monitoring alertů, třídění (je to false positive?)
- **Tier 2:** analýza incidentu, korelace událostí
- **Tier 3:** threat hunting, forenzní analýza, reakce na pokročilé útoky

**SIEM (Security Information and Event Management)** — centrální nástroj SOC. Sbírá logy ze všech systémů (firewally, servery, aplikace), koreluje události a generuje alerty. Příklady: Splunk, IBM QRadar, Microsoft Sentinel.

**Životní cyklus incidentu:**
```
Detekce → Třídění → Izolace → Eradikace → Obnova → Poučení (post-mortem)
```

**Klíčové metriky SOC:**
- **MTTD** (Mean Time to Detect) — průměrná doba od vzniku incidentu do jeho detekce
- **MTTR** (Mean Time to Respond) — průměrná doba od detekce do vyřešení

### STS protokol
Station-to-Station = autentizované DH. Obě strany podepíší DH parametry svými dlouhodobými soukromými klíči → příjemce ověří certifikátem → MitM útok není možný (útočník nemá soukromý klíč legitimní strany).
