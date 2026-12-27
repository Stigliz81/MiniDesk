# MiniDesk 1.2 · Qt, PySide6 und Shiboken6

Das zu MiniDesk 1.2 passende Quellenarchiv `MiniDesk_1.2_LGPL_Sources.zip` liegt separat vom Programmordner und ist [kostenlos beim gleichen Release verfügbar](https://github.com/stigliz81/MiniDesk/releases/download/v1.2/MiniDesk_1.2_LGPL_Sources.zip). Die fünf unveränderten Qt-6.12.0-Upstream-Archive enthalten qtbase, qtsvg, qtimageformats, qtwebsockets sowie pyside-setup einschließlich Shiboken. Das Asset enthält das SHA-256-Manifest, offizielle Bezugsadressen, Wheel-Nachweise und den Hinweiseindex. Die ursprünglichen Lizenztexte sind im Binärpaket und in den jeweiligen Quellarchiven enthalten. Programm und passende Bibliotheksquellen gehören zur selben Version.

Qt und Bindings werden als separate Komponenten aus `_internal/PySide6` bzw. `_internal/shiboken6` geladen. Vor einem Austausch MiniDesk schließen und das vollständige Paket sichern. ABI-kompatible Bibliotheken und passende Plugins gemeinsam ersetzen. Die Paketprüfsummen dienen der Transportkontrolle. MiniDesk erzwingt sie beim Start nicht. Die Rechte auf Änderung der LGPL-Bibliotheken und Reverse Engineering zur Fehlersuche an solchen Änderungen bleiben erhalten.

The separate source archive `MiniDesk_1.2_LGPL_Sources.zip` contains the five unchanged Qt 6.12.0 upstream archives plus the source digest manifest, original URLs, wheel provenance and notice index. [Download the corresponding library sources free of charge](https://github.com/stigliz81/MiniDesk/releases/download/v1.2/MiniDesk_1.2_LGPL_Sources.zip) alongside the binary package.

Qt and the bindings are loaded as separate libraries. Close the app and back up the package before replacing them. Use ABI-compatible Qt/PySide6/Shiboken6 libraries and matching plugins. Payload hashes are transport checks. MiniDesk does not enforce them on startup. LGPL rights to modify these libraries and reverse engineer for debugging those modifications remain intact.

[Qt Windows build](https://doc.qt.io/qt-6/windows-building.html) · [Qt for Python build](https://doc.qt.io/qtforpython-6/building_from_source/index.html)
