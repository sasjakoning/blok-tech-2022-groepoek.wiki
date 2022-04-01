# Work on proper error handling

Bij error handling is het de bedoeling dat je duidelijk aangeeft wat er fout gaat wanneer er iets fout gaat. Dit zorgt ervoor dat je goed en duidelijk hebt wat er mis gaat, als er iets mis gaat, en daardoor zou je eventuele bugs of fouten eenvoudiger kunnen verhelpen.

Errors kunnen op twee manieren ontstaan: door de gebruiker of vanuit de server/code zelf.

## Operational Errors
Operational Errors zijn errors die plaats vinden bij het runnen van het bestand. Veel voorkomende voorbeelden van dit soort errors zijn:
* fout bij het verbinden met de server
* invalid user input
* server 500 response

## Programmer Errors
Programmer Errors zijn errors die plaats vinden bij fouten/problemen in de code. Veel voorkomende voorbeelden van dit soort errors zijn:
* called an asynchronous function without a callback
* passed incorrect parameters in a function