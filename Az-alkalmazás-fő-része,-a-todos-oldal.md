Ez az oldal az egész alkalmazást adja meg. Minden műveletet itt lehet végrehajtani.

## Az oldal felépítése, tartalma

Elsősorban található egy fejléc, amely tartalmazza az alkalmazás nevét, a bejelentkezett felhasználó nevét, illetve egy kijelentkezés gombot. <br>
Alatta található egy input, amely egyben egy kereső is. Ez gépelés közben szűri a listát, de ha gépelés után entert nyomunk, vagy a `+` gombra kattintunk, létre is hozhatunk egy új feljegyzést. <br>
Ezalatt találhatóak a "fülek", amelyek egy előre beállított szűrő alapján tudják a lista elemeit kiszűrni. Ezek az alábbiak: összes, kész, aktív, közelgő illetve címke alapján. Utóbbi esetében először egy felugró ablakban meg kell adnunk a kívánt címkéket. <br>
A fülek alatt található meg egy panel, benne a feljegyzésekkel és az akciógombokkal.

## A kijelentkezés gombról

A gomb meghívja a `logout()` eljárást, amely törli a sütik közül a tokent és átirányítja a felhasználót a bejelentkezés oldalra.

## A keresőről

A kereső inputon a vue `@input` attribútumával a tartalom változása esetén meghívja a `search_in_todo_table()` eljárást. A `@keydown.enter` attribútuma figyeli az enter gomb lenyomását és meghívja az `ujelem()` eljárást. 
### A search_in_todo_table() eljárásról

Az eljárás üres string ("") esetén az összes elemet megjeleníti. Egyéb esetben a beérkező stringet nagybetűssé alakítja és végigiterál a feljegyzések listáján, amely egy table. Minden szöveget nagybetűssé alakít és ellenőrzi, hogy a beérkezett string előfordul-e benne. Ha nem, akkor az adott elem `style` attribútumán belül a `display` értékét `none`-ra állítja.

### Az ujelem() eljárásról

Amikor entert nyomunk vagy rákattintunk a + gombra meghívódik az eljárás. Megjeleníti a modalt, ahol részletesen meg tudjuk adni a feljegyzés minden adatát. Ha az input mezőbe már gépeltünk valamit, azt a "Megnevezés" mezőbe automatikusan beleírja.

## A fülekről

Ez egy `table`, amely tartalmaz a két oldalon 1-1 üres cellát, illetve 5db választható cellát. Kattintás után a `selected_tab('tab_id')` eljárás hívódik meg. 

### A selected_tab() eljárásról

Az eljárás 1 paramétert igényel, ami a tab id. Ez lehet `all`, `done`, `active`, `soon` vagy `cimke`. Minden esetben a kívánt azonosítóval rendelkező fül osztályainak listájához hozzáadja a `selectedtab` osztályt, beállít egy globális változót az aktuális id-ra, majd meghívja az `update_show_todos()` eljárást.

### Az update_show_todos() eljárásról

Az eljárás az aktuális azonosító függvényében elvégzi a szűrést. Az aktuálisan megjelenített feljegyzéseket az alkalmazás a `show_todos` változóból határozza meg, ezt frissíti mindig. A `cimke` azonosító esetén megjelenít egy modal-t, ahol ki lehet választani egy vagy több címkét, amely alapján a szűrést kívánjuk végezni. Ezeket a címkéket a `filter_cimkek` változó tárolja.

## A feljegyzések listájáról

Az egész alapja egy table, melyben 3 oszlop található. Az első oszlopban vannak a pipák, amelyek alapból fekete színűek, bejelölés után zöldre váltanak, a második oszlopban a todo rövid megnevezése, a harmadik oszlopban pedig az akciógombok.

### A pipáról, setkesz() eljárás

Az eljárás 2 paramétert vár: todoID és állapot. Küld egy post kérelmet a backendnek, melyben az id-t és az állapotot továbbítja. A backend elvégzi a módosításokat az adatbázisban és visszaküldi az új listát. 

### A megnevezésről

Amennyiben a todo készként van megjelölve a szöveg át lesz húzva.

### Az akciógombokról

Itt 3 gombot különböztetünk meg: megtekintés, szerkesztés, törlés.

- A `megtekintés` gomb: Egy modal megjelenik, ahol láthatjuk a TODO nevét, leírását, helyszínét, dátumot, a megadott személyt és a címkéket.
- A `szerkesztés` gomb: Megjelenik a hozzáadás modal, azonban a mezők már ki lesznek töltve a létező adatokkal. A "Mentés" gomb kap egy ID-t, amely a TODO ID-ja, így tudja a `saveTodo()` eljárás, hogy szerkesztésről, vagy hozzáadásról van-e szó. Mindkét esetben más-más végpontra küld POST kérelmet.
- A `törlés` gomb: Meghívja a `deleteTodo()` eljárást, amely 1 paramétert vár: TODO ID. POST kérelmet küld a backendnek az ID-val, majd a backend itt is visszaküldi az új listát.

## A hozzáadás/szerkesztés modalról

Itt 5 mezőt találhatunk: megnevezés, címkék, helyszín, személy és dátum. A címke mezőben egy kisebb dobozban választhatunk címkét, írhatunk be újat, illetve törölhetünk meglévőket.

### Címkékről

Hozzáadás esetén miután entert nyomtunk meghívódik a `save_cimke()` eljárás, amely POST request segítségével létrehozza a címkét. Színt véletlenszerűen ad a backend. <br>
A `-` gombra kattintva meghívódik a `delete_cimke()` eljárás, amely 1 paramétert vár: címke ID. Szintén POST request után a backend visszaadja a friss listát. <br>
Egy címkére kattintva meghívódik az `add_cimke()` eljárás, ami szintén 1 paramétert vár: címke ID. Amennyiben még nincs a `cimkek` változóban az adott ID hozzáadja, ha benne van már akkor eltávolítja a tömbből.