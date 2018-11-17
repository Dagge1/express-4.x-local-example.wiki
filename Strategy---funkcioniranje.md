POJAŠNJENJE za passport Strategy, funkcioniranje principa (functional programming):
1) db.users.findByUsername() se izvršava i šalje username i callback funkciju sa placeholderima za dva parametra (err, user).

2) u findByUsername() function definition vrijedi pravilo: prvo izvrši sve lokalno i onda pokreni dobiveni callback. Dakle funkcija prvo izvrši provjeru poslanog username i na osnovu toga returna primljeni callback zajedno sa parametrima koje je popunila lokalno.

3) na kraju glavna called funkcija koja je poslala username i callback, dobivene parametre iz tog callbacka koristi za svoje izračune. Konkretno koristi dobivene parametre (err, user).
