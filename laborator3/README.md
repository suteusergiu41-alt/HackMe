# Laborator 3 - HTTP, Cookies si Sesiuni

Acest proiect implementeaza cerintele din laboratorul 3:
- analiza protocolului HTTP;
- gestionarea Cookies, localStorage, sessionStorage;
- sistem simplu de autentificare cu sesiune;
- mini cos de cumparaturi salvat in `sessionStorage`.

---

## Structura proiectului

```text
laborator3/
├── index.html
├── preferences.html
├── cookies-info.html
├── login.html
├── register.html
├── dashboard.html
├── cart.html
├── style.css
├── teorie-lab3.md
└── js/
    ├── cookies.js
    └── storage.js
```

---

## Cum rulezi proiectul

1. Deschide folderul proiectului in browser sau VS Code.
2. Ruleaza `index.html` (double-click) sau foloseste Live Server.
3. Navigheaza prin pagini din meniul aplicatiei.

---

## 1. Întrebări teoretice (HTTP)

1. Care sunt cele 4 metode HTTP principale și când se folosește fiecare?
- **GET** - folosită pentru a cere/respectiv a citi resurse de la server.
- **POST** - folosită pentru a trimite date către server, de exemplu la formulare, creare de resurse sau trimitere JSON.
- **PUT** - folosită pentru actualizarea completă a unei resurse existente.
- **DELETE** - folosită pentru ștergerea unei resurse de pe server.

2. Ce semnifică codurile de status: 200, 301, 400, 401, 403, 404, 500?
- **200 OK** - cererea a fost procesată cu succes.
- **301 Moved Permanently** - resursa a fost mutată permanent la o altă adresă.
- **400 Bad Request** - cererea trimisă de client este invalidă sau incompletă.
- **401 Unauthorized** - utilizatorul nu este autentificat sau lipsesc datele de autentificare.
- **403 Forbidden** - serverul a înțeles cererea, dar refuză accesul.
- **404 Not Found** - resursa cerută nu a fost găsită.
- **500 Internal Server Error** - a apărut o eroare internă pe server.

3. Care este diferența între HTTP și HTTPS?
- **HTTP** transmite datele în clar.
- **HTTPS** folosește criptare prin TLS/SSL, deci datele sunt protejate în timpul transmisiei.
- HTTPS oferă și verificarea identității serverului prin certificat digital.
- Din acest motiv, HTTPS este varianta recomandată pentru autentificare, plăți și date sensibile.

---

## Partea 2 - Cookies si Storage

### `index.html`
- mesaj de bun venit din cookie-ul `username`;
- contor vizite in cookie-ul `visits`;
- aplicare tema din cookie-ul `theme`;
- tabele cu datele din Cookies, `localStorage`, `sessionStorage`;
- buton **Sterge Tot** pentru curatarea tuturor datelor.

### `preferences.html`
- formular pentru `username`, `theme`, `language`, `fontSize`;
- pre-populare automata cu valorile salvate;
- salvare in Cookies + `localStorage`;
- mesaj de succes si redirect spre pagina principala.

### `cookies-info.html`
- afisare valoare bruta `document.cookie`;
- tabele detaliate pentru Cookies / localStorage / sessionStorage;
- stergere individuala pe fiecare element;
- tabel comparativ intre cele 3 mecanisme de stocare.

---

## Partea 3 - Autentificare si sesiune

### `login.html`
- autentificare cu `username` + `password`;
- optiune "Tine-ma minte";
- initializare utilizatori de test la prima rulare;
- creare sesiune in `sessionStorage`.

### `register.html`
- creare cont nou cu validari:
  - username minim 3 caractere;
  - email valid si unic;
  - parola minim 6 caractere;
  - confirmare parola.

### `dashboard.html`
- acces doar pentru utilizatori autentificati;
- afisare date sesiune + durata actualizata in timp real;
- buton de deconectare;
- afisare date brute din `sessionStorage`.

### `cart.html`
- acces restrictionat utilizatorilor autentificati;
- adaugare produse in cos;
- calcul total;
- stergere produs / golire cos;
- persistenta cosului in `sessionStorage` (`cart`).

---

## Partea 4 - Stilizare

Fisierul `style.css` include:
- layout responsive cu container centrat;
- stiluri pentru formulare, tabele si butoane;
- clase utilitare pentru succes/eroare;
- tema deschisa + tema inchisa.

---

## Observatii pentru predare

- Proiectul este client-side (HTML/CSS/JS), fara backend.
- Datele sunt stocate local in browser (Cookies, localStorage, sessionStorage).
- Pentru partea de analiza HTTP, adauga in raport screenshot-urile cerute din Developer Tools.