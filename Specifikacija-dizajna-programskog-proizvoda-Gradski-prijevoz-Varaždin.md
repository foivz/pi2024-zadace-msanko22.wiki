# Specifikacija dizajna programskog proizvoda Gradski prijevoz Varaždin
## 2.1. Opis slučajeva korištenja
U nastavku je prikazan dijagram slučajeva korištenja svih funkcionalnih zahtjeva programskog proizvoda Gradski prijevoz Varaždin. Dijagram se sastoji od dvije uloge i 9 slučajeva korištenja. 2 slučajeva korištenja će detaljnije biti obrađeni u sljedećim poglavljima dokumenta. Funkcionalni zahtjevi su zapisani u skraćenom obliku radi preglednosti, ali i dalje zadržavaju svoju razumljivost. Funkcionalni zahtjevi su:

- FZ-1 Sustav će omogućiti definiranje vozila u voznom parku.
- FZ-2 Sustav će omogućiti definiranje autobusnih stanica uz mogućnost ažuriranja.
- FZ-3 Sustav će omogućiti definiranje voznih linija.
- FZ-4 Sustav će omogućiti definiranje voznog reda.
- FZ-5 Sustav će omogućiti praćenje lokacije autobusa u stvarnom vremenu.
- FZ-6 Sustav će omogućiti ispis informacija o voznom parku, stanicama, linijama i voznim redovima.
- FZ-7 Sustav će omogućiti prikaz autobusnih linija i voznih redova.
- FZ-8 Sustav će omogućiti kupovinu karata putem kioska na autobusnim stanicama.
- FZ-9 Sustav će omogućiti očitavanje karata putnika na ulazu u autobus putem uređaja za skeniranje karata.

### 2.1.1. Dijagram slučajeva korištenja

![Use Case glavni](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/2c206adb-e42b-4f4d-9a13-fd1ab73ddcd7)

## 2.2. Specifikacija slučaja korištenja <i> Definiranje autobusnih stanica uz mogućnost ažuriranja </i>

### 2.2.1. Detaljna specifikacija <i> Definiranje autobusnih stanica uz mogućnost ažuriranja </i>
U nastavku navedena je detaljna specifikacija za slučaj korištenja <i> Definiranje autobusnih stanica uz mogućnost ažuriranja </i>. Unutar tablice navedeni su naziv, kratak opis, sudionici, okidač, preduvjet, stanje sustava nakon izvršenja, iznimke, stanje sustava nakon pojave iznimke, standardni proces te alternativni proces.


Naziv| Opis
-- | --
Naziv | Definiranje autobusnih stanica uz mogućnost ažuriranja 
Kratki opis | Zaposlenik unosi, briše ili mijenja stanice iz sustava
Sudionici | Zaposlenik
Okidači | Zaposlenik pristupa definiranju autobusnih stanica
Preduvjet | Zaposlenik mora biti prijavljen u sustav
Stanje sustava nakon uspješnog izvršenja | U sustav je definirana nova autobusna stanica
Iznimke | Autobusna stanica je već do prije unesena
Stanje sustava nakon pojave iznimke | Nije definirana nova autobusna stanica
Standardni proces |  (1) Zaposlenik pristupa obrascu za definiranje autobusnih stanica u sustav <br> (2) Sustav prikazuje obrazac za definiranje autobusnih stanica  <br> (3) Zaposlenik unosi informacije o autobusnoj stanici  <br> (4) Zaposlenik želi pohraniti informacije koje je unio za autobusnu stanicu.  <br> (5) Sustav provjerava ispravnost unesenih informacija  <br> (6) Sustav zabilježuje promjene i sprema podatke u svoju bazu podataka  <br> (7) Sustav šalje obavijest o uspješnom spremanju informacija  <br> (8) Zaposlenik zaprima obavijest  <br> (9) Sustav zatvara obrazac za definiranje autobusnih stanica
Alternativni proces | 1. <br> (1-2) Kao i kod standardni proces prvi <br> (3) Zaposlenik mijenja informacije o autobusnoj stanici  <br> (4-9) Kao i kod standardnog procesa <br> 2. <br> (1-2) Kao i kod standardni proces prvi <br> (3) Zaposlenik briše informacije o autobusnoj stanici  <br> (4-9) Kao i kod standardnog procesa <br> 3. <br> (1-3) Kao i kod standardni proces prvi <br> (4) Zaposlenik unosi neispravne informacije o autobusnoj stanici  <br> (5) Sustav prikazuje grešku <br> (6) Zaposlenik ispravio grešku u informacijama o autobusnoj stanici <br> (7-19) Kao i od (6-9) u standardnom procesu <br> 4. <br> (1-3) Kao i kod standardni proces prvi <br> (4) Zaposlenik odustaje od unosa  <br> (5) Sustav zatvara obrazac 


