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
        

