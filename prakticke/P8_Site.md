# P8 — Sítě

> **Zadání:** Modely vrstev počítačových sítí (ISO/OSI, TCP/IP): funkcionalita a součinnost vrstev, adresace. Fyzická vrstva, signály a jejich kódování, řízení přístupu k médiu. Propojování počítačových sítí. Síťové protokoly, přepínání a směrování, multicast. Zajištěný přenos dat, sestavení a ukončení spojení. Transportní protokoly. *(PB156)*

---

## 1. Přepínání okruhů vs. přepínání paketů

**Přepínání okruhů** — před přenosem se vyhradí pevný komunikační kanál, který je udržován po celou dobu spojení. Linka je blokována i při nečinnosti. Příklad: analogový telefon.

**Přepínání paketů** — data se rozdělí na nezávislé pakety, každý cestuje sítí samostatně a linka se sdílí. Příklad: Internet.

**Proč Internet používá pakety?** Síťový provoz je ze své podstaty nárazový — linka je většinu času nevyužitá. Pakety umožňují sdílet infrastrukturu mezi mnoha uživateli → mnohem efektivnější využití kapacity. Navíc pakety mohou obejít poruchu linky alternativní cestou — okruh při přerušení padne celý.

| Kritérium | Okruhy | Pakety |
|---|---|---|
| Využití linky | Vyhrazena i při nečinnosti | Sdílena, jen při přenosu |
| Odolnost | Přerušení = konec přenosu | Pakety najdou alternativní cestu |
| Zpoždění | Nízké, předvídatelné | Variabilní (jitter) |
Přepínání paketů vyžaduje, aby každý uzel v síti věděl, co s paketem udělat — přijmout, přeposlat, zkontrolovat chyby. Tuto zodpovědnost rozděluje mezi vrstvy síťový model.

---

## 2. Síťové modely — ISO/OSI a TCP/IP

### ISO/OSI model (7 vrstev)

Referenční model zajišťující kompatibilitu napříč výrobci. Každá vrstva komunikuje pouze se sousedními vrstvami a poskytuje služby vrstvě výše.

| Vrstva            | Co zajišťuje                                                                                                                                                                            | Adresace       | Zařízení       | Příklady protokolů / technologií        |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | -------------- | --------------------------------------- |
| L7 Aplikační      | Rozhraní pro uživatelské aplikace. Definuje konkrétní pravidla výměny zpráv mezi klientem a serverem (strukturu zpráv, jejich pořadí a význam).                                         | Hostname / URL | Gateway        | HTTP, SMTP, DNS, FTP, SSH               |
| L6 Prezentační    | Stará se o formát a kódování dat — aby obě strany rozuměly přenášeným datům stejně. Zajišťuje kódování znakových sad, serializaci (JSON, XML), kompresi a šifrování.                    | —              | —              | TLS (šifrování), JSON/XML, UTF-8, JPEG  |
| L5 Relační        | Spravuje logický dialog (session) mezi dvěma aplikacemi — zahájení, průběh, ukončení. Při přerušení umožňuje obnovení od posledního checkpointu, nikoli od začátku.                     | —              | —              | TLS (session), SSH session, HTTP cookie |
| L4 Transportní    | End-to-end přenos dat mezi aplikacemi (procesy). Zajišťuje multiplexing přes porty, spolehlivost (ACK, retransmit), řízení toku a zahlcení (TCP), nebo rychlý nespojovaný přenos (UDP). | IP + port      | —              | TCP, UDP                                |
| L3 Síťová         | Host-to-host doručení paketů napříč různými sítěmi. Vybírá cestu (směrování), spravuje logické IP adresy a odděluje broadcast domény. Best-effort — nezaručuje doručení ani pořadí.     | IP adresa      | Router         | IP, ICMP, OSPF, RIP                     |
| L2 Datového spoje | Přenos rámců v jedné LAN (jeden hop). Adresuje pomocí MAC adres, detekuje chyby (CRC), řídí přístup ke sdílenému médiu (CSMA/CD, CSMA/CA) a odděluje kolizní domény.                    | MAC adresa     | Switch, Bridge | Ethernet, WiFi (802.11), ARP            |
| L1 Fyzická        | Přenos bitů přes fyzické médium. Definuje elektrické/optické/rádiové vlastnosti signálu, kódování bitů (Manchester, NRZ) a přenosovou rychlost. Nezná adresy ani rámce — jen 0 a 1.     | —              | Hub, Repeater  | Manchester kódování, IEEE 802.x         |
**Enkapsulace** — při odesílání každá vrstva přidá svou hlavičku k datům z vyšší vrstvy. Příjemce každou hlavičku odstraní (dekapsulace). Každá vrstva "vidí" jen svou část:

