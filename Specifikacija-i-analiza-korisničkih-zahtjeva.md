# Specifikacija softverskih zahtjeva za Sustav upravljanja gradskim prijevozom putnika


## 1. Uvod

### 1.1. Svrha
Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za softver namijenjen za upravljanje gradskim prijevozom putnika na kolegiju Programsko inženjerstvo. Specifikacija zahtjeva je izrađena na temelju inicijalnih korisničkih zahtjeva dostavljenih od strane nastavnika na kolegiju. Ciljana skupina specifikacije zahtjeva su projekt menadžeri koji će upravljati dinamikom izrade rješenja, dizajneri i programeri koji trebaju osmisliti i implementirati softversko rješenje, te testeri koji će provjeriti da rješenje uistinu ispunjava postavljenje zahtjeve. Također ovaj dokument je namijenjen svim ostalim učesnicima radova. Osim kao podloga za danji razvoj softverskog rješenja, ovaj dokument ima svrhu ugovora između naručitelja ( nastavnika na kolegiju Programsko inženjerstvo) i izvođača, pa ciljana skupina čitatelja uključuje i naručitelje.

Sama struktura dokumenta se temelji na predlošku definiranom u dokumentu IEEE 830-1998 Recommended Practice for Software Requirements Specifications.

### 1.2. Opseg

Sustav upravljanja gradskim prijevozom putnika nazvano "Gradski prijevoz Varaždin" predstavlja potpuno novo rješenje koje se bavi upravljanjem gradskim prijevozom putnika u gradu Varaždinu. Problematika kojom se softversko rješenje bavi obuhvaća digitalizaciju poslovnih procesa tvrtke koja upravlja gradskim prijevozom, s ciljem poboljšanja kvalitete usluge i efikasnosti poslovanja.  Softversko rješenje biti će upotrebljavano u kontekstu organizacije gradskog prijevoza putnika, koje se obavlja busevima, te će omogućiti tvrtki Gradski autobusi Varaždin da digitalizira procese kao što su definiranje vozila, autobusnih stanica, linija i voznih redova. Softversko rješenje ima naziv „Gradski prijevoz Varaždin“. Ono je potpuno novo softversko rješenje koje će zamijeniti postojeće sustave vođenja poslova na papiru. Postojat će više verzija softvera. 

U prvoj verziju Tj. „Gradski prijevoz Varaždin 1.0“. Sustav će omogućiti praćenje vozila, linija i voznih redova. U verziji 1.0 više će se gledati na samu digitalizaciju postojećih sustava. Na primjeru voznog reda biti će digitaliziran tako da radnici tvrtke nadležni za upravljanje voznim redom mogu ga pratiti na stranici. A za stanovnike Varaždina tj. sve putnike koji se voze gradskim prijevozom u gradu Varaždinu postojat će aplikacija koji će im govoriti sve potrebne informacije za vozni red buseva, tako da se ne trebaju snalaziti na starim kartama autobusnih linija. 

U idućoj verziji tj. „Gradski prijevoz Varaždin 2.0“ više će se krenuti za izradu softvera koji biti ugrađeni u razne hardware objekte. Uvest će se kiosk za kupnju karata tako da se uštedi vrijeme koje bi vozač inače potrošio na prodaju karata na svakoj stanici. Također u autobuse će se dodati uređaj za skeniranje karata koji će osim same usluge skeniranja karata prenositi informacije nazad tvrtki Gradski autobusi Varaždin o broju putnika koji ulaze na svakoj stanici. Iz tih informacija tvrtka će moći zaključit koje su stanice naj prometnije i sukladno njima poboljšati prijevoz putnika u budućnosti.

Očekuje se da će "Gradski prijevoz Varaždin" donijeti niz dobrobiti i unaprjeđenja, uključujući povećanu efikasnost poslovanja, poboljšanu kvalitetu usluge za korisnike, smanjenje administrativnih troškova, bolje praćenje vozila i putnika te veću transparentnost informacija za putnike na autobusnim stanicama.

