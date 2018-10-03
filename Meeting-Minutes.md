# **First Meeting**
## Kohalolijad
Martin Jürgel, Stiivo Siider, Lauri Leiten, Hannes Saariste, Karl-Oskar Masin, Raul Muser

## Notes

- Vaja sündmused mida klient teeb, seejärel soovitab tooteid.
- Eesmärk laiendada firma turuosa, leida uusi kliente kes kasutavad wordpress+woocommerce.
- Kasutajateks on veebipoed.
- Süsteem on Woocommercei Custom Extension, mis lubab kliendil pakkuda oma lõpp-kasutajale soovitusi.

### Admin frontend(admin paneel - API key, Shop ID autentimiseks.
### Kliendi frontend

### Koodimisstandardid
* kogu backend PHP
* WordPressi standardid
	
### Ostu mõjutamine soovitustega
* korvi lisamine -> ostmine (mõistliku ajavahemiku sees).
* Olulised on lõpp-kasutaja eelnevad ja sessioonijooksul tehtud sammud.

### Magento lahendus
* kasutatavad Helperid STACCi APIga suhtlemiseks ja mudeli observerid poega seotud eventidega
* Neid saab Woocommerce extensioni tegemisel

### Integratsioon WooCommercei ja STACCi API vahel
* evendid on olulised

### Sündmused mida vaja kätte saada
* view 
* add to cart
* purchase
* toote id
* sessiooni id
* (vaja et vastaks endpoindi nõuetele)

### Rasked kohad
* Keeruliseks osutub arvatavasti toodete info kättesaamine.
* Võimalusel vältida terve kataloogi sünkimist (nt peidetud toodete mittesünkimine), muidu teha osade kaupa.
* Try-catchide tegemine, kui midagi valesti läheb, et poe enda tegevust ei häiriks.

### Testimine
* unit testid
* integratsiooni testid (API ja WooCommerce koostöö)
* stress testid (sünkimine, arvestada läbikukkumisega pärast installimist)
* kliendipoolset testimist pole

### Lihtne API tööprotsessi jada
1. eventide kättesaamine
2. API poole saatmine
3. APIlt saadud info kättesaamine ja displaymine

### Branchid
* Master branch
* Development branch
* Feature branch (<- siin toimub esialgne loomine)

### Muu
* Võimalik kuvada soovitusi ükskõik kus (div template, mille saab ükskõik kuhu lisada, Wordpressi widget).
* suutma suhelda APIga (algselt Mockup APIga).
* Toodete sünkimine.
* Logide esitamine.
* Extension peab järgima wordpressi ja woocommerce standardeid.
* Peab olema piisavalt testitud, et saaks kasutada suvalise Wordpress+woocomeerce leheküljel.
* Sünkimiseks mõistlik aeg (sõltuvalt serverist ja andmetest).
* Installimine peab olema võimalikult lihtne (mittefunktsionaalne).



# **Second meeting**
## Kohalolijad
Martin Jürgel, Stiivo Siider, Lauri Leiten, Hannes Saariste, Karl-Oskar Masin

## Notes (RAW; TODO)
selenium nice to have, olulised ka unit testid, "done" kohta ei ole rangeid nõudeid, sobib ka "good effort" või see, et lahendusele lähedale liigub, klient ise ei ole kindel, kas tahab sellele üldse pühenduda või outsourceda.
saame VMi, sinna CI, woocommerce laienduse jooksma ning seal ka demod lisaks (kuidas customer teab mis toimub)
dokumentatsiooni tegemisel järgida wordpressi standardeid, magentol koodistandardi php testid ja laiendus, kas kood vastab magento standardile - wordpressile analoog?
unit testid tehku igaüks ise oma koodile. masterisse mergemisel mitme pea kontroll. valideerimine demodel.

nädalas korra anda review kliendile, mis nädalal tehtud on, feedback.

task on "done" siis, kui ta jõuab developmenti. oluline teada saada, mis keerulised kohad, mida nõmedad lahendada selle projekti raames, panna wikissse kirja

on süsteem, on api, on tarvis soovitused saada kliendile nähtavaks, on vaja saada kliendi (e-poe) poolest teatud andmeid. woocommerce laiendus võimaldab saada oma soovitud mootorite, mudelite treenimiseks sündmuseid, mida kasutajad teevad, vaatavad, huvituvad
samuti on vaja saada e-poelt nende tooteid. 

