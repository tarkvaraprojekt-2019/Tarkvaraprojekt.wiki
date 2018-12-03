### Probleemid paigaldamisega ja runnimisega
* Default parool ja username on ainult ubuntu installi all readmes.
* CORS errorid kui sisse logida (vt bugs).
* Pole kirjas kuidas apache mooduleid sisse lülitada, aga on kirjas et seda peab tegema (windowsi probleem).
* Installeerimisel pannakse apache confi kirja, et aadress peab olema 127.0.0.1 ja seega ei saa veebilehele ilma seadistamata ligi välistest masinatest.
* 4 arvuti peal prooviti paigaldada, ainult 1 sai paigaldatud. (2 win, 2 linuxit, töötas linuxiga).

### Arhitektuuri vead:
* DB migration tooli pole kasutatud. Ilma selleta muutub SQL koodi haldamine keerukamaks. Hetkel on tehtud SQL selliselt, et kui peaks uus column tekkima, nimi muutuma, constraint lisama, siis tuleb terve tabel droppida ja siis uuesti andmebaasi sisestama. Kõik andmed kaovad droppimise käigus.
* Selenium testid pythoniga. Selenium on üsna vana ning pythoni kasutusele võtmine on kahtlane, kuna rakenduse koodis on ainult php ja javascript. Võiks kasutada nt Cypress-i, kuna front-end on tehtud javascriptiga.
* Liiga palju koodi sellise väikese rakenduse jaoks.
  * **V:** Põhjuseks oli palju duplikaatkoodi, mis on peale peer reviewi kompaktsemaks kirjutatud commitiga f053bdf.
* Kahtlane omatehtud auth süsteem. Tuleks kasutada läbitestituid lahendusi. Omatehtud lahendused on ebaturvalised. Siia võiks ka käia lause: “don’t reinvent the wheel”.

### Muud probleemid:
* Lisa uus isik: Isikukoodi ja telefoninumbri numbri scroller on ebavajalik. Kasutaja ei hakka miljardi jagu scrollima.
  * **V:** Peale peer reviewi eemaldati arenduse käigus need scrollerid commitiga 9fca9fe.
* Kujundus on kohati paigast ära
  * **V:** Ei ole täpsustatud, mis siin mõeldi, aga kujundust on parandatud #79, #86, 72 raames.
* Kahtlane workflow: pole pull requeste, pole code reviewi. Kõik muudatused on tehtud master branchi.
  * **V:** Code review ja testimise haru oleksid tõesti kasulikud olnud, aga otsustasime viimastel nädalatel seda mitte rakendada, et saaks võimalikult palju funktsionaalsust ja issuesid kaetud.
* Kujundus pole responsive, juba keskmise suurusega aken on kohati suht kasutamatu
* Wikis on kirjas “The current Excel sheets are difficult to use, and worse - allow incorrect data to be entered, which inhibits creating proper statistics based on that data.” Praegu ju saab sisestada vigast ja valet infot. Kuidas see rakendus seda olukorda parandab?
  * **V:** Parandatud #61 raames.
* Konsoolis warningud, errorid. Nt “The Components object is deprecated. It will soon be removed.”
  * **V:** Errorite arvu on vähendatud peer review järgse arenduse käigus, warningute täielik eemaldamine nõuaks suuremahulisemat koodi- ja teekide refaktoreerimist, mida aja puuduse tõttu ei jõua parandada.
* Viimased 56 commiti on neil master branchis failinud.
* Iga päringu jaoks tehakse uus db conenction, see on kallis operatsioon.

### Probleemid koodis
#### API:
* Database layer ja business layer võiksid olla eraldi.
* create_incident.php, create_session.php, update_incident.php ja update_session.php sisaldavad kahtlast stringi “Sissiiisiiiiiiiiiiiiissiiiisss”.
* Index.php sisaldab mingit random gifi.
* Ebaühtlane koodi stiil, nt mõnes kohas echo “...“ teises kohas echo(“...”).
* Liiga palju mõttetuid kommentaare, lisab müra.
* Targem oleks salvestada andmebaasi timestamp, mitte kuupäev.
* Eelista “or” asemel “||”.
* Võiks kasutada REST teenuseid. Hetkel on nt /api/get_manage.php, millega tuleb kaasa saata “action” json field. Aga võiks teha midagi sellist
  * POST /api/users - tekitab kasutaja
  * GET /api/users - tagastab kasutajad
  * DELETE /api/users - kustutab kasutaja
  * PUT/POST /api/users/{id}/set-admin - teeb adminiks
  * jne ...
