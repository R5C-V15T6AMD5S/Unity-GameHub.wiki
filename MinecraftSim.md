Ovo je stranica u kojoj se opisuje tijek implementiranja igrice MinecraftSim.

# Zaduženja
Denis Ibiši: Izrada MinecraftSim generacije svijeta, komunikacija s ostalim članovima drugih timova u vidu držanja određenih smjernica, pomoć pri izradi potrebne dokumentacije cijelog tima, suradnja s kolegom Viljušićem

# WBS i PERT dijagram
WBS dijagram:
![WBS](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/94178688/96acaefd-85b2-4f65-b445-017022872ca4)

PERT dijagram:
![PERT](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/d236853a-2ac8-4eee-931e-ba4a9983f06c)


# Saznanja
## Alat za izradu WBS i PERT dijagrama
Za izradu WBS i PERT dijagrama koristio se alat Canva koji omogućuje neograničeno korištenje raznovrsnih oblika. S obzirom da smo prvo koristili druge alate poput Lucidchart-a, kada smo iskoristili određen broj oblika, alat nam više nije davao mogućnost dodavanja novih oblika, tako da smo morali sve prebaciti u alat koji neće postaviti takva ograničenja i koji je besplatan. Kako biste uštedili vrijeme, možete koristiti alat Canva.

## Preuzimanje verzije commita u obliku zip-a
Prilikom rada na projektu desilo se pogreškom da su bile izbrisane datoteke i na računalu i na samoj grani na kojoj se radilo. Međutim, zahvaljujući prijašnjim commitevima moglo se doći do izbrisanih datoteka. Potrebno je zamijeniti **/tree/** iz permalinka sa **/archive/** i nadodati **.zip** na kraju linka. Primjerice, permalink: https://github.com/R5C-V15T6AMD5S/Unity-GameHub/tree/b026811196b068a365d16763cf4547cf1d0af60a => link kojom se može skinuti mapa: https://github.com/R5C-V15T6AMD5S/Unity-GameHub/archive/b026811196b068a365d16763cf4547cf1d0af60a.zip.

# Objašnjenje programskih postupaka
## Proceduralna generacija svijeta
Svijet je sastojen od chunkova. Chunkove se može zamisliti kao pojedini dio svijeta koji sadrži određen broj blokova. Podatke chunka poput vrhova, trokuta i koordinate teksture su opisane pomoću mesheva. ChunkRenderer koristi mesheve pojedinih chunkova kako bi vizualno prikazali chunkove. Unutar World skripte, prilikom generacije svijeta, definira se koliko chunkova će se generirati oko igrača (u svakom smjeru). Pozicije chunkova se mogu lako izračunati pomoću trenutne pozicije igrača, s obzirom da se oko njega stvaraju. Chunkovi svijeta su spremljeni u rječniku "chunkDataDictionary" koji kao ključ ima poziciju chunka, te se rječnik ažurira prilikom generiranja svijeta i kretanju igrača prema rubovima mape. Pozicije chunkova nad kojima se trebaju izvršiti operacije dodavanja i brisanja sadržani su u strukturi "WorldGenerationData". Upravo pomoću pozicije chunkova se izvršavaju većina operacija provjere sadrži li se pojedini chunk u rječniku ili ne (s time se može lako provjeriti je li potrebno dodati/maknuti neki chunk ili ne). Cilj je maknuti chunkove koje igrač ne vidi, a generirati nove chunkove prema kojima se kreće kako bi se poboljšale performanse. Za ispunjavanje pojedinih chunkova u rječniku koji još nisu ispunjeni podacima, koriste se skripte TerrainGenerator i BiomeGenerator. "TerrainGenerator" skripta iterira po x i z osi pojedinog chunka te ispunjava poziciju chunka po vertikalnoj osi sa određenim tipom bloka. Unutar BiomeGenerator skripte se na temelju "Domain Warpinga" izračunava površina terena te se pomoću "Block Of Responsibility" sustava ispunjava određenim blokovima ovisno o tome na kojoj visini se pozicija nalazi.

## Perlinov šum (sa oktavama)

Temelj za generaciju raznovrsnog terena koji će oslikavati prirodni svijet sa mnogo nesavršenosti je Perlinov šum uz korištenje oktava. Perlinov šum bez oktava neće imati efektivnost kao i njihovo korištenje. Cilj je zbrojiti povratne vrijednosti funkcije Perlinovog šuma koji je koristio različite frekvencije i amplitude. Sam proces je opisan na: https://adrianb.io/2014/08/09/perlinnoise.html.

Programska implementacija:
![perlinov_sum](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/8bcd5e28-0ac6-4c49-8fcf-0ceff706422b)

## Domain Warping vs samo Perlinov šum

**Korištenjem samo Perlinovog šuma, teren nije zanimljiv i nema prevelikih nepravilnosti.**
![Samo_perlin](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/7f69c8ee-23df-47c1-aa33-36b51339c482)

**Dok korištenjem Domain Warping-a se dobiva puno realističniji teren.**
![Domain warping](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/a5fad6e1-95ba-444d-8468-9296d17c9499)

### Implementacija Domain Warping-a

**Temelj Domain Warping-a je dodavanje određenog offset-a poziciji (x i z) bloka pomoću Perlinovog šuma.**
![domain_warping](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/9145a9f4-76c6-41ec-8256-b00d64dbe7ca)