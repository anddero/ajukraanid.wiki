# Main Information

## News:
* [Mar 20th, 2018] Backend REST API is successfully running in AWS and publicly accessible with IP `18.220.101.130`
* [Feb 26th, 2018] Decided not to use routing (sub-pages) for the Vue front-end.
* [Feb 21st, 2018] Decided to use `org.json` library instead of Google's `gson` for JSON parsing.
* [Feb 16th, 2018] Decided to use Vue instead of Aurelia.

## Links that may be relevant:
* Tasks: https://trello.com/invite/b/PBw4PIXQ/8dea8db36336f92e4e39c08fad8ef62e/ajukraanid

## Meetings
* [Feb 26th, 2018] https://docs.google.com/document/d/1XXBXNRyaNF9Lzpo4hAIwZ8KbkPT3GIeA3-0iBOrNL40/edit?usp=sharing

## List of older documents:
* JSON API messages structure initial agreement (created Feb 16th, 2018): https://docs.google.com/document/d/1erM992L6rel69VpvuuBZUjGbyLzvQiEfoj74RYLnVjU/edit?usp=sharing
* Project initial plan (created Feb 12th, 2018): https://docs.google.com/document/d/1hVhyyuPHWNiXf8cuMcf1pd2ku63RmRehRQ1JDKXn8Y4/edit?usp=sharing

**More and improved documentation on the project may be found in the `docs` directory.**

# Praktikumiülesanded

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
