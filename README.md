<p align="center"><img src="assets/klin.png" alt="Klin" width="96"></p>

# Klin

Klin is a small, fast launcher for Minecraft: Java Edition on Windows. The installer is about 2 MB, Klin updates itself, and the interface is in Polish or English.

[Polska wersja niżej](#po-polsku)

## Download

Download `Klin-setup.exe` from the newest release on the [Releases](../../releases/latest) page and run it. Klin updates itself after that (you can turn this off in Settings).

Windows may show a blue SmartScreen window the first time, because the installer is not code signed yet. Choose **More info**, then **Run anyway**.

Requirements: Windows 10 or 11 (64-bit) and a Microsoft account that owns Minecraft: Java Edition. Java is downloaded by Klin for each game version, you do not need to install it.

## Features

**Instances**
- Vanilla, Fabric, Quilt, Forge and NeoForge, each instance with its own mods, worlds, memory, JVM arguments and window size
- Change the loader or version of an instance later; mods that do not fit are turned off, never deleted
- Import from Prism, MultiMC, Modrinth App, CurseForge, ATLauncher and other launchers
- Export as a Modrinth (`.mrpack`) or CurseForge modpack, with a choice of files; drop a `.mrpack` on the window to install it
- Shared settings between instances if you want them: game options, server list, resource packs, command history and creative hotbars

**Mods and modpacks**
- Mods, modpacks, resource packs and shaders from Modrinth, CurseForge and FTB, with required dependencies installed automatically
- Mod updates with a choice of which to take, duplicate mod warnings, drag `.jar` files onto the mod list
- CurseForge search needs your own CurseForge API key in Settings; Modrinth and FTB work without one

**Performance**
- One click performance pack per instance with a choice of engine: Sodium (OpenGL, recommended) or VulkanMod (Vulkan, experimental)
- Klin Boost, Klin's own performance mod, plus Nvidium for NVIDIA GTX 16xx and RTX cards and AIO PvP; they update themselves to the newest release before every start
- Game settings fitted to your hardware (CPU, graphics card, RAM), the dedicated graphics card on laptops
- FPS check: finds what slows the game down (background recording, old driver, shaders, heavy packs, VSync) and offers fixes

**Everything else**
- Microsoft sign-in, several accounts, saved skins and capes
- Crash explanations in plain words with a one click fix
- Play time statistics with sessions, day streaks and servers
- Worlds tab with backups, screenshots tab, live game console
- Discord status showing what you play

## Sign in and privacy

Klin signs in with your own Microsoft account through the official Microsoft device code flow. You enter the code on Microsoft's own website, so Klin never sees your password. Since 0.5.0 you do not need to set anything up for this.

- The sign in token and the CurseForge key are stored only on your computer, in Windows Credential Manager.
- Klin talks only to Microsoft, Xbox Live and Minecraft services for sign in, and to Mojang, Modrinth, CurseForge and FTB for game files and content.
- Klin has no server of its own and collects no telemetry. Your play statistics stay on your computer.

Your instances, worlds and settings live in `%APPDATA%\Klin`.

## Verify the download

Every release lists the SHA-256 fingerprint of `Klin-setup.exe` and a link to its VirusTotal scan. To check the file you downloaded, run this in PowerShell in the folder with the file:

```powershell
(Get-FileHash .\Klin-setup.exe).Hash
```

It should print the same value as the release (letter case does not matter). If it differs, do not run the file.

## Changes

What changed in each version is in the [release notes](../../releases) and in Klin itself, under Settings, Changelog.

---

## Po polsku

Klin to mały, szybki launcher do Minecraft: Java Edition na Windowsa. Instalator ma około 2 MB, Klin aktualizuje się sam, a interfejs jest po polsku albo po angielsku.

### Pobieranie

Pobierz `Klin-setup.exe` z najnowszego wydania na stronie [Releases](../../releases/latest) i uruchom go. Potem Klin aktualizuje się sam (można to wyłączyć w Ustawieniach).

Za pierwszym razem Windows może pokazać niebieskie okno SmartScreen, bo instalator nie jest jeszcze podpisany. Kliknij **Więcej informacji**, a potem **Uruchom mimo to**.

Wymagania: Windows 10 albo 11 (64-bit) i konto Microsoft z kupionym Minecraft: Java Edition. Javę Klin pobiera sam dla każdej wersji gry.

### Co potrafi

**Instancje**
- Vanilla, Fabric, Quilt, Forge i NeoForge, każda instancja z własnymi modami, światami, pamięcią, argumentami JVM i rozdzielczością
- Zmiana loadera albo wersji później; mody, które nie pasują, Klin wyłącza, niczego nie usuwa
- Import z Prism, MultiMC, Modrinth App, CurseForge, ATLaunchera i innych launcherów
- Eksport jako modpack Modrinth (`.mrpack`) albo CurseForge, z wyborem plików; `.mrpack` przeciągnięty na okno instaluje się jako nowa instancja
- Wspólne ustawienia dla instancji, jeśli chcesz: opcje gry, serwery, paczki zasobów, historia komend i paski kreatywne

**Mody i modpacki**
- Mody, modpacki, paczki zasobów i shadery z Modrinth, CurseForge i FTB, wymagane zależności instalują się same
- Aktualizacja modów z wyborem, które wziąć, ostrzeżenie o duplikatach, przeciąganie plików `.jar` na listę modów
- Wyszukiwanie na CurseForge wymaga własnego klucza API CurseForge w Ustawieniach; Modrinth i FTB działają bez niego

**Wydajność**
- Paczka wydajności jednym kliknięciem, z wyborem silnika: Sodium (OpenGL, zalecany) albo VulkanMod (Vulkan, eksperymentalny)
- Klin Boost, własny mod wydajności Klina, do tego Nvidium dla kart NVIDIA GTX 16xx i RTX oraz AIO PvP; aktualizują się same do najnowszej wersji przed każdym startem
- Ustawienia gry dobrane do sprzętu (procesor, karta graficzna, RAM), mocniejsza karta w laptopach
- Sprawdź FPS: znajduje, co spowalnia grę (nagrywanie w tle, stary sterownik, shadery, ciężkie paczki, VSync) i proponuje poprawki

**Reszta**
- Logowanie kontem Microsoft, kilka kont, zapisane skiny i peleryny
- Wyjaśnienie crasha po ludzku i naprawa jednym kliknięciem
- Statystyki gry: czas, sesje, serie dni, serwery
- Zakładka Światy z kopiami zapasowymi, zrzuty ekranu, konsola gry na żywo
- Status na Discordzie z tym, w co grasz

### Logowanie i prywatność

Klin loguje się Twoim kontem Microsoft przez oficjalne logowanie kodem urządzenia. Kod wpisujesz na stronie Microsoftu, więc Klin nigdy nie widzi Twojego hasła. Od wersji 0.5.0 nie trzeba niczego do tego ustawiać.

- Token logowania i klucz CurseForge są zapisane tylko na Twoim komputerze, w Menedżerze poświadczeń Windows.
- Klin łączy się tylko z Microsoftem, Xbox Live i usługami Minecrafta przy logowaniu oraz z Mojangiem, Modrinth, CurseForge i FTB po pliki gry i zawartość.
- Klin nie ma własnego serwera i nie zbiera telemetrii. Statystyki gry zostają na Twoim komputerze.

Instancje, światy i ustawienia leżą w `%APPDATA%\Klin`.

### Sprawdzenie pliku

Przy każdym wydaniu jest odcisk SHA-256 pliku `Klin-setup.exe` i link do skanu w VirusTotal. Żeby sprawdzić pobrany plik, uruchom w PowerShellu w folderze z plikiem:

```powershell
(Get-FileHash .\Klin-setup.exe).Hash
```

Wynik musi być taki sam jak w opisie wydania (wielkość liter nie ma znaczenia). Jeśli się różni, nie uruchamiaj pliku.

### Zmiany

Co się zmieniło w każdej wersji, jest w [opisach wydań](../../releases) i w samym Klinie, w Ustawieniach, w zakładce Changelog.

---

Klin is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft. / Klin nie jest oficjalnym produktem Minecraft, nie jest zatwierdzony przez Mojang ani Microsoft ani z nimi powiązany.
