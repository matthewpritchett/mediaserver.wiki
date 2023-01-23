## Degraded email?!
Means that a hard drive likely has some type of issue with it. First step would be to try to reboot and then see if https://cockpit.local/zfs still shows an issue or if it shows as healthy. If there is still an issue then, [replace failed drive.](https://github.com/matthewpritchett/mediaserver/wiki/Replace-Failed-Disk)

## No .local sites are loading?!
Try to reboot first. If that fails, it's likely an issue with the `reverseproxy` app. So, try to [rollback](https://github.com/matthewpritchett/mediaserver/wiki/Apps#how-to-rollback-an-app) the `reverseproxy` app. If none of those work, then it might be a network router issue.

## An app isn’t working?!
Reboot. If that fails to get it working, [update the app](https://github.com/matthewpritchett/mediaserver/wiki/Apps#how-to-update-an-app). If that fails to get it working, [rollback the app to a time where it worked](https://github.com/matthewpritchett/mediaserver/wiki/Apps#how-to-rollback-an-app).

## Something something NUT or battery email?!
https://github.com/matthewpritchett/mediaserver/wiki/UPS-Battery-Backup