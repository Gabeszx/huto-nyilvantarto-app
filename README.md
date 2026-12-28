# Mi van a hűtőben? – külső kamerás oldal

Az Apps Script webappot tölti be, és a QR-beolvasás kameráját kezeli helyette. Erre azért van szükség,
mert a Google az Apps Script belső keretében nem engedélyezi a kamerát.

- Az élő képet és a QR-felismerést ez az oldal végzi, az appnak csak a beolvasott kódot adja át.
- PIN, kulcs és adat nincs benne.
- Ha az éles (`/exec`) telepítés azonosítója változna, az `index.html` iframe-jében kell átírni.
- Ha az oldal címe változna, a hűtős app `Index.html` fájljában a `BUROK` értékét is át kell írni.
