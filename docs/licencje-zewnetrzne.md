# Licencje części zewnętrznych

Spis oprogramowania, czcionek i danych innych autorów, które wchodzą w skład radia Wayven albo z których radio korzysta. Te części podlegają swoim licencjom; [licencja Wayven OS](../LICENSE.md) ich nie ogranicza (punkt 8). Ten sam spis, w skrócie, jest w radiu: Ustawienia → Licencja.

Stan: 3 grudnia 2026 r. (kod po wydaniu 0.9.15). Przy dodaniu biblioteki, czcionki albo źródła danych dopisz je tutaj i w firmware radia.

## Ekran radia (ESP32-P4) i moduł Wi-Fi (ESP32-C6)

| Część | Autor | Licencja |
|---|---|---|
| ESP-IDF 5.5 z FreeRTOS, lwIP, mbedTLS, FatFs, cJSON, TinyUSB | Espressif Systems; Amazon (FreeRTOS); Adam Dunkels i in. (lwIP); Arm (mbedTLS); ChaN (FatFs); Dave Gamble (cJSON); Ha Thach (TinyUSB) | Apache-2.0; FreeRTOS, cJSON, TinyUSB: MIT; lwIP: BSD-3-Clause; FatFs: licencja FatFs (BSD-1) |
| ESP-Hosted 3.1, esp_wifi_remote, eppp_link, esp_lvgl_adapter, sterowniki ekranu i dotyku, przyciski, i2c_bus | Espressif Systems | Apache-2.0 |
| Pakiet płytki (BSP) i sterownik ILI9881C | Waveshare | MIT |
| LVGL 9.6 (z generatorem kodów QR Nayuki) | LVGL LLC i współtwórcy | MIT |
| esp_audio_codec (MP3, AAC, Vorbis, Opus, FLAC), esp_new_jpeg | Espressif Systems | Espressif Modified MIT: tylko z układami Espressif, także komercyjnie |
| libpng 1.6, zlib, QOI | Glenn Randers-Pehrson i in.; Jean-loup Gailly, Mark Adler; Dominic Szablewski | licencja libpng; licencja zlib; MIT |
| Czcionka Montserrat | Julieta Ulanovsky i in. | SIL Open Font License 1.1 |
| Czcionka Manrope (litery greckie dołączone do czcionek interfejsu) | Mikhail Sharanda i in. | SIL Open Font License 1.1 |
| Flagi państw w kreatorze (flag-icons) | Panayiotis Lipiridis | MIT |
| Czcionki Noto (greka, cyrylica, CJK, arabski, hebrajski, tajski, pisma indyjskie, emoji) | Google i in. | SIL Open Font License 1.1 |

## Komputer pokładowy (Raspberry Pi CM5)

| Część | Autor | Licencja | Jak użyta |
|---|---|---|---|
| Debian 13 / Raspberry Pi OS z jądrem Linux | Debian, Raspberry Pi Ltd, autorzy jądra | głównie GPL-2.0 i inne wolne licencje | system operacyjny |
| Python 3, pycairo, Pillow | Python Software Foundation; autorzy pycairo; autorzy Pillow | PSF-2.0; LGPL-2.1 / MPL-1.1; MIT-CMU (HPND) | usługa wayven-hostd |
| FFmpeg | autorzy FFmpeg | LGPL-2.1+ (pakiet systemu zbudowany jako GPL-2.0+) | osobny program: telewizja, wideo |
| wayven-sdrd ze sterownikiem rtl-sdr-blog i rtl_tcp | Wayven; Steve Markgraf i in. | GPL-2.0-or-later (źródła w paczce) | osobny program: odbiornik SDR |
| ft8_lib, kiss_fft | Karlis Goba; Mark Borgerding | MIT; BSD-3-Clause | dekodery FT8 i FT4 w wayven-sdrd |
| libusb | autorzy libusb | LGPL-2.1-or-later | biblioteka systemu |
| welle-cli 2.4 (welle.io) | Albrecht Lohofener i in. | GPL-2.0 (źródła w paczce) | osobny program: DAB+ |
| SatDump | Aang23 i in. | GPL-3.0 | osobny program: satelity pogodowe |
| python3-sgp4 | Brandon Rhodes | MIT | przeloty satelitów |
| libxaac | Ittiam Systems, Android Open Source Project | Apache-2.0 | dźwięk AAC telewizji internetowej |
| PDFium | Google i autorzy PDFium | BSD-3-Clause (z bibliotekami Apache-2.0, FreeType FTL i in.) | strony plików PDF |

Programy na licencjach GPL działają jako osobne procesy; usługa wayven-hostd rozmawia z nimi przez potoki i sieć lokalną, więc ich licencja nie obejmuje reszty systemu. Kod źródłowy tych, które budujemy sami (wayven-sdrd, welle-cli), jest w każdej paczce aktualizacji.

## Dane

| Dane | Źródło | Licencja i warunki |
|---|---|---|
| Mapy | © współtwórcy OpenStreetMap, kafle Protomaps | ODbL 1.0; napis „© OpenStreetMap” widać na mapie |
| Rzeźba terenu | Mapterhorn (m.in. Copernicus GLO-30, GUGiK) | licencje otwarte źródeł (CC BY, domena publiczna, licencje rządowe); lista: mapterhorn.com/attribution |
| Granice krajów | Natural Earth | domena publiczna |
| Lista stacji radiowych | Radio Browser, Wikidata | dane do swobodnego użytku; Wikidata CC0. Nazwy, logo i audycje należą do stacji |
| Lista kanałów telewizji internetowej, program TV | iptv-org (iptv, epg) | Unlicense (domena publiczna) dla list; programy, nazwy i logo należą do nadawców |
| Orbity satelitów | CelesTrak | swobodne użycie z podaniem źródła |
| Program telewizji naziemnej, RDS, DLS | nadawcy | treść należy do nadawców |

## Inspiracje

Wayven czerpie pomysły z programów SDR++ i OnAir (układ ekranu, podpisy częstotliwości, tryby), ale nie zawiera ich kodu ani danych.
