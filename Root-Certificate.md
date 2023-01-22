The root certificate is needed to be installed on devices so the `.local` domains don't show the security warning and for some devices to work properly with the services. The following will have installation instructions for different platforms.

## [Download Root Certificate](https://github.com/matthewpritchett/mediaserver/releases/download/1.0.0/root.crt)

## macOS

* Open up Keychain Access by searching it on Spotlight (clicking the Magnifying glass located on the upper right corner).
* Click the System Keychain under the System Keychains in the sidebar.
* Select File > Import Items. Navigate to the root.crt file downloaded.
* Enter password when prompted.  
* Right click on the certificate in Keychain Access and select Get Info
* Expand the Trust section
* Under When using this certificate select Always Trust. 
* Logoff to take effect.

## Firefox
* Open the browser
* Click the Menu button in the upper right corner
* Choose Options or Settings
* Open Mozilla Firefox Options
* Open Privacy & Security tab
* Scroll down till Certificates section
* Click View Certificates… button
* In Certificate Manager window click on Import… under Authorities tab
* Navigate to the folder where the downloaded certificate is stored
* Click on root.crt
* Click Open
* Choose Certificate
* In Downloading Certificate window, set up checkbox Trust this CA to identify websites and click OK
        
## iOS
* Click link to download and install profile
* Click Profile Downloaded in Settings
* Click Install
* Enter Password
* Click Install again
* Go to Settings -> About -> Certificate Trust Settings
* Click to "Enable Full Trust for Root Certificates"
* Click Continue