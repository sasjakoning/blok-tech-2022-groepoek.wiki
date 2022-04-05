# Work on proper error handling

Bij error handling is het de bedoeling dat je duidelijk aangeeft wat er fout gaat wanneer er iets fout gaat. Dit zorgt ervoor dat je goed en duidelijk hebt wat er mis gaat, als er iets mis gaat, en daardoor zou je eventuele bugs of fouten eenvoudiger kunnen verhelpen.

Errors kunnen op twee manieren ontstaan: door de gebruiker/bij het runnen van het bestand of vanuit de server/code zelf.

## Operational Errors
Operational Errors zijn errors die plaats vinden bij het runnen van het bestand. Veel voorkomende voorbeelden van dit soort errors zijn:
* fout bij het verbinden met de server
* een  geen geldige user input
* server 500 response

## Programmer Errors
Programmer Errors zijn errors die plaats vinden bij fouten/problemen in de code. Veel voorkomende voorbeelden van dit soort errors zijn:
* async functie zonder een callback
* er wordt een incorrecte parameter(s) in een functie gebruikt

## Error Object
Error Object is een standaard ingebouwd object in Node.js en geeft je informatie over een error wanneer deze voor komt. 

Een error message roep je op de volgende manier op:
```
const error = new Error("An error message")
console.log(error.stack)
```
`error.stack` laat zien waar de error precies vandaan komt. Met `error.message` kan je zien wat er precies mis gaat.

Een goede manier om error handling toe te passen is door in een  async/await functie try-catch toe te passen of het gebruik van .catch() errors in een promise.

async/await functie
```
const anAsyncTask = async () => {
 try {
 const user = await getUser()
 const cart = await getCart(user)

 return cart
 } catch (error) {
 console.error(error)
 } finally {
 await cleanUp()
 }
}
```
.catch() errors in een promise
```
function getUserWithPromise(id) {
 return new Promise((resolve, reject) => {
 getUser(id, function(user) {
 if (!user) {
 return reject(new 404ApiError('No user found.'))
 }

 resolve(user)
 })
 })
}

getUserWithPromise(1)
 .then(user => {
 const user = user
 ...
 })
 .catch(err => {
 logError(error)
 })
```

### Callback function
Om een error asynchroon te laten tonen kun je een callback function gebruiken, hierin is een van de parameters 0 en de ander vol. Deze functie ziet er als volgt uit:
```
callback(err, result)
```
De eerste parameter `err` is de error, wanneer er geen error is is deze null. De tweede parameter is `result` wanneer deze null is betekend het dat de code het gewenste resultaat niet kan ophalen en is er een error.

## Bronnen
* https://sematext.com/blog/node-js-error-handling/
* https://auth0.com/docs/troubleshoot/error-handling-best-practices
* https://gist.github.com/learncfinaweek/4121404
* https://www.openbookproject.net/books/mi2pwjs/ch04.html