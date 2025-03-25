# Backup Rotation

## Overview
The backup rotation feature in LibreELEC Backupper helps manage your backup files by automatically deleting older backups while keeping a specified number of backups. This feature helps prevent your storage from filling up with old backup files.

## Important Warning
**When you enable backup rotation, the addon will delete ALL zip files in your backup folder that exceed your specified backup limit.** This means:
- Only the specified number of backups will be kept
- Any other .zip files in the backup folder will be deleted
- This applies to both local and remote storage locations

## How It Works

1. **Setting the Limit**
   - You specify how many backups to keep (between 5-50)
   - This number becomes your maximum backup limit
   - Any backups beyond this limit will be automatically deleted

2. **Rotation Strategies**
   - **Keep Newest**: Retains only the most recent backups, deleting the oldest ones
     - Example: If you set 5 backups, only the 5 newest backups are kept
   - **Keep Oldest**: Retains only the oldest backups, deleting newer ones
     - Example: If you set 5 backups, the first 5 backups created are kept
   - **Keep Both Ends**: Keeps both oldest and newest backups
     - Example: If you set 6 backups, keeps the 3 oldest and 3 newest backups

3. **Deletion Process**
   - When a new backup is created, the system:
     1. Scans the backup folder for all .zip files
     2. Sorts them by date
     3. Applies your chosen rotation strategy
     4. Deletes excess backups immediately

## Safety Features

1. **Warning Dialog**
   - When enabling backup rotation, a warning dialog appears
   - This prevents accidental enabling of the feature
   - You must confirm your choice to proceed

2. **Notifications**
   - The addon notifies you when backups are deleted
   - Shows how many backups were deleted
   - Displays how many backups are being kept

## Best Practices

1. **Before Enabling**
   - Review all .zip files in your backup folder
   - Move any important files you want to keep
   - Consider backing up critical files elsewhere

2. **Setting the Right Number**
   - Consider your available storage space
   - Think about how far back you might need to restore
   - Balance between storage usage and backup history

3. **Choosing a Strategy**
   - **Keep Newest**: Best for most users who want recent backups
   - **Keep Oldest**: Good for preserving initial system state
   - **Keep Both Ends**: Ideal for tracking system changes over time

## Configuration Steps

1. Go to addon settings
2. Navigate to Backup Management section
3. Set your desired number of backups to keep
4. Choose your rotation strategy
5. Confirm the warning dialog when enabling

## Troubleshooting

If backups aren't being rotated properly:
1. Check your backup folder permissions
2. Verify the backup count setting
3. Look for error messages in Kodi log
4. Ensure your storage has proper write access

## Related Settings

- Maximum Backups: 5-50 (found in Backup Management)
- Backup Location: Where files are stored and managed
- Notifications: Keep track of rotation activities 