```
Aplikace (L7): [HTTP data]
  → L4 přidá: [TCP hlavička | HTTP data]     ← segment (TCP) / datagram (UDP)
  → L3 přidá: [IP hlavička | TCP | HTTP data]      ← packet
  → L2 přidá: [MAC | IP | TCP | HTTP data | CRC]   ← rámec
  → L1 vyšle: 10110100...                           ← bity
```

**ISO/OSI vs. TCP/IP:** Princip enkapsulace je v obou modelech identický. Rozdíl je jen v počtu kroků — v ISO/OSI by L5, L6 a L7 každá technicky přidávala vlastní hlavičku, ale v praxi splývají do jedné aplikační hlavičky. Proto enkapsulační diagram odpovídá TCP/IP — to, co reálně vidíš v síti.

**Realizace vrstev:**
- L1, L2 — **hardware** (síťová karta NIC, switch) — nutná ns latence
- L3 — **přechod** (routery = HW, na PC = softwarově v jádře OS)
- L4 a výše — **software** (OS síťový stack, aplikace)

### TCP/IP model (4 vrstvy)

Pragmatická alternativa k ISO/OSI — slučuje L5–L7 do Aplikační vrstvy a L1–L2 do Vrstvy přístupu k síti/médiu. Lépe odpovídá reálné implementaci, protože L5 a L6 si v praxi řeší aplikace samy.

| ISO/OSI      | TCP/IP                       |
| ------------ | ---------------------------- |
| L7 + L6 + L5 | Aplikační vrstva             |
| L4           | Transportní vrstva           |
| L3           | Síťová (Internetová) vrstva  |
| L2 + L1      | Vrstva přístupu k síti/médiu |

**Srovnání:** ISO/OSI vznikl jako teoretický referenční model — jeho účelem je standardizovat terminologii a popsat, co má každá vrstva dělat, ne jak to implementovat. Proto existují vrstvy L5 a L6, které jsou v praxi většinou prázdné nebo splývají s L7 (TLS = Transport Layer Security je technicky L6, ale implementuje se jako součást aplikace). TCP/IP naproti tomu vznikl jako pragmatická implementace pro Internet — odráží to, co reálně běží. V praxi se tedy pracuje s TCP/IP modelem, zatímco ISO/OSI slouží k výuce a popisu konceptů.

---

## 3. Fyzická vrstva — signály a kódování

**Fyzická vrstva** zajišťuje přenos bitů přes přenosové médium — ať už jde o elektrické napětí na kabelu, světelné pulzy v optickém vlákně, nebo rádiové vlny ve vzduchu. Aby bylo možné přenášet bity fyzikální cestou, musí se nejprve převést do podoby signálu.

- **Repeater** — propojuje dva segmenty kabelu, zesiluje signál a tak prodlužuje maximální dosah média
- **Hub** — víceportový repeater s hvězdicovou topologií, příchozí signál z jednoho portu zesílí na všechny ostatní

### Signál a typy přenosu

**Signál** je časová funkce reprezentující změny fyzikálních vlastností přenosového média — například kolísání napětí nebo intenzity světla.

Signály mohou být dvojího druhu:

- **Analogový signál** — spojitý, může nabývat libovolných hodnot v čase (jako sinusoida). Binární data se do něj zakódují **modulací** nosné vlny — například změnou frekvence (FM), amplitudy (AM) nebo fáze. Klíčová výhoda: různé signály mohou sdílet stejné médium na různých frekvencích současně, aniž by se rušily — tak funguje rádio, televizní vysílání nebo WiFi. Nevýhoda: náchylný na šum, který se od signálu těžko odliší.
- **Digitální signál** — diskrétní, rozlišuje jen dvě úrovně (vysoká/nízká, např. +5 V / 0 V). Snáze se obnovuje po rušení — stačí rozlišit, zda je napětí nad nebo pod prahem. Nevýhoda oproti analogovému: médium může v daný okamžik využívat jen jeden vysílač, jinak dochází ke kolizi — koordinaci přístupu proto řeší L2 vrstva (MAC protokoly). Moderní počítačové sítě používají digitální signál právě pro jeho odolnost vůči šumu a snadnou zpracovatelnost hardwarem.

**Shrnutí rozdílů:**

| |Analogový|Digitální|
|---|---|---|
|Průběh|Spojitý|Diskrétní (2 úrovně)|
|Sdílení média|Více signálů najednou (různé frekvence)|Vždy jen jeden vysílač|
|Odolnost vůči šumu|Nízká|Vysoká|
|Použití v sítích|WiFi, rádiový přenos|Ethernet, optická vlákna|

