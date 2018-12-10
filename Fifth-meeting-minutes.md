# **Fifth meeting** (21.11.2018)
## Kohalolijad
Martin Jürgel, Stiivo Siider, Lauri Leiten, Hannes Saariste, Karl-Oskar Masing

## Notes

### API
* Tahaks päris APIle ligipääsu. 
* Üks võimalus publicus APIga, kus oma kasutajaskond, sinna testkasutaja ja saab igaltpoolt ligi.
* Teine variant sisevõrgus API ehk väljast vaja VPNi vaja, et APIle ligi saada. 

### Syncimine
* Syncimist veel ei ole suurte mahtudega proovinud.
* Syncimisel mingid potentsiaalsed timeoutid, mida vaja päris APIga testida.
* Tegemist vajab automaatse syncimise ja logimise osa.
* Vaja poele tekitada endpoint, kust saab syncimist alustada.

### Tooted
* Veebipoodi vaja fiktiivsed andmed tekitada.

### Kastid
* Soovitusi lehel ainult siis näha soovitusi, kui mock API üleval.
* Ühel lehel tuleb saada näidata mitut blokki, et saada erinevaid soovitusi samal lehel küsida.
* Praegu näitab soovitusi ainult sisselogitult, see tuleb ära muuta. 

### Settings, install, dokumentatsioon
* Kas settingud panna teise kohta WC settingute alla? Jah, aga pole prioriteet. 
* Installatsiooni juhend (olemas) ning dokumentatsioon näitamaks, kuidas andmed liiguvad.

### Kasutaja ID
* Mittesisseloginud kasutaja soovitused - kas küsime recommendationeid ID 0ga?
* Magentos neli erinevat IDd ja üritavad teha nii kasutaja profiili üle mitme ID, vaja evente saata.
* Vaja saada sama kasutaja lehe külastajad kätte. 
* Sama sessiooni vältel soovitab asju arvestades seda, mida see sessioon kasutanud. 
* kas recommendationid kasutajapõhised või sessioonipõhised? sessioonipõhine.
