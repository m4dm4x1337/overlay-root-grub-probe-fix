# overlay-root-grub-probe-fix

## Fix update-grub on Debian and Ubuntu systems with an OverlayFS root

`overlay-root-grub-probe-fix` is a Debian package that makes `grub-probe` and
`update-grub` work while the root filesystem is provided by OverlayFS.

The package works around
[Ubuntu Launchpad bug 1247905](https://bugs.launchpad.net/ubuntu/+source/grub2/+bug/1247905).
Without the workaround, `grub-probe` may inspect the merged `overlay`
filesystem instead of its persistent lower layer and terminate with an error
such as:

```text
grub-probe: error: failed to get canonical path of `overlay'.
```

This can prevent `update-grub` from generating `/boot/grub/grub.cfg`.

## How It Works

The package diverts the distribution-provided binary from:

```text
/usr/sbin/grub-probe
```

to:

```text
/usr/sbin/grub-probe.distrib
```

It installs a wrapper at the original path. For each filesystem path passed to
`grub-probe`, the wrapper determines which mount contains that path:

* Paths on the root OverlayFS are mapped to a suitable path in its persistent
  lower layer or, when appropriate, its upper layer.
* Paths on separately mounted filesystems such as `/home`, `/boot`, or `/tmp`
  remain unchanged.
* Device arguments and command-line options remain unchanged.

The wrapper then invokes the original `grub-probe` with the resulting argument
list. Both absolute and relative filesystem paths are supported.

The path mapping also prevents `/etc/grub.d/05_debian_theme` from copying an
otherwise usable GRUB background into `/boot/grub/.background_cache.png` merely
because the original file appears to be located on an unsupported `overlay`
filesystem.

## Compatibility

The package has been installed and tested with Debian Stretch and later
releases and Ubuntu Trusty and later releases. The wrapper has also been tested
with LUKS1 and LUKS2 systems whose root filesystem uses OverlayFS.

Compatibility with future Debian and Ubuntu releases is expected as long as
they provide compatible `grub-probe`, `findmnt`, and OverlayFS interfaces.

The package does not depend on a specific overlay-root implementation. It can
be used with [Overlay-Root](https://github.com/m4dm4x1337/overlay-root), Ubuntu's
`overlayroot` package, or another setup that exposes suitable `lowerdir` and
`upperdir` mount options.

## Installation

Run the administrative commands in this guide from a root shell.

Download the Debian package and install it with:

```bash
apt-get install ./overlay-root-grub-probe-fix_1.1_all.deb
```

Verify the wrapper and regenerate the GRUB configuration:

```bash
grub-probe --target=device /
update-grub
```

`grub-probe` should report the device containing the persistent root
filesystem instead of failing on `overlay`.

## Removal

Remove the package with:

```bash
apt-get purge overlay-root-grub-probe-fix
```

The package removes its wrapper and diversion and restores the current
distribution-provided `/usr/sbin/grub-probe` binary.

## Related Projects

* [Overlay-Root](https://github.com/m4dm4x1337/overlay-root) provides a
  temporary RAM-backed OverlayFS write layer above a read-only Debian or Ubuntu
  root filesystem.
* [initramfs-admin](https://github.com/m4dm4x1337/initramfs-admin) provides
  administration and recovery tools in an initramfs.

## License

This project is licensed under the GNU General Public License, version 3 or
later (`GPL-3.0-or-later`). See the `COPYING` file for details.

## Author

`overlay-root-grub-probe-fix` is maintained by m4dm4x1337.

## Donations 🥺

❤️ Please donate ❤️

![QR code for donations](https://raw.githubusercontent.com/m4dm4x1337/tor-router-gnome/master/tor-router-gnome/usr/share/pixmaps/tor-router-gnome-donation.png)

This project is open source and maintained in the author's spare time. If it is
useful to you, please consider supporting its continued development with a
donation. Thank you!

[bitcoin:bc1q9ha0l0tt7dghcpgext8jppejandefeshcukpxx](bitcoin:bc1q9ha0l0tt7dghcpgext8jppejandefeshcukpxx)
