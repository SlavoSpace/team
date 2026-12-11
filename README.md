# team.dysza.app — Zespół

Moduł Dysza.App dla Pracowni Sushi: grafik, zgłoszenia do HR, obecności i wypłaty.

Strona nie zawiera żadnych danych. Po zalogowaniu (login z karty i PIN z manager.dysza.app)
dane przychodzą z funkcji bazy `team_*`, które same pilnują ról: HR Manager i Architekt widzą całość,
Zarząd — podgląd bez zapisu, pracownik — wyłącznie swoje zarobki, grafik i zgłoszenia.

Wersja 1.0 · 8.11.2026

## 1.4.4 · 12.11.2026 — koszt załogi dla w.dysza.app (Wynik)

Po każdym wczytaniu danych (wejście, odświeżenie) przez HR Managera, Zarząd albo Architekta strona zapisuje w bazie
koszt załogi miesięcy z `MIESIACE` — funkcja `team_koszt_zapisz` (tabela `team_koszty`, migracja `wynik_001_podstawy`
w ZDZISŁAWIE). Liczby jak w Koszty (`kosztMies`), ale wszystkie dni miesiąca: `{ dn, F, R, U, dod, bon, osd, do_dnia }`
w złotych — same sumy, bez osób. Zapis tylko po zmianie; błąd (np. brak funkcji w bazie) nie przeszkadza w pracy.
w.dysza.app liczy z tego linię „Załoga” (dniówki + dodatki + bonusy, jak „Zarobione”). Kod: `kosztMiesWynik`,
`publikujKosztyZalogi`, wywołanie w `zaladuj` po `przeliczListopad`.

## 1.4.5 · 26.11.2026 — grudzień w arkuszu, deklaracje na styczeń

Grudzień zespół układa w arkuszu: publikacja grudnia w Harmonogramie jest wyłączona (nota zamiast przycisku), a pracownik
w zakładce „Grafik” widzi informację o arkuszu. Pod nią formularz deklaracji na styczeń 2027 (`MIES_DEKL`, termin 15.12).
Harmonogram HR zostaje na grudniu (`MIES_PLAN`). Bez zmian w bazie: `team_pref_zapisz` przyjmuje dowolny miesiąc,
a `team_dane` oddaje deklaracje wszystkich miesięcy — strona wybiera właściwy.

## 1.5 · 26.11.2026 — etap 1 grafiku sekcji: szefowie sekcji, rola główna, osoby prowadzące

- Nowe role na zmianie: Szef Kucharz, Szef Pomoc, Szef Zmywak, Szef Kelner, Szef Helpdesk (lider dnia w sekcji, liczy się do obsady,
  może mieć własną stawkę). Dawny „Szef” (Kierownik Zmiany) zostaje do 31.12 — raporty dnia i grudzień liczą go po staremu.
- Rola główna na karcie osoby (`zal.glowna`, chipy w sekcji Role): wybrana przez HR albo ustalona sama (rola pełniona najczęściej,
  bez Kierownika Zmiany). Wyznacza sekcję domową; Załoga grupuje według niej, Harmonogram grudnia zostaje bez zmian.
- `SEKCJE` (Kucharze, Pomoc, Helpdesk, Kelnerzy, Zmywak, Magazyn, Dyspozytorzy) i panel „Osoby prowadzące grafik” w Załodze;
  osoby prowadzące w dokumencie stanu `sekcje` (HR i Architekt zmieniają, Zarząd ogląda).
- Baza: rola `hr_grafik` w module Zespół (manager czyta ją z `role_modulow`), `_team_kto` zwraca `grafik`,
  `_team_stan_zapisz` przyjmuje klucze `sekcje` i `rozl`, `team_dodaj_osobe` zna role szefów.

## 1.5.1 · 26.11.2026 — osoby prowadzące po identyfikatorze osoby

