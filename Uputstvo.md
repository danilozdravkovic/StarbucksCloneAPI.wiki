## Napomena
Ako se projekat pokreće u Debug režimu - prilikom neuspešne validacije podataka prijavljivaće se Exception (ali aplikacija neće pući i može nastavi sa radom) zato što to još uvek nije došlo do globalnog exception handlera koji vraća odgovarajući response. U Release režimu ovo radi ispravno.

# Podesavanje baze podataka

* U klasi SCContext promeniti parametar za konekciju sa bazom podataka u konstruktoru u odnosu na lokalnu masinu.
* U SSMS-u kreirati bazu sa imenom StarbuckClone
* U sledecoj sekciji se nalazi skripta za kreiranje baze podataka koju treba pokrenuti u napravljenoj StarbucskClone bazi

## Kredencijali za logovanje
* Autorizovan korisnik email:danilo@gmail.com password:Sifra1234 (ima sve privilegije autorizovanog korisnika)
* Admin email:admin@gmail.com password:Sifra1234 (ima sve privilegije)