### 2.2.2. Skice ekrana uključenih u <i> Definiranje autobusnih stanica uz mogućnost ažuriranja </i>

Skice ekrana za slučaj korištenja <i> Definiranje autobusnih stanica uz mogućnost ažuriranja </i> sastoje se od obrasca koji u sebi sadrži podatke o stanici (Broj stanice, Naziv/Adresa stanice, Dodatni opis, Br. perona na stanici, Linija, Kapacitet) te sadrži i gumbe za upis nove stanice  i gumba za odustajanje od radnje. Sustav tijekom unosa podataka provjerava njihovu točnost i postoji li navedena stanica u sustavu od ranije. Nakon završetka unosa, sustav prikazuje poruku o uspješnosti upisa stanice.


![Skica definiranja autobusnih stanica](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/ab776c4e-a20a-471a-8788-23ad9426d5dd)
![Slika obrazac za novo vozilo1](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/887eea1f-7ead-4a8f-9289-44557e679d65)
![Slika obrazac za novo vozilo2](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/4e382cf4-fb0d-4243-bb83-5935fee0f5ea)
![Slika obrazac za novo vozilo3](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/16411e2e-dbd3-4d2b-9a6b-427cdb869b5c)


### 2.2.3. Dijagram slijeda <i> Definiranje autobusnih stanica uz mogućnost ažuriranja </i>

Dijagram slijeda razine dizajna prikazuje kako zaposlenik komunicira s sustavom prilikom definiranja autobusnih stanica s mogućnošću ažuriranja. Dijagram prikazuje interakciju zaposlenika i sustava uz prikaz interne komunikacije između objekata sustava. U dijagramu su prikazane interakcije između instanci Zaposlenik (uloga), ObrazacZaDefiniranjeAutobusnihStanica (stereotip sustava), RepozitorijStanica (stereotip kontrole), Stanica (stereotip entiteta) i PristupBazipodataka (stereotip granice). Komunikacija se odvija putem poruka i odgovora između tih objekata.

Zaposlenik koristi obrazac za unos informacija o autobusnoj stanici. Ostale radnje poput dodavanja vozila, provjere ispravnosti i spremanja informacija odvijaju se interno unutar sustava. Nakon provjere unesenih informacija, stvara se objekt Stanica koji se zatim sprema u bazu podataka. Obavijest o uspješnom spremanju informacija šalje se zaposleniku putem entiteta Stanica. U slučaju da zaposlenik pritisne gumb "Odustani", informacije se neće spremiti u bazu podataka, a obrazac će se zatvoriti.

![Dijagram slijeda UC1](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/5ca85f92-c800-425e-bfe5-860c96b95c2f)


### 2.2.4. Dijagram aktivnosti <i> Definiranje autobusnih stanica uz mogućnost ažuriranja </i>

Dijagram srednje razine detalja aktivnosti za slučaj korištenja <i> Definiranje autobusnih stanica uz mogućnost ažuriranja </i> prikazuje interakciju između zaposlenika i sustava "gradski prijevoz Varaždin". Proces počinje kada zaposlenik pristupa obrascu za definiranje autobusnih stanica. Nakon toga, zaposlenik unosi informacije o autobusnoj stanici i traži njihovo spremanje pritiskom na gumb "Upiši". Ako zaposlenik pritisne gumb "Odustani", forma za definiranje se zatvara.

Sustav uspostavlja vezu s bazom podataka radi unosa informacija o autobusnoj stanici. Ako su unesene informacije ispravne, sustav ih sprema u bazu podataka, provjerava jesu li se podaci uspješno spremljeni te šalje povratnu poruku zaposleniku o uspješnosti spremanja.

![Dijagram aktivnosti 1](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/4817feb3-44c6-41d9-b63d-8fa569eff3d5)

### 2.2.5. Dijagram klasa <i> Definiranje autobusnih stanica uz mogućnost ažuriranja </i>

