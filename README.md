# Po egzaminie

Prototyp aplikacji prawko.pl dla osób po egzaminie teoretycznym na prawo jazdy kat. B.
Zdający widzi swój arkusz, błędy i przepis do każdego pytania, a po opłacie pełne wyjaśnienia.

**To jest prototyp.** Dane zdającego i arkusz są przykładowe, SMS i płatność BLIK to atrapy.

## Co jest w repozytorium

| Plik | Do czego służy |
|---|---|
| `index.html` | cała aplikacja w jednym pliku (HTML, CSS, JavaScript i dane 32 pytań) |
| `robots.txt` | zakaz indeksowania przez wyszukiwarki |
| `README.md` | ten opis |

## Uruchomienie

- **Lokalnie:** otwórz `index.html` w przeglądarce.
- **GitHub Pages:** Settings → Pages → Source: *Deploy from a branch* → gałąź `main`, katalog `/ (root)`.
  Strona pojawi się pod adresem `https://<użytkownik>.github.io/po-egzaminie/`.

Zdjęcia i filmy do pytań oraz obrazki ze slajdów kursu ładują się z `cdn.e-kierowca.pl`.

## Przepływ

1. Numer PKK (20 cyfr) i numer egzaminu.
2. Numer telefonu, potem kod z SMS-a.
3. Arkusz bezpłatny: wynik, tematy, w których zdający stracił punkty, 32 pytania z jego odpowiedzią,
   poprawną odpowiedzią, podstawą prawną i cytatem przepisu.
4. Po opłacie BLIK: wyjaśnienie do każdego pytania (werdykt, uzasadnienie, pułapka, „zapamiętaj”)
   oraz fragment kursu z banku wiedzy (obrazek, tekst dla kursanta, cel edukacyjny).

## Przykładowy zestaw

Zestaw jest ułożony według § 19 ust. 4 rozporządzenia w sprawie egzaminowania (Dz.U. 2023 poz. 2659):

| Część | 3 pkt | 2 pkt | 1 pkt | Razem |
|---|---|---|---|---|
| podstawowa (Tak/Nie) | 10 | 6 | 4 | 20 pytań, 46 pkt |
| specjalistyczna (A/B/C) | 6 | 4 | 2 | 12 pytań, 28 pkt |

Maksimum 74 pkt, wynik pozytywny od 68 pkt. Typ i punktacja pytań pochodzą z bazy pytań prawko.pl.
Przy każdym pytaniu jest jego numer w bazie. Przykładowy zdający ma 5 błędów i 62 pkt.

## Czego brakuje do wersji produkcyjnej

- **Serwer.** W prototypie wyjaśnienia są w kodzie strony, więc blokada jest tylko wizualna.
  Treść płatna musi przychodzić z serwera dopiero po potwierdzeniu płatności.
- **Dane z WORD.** Zestaw pytań i odpowiedzi zdającego dla numeru PKK i numeru egzaminu.
- **Bramka SMS** do wysyłki kodu logowania, z limitem prób i jednym telefonem na egzamin.
- **Operator płatności BLIK**, regulamin i obsługa reklamacji.
- **Dane osobowe.** PKK i numer telefonu to dane osobowe: podstawa przetwarzania, termin usunięcia.
- **Treść.** Pytania z etykietą „do sprawdzenia” lub „błąd w pytaniu” nie powinny trafić do części płatnej
  przed zakończeniem przeglądu eksperckiego.
