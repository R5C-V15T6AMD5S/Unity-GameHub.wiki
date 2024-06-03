Ovo je stranica u kojoj se opisuje tijek implementiranja igrice MinecraftSim.

# Zaduženja
Denis Ibiši: Izrada MinecraftSim generacije svijeta, komunikacija s ostalim članovima drugih timova u vidu držanja određenih smjernica, pomoć pri izradi potrebne dokumentacije cijelog tima, suradnja s kolegom Viljušićem

Luka Viljušič: Izrada MinecraftSim igrača obuhvaća kreiranje osnovnih elemenata kao što su kretanje, inventory-ja, health bar-a, te izrada potrebne dokumentacije.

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

### Dodavanje drveća
Drveće se dodaje u pojedinom chunku na temelju toga je li za poziciju bloka u chunku generiran šum čija je vrijednost lokalni maksimum. Time se zapravo dobiva nasumično kreiranje drveća. Kako bi se slikovito prikazala ideja, priložena je i slika:

![sum u chunku](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/b0eb4402-b827-4dbf-8eb1-51c1fd235819)

Naime, najbitnije je stvoriti 2D polje float vrijednosti, te svaka pozicija unutar 2D polja predstavlja pojedini blok. Za svaku poziciju se generira slučajan šum koji će se onda uspoređivati sa svojim susjedima. Isječak koda u kojem se generira šum za svaku poziciju:

![generacija_suma_za_svaku_poziciju](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/da5f5f47-801a-48f7-b55a-7ff8e450553b)

Isječak koda u kojem se provjerava šum svake pozicije sa svojim susjedima:

![provjera_susjeda](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/51c58b47-162c-4eda-ad53-d77b813fe81d)

Naime, može se vidjeti da se ne provjeravaju sve pozicije unutar chunka. Uzima se korak vrijednosti 2 koji označava udaljenost od ruba samog chunka. Razlog tome je da se često blokovi generiraju na rubovima chunkova, te se onda lišća drveća preklapaju s drugim drvećem, odnosno prolaze kroz njih, ali se isto tako mogu pojaviti i spojena drveća (dvostruka). Slika koja to prikazuje: 


![mc2stabla](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/b698a276-eed2-48e3-b336-f66a0ed177cb)



