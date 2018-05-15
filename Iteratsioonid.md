# 3. iteratsiooni aruanne

## Sprint Burndown Chart (15. mai)
### Kuidas graafikust aru saada
* Punane - ideaalne lineaarne graafik.
* Sinine - tegelik graafik.
* Kollane ja roheline - teljed, mis läbivad nullpunkti (1, 0).
* Iga punkt graafikul tähistab x-telje järgi päeva algust (kell 00:00).
* Eelviimane punkt: 14. mai 00:00
* Viimane punkt: 15. mai 12:00 (kaitsmise aeg, tegime ka tööd täna)

### Graafik ise
Ülesandeid kokku 2. ja 3. iteratsiooni vahel: 29.

[[https://github.com/anddero/ajukraanid/blob/master/img/Burndown3.png|alt=Burndown]]

## Diagrammid

### Andmebaasi diagramm

Kuidas aru saada:
* Sinisega on tähistatud objektid, mis on seotud ühe konkreetse tegutsejaga ning mille olekut tegutsejad otseselt kontrollivad.
  - **games** - seotud mängu *host*iga
  - **players** - seotud mängijaga
  - mõlema kontrollimiseks on vajalik *token*
* Kollasega on tähistatud objektid, mis on vajalikud mängimise protsessi loogika realiseerimiseks.
  - **questions** - küsimused, mis valitakse andmebaasist automaatselt mängu loomishetkel
  - **answers** - mängijate poolt antud vastused küsimustele
  - **evaluations** - mängijate poolt antud hinnangud teiste mängijate vastustele
* Valgega on tähistatud objektid, mis on andmebaasi administreerimise alamsüsteemi realiseerimiseks ning pole otseselt seotud mängimise etapiga.
  - **plain_questions** - küsimuste andmebaas, mida saab läbi administraatori paneeli muuta ja uuendada
  - **application_users** - administraatorite poolt käsitsi registreeritud kasutajad, kes pääsevad ligi administraatori paneelile

[[https://github.com/anddero/ajukraanid/blob/master/img/Database.png|alt=Database]]

### Vue komponentide diagramm

Vue komponendid ja routeri lingid.

[[https://github.com/anddero/ajukraanid/blob/master/img/VueComponentRoutingDiagramm.PNG|alt=VueComponents]]

### Mängu kui põhiobjekti olekudiagramm
Diagramm näitab, missugustes olekutes saab mäng olla ning missugused (automatiseeritud või manuaalsed) protsessid olekumuutuseid põhjustavad.

[[https://github.com/anddero/ajukraanid/blob/master/img/Game%20State%20Diagram.PNG|alt=GameStateDiagram]]

### Tegevusdiagramm
Diagramm näitab, missugused tegutsejad on seotud rakendusega (8. mai 2018 seisuga) ning missuguseid tegevusi nad teha saavad.

[[https://github.com/anddero/ajukraanid/blob/master/img/Tegevusdiagramm.png|alt=Tegevusdiagramm]]

## Tagasiside küsitluse kokkuvõte

Enamikel tekib tunne, et kõik on katki, kui nuppudele vajutamisel mitte midagi ei juhtu. Probleem on selles, et backendist tulevad veateated peaks olema mängijatele nähtavad, vastasel juhul tekib tunne, et nupud ei tee midagi.

Prooviti pommitada backendi igasuguste huvitavate mängijate nimedega:
* `rm -rf`
* `<script>alert("hi")</alert>`
* `' or '1'='1`

Kõiki neid kuvas frontend ilusti ja normaalselt, ilma kahju tekitamata.

Mainitakse tihti, et see on nagu mingi mäng Jackboxist. Mõeldakse selle all mängu Quiplash, millest originaalselt sai selle mängu idee.

Positiivne:
1) Tore seltskonnamäng.
2) Naljakad küsimused.
3) Värvid on head ja disain kah.
4) Lihtne.
5) Väga dimm disain, küsimused ja vastused jooksid sujuvalt ja kõik oli arusaadav.
6) Nupud muutuvad sujuvalt suureks.
7) Esileht on päris stiilne.
8) Taust ja disain mulle meeldib, väga päikeseline ja positiivne.

Negatiivne:
1) Vastajad võiks küsimusi näha oma aknas.
2) Lühike.
3) Segadus hosti tähtsuse osas.
4) Küsimus võiks olla esiletulevam.
5) Aeglase netiga laeb pilte kaua
6) Admin paneeli kirja on all raske näha
7) Valge valgel taustal
8) Start Game nupp ei tööta
9) Kui uuesti lehekülg laadida, siis redirectitakse kohe vanasse mänguseanssi.
10) Nupud võiks ka sujuvalt väikeseks tagasi muutuda.
11) Suurel ekraanil on kogu sisu üleval keskel ja suur osa pinnast on tühi.
12) Administraatori paneelis inimese pilt ja sisendikastid on liiga välja venitatud.
13) Miks on vaja "Confirm" eraldi vajutada "Start Game" peale?
14) Lobby vaates on mängu kood liiga vasakul, ei hoia keskele.
15) Join Game lehel comic sans on veits jarring, aga see on maitse asi.
16) Join ja Back nupud on sama suured kui pealkiri, võiksid olla väiksemad.
17) About leht on mõttetu, inimesed ei loe manuaale. Enne mängu alustamist võiks olla ära seletatud kõik.
18) Pärast mängu alustamist inimeste nimekirja näitamine võtab liiga palju aega.
19) Nupule vajutades tuleb kole kastike ümber.
20) Tühja input lahtrit saab vastusena submittida.
21) Results lehel võiks ka olla liikuv taimer, et ei oota lihtsalt tühja.
22) Unregister asemel võiks olla Remove.
23) Graafikul pole vaja mouse-over asja, midagi see value ei ütle selle juures.

