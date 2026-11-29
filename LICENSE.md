# Licencja Wayven OS

**Wersja 1.0 z 29 listopada 2026 r.** · English version below.

© 2026 Wayven. Wszelkie prawa zastrzeżone, z wyjątkiem uprawnień przyznanych wprost w tej licencji.

Licencja dotyczy oprogramowania radia Wayven: firmware ekranu (ESP32-P4), firmware modułu Wi-Fi (ESP32-C6), usług komputera pokładowego (Raspberry Pi CM5), strony WWW radia, list stacji i kanałów, dokumentacji, logo i nazwy Wayven (dalej: „Oprogramowanie”). Części na licencjach otwartych wymienia [docs/licencje-zewnetrzne.md](docs/licencje-zewnetrzne.md); dla nich obowiązują ich własne licencje (punkt 8).

## 1. Strony

**Licencjodawca:** właściciel projektu Wayven (dalej: „Wayven”). **Użytkownik:** każda osoba lub firma, która korzysta z radia Wayven albo z Oprogramowania.

## 2. Co wolno

Użytkownik może korzystać z Oprogramowania na urządzeniu Wayven, na którym zostało zainstalowane, w tym instalować jego aktualizacje wydane przez Wayven. Licencja jest niewyłączna, nieodpłatna (jej koszt jest częścią ceny urządzenia), bez ograniczenia terytorialnego i przechodzi na kolejnego właściciela urządzenia razem z urządzeniem.

## 3. Czego nie wolno

Bez pisemnej zgody Wayven nie wolno:

1. kopiować, rozpowszechniać, sprzedawać, wynajmować ani udostępniać Oprogramowania poza urządzeniem Wayven;
2. zmieniać Oprogramowania ani tworzyć na jego podstawie innych produktów;
3. dekompilować ani odtwarzać kodu, chyba że pozwala na to bezwzględnie obowiązujące prawo (np. art. 5 i 6 dyrektywy 2009/24/WE: współdziałanie programów i sprawdzanie ich działania);
4. usuwać informacji o prawach autorskich, licencjach i autorstwie danych (np. „© OpenStreetMap”);
5. używać nazwy i logo Wayven do oznaczania innych produktów.

## 4. Treści cudze i użytek komercyjny

Radio odbiera i odtwarza treści, które należą do innych: audycje radiowe i telewizyjne, stacje i kanały z internetu, programy telewizyjne, mapy, pliki z karty pamięci. Wayven nie jest ich właścicielem, nie udziela do nich żadnych praw i nie wnosi za nie żadnych opłat.

1. **Użytek prywatny.** Licencja obejmuje tylko prywatny, niepubliczny odbiór treści przez Użytkownika i osoby z jego gospodarstwa domowego.
2. **Użytek komercyjny i publiczny wymaga opłat.** Kto używa radia w celach komercyjnych albo publicznie, w szczególności odtwarza radio, telewizję, muzykę lub filmy w sklepie, restauracji, hotelu, biurze, poczekalni, pojeździe przewożącym pasażerów, na imprezie, przez głośnik słyszalny dla klientów lub publiczności, retransmituje albo nagrywa treści dla innych, **musi sam uzyskać i opłacić wszystkie zezwolenia i opłaty wymagane w kraju, w którym to robi**. Są to w szczególności:
   - opłaty dla organizacji zbiorowego zarządzania prawami autorów, wykonawców i producentów (np. w Polsce ZAiKS, STOART, SAWP, ZPAV; w innych krajach np. GEMA i GVL, SACEM i SPRE, PRS for Music i PPL, SIAE, SGAE, ASCAP, BMI, SESAC, SOCAN, JASRAC, APRA AMCOS);
   - opłaty abonamentowe lub podatki od odbiorników radiowych i telewizyjnych (np. w Polsce abonament RTV, w Niemczech Rundfunkbeitrag, w Wielkiej Brytanii TV Licence), także w stawkach dla firm;
   - zgody nadawców i właścicieli serwisów internetowych, gdy ich regulamin zabrania publicznego odtwarzania.
3. Użytkownik, który nie spełnia warunków z punktu 2, nie ma prawa używać radia w celach komercyjnych ani publicznie. Odpowiedzialność wobec uprawnionych i urzędów ponosi wyłącznie on.
4. Nie wolno nagrywać, kopiować ani rozpowszechniać odbieranych treści z naruszeniem praw ich właścicieli. Dozwolony użytek prywatny określa prawo kraju Użytkownika.

## 5. Odbiór radiowy i nadawanie

1. Odbiornik SDR służy wyłącznie do odbioru. Odbieranie, nagrywanie, ujawnianie lub wykorzystywanie łączności, która nie jest przeznaczona do publicznego odbioru (np. rozmowy służb, sieci prywatne), jest w wielu krajach zabronione albo ograniczone (w Polsce m.in. tajemnica komunikacji w Prawie komunikacji elektronicznej i art. 267 Kodeksu karnego). Użytkownik odpowiada za przestrzeganie prawa w miejscu odbioru.
2. Moduł LoRa nadaje w pasmach bez licencji tylko w granicach przepisów kraju użycia (częstotliwości, moc, czas nadawania). Za zgodność z przepisami odpowiada Użytkownik.

