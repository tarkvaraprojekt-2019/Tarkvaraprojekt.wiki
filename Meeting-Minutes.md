## Meeting one (17/09)

Our team is going to build a modern web app on your rented servers in the zone environment. 
The main goal of the web app is to be a data entry tool for women's support centres. The tool will streamline the data entry and move it towards being more easily manageable and less error prone. 

For that goal we shall design a web application, runnable on laptops and tablets. 

We shall create a user system that can: 
* have per user access controls
* admin accounts for managing read/write rights and creating/deleting users
* authenticate users using username/password combination (and maybe smart-id in the future)
* be in Estonian

We shall allow easy search for victims based on their national ID, name, phone number and e-mail address. 

For the main goal of the application, data entry, we will create a system that can handle accidental browser closures, internet loss and accidental submissions. The form will be limited in expressiveness to avoid input errors. All the data that the system collects will be exportable as csv or as a predefined report. 

We established that the main users of the web application will be counsellors and their admins.

The established communication channels are email, meetings or Viber.

The database must handle approximately 50 000 rows, with more increasing each year. 

## Meeting two (26/09)

* We talked through our functional requirements with the client. The client thought the requirements were sufficient and that it described what they were expecting of the application.
* We showed the client our initial prototype. The client was overall impressed, but suggested that we should use the color scheme of the women's support centre.
* Initially the application was supposed to restrict certain users from viewing victims that were not in the user's district. Upon closer examination we decided with the client that this was ultimately not neccessary and that we can start development without this requirement.
* The client gave more detailed explanation about generating statistics and reports: reports should be able to be created on an attribute basis (the user is able to choose what attributes to put in the report). The reports should not be generated automatically periodically (monthly), because the time period when the data is inserted into the database varies each month.
* The client agreed to give us some test data and if possible, the Excel file where all current incident data is stored.

## Meeting three (18/10)
Märkmed on ainult selleks, et rääkida asjadest, mis muidu tabelisse ei mahu. Väga head värvid ja otsimine. 

Kas see on siis koguinfo, mis te kliendi kohta salvestate?
* Põhiliselt otsitakse perekonna nime järgi ja telefoni numbri järgi

Kas peaks keelt jm sellist panema inimese enda info alla, mitte juhtumi kohta?
* Ei. Pole tähtis. Võib olla ka juhtumi all. 

Siin tabelis saab olla ainult üks juhtum, aga süsteemis saab olla mitu. Kui me teeksime automaatsed csv import'i, siis tekib probleem, et me ei suuda leida, milliseid muudeti ja millised on uued, sest pole unikaalsust juhtumitel. 
* Ei ole vaja csv importimist vaja teha. 

Kas teiste regioonide andmed lähevad ka sissekandmisele?
* Te teete seda manuaalselt, ei tule automaatset tabeli sissekandmist. 

Korduvus
* Me täidame automaatselt korduvuse veeru. (ei ole vaja manuaalselt sisetada)

Tärniga lahtritest läheb ekstra informatsioon märkustesse. 
* Mõnikord pole teada. Ei ole vaja teha sinna valikut. 

Rahastus tuleb ühekordne info, mitte sessiooni põhine. 

Tugikeskuse piirkond on alati määratud. 
* Mis on veel alati määratud?
  * Juhtumi lühikirjeldus
  * Kuupäev

Teiste organisatsioonidega on alati 1 või 0. 

Metadata peab salvestama
* Mis kasutaja muutis. 
* Mida ta muutis?

SKA'le tahetakse kahte tabelit:
* Ühe kuu aruanne on tegelikult table export. 
* Kasutajate andmed

## Meeting four (21/11)
Üldiselt on kõik "super". Sisselogimise, juhtumite ja sessioonide lisamise ja muutmisega ning CSV exporidga ollakse rahul.

Kuupäev ja juhtumi lühikirjeldus sessiooni jaoks on okei. Võiks ka aja panna. Rohkem pole vaja, aga võib.  
Juhtumeid ei tule ühe kasutaja jaoks palju erinevaid, nii et nende läbiklõpsimine on okei - kui tabelisse kasulikku informatsiooni ei mahu.

Layout võib kompaktsem olla kui saab, aga võib tulla nii nagu tuleb.

Vajadusel saab lasta paaril rakenduse tegelikul kasutajal rakendust testida.

Aruanded on ainult sisemiseks kasutamiseks, nii et neid võib ka näidata brauseris - ei pea alla laadima, aga võib.

Nõustuti hakata rakendust kasutama paralleelselt exceli täitmisega, et tuleksid välja võimalikud vead/probleemid.