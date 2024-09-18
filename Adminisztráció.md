A főoldalon, azaz az *Adminisztráció* oldalon, ami belépés után jelenik meg, alap beállításokat módosíthatunk.

# Újratöltés
Az *Újratöltés* gombbal a mai programot újra betölthetjük a memóriába. Erre akkor lehet szükség, ha módosítottuk a mai csengetési rendet, más csengetési rendet állítottunk be a mai napra, csengetési renden kívüli bejátszást adtunk hozzá a mai napra, vagy egyedi csendhangokat adtunk meg a mai napra.

# Újraindítás és leállítás
Ezekkel a gombokkal újraindíthatjuk vagy leállíthatjuk az eszközt.
Leállításkor, ha Raspberry Pi-t használunk, villog egy zöld LED, ha ez befejeződött, akkor áramtalaníthatjuk biztonságosan a készüléket.

# Csengetés letiltása és csengetési renden kívüli bejátszások letiltása
Ezekkel a gombokkal ideiglenesen letilthatjuk a csengetéseket és a csengetési rendeken kívüli bejátszásokat. Nem törlődnek az adatbázisból az események, csak nem kerülnek végrehajtásra.
A *Csengetés letiltása* gombbal letilthatjuk mind a dallamcsengetést, mind a fizikai csengetést.
Ha csengetés, vagy bejátszás közben nyomjuk meg az adott gombot, akkor az esemény leáll, kivétel a fizikai csengetés.
Ha újra végre szeretnénk hajtani az adott eseményt, és még az esemény percében vagyunk, akkor az engedélyezés után az *Újratöltés* gombbal újra végrehajtathatjuk az eseményt.

# Bemondás
Erre a gombra kattintva közleményeket játszhatunk be.
A gombra klikkelve egy új oldalra kerülünk. Itt a *Fájl kiválasztása* vagy *Tallózás* gombra kattintva, ha mobil böngészőből használjuk az oldalt és az adott böngésző támogatja a funkciót (Chrome és Firefox támogatja), akkor megnyílik telefonunk hangrögzítője, melyjel felvehetjük a bemondani kívánt közleményt. Ha elégedettek vagyunk, kattintsunk a *Kész* gombra, majd a *Bemondás* gombra. Ekkor feltöltésre kerül az eszközre a hangfájl, a lehető legnagyobb hangerőre felhangosodik (normalizálás) és lejátszásra kerül. Utána törlődik az eszközről a fájl.
Asztali böngészőből használva a *Fájl kiválasztása* gombra kattintva kiválaszthatjuk a lejátszandó fájlt.

# Hangerő
Ezzel a csúszkával a rendszer hangerejét állíthatjuk.

# Mai program
A táblázatban láthatjuk, hogy mikor mi fog lejátszódni. Ha szeretnénk, hogy valami előbb szólaljon meg, akkor a *Lejátszás most* gombra kattintva elindul a lejátszása és törlődik a mai programból, így később már nem szólal meg.
A törlés gombra kattintva törölhetjük az adott eseményt a mai programból.
Ha valamit elrontottunk és vissza szeretnénk állítani, akkor az *Újratöltés* gombra kattintva újra be tudjuk tölteni az adatbázisból az eseményeket.