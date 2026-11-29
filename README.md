
# 🚇 Átszállás – BKK Challenge

> **Modern, gyors és telefonra telepíthető (PWA) menetrendi és átszállástervező alkalmazás a budapesti közösségi közlekedéshez.**

---

## 📖 Mi ez a projekt?

Az **Átszállás** (BKK Challenge) egy webes alapú közlekedési segédalkalmazás, amely a Budapesti Közlekedési Központ (BKK) hivatalos, nyílt **GTFS** menetrendi adatbázisára épül. 

A projekt célja, hogy egy letisztult, reszponzív és natív mobilalkalmazás-élményt nyújtó felületen segítse a budapesti utazóközönséget az átszállások és menetrendek átlátható kezelésében – akár offline környezetben is.

---

## 🎯 A projekt főbb céljai

1. **Natív mobilélmény (PWA):** A webalkalmazás telepíthető legyen Android és iOS eszközökre egyaránt, saját ikonnal és teljes képernyős megjelenéssel.
2. **Offline működés:** A menetrendi adatok és az alkalmazás alapjai gyorsítótárazva legyenek, így internetkapcsolat nélkül (például a metróban) is használható maradjon.
3. **Automatizált adatfrissítés:** A BKK által publikált GTFS adatcsomagok automatikus, háttérben történő letöltése és feldolgozása, felhasználói beavatkozás nélkül.
4. **Gyors és pontos útvonal-/átszállástervezés:** Minimalista, felesleges sallangoktól mentes felület, amely a lényegre fókuszál.

---

## 🚦 Hol tartunk jelenleg? (Projekt státusz)

A fejlesztés jelenleg az **1. fázis (PWA alapok)** lezárásánál tart. Az alkalmazás működőképes, telepíthető, de a menetrendi adatok betöltése még manuálisan történik.

### ✅ Ami már elkészült:
* **PWA integráció:** Teljes értékű `manifest.json` konfiguráció Android és iOS telepítési metaadatokkal.
* **Alkalmazásikonok:** Egyedi `192×192` és `512×512` pixeles ikonok a kezdőképernyőre helyezéshez.
* **Service Worker:** Az alkalmazásváz (App Shell) gyorsítótárazása a gyors betöltés érdekében.
* **Telepítés támogatása:** Beépített telepítés gomb, amennyiben a böngésző támogatja a PWA telepítést.
* **Offline indíthatóság:** Az első sikeres online betöltés után az alkalmazás felülete internet nélkül is megnyitható.

### 🚧 Folyamatban / Következő lépések (2. fázis):
* **Automatikus GTFS-adatfrissítő szolgáltatás:** Egy háttérfolyamat (backend/worker) kialakítása, amely figyeli és automatikusan letölti a legfrissebb BKK menetrendeket.
* **Kézi fájlbetöltés kiváltása:** A jelenlegi manuális GTFS-fájl feltöltési folyamat lecserélése az automatikus adatforrásra.
* **UI/UX finomhangolás:** Az átszállási idők és járatinformációk még átláthatóbb megjelenítése.

---

## 💻 Helyi futtatás és tesztelés

Mivel a Progresszív Webalkalmazások (PWA) biztonsági okokból (Service Worker) **kizárólag `HTTPS` protokollon vagy `localhost`-on** működnek teljes értékűen, a fájlok közvetlen (`file://`) megnyitása nem támogatott.

A helyi kipróbáláshoz indíts el egy egyszerű webszervert a projekt mappájában:

```bash
# Python 3 használatával:
python -m http.server 8080
```

Ezután nyisd meg a böngésződben a következő címet:
👉 `http://localhost:8080`

> **Tipp mobiltelefonos teszteléshez:** Ahhoz, hogy a telefonodra is telepíteni tudd az alkalmazást, a projektet egy `HTTPS`-t támogató tárhelyre (pl. GitHub Pages, Vercel, Netlify) kell feltölteni.

---

## 📊 Adatforrás és licenc

Az alkalmazásban használt menetrendi adatok hivatalos forrása:
* **Szolgáltató:** Budapesti Közlekedési Központ (BKK Zrt.)
* **Adatformátum:** GTFS (General Transit Feed Specification)
* **Licenc:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.hu)
* **Elérhetőség:** [BKK GTFS menetrendi adatok programozóknak](https://bkk.hu/bkk-partnerek/egyeb/gtfs-menetrendi-adatok-programozoknak/)
