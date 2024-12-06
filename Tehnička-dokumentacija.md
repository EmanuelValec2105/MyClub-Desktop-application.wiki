# 5. Specifikacija korisničkih zahtjeva

## 5.1. Uvod

### 5.1.1. Svrha

Svrha ovog dokumenta je pružiti jasno definiranu specifikaciju zahtjeva za softversko rješenje namijenjeno upravljanju sportskim klubom. Dokument je namijenjen svim sudionicima projekta, uključujući tim za razvoj, naručitelja te korisnike sustava (administratore, trenere i članove kluba). Njegov cilj je osigurati razumijevanje svih funkcionalnosti i ograničenja sustava kako bi se olakšala implementacija, testiranje i korištenje rješenja. Dokument služi kao temelj za dizajn, razvoj i testiranje aplikacije.

### 5.1.2. Opseg

Ova aplikacija pod nazivom "MyClub" (naziv koji će se koristiti u ostatku dokumenta) pokriva domenu upravljanja sportskim klubovima i omogućuje lakšu organizaciju, komunikaciju i praćenje sportskih aktivnosti unutar kluba. Olakšava rad sportskim trenerima, sportašima, kao i upravi kluba kroz digitalizaciju administrativnih zadataka, poput vođenja termina treninga, statistika momčadi, evidencije dolazaka i praćenja članarina.

Sportski klubovi često imaju problema s učinkovitim upravljanjem rasporedima treninga, komunikacijom između trenera i sportaša, vođenjem evidencije dolazaka, članarina i financijskih izvještaja. Ručno vođenje ovih zadataka može biti dugotrajno i sklono greškama, a često nedostaje i centralizirani sustav koji omogućuje svim korisnicima (sportašima, trenerima, upravi) jednostavan pregled i upravljanje ključnim informacijama u realnom vremenu kao MyClub.

### 5.1.3. Definicije, akronimi, skraćenice
### 5.1.4. Reference
### 5.1.5. Struktura dokumenta

## 5.2. Općeniti opis

### 5.2.1. Perspektiva proizvoda

Softversko rješenje za upravljanje sportskim klubom zamišljeno je kao neovisno i samostalno, ali može biti integrirano s drugim sustavima ako se ukaže potreba. Glavna svrha je digitalizacija procesa poput upravljanja članovima, treninzima, događajima i financijama, čime zamjenjuje tradicionalne metode vođenja evidencija.

Osnovna tehnologija uključuje relacijsku bazu podataka za pohranu podataka i web servise za slanje obavijesti (npr. SMTP). Komunikacija se odvija putem TCP/IP protokola, a razmjena podataka koristi JSON ili XML formate, osiguravajući kompatibilnost s vanjskim sustavima.

### 5.2.2. Funkcije proizvoda

Glavne funkcije softverskog rješenja:

* Registracija i prijava korisnika
* Upravljanje korisničkim profilima (prikaz i ažuriranje podataka)
* Upravljanje terminima treninga (pregled, zakazivanje, odgađanje)
* Pregled i potvrda dolazaka na treninge (potvrđivanje ili otkazivanje dolaska)
* Evidencija dolazaka (vođenje evidencije i izrada izvještaja o prisutnosti)
* Evidencija članarina i plaćanja
* Upravljanje službenim utakmicama (pregled, zakazivanje, odgađanje)
* Izrada izvještaja za utakmice (evidencija rezultata, performansa igrača, broj kartona)
* Ocjenjivanje sportaša i praćenje napretka

### 5.2.3. Karakteristike korisnika

Softversko rješenje namijenjeno je različitim grupama korisnika s različitim ulogama unutar sportskog kluba:

* Administratori

  *  Glavne odgovornosti: Upravljanje podacima o trenerima, članarinama i financijama kluba.
  * Razina tehničke pismenosti: Srednja do visoka.
  * Učestalost korištenja: Redovito.

* Treneri

  * Glavne odgovornosti: Organizacija i praćenje treninga, evidencija dolazaka, praćenje rezultata i ocjenjivanje sportaša.
  * Razina tehničke pismenosti: Osnovna do srednja.
  * Učestalost korištenja: Redovito tijekom treninga i natjecanja.

