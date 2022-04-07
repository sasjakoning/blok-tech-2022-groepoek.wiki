# Bundlers

Een bundler is een tool voor developers om bestanden samen te voegen tot een enkel geoptimaliseerd bestand. Deze tools zijn handig om te gebruiken wanneer je meerdere bestanden hebt die in de uiteindelijke build het beste samen kunnen worden gevoegd.

In dit project was mijn hoofd doel om verschillende CSS bestanden samen te voegen. Door verschillende CSS bestanden te gebruiken konden wij makkelijker samen werken.

Een handige tool om deze bestanden te "bundlen" is Gulp.
![image of gulp](https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/16514ddb-b52b-4eae-849d-0b739b2606f4/gulp-intro.png)

Gulp is een zeer veelzijdige tool bedoeld om langzame en vervelende taken te automatiseren en optimaliseren tot een efficiënt script.

Met gulp kan je naast het bundlen van assets bijvoorbeeld ook afbeeldingen converteren(PNG naar WebP) en html renderen.

In ons geval gebruiken wij Gulp om onze CSS bestanden samen te voegen. 

### Gebruik

Om Gulp te gebruiken moet je deze eerst installeren.

```
npm install gulp
```

Naast gulp installeer je ook een aantal andere packages:

```
npm install gulp-concat gulp-nodemon
```

daarna maak je een gulpfile.js:

```
const gulp = require("gulp")
const concat = require("gulp-concat")
const nodemon = require("gulp-nodemon")

gulp.task("default", (done) => {
    const stream = nodemon({
        script: "app.js",
        ext: "html js css",
        ignore: "style.min.css",
        tasks: ["concat"]
    })

    stream.on("restart", () => {
        console.log("restarted!")
    })
    .on("crash", () => {
        console.error("Application has crashed!\n")
        stream.emit("restart", 10)
    })

    done()
})

gulp.task("concat", (done) => {
    console.log("concating and moving all css files in css folder")
    gulp.src(["./public/css/cssreset.css", "./public/css/**.css"])
        .pipe(concat("style.min.css"))
        .pipe(gulp.dest("public/dist"))
    done()
})
```

In dit bestand require ik de geinstalleerde packages en maak ik twee tasks(iets dat gulp gaat uitvoeren) aan.

De eerste task zorgt ervoor dat gulp gaat samenwerken met Nodemon. Op deze manier wordt de css telkens opnieuw gebundeld wanneer er een css of javascript bestand wordt aangepast. Dit is ideaal voor development.

De tweede task voert het bundling uit. Dit voegt alle css bestanden dus samen en maakt er een nieuw bestand van.

Om deze gulpfile uit te voeren zet ik deze in mijn startup script in package.json:
```
  "scripts": {
    "start": "node app.js",
    "startdev": "gulp"
  },
```

