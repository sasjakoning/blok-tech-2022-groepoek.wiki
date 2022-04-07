Om de laad- en rendertijd voor dit project te verbeteren, heb ik de volgende concepten geïmplementeerd:

## "Compression"
Een manier om de bestandsgrootte te verkleinen, is door de reacties te comprimeren. De bestanden worden gecomprimeerd met behulp van het gzip-algoritme dat effectief comprimeert en zo de bestanden die in reacties worden verzonden, vermindert.

<img width="432" alt="Screenshot 2022-04-06 at 22 38 59" src="https://user-images.githubusercontent.com/94401597/162066723-7789440e-4a32-4e54-b5d3-88cff68087b5.png">

Om dit te bereiken, heb ik het express module ["Compression"](https://www.npmjs.com/package/compression) geïmplementeerd

Dit pakket helpt de express middleware bij het comprimeren van antwoorden die vanaf de server zijn verzonden.

Zonder compressie:
<img width="1098" alt="Screenshot 2022-04-07 at 01 39 25" src="https://user-images.githubusercontent.com/94401597/162091634-65822f52-6c82-46ab-bba5-6bf630533cba.png">

Zodra de reacties zijn gecomprimeerd, zien we dat de bestandsgrootte met gemiddeld 60%.
<img width="1104" alt="Screenshot 2022-04-07 at 01 39 35" src="https://user-images.githubusercontent.com/94401597/162091649-26ff7d9a-673d-4f0b-bda7-57d201c20f98.png">

## Minify
JS- en CSS-bestanden hebben de neiging om groter te worden vanwege de newlinevermeldingen in het bestand. Voor ons mensen helpt het om regels code over meerdere regels te verdelen, maar voor een compiler maakt het niet uit.

Om CSS en JS te verkleinen, heb ik de express-module gebruikt, minifyzie [minify](https://www.npmjs.com/package/minify).<br>


In deze schermafbeelding zien we dat de bestanden vrij groot zijn en dus meer bandbreedte nodig hebben om correct te laden.
<img width="842" alt="Screenshot 2022-04-07 at 12 25 50" src="https://user-images.githubusercontent.com/94401597/162179135-41c01bc0-09e2-4e6f-9b42-e88f382f64b4.png">

Na het verkleinen, verwijderen van de newlines, zien we dat de bestandsgrootte drastisch wordt verkleind:
<img width="835" alt="Screenshot 2022-04-07 at 12 25 18" src="https://user-images.githubusercontent.com/94401597/162179115-c145919f-a1b1-4816-857c-eeb059a1ff45.png">




Bronnen: <br>
https://www.npmjs.com/package/compression