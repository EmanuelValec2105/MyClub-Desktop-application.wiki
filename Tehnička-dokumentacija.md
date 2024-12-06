# Specifikacija korisničkih zahtjeva

## Uvod

## Općeniti opis

### Funkcije proizvoda 

Na početku se korisnik mora registrirati i zatim prijaviti u sustav. 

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