A bejelentkezés oldal egyben a főoldal is. Amikor a felhasználó ellátogat az oldalra be kell jelentkezni, vagy regisztrálnia kell. Minden feljegyzés felhasználóhoz kötött. 

## Az oldal tartalma, működése

Az oldalon található 2 input, 1 bejelentkezés gomb, illetve egy link, amely a regisztrációs oldalra irányít át. Miután a mezőket kitöltöttük, entert nyomhatunk vagy rákattinthatunk a gombra. Ezután a `login()` függvény lekéri a 2 input tartalmát és küld egy post kérést a backendnek, amely a `https://api.fightman01bot.hu:5849` címen található. A `/login` végpontra megy a kérés, a body tartalma a felhasználónév és a jelszó. <br>
Ha sikeres (200) válasz érkezik, akkor a frontend eltárolja a visszakapott jwt tokent a sütik között és átirányítja a felhasználót. A továbbiakban ezt a tokent fogja használni azonosításra. <br>
Ha egyéb státusz kódot kap vissza, akkor hibaüzenetet dob a felhasználónak. 