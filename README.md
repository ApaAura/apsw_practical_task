# Fila Studio | Evaluare practică React
Disciplina „Asistență pentru programarea site-urilor web”. Lucrezi la un magazin de papetărie. Echipa are nevoie de un raport de testare pentru catalog și de un coș funcțional pentru demonstrație.

## Pornire
Instalează Node.js 22 LTS și npm. Deschide terminalul în directorul cu package.json și rulează:
```sh
npm ci
npm run dev
```
Deschide adresa Local din terminal. Pentru verificarea versiunii de producție rulează separat `npm run build` și apoi `npm run preview`. Prima instalare necesită internet. Magazinul folosește exclusiv catalogul local src/products.json și funcționează fără cont, API sau bază de date externă.

## A. Testare exploratorie
Identifică 10 defecte distincte în versiunea inițială, înainte de a modifica aplicația. Completează un raport. Un coleg trebuie să poată reproduce fiecare defect urmând exclusiv instrucțiunile tale. Include valori concrete, ordinea acțiunilor și rezultatele. Poți atașa capturi. Lipsa coșului este sarcina B. Repararea defectelor nu este cerută.

### Contractul magazinului
- Căutarea găsește fragmente din denumire, indiferent de majuscule. Categoria selectată, plafonul de preț inclusiv și disponibilitatea se aplică împreună. Orice produs cu stoc pozitiv poate fi cumpărat.
- Cele două ordini de preț sunt numerice. În ordinea colecției se respectă ordinea din JSON.
- Rezumatul indică numărul de produse vizibile. Resetarea reface integral catalogul inițial și valorile inițiale ale controalelor.
- Cardul și pagina de detalii prezintă datele aceluiași produs. JSON-ul este sursa de referință pentru cod, preț în MDL, categorie și stoc.

## B. Implementare individuală — Add to Cart
În src/App.jsx găsești butoanele, funcția addToCart și pagina Coș. Gestionează starea în React. Poți extrage componente. Starea trebuie păstrată când navighezi între catalog, detalii și coș în aceeași sesiune. Persistența după reîncărcare este opțională.
1. Adaugă un produs din catalog și din detalii. Identifică produsul prin ID.
2. Adăugările repetate cresc cantitatea pe aceeași linie. Produsele diferite au linii separate.
3. Respectă stocul cumulativ indiferent de locul adăugării. La atingerea limitei, afișează un mesaj sau dezactivează butonul. Produsele epuizate nu se pot adăuga.
4. În antet afișează suma cantităților. În coș afișează numele, cantitatea, prețul unitar din JSON, subtotalul fiecărei linii și totalul în MDL. Păstrează mesajul pentru coșul gol.

### Autoverificare
Pornește cu un coș gol. Adaugă Caiet Atlas din catalog, apoi încă o dată din detalii. Adaugă Penar Terra și încearcă să-l mai adaugi o dată. La final trebuie să ai 3 articole, 2 linii și 180 MDL. Verifică și Bloc de desen, care are stoc zero.
