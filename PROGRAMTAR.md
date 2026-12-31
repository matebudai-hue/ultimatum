# Programtár – nyilvántartás

Ellenőrzés: 2026. november 10. Fiók: `matebudai-hue`.

Közös indítóoldal: https://matebudai-hue.github.io/ultimatum/kozpont/

## Használati rend

A központban a tréningprogramok, a személyes játékok, a fejlesztési változatok és a korábbi oldalak külön jelennek meg. A régi változatok megmaradnak; a központ nem töröl adatot és nem írja át a programok belépőcímeit. A Mátrának két aktív felülete van: az alapjáték és annak azonos sandboxmásolata. A régi változatok a repók archív mentési ágaiban maradnak.

## Fő programok

| Név | Repó és hely | Indítás |
|---|---|---|
| Halastó – eredeti | `halasto`, `main`, `halasto-2/` | https://matebudai-hue.github.io/halasto/ |
| Kreditjáték | `ultimatum`, `main`, forrás `app/`, build `dashboard/` | https://matebudai-hue.github.io/ultimatum/dashboard/ |
| Explorer / Kikötő | `explorer-kikoto`, `main`, `index.html` | https://matebudai-hue.github.io/explorer-kikoto/ |
| Chicken Run | `chickenrun`, `main`, `docs/` | https://matebudai-hue.github.io/chickenrun/ |
| Nagy X/Y | `chickenrun`, `main`, `docs/xy/` | https://matebudai-hue.github.io/chickenrun/xy/ |
| Halastó 2 – A két part | `halasto`, `halasto-3` | https://matebudai-hue.github.io/halasto/halasto-3/ket-part/ |
| Toyota megfigyelés és minősítés | `minosito`, `main` | https://matebudai-hue.github.io/minosito/ |
| Jégtörő | `kivagyok`, `main`, `dist/` | https://matebudai-hue.github.io/kivagyok/ |
| Omotenashi | `ultimatum`, `main`, `omotenashi/` | https://matebudai-hue.github.io/ultimatum/omotenashi/ |
| Mátra – alapjáték | `matra-hardtrail`, `main`, `matra-v11.html` | https://matebudai-hue.github.io/matra-hardtrail/ |
| Skorpió | `skorpio`, `main` | https://matebudai-hue.github.io/skorpio/ |
| Kávézószimulátor | `kaveszimulator` | https://matebudai-hue.github.io/kaveszimulator/ |
| Alapítók | `founders`, `main`, `docs/` | https://matebudai-hue.github.io/founders/?tr |
| Matek-sziget | `ultimatum`, `main`, `matek/` | https://matebudai-hue.github.io/ultimatum/matek/ |
| Autós Bajnokok Ligája | `ultimatum`, `autos-bajnokok-ligaja` ág, `games/autos-bajnokok-ligaja/` | https://autos-bajnokok-ligaja.mbudai.chatgpt.site |

Az Autós BL külön tárhelyen, a dokumentáció szerint tulajdonosi hozzáféréssel fut. A linkjegyzék nem változtatja meg az oldal közönségét.

## Fejlesztés, technikai címek