### Kódovací schémata — jak se bity zobrazují do digitálního signálu

U digitálního přenosu nestačí říct "vysoká = 1, nízká = 0" — příjemce by při dlouhé sekvenci stejných bitů ztratil synchronizaci a nevěděl by, kde jeden bit končí a druhý začíná. Proto existují různá kódovací schémata, která tuto synchronizaci zaručují:

**NRZ-L** — 0 = kladná amplituda, 1 = záporná. Jednoduché, ale při dlouhých sekvencích stejných bitů ztrácí synchronizaci.

**NRZ-I** — 1 = změna polarity, 0 = beze změny. Lepší než NRZ-L pro sekvence jedniček, ale dlouhé sekvence nul stále problematické.

**Manchester** — každý bit obsahuje přechod uprostřed bitového intervalu: **0 = sestupná hrana**, **1 = vzestupná hrana**. Samosynchronizovatelné — příjemce se synchronizuje ze signálu, absence hrany = detekce chyby. Overhead je 100 %, protože každý bit vyžaduje právě dva prvky signálu (přechod na začátku intervalu + přechod uprostřed) — pro přenos N bitů potřebujeme 2× vyšší přenosovou kapacitu linky.

**Příklad — zakódování `010` v Manchester kódování:**

- Bit `0`: signál začíná vysoký, uprostřed klesne (sestupná hrana)
- Bit `1`: signál začíná nízký, uprostřed stoupne (vzestupná hrana)
- Bit `0`: opět sestupná hrana

**4B/5B** — každé 4 bity se nahradí předem definovaným 5bitovým vzorem, který je navržený tak, aby nikdy neobsahoval více než 3 nuly po sobě. Tím se zaručí dostatečně časté přechody v signálu pro synchronizaci. Overhead je jen 25 % (oproti 100 % u Manchesteru) — za cenu o něco složitějšího kodéru. Není samostatné kódovací schéma, ale spíše předstupeň k NRZ-I (odstraníme problém s dlouhými sekvencemi nul).

| Schéma     | Synchronizace | Overhead | Detekce chyb | Použití                                                                     |
| ---------- | ------------- | -------- | ------------ | --------------------------------------------------------------------------- |
| NRZ-L      | ❌ špatná      | 0 %      | ❌            | Nevhodné pro delší přenosy — ztráta synchronizace při opakujících se bitech |
| NRZ-I      | ⚠️ částečná   | 0 %      | ❌            | Používá se jako základ pod 4B/5B, kde synchronizaci řeší kódování           |
| Manchester | ✅ výborná     | 100 %    | ✅            | Ethernet 10 Mbps — rychlost nízká, takže overhead nevadí                    |
| 4B/5B      | ✅ dobrá       | 25 %     | ✅            | Fast Ethernet (100 Mbps) — synchronizace za menší cenu než Manchester       |

---

## 4. Vrstva datového spoje — MAC a řízení přístupu

**Vrstva datového spoje (L2)** zajišťuje doručení dat mezi dvěma sousedními uzly (hop-to-hop delivery) v rámci LAN. Adresuje pomocí **MAC adres**.

Při **odesílání** převezme paket od síťové vrstvy (L3), zabalí ho do **rámce** — přidá MAC adresy, typ a kontrolní součet — a předá fyzické vrstvě (L1), která rámec převede na bity a fyzicky vyšle.

Při **příjmu** je tok opačný: L1 přijme bity a předá je L2, která z nich složí rámec, zkontroluje CRC a vybalí paket pro L3.

**Proč rámce?** Fyzická vrstva přenáší jen proud bitů — sama o sobě neví, kde začíná jedna zpráva a kde končí druhá, ani komu je určena. Rámec tento problém řeší: ohraničuje skupinu bitů, přidává adresy odesílatele a příjemce a kontrolní součet pro detekci chyb při přenosu.

