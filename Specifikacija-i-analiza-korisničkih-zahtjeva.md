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

VR – vozni red

Gradski autobusi Varaždin – Naziv tvrtke koja se baci gradskim prijevozom u gradu Varaždinu nad kojom se provodi digitalizacija.

### 1.4. Reference
1. "830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841 
2. Dokument opisa problemske domene 

### 1.5. Struktura dokumenta
U **poglavlju 2** detaljno ćemo analizirati softversko rješenje "Gradski prijevoz Varaždin", kontekst njegove primjene te interakciju s korisnicima, drugim sustavima, softverskim rješenjima, hardverom i komunikacijskim tehnologijama. Nadalje, pružit ćemo sažet opis osnovnih funkcionalnosti ovog softvera, profil korisnika koji će ga koristiti te potencijalna ograničenja koja mogu utjecati na razvoj ove aplikacije. Ova analiza će obuhvatiti obje verzije softvera.

U  **poglavlju 3** precizno ćemo definirati funkcionalne zahtjeve za "Gradski prijevoz Varaždin" na razini detalja koja omogućuje dizajnerima i programerima da započnu s planiranjem i implementacijom rješenja. Osim toga, ovaj dio će pružiti osnovu za testere kako bi osmislili testne slučajeve.

U **poglavlju 4** detaljno ćemo definirati nefunkcionalne zahtjeve za "Gradski prijevoz Varaždin", koji će biti ključni za arhitektonski dizajn, odabir tehnoloških rješenja i pristupa implementaciji. Ovi zahtjevi bit će bitni smjernici za dizajnere i programere tijekom procesa razvoja softvera.

U **poglavlju 5** ćemo prikazati način interakcije korisnika s "Gradski prijevoz Varaždin" kroz skicu grafičkog korisničkog sučelja.


## 2. Općeniti opis

### 2.1. Perspektiva proizvoda

### 2.2. Funkcije proizvoda

### 2.3. Karakteristike korisnika

### 2.4. Ograničenja

### 2.5. Pretpostavke i ovisnosti

### 2.6. Ostalo


## 3. Funkcionalni zahtjevi
Identifikator | Jedinstveni identifikator zahtjeva.
-- | --
Zahtjev | Opis zahtjeva u obliku „Sustav će   omogućiti <funkcionalnost> <objekt> uz <ograničenja>“.   Stil pisanja treba biti ujednačen. Prilikom formulacije vodite se prihvaćenim   smjernicama za definiranje zahtjeva, kao npr. onima navedenim u INCOSE   Smjernicama za pisanje zahtjeva.
Obrazloženje | Obrazloženje zašto zahtjev   postoji/zašto je potreban.
Način   provjere | Kriterij provjere ili testni scenarij   koji će omogućiti utvrđivanje je li zahtjev ispunjen ili nije.
Prioritet   [1-5] | Prioritet zahtjeva (1 – najveći   prioritet, 5 najmanji prioritet)
Izvor/Porijeklo | Naziv dokumenta kojim je zahtjev   propisan ili dionika koji je podnio zahtjev.

### 3.1. Dinamika realizacije zahtjeva


## 4. Nefunkcionalni zahtjevi

### 4.1. Izgled softvera

### 4.2. Upotrebljivost softvera

### 4.3. Performanse softvera

### 4.4. Izvođenje softvera i okruženje

### 4.5. Sigurnost i privatnost

### 4.6. Ostalo

## 5. Skice zaslona
