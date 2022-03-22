# Github standards

Om een beter beeld te krijgen van onze voortgang en backups, gebruiken wij Github. 

Om Github consistent te gebruiken houden wij ons aan een aantal standaarden.


## Berichten

Wanneer er code wordt ge-commit, hebben de commit messages een duidelijke structuur.

- changed: bericht
- added: bericht
- removed: bericht

voorbeeld: 

```bash
    git commit -m "changed: tags in index.html"
```

## Branches

Om overzicht te houden van het project en conflicterende code te vermijden, gebruiken wij branches.

Een nieuw branch maak je (in ons geval) altijd vanaf `development`.

om van een branch te switchen naar een andere:
```bash
    git checkout branchnaam
```

om een nieuwe branch te maken:
```bash
    git checkout -b "branchnaam"
```


de branches kan je bekijken in Github onder het tabje "branches"
![gif video van branches](images/branches.gif)

Branch namen moeten passend zijn. In ons geval gebruik je voornamelijk "feature" voor de naam van jouw feature. Bijvoorbeeld `feature-likedislike`.

visuele weergave:

![afbeelding branches visueel](images/branches-workflow.png)

(bron: https://codingsight.com/git-branching-naming-convention-best-practices/)