**Ethernetový rámec (velikost 64-1518 bajtů):**
```
| preambule | cílová MAC | zdrojová MAC | typ | data | CRC |
```
- **Preambule** — 7 bajtů střídajících se 1 a 0 (`10101010...`), za nimiž následuje 1 bajt `10101011` (SFD — Start Frame Delimiter). Slouží k synchronizaci příjemce před samotným rámcem — příjemce se "naladí" na rytmus signálu a pozná, kde rámec začíná.
- **Cílová a zdrojová MAC adresa** — 48bitový hardwarový identifikátor síťové karty (např. `00:11:09:95:26:FE`), globálně jedinečný (ale jde změnit). Cílová adresa `FF:FF:FF:FF:FF:FF` znamená broadcast — rámec dostanou všichni v LAN.
- **Typ / Délka (EtherType / Length)** — dvojúčelové pole o velikosti 2 B. Standard IEEE 802.3 ho definuje jako délku datové části rámce v bajtech. Dnes prakticky výhradně používaný formát Ethernet II (DIX) ho definuje jako **EtherType** — identifikátor protokolu zabaleného v datech (např. `0x0800` = IPv4, `0x86DD` = IPv6, `0x0806` = ARP). Rozlišení obou významů funguje díky tomu, že platná délka datové části nikdy nepřesáhne 1500 (0x05DC), zatímco hodnoty EtherType začínají od 1536 (0x0600) výš — interpretace pole je tedy jednoznačná podle jeho číselné hodnoty. Pokud L2 narazí na neznámou hodnotu EtherType, rámec zahodí, protože neví, kterému protokolu vyšší vrstvy ho předat.
- **Data** — payload, typicky IP paket. Minimální velikost 46 B, maximální 1500 B (MTU - Maximum Transmission Unit - Ethernetu. Větší se musí fragmentovat).
- **CRC** (= Cyclic Redundancy Check) — 4bajtový kontrolní součet celého rámce. Příjemce ho přepočítá a porovná — pokud nesedí, rámec zahodí.

### Protokoly přístupu k médiu (Medium Access Control protokoly)

Sdílené médium = více stanic musí koordinovat, kdo smí vysílat.

**Aloha** ⇒ Každý vysílá, kdykoli má data, médium předem neposlouchá. Při kolizi stanice počká náhodnou dobu a zkusí to znovu (neefektivní)

**CSMA/CD** (Carrier Sense Multiple Access / Collision Detection) — používá **Ethernet (kabelový)**:
1. Před vysíláním poslechni médium — je volné?
2. Vysílej a zároveň poslouchej — nastala kolize?
3. Při kolizi: zastav, vyšli jam signál, čekej náhodnou dobu, opakuj
	
**CSMA/CA** (Collision Avoidance) — používá **WiFi (bezdrátový)**:
1. Poslechni médium (danou frekvenci) — je volné? Pokud ne, čekej náhodnou dobu
2. Vysílej (kolizi během vysílání nedetekuješ — fyzicky nelze na rádiových vlnách)
3. Čekáš na ACK potvrzení od příjemce — pokud nepřijde, opakuj

| | CSMA/CD | CSMA/CA |
|---|---|---|
| Médium | Kabelový Ethernet | WiFi |
| Detekce kolize | Během vysílání | Nelze — pouze prevence |
| Efektivita | Vyšší | Nižší (overhead ACK) |

### Topologie a zařízení v rámci LAN

Fyzická topologie LAN určuje, jak jsou stanice vzájemně zapojeny, a přímo ovlivňuje velikost kolizní domény.

**Kolizní doména** — prostor, kde pokud začne vysílat více stanic najednou, dojde ke kolizi. Čím menší, tím lépe.

- **Sběrnicová topologie** — všechny stanice sdílí jedno médium. Celá síť tvoří jednu kolizní doménu.
- **Kruhová topologie** — stanice jsou zapojeny do kruhu, data putují jedním směrem. Přístup řídí token (právo vysílat), takže ke kolizím nedochází, i když médium sdílejí všichni.
- **Hvězdicová topologie** — všechny stanice jsou připojeny k centrálnímu zařízení. Velikost kolizní domény závisí na typu zařízení v centru — nejrozšířenější topologie dnes.

|                | Sběrnicová             | Hvězdicová                         |
| -------------- | ---------------------- | ---------------------------------- |
| Sdílené médium | Ano — 1 kolizní doména | Ne — každý port switche je vlastní |
| Výpadek kabelu | Padne celá síť         | Vypadne jen daná stanice           |
| Rozšiřitelnost | Obtížná                | Snadná (přidej port do switche)    |
| Dnes           | Historická             | Standard (Ethernet + switch)       |

Zařízení v LAN a jejich vliv na kolizní doménu:

- **Hub (L1)** — zařízení fyzické vrstvy, které přijatý signál zesílí a rozešle na všechny ostatní porty bez jakékoli analýzy obsahu. Všechny připojené stanice sdílí jednu kolizní doménu.
- **Bridge (L2)** — zařízení spojové vrstvy propojující dva LAN segmenty. Čte MAC adresy rámců a přeposílá je pouze na segment, kde se nachází cílová stanice. Každý segment tvoří vlastní kolizní doménu.
- **Switch (L2)** — víceportový bridge. Každý port tvoří vlastní kolizní doménu. Switch udržuje MAC tabulku (MAC → port), plní ji Backward Learningem ze zdrojových adres příchozích rámců. Neznámá cílová MAC = flooding na všechny porty. V hvězdicové topologii je dnes standardním zařízením — oproti hubu zcela eliminuje kolize mezi stanicemi.

