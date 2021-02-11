3.1 Prikaz informacija neautentifikovanim korisnicima
-U navbaru postoje cetiri taba- prijava na sistem, registracija, pretrazivanje apoteka i pretrazivanje lekova.

3.2 Registracija korisnika i prijava na sistem
-Prilikom registracije korisnik u polje email mora da unese email adresu(text@gmail.com) i lozinku dva puta, da bi se uspesno registrovao. Kada se registruje, administratoru sistema u tabu registration requests se pojavljuje zahtev, koji on prihvata ili odbija. U oba slucaja korisnik ce biti obavesten na mailu, a ako je prihvacen, mora uci na link koji mu je poslat u istom. Tek nakon toga, korisnik moze da se prijavi.

3.3 Profil korisnika
- Kada se korisnik loguje kao pacijent, u navbaru ima sledece opcije:
  1. Change your profile- moze da menja informacije o sebi, ali ne i email adresu 
  2. Change your password- moze da menja lozinku tako sto ce uneti staru, i zatim dva puta novu
  3. Add allergy- dodavanje alergije na neki lek
  4. Reserve consultation - rezervisanje pregleda kod farmaceuta (3.16)
  5. All pharmacies - spisak svih apoteka, koje moze da pretrazuje.(3.8) Ukoliko odabere neku odredjenu apoteku klikom na dugme View pharmacy profile, otvorice mu se profil apoteke.
  6. Reservation history- istorija pregleda kod dermatologa, farmaceuta i istorija rezervisanih lekova. Pregledi i rezervacije koji su prosli se nalaze u podtabu DROPPED a aktivni u podtabu ACTIVE(3.15).
  7. Subscribed pharmacies - (3.23) spisak apoteka na koje je korisnik pretplacen
  8. Search medicaments - pregled i pretraga lekova

3.4 Profil administratora apoteke
- Kada se korisnik loguje kao adminitrator apoteke, u navbaru ima sledece opcije:
  1. Update:
	->Update profile - menja informacije o sebi
	->Update pharmacy - menja informacije o apoteci
	->Change password - promeni lozinku
  2.Create:
	->Available appointments -(3.12) kreira slobodne termine za dermatologe
	->Purchase order - (3.24) kreira narudzbenice
	->Promotions - (3.22) kreira akcije i promocije
  3.All purchase orders - lista svih narudzbenica za ovu apoteku
  4.All inquiries - lista svih upita koje su dermatolozi pravili za lekove
  5.Edit dermatologists - moze da pretrazuje sve dermatologe po imenu i prezimenu.
	->Moze da doda dermatologa u svoju apoteku klikom na dugme Add (ukoliko je dermatolog vec zaposlen izaci ce Warning za to).
	->Moze da ukloni dermatologa iz apoteke(ukoliko dermatolog nije zaposlen u apoteci izaci ce error za to, ukoliko dermatolog ima zakazane preglede izaci ce error za to)
  6.Edit medicaments - Moze da pretrazuje lekove po nazivu i tipu. 
	->Moze da menja kolicinu leka klikom na dugme change quantity
	->Moze da ukloni lek(ukoliko postoji rezervacija za lek on nece moci biti uklonjen i izaci ce error za to)
  	->Klikom na dugme Add new medicament to pharmacy, navigira ga na stranicu sa svim lekovima odakle moze ubaciti novi lek u svoju apoteku.
  7.Edit pharmacists - Moze da pretrazuje sve farmaceute koji rade u ovoj apoteci
	->Moze da ukloni farmaceuta(ukoliko postoji zakazan pregled sa farmaceutom nece moci da ga ukloni i za to ce izaci error)
	->Moze da registruje novog farmaceuta za svoju apoteku klikom na dugme Add new pharmacist to pharmacy
  8.Bussiness report-moze da vidi izvestaj o poslovanju apoteke
  9.Pricelists - moze da vidi sve trenutne cene i da kreira novi cenovnik

3.5 Profil farmaceuta/dermatologa
- Kada se korisnik loguje kao farmaceut ili dermatolog, u navbaru ima sledece opcije: 
   1. Change your profile- moze da menja informacije o sebi, ali ne i email adresu 
   2. Change your password- moze da menja lozinku tako sto ce uneti staru, i zatim dva puta novu

3.6 Profil administratora informacionog sistema apoteka
 -Kada se korisnik loguje kao administrator informacionog sistema apoteka, u navbaru ima sledece opcije:
  1. Change your profile - izmena svojih informacija
  2. Change your password - izmena sifre
  3. Registration requests - kada se korisnik registruje na sistem, zahtevi stizu ovde, odakle administrator moze da ih prihvati ili odbije.
  4. Add employees:
	-> Add dermatologists- dodavanje novog dermatologa u sistem
	-> Add supplier - dodavanje novog dobavljaca u sistem
	-> Add system admin- dodavanje novog administratora sistema
  5. All pharmacies- spisak svih apoteka, moze da doda administratora za svaku apoteku
  6. Add pharmacy - moze da doda novu apoteku u sistem
  7. Add medicament - moze da doda novi lek u sistem
  8. All complaints - lista svih zalbi, na koje moze da odgovori samo jednom
  9. Define loyalty program - nije uradjeno

