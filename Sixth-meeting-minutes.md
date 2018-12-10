# **Sixth meeting** (07.12.2018)
## Kohalolijad
Martin Jürgel, Stiivo Siider, Lauri Leiten, Hannes Saariste, Karl-Oskar Masing

## Notes

### Viimane demo
* Demo teeb mock APIga.
* Demol mõistlik näidata ainult soovituste boxi ja vsjo.

### DFD
* Data flow diagram vist okei.

### Toodete genereerimine
* Meie oma ei saada genereeritud tooteid ära.
* Magentos sama jama genereeritud toodete ära tundmisel.

### Suhtlus APIga
* Meie oma saadab tooted ära, vastuseks tooteid APIlt ei saa.
* Dashboardile ligipääsu? Mingid soovitused peaks saama täna õhtupoole.

### Testimine
* Potentsiaalse kliendiga testimine? arvatavasti mitte, liiga keeruline, mingi allkirjadega jamamine jne. 

### Syncimine
* Syncimise URLidega seoses - kuidas käsitleb? Kas lisab küsimärgiga parameetrid v kuidas? Meil kõikidel lehtedel ei saa nii teha, osal küsimärgid, osal &, kuidas nende API asjad lõppu lisab
* Kõige okeim lahendus vist see eraldi php faili variant. Lauril mingi ?h variant, mis peaks ka töötama, kui alati rest route kasutada.
* Syncimisel praegu 50 toodet korraga, nendel endal mingi jama timeoutidega olnud, vahepeal APIlt ei saa piisavalt kiiresti vastust, 