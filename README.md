# ThemeStage

Total Commander file system plugin that applies Windows Terminal color schemes to Total Commander's file panels, with matching file-type colors, live switching and a color editor for Lister.

Version 1.8.1 · 32 and 64 bit · MIT License

## Requirements

- Total Commander 32 or 64 bit; live switching needs Total Commander 10.50 or newer (older versions restart TC instead)
- Windows 7 or newer

## Installation

Open `ThemeStage-1.8.1.zip` in Total Commander and confirm the installation. ThemeStage appears in the Network Neighborhood (`\\\`) as `\\themestage\`.

The companion color editor comes as `ThemeLister.zip` inside the package. Open it in Total Commander as well to install it as a Lister plugin.

## First start

Nothing to configure. When `\\themestage\` is opened for the first time, ThemeStage

- creates `ThemeStage.ini` and its subfolders next to the plugin,
- backs up `wincmd.ini` to `backup\wincmd.ini.bak-themgr`,
- moves TC's color section out of `wincmd.ini` into `colors\color.ini`, using TC's own `RedirectSection=`. This lets ThemeStage write colors without touching the rest of the configuration.

TC's own folder stays free of ThemeStage files.

## Getting themes

ThemeStage reads color schemes in the **Windows Terminal format** (`.json`). A large free collection: **https://isherlock.github.io/terminal-themes/**

Put any number of `.json` files into the `themes\` folder next to `ThemeStage.wfx64` and reopen `\\themestage\`. Each theme appears as an entry with a preview icon; the thumbnail view (<kbd>Ctrl+Shift+F1</kbd>) shows larger previews of the main colors. The package includes 46 themes to start with.

## Keys

| Key | Action |
|---|---|
| <kbd>Enter</kbd> | Apply the theme |
| <kbd>Alt+Enter</kbd> | Details window: all colors with contrast ratings and the active settings |
| <kbd>F3</kbd> / <kbd>Ctrl+Q</kbd> | Color editor (needs ThemeLister) |
| <kbd>Enter</kbd> on `! Reset` | Undo everything ThemeStage changed |

## Applying a theme

On <kbd>Enter</kbd> ThemeStage

- writes background, text, cursor and selection colors into TC's color file,
- spreads the 16 terminal colors over 16 file categories (source code, documents, images, videos, archives, system files, …),
- checks contrast and brightens or darkens file colors that would be hard to read on the new background,
- tells TC to reload its colors (`cm_SwitchColorsByFileType`); no restart on TC 10.50+.

### Telling which theme is active

| Indicator | Setting |
|---|---|
| Green check mark on the theme's icon | `ActiveBadge=1` |
| Short notice in the corner of the TC window | `ShowToast=1` |
| Theme name at the end of the window title | `ShowThemeInTitle=1` |
| Green **ACTIVE** badge in <kbd>Alt+Enter</kbd> | always |

### Dark mode

ThemeStage follows TC's dark mode setting and writes to `[ColorsDark]` instead of `[Colors]` when TC is dark: with "always enabled", and with "like apps" when Windows uses the dark app mode. Any theme, light or dark, can be used for the file list either way.

## Columns

In the detailed view (<kbd>Ctrl+F2</kbd>) ThemeStage shows its own columns:

| Column | Shows | Example |
|---|---|---|
| Modified | what was changed on this theme | `colors, brightness` |
| Modified on | when its colors were last saved in Lister | 08.12.2026 15:03 |
| Type | light or dark | Dark |
| Contrast | readability of text on the background | AAA 12.6:1 |

**Modified** recognizes colors saved in Lister (`.json.bak-themelister` exists), adjusted brightness and custom extension lists. A `.json` edited by hand in a text editor leaves no trace and is not detected.

**Contrast** runs from 1:1 (invisible) to 21:1 (black on white). `AAA` from 7:1 is comfortable even for long lists, `AA` from 4.5:1 is easy to read, `AA Large` from 3:1 only suits large text, below that it says `Fail`. The column sorts by the number.

## Color editor (ThemeLister)

Select a theme and press <kbd>F3</kbd> or <kbd>Ctrl+Q</kbd>:

- Click one of the 21 color rows to change it with the Windows color picker. Each row shows which file category the color paints.
- <kbd>Ctrl+S</kbd> saves into the theme's `.json`. The first save creates a one-time backup `<theme>.json.bak-themelister`.
- After saving the active theme, select it once more in `\\themestage\` to apply it.
- **Edit file extensions ›** opens the extension lists of this theme (see below).
- **Alternate rows: Off · 1 · 2 · 3** switches automatic alternating row colors (see below).

## Alternating row colors

TC can paint every second row in a different background (`BackColor2`). Two ways:

- **Automatic:** `AlternateRows=1` to `3` (or the switch in Lister) derives the second row from the theme's background, 1 to 3 steps lighter on dark themes, darker on light ones. Only the brightness changes, the hue stays the same. Default `0` keeps every row the same.
- **By hand, per theme:** the "Background 2" row in Lister. A color set there is stored as `BackColor2` in the `.json` and always wins.

`SecondBackground=0` switches both off. Select the theme again after changing either.

## Extension lists per theme

Which extensions belong to which of the 16 categories comes preset and can be changed per theme in Lister under **Edit file extensions ›**. The editor looks like an ini file:

```
SourceCode=*.cpp;*.h;*.py;*.cs;*.js;*.ts;*.go;*.rs;
    *.java;*.rb;*.php
TextDocuments=*.txt;*.md;*.nfo;*.rtf
```

| Key | Action |
|---|---|
| <kbd>Tab</kbd> / <kbd>Shift+Tab</kbd> | Select next / previous extension |
| <kbd>Ctrl+S</kbd> | Save and go back to the colors |
| <kbd>Esc</kbd> | Discard |

Indented lines continue the line above. Deleting a line leaves the category unchanged; to empty one, leave the text after `=` blank. `cpp` becomes `*.cpp`; own patterns such as `driv*.` are kept as written. Stored in `themes\active\<theme>.active.ini`, section `[ExtensionCategories]`.

## Brightness per theme

`themes\active\<theme>.active.ini`:

```ini
[ThemMgr]
FontBrightness=0        ; -3 to +3
BackgroundBrightness=0  ; -3 to +3
```

## Undo everything: `! Reset`

The fixed entry `! Reset` at the top of the panel restores the colors from `backup\wincmd.ini.bak-themgr`, removes the color redirect and the title text, and clears `ActiveTheme=`. It always restarts TC, because TC only notices a removed redirect at startup. Brightness values and extension lists in the `.active.ini` files are kept.

## Settings (`ThemeStage.ini`)

```ini
[ThemMgr]
AutoColorFilters=1          ; 1 = generate file-type colors, 0 = keep your own per theme
AutoRestartForTitle=0       ; 1 = restart TC on every change (TC before 10.50)
ColorFilterReloadMethod=1   ; live reload path, normally untouched
ColorIniPathOverride=       ; optional fixed path to the color file
ShowThemeInTitle=1          ; theme name in the window title
ShowToast=1                 ; notice after a change
ActiveBadge=1               ; check mark on the active theme
SecondBackground=1          ; 0 = no second row color anywhere
AlternateRows=0             ; 1-3 = automatic second row color
DebugLogging=1              ; ThemeStage_debug.log
```

`ThemeStage_example.ini` in the package explains every key.

## Files

| Path (next to the plugin) | Content |
|---|---|
| `ThemeStage.ini` | Settings |
| `themes\` | Themes (`.json`) |
| `themes\active\` | Per-theme settings and preview icons |
| `colors\` | `color.ini`, `color_dark.ini`, the files TC is redirected to |
| `backup\` | Backups for `! Reset` |

Updating from 1.6 or older: existing backups are moved into `backup\` (not created anew, so the original stays), and the color files move into `colors\` on the next theme change with one TC restart. Color files that were redirected before ThemeStage was installed are left alone.

## Other plugins and several TC windows

File-type color filters from other tools (e.g. the Autorun plugin) are recognized and kept in place. Autorun scripts that rebuild the window title via `TC_Title` get the theme name too.

All TC windows share one color file. Each window shows the theme it selected last until its next change or restart.

## Building

MinGW-w64 (C++17). `build_release_themestage.bat` and `build_release_themelister.bat` build both bitnesses; `build_debug_*.bat` build debug versions. Sources in `src\`, MinGW paths at the top of each file. No external libraries; Windows interfaces only (`kernel32`, `user32`, `gdi32`, `advapi32`, `comdlg32` for the color picker).

## License

MIT · Native2904