3.7 Profil dobavljaca
- Kada se korisnik loguje kao farmaceut ili dermatolog, u navbaru ima sledece opcije: 
   1. Change your profile- moze da menja informacije o sebi, ali ne i email adresu 
   2. Change your password- moze da menja lozinku tako sto ce uneti staru, i zatim dva puta novu
   3. All active purchase orders - moze da vidi sve trenutno aktivne narudzbenice i klikom na dugme add offer da kreira ponudu za njih
   4. All offers - sve ponude koje su kreirane od strane ovog dobavljaca

3.8 Profil apoteke
- Kada se navigira na profil odredjene apoteke korisniku se prikazuju:
	-> naziv
	-> adresa
	-> ostale informacije
	-> prosecna ocena
	-> spisak farmaceuta i dermatologa koji rade u ovoj apoteci
	-> (3.19)spisak lekova koji su dostupni u ovoj apoteci
	->(3.13) spisak slobodnih termina kod dermatologa iz izabrane apoteke
	-> dugme za pretplatu na akcije i promocije ove apoteke

3.9
-opisano u 3.3

3.12 Postupak definisanja slobodnih termina kod dermatologa
-Moze da pretrazuje po imenu i prezimenu dermatologe koje rade u njegovoj apoteci. Zatim klikom na dugme Add available appointment ce mu se prikazati smena za izabranog dermatologa. Potrebno je uneti:
 1. Datum u obliku (YYYY-mm-DD)
 2. Pocetak pregleda u obliku (08:00)
 3. Kraj pregleda u obliku (09:00)
 4. Cenu
-Ukoliko je dermatolog u to vreme, za taj dan zauzet, nece se kreirati termin i administrator ce biti obavesten o tome 

3.13 Postupak zakazivanja pregleda kod dermatologa
-Prilikom klika na dugme reserve pacijentu ce iskociti success tips o tome, i na mail ce mu stici obavestenje o zakazanom pregledu. Takodje u listi aktivnih pregleda kod dermatologa ce se ubaciti ovaj pregled

3.15 Postupak otkazivanja pregleda kod dermatologa 
-Moze da otkaze pregled najkasnije 24h pre pocetka. Ukoliko se otkaze, pregled se vraca u listu slobodnih termina.

3.16 Postupak zakazivanja savetovanja kod farmaceuta 
- Prilikom pretrage potrebno je uneti:
 1. Datum u obliku (YYYY-mm-DD)
 2. Pocetak pregleda u obliku (08:00)
 3. Kraj pregleda u obliku (09:00)
-Zatim ce se pojaviti sve apoteke koje u to vreme imaju slobodnog farmaceuta. 
-Klikom na neku od apoteka pojavice se spisak dostupnih farmaceuta
-Klikom na make a reservation, korisniku stize mail o napravljenoj rezervaciji, i dodaje se u spisak aktivnih pregleda

3.18 Postupak otkazivanja savetovanja kod farmaceuta
-Moze da otkaze pregled najkasnije 24h pre pocetka. Ukoliko se otkaze, drugi korisnik moze u to vreme da zakaze pregled

3.19 Postupak rezervacije leka
- Pacijent moze na profilu apoteke da rezervise odredjeni lek tako sto ce upisati datum do kog treba da ga pokupi, stanje leka u apoteci se menja

3.20 Postupak otkazivanja rezervisanog leka
-Moze da otkaze pregled najkasnije 24h pre pocetka. Ukoliko se otkaze, stanje u apoteci se vraca na staro

3.22 Postupak definisanja akcije/promocije
- Administrator pise tekst promocije koji kada posalje, bice dostavljen svim pretplacenim korisnicima na mail.

3.23  Postupak pretplate/odjave na akcije i promocije
-Pacijent moze da se pretplati, pa ce mu na mail stizati sve promocije odredjene apoteke
-Pacijent moze da se odjavi, i na taj nacin prestaju notifikacije o novim akcijama

3.24 Postupak definisanja narudžbenice
- Administrator stiklira i upisuje vrednosti leka koje zeli da naruci
-Upisuje datum u formi (YYYY-mm-DD) do kog mogu da se pisu ponude

3.25 Postupak davanja ponude
-Dobavljac moze da pise ponude za odredjene narudzbenice u kojima je potrebno da unese cenu i rok isporuke (YYYY-mm-DD). Ukoliko dobavljac nema na stanju sve lekove navedene u narudzbenici, nece se kreirati ponuda.

3.29 Postupak definisanja i izmene cenovnika
-Administrator ima uvid u cenovnik. Prilikom kreiranja novog cenovnika bira cene za sve lekove, i za sve farmaceute koji tu rade.

3.31, 3.32, 3.33, 3.34 -objasnjeni

3.39 Postupak pisanja i  odgovaranja na žalbe
-Korisnik moze da pise zalbe samo za dermatologe, farmaceute i apoteke ukoliko je imao neku interakciju sa njima (AKO SE NALAZE U DROPPED LISTI). 
-Administrator sistema moze da odgovara na zalbe, i to stize korisniku na mail

3.41 Postupak ocenjivanja
-Korisnik moze da ocenjuje dermatologe, farmaceute i apoteke ukoliko je imao neku interakciju sa njima (AKO SE NALAZE U DROPPED LISTI). 