# Configurations Panel

![PanelConfigurations](https://github.com/BlitterStudio/amiberry/assets/3877365/49b9185a-0720-410a-81a6-5799a74421d0)

This panel manages your Amiberry configuration files (`.uae`). A configuration stores all your settings (CPU, Chipset, RAM, Drives, Controls).

## Config List
*   **Name**: Displays the list of saved configurations found in the `conf/` directory.
*   **Description**: A short description of the selected configuration (if available).

## Actions
*   **Load**: Loads the selected configuration.
*   **Save**: Saves the current settings to the selected filename.
    *   *Note*: If you type a new name, it will create a new file.
*   **Delete**: Deletes the selected configuration file.

## Special Configs
*   `default.uae`: If present, this config is automatically loaded when Amiberry starts (if no other arguments are provided).
*   `amiberry.conf`: Global default settings (see [[Amiberry.conf options]]).