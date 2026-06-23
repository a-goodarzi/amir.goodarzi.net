---
title: "Heute gelernt: git restore zum Rückgängigmachen von Dateiänderungen und Synchronisierung mit einem anderen Branch"
publishDate: 2024-10-16T13:25:00+02:00
image: "posts/git.png"
published: true
description: "Wie man git restore verwendet, um Dateiänderungen rückgängig zu machen und eine Datei mit einem anderen Branch zu synchronisieren – zum Beispiel eine Datei vom main-Branch wiederherstellen, um lokale Commits zu verwerfen."

categories: [
"git",
"TIL"
]
tags: [
"git"
]
---

> **Heute habe ich gelernt**, dass man mit dem Befehl `git restore` eine bestimmte Datei in ihren ursprünglichen Zustand zurückversetzen kann – auch nach mehreren Commits – oder eine Datei mit einem anderen Branch synchronisieren kann.

Der Befehl `git restore` ermöglicht es, eine Datei auf einen früheren Zustand zurückzusetzen oder sie mit einem anderen Branch abzugleichen. Das ist besonders nützlich, wenn man Änderungen verwerfen und eine Datei mit der Version aus einem anderen Branch – zum Beispiel `main` – in Einklang bringen möchte.

In diesem Beispiel möchte ich alle committeten Änderungen im aktuellen Branch für eine bestimmte Datei verwerfen und sie mit der Version aus dem `main`-Branch angleichen:

```bash
git restore --source=main -- main.tf
```

* git-restore [Dokumentation](https://git-scm.com/docs/git-restore)
* Das Titelbild steht unter der [Creative Commons Attribution 3.0 Unported](https://creativecommons.org/licenses/by/3.0/deed.de)-Lizenz; [Quelle](https://commons.wikimedia.org/wiki/File:Git-logo.svg): Wikimedia Commons
