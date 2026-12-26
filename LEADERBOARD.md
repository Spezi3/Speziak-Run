# Publiczna tablica wyników (Firebase)

1. Wejdź na https://console.firebase.google.com → **Add project** (nazwa dowolna, Analytics wyłącz).
2. **Build → Realtime Database → Create database** (region Europe, tryb *test*).
3. Zakładka **Rules** – wklej i kliknij Publish:
```json
{
  "rules": { 
    "scores": {
      ".read": true,
      ".write": "newData.exists() || false",
      "$id": {
        ".validate": "newData.hasChildren(['n','s','d','gm','t']) && newData.child('s').isNumber() && newData.child('s').val() < 10000000 && newData.child('n').isString() && newData.child('n').val().length <= 12 && (newData.child('gm').val() == 'story' || newData.child('gm').val() == 'endless')"
      }
    }
  }
}
```
4. Skopiuj adres bazy (zakładka **Data**, np. `https://xxx-default-rtdb.europe-west1.firebasedatabase.app`).
5. W pliku `index.html` znajdź `window.SPEZI_LB_URL=""` i wpisz adres między cudzysłowy. Commit i gotowe.
