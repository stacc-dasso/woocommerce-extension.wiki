# Code Review
This is a review of [ÕIS 2 Chatbot](https://github.com/Terminaator/chatbot).

## Bugs
* ``questions.Courses.CourseQuestions.__init__()``:
  * [typo in ``possibleTopics``](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/Courses.py#L9): "eelduaineid" (should it be "eeldusaineid"?)

## Duplicates
* [``Courses.synthezieWord()``](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/Courses.py#L274) is a duplicate with [``StructureUnits.synthezieWord()``](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/StructureUnits.py#L114)

## Anti-Patterns
* Across the project (Not as important considering their project doesn't require following PEP 8):
  * [Using anything other than lowercase with underscores in function names](
https://docs.quantifiedcode.com/python-anti-patterns/readability/using_camelcase_in_function_names.html)

## Inconsistencies
* Inconsistent usage of 'EAP'. Used are ['eap'](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/Courses.py#L9) and ['EAP'](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/answers/whatAnswers.py#L10).
* Inconsistent usage of 'EAP-de'. Used are ['eap'de'](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/HelpCommand.py#L15) and ['eapde'](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/Courses.py#L9).
* ``questions.HelpCommand.HelpCommand.answer()``:
  * Inconsistent language of strings. Variable [``result``](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/HelpCommand.py#L20) uses both English and Estonian.
* Inconsistencies in how the bot refers to itself in [``questions.WhoAreYou``](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/WhoAreYou.py#L12) and [``questions.HelpCommand``](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/HelpCommand.py#L20).
* Inconsistent ``.py`` file naming: [``langprocessing.questions``](https://github.com/Terminaator/chatbot/tree/master/langprocessing/questions) uses CamelCase, while the rest of the project uses mixedCase.
* Inconsistent class naming: class [``chatbot()``](https://github.com/Terminaator/chatbot/blob/master/langprocessing/chatbot.py#L6) uses lowercase and has redundant parentheses unlike the rest of the of the project, which uses CamelCase and have no parentheses.


## Other notes
* ``langprocessing.questions.Courses.CourseQuestions.__init__()``:
  * [TODO statements](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/Courses.py#L8) without corresponding issues in the Issue Tracker.

# Installation Test
* Everything works as expected. Took me ~15min to get everything installed and running.
* Maybe include some commands how to install additional frameworks like:
  * ``pip install Django==2.1.3``
  * ``pip install djangorestframework``
  * ``py manage.py runserver``

# Acceptance Test

## Questions regarding courses

### Credits

| Input | Output | Comments |
| ------------- | ------------- | ------------- |
| Mitu EAPd on MTAT.03.262? | Mulle tundub, et sa tahtsid küsida infot struktuuriüksuse kohta. Struktuuriüksuse kohta saad küsida kodulehte, telefoninumbrit, asukohta ja emaili. <br>Palun täpsusta! | It would be more convenient if you could ask about courses by their code. Currently, codes can only be used to ask about structural units. |
| Mitu EAPd on aine Mobiilirakenduste loomine?  | Selle nimega on 2 erinevat kursust. MTAT.03.262 mille maht on 3 eap ja SVNC.00.057 mille maht on 4 eap. | Correct |
| Mitu EAPd Eestikeelne kommunikatsioon arvutiteaduses?  | Kursuse Eestikeelne kommunikatsioon arvutiteaduses maht on 3 eap | Correct |
| Mitu EAPd asdasdasd?  | Kahjuks ma ei saanud teist aru | Correct |

### Course codes

| Input | Output | Comments |
| ------------- | ------------- | ------------- |
| Mis on aine Mobiilirakenduste loomine kood? | Selle nimega on 2 erinevat kursust. Nende ainekoodid on MTAT.03.262 ja SVNC.00.057. | Correct |
| Eestikeelne kommunikatsioon arvutiteaduses kood | Kursuse Eestikeelne kommunikatsioon arvutiteaduses ainekood on MTAT.06.054 | Correct |
| asdasdasdasd kood | Kahjuks ma ei saanud teist aru. | Correct |

### Prerequisites

| Input | Output | Comments |
| ------------- | ------------- | ------------- |
| Veebirakenduste loomine eeldusained | Selle nimega on 2 erinevat kursust. Kursuse LTAT.05.004 eeldusaine on LTAT.03.003 "Objektorienteeritud programmeerimine" või MTAT.03.130 "Objektorienteeritud programmeerimine" Kursusel P2NC.01.094 eeldusained puuduvad. | Correct |
| Mis on aine Tehisintellekt eeldusained? | Selle kursuse eeldusaine on LTAT.03.005 "Algoritmid ja andmestruktuurid" või LTAT.01.006 "Eesti keele töötlus Pythonis". | Correct |
| Mobiilirakenduste loomine eel | Mulle tundub, et sa tahtsid küsida infot kursuse kohta. Kursuse kohta saad küsida eelduaineid, eapde arvu, ainekoodi, õpetamiskeelt, kodulehte, õppejõude, kirjeldust, eesmärki ja hindamist. <br>Palun täpsusta! | Typo in the word “eeldusaineid”, otherwise correct. |
| Mobiilirakenduste loomine eeldus | Selle nimega on 2 erinevat kursust. Kursusel MTAT.03.262 eeldusained puuduvad Kursusel SVNC.00.057 eeldusained puuduvad. | Correct |
| asdasd eeldusained | Kahjuks ma ei saanud teist aru. | Correct |

### Language

| Input  | Output | Comments  |
| ------------- | ------------- | ------------- |
| Tehisintellekt keel  | Aine Tehisintellekt(LTAT.01.003) on eesti keeles.  | Correct  |
| Mobiilirakenduste loomine keel  | Aine Mobiilirakenduste loomine(MTAT.03.262) on inglise keeles<br>Aine Mobiilirakenduste loomine(SVNC.00.057) on eesti keeles. | Correct  |
| asdasd keel | Kahjuks ma ei saanud teist aru. | Correct |

### Course description

| Input  | Output | Comments  |
| ------------- | ------------- | ------------- |
| Mobiilirakenduste loomine kirjeldus | Aine Mobiilirakenduste loomine(MTAT.03.262) kirjeldus:<br>Aines kaetakse järgmised teemad: Mobiilirakendused, Kasutajaliidesed, arendus Android platvormil, asukohapõhised teenused, mobiilne pilv, värkvõrk (asjade internet)<br>Aine Mobiilirakenduste loomine(SVNC.00.057) kirjeldus:<br>Aines kaetakse järgmised teemad: Mobiilirakendused, Kasutajaliidesed, arendus Android platvormil, asukohapõhised teenused, mobiilne pilv, mobiilsete rakenduste turustamine. | Correct |
| Tarkvaraprojekt kirjeldus | Aine Tarkvaraprojekt(LTAT.05.005) kirjeldus:<br>Tarkvara arendustöö praktiline sooritamine rühmatööna.<br>Projekti koostamine annab õppijale ettekujutuse kaasaegsest tarkvara arenduse praktikast ja infrastruktuurist, sealhulgas iteratiivsest arendusest, versiooni kontrollist, ühisplaneerimisest, automaattestimisest ja pidevast integratsioonist. Õppijad koostavad tarkvara reaalsele kliendile arvestades reaalseid nõudeid. Õppija ülesandeks on täpsustada nõudeid, luua plaan ja realiseerida vastav tarkvara. Töö tulemusi kontrollitakse nii kursuse juhendajate kui ka klientide poolt. Kursus koosneb loengutest, individuaalsetest konsultatsioonidest, meeskondade koosolekutest ja meeskonnatööst. | Correct |
| asdasd kirjeldus | Kahjuks ma ei saanud teist aru. | Correct |

### Course objectives

| Input  | Output | Comments  |
| ------------- | ------------- | ------------- |
| Tehisintellekt eesmärkidest | Aine Tehisintellekt(LTAT.01.003) eesmärk:<br>Kuidas saab automaatselt tuvastada, kas pildi peal olev inimene on Jaak Vilo? Millised algoritmid juhivad tolmuimeja rooboteid ja isesõitvaid autosid? Kas inimkeelt saab modelleerida kasutades suurt hulka tekste internetist?<br><br>Kursuse eesmärk on tutvuda tehisintellektiga, ning mõnede selle valdkonna harudega nagu masinõpe, loomuliku keele töötlus, pilditöötlus, jt. Tutvuda saab nii teoreetilise küljega (probleemid, lahendused, algoritmid), kui ka praktiliselt, lahendades tehisintellekti ülesandeid praktikumites ning kodutöö jooksul. | Correct |
| Mobiilirakenduste loomine eesmärgid | Aine Mobiilirakenduste loomine(MTAT.03.262) eesmärk:<br>Eesmärgiks on anda sissejuhatav ülevaade mobiilirakenduste loomise protsessist. Tutvustatakse rakenduste loomist tuntud Google Android platvormil. Antakse ülevaade headest mobiilirakenduse disainimise printsiipidest parema kasutusmugavuse loomiseks. Kursuses käsitletakse ka sensorite ning värkvõrgu tehnoloogiaid. Lisaks annab kursus ülevaate teadustöödest mobiili- ning pilvearvutuste valdkonnas.<br>Aine Mobiilirakenduste loomine(SVNC.00.057) eesmärk:<br>Eesmärgiks on anda ülevaade mobiilirakenduste loomise protsessist. Tutvustatakse rakenduste loomist platvormil Google Android. Antakse ülevaade headest mobiilirakenduse disainimise printsiipidest parema kasutusmugavuse loomiseks ning nende turustamise võimalustest. | Correct |
| asdasd eesmärgid | Kahjuks ma ei saanud teist aru. | Correct |

### Course websites

| Input  | Output | Comments  |
| ------------- | ------------- | ------------- |
| Mis on tarkvaraprojektidesse veebilehtedelt? | Aine Tarkvaraprojekt(LTAT.05.005) veebileht on https://courses.cs.ut.ee/ | Expected https://courses.cs.ut.ee/2017/tvp/fall (since all of their data seems to be for that semester), got https://courses.cs.ut.ee/ |
| Tehisintellekti leht  | Aine Tehisintellekt(LTAT.01.003) veebileht on http://courses.cs.ut.ee/2017/ai/fall | Correct |
| asdasd veebileht | Kahjuks ma ei saanud teist aru. | Correct |

### Lecturers

| Input  | Output | Comments  |
| ------------- | ------------- | ------------- |
| Kes on mobiilirakenduste loomise õppejõud? | Aine Mobiilirakenduste loomine(MTAT.03.262) vastutav õppejõud on Satish Narayana Srirama.<br>Teised õppejõud on Jakob Mass<br>Aine Mobiilirakenduste loomine(SVNC.00.057) vastutav õppejõud on Andre Sääsk.  | Correct |
| 1. Tarkvaraprojekt<br>2. õppejõud | 1. Mulle tundub, et sa tahtsid küsida infot kursuse kohta. Kursuse kohta saad küsida eelduaineid, eapde arvu, ainekoodi, õpetamiskeelt, kodulehte, õppejõude, kirjeldust, eesmärki ja hindamist.<br>Palun täpsusta!<br>2. Aine Tarkvaraprojekt(LTAT.05.005) vastutav õppejõud on Marlon Gerardo Dumas Menjivar.<br>Teised õppejõud on Jaanus Jaggo, Mykhailo Dorokhov | Correct |
| asdasd õppejõud | Kahjuks ma ei saanud teist aru. | Correct |

### Grading

| Input  | Output | Comments  |
| ------------- | ------------- | ------------- |
| Kuidas on tehisintellektis hindamine korraldatud? | Aine Tehisintellekt(LTAT.01.003) hindamine on Eristav (A, B, C, D, E, F, mi).<br>Lõpphinne:<br>Koduülesanded (kuni 49 punkti) + loengute küsimused (kuni 15 punkti) + eksam (kuni 34 punkti) + tagasiside (1 punkt) + boonuspunktid<br>Võlgnevuste likvideerimine:<br>Loengute küsimuste vastusi ootame loengule järgneva päeva 10:00'ni, hilinemisega kuni 7 päeva saab pooled punktid kätte, pärast ei saa.<br><br>Kodu- ja boonusülesannete lahendusi saab samuti esitada kuni 7 päeva hiljem poolte punktide eest, hiljem ei saa.<br><br>Tagantjärgi saab esitada vastuseid või lahendusi ainult siis, kui õigeaegset esitamist takistasid tervislikud põhjused, ning ainult kui meid on sellest enne originaaltähtaega informeeritud. | Correct |
| Mobiilirakenduste loomine hindamine | Aine Mobiilirakenduste loomine(MTAT.03.262) hindamine on Eristav (A, B, C, D, E, F, mi).<br>Lõpphinne:<br>The course will be graded based on -<br>Active participation - 5 %<br>Homeworks - 20%<br>Home Assignments - 75%<br>Võlgnevuste likvideerimine:<br>If the deadlines are missed for submitting any of the tasks, one can submit them until a week later, loosing 20% points (graded for 80%) or till the end of the course loosing 50% (graded for 50%).<br>Aine Mobiilirakenduste loomine(SVNC.00.057) hindamine on Mitteeristav (arv, m.arv, mi) | Correct |
| asdasd hindamine | Kahjuks ma ei saanud teist aru. | Correct |

## Questions regarding the university's structural units

### Codes

| Input  | Output | Comments  |
| ------------- | ------------- | ------------- |
| Mis on LOFY? | Antud koodi kasutab struktuuriüksus: Tartu Ülikooli füüsika instituut. | Correct |
| Mis on BBBB? | Kahjuks ma ei saanud teist aru. | Correct|
| Mis on Tartu ülikooli füüsika instituut? | Antud koodi kasutab struktuuriüksus: Tartu Ülikooli füüsika instituut. | Name of institute treated as code, not sure if intentional. |

### Websites

| Input  | Output | Comments  |
| ------------- | ------------- | ------------- |
| AR veebileht | Selle struktuuriüksuse veebileht asub aadressil http://www.med.ut.ee/ | Correct |
| Mis on arvutiteaduse instituudi veebileht? | Selle struktuuriüksuse veebileht asub aadressil http://www.cs.ut.ee | Correct |
| BBB veebileht | Kahjuks ma ei saanud teist aru. | Correct |

### Phone numbers

| Input  | Output | Comments  |
| ------------- | ------------- | ------------- |
| P2TC telefon | Tartu ülikooli türi kolledži(P2TC) telefoni number on (+372) 384 9163. | Correct |
| Mis on arvutiteaduse instituudi telefon? | Arvutiteaduse instituudi(MTAT) telefoni number on (+372) 737 5468<br>Arvutiteaduse instituudi(LTAT) telefoni number on (+372) 737 5445. | Correct |
| BBB telefon | Kahjuks ma ei saanud teist aru. | Correct |

### Addresses

| Input  | Output | Comments  |
| ------------- | ------------- | ------------- |
| Kus on Tartu ülikooli füüsika instituut? | Tartu ülikooli füüsika instituudi(LOFY) aadress on Ravila 14c, Tartu<br>Tartu ülikooli füüsika instituudi(P1FY) aadress on Riia 142, Tartu<br>Füüsika instituudi(LTFY) aadress on W. Ostwaldi tn 1, Tartu linn. | Correct |
| Mis on MTAT aadress? | Arvutiteaduse instituudi(MTAT) aadress on J. Liivi 2, Tartu. | Correct |
| Mis on BBBB aadress? | Kahjuks ma ei saanud teist aru. | Correct |

### E-mail addresses

| Input  | Output | Comments  |
| ------------- | ------------- | ------------- |
| MTAT email | Arvutiteaduse instituudi(MTAT) email on ics@ut.ee. | Correct |
| Narva kolledži email | Narva kolledži(SVNC) email on college@narva.ut.ee. | Correct |
| BBBB email | Kahjuks ma ei saanud teist aru. | Correct |

## University-specific questions

| Input  | Output | Comments  |
| ------------- | ------------- | ------------- |
| Mis on moodul? | Moodul on õppekava eesmärkidest lähtuvalt moodustatud õppeainete rühm. Moodulid võivad olla kohustuslikud või valitavad. Ka kohustusliku mooduli sees võib olla valitavaid õppeaineid | Correct |
| Kes on rektor? | Kahjuks ma ei saanud teist aru. | None of the “who” questions work. |
| Mis on EAP? | Kahjuks ma ei saanud teist aru. | Expected an explanation of what an EAP is, got a message telling me the bot did not understand the question. |
| Tartu Ülikooli ajalugu | Kahjuks ma ei saanud teist aru. | Expected information on the history of the university, got a message telling me the bot did not understand the question. |

## Other things you can say

| Input  | Output | Comments  |
| ------------- | ------------- | ------------- |
| Tere! | Ära ehmata! Hommikust sullegi! | Correct |
| Kes sa oled? | Mina olen sõbralik Õis2 bot. Mina aitan sul saada vastust küsimustele, mis sind vaevavad. | Correct |
| Mis sa oled? | Mina olen sõbralik Õis2 bot. Mina aitan sul saada vastust küsimustele, mis sind vaevavad. | Correct |
| Moodle link | Moodle asub aadressil https://moodle.ut.ee/ | Correct |
| õisi link | Tartu ülikooli ÕIS asub aadressil https://www.is.ut.ee/pls/ois_sso/tere.tulemast | Correct |
| Estri link | Ester asub aadressil https://www.ester.ee/ | Correct |
| Pealehe link | Kahjuks ma ei saanud teist aru. | Expected a link to the university’s main page, got a message informing me that my question was not understood. |
| Courses link | Kahjuks ma ei saanud teist aru. | Expected a link to the ICS courses page, got a message informing me that my question was not understood. |