* Sportaši

  * Glavne odgovornosti: Pregled osobnih podataka, potvrda dolazaka na treninge, pregled ocjena i rezultata.
  * Razina tehničke pismenosti: Osnovna
  * Učestalost korištenja: Povremeno, ovisno o rasporedu treninga i događanja.

### 5.2.4. Ograničenja

* Zakonske i korporativne regulative: Poštivanje zakonskih zahtjeva za zaštitu osobnih podataka (npr. GDPR), potreba za vođenjem financijske dokumentacije na način propisan zakonom (evidencija članarina, plaćanja i sl.) te eventualne interne politike kluba u pogledu sigurnosti, upravljanja identitetima, prava pristupa i pohrane podataka.

* Hardverska i tehnološka ograničenja: Ograničenja performansi i dostupnosti infrastrukture (npr. serverski kapacitet, brzina internetske veze) i  mogućnost potrebe za podrškom zastarjelih sustava ili ograničenih uređaja (sporiji procesori, manje memorije, ograničena povezivost).

* Integracija s drugim sustavima: Integracija s postojećim internim sustavima kluba, koji mogu biti zastarjeli, slabo dokumentirani ili teško prilagodljivi, te ovisnost o vanjskim servisima (npr. za slanje e-maila ili online plaćanja) čije promjene u API-ju ili dostupnosti mogu utjecati na rad aplikacije.


### 5.2.5. Pretpostavke i ovisnosti

* Pretpostavke

   * Pretpostavlja se da neće doći do značajnih zakonskih promjena koje bi utjecale na način vođenja evidencije članarina, evidencije sportskih rezultata ili evidencije osobnih podataka članova kluba.
   * Pretpostavlja se da trenutačni način komunikacije (e-mail) i korišteni API-ji (npr. za slanje emailova ili integracije s kalendarima) neće prestati 
   s radom niti se bitno promijeniti u bliskoj budućnosti.
   * Pretpostavlja se da će sve uobičajene tehnološke platforme (operacijski sustavi, preglednici, uređaji) biti podržane bez potrebe za značajnim izmjenama u zahtjevima.

* Ovisnosti

   * Što će se dogoditi ako dođe do promjene u zakonskoj regulativi (npr. novi GDPR zahtjevi, drugačiji propisi o vođenju sportske dokumentacije) koja bi mogla uvjetovati prilagodbu zahtjeva ili načina vođenja evidencije?
   * Hoće li klub u budućnosti zahtijevati integraciju s dodatnim sustavima (npr. sustavi za online plaćanja koji mogu imati drugačije zahtjeve ili nove API-je)?
   * Postoji li mogućnost uvođenja novih modula ili značajnih funkcionalnih proširenja (npr. sustav za online prijenose utakmica, napredna analitika za treninge) koji bi zahtijevali prilagodbu postojećih zahtjeva?
   * Hoće li se u budućnosti tražiti integracija s mobilnim aplikacijama, pametnim satovima ili drugim IoT uređajima, što bi moglo promijeniti način prikupljanja i prikaza podataka te zahtjeve za sigurnost i performanse?

### 5.2.6. Ostalo

Trenutno nema.

## 5.3. Funkcionalni zahtjevi

F01| Registracija / Prijava
-|-
Zahtjev | Sustav će omogućiti registraciju i prijavu korisnika uz unos e-mail adrese, lozinke i kratkog opisa korisnika. Klub će odlučiti o primitku ili odbijanju upisa, a primljeni korisnici će se prijavljivati pomoću e-mail adrese i lozinke.
Obrazloženje| Registracija je potrebna kako bi samo ovlašteni korisnici mogli pristupiti sustavu te podacima, a klub može kontrolirati tko je primljen u aplikaciju.
Način provjere| Kod registracije korisnik ispunjava podatke te šalje zahtjev za registraciju. Nakon što je zahtjev odobren, korisnik se prijavljuje pomoću odabrane e-mail adrese i lozinke.
Prioritet [1-5] | 1
Izvor / Porijeklo| Specifikacija projekta, Fran Kundih

