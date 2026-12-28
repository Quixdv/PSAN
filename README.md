# psan.network

> Open-source alternativní síť pro PlayStation 4 (jailbroken konzole), nahrazující vestavěné PSN funkce (sign-in, profily, friends, aktivity) vlastním backendem. Herní servery třetích stran (GTA Online apod.) jsou plánované jako budoucí rozšíření, nejsou součástí MVP.

**Status:** 🧪 Rané stádium / proof-of-concept
**Firmware cíl:** primárně 13.52, postupně rozšíření na 9.00 / 5.05
**Inspirace:** [RPCN](https://github.com/RPCS3/rpcn) (RPCS3), [Pretendo Network](https://pretendo.network/) (Nintendo)

---

## Obsah

1. [Přehled projektu](#přehled-projektu)
2. [Architektura](#architektura)
3. [Struktura repozitáře](#struktura-repozitáře)
4. [Komponenta: Konzole (GoldHEN plugin)](#komponenta-konzole-goldhen-plugin)
5. [Komponenta: Backend API](#komponenta-backend-api)
6. [Komponenta: Web frontend](#komponenta-web-frontend)
7. [Klíčové technické výzvy](#klíčové-technické-výzvy)
8. [Fáze vývoje / roadmapa](#fáze-vývoje--roadmapa)
9. [Tech stack](#tech-stack)
10. [Právní a etické poznámky](#právní-a-etické-poznámky)
11. [Jak přispět](#jak-přispět)
12. [Otevřené otázky / TODO](#otevřené-otázky--todo)

---

## Přehled projektu

Cílem `psan.network` je poskytnout **vlastní, komunitně provozovanou alternativu k Sony PlayStation Network** pro uživatele s jailbroken PS4 konzolemi. Místo připojení k oficiálním Sony serverům (`*.np.playstation.net`, `*.sonyentertainmentnetwork.com` atd.) se systém přesměruje na vlastní API, které emuluje chování PSN natolik, aby vestavěné funkce konzole (Account Management, What's New, Friends) fungovaly i bez originálního Sony backendu.

**Co projekt JE:**
- Náhrada core PSN služeb pro homebrew a jailbreak komunitu
- Open-source backend + konzolový plugin
- Dlouhodobý, postupně budovaný projekt

**Co projekt (zatím) NENÍ:**
- Nástroj pro piráctví placeného obsahu
- Plná 1:1 náhrada všech PSN funkcí (multiplayer matchmaking třetích her, PS Store nákupy)
- Hotové řešení — jde o aktivní výzkum a vývoj

---

## Architektura

```
┌─────────────────────┐         ┌──────────────────────┐         ┌─────────────────────┐
│   PS4 (jailbroken)   │         │   api.psan.network    │         │   psan.network (web)  │
│                      │         │                        │         │                      │
│  GoldHEN Plugin      │ HTTPS   │  Auth Service          │         │  Registrace účtu     │
│  (psan_core.prx)     │────────▶│  NP Emulation Service  │◀───────▶│  Správa profilu       │
│                      │         │  Database              │         │  (budoucí) Store     │
└─────────────────────┘         └──────────────────────┘         └─────────────────────┘
        │
        │ hookuje
        ▼
┌─────────────────────┐
│ libSceNpManager      │
│ libSceNpAuth         │
│ libSceSsl2           │
│ (systémové moduly)   │
└─────────────────────┘
```

**Datový tok (sign-in):**
1. Uživatel zadá přihlašovací údaje do **nativního** PS4 Account Management UI.
2. Systém se pokusí odeslat request na Sony endpoint → plugin ho zachytí a přesměruje na `api.psan.network/auth/signin`.
3. Backend ověří údaje, vrátí SSO token ve formátu, který systém očekává.
4. Systém pokračuje standardním flow (What's New, Friends, atd.), všechny requesty jdou nadále přes plugin na `api.psan.network`.

---

## Struktura repozitáře

```
psan.network/
├── console/                          # Konzolová strana
│   ├── plugin/                       # GoldHEN plugin (psan_core.prx)
│   │   ├── src/
│   │   │   ├── main.cpp              # Entry point, plugin_load/unload
│   │   │   ├── hooks/
│   │   │   │   ├── np_manager_hook.cpp
│   │   │   │   ├── np_auth_hook.cpp
│   │   │   │   └── ssl_hook.cpp      # TLS/cert handling (viz Klíčové výzvy)
│   │   │   ├── net/
│   │   │   │   └── redirect.cpp      # DNS/host přesměrování
│   │   │   └── config/
│   │   │       └── config_parser.cpp # Čtení uživatelského configu (účet/token)
│   │   ├── CMakeLists.txt
│   │   └── README.md                 # Build instrukce pro plugin
│   ├── research/                     # RE poznámky, Ghidra projekty (NEDISTRIBUOVAT Sony binárky!)
│   │   ├── 13.52/
│   │   │   └── notes.md
│   │   ├── 09.00/
│   │   │   └── notes.md
│   │   └── 05.05/
│   │       └── notes.md
│   └── installer/
│       └── config_template.ini       # Šablona configu pro uživatele
│
├── backend/                          # API server
│   ├── src/
│   │   ├── auth/
│   │   │   ├── routes.ts
│   │   │   ├── signin.controller.ts
│   │   │   ├── np-ticket.controller.ts
│   │   │   └── token.service.ts      # Generování/validace SSO + NP tokenů
│   │   ├── users/
│   │   │   ├── routes.ts
│   │   │   ├── profile.controller.ts
│   │   │   └── friends.controller.ts
│   │   ├── whatsnew/
│   │   │   ├── routes.ts
│   │   │   └── feed.controller.ts
│   │   ├── store/                    # Budoucí rozšíření — zatím prázdná kostra
│   │   │   └── routes.ts
│   │   ├── db/
│   │   │   ├── schema.sql
│   │   │   └── migrations/
│   │   ├── middleware/
│   │   │   └── auth.middleware.ts
│   │   └── index.ts                  # Entry point serveru
│   ├── tests/
│   ├── package.json
│   └── Dockerfile
│
├── web/                               # Frontend (registrace, správa účtu)
│   ├── src/
│   ├── public/
│   └── package.json
│
├── docs/
│   ├── api-spec.md                    # Detailní popis formátu requestů/response
│   ├── np-protocol-notes.md           # Zjištěné poznatky o NP protokolu
│   └── setup-guide.md                 # Návod pro uživatele (instalace pluginu)
│
├── infra/
│   ├── docker-compose.yml
│   └── nginx.conf
│
├── LICENSE
└── README.md                          # Tento soubor
```

---

## Komponenta: Konzole (GoldHEN plugin)

### Co plugin musí dělat

| Funkce | Popis | Obtížnost |
|---|---|---|
| Síťový redirect | Přesměrovat requesty z Sony hostnames na `api.psan.network` | 🟡 Střední |
| TLS handshake handling | Zajistit, že handshake s vlastním serverem projde (viz výzvy níže) | 🔴 Vysoká |
| Hook `libSceNpManager` | Zachytávat volání sign-in, profile fetch, friends sync | 🔴 Vysoká |
| Hook `libSceNpAuth` | Zpracování NP ticketů pro hry | 🔴 Vysoká |
| Token cache | Udržovat lokální session state mezi requesty | 🟢 Nízká |
| Config loading | Načíst uživatelský účet/token z config souboru | 🟢 Nízká |

### Otevřená otázka: systémový shell proces vs herní proces

GoldHEN pluginy primárně cílí procesy her. Account Management UI běží pravděpodobně v **systémovém shell procesu** — je potřeba ověřit/vyzkoumat, zda a jak lze do tohoto procesu na firmware 13.52 hookovat (viz `console/research/13.52/notes.md`).

---

## Komponenta: Backend API

### Endpointy (MVP)

```
POST   /auth/signin              → ověří přihlašovací údaje, vrátí SSO token
POST   /auth/np-ticket           → vygeneruje NP ticket pro danou hru/session
GET    /users/profile/:onlineId  → vrátí profil uživatele (jméno, avatar, atd.)
GET    /users/friends/:onlineId  → vrátí seznam přátel a jejich stav
GET    /whatsnew/feed/:onlineId  → vrátí feed aktivit přátel
```

### Budoucí rozšíření (po MVP)

```
/store/*                         → obchod s custom/homebrew tituly
/presence/*                      → real-time online status
/trophies/*                      → trophy sync
/messages/*                      → zprávy/party chat
/gameservers/*                   → registr custom herních serverů (GTA Online apod.)
```

### Formát response — KRITICKÉ

Každý endpoint musí vracet data **ve formátu, který systém/hra očekává** (binární struktura NP ticketu, JSON schéma profilu atd.). Tohle není standardní REST API design — je to **replikace cizího protokolu**, takže formát není na nás, musí se zjistit reverse engineeringem (viz `docs/np-protocol-notes.md`).

---

## Komponenta: Web frontend

MVP rozsah:
- Registrace účtu (email/heslo nebo online ID)
- Správa profilu (avatar, zobrazované jméno)
- Zobrazení stavu účtu (propojeno s konzolí / nepropojeno)

Budoucí rozsah (zmíněno uživatelem jako "later"):
- Vyhledávání her
- Registrace vlastních herních serverů ke konkrétním titulům (model podobný community server listům)

---

## Klíčové technické výzvy

### 1. TLS / Certificate Pinning

Konzole ověřuje, že server má certifikát podepsaný Sony root CA. Bez úpravy tohoto ověřování **handshake s `api.psan.network` nikdy neprojde** — toto je tvrdá technická bariéra, ne kosmetický detail.

> ⚠️ Implementace tohoto konkrétního bodu (úprava/obejití ověřování kryptografického podpisu v systémových modulech) je mimo rozsah toho, s čím pomáhá AI asistence v tomto repu. Tahle část vyžaduje manuální reverse engineering a čerpá z existujícího homebrew scene research (viz Reference níže).

### 2. Formát NP ticketů a SSO tokenů

Tokeny, které si systém předává, jsou normálně kryptograficky podepsané Sony klíčem. Je potřeba zjistit:
- Přesnou binární/JSON strukturu
- Zda a jak systém ověřuje podpis (a jestli/jak se to ověřování dá obejít — stejná poznámka jako výše)

### 3. Nedostatek veřejné dokumentace pro firmware 13.52

Na rozdíl od 5.05/9.00 (roky výzkumu komunity) je 13.52 nový a userland NP vrstva není zdokumentovaná. Očekávejte **měsíce**, ne týdny, čistého RE výzkumu.

### 4. Systémový proces vs herní proces

Viz sekce výše — není jisté, zda GoldHEN na 13.52 umožňuje hook do shell/systémového procesu, kde běží Account Management UI.

---

## Fáze vývoje / roadmapa

### Fáze 0 — Příprava (týdny)
- [ ] Setup repo struktury, CI, Docker
- [ ] DB schéma (users, sessions, friends)
- [ ] Základní auth endpointy (bez návaznosti na konzoli — čistě REST API s vlastním formátem)

### Fáze 1 — Backend MVP (týdny–měsíc)
- [ ] `/auth/signin` s vlastním tokenem (JWT nebo podobné, zatím ne NP formát)
- [ ] `/users/profile`, `/users/friends` s mock daty
- [ ] Web frontend — registrace a správa účtu

### Fáze 2 — Výzkum konzolové strany (měsíce, paralelně)
- [ ] Dump a analýza `libSceNpManager`/`libSceNpAuth`/`libSceSsl2` pro cílový firmware
- [ ] Zmapování formátu NP ticketů a SSO tokenů
- [ ] Ověření možnosti hooku do systémového shell procesu

### Fáze 3 — Plugin MVP
- [ ] Základní GoldHEN plugin — network redirect (DNS/host úroveň)
- [ ] Hook sign-in flow
- [ ] Propojení s backend `/auth/signin`

### Fáze 4 — Rozšíření funkcí
- [ ] Friends/presence
- [ ] What's New feed
- [ ] Trophies

### Fáze 5 — Budoucí rozšíření (dlouhodobé, "later")
- [ ] Store / vyhledávání her
- [ ] Registr custom herních serverů třetích stran

---

## Tech stack

*(K doplnění — návrh, uprav podle preferencí)*

- **Backend:** Node.js + TypeScript (nebo alternativa dle preference) / PostgreSQL
- **Web:** React / Next.js
- **Plugin:** C++17, PS4 SDK (OpenOrbis), GoldHEN plugin API
- **RE nástroje:** Ghidra, IDA (pokud dostupné), GoldHEN debug/dump funkce
- **Infra:** Docker Compose, nginx reverse proxy, Let's Encrypt / vlastní CA pro TLS

---

## Právní a etické poznámky

- Projekt je zaměřen na **vlastní, komunitně provozovanou síť** pro jailbroken konzole — ne na obcházení ochrany placeného obsahu.
- Branding (`psan.network`) záměrně nepoužívá chráněné názvy/loga Sony.
- Repozitář **nesmí obsahovat** žádné Sony firmware soubory, extrahované binárky, ani jiný copyrightovaný materiál — pouze vlastní poznámky a kód.
- Reverse engineering pro účely interoperability má v řadě jurisdikcí právní ochranu, ale **přesná situace se liší dle země** — doporučeno nechat si poradit, pokud projekt roste.

---

## Jak přispět

1. Fork repozitáře
2. Vyber si issue/fázi z roadmapy výše
3. PR s jasným popisem, čeho se týká (backend/plugin/research/web)
4. RE poznámky (`console/research/`) commitujte jako **vlastní poznámky/nálezy**, nikdy ne extrahované Sony binárky

---

## Otevřené otázky / TODO

- [ ] Jaký formát tokenů použijeme interně, než (pokud vůbec) vyřešíme plnou NP kompatibilitu?
- [ ] Budeme podporovat víc firmware verzí současně, nebo cílit jen 13.52?
- [ ] Jak řešit škálování backendu při růstu komunity?
- [ ] Má smysl paralelně rozjet jednodušší "vlastní UI" variantu (ne nativní Account Management), jako fallback, pokud se hook systémového procesu ukáže jako neproveditelný?

---

## Reference / inspirace

- [RPCN (RPCS3)](https://github.com/RPCS3/rpcn) — alternativní síť pro PS3 emulátor
- [Pretendo Network](https://pretendo.network/) — alternativní síť pro Nintendo konzole
- [GoldHEN](https://github.com/GoldHEN/GoldHEN) — PS4 homebrew enabler
- [ConsoleMods Wiki](https://consolemods.org/) — aktuální stav jailbreak/firmware kompatibility
