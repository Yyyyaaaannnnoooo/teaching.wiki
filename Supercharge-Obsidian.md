Here is your guide with Windows variants woven in. I've kept your structure and wording intact, and added Windows instructions inline where a terminal command is needed, plus a note where the path style changes.

---

### Complete Installation and Configuration Guide

#### Step 1: Install Pandoc (macOS / Windows)

Pandoc is the engine that does all the conversion work, so it must be installed first.

**macOS**

1. Open **Terminal**.
2. Install via Homebrew:
   ```bash
   brew install pandoc
   ```
   or download from https://github.com/jgm/pandoc/releases/tag/3.13
3. Verify the installation:
   ```bash
   pandoc --version
   ```
4. Note the actual binary path:
   ```bash
   which pandoc
   ```

**Windows**

1. Open **PowerShell** (or Command Prompt).
2. Install using one of the following:
   - **winget**:
     ```powershell
     winget install --source winget --exact --id JohnMacFarlane.Pandoc
     ```
   - **Chocolatey** (admin PowerShell):
     ```powershell
     choco install pandoc
     ```
   - Or download the `.msi` installer from https://github.com/jgm/pandoc/releases/tag/3.13 and run it.
3. Verify the installation (open a **new** terminal window first):
   ```cmd
   pandoc --version
   ```
4. Note the actual binary path:
   ```cmd
   where pandoc
   ```
   (PowerShell: `Get-Command pandoc`). This will be something like `C:\Program Files\Pandoc\pandoc.exe`.

#### Step 2: Install the Zotero Plugin (Better BibTeX)

This is the foundation for ensuring your `.bib` file can update automatically.

1. **Download the plugin**: Go to the [Better BibTeX Releases page](https://github.com/retorquere/zotero-better-bibtex/releases) on GitHub and download the latest `.xpi` file.
2. **Install in Zotero**: Open Zotero, click on the menu bar `Tools` > `Add-ons`, click the gear icon in the upper right corner, select `Install Add-on From File...`, and choose the `.xpi` file you just downloaded.
3. **Restart Zotero**

#### Step 3: Export the `.bib` File (and Set Up Automatic Updates)

1. **Select the library**: In the left panel of Zotero, right-click the collection you want to export.
2. **Export**: Select `Export Library...` (or Export Collection...).
3. **Key settings**: Set the **Format** to **Better BibTeX**.
4. **Enable updates**: Be sure to check **"Keep updated"**.
5. **Save**: Choose a location for the file, save it, and note the full path (e.g., `/path/to/your/library.bib` on macOS, or `C:\path\to\your\library.bib` on Windows).

#### Step 4: Download the `.csl` Style File

1. **Visit the official repository**: `https://github.com/citation-style-language/styles`.
2. **Search for the style**: Press `t` to activate GitHub's file search, then type `apa-6th-edition.csl`.
3. **Download the original file**: Click the file, then click the **"Raw"** button in the upper right corner. Right-click to save it to a directory of your choice (e.g., `/path/to/your/styles/apa-6th-edition.csl` on macOS, or `C:\path\to\your\styles\apa-6th-edition.csl` on Windows).

#### Step 5: Install ZotLit in Obsidian

ZotLit is a desktop-only plugin that connects Obsidian to your Zotero library.

1. **Check your Obsidian installer version**: ZotLit requires Obsidian 1.13.4 or newer, and the **installer** version must also be 1.13.4 or newer. Check via `Settings > About`. If your installer is older, download Obsidian from the official site and run it over your current installation (nothing is deleted).
2. **Install the plugin**: Open Obsidian settings, go to **Community plugins**, turn off Restricted mode, search for **`ZotLit`**, then click **Install** and **Enable**.

#### Step 6: Install the ZotLit Companion in Zotero

The ZotLit Companion is the Zotero add-on that allows ZotLit to keep recent Zotero changes available and adds ZotLit actions to Zotero's menus.

1. **Download the `.xpi` file**: Go to the [ZotLit releases page](https://zotlit.aidenlx.site/docs/install-companion) and download the file.
2. **Install in Zotero**: In Zotero, open `Tools > Add-ons`. Click the gear menu, select **Install Add-on From File...**, choose the `.xpi` file you downloaded, and confirm.
3. **Confirm**: A ZotLit pane should appear in Zotero's settings, and ZotLit in Obsidian should automatically detect the Companion installation.

> **Windows note**: On Windows, the filesystem does not support Copy-on-Write, so ZotLit can only read Zotero's main database and recent changes may not sync promptly. Installing the ZotLit Companion (as in this step) is especially recommended on Windows so Zotero writes changes to the main database in time.

#### Step 7: Install Enhancing Export in Obsidian

1. **Install the plugin**: In Obsidian settings, go to Community plugins, search for and install **`obsidian-enhancing-export`**.
2. **Enable it**: Toggle the plugin on after installation.

#### Step 8: Configure Enhancing Export

1. **Open settings**: Find the Enhancing Export options in Obsidian settings.
2. **Set the Pandoc path**: Fill in the path you got from Step 1 (`which pandoc` on macOS, `where pandoc` on Windows).
3. **Add a custom template**: Click "Add", select the **`Custom`** template, or modify the Word/docx template.
4. **Fill in the "Extra arguments"** (replace placeholder paths with your own):

   **macOS**:
   ```
   --citeproc --bibliography=/path/to/your/library.bib --csl=/path/to/your/styles/apa-6th-edition.csl
   ```

   **Windows**:
   ```
   --citeproc --bibliography=C:\path\to\your\library.bib --csl=C:\path\to\your\styles\apa-6th-edition.csl
   ```
   If a path contains spaces, wrap only that path in double quotes, e.g. `--bibliography="C:\My Files\library.bib"`.

#### Step 9: Test Export

1. **Write a citation**: In an Obsidian note, use standard Pandoc syntax to cite, e.g., `This is a test [@yourCiteKey]`.
2. **Execute export**: Press `Cmd+P` (macOS) or `Ctrl+P` (Windows), search for and run `Enhancing Export: Export to...`, select your configured template, and confirm the output location.

If everything goes smoothly, the generated docx file should contain correctly formatted citations and a reference list at the end.