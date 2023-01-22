All configuration data is stored in /vault/containers which is shared as containers

## Automatic app updates
All apps are updated every month and emails are sent afterward each is updated. To do a quick verification, go to https://tinystatus.local

## How to update an app
* Go to https://cockpit.local
* Login
* Click Services tab
* Search for the app name (should be something like docker-compose@appname.service
* Click the docker-compose@appname.service
* Click the ellipse, then Reload
* Once you get the email, the app should be updated

## How to rollback an app
* Go to https://cockpit.local
* Login
* Click Services tab
* Search for the app name (should be something like docker-compose@appname.service
* Click the docker-compose@appname.service
* Click the ellipse, then Stop
* Click the ZFS tab
* Expand vault
* Click Snapshots tab
* Expand vault/containers/appname
* Find previous snapshot date
* Click ellipse, then Roll Back Snapshot
* Click Roll Back
* Click Services tab
* Click the ellipse, then Start
* Verify at https://tinystatus.local