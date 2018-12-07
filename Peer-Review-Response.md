### Probleemid paigaldamisega ja runnimisega
  * **V:** Projekti skoobis pole serveri ning andmebaasi lihtne seadistamine. Kliendi serverisse on süsteem üles seatud ning töötab, eeldame, et kui keegi soovib seda oma masinasse üles seada, siis tal on piisavalt tehnilisi oskusi, et seadistada ka default settinguid (nt Apache moodulid) ümber.
* Default parool ja username on ainult ubuntu installi all readmes.
* CORS errorid kui sisse logida (vt bugs).
* Pole kirjas kuidas apache mooduleid sisse lülitada, aga on kirjas et seda peab tegema (windowsi probleem).
* Installeerimisel pannakse apache confi kirja, et aadress peab olema 127.0.0.1 ja seega ei saa veebilehele ilma seadistamata ligi välistest masinatest.
* 4 arvuti peal prooviti paigaldada, ainult 1 sai paigaldatud. (2 win, 2 linuxit, töötas linuxiga).
  * **V:** See on töötanud kolmes Windowsi masinas, Ubuntu virtuaalmasinas ning Linuxi serveris. Vajaduse korral saame abistada paigaldamisega, aga see pole projekti teema.

### Arhitektuuri vead:
* DB migration tooli pole kasutatud. Ilma selleta muutub SQL koodi haldamine keerukamaks. Hetkel on tehtud SQL selliselt, et kui peaks uus column tekkima, nimi muutuma, constraint lisama, siis tuleb terve tabel droppida ja siis uuesti andmebaasi sisestama. Kõik andmed kaovad droppimise käigus.
  * **V:** Ei leia, et see vastaks tõele. Columnite, constraintide, jm. lisamine, muutmine ja eemaldamine ei vaja tabeli minemaviskamist ja uuesti tegemist. Kusjuures, neid muudatusi on tehtud ja need on edukad olnud. Ei plaani midagi muuta.
* Selenium testid pythoniga. Selenium on üsna vana ning pythoni kasutusele võtmine on kahtlane, kuna rakenduse koodis on ainult php ja javascript. Võiks kasutada nt Cypress-i, kuna front-end on tehtud javascriptiga.
  * **V:** Selenium on valitud osaliselt selle pärast, et tegemist pole JavaScriptiga.
* Liiga palju koodi sellise väikese rakenduse jaoks.
  * **V:** Põhjuseks oli palju duplikaatkoodi, mis on peale peer reviewi kompaktsemaks kirjutatud commitiga f053bdf. Samuti nõustume, et koodi on tõepoolest rohkem kui oleksime arvanud, kuid sinna pole kohati midagi parata. Koodi on palju, sest vähemaga ei saa vajalikku funktsionaalsust tehtud.
* Kahtlane omatehtud auth süsteem. Tuleks kasutada läbitestituid lahendusi. Omatehtud lahendused on ebaturvalised. Siia võiks ka käia lause: “don’t reinvent the wheel”.
  * **V:** Ei soovinud, et rakendus tugineks välistele teekidele, mis võivad eemaldatud saada. On kasutatud PHP sisseehitatud funktsioone ja usutavatelt saitidelt leitud praktikaid. Ei leia, et oleks tehtud välditavat lisatööd.

### Muud probleemid:
* Lisa uus isik: Isikukoodi ja telefoninumbri numbri scroller on ebavajalik. Kasutaja ei hakka miljardi jagu scrollima.
  * **V:** Hea tähelepanek. Peale peer reviewi eemaldati arenduse käigus need scrollerid commitiga 9fca9fe.
* Kujundus on kohati paigast ära
  * **V:** Ei ole täpsustatud, mis siin mõeldi, aga kujundust on parandatud #79, #86, 72 raames.
* Kahtlane workflow: pole pull requeste, pole code reviewi. Kõik muudatused on tehtud master branchi.
  * **V:** Code review ja testimise haru oleksid tõesti kasulikud olnud, aga otsustasime viimastel nädalatel seda mitte rakendada, et saaks võimalikult palju funktsionaalsust ja issuesid kaetud.
* Kujundus pole responsive, juba keskmise suurusega aken on kohati suht kasutamatu
  * **V:** Oleme teadlikud sellest. Kuna see pole requirement'ides kirjas, siis see on feature, milleni
  plaanisime jõuda alles siis kui tähtsamad osad on tehtud. 