---
## 5. Propojování počítačových sítí (Internetworking)

**Propojování sítí** = spojení samostatných sítí do větší infrastruktury. Zatímco hub a switch pracují uvnitř jedné LAN, propojování sítí řeší komunikaci _mezi_ různými sítěmi — například mezi domácí LAN a Internetem, nebo mezi dvěma pobočkami firmy.

Klíčový princip: každá vrstva vidí jen svou úroveň adresace a rozumí jen svému typu dat. Čím výše na stacku zařízení operuje, tím více rozumí obsahu — ale také je pomalejší a nákladnější.

| Zařízení        | Vrstva | Co propojuje                                   | Jak rozhoduje                           |
| --------------- | ------ | ---------------------------------------------- | --------------------------------------- |
| Repeater / Hub  | L1     | Segmenty stejného média                        | Jen zesiluje signál, žádné rozhodování  |
| Bridge / Switch | L2     | LAN segmenty stejné technologie                | Podle MAC adres — nezná IP              |
| Router          | L3     | Různé sítě (LAN ↔ WAN, různé podsítě)          | Podle IP adres a směrovacích tabulek    |
| Gateway         | L7     | Sítě s odlišnými protokoly nebo architekturami | Čte a překládá obsah zpráv (HTTP, SIP…) |

**Router** je klíčové zařízení pro propojování sítí — odděluje broadcast domény (ARP request neprojde přes router), přiděluje pakety správným cestám a propojuje sítě s různým adresováním (např. LAN s privátními IP za NATem s Internetem).

**Gateway** se používá tam, kde si nestačí předat paket — je potřeba přeložit mezi protokoly. Příklad: VoIP gateway převádí telefonní hovory (protokol SIP/RTP) na klasickou telefonní síť (PSTN).

---

## 6. ARP — překlad IP na MAC

**ARP (Address Resolution Protocol)** překládá IP adresu (L3) na MAC adresu (L2). Nutný proto, že Ethernet adresuje pomocí MAC, ale aplikace pracují s IP.

**Postup:**
1. Uzel A chce poslat paket na IP `192.168.1.5`, ale nezná MAC → vyšle **ARP Request** jako broadcast (`FF:FF:FF:FF:FF:FF`) do celé LAN: *"Kdo má IP 192.168.1.5?"*
2. Uzel B odpoví **ARP Reply** unicastem: *"Já — MAC 11:22:33:44:55:66"*
3. Uzel A si odpověď uloží do **ARP cache** (tabulka IP↔MAC, s TTL)

**Důležité:** ARP funguje jen v rámci jedné LAN — přes router neprojde. Pro komunikaci mimo LAN posílá uzel paket na MAC default gateway (routeru), IP cíle zůstává původní.

---

## 7. Síťová vrstva — IP, směrování, adresování

**Síťová vrstva (L3)** zajišťuje **host-to-host doručení** paketů napříč sítěmi — tedy nejen v rámci jedné LAN, ale přes libovolný počet routerů až k cíli. Je **best-effort** — nezaručuje doručení, pořadí ani spolehlivost (to je starost L4).

### Internet Protocol (IP)

**IP (Internet Protocol)** je protokol, který tyto služby konkrétně implementuje. Funguje na principu **přepínání paketů** — data rozdělí na pakety, každý opatří hlavičkou se zdrojovou a cílovou IP adresou, a pakety pak putují sítí nezávisle. Každý router na cestě rozhoduje zvlášť, kudy paket pošle dál (hop-by-hop směrování).

Společné pro obě verze IP:

- **TTL / Hop Limit** — počítadlo hopů; každý router sníží o 1, při dosažení 0 paket zahodí. Chrání síť před věčně bloudícími pakety.
- **Fragmentace** — pokud je paket větší než MTU dané linky, router ho rozdělí na menší části. Příjemce je složí zpět.

### IPv4

32bitová adresa zapsaná decimálně po oktetech: `192.168.1.1`. Celkem ~4,3 miliardy adres.

- proměnlivá délka hlavičky — volitelná pole
- fragmentace na více menších paketů může proběhnout na každém routeru, pokud je třeba

**Typy IPv4 adres:**

