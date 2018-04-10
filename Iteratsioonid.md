# 2. iteratsiooni aruanne

## Mis on meie toode lühidalt
Online meelelahutuslik peomäng, mis on eelkõige mõeldud mängimiseks ühes ruumis paiknevatele gruppidele suurusega 3-8 inimest.

## Kuidas toimub mängimine
### Eeldused mängimiseks
Kõik osalejad kasutavad mängimiseks oma internetiühendusega seadet, milles olevat mängu seisu nad teistele mängijatele ei näita, kuid oleks vaja ka "host" seadet, suurema ekraaniga, mida kõik mängijad näevad.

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

Aivar: Ilus disain, animatsioonid.

Nils, Andero: Veebiliides küsimuste andmebaasi redigeerimiseks.

Kõik: Kui jõuab.
Statistilised vidinad andmebaasi andmete kohta. Turu uuring statistiliste vidinate nõudluse suhtes.
Mängijad saavad pärast mängu lõppu küsimusi hinnata.