Ettepanekud:
1) Kui mäng on loodud või mänguga ühinetud, võiks saada tagasi esialgsesse vaatesse ka minna ning seega lahti ühendada ennast olemasolevast mänguseansist.
2) Võiks olla mingi juhend, kuidas äppi kasutada, lühidalt.
3) Sisendväljadel võiks olla placeholderitena näiteväärtused. Ning üleüldse kõikidel input väljadel võiks olla label-id.
4) Võiks olla igal pool kirjas, et palun kõik väljad täita, kuna kõik väljad on igal pool kohustuslikud.
5) Mängijate nimekirja ees võiks olla mingisugune label "Players".
6) Teiste inimeste järgi ootamisel võiks ka olla liikuv taimer.
7) Kõik "back" nupud võiks olla lihtsalt väike nooleke lehe üleval servas.

## Mida tegime siiamaani 2. ja 3. iteratsiooni vahel (suuremad ülesanded)

### Mobiilivaade

Nüüd on võimalik mängu mängida ka mobiiliga.

### Punktid graafikuna

Tulemusi näidatakse mängu jooksul nüüd mitte aind numbritena, vaid ka graafikuna.
Lisaks näidatakse kogu mängu koondseisu, mitte ainult viimase roundi seisu.

### Countdown

Mängijad näevad nüüd, kui palju aega on mingi tegevuse jaoks jäänud. Jookseb taimer sekunditega.

### Administraatori paneel

Mängu administraatoritel on võimalik sisse logida ning küsimuste andmebaasi muuta.

### Häkkerite kaitse

Iga mängijaga ning ka mängu host masinaga on seotud unikaalne *token*, mille abil autoriseeritakse kõik päringud võltsimise kaitseks.

### Kõvasti rohkem dokumentatsiooni

Dokumentatsiooni on ohtralt juurde tekitatud.

## Iga tiimiliikme eraldiseisvad panused

### Aivar
* Tokenitega turvalisuse frontend arendus
* Mobiilivaade
* Mänguga taasühinemine pärast sessiooni katke(sta)mist
* Vajalike mänguandmete hoiustamine brauseri kohalikus andmebaasis
* Veateadete kuvamine

### Nils
* Mängu koondtulemused graafikuna
* Administraatori paneel (backend + frontend)
* Taimeri kuvamine
* Sisse logimise võimaldamine (backend + frontend), sh Spring Security
* Veateadete kuvamine

### Andero
* Tokenitega autoriseerimine võltsimise takistamiseks
* Taimer (backend), sh mängu raundide vahele jätmine, kui kõik (kes saavad) on vastanud
* Küsimuste andmebaasi muutmise tugi
* Dokumentatsioon
* Deployment, skriptid (sh automaatne backup, logid, jms)
* Backend ja API testid

# 2. iteratsiooni aruanne

## Mis on meie toode lühidalt
Online meelelahutuslik peomäng, mis on eelkõige mõeldud mängimiseks ühes ruumis paiknevatele gruppidele suurusega 3-8 inimest.

## Kuidas toimub mängimine
### Eeldused mängimiseks
Kõik osalejad kasutavad mängimiseks oma internetiühendusega seadet, milles olevat mängu seisu nad teistele mängijatele ei näita. Oleks vaja ka ühte "host" seadet, suurema ekraaniga, mida kõik mängijad näevad. "Host" seade ei ole seostatud ühegi konkreetse mängijaga, vaid on mõeldud mängust ülevaate andmiseks kõigile osalejatele ning alguses ka mängu loomiseks ja alustamiseks.