* Kahtlane auth süsteem. Random_bytes, “username:token:is_admin”, base64 encode.

#### Andmebaas:
* Testdb.sql failis on liiga palju koodi ühte kohta pandud. Üldse mille jaoks see testdb.sql on?
* Kood kahes kohas. Sql ja test_conf folderid.
* Database migration tooli tuleks kasutada.
* Reset_tokens on ebavajalik. Ei lisa funktsionaalsust ega ka turvalisust. Lihtsalt mõttetu prügikoristus.
* Milleks kasutada foreign key-sid kui need disablitakse? “SET foreing_key_checks = 0”
* Mõttetud kommentaarid tekitavad müra.
* Kehvad muutuja nimed. Näiteks create_user (p_name, p_pass), mida “p” tähendab? Person? Miks mitte person_name ja person_pass siis?
* Võiks kasutada sama delimiteri kõikjal.
* TRUNCATE-ing tables is useless because the tables are dropped and then recreated.
* ‘Teadmata’ asemel võiks olla NULL.
* Miks mitte kasutada ‘Vanus’-e asemel reaalset vanust?
* Mis mõte on “muutjal” ja “muutmisajal”? Mille jaoks seda vaja on? Lisaks peaks muutmisaeg olema DATETIME, mitte DATE.
* Clients tabeli primary key-d ja teiste tabelite “muutja” column pole omavahel seotud (foreign key puudu).
* Muutmisaeg ja muutja NOT NULL constraint puudu.