A korábbi Explorer felületek továbbra is elérhetők: [eredeti Kikötő](https://matebudai-hue.github.io/ultimatum/explorer/) és [átvett gyakorlófelület](https://matebudai-hue.github.io/explorer-kikoto/explorer/).

| Név | Forrás / szerep | Cím |
|---|---|---|
| Halastó 2 – korábbi fejlesztési felület | `halasto` repó, `halasto-3` ág, `halasto-3/` | https://matebudai-hue.github.io/halasto/halasto-3/ |
| Halastó sandbox | `halasto` repó, `halasto-sandbox` ág, `halasto-2/` | https://matebudai-hue.github.io/halasto/sandbox/ |
| Mátra sandbox | `matra_sandbox`, `main`, az alapjáték azonos v11-es kódja | https://matebudai-hue.github.io/matra_sandbox/ |
| Eredeti Halastó alternatív címe | Ugyanaz a publikált eredeti program | https://matebudai-hue.github.io/halasto/halasto-2/ |
| Régi Halastó sandbox | Átirányító a jelenlegi sandboxhoz | https://matebudai-hue.github.io/halasto-sandbox/ |
| Halastó RC | Kivezetett kiadási környezet, teljes Drive-archívummal | https://drive.google.com/file/d/16GrOl9LIA6fZm1i5gB67kdHzuhgGbPhE/view?usp=drivesdk |

## Közvetlen segédoldalak

- Kávézószimulátor, szobakód nélküli közvetlen játék: https://matebudai-hue.github.io/ultimatum/kozpont/kavejatek.html

- Toyota megfigyelés és minősítés, admin: https://matebudai-hue.github.io/minosito/#admin
- Omotenashi-kvíz: https://matebudai-hue.github.io/ultimatum/omotenashi/kviz.html
- Ichigo Ichie: https://matebudai-hue.github.io/ultimatum/omotenashi/ichigo-ichie.html
- Andon: https://matebudai-hue.github.io/ultimatum/omotenashi/andon.html
- Sztenderdizálás: https://matebudai-hue.github.io/ultimatum/omotenashi/sztenderdizalas.html

## Mi nem külön program?

A Kreditjáték négy játéka egy alkalmazásban fut. A dashboard a forrásból épülő kimenet. Az Omotenashi tananyagoldalai egy képzési csomag részei. A régi Mátra-változatok és a Halastó kiadási környezetei nem új önálló termékek. Az eredeti és az utód Halastó neve a technikai útvonalaktól eltér: ezeket nem szabad automatikusan átnevezni.

## Leltár és ellenőrzési határ

A központ felvétele előtti leltár 7 saját repót, a főágakon összesen 358 fájlt és 46 HTML-fájlt talált. Ezek pillanatfelvételi adatok, nem automatikus számlálók; az új Programtár fájljai növelik őket. Több ág biztonsági mentés vagy ugyanannak a programnak a kísérlete. A Mélyvíznek még nincs itt implementációja.

A fájlok megléte és az utolsó sikeres közzététel nem jelent teljes működési tesztet. Új linknél ellenőrizd a forrásfájlt és a publikálási útvonalat; hibás közzétételt ne jelölj működő alkalmazásnak.

## Következő rendezési szabályok

1. Új program kapjon egyértelmű nevet, forráshelyet és kanonikus indítócímet ebben a nyilvántartásban.
2. Az éles alkalmazás, sandbox, RC és archívum szerepe legyen egyértelmű; az elnevezés önmagában nem bizonyít státuszt.
3. Régi ágakat és fájlokat tömegesen ne töröljünk leltár és szükség esetén mentés nélkül. A jelen rendezés linkeket és dokumentációt rendszerez.
4. A Halastó `AGENTS.md` védelmi szabályai érvényesek; az eredeti játékhoz ez a rendezés nem nyúl.
5. A központ, a nyilvántartás és a repók README-je ugyanarra az aktuális indítócímre mutasson.

## Mátra rendezése – 2026. október 25.

Az alapjáték és a sandbox játékprogramja azonos. Az alapjáték a korábbi mentési kulcsát használja; a sandboxnak külön mentési kulcsa van. A külön vezetői változat, régi kísérletek és segédoldalak kikerültek az aktív programjegyzékből. Korábbi HTML-címeik az adott környezet jelenlegi alapjátékára irányítanak.

A teljes korábbi forrás megőrzése:
- https://drive.google.com/file/d/1rd4Zc_KQIwmWGAKdJdDmQVabWqsRAwSr/view?usp=drivesdk
- https://drive.google.com/file/d/1T8PZtUFrURtR4ua9qN_3Bi0EBYJn5GbL/view?usp=drivesdk

A két környezet a rendezéskor azonos; későbbi sandboxfejlesztések szándékosan eltérhetnek, az élesítés külön lépés.

## Teljes GitHub-archívum – 2026. október 25.

Mind a hét repó összes elérhető ága, címkéje és Git-előzménye önállóan visszaállítható bundle-mentésbe került. A Drive-ról visszaolvasott archívumok SHA-256 ellenőrzése és a Git-visszaállítási próba sikeres.

Archívum: https://drive.google.com/drive/folders/1JT6XF0LKd30JMDmuLTwrpy1JgBcVQ466

A régi ágakat innen lehet visszaállítani. Az élő programágak, a Halastó védett eredeti mentési pontja és a nyitott pull requestek forráságai megmaradnak. A régi Halastó sandbox-repó csak átirányítást tart fenn, az RC kiadási automatizmus megszűnt.
