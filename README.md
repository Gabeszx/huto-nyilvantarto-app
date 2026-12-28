# Mi van a hűtőben? – külső kamerás oldal

Az Apps Script webappot tölti be, és a QR-beolvasás kameráját kezeli helyette. Erre azért van szükség,
mert a Google az Apps Script belső keretében nem engedélyezi a kamerát.

**Telepítés:** https://gabeszx.github.io/huto-nyilvantarto-app/ → Android Chrome: menü → *Alkalmazás telepítése*;
iPhone Safari: Megosztás → *Főképernyőhöz adás*. A manifest `id`-je (`/huto-nyilvantarto-app/`) maradjon
változatlan, különben ütközik a gabeszx.github.io alatti többi appal.

- Az élő képet és a QR-felismerést ez az oldal végzi, az appnak csak a beolvasott kódot adja át.
- PIN, kulcs és adat nincs benne.
- Ha az éles (`/exec`) telepítés azonosítója változna, az `index.html` iframe-jében kell átírni.
- Ha az oldal címe változna, a hűtős app `Index.html` fájljában a `BUROK` értékét is át kell írni.
