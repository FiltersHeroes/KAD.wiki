KAD to filtry stworzone dla rozszerzenia uBlock Origin ![logo](https://github.com/gorhill/uBlock/raw/master/src/img/icon_16.png) i AdGuard ![logo](https://avatars.githubusercontent.com/u/8361145?s=16) (jak i ich aplikacji z pominięciem projektu AdGuard Home, jeśli nie użyjemy listy HOSTS) i nie będą działać poprawnie, jeśli nie masz żadnego z nich. 

* bezpłatny dodatek [uBlock Origin](//github.com/gorhill/uBlock#installation "https://github.com/gorhill/uBlock#installation"),
* bezpłatny dodatek [AdGuard](https://adguard.com/pl/adguard-browser-extension/overview.html "https://adguard.com/pl/adguard-browser-extension/overview.html").

[KAD - Przekręty Subscribe]: https://subscribe.adblockplus.org/?location=https://raw.githubusercontent.com/FiltersHeroes/KAD/master/KAD.txt&title=KAD%20-%20Przekręty "https://subscribe.adblockplus.org/?location=https://raw.githubusercontent.com/FiltersHeroes/KAD/master/KAD.txt&title=KAD%20-%20Przekręty"

<ul><li type="none">

uBlock Origin **Lite** nie jest wspierany:
 - obecnie brak mechanizmu ścisłej blokady (może pojawić się w przyszłości) dla list zdalnych (własnych/niestandardowych), 
   - w Chromium generuje to blokadę `ERR_BLOCKED_BY_CLIENT`,
    - w Firefox nie zachodzi proces blokady z planszą przeglądarki.

<details>
<summary> archiwalne: </summary>

W dość starym uBOL można było we własnym zakresie włączyć dodaną listę StevenBlack HOSTS (z wykluczeniem Safari, gdzie jej nie było lub szybko zniknęła z racji ograniczeń przeglądarki):

> <img width="489" height="242" alt="obraz" src="https://github.com/user-attachments/assets/bcced50a-99dd-4e09-8d0a-bbade944132b" /> |
> :--- |
> Częściowa ochrona w uBOL przy pomocy listy w formacie HOSTS, <br>niestety nie generowała ona ścisłego blokowania. |

Z nowszych wersji uBOL lista StevenBlack HOSTS została usunięta z racji zbyt częstych awarii stron, które Steven Black kwalifikacje do manualnej korekty po stronie użytkownika (Blokady osobiste Stevena, bez większego sensu do debaty).

Z racji, że listy wbudowane w uBOL nie wspierają aktualizacji, omawiana lista StevenBlack HOSTS nie chroni przed nowymi zagrożeniami, nie ma sensu pozostawać na starej wersji uBOL.

</details>
</ul>

---

### Zalecana instalacja prosta w uBlock Origin <img src="https://github.com/gorhill/uBlock/raw/master/src/img/icon_64.png" alt="logo" width="24" height="24">:

[kliknij tutaj][KAD - Przekręty Subscribe], aby zasubskrybować filtry KAD.

### Zalecana instalacja prosta w AdGuard ![logo](https://avatars.githubusercontent.com/u/8361145?s=24):


<ul><li type="none"><dl>
  <dt>Dodatki MV2, Aplikacje</dt>
  <dd>W oprogramowaniu AdGuard lista filtrów jest do znalezienia w ustawieniach w sekcji “Filtry” ➡️ “Regionalne”.</dd>

  <dt>Dodatki MV3</dt>
  <dd>W przypadku rozszerzenia MV3 dla Chrome (w przyszłości być może też Edge i Opery) wymagana jest najnowsza wersja dodatku, która przywraca import niestandardowych list (tzw. Filtrów) i odblokowała import dużych projektów (na problem z przekroczeniem limitu używanych reguł MV3 nie możemy za dużo poradzić, gdy ktoś nie może zmienić przeglądarki lub przejść na płatną aplikację AdGuard z licencją wieczystą).</dd>
</dl>
</li>
</ul>

---

### Instalacja manualna w uBlock Origin <img src="https://github.com/gorhill/uBlock/raw/master/src/img/icon_64.png" alt="" width="24" height="24">:



Jeśli z jakiegoś powodu przycisk na stronie KAD-a lub tej wiki nie działa, wykonaj instalację manualną według poniższych instrukcji:

_Nowa metoda:_

* Dla uBo 1.42.0+ wystarczy na linku prostej instalacji z “wiki” kliknąć prawym przyciskiem myszki i z listy rozwijalnej (menu kontekstowego) wybrać “uBlock Origin” ➡️ “Subskrybuj listę filtrów”, i w nowym oknie zatwierdzić subskrybuje.

* Na dedykowanej stronie KAD-a można zrobić podobnie gdy mamy uBo 1.36.0+ lub nowszy.

_Starsza i sprawdzona metoda:_

<dl><dt>W przypadku starszych wersji (lub gdy zawiedzie metoda z menu kontekstowym) sprawdzi się następujące rozwiązanie:</dt><dd> 

1. **Wejdź** w ustawienia rozszerzenia uBlock Origin - kliknij na jego ikonę (zwykle jest na prawo od paska adresu).

   ![ikona uBO](https://user-images.githubusercontent.com/35370833/104132913-86f42a80-5380-11eb-947f-db24db577dbb.png) |
   --- |

2. **Kliknij** ikonę trzech zębatek pod dużym przyciskiem power/zasilania.

   ![otwieranie ustawień](https://user-images.githubusercontent.com/35370833/104132966-fd912800-5380-11eb-8183-7aeb124d49fb.png) |
   --- |

3. Otwórz zakładkę **“Listy filtrów”**.


4. **Zjedź** na sam dół strony i zaznacz/rozwiń **“Importuj...”**.

5. **Wklej** do pola tekstoweowego:

   ```
   https://raw.githubusercontent.com/FiltersHeroes/KAD/master/KAD.txt
   ```

6. Kliknij **"Zastosuj zmiany"** w prawym\* lub lewym górnym rogu.

     _\* - w starszym uBo przycisk był na prawo i pozostał tam tylko dla alfabetów pisanych od prawej do lewej (np. arabski, perski, hebrajski)_

</dd></dl>

Gotowe.

Kiedy AdGuard ![](https://avatars.githubusercontent.com/u/8361145?s=16) lub uBo <img src="https://github.com/gorhill/uBlock/raw/master/src/img/icon_64.png" alt="" width="16" height="16"> wykryją dopasowanie z filtrami KAD (np. niebezpieczną stronę), to zostanie ona zablokowana.