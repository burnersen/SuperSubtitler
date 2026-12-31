<div align="center">

# 💬 SuperSubtitler

[English](README.md) · **Deutsch**

### Video draufziehen, saubere Untertitel zurückbekommen, ganz automatisch.

**SuperSubtitler schreibt unter Windows automatisch Untertitel zu deinen Videos, mit faster-whisper. In vielen Sprachen, schnell auf der Grafikkarte, eine EXE.**
*Kostenlos für alle, privat und im Beruf. Open Source unter der [GPLv3](#-lizenz).*
Untertitel stehen **nur da, solange jemand spricht**, und bleiben in der Stille nicht hängen.

*Die Spracherkennung und die Arbeit am Ton übernehmen [faster-whisper](https://github.com/SYSTRAN/faster-whisper) und [FFmpeg](https://ffmpeg.org). SuperSubtitler kümmert sich um Automatik, Sprachen und Sicherheit drumherum.*

[![Windows x64](https://img.shields.io/badge/Windows-10%2F11%20x64-0078D6?logo=windows)](#-voraussetzungen)
[![GPU CUDA](https://img.shields.io/badge/GPU-CUDA%20%2B%20CPU%20fallback-76B900?logo=nvidia)](#-voraussetzungen)
[![faster-whisper](https://img.shields.io/badge/engine-faster--whisper-blue)](https://github.com/SYSTRAN/faster-whisper)
[![Made with Go](https://img.shields.io/badge/Made%20with-Go-00ADD8?logo=go)](MANUAL.md#-building-from-source)
[![License: GPLv3](https://img.shields.io/badge/License-GPLv3-blue)](#-lizenz)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/burnersen)

**[⬇️ Neuestes Release herunterladen](https://github.com/burnersen/SuperSubtitler/releases/latest)** · **[🌐 Webseite](https://tech.burnersen.de/tools/supersubtitler/)** · **[🔏 Richtlinie zur Code-Signatur](CODE_SIGNING.md)** · **[☕ Spendier mir einen Kaffee](https://ko-fi.com/burnersen)**

<img src=".github/screenshot.png" alt="Das Fenster von SuperSubtitlerGUI (Version 0.4.3) übersetzt deutsche Folgen ins Englische: Dateien mit Sprache und Fortschritt, rechts die Optionen, unten das Protokoll von SuperSubtitler" width="840">

*SuperSubtitlerGUI bei der Arbeit: Deutsche Folgen werden ins Englische übersetzt, mit Fortschritt je Datei und jeder Option nur einen Klick entfernt. Das Fenster selbst (seine echte Seite) mit erfundenen Beispieldateien, es gibt auch ein [dunkles Design](.github/screenshot-dark.png).*

</div>

> 💜 **Gefällt dir SuperSubtitler?** Ein ⭐ auf GitHub ist die einfachste Art, mir das zu sagen, und bringt mehr, als man denkt: Mit genug Sternen bekommen kleine Projekte wie dieses eine kostenlose Code-Signatur, und dann verschwindet die Windows-Warnung für alle. Oder [erzähl mir, wofür du es nutzt](https://github.com/burnersen/SuperSubtitler/issues/new), ich lese jede Nachricht. Schön, dass du da bist!

## ✨ Was es kann

- 🔇 **Keine hängenden Untertitel:** Eine Zeile erscheint nur, solange jemand spricht, und verschwindet in der Stille.
- 🌍 **Jede Sprache bleibt, wie sie ist**, oder `-translate` übersetzt ins Englische, oder `-to:de` legt Untertitel in deiner Sprache als zusätzliche Spur an.
- ⚡ **Schnell auf einer NVIDIA-Grafikkarte** (ein Film von 1:45 Stunden in etwa 80 Sekunden), sonst automatisch auf dem Prozessor.
- 🎚️ **Kommt mit mehreren Tonspuren klar**, MKV oder MP4, Zusammenführen, Sprecherwechsel, Aufräumen von SRT-Dateien. Läuft offline, dein Ton verlässt nie deinen PC.

## ⚡ 30 Sekunden, ohne Anleitung

1. `SuperSubtitler.exe` herunterladen, eine einzelne Datei, nichts zu installieren. Wenn du lieber ein Fenster hast, leg `SuperSubtitlerGUI.exe` in denselben Ordner.
2. Eine Video- oder Audiodatei (oder einen ganzen Ordner) draufziehen.
3. Fertig. Daneben liegen eine `Film.<Sprache>.srt` **und** eine `Film.subbed.mkv` mit eingebauter Untertitelspur (oder mit `-mp4` eine `Film.subbed.mp4`).

Beim ersten Start richtet sich SuperSubtitler selbst ein: Es lädt FFmpeg, ein eigenes Python, faster-whisper und die Sprachmodelle. Du musst nichts installieren, keinen PATH anfassen und kein Python können. Jeder Download zeigt seinen Fortschritt (MB, Tempo), und `-setup` erledigt alles auf einmal, ohne eine Datei zu verarbeiten. Danach läuft alles offline auf deinem Rechner, dein Ton verlässt ihn nie.

---

## 🖥️ Lieber ein Fenster?

**SuperSubtitlerGUI** (in [`gui/`](gui/README.md)) macht aus all dem Knöpfe: Dateien hineinziehen, Tonspuren ankreuzen, Fragen zur Sprache mit einem Klick beantworten, Fortschritt je Datei und in der Taskleiste, Seiten zum Zusammenführen und Teilen und eine Seite für die Einstellungen, die direkt aus der Einstellungsdatei entsteht (samt Zurücksetzen auf die Voreinstellungen). Es steuert die unveränderte `SuperSubtitler.exe`: gleiche Technik, gleiche Ergebnisse.

---

## 💻 Voraussetzungen

- Windows 10/11 x64
- Mit einer NVIDIA-Grafikkarte geht es viel schneller (die CUDA-Bibliotheken werden automatisch eingerichtet), **ohne läuft es automatisch auf dem Prozessor** (langsamer, aber es läuft)
- FFmpeg, Python und die Sprachmodelle werden beim ersten Start automatisch geladen (ein paar GB, einmalig, gespeichert neben der EXE)
- Der erste Start greift auf `github.com` zu (der Spiegel dieses Projekts), und nur wenn der nicht erreichbar ist, auch auf `python.org`, `pypi.org` und `huggingface.co`

---

## 🛡️ Warnungen von Windows SmartScreen und Virenscannern

Windows oder dein Virenscanner warnt vielleicht beim ersten Start von `SuperSubtitler.exe`. Der ehrliche Grund: **Die EXE ist noch nicht signiert.** Zertifikate kosten Hunderte Euro im Jahr, und das hier ist ein kostenloses Hobby-Projekt ganz ohne Einnahmen. Eine kostenlose Signatur über die [SignPath Foundation](https://signpath.org) ist geplant und vorbereitet, sobald SuperSubtitler dafür bekannt genug ist, siehe [Richtlinie zur Code-Signatur](CODE_SIGNING.md). Bis dahin lösen unsignierte Go-Programme oft Fehlalarme aus, und ich kann nur offen damit umgehen.

Jedes Release wird von GitHub Actions aus diesem Repository gebaut ([Release-Ablauf](.github/workflows/release.yml)), nie auf einem privaten PC.

Du musst mir nicht blind vertrauen:

- **Prüfen:** Lade die EXE vor dem Start bei [VirusTotal](https://www.virustotal.com) hoch.
- **Lesen:** Der komplette Quelltext liegt hier in diesem Repository.
- **Selbst bauen:** klonen, `build.bat` starten, fertig. Auf jeder Release-Seite gibt es außerdem genau den Quelltext dieser Version zum Herunterladen.

Wenn SmartScreen den Start blockiert: **„Weitere Informationen“ → „Trotzdem ausführen“**.

---

## 📖 Mehr

**[Ausführliche Anleitung](MANUAL.md) (Englisch):** alle Funktionen im Detail, die getestete Laufzeit, der Umgang mit Sprachen, jede Option der Befehlszeile, Zusammenführen, Einstellungen, Bauen aus dem Quelltext und die Geschichte dahinter.

## ☕ Unterstützen

SuperSubtitler ist kostenlos und entsteht in meiner Freizeit. Wenn es dir geholfen hat, freue ich mich über einen ⭐ oder einen [Kaffee auf Ko-fi](https://ko-fi.com/burnersen), beides ist völlig freiwillig. Fehler gefunden? [Schreib ein Issue](https://github.com/burnersen/SuperSubtitler/issues) mit der Ausgabe der Konsole.

## ⚠️ Haftungsausschluss

SuperSubtitler ist kostenlose Hobby-Software, bereitgestellt wie sie ist, ohne jede Gewähr, auf eigene Gefahr. Automatische Untertitel und Übersetzungen können falsch sein, prüf sie, bevor du dich darauf verlässt. Soweit das Gesetz es erlaubt, haftet der Autor nicht für Schäden oder Datenverlust. Siehe Abschnitte 15 und 16 der [Lizenz](LICENSE).

## 📜 Lizenz

SuperSubtitler, das Programm für die Konsole und das Fenster in [`gui/`](gui/), ist freie Software unter der [GNU General Public License, Version 3](LICENSE), und zwar nur dieser Version (`GPL-3.0-only`).

- **Benutzen:** Jeder darf SuperSubtitler kostenlos nutzen, privat und im Beruf, und den Quelltext lesen, ändern und weitergeben.
- **Die eine Bedingung:** Wer SuperSubtitler oder Teile davon weitergibt (unverändert, geändert oder in ein eigenes Programm eingebaut), muss den kompletten Quelltext mitgeben und alles unter derselben Lizenz weiterreichen. Ein geschlossenes, bezahltes Produkt mit SuperSubtitler darin ist also nicht möglich.
- **Kostenlos:** SuperSubtitler ist und bleibt kostenlos. Die offizielle Quelle ist [github.com/burnersen/SuperSubtitler](https://github.com/burnersen/SuperSubtitler): Wer Geld dafür verlangt, verkauft dir etwas, das du hier umsonst bekommst.

Versionen bis einschließlich 0.1.0 standen unter der PolyForm Noncommercial License 1.0.0, ab 0.2.0 steht SuperSubtitler unter der GPLv3.

### Code-Signatur und Datenschutz

Was signiert wird, wer es freigibt und was SuperSubtitler herunterlädt (die Laufzeit beim ersten Start und die Update-Prüfung des Fensters): [Richtlinie zur Code-Signatur](CODE_SIGNING.md). Deine Videos verlassen nie deinen PC. Zum Deinstallieren löschst du den Ordner, in die Registry wird nichts geschrieben.

### Bestandteile von Dritten

Die EXE-Dateien sind mit diesen Go-Bibliotheken gebaut. Jede behält ihre eigene Lizenz, und alle passen zur GPLv3:

- **MIT-Lizenz:** [pterm](https://github.com/pterm/pterm) mit [atomicgo/cursor](https://github.com/atomicgo/cursor), [atomicgo/keyboard](https://github.com/atomicgo/keyboard) und [atomicgo/schedule](https://github.com/atomicgo/schedule), [gookit/color](https://github.com/gookit/color), [lithammer/fuzzysearch](https://github.com/lithammer/fuzzysearch), [mattn/go-runewidth](https://github.com/mattn/go-runewidth), [rivo/uniseg](https://github.com/rivo/uniseg), [xo/terminfo](https://github.com/xo/terminfo); für das Fenster [Wails](https://github.com/wailsapp/wails) und seine Bibliotheken
- **Apache-Lizenz 2.0:** [containerd/console](https://github.com/containerd/console)
- **BSD 3-Clause-Lizenz:** die [Go-Standardbibliothek](https://go.dev/LICENSE) und [golang.org/x/sys](https://github.com/golang/sys), [x/term](https://github.com/golang/term), [x/text](https://github.com/golang/text)

Die Copyright-Hinweise und vollständigen Lizenztexte stehen in den oben verlinkten Repositories.

### Verwendete Programme und Modelle

SuperSubtitler liefert sie **nicht** mit, sondern lädt sie herunter oder ruft sie auf:

- **faster-whisper**, die Spracherkennung von [SYSTRAN](https://github.com/SYSTRAN/faster-whisper) (MIT), beim ersten Start über pip installiert. Darin laufen die **Whisper**-Modelle von OpenAI (MIT).
- **FFmpeg** für die gesamte Verarbeitung von Ton und Bild. SuperSubtitler nutzt einen eigenen schlanken Build von FFmpeg 9.1 (LGPL 2.1 oder neuer), gebaut von [`.github/scripts/build_ffmpeg.sh`](.github/scripts/build_ffmpeg.sh) aus dem unveränderten Quelltext von [FFmpeg](https://ffmpeg.org) mit geprüfter Signatur und [zlib](https://zlib.net). Beide Quellarchive liegen im Release `runtime-v1` neben dem Build. FFmpeg ist ein eigenes Werk des FFmpeg-Projekts unter eigener Lizenz und wird als externes Programm aufgerufen. Diese Software nutzt Code von FFmpeg unter der [LGPLv2.1](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html).
- **Python**, der offizielle einbettbare Windows-Build von python.org, beim ersten Start geladen, damit die Spracherkennung läuft.
- **MADLAD-400 3B** für die Übersetzung (`-to`), Modell von [Google](https://huggingface.co/google/madlad400-3b-mt) (Apache 2.0) in einer [Umwandlung für CTranslate2](https://huggingface.co/santhosh/madlad400-3b-ct2), ausgeführt mit CTranslate2 (MIT).
- **pyannote segmentation 3.0** findet die Sprecherwechsel (`-speakers`), Modell von [pyannote](https://huggingface.co/pyannote/segmentation-3.0) (MIT) in der ONNX-Umwandlung von [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx), ausgeführt mit onnxruntime (MIT).

Python, pip, die Python-Pakete, die Dateien der Whisper- und Sprechermodelle und der FFmpeg-Build sind im [Release `runtime-v1`](https://github.com/burnersen/SuperSubtitler/releases/tag/runtime-v1) dieses Repositorys gespiegelt. Ihre Lizenzen erlauben das (PSF, MIT, BSD, Apache 2.0, LGPL mit beigelegtem Quelltext, die CUDA-Bibliotheken von NVIDIA unter der NVIDIA-Lizenz, die eine Weitergabe mit Anwendungen erlaubt). Die Hinweise dazu stehen dort.
