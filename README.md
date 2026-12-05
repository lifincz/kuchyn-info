# kuchyn-info – počasí, zprávy a svátek na kuchyňských skříňkách

Statická stránka pro GitHub Pages, stejný princip jako [kuchyn](https://github.com/lifincz/kuchyn)
(promítání receptů): stránka je celá černá a obsah kreslí jen do čtyřúhelníků zarovnaných na dvířka
(corner-pin přes CSS `matrix3d`). Na Xiaomi TV Sticku ji zobrazuje samostatná aplikace **Kuchyň info**.

| Oblast (výchozí) | Obsah |
|---|---|
| dvířko 1 – `svatek` | den, datum, hodiny, kdo má svátek (a zítra), státní svátek |
| dvířko 2 – `pocasi` | aktuální počasí, dnešek, další hodiny, 3 dny dopředu |
| dvířka 3 + 4 – `zpravy` | nejnovější titulky; tečou z 3 do 4, strany se samy střídají |
| oblast 5 – `napis` | nápis z `config.json` (Bětka a Vojta), pod dvířkem 3; do už uložené kalibrace se doplní sám |
| `kocka` (přerušovaný rámeček) | nic nekreslí – její 4 rohy jsou místa, kde sedí kočka |

Šedobílá kočka sedí v jednom rohu, dýchá, mrká a vrtí ocasem, a zhruba jednou za minutu přeběhne cvalem do jiného rohu.
Kreslí se po snímcích (trup, nohy s kolenem, ocas, hlava); fáze nohou se posouvá podle uražené vzdálenosti, takže tlapky neklouzou.

## Zdroje dat (vše bez klíčů, načítá přímo stránka)

- počasí: [Open-Meteo](https://open-meteo.com/) (každých 15 min),
- zprávy: RSS iRozhlasu (každých 10 min),
- svátky: vestavěný kalendář jmen + [svatkyapi.cz](https://svatkyapi.cz/) (1× denně), státní svátky vč. Velikonoc se počítají.

Poslední data se drží v `localStorage`, takže bez sítě zůstane zobrazený poslední stav.

## Nastavení – `config.json`

```jsonc
{
  "misto": { "nazev": "Benešov", "lat": 49.7816, "lon": 14.6869 },  // místo pro počasí
  "zpravy": {
    "rss": ["https://www.irozhlas.cz/rss/irozhlas"],  // RSS musí povolovat CORS (iRozhlas, iDNES ano)
    "pocet": 12,             // kolik titulků celkem
    "strankaSekund": 20      // jak často se střídají strany zpráv
  },
  "kocka": { "minMinut": 0.75, "maxMinut": 1.25, "velikost": 170, "rychlost": 860 },  // interval v minutách, velikost v px plochy, max. rychlost px/s
  "napis": "Bětka a Vojta"   // text v oblasti s nápisem
}
```

Změnu commitni a pushni do `main`; stránka si config stáhne do 30 minut (nebo hned po krátkém OK).

## Ovládání (ovladač)

- **Krátké OK** = hned obnovit data a pustit kočku.
- **← / →** = předchozí / další strana zpráv.
- **Back** = zavřít aplikaci.

## Kalibrace

- **Dlouhé OK** (podržet ~1 s) = zapnout / vypnout kalibraci.
- **Šipky** = posun aktivního rohu o 5 px (při podržení zrychluje až na 40 px).
- **OK** = další roh (1 levý horní → 2 pravý horní → 3 pravý dolní → 4 levý dolní) → další oblast.
  U oblasti „rohy pro kočku“ kočka hned sedí v upravovaném rohu.
- **Back** = předchozí roh; z prvního rohu první oblasti kalibraci ukončí.
- Po poslední oblasti je **nabídka** (▲▼ výběr, ◀▶ změna, OK potvrdit): přidat oblast zvoleného typu,
  odebrat poslední oblast, velikost písma, **jas oblasti** (lokální stmívání), výchozí rozložení (potvrzuje se 2×), hotovo.
- **Jas oblasti:** v nabídce na řádku „☀ Jas – oblast“ vyber šipkami ◀▶ oblast (zvýrazní se žlutě),
  na řádku „☀ Jas“ ji ztlum po 5 % (10–100 %). Hodí se na dvířka blíž projektoru, která svítí víc.
  Pro oblast „rohy pro kočku“ se ztlumí kočka.
- Vše se ukládá do `localStorage` WebView na sticku (souřadnice v ploše 1920×1080).

Na notebooku: Enter = OK, Esc/Backspace = Back.