kes? veebipood, veebipoe ostleja ning stacc

väärtused: veebipoest ostleja saab soovitusi ehk võib leida asju, mida tal vaja on arvestades varasemast käitumist ning seda,
mis tooteid vaadanud on. veebipoe poolest upsell - müü androidi asemel iphone, cross-sell - ostad selle toote, aga
koos selle tootega ostetakse tihti ka see toode - stacc vaatab ostumustreid ja soovitab seotud asju. 
kliendid jõuavad toodeteni, kuhu muidu ei oleks vb jõudnud. stacc - backend kasutab süsteemi, treenib selle abil oma mudelit,
saab sisendiks tooteid, evnte ja analüüsib kliendi käitumist, lõppeesmärk analüüsida ja ennustada kliendi käitumist, 
genereerida parimaid soovitusi. samas on süsteemi vaja ka selleks, et ilma süsteemita ei saa soovitusi viia klientideni, 
kes kasutavad woocommerce ja wordpressi. seega vaja selleks, et teha turustatavaks.

tegu on veebi frontendiga, api vaheliidesega

1) süsteem peab suutma kuvada apist tulnud soovitusi
2) süsteem peab saatma meie APIle veebipoe ostlejate sündmusi - valik magento baasil, vaadata, mida saab woocommercest kätte
user evendiga kaasas meta andmed - 
tooteag kaasa item id, stacc id (kasutaja id), veebisait, properties (catalog, color)
mida logima - infot ja debugi pole vaja, samas konfitav sellemaani, et testkeskkonnas veebipoes kui problemaatilisem case, klient saab panna debug mode peale ja kogu jama saadetakse staccile (errorid, criticalid)
infot pole vaja logida, logisse panna syncimise algus ja lõpp. logide üleviimine öösiti, peale syncimist.

get info - integratsioonitest, kas saab ligi poele
3) peab suutma saata tooteid, tahavad panna mingi arvutamise et leida kui toode otsa saab
toodete arvu inventorys tahab syncida vist, peab üle vaatama, hea teha batchidena mitte korraga, atm teeb 250 toote kaupa

4) suudab kuvada peale eventide kättesaamist recommendationid. mudelit treenitakse iga öö kasutajatelt saadud eventide põhjal
parameetrina võetakse ainult auth, muu kõik kehas. vaja teada, mis toode, kellele soovitada, block_id = ühel veebipoel saab olla mitu kohta kus soovitusi kuvada, seda soovituse asja võiks lihtsalt saada võtta ja toppida igalepoole

5) peab saatma logisid kui läheb väga pekki

klient saab mingid credentialid, millega django serverist saavad API key ja asjad

NFR

1) kood woocommerce wordpressi standarditega kooskõlas
2) kui extension katki, ei tõmba maha veebipoodi, suhtlus APIga asünkroonne, vb laadida alles siis kui leht laetud
3) extension ei tohiks klientidele tekitada ajakulu
4) kui soovitusi pole kuvada, siis mitte mingit katkist asja kuvada

jsoni asjad bodys krüpteeritakse ära, api key + salasõna - mitte postitada public repodesse, kuid rohkem nõudeid turvalisuse poolest pole

5) customization css baasil
6) install nii lihtne kui võimalik, ideaalis saaks kasutada ilma arendajapoolse sekkumiseta - seni pole selleni jõutud
7) süsteem peab olema logitud - kui midagi kriitilist hakkab juhtuma, peab teada olema, samuti peab teada olema, kuidas süsteemi kasutatakse - seda saab eventide kaudu
8) dokumentatsioon, tööprotsessi kirjeldus, kuidas probleemid on lahendatud
9) kui soovitusi ei saa kätte, ei kuva mitte midagi, kui mingi muu error, siis ei oodata minut aega enne kui klient edasi lastakse, vaid tehakse asju asünkroonselt
10) skaleeruvus - kui ostukorv liiga suureks, ei tohi kuluda pool tundi, et lahti parseda, mis ostukorvis on. 
11) IE väiksem 9 = ei pea töötama

esimene iteratsioon - keskkondade seadistamine, requirementid
teine iteratsioon - arenduskeskkonna püstipanek, CI, lokaalselt mockupid, docker, lokaalselt woocommerce wordpressi baaslahendus
VM marlonilt testkeskkond, seal ka API, woocommerce üleval ja CI. CI jaoks vaja teste