U ovom dijelu prikazan je dijagram klasa za slučaj korištenja <i> Definiranje autobusnih stanica uz mogućnost ažuriranja </i>. Na dijagramu je definirano pet klasa od kojih he jedna apstraktna. Apstraktna klasa InformacijeoStranici sadrži sve ono što općenito vrijedi za svaku autobusnu stanicu. Klasa RepozitorijStanica sadrži instancu klase Stanica te su povezane vezom kompozicije. Također, ova klasa je povezana vezom agregacije  s klasom PristupBaziPOdataka. Klasa ObrazacZaDefiniranjeStanice i klasa RepozitorijStanica povezane su vezom agregacije. Ova klasa je istom vezom povezana i sa klasom Stanicam jer međusobno potvrđuju spremljenost podataka u bazi podataka. Klasom apstrakcije povezane su klase koje samo dohvaćaju instance druge klase, dok su vezom kompozicije povezane klase koje nastaju unutar već stvorene klase (Stanica nastaje unutar RepozitorijStanica).

![Dijagram klasa 1](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/b1a4aa56-cfdd-45b6-a3d4-678943db86c3)

## 2.3. Specifikacija slučaja korištenja <i> Prikaz autobusnih linija i voznih redova </i>

### 2.3.1. Detaljna specifikacija <i> Prikaz autobusnih linija i voznih redova </i>
U nastavku navedena je detaljna specifikacija za slučaj korištenja <i> Prikaz autobusnih linija i voznih redova </i>. Unutar tablice navedeni su naziv, kratak opis, sudionici, okidač, preduvjet, stanje sustava nakon izvršenja, iznimke, stanje sustava nakon pojave iznimke, standardni proces te alternativni proces.

Naziv| Opis
-- | --
Naziv | Prikaz autobusnih linija i voznih redova
Kratki opis | Prikaz će biti u obliku izvještaja. Taj izvještaj kasnije omogućuje prikaz autobusnih linija i voznih redova na autobusnim stanicama za putnike, u obliku info panela, kako bi olakšao planiranje putovanja i pružio korisne informacije o rasporedu dolazaka autobusa.
Sudionici | Zaposlenik
Okidači | Zaposlenik pristupa generiranju izvještaja.
Preduvjet | (1) Zaposlenik je prijavljen u sustav. <br> (2) Autobusne stanice su definirane u sustavu. <br> (3) Autobusne linije su definirane u sustavu <br> (4) Vozni red definiran u sustavu
Stanje sustava nakon uspješnog izvršenja | Generiran je izvještaj koji se može postaviti na autobusnu stanicu.
Iznimke | Zaposlenik ne želi generirati izvještaj
Stanje sustava nakon pojave iznimke | Izvještaj nije kreiran
Standardni proces |  (1) Zaposlenik zahtjeva generiranje izvještaja za određenu autobusnu liniju i vozni red. <br> (2) Sustav započinje generiranje izvještaja  <br> (3) Sustav dohvaća informacije za odabrane kriterije. <br> (4) Sustav prikazuje informacije <br> (5) Zaposlenik traži ispis izvještaja <br> (3) Sustav ispisuje izvještaj <br> (6) Zaposlenik traži zatvaranje statističkog izvještaja. <br>(6) Sustav zatvara izvještaj.
Alternativni proces | (1) Izvještaj neće biti generiran



### 2.3.2. Skice ekrana uključenih u <i> Prikaz autobusnih linija i voznih redova </i>
Skice ekrana za slučaj korištenja <i> Prikaz autobusnih linija i voznih redova </i> sastoji se od obrasca koja u sebi sadrži okvir za odabir autobusne linije i voznog reda za koje zaposlenik želi generirati izvještaj. Obrazac se sastoji od  gumba "Generiraj" koji služi za prikaz iformacija odabrane autobusne linije i voznog reda. Nakon generiranja sadržaja, gumb se mijenja u "Ispis" koji pruža mogućnost ispisa dobivenih informacija u papirnati oblik te nakon toga se izlazi iz obrasca

![Izvještaj1](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/f1eaa149-6680-4073-b762-ece6eea0b375)
![Izvještaj2](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/92c43043-55b4-4d50-aef0-06e6d13a0f21)

![Skica prikaza autobusnih linija i voznih redova na autobusnim stanicama](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/4217168d-d755-47d9-a273-bb8abaa313b2)
![Izvještaj3](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/c2c9af1a-983f-4e7a-9fde-91e54896b5f6)