## 6. Mapy, pozycja i sytuacje awaryjne

Mapy, pozycja GPS, przeloty satelitów i dane z dekoderów mają charakter pomocniczy. Oprogramowanie nie jest certyfikowanym systemem nawigacji morskiej, lotniczej ani drogowej i nie zastępuje służb ratunkowych ani oficjalnych komunikatów ostrzegawczych. Nie wolno opierać na nim decyzji, od których zależy życie lub zdrowie, bez niezależnego potwierdzenia.

## 7. Dane i usługi zewnętrzne

Oprogramowanie nie wysyła do Wayven danych o Użytkowniku. Pobiera dane z serwisów zewnętrznych (m.in. GitHub, Radio Browser, iptv-org, Protomaps, Mapterhorn, CelesTrak i serwery stacji radiowych i telewizyjnych), które widzą adres IP połączenia i działają według własnych regulaminów. Ustawienia, pozycje czytania i mapy zostają w urządzeniu. Strona WWW radia działa tylko w sieci lokalnej, po włączeniu i z kodem PIN.

## 8. Oprogramowanie na licencjach otwartych

Oprogramowanie zawiera części na licencjach otwartych (m.in. Apache-2.0, MIT, BSD, GPL, LGPL, SIL OFL) oraz dane na licencjach otwartych (m.in. ODbL). Spis: [docs/licencje-zewnetrzne.md](docs/licencje-zewnetrzne.md) oraz w radiu: Ustawienia → Licencja. Te części podlegają wyłącznie swoim licencjom, a ta licencja ich nie ogranicza. Kod źródłowy części na licencjach GPL i LGPL jest dołączony do każdej paczki aktualizacji; na prośbę Wayven wyda go także na nośniku, przez co najmniej 3 lata od ostatniego wydania danej wersji, za opłatą nie wyższą niż koszt wysyłki.

## 9. Gwarancja i odpowiedzialność

1. Oprogramowanie jest dostarczane „takie, jakie jest”, w granicach dozwolonych przez prawo, bez zapewnień, że będzie wolne od błędów albo przydatne do określonego celu. Licencje stron trzecich zawierają własne wyłączenia gwarancji.
2. Wayven nie odpowiada za szkody pośrednie, utracone korzyści, utratę danych ani za kary i opłaty nałożone na Użytkownika z powodu naruszenia punktów 4 i 5.
3. Powyższe ograniczenia nie dotyczą odpowiedzialności, której nie można wyłączyć z mocy prawa, w szczególności za szkodę wyrządzoną umyślnie, za szkody na osobie oraz uprawnień konsumentów (np. z rękojmi i zgodności towaru z umową), których prawo kraju zamieszkania konsumenta nie pozwala ograniczyć.

## 10. Prawo eksportowe i sankcje

Użytkownik nie może wywozić ani używać Oprogramowania wbrew przepisom o kontroli eksportu i sankcjach, które go obowiązują.

## 11. Wygaśnięcie

Licencja wygasa bez wypowiedzenia, gdy Użytkownik narusza jej warunki. Licencje części otwartych (punkt 8) wygasają według ich własnych zasad.

## 12. Prawo właściwe i spory

Licencja podlega prawu polskiemu, z wyłączeniem Konwencji wiedeńskiej o umowach międzynarodowej sprzedaży towarów (CISG). Konsument zachowuje ochronę, jaką daje mu bezwzględnie obowiązujące prawo kraju, w którym ma zwykłe miejsce pobytu, i może dochodzić roszczeń przed sądem tego kraju. Spory z przedsiębiorcami rozstrzyga sąd właściwy dla siedziby Wayven.

## 13. Postanowienia końcowe

Jeżeli któreś postanowienie okaże się nieważne, pozostałe obowiązują, a w miejsce nieważnego wchodzi postanowienie najbliższe jego celowi i dozwolone przez prawo. Wersje polska i angielska są równorzędne; w razie rozbieżności w Polsce rozstrzyga wersja polska, w innych krajach angielska. Nowa wersja licencji obowiązuje od aktualizacji, z którą zostaje dostarczona.

---

# Wayven OS Licence

**Version 1.0 of 29 November 2026**

© 2026 Wayven. All rights reserved except as expressly granted in this licence.

This licence covers the software of the Wayven radio: the display firmware (ESP32-P4), the Wi-Fi module firmware (ESP32-C6), the onboard computer services (Raspberry Pi CM5), the radio's web page, station and channel lists, documentation, and the Wayven name and logo (the "Software"). Parts under open licences are listed in [docs/licencje-zewnetrzne.md](docs/licencje-zewnetrzne.md); their own licences apply to them (section 8).

