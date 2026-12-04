<h1 align="center">TSOS</h1>

<p align="center">
  <strong>A command-line operating system simulation built with TypeScript.</strong>
</p>

<p align="center">
  <a href="https://www.typescriptlang.org/"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white"></a>
  <a href="https://www.electronjs.org/"><img alt="Electron" src="https://img.shields.io/badge/Electron-47848F?style=flat-square&amp;logo=electron&amp;logoColor=white"></a>
  <a href="https://react.dev/"><img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&amp;logo=react&amp;logoColor=61DAFB"></a>
  <img alt="Version 2.0.0" src="https://img.shields.io/badge/Version-2.0.0-blue?style=flat-square">
  <img alt="MIT license" src="https://img.shields.io/badge/License-MIT-blue?style=flat-square">
</p>

<p align="center">
  <img src="assets/screenshot.png" alt="TSOS running in its desktop window" width="850">
</p>

TSOS is a personal project from 2022 exploring how a command-line operating system could be recreated as a desktop application. It includes a custom shell, virtual file system, command history, scripting utilities, and a collection of built-in commands.

TSOS is built with TypeScript, Electron, and React. It runs on top of an existing operating system rather than as a standalone, bootable OS.

<p align="center">
  <a href="#-getting-started">Getting Started</a> |
  <a href="#-usage">Usage</a> |
  <a href="#-command-reference">Commands</a> |
  <a href="#-save-data">Save Data</a> |
  <a href="#-development">Development</a>
</p>

## ✨ Features

- Custom terminal with a DOS-style font and formatted text output.
- Virtual file system with nested directories and text files.
- Built-in command system with aliases and command history.
- JavaScript and Python code execution.
- Expression evaluation, variables, and symbolic simplification using Math.js.
- Local save data for files, aliases, and command history.
- Utilities for network information, text-to-speech, and experimental music playback.

## 📦 Getting Started

Install Node.js and npm, then run the following commands from your system terminal:

```bash
git clone https://github.com/teakivy/TSOS.git
cd TSOS
npm install
npm start
```

Python must also be installed and available to the application if you want to use the `py` command.

TSOS uses Electron 13 and dependencies from 2021–2022. A compatible older Node.js environment may be needed if installation or startup fails with a newer version. The existing lockfile is not fully synchronized with `package.json`, so use `npm install` rather than `npm ci` for the initial setup.

Before using the file system, create the save directory described in [Save Data](#-save-data) if it does not already exist.

## 💻 Usage

Once TSOS opens, enter commands at the prompt and press Enter. The prompt displays the current virtual directory. Use the up and down arrow keys to navigate previous commands.

Type `help` to display the available commands, `clr` to clear the terminal, or `exit` to close the window.

### Working With Files

The file system is virtual and separate from your computer's normal files. On a fresh installation, TSOS starts at `/` with a sample `Documents` directory.

```text
ls
cd /Documents
read file1.txt
cd /
mkdir Projects
cd Projects
write notes.txt Hello from TSOS!
read notes.txt
ls
pwd
save
```

Use `cd ..` to move up a directory or `cd /` to return to the root. Absolute directory paths, such as `/Documents/test`, are also supported.

File commands operate on names in the current directory. `write` creates a file or replaces its existing contents; `touch` writes an empty file, including when the file already exists. Keep file and directory names free of spaces, as the shell splits arguments on spaces rather than supporting full shell-style quoting.

To remove a file or directory:

```text
cd /Projects
rmfile notes.txt
cd /
rmdir Projects
```

### Aliases & History

Aliases let you give an existing command another name. They forward arguments to the target command, rather than storing a full command line.

```text
alias set dir ls
dir
alias list
alias remove dir
```

The default alias `list` also runs `ls` on a fresh installation.

Use `history` to see up to ten preceding commands, `history clear` to clear the saved history, or `!!` to repeat the previous command.

### Calculator

The `calc` command uses Math.js to evaluate expressions and simplify symbolic expressions.

```text
calc (4 + 2) * 3
calc sqrt(81)
calc simplify 2x + 3x
calc define x 5
calc x^2
calc undefine x
```

Variable definitions are held in memory for the current session. The `define` subcommand takes a single-token value; use `def`, `und`, and `simp` as shortcuts for the longer subcommands.

### Running Code

JavaScript and Python can be executed directly from the prompt:

```text
js console.log(2 + 2)
js console.log('Hello from JavaScript!')
py print(2 ** 8)
py print('Hello from Python!')
```

JavaScript output is displayed through `console.log()`, and Python output is displayed through `print()`.

> [!WARNING]
> These commands execute real code outside the virtual file system. TSOS is not a security sandbox. Only execute code you trust, and avoid storing sensitive information in its command history.

## 📖 Command Reference

All built-in commands registered in TSOS 2.0.0 are listed below. Arguments in `<angle brackets>` are required unless noted; arguments in `[square brackets]` are optional.

### File System

| Command | Description |
| --- | --- |
| `ls` | List files and directories in the current directory. |
| `pwd` | Display the current directory's path. |
| `cd <directory>` | Change the current directory. |
| `mkdir <directory>` | Create a directory. |
| `touch <file>` | Create an empty file or clear an existing file. |
| `write <file> <text>` | Create a file or replace its contents. |
| `read <file>` | Display a file's contents. |
| `rmfile <file>` | Remove a file. |
| `rmdir <directory>` | Remove a directory. |
| `save` | Request a save of the current file system, history, and aliases. |

### Shell

| Command | Description |
| --- | --- |
| `help` | Display command names, usage, and descriptions. |
| `clr` | Clear terminal output. |
| `history [clear]` | Display recent commands or clear history. |
| `!!` | Repeat the previous command. |
| `alias set <name> <command>` | Create a command alias. |
| `alias remove <name>` | Remove a command alias. |
| `alias list` | List existing aliases. |
| `# <comment>` | Enter a comment without executing an operation. |
| `exit` | Close the TSOS window. |

### Calculator & Scripting

| Command | Description |
| --- | --- |
| `calc <expression>` | Evaluate a mathematical expression. |
| `calc define <variable> <value>` | Define a calculator variable. |
| `calc undefine <variable>` | Remove a calculator variable. |
| `calc simplify <expression>` | Simplify a symbolic expression. |
| `js <code>` | Execute JavaScript code. |
| `py <code>` | Execute Python code. |

### Utilities & Extras

| Command | Description |
| --- | --- |
| `date` | Display the host's current date and time. |
| `network` | Display host network interfaces, addresses, and gateway information. |
| `say <text>` | Print text to the terminal. |
| `speak <text>` | Read text aloud using speech synthesis. |
| `play [song]` | Search for and play a song, or resume paused audio. |
| `pause` | Pause audio playback. |
| `stop` | Stop audio playback. |
| `owo <text>` | Convert text using OwOify. |
| `pepe` | Display ASCII art. |
| `heyrick` | Play a familiar song. :) |