- **Unicast** — jeden odesílatel, jeden příjemce (`192.168.1.1`)
- **Broadcast** — jeden odesílatel, všichni v dané síti (`192.168.1.255`)
- **Multicast** — jeden odesílatel, přihlášená skupina příjemců (třída D: `224.0.0.0–239.255.255.255`)

Hlavička IPv4 dále obsahuje **DS** (Differentiated Services) — pole pro prioritizaci provozu (QoS).

**Nedostatek IPv4 adres**

4,3 miliardy adres přestalo stačit. Krátkodobá řešení:

- **NAT** (Network Address Translation) — mnoho zařízení sdílí jednu veřejnou IP (za routerem), router překládá adresy
- **CIDR** — přesnější dělení adresního prostoru bez pevných tříd (zápis `/24`)

Dlouhodobé řešení je přechod na **IPv6**.

### IPv6

128bitová adresa zapsaná hexadecimálně: `2001:db8::1`. Celkem ~3,4 × 10³⁸ adres — prakticky nevyčerpatelné.

IPv6 oproti IPv4:

- Jednodušší hlavička (pevná délka)
- fragmentace paketu jen u odesílatele — pokud se po cestě zjistí, že je paket moc velký, zahodí se a zpět se pošle "Packet Too Big" ICMP zpráva
- Nativní podpora IPsec
- **Žádný broadcast** — nahrazen multicastem (efektivnější)
- Multicastové adresy: prefix `ff00::/8`

### IPv4 vs. IPv6

|              | IPv4                | IPv6                                      |
| ------------ | ------------------- | ----------------------------------------- |
| Délka adresy | 32 bitů             | 128 bitů                                  |
| Zápis        | `192.168.1.1`       | `2001:0db8:85a3:08d3:1319:8a2e:0370:7344` |
| Broadcast    | Ano                 | Ne (multicast)                            |
| Fragmentace  | Router i odesílatel | Jen odesílatel                            |
| IPsec        | Volitelný           | Nativní                                   |
| Nasazení     | Dominantní          | Postupně roste                            |

### Směrování

**Směrování** je proces, kterým router rozhoduje, na který port paket přepošle — s cílem dostat ho hop-by-hop blíže k cíli. Každý router udržuje **směrovací tabulku** (IP prefix → výstupní port/next-hop). Plní se buď staticky nebo dynamicky přes RIP (Distance Vector) nebo OSPF (Link State/Dijkstra).

**Směrovací algoritmy** určují, jak se tabulka sestavuje a aktualizuje:

- **Distance Vector (Bellman-Ford)** — routery si periodicky vyměňují celé tabulky se sousedy a počítají vzdálenost v počtu hopů. Jednodušší, pomalejší konvergence při změnách topologie. Protokol: **RIP** (= Routing Information Protocol).
- **Link State (Dijkstra)** — každý router si sestaví mapu celé topologie (routery si posílají informace o svých linkách a jejich stavech) a sám spočítá nejkratší cesty. Rychlejší konvergence, vyšší nároky na paměť a výpočet. Protokol: **OSPF** (= Open Shortest Path First).

### ICMP — Internet Control Message Protocol

**ICMP** je pomocný protokol síťové vrstvy — neposílá uživatelská data, ale **diagnostické a chybové zprávy** o stavu sítě. Když router zahodí paket (TTL=0, nedostupný cíl), pošle ICMP zprávu zpět odesílateli. Nástroje `ping` (testuje dostupnost hostu) a `traceroute` (mapuje cestu paketu sítí) jsou postaveny právě na ICMP.

### Multicast

**Multicast** navazuje na typ IP adresy zmíněný u IPv4 — jde o zasílání jednoho datového toku skupině příjemců, kteří se k odběru explicitně přihlásili. Je efektivnější než broadcast (neruší nepřihlášené stanice) i než opakovaný unicast (jeden stream místo N kopií).

- IPv4: třída D (`224.0.0.0 – 239.255.255.255`)
- IPv6: prefix `ff00::/8`
- Rozsah šíření omezuje **TTL** — router sníží TTL, při 0 paket zahodí

**Použití:** streamování videa, videokonference, distribuce aktualizací.

---
## 8. Transportní vrstva — TCP a UDP

**Transportní vrstva (L4)** zajišťuje **process-to-process doručení** — tedy ne jen ke správnému stroji (to je L3), ale ke správné aplikaci na tom stroji. Adresuje kombinací **IP + port** (0–65535). Porty umožňují multiplexing: více aplikací zároveň sdílí jedno síťové připojení.

Existují dva protokoly s odlišnou filozofií: **UDP** (jednoduchost a rychlost) a **TCP** (spolehlivost a pořadí).

