# TODO app

Az alkalmazás egy egyszerű, teendők felírására szolgáló webes felület.

## Funkciók

- Felhasználói rendszer (regisztrálás/bejelentkezés)
- Teendők feljegyzése
- Címkék létrehozása és hozzáadása
- Személyek hozzárendelése
- Időpontok beállítása
- Szűrési lehetőség

## Technikai háttér

- Vue.js (frontend)
- Quart (backend)
- PostgreSQL (adatbázis)
- Debian 11 (szerver)
- Nginx (webszerver)

## Felhasznált könyvtárak

### Frontend
- [Vue.js](https://vuejs.org/) - **3.4.21**
- [Vue DatePicker](https://github.com/Vuepic/vue-datepicker) - **8.4.0**
- [FontAwesome](https://github.com/FortAwesome/vue-fontawesome) - **6.5.2**
- [Vue Router](https://github.com/vuejs/vue-router) - **4.3.0**
- [Vite](https://github.com/vitejs/vite) - **5.1.6**

### Backend
- [Quart](https://github.com/pallets/quart/) - **0.6.12**
- [PyJWT](https://github.com/jpadilla/pyjwt) - **2.3.0**
- [asyncpg](https://github.com/MagicStack/asyncpg) - **0.27.0**
- [python-dotenv](https://github.com/theskumar/python-dotenv) - **0.20.0**
- [Hypercorn](https://github.com/pgjones/hypercorn/) - **0.13.0**

## Oldalak

- [/ - Bejelentkezés](https://fightman01.github.io/webtech-todoapp/)
- [/register - Regisztráció](https://fightman01.github.io/webtech-todoapp/register)
- [/todos - TODO listázása, kezelése](https://fightman01.github.io/webtech-todoapp/todos)

## Adatbázis struktúra

![](https://fightman01bot.hu/webtech/SCR-20240427-qscn.png)