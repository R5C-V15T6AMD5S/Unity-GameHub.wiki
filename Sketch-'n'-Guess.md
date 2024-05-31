Na ovoj stranici možete vidjeti tijek i razvoj igre Sketch 'n' Guess.

# Zaduženja
**_Luka Capan_**: kreiranje start menu-a, njezinih opcija, mape i Multiplayer-a. Održavanje sastanaka s ostalim članovima grupe i timova (drugih igara). Dodatna pomoć u kreiranju dokumentacije (wiki-a) cijelog tima i vlastite igre. Svakodnevna suradnja s kolegama Borisom Trifunovićem i Vedranom Šetitom. 

**_Vedran Šetit_**: algoritam s pomoću kojeg AI (bot) pogađa što je korisnik htio nacrtati. Napisao specifikaciju zahtjeva koja se nalazi u svojoj grani. Imao suradnju s kolegama Lukom Capanom i Borisom Trifunovićem.

**_Boris Trifunović_**: rad na mapi i funkciji crtanja u Singleplayer modu. Radio dodatne funkcije u multiplayer modu. Radio na dokumentiranju  i učestala komunikacija s kolegama Lukom Capanom i Vedranom Šetitom.

# WBS dijagram
![Projekt PI - S G_Real](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/91406500/59ee6efe-1d26-48e0-ad84-bde88bd8f1cf)

# PERT dijagram
![PERT_Final](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/91406500/613c394d-9ff9-41d8-9c9e-0365b69ac700)

## Alati za projektiranje dijagrama
Alati korišteni za projektiranje i samu izradu WBS dijagrama se koristio VisualParadigm, a za izradu PERT dijagrama se koristila Canva. Oba alata su besplatna, no moguća je pretvorba WBS dijagrama u Canvu nakon novo stečenih vještina i znanja. 

# Analiza programerskih operacija

## Odabir multiplayer alata
Prvo smo mislili da samo host-amo server, ali nakon pregleda drugih aplikacija i alata (tipa Fusion ili Quantum) za multiplayer, koristili smo Unity dodatak (asset) [Photon Pun 2 - Free](https://www.photonengine.com/ "Official Photon Site") koji je besplatni alat kojeg podržavaju sve platforme, jednostavan za korištenje te je jako fleksibilan u svrsi korištenja, optimizacije i programiranja. Prije same implementacije, moralo se kreirati njihov account i kreirati novi token koji služi za autentifikaciju i korištenje alata.

![Photon_Regions](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/91406500/65fcd2f2-e8a8-4a05-914b-9a7e80724ab7)

## Stvaranje korisnika i stvaranje Photon mreže
Odabirom na Multiplayer na Main menu-u, korisnik mora unijeti svoje ime (username) te klikom na Connect akcijski gumb, praktički stvori mrežu te se spoji na nju, također je potrebna komanda (*PhotonNetwork.AutomaticallySyncScene = true;*) da svi korisnici vide isti ekran (kad je potrebno). To ćemo koristiti u slučaju kad igrači budu u istoj sobi (room) i krenu igrat. 

![MP_Connect](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/91406500/b311dd3b-0e4c-493e-8705-b6e9944a67bb)

## Lobby Manager
### Stvaranje sobe

![MP_LM_ConnectToServer](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/91406500/9bd6f0d1-a177-45f3-83ee-902e8ea81503)
<!-- ![Room_List](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/91406500/bc301c55-a890-47db-aa6f-ba714fd83e77) -->

Nakon prošlog koraka, korisnika se dovede u lobby gdje ima opcije: stvoriti novu sobu, pridružiti se već kreiranoj sobi ili izaći. Ako korisnik odabere stvoriti novu sobu, duljina imena sobe mora biti veća od 1 znaka i maksimalan broj igrača u njoj je 4. Funkcija *Start()* se pokrene čim korisnik uđe u lobby, te ga time spaja na Lobby što znači da mu daje kontrolu nad stvaranjem i pridruživanjem.  

![MP_LM_CreateRoom](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/91406500/ca4d4514-4c3c-48a5-9c96-216947934434)

Također, Photon nudi i veliki broj dodatnih funkcija koje možete vidjeti na donjoj slici (imaju oznaku *override*), a neke od njih su: **OnJoinedRoom** (što korisnik želi kad se pridružimo sobi), **UpdateRoomList** (izbriše trenutne i ispiše nove sobe) koje su stvorene, a to zove periodična funkcija **OnRoomListUpdate** (nakon svakih 1.5 s refresh-a) kojoj se delay može mijenjati (gornja slika ima definiranu varijablu). 

![MP_LM_RoomThings](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/91406500/4403a9a1-c54b-495b-a1c3-3f75db33ca22)

### Ulazak u sobu

![Room_User_List](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/91406500/68581ab9-3f4d-41de-a623-638c81ab4e5a)

Ako korisnik nije kreirao sobu, ima opciju pridružiti se već kreiranim sobama koje su izlistane s desne strane. Nakon ulaska u nju, u horizontalni grid se izlistavaju igračeva imena i njihov avatar. Izgled ove "kartice" je predefiniran kao *Prefab*. Vidite da je donji desni gumb sive boje - to je zato što samo korisnik koji je kreirao sobu (admin), može pokrenuti kad su svi igrači spremni. No ako korisnik ne želi biti u sobi ili se u krivu sobu pridružio, ima mogućnost iz nje izaći.

![MP_LM_JoinRoom](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/91406500/194357d0-5743-463c-bed7-5231e9eafddc)
![MP_LM_LeaveRoom](https://github.com/R5C-V15T6AMD5S/Unity-GameHub/assets/91406500/7344c197-557c-4e59-8039-ba11c5ea8416)






