Az Iskolacsengő egy elsősorban Raspberry Pi-re tervezett Python program, mely az iskolai hangrendszerre kötve dallamcsengőként funkcionál. Könnyen kezelhető a webes felületről, ahol csengetési rendeket hozhatunk létre, azokat beállíthatjuk napokra, csengetési renden kívüli bejátszásokat adhatunk meg, felhasználókat hozhatunk létre és még sok mást is csinálhatunk.

# Telepítés
A program Raspberry Pi-re van tervezve, de megfelelő körülmények között más rendszeren is futtatható!

1. Klónozzuk ezt a repository-t!
2. Nyissuk meg a mappát a terminálban és adjuk ki a `sudo ./install.sh` parancsot! Ehhez előfordulhat, hogy meg kell adni a Raspberry Pi OS telepítésekor megadott jelszavunkat.
3. Ezután ha minden sikerült már fut is a program, melyet az 5000-es porton érhetünk el (ezt elérhetjük más eszközről is, ehhez írjuk be a böngészőbe a Raspberry Pi IP címét, vagy a korábban beállított hostname-et és a végére írjuk oda: *:5000*. Az alap *felhasználónév* és *jelszó* az **admin**. Meg is nézhetjük a program státuszát ha terminálba begépeljük a következőt: `sudo systemctl status iskolacsengo.service`.
4. A program leállításhoz adjuk ki a `sudo systemctl stop iskolacsengo.service` parancsot!

# Frissítés
A program egyelőre nem támogatja az automatikus frissítéseket. Frissítés előtt győződjünk meg arról, hogy az adatbázis szerkezete nem változott, ellenkező esetben eszközöljük a változtatásokat! Csengetés közben ne frissítsünk.
Ha mindezeket ellenőriztük, akkor adjuk ki a `git pull` parancsot!
Ha mindent beállítottunk, akkor mehet a `sudo systemctl restart iskolacsengo.service` parancs, ami újraindítja a programot, így az új verzió indul el.