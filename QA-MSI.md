# Moje Puzzle 1.3.2 - podpowiedz miejsca elementu (QA)

- Wersja 1.3.2 (Android versionCode 2), na bazie przetestowanej wersji 1.3.1-qa.1. Osobny przycisk ? w gornej belce, domyslnie wylaczony; preferencja zapamietana. Klikniecie wybranego elementu podswietla jego dokladny ksztalt na pozycji docelowej przez 2,2 s z lagodnym wygaszaniem. Bez automatycznego ulozenia, bez dodatkowych punktow, bez siatki. Uzycie pomocy zapisuje status rozgrywki wspomaganej; mnoznik punktow bez zmian. Wylaczenie usuwa podswietlenie.
- Unity 6000.7.1f1: kompilacja Windows x64 i Android ARM64 IL2CPP zakonczona sukcesem, kod 0. Android min SDK 26, target 36; podpis v2 zweryfikowany, certyfikat zgodny z 1.3.1.
- Rzeczywiste Unity Play Mode: PASS 64/128/512/1024, sprawdzono render docelowego miejsca przez kamere Unity, dokladna identyfikacje elementu, wlaczanie/wylaczanie, znikanie, brak dodatkowych punktow, zapis i wznowienie. QA PLAY PASS. Poprzedni raport 1.3.1 zawiera wczesniejsze testy 64 kontroli UI.
- Pelna automatyczna proba interfejsu uruchomionego EXE w ukrytym oknie nie zakonczyla sie sukcesem: ograniczenia zdarzen GUI/framebuffer przy ukrytym oknie (GUI event timeout oraz ReadPixels poza klatka). Nie przypisujemy temu wynikowi zaliczenia UI. Fizyczny monitor 4K, tablet, dotyk oraz wizualna ocena pozostaja do sprawdzenia. Uzyto wylacznie testowych danych; bez prywatnych zapisow i zdjec.

## SHA-256
- APK: 6E09D8404C0A8F6318FBB3480F666D806D5A7BB4FA8AE22FD6A651676A9D77CD (26 646 955 B).
- Windows ZIP: C6D3FDC046758EBBBD9A7A6C38A8B2A2D554FEC1D40DF409128B435C987B68C6 (53 881 731 B).