1. **Parties.** Licensor: the owner of the Wayven project ("Wayven"). User: any person or company using a Wayven radio or the Software.
2. **Grant.** The User may use the Software on the Wayven device on which it is installed, including updates released by Wayven. The licence is non-exclusive, royalty-free (its cost is part of the device price), worldwide, and passes to the next owner together with the device.
3. **Restrictions.** Without Wayven's written consent the User may not: copy, distribute, sell, rent or make the Software available outside a Wayven device; modify it or build other products on it; decompile or reverse engineer it except where mandatory law allows (e.g. Articles 5 and 6 of Directive 2009/24/EC); remove copyright, licence or data attribution notices (e.g. "© OpenStreetMap"); use the Wayven name or logo for other products.
4. **Third-party content and commercial use.** The radio receives and plays content owned by others (radio and TV broadcasts, internet stations and channels, programme guides, maps, files on the memory card). Wayven owns none of it, grants no rights in it and pays no fees for it.
   1. The licence covers only private, non-public reception by the User and members of the User's household.
   2. **Commercial or public use requires fees.** Anyone using the radio commercially or in public — in particular playing radio, TV, music or films in a shop, restaurant, hotel, office, waiting room, passenger vehicle, at an event, through a speaker audible to customers or the public, retransmitting or recording content for others — **must obtain and pay for every permission and fee required in the country of use**, in particular: fees of collective management organisations for authors, performers and producers (e.g. ZAiKS, STOART, SAWP, ZPAV in Poland; GEMA and GVL, SACEM and SPRE, PRS for Music and PPL, SIAE, SGAE, ASCAP, BMI, SESAC, SOCAN, JASRAC, APRA AMCOS elsewhere); radio and TV receiver licence fees or levies (e.g. abonament RTV, Rundfunkbeitrag, TV Licence), including business rates; and permissions of broadcasters and online services whose terms forbid public playback.
   3. A User who does not meet section 4.2 has no right to use the radio commercially or in public, and alone is liable towards right holders and authorities.
   4. Received content must not be recorded, copied or distributed in breach of its owners' rights. Private copying is governed by the law of the User's country.
5. **Radio reception and transmission.** The SDR receiver is for reception only. Receiving, recording, disclosing or using communications not intended for the general public is prohibited or restricted in many countries; the User is responsible for complying with the law where the radio is used. The LoRa module transmits in licence-exempt bands only within the regulations of the country of use (frequencies, power, duty cycle), for which the User is responsible.
6. **Maps, position and emergencies.** Maps, GPS position, satellite passes and decoder data are aids only. The Software is not a certified marine, aviation or road navigation system and does not replace emergency services or official warnings. Life- or health-critical decisions must not rely on it without independent confirmation.
7. **Data and external services.** The Software sends no data about the User to Wayven. It fetches data from external services (including GitHub, Radio Browser, iptv-org, Protomaps, Mapterhorn, CelesTrak and the servers of radio and TV stations), which see the connection's IP address and operate under their own terms. Settings, reading positions and maps stay on the device. The radio's web page works only in the local network, when switched on, with a PIN.
8. **Open-source software.** The Software includes components under open licences (including Apache-2.0, MIT, BSD, GPL, LGPL, SIL OFL) and open data (including ODbL), listed in [docs/licencje-zewnetrzne.md](docs/licencje-zewnetrzne.md) and on the radio under Settings → Licencja. Those components are governed solely by their own licences, which this licence does not restrict. Source code of GPL and LGPL components is included in every update package; on request Wayven will also provide it on a physical medium for at least 3 years after the last release of that version, for no more than the cost of shipping.
9. **Warranty and liability.** To the extent permitted by law the Software is provided "as is", without warranty that it is error-free or fit for a particular purpose. Wayven is not liable for indirect damage, lost profits, data loss, or penalties and fees imposed on the User for breaching sections 4 and 5. These limits do not apply to liability that cannot be excluded by law, in particular for intentional damage, personal injury, or consumer rights that the law of the consumer's country of habitual residence does not allow to be limited.
10. **Export control and sanctions.** The User may not export or use the Software in breach of export control or sanctions laws applicable to the User.
11. **Termination.** The licence ends without notice if the User breaches it. Licences of open components (section 8) end under their own terms.
12. **Governing law and disputes.** This licence is governed by Polish law, excluding the UN Convention on Contracts for the International Sale of Goods (CISG). A consumer keeps the protection of the mandatory law of the country of habitual residence and may bring claims before its courts. Disputes with businesses are decided by the court competent for Wayven's registered seat.
13. **Final provisions.** If a provision is invalid, the others remain in force and the invalid one is replaced by the lawful provision closest to its purpose. The Polish and English versions are equally binding; in case of discrepancy the Polish version prevails in Poland and the English version elsewhere. A new version of this licence applies from the update with which it is delivered.
