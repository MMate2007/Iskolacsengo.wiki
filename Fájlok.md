A webes felületről könnyen kezelhetjük a fájlokat.

**Vigyázat! Ha az operációs rendszer fájlkezelőjéből töröljük a fájlokat, és nem a webes felületről, akkor az hibát okozhat! Ezért mindig a webes felületről töröljük a fájlokat! (Így törlődnek mind az adatbázisból, mind a fájlrendszerből.)**

# Fájlok feltöltése

**Támogatott fájlformátumok: wav, MP3, ogg**

Fájlokat egyszerűen feltölthetünk. Kattintsunk a *Fájlok feltöltése* gombra! A megjelenő oldalon töltsük fel a fájlokat. Egyszerre akár többet is feltölthetünk, de ügyeljünk arra, hogy egyszerre csak csengőhangokat, vagy zenéket, vagy egyéb fájlokat tudunk feltölteni, kombinálni nem tudjuk a típusokat!
A legördülő menüből válasszuk ki a fájl(ok) típusát!
Feltöltést követően, ha a rendszer meg tudja nyitni a fájlt, akkor automatikusan felismeri a hosszát. Ha nem tudja megnyitni, akkor hibaüzenettel szembesülünk.


# Hangmanipuláció
Lehetőségünk van a webes felületről néhány alapszintű audiomanipulációs folyamatot elvégezni. **Ezek hosszabb fájlok esetén akár perceket is igénybe vehetnek!** Ilyenkor úgy tűnhet, mintha nem töltődne be a weboldal, lefagyott volna a böngésző. Ez teljesen normális, ekkor dolgozik a készülék. Amint elkészül választ küld a böngészőnek.

## Normalizálás
A normalizálás gombot megnyomva a szoftver automatikusan fölhangosítja a hangot a lehető leghangosabbra és menti a módosításokat. Megkeresi a leghangosabb pontot a hangfájlban és azt -0,1 dB-re hangosítja fel. **Kompresszálást nem végez!**

## Monósítás
Erre akkor lehet szükségünk ha biztosra akarunk menni, hogy az iskolai hangrendszerben egy fájlnak mind a bal, mind a jobb oldala szól.

A gombot megnyomva ha egy fájlban két hangcsatorna – bal és jobb - érhető el, akkor a kettőt kombinálja és egy csatornájúvá (monósítás) alakítja át a fájlt.

# Lejátszás

Az adott fájl mellett a *Lejátszás* gombra kattintva a fájl lejátszása azonnal elindul az eszközre kötött hangrendszeren. Ez nem befolyásolja a csengetéseket és egyéb programokat.

## Lejátszás leállítása

Ha le szeretnénk állítani a lejátszást, akkor kattintsunk az oldal tetején található *Lejátszás leállítása* gombra!

# Törlés
A törlés gombra kattintva törlődik a fájl az adatbázisból és a fájlrendszerből is, így nem foglalja tovább a helyet a háttértáron.

**Figyelem! Törölni csak böngészőből töröljünk, fájlkezelőből ne, mert akkor az adatbázisban még bent marad a fájl és így hibát okozhat a programban!**