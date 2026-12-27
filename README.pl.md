<img src="screenshots/icon.png" alt="BamPI icon" width="96">

# BamPI

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · **Polski** · [Русский](README.ru.md)

BamPI steruje kilkoma drukarkami Bambu Lab z jednego miejsca, we własnej sieci. Mały serwer działa na Raspberry Pi. Korzysta się z niego z komputera z Windows albo z telefonu z Androidem.

Drukarki pracują w trybie LAN Only z włączonym Developer Mode. BamPI nie używa chmury Bambu Lab.

BamPI to niezależny program. Bambu Lab go nie stworzyło, nie zatwierdziło i nie wspiera.

**Pobierz:** [Windows (BamPI-Setup.exe)](https://github.com/Goldm9/BamPI/releases/latest/download/BamPI-Setup.exe) · [Android (BamPI.apk)](https://github.com/Goldm9/BamPI/releases/latest/download/BamPI.apk)

![Printers page](screenshots/pl/printers.png)

> Zrzuty ekranu pokazują wbudowane demo. Drukarki, pliki, nośniki i osoby są zmyślone, a kamera pokazuje obraz testowy.

## Spis treści

- [Co jest potrzebne](#co-jest-potrzebne)
- [Drukarki](#drukarki)
- [Kamera](#kamera)
- [Pliki](#pliki)
- [Uruchamianie druku](#uruchamianie-druku)
- [Kolejka](#kolejka)
- [Zamówienia i koszt](#zamówienia-i-koszt)
- [Statystyki](#statystyki)
- [Historia druku](#historia-druku)
- [Zasilanie](#zasilanie)
- [Konserwacja](#konserwacja)
- [Pamięć](#pamięć)
- [Dodawanie drukarki](#dodawanie-drukarki)
- [Ustawienia](#ustawienia)
- [Aplikacja na Androida](#aplikacja-na-androida)
- [Instalacja](#instalacja)
- [Co sprawdzono](#co-sprawdzono)
- [Odpowiedzialność](#odpowiedzialność)
- [Ograniczenia](#ograniczenia)
- [Prywatność](#prywatność)
- [Wesprzyj](#wesprzyj)
- [Licencja](#licencja)

## Co jest potrzebne

- Raspberry Pi 3, 4 lub 5 i karta SD od 16 GB.
- Komputer z 64-bitowym Windows, aby przygotować kartę i korzystać z programu.
- Drukarki Bambu Lab w tej samej sieci, z włączonymi LAN Only i Developer Mode.
- Na pliki do druku zalecamy nośnik USB w Raspberry Pi. Bez niego używane są 4 GB na karcie SD.
- Pliki pocięte w Bambu Studio i wyeksportowane jako `.gcode.3mf`.

BamPI zna te modele: X1, X1 Carbon, X1E, P1P, P1S, P2S, A1, A1 mini, H2D, H2D Pro, H2S, H2C i X2D. Zobacz [Co sprawdzono](#co-sprawdzono).

## Drukarki

Pierwsza strona pokazuje kartę każdej drukarki. Widać na niej:

- stan: drukuje, pauza, wolna albo problem;
- postęp w procentach, pozostały czas i bieżącą warstwę;
- nazwę pliku i kto uruchomił druk;
- temperatury dyszy, stołu i komory, jeśli drukarka je podaje;
- filament w każdym gnieździe AMS lub na szpuli zewnętrznej, z kolorem;
- szacowany pobór prądu;
- zdjęcie z kamery drukarki.

Z karty można wstrzymać, wznowić i zatrzymać druk. Po zakończeniu zdejmij element i naciśnij **Stół zwolniony**. Do tego czasu kolejka nie wysyła niczego nowego na tę drukarkę.

Filtry nad kartami pokazują tylko drukarki, które drukują, są wolne, mają problem albo niepełny AMS. Każda drukarka ma też dziennik: co zrobił serwer i co odpowiedziała drukarka.

<img src="screenshots/pl/printer-card.png" alt="Printer card" width="360">

## Kamera

Karta pokazuje zdjęcie stołu, które można odświeżyć. Naciśnij **Na żywo**, aby oglądać wideo w tym samym miejscu.

Na żywo może działać kilka kamer naraz: domyślnie 2 na Raspberry Pi 3 i 4 na nowszych modelach. Można to zmienić w ustawieniach. W seriach X1, P2, H2 i X2 trzeba włączyć w drukarce LAN liveview.

<img src="screenshots/pl/camera.png" alt="Live camera" width="360">

## Pliki

Pliki do druku są przechowywane na Raspberry Pi. Możesz:

- przeciągnąć pliki `.gcode.3mf` do okna albo je wybrać;
- wysłać pliki z Eksploratora Windows: prawy przycisk myszy, **Wyślij do**, **BamPI**;
- tworzyć foldery, zmieniać ich nazwy i przenosić między nimi pliki;
- zobaczyć obraz, model drukarki, średnicę dyszy, filament, czas druku i wagę każdego pliku.

![Files page](screenshots/pl/files.png)

## Uruchamianie druku

Dla każdego pliku wybierasz:

- konkretną drukarkę albo dowolną wolną drukarkę właściwego modelu;
- liczbę kopii;
- czy używać AMS;
- zamówienie, jeśli elementy do niego należą;
- kiedy zacząć: do kolejki, teraz albo o podanej dacie i godzinie.

BamPI najpierw sprawdza plik. Plik dla innego modelu drukarki lub innej dyszy nie jest wysyłany na drukarkę. Typ i kolor filamentu z pliku są dopasowywane do gniazd AMS.

![Setting a start time](screenshots/pl/start-time.png)

## Kolejka

Kolejka daje każde zadanie pierwszej wolnej drukarce, która pasuje: właściwy model, właściwa dysza, założony filament i zwolniony stół. Zadania można przesuwać w górę i w dół, anulować albo zmienić godzinę startu. Jeśli zadanie czeka, kolejka podaje powód.

Jeśli druk ustawiono na określoną godzinę, a drukarka nie jest gotowa, serwer czeka jeszcze 10 minut. Potem zadanie jest oznaczane jako „Nie uruchomiono”, z powodem.

Aby wyłączyć drukarkę z kolejki, naciśnij na jej karcie **Wyłącz z kolejki**. Kolejka nie wysyła jej wtedy niczego nowego, ale trwający druk biegnie dalej. Zadania dla dowolnej wolnej drukarki trafiają do innych, a zadania tylko dla tej drukarki czekają. Nadal można uruchomić na niej druk ręcznie. **Przywróć do kolejki** włącza ją z powrotem.

<img src="screenshots/pl/out-of-queue.png" alt="Printer taken out of the queue" width="360">

![Queue page](screenshots/pl/queue.png)

## Zamówienia i koszt

Zamówienie łączy wydruki, które należą do siebie, na przykład 60 podstawek pod telefon. BamPI liczy gotowe elementy, czas druku, filament, prąd i koszt, dla całego zamówienia i na sztukę. Nieudane wydruki też wchodzą w koszt.

Podajesz walutę, cenę prądu i cenę kilograma każdego typu filamentu.

![Orders page](screenshots/pl/orders.png)

## Statystyki

Ukończone i przerwane wydruki, czas druku, filament, prąd i koszt, łącznie i dla każdej drukarki. Można wybrać 7 dni, 30 dni, rok albo cały czas.

![Statistics page](screenshots/pl/stats.png)

## Historia druku

Lista wszystkich wydruków: plik, drukarka, początek, koniec, wynik, filament, kto uruchomił, prąd i koszt. Można szukać po nazwie pliku i filtrować według drukarki, użytkownika i okresu.

Wydruki uruchomione z Bambu Studio też są na liście, ale bez wagi filamentu.

![Print history page](screenshots/pl/history.png)

## Zasilanie

Ta strona pomaga, gdy wiele drukarek korzysta ze słabej linii. Pokazuje szacowaną moc i prąd w tej chwili, możliwe maksimum i obciążenie każdej z trzech faz.

Wybierasz fazę każdej drukarki i jedną z dwóch reguł dla każdej fazy:

- **Auto**: wpisz ampery bezpiecznika. Kolejka uruchamia następną drukarkę dopiero wtedy, gdy zmieści się jej nagrzewanie. 20 % zostaje w zapasie.
- **Ręcznie**: ustaw przerwę w minutach między startami.

Drukarki nie podają watów, więc liczby są szacunkowe: wynikają ze stanu drukarki i tabeli opublikowanej przez Bambu Lab. BamPI nie widzi innych urządzeń na linii i nie zastępuje zabezpieczeń elektrycznych.

![Power page](screenshots/pl/power.png)

## Konserwacja

BamPI liczy godziny druku każdej drukarki i pokazuje, kiedy coś wyczyścić, nasmarować lub sprawdzić. Po pracy naciśnij **Zrobione**, a liczenie zacznie się od nowa. Administrator może zmienić terminy i wpisać godziny wydrukowane przed instalacją BamPI.

![Maintenance page](screenshots/pl/maintenance.png)

<img src="screenshots/pl/maintenance-intervals.png" alt="Maintenance intervals" width="420">

## Pamięć

Tu widać nośniki USB w Raspberry Pi i wolne miejsce. Wybierasz, na którym nośniku są pliki do druku, a na którym baza danych, i możesz bezpiecznie wyjąć nośnik.

Po wyjęciu nośnika z bazą danych drukarkami nadal można sterować.

![Storage page](screenshots/pl/storage.png)

## Dodawanie drukarki

BamPI szuka drukarek w sieci i pokazuje znalezione. Potem wystarczy wpisać Access Code. Można też wpisać wszystko ręcznie: nazwę, model, adres IP, numer seryjny i Access Code. Są na ekranie drukarki.

Jeśli drukarka dostanie nowy adres IP, serwer znajdzie ją ponownie po numerze seryjnym.

![Add printer page](screenshots/pl/add-printer.png)

## Ustawienia

- **Język**: angielski, ukraiński, niemiecki, francuski, hiszpański, włoski, polski i rosyjski.
- **Użytkownicy**: administrator może wszystko. Operator pracuje z plikami, kolejką, zamówieniami i drukiem, ale nie zmienia drukarek, użytkowników, cen ani pamięci.
- **Kamery**: ile może działać na żywo jednocześnie.
- **Kopia zapasowa**: zapisanie drukarek, użytkowników, kolejki, historii, zamówień i ustawień w jednym pliku i przywrócenie z niego. Pliki do druku nie wchodzą w skład kopii. Kopia zawiera kody Access Code drukarek, więc trzymaj ją w bezpiecznym miejscu.
- **Sieć**: jak podłączone jest Raspberry Pi i dodanie kolejnej sieci Wi-Fi. Kabel sieciowy działa bez ustawień.
- **Dostęp zdalny**: połączenie spoza domu przez Tailscale. Potrzebne jest własne konto Tailscale.
- **Aktualizacja serwera**: program dla Windows może zaktualizować serwer na Raspberry Pi. Jeśli nowa wersja się nie uruchomi, Pi wróci do poprzedniej.

![Settings page](screenshots/pl/settings.png)

![Backup, cameras and network](screenshots/pl/settings-backup-network.png)

## Aplikacja na Androida

Aplikacja ma te same strony co program dla Windows, oprócz aktualizacji serwera. Można też udostępnić plik do BamPI z innej aplikacji. Gdy na serwerze jest nowsza wersja, aplikacja proponuje jej instalację.

![Android app](screenshots/pl/android.png)

## Instalacja

1. Pobierz `BamPI-Setup.exe` ze strony [Releases](../../releases) i otwórz go. Program nie jest podpisany, więc Windows może pokazać ostrzeżenie. Wybierz **Więcej informacji**, a potem **Uruchom mimo to**.
2. Wybierz język. Jeśli chcesz najpierw zobaczyć program, otwórz demo. Działa bez Raspberry Pi i bez drukarek.
3. Przygotuj kartę SD. Instalator pobiera Raspberry Pi OS z oficjalnej strony i zapisuje go na karcie razem z twoimi ustawieniami. **Wszystko na wybranej karcie zostanie usunięte.**
4. Włóż kartę do Raspberry Pi i włącz je. Pierwsze uruchomienie wymaga internetu i trwa kilka minut.
5. Zainstaluj BamPI na komputerze z tego samego instalatora i zaloguj się wybraną nazwą i hasłem. Można wybrać folder i to, czy na pulpicie ma być skrót.
6. Dodaj swoje drukarki.
7. Na Androidzie otwórz adres Raspberry Pi w przeglądarce telefonu i pobierz aplikację albo weź `BamPI.apk` ze strony Releases.

![Installer, first page](screenshots/pl/installer.png)

![Installer, settings for the Raspberry Pi](screenshots/pl/installer-settings.png)

![Installer, BamPI on the computer](screenshots/pl/installer-app.png)

## Co sprawdzono

BamPI to nowy program, więc przeczytaj to, zanim zaczniesz na nim polegać.

- Druk z serwera, dopasowanie kolorów filamentu i stan zakończenia sprawdzono na prawdziwej X2D z Raspberry Pi 3.
- Inne modele są obsługiwane według dokumentacji i wiedzy społeczności, ale nie sprawdzono ich na prawdziwych drukarkach.
- Raspberry Pi 4 i 5 jeszcze nie sprawdzono.

Jeśli coś nie działa z twoją drukarką, napisz na stronie [Issues](../../issues).

## Odpowiedzialność

Autor sprawdził BamPI na własnej drukarce. Korzystasz z BamPI na własne ryzyko: autor nie ponosi odpowiedzialności za szkody wyrządzone twoim drukarkom.

## Ograniczenia

- Przyjmowane są tylko pliki `.gcode.3mf`. BamPI nie tnie modeli.
- Drukarkami bez LAN Only i Developer Mode nie można sterować.
- Raspberry Pi 3 Model B działa tylko z Wi-Fi 2,4 GHz.
- Sieć Wi-Fi tylko z WPA3 nie jest obsługiwana. Użyj WPA2 lub WPA2/WPA3.
- Połączenie między programem a serwerem nie jest szyfrowane. Nie otwieraj serwera na internet. Do dostępu z zewnątrz użyj Tailscale.

## Prywatność

BamPI nie ma reklam i nie zbiera statystyk o tobie. Dane drukarek, kody Access Code i historia zostają na twoim Raspberry Pi. Internet służy do pobrania systemu i jego części podczas instalacji, sprawdzania czasu oraz do Tailscale, jeśli go włączysz.

## Wesprzyj

BamPI jest bezpłatny. Jeśli ci się przydaje, możesz wesprzeć autora na [Ko-fi](https://ko-fi.com/bampi). Pozycja **Wesprzyj** w menu otwiera tę samą stronę. Żadna funkcja od tego nie zależy.

## Licencja

BamPI można bezpłatnie pobrać i używać. Kod źródłowy nie jest opublikowany. Bez zgody autora nie wolno kopiować, zmieniać ani sprzedawać BamPI.

BamPI korzysta z bibliotek innych projektów, które zachowują własne licencje. Zobacz [listę i teksty licencji](licenses/third-party-licenses.txt).

Bambu Lab, Bambu Studio i nazwy drukarek są znakami towarowymi ich właścicieli. Podano je tu tylko po to, by wskazać, z którymi drukarkami działa BamPI.
