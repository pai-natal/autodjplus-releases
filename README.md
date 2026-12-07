# autodjplus-releases
Auto DJ+ for MusicBee – Official downloads, documentation and support.

# Installing Auto DJ+ for MusicBee

## Requirements

- MusicBee 3.7 for Windows (tested version).
- .NET Framework 4.8 or 4.8.1 (already included in recent versions of Windows 10 and Windows 11).

## First installation

1. Go to the [Releases page](https://github.com/ivanfclemente/autodjplus-releases/releases) and download the Auto DJ+ ZIP file listed under **Assets**. Do not download the automatically generated **Source code** archives.
2. Extract the ZIP file to a temporary folder.
3. Close MusicBee completely.
4. Copy `mb_AutoDjPlus.dll` into the `Plugins` folder in your MusicBee installation directory:

   - Standard installation: `C:\Program Files (x86)\MusicBee\Plugins\` (or the equivalent folder in your chosen installation directory).
   - Portable installation: the `Plugins` folder next to `MusicBee.exe`.

5. Start MusicBee.
6. Create a new tab dedicated to Auto DJ+ (recommended).
7. Open **Preferences > Layout > Arrange Panels**.
8. Find **AutoDJ Plus** in the available panels and drag it into the **Main Panel**.
9. Auto DJ+ is designed to occupy the Main Panel on its own, with no other elements apart from the mandatory **Files** element. Remove any other elements from the Main Panel and apply the layout changes.

Auto DJ+ should now appear in MusicBee.

## Updating Auto DJ+

1. Download and extract the new release ZIP.
2. Close MusicBee completely.
3. Replace the existing `mb_AutoDjPlus.dll` in the same `Plugins` folder used for the original installation. Replace any additional release files if instructed.
4. Restart MusicBee.

Your filters, radios and other plugin settings are stored separately from the DLL. There is no need to delete them when updating. To be safe, keep a backup of the `AutoDjPlus` data folder in MusicBee's persistent storage directory, particularly before installing a beta or major update. Close MusicBee before making or restoring a backup.

## Troubleshooting

### AutoDJ Plus is missing from Arrange Panels

- Check that you extracted the ZIP and copied the DLL itself, not the ZIP, to the correct `Plugins` folder.
- Restart MusicBee completely.
- Check that the required .NET Framework runtime is installed.
- Verify that there are no duplicate copies of the plugin.

### The old version is still running after an update

Close MusicBee and check that `mb_AutoDjPlus.dll` in the installation directory’s `Plugins` folder has been replaced by the new version. Make sure no older duplicate is being loaded, then reopen MusicBee.

### Radios are still loading

Initial preparation times depend on library size, the number and complexity of radios and the computer's performance. Wait for preparation to complete. If the process does not finish or a radio remains unavailable, report the issue with your system and library details.

## Uninstalling

1. Remove the AutoDJ Plus panel from your MusicBee layout, if desired.
2. Close MusicBee completely.
3. Remove `mb_AutoDjPlus.dll` from the folder where it was installed.
4. Restart MusicBee.

Keep the `AutoDjPlus` data folder if you might reinstall the plugin later. Deleting that folder is optional and removes your saved plugin configuration and data; make a backup first.

## Reporting an issue

Please include:

- Auto DJ+ release version and MusicBee version.
- Windows version and whether MusicBee is installed or portable.
- Approximate number of music files and, if relevant, configured radios.
- A description of the problem, steps to reproduce it and relevant screenshots or error messages.