### UDP — User Datagram Protocol

UDP je **nespojovaný a nespolehlivý** — data prostě vyšle a nestará se o potvrzení. Minimální hlavička (8 B: src port, dst port, délka, checksum), žádný handshake, žádné opakování při ztrátě.

**Kdy použít:** DNS, video streaming, VoIP, online hry — situace, kdy záleží na rychlosti a nízké zpoždění je důležitější než doručení každého paketu. Ztracený snímek videa je lepší přeskočit než zpomalit přehrávání čekáním na opakování.

### TCP — Transmission Control Protocol

TCP je **spojovaný a spolehlivý** — před přenosem dat naváže spojení, čísluje každý bajt, potvrzuje doručení a zajišťuje správné pořadí. Za tuto spolehlivost platí vyšším overhead.

**Navázání spojení — 3-way handshake:**

```
Klient                              Server
  |  ── SYN (seq=X) ─────────────→  |   "Chci komunikovat, moje ISN je X"
  |  ←── SYN-ACK (seq=Y, ack=X+1) ──  |   "OK, moje ISN je Y, potvrzuji X"
  |  ── ACK (ack=Y+1) ───────────→  |   "Potvrzuji Y, začínám posílat"
```

Proč `ack = seq + 1`? ACK říká "očekávám příští bajt č. X+1". SYN samo o sobě zabírá jedno sekvenční číslo (i bez dat).

**Spolehlivost — ARQ (Automatic Repeat reQuest):**

TCP používá posuvné okno a je **kombinací** dvou klasických schémat: potvrzuje kumulativně jako **Go-Back-N**, ale přeposílá jen ztracené segmenty jako **Selective Repeat** (s rozšířením SACK příjemce hlásí i segmenty přijaté mimo pořadí):

1. Odesílatel čísluje každý bajt sekvenčním číslem a posílá segmenty
2. Příjemce potvrzuje číslem ACK = "očekávám bajt č. X jako příští"
3. Odesílatel může mít rozesláno více segmentů najednou (okno), aniž by čekal na ACK každého
4. Pokud ACK nepřijde do timeoutu → přepošle jen ztracený segment

```
Odesílatel:  [seg 1]→   [seg 2]→ ztráta   [seg 3]→
Příjemce:         ←[ACK 2]                     ←[ACK 2]   (seg 3 uložen, stále čeká na 2)
Odesílatel:                               [seg 2]→        (přepošle jen ztracený)
Příjemce:                                      ←[ACK 4]   (má vše až po 3)

(Pro přehlednost číslujeme segmenty, skutečné TCP čísluje bajty.)
```

**Řízení toku (Flow control)** — příjemce sděluje v každém ACK, jak velké okno dat ještě zvládne přijmout (window size). Odesílatel nepošle víc, než příjemce deklaruje — zabraňuje přetečení bufferu příjemce.

**Řízení zahlcení (Congestion control)** — TCP odhaduje kapacitu sítě ze ztráty paketů a přizpůsobuje rychlost odesílání. Algoritmus AIMD: při úspěšném doručení okno lineárně roste, při ztrátě se sníží na polovinu. Chrání síť před přetížením.

**Ukončení spojení — 4-way FIN:**

```
Klient                          Server
  |  ── FIN ───────────────────→  |   "Doposílám, chci ukončit"
  |  ←── ACK ───────────────────  |   "Beru na vědomí"
  |                               |
  |   zde může server doposílat   |
  |          zbytek dat           |
  |                               |
  |  ←── FIN ───────────────────  |   "Já také ukončuji"
  |  ── ACK ───────────────────→  |   "OK, konec"
```

4 zprávy místo 3 proto, že každý směr spojení se ukončuje nezávisle — server může ještě chvíli dosílat data po přijetí FIN od klienta.

### Porovnání TCP vs UDP

| |TCP|UDP|
|---|---|---|
|Spojení|Spojované (handshake)|Nespojované|
|Spolehlivost|Garantovaná (ACK, retransmit)|Best-effort|
|Pořadí|Garantováno|Ne|
|Rychlost|Nižší (overhead)|Vyšší|
|Použití|HTTP, FTP, SSH, SMTP|DNS, streaming, VoIP, DHCP|

---
## 9. Horní vrstvy — Relační, Prezentační, Aplikační

Vrstvy L5–L7 existují v ISO/OSI modelu jako samostatné koncepty, ale v TCP/IP se všechny tři slučují do **Aplikační vrstvy** — v praxi si je řeší každá aplikace sama.

