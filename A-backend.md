## A webes keretrendszerről

A keretrendszer a `quart` nevű könyvtár, ami egy `flask` újragondolás. A flask funkcióit `async` módon valósítja meg, ami lehetővé teszi, hogy azonos időben, párhuzamosan több műveletet hajtson végre, így hatékonyabb.

## Adatbázis kezelése

Az adatbázis kezelése az `asyncpg` könyvtárral történik. PostgreSQL-t tud kezelni, `async` módon.

## Bejelentkezés megvalósítása

A bejelentkezés `jwt` tokennel van megvalósítva. Feloldva a rövidítés: **JSON Web Token**<br>
A sikeres authentikáció után egy JSON adatot kódol egy megadott algoritmussal, illetve titokkal. Ezt a titkosított stringet küldi vissza a frontendnek. <br>
A frontend minden kéréskor ezt az `Authentication` fejlécben elküldi, így lehet azonosítani a felhasználót.

## dotenv

Mivel a kód open-source, így a kritikus adatokat nem írom a fájlba. Ehelyett egy `.env` fájlba tárolom a szerveren. A `python-dotenv` könyvtár segítségével ezt a környezeti változókba be tudom tölteni és elérni őket. Mivel a fájl szerepel a `.gitignore` fájlban, így a git nem fogja ezt ide feltölteni.