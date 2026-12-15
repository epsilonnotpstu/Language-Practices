# Language Practices

> Practice code and study notes for learning new programming languages, currently C# (.NET 9 with Avalonia UI) and JavaScript.

![C#](https://img.shields.io/badge/C%23-.NET%209-512BD4?logo=dotnet&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## Overview

This repository is a personal practice space for learning programming languages. It contains small C# console programs, a cross-platform **String Length Counter** desktop GUI built with C# and Avalonia UI on .NET 9 (developed on Linux), a short JavaScript DOM exercise, and study notes in OpenDocument format.

## Contents

| Path | Type | Description |
|------|------|-------------|
| `C##/Practice/` | C# console app (.NET 9) | Basics: strings, type casting and conversion, console input, string interpolation, nested `for` loops, arrays and `foreach` |
| `C##/StringLengthCounter1/` | C# console app (.NET 9) | Interactive string length counter that loops until the user types `exit` and handles empty input |
| `C##/StringLengthCounterGUI/` | C# desktop app (.NET 9, Avalonia 11.3, ReactiveUI) | GUI version of the string length counter using the MVVM pattern: type text, click **Count Length**, see the result |
| `C##/StringLengthCounter/` | – | Empty IDE project folder (configuration only) |
| `C##/C##.odt` | Notes | C# study notes (introduction, uses, why C#) |
| `dot_net_framwork/dot_net.odt` | Notes | Notes on the .NET Framework and its main components (CLR, etc.) |
| `JS Practice/` | HTML + JavaScript | `test.html` / `test.js`: `let` block scope, functions, and updating the DOM with `innerHTML` on button clicks |
| `js` | Notes (OpenDocument text, no file extension) | JavaScript notes on output methods (`innerHTML`, `document.write()`, `alert()`, `console.log()`) |

## Getting Started

### Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download) for the C# projects
- Any modern web browser for the JavaScript practice
- LibreOffice (or another OpenDocument viewer) for the `.odt` notes

### Run the C# console apps

```bash
git clone https://github.com/epsilonnotpstu/Language-Practices.git
cd "Language-Practices/C##/StringLengthCounter1"
dotnet run --project StringLengthCounter1
```

To run the basics practice program instead:

```bash
cd "Language-Practices/C##/Practice"
dotnet run --project Practice
```

### Run the Avalonia GUI app

```bash
cd "Language-Practices/C##/StringLengthCounterGUI"
dotnet run --project StringLengthCounterGUI
```

NuGet packages (Avalonia, ReactiveUI, CommunityToolkit.Mvvm) are restored automatically on the first run.

### Open the JavaScript practice

Open `JS Practice/test.html` in a browser and click the buttons.

## Notes

- The `js` notes file is an OpenDocument text document without an extension. Rename it to `js.odt` to open it directly.
- `bin/` and `obj/` build output was committed earlier. A `.gitignore` is now included so that it is not tracked again. To remove the already-tracked files from the repository (they stay on disk), run `git rm -r --cached "C##/*/*/bin" "C##/*/*/obj"`.

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Md. Afridi Alom Pranto**
Patuakhali Science and Technology University (PSTU), Bangladesh
GitHub: [@epsilonnotpstu](https://github.com/epsilonnotpstu)
