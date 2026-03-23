# Laborator 3 - Răspunsuri teoretice

## 1.1 Întrebări teoretice

### 1) Cele 4 metode HTTP principale
- **GET** - folosită pentru a cere/respectiv a citi resurse de la server.
- **POST** - folosită pentru a trimite date către server, de exemplu la formulare, creare de resurse sau trimitere JSON.
- **PUT** - folosită pentru actualizarea completă a unei resurse existente.
- **DELETE** - folosită pentru ștergerea unei resurse de pe server.

### 2) Semnificația codurilor de status
- **200 OK** - cererea a fost procesată cu succes.
- **301 Moved Permanently** - resursa a fost mutată permanent la o altă adresă.
- **400 Bad Request** - cererea trimisă de client este invalidă sau incompletă.
- **401 Unauthorized** - utilizatorul nu este autentificat sau lipsesc datele de autentificare.
- **403 Forbidden** - serverul a înțeles cererea, dar refuză accesul.
- **404 Not Found** - resursa cerută nu a fost găsită.
- **500 Internal Server Error** - a apărut o eroare internă pe server.

### 3) Diferența dintre HTTP și HTTPS
- **HTTP** transmite datele în clar.
- **HTTPS** folosește criptare prin TLS/SSL, deci datele sunt protejate în timpul transmisiei.
- HTTPS oferă și verificarea identității serverului prin certificat digital.
- Din acest motiv, HTTPS este varianta recomandată pentru autentificare, plăți și date sensibile.

## 1.2 Exercițiu practic - ce poți nota în raport
La o cerere GET către `https://httpbin.org/get`, în tab-ul Network poți observa de regulă:
- **Request Method:** GET
- **Host:** httpbin.org
- **Accept:** de obicei `text/html,...` sau `*/*`, în funcție de cerere
- **Accept-Language:** limba browserului, de exemplu `ro-RO,ro;q=0.9,en-US;q=0.8`
- **User-Agent:** șirul care descrie browserul și sistemul de operare

În răspuns poți observa frecvent:
- **Content-Type:** tipul conținutului primit, de exemplu `application/json` sau `text/html`
- **Server:** serverul/aplicația care răspunde
- **Date:** data și ora răspunsului

## 1.3 Fetch API
În consola browserului se pot rula exact cererile din cerință pentru testarea metodelor GET și POST.
