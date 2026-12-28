---
date: 2026-12-27
lastmod: 2026-12-27
draft: false
slug: bypassing-raspberry-pi-first-boot-wizard
title: Bypassing Raspberry Pi First Boot Wizard
description: You can script the answers for the first boot wizard on the Raspberry PI OS.
---

Maybe you're setting up a Raspberry Pi that won't have a keyboard and mouse available, like a weather station or a custom family calendar app. Rather than pulling out a temporary keyboard just to answer the questions on that first boot wizard, there's a trick that works on Raspberry Pi OS all the way up to and including Bookworm (Debian 12).

{{<notice info>}}
Starting with Trixie (Debian 13) this technique no longer works. Trixie moved to cloud-init which requires a completely different technique to bypass the first boot wizard.
{{</notice>}}

*Yes, you can always use the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) to bypass the first boot wizard but that's not as fun nor can you export the config for repeatability.*

Before writing the OS image to an SD card, create a `custom.toml` file in the boot partition. Use the starter template below that shows all the options that are available for customizing. Comment out any of the sections that you don't want customized.

{{<notice info>}}
Use [this guide on how to mount different partitions from an image]({{< relref "blog/2025-09-16-mounting-a-disk-image-with-multiple-partitions" >}}) if needed.
{{</notice>}}

```toml
# The next line is required to exist.
config_version = 1

[system]
hostname = "daytree"

[user]
# If present, the default "pi" user gets renamed to this "name"
name = "andrei"
# The password can be encrypted or plain. To encrypt, use "openssl passwd -5 raspberry"
password = "\$5\$wVe5rTNwRa8fc7Sx\$jy78HkbqSuAjGsP3QWGupshWgjkGacePFNAl5k4dzUD"
password_encrypted = true

[ssh]
enabled = true
password_authentication = true
# We can also seed the ssh public keys configured for the default user:
# authorized_keys = [ "ssh-rsa ... user@host", ... ]

[wlan]
ssid = "NETGEAR67"
password = "\$5\$wVe5rTNwRa8fc7Sx\$jy78HkbqSuAjGsP3QWGupshWgjkGacePFNAl5k4dzUD"
password_encrypted = true
hidden = false
# https://wiki.archlinux.org/title/Network_configuration/Wireless#Respecting_the_regulatory_domain
country = "US"

[locale]
keymap = "us"
timezone = "America/New_York"
```

See the following Python script for how the TOML file is parsed if you want to dig a little further: https://github.com/RPi-Distro/raspberrypi-sys-mods/blob/master/usr/lib/raspberrypi-sys-mods/init_config
