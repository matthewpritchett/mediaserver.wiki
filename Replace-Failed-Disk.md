## Find Failed Disk
![Replace Failed Disk](https://user-images.githubusercontent.com/34951520/211103995-d6e5e517-e4db-4899-90b1-4b912c132539.jpeg)
* Click ZFS
* Expand vault Storage Pool
* Click Status tab
* Find the disk to replace (status likely not online)
* Get the Product information (serial number, model, etc) 
* Shut server down
* Find disk that matches serial number and model
* Remove that disk, replace with new disk
* Power server back on

## Replace Failed Disk

### Step 1
![Replace Failed Disk](https://user-images.githubusercontent.com/34951520/211104088-c3752d72-db90-44ca-9ff6-c8bfa6cae369.jpeg)
* Click ZFS
* Expand vault Storage Pool
* Click Status tab
* Find the disk to replace (status likely not online)
* Click the ellipse and select Replace Disk

### Step 2
![Replace Disk](https://user-images.githubusercontent.com/34951520/211104159-11eaedd2-620e-436b-843d-8f3c72ca4984.jpeg)
* Make sure Disks Identifier is Disk
* Put a check in the checkbox next to the new disk you want to use
* Click Replace and wait for it to finish