**L5 — Relační vrstva** spravuje **relaci** (session) — logický dialog mezi dvěma aplikacemi. Zajišťuje zahájení, průběh a ukončení sezení, a v případě přerušení umožňuje obnovení od posledního checkpointu (nikoli od začátku). V praxi tuto funkci přebírá buď samotný aplikační protokol (HTTP cookies, SSH session), nebo TLS.

**L6 — Prezentační vrstva** se stará o **formát a kódování dat** — aby obě strany rozuměly přenášeným datům stejně. Zajišťuje: kódování znakových sad (UTF-8), serializaci dat (JSON, XML), kompresi a šifrování. V praxi ji obstarávají knihovny v aplikaci — například TLS (šifrování) nebo mediální kodek (komprese videa) jsou technicky prezentační vrstva, implementovaná jako součást aplikace.

**L7 — Aplikační vrstva** je rozhraní přímo pro uživatelské aplikace. Definuje **aplikační protokoly** — konkrétní pravidla výměny zpráv mezi klientem a serverem. Příklady: HTTP (web), SMTP (email), DNS (překlad jmen), FTP (přenos souborů).

> Proč L5 a L6 v praxi "mizí": ISO/OSI je referenční model — popisuje co by mělo existovat, ne jak to implementovat. TCP/IP model tyto vrstvy sloučil do aplikační, protože reálné protokoly (HTTP, TLS, SSH) jejich funkce řeší samy, bez samostatné vrstvy v síťovém stacku OS.

---

## Extra — hloubkové otázky

### Proč se MAC adresy mění na každém routeru, ale IP ne?

IP adresy jsou **logické** — identifikují zdroj a cíl napříč celým Internetem, nemění se. MAC adresy jsou **fyzické** — platí jen pro jeden hop (jeden L2 segment). Na každém routeru se rámec "rozbalí" (router odstraní L2 hlavičku), router přečte IP, rozhodne se pro next-hop a vytvoří **nový rámec** s novými MAC adresami (své jako zdrojové, next-hop routeru jako cílové).

To platí i pro spojení mezi dvěma routery samotnými — i přímá linka mezi R1 a R2 tvoří svůj vlastní (minimální) L2 segment se dvěma účastníky, takže i tady se používají MAC adresy stejným způsobem jako v běžné LAN.
### Proč je gratuitous ARP nebezpečný?

Gratuitous ARP = uzel broadcastuje vlastní IP↔MAC mapování bez dotazu. Příjemci si aktualizují ARP cache. Útočník to zneužije (**ARP spoofing**) — vyšle falešné ARP odpovědi a přesměruje provoz na sebe (MITM útok). Obrana: dynamická ARP inspekce na switchi.

### Co je MTU a proč na něm záleží?

**MTU (Maximum Transmission Unit)** = maximální velikost dat v jednom rámci/paketu pro danou technologii (Ethernet: 1500 B). Pokud je paket větší, musí se fragmentovat. IPv4 to dělá v routerech, IPv6 posílá zpět ICMP "Packet Too Big" a nechá fragmentaci na zdroji (Path MTU Discovery). Špatně nastavené MTU (nebo blokované ICMP) způsobuje záhadné výpadky spojení.

### Proč má TCP náhodné počáteční sekvenční číslo (ISN)?

Ochrana proti útoku — pokud by ISN bylo předvídatelné, útočník by mohl vložit falešné TCP segmenty do existujícího spojení tím, že uhodne správné sekvenční číslo.

### QUIC — moderní náhrada TCP

**QUIC** běží nad UDP, ale implementuje vlastní spolehlivost + integruje TLS 1.3 přímo (1 RTT handshake místo 2–3 u TCP+TLS). Podporuje více nezávislých streamů (ztráta paketu v jednom streamu neblokuje ostatní), a přežije změnu IP adresy (Connection ID). Používá HTTP/3.

### Spanning Tree Protocol (STP)

Switch se naučí MAC adresy pasivně (Backward Learning). Problém: sítě s cykly způsobí broadcast storm. **STP** zvolí kořenový switch, vypočítá kostru z **nejkratších cest ke kořeni** (není to minimální kostra jako u Kruskala) a deaktivuje redundantní porty → acyklická topologie. Aktivní porty tvoří strom.

### BGP — směrování mezi autonomními systémy

Internet se skládá z **autonomních systémů (AS)** — sítí pod správou jednoho operátora. Uvnitř AS se používá OSPF/RIP. Mezi AS se používá **BGP (Border Gateway Protocol)** — Path Vector protokol, šíří celé cesty (sekvence AS čísel), směruje podle politik (ne jen nejkratší cesta).

