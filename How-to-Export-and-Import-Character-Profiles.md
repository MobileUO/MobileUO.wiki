When you are re-installing MobileUO or moving to a new device, you can export your characters' profiles into a .zip file and re-import them again later with the same .zip file. You can only export your character profiles one shard at a time, so be sure to back up each one individually that you want to keep.

Exporting character profiles lets you backup and restore your UI, including macros and in-game settings.

## Exporting Character Profiles

1. To export a character profile, click "Edit" next to the shard you wish to export for
2. In the bottom left corner, click "Export Character Profiles"
3. You will then be prompted where to save your .zip file that has all character profiles for this shard. By default, the file will be named with the current date and time and shard name (e.g. "2026-11-04-16-55-19-Memento.zip"), but feel free to name the .zip file anything you wish. Click save to save the .zip file on to your device.
4. Your character profiles are now saved in the zip! Save this zip file for later when you need to restore your character profiles.

The structure of the .zip file will look like this:

* .zip Root
  * Client/
    * This folder has user markers, journal logs, map icons, etc.
  * Data/
    * XML files used by the assistant
  * Profiles/
    * Has your character profile settings, formatted like `Profiles/{account name}/{shard name}/{character name}/`
  * assistant.xml
    * Assistant settings

## Importing Character Profiles

1. To import a character profile, click "Edit" next to the shard you wish to export for
2. In the bottom left corner, click "Import Character Profiles"
3. You will then be prompted to select your .zip to load. Select a .zip file you created previously by exporting.
4. The import button will say "Successfully imported!" after selecting a zip file

Note that it is expected that the zip file was exported for the same shard that you are importing for. If you are trying to move character profiles from one shard to another, then you will at a minimum need to rename the profiles path inside of the zip file `Profiles/{account name}/{shard name}/{character name}/` to reflect for the new shard name, e.g. `Profiles/mandlar/Memento/Mandlar/` to `Profiles/mandlar/UOAlive/Mandlar/`

Or you could use this method to copy one profile of one character to another on the same shard, e.g. `Profiles/mandlar/Memento/Mandlar/` to `Profiles/mandlar/Memento/Tanis IV/`