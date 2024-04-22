## Rapidni model + Kanban

Na temelju toka našeg projekta, koristimo Rapidni model procesa razvoja kojemu je svojstvo okruženje s naglim i brzim promjenama s obzirom da u samom početku nije razrađena detaljna specifikacija zahtjeva. To je pokazatelj brzog razvoja korisnog programskog proizvoda u kojem timovi specificirani za pojedinu igru tijekom razvoja mogu neplanski dodavati dodatne značajke. Odabrani model nas najbolje opisuje zbog: inkrementalnog razvoja, čestim isporukama malih paketa (u obliku commit-s i pull request-a), dokumentacije svedene na nužnosti, česte integracije sustava, fleksibilnosti na promjenama i česte neformalne komunikacije. Kanban se koristi kao template u Projects tabu gdje kolege mogu vidjeti dodjeljene Issue-s te upravljat s njima na način da ih premještaju u tabove za: Backlog, Ready, In progress, In review i Done.

## Inkrementalni razvoj

Kao prije navedeno, imamo inkrementalni razvoj programskog proizvoda. Pošto nemamo finalnu viziju na samom početku projekta (navedene sve funkcije koje su uključene u igru), sami timovi odlučuju što i na koji način dodavaju te u tjednim sastancima i kroz neformalnu komunikaciju iznose svoj tijek. Svaka grupa kreira svoje Issue-se, pull request-ove te ostale primjedbe vezane za GitHub. Razvoj se okvirno temelji na WBS i PERT dijagramima u kojima je svaki tim pojedinačno odlučio kako treba izgledati tijek izvršavanja zadataka i koji služe kao ogledan postupak kojeg se timovi trebaju držati, iako se tijekom razvoja mogu pojaviti novi zadaci koji nisu predviđeni na samom početku. Tu se ostvaruje i međugrupna komunikacija ako dođe do kakvih konflikta datoteka ili sličnih stvari. Po potrebi, grupe mogu sazvati sastanak ili posebno pozvati grupu da rasprave o problemima i njihovom rješavanju.

## Dokumentacija

Sa pravilima Rapidnog modela, dokumentacija postoji no svedena je na nužnosti i najbitnije stavke. S obzirom da timovi nemaju ili imaju jako malo iskustva u izradi računalnih igara, nisu se zahtjevi mogli specificirati točno, konzistentno i potpuno. Plan je da se tijekom izrade igara, na temelju bolje slike koje će timovi postići, odluči o konkretnim funkcionalnostima, sučelju, samim performansama, ograničenjima i atributima, a koji će se onda naknadno dodati u samu specifikaciju koja će se razvijati kroz razvoj programskog proizvoda. Za globalno poznate stavke, grupa je zajedno pisala i dokumentirala, no za svaku igru posebnu je stvorena stranica gdje se objašnjavaju zaduženja, problemi i detaljnije opisani kodovi i funkcije.

## Tipovi komunikacije

Na Home stranici je opisana komunikaciju, no ukratko, svaki tjedan, cijeli tim se našao subotom u dogovoreno vrijeme te su se raspravljale različite teme. Od samih ideja i mogućih promjena, do recenzije samih igri i dotadašnjeg napravljenog posla i generalnog feedback-a. Koristi se formalna i neformalna komunikacija tijekom sastanaka i izvan njih (na faksu, van faksa).

## Recenzija koda
S obzirom na obim posla, kod za pojedinu igru se pregledava unutar pojedinog tima, dok se na razini cijelog tima sama recenzija ogledavala na razini performanse igrice, ali ne i koda. 

## Upravljanje
Samo upravljanje je decentralizirano. Pojedini timovi promatraju drže li se drugi timovi potrebnih smjernica.