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