Dokument `sekcje` trzyma identyfikatory osób (`osoby.id`), nie kluczy kart — osoba prowadząca nie musi mieć karty w Załodze.
Lista do wyboru i nazwiska z funkcji `team_prowadzacy` (HR, Architekt, Zarząd): osoby z dostępem do Zespołu.
Osoba bez roli HR Grafik, HR Manager albo Zarząd ma przy nazwisku podpowiedź, żeby nadać rolę w managerze.

## 1.8.1 · 11.12.2026 — „Mój grafik” na telefonie

- Kalendarz stycznia na wąskim ekranie (do 520 px): w kratce tylko znaczek F / R — napis miejsca nie mieścił się w kratce;
  pod kalendarzem legenda „F Fabryka · R Restauracja”. Stan „Nieułożony” — wyciszona pigułka. Grudzień bez zmian.

## 1.8 · 11.12.2026 — publikacja grafiku sekcji, prowadzący sekcje, „Mój grafik”

- Grafik sekcji (styczeń): „Opublikuj” / „Opublikuj zmiany” / „Wycofaj publikację” dla każdej sekcji osobno. Okno potwierdzenia
  pokazuje braki obsady, dni bez szefa i dni sprzeczne z urlopem lub „nie może” (można opublikować mimo to). Publikacja to `dane.pub`
  w wierszu sekcji (`team_grafik`): numer, data, kto, dni osób, rola dnia, dni szefa i dyżury Social Media.
- Stan sekcji: „Nieułożony”, „Ułożony, nieopublikowany”, „Opublikowany”, „Zmiany do publikacji: N dni”; karta „Publikacja · styczeń 2027”
  zbiera stan 7 sekcji i ostatnią publikację (data, kto).
- Prowadzący sekcję (HR Grafik i Zarząd wskazani w „Sekcje”) widzą grafik wszystkich sekcji, a układają i publikują tylko swoją;
  HR Grafik ma zakładkę „Grafik sekcji”. Zapotrzebowanie ręczne — w wierszu sekcji; tryby dni (auto / zwykły / zamknięte) — tylko HR.
  HR Grafik widzi nieobecność jako „N”, bez powodu.
- Pracownik (Grafik): „Mój grafik” — styczeń z opublikowanych sekcji, szacunek zarobków z własnej stawki, pod nim grafik jego ról
  (rola razem ze swoim szefem, „Imię N.”); PL i UA. Przed publikacją — krótka informacja.
- Wylogowanie czyści pamięć grafiku (niezapisane zmiany wysyła wcześniej).
- Baza (migracja `team_18_publikacja`): `team_grafik_ludzie` (osoby, role, preferencje i nieobecności miesiąca dla układających;
  bez stawek i telefonów) i `team_grafik_moj` (pracownik: jego dni i grafik jego ról z opublikowanych sekcji; bez stawek i kwot).
  Grudzień bez zmian.
- Następna wersja (22.12): zamiany („Zmiana w grafiku” / „Widzę”), instrukcje PL/UA.

## 1.7.1 · 10.12.2026 — grafik sekcji od stycznia

- Harmonogram (HR Manager): przełącznik Grudzień / Styczeń. Grudzień zostaje w dotychczasowym widoku bez zmian; styczeń to grafik
  sekcji (`renderGrafikSekcji`) z zakładkami 7 sekcji: Kucharze, Pomoc, Helpdesk, Kelnerzy, Zmywak, Magazyn, Dyspozytorzy.
- Siatka osoba × dzień: wiersze „jest / potrzeba” dla Fabryki i Restauracji oraz szef dnia; klik w dzień osoby zdejmuje ją z grafiku
  i otwiera panel dnia obok tabeli (Cofnij, Fabryka/Restauracja, rola dnia, lista wolnych: najpierw rola główna, potem dodatkowa);
  klik w pusty dzień dodaje osobę tam, gdzie brakuje ludzi. Urlop i chorobowe blokują dodanie; „nie może”, limit dni i 5+ dni z rzędu
  tylko ostrzegają (ciągi 5+ podświetlone).