* Wikis on kirjas “The current Excel sheets are difficult to use, and worse - allow incorrect data to be entered, which inhibits creating proper statistics based on that data.” Praegu ju saab sisestada vigast ja valet infot. Kuidas see rakendus seda olukorda parandab?
  * **V:** Õige märkus. Parandatud #61 raames.
* Konsoolis warningud, errorid. Nt “The Components object is deprecated. It will soon be removed.”
  * **V:** Errorite arvu on vähendatud peer review järgse arenduse käigus, warningute täielik eemaldamine nõuaks suuremahulisemat koodi ja teekide refaktoreerimist, mida aja puuduse tõttu ei jõua parandada.
* Viimased 56 commiti on neil master branchis failinud.
  * **V:** Tegemist on CI testimise bugiga
* Iga päringu jaoks tehakse uus db conenction, see on kallis operatsioon.
  * **V:** Kuna iga päring on eraldiseisev, siis pole meil võimalik hoida andmebaasi ühendust avatuna kahe päringu vahel. PHP sulgeb selle automaatselt kui kood käivitamise lõpetab. Ei anna parandada.

### Probleemid koodis
#### API:
* Database layer ja business layer võiksid olla eraldi.
  * **V:** Suuremalt jaolt puudub APIs sisu, mida saaks nendeks kaheks kihiks jaotada. Seetõttu jääb lahutamine teostamata.
* create_incident.php, create_session.php, update_incident.php ja update_session.php sisaldavad kahtlast stringi “Sissiiisiiiiiiiiiiiiissiiiisss”.
  * **V:** Ma nõustun, et string on kahtlane, kui PHP mysqli nõuab sellise stringi kujul parametriseeritud päringute parameetrite andmetüüpide märkimist. Ei leia, et oleks mõnda kergemat viisi, kuidas seda stringi koostada, sest automaatselt neid tüüpe tuvastada on meie olukorras raske, nii et jääb nagu on.
* Index.php sisaldab mingit random gifi.
  * **V:** See ei häiri mingil moel rakenduse tööd, ega oma negatiivseid külgi.
* Ebaühtlane koodi stiil, nt mõnes kohas echo “...“ teises kohas echo(“...”).
  * **V:** Tähelepanek on mõistlik. Oleme kohati koodi stiili ühtlustanud, näiteks echode tagant on sulud eemaldatud.
* Liiga palju mõttetuid kommentaare, lisab müra.
  * **V:** Leiame, et koodi on kommenteeritud mõistlikult ja see parandab loetavust kui kunagi hiljem koodi poole tagasi pöörduda. Ei plaani API kommentaaride struktuuri muuta.
* Targem oleks salvestada andmebaasi timestamp, mitte kuupäev.
  * **V:** Ei leia, et tegemist oleks hea soovitusega. Meil on vaja neid aegu kuupäeva täpsusega, nii et need ajad salvestatakse kuupäeva täpsusega. Hoiab ära edasi-tagasi teisendamist.
* Eelista “or” asemel “||”.
  * **V:** Ei mõista hästi põhjendust selle pakkumise taga. Kasutame hetkel tõepoolest mõlemat, kuid erinevates kontekstides, mis annab nende kasutusele tähenduse. Jätame selle ka tulevikus nõnda.
* Võiks kasutada REST teenuseid. Hetkel on nt /api/get_manage.php, millega tuleb kaasa saata “action” json field. Aga võiks teha midagi sellist
  * POST /api/users - tekitab kasutaja
  * GET /api/users - tagastab kasutajad
  * DELETE /api/users - kustutab kasutaja
  * PUT/POST /api/users/{id}/set-admin - teeb adminiks
  * jne ...
  * **V:** Pakkumine on hea ja oleme seda ka ise arutanud ja teha soovinud, kuid praegu jääb see ajapuuduse tõttu välja.
* Kahtlane auth süsteem. Random_bytes, “username:token:is_admin”, base64 encode.
  * **V:** Ka ülal põhjendatud. Random bytes kasutab OS-i krüptograafiliselt turvalist random number generatorit, tokeni formaati on parandatud, base64 encode lubab kasutada paroolides ja mujal ka suvalisi tähemärke, ilma et need muude süsteemidega konfliktis oleksid.

#### Andmebaas:
* Testdb.sql failis on liiga palju koodi ühte kohta pandud. Üldse mille jaoks see testdb.sql on?
  * **V:** testdb.sql on kärbitud osa täielikust andmebaasist, mida me kasutame testimiseks. See on automaatselt genereeritud ning pole kuskil väljaspool testkeskkonda kasutuseks.
