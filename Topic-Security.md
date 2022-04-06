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

## Bronnen:

* Bcrypt NPM: [https://www.npmjs.com/package/bcrypt](https://www.npmjs.com/package/bcrypt)
* password-hash - npm: [https://www.npmjs.com/package/password-hash](https://www.npmjs.com/package/password-hash)
* Bcrypt Wikepedia: [https://en.wikipedia.org/wiki/Bcrypt](https://en.wikipedia.org/wiki/Bcrypt)
* Autoriteitpersoonsgegevens: [https://autoriteitpersoonsgegevens.nl/nl/onderwerpen/beveiliging/beveiliging-van-persoonsgegevens](https://autoriteitpersoonsgegevens.nl/nl/onderwerpen/beveiliging/beveiliging-van-persoonsgegevens)






 