<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/wayven-logo-dark.svg">
    <img src="assets/wayven-logo.svg" width="198" alt="Wayven">
  </picture> OS
</h1>

<p align="center"><strong>System przenośnego radia Wayven</strong><br>
Jedno wydanie aktualizuje firmware ESP32-P4 i usługi Raspberry Pi CM5.</p>

<p align="center">
  <a href="https://github.com/ShamanFirst/Wayven-OS/releases/latest"><strong>Pobierz najnowsze wydanie ↗</strong></a> ·
  <a href="#przez-wi-fi">Aktualizacja przez Wi-Fi</a> ·
  <a href="#z-karty-microsd">Instalacja z microSD</a>
</p>

<p align="center">
  <a href="assets/ekran-startowy.jpg"><img src="assets/ekran-startowy.jpg" width="720" alt="Ekran główny radia Wayven. Kafelek Ustawienia znajduje się w dolnym rzędzie po prawej stronie."></a>
  <br><sub>Ekran główny Wayven OS. Aktualizację rozpoczniesz w Ustawieniach.</sub>
</p>

## Co to jest

Wayven łączy radio internetowe, odbiornik SDR, telewizję, GPS i mapy offline na jednym ekranie. Stąd pobierzesz oprogramowanie radia oraz osobne katalogi stacji i kanałów.

[![Najnowsza wersja Wayven OS na GitHubie](https://img.shields.io/github/v/release/ShamanFirst/Wayven-OS?label=Wayven%20OS&color=FD7304)](https://github.com/ShamanFirst/Wayven-OS/releases/latest)

## Pierwsze uruchomienie i języki

Od wersji 0.9.16 nowe urządzenie prowadzi przez kreator: kraj, język, strefa czasowa, Wi-Fi, karta pamięci, aktualizacja, mapa kraju i kanały TV. Interfejs i strona WWW radia działają po polsku, angielsku, niemiecku, francusku, włosku, hiszpańsku, niderlandzku, rosyjsku i grecku. Klawiatura ekranowa ma układ wybranego kraju.

W **Ustawienia → System** zapiszesz kopię ustawień na karcie microSD i ją przywrócisz. Kreator też proponuje przywrócenie, gdy na karcie jest kopia. Map w kopii nie ma.

> [!WARNING]
> **Ustawienia fabryczne** kasują ustawienia oraz pobrane mapy. Karta microSD pozostaje bez zmian.

## Jak zaktualizować urządzenie

### Przez Wi-Fi

1. Połącz radio z Wi-Fi i otwórz **Ustawienia → Aktualizacja**.
2. W sekcji **Online, przez Wi-Fi** dotknij **Sprawdź**. Gdy pojawi się nowe wydanie, przeczytaj listę zmian i wybierz **Pobierz**. Podczas pobierania możesz nadal korzystać z radia.
3. Po sprawdzeniu plików wybierz **Instaluj** i potwierdź.

### Z karty microSD

1. Na komputerze otwórz [najnowsze wydanie systemu](https://github.com/ShamanFirst/Wayven-OS/releases/latest). Z sekcji **Assets** pobierz wszystkie cztery [pliki wydania](#co-jest-w-wydaniu).
2. Skopiuj je razem do katalogu `Updates` na karcie przygotowanej przez Wayven. Włóż kartę do radia.
3. Otwórz **Ustawienia → Aktualizacja**. W sekcji **Z karty pamięci, bez internetu** wybierz **Sprawdź kartę**, a następnie **Wczytaj z karty**.
4. Po sprawdzeniu plików wybierz **Instaluj** i potwierdź.

> [!IMPORTANT]
> Podczas instalacji pozostaw radio włączone. Na ekranie zobaczysz postęp i przewidywany czas do końca. Po ponownym uruchomieniu radio pokaże wynik aktualizacji.

## Co jest w wydaniu

Każde wydanie systemu zawiera cztery pliki. Przy instalacji z karty wszystkie muszą pochodzić z tej samej wersji.

| Plik | Zawartość |
|---|---|
| `manifest.json` | Numer wersji, lista zmian, rozmiary plików i sumy kontrolne. |
| `manifest.sig` | Podpis cyfrowy manifestu, który radio sprawdza przed instalacją. |
| `wayven-p4-<wersja>.bin` | Firmware ESP32-P4 odpowiedzialny za ekran i interfejs radia. |
| `wayven-cm5-<wersja>.tar.gz` | Pakiet usług Raspberry Pi CM5, m.in. do odbioru SDR, telewizji i map. |

## Katalogi radia i telewizji

Lista stacji radia internetowego i lista kanałów IPTV mają własne cotygodniowe wydania. Radio pobiera te katalogi niezależnie od aktualizacji systemu.

[Stacje radiowe](https://github.com/ShamanFirst/Wayven-OS/releases/tag/radio-catalog) · [Kanały telewizyjne](https://github.com/ShamanFirst/Wayven-OS/releases/tag/tv-catalog)

## Bezpieczeństwo aktualizacji

Zarówno przy pobieraniu przez Wi-Fi, jak i instalacji z karty radio sprawdza podpis wydania i sumy kontrolne plików. Najpierw instaluje usługi CM5, następnie firmware P4. Jeśli nowy system ekranu nie przejdzie kontroli po uruchomieniu, P4 wraca do poprzedniej wersji. Instalator CM5 również przywraca poprzednie usługi, gdy nowe nie przejdą kontroli działania.

## Wszystkie wersje

[Przeglądaj historię wydań i listy zmian ↗](https://github.com/ShamanFirst/Wayven-OS/releases)

## Licencja

Oprogramowanie radia: [licencja Wayven OS](LICENSE.md) (po polsku i angielsku), © 2026 Wayven. Użytek prywatny w ramach licencji; użytek komercyjny i publiczny tylko po uzyskaniu i opłaceniu zezwoleń wymaganych w kraju użycia. Części innych autorów: [docs/licencje-zewnetrzne.md](docs/licencje-zewnetrzne.md); w radiu: Ustawienia → Licencja.