### 1.3. Definicije, akronimi i skraćenice

Gradski prijevoz Varaždin – Naziv softverskog rješenja za upravljanja gradskim prijevozom putnika, uz kojeg dolaze i nastavci poput 1.0 ili 2.0 koji ukazuju na verziju rješenja.

Bus – Skraćenica za autobus, koristi se na mjestima u tekstu gdje je prikladno 

VR – Skraćenica za vozni red, tablica ili raspored koji prikazuje vrijeme dolaska i odlaska autobusa na određenim stajalištima ili stanicama.

Gradski autobusi Varaždin – Naziv tvrtke koja se baci gradskim prijevozom u gradu Varaždinu nad kojom se provodi digitalizacija.

DBMS - Sustavi za upravljanje bazama podataka (Database Management System) su softverski sustavi koji se koriste za pohranjivanje, dohvaćanje i pokretanje upita za podatke

API - Sučelje za programiranje aplikacija (Application Programming Interface) je način na koji dva ili više računalnih programa ili komponenti međusobno komuniciraj

HTTPS - Zaštićeni protokol prijenosa hiperteksta (Hypertext Transfer Protocol Secure) je sigurna verzija HTTP-a , koji je primarni protokol koji se koristi za slanje podataka između web-preglednika i web-mjesta.

Bluetooth - Bluetooth je standard bežične tehnologije kratkog dometa koji se koristi za razmjenu podataka između fiksnih i mobilnih uređaja na kratkim udaljenostima i izgradnju osobnih mreža (PAN).

TCP -  Prijenosni protokol (Transmission Control Protocol) koji se koristi povrh IP-a kako bi se osigurao pouzdan prijenos paketa.

Wi-Fi -  Bežični mrežni protokol temeljen na standardu IEEE 802.11

NFC - Bežična tehnologija (Near Field Communication) prijenosa podataka na male udaljenost

Sl. - kratica za slično

Npr. - skraćenica za na primjer

Stanica/Stajalište - Mjesto na kojem se autobusi zaustavljaju kako bi putnici ušli ili izašli. Stanice/stajališta su točke na rutama javnog prijevoza.

Sučelje - Točka interakcije između sustava i korisnika, ili između različitih dijelova sustava. To može biti grafičko korisničko sučelje (GUI) ili programsko sučelje (API).

Protokol - Pravila koja definiraju način komunikacije između dva ili više uređaja ili sustava. U kontekstu računalstva, protokoli određuju format i redoslijed podataka koji se razmjenjuju između uređaja.

Vozni park - Skup autobusa ili vozila kojima upravlja prijevozna tvrtka.

Linija - Ruta kojom se autobus kreće od početne do krajnje stanice, obično s određenim stajalištima duž rute.

Kiosk -  Samouslužni uređaj na autobusnoj stanici koji omogućuje putnicima kupnju karata prije ukrcavanja na autobus.

Čitač karata - Uređaj postavljen na ulazu autobusa koji omogućuje putnicima da sami očitaju karte pri ulasku.

### 1.4. Reference
1.	“830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841 
2.	Dokument opisa problemske domene 
3.	DBMS, [Online].Available: https://www.appdynamics.com/topics/database-management-systems#:~:text=Optimizing%20database%20performance-,What%20is%20DBMS%3F,delete%20data%20in%20the%20database.
4.	API [Online] .Available: https://en.wikipedia.org/wiki/API 
5.	HTTPS [Online]. Available: https://www.cloudflare.com/learning/ssl/what-is-https/ 
6.	Bluetooth [Online] .Available: https://en.wikipedia.org/wiki/Bluetooth 
7.	TCP [Online] .Available: https://www.khanacademy.org/computing/computers-and-internet/xcae6f4a7ff015e7d:the-internet/xcae6f4a7ff015e7d:transporting-packets/a/transmission-control-protocol--tcp#:~:text=The%20Transmission%20Control%20Protocol%20(TCP,duplicate%20packets%2C%20and%20corrupted%20packets. 
8.	Wi-Fi [Online] .Available: https://en.wikipedia.org/wiki/Wi-Fi 
9.	Varaždin u brojkama [Online] .Available: https://varazdin.hr/varazdin-u-brojkama/ 
10.	NFC [Online]. Available: https://www.mobis.hr/blog/savjeti/sto-nfc-mobitelu-i-kako-se-koristi-182/ 
11.	GDPR[Online]. Available: https://gdpr-info.eu/ 


