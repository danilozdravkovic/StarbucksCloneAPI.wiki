# Domen
Domen koji aplikacija pokusava da resi je online prodavnica pica i jela (kopija starbucks sajta).Proizvodi su rasporedjeni u kategorije i svaki proizvod ima dodatke koju mu inicijalno pripadaju i dodakte koje korisnik moze da menja u toku porudzbine.Korisnik moze da dodaje proizvode u korpu, menja proizvode u korpi i na kraju da kreira porudzbinu.

# Funkcionalnosti
* Autorizacija se vrsi uz pomoc JWT Tokena, koji definise korisnikove privilegije i identitet.
* U zavisnosti od privilegija korisnici mogu da menjaju celokupan sadrzaj aplikacije.
* Korisnik sa privilegijom 4 moze da menja privilegije drugih korisnika, osim ako taj korisnik za koga se menja privilegija takodje moze da menja privilegije.
* Svaki prikaz koji vraca niz objekata ukljucuje stranicenje i pretragu po kljucnim recima, a negde i po datumu,ceni i slicno.
* Audit log - belezenje svakog pokusaja izvrsavanja use case-a sa mogucnoscu pretrazivanja istih.
* Mapiranje izmedju 2 objekta vrsi se AutoMapperom.
* Svaki endpoint koji menja stanje aplikacije ima detaljnu validaciju svih podataka koji stizu sa fronta.
* Prilikom kreiranja proizvoda vrsi se upload jednog filea(slike).
* Upotreba middleware-a za globalni exception handling.