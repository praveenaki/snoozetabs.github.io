# Google Drive Sync (PRO)

Back up and sync your snoozes across devices using Google Drive.

## What Syncs

- All snoozes (sleeping and saved)
- Workspaces
- Settings

**Does not sync:**
- License key (stored separately)
- Local history

## Setting Up Sync

1. Go to **Settings**
2. Find the **Backup** section at the top
3. Click **"Connect Google Account"**
4. Sign in and grant permissions. The first sync runs right away

## How Sync Works

Click **"Sync now"** in Settings, or above your Saved and Sleeping lists. Sync does not run by itself, so click it after making changes you want backed up, and on each device you want to update.

Each sync combines what is on this device with what is in Google Drive. Items you added on any device are kept, and items you deleted are removed.

### Sync Status
You'll see when you last backed up and how many items are waiting. If a sync fails, you'll see "Last backup failed" with the reason, and nothing on your device is changed. If your Google sign-in expired, click **Reconnect**. See [Backup](backup.md).

## Multi-Device Setup

1. Install Snooze Tabs on all devices
2. Activate PRO license on each device
3. Connect same Google account on each
4. Click "Sync now" on each device

**Important:** Use the same Google account on all devices.

## Conflict Resolution

- **Items added or deleted on different devices:** all changes are combined.
- **The same item changed on two devices:** the version already in Google Drive is kept.
- **Settings:** if another device has synced since this one last did, its settings replace the ones here.

If you disconnect and reconnect Google Drive, items you deleted since your last sync may come back.

## Disconnecting

1. Go to **Settings**
2. Click **"Disconnect"**
3. Sync stops, local data remains

## Privacy

- Data stored in your personal Google Drive
- Only Snooze Tabs can access it
- Encrypted in transit
- You can delete the data anytime from Drive

## Troubleshooting

### Sync not working
1. Check internet connection
2. Verify Google account is connected
3. Click "Sync now" and read the error shown in the Backup section
4. Check Google Drive storage quota

### Data missing on new device
1. Ensure PRO is activated
2. Connect same Google account
3. Click "Sync now" on the old device, then on the new one

## Related

- [Workspaces](workspaces.md) - Organize synced snoozes (PRO)
- [Settings](settings.md) - Configure sync options
