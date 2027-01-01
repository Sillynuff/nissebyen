# Hvor vanskelig kan det egentlig være å lage en rev?
Vel, vi er på versjon 8 nå. Underveis har vi fått god hjelp av en fotograf som døde i 1904.

Vi bygger dyrene i Nissebyen direkte i kode med Three.js. Før vi begynner, henter et verktøy vi har laget bilder fra [Wikimedia Commons](https://commons.wikimedia.org/wiki/Category:Vulpes_vulpes) og samler dem på ett ark. Forfra ser vi hvordan kinnene og ørene danner den karakteristiske trekanten i reveansiktet. Fra siden blir det brutalt tydelig når vi har laget snuten litt for lang.

## Prøv reven selv

Bytt mellom den første og den åttende reven. Dra i bildet for å se den fra siden, velg galopp og følg med på bakpotene. Musehoppet kan du prøve med versjon 8.

<!-- fox -->

## En fotograf fra 1800-tallet

I 1887 ga Eadweard Muybridge ut *Animal Locomotion*. Han fotograferte dyr i bevegelse foran et rutenett. Når vi studerer bildene ett for ett, kan vi se hvilken pote som lander først, hvor lenge den står i bakken og når alle fire er i lufta.

I koden bruker vi lengden på beina og vinkelen de svinger i til å regne ut hvor langt en pote kan bevege seg i et steg. Så bruker vi farten til å finne takten. Mens poten står i snøen, må den bevege seg like fort bakover i forhold til kroppen som reven beveger seg framover. Ellers går den på skøyter.

Vi laget derfor et verktøy som sjekker potene **480 ganger i sekundet**. Det avslørte at bakbeina i en tidlig utgave av galoppen aldri traff bakken. En imponerende prestasjon, selv for en rev.

[![Muybridges tolv tegninger av en hund i galopp og målingene av revens fire poter før og etter justering](/bilder/verkstedet/galopp.png)](/bilder/verkstedet/galopp.png)

*Øverst ser du [Muybridges tegninger av en hund fra 1893](https://www.gutenberg.org/ebooks/40215). Under ser du to sekunder av revens galopp. Legg merke til de to tomme radene til venstre.*

Vi målte hvor langt ned hvert bein rekker i ulike vinkler. Nå senker reven kroppen før hver landing, og alle fire potene treffer snøen etter tur. I gange gikk glidningen fra 22–31 prosent til rundt 6 prosent.

## Og hva gjør den når den bommer?

Reven ved stien er nysgjerrig, den ved løypa er leken og den i skogen er sky. Prøv å gå mot dem og se hvor nær du kommer. Hvis du står stille litt, får du kanskje se en av dem lytte etter mus under snøen. Først vender den det ene øret, så det andre. Så stuper den med snuten først.

<video controls playsinline preload="none" poster="/bilder/verkstedet/lytter.png" src="/bilder/verkstedet/musehopp.mp4" aria-label="Reven lytter, hopper, bommer og rister snø av snuten"></video>

*Bom. Da er det bare å riste snøen av snuten og late som det var meningen.*

Resten av skogen har også fått mer å gjøre. Ulvene kan følge spor etter hare, elg og rådyr helt til snøen fyller dem igjen. Dompapene blir stille når en ørn flyr over, og i tett snøvær søker rådyrmora og de to kalvene ly under samme gran.

Ganske mye skal altså klaffe mens du er på vei til postkontoret for å finne ut hvem du er hemmelig nisse for.
