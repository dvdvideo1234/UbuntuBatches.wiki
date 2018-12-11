### Today I will teach you how to install MaNGOS on Ubuntu virtual box.

As some of you may know I an supporting a MaNGOS WoW server installation bash
script on Ubuntu/Debian. I always do prefer running my WoW server on a virtual
machine, so everything can become easy as pie when you mess it up xD.

The thing we will need:

#### 1. [Ubuntu OS][ref-Ubuntu]: Ubuntu LTS x32 or x64 This is so-called `GUEST OS`

#### 2. [Oracle virtual box][ref-VB]: Depending on your host ( VirtualBox `#VERSION#` platform packages ) I am gonna install it for Windows my `HOST OS`

#### 3. Oracle VB additions: Independent of the host ( VirtualBox `#VERSION#` Oracle VM VirtualBox Extension Pack )

#### Supported versions are found in the list below with the dedicated title ID.
1. ID `0` [Vanilla](https://en.wikipedia.org/wiki/World_of_Warcraft) with repo [found here](https://github.com/cmangos/mangos-classic) and [database here](https://github.com/cmangos/classic-db)
2. ID `1` [TBC](https://en.wikipedia.org/wiki/World_of_Warcraft:_The_Burning_Crusade) with repo [found here](https://github.com/cmangos/mangos-tbc) and [database here](https://github.com/cmangos/tbc-db)
3. ID `2` [WotLK](https://en.wikipedia.org/wiki/World_of_Warcraft:_Wrath_of_the_Lich_King) with repo [found here](https://github.com/cmangos/mangos-wotlk) and [database here](https://github.com/cmangos/wotlk-db)
4. ID `3` [Cataclism](https://en.wikipedia.org/wiki/World_of_Warcraft:_Cataclysm) with repo [found here](https://github.com/cmangos/mangos-cata) and [database here](https://github.com/cmangos/cata-db)

First download all the stuff above and save it to a folder of choice ( I am gonna call it `INSTALL` ).
Go to your `INSTALL` folder and open the virtual box to install it. This is pretty straightforward,
though if you do not like where your virtual machine HDDs are stored, you can always change it by
`File -> Preferences -> [Left list] General -> Default Machine folder`. I prefer mine
in `E:\VirtualMachines`.

Now we need to install the extensions. Go to `File -> Preferences -> [Left list] Extensions ->
Extension packages -> The little arrow-down button`. It will prompt you to browse for your extension pack.
Give it the file downloaded file in [point 3][ref-3].

We are now done, so go ahead and create a virtual machine.
Name it whatever you like but keep it consistent. I used `Ubuntu WoW x64`. The type must be
`Linux` and the version `Ubuntu` `x32` or `x64` depending on [point 1][ref-1]. Click `Next`
1. Memory
  > This screen is used to set the memory
  > Press `Ctrl + Shift + Esc` to open the task manager and view how much RAM do you have free.
  > You can use half of it. I had 16GB free, so I went for 8GB.
2. Hard disk
  > Please use at least 10GB as there are dependencies and additional software needed for installing MaNGOS.
3. Hard disk file type
  > Make sure you always `*.VDI`, if you want to extend the virtual HDD in the future.
4. Storage of physical hard disk
  > If you use `Dynamically allocated` the virtual HDD grows in size as you install stuff in the `GUEST`
  > ( In our case the Ubuntu ). The `Fixed size` will allocate the whole HDD on creation.
5. File location and size
  > This tells Oracle VB where to store your virtual HDD. It must be a valid file name.
  > I personally use the name, which I create my VMs with ( In our case `Ubuntu WoW x64` )
  > and the limit which the virtual HDD should never exceed.
6. Settings
 * System
    1. Tab `Motherboard`
      * Boot order: 1) Optical, 2) HDD
      * Chipset: PIIX3
      * Pointing device: PS/2 Mouse
      * Extended features: Check only (I/O APIC), (Hardware Clock in UTC Time)
    2. Tab `Processor`
      * Processor: Give it all CPUs available
      * Execution cap: Never go all the way up to 100. I keep it at 70%
      * Enable PAE/NX checked
    3. Tab `Acceleration`: Check all the check-boxes and set the interface to default.
 * Display
    1. Tab `Screen`
      * Video memory: 128 or 64 MB is quite good
      * Monitor count: How many monitors are it displayed in. I use one of my two.
      * Do not mess with the other tabs :D
 * Storage
 > Here you will have a storage tree with IDE and SATA.
 > Go ahead and delete the IDE controller (Right-click->Delete or Del), then add a CD
 > drive to the SATA controller by clicking the CD icon with the green plus sign.
 > A prompt will appear for media selection. Click `Choose Disk` and insert the ISO
 > downloaded in [point 1][ref-1].
 * Network
 > Configure adapter one of the network tab to bridge if you
 > have a second network card and you want your server to run on it or NAT if you don't.
 > I am gonna use `Intel Pro 1000 MT Desktop (82540EM)` as Ubuntu takes it without any drivers.
 > Now Click `OK` on the settings window to apply your changes to the Ubuntu VM.
 > Start it and follow the Ubuntu installation. until you install the Ubuntu OS
 > from the CD in [point 1][ref-1].

When you see the desktop showing for the first time, open the [software sources][ref-UbuntuSources]
and on `Download from` drop-down menu chose `Main server` then `Reload`.
Open the terminal and type `sudo apt-get update`.
After this, you must install [VB dependencies][ref-VBdeps]. I also have
a script for that purpose, so download [the script][ref-VBdeps] to your home folder and
start it. It will install all the VB dependencies `Do you want to install dependencies [y/n]? y`.
Beware there will be restart needed if you chose to run the update manager `Do you want to run force-update [y/n]? y`.

Now install the [VB addition CD provided by Oracle][ref-VB] by clicking
`Devices->Insert Guest Addition CD Image..` and hit the run button. Authorize it to proceed
and follow the console prompt. After the installation, you will have bi-directional
copy-paste and all needed VB hardware support.

We are finally here to install MaNGOS from source.
I have a script dedicated to this [here][ref-script], so download [the script][ref-script] to
your folder of choice ( I will call it `SEVER` ), mark it as executable  
`sudo chmod +x config.sh` and run it. The title `TITLE` that you chose will be installed
in the `SERVER/TITLE`. directory. Now follow the console prompt and answer the questions seen.
If you are not using a proxy, answer `Are you using a proxy [n or <proxy:port>] ?` with `n`
The script is designed to be automatic, so you do not need to [change anything manually][ref-Manually].
  
After the installation is done. It will compile and install the MaNGOS WoW server.
and you must extract and install the `maps` and `vmaps` yourself, so please follow
the continued [MaNGOS][ref-Mangos] project [maps installation procedure here][ref-MangosInstall].
If you are using a windows machine, just copy map extractor to your client and start the process.

You are practically done ;). Have fun playing in your private server. 

[ref-MangosInstall]: https://github.com/cmangos/issues/wiki/Installation-Instructions
[ref-script]: https://github.com/dvdvideo1234/UbuntuBatches/tree/master/MaNGOS
[ref-VB]: https://www.virtualbox.org/wiki/Downloads
[fer-VBdeps]: https://github.com/dvdvideo1234/UbuntuBatches/tree/master/VirtualBox
[ref-Ubuntu]: https://www.ubuntu.com/download/desktop
[ref-VBindex]: https://download.virtualbox.org/virtualbox/
[ref-1]: https://github.com/dvdvideo1234/UbuntuBatches/wiki/MaNGOS#1-ubuntu-os-ubuntu-lts-x32-or-x64-this-is-so-called-guest-os
[ref-2]: https://github.com/dvdvideo1234/UbuntuBatches/wiki/MaNGOS#2-oracle-virtual-box-depending-on-your-host--virtualbox-version-platform-packages--i-am-gonna-install-it-for-windows-my-host-os
[ref-3]: https://github.com/dvdvideo1234/UbuntuBatches/wiki/MaNGOS#3-oracle-vb-additions-independent-of-the-host--virtualbox-version-oracle-vm-virtualbox-extension-pack-
[ref-UbuntuSources]: https://help.ubuntu.com/community/Repositories/Ubuntu
[ref-Manually]: https://jes.al/public/wp-content/uploads/meme2.jpg
[ref-Mangos]: https://github.com/cmangos/
[ref-WotLK]: https://en.wikipedia.org/wiki/World_of_Warcraft:_Wrath_of_the_Lich_King
[ref-Vanilla]: https://en.wikipedia.org/wiki/World_of_Warcraft