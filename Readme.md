# immichpy

I've been receiving annoying notifications on my phone from Google to either clear out old photos or pay them for additional storage. Not going to happen.

The intent of this repository is to outline the steps that I took to setup a locally hosted photo management solution on a Raspberry PI 4 model B with a 32gb micro sd card.

I decided to use [Immich](https://immich.app/) which has a server and a cross platform mobile app.

### Setting up the PI

I used the [Raspberry PI Imager](https://www.raspberrypi.com/software/) for macOS.

I didn't have a mini hdmi cable, so when going through the imaging step, I configured ssh so I could access the PI.

During the imaging setup, I didn't do anything special but did
- provide wifi credentials
- not enable PI connect

Imaging takes a few minutes. After you put the micro sd card back in the PI, it will take a few minutes to boot up and will automatically connect to your network.

The next step for me was to ssh into the PI, but I wasn't sure what network address it was using, and since my router doesn't have a convenient page to see connected devices, I just did a quick nmap

```
$ ipconfig getifaddr en0
192.168.12.150
$ sudo nmap -sn 192.168.12.0/24
```

Then I just scanned that for the Raspberry PI and found out I was on `192.168.12.174`

Then I ssh'd into the box. If you're plugged in with a mini hdmi cable you don't need to do all that.

I then installed docker and then I followed the steps to setup [immich](https://docs.immich.app/install/docker-compose/) with docker compose.

You should then install Immich on your phone. 

It will ask you for the network address when you setup the app the first time.

I didn't want to automatically sync all my photos from camera because there is a lot of junk in there that I didn't want to unintentionally propogate. Instead, I thought it would be best to setup a folder/album so that only specific albums would get synced. Setting that up with Immich is easy, but on android creating an album doesn't create a folder and folders are how Immich does its syncing. Therefore, you will need to manually create a folder on android -- to do this, you will need to open the file/folder app, navigate to DCIM, create a folder, and move one photo into the folder. You must move a photo into the folder for the album to be created. On iPhone it's easier -- just create an album.

You can then configure immich on your phone to sync specific folders. On android, you need to navigate into your DCIM folder (via files and folders) and create a folder and move one picture into it. This should create the album as well. Then in the app, you will just sync that folder.

These are quick instructions but it wasn't very difficult.
