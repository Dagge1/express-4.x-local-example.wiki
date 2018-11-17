new Strategy() function konstruktor šalje callback funkciju sa 3 parametra: username, password i callback funkciju cb. Rezultat je cb(err, user) gdje je user iz findByUsername() dobiveni objekt sa userovim podacima (ako je err = null). Taj cb nije isti kao cb unutar findByUsername(), oboje su placeholderi za imena callback funkcija.

POJAŠNJENJE za passport Strategy, funkcioniranje principa (functional programming):
1) db.users.findByUsername() se izvrši i šalje username i callback funkciju sa placeholderima za dva parametra (err, user).

2) u findByUsername() function definition vrijedi pravilo: prvo izvrši sve lokalno i onda pokreni dobiveni callback. Dakle funkcija prvo izvrši provjeru poslanog username i na osnovu toga returna primljeni callback cb zajedno sa parametrima (umjesto placeholdera err, user) koje je popunila sa lokalnim rezultatima.

3) na kraju glavna izvršena funkcija passport.use() koja je poslala username i callback cb, dobivene parametre iz tog callbacka koristi za svoje izračune. Konkretno koristi iz callbacka dobivene parametre (err, user) i returna cb (nije isti kao cb unutar findByUsername).
--------------

Serialize user:
nanon prvog logina serialize šalje u browser cookie id korisnika, na serveru se nalazi session sa podacima a u browser cookie samo sessionID, pomoću kojega će naći usera u ssion mali req.user session na serveru. Na taj način održava se

Deserialize user:
kod svakog slijedećeg pristupa stranici browser cookie sa requestom šalje sessionID koji služi da deserialize ponovo prema id potraži u bazi i uspostavi req.user sa podacima usera. Može se konfigurirati sa session: false, tako da svaki request na API provjerava id iznova umjesto da je user stalno logiran sa session. No uobičajeno je da session održava stalnu vezu usera sve do logouta kada se izvrši req.logout().