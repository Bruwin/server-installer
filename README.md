# bazzite installer

Unattended Debian 13 (trixie) installer ISO for Bruwin's home server **bazzite**
(Ryzen 7 3700X, 48 GB RAM, 128 GB SSD + 2 TB disk for `/home`).

## Download (release v1.0-debian-13.8.0)

- Release page: https://github.com/Bruwin/bazzite-installer/releases/tag/v1.0-debian-13.8.0
- ISO (796,917,760 bytes = 760.0 MiB): https://gofile.io/d/li2g1b0w
- SHA-256: `72cf5165facf837c10c47d2f19b89cd995dd316bfc4a713cefa855da640b7343`
- `.sha256`, `INSTALL-CARD.txt`, `bazzite-installer-src.tar.gz` (full source): https://gofile.io/d/czrpFgfW

The gofile links are a guest-upload mirror and can expire after some days of
inactivity. The release page and this repo stay. Check the ISO against the
SHA-256 above.

## Build and test

- Build: `tools/build-iso.sh` (fetches and verifies Debian 13.8.0 netinst against SHA256SUMS + GPG, embeds the preseed, packs a BIOS+UEFI hybrid ISO, scans it)
- Test: `tools/qemu-test.sh bios` and `tools/qemu-test.sh uefi` (unattended install in QEMU with 128 GB + 2 TB + bystander disks, then boot, login, checks)
- Full documentation: `docs/README.md` in `bazzite-installer-src.tar.gz` (install steps, first-boot checklist, how to change hostname/user/disks, how to rebuild)

## Source layout

```
preseed/bazzite.cfg          answer file (becomes /preseed.cfg in the initrd)
preseed/bazzite-early.sh     picks the two disks by size, hands the system disk to partman
preseed/bazzite-late.sh      /home on the 2 TB disk, swap file, Docker, ufw, sshd, password banner
iso/remaster.sh              embeds files in the initrd, installs boot menus, fixes md5sum.txt
iso/initrd_add.py            append/check files in initrd.gz without unpacking
iso/hardlink_dupes.py        re-links duplicate files so the ISO stays netinst-sized
iso/boot/grub/grub.cfg       UEFI boot menu
iso/boot/isolinux/isolinux.cfg  BIOS boot menu
tools/config.sh              pinned Debian version, ISO name, SHA-256, key fingerprints
tools/get-debian.sh          download + GPG + SHA-256 verification of the upstream ISO
tools/build-iso.sh           full build
tools/scan-iso.sh            pre-publication checks (boot images, embedded files, secrets)
tools/qemu-test.sh/.py       end-to-end QEMU test (BIOS or UEFI)
docs/README.md               main documentation
docs/INSTALL-CARD.txt        short card to print
```

No password, key or token is stored in this repo. The `bruwin` user gets a
random temporary password at install time, shown once on the console, and
must change it at first login.
