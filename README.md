# atvloadly – Unraid template

Unraid Community Applications template for [atvloadly](https://github.com/bitxeno/atvloadly)
(sideload IPA apps on Apple TV and iPhone, with automatic refresh).

This repository only contains the Unraid template; the Docker image is
`bitxeno/atvloadly`, maintained upstream by bitxeno.

## Screenshots

![Installed apps and paired devices](screenshots/home.png)
![Dark theme](screenshots/home-dark.png)
![Install from a GitHub source](screenshots/install.png)
![Pair an Apple TV or iPhone](screenshots/add-device.png)

Screenshots from a real instance, with device names, IPs and accounts replaced.

## Install

Search **atvloadly** in the Apps tab (Community Applications).

Manual install, before the template is listed:

```bash
wget -O /boot/config/plugins/dockerMan/templates-user/my-atvloadly.xml \
  https://raw.githubusercontent.com/veaceslavmafteiaevoluta/atvloadly-unraid/main/templates/atvloadly.xml
```

Then *Docker → Add Container → Template: atvloadly*.

## Notes

- Unraid already runs `avahi-daemon`; the container uses it through
  `/var/run/dbus` and `/var/run/avahi-daemon`. Check with
  `ls /var/run/avahi-daemon/socket`.
- Works with Apple TV and iPhone on the same network as the server.
- Device not found: enable *Privileged* in the advanced view, restart the
  device and enter pairing mode again.
- Use a dedicated Apple ID. The web UI has no authentication.

## Support

- Template issues: https://github.com/veaceslavmafteiaevoluta/atvloadly-unraid/issues
- atvloadly issues: https://github.com/bitxeno/atvloadly/issues

## License

Template files: MIT (see `LICENSE`). The icon comes from the atvloadly project. atvloadly itself is AGPL-3.0, by bitxeno.
