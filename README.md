# Átszállás – PWA első fejlesztési lépés

Ez a csomag a meglévő Átszállás HTML alkalmazás első PWA-változata.

## Mi került bele?
- PWA manifest és Android/iOS telepítési metaadatok
- 192×192 és 512×512 alkalmazásikon
- Service worker az alkalmazásváz gyorsítótárazásához
- Telepítés gomb, ha a böngésző felajánlja a telepítést
- Offline indítás támogatása az első sikeres online betöltés után

## Fontos
A PWA csak HTTPS-en vagy localhoston működik teljes értékűen. A `file://` módban megnyitott HTML-ből nem telepíthető PWA.

Ez az első lépés még nem szünteti meg a GTFS-fájlok kézi betöltését. A következő fejlesztési fázis egy automatikus GTFS-adatfrissítő szolgáltatás és az alkalmazásban lévő GTFS-betöltési folyamat kiváltása.

## Helyi teszt
A mappában indítható például egy egyszerű helyi webszerverrel:

```bash
python -m http.server 8080
```

Majd böngészőben: http://localhost:8080

A telefonos telepítéshez a mappát HTTPS-es tárhelyre kell feltölteni.

## Adatforrás
A menetrendi adatok forrása: BKK Zrt. – GTFS, CC BY 4.0.
https://bkk.hu/bkk-partnerek/egyeb/gtfs-menetrendi-adatok-programozoknak/
