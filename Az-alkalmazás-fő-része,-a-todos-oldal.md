Ez az oldal az egész alkalmazást adja meg. Minden műveletet itt lehet végrehajtani.

## Az oldal felépítése, tartalma

Elsősorban található egy fejléc, amely tartalmazza az alkalmazás nevét, a bejelentkezett felhasználó nevét, illetve egy kijelentkezés gombot. <br>
Alatta található egy input, amely egyben egy kereső is. Ez gépelés közben szűri a listát, de ha gépelés után entert nyomunk, vagy a `+` gombra kattintunk, létre is hozhatunk egy új feljegyzést. <br>
Ezalatt találhatóak a "fülek", amelyek egy előre beállított szűrő alapján tudják a lista elemeit kiszűrni. Ezek az alábbiak: összes, kész, aktív, közelgő illetve címke alapján. Utóbbi esetében először egy felugró ablakban meg kell adnunk a kívánt címkéket. <br>
A fülek alatt található meg egy panel, benne a feljegyzésekkel és az akciógombokkal.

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