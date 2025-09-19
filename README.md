# Lump

Lump is a universal Node.js CLI tool that scans a directory, gathers each file, and bundles them into a single Markdown file.  
The output is designed to be easy to read, with each filename listed in a table of contents (linking to the section) and a small `(go to file)` link pointing back to the actual source file.

---

## Features

- Collects every file in a directory into one Markdown file.
- Saves the result **in the target directory** with an **uppercased filename** like `LUMP_<DIRNAME>.MD`.
- Automatically generates a **Table of Contents** with:
  - clickable file names → jump to the section in-page
  - `(go to file)` links → open the real file path
- Ignores common heavy directories like `node_modules`, `.git`, `dist`, `build`.
- Supports recursive mode to include subdirectories.
- Works as a standalone CLI (`lump`) once installed.

---

## Installation

Clone or download this repo, then install globally:

```bash
npm install -g .
