# Savestates Panel

![Savestates](images/panel_savestates.png)

The Savestates panel lets you save and restore the complete state of the emulated Amiga at any point during emulation. Up to 15 numbered slots are available, each storing a full snapshot including a screenshot preview.

## Slot Selection

### Slot (0-14)
* Radio buttons numbered 0 through 14 select the active slot
* Selecting a slot loads its screenshot preview into the preview area on the right
* The filename and timestamp of the savestate in the selected slot are shown below the preview

## State Screenshot

* Displays a thumbnail screenshot captured at the time the state was saved
* Shows "(Preview)" placeholder text when the selected slot is empty or no state has been saved yet

## Slot Actions

### Load from Slot
* Restores the emulated Amiga to the state saved in the currently selected slot
* Requires emulation to be running; shows an alert if no state file exists or emulation has not started

### Save to Slot
* Saves the current emulation state into the selected slot and captures a screenshot thumbnail
* Requires emulation to be running

### Delete
* Deletes the savestate file and its associated screenshot from the selected slot
* A confirmation dialog is shown before deletion

## File Actions

### Load state...
* Opens a file browser to load a savestate file from any location on disk

### Save state...
* Opens a file browser to save the current emulation state to a custom location on disk
* Requires emulation to be running