* Kood kahes kohas. Sql ja test_conf folderid.
  * **V:** Sql folderis on meie andmebaasi loomiseks kasutatud käsud. test_conf folderis on testkeskkonna üles seadmiseks vajalikud asjad.
* Database migration tooli tuleks kasutada.
  * **V:** Kasutame mysqldumpi.
* Reset_tokens on ebavajalik. Ei lisa funktsionaalsust ega ka turvalisust. Lihtsalt mõttetu prügikoristus.
  * **V:** Ei usu, et väide vastab tõele. Juhul kui keegi on kätte saanud tokeni, ei ole tal praeguse süsteemiga seda võimalik igavesti kasutada. Jääb hetkese seisuga sisse.
* Milleks kasutada foreign key-sid kui need disablitakse? “SET foreing_key_checks = 0”
  * **V:** See oli testdb.sql failis automaatselt genereeritud rida, kuid ebavajalik ja eemaldatud.
* Mõttetud kommentaarid tekitavad müra.
  * **V:** Ei suutnud leida mõttetuid kommentaare andmebaasis.
* Kehvad muutuja nimed. Näiteks create_user (p_name, p_pass), mida “p” tähendab? Person? Miks mitte person_name ja person_pass siis?
  * **V:** Näiteks on võetud MariaDB ametlik protseduuride tegemise kood. "p" tähistab, et tegemist on parameetri väärtusega, mitte näiteks mõne tulba väärtusega. Ei plaani muuta.
* Võiks kasutada sama delimiteri kõikjal.
  * **V:** Ei ole päris kindel, mida mõeldud on. Kasutame igal pool default delimiteri. Ei näe põhjust seda millekski muuks muuta.
* TRUNCATE-ing tables is useless because the tables are dropped and then recreated.
  * **V:** Jällegi testdb.sql, pole lõpliku projekti osa ning pole piisavalt kasutatud, et vaja optimeerida.
* ‘Teadmata’ asemel võiks olla NULL.
  * **V:** Klient on spetsiifiliselt soovinud, et oleks võimalik valida "Teadmata". NULL ja "Teadmata" erinevus on, et NULL puhul väärtus puudub, kuid "Teadmata" puhul on see kinnitatult teadmata. Ei plaani muuta.
* Miks mitte kasutada ‘Vanus’-e asemel reaalset vanust?
  * **V:** On kliendiga arutatud ja välja pakutud see variant, kuid sooviti, et jääks see süsteem, mis praegu on. Ei plaani muuta.
* Mis mõte on “muutjal” ja “muutmisajal”? Mille jaoks seda vaja on? Lisaks peaks muutmisaeg olema DATETIME, mitte DATE.
  * **V:** Klient soovis näha, milline nende töötajatest on viimati teinud muudatuse antud ohvrile/juhtumile/sessioonile ja millal. Nagu juba üleval kirjeldatud, siis muutmisaeg on DATE, sest sellise täpsusega on seda infot soovitud.
* Clients tabeli primary key-d ja teiste tabelite “muutja” column pole omavahel seotud (foreign key puudu).
  * **V:** Clients tabel ja igasugune "muutja" column ei oma mitte mingit seost. Ei ole plaanis, ega saagi, sinna foreign key-d lisada.
* Muutmisaeg ja muutja NOT NULL constraint puudu.
  * **V:** Tõepoolest, kuid muutmisaeg ja muutja võivad omada väärtus NULL. Ei plaani seda muuta.

#### Front-end:
* CSS klassid defineeritud javascript failis (nt frontend\src\components\Layout\index.jsx). Stiil ja äriloogika võiksid olla eraldatud.
    * **V:** Faile nii üles seada oli teadlik otsus. See on standard viis kuidas React'i komponente CSS-in-JS lahendusega teha.
    Stiil ja äriloogika ei ole selle tõttu segamini. HTML ja CSS on niikuinii väga sõltuvad üksteisest, mistõttu
    on palju loogilisem teha väikeseid self-contained komponente, mis igaüks teeb enda väikest osa ja millel on minimaalne 
    CSS seda toetamas. Äriloogika komponentidel (nt frontend/src/withRoot.js ) pole CSS'i üldse. 
    
