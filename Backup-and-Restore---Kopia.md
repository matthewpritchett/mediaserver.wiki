# Details
Files are backed up nightly via Kopia to Backblaze B2 and partially to Storj.

## Backup
Backups are set to ping a [healthchecks.io](https://healthchecks.io) url on every run and it should email if the backup doesn't run. 

### Backblaze B2
* text
* image

### Storj
* text

## Restore

* Download Kopia (if not already installed)
> - [Windows](https://github.com/matthewpritchett/mediaserver/releases/download/1.0.0/KopiaUI-0.12.1-win.zip)
> - [macOS](https://github.com/matthewpritchett/mediaserver/releases/download/1.0.0/KopiaUI-0.12.1.dmg)
> - [Linux](https://github.com/matthewpritchett/mediaserver/releases/download/1.0.0/KopiaUI-0.12.1.AppImage)
* Install KopiaUI (if not already installed)
* Open KopiaUI
* Click "Use Repository Token"
* Input Token from Keepass
* Click "Next"
* Click "Connect To Repository"
* Go to "Snapshots" tab
* Change from "Local Snapshots" to "All Snapshots"
* Click the "Path" you want to restore
* Click the "Start time" that you want to restore to
* Navigate to the directory that you want to restore
* Click "Restore Files & Directories"
* Enter "destination path" where you want the files to be restore to
* Click "Begin Restore"
