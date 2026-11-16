# Backing Up and Restoring Character Profiles

MobileUO allows you to export your character profiles to a `.zip` file and import them later. This is useful when reinstalling MobileUO, switching to a new device, or simply backing up your settings.

Character profile backups preserve your UI configuration, macros, and other in-game settings.

**Important:** Character profiles are exported one shard at a time. If you play on multiple shards, you must export each shard separately.

## Exporting Character Profiles

1. Click **Edit** next to the shard whose character profiles you want to export.

   <a href="https://github.com/user-attachments/assets/d21ba939-439a-4153-9a71-f929a42a6b76">
     <img width="798" height="366" alt="image" src="https://github.com/user-attachments/assets/d21ba939-439a-4153-9a71-f929a42a6b76" />
   </a>

2. In the bottom-left corner, click **Export Character Profiles**.

   <a href="https://github.com/user-attachments/assets/4959bebe-9b4f-4a6c-a508-512b24f12718">
     <img width="798" height="366" alt="image" src="https://github.com/user-attachments/assets/4959bebe-9b4f-4a6c-a508-512b24f12718" />
   </a>

3. Choose where to save your `.zip` file. By default, the filename includes the current date, time, and shard name (e.g., `2026-11-04-16-55-19-Memento.zip`). You can rename the file if desired.
4. Click **Save** to export the character profiles to your device.

Your character profiles are now backed up! Keep the `.zip` file somewhere safe so you can restore your profiles later.

### ZIP File Structure

The exported `.zip` file contains the following folders and files:

- `Client/` - User markers, journal logs, map icons, and other client data.
- `Data/` - XML files used by the assistant.
- `Profiles/` - Character-specific settings, organized by account, shard and character.
- `assistant.xml` - Assistant configuration and settings.

Character profiles are stored using the following directory structure:

`Profiles/{account name}/{shard name}/{character name}/`

For example:

`Profiles/mandlar/Memento/Tanis IV/`

## Importing Character Profiles

**Warning:** Importing character profiles will overwrite existing files. If you want to preserve your current settings, export your existing character profiles before importing another backup.

1. Click **Edit** next to the shard whose character profiles you want to import.

   <a href="https://github.com/user-attachments/assets/d21ba939-439a-4153-9a71-f929a42a6b76">
     <img width="798" height="366" alt="image" src="https://github.com/user-attachments/assets/d21ba939-439a-4153-9a71-f929a42a6b76" />
   </a>

2. In the bottom-left corner, click **Import Character Profiles**.

   <a href="https://github.com/user-attachments/assets/3c2b01e4-7343-4c43-96a7-433e6190263d">
     <img width="798" height="366" alt="image" src="https://github.com/user-attachments/assets/3c2b01e4-7343-4c43-96a7-433e6190263d" />
   </a>

3. Select a previously exported `.zip` file from your device.
4. Once the import is complete, the button will display **Successfully imported!**

Your character profiles have now been restored.

**Important:** The imported `.zip` file should belong to the same shard you are importing into. See the advanced instructions below if you want to transfer profiles between different shards or characters.

## Advanced: Moving or Copying Character Profiles

Although MobileUO exports and imports profiles on a per-shard basis, you can manually modify the contents of an exported `.zip` file to transfer profiles between shards or copy settings between characters.

### Moving a Profile to Another Shard

To move a character profile from one shard to another, you must update the shard name in the profile's directory path inside the `.zip` file.

For example, to move the character **Mandlar** from **Memento** to **UOAlive**, change:

- **Original:** `Profiles/mandlar/Memento/Mandlar/`
- **New:** `Profiles/mandlar/UOAlive/Mandlar/`

You can then import the modified `.zip` file into the destination shard.

### Copying a Profile to Another Character

You can also copy a character's settings to another character on the same shard.

For example, to copy the settings from **Mandlar** to **Tanis IV**, change:

- **Original:** `Profiles/mandlar/Memento/Mandlar/`
- **New:** `Profiles/mandlar/Memento/Tanis IV/`

This allows you to reuse an existing character's UI layout, macros, and other settings without configuring everything again.

**Tip:** Keep a copy of your original `.zip` file before manually modifying its contents.