#### Front-end:
* CSS klassid defineeritud javascript failis (nt frontend\src\components\Layout\index.jsx). Stiil ja äriloogika võiksid olla eraldatud.
* Koodi stiil pole ühtlane
  * 4 tühikut (nt IncidentTable.jsx) vs 2 tühikut (nt SignIn.jsx)
  * Tühjad read sarnaste importide vahel
  * Tühi rida .prettierrc
  * Semikoolonid vahel on vahel pole
  * Quotide kasutamine läbisegi, ‘, “, `
  * **V:** Kahe front-end arendaja stiili erinevuse tõttu tekivad sellised ebaühtlustused, selle raames on task #47
* Mõttetud kommentaarid
  * PrivateRoute.jsx
  * frontend\src\pages\backup\CSVBackup.jsx
  * Gatsby-node.js
  * Frontend\src\pages\report\graphs.jsx
  * frontend\src\pages\report\ReportLayout.jsx
  * Auth.js
  * ...
  * **V:** Eemaldatud kommentaare failidest: Auth.js, ReportLayout.jsx, Gatsby-node.js, graphs.jsx. Muid kommentaare pidasime vajalikuks.
* Kasutamata import
  * SessionTable.jsx
  * VictimTable.jsx
  * frontend\src\pages\report\columnSelection.jsx
  * **V:** Eemaldatud kommentaare #47 raames
* Kasutamata muutujad
  * Gatsby-node.js
  * ...
* Imelik hardcoded data SimpleLineChart.js
* Mega pikad ja segased failid, ilmselt saaks vähendada html kogust funktsioonidega või komponentidega
  * Incident.jsx
  * NewIncident.jsx
  * NewSession.jsx
  * Session.jsx
  * **V:** Lisatud komponente ja funktsioone peale peer review järgset arendust commitiga f053bdf . 

* Konsoolis logitakse infot mida ei peaks (isAdmin ja mingi data)
* .prettierrc koodi stiili reeglid on algelised, tuleks täiendada.
* Üleliigsed muutujad
  * User, pass - auth.js
  * …
* Dead code
  * Auth.js return false
  * ...
* Faili nimed läbisegi kasutavad camelCase, PascalCase, kebab-case
  * **V:** Tuleneb kahe arendaja stiili erinevusest, kõik stiiliparandused seostuvad issuega #47 .
* const baseurl = host === "localhost" ? "http://localhost" : "https://andmebaas.naistetugi.ee"  Kas mingit paremat lahendust ei ole? See sisuliselt tähendab ju seda, et rakendus töötab ainult localhost:80 ja https://andmebaas.naistetugi.ee veebiaadresside peal, muul juhul tekib CORS viga sisse logimisel.



### Probleemid funktsionaalsuses
Kui tekib viga, siis peaks peaks viga näitama alert boxis, vähemalt prototüübi järgi. See probleem oli mitmes UC’s.

* UC-1
  * Teine alapunkt väidab, et kustutatakse kõik sessiooni spetsiifilised info kasutaja browserist. Kui teha uus isik, siis salvestatakse “clientFields” localstorage-sse. Kui logida välja, siis “clientFields” jääb ikka localstorage-sse alles. Lisaks on salvestatud ka “authToken”.
* UC-2
  * Kui otsida näiteks “Pille”, siis tagastatakse 1 tulemus. Nüüd kui otsida “Kapsas”, siis “Pille” rida jääb alles aga peaks näitama 0 rida.
  * **V:** Fixed with #94.
* UC-3
  * Kasutajatunnuse kontrollimine on case insensitive.
    * 1) registreeri kasutaja “aaa”,
    * 2) registreeri kasutaja AAA,
    * 3) kasutaja “aaa” kirjutati üle, ainult “AAA” tekkis andmebaasi.
  * Kui teha kasutaja “::”, ja logida sisse sellega kasutades täiesti suvalist parooli, siis front-end läheb lolliks. Põhjuseks, omatehtud auth süsteem.
* UC-4
  * Kui ei sisesta kasutajanime või parooli, siis viga kuvatakse inglise keeles.
  * Kui kasutajanime pikkus on liiga pikk, siis salvesta nuppu vajutades suunatakse “Kasutajad” kuva peale, kuid kasutajat ennast pole seal. Lisaks pole tekkinud ka kirjet andmebaasi.
* UC-5
  * “System does not allow to delete administrator and displays an error. Table of accounts is unchanged. “- saab ikka kustutada teisi admineid.
* UC-6
  * Kui luua isik, kelle isikukood/number/email on juba kasutusel, siis pärast salvestamist kuvatakse kasutajale valget ekraani.
  * **V:** Olemasoleva isikukoodi korral ei saa uut isikut luua. Lisatud vastav veateade issuega #95 .
* UC-7
  * Tavakasutaja ei saa muuta parooli.
  * Admin peab parooli sisestama ainult ühe korra. Võib kogemata valesti sisestada…
  * Kui admin muudab teise admini parooli, siis teine admin muutub tavakasutajaks.
* UC-9
  * Ei ole kirjas millised väljad on kohustuslikud
  * **V:** Tegelikult pole ükski väli kohustuslik. Viidud UC-9 kirjelduses vastav muudatud sisse.
* UC-11
  * Download ei tööta
  * Administrator selects the attributes related to the cases that they wish to export from the given columns. Seda ei saa teha, pole mida valida.
  * Flow of Events for Extensions räägib impordist, mida aruandluses teha ei saa
* UC-13
  * Download ei tööta.
* UC-14
  * Ei osanud seda testida sest pole kirjas mis formaadis see fail olema peaks. Pildi peal on txt aga sisu ikka ei tea. Ja allalaadimine ei tööta nii et pole ühtegi näidisfaili.
  * Alternatiivne olukord, kus saadetakse vales formaadis fail, ei käitu vastavalt kirjeldusele. JPG üleslaadimine ei visanud ühtegi teadet, midagi ei juhtunud.

### Muud bugid
* Aruandlus -> unikaalseid kliente -> vajuta mingi labeli peal olevat x nuppu -> t.chipData.concat is not a function.
* Aruandlus -> lae alla CSV -> kui vajutad siis page refreshib aga faili ei tule.
* Varundus -> laealla db backup -> kui vajutad siis midagi ei juhtu.
* Admini staatust ei saa eemaldada.
* Puudub sisendi kontroll. Email ei pea vastama emaili standardile, number saab olla täht, ID, Telo nr ja isikukoodi saab negatiivseks scrollida, …
  * **V:** Parandatud seoses issuega #61 .
* Sisendit ei kontrollita paljudes kohtades. Nt. /api/create_incident.php, saadan tühja json objekti, tagastatakse 200 OK.
* Sama kasutaja tekitamine mitu korda tagastab 200 OK. Kui kasutaja on juba olemas, tuleks tagastada 4xx.