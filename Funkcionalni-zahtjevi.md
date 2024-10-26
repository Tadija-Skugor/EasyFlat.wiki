# Funkcionalni zahtjevi

* Svi korisnici mogu inicirati javnu i privatnu diskusiju.
* U javnoj diskusiji sudjeluju svi korisnici, a u privatnoj osoba koja inicira diskusiju odabire listu sudionika. Dodavanjem suvlasnika u listu šalje se e-mail svakom sudioniku.
* U obje vrste diskusija vlasnik diskusije može ograničiti broj poruka.
* Vlasnik diskusije može pokrenuti glasanje u svakom trenutku (prilikom kreacije i tokom diskusije).
* Glasanje se sastoji od odabira pozitivnog ili negativnog odgovora na pitanje.
* Rezultati glasovanja se dinamički prikazuju sa svakim novim glasom.
* Aplikacija mora omogućiti istovremeni pristup više korisnika.
* Ako se pređe četvrtina pozitivnih glasova aplikacija nudi mogućnost pokretanja sastanka.
* Kreiranje sastanka se obavlja korištenjem sučelja vanske aplikacije.
* Aplikacija mora ostvariti serversko sučelje koje omogućava preuzimanje liste diskusija s pozitivnim ishodom glasanja. (naslov diskusije, poveznica na diskusiju, pitanje glasovanja)
* Administrator ima mogućnost kreirat ostale korisnike ili prihvatiti korisnike koji se žele registrirati. Prilikom registracije novog korisnika koriste se ime, prezime, lozinka, adresa elektroničke pošte te odabran stan sa liste svih stanova u zgradi.
* Korisnici mogu promijeniti osobne podatke te promjeniti lozinku koristeći prethodnu lozinku.
* Proces registracije I prijave bit će pojednostavljen korištenjem vanjskih servisa za autentfikaciju (OAuth 2.0).
* Implementacija arihve za diskusije koje su neaktivne više od 30 dana.
* Mogućnost pretraživanja diskusija pomoću ključnih riječi iz naslova. 
* Aplikacija mora ažurirati popis diskusija za sve korisnike prilikom kreiranja nove diskusije.
