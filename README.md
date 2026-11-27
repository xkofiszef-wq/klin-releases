# Klin

Klin is a lightweight launcher for Minecraft: Java Edition on Windows.

## Features

- Instances with Vanilla, Fabric, Quilt, Forge and NeoForge, each with its own mods, worlds and settings
- Mods, modpacks, resource packs and shaders from Modrinth, CurseForge and FTB, with dependencies installed automatically
- A one click performance pack and game settings fitted to your hardware (CPU, graphics card, RAM)
- Import of instances from Prism, MultiMC, Modrinth App, CurseForge, ATLauncher and others
- Export of instances as Modrinth (.mrpack) or CurseForge modpacks
- Play time statistics, Discord status, Polish and English interface

## Sign in and privacy

Klin signs in with your own Microsoft account through the official Microsoft device code flow. You enter the code on Microsoft's own website, so Klin never sees your password.

- The sign in token is stored only on your computer, in Windows Credential Manager.
- Klin talks only to Microsoft, Xbox Live and Minecraft services for sign in, and to Mojang, Modrinth, CurseForge and FTB for game files and content.
- Klin has no server of its own and collects no telemetry.

## Download

Download `Klin-setup.exe` from the newest release on the [Releases](../../releases) page and run it. Klin updates itself after that.

Windows may show a blue SmartScreen window the first time, because the installer is not code signed yet. Choose **More info**, then **Run anyway**.

## Verify the download

Every release lists the SHA-256 fingerprint of `Klin-setup.exe` and a link to its VirusTotal scan. To check the file you downloaded, run this in PowerShell in the folder with the file:

```powershell
(Get-FileHash .\Klin-setup.exe).Hash
```

It should print the same value as the release (letter case does not matter). If it differs, do not run the file.

## Sprawdzenie pliku (PL)

Przy każdym wydaniu jest odcisk SHA-256 pliku `Klin-setup.exe` i link do skanu w VirusTotal. Żeby sprawdzić pobrany plik, uruchom powyższe polecenie w PowerShellu w folderze z plikiem. Wynik musi być taki sam jak w opisie wydania (wielkość liter nie ma znaczenia). Jeśli się różni, nie uruchamiaj pliku.

Klin is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft.
