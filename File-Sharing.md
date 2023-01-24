## First Time Setup
* Go to https://cockpit.local/file-sharing
* Click Samba tab
* [Import Config](https://github.com/matthewpritchett/mediaserver/releases/download/1.0.0/cockpit-file-sharing_samba_exported_2023-01-24_15-45-31.080Z.conf)

## New/Edit Share
* Go to https://cockpit.local/file-sharing
* Under Shares: Add new share by hitting the + button or edit an existing by hitting its name
* Make sure to fill out the Share Name with what you want seen on the computers
* Path is the location on the media server that you’ll be sharing

### Default Shares
* /vault/media/temp
* /vault/media/text
* /vault/media/audio
* /vault/media/application
* /vault/media/image
* /vault/media/video
* /vault/containers
* /vault/backups/timemachine

### Time Machine
Time Machine shares need additional advanced settings added

    spotlight = yes
    fruit:aapl = yes
    fruit:time machine = yes

## Connect to a share
On the computer or phone you want to connect from, follow instructions to connect to a Samba or SMB share and enter `mediaserver.local` for the address. Login with the `media` user.