# Microsoft Visual C++ – app-lokale Weitergabe / app-local distribution

## Konkrete Berechtigung und Herkunft

MiniDesk ist das eigene Projekt des Einzelentwicklers Marius Walz. Die vorhandene vollständige, startfähige **Visual Studio Community 2026**, Releasekanal `VisualStudio.18.Release`, Installation 18.11.12328.437, ist keine Insider-/Vorabinstallation. Der einschlägige Weg ist die **Individual License** der Community-Bedingungen: eigene Anwendungen dürfen auch proprietär und für berufliche Nutzung entwickelt werden. Eine kostenpflichtige Lizenz wird nicht angenommen. Dieser Weg beruht auf dem bestätigten eigenen Privatprojekt und der tatsächlich vorhandenen Community-Installation, nicht auf der bloßen Verfügbarkeit fremder DLLs. Er gilt nicht pauschal für eine unbekannte Organisations-/Enterprise-Nutzung.

Die Community-Bedingungen **Distributable Code / Right to Use and Distribute** erlauben unveränderten Objektcode der offiziellen REDIST-Liste; deren Eintrag `VC\redist` umfasst Unterordner. Quelle ist ausschließlich:

`[ProgramFiles]\Microsoft Visual Studio\18\Community\VC\Redist\MSVC\14.51.36231\x64\Microsoft.VC145.CRT`

Die fünf benötigten Originale sind MSVCP140.dll, MSVCP140_1.dll, MSVCP140_2.dll, VCRUNTIME140.dll und VCRUNTIME140_1.dll, jeweils **14.51.36247.0, AMD64, Release, gültig Microsoft-signiert**. Verzeichnis-/Toolsetversion und tatsächliche DLL-Version sind verschieden. `MICROSOFT_APPLOCAL_FILES.json` enthält individuelle Größen, SHA-256, Signaturbefund, Herkunft und Originaldokument-Hashes. Keine Datei aus System32, Python-/Qt-Wheels, Debug- oder Insiderverzeichnissen wird kopiert.

## Bedingungen und Umsetzung

MiniDesk fügt wesentliche eigenständige Funktionalität hinzu. Die Dateien bleiben unverändert und werden ausschließlich als Teil der vollständigen Anwendung weitergegeben. Keine Microsoft-Marke im Produktnamen und keine behauptete Microsoft-Unterstützung. Die Community-Bedingungen enthalten außerdem die Verpflichtung des Verteilers, Microsoft bei verteilungsbezogenen Ansprüchen im dort geregelten Umfang freizustellen. Diese Herausgeberpflicht wird durch beigefügte Texte nicht aufgehoben und vor einer späteren Veröffentlichung nicht als Endnutzerpflicht umgedeutet.

Endnutzer-/Weitergabebedingungen für diese Microsoft-Komponenten stehen ergänzend in `MICROSOFT_RUNTIME_TERMS_DE_EN.md`. Die Originalbedingungen liegen unter `Microsoft/community.docx` und `Microsoft/runtime.docx`, zusätzlich als lesbar extrahierte Texte. Die Runtime-Endnutzerlizenz allein gewährt kein eigenes Verteilungsrecht; das stammt hier aus der Community-Lizenz und REDIST. Eigenständige LGPL-/andere Bibliotheksrechte und zwingendes Recht bleiben unberührt. Keine neue Lizenz des privaten MiniDesk-Hauptcodes wird festgelegt.

Der Build ersetzt frühere, verschieden versionierte automatisch gesammelte CRT-Kopien **vor COLLECT** durch genau fünf geprüfte Originale an `_internal`-Wurzelpfaden. Keine Installation, Registrierung oder Änderung von Windows-Laufzeiten. Die DLLs benötigen weiterhin Windows-Systemkomponenten/UCRT. Ein Start auf einem Entwickler-PC ersetzt keine frische Windows-Abnahme ohne separat installierte Redistributable-Laufzeit.

## English

The concrete route is the Individual License and Distributable Code provisions of the installed, complete, non-preview Visual Studio Community 2026 release, for Marius Walz's own application. The official REDIST list includes the VC/redist directory and subdirectories. Five unmodified, Microsoft-signed AMD64 release files version 14.51.36247.0 are collected from that installation's release redist directory, never from System32 or Python/Qt wheels. File-level provenance and hashes are recorded in MICROSOFT_APPLOCAL_FILES.json.

MiniDesk adds substantial primary functionality; component notices and original terms are included. The Community terms impose distribution requirements, including protection of Distributable Code and a publisher indemnification obligation as stated in the original agreement. Neither the end-user runtime licence alone nor possession of a DLL is treated as redistribution entitlement. This does not establish rights for unrelated enterprise use. Component-specific user terms accompany the package; independent LGPL rights and mandatory law remain unaffected.

No installer is bundled or launched and no existing system runtime is changed. Windows/UCRT and the other documented system prerequisites remain necessary. A developer-host start does not prove clean-machine independence.

## Original sources

- https://visualstudio.microsoft.com/license-terms/vs2026-ga-community/
- https://learn.microsoft.com/en-us/visualstudio/releases/2026/redistribution
- https://learn.microsoft.com/en-us/cpp/windows/redistributing-visual-cpp-files
- https://visualstudio.microsoft.com/license-terms/vs2026-ga-visualcpp-v14-redist-runtime/

The historical MICROSOFT_RUNTIME_FILES.json describes earlier Python/Qt copies only; MICROSOFT_APPLOCAL_FILES.json and BINARY_INVENTORY.csv describe this package.
