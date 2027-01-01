<div align="center">
  <table>
    <tr>
      <td align="center" valign="middle" style="border: none;">
        <img src="./assets/logo.png" alt="Nyxlo Client Logo" width="80" />
      </td>
      <td align="left" valign="middle" style="border: none;">
        <h1>Nyxlo Client</h1>
        <p><b>Oficjalny rebranding projektu Nexus Client</b></p>
      </td>
    </tr>
  </table>

  <p>
    <a href="https://minecraft.net"><img src="https://img.shields.io/badge/Minecraft-1.18.2+-7C3AED?style=for-the-badge&logo=minecraft&logoColor=white" alt="Minecraft" /></a>
    <a href="https://discord.gg/UzpABzmfb3"><img src="https://img.shields.io/discord/1556332876331753602?style=for-the-badge&label=Discord&color=5B21B6&logo=discord&logoColor=white" alt="Discord" /></a>
    <a href="https://github.com/MARCELOWY/Nyxlo-Client/releases"><img src="https://img.shields.io/badge/Releases-Wersja_Beta-1E1B4B?style=for-the-badge&logo=github&logoColor=A78BFA" alt="Releases - Wersja Beta" /></a>
    <a href="./strona/polityka/polityka.md"><img src="https://img.shields.io/badge/Polityka_prywatności-Dokument-4C1D95?style=for-the-badge&logo=shield&logoColor=white" alt="Polityka prywatności" /></a>
  </p>
</div>

---

## O projekcie

**Nyxlo Client** to nowoczesny, lekki launcher do gry Minecraft tworzony od zera jako kontynuacja i pełny **rebranding Nexus Client**. Zamiast łatać stare rozwiązania, projekt jest budowany na nowo — szybszy, lżejszy i stworzony pod mody. Zarządzaj wieloma instancjami, instaluj paczki z Modrinth i CurseForge jednym kliknięciem i ciesz się automatyczną konfiguracją Javy. **Bez reklam. Bez kompromisów.**

Aplikacja jest obecnie w fazie aktywnego developmentu i wewnętrznych testów. Część funkcji działa już w wersji Beta.

## Wspiera wszystko, czego potrzebujesz

<div align="center">
  <img src="https://img.shields.io/badge/Modrinth-00AF5C?style=for-the-badge&logo=modrinth&logoColor=white" alt="Modrinth" />
  <img src="https://img.shields.io/badge/CurseForge-F16436?style=for-the-badge&logo=curseforge&logoColor=white" alt="CurseForge" />
  <img src="https://img.shields.io/badge/Forge-1E1B4B?style=for-the-badge&logo=curseforge&logoColor=C4B5FD" alt="Forge" />
  <img src="https://img.shields.io/badge/Fabric-1E1B4B?style=for-the-badge&logo=minecraft&logoColor=C4B5FD" alt="Fabric" />
  <img src="https://img.shields.io/badge/NeoForge-1E1B4B?style=for-the-badge&logo=minecraft&logoColor=C4B5FD" alt="NeoForge" />
  <img src="https://img.shields.io/badge/Microsoft_OAuth-1E1B4B?style=for-the-badge&logo=microsoft&logoColor=C4B5FD" alt="Microsoft OAuth" />
</div>

## Podgląd interfejsu

<div align="center">
  <img src="./assets/screenshot/1.png" alt="Nyxlo Client - podgląd wersji Beta" width="90%" />
  <br />
  <sub>Wersja Beta — wygląd interfejsu może się jeszcze zmieniać wraz z kolejnymi aktualizacjami.</sub>
</div>

## Kluczowe funkcje i status prac

Wszystko, czego brakuje oficjalnemu launcherowi — konkretne rozwiązania realnych problemów graczy.

| Funkcja | Opis | Status |
| :--- | :--- | :---: |
| **Wersje gry** | Obsługa Minecrafta od `1.18.2` | W trakcie |
| **Silniki modów** | Wbudowane wsparcie dla Fabric, Forge oraz NeoForge | W trakcie |
| **Izolowane instancje** | Każdy modpack lub wersja ma własny folder, ustawienia i światy | W trakcie |
| **Przeglądarka modów i shaderów** | Wyszukiwanie i instalacja z Modrinth oraz CurseForge jednym kliknięciem | Planowane |
| **Auto Java** | Automatyczne wykrywanie, pobieranie i przypisywanie Javy (8, 17, 21+) | Planowane |
| **Konta i skiny** | Przełączanie między kontami Microsoft (OAuth 2.0) oraz menedżer skinów | W trakcie |
| **Migracja z Nexus Client** | Przenoszenie istniejących profilów, światów i ustawień | Planowane |

## Porównanie z oficjalnym launcherem

| Funkcja | Nyxlo Client | Oficjalny launcher |
| :--- | :---: | :---: |
| **Zużycie RAM-u w spoczynku** | `~120 MB` | `~450 MB` |
| **Instalacja modów z Modrinth** | 1 kliknięcie | Ręczne kopiowanie |
| **Instalacja modów z CurseForge** | 1 kliknięcie | Ręczne kopiowanie |
| **Automatyczny dobór wersji Javy** | Tak | Ręcznie |
| **Brak reklam i zbędnych zakładek** | Tak | Nie |
| **Izolowane instancje (profile)** | Tak | Nie |

