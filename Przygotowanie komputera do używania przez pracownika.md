# Przygotowanie komputera do używania przez pracownika

## 1. Weryfikacja systemu i instalacja oprogramowania

* **Sprawdzenie wersji systemu:**
  * Uruchom `cmd` i wpisz `winver`.
  * Wymagana wersja: **25H2** lub wyższa.
  * *Jeśli wersja jest niższa:* zaktualizuj system za pomocą **Windows 11 Installation Assistant**.
* **Instalacja aplikacji:**
  * [ ] **YubiKey Manager**
  * [ ] **GLPI Agent** – podczas instalacji skonfiguruj następujące parametry:
    * **Remote target:** `glpi.opegieka.pl`
    * **Localhost:** `localhost:62354`

---

## 2. Konfiguracja na koncie lokalnego administratora (Local Admin)

* **Podłączenie do domeny:**
  * Zmień nazwę komputera według schematu: `NB-XXX`
  * Dołącz do domeny: `opegieka.network`
  * Zatwierdź operację poświadczeniami domenowymi.
* **Edycja zasad grupy:**
  * Wyszukaj i uruchom `gpedit.msc`, a następnie skonfiguruj ustawienia zgodnie z poniższymi zrzutami ekranu:

![[Pasted image 20261201123749.png]]

![[Pasted image 20261201123824.png]]
![[Pasted image 20261201123842.png]]
![[Pasted image 20261201123904.png]]
![[Pasted image 20261201123922.png]]

* **Uprawnienia w Intune:**
  * Poproś osobę z odpowiednimi dostępami o dodanie urządzenia do następujących grup:
    * `intune_dev`
    * `intune`
    * `LAPS`

---

## 3. Konfiguracja na koncie domenowym pracownika (Domain User)

* **Odświeżenie zasad grupy:**
  * Uruchom `cmd` i wykonaj polecenie: `gpupdate /force`
* **Logowanie do usług Microsoft 365:**
  * [ ] Zaloguj się do aplikacji **Microsoft Teams**.
  * [ ] Zaloguj się na stronie `portal.office.com`.
* **Weryfikacja rejestracji urządzenia:**
  * Jeśli pojawi się monit przekierowujący na `aka.ms/info` – **konfiguracja przebiegła pomyślnie**.
  * *Jeśli monit się nie pojawi:* odczekaj chwilę lub uruchom ponownie komputer i spróbuj jeszcze raz.