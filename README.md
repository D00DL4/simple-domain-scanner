<div align="center">

<!-- troca o link abaixo por outro gif se quiser, ou sobe no repo e usa ./banner.gif -->
<img src="" width="260" alt="banner" />

<br>

`ver 1.0  ✦  kali-fixes  ✦  liveboot / timeshift / grub rescue  ✦  last update: 29/12/26`

</div>

<table>
  <tr>
    <td width="24%" valign="top">

**♡ nav**
- [context](#context)
- [1. tty first](#1-tty-first)
- [2. liveboot](#2-liveboot)
- [3. grub rescue](#3-grub-rescue)
- [4. chroot fix](#4-chroot-fix)
- [5. timeshift](#5-timeshift)

<br>

**☆ info**
- os: kali (dual boot)
- symptom: black screen / grub rescue
- cause: hyprland on day 2 lol
- risk: medium (dont format efi)

<br>

**✓ survival kit**
- [x] keep xfce as backup
- [x] snapshot before updating
- [x] `apt full-upgrade` only
- [ ] stop touching nvidia drivers at 3am

    </td>
    <td width="76%" valign="top">

### <a name="context"></a>how i broke my kali on day 2

tried to install hyprland on kali dual boot on my second day off a vm,, obviously got hit with a black screen and then ended up in `grub rescue>` after restoring a timeshift snapshot. dumping everything here so next time i dont panic

`☆.｡.:*･ﾟ☆.｡.:*･ﾟ☆.｡.:*･ﾟ☆.｡.:*･ﾟ☆`

### <a name="1-tty-first"></a>1. try tty before running to live usb
if only the GUI died press `Ctrl + Alt + F3` (or F4/F5) to drop into a text terminal,, login, undo whatever you broke and go back with `Ctrl + Alt + F1` or `F2`

### <a name="2-liveboot"></a>2. booting the live usb
always pick **normal mode** (`Live system (amd64)`). **file checksum** only checks the usb stick itself and fixes nothing on your actual disk

### <a name="3-grub-rescue"></a>3. grub rescue> (manual way)
if it says `error: file '/boot/grub/x86_64-efi/normal.mod' not found`:
```text
ls
ls (hdX,gptY)/boot/grub
```
once you find the right kali partition:
```text
set root=(hdX,gptY)
set prefix=(hdX,gptY)/boot/grub
insmod normal
normal
```
then inside kali run `grub-install` + `update-grub` (same commands from step 4)

### <a name="4-chroot-fix"></a>4. chroot + reinstall grub (fastest via live usb)
check your partitions first with `lsblk -f` (mine were `sdc6` for `/` ext4 and `sdc5` for `/boot/efi` vfat, double check the letter)

```bash
sudo mount /dev/sdc6 /mnt
sudo mount /dev/sdc5 /mnt/boot/efi
sudo mount --bind /dev /mnt/dev
sudo mount --bind /dev/pts /mnt/dev/pts
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys
sudo cp /etc/resolv.conf /mnt/etc/resolv.conf
sudo chroot /mnt
```

fix broken pkgs / grub inside chroot:
```bash
dpkg --configure -a
apt update && apt --fix-broken install
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=kali --recheck
update-grub
```

if it was nvidia causing the black screen:
```bash
apt purge *nvidia* && apt autoremove
update-initramfs -u -k all
```

then get out and reboot (pull the usb when screen goes black):
```bash
exit
sudo umount -R /mnt
sudo reboot
```

### <a name="5-timeshift"></a>5. timeshift notes (dual boot)
- install on live usb: `sudo apt update && sudo apt install -y timeshift && sudo timeshift-launcher`
- **never format `/boot/efi`** or you nuke windows boot too
- uncheck *reinstall GRUB2* in bootloader options if the boot menu already works
- stuck on `00:00 remaining`? dont force reboot,, it's probably still flushing disk cache. check with:
```bash
ps aux | grep -E "timeshift|rsync|grub|initramfs"
watch -n 1 grep -e Dirty: -e Writeback: /proc/meminfo
```

    </td>
  </tr>
</table>

<br>

<table>
  <tr>
    <td width="60%" valign="top">

**update log**
`29/12/26`
literally my second day on dual boot and i already learned chroot, tty, timeshift and grub rescue the hard way,, worth it tho

    </td>
    <td width="40%" valign="top">

**quick tip**
if grub
