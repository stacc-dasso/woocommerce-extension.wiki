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

## Notes