# Self-Hosted Photo Backup: Immich on a Raspberry Pi with USB Storage

Google kept sending me notifications to either clear out old photos or pay for more storage. I'd rather own my photos, so I set up [Immich](https://immich.app/), a self-hosted photo manager with a server and a cross-platform mobile app, on a Raspberry Pi 4 Model B.

This guide covers what I did, in order:

1. Flash the Pi and get on the network
2. Attach and mount a 1TB external USB drive for photo storage
3. Install Docker and Immich, pointed at the external drive
4. Set up the phone app to sync only selected albums

**My hardware:** Raspberry Pi 4 Model B, 32GB microSD card (OS only), 1TB external USB drive (photos and database).

> The SD card only holds the OS. Photos, thumbnails, and the database all live on the USB drive. SD cards are small and wear out under constant writes, so this keeps the Pi usable for years and makes it easy to rebuild the OS without touching your photos.

---

## 1. Set up the Pi

I used the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on macOS.

I didn't have a micro HDMI cable, so during imaging I enabled SSH so I could manage the Pi remotely. The only settings I changed were:

- Provide Wi-Fi credentials
- Enable SSH
- Leave Raspberry Pi Connect off

Imaging takes a few minutes. Put the card in the Pi and power it on. It takes a few more minutes to boot and join your network.

### Connect to the Pi

Raspberry Pi OS advertises its hostname over mDNS, so you can reach the Pi at `<hostname>.local`. Mine is named `pi`, which is set in the Imager's customization step (the default is `raspberrypi`). I use that address for everything:

```
$ ssh <your-user>@pi.local
```

and later `http://pi.local:2283` for Immich.

**If `pi.local` doesn't resolve:** my router has no page that lists connected devices, so I fell back to scanning with `nmap`:

```
$ ipconfig getifaddr en0
192.168.12.150
$ sudo nmap -sn 192.168.12.0/24
```

Look for the Raspberry Pi in the results (mine was `192.168.12.174`) and SSH to that IP instead. Some Android phones don't resolve `.local` names well, so if the app can't find the server, use the IP address there. In that case, reserve the IP for the Pi in your router (a DHCP reservation) so it doesn't change.

If you have a micro HDMI cable and a keyboard, you can skip all of this.

## 2. Set up the external USB drive

### Connect the drive

Plug the drive into one of the Pi's **blue USB 3.0 ports**.

Power matters here. The Pi 4 can't always supply enough current to a bus-powered spinning drive. If the drive disconnects randomly or the Pi logs under-voltage warnings, use a powered USB hub or a drive with its own power supply. Use the official Pi power supply either way.

### Find the drive

```
$ lsblk -f
```

Mine showed up as `sda`. Double-check the device name before the next step, because formatting erases everything on it.

### Format it as ext4

Immich runs in Docker on Linux and expects a Linux filesystem. ext4 handles permissions properly. NTFS and exFAT cause problems, especially for the database.

```
$ sudo mkfs.ext4 -L immich /dev/sda1
```

If the drive has no partition yet, create one first with `sudo fdisk /dev/sda` (new GPT table, one partition).

### Mount it permanently

Create a mount point and find the drive's UUID. Use the UUID in `fstab` rather than `/dev/sda1`, since device names can change between boots.

```
$ sudo mkdir -p /mnt/immich
$ sudo blkid /dev/sda1
```

Add a line to `/etc/fstab` with your UUID:

```
UUID=<your-uuid>  /mnt/immich  ext4  defaults,nofail  0  2
```

`nofail` lets the Pi boot even if the drive isn't attached. Then mount it and check:

```
$ sudo mount -a
$ df -h /mnt/immich
```

Create the folders Immich will use:

```
$ sudo mkdir -p /mnt/immich/library /mnt/immich/postgres
```

## 3. Install Docker and Immich

Install Docker using the [official instructions](https://docs.docker.com/engine/install/debian/), then follow the Immich [docker compose guide](https://docs.immich.app/install/docker-compose/).

The one change from the default setup is in the `.env` file. Point the storage locations at the USB drive:

```
UPLOAD_LOCATION=/mnt/immich/library
DB_DATA_LOCATION=/mnt/immich/postgres
```

- `UPLOAD_LOCATION` holds your photos and videos.
- `DB_DATA_LOCATION` holds the Postgres database. It needs a local Linux filesystem like ext4, not a network share or NTFS/exFAT.

Start it up:

```
$ docker compose up -d
```

Then visit `http://pi.local:2283` to create your admin account.

### Check that photos are landing on the drive

After uploading a few photos:

```
$ du -sh /mnt/immich/library
```

Also check that the SD card isn't filling up (`df -h /`).

### If you already installed Immich on the SD card

I started out with everything on the SD card and moved it later. To migrate:

```
$ docker compose down
$ sudo rsync -a <old-upload-location>/ /mnt/immich/library/
$ sudo rsync -a <old-db-location>/ /mnt/immich/postgres/
```

Update the paths in `.env`, then run `docker compose up -d` again. Confirm your photos still load before deleting the old copies.

## 4. Set up the phone app

Install the Immich app on your phone. On first launch it asks for your server address: `http://pi.local:2283` (or the Pi's IP address if `.local` doesn't work on your phone).

I didn't want to sync my whole camera roll, since there's a lot of junk I didn't want to copy over. Instead I sync only specific albums.

**iPhone:** Create an album and select it in the Immich app.

**Android:** Immich syncs by folder, and creating an album doesn't create a folder. So:

1. Open the Files app and go to `DCIM`.
2. Create a new folder.
3. Move at least one photo into it. The folder only shows up as an album once it has a photo.
4. In the Immich app, choose that folder to sync.

## Backups

The USB drive is now the single copy of your photos. If it dies, they're gone, and a Pi in your house doesn't protect against fire or theft. A few options:

- Plug a second drive in occasionally and `rsync` the library to it
- Back up `/mnt/immich` to cloud storage with a tool like `rclone`
- Keep your phone's originals until you trust the setup

Also follow Immich's [backup guidance](https://docs.immich.app/administration/backup-and-restore/) for the database.

## Notes

- Everything here worked for me on a Pi 4. These are quick instructions, and none of it was very difficult.
- Update Immich with `docker compose pull && docker compose up -d`. Read the release notes first, since Immich sometimes has breaking changes.