### Mängu loomine
"Host" seadmes luuakse uus mäng, saades vastu unikaalse neljanumbrilise mängukoodi, mille abil mängijad saavad mänguga ühineda.

### Mängus osalemine
Mängijad ühinevad mänguga, sisestades unikaalse mängukoodi ja oma mängijanime. Viimane on mängu vältel teistele nähtav, kuid seda ei seostata automaatselt osalejaga mitte mingil viisil. Seega peaks see olema valitud selline, et sobib teistele näitamiseks, kuid tagab ka anonüümsuse, et punktide saamine teistelt mängijatelt oleks ausam.

### Mängu alustamine
"Host" seadmes on näha kõikide ühinenute nimekirja, sealt saab ka vajadusel osalejaid eemaldada. "Host" seadme kaudu on võimalik mängu alustada, misjärel kogu mängu kulgemine on automaatselt kontrollitud serveri poolt ning "host" seadme roll on ainult mänguga seonduva info, nagu mängijate punktid, kuvamine.

### Mängimine
Pärast mängu algamist näidatakse "host" seadmes ühte küsimust, millele kõik mängijat oma seadme kaudu saavad vastata. Et mäng oleks meelelahutuslik ja lõbus, on küsimused valitud kummalised ning nendele oodatavad vastused võiksid olla ka huvitavad ja naljakad. Mida rohkem antud vastus teistele mängijatele meeldib, seda rohkem saab vastuse andnud mängija punkte.

Kui kõik osalejad on oma vastuse andnud või vastamiseks antud aeg on otsa saanud (~30 sekundit), siis kuvatakse igale mängijale vastusevariandid, mille hulgast on tal võimalik valida oma lemmik (nt mis oli kõige nutikam ja/või naljakam). Vastusevariantide hulgas ei näidata mängija enda vastust, sest endale ei saa punkte anda.

Kui kõik on oma lemmiku valinud või valimiseks antud aeg on otsa saanud (~30 sekundit), siis näitatakse korraks hetke mängutulemust ehk kui mitu punkti keegi mängijatest on kogunud, järjestatult kahanevalt.

Vahetulemust näidatakse umbes 10 sekundit ning seejärel algab mängimise protsess otsast peale järgmise küsimusega.

Kui kõikide küsimustega on mäng läbi mängitud, näidatakse lõpptulemust ning mäng on läbi. Võitja on kõige rohkem punkte kogunud mängija.

## Sprint Burndown Chart (10. aprill)
### Kuidas graafikust aru saada
* Punane - ideaalne lineaarne graafik.
* Sinine - tegelik graafik.
* Kollane ja roheline - teljed, mis läbivad nullpunkti (0, 0).
* Iga punkt graafikul tähistab x-telje järgi päeva algust (kell 00:00).
* Eelviimane punkt: 10. aprill 00:00
* Viimane punkt: 10. aprill 12:00 (kaitsmise aeg, tegime ka tööd täna)

