# TextToFlatMesh
Text to Flat Mesh is a Blender add-on that turns typed text into flat mesh geometry — letters with no thickness, no bevels and no modifiers.
English
Pick one of ten common system fonts (or Blender's built-in Bfont), type your text and click a button; the mesh appears at the 3D cursor, ready to edit or export. An optional low-poly mode simplifies every letter to a target face count (20 by default) while keeping round letters symmetric and corners sharp. It works in Blender 4.0 and newer, installs from a single ZIP file, and lives in the 3D View sidebar under the Text tab.
Русский
Text to Flat Mesh — аддон для Blender, который превращает введённый текст в плоскую сетку: буквы без толщины, фасок и модификаторов. Достаточно выбрать один из десяти распространённых системных шрифтов (или встроенный Bfont), написать текст и нажать кнопку — меш появится в точке 3D-курсора, готовый к правке или экспорту. Дополнительный режим «лоу-поли» упрощает каждую букву до заданного числа граней (по умолчанию 20), сохраняя симметрию округлых букв и углы. Аддон работает в Blender 4.0 и новее, ставится из одного ZIP-файла и находится в боковой панели 3D-вью на вкладке Text.
# Text to Flat Mesh — Blender add-on

Type text in the 3D View sidebar and get **flat mesh letters**: no thickness, no bevels, no modifiers. Optional **low-poly mode** simplifies every letter to a target face count.

## Requirements

- Blender **4.0 or newer** (tested on 5.3)
- Windows, macOS or Linux

## Installation

1. Open Blender: **Edit → Preferences → Add-ons**.
2. Click **Install…** (Blender 4.2+) or **Install from Disk…**.
3. Pick **`text_to_flat_mesh.zip`**.
4. Find **Text to Flat Mesh** in the list and tick the checkbox.

## Where it is

3D Viewport → press **N** → tab **Text**.

## Usage

1. Type your text in the field.
2. Choose a font (10 common system fonts + Blender's built-in *Bfont*).
3. Set the size.
4. Optional: enable **Low-poly letters** and set **Faces per letter**.
5. Click **Create flat mesh**.

The result is a single mesh object placed at the 3D cursor: flat faces only, no materials, no UVs, no modifiers.

## Fonts

The add-on loads the font file from the system font folder:

- **Windows** — `C:\Windows\Fonts`
- **macOS** — `/System/Library/Fonts/Supplemental`, `/Library/Fonts`
- **Linux** — `/usr/share/fonts/truetype/msttcorefonts`

If a font is not found, the add-on falls back to *Bfont* and shows a warning.

## Low-poly mode

Each letter is processed separately:

- smooth contours (O, o, e, c) are resampled evenly and stay symmetric;
- contours with corners (B, E, S, R) are simplified with the Douglas–Peucker algorithm so corners are preserved;
- the face budget is per letter (default 20, range 6–200).

Example (Arial): `O` goes from 160 faces to 20, `8` from 266 to 18.

## Uninstall

Preferences → Add-ons → disable the checkbox, then remove the add-on from the list.

---

Version 1.2.0 · Free to use and share.