## Kreiranje igrača
Kao 3D model igrača koristili smo već gotov model s web stranice [KenneyAssets](https://kenney.nl/assets), koju smo uz pomoć Blender-a i Mixamo prilagodili našim potrebama. 
![3DModelIgrača](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/94178688/3c15128d-2100-40a2-b075-1bee0adbd6ca)

## Inventory sustav
Inventory sustav je implementiran pomoću kanve koja se sastoji od dva dijela: Glavnog inventory-ja i Trake s alatima (Toolbar-a). Tijekom igre, prikazana je Traka s alatima, dok se glavni inventar prikaže pritiskom na tipku E. Glavni inventar ima 21 pretinac, dok Traka s alatima ima 7 pretinaca. Inventar može sadržavati predmete koji se mogu slagati ovisno o njihovoj uporabi.

Za sada postoje četiri vrste predmeta koje se mogu pohraniti, no tijekom daljnjeg razvoja igre planiramo dodati još predmeta. Unity nudi vlastite događaje za povlačenje i ispuštanje (drag and drop), koji se izvode pomoću rešetke (grid-a). Svaki pretinac je smješten unutar svoje rešetke te se promjena položaja predmeta izvršava promjenom roditeljskog pretinca.
Budući da do sada nismo stigli implementirati ostale funkcionalnosti za igrača poput kopanja i postavljanja blokova, dodali smo demo skriptu. Za realizaciju demo skripte, koristili smo funkcionalnost gumba kako bismo omogućili stvaranje i korištenje predmeta unutar igre.
![Inventory](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/94178688/d3fdd9ea-0944-4e16-b2d7-d9c14a8a73e5)

## Zdravlje igrača
Zdravlje igrača, baš poput inventory-ja, implementirano je pomoću kanve. Unity pruža komponentu slider koja se automatski prilagođava trenutnoj vrijednosti zdravlja igrača, mijenjajući položaj samog klizača. Kako bi se poboljšao vizualni dojam health bara, koristili smo gradijent. Kada igrač ima malo zdravlja, health bar je prikazan crvenom bojom, dok je pri punom zdravlju prikazan zelenom bojom.

![HealthBar](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/94178688/8cc3819a-5d48-4ec0-bea3-f2d2dc87481c)

## Implementacije funkcije kopanja
Kopanje blokova je jedna od osnovnih aktivnosti koja omogućava igračima izgradnju struktura i istraživanje svijeta. Kopanje je implementirano tako da kada igrač klikne na lijevu tipku miša, pozove se metoda za kopanje blokova. Metoda funkcionira na sljedeći način:

1. Dohvaćanje Bloka: Pomoću zrake pogleda igrača dohvaća se blok na koji igrač želi utjecati.
2. Promjena Tipa Bloka: Nakon što je pozicija bloka dohvaćena, tip bloka se mijenja u "Nothing".
3. Ažuriranje Chunka: Na kraju se ažurira chunk, što rezultira nestajanjem tog bloka.

```c#
// Metoda za kopanje blokova
    private void HandleMouseClick()
    {
        Ray playerRay = new Ray(mainCamera.transform.position, mainCamera.transform.forward);
        RaycastHit hit;
        if (Physics.Raycast(playerRay, out hit, interactionRayLength, groundMask))
        {
            ModifyTerrain(hit);
        }
    }

    private void ModifyTerrain(RaycastHit hit)
    {
        world.SetBlock(hit, BlockType.Air);
    }

```
Prilikom kopanja pojavili su se neki nepredviđeni bugovi, kao što je nestajanje strane blokova prilikom kopanja na kraju chunkova. Naime, kada bi se iskopao blok na kraju chunka, susjedni chunk se ne bi ažurirao, te se jedna strana bloka nije prikazivala. Problem je riješen tako da se provjerava nalazi li se blok na kraju chunka, i ako se nalazi, ažurira se susjedni chunk.

```c#
if(Chunk.IsOnTheEdge(chunk.ChunkData, pos))
        {
            List<ChunkData> neighbourDataList = Chunk.GetEdgeNeighbourChunk(chunk.ChunkData, pos);
            foreach(var neighbourData in neighbourDataList)
            {
                //neighbourData.modifiedByThePlayer = true;
                ChunkRenderer chunkToUpdate = WorldDataHelper.GetChunk(neighbourData.worldReference, neighbourData.worldPosition);
                if (chunkToUpdate != null)
                    chunkToUpdate.UpdateChunk();
            }
        }
```
Sljedeći bug na koji sam naišao bio je problem kopanja prema dolje. Kada bi se kopalo prema dolje, nakon nekog vremena igrač bi propao kroz svijet. Problem je nastajao jer se chunkovi nisu stvarali na odgovarajućim pozicijama. Problem je riješen tako što smo prilagodili Y koordinatu za visinu pozicije svijeta.

```c#
protected override bool TryHandling(ChunkData chunkData, int x, int y, int z, int surfaceHeightNoise, Vector2Int mapSeedOffset)
    {
        if (y < surfaceHeightNoise)
        {
            Vector3Int pos = new Vector3Int(x, y - chunkData.worldPosition.y, z);
            Chunk.SetBlock(chunkData, pos, undergroundBlockType);
            return true;
        }
        return false;
    }
```

## Dodavanje blokova

Kao i kod kopanja, dodavanje novih blokova jedna je od osnovnih aktivnosti u Minecraftu. Proces dodavanja novih blokova uključuje sljedeće korake:

1. Dohvaćanje Bloka: Prvo je potrebno dohvatiti blok na koji želimo dodati novi blok.
2. Izračunavanje Pozicije: Zatim se izračunava pozicija novog bloka ovisno o strani na koju želimo dodati novi blok.
3. Postavljanje Bloka: Nakon toga se poziva funkcija koja postavlja blok. Ta funkcija prima tri parametra: tip bloka, poziciju i boolean vrijednost kako bi znali gdje trebamo postaviti novi blok.

```c#
private void HandleMouseClickBuild()
    {
        if (inventoryController != null && inventoryController.inventoryUI.activeSelf) return;

        Ray playerRay = new Ray(mainCamera.transform.position, mainCamera.transform.forward);
        RaycastHit hit;
        if (Physics.Raycast(playerRay, out hit, interactionRayLength, groundMask))
        {
            ModifyTerrain(hit, BlockType.Stone, true);
        }
    }

    private void ModifyTerrain(RaycastHit hit, BlockType blockType, bool isBuilding)
    {
        world.SetBlock(hit, blockType, isBuilding);
    }
```

Metoda za izračun pozicije na kojoj se treba nalaziti novi blok:
```c#
private Vector3Int GetAdjacentBlockPos(RaycastHit hit)
    {
        Vector3 hitPos = hit.point;
        Vector3 normal = hit.normal;
        Vector3 adjacentBlockPos = hitPos + normal * 0.5f;

        return Vector3Int.RoundToInt(adjacentBlockPos);
    }
```
![SlikaKuca](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/94178688/2706233f-ee57-4525-aa4d-e3769005355c)

## Povezivanje dodavanja blokova sa inventory-jem
Kako bismo igricu učinili zanimljivijom, dodali smo funkcionalnost dodavanja blokova ovisno o trenutnom slotu u inventaru. Funkcionalnost je postignuta tako da se poziva metoda koja dohvaća trenutno odabrani slot i vraća tip bloka. Također, dodali smo još 15 novih vrsta blokova, kao što su cigle, pijesak, snijeg, itd.

## Implementacija štete pada
Kako bismo promijenili način smanjivanja zdravlja igrača kada pritisne tipku "space", morali smo napraviti izmjene. Započeli smo promjene uvođenjem štete kada igrač padne s veće visine. Metoda funkcionira na način da provjerava da li igrač pada, i u slučaju pada, dohvaća se njegova posljednja pozicija kada je bio na tlu. Zatim se mjeri visina pada dok ne dotakne tlo. Kada se igrač vrati na tlo, ako je visina pada veća od 10, računa se šteta i mijenja se stanje zdravlja igrača.

```c#
private void Update()
    {
        // Praæenje pada
        if (transform.position.y < previousYPosition)
        {
            if (!isFalling)
            {
                isFalling = true;
                startFallHeight = previousYPosition;
            }
        }
        else
        {
            if (isFalling)
            {
                isFalling = false;
                float fallDistance = startFallHeight - transform.position.y;
                if (fallDistance > fallThreshold)
                {
                    int fallDamage = Mathf.FloorToInt((fallDistance - fallThreshold) * damageMultiplier);
                    TakeDamage(fallDamage);
                }
            }
        }

        // Ažuriranje prethodne Y pozicije
        previousYPosition = transform.position.y;
    }
```

## Profiliranje koda
Unity sadrži ugrađeni alat naziva "Profiling Window" koji pruža podatke o performansama igre. Za "hvatanje" preciznih podataka o performansi igre u svakom frame-u. Hvatanje podataka o performansi igre unutar Unity Editora se ne preporuča s obzirom da će sam editor utjecati na performanse igre, što će rezultirati da podaci neće biti precizni. Stoga, potrebno je napraviti Development build igre. Postavke koje je potrebno omogućiti su vidljive na sljedećoj slici:

![Development_build](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/ce64e25a-72a0-4eda-acba-96071c3e1074)

Kratkim igranjem, ulovljeni su razni podaci o samoj performansi igre. Na sljedećoj slici su vidljive performanse kroz 2000 frame-ova:

![cijelo_vr](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/31a916f8-62bc-4711-a0b0-71793aa1cc14)

Kratkim pogledom, može se shvatiti da su performanse prilično dobre, uz većinom konstantan frame rate koji se održava na cca. 60 FPS, što znači da svaki frame traje cca 16.6ms. Sljedeće, potrebno je analizirat manju skupinu frame-ova kako bi bilo preglednije. Na sljedećoj slici se može vidjeti skup od 300 frame-ova, te sam profiler u cijelosti.

![profiler_početak](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/4a8d468e-3a8c-41f2-99e5-0f3ce7408c23)

Kao što se može vidjeti na grafu nacrtanom unutar sekcije CPU Usage, većinu vremena unutar frame-a čini VSync, te se prilikom analize performansi preporuča isključivanje VSynca, s obzirom da se on koristi za sinkronizaciju frame rate-a sa refresh rate-om monitora, te nije rezultat propusta developera. Graf bez VSync-a: 

![bez_vsynca](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/ee4d368f-f3fe-4044-bc52-5b65ca8e7801)

Iz priloženog, može se vidjeti da Animacije, GarbageCollector, Global Illumination i UI nisu zahtjevni za performanse, te se klikom na njihovu boju ikone (isto kao i za VSync), mogu isključiti iz prikaza. Jedan od razloga zašto GarbageCollector nije imao puno utjecaja na performanse u igrici je Object Polling koji je implementiran u samoj igrici - tom metodom se smanjuje uništavanje objekata, a upravo je uništavanje objekata zadatak GarbageCollector-a.

Prikaz bez slabo utjecajnih parametara:

![bez_slabo_utjecajnih_parametara](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/9fbee968-23b1-40ac-bc69-e53f85736e72)

Iz ovih podataka, ali i klikom na pojedini frame (u kojem detaljno piše koliko je koja sekcija trajala), može se primjetiti da se skripte najduže izvršavaju. S obzirom da se piše mnogo skripti za izradu igrice, može se zaključiti da bi tu mogao ležati problem ukoliko postoje problemi s performansama. Isto tako, mogu se vidjeti pojedini kratki ekstremi (spikeovi) te je bitno identificirati što je dovelo do toga. 

S obzirom da su skripte najzahtjevnije, može se krenuti u njihovu analizu. U donjem dijelu alata, pod Overview, mogu se vidjeti razne funkcije koje imaju različiti utjecaj na duljinu vremena pojedinog frame-a. U tu svrhu, najbolje ih je sortirati po trajanju vremena u padajućem redoslijedu. Na sljedećoj slici mogu se vidjeti te funkcije.

![prikaz_najzahtjevnije_funkcije](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/58114e79-80b4-40e7-be39-f4e31305b427)

PlayerLoop funkcija se može preskočiti s obzirom da on obuhvaća sve funkcije. Može se vidjeti da TimeUpdate.WaitForLastPresentationAndUpdateTime zauzima najviše vremena, te klikom na njega se označuje na grafu VSync, što znači da ga se isto tako može preskočiti. Sljedeća najznačajnija funkcija je PostLateUpdate.FinishFrameRendering. Na sljedećoj slici može se vidjeti na što sve utječe:

![PostLateUpdate](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/3fbbc4d5-4e00-468a-b763-c655f114d44e)

Može se vidjeti da InI_UniversalRenderTotal funkcija najviše utječe na renderiranje i skripte. Kako bi se bolje analizirao tijek funkcije potrebno je prijeći u Timeline model koji je vidljiv na sljedećoj slici:

![timeline](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/0a55f0bd-ece6-4d38-b27e-c339522016af)

Naime, u ovoj slici može se još bolje predočiti koliko VSync doprinosi frame-u da traje 16.4ms (žuti dio). Najistaknutiji dio je svakako PostLateUpdate.FinishFrameRendering. Malo boljom analizom funkcija koje se pozivaju, može se vidjeti da su to zapravo funkcije na koje programeri nemaju veliku utjecaj. To je faza u kojoj objekti ažuriraju svoje stanje, u kojoj se kamera postavlja ili se prate određeni ciljevi, odnosno to je završna faza prije samog renderiranja. U sljedećem videozapisu je vidljiva detaljnija analiza pozvanih funkcija.

https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/fae0d6d5-d67a-4101-8432-8a8481f34a14

Kako je vidljivo, na ovaj dio se ne može previše utjecati promjenom koda, niti je to potrebno. Sljedeći poziv funkcije koji je zahtjevan je PostLateUpdate.PlayerSendFrameComplete. Pogledom na sljedeću sliku: 

![fizika](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/9d3807c2-66fa-4eeb-a0fe-abdeccb6a946)

Može se uočiti da se tu stvaraju novi potrebni chunkovi s obzirom da se poziva World.ChunkCreationCoroutine(), te se nakon toga poziva GameObject.Activate, a to se u programu poziva unutar klase WorldRenderer, unutar funkcije RenderChunk. S obzirom na to da je taj proces zahtjevan samo 1.1ms, isto tako se može shvatiti kao dobrom performansom.

Problem koji je trenutno uočen je kopanje blokova. Sama funkcionalnost radi, međutim analizom je zaključeno da je vremenski intenzivno. Na sljedećoj slici vidljiv je rezultat brzog kopanja nekoliko blokova kroz par sekundi:

![ViljaProblem](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/bf008d45-8410-4e1b-a27b-042f9ca1eb2b)

Više o samom profiliranju u Unity-ju: https://learn.unity.com/tutorial/diagnosing-performance-problems-2019-3?signup=true#648abf6eedbc2a6ad72aff18

## Objektno orijentirane metrike i analiza koda
Za analizu koda, a posebice ciklomatsku složenost i broj linija koda, korišten je alat SourceMonitor. Na sljedećoj slici vidljivi su neki parametri koji su izračunati nakon analize MinecraftSim projekta uz ovaj alat:

![SourceMonitor](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/1a4ed6c0-bcc0-4701-92d1-2e4801a1c11b)

Iz priloženog se mogu vidjeti razni parametri za cijeli projekt, ali i svaku datoteku zasebno. Iz slike se može vidjeti da projekt nema dokumentacijskih komentara što bi se definitivno trebalo popraviti. Isto tako, jedna od svakako bitnijih metrika je ciklomatska složenost koja je u prosjeku prilično niska. Nekoliko datoteka se približavaju granici od 10, što bi se moglo smanjiti. Isto tako, može se vidjeti da neke klase sadrže malo višu maksimalnu dubinu ugniježđenja koja raste svakom ugniježđenom kontrolnom strukturom (grananje, petlje) koja može biti razlog za nečitak kod. Kako bi probali smanjiti maksimalnu ciklomatsku složenost BlockHelper klase, potrebno je dvostrukim klikom na nju dobiti dodatne informacije koja funkcija to uzrokuje. Na sljedećoj slici je to vidljivo:

![Prikaz_metode](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/5adedc00-e3b2-4b13-bf22-29539091ca82)

Kao što je vidljivo, prikazane su najsloženije metode, a najveću ciklomatsku složenost ima GetMeshData koja je ujedno i najsloženija metoda. Isto tako, može se vidjeti da je GetFaceVertices najpozvanija metoda tako da ima veliku važnost u svojem brzom izvršavanju, odnosno vrijedilo bi ju optimizirati ukoliko je potrebno.
Izvlačenjem dvije funkcije iz GetMeshData funkcije, uspješno je smanjena njegova ciklomatska složenost. Na sljedećoj slici je to vidljivo:

![ciklo_slozenost](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/46ac5473-1320-4163-8473-70f016c66b83)

S obzirom na prirodu GetFaceVertices metode, nju nije moguće pojednostaviti. 

Za preostale detalje poput "Depth of Inheritance" i "Class Coupling" potrebno je analizu provesti preko npr. Visual Studio Communityja. Na sljedećoj slici je analiza preko VSS-a:

![vss_metrics](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/98615170/a942ca06-ed8c-4579-ac72-3795cbe0863f)

Naime, ciklomatska složenost je već provjerena i u normalnim granicama je. Isto tako, može se vidjeti da je indeks održivosti dobar za sve klase, s obzirom da dobra održivost počinje od vrijednosti 20, a najmanji indeks održivosti u projektu je 59. Međutim, postoje klase koje prelaze vrijednost 2 na temelju "Depth of Inheritance" parametra. Čak, većina klasa ima vrijednost 5-6 što bi značilo da je kod težak za održavati jer se funkcionalnosti nasljeđuju iz više klasa. Isto tako, što se tiče "Class Coupling" parametra, može se vidjeti da kod ponekih klasa postoji velika povezanost s drugim klasama. Klasa koja ima najveću povezanost (ovisnost) je World s obzirom da koristi mnoge druge klase kako bi se generirao svijet. Prema Microsoftu: https://learn.microsoft.com/en-us/visualstudio/code-quality/code-metrics-class-coupling?view=vs-2022, sve iznad vrijednosti 9 je teško za održavati i ponovno iskoristiti, tako da bi se trebala napraviti poboljšanja u vezi uparenosti klasa. Što se tiče broja linija koda, većina metoda sadrži manje od 20 linija koda, međutim postoje i metode koje sadrže više od 20 linija koda, većinom 1-2 metode po klasi.