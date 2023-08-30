## Voraussetzungen

### Unterstützte Betriebssysteme
- Ubuntu (ab 20.04)
- Windows 10
- MacOS

### Unterstützte IDE:
- Visual Studio Community 2019 Version 16.11.2
- Visual Studio Code
- CodeLite
- XCode

## Installation unter Windows

#### Visual Studio
Zunächst installiere Visual Studio Community 2019 Version 16.11.2
Der Code-Release von B-Human 2021 benötigt explizit Visual Studio Community 2019 Version 16.11.2. Neuere Versionen funktionieren nicht mit dem später in diesem Guide erwähnten Build-Prozess.

Hierzu folge einfach dem Link hierunter und wähle den "Download Community 2019"-Button oben auf der Seite.
https://docs.microsoft.com/en-us/visualstudio/releases/2019/release-notes

![downloadVS](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25372247/3606b3ff-2a25-45fb-8214-e2f9e26cd3d4)

Führe die heruntergeladene Datei `vs_community.exe` aus, bis Du den 'Visual Studio Installer' Screen siehst. Wähle den Tab für 'Verfügbare' Versionen von Visual Studio und wähle 'Installieren' für 'Visual Studio 2019 Community'. In einem darauffolgenden Fenster musst Du nun die folgenden Optionen wählen:

- "Workload 'Desktop development with C++' (approx. 1.5GB)"
- "Packages: MSVC v142 - VS 2019 C++ x86/x64 buildtools (right)"
- Windows 10 SDK 10.0.18362.0
- C++-ATL for v142 build tools (x86 & x64)

❗ ❗ Die Optionen können je nach Sprache Deines Systems etwas andere Bezeichnungen haben, die aber i.d.R. direkte Übersetzungen sind. ❗ ❗ 

![was_installieren](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25372247/2dc297cf-5dac-4532-bdcb-3480fcbb93bc)

Wähle abschließend 'Installieren' um die Installation von Visual Studio 2019 Community abzuschließen. Wir kommen später zu Visual Studio zurück, sobald alles installiert ist.

#### CMake
Der Simulator und alle dazugehörigen Dateien müssen mit CMake gebaut werden. Bevor wir das Repository aus dem Internet ziehen, müssen wir daher CMake installieren.