### 1.5. Struktura dokumenta
U **poglavlju 2** detaljno ćemo analizirati softversko rješenje "Gradski prijevoz Varaždin", kontekst njegove primjene te interakciju s korisnicima, drugim sustavima, softverskim rješenjima, hardverom i komunikacijskim tehnologijama. Nadalje, pružit ćemo sažet opis osnovnih funkcionalnosti ovog softvera, profil korisnika koji će ga koristiti te potencijalna ograničenja koja mogu utjecati na razvoj ove aplikacije. Ova analiza će obuhvatiti obje verzije softvera.

U  **poglavlju 3** precizno ćemo definirati funkcionalne zahtjeve za "Gradski prijevoz Varaždin" na razini detalja koja omogućuje dizajnerima i programerima da započnu s planiranjem i implementacijom rješenja. Osim toga, ovaj dio će pružiti osnovu za testere kako bi osmislili testne slučajeve.

U **poglavlju 4** detaljno ćemo definirati nefunkcionalne zahtjeve za "Gradski prijevoz Varaždin", koji će biti ključni za arhitektonski dizajn, odabir tehnoloških rješenja i pristupa implementaciji. Ovi zahtjevi bit će bitni smjernici za dizajnere i programere tijekom procesa razvoja softvera.

U **poglavlju 5** ćemo prikazati način interakcije korisnika s "Gradski prijevoz Varaždin" kroz skicu grafičkog korisničkog sučelja.


## 2. Općeniti opis

### 2.1. Perspektiva proizvoda
Gradski prijevoz Varaždin je osmišljen kao samostalno softversko rješenje za upravljanje gradskim prijevozom putnika u gradu Varaždinu. Ono je zamjena za postojeći sustav vođenja poslova na papiru. Planirane su više verzije softvera, počevši s inačicom "Gradski prijevoz Varaždin 1.0", koja će se fokusirati na digitalizaciju postojećih sustava. U kasnijim verzijama, kao što je "Gradski prijevoz Varaždin 2.0", planirana je integracija s različitim hardverskim rješenjima, poput kioska za prodaju karata i uređaja za skeniranje karata u autobusima.

Softversko rješenje bi se sastojalo od glavnog dijela gdje bi se radnicima, koji rade na kontroli i upravljanju autobusima i linijama,  u uredu tvrtke Gradski autobusi Varaždin. Oni bi koristili DBMS  za pohranu, upravljanje i manipulaciju podacima unutar baze podataka. Što je ključni dio sustava za pohranu podataka koji omogućava učinkovito upravljanje velikim količinama podataka i pristup tim podacima putem različitih upita i operacija. Softversko rješenje sadrži i korisničko sučelje (web aplikacija i mobilna aplikacija). Za web stranicu pomogli bi nam API koji bi onda pokazivao potrebne podatke iz baze korisnicima. Pritom bi se koristio HTTPS protokol za sigurnu komunikaciju između korisničkih aplikacija i API-ja.

U kasnijim verzijama tj. "Gradski prijevoz Varaždin 2.0", biti će ostvarena integracija s hardverom kroz različite komunikacijske tehnologije poput bluetootha i TCP-a, kako bi se omogućila komunikacija između kioska za prodaju karata, uređaja za skeniranje karata i centralnog sustava. Kiosk za karte bi također mogao koristiti NFC tehnologiju za kupnju karata. Također će se dolaziti do lokacije autobusa pomoći Wi-Fi-a, te će se uvesti senzori za praćenje putnika.


