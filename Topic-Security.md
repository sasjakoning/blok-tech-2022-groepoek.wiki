## Security

Het beveiligen van een applicatie is erg van belang, zeker wanneer de gebruiker zijn/haar gegevens aan jouw applicatie toevertrouwd. Een applicatie moet voor mensen van buitenaf beveiligd worden maar ook voor de mensen die van binnenuit de applicatie managen. Dit kan onder andere gedaan worden door gebruik te maken van hash passwords in de database. 

### Hash Passwords

In de database wordt alle gebruikers data opgeslagen waaronder ook de wachtwoorden van gebruikers. Om de privacy van de gebruiker zoveel mogelijk te beschermen kunnen deze wachtwoorden worden opgeslagen als een hash value. Dit betekend dat het wachtwoord wordt omgezet naar een string van random tekens waardoor het wachtwoord niet meer te herkennen is en de privacy van de gebruiker beschermt blijft.

> Voorbeeld Hash: $2a$12$R9h/cIPz0gi.URNNX3kh2OPST9/PgBkqquzi.Ss7KIUgO2t0jWMUW
 
### Bcrypt

Om de gegevens van de gebruikers van onze matching applicatie zo goed mogelijk te beschermen is er in onze applicatie gebruik gemaakt van Bcrypt. Bcrypt is een functie die ervoor zorgt dat de ingevoerde wachtwoorden worden omgezet naar hash passwords wanneer deze in de database terecht komen. 

> De Bcrypt code ziet er zo uit:


`const salt = await bcrypt.genSalt(10);`


`user.password = await bcrypt.hash(password, salt);`

Deze code wordt geactiveerd wanneer de gebruiker zijn/haar wachtwoord intypt en vervolgens wordt deze omgezet en naar de database gestuurd. In de database ziet dit er zo uit:

![Screenshot (219)](https://user-images.githubusercontent.com/90252280/162052552-c43cd6fd-6b3f-47cd-88d9-95fb6589cdd9.png)

## Andere vormen van Security

### Helmet

Een andere manier om jouw applicatie te beveiligen is het gebruik maken van de npm package Helmet. Helmet zorgt ervoor dat de HTTP Headers beveiligd kunnen worden en er geen gevoelige data gelekt kan worden. Dit is nodig omdat zonder Helmet gebruikers simpelweg naar de dev tools moet gaan, vervolgens navigeren naar de network tab en dan alleen nog even de headers hoeft te bekijken en welke files hierin opgehaald worden. 

### Rate-limiter

Nog een manier om jouw applicatie zo veilig mogelijk te maken is het gebruik van een Rate-limiter. Een Rate-limiter zorgt ervoor dat er geen unlimited requests meer gestuurd kunnen worden vanuit gebruikers waardoor de servers moeite zoude kunnen krijgen. Hierdoor kunnen de gebruikers maar een bepaald aantal requests sturen en kunnen de servers blijven runnen.

## Bronnen:

* Bcrypt NPM: [https://www.npmjs.com/package/bcrypt](https://www.npmjs.com/package/bcrypt)
* password-hash - npm: [https://www.npmjs.com/package/password-hash](https://www.npmjs.com/package/password-hash)
* Bcrypt Wikepedia: [https://en.wikipedia.org/wiki/Bcrypt](https://en.wikipedia.org/wiki/Bcrypt)
* Autoriteitpersoonsgegevens: [https://autoriteitpersoonsgegevens.nl/nl/onderwerpen/beveiliging/beveiliging-van-persoonsgegevens](https://autoriteitpersoonsgegevens.nl/nl/onderwerpen/beveiliging/beveiliging-van-persoonsgegevens)
* Helmet NPM: [https://www.npmjs.com/package/helmet](https://www.npmjs.com/package/helmet)
* Secure Coding: [https://www.securecoding.com/blog/using-helmetjs/](https://www.securecoding.com/blog/using-helmetjs/)
* Rate-limiter: [https://www.npmjs.com/package/express-rate-limit](https://www.npmjs.com/package/express-rate-limit)
* Stripe: [https://stripe.com/blog/rate-limiters](https://stripe.com/blog/rate-limiters)







 