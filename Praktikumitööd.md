# Praktikumiülesanded

## Diagrammid (8. mai)
Põhiobjekti "mäng" olekudiagramm (inglise keeles).

[[https://github.com/anddero/ajukraanid/blob/master/img/Game State Diagram.PNG|alt=Game State Diagram]]

Tegutsejate tegevusdiagramm.

[[https://github.com/anddero/ajukraanid/blob/master/img/Tegevusdiagramm.png|alt=Tegevusdiagramm]]

## Kasutajakogemuse test (A/B testi alternatiiv) (01. mai)
Lasime oma sõpradel ja tuttavatel mängida mängu ning olla nii hosti rollis kui ka mängija rollis. Mängu ajal ja peale mängu andsid sõbrad/tuttavad oma arvamuse mängu kohta: mis oli hästi, mis oli halvasti.

Hästi:
* Mäng on hea.
* Mäng on kiire.
* Mäng on kergesti arusaadav.
* Mäng on ilusate värvidega ja atraktiivne.
* Mäng on naljakas.
* Küsimused on naljakad, lihtsad ja kõigile arusaadavad.
* Mäng on sõbraliku välimusega.
* Lõbus seltskonnamäng.
* Huvitav taust.
* Huvitav mängustiil.

Halvasti:
* Küsimuse fondi suurus on liiga väike. Raske on seda kaugelt näha.
* Küsimus on ainult hosti vaates. Juhul, kui seda on hosti telekast/arvutist/projekteeringust halvasti näha, siis on raske mängida.
* Puudub info mängu lõppemise kohta. Osa mängijaid jäi ootama neljandat küsimust, osa arvas, et mäng läks katki.
* Lõpuvaates puudub link menüü peale, et saaks mängu uuesti mängida.
* Kui juhuslikult tuli kaks korda järjest sama küsimus, siis mängijad olid segaduses. Et kas küsimused ei vahetu või kas mäng on katki.
* Disaini annab parandada.
* Mäng on pigem tehniline kui tunnetuslik (kommentaar punktisumma tulpdiagrammidena kujutamise kohta).
* Kirjavead.
* Kohati segane.
* Vähe arendatud.
* Hosti vaates on taimer vasakul üleval nurgas, kuigi samas vaates on see ka lehe keskel olemas. Et topelt.
* Host võiks saada ise koostada küsimusi.
* Nupule vajutades tekib "border".
* Valikute kohal hiirt liigutades need suurenevad ühtlaselt. Valikute kahanemine võiks ka olla ühtlane.

## Rakenduse turvatest (24. aprill)
### SQL Injection
Meil kõik päringud andmebaasist on POST requesti JSON sisu järgi, seega tegime niimoodi.

1. Tegime uue mängu.
```
{
	"Action": "CreateGame"
}
```
Saime mängu koodiks: 2210.

2. Proovisime ühineda mänguga sellise nimega, kus on sees SQL Injection.
```
{
	"Action": "JoinGame",
	"Code": 2201,
	"Name": "nimi' or '1'='1"
}
```
Seda päringut esimest korda saates ühineb sellise nimega mängija mänguga.

Teist korda saates ütleb backend, et ei saa ühineda, sest sellise nimega mängija juba eksisteerib.

3. Tegime päringu mängijate nimekirja järele.
```
{
    "Action": "GetPlayers",
    "Code": 2201
}
```
Ning saime vastuseks:
```
{"Action":"GetPlayers","Players":["nimi' or '1'='1"]}
```

Seega SQL Injectionit teha ei saa. Spring Boot kaitseb selle vastu automaatselt, kuna meil erilisi käsitsi kirjutatud päringuid ei ole.

### Teistele kasutajatele ligipääs
Meil saab igaüks võltsida päringuid teiste mängijate eest, sest päringus on alati kaasa mängija nimi ning see on ainus viis, kuidas backend autoriseerib päringu. Turvalisus selle vastu tuleb 3. iteratsiooniks. Loodetavasti.

### Muud turvariskid
Meil ei ole rohkem turvariske, backendis on `Guard` moodulis need eelmiseks iteratsiooniks juba kõrvaldatud.

## Teine retrospektiiv (21. aprill)

### STOP
* Ei täitnud kõiki ülesandeid: üksustestid ja HTTPS.

### LESS
* Halb ajaline jaotus. Peaks tegema jooksvalt kogu aeg midagi natuke, mitte suurte pausidega suuri asju.
* Palju rõhku on pandud disainile ja välimusele, vähem funktsionaalsusele.

### MORE
* Peaks rohkem kokku saama ja läbi arutama.
* Wikipedia on korrastatud ja dokumentatsioon normaalne. Seda võiks sellisena hoida.
* Tegeleme pidevalt kogu stackiga, mitte ainult mingi kindla kihiga sellest.
* Backend sai korralikult refaktoreeritud, teeme refaktoreerimisi pidevalt ja tihedamini.

## KEEP
* Kogu stack sai ilusti üles laetud pilve.

### START
* Aega pole, peame aega otsima.
* Ühiskasutatava testkeskkonna võiks üles seada, eraldiseisvalt toodangukeskkonnast.
* Pidevkooste testid ja piirangud GitHubis luua.
* Integratsiooni- ja regressioonitestid.
* Mock testid.

## Gradle Task (18. aprill)
Loodud projekti jaoks Gradle task nimega `backupFatJar`, mis on ka *dependency* taskile `assemble`. Seega iga kord, kui tehakse `gradle build` või `gradle assemble`, siis enne uue .jar-faili ehitamist luuakse tagavarakoopia eelmisest eraldi kausta koos ajatempliga.

## Mida saaks automatiseerida (18. aprill)
* Frontendi automaatne üleslaadimine testkeskkonda (AWS) pärast buildimist.
* Enne frontendi üleslaadimist endistest failidest backupi loomine (.tar archive).
* Backendi automaatne üleslaadimine testkeskkonda ning eelmisest versioonist backupi loomine.
* Integratsioonitestide jooksutamine Jenkinsis automaatselt pärast uue buildi loomist (pidevkooste).

## Sprint Burndown Chart (29. märts)
Ennustatud tunde kokku 1. ja 2. iteratsiooni vahel ~94.
[[https://github.com/anddero/ajukraanid/blob/master/img/burndown.png|alt=Burndown]]

## Retrospektiiv (13. märts)

### STOP
* Andmebaasi ei sünkroniseerita eraldi lõimes. Lugemisoperatsioonid tulevad nüüd otse mälust ning kirjutamisoperatsioonid uuendavad koheselt andmebaasi.
* Nils tegi JSON requestid algul vales formaadis, saime selle korda, enam ei juhtu.
* Oli konflikt frontendi koodi ülesehituses, saime lahendatud selle.

### LESS
* Wiki (jah see sama siin) on suht arusaamatu struktuuriga spagett. Teeme selle varsti korda.
* Andero tegi enamiku suht viimastel nädalatel, peaks iga nädal natuke töötama.

### KEEP
* Aivari frontendi koodi ülesehitus jääb samaks.
* Koos oleme piisavalt arutanud ja arutame ka edaspidi.

### MORE
* Tegime kohe esimeseks iteratsiooniks kogu töötava stacki (pinu). Teeme teiseks iteratsiooniks kogu korraliku MVP ka.
* Asjad liiguvad ja oleme graafikus, aga võiks ette jõuda.

### START
* Aega pole, peame alustama aja leidmist.
* Pole kuskile üles laadida kogu projekti (serverit, kuhu kõik saaks ligi veebiliidese testimiseks). Peame selle leidma.

## Vahearuanne (27. veebruar)

### Lühiülevaade
Projekti front-end ja back-end saavad omavahel suhelda HTTP päringute kaudu JSON sõnumeid vahetades. Mänge saab luua ning mängijad saavad mängudega ühineda, kogu andmebaas on hetkel mälus ning kaob programmi seiskamisel. Veel on vaja luua taustaprotsess, mis sünkroniseerib mälus olevat andmebaasi füüsilise MySQL andmebaasiga ning front-end'i on vaja luua ka nö lobby vaade, kus kuvatakse mänguga ühinenute nimekiri.


### Probleemid

* [Lahendatud 26. veebr] AJAX päringutele saadud vastuseid ei olnud võimalik lugeda Response objektide seest.
* [Lahendatud] Kuidas peaks toimuma mälus oleva andmebaasi sünkroniseerimine füüsilise MySQL andmebaasiga. (Toimub taustal automaatselt ning iga päringu peale käivitatakse eraldi lõimes protsess, mis viib muudatuse läbi SQL päringuga.)

### Raport tehtud töödest
* Kõik koos - pandud paika JSON päringute struktuur, mille abil front-end ja back-end suhtlevad.
* Nils - backend saab HTTP requestide peale tekitada mänge, nende mängudega saab liituda, kui liituda ei saa, tagastab backend API vastava teada mis on meie documentatsioonis kirjas.
* Andero - MySQL server on üles seatud ning loodud on tabelid `players` ja `games`, koos vajalike välisvõtmetega. MySQL andmebaasitabelitele vastavad Java klassid on loodud `database` paketti.
* Aivar - Valmis on mängu loomise vaade, mänguga ühinemise vaade ja menüü. Mängija saab liituda luua mängu ja liituda mänguga. Suhtlus backendiga toimub JSON päringute kaudu. Lõpptulemusena jõuab mängija lobby-sse või vale koodi puhul kuvatakse talle veateadet.
### I iteratsiooni kasutuslood
* Mängu host soovib luua uut mängu. Vajutab esilehel vastavale nupule ning talle kuvatakse uue mängu kood, mille abil mängijad saavad ühineda, ning ka nimekiri ühinenud mängijatest (`lobby` vaade).
* Mängija soovib mänguga ühineda. Vajutab esilehel vastavale nupule, misjärel sisestab oma mängijanime ja mängu koodi. Mängija lisatakse mänguga ühinetute nimekirja ning seda sama nimekirja näeb oma seadmest ka mängija.

**Kõik vastavad task'id on Trellos (allpool link).**

### 5 lean põhimõtet, mida järgima hakkame
* Vähendame prügi: ei kirjuta ebavajalikke funktsionaalsuseid või ebavajalikult keeruliselt lihtsasti saavutatavat asja.
* Austame inimesi: Saame tiimis omavahel läbi ja kujundame mängu mängijale mõeldes.
* Loome kvaliteeti: Pidev areng ja tagasiside.
* Kiiresti produkti loomine: Loome lihtsa aga toimiva mängu ning lisafunktsioonidele keskendume siis, kui selleks vaba aega tekib. See ei tähenda et peaks rämedalt ületunde tegema vaid seda, et alati tuleks kiiresti valmis saada MVP ja siis kliendi tagasiside põhjal seda edasi arendada.
* Loo teadmisi - tehke code review-d, **dokumenteerige**, tehke wikit, kommenteerige koodi, jagage teadmisi. Tehke tööd nii, et peale selle tegeimist saate endale väärtuslikke lisateadmisi juurde.