Music playback uses an experimental YouTube search and audio download implementation. It requires an internet connection, and the older libraries may no longer work with YouTube's current service. Text-to-speech and network information depend on the host environment.

## 💾 Save Data

The virtual file system, command history, and aliases are serialized as JSON in `main.tsos`. TSOS attempts to load this file on startup and save after executing recognized commands. Use `save` to request a manual save.

The default save file locations are:

| Platform | Save file |
| --- | --- |
| Windows | `%APPDATA%\TSOS\saves\main.tsos` |
| macOS | `~/Library/Preferences/TSOS/saves/main.tsos` |
| Linux | `~/.local/share/TSOS/saves/main.tsos` |

The application uses `APPDATA` if set, otherwise it uses the platform-specific paths shown above.

The current implementation does not create the `TSOS/saves` directory automatically. Create it before saving, using your host system's terminal:

**Windows (PowerShell)**

```powershell
New-Item -ItemType Directory -Force -Path "$env:APPDATA\TSOS\saves"
```

**macOS**

```bash
mkdir -p ~/Library/Preferences/TSOS/saves
```

**Linux**

```bash
mkdir -p ~/.local/share/TSOS/saves
```

A backup of `main.tsos` preserves your saved virtual files, history, and aliases. To reset the system, close TSOS and move or rename that file before reopening the application. Calculator variables and the current directory are not included in the save file.

## 🛠️ Development

The React renderer handles terminal input and formatted output. Commands and virtual file system operations are implemented in TypeScript and exposed to the renderer through Electron's preload bridge.

```text
electron/
├── main.ts                 # Desktop window and IPC handlers
├── bridge.ts               # Renderer API
└── core/
    ├── Executables/        # Command definitions, aliases, and history
    ├── FileSystem/         # Virtual files and directory management
    ├── SaveSystem/         # JSON serialization and persistence
    └── TextComponent/      # Formatted terminal output types
src/
├── App.tsx                 # Terminal interface and input handling
├── components/             # Text rendering components
└── styles/                 # Terminal styling
```

Individual command implementations can be found in [`electron/core/Executables/commands/`](electron/core/Executables/commands). The [command manager](electron/core/Executables/executableManager.ts) registers and executes commands, each of which defines a name, usage, description, and execution handler.

### Building & Packaging

TSOS uses Electron Forge and Webpack for development and packaging.

| Command | Description |
| --- | --- |
| `npm start` | Start the application in development mode. |
| `npm run package` | Package the desktop application. |
| `npm run make` | Build platform-specific distributables. |

The Forge configuration includes Windows, macOS, and Linux makers. Packaging may require additional platform-specific tooling. This is an older personal project, so compatibility with current operating systems and tooling is not guaranteed.

## 📄 License

Developed by [TeakIvy](https://github.com/teakivy). The project is designated MIT in `package.json`.