### 2.2. Funkcije proizvoda
Glavne funkcije softverskog rješenja:
* Definiranje vozila u voznom parku poduzeća
* Definiranje autobusnih stanica
* Definiranje voznih linija i voznog reda
* Praćenje lokacije autobusa
* Ispis informacija o voznom parku, stanicama, linijama i voznim redovima
* Prikaz autobusnih linija i voznih redova na autobusnim stanicama
* Omogućavanje kupovine karata putem kioska na autobusnim stanicama
* Očitavanje karata putnika na ulazu u autobus putem uređaja za skeniranje karata


### 2.3. Karakteristike korisnika
Softversko rješenje ima dva dijela, a to su dio za radnike tvrtke Gradski autobusi Varaždin koji imaju ulogu admina i dio za putnike koji se voze autobusima tvrtke Gradski autobusi Varaždin. Putnici imaju ulogu korisnika. Najčešći korisnici usluge su umirovljenici. Umirovljenicima je ovo vrlo često jedini način da dođu do liječnika, banke, tržnice i sl. Tim korisnicima je vrlo korisno moći na autobusnoj stanici dobiti informaciju kako doći do željene odredišne stanice, kako bi znali kojom autobusnom linijom trebaju ići i sl. Umirovljenicima će te informacije u obliku info panela uvelike pomoći jer ne zahtijevaju veliku informatičku pismenost, već zahtjeva moć opažanja. Ostali učesnici koji bi koristili naše rješenje bi trebali biti dovoljno informatički pismeni jer rješenje ne traži previše znanja s tog područja. A zahtjevnije radnje s softverskim rješenjem će obavljati radnici tvrtke Gradski autobusi Varaždin koji su završili dovoljnu razinu obrazovanja da bi se time bavili. Korisnici će doći u kontakt sa raznim oblicima hardvera od info panela, sve do kioska za kupnju karata. Imamo dvije vrste hardvera koje će se koristiti. Imamo statični hardver koji stalno na istom mjestu, tu govorimo o info panelima sa kojih korisnici mogu iščitati informacije, te također u ovu vrstu hardvera spadaju i kiosci za kupnju karata koji bi se nalazili na svakoj stanici. kiosci za kupnju karata bi omogućili svakom korisniku koji uh koristi da kupe kartu na jednostavan način, a time bi uštedjeli vrijeme sebi i vozaču autobusa. Druga vrsta hardvera bi bila dinamični hardver, koji iako statično ugrađen u autobus, nikada neće imati stalnu lokaciju iz razloga što su autobusi stalno u pokretu. Prvi od dva hardvera u ovoj vrsti je čitat karata koji omogućuje korisnicima da sami očitaju kartu kako ne bi stvarali gužvu i kašnjenje autobusa. Drugi hardver u ovoj vrsti je GPS lokator. Iako ne bi bio vidljiv korisnicima jer je ugrađen u autobus, korisnici bi preko svojih džepnih računala mogli pratiti lokaciju autobusa u stvarnom vremenu.

### 2.4. Ograničenja
Softversko rješenje „Gradski prijevoz Varaždin“ u verziji 1.0 ne radi sa privatnim informacijama klijenata, ali u verziji 2.0 uvodom kioska za kupnju karata dovodi se u kontakt sa privatnim informacijama korisnika ( broj kartice i sl.). Ti podatci su podložni GDPR [11] odredbama te je potrebno osigurati da samo ovlaštene osobe (odabrani radnici tvrtke Gradski autobusi Varaždin) imaju pristup navedenim podatcima. Naravno treba se paziti i implementirati sigurnosnu politiku i razne procedura kako bi se osigurala zaštita osjetljivih informacija o putnicima i poslovnih podataka tvrtke. Kao primjer navodim već spomenuti HTTPS protokol kada korisnici koriste rješenje preko web stranice. Neka još moguća ograničenja:
* Sigurnost softverskog rješenja je od ključne važnosti s obzirom na osjetljive poslovne procese poput vožnje autobusa i prikupljanja podataka o putnicima, kako bi se spriječili incidenti poput neovlaštenog pristupa ili zloupotrebe podataka.
* Uvođenje kioska za kupnju karata na autobusnim stanicama zahtijeva pažljivo razmatranje hardverskih ograničenja kao što su baterija, memorija, procesor i povezanost kako bi se osiguralo optimalno funkcioniranje uređaja.


