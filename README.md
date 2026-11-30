# CytoLab – pliki do pobrania (wersja testowa)

Program do analizy danych z cytometrii przepływowej (pliki FCS): przegląd próbek i kanałów, kompensacja,
mapa bramkowania z galerią wykresów, wspólne i własne bramki, klastry (FlowSOM) i mapa UMAP, porównanie
histogramów prób i kontroli na wspólnej skali, statystyki z eksportem do Excela (z arkuszem „Metody”) i pełny
dziennik operacji.

To repozytorium zawiera **tylko gotowe programy** do pobrania – bez kodu źródłowego.
**Pobieranie:** [Releases → najnowsza wersja](../../releases/latest) → sekcja **Assets**.

| System | Plik |
|---|---|
| Windows 10 / 11 (64-bit) | `CytoLab-windows-instalator.exe` |
| Mac z procesorem Apple (M1 i nowsze) | `CytoLab-macOS-AppleSilicon.dmg` |

**Zasady naukowe:** pliki FCS nigdy nie są zmieniane ani nadpisywane · wyniki trafiają do projektu `.cytolab`
i plików eksportu · każda operacja trafia do dziennika · arkusz „Metody” w eksporcie opisuje próbki (z sumą SHA-256),
kompensację, bramki, przekształcenia osi i definicje miar.

To **wersja testowa** – wyniki warto porównać z dotychczasowym programem (np. FlowJo), zanim trafią do publikacji.

---

## Jak zainstalować CytoLab

Nie trzeba instalować Pythona ani niczego innego – w paczce jest wszystko.
Pliki do pobrania: **Releases** (po prawej) → najnowsza wersja → **Assets**.

---

### Windows

1. Pobierz **`CytoLab-windows-instalator.exe`** (ok. 140 MB).
2. Kliknij go dwa razy i przejdź przez kreator („Dalej”). Nie są potrzebne uprawnienia administratora.
3. Jeśli pojawi się niebieskie okno „System Windows ochronił ten komputer”: kliknij **Więcej informacji** →
   **Uruchom mimo to**. Program nie jest podpisany certyfikatem – to normalne dla programów naukowych.
4. CytoLab pojawi się w menu Start (i – jeśli zaznaczysz – na pulpicie).

**Aktualizacja:** uruchom instalator nowej wersji – zastąpi poprzednią. Ustawienia zostają.
**Odinstalowanie:** Ustawienia → Aplikacje → CytoLab → Odinstaluj.

---

### Mac

**Wymagania:** Mac z procesorem Apple (M1, M2, M3, M4 …), macOS 14 Sonoma lub nowszy.
Jak sprawdzić:  (jabłko w lewym górnym rogu) → **Ten Mac** → przy „Układ” / „Chip” ma być napisane „Apple …”.
Na starszych Macach z procesorem Intel CytoLab nie działa.

#### Instalacja

1. Pobierz plik **`CytoLab-macOS-AppleSilicon.dmg`** (ok. 140 MB). Trafi do folderu **Pobrane**.
2. Kliknij go dwa razy. Otworzy się okno z ikoną CytoLab i folderem **Aplikacje**.
3. **Przeciągnij ikonę CytoLab na folder Aplikacje.** Poczekaj, aż kopiowanie się skończy.
4. Zamknij to okno. W Finderze, po lewej, obok „CytoLab” kliknij strzałkę ⏏ (wysuń).
   Plik `.dmg` z folderu Pobrane można teraz usunąć.

#### Pierwsze uruchomienie (tylko raz)

CytoLab nie jest podpisany przez Apple, dlatego macOS za pierwszym razem go zablokuje.
To normalne dla programów naukowych spoza App Store.

1. Otwórz **Finder → Aplikacje** i kliknij dwa razy **CytoLab**.
2. Pojawi się komunikat, że Apple nie może sprawdzić programu. Kliknij **Gotowe**
   (**nie** „Przenieś do Kosza”).
3. Otwórz  → **Ustawienia systemowe** → **Prywatność i ochrona**.
4. Przewiń **na sam dół**. Będzie tam zdanie o programie „CytoLab” i przycisk **Otwórz mimo to** – kliknij go.
5. Wpisz hasło do Maca i jeszcze raz kliknij **Otwórz mimo to**.

Od teraz CytoLab otwiera się normalnie – z folderu Aplikacje, Launchpada albo Docka.

#### Gdyby to nie zadziałało – jedno polecenie w Terminalu

Jeśli nie ma przycisku „Otwórz mimo to” albo macOS pisze, że program jest „uszkodzony”:

1. Naciśnij **⌘ + spacja**, wpisz **Terminal** i naciśnij Enter.
2. Skopiuj poniższą linijkę, wklej ją do okna Terminala (⌘ + V) i naciśnij **Enter**:

   ```bash
   xattr -dr com.apple.quarantine /Applications/CytoLab.app
   ```

   Nic się nie wyświetli – to dobrze. Polecenie zdejmuje tylko znacznik „pobrane z internetu”
   z CytoLab; niczego nie instaluje ani nie zmienia w systemie.
3. Zamknij Terminal i uruchom CytoLab z folderu Aplikacje.

#### Aktualizacja i odinstalowanie

- **Nowa wersja:** pobierz nowy `.dmg` i przeciągnij CytoLab do Aplikacji → **Zastąp**. Ustawienia zostają.
  Pierwsze uruchomienie może znów wymagać kroku „Otwórz mimo to”.
- **Odinstalowanie:** przeciągnij CytoLab z Aplikacji do Kosza.

---

### Dobrze wiedzieć

- Na start: **Próbki → Dane syntetyczne…** tworzy przykładowe pliki FCS ze znaną prawdą – dobre do nauki programu.
- Folderów z danymi lepiej nie trzymać tylko „w chmurze” (OneDrive / iCloud bez pobrania na dysk) –
  program musi czytać całe pliki.
- Pierwsze liczenie mapy UMAP trwa dłużej (kilkanaście sekund) – biblioteka przygotowuje obliczenia.
