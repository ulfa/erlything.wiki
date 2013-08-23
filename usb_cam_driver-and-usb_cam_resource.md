# Overview

This driver is able to driver a usb cam. The pictures which are taken are stored on a NAS. That is
done, because i want to share them between nodes.

# Setup

Before you can use the driver you have to install [streamer](http://manpages.ubuntu.com/manpages/gutsy/man1/streamer.1.html)

```bash
sudo apt-get install streamer
```

## Configuration

In your things.config file you have set activ to true and you have to configure the path to the photo store.
In my enviroment i set the path to /home/pi/photos

```erlang
{path, "/home/pi/photos"} 
```

## Raspberry Pi -> Synology NAS Setup