### 2.5. Pretpostavke i ovisnosti
Softversko rješenje „Gradski prijevoz Varaždin“ je podložan promjenama. Sustav prikuplja informacije svakog dana vezane za broj putnika, vozni red, broj buseva… Nakon određenog vremena na temelju prikupljenih informacija vidjeti će se treba li doći do određenih promjena. Naravno tu je stalno pitanje o promjena na zakonskoj regulativi o npr. obrada sobnih podataka ili sigurnosni standardi. Konstantnim napretkom tehnologije pretpostavljamo da može doći do novih verzija API-eva, također možemo gledat napredak može rezultirati novim metodama ili alatima koji bi mogli unaprijediti ili zamijeniti postojeće hardverske komponente. Također može doći do hardverskih i softverskih poteškoća na kioscima za kupnju karata i svim sličnim slučajevima.

### 2.6. Ostalo
Nema potrebe za elaboracijom dodatnih aspekata.

## 3. Funkcionalni zahtjevi
Identifikator | FZ-1
-- | --
Zahtjev | Sustav će omogućiti definiranje vozila u voznom parku
Obrazloženje | Ova funkcionalnost omogućuje tvrtki da efikasno upravlja svojim vozilima te osigura ažuriranost podataka o njihovom stanju i dostupnosti.
Način   provjere | Provjera se može izvršiti kroz sustavski test koji simulira unos, izmjenu i brisanje vozila te provjerava jesu li promjene ispravno pohranjene u bazu podataka.
Prioritet   [1-5] | 1
Izvor/Porijeklo | Dokument opisa problemske domene 

![Skica definiranja vozila u voznom parku](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/96433ecf-b40b-43d5-aa45-9bce8bbd2bc9)


Identifikator |FZ-2
-- | --
Zahtjev | Sustav će omogućiti definiranje autobusnih stanica uz mogućnost ažuriranja.
Obrazloženje | Ova funkcionalnost omogućuje precizno definiranje lokacija autobusnih stajališta kako bi putnici mogli jasno vidjeti raspored dolazaka autobusa na određenu stanicu.
Način   provjere | Provjera se može izvršiti provjerom mogućnosti unosa, izmjene i brisanja stanica putem korisničkog sučelja sustava.
Prioritet   [1-5] | 1
Izvor/Porijeklo | Dokument opisa problemske domene 

![Skica definiranja autobusnih stanica](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/4e0cb000-3ac0-4c3f-b46d-647210f44657)


Identifikator |FZ-3
-- | --
Zahtjev | Sustav će omogućiti definiranje voznih linija
Obrazloženje | Ova funkcionalnost omogućuje precizno planiranje ruta i voznih redova kako bi se osigurala točnost i učinkovitost gradskog prijevoza.
Način   provjere | Provjera se može izvršiti kroz simulaciju unosa, izmjene i brisanja linija te definiranja voznog reda za svaku liniju, uz provjeru ispravnosti prikaza voznih redova putem korisničkog sučelja.
Prioritet   [1-5] | 1
Izvor/Porijeklo | Dokument opisa problemske domene 

![Skica defiranja voznih linija i voznog reda](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/dff719cd-305f-4994-9006-dca872698f48)


