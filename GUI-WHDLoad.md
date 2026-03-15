# WHDLoad Panel

![PanelWHDLoad](https://github.com/BlitterStudio/amiberry/assets/3877365/ecbf47b1-94ec-488a-b762-c0303f123c06)

This panel contains the various options regarding Amiberry's support for WHDLoad titles.

## Prerequisites

- WHDLoad `.lha` archives
- A populated WHDLoad database (`whdload_db.xml`), used for auto-detection

See also: [WHDLoad Auto-booting](WHDLoad-Auto-booting) and [WHDLoad DB Structure](Structure-of-the-whdload_db.xml-file).
See also: [WHDLoad Workflow](WHDLoad-Workflow).

You can select to load an `.lha` archive here, and if recognized in the XML database, Amiberry will automatically populate the fields with the information detected. Additionally, Amiberry will automatically change emulation settings, according to those specified in the XML for this title, in order to maximize compatibility.

Most of the fields here are read-only, but with a few exceptions.

## Auto-detected fields

- Game Name: The title detected for the selected `.lha` archive, as found in the XML.

- UUID: The unique identifier for this title.

- Slave Default: The default `.slave` file to use, for this title.

- Slave Libraries: This checkbox controls if Slave libraries are used.

- Slaves: The available slaves for this title will be listed here. In most cases there will only be one option, but some games might have more.

- Slave data path: if specified, the `data` path for this title.

- Custom: you can specify a custom field option here (not the same as the Custom Fields 1-5, see below).

## Custom fields

- Custom Fields: This button allows you to edit the Custom Fields 1-5 that can be included with each slave. A new window will open up, containing the defined fields in the slave itself, and their types.

![image](https://github.com/BlitterStudio/amiberry/assets/3877365/32c341cb-8595-4cb2-9112-1f326157f60e)

## Global options

- Global options: Here you can configure the global options that the WHDBooter will use. As implied, these will apply to all WHDLoad titles, not just the selected one.

**Note:** You must load the same WHDLoad `.lha` file to change/edit Custom/Global settings when an associated `.uae` config is being used. You cannot change these settings by loading the `.uae` file alone. Load the `.lha` first, make your changes, then save to the associated `.uae` config file (which will be auto-selected if it exists).