* Koodi stiil pole ühtlane
  * 4 tühikut (nt IncidentTable.jsx) vs 2 tühikut (nt SignIn.jsx)
  * Tühjad read sarnaste importide vahel
  * Tühi rida .prettierrc
  * Semikoolonid vahel on vahel pole
  * Quotide kasutamine läbisegi, ‘, “, `
  * **V:** Kahe front-end arendaja stiili erinevuse tõttu tekivad sellised ebaühtlustused, selle raames on task #47.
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
  * **V:** Eemaldatud kommentaare #47 raames.
* Kasutamata muutujad
  * Gatsby-node.js
  * ...
  * **V:** Eemaldatud varasemalt väljakommenteeritud koodijupp. 
* Imelik hardcoded data SimpleLineChart.js
  * **V:** See oli osa prototüübist. See feature polnud nii tähtis ja on plaanitud 4. iteratsiooniks implementeerida. 
  
* Mega pikad ja segased failid, ilmselt saaks vähendada html kogust funktsioonidega või komponentidega
  * Incident.jsx
  * NewIncident.jsx
  * NewSession.jsx
  * Session.jsx
  * **V:** Lisatud komponente ja funktsioone peale peer review järgset arendust commitiga f053bdf. 

* Konsoolis logitakse infot mida ei peaks (isAdmin ja mingi data)
  * **V:** Rakendus on veel tegemisel ja see on kasulik informatsioon arendamise jaoks. Üldiselt on märkus õige ja logitav info eemaldatakse rakenduse valmissaamisel.
* .prettierrc koodi stiili reeglid on algelised, tuleks täiendada.
  * **V:** Nendest reeglitest on meie koodibaasi jaoks piisavalt.
* Üleliigsed muutujad
  * User, pass - auth.js
  * …
  * **V:** Oli hea soovitus. On nüüd tehtud. 
* Dead code
  * Auth.js return false
  * ...
  * **V:** Oli hea soovitus. On nüüd tehtud. 
* Faili nimed läbisegi kasutavad camelCase, PascalCase, kebab-case
  * **V:** Tuleneb kahe arendaja stiili erinevusest, kõik stiiliparandused seostuvad issuega #47.
* const baseurl = host === "localhost" ? "http://localhost" : "https://andmebaas.naistetugi.ee"  Kas mingit paremat lahendust ei ole? See sisuliselt tähendab ju seda, et rakendus töötab ainult localhost:80 ja https://andmebaas.naistetugi.ee veebiaadresside peal, muul juhul tekib CORS viga sisse logimisel.
  * **V:** Oli hea soovitus. On nüüd tehtud. 



### Probleemid funktsionaalsuses
Kui tekib viga, siis peaks peaks viga näitama alert boxis, vähemalt prototüübi järgi. See probleem oli mitmes UC’s.

* UC-1
  * Teine alapunkt väidab, et kustutatakse kõik sessiooni spetsiifilised info kasutaja browserist. Kui teha uus isik, siis salvestatakse “clientFields” localstorage-sse. Kui logida välja, siis “clientFields” jääb ikka localstorage-sse alles. Lisaks on salvestatud ka “authToken”.
    * **V:** Oli hea soovitus. On nüüd tehtud. 
* UC-2
  * Kui otsida näiteks “Pille”, siis tagastatakse 1 tulemus. Nüüd kui otsida “Kapsas”, siis “Pille” rida jääb alles aga peaks näitama 0 rida.
    * **V:** Fixed with #94.
* UC-3
  * Kasutajatunnuse kontrollimine on case insensitive.
    * 1) registreeri kasutaja “aaa”,
    * 2) registreeri kasutaja AAA,
    * 3) kasutaja “aaa” kirjutati üle, ainult “AAA” tekkis andmebaasi.
    * **V:** Vaatasime probleemi üle ja kuna muutsime vahepeal natukene kasutajate tegemise süsteemi, siis võib-olla sai selle käigus probleem lahendatud. Igatahes, enam seda probleemi ei eksisteeri.
  * Kui teha kasutaja “::”, ja logida sisse sellega kasutades täiesti suvalist parooli, siis front-end läheb lolliks. Põhjuseks, omatehtud auth süsteem.
    * **V:** Parandatud commitis 5f3205f ja 96bc578. 
* UC-4
  * Kui ei sisesta kasutajanime või parooli, siis viga kuvatakse inglise keeles.
    * **V:** Olime teadlikud sellest. See on browseri põhine vea märge, mida ei tundunud vajalikuks ümber kirjutada. 
    Kui klient kasutab eesti keelset browserit, siis on ka vastus ilusti eesti keeles. 
  * Kui kasutajanime pikkus on liiga pikk, siis salvesta nuppu vajutades suunatakse “Kasutajad” kuva peale, kuid kasutajat ennast pole seal. Lisaks pole tekkinud ka kirjet andmebaasi.
    * **V:** Kuna kasutajaid saab lisada ainult administraator ja kasutajanimedena kasutatakse päris nimesid, 
    siis sellist olukorda kus tuleb pikem kui 64 characteri kasutajanimi ei saa tegelikult juhtuda. 
* UC-5
  * “System does not allow to delete administrator and displays an error. Table of accounts is unchanged. “
    * **V:** Saab ikka kustutada teisi admineid. Enda kasutajat ei saa kustutada. Endalt ei saa ka admini õigusi ära võtta.
* UC-6
  * Kui luua isik, kelle isikukood/number/email on juba kasutusel, siis pärast salvestamist kuvatakse kasutajale valget ekraani.
    * **V:** Olemasoleva isikukoodi korral ei saa uut isikut luua. Lisatud vastav veateade issuega #95 .
* UC-7
  * Tavakasutaja ei saa muuta parooli.
    * **V:** Parandatud e88af7. 
  * Admin peab parooli sisestama ainult ühe korra. Võib kogemata valesti sisestada…
    * **V:** Oli juba enne plaanis parandada. Nüüdseks on parandatud. 
  * Kui admin muudab teise admini parooli, siis teine admin muutub tavakasutajaks.
    * **V:** Vaatasime probleemi üle ja kuna muutsime vahepeal natukene kasutajate tegemise süsteemi, siis võib-olla sai selle käigus probleem lahendatud. Igatahes, enam seda probleemi ei eksisteeri.
* UC-9
  * Ei ole kirjas millised väljad on kohustuslikud
    * **V:** Tegelikult pole ükski väli kohustuslik. Viidud UC-9 kirjelduses vastav muudatud sisse.
* UC-11
  * Download ei tööta
    * **V:** Parandatud. 
  * Administrator selects the attributes related to the cases that they wish to export from the given columns. Seda ei saa teha, pole mida valida.
    * **V:** Parandamisel.
  * Flow of Events for Extensions räägib impordist, mida aruandluses teha ei saa
    * **V:** Import funktsionaalsus tunnistati hiljuti kliendi poolt ebavajalikuks, nii et see eemaldati rakendusest. UC kirjeldus on nüüd ka kordategemisel.
* UC-13
  * Download ei tööta.
    * **V:** Parandatud. 
* UC-14
  * Ei osanud seda testida sest pole kirjas mis formaadis see fail olema peaks. Pildi peal on txt aga sisu ikka ei tea. Ja allalaadimine ei tööta nii et pole ühtegi näidisfaili.
  * Alternatiivne olukord, kus saadetakse vales formaadis fail, ei käitu vastavalt kirjeldusele. JPG üleslaadimine ei visanud ühtegi teadet, midagi ei juhtunud.
  * **V:** Use Case'is toodud funktsionaalsus pole veel implementeeritud.

### Muud bugid
* Aruandlus -> unikaalseid kliente -> vajuta mingi labeli peal olevat x nuppu -> t.chipData.concat is not a function.
  * **V:** Aruandluse funktsionaalsus pole veel implementeeritud.
* Aruandlus -> lae alla CSV -> kui vajutad siis page refreshib aga faili ei tule.
  * **V:** Aruandluse funktsionaalsus pole veel implementeeritud.
* Varundus -> laealla db backup -> kui vajutad siis midagi ei juhtu.
  * **V:** Varunduse funktsionaalsus pole veel implementeeritud.
* Admini staatust ei saa eemaldada.
  * **V:** Ei vasta täielikult tõele. Iseenda admin staatust ei saa eemaldada - põhjuseks, et ei tekiks olukorda, et süsteem jääb kellegi vea tõttu ilma administraatorkasutajata.
* Puudub sisendi kontroll. Email ei pea vastama emaili standardile, number saab olla täht, ID, Telo nr ja isikukoodi saab negatiivseks scrollida, …
  * **V:** Hea tähelepanek. Parandatud seoses issuega #61.
* Sisendit ei kontrollita paljudes kohtades. Nt. /api/create_incident.php, saadan tühja json objekti, tagastatakse 200 OK.
  * **V:** Sisendit kontrollitakse piisaval määral, et vältida võimalikku pahatahtlikku tegevust andmebaasi vastu ning et teavitada kasutajat võimalikest vigadest. Süsteem ei pea suutma käituda korralikult arbitraarse sisendi korral, mida kasutaja ei saa saata.
* Sama kasutaja tekitamine mitu korda tagastab 200 OK. Kui kasutaja on juba olemas, tuleks tagastada 4xx.
  * **V:** Hea tähelepanek. Parandatud praeguses rakenduse versioonis.