# Átszállás — BKK Viszonylatbejáró (BKK Maraton)

Az **Átszállás** egy kifejezetten arra tervezett webalkalmazás, hogy segítsen végigutazni **Budapest összes BKK-viszonylatán (kezdő- és végállomás között)** a lehető legrövidebb idő alatt.

Nem hagyományos utazástervezőről van szó: a cél nem az, hogy minél gyorsabban eljuss A-ból B-be, hanem az, hogy egy adott **X perces időkereten belül** (például munkából hazafelé 2 óra alatt) **minél több, még nem teljesített viszonylatot tudj teljes egészében kipipálni**, és közben biztonságosan meg is érkezz a célállomásodra.

---

## Mire való az alkalmazás? (Vízió)

* **Maximális viszonylatszám adott idő alatt:** Megadod, honnan indulsz, hova szeretnél megérkezni, és mennyi időd van rá (pl. 120 perc). Az algoritmus olyan útvonalat keres, amely a legtöbb új járatot érinti **végállomástól végállomásig**, majd a maradék időben részszakaszokkal eljuttat a célodhoz.
* **Haladáskövetés:** Nyomon követheted, melyik buszon, villamoson, trolin vagy metrón utaztál már végig (elég egy irányt teljesíteni a pipához), és kizárhatod a már meglévő, az éjszakai vagy a szezonális járatokat.
* **Normál útvonalkereső (ellenőrzési célból):** Az alkalmazásban megtalálható egy hagyományos, leggyorsabb A→B eljutást kereső mód is — ennek elsődleges szerepe az, hogy gyorsan ellenőrizni tudd a GTFS-adatok és a térképes útvonalszámítás pontosságát.

---

## Főbb funkciók

1. **Kétfázisú maraton-tervező:**
   * **1. fázis (Gráfkereső):** A beállított gyaloglási sugáron (pl. max. 15 perc séta) belül felépíti a viszonylatok hálózatát, és megkeresi azt a láncot, amellyel a legtöbb teljes vonal bejárható az időkereten belül. Valós idejű folyamatjelzővel és leállítási lehetőséggel működik.
   * **2. fázis (Időterv ellenőrzése):** A kész útvonaltervre külön gombnyomással lekéri a tényleges GTFS-menetrendet, kiszámítja a pontos indulásokat és az átszállási várakozási időket.
   * **Alternatív útvonalak:** Egy kattintással új útvonalvariáns kérhető ugyanarra az időkeretre.
2. **Viszonylatlista és szűrés:**
   * Keresés járatszám, név vagy megálló alapján, szűrés járműtípusra és státuszra (hátralévő, teljesített, tiltólistás).
   * Egyedi tiltólista, dátumozás és megjegyzések minden viszonylathoz.
   * Szigorú mód (csak még nem teljesített járatok használata) és külön kapcsolók az éjszakai (900–999) vagy ünnepi/különjáratokhoz.
3. **Interaktív térkép és manuális vonalpakoló:**
   * A megtervezett lánc szakaszainak színkódolt megjelenítése felszállási, leszállási és gyalogos szakaszokkal.
   * Akár 10 tetszőleges viszonylat egyidejű felrakása a térképre az átszállási pontok és a köztük lévő sétatávolságok vizuális ellenőrzéséhez.
   * Indulási/érkezési pont kijelölése térképen vagy GPS-szel, valamint távolság- és sétaidőmérő eszköz.
4. **Adatkezelés és mentés:**
   * Automatikus helyi mentés (`IndexedDB` + `localStorage`), valamint JSON export/import és szöveges mentéskód.

---

## Hogyan működik a háttérben? (Technikai megvalósítás)

A projekt egyetlen, külső szerveroldali backend nélkül futó HTML-alkalmazásként működik. Mivel a teljes budapesti GTFS-adatbázis (`shapes.txt`, `stop_times.txt`) több száz megabájt méretű, az alkalmazás **szeletelt (HTTP Range / streaming) betöltést** alkalmaz:

* A kisebb törzsadatok (`routes.txt`, `stops.txt`, `calendar.txt`, `trips.txt`) automatikusan betöltődnek a repository `Data/` mappájából.
* A nagyméretű útvonalgeometriák és menetrendek csak akkor és csak azokra a viszonylatokra töltődnek le 4 MB-os darabokban a GitHub Release-ből, amelyeket a kereső éppen vizsgál, majd helyben gyorsítótárazódnak.