- Ręczne zmiany są przypięte (`piny`). „Generuj grafik sekcji” zostawia je bez zmian, wcześniej ułożone dni bierze jako ciepły start
  (zostają, jeśli nadal pasują — nowe „nie mogę” albo urlop je zdejmują) i uzupełnia luki; „Wyczyść ręczne zmiany” wraca do propozycji
  generatora. Generator dostaje dni stałe (`fix`), dni zablokowane (`blok`) i dni w innych sekcjach (`juz`, liczą się do limitu); bez tych
  opcji liczy jak dotąd — grudzień daje identyczny wynik. Braki obsady rozkładają się na dni (tylko dni dodane w tym przebiegu).
- Karta „Przed publikacją”: braki obsady, dni bez szefa, dni sprzeczne z urlopem lub „nie może” (ostrzeżenie także na komórce).
- Szef Kucharz w każdym miejscu, w którym pracują kucharze (osoba z tą rolą, najmniej dni szefa); inni szefowie — z obsady ręcznej.
  Osoby z rolą dodatkową biorą generatory innych sekcji dopiero po grafiku ich sekcji domowej i tylko w wolne dni. Helpdesk: dyżur Social Media.
- Karta dnia (klik w dzień nad tabelą): tryb dla wszystkich sekcji — prognoza (z zamówień ze stycznia 2026), zwykły, ręcznie, zamknięty;
  „Ręcznie” = obsada wpisana dla każdej roli i miejsca (szef liczy się do obsady swojej roli); „Skąd ta liczba”.
- Baza (migracja `team_17_grafik`): tabela `team_grafik` (miesiąc × sekcja; `_` = tryby dni, `#cfg` = prognoza i profil tygodnia
  przeliczony na nowe role), `team_grafik_dane` (HR, Zarząd, HR Grafik) i `team_grafik_zapisz` (HR — wszystko; prowadzący sekcję —
  tylko swoją; wersje i konflikty jak w `team_stan_zapisz`, wpis w dzienniku). Dane w repo: brak — tylko kod.
- Następna wersja (15.12): publikacja sekcji, widok HR Grafik i pracownika.

## 1.6 · 9.12.2026 — zamknięcie miesiąca w Wypłatach

- HR Manager po wpisaniu wypłat zamyka miesiąc przyciskiem „Zamknij listopad” (Wypłaty, widoczny od 1. dnia następnego miesiąca,
  z potwierdzeniem w aplikacji). Dokument stanu `rozl` = `{ mies, kiedy, kto, poprzedni }`; bez dokumentu miesiącem w toku jest listopad.
- Miesiąc w toku (`MIES_ROZL`) czyta `ustawMiesRozl` — `MIESIACE` dostaje kolejne miesiące, ostatni „w toku”. `przeliczRozliczenia`
  liczy listopad jak dotąd (plik Z + raporty dnia) i każdy następny miesiąc z raportów dnia; poprawki HR i kwoty z Wypłat — wszędzie.
- Zamknięty miesiąc jest tylko do odczytu; ostatnio zamknięty HR może otworzyć ponownie (kwoty wpisane za następny miesiąc zostają).
  Zaliczki, ich limit i raty pożyczek liczą się od miesiąca w toku. Teksty „listopad” w Wypłatach, Wnioskach i Załodze — z miesiąca w toku.
- Koszty (Zarząd): sprzedaż do dnia liczy się od miesiąca sprzedaży (`dSprz`), nie od miesiąca rozliczeń.
- Skrzynka HR i wiersz informacji w Harmonogramie pokazują preferencje na styczeń (`S.prefDekl`, termin 15.12); przypomnienie do skopiowania —
  na styczeń. Harmonogram grudnia zostaje przy preferencjach na grudzień.
- Baza: `team_dane` oddaje pracownikowi z `rozl` tylko `{ mies }` (migracja `team_16_dane_rozl`).
