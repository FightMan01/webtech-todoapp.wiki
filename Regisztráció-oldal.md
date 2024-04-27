Mivel az oldalt csak regisztrált felhasználók használhatják, így van lehetőség regisztrációra is.

## Az oldal tartalma

3 mező található: név, felhasználónév és jelszó. A nevet csak köszöntésre használja az alkalmazás, a felhasználónév, illetve a jelszó azonosításra szolgál. Továbbá van még egy regisztráció gomb, illetve egy link, amely a bejelentkezés oldalra irányít. <br>
A regisztráció gomb megnyomása után meghívódik a `register()` függvény. Ez lekéri a 3 mező tartalmát és szintén egy post kérelmet küld. <br>
Ha a válasz sikeres (200), akkor a felhasználót a bejelentkezési oldalra irányítja. <br>
Ha a válasz nem sikeres (200), akkor kiírja a hibát.