<p align="center"><img src="assets/hero.webp" alt="Klin, a small, fast launcher for Minecraft: Java Edition on Windows. The launcher window shows a list of instances and a big Play button."></p>

<p align="center">
  <a href="https://github.com/xkofiszef-wq/klin-releases/releases/latest/download/Klin-setup.exe"><img src="assets/btn-en.png" alt="Download for Windows" width="280"></a>
</p>

<p align="center">Windows 10 or 11, 64-bit. About 12 MB. Available in 12 languages. <a href="#po-polsku">Polska wersja niżej</a>.</p>

You need a Microsoft account that owns Minecraft: Java Edition. Klin downloads the right Java for each game version and keeps itself up to date (you can turn that off in Settings).

Windows may show a blue SmartScreen window the first time, because the installer is not code signed yet. Choose **More info**, then **Run anyway**. You can [check the file](#check-the-download) before you run it.

## What it does

![Every version in its own place. Each instance keeps its own mods, worlds, memory and settings. Vanilla, Fabric, Quilt, Forge and NeoForge.](assets/instances.webp)

- Change the loader or the Minecraft version of an instance later. Mods that do not fit are turned off, never deleted.
- Import from Prism, MultiMC, Modrinth App, CurseForge, ATLauncher and other launchers.
- Export as a Modrinth (`.mrpack`) or CurseForge modpack. Drop a `.mrpack` on the window to install it.
- Share game options, servers, resource packs and creative hotbars between instances if you want to.

![Find a mod, press Install. Mods, modpacks, resource packs and shaders from Modrinth, CurseForge and FTB.](assets/mods.webp)

- Choose which mod updates to take, and get a warning when a mod is in the folder twice.
- Drag `.jar` files onto the mod list to add them.
- CurseForge search needs your own CurseForge API key in Settings. Modrinth and FTB work without one.

![More frames, less guessing. One click installs a performance pack, and FPS check looks for what slows the game down.](assets/performance.webp)

- Pick the engine: Sodium (OpenGL, recommended) or VulkanMod (Vulkan, experimental).
- Klin Boost, Klin's own performance mod, [Kerf Client](https://github.com/xkofiszef-wq/aio-pvp) and Nvidium (NVIDIA GTX 16xx and RTX) update themselves before the game starts.
- Game settings fitted to your processor, graphics card and memory.

![A crash in plain words. Klin reads the log, says what broke and puts the fix on a button.](assets/crash.webp)

![Your stats stay with you. Sessions, day streaks and servers, counted only on your computer.](assets/stats.webp)

Also in Klin: several accounts, saved skins and capes, world backups, screenshots, a live game console and Discord status.

## Sign in and privacy

You sign in on Microsoft's own website with a short code, so Klin never sees your password.

- The sign in token and the CurseForge key are stored only on your computer, in Windows Credential Manager.
- Klin has no server of its own and collects no telemetry. It connects to Microsoft, Xbox Live and Minecraft for sign in, to Mojang, Modrinth, CurseForge and FTB for files, and to GitHub for updates.
- Instances, worlds and settings live in `%APPDATA%\Klin`.

## Check the download

Every release lists the SHA-256 fingerprint of `Klin-setup.exe`. Run this in PowerShell in the folder with the file:

```powershell
(Get-FileHash .\Klin-setup.exe).Hash
```

It should print the same value as the [release](../../releases/latest) (letter case does not matter). If it differs, do not run the file.

What changed in each version is in the [release notes](../../releases) and in Klin under Settings, Changelog.

---

## Po polsku

Klin to mały, szybki launcher do Minecraft: Java Edition na Windowsa.

<a href="https://github.com/xkofiszef-wq/klin-releases/releases/latest/download/Klin-setup.exe"><img src="assets/btn-pl.png" alt="Pobierz na Windowsa" width="280"></a>

Potrzebujesz Windowsa 10 albo 11 (64-bit) i konta Microsoft z kupionym Minecraft: Java Edition. Javę Klin pobiera sam i sam się aktualizuje (można to wyłączyć w Ustawieniach).

Za pierwszym razem Windows może pokazać niebieskie okno SmartScreen, bo instalator nie jest jeszcze podpisany. Kliknij **Więcej informacji**, a potem **Uruchom mimo to**.

- **Instancje.** Vanilla, Fabric, Quilt, Forge i NeoForge, każda z własnymi modami, światami i ustawieniami. Loader i wersję zmienisz później, a mody, które nie pasują, Klin tylko wyłączy.
- **Import i eksport.** Z Prism, MultiMC, Modrinth App, CurseForge, ATLaunchera i innych. Eksport jako modpack Modrinth albo CurseForge.
- **Mody.** Mody, modpacki, paczki zasobów i shadery z Modrinth, CurseForge i FTB razem z tym, czego wymagają. CurseForge potrzebuje własnego klucza API w Ustawieniach.
- **Wydajność.** Paczka wydajności jednym kliknięciem i Sprawdź FPS, które szuka, co spowalnia grę, i proponuje poprawki.
- **Crashe.** Klin czyta log, mówi po ludzku, co się zepsuło, i daje przycisk z naprawą.
- **Reszta.** Kilka kont, skiny i peleryny, statystyki, kopie światów, zrzuty ekranu, konsola na żywo i status na Discordzie.

**Prywatność.** Logujesz się kodem na stronie Microsoftu, więc Klin nie widzi hasła. Token i klucz CurseForge leżą tylko na Twoim komputerze, w Menedżerze poświadczeń Windows. Klin nie ma własnego serwera i nie zbiera telemetrii.

**Sprawdzenie pliku.** Przy każdym wydaniu jest odcisk SHA-256. Porównaj go z wynikiem komendy z części [Check the download](#check-the-download). Jeśli się różni, nie uruchamiaj pliku.

---

Klin is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft. The Minecraft artwork in the screenshots belongs to Mojang. / Klin nie jest oficjalnym produktem Minecraft, nie jest zatwierdzony przez Mojang ani Microsoft ani z nimi powiązany.
