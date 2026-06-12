# WHDLoad Auto-booting

The **WHDLoad Booter** allows you to launch WHDLoad-installed games directly from compressed archives without manually setting up AmigaOS or WHDLoad. Amiberry handles the configuration, installation, and startup automatically.

## Requirements

1.  **WHDLoad Booter Files**: Amiberry includes the necessary boot data in `whdboot/boot-data.zip`. Ensure the `whdboot` directory exists in your Amiberry installation (it is created automatically).
2.  **Kickstart ROMs**: WHDLoad requires specific kickstart copies to be available. Amiberry relies on standard Kickstarts (1.3, 3.1) in your configured `roms` path.
3.  **Game Archives**: RetroPlay `.lha` archives are the recommended standard and the most consistently supported launch format. Some GUI/IPC paths also accept `.lzh` and `.lzx` archives.

## Usage

### Method 1: GUI (Quickstart)
1.  Open the **Quickstart** panel.
2.  Locate the **WHDLoad auto-config** section.
3.  Click the button to select your `.lha` game file.
4.  Amiberry will auto-detect the game settings from its XML database.
5.  Click **Start**.

### Method 2: Command Line
You can launch a game directly from the terminal (useful for frontends like RetroPie/EmulationStation):

```bash
amiberry --autoload "/path/to/game.lha"
```

*Note: You can simply pass the filename without `--autoload` in newer versions:*
```bash
amiberry "/path/to/game.lha"
```

## Game Compatibility & Settings

Amiberry uses an XML database (`whdload_db.xml`) to look up the best settings for each game (Chipset, CPU, Memory).
*   **Update XML**: You can update this database from the **Paths** panel -> **Update WHDBooter files**.

### Customizing Settings
If you need to override the default settings for a specific game:
1.  Load the game via the GUI or command line.
2.  Open the Amiberry GUI (F12).
3.  Go to the **Configurations** panel.
4.  Make your changes (e.g., change controls, CPU speed).
5.  Click **Save**.
    *   This creates a `.uae` file with the same name as the game (e.g., `GameName.uae`).
    *   Next time you load `GameName.lha`, Amiberry will automatically load `GameName.uae` instead of the database defaults.