### 2.3.3. Dijagram slijeda <i> Prikaz autobusnih linija i voznih redova </i>
U ovom dijelu prikazan je dijagram slijeda razine dizajna za slučaj korištenja <i> Prikaz autobusnih linija i voznih redova </i>. Dijagram prikazuje interakciju zaposlenika i sustava uz prikaz interne komunikacije između objekata sustava. Dijagram se sastoji instanci Zaposlenik(uloga) , ObrazacZaGeneriranjeIzvještaja(stereotip sustava), KreatorIzvještaja(stereotip sustava), RepozitorijInformacija(stereotip kontrole), Izvještaj(stereotip entiteta) i PristupBaziPodataka (stereotip granice) te poruka i odgovora između instanci. Zaposlenik komunicira sa sustavom preko obrasca za generiranje izvještaja. Nakon odabira autobusne linije i voznog reda, unutar sustava se kreira izvještaj informacija za odabrane informacije. RepozitorijInformacija čita informacije iz baze podataka o odabranoj autobusnoj liniji i voznom redu i pomoću tih informacija se stvara objekt s tim informacijama. Izvještaj se na kraju prikazuje zaposleniku koji može dobiveni izvještaj ispisati. Na samom kraju se zatvara obrazac.

![Dijagram slijeda UC2](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/e9786b6c-23eb-40f4-a142-ba5a2fc55d17)

### 2.3.4. Dijagram aktivnosti <i> Prikaz autobusnih linija i voznih redova </i>

U ovom dijelu prikazan je dijagram aktivnosti srednje razine detalja za slučaj korištenja <i> Prikaz autobusnih linija i voznih redova </i>. U dijagram aktivnosti uključeni su zaposlenik i sustav "gradski prijevoz Varaždin". Slučaj započinje aktivnosti zaposlenika koji pristupa obrascu za generiranje izvještaja. Nakon toga, zaposlenik unosi potrebne informacije (autobusnu liniju i vozni red), uz pomoć gumba "Generiraj". Ukoliko je gumb pritisnut, uspostavlja se veza sa sustavom. Sustav stupa u kontakt s bazom podataka te se vrši dohvaćanje podataka o odabranoj autobusnoj stanici. Nakon dohvata podataka, KreatorIzvještaja kreira izvještaj i šalje ga formi za generiranje izvještaja koja ga prikazuje zaposleniku. Zaposlenik ima opciju odabrati gumb "Ispiši" kojim pokreće akciju ispisa izvještaja u papirnati oblik. Nakon završenog ispisa, sustav šalje poruku o uspješnom ispisu zaposleniku koji ju zaprima.

![Dijagram aktivnosti 2](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/477fc81f-28bd-43f4-8f45-934d1b7639e6)

### 2.3.5. Dijagram klasa <i> Prikaz autobusnih linija i voznih redova </i>
U ovom dijelu prikazan je dijagram klasa za slučaj korištenja <i> Prikaz autobusnih linija i voznih redova </i>. Iz prikazanog vidimo da se dijagram sastoji od 6 klasa i vezama među njima. Vezom agregacije povezane su klase PristupBaziPodataka, RepozitorijInformacija, KreatorIzvještaja i ObrazacZaGeneriranjeIzvještaja. A vezom kompozicije su povezane klase Informacije i RepozitorijInformacija, te također i klase KreatorIzvještaja sa klasom Izvještaj.

![Dijagram klasa 2](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/c7cef7c5-efbf-4677-ad2b-575db73cca60)


## 2.4. Kompletan dijagram klasa
U ovom dijelu prikazan je kompletan dijagram klasa koji povezuje sve klase koje smo prethodno analizirali u slučaju korištenja <i> Definiranje autobusnih stanica uz mogućnost ažuriranja </i> i slučaju korištenja <i> Prikaz autobusnih linija i voznih redova </i>. <i> Definiranje autobusnih stanica uz mogućnost ažuriranja </i> i  <i> Prikaz autobusnih linija i voznih redova </i> preko klase PristupBaziPodataka međusobno su povezani vezom agregacije. Oba slučajeva korištenja koriste klasu PristupBaziPodataka kako bi ostvarili svoje funcionalnosti koje smo prethodno upoznali.

![Kompletan dijagram klasa](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/878c6687-d2b2-4f98-a637-5c233ade5959)


## 2.5. Kompletan model podataka (ERA dijagram)
Prikazan je kompletan ERA model za slučajeve korištenja koji su bili detaljno analizirani. Općenito ERA model prikazuje entitete, njihove atribute i veze između entiteta. Sastoji se od 6 entiteta. A to su: <br> (1) Baza Podataka <br> (2) Autobusne stanice <br> (3) Obrazac za definiranje autobusnih stanica <br> (4) Zaposlenik <br> (5) Obrazac za generiranje izvještaja <br> (6) Izvještaj  
Svaki entitet ima svoje atribute te veze prema ostalim entitetima. TO jasnije vidimo u prikazu ERA modela.


![ERA model1](https://github.com/foivz/pi2024-zadace-msanko22/assets/162149594/ce73c645-8839-416b-8d9c-d535d5421160)

