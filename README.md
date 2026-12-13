# Capodanno 2027 – Chi porta cosa

Webapp statica (solo `index.html` + `manifest.webmanifest`), nessuna build.

## 1. Prova in locale
Apri `index.html` nel browser (modalità demo: dati solo sul tuo dispositivo).

## 2. Condivisione dati tra amici (Firebase, gratis)
1. https://console.firebase.google.com → *Aggiungi progetto* (Analytics non serve).
2. *Build → Firestore Database → Crea database* (modalità produzione, regione europea).
3. Scheda *Regole* e incolla (chiunque abbia il link può leggere/scrivere sui piatti):
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{db}/documents {
       match /piatti/{id} { allow read, write: if true; }
     }
   }
   ```
4. *Impostazioni progetto → Le tue app → Web (</>)* → registra l'app e copia l'oggetto `firebaseConfig`.
5. Incollalo in `index.html` al posto di `const FIREBASE_CONFIG = null;`.

## 3. Pubblicazione
Una qualsiasi di queste (tutte gratuite, basta caricare la cartella):
- **Netlify Drop**: https://app.netlify.com/drop → trascina la cartella.
- **GitHub Pages**: repository → Settings → Pages.
- **Firebase Hosting**: `firebase init hosting` + `firebase deploy`.

Poi manda il link su WhatsApp; da telefono si può "Aggiungi a schermata Home".

## Modifiche
Famiglie, tipi di piatto e messaggi divertenti sono in cima al `<script>` di `index.html`.
