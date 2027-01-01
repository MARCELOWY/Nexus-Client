<div align="center">
  <table>
    <tr>
      <td align="center" valign="middle" style="border: none;">
        <img src="https://raw.githubusercontent.com/MARCELOWY/Nyxlo-Client/main/assets/logo.png" alt="Nyxlo Client Logo" width="80" />
      </td>
      <td align="left" valign="middle" style="border: none;">
        <h1>Polityka Prywatności — Nyxlo Client</h1>
        <p><b>Ostatnia aktualizacja:</b> 1 stycznia 2027</p>
      </td>
    </tr>
  </table>
</div>

---

Niniejsza Polityka Prywatności wyjaśnia, w jaki sposób **Nyxlo Client** (dawniej *Nexus Client*) podchodzi do danych użytkowników. Dokument został napisany krótko, jasno i bez zbędnego prawniczego żargonu.

## 1. Administrator i kontakt

Projektem **Nyxlo Client** zarządza zespół twórców projektu. W sprawach dotyczących prywatności, bezpieczeństwa lub niniejszego dokumentu możesz skontaktować się z nami przez:

* **Serwer Discord:** [discord.gg/UzpABzmfb3](https://discord.gg/UzpABzmfb3) (poprzez zgłoszenie / ticket)
* **GitHub:** [Zgłoś problem w repozytorium](https://github.com/MARCELOWY/Nyxlo-Client/issues)

---

## 2. Jakie dane przetwarzamy?

**Krótka odpowiedź: prawie żadnych.** Nyxlo Client został zaprojektowany w modelu *local-first* i działa na zasadzie **zero telemetrii**.

### Logowanie Microsoft OAuth 2.0
* Autoryzacja odbywa się **wyłącznie** za pośrednictwem oficjalnych serwerów logowania Microsoft (OAuth 2.0).
* **Nyxlo Client nigdy nie widzi, nie przetwarza ani nie zapisuje Twojego hasła.**
* Po zalogowaniu aplikacja otrzymuje token dostępowy (access token / refresh token) niezbędny do zweryfikowania licencji Minecraft oraz uruchomienia gry. Token ten jest zapisywany **wyłącznie lokalnie** na Twoim komputerze.

### Dane lokalne
Wszystkie Twoje instancje, profile, światy, mody, paczki zasobów, shadery, skiny oraz ustawienia launchera są przechowywane wyłącznie na dysku Twojego komputera. Nie mamy do nich dostępu.

### Brak telemetrii
Launcher **nie zbiera i nie wysyła** na nasze serwery żadnych danych analitycznych, statystyk użytkowania, crash-logów ani informacji o zawartości Twoich światów czy liście zainstalowanych modów.

---

## 3. Usługi zewnętrzne (API firm trzecich)

Aby pobrać grę, mody lub zalogować się na konto, Nyxlo Client łączy się bezpośrednio z oficjalnymi serwerami podmiotów trzecich. Podczas takiego połączenia serwery te mogą otrzymywać standardowe dane sieciowe (takie jak Twój adres IP czy nagłówek User-Agent):

* **Microsoft / Xbox Live / Mojang Studios** — weryfikacja konta, pobieranie plików gry, bibliotek i skinów ([Polityka prywatności Microsoft](https://privacy.microsoft.com/pl-pl/privacystatement)).
* **Modrinth** — wyszukiwanie i pobieranie modów, modpacków oraz shaderów ([Polityka prywatności Modrinth](https://modrinth.com/legal/privacy)).
* **CurseForge** — wyszukiwanie i pobieranie modów oraz modpacków ([Polityka prywatności Overwolf/CurseForge](https://legal.overwolf.com/docs/overwolf/platform/platform-privacy-policy)).
* **Fabric / Forge / NeoForge** — pobieranie plików instalacyjnych loaderów modów.

Nyxlo Client nie ponosi odpowiedzialności za sposób przetwarzania danych przez powyższe podmioty.

---

## 4. Przechowywanie i usuwanie danych

* **Lokalna sesja:** Tokeny logowania są przechowywane na Twoim urządzeniu do momentu wylogowania się z launchera lub ręcznego usunięcia plików konfiguracyjnych aplikacji.
* **Cofnięcie dostępu:** W każdej chwili możesz wylogować się z aplikacji oraz dodatkowo cofnąć uprawnienia dla Nyxlo Client w ustawieniach prywatności swojego konta Microsoft.
* **Odinstalowanie:** Usunięcie aplikacji oraz jej folderu danych z komputera trwale usuwa wszystkie lokalne informacje powiązane z launcherem.

---

## 5. Prawa użytkownika (RODO)

Ponieważ Nyxlo Client nie gromadzi Twoich danych osobowych na własnych serwerach, masz nad nimi pełną kontrolę na swoim urządzeniu. Zgodnie z RODO przysługuje Ci prawo do:
* dostępu do swoich danych i informacji o tym, jak są przetwarzane,
* ich sprostowania,
* ich usunięcia (w praktyce: wylogowania się i usunięcia lokalnych plików aplikacji),
* ograniczenia przetwarzania.

W przypadku kontaktu przez Discord lub GitHub dane podane w zgłoszeniu (np. nazwa użytkownika, treść wiadomości) są wykorzystywane wyłącznie w celu udzielenia odpowiedzi lub rozwiązania problemu.

---

## 6. Dzieci i osoby niepełnoletnie

Nyxlo Client nie zbiera świadomie żadnych danych osobowych od dzieci. Korzystanie z logowania Microsoft w ramach gry Minecraft podlega zasadom i kontroli rodzicielskiej ustawionym na danym koncie Microsoft/Xbox.

---

## 7. Zmiany w Polityce Prywatności

Zastrzegamy sobie prawo do aktualizacji niniejszego dokumentu (np. w przypadku dodania nowych funkcji do launchera). O istotnych zmianach poinformujemy w repozytorium GitHub oraz na naszym serwerze Discord.

---

<div align="center">
  <sub>© 2027 <b>Nyxlo Client</b> (rebranding Nexus Client).</sub><br />
  <sub>Projekt nie jest powiązany z Mojang Studios ani Microsoft.</sub>
</div>