## Bezpieczeństwo i prywatność

* **Bezpieczne logowanie OAuth 2.0** — Autoryzacja odbywa się wyłącznie przez oficjalne serwery Microsoftu. Nyxlo Client nigdy nie ma dostępu do Twojego hasła – otrzymuje jedynie token dostępowy, który możesz w każdej chwili unieważnić.
* **Weryfikowalne sumy kontrolne** — Dla każdego pliku instalacyjnego publikujemy sumę SHA-256 oraz raporty ze skanerów bezpieczeństwa (VirusTotal).
* **Zero telemetrii** — Nie zbieramy danych o Twoich światach, modach ani aktywności.
* **Przejrzysty projekt** — Choć Nyxlo Client nie jest Open Source, udostępniamy publiczne repozytorium GitHub z dokumentacją, wydaniami i miejscem na zgłaszanie błędów.

## Stack technologiczny

<div align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=1E1B4B" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white" alt="Electron" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Inno_Setup-1E1B4B?style=for-the-badge&logo=windows&logoColor=A78BFA" alt="Inno Setup" />
</div>

## Zastrzeżenia prawne i źródła

> **Nota prawna:** Nyxlo Client nie jest właścicielem, nie hostuje i nie redystrybuuje plików gry ani modów. Pełni wyłącznie rolę klienta łączącego się z oficjalnymi, publicznymi API serwisów **Modrinth**, **CurseForge**, **Fabric**, **Forge** oraz **NeoForge**. Korzystając z launchera, użytkownik akceptuje regulaminy tych platform ([Modrinth Terms](https://modrinth.com/legal/terms) · [CurseForge Terms](https://www.curseforge.com/legal/terms-of-use)). Wszystkie znaki towarowe należą do ich właścicieli.

## Polityka prywatności

Krótko, jasno i bez prawniczego żargonu. Szczegółowe informacje na temat przetwarzania danych oraz prywatności znajdziesz w osobnym dokumencie:

<div align="center">
  <a href="./strona/polityka/polityka.md"><img src="https://img.shields.io/badge/Polityka_prywatności-Przeczytaj-5B21B6?style=for-the-badge&logo=shield&logoColor=white" alt="Przeczytaj Politykę prywatności" /></a>
</div>

## FAQ

<div align="left">
  <h3>Co się stało z Nexus Client?</h3>
  <p>Projekt nie został porzucony — zmienił nazwę na <b>Nyxlo Client</b>.<br />Wraz z rebrandingiem aplikacja przechodzi na nową bazę kodu i odświeżony interfejs.</p>
</div>

<br />

<div align="right">
  <h3>Czy Nyxlo Client jest darmowy?</h3>
  <p>Tak, launcher jest w pełni darmowy i nie zawiera reklam.</p>
</div>

<br />

<div align="center">
  <h3>Czy moje konto Microsoft jest bezpieczne?</h3>
  <p>Tak. Logowanie odbywa się wyłącznie przez oficjalny protokół Microsoft OAuth 2.0.<br />Hasło nigdy nie trafia do aplikacji.</p>
</div>

<br />

<div align="left">
  <h3>Czy stracę swoje stare profile i ustawienia?</h3>
  <p>Nie. W planach jest wbudowane narzędzie do migracji,<br />które pozwoli bezproblemowo przenieść profile i konfiguracje z Nexus Client.</p>
</div>

<br />

<div align="right">
  <h3>Czy Nyxlo Client hostuje mody lub pliki gry?</h3>
  <p>Nie. Wszystkie pliki pobierane są bezpośrednio z oficjalnych serwerów<br />Modrinth, CurseForge, Fabric, Forge, NeoForge oraz Mojang/Microsoft.</p>
</div>

<br />

<div align="center">
  <h3>Kiedy pojawi się wersja publiczna / jak przetestować Betę?</h3>
  <p>Aktualne wydania testowe znajdziesz w zakładce <a href="./beta.md">Releases</a> oraz na naszym serwerze Discord.</p>
</div>

## Społeczność i wsparcie

Jeśli chcesz śledzić postępy albo zgłosić błąd, wpadnij na naszego Discorda.

<div align="center">
  <a href="https://dc.gg/nexusclient"><img src="https://img.shields.io/badge/Discord-Dołącz_do_serwera-6D28D9?style=for-the-badge&logo=discord&logoColor=white" alt="Dołącz do Discorda" /></a>
</div>

---

<div align="center">
  <sub>© 2027 <b>Nyxlo Client</b> (rebranding Nexus Client). Wszystkie prawa zastrzeżone.</sub><br />
  <sub>Projekt nie jest powiązany z Mojang Studios ani Microsoft. Wszystkie znaki towarowe należą do ich właścicieli.</sub><br />
  <sub><a href="./strona/polityka/polityka.md">Polityka prywatności</a> · Zastrzeżenia prawne</sub>
</div>