### Graafik ise
Ennustatud tunde kokku 1. ja 2. iteratsiooni vahel ~94.
[[https://github.com/anddero/ajukraanid/blob/master/img/SpringBurndownFinal.png|alt=Burndown]]

## Mida tegime pärast 1. iteratsiooni siiamaani

### MVP (Minimal Viable Product)
Toote põhifunktsionaalsus on täielikult valmis ja töötab, sh kasutajaliides, mänguloogika ja andmebaas.

Lisatud funktsionaalsus (kasutajalood):
* Mänguga ühinenute nimekirja vaatamine - ooteruumis on näha mänguga liitunud inimesi.
* Mängijate eemaldamine ooteruumis - kui mänguga on liitunud keegi tundmatu näiteks, siis saab ta nö kickida.
* Küsimustele vastamine - mängija saab esitada oma vastuse mängu poolt esitatud küsimusele.
* Vastuste hindamine - mängija saab valida teiste osalejate vastuste seast oma lemmiku.
* Tulemuste näitamine - mängija näeb mängijate edetabelit kõikide hetke punktiseisuga.

### Pilv
Mängu server (backend) koos MySQL andmebaasiserveriga töötab AWS-i (Amazon Web Services) Ubuntu virtuaalmasinas.

Veebiliides (frontend) on laetud üles TTÜ masinasse dijkstra.

### Refaktoreerimine
Kogu Java kood sai refaktoreeritud, järgides Clean Code printsiipe.

Samuti said koodis esinevad konfigureeritavad parameetrid viidud välisesse konfiguratsioonifaili, s.t toodet ei pea re-buildima, et mõningaid mänguga seonduvaid parameetreid muuta, vaid piisab konfiguratsioonifaili sisu muutmisest.

### `Guard` moodul
Mänguloogika sai osaliselt eraldatud klassi `Guard`, mis kontrollib enne mänguseisu muudatust muudatuste tegemiseks vajalike tingimuste täidetust.

### Korralik logimine
Backendile on üles seatud korralik logimine `slf4j` abil ning ka Spring Boot poolt koostatud logid on suunatud läbi `slf4j`. Kõik logid kirjutatakse ühte faili, kasutades `debug`, `trace`, `warn` ja `error` tasemeid.

### Mängude arhiveerimine
Kõik mänguseansid aeguvad teatud aja jooksul, mis on konfiguratsioonifailis kirjas. Aegunud mängude unikaalseid koode saab taaskasutada, seega enam ei saa kunagi jagatavad aktiivsed koodid otsa.

### Ühiktestid
Mõningad Java klassid said ühiktestidega kaetud.

## Iga tiimiliikme eraldiseisvad panused
### Andero
* AWS-i virtuaalmasina ülesseadmine
* Dokumentatsiooni kirjutamine
* Lõpliku andmebaasi projekteerimine
* Andmebaasiga seonduva Java koodi realiseerimine
* Java mänguloogika koodi refaktoreerimine, täiendamine, parandamine
* Korralik logimine
* `Guard` moodul
* Mängude arhiveerimine
* Ühiktestid
* SSL-i peale seadistamine

### Nils
* Backend mänguloogika
* Täiesti uus Vue.js frontendi baas.
* Esialgne JSONi versioon(mis sai andero poolt refactorit)

### Aivar
* Frontend mänguloogika.
* Üleminek uuele Vue.js frontendi baasile.
* Uuele frontendi baasile stiili tegemine.


## Missugused probleemid jäid lahendamata
* Ühiktestid ei kata täielikult Java koodi.
* Turvalist ühendust ei kasutata (HTTPS), vaid kogu stack on plain HTTP peal.

## Mis on veel teha jäänud 3. iteratsiooniks
### Plaanijärgsed asjad
* Veebiliidese disaini viimistlused, ilustused, animatsioonid.
* Veebiliidese kaudu mängu küsimuste andmebaasi muutmise võimaldamine.
* Mängijad saavad ise küsimusi luua mängu jaoks, kui tahavad, sel juhul ei valita andmebaasist suvaliselt.
* Mängija nimi ja mängu ID salvestakase brauseri local storagesse juhuks, kui brauser crashib, internet kaob ära või arvuti crashib. Siis on võimalik uuesti mänguga liituda (juhul kui mäng ikka veel käib).
* Mobiiliversioon.

### Kui jääb aega üle
* Statistilised vidinad andmebaasi andmete kohta. Turuuuring statistiliste vidinate nõudluse suhtes.
* Mängijad saavad pärast mängu lõppu hinnata olemasolevaid küsimusi ja võib-olla ka lisada küsimusi juurde.

# Esialgne iteratsioonide plaan

## Iteratsioon I

Aivar: Töötav algeline kasutajaliides ja andmevahetus serveriga.

Kõik: Sõnumivahetuse JSON formaat.

Nils: Töötav veebiserver ning ühilduvus Java rakendusega.

Andero: Andmebaas ning ühilduvus Java rakendusega. Pilve?

Funktsionaalsus:
Saab luua uut mänguinstantsi, mille vastu saab koodi.
Saab sisestada koodi ja registreerida mängija nime (veebiliidese kaudu).

## Iteratsioon II

Aivar: Töötav kasutajaliides.

Nils: Töötav mänguloogika ja server.

Andero: Turvalisus ja lõplik andmebaas.

Kõik: Küsimuste loomine confi faili.

Funktsionaalsus:
Ooteruum HOST-i vaates, kus on näha mänguga liitunuid.
Mängu alustamine.
Küsimustele vastamine.
Vastuste hindamine.
Tulemuste näitamine.
Mängu lõpetamine.

## Iteratsioon III

Aivar: Ilus disain, animatsioonid, lisafunktsionaalsused frontendile (näiteks local storage).

Nils, Andero: Veebiliides küsimuste andmebaasi redigeerimiseks.

Kõik: Kui jõuab.
Statistilised vidinad andmebaasi andmete kohta. Turu uuring statistiliste vidinate nõudluse suhtes.
Mängijad saavad pärast mängu lõppu küsimusi hinnata.