F03| Upravljanje terminima treninga
-|-
Zahtjev | Sustav će omogućiti autoriziranim korisnicima (trenerima) pregled postojećih treninga, izradu novog treninga i odgodu treninga.
Obrazloženje| Treneri moraju imati navedene mogućnosti kako bi korisnici imali ažuran raspored treninga u svakom trenutku. 
Način provjere| Nakon uspješno unesenog treninga u sustav, novi trening se pojavljuje u rasporedu. Svim korisnicima se šalje obavijest o novom treningu na mail. Isti vrijedi i za brisanje, nakon uspješnog brisanja treninga, trening se briše iz rasporeda i svim korisnicima se šalje mail o obrisanom treningu.
Prioritet [1-5] | 2
Izvor / Porijeklo| Specifikacija projekta, Emanuel Valec

F05| Evidencija dolazaka
-|-
Zahtjev | Sustav će omogućiti autoriziranim korisnicima (trenerima) da vode evidenciju dolaska te će korisnici moći pregledati svoje dolaske. Osim toga, treneri će moći izraditi izvještaje o redovitosti članova.
Obrazloženje| Kada korisnici dođu na trening moraju evidentirati svoj dolazak. Na svojem profilu, svaki korisnik će moći pregledati svoje evidencije. Trener će moći izraditi izvještaj o redovitosti članova na kojem će biti popis svih članova i zabilježene evidencije.
Način provjere| Nakon uspješne evidencije dolaska, na korisnikovom profilu se pojavljuje nova evidencija s današnjim datumom. Kada trener pritisne na gumb za izradu izvještaja, generira se novi izvještaj.  
Prioritet [1-5] | 3
Izvor / Porijeklo| Specifikacija projekta, Emanuel Valec

F06| Evidencija članarina i plaćanja
-|-
Zahtjev | Sustav će omogućiti klubu vođenje evidencije o plaćenim i neplaćenim članarinama te ostalim troškovima.
Obrazloženje| Klub će imati pristup evidenciji članarina koja je potrebna za učinkovito praćenje i upravljanje financijama kluba
Način provjere| Klub šalje uplatnicu svojim sportašima, te nakon što korisnici naprave uplatu, klub ima evidenciju tko je napravio uplatu za članarinu a tko nije
Prioritet [1-5] | 3
Izvor / Porijeklo| Specifikacija projekta, Fran Kundih

F08| Izrada izvještaja sa utakmice
-|-
Zahtjev | Sustav će omogućiti autoriziranim korisnicima (trenerima) evidenciju svih bitnih informacija sa utakmice koje su potrebne za daljnje odluke i moći će izraditi izvještaj s evidentiranim informacijama. 
Obrazloženje| Trenerima su potrebne informacije sa utakmice (npr. rezultat, kartoni, performanse igrača. i sl.) za daljnje odluke i analize. Kako bi imali sve na jednom mjestu moći će si po potrebi izraditi izvještaj.  
Način provjere| Nakon popunjavanja svih polja forme za evidencija informacija sa utakmice, forma se zatvara i prikazuje se nova evidencija. 
Prioritet [1-5] | 3
Izvor / Porijeklo| Specifikacija projekta, Emanuel Valec

F09| Ocjenjivanje sportaša
-|-
Zahtjev | Sustav će omogućiti trenerima da tjedno ocjenjuju sportaše unosom brojčane ocjene i opcionalnog opisa. Sportaši će moći pregledati svoje dosadašnje ocjene i komentare trenera.
Obrazloženje| Ocjenjivanje sportaša omogućuje trenerima praćenje napretka članova tima te pružanje povratnih informacija koje potiču daljnji razvoj sportaša.
Način provjere| Trener unosi brojčanu vrijednost ocjene i komentar sportašu, zatim sportaš provjerava ukoliko se povratna informacija ispravno prikazala.
Prioritet [1-5] | 3
Izvor / Porijeklo| Specifikacija projekta, Fran Kundih



## 5.4. Nefunkcionalni zahtjevi

### 5.4.1. Izgled softvera
### 5.4.2. Upotrebljivost softvera
### 5.4.3. Performanse softvera
### 5.4.4. Izvođenje softvera i okruženje
### 5.4.5. Sigurnost i privatnost

## 5.5. Skice zaslona

# 6. Dizajn softverskog sustava

## Arhitektura sustava

## Detaljna specifikacija slučajeva korištenja

## Detaljna specifikacija vizualizacije podataka


# 7. Podaci o testiranju


# 8. Podešavanje razvojne okoline


# 9. Uvođenje programa u rad


# 10. Korisnička dokumentacija