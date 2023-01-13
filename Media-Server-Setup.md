## [Ubuntu Installation](https://github.com/matthewpritchett/mediaserver/wiki/Ubuntu-Installation)

Follow instructions at link above to install Ubuntu

## Post Install

Commands to run on Media Server after Media Server Installation

    $ git clone https://github.com/matthewpritchett/mediaserver.git
    $ cd mediaserver
    $ sudo bash ./setup.sh

### Script Menu

    Server Scripts
    ==================
    1) Media Server Setup
    2) Email Setup
    3) Quit

Type 1 and hit enter and follow the prompts

### Manual Cockpit Configuration

#### Networking - create bridge network

<img width="1499" alt="Screen Shot 2022-11-13 at 3 12 15 PM" src="https://user-images.githubusercontent.com/34951520/211112619-8d0c9f1e-7da6-4e41-a5a3-b53a121c5b9b.png">
<img width="1499" alt="Screen Shot 2022-11-13 at 3 12 58 PM" src="https://user-images.githubusercontent.com/34951520/211112628-47c3bc12-0693-4f3f-9f49-f760a3536940.png">

* Go to Networking
* Click Add bridge

<img width="1499" alt="Screen Shot 2022-11-13 at 3 14 04 PM" src="https://user-images.githubusercontent.com/34951520/211112803-cd5f2cb5-042c-4503-b941-b970aa74b793.png">

* Select the network adapter that’s active
* Click Apply
* Wait for it to work

#### ZFS - set default settings

<img width="1500" alt="Screen Shot 2023-01-12 at 5 59 43 PM" src="https://user-images.githubusercontent.com/34951520/212206346-0ac212df-9a14-4253-8cc3-fdfd9c6f186a.png">

* Do not manage Samba Shares
* Leave rest at default

#### [File Sharing](https://github.com/matthewpritchett/mediaserver/wiki/File-Sharing) - setup default file shares

#### Automated Snapshots - setup automated zfs snapshots

#### [Apps](https://github.com/matthewpritchett/mediaserver/wiki/Apps)