Identifikator |FZ-4
-- | --
Zahtjev | Sustav će omogućiti definiranje voznog reda
Obrazloženje | Ova funkcionalnost omogućuje precizno planiranje ruta i voznih redova kako bi se osigurala točnost i učinkovitost gradskog prijevoza.
Način   provjere | Provjera se može izvršiti kroz simulaciju unosa, izmjene i brisanja linija te definiranja voznog reda za svaku liniju, uz provjeru ispravnosti prikaza voznih redova putem korisničkog sučelja.
Prioritet   [1-5] | 1
Izvor/Porijeklo | Dokument opisa problemske domene 

![Skica defiranja voznih linija i voznog reda](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/dff719cd-305f-4994-9006-dca872698f48)


Identifikator |FZ-5
-- | --
Zahtjev | Sustav će omogućiti praćenje lokacije autobusa u stvarnom vremenu
Obrazloženje | Ova funkcionalnost omogućuje putnicima da putem aplikacije ili internetskog preglednika prate položaj autobusa te planiraju svoje putovanje.
Način   provjere | Provjera se može izvršiti praćenjem stvarnog položaja autobusa na karti putem korisničkog sučelja ili mobilne aplikacije.
Prioritet   [1-5] | 2
Izvor/Porijeklo | Dokument opisa problemske domene 

![Skica praćenja lokacije autobusa](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/36d418f9-da20-4c74-9593-67330267aa1a)


Identifikator |FZ-6
-- | --
Zahtjev | Sustav će omogućiti ispis informacija o voznom parku, stanicama, linijama i voznim redovima
Obrazloženje | Ova funkcionalnost omogućuje pregled informacija o voznom parku, stanicama, linijama i voznim redovima kako bi se olakšala komunikacija unutar tvrtke i s putnicima. Također pruža korisnicima jasne smjernice za planiranje putovanja.
Način   provjere | Provjera se može izvršiti kroz generiranje i ispis informacija putem korisničkog sučelja ili izvoza podataka u odgovarajući format.
Prioritet   [1-5] | 1
Izvor/Porijeklo | Dokument opisa problemske domene 

![Skica informacija o voznom parku, stanicama, linijama i voznim redovima](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/5f8a631c-3dbf-46d9-a1ca-34cefe9e873d)


Identifikator |FZ-7
-- | --
Zahtjev | Sustav će omogućiti prikaz autobusnih linija i voznih redova na autobusnim stanicama za putnike.
Obrazloženje | Omogućiti prikaz autobusnih linija i voznih redova na autobusnim stanicama za putnike kako bi olakšao planiranje putovanja i pružio korisne informacije o rasporedu dolazaka autobusa.
Način   provjere | Informacije o autobusnim linijama i voznim redovima na stanicama vidljive svim korisnicima
Prioritet   [1-5] | 1
Izvor/Porijeklo | Dokument opisa problemske domene 

![Skica prikaza autobusnih linija i voznih redova na autobusnim stanicama](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/4217168d-d755-47d9-a273-bb8abaa313b2)


Identifikator |FZ-8
-- | --
Zahtjev | Sustav će omogućiti kupovinu karata putem kioska na autobusnim stanicama.
Obrazloženje | Ova funkcionalnost omogućuje putnicima brzu i jednostavnu kupovinu karata bez potrebe za čekanjem u redu kod vozača.
Način   provjere | Provjera se može izvršiti kroz simulaciju kupovine karata putem kioska te provjerom ispravnosti izdavanja karata i plaćanja.
Prioritet   [1-5] | 2
Izvor/Porijeklo | Dokument opisa problemske domene 

![Skica kupnje karata preko kioska](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/84c3f381-16ec-47ac-a8bc-aaba978649b3)


Identifikator |FZ-9
-- | --
Zahtjev | Sustav će omogućiti očitavanje karata putnika na ulazu u autobus putem uređaja za skeniranje karata.
Obrazloženje | Ova funkcionalnost omogućuje automatsku verifikaciju karata putnika radi ubrzanja procesa ukrcavanja te također pomaže u iskazivanju statistike o broju ljudi u autobusu u koje vrijeme.
Način   provjere | Provjera se može izvršiti kroz simulaciju očitavanja karata putnika te provjerom ispravnosti skeniranja karata.
Prioritet   [1-5] | 2
Izvor/Porijeklo | Dokument opisa problemske domene 

![Skica očitavanja karata u autobusu](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/b0ad1bd7-7be3-4ef5-86e1-63a3ac7bf73d)


### 3.1. Dinamika realizacije zahtjeva
U inicijalnoj verziji softvera „Gradski prijevoz Varaždin 1.0“ biti će realizirani samo zahtjevi sa većim prioritetom. To uključuje:
* **FZ-1 -** Sustav će omogućiti definiranje vozila u voznom parku
* **FZ-2 -** Sustav će omogućiti definiranje autobusnih stanica uz mogućnost unosa, izmjene i brisanja stanica.
* **FZ-3 -** Sustav će omogućiti definiranje voznih linija
* **FZ-4 -** Sustav će omogućiti definiranje voznog reda
* **FZ-5 -** Sustav će omogućiti praćenje lokacije autobusa u stvarnom vremenu
* **FZ-6 -** Sustav će omogućiti ispis informacija o voznom parku, stanicama, linijama i voznim redovima
* **FZ-7 -** Sustav će omogućiti prikaz autobusnih linija i voznih redova na autobusnim stanicama za putnike.

U narednim verzijama tj. u verziji 2.0 planirana je realizacija ostalih zahtjeva:
* **FZ-8 -** Sustav će omogućiti kupovinu karata putem kioska na autobusnim stanicama.
* **FZ-9 -** Sustav će omogućiti očitavanje karata putnika na ulazu u autobus putem uređaja za skeniranje karata.


## 4. Nefunkcionalni zahtjevi

### 4.1. Izgled softvera
* **NFZ - 1** Sustav će interakciju s korisnikom provoditi preko grafičkog sučelja kako bi se osigurala intuitivnost i korisničko iskustvo prilikom praćenja vozila i pregleda voznih redova.
* **NFZ – 2** Sustav će pratiti formalan/korporativni stil grafičkog sučelja radi održavanja koherentnosti s identitetom i imidžom tvrtke Gradski autobusi Varaždin.

### 4.2. Performanse softvera
* **NFZ- 3** Sustav će biti dostupan 24 sata na dan 365 dana u godini.

## 5. Skice zaslona

### 5.1. Skica definiranja vozila u voznom parku
![Skica definiranja vozila u voznom parku](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/3decd13d-7d27-4d7e-8ed7-b8df27ce8e2b)

### 5.2. Skica definiranja autobusnih stanica
![Skica definiranja autobusnih stanica](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/ab2c62b4-18dc-4a45-95a4-e694c2ec71bc)

### 5.3. Skica definiranja voznih linija
![Skica definiranja voznih linija i voznog reda](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/28641f55-a1c4-41f4-bc82-421fda338634)

### 5.4. Skica definiranja voznog reda
![Skica definiranja voznih linija i voznog reda](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/28641f55-a1c4-41f4-bc82-421fda338634)

### 5.5. Skica praćenja lokacije autobusa
![Skica praćenja lokacije autobusa](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/dc9bcbf0-b816-46af-9569-9f0c9d955df8)

### 5.6. Skica informacija o voznom parku, stanicama, linijama i voznim redovima
![Skica informacija o voznom parku, stanicama, linijama i voznim redovima](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/afb6d4d8-70f4-4af2-b2c7-4ed3f2de9bf2)

### 5.7. Skica prikaza autbusnih linija i voznih redova na autobusnim stanicama
![Skica prikaza autobusnih linija i voznih redova na autobusnim stanicama](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/fa93a64e-63b8-4d2e-b538-986571689f1c)

### 5.8. Skica kupnje karata preko kioska
![Skica kupnje karata preko kioska](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/1eabd56d-df51-482a-9b80-0bbb3edcb843)

### 5.9. Skica očitavanja karata u autobusu
![Skica očitavanja karata u autobusu](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/03232627-b46a-4ac7-8f04-db72df4d9616)


