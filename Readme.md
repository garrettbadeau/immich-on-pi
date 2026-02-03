# immichpy

The intent of this repository is to outline the steps that I took to setup a locally hosted photo management solution on a Raspberry PI.


## What I used
- Raspberry PI 4
- 32gb micro sd card & adapter
- Macbook

## The process

### Setting up the PI

I used the [Raspberry PI Imager](https://www.raspberrypi.com/software/) for macOS.

- Basic setup
- Enable SSH
- Didn't both enabling PI Connect (I didn't care to access this away from home)
- Provider wifi credentials

Imaging takes a few minutes.

After you put the micro sd card into the Pi and give it some power, you should then be able to find the Pi connected to your network.

My router doesn't have a nice page I can log into to view connected devices, so I just did a quick nmap

```
$ ipconfig getifaddr en0
192.168.12.150
```

That tells me which subnet to nmap over

```
sudo nmap -sn 192.168.12.0/24
```

Then I just scanned that for the Raspberry PI and found out I was on `192.168.12.174`

Then I ssh'd into the box.

I then followed the steps to setup [immich](https://docs.immich.app/install/docker-compose/) with docker compose.

You will first need to install docker.

After running
```
docker compose up -d
```

You should then install Immich on your phone. 

It will ask you for the network address.

You can then configure immich on your phone to sync specific folders. On android, you need to navigate into your DCIM folder (via files and folders) and create a folder and move one picture into it. This should create the album as well. Then in the app, you will just sync that folder.

These are quick instructions but it wasn't very difficult.

