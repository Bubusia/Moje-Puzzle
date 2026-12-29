# Moje Puzzle • weryfikacja portu 1.3.1 na MSI

Projekt Unity 6000.7.1f1, osobna kopia QA. Raport zastępuje historyczny RAPORT.md. Punktem wyjścia był ZIP etapu 2 o rozmiarze 10 678 806 B i SHA-256 5EC95BD24135709FE79E4D321BBF999D736D6607D17F3A23F7DC93544A12637E.

## Interfejs i obraz

Porównano HTML, CSS, JavaScript i zrzuty wersji 1.3.1 z interfejsem Unity. Odtworzono galerię, wybór gry, ustawienia, stół z paskiem i podglądem, wzór 22%, zapisy i zakończenie. Porównania wizualne obejmowały okna 1120×680 i 1280×800. Możliwe różnice rasteryzacji tekstu, cieni, animacji i rozrzutu. Brak potwierdzenia zgodności każdego piksela.

Windows korzysta z natywnej rozdzielczości monitora. Docelowe UHD 3840×2160. Tekst jest rysowany w rozmiarze dostosowanym do ekranu. Dziesięć oryginalnych ilustracji ma ograniczoną rozdzielczość. Zrzuty gallery-uhd.png i board-uhd.png pochodzą z Unity ScreenCapture z mnożnikiem 2 przy oknie 1920×1080. Oba mają 3840×2160. Nie zmierzono ciągłego renderowania na ekranie UHD.

## Wyniki

- Testy obliczeniowe .NET przeszły dla 640 gier, 41 472 siatek i 3456 par trafień. Sprawdzono granice mnożników, obrót, krawędzie, grupowanie i odczyt danych.
- Unity Play Mode, metoda PuzzleQA.Play, wynik QA PLAY PASS. Scena Stol, zasoby, cztery rozmiary, trafienie, dopasowanie, zapis i wznowienie.
- Build Windows x64 i uruchomienie MojePuzzle.exe z flagą -puzzle-ui-test w izolowanym oknie. 32 kontrole w każdym przebiegu 1920×1080 oraz 1280×800. Test generuje zdarzenia IMGUI i wywołuje wspólne procedury obsługi wskaźnika i zoomu.
- Galeria, ustawienia dźwięku, import próbnego PNG i dekodowanie DIB, przeciąganie, przesuwanie stołu, obrót 220 ms, łączenie, podgląd, tryb łatwy, zegar i punktacja. Ukończono 64 elementy z wynikiem 640 × 2 = 1280 i pojedynczym wywołaniem finału. Wznowiono własny obraz 128 kwadratów przy wielu zapisach. Otwarto 512 i 1024.
- Średni czas klatki przez 60 klatek na nieruchomej planszy 512 i 1024 wyniósł odpowiednio 7,09 i 7,20 ms w 1080p oraz 7,02 i 7,10 ms w 1280×800. Przed optymalizacją krawędzi było to 24,12 i 47,76 ms w 1080p. Ukryte okno i ostrzeżenia prezentacji D3D12 ograniczają porównywalność z grą na ekranie.
- Pozostały testy fizycznego dotyku, płynności na tablecie, systemowego okna plików, rzeczywistego schowka oraz odsłuchu. Test działał z wyciszonym wyjściem gry i danymi syntetycznymi. Nie korzystano z prywatnych zdjęć.
- Nie aktywowano licencji, nie akceptowano nowych umów ani nie kupowano usług. Do budowania potrzebny jest uprawniony edytor Unity. Przed szerszą dystrybucją sprawdzić prawa według Docs i zastosować docelowy klucz podpisu.

Windows ZIP SHA-256 D1A7020C711555EDAAE47582B938E4097D8B8945483816832669F5F72B62BDF1

## Android
Unity zgłosiło QA BUILD Android Succeeded. MojePuzzle.apk 26 645 251 B, pakiet pl.jakub.mojepuzzle 1.3.1 (1), ARM64 IL2CPP, min SDK 26, target 36. Sprawdzono obecność biblioteki natywnej i selektora. apksigner potwierdził podpis testowy v2, aapt nie wykazał żądanych uprawnień. Bez instalacji i testu na urządzeniu.

SHA-256 4FBAAFE561E31BF629E89E7DB7D0E0E2DC37368E8125BA306CA86034A6FABFC2
