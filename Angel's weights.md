# Angel's weights

**[Otwórz aplikację Angel's weights](https://gemini.google.com/share/d/1yC__OcTmpHYuXlGsdiUbzRiEvCmwkWhm?usp=sharing)**

Mobilna aplikacja webowa (mobile-first) do rejestrowania treningów siłowych, monitorowania tygodniowego obciążenia partii mięśniowych oraz nauki poprawnej techniki ćwiczeń. Zaprojektowana z myślą o maksymalnej wygodzie i szybkości obsługi bezpośrednio na siłowni.

---

## Główne funkcjonalności

* **Notatnik treningowy (Live Session):**
  * Szybkie dodawanie ćwiczeń, serii, powtórzeń oraz ciężaru za pomocą ergonomicznych przycisków `+/-` przystosowanych do obsługi jedną ręką.
  * Automatyczny zapis wersji roboczej (draftu) w czasie rzeczywistym, chroniący przed utratą danych podczas treningu.
  * Pełna historia treningów z możliwością edycji i usuwania zapisanych sesji (CRUD).
* **Analiza obciążenia mięśniowego (Obciążenie 7-dniowe):**
  * Interaktywna mapa sylwetki człowieka (przód i tył, z wyborem płci: Mężczyzna / Kobieta) dynamicznie podświetlająca zaangażowane partie z ostatnich 7 dni.
  * Zbiorcze limity tygodniowe (10 serii / tydzień dla głównych grup: **Klatka piersiowa**, **Barki**, **Plecy**) z jednoczesnym podglądem szczegółowego rozbicia na aktony (np. góra/środek/dół klatki czy najszersze/góra/prostowniki pleców).
* **Interaktywny Atlas Ćwiczeń:**
  * Klikalna sylwetka obejmująca wszystkie partie oraz najmniejsze aktony mięśniowe.
  * Przystępne instrukcje wykonania krok po kroku napisane językiem zrozumiałym dla osób początkujących.
  * Bezpośrednie odnośniki do materiałów wideo na YouTube prezentujących poprawną technikę oraz możliwość dodania wybranego ćwiczenia jednym kliknięciem do bieżącego treningu.
* **Konta użytkowników, Kopie zapasowe i API:**
  * Obsługa wielu użytkowników (logowanie i synchronizacja danych w chmurze via Firebase).
  * Eksport bazy danych do plików `.xlsx` (struktura relacyjna: `dim_exercises`, `fact_workouts`, `fact_sets`, `dim_plans`) oraz `.json`.
  * Wbudowany system kluczy API umożliwiający integrację wyników z zewnętrznymi narzędziami analitycznymi (np. Excel Power Query, Power BI).

---

## Proces powstawania projektu (Prompt Engineering)

Aplikacja została zbudowana iteracyjnie w środowisku konwersacyjnym AI (Gemini) na podstawie kolejnych wymagań produktowych i UX:

1. **Architektura danych i rdzeń aplikacji:** Stworzenie responsywnego dziennika treningowego z relacyjnym modelem danych, kontrolkami `+/-` oraz obsługą kont użytkowników.
2. **Anatomia i limity objętości:** Wdrożenie 7-dniowego licznika serii na partie mięśniowe, zgrupowanie głównych partii (klatka piersiowa, barki, plecy) z rozbiciem na aktony w nawiasach oraz ustawienie wspólnego limitu 10 serii na grupę.
3. **Atlas dla początkujących:** Dodanie zakładki *Atlas* z interaktywną sylwetką (przód/tył, wybór płci), opisami ćwiczeń krok po kroku dla osób bez doświadczenia oraz linkami do tutoriali na YouTube.
4. **Branding i identyfikacja wizualna:** Nadanie nazwy **Angel's weights** oraz zaprojektowanie dedykowanego wektorowego logo (talerz olimpijski 20 kg ze skrzydłami anioła w zielonej kolorystyce).

---

## Jak uruchomić aplikację?

Aby rozpocząć korzystanie z aplikacji **Angel's weights**, wystarczy otworzyć udostępniony link w przeglądarce na telefonie lub komputerze, a następnie w prawym górnym rogu ekranu kliknąć przycisk **Zaloguj / Konto** i utworzyć swój indywidualny login oraz hasło. Od razu po zalogowaniu aplikacja jest gotowa do pracy — można tworzyć plany treningowe, zapisywać serie w notatniku, śledzić obciążenie na sylwetce oraz przeglądać atlas ćwiczeń.

> **Wskazówka na telefon:** Po otwarciu linku w przeglądarce mobilnej (Safari / Chrome) wybierz opcję **Dodaj do ekranu głównego**, aby korzystać z narzędzia na pełnym ekranie jak z natywnej aplikacji.

---

## Wykorzystane technologie

* **Frontend:** HTML5, JavaScript (ES6+), Tailwind CSS, wektorowe grafiki SVG (interaktywne mapy anatomiczne i logo)
* **Backend & Auth:** Firebase (Authentication + Firestore Database)
* **Eksport danych:** SheetJS (generowanie arkuszy `.xlsx`), JSON

## Status projektu i plany rozwoju

Projekt znajduje się w ciągłym rozwoju — obecna wersja stanowi jego podstawową, w pełni funkcjonalną bazę (MVP) stworzoną do codziennego użytku na siłowni. W dalszych etapach aplikacja będzie sukcesywnie rozbudowywana m.in. o ranking wśród znajomych oraz kolejne funkcje, których potrzeba pojawi się bezpośrednio podczas moich własnych treningów.
