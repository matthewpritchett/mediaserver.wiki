## First Time Setup
* Go to https://cockpit.local/zfs
* On the popup that shows, click `Do not manage Samba Shares` and leave the rest at default

### Automatic Snapshots
Snapshots are setup to be automatically taken on the intervals listed below.
#### [vault/media/application]
* 1 hourly for 3 days
* 1 daily for a week
* 1 weekly for a month
* 1 monthly for a year

#### [vault/media/audio]
* 1 hourly for 3 days
* 1 daily for a week
* 1 weekly for a month
* 1 monthly for a year

#### [vault/media/image]
* 1 hourly for 3 days
* 1 daily for a week
* 1 weekly for a month
* 1 monthly for a year

#### [vault/media/text]
* 1 hourly for 3 days
* 1 daily for a week
* 1 weekly for a month
* 1 monthly for a year

#### [vault/media/video]
* 1 hourly for 3 days
* 1 daily for a week
* 1 weekly for a month

#### [vault/media/temp]
* 1 hourly for a day

## [Replace Failed Drive](https://github.com/matthewpritchett/mediaserver/wiki/Replace-Failed-Disk)

## Scrub
A scrub is scheduled by Ubuntu to be ran monthly and the results emailed.