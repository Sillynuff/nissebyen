# Slik bygger jeg en by sammen med AI
Jeg har ikke skrevet koden til Nissebyen selv. Her er hva jeg gjør, hva AI-en gjør, og hvorfor det står en skrikende geit på et høylass.

Den 25. november lå den første Nissebyen klar. Den hadde juletre, klokketårn, postkontor og en ring med pepperkakehytter, og koden var på knapt 6 000 linjer. I dag er den på nærmere 200 000.

Filmen viser byen vokse, én dag av gangen. Vil du heller se hele forskjellen med en gang, kan du dra i bildet:

:::sammenlign Sammenlign torget 25. november og 21. desember
![Torget 25. november: et enkelt juletre, et lavt klokketårn, noen boder og små hytter](/bilder/verkstedet/torget-for.jpg "25. november")
![Torget 21. desember: et snødekt juletre med gaver, et høyt klokketårn, flere boder og nisser, og fjell i bakgrunnen](/bilder/verkstedet/torget-etter.jpg "21. desember")
:::

*Samme sted og samme kameravinkel. Innbyggerne er oppdiktet: I filmen flytter de inn litt etter litt, og fra 12. desember, da det ble mulig, bygger de på i høyden. Skogen har jeg holdt i ro, så den ikke hopper fra dag til dag. Resten er byen slik den var hver dag.*

## Det begynner gjerne med en setning

I desember fikk jeg en skrikende julegeit i Secret Santa på jobben. Den 18. desember klokka 11.53 skrev jeg dette til Claude:

> Jeg fikk Screaming Christmas Goat i Secret Santa-gave 😄 Noe tilsvarende må inn i Nissebyen, hvor den skriker hvis du interagerer med den. Make it so!

Claude sjekket hva som fantes fra før, hentet referansebilder av geiter og bygde modellen i kode. En halvtime senere var den første Skrikebukken klar til å prøves, i rød strikkegenser med selburoser.

Skriket var det verre med. Lyden var også laget i kode, av en AI som måtte innrømme: «Jeg har ikke kunnet høre den selv.» Så da ble jeg lydregissør. Først ba jeg om et skrik som var mer rælete og høylytt. Så måtte det være *mye* høyere pitch. Til slutt fant jeg et passende hyl i lydbiblioteket til ElevenLabs og sendte over fila.

Klokka 13.18 sto geita på høylasset ved Låven, klar for alle i byen.

<video controls playsinline preload="none" poster="/bilder/verkstedet/skrikebukken.jpg" src="/bilder/verkstedet/skrikebukken.mp4" aria-label="En nisse ser opp på Skrikebukken, som kaster hodet bakover, skriker og tygger videre"></video>

*Skru på lyden. Eller la være, hvis du sitter i åpent landskap. Skriket er fra ElevenLabs.*

Samme ettermiddag ba jeg om en finpuss, der ristingen gjerne kunne overdrives litt til. Nå kan du også lage din egen lille Skrikebukk på Nisseverkstedet. Den skriker når du klemmer på den.

## Hvem gjør hva?

Jeg kommer med ideene, tar valgene og tester. AI-en skriver koden, lager 3D-modellene og setter opp driften. Det meste er bygget med Claude Code, og etter hvert har ChatGPT blitt med på laget.

Jeg snakker mest med én Claude, som fordeler jobben videre. Da kan én bygge en geit mens en annen leter etter en feil. Det høres kanskje ryddig ut, og noen ganger er det også det.

For at alle skal dra i samme retning, har de en felles regelbok. Når jeg tar et valg som skal gjelde videre, skrives det ned der:

- Alt skal kunne oppnås, også om du først blir med 10. januar.
- Ville dyr skal være vanskelige å finne.
- Det er bedre å vente litt lenger på lasteskjermen enn at spillet hakker.

Når noe går galt, får det også et punkt, så vi ikke går i samme felle igjen. Den lista er på rundt hundre punkter nå. Jeg skulle gjerne sagt at det er fordi vi er så grundige.

## Den riktige haren var ikke den beste

En natt i desember ble haren bygget på nytt etter fotografier. Beina, ørene og øynene ble riktigere. Haren ble også ganske mye kjedeligere.

![Tre utgaver av haren ved siden av hverandre](/bilder/verkstedet/harene.jpg)

*Fra venstre: den første haren, den naturtro haren og haren slik den er nå.*

Samme natt fikk den igjen de rosa ørene og de tydelige svarte tuppene, og de nye beina fikk den beholde. Likevel var det noe som manglet. Hva det var, så jeg først da jeg leste utkastet til dette innlegget: Den første haren hadde et stort, rundt snuteparti, og det var blitt smalt og pent. Nå er det tilbake.

Siden den natten har regelen vært at dyrene skal være omtrent 35 prosent naturtro og 65 prosent stilisert, og at sjarmen går først.

En AI kan [måle om en revepote treffer bakken](/verkstedet/reven/). Om haren har mistet sjarmen, må noen se etter selv.

## Dagen da iPhonene ga opp

Den 18. desember handlet ikke bare om geiter. Samme morgen hadde vi publisert en oppdatering som skulle fjerne hakkingen i spillet. Mens lasteskjermen sto, gjorde vi klar alt du kunne se fra torget.

Klokka 12.38, midt i diskusjonen om geiteskriket, måtte jeg skrive en litt mindre lystig melding: «En kollega har et problem hvor siden bare lastes inn på nytt av seg selv hele tiden.»

Kollegaen brukte iPhone. Målingene våre tydet på at telefonen nå måtte holde på over dobbelt så mange 3D-former som dagen før. Det var trolig for mye for Safari, som stengte siden og åpnet den igjen. Og igjen.

Tolv minutter senere lå en rettelse klar. Telefonene slapp den tunge forberedelsen, og endringen gikk ut i samme runde som Skrikebukken. Vi har over tusen automatiske tester, men ingen av dem sitter med en iPhone i hånda.

Derfor er noe av det viktigste jeg gjør, fortsatt å gå en tur i byen og se hva som skjer.

## Vil du bli med videre?

Desember går mot slutten, men jeg fortsetter å bygge. [Ta en tur i demoen](https://demo.nissebyen.no/), eller skriv til [hei@nissebyen.no](mailto:hei@nissebyen.no?subject=Jeg%20vil%20teste%20Nissebyen) hvis du vil teste mens byen vokser.

Og har du en god idé, så send den gjerne. I beste fall står den på et høylass før lunsjen er over.
