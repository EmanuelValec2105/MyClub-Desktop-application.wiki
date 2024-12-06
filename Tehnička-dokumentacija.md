# Specifikacija korisničkih zahtjeva

## Uvod

## Općeniti opis

### Svrha

Svrha ovog dokumenta je pružiti jasno definiranu specifikaciju zahtjeva za softversko rješenje namijenjeno upravljanju sportskim klubom. Dokument je namijenjen svim sudionicima projekta, uključujući tim za razvoj, naručitelja te korisnike sustava (administratore, trenere i članove kluba). Njegov cilj je osigurati razumijevanje svih funkcionalnosti i ograničenja sustava kako bi se olakšala implementacija, testiranje i korištenje rješenja. Dokument služi kao temelj za dizajn, razvoj i testiranje aplikacije.

### Opseg

Ova aplikacija pod nazivom "MyClub" (naziv koji će se koristiti u ostatku dokumenta) predstavlja novo rješenje koje pokriva domenu upravljanja sportskim klubovima i omogućuje lakšu organizaciju, komunikaciju i praćenje sportskih aktivnosti unutar kluba. Olakšava rad sportskim trenerima, sportašima, kao i upravi kluba kroz digitalizaciju administrativnih zadataka, poput vođenja termina treninga, statistika momčadi, evidencije dolazaka i praćenja članarina.

Sportski klubovi često imaju problema s učinkovitim upravljanjem rasporedima treninga, komunikacijom između trenera i sportaša, vođenjem evidencije dolazaka, članarina i financijskih izvještaja. Ručno vođenje ovih zadataka može biti dugotrajno i sklono greškama, a često nedostaje i centralizirani sustav koji omogućuje svim korisnicima (sportašima, trenerima, upravi) jednostavan pregled i upravljanje ključnim informacijama u realnom vremenu poput MyClub.

### Funkcije proizvoda 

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

## Funkcionalni zahtjevi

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



## Nefunkcionalni zahtjevi


# Dizajn softverskog sustava

## Arhitektura sustava

## Detaljna specifikacija slučajeva korištenja

## Detaljna specifikacija vizualizacije podataka


# Podaci o testiranju


# Podešavanje razvojne okoline


# Uvođenje programa u rad


# 