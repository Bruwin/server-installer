# server installer

Unattended Debian 13 (trixie) installer ISO for Bruwin's home server **server**
(Ryzen 7 3700X, 48 GB RAM, 128 GB SSD + 2 TB disk for `/home`). Installed
system hostname: `server`; mDNS: `server.local`.

## Download (release v1.0-debian-13.8.0)

- Release page: https://github.com/Bruwin/server-installer/releases/tag/v1.0-debian-13.8.0
- ISO (796,917,760 bytes = 760.0 MiB): https://gofile.io/d/lSZxwYu9
- SHA-256: `82b1826900ec1d4547ca53bc116164dbe88efd4088d3f182ffb69fea339d86c6`
- `.sha256`, `INSTALL-CARD.txt`, `server-installer-src.tar.gz` (full source, docs, build and test scripts): https://gofile.io/d/Ttyxf4fp

The gofile links are a guest-upload mirror. Gofile deletes guest uploads after
some days without downloads, so get the ISO soon. The release page and this
repo stay. Check the ISO against the SHA-256 above.

## What the install does

- Debian 13.8.0 netinst preseed embedded in the initrd; boots BIOS and UEFI.
- Hostname `server` (mDNS `server.local`), user `bruwin` in groups `sudo` and `docker`.
- Wipes the 100-200 GB disk (512 MiB ESP + ext4 `/`, 8 GB `/swapfile`) and the 1.5-2.5 TB disk (ext4 `/home`); other disks are never touched.
- Docker Engine + Compose plugin from Docker's official Debian repo, git, curl, htop, tmux, ufw (22/tcp + 5353/udp), unattended-upgrades, avahi-daemon. No desktop.
- SSH is key only for bruwin: `bruwin@defender` and `bruwin@tyrant` are in `/etc/ssh/authorized_keys/bruwin` (dir 0755, file 0644, root-owned); `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, `AuthorizedKeysFile /etc/ssh/authorized_keys/%u`, `PermitRootLogin no`.
- The console login uses a random temporary password, printed once at the end of install; a change is forced at first login.

## Build and test

- Build: `tools/build-iso.sh` (verifies Debian 13.8.0 netinst against SHA256SUMS + GPG, embeds the preseed, packs a BIOS+UEFI hybrid ISO, scans it with `tools/scan-iso.sh`)
- Test: `tools/qemu-test.sh bios` and `tools/qemu-test.sh uefi` (unattended install with 128 GB + 2 TB + bystander disks, boot, 55 checks, key-only SSH test with a generated test key)
- Results on this ISO (2026-12-27): BIOS 55/55 PASS, UEFI 55/55 PASS. Not tested: real Ryzen box, real USB stick, real LAN, Secure Boot, SATA/NVMe names, 48 GB RAM, the real private keys of bruwin@defender / bruwin@tyrant.
- Full documentation: `docs/README.md` in `server-installer-src.tar.gz`.

## Source layout

```
preseed/server.cfg           answer file (becomes /preseed.cfg in the initrd)
preseed/server-early.sh      picks the two disks by size, hands the system disk to partman
preseed/server-late.sh       /home on the 2 TB disk, swap file, Docker, ufw, sshd keys/config, password banner
iso/remaster.sh              embeds files in the initrd, installs boot menus, fixes md5sum.txt
iso/initrd_add.py            append/check files in initrd.gz without unpacking
iso/hardlink_dupes.py        re-links duplicate files so the ISO stays netinst-sized
iso/boot/grub/grub.cfg       UEFI boot menu
iso/boot/isolinux/isolinux.cfg  BIOS boot menu
tools/config.sh              pinned Debian version, ISO name, SHA-256, key fingerprints
tools/get-debian.sh          download + GPG + SHA-256 verification of the upstream ISO
tools/build-iso.sh           full build
tools/scan-iso.sh            pre-publication checks (boot images, embedded files, hostname, authorized_keys, secrets)
tools/qemu-test.sh/.py       end-to-end QEMU test (BIOS or UEFI)
docs/README.md               main documentation
docs/INSTALL-CARD.txt        short card to print
```

No private key, password or token is stored in this repo. The two ssh-ed25519
lines in `preseed/server-late.sh` are public keys.
