# Upgrading to MobileUO 1.1.0 or Later (Android)

Starting with **MobileUO 1.1.0**, the Android APKs are signed with a new keystore. Because the signing key has changed, **you must uninstall your existing MobileUO 1.0.x installation before installing version 1.1.0 or later**.

Uninstalling MobileUO removes its existing app data, including your shard configurations and character profiles. Follow the steps below to back up your profiles and restore them after reinstalling.

**Important:** Do not uninstall MobileUO until you have exported and safely saved your character profiles for **every shard you play**.

## Before You Begin

- **Use a strong Wi-Fi connection.** You will need to download the game files again for each shard after reinstalling MobileUO.
- **Save your profile backups somewhere safe.** Make sure the exported `.zip` files are stored somewhere they will remain accessible after MobileUO is uninstalled, such as your device's Downloads folder.
- **Record any custom shard settings.** You will need to manually recreate your shard configurations after reinstalling.

## Step 1: Back Up Your Character Profiles

You must export character profiles separately for **each shard** you want to migrate.

1. Open MobileUO and click **Edit** next to the shard you want to back up.
2. If you are using a **custom shard**, make note of its configuration details, including:
   - Shard name
   - Login server
   - Download path
   - Client version number
3. Click **Export Character Profiles** and save the `.zip` file to your device. For detailed instructions, see [Exporting Character Profiles](https://github.com/MobileUO/MobileUO/wiki/How-to-Export-and-Import-Character-Profiles#exporting-character-profiles).
4. Repeat these steps for **every shard** you want to migrate.

**Note:** Profile backups are created one shard at a time, but each backup includes the profiles for **all accounts and characters** on that shard.

Before continuing, confirm that you can find your saved `.zip` files outside MobileUO.

## Step 2: Uninstall MobileUO 1.0.x

**Warning:** Uninstalling MobileUO removes its existing app data. Make sure your profile backups are saved and accessible **before proceeding**.

Once you have backed up all your character profiles and recorded your custom shard settings, uninstall your existing **MobileUO 1.0.x** installation from your Android device.

## Step 3: Install MobileUO 1.1.0 or Later

1. Install **MobileUO 1.1.0 or a newer version** on your Android device. You can find the latest version in [GitHub releases here](https://github.com/MobileUO/MobileUO/releases).
2. Launch MobileUO.

You are now ready to recreate your shard configurations and restore your profiles.

## Step 4: Re-Add Your Shards

Your previous shard configurations will not be retained after uninstalling MobileUO, so you must add them again.

### Supported Shards

If you previously played on a supported shard, select it from the list of available shards and add it again.

### Custom Shards

If you previously used a custom shard:

1. Click **Create Custom Shard**.
2. Re-enter the shard information you recorded before uninstalling, including its login server, download path, and client version number.
3. Save the shard configuration.

Repeat this process for each shard you want to restore.

## Step 5: Import Your Character Profiles

After re-adding a shard, you can restore its character profiles from the backup you created earlier.

1. Click **Edit** next to the newly added shard.
2. Click **Import Character Profiles**.
3. Select the `.zip` file you exported for that shard before uninstalling MobileUO.
4. Wait for the import to complete. The button will display **Successfully imported!** when finished.
5. Repeat these steps for every shard you backed up.

**Important:** Make sure you import the **correct `.zip` file into the matching shard**. The exported filename includes the shard name to help you identify the correct backup.

For more information about importing profiles, see [Importing Character Profiles](https://github.com/MobileUO/MobileUO/wiki/How-to-Export-and-Import-Character-Profiles#importing-character-profiles).

## Step 6: Launch Your Shards

Once you have restored your character profiles:

1. Launch the shard you want to play.
2. Allow MobileUO to download the shard's game files again.
3. Once the download is complete, log in and confirm that your character profiles and settings have been restored.
4. Repeat for any additional shards.

Your migration to **MobileUO 1.1.0 or later** is now complete!
