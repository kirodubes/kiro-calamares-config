# CHANGELOG — kiro-calamares-config

> Calamares graphical installer configuration. Custom Python modules: `kiro_before`, `kiro_bootloader`, `kiro_displaymanager`, `kiro_final`, `kiro_kernel`, `kiro_packages`, `kiro_remove_nvidia`, `kiro_strip_secrets`, `kiro_ucode`, `kiro_ntfscheck`, `kiro_initcpio_hooks`.

---

## 2027.01.01

### Hibernate works with a swap partition you make by hand

- **What Changed:** with manual partitioning and your own swap partition, the new system did not get the boot option it needs to come back from hibernation (`resume=`). It gets it now. "Swap (no Hibernate)", picked before under "Erase disk", no longer counts there. (`_swap_choice()` in `kiro_bootloader` and `kiro_final`.)

### The text console gets a keyboard that exists

- **What Changed:** with 54 of the 99 keyboard layouts, such as English (Australia) or Bosnian, it got a keymap that does not exist: an error at every start and US keys. Now it gets the keymap with the same letters. (`fix_keymap()` in `kiro_initcpio_hooks`.)

### Russian, Greek, Arabic and other non-Latin keyboards: Alt+Shift shortcuts work

- **What Changed:** you switch to the second layout, US, with Alt+Caps Lock. The old switch, Alt+Shift, blocked every shortcut with both keys. (`fix_layout_switch()` in `kiro_initcpio_hooks`; needs kiro-system-files 27.01-01.)

### Slides

- **What Changed:** new pictures of ArchLinux Tweak Tool and the Ohmychadwm app.

### Technical Details and files

- Copied from kiro-calamares-config-next (`a9a3f54`, `c41a050`, `b9e9a22`, `9d0cace`). Tested with two complete installations in QEMU from kiro-next-v27.01.02: BIOS + GRUB with an Australian keyboard and hibernate, UEFI + systemd-boot in Greek. Unit tests: `test-swap-choice.py`, `test-console-keymap.py`.
- **Files Modified:** `main.py` of `kiro_bootloader`, `kiro_final` and `kiro_initcpio_hooks`, their tests, `slides/att.jpg`, `slides/ohmychadwm-tool.jpg`

## 2026.12.31

### What Changed
- **No "fsck failed" message at boot on XFS.** The `fsck` hook put `fsck.xfs`, a shell script, in an initramfs without a shell, so every boot logged `fsck failed with exit status 8`. It was harmless.
  `kiro_initcpio_hooks` leaves the hook out on an XFS root; XFS repairs itself when it is mounted. ext4 and F2FS keep it. Tested with complete installations in QEMU from Kiro-next v27.01.01: XFS and ext4.
- **No dead lines in the boot menu after "Replace a partition" (systemd-boot).** The EFI partition is kept then, so the boot lines and kernels (70 MB) of the replaced system stayed, and choosing one
  waited for a disk that no longer exists. The installer now removes them. Other systems keep their lines.
- **F2FS is back in the list of file systems**, after ext4 (default), btrfs and xfs. It left on 2026-10-11 because "Swap to file" could hold up the first start for 90 seconds; calamares now
  pins that file (patch 0022). **Needs calamares r38-18 or newer**: build and publish both together. Hibernation with a swap file works on it, on BIOS computers too.
- **Windows no longer starts first after a new installation (systemd-boot).** Whoever once let Windows start by itself and then installed Kiro again, still got Windows first. The installer now
  forgets that choice; a Linux entry somebody chose stays.

### Technical Details
- `kiro_ntfscheck` notes the UUIDs of all filesystems before partitioning. `remove_replaced_entries()` in `kiro_bootloader` removes an entry only when every disk it names that was there before is
  gone afterwards, according to both `lsblk` and `blkid`; a disk that was not connected, or a locked LUKS container, proves nothing. Never fails the installation. The same code as in
  kiro-calamares-config-next (`bd5c15d`), tested there with complete installations in QEMU and twice on a real computer.
- Copied from kiro-calamares-config-next after complete installations from a Kiro-next ISO in QEMU and on picard (v26.12.31), with hibernate.
- systemd-boot keeps its default in the EFI variable `LoaderEntryDefault`, outside the disk. `forget_windows_default()` removes it only when it names Windows, and never fails the installation.

### Files Modified
- `usr/lib/calamares/modules/kiro_ntfscheck/main.py`, `usr/lib/calamares/modules/kiro_initcpio_hooks/main.py`
- `etc/calamares/modules/partition.conf`, `usr/lib/calamares/modules/kiro_bootloader/main.py`

## 2026.12.30

### What Changed
- `CLAUDE.md`: Calamares is built from our copy on GitHub (`kirodubes/calamares`), no longer from Codeberg.

### Files Modified
- see the lines above

## 2026.12.29

### What Changed
- **Tested: Windows is in the boot menu straight after the installation** (no code change). Full installations from a test ISO, v27.01.02: next to a real Windows 11 on picard with
  systemd-boot and a boot partition for Kiro alone, and in QEMU also GRUB, "Install alongside" and a Windows that was only half shut down. Windows' boot files stayed the same, both systems
  start from the menu, `kiro-audit` 0 FAIL. Tested later: an encrypted Kiro
  and BitLocker next to Windows in QEMU, and BitLocker with GRUB on a real computer (2026-12-30).

## 2026.12.28

### What Changed
- **After a reinstall the computer has a boot entry of its own again.** The entry of the erased installation stayed in the firmware, so GRUB said
  "already registered" and made none for the new one. systemd-boot left its old entries behind.
- **Windows is in the boot menu straight after the installation.** New step in `kiro_final`: it runs `kiro-windows-menu --auto` in the new system, so a Windows with its own EFI partition gets
  its line in systemd-boot (and Limine) before the first start. Skipped when the ISO's kiro-system-files is older than 26.12-37; never stops an installation (60 s limit, no keyboard input).
  Tested from the live system on an installed Kiro with a pretend Windows, then with full installations (see 2026.12.29). File: `usr/lib/calamares/modules/kiro_final/main.py`.

### Technical Details

- `clean_dead_firmware_entries()` and `ensure_firmware_entry()` in `kiro_bootloader`, copied from kiro-calamares-config-next after two complete
  installations over each other from a Kiro-next ISO (v26.12.29).

### Files Modified

- `usr/lib/calamares/modules/kiro_bootloader/main.py`, `tests/test-firmware-entries.py`

## 2026.12.26

### What Changed
- **A new picture on the Welcome page:** the K in front of the Xfce and Ohmychadwm desktops.
- **A new install slideshow with real pictures** (60 slides, was 26). It opens with the desktop being installed; the free Gaming
  Tweak Tool, Gaming Tweak Tool Premium, the 230 themes, all 22 KiroTux desktops and the wallpaper packs follow. A QR code opens the Ko-fi shop on
  a phone. In the 13 languages.
- **Forward and back in the slideshow are visible now:** arrows at both sides and a counter. Before, only a right click went back. A click gives the
  new slide its full ten seconds.
- **Two shows from the same slides:** Discover shows everything; during the install 14 slides help people get to know their new system.
- **The Discover button draws attention:** a soft glow until the first click, and during the install the slides point to it.
- **Free or with a donation is clear on every slide:** tabs at the top show it and jump to the other half; first everything that is free, then what comes with a donation.
- **Our own work gets its place:** ATT with all its pages, Streamline, Celestial and Arc themes, Surfn and Neo-Candy icons, Kiro Keybindings, Kiro ISO Builder,
  Kiro Assistant (needs your own Claude account), the 22 paintings, Kiro News.
- **The slideshow can be paused**, with a button next to the counter or the space bar.
- **Kiro and KiroTux side by side** on one slide: Kiro is free with Xfce and Ohmychadwm, KiroTux comes with a donation, 22 desktops and Premium apps.
- **The comparison table of the website** (desktop, size, looks, apps, installer, encryption, cost) as a slide. Change both together.
- **All 22 KiroTux desktops in full size**, a slide each in Discover. During the install an overview shows them small; a click opens one large.
  X, Escape or a click on the large picture goes back.
- **A slide about the AUR check** (paru and yay look at every AUR package before it is built) with a real picture, one about Kiro-NixOS (with a donation), a real Plank dock and pamac.
- **A "Discover Kiro" button in the side menu** opens the slideshow in its own window, on every page, also before the install (Erik's idea).
  Escape closes it. In the 13 languages. The side menu is our own QML now (`sidebar: qml`), with the look of the old one.
- **Newer AMD microcode in the installer:** 20261224 instead of 20261124.
- **A "Discover Kiro" icon on the live desktop** and in the live menu shows the same slides without the installer (`/usr/bin/kiro-discover`, Erik's idea).
  Gone after the install, with this package.

### Technical Details
- `DiscoverWindow.qml` loads `show.qml` only while it is open. `show.qml` imports the slideshow parts by folder: the side menu's QML engine does not know
  `calamares.slideshow`. Tested in a VM: button, arrows, keys, Escape, change of language.
- Pictures in `branding/kiro/slides/`, sizes follow the window. No `QtQuick.Effects`: it draws nothing on a live system without 3D (virtual machines).
- A new KiroTux edition needs a line in `editions` in `show.qml` and a `mini-<id>.jpg`.

### Files Modified
- `etc/calamares/branding/kiro/show.qml`, `slides/` (new), `lang/`, `CLAUDE.md`
- `etc/calamares/packages/` (`amd-ucode`, by `up.sh`)

## 2026.12.23

### What Changed
- **Manual partitioning warns about a wrong file system right away.** `/` should be ext4, btrfs or xfs, and the EFI partition
  FAT32. Another choice now gives a warning that names the mistake before the install starts; the user can still continue.

### Technical Details
- `directoryFilesystemRestrictions` in `partition.conf`, the same block the KiroTux installer already uses. The code reads
  `directory:` for every entry, `efi` included; upstream's comment (`mountpoint:`) is wrong.
- Tested on the v26.12.23 ISO (build 16:45): f2fs for `/` and ext4 for `/boot/efi` both warn. The warning is not translated.

### Files Modified
- `etc/calamares/modules/partition.conf`, `CHANGELOG.md`

## 2026.12.19

### What Changed
- **The installer knows the xmonad edition.** `kiro_displaymanager` matches `/usr/bin/kiro-xmonad-session` →
  `kiro-xmonad` before the generic xmonad entry, so an install with kiro-xmonad logs in to Kiro's session (which creates
  and compiles the config) and not to the hidden upstream one.

### Files Modified
- `usr/lib/calamares/modules/kiro_displaymanager/main.py`

## 2026.12.18

### What Changed
- **The Hyprland slide in the install slideshow no longer says "Two ISOs".** There are four KiroTux Hyprland ISOs
  now; the line reads "Four ISOs: with Caelestia, DankMaterialShell, Impasto or Noctalia." Same fix as in the KiroTux
  installer (kirotux-calamares-config 26.12-46). The Niri slide keeps "Two ISOs", which is still true.

### Technical Details
- One new string in `show.qml`, its 13 translations reused from kirotux-calamares-config, `lrelease` 95 finished, 0
  unfinished. lupdate also refreshed stale `<location line=...>` numbers in the `.ts` files (no text change).

### Files Modified
- `etc/calamares/branding/kiro/show.qml`, `etc/calamares/branding/kiro/lang/calamares-kiro_*.ts` and `.qm`,
  `CHANGELOG.md`

## 2026.12.17

### What Changed
- **A Kiro tiling WM installed on its own logs into its Kiro session, not the plain upstream one** (from the KiroTux
  installer, kirotux-calamares-config 26.12-44). On an ISO whose only desktop is awesome, bspwm, herbstluftwm, i3,
  leftwm or qtile (a one-edition KIB build), the installer set the WM's upstream entry as the default login, which
  the kiro-<wm> package hides and which never creates a missing config. The default is now `kiro-<wm>`.
- **dusk gets a default session at all:** it was missing from the table; it now matches Kiro's own `dusk.desktop`.
- Tested on the KiroTux i3 ISO (QEMU, 2026-12-17): installer log `selected DE kiro-i3`, SDDM `Session=kiro-i3`,
  the login started `kiro-i3-session`, kiro-audit 133/0/0. That test counts as the -next run, so production and
  -next get it together.

### Technical Details
- `kiro_displaymanager` takes the first entry of `desktop_environments` whose program and session file exist; each
  `DesktopEnvironment('/usr/bin/kiro-<wm>-session', 'kiro-<wm>')` sits right above its generic WM line, so the
  existing order (kiro-xfce first, then ohmychadwm, then the rest) still decides on multi-edition ISOs.
  herbstluftwm's wrapper is `kiro-hlwm-session` with `kiro-herbstluftwm.desktop`.

### Files Modified
- `usr/lib/calamares/modules/kiro_displaymanager/main.py`

## 2026.12.15

### What Changed
- **The Windows partition check speaks the chosen language too** (from -next 626222d; its NVIDIA line
  is now the "Checking the graphics driver" below).
- **KiroTux installer bug fixes ported** (Erik's rule: a fix that passed a KiroTux test round goes to Kiro
  production and -next at once; tested in the kirotux-awesome v26.12.15 rounds on VMs, riker, picard and msi).
  KiroTux-only features (Extras page, boot-loader choice with Limine, KiroTux names, GRUB note, faster GRUB unlock)
  stay KiroTux.
  - **Every installer step speaks the chosen language.** `kiro_before` ("Preparing the installation"),
    `kiro_remove_nvidia` ("Preparing the graphics drivers"), `kiro_final` ("Finishing the installation"),
    `kiro_strip_secrets`, `kiro_ucode`, `kiro_kernel` and `kiro_displaymanager` showed English (or a docstring such
    as "Execute CPU microcode configuration.") under the progress bar; now 14 languages.
  - **chwd no longer claims "Installing the NVIDIA driver"** on machines without one: the line is "Checking the
    graphics driver" (it shows before the module knows the `driver=` mode or the card).
  - **"Swap (no Hibernate)" really means no hibernation.** The installed system still got `resume=` and the login
    screen offered Hibernate. Now only "Swap (with Hibernate)", "Swap to file" and manual partitioning set up resume;
    with "no Hibernate" a sleep drop-in switches hibernation off.
  - **"Swap to file" can hibernate, on BIOS and UEFI:** the boot line gets `resume=` and `resume_offset=` for the
    swap file. Before, BIOS refused hibernation and UEFI relied on systemd's EFI variable. If the offset can't be
    read the install goes on without it (warning in the log).
  - **No busybox `resume` / `openswap` hooks in a systemd initramfs** (new step `kiro_initcpio_hooks`): mkinitcpio
    warned about them; sd-encrypt and systemd-hibernate-resume do the work.
  - **Old btrfs devices are forgotten before partitioning** (`btrfs device scan --forget`), so a retried install over
    an earlier btrfs doesn't trip over stale device entries.
  - **`liveuser` and `builduser` can't be chosen as user names.**
  - The calamares / calamares-next packages get the matching engine fixes (KIRO-PKG-BUILD-CALAMARES eb3ab28: no
    "Cannot enable systemd unit" for an absent optional unit, 4K-aligned LUKS partitions, spaces in the EFI-size
    warning, Dutch wording).

### Technical Details
- Port from kirotux-calamares-config (2026.12.15), piece by piece, not file by file: Kiro keeps its own
  `kiro_final` (GRUB removal by `loader.conf`, SDDM session preselect, tuned pin) and `kiro_displaymanager` session
  list. Not ported: `kiro_luks_pbkdf` (marked KiroTux-only), Limine code, title plugin, `GRUB_DISTRIBUTOR`.
- `pretty_name()`: a `PRETTY` table per module with the `gettext_languages()` lookup (full locale, then language,
  English fallback); `kiro_strip_secrets` had an English-only `pretty_name()`. `kiro_packages` and `kiro_bootloader`
  keep upstream's gettext names.
- `kiro_bootloader`: `_want_resume()` reads `partitionChoices.swap` (none/small/suspend/file); resume= for a swap
  partition only for `suspend` or when no choice is stored (manual). `strip_grub_resume()` removes the resume= that
  upstream `grubcfg` wrote into `/etc/default/grub`. The encrypted swap is still unlocked at boot (`rd.luks.uuid`).
- `_swapfile_resume_params()` (cached) only for `swap == "file"`: offset in pages from `btrfs inspect-internal
  map-swapfile -r /swap/swapfile` (btrfs) or `filefrag -s -v /swapfile` (ext4/xfs); device `UUID=<root>` or
  `/dev/mapper/<luksMapperName>` on LUKS. `get_kernel_params()` appends them (systemd-boot);
  `set_grub_swapfile_resume()` appends them to `GRUB_CMDLINE_LINUX_DEFAULT`, so grub-mkconfig keeps them.
- `kiro_final`: with `small`, `/etc/systemd/sleep.conf.d/10-kiro-no-hibernate.conf` (`AllowHibernation=no`, also
  hybrid sleep and suspend-then-hibernate), so logind reports CanHibernate=no.
- `kiro_initcpio_hooks` runs between `initcpiocfg` and `initcpio` (initramfs built once) and rewrites `HOOKS=(…)` in
  the target's `/etc/mkinitcpio.conf` only when it holds `systemd` (`useSystemdHook: true` here); a busybox
  initramfs keeps both hooks. Never fatal.
- `kiro_ntfscheck`: `_forget_btrfs_devices()` first in `run()`; a non-zero exit (no btrfs module) is a debug line.
- Checked: ruff (120) and py_compile clean; dry run with a stub `libcalamares` (en, nl_BE, pt_BR, zh_CN, sv → English
  fallback; HOOKS rewrite systemd vs busybox; drop-in only for `small`; GRUB line for small/suspend/file; filefrag
  offset on ext4 + LUKS).
- Production now equals -next apart from the package names (`kiro_final`, `kiro_packages.conf`) and the
  docs.

### Files Modified
- `etc/calamares/settings.conf`, `etc/calamares/modules/users.conf`, `etc/calamares/modules/services-systemd.conf`
  (comment)
- `usr/lib/calamares/modules/{chwd,kiro_before,kiro_bootloader,kiro_displaymanager,kiro_final,kiro_kernel,
  kiro_ntfscheck,kiro_remove_nvidia,kiro_strip_secrets,kiro_ucode}/main.py`
- `usr/lib/calamares/modules/kiro_initcpio_hooks/` (new), `CLAUDE.md`

## 2026.12.14

### What Changed
- **Encrypted installs with systemd-boot no longer put the disk key on the EFI partition (security).** The
  Calamares step luksbootkeyfile builds a key file into the initramfs so the passphrase is asked once. With
  systemd-boot (and Limine) the initramfs sits on the unencrypted EFI partition, so anyone with the machine could
  copy the key and unlock the disk (found on the Yoga test install: the key was in both initramfs images on the
  vfat ESP). New `luksbootkeyfile.conf` tells upstream's fix (#2551, in the calamares packages from the 2026-12-14
  fork sync) which bootloader is used: no key file for systemd-boot/Limine, crypttab says `none` and the initramfs
  asks the passphrase at boot. GRUB keeps the key file (its initramfs stays inside the encrypted disk).
- **No more `/var/log/Calamares-install.json` on installed systems** (Erik: "lets just remove the data"). It was a copy
  of the installer's settings, world-readable, with the user's password only obscured (kiro_strip_secrets has blanked
  it since 2026-11-09) and nothing reads it. preservefiles now keeps only `/var/log/Calamares.log`, which names the
  password jobs but never a password (checked on a KiroTux XFCE install).

- **Encrypted btrfs boots** (Erik: "Now", "On all"). An encrypted btrfs root reaches GlobalStorage as fs `Btrfs`;
  `kiro_bootloader`'s `is_btrfs_root()` compared exactly, so the boot line lost `rootflags=subvol=@` and the system
  dropped to emergency mode (seen on KiroTux, Yoga laptop). Kiro offers encryption only through Manual partitioning,
  where the same happens. The fstab side is patch 0006 in the calamares packages (KIRO-PKG-BUILD-CALAMARES).

### Technical Details
- `is_btrfs_root()` / `is_zfs_root()` compare `partition["fs"].lower()`.
- `preservefiles.conf`: the `from: config` entry is gone. `kiro_strip_secrets` stays in the job list: it finds no file
  and logs "nothing to strip". Existing installs are cleaned by kiro-system-files' pacman hook (e078aef).

### Files Modified
- `etc/calamares/modules/luksbootkeyfile.conf` (new: `efiBootLoader: systemd-boot`, Kiro's UEFI default)
- `etc/calamares/modules/preservefiles.conf`, `usr/lib/calamares/modules/kiro_bootloader/main.py`, `CHANGELOG.md`

## 2026.12.11

### What Changed
- **Windows Fast Startup guard (new job `kiro_ntfscheck`, first install step):** with "Install alongside" or manual
  partitioning, a Windows partition that is hibernated (Fast Startup), not cleanly unmounted or scheduled for a disk
  check stops the install before anything on the disk changes, with a message in the user's language (13 + English):
  turn off Fast Startup, shut down, run the installer again. Erase disk and Replace a partition are not checked.
- **More logos in the slideshow (Erik liked the Office slide's logos).** Software slide: Chaotic-AUR. ArchLinux
  Tweak Tool slide: ATT's icon. Rollback slide: Timeshift + Btrfs Assistant, with a new line "On btrfs? ATT → Btrfs
  sets up Snapper with Btrfs Assistant." (ATT's Btrfs page installs snapper, snap-pac and btrfs-assistant).
- **Pure Arch slide: the Arch Linux logo** (Wikimedia Commons "Arch Linux \"Crystal\" icon", the blue Arch mark).
- **Hyprland, Niri and Wayfire slides: their own logos** (Hyprland and Niri from Wikimedia Commons, Niri recoloured
  white so it shows on the dark slide; Wayfire from wayfire.org).
- **Security slide: a firewall icon** (flame in front of a wall, from the Surfn icon theme; firewalld has no logo
  of its own and its own glossy brick-wall icon looked dated).
- **Hardware slide: a memory-stick icon** (Surfn `hardinfo2`), with no caption. Its caption would be the
  English word "Hardware", which would stay untranslated, so the logo row now hides a caption when `name` is empty.
- **Learning slides (Open & teachable, Learn & grow, Learn as you go): a graduation cap** (Papirus
  `applications-education`), with no caption.
- **Archlinux-logout slide: a Kiro icon of its own** (Erik: "we need our own icon"). A white power ring with a
  "k" as the power line, on a Surfn-style disc in the Kiro sky-to-emerald gradient. It replaces nothing on the
  system: the app still ships its red icon.
- **Alacritty-, Fish- and Fastfetch-tweak-tool slides: a Kiro icon family.** A white `>_` prompt on a flat
  Surfn disc, one colour per tool (orange, blue, purple), with its own mark: sliders, a fish, info bars.
  Flat, not gradient: gradients are for neo-candy, and the slideshow follows Surfn (Erik).
- **Performance slide: a speedometer** in the same flat Surfn style, white gauge on a green disc (`#2fb36b`).
- **Design slide: a painter's palette** in the same flat Surfn style, a white palette with four paint dots on an
  amber disc (`#f0a020`).
- **Desktop slide: a monitor with tiled windows** in the same flat Surfn style, on an indigo disc (`#5b5fc7`).
- **Captions only where they add something:** the Hyprland, Niri and Wayfire logos no longer repeat the slide title under the logo. A name now shows only when the title doesn't already say it (Chaotic-AUR, the office suites, Timeshift, Btrfs Assistant, firewalld, Arch Linux, ATT); symbols and the tweak-tool icons stay without one.
- **KiroTux Premium slide: the premium gems.** The premium apps now share one brand icon, a white cut gem on a flat disc in each app's colour. The slide shows the Hyprland (cyan), Niri (rose) and Wayfire (fire red) gems, captioned, matching its line "One for each window manager: Hyprland, Niri and Wayfire."
- **New "Office" slide in the installer slideshow, with the LibreOffice, OnlyOffice and WPS Office logos.** No Kiro
  ISO carries an office suite, and an office study of 13 other distros (Kiro-HQ) showed buyers expect one or a
  choice. ATT's Office page already installs all three, plus mail, editors and PDF tools. The slide, right after
  the ATT slide, says so: "Pick LibreOffice, OnlyOffice or WPS Office in ATT → Office." Translated in all 13
  languages, using ATT's own name for the page (Kantoor, Bureautique, Ofimática…).

### Technical Details
- `kiro_ntfscheck` reads `partitionChoices.install` from GlobalStorage (set by the partition page). Manual checks every
  NTFS partition except on removable/USB disks (which partitions a manual layout touches is only known inside the
  partition job). Per partition `ntfs-3g.probe --readwrite` (exit 13 corrupt, 14 hibernated, 15 unclean), then
  `ntfsresize --info --no-action` for "scheduled for check". ntfsresize alone is not enough: tested on NTFS images,
  it resizes a volume with a `hibr` hiberfil.sys without a word, so Windows would resume onto a changed disk. Messages
  live in the module (Python jobs only get the `calamares-python` gettext domain), picked from `gettext_languages()`.
  ntfs-3g is on the ISO. Same module as kirotux-calamares-config (developed and tested there 2026-12-11), straight to
  production on Erik's call, mirrored into kiro-calamares-config-next.
- Logos `logo-chaotic-aur.png` (aur.chaotic.cx), `logo-archlinux-tweak-tool.png` (ATT's own icon),
  `logo-timeshift.png` (128 px icon from the timeshift package, scaled to 256) and `logo-btrfs-assistant.png`
  (Arch btrfs-assistant 3.1.0). Snapper has no logo of its own, so Btrfs Assistant stands in. They use the same
  `logos` row as the Office slide. 1 new string, translated in 13 languages (ATT keeps "Btrfs" untranslated).
- `KiroSlide` gains an optional `logos: [{ name, image }]` property: a `Row` + `Repeater` of 256 px PNGs
  (`masterHeight * 0.12`) with a caption, drawn under the divider. It is `visible: logos.length > 0`, so a
  `Column` skips it and every other slide renders as before (checked with an offscreen render).
- Logos: LibreOffice = the Writer icon (`libreoffice-writer.svg`, Erik's pick over the grey start-center page);
  OnlyOffice = the ONLYOFFICE symbol (Wikimedia Commons); WPS = `wps-office2023-kprometheus.png` from the
  `wps-office` package.
- 5 new strings, `lupdate` + `lrelease`; 0 unfinished, 0 obsolete.

### Files Modified
- `usr/lib/calamares/modules/kiro_ntfscheck/{module.desc,main.py}` (new), `etc/calamares/settings.conf`
- `etc/calamares/branding/kiro/logo-chaotic-aur.png`, `logo-archlinux-tweak-tool.png`, `logo-timeshift.png`,
  `logo-btrfs-assistant.png` (new)
- `etc/calamares/branding/kiro/logo-arch.png` (new)
- `etc/calamares/branding/kiro/logo-hyprland.png`, `logo-niri.png`, `logo-wayfire.png` (new)
- `etc/calamares/branding/kiro/logo-firewalld.png` (new)
- `etc/calamares/branding/kiro/logo-hardware.png` (new)
- `etc/calamares/branding/kiro/logo-learning.png` (new)
- `etc/calamares/branding/kiro/logo-archlinux-logout.png` (new)
- `etc/calamares/branding/kiro/logo-alacritty-tweak-tool.png`, `logo-fish-tweak-tool.png`,
  `logo-fastfetch-tweak-tool.png` (new)
- `etc/calamares/branding/kiro/logo-performance.png` (new)
- `etc/calamares/branding/kiro/logo-design.png` (new)
- `etc/calamares/branding/kiro/logo-desktop.png` (new)
- `etc/calamares/branding/kiro/logo-premium-hyprland.png`, `logo-premium-niri.png`, `logo-premium-wayfire.png` (new)
- `etc/calamares/branding/kiro/show.qml`
- `etc/calamares/branding/kiro/office-libreoffice.png`, `office-onlyoffice.png`, `office-wps.png` (new)
- `etc/calamares/branding/kiro/lang/calamares-kiro_*.ts` / `.qm` (13 languages)
- `CLAUDE.md` (slideshow note)

## 2026.12.10

### What Changed
- **The installer slideshow says up front that every desktop is one ATT click away.** A reviewer took the Xfce +
  Ohmychadwm ISO to mean "you cannot install the desktop of your choice". The Desktop slide moves from slide 14
  (about 2 min 10 s into the install) to slide 2, and its second line now reads "Want Plasma, GNOME, Cinnamon or a
  tiling WM? Pick any of 29 desktops in ATT after install."

### Technical Details
- Mirrored from kiro-calamares-config-next (`db80ae7`) on Erik's go without a test install: text only. The
  slideshow files were identical in both repos before the change, so they were copied over.
- `show.qml`: the Desktop `KiroSlide` block now follows the title slide; the other slides keep their order.
- The new string is translated in all 13 `lang/*.ts` (same wording as the website's download card) and the
  `.qm` files are rebuilt with `lupdate` + `lrelease`.

### Files Modified
- `etc/calamares/branding/kiro/show.qml`
- `etc/calamares/branding/kiro/lang/calamares-kiro_*.ts` and `.qm` (13 languages)

## 2026.12.08

### What Changed
- **Installed systems default to "Kiro Xfce"**: kiro-xfce now ships its own session (promoted from
  kiro-xfce-nemesis) and hides the plain Xfce entry. Tested first in kiro-calamares-config-next (4ecffb3) on a
  -next ISO in a VM: Calamares picks kiro-xfce, SDDM preselects "Kiro Xfce", plain Xfce is not listed, login works.

### Technical Details
- `kiro_displaymanager`: `kiro-xfce` (`/usr/bin/kiro-xfce-session`) sits just before `xfce` in the priority list.
  `is_installed` needs both the session file and the executable, so an older kiro-xfce without them still gives
  `xfce`.
- Two docstring typos fixed; `.codespellrc` ignores the e-mail domain in the copyright header.

### Files Modified
- `usr/lib/calamares/modules/kiro_displaymanager/main.py`
- `.codespellrc`

## 2026.11.30

### What Changed
- **The normal NVIDIA boot entry now makes the login screen wait for the driver.** With `driver=nonfree` the chwd
  module skipped everything, so kiro-hwd never ran and SDDM's X server could start before the NVIDIA driver had
  loaded and crash ("Failed to read display number from pipe", a black screen; three riker installs on
  2026-11-30). It now runs `kiro-hwd drm-wait --no-initramfs` in the target: offline, nothing downloaded.

### Technical Details
- New `_drm_wait_for_baked_driver()` in `chwd/main.py`, called for `driver=nonfree` only. It runs
  `arch-chroot <root> kiro-hwd drm-wait --no-initramfs` when the target has `/usr/bin/kiro-hwd`; a failure is a
  warning, never a failed install. `drm-wait` does nothing without an installed NVIDIA driver or a GPU that needs it.
- The `initcpio` job comes right after `chwd` (settings.conf: chwd → initcpiocfg → initcpio), so the image is built
  once, without the kms hook on a desktop. No NVIDIA modules go into the initramfs (no early KMS; see
  kiro-hwd-nemesis 57b5b38).
- Needs kiro-hwd with `drm-wait` on the ISO (kiro-hwd 887fa6f). Proven first on kiro-calamares-config-next
  (ad0898c, eaf4b7f): riker fresh install with line 2, drm-wait ran, live files removed, 0 SDDM errors. `free` and `nonfreechwd` are unchanged
  (`kiro-hwd install` writes the same files on `nonfreechwd`).

- **kiro_final removes the live ISO's NVIDIA wait** (`71-kiro-live-nvidia-drm.rules`,
  `kiro-live-nvidia-drm.target`, `display-manager.service.d/10-kiro-live-nvidia.conf`, new in kiro-iso's
  airootfs). They only belong to the live session; installs get kiro-hwd's own files under other names.

### Files Modified
- `usr/lib/calamares/modules/chwd/main.py`, `usr/lib/calamares/modules/kiro_final/main.py`, `CHANGELOG.md`

## 2026.11.28

### What Changed
- **"Encrypt system" is harder to miss** (from kiro-calamares-config-next, after three passing test installs). On the
  Erase disk page the checkbox is now bold, larger and Kiro blue. With the Calamares Tweak Tool set to encryption on,
  it is already ticked; the passphrase is still asked.

- **NVIDIA auto-detect path: kiro-hwd is installed only when it is missing.** The chwd module ran
  `pacman -S --needed kiro-hwd` in the target every time. It now checks for `/usr/bin/kiro-hwd` first, so the
  `kiro-hwd-nemesis` twin on kiro-iso-next is kept; on this ISO nothing changes for users. Tested on riker with
  kiro-iso-next (`driver=nonfreechwd`, 2026-11-28: twin kept, driver + flip fix written, kiro-audit 143/0/0).

### Technical Details
- `partition.conf` gains `preCheckEncryption: false` (an upstream key; CTT sets it to `true` together with
  `enableLuksAutomatedPartitioning`). The branding stylesheet adds `#m_encryptCheckBox { font: bold 18px; color: #0195F7; }`.
- Both files are now identical to kiro-calamares-config-next. Tested there on 2026-11-28 (VirtualBox UEFI, kiro-iso-next):
  pre-ticked and easy to see, install went out as LUKS2.
- Pairs with calamares 0002/0003 (KIRO-PKG-BUILD-CALAMARES) and kiro-calamares-tweak-tool 26.11-03.

### Files Modified
- `etc/calamares/modules/partition.conf`, `etc/calamares/branding/kiro/stylesheet.qss`, `usr/lib/calamares/modules/chwd/main.py`, `CHANGELOG.md`

## 2026.11.27

### What Changed
- **Offline AMD microcode refreshed to 20261124-1** (from 20261019-1), the version Arch `[core]` released on
  2026-11-25. `kiro_ucode` installs the bundled package when the install has no internet, so without the refresh
  an offline install of the v26.12.01 ISO would have shipped October microcode to every AMD machine. Intel stays on
  20261110-1, still current in `[extra]`.

### Technical Details
- Swapped `etc/calamares/packages/amd-ucode-20261019-1-any.pkg.tar.zst` (+ `.sig`) for the 20261124-1 package and
  its signature; built as kiro-calamares-config 26.11-14 (2026-11-27 05:47) in kiro_repo, so the release ISO picks it up.
- The `kiro_ucode` never-downgrade guard still applies: when the target already has newer microcode, the bundle
  is left alone.

### Files Modified
- `etc/calamares/packages/amd-ucode-20261124-1-any.pkg.tar.zst` (+ `.sig`; 20261019-1 removed), `CHANGELOG.md`

## 2026.11.24

### What Changed
- **The systemd-boot menu uses the screen's highest text resolution** (`console-mode max` instead of `keep`), so it
  is sharp instead of the firmware's stretched default mode. CachyOS made the same switch in 2611 (#299).

### Technical Details
- One entry in `kiro_bootloader.conf` → `loaderEntries`, written to the installed system's `loader.conf`. UEFI
  installs only; GRUB/BIOS installs are not affected.
- Tested first in kiro-calamares-config-next (f75e382): UEFI install in the Kiro-next VirtualBox VM, menu centered
  and sharp. Promoted to production the same day on Erik's call so the kiro-iso build can test it on real hardware
  (riker); if a 4K screen or a laptop firmware shows tiny text or a garbled menu, set both configs back to `keep`.

### Files Modified
- `etc/calamares/modules/kiro_bootloader.conf`, `CHANGELOG.md`

## 2026.11.09

### What Changed
- The installer no longer leaves the login password in `/var/log/Calamares-install.json`. Calamares only
  XOR-obscures it (it reverses in one line), the file is world-readable on purpose so installs can be checked
  without sudo, and root uses the same password by default, so any local account could recover the root password.
  A new `kiro_strip_secrets` job blanks the values; the keys and true/false flags stay.
- Promoted from kiro-calamares-config-next after a VirtualBox install test: `password` and `luksPassphrase` were
  empty, kiro-audit 138 PASS / 0 WARN / 0 FAIL.

### Technical Details
- New Python job module runs right after `preservefiles` (which writes the file) and before `umount`. It walks the
  JSON recursively and blanks every non-empty string whose key contains `password` or `passphrase`, including
  `partitions[].luksPassphrase`.
- A read or parse error only logs a warning, so a log file can never fail the install at its last step.
- Installs made before this fix keep the old file; they are not cleaned up.

### Files Modified
- `usr/lib/calamares/modules/kiro_strip_secrets/main.py` (new)
- `usr/lib/calamares/modules/kiro_strip_secrets/module.desc` (new)
- `etc/calamares/settings.conf`
- `CLAUDE.md`
- `CHANGELOG.md`

---

## 2026.11.03

### What Changed
- Removed the five unused `calamares-default_*.ts` files from the branding `lang/` folder. Calamares never loaded
  them (wrong component name, never compiled); only `calamares-kiro_*.qm` is used.
- Better slideshow wording in all 13 languages after a second review by Copilot (gpt-6-luna): unnatural phrases, wrong terms and literal translations fixed (e.g. Dutch "een leraar in de doos", German "Lehrer in der Box", Russian and Polish word choice). German keeps the formal address Calamares itself uses.
- The install slideshow now speaks the user's language. Its slides were hard-coded English, so a German or
  Russian user read English during the whole install while the rest of Calamares (sidebar, buttons, progress) was
  already in their language. All 13 installer languages now cover it. Spotted on a German VirtualBox test install.
- The KiroTux slide was out of date: it only mentioned one Hyprland ISO with DankMaterialShell. It now names the five
  KiroTux ISOs, and is followed by one slide each for Hyprland, Niri and Wayfire and one for the KiroTux Premium
  settings app, so every edition gets seen during the install. Spotted on a French VirtualBox test install. Each of
  those four slides ends with the Ko-fi shop link (the already translated KiroTux-slide line).
- The "NVIDIA proprietary, auto-detect" boot entry now installs the driver with **kiro-hwd**, Kiro's own NVIDIA
  driver picker, instead of CachyOS chwd. It installs the open NVIDIA driver on Turing and newer cards and the
  580xx driver on Maxwell, Pascal and Volta. Kepler and older cards stay on the open nouveau driver; on a 470xx ISO,
  the "keeps nvidia" entry still keeps the baked driver.
- Same change as `kirotux-calamares-config`, where it was tested on a real RTX 2060 the same day: the driver was
  installed, built for both kernels, and the installed system booted on it.
- The NVIDIA auto-detect install no longer removes the NVIDIA driver only to put the same one back. When kiro-hwd
  picks exactly the driver the ISO already ships (the open driver on a Turing or newer card), the installer keeps
  it. That saves about 4 minutes of rebuilding the driver for both kernels. Found on a test box with an RTX 2060.
- That first version never kept the driver: it asked kiro-hwd before kiro-hwd was installed in the new system. Seen
  on a v26.11.03 Kiro ISO on the RTX 2060 test box, where the driver was still removed and rebuilt. The decision
  now happens in the NVIDIA step itself, right after kiro-hwd is installed. Same change as
  `kiro-calamares-config-next`, mirrored the same day on Erik's go.

### Technical Details
- Slideshow review: per language one Copilot call over the 102 `show`/bootloader strings; a fix was taken only when it kept every tag, entity and `%1`, then `lrelease`. Fixes are shared by source text across kirotux-calamares-config and the Kiro pair, applied only where the old translation was identical.
- `branding/kiro/show.qml`: 76 strings wrapped in `qsTr`; the `Kiro` wordmark, the `KiroTux` kicker and the app-name
  kickers stay plain. "Kirotux Hyprland Premium" on the KiroTux slide is now spelled "KiroTux". New
  `lang/calamares-kiro_<locale>.{ts,qm}` for 13 locales (76/76 finished each). Calamares already loads
  `calamares-kiro_<locale>.qm` for the `kiro` branding component, and `Slideshow.cpp` retranslates the slideshow
  engine on a language change, so `slideshowAPI: 2` follows the welcome-page choice.
- 71 translations come from `kirotux-calamares-config` (same strings, drafted by Claude per the HQ register rules,
  German in the formal address, like Calamares itself; checked live in German on a KiroTux ISO). The 5 Kiro-only lines (the
  Xfce/Ohmychadwm line and the KiroTux-on-Ko-fi slide) were translated here.
- Edition slides: 88 strings now (88/88 finished per `.qm`). The three Premium-slide strings reuse the
  `kirotux-calamares-config` translations; 11 new lines were translated here. Each claim matches the edition configs
  (Hyprland rounding/blur/animations, niri columns + `toggle-overview`, Wayfire cube/wobbly/blur plugins). The
  `Hyprland`/`Niri`/`Wayfire` kickers stay plain strings. "tilers" stays in the French Xfce line (Erik).
- `modules/chwd/main.py` (module name kept, so settings.conf is unchanged): runs `arch-chroot <root> kiro-hwd
  install` instead of `chwd --autoconfigure`. The CDN mirror lead, the full `-Syu`, the libxnvctrl drop (by the
  real package name, for 470xx/390xx ISOs) and the `/var/log/kiro-chwd-skipped.log` marker stay; the marker and
  warnings now point to `sudo kiro-hwd install`.
- The target is unpacked from the ISO's squashfs, so kiro-hwd is only there if the ISO ships it. The module first
  runs `pacman -S --needed kiro-hwd` in the chroot (from `[nemesis_repo]`; a no-op when present). If that fails,
  it puts libxnvctrl back if it dropped it, writes the skip marker and continues on the open driver.
- libxnvctrl after a successful run: `nvidia-settings` 615 (`[extra]`) no longer depends on libxnvctrl and kiro-hwd
  doesn't install it, so after an nvidia-open pick nothing brought back the libxnvctrl the module dropped, and
  XFCE's `xfce4-sensors-plugin` (which needs it) would be left without it. The module now checks
  `pacman -Q libxnvctrl` at the end and reinstalls it if it was dropped and nothing provides it. A 580xx pick keeps
  `libxnvctrl-580xx` (pulled by `nvidia-580xx-settings`), which provides it, so the drop that avoids the
  "libxnvctrl-580xx and libxnvctrl-615 are in conflict" stop still stands.
- `modules/kiro_packages/main.py`: `operation_try_remove` now skips a package that isn't installed in the target
  (`pacman -Q` first) instead of calling `pacman -R` on it. Before, every remove-list entry the ISO doesn't ship
  failed with "target not found", `num_retries` ran it a second time, and the install log got a false "Could not
  remove package" warning. Ported from `kirotux-calamares-config`, where it runs on every install.
- `modules/kiro_remove_nvidia/main.py`: on `driver=nonfreechwd`, `kiro_hwd_planned_packages()` runs
  `kiro-hwd install --dry-run` in the target and reads its `Package  <repo>/<name>` lines. If every installed
  NVIDIA stack package is in that set, removal is skipped; kiro-hwd's `--needed` install then only adds the rest
  (`nvidia-settings`, `opencl-nvidia`) with no DKMS rebuild. A failed dry-run, an empty plan (Kepler) or a
  different branch (580xx) removes the stack as before. `driver=free` is unchanged.
- Fix of the above: `kiro_remove_nvidia` runs before `chwd`, and the ISO doesn't ship kiro-hwd, so the dry-run
  exited 127 (command not found) and the stack was always removed (Calamares log, 10:10:43). The decision moved to
  `modules/chwd/main.py`: `_baked_nvidia_stack()` reads the stack before the upgrade, then after `pacman -S kiro-hwd`
  `_hwd_planned_packages()` runs the dry-run; subset → keep, else `_remove_baked_stack()` (`-Rns`) plus the
  libxnvctrl drop. The two early exits (failed `-Syu`, kiro-hwd not installable) remove the stack too, so a failed
  run still ends on the open driver. `kiro_remove_nvidia` now removes only on `driver=free`; its dry-run helper is
  gone. Checked with a stubbed libcalamares: Turing keep, 580xx remove, failed dry-run remove, failed upgrade remove.
- Verified on the RTX 2060 test box (v26.11.03 Kiro ISO, `driver=nonfreechwd`, `kiro-calamares-config` 26.11-07
  installed in the live session): `chwd: keeping baked NVIDIA packages, kiro-hwd picks them too`, the chwd job took
  7 s instead of 4 min 6 s, and the installed system runs nvidia-open 615.78.08 built for both kernels.

### Files Modified
- `etc/calamares/branding/kiro/lang/calamares-default_{ar,en,eo,fr,nl}.ts` (deleted)
- `CLAUDE.md`
- `etc/calamares/branding/kiro/lang/calamares-kiro_*.ts` + `.qm` (13 languages)
- `usr/lib/calamares/modules/kiro_remove_nvidia/main.py`
- `etc/calamares/branding/kiro/show.qml`
- `etc/calamares/branding/kiro/lang/calamares-kiro_{nl,de,es,fr,pt_BR,ru,hu,it_IT,tr_TR,pl,ja,zh_CN,ro}.{ts,qm}`
- `usr/lib/calamares/modules/chwd/main.py`
- `usr/lib/calamares/modules/kiro_packages/main.py`
- `CLAUDE.md`
- `CHANGELOG.md`

## 2026.10.18

### chwd removes the baked libxnvctrl by its real name

**What Changed.** A line-3 install (`driver=nonfreechwd`) from a 470xx ISO left `libxnvctrl-470xx` behind, with the warning "could not remove libxnvctrl; a legacy profile may conflict". On a card from another driver branch (for example Pascal on a 470xx or 390xx ISO), chwd's profile would then pull a conflicting `libxnvctrl-<branch>` and the driver install would fail, leaving nouveau. The open ISO was not affected: there the package really is called `libxnvctrl`. The log lines that said "keep the baked nvidia-open-dkms" now say "the baked NVIDIA driver", since the ISO may ship 580xx, 470xx or 390xx instead.

**Technical Details.** A pacman quirk, the same one behind the 390xx `kiro_remove_nvidia` abort: `pacman -Q libxnvctrl` resolves the provide (`libxnvctrl-470xx` provides `libxnvctrl`), but `pacman -Rdd libxnvctrl` does not. `_drop_baked_libxnvctrl` now asks `pacman -Qq libxnvctrl` for the real name and removes that. Found while VM-testing the new 470xx ISO option: line 2 kept the 470xx stack, and line 3 removed it and routed chwd to the virtualbox profile. Into both config packages at once. VM-tested the same day on a complete 470xx ISO (with xfce4-sensors-plugin), line 3: `chwd: removed libxnvctrl-470xx`, no warning, then the virtualbox profile. The cross-branch conflict itself still needs a real NVIDIA card from another branch.

**Files Modified.** `usr/lib/calamares/modules/chwd/main.py`, `usr/lib/calamares/modules/kiro_remove_nvidia/main.py`

### Installed SDDM preselects the ISO's default session

**What Changed.** In a YouTube review, an ISO built with the Kiro ISO Builder (XFCE + Awesome + Qtile, default
session XFCE) came up on the installed system with Qtile Wayland preselected in SDDM. `kiro_final` now writes the
ISO's default session into SDDM's `state.conf`, so the greeter's first boot shows the session the builder picked.
After that, SDDM remembers whatever the user logs into (`RememberLastSession=true`).

**Technical Details.** New `preselect_sddm_session()`, run right after the X11 keymap step:
- It reads `[Autologin] Session=` from the **live** `/etc/sddm.conf.d/kde_settings.conf`. `build-the-iso.sh`
  writes `default_session` there, already mapped (budgie → budgie-desktop, hlwm → herbstluftwm).
- It looks for that `.desktop` file on the target, `xsessions` first, then `wayland-sessions`.
- It writes `[Last] Session=<path>` to `/var/lib/sddm/state.conf` and chowns `/var/lib/sddm` to `sddm`.
- It also sets the target's `[Autologin] Session=`, which the displaymanager module had filled in from its own
  DE priority list, so autologin uses the same choice.

The cause: a fresh install had no `state.conf`, so the greeter fell back to the first entry of its session list,
and Wayland sessions are listed first. Built and tested in kiro-calamares-config-next (`6a43a25`), then promoted
here: two VM installs of a builder-made XFCE + Qtile ISO came up on XFCE, and after one Qtile login SDDM
remembered Qtile.

**Files Modified.** `usr/lib/calamares/modules/kiro_final/main.py`.

---

## 2026.10.11

### f2fs removed from the installer's filesystem choices

**What Changed.** The partition page no longer offers f2fs (ext4, btrfs, xfs remain; ext4 stays the default). On a
QEMU install with f2fs + "swap to file", SDDM took 1 min 32 s to appear: `swapon
/swapfile` hung, systemd killed it after 90 s, and everything up to `sysinit.target` waited on `swap.target`.
kiro-audit flagged the failed `swapfile.swap`. Few users pick f2fs, so it goes rather than being patched.

**Technical Details.** f2fs only takes a swapfile that was pinned (`f2fs_io pinfile set`) before its blocks were
allocated; otherwise the kernel migrates the whole file on every swapon. Calamares' `fstab` `create_swapfile`
handles btrfs (`chattr +C +m`, own subvolume) but nothing for f2fs, and our build sizes the file to RAM (8 GiB
here), so the migration never finishes. Not reported upstream (Codeberg/GitHub searched). `availableFileSystemTypes`
in `partition.conf` now lists ext4/btrfs/xfs. The f2fs line in `mount.conf` stays: it still mounts an existing
f2fs partition kept in manual mode.

**Files Modified.**
- `etc/calamares/modules/partition.conf`
- `CHANGELOG.md`

## 2026.10.08

### Installed root keeps the ArcDark Kvantum theme

**What Changed.** On an installed system, root had no Kvantum setting, so Qt apps run as root (Btrfs Assistant,
qt6ct) fell back to Kvantum's built-in theme instead of the ArcDark the user gets, until ATT had been started once.
`kiro_final` now removes only the live installer's KiroDark theme folder, and root keeps the ArcDark setting.

**Technical Details.** `kiro_final` copies `/etc/skel` to `/root` (which overwrites `kvantum.kvconfig` with skel's
`theme=ArcDark` from kiro-kvantum), then removes live-only paths. That list held `root/.config/Kvantum`, deleting the
whole folder including the fresh ArcDark config; it is now `root/.config/Kvantum/KiroDark`. Found by checking an
install from the v26.10.08 ISO (08:53 build) as user and root: GTK, qt5ct, qt6ct and dconf `prefer-dark` matched,
only root's Kvantum config was missing.

**Files Modified.**
- `usr/lib/calamares/modules/kiro_final/main.py`

---

## 2026.10.07

### What Changed
- **New KiroTux slide in the installer slideshow**, shown just before the closing "Enjoy Kiro"
  slide. It promotes KiroTux, Kiro on Wayland: a lean Hyprland + DankMaterialShell ISO with
  Kirotux Hyprland Premium. It points to `ko-fi.com/erikdubois/shop`.
- **The "Open & teachable" slide now separates the two.** "Free and open, always" became
  "Kiro: free and open, always. KiroTux: made possible by donations. No telemetry, no agenda."
- **Two more tool slides: Fish-tweak-tool and Fastfetch-tweak-tool**, after the
  Alacritty-tweak-tool slide. Both tools ship on the ISO but had no slide.

### Technical Details
- One `KiroSlide` (kicker / headline / three lines), the same component as the other slides.
  The URL is plain text because slideshow slides can't open links.
- Mirrored across `kiro-calamares-config` and `kiro-calamares-config-next`.

### Files Modified
- `etc/calamares/branding/kiro/show.qml`
- `CHANGELOG.md`

## 2026.10.05

### What Changed
- chwd module (`driver=nonfreechwd`): the pre-chwd `pacman -Sy` is now a full `pacman -Syu`. chwd installs
  `linux-headers` with its driver. On an ISO older than the repos those headers were newer than the installed
  kernel, so DKMS found no matching modules tree and built no NVIDIA driver. Upgrading first keeps kernel and
  headers in step. If the upgrade fails, chwd is skipped (with a `/var/log/kiro-chwd-skipped.log` breadcrumb)
  instead of risking that partial upgrade.

### Technical Details
- `_refresh_driver_mirrors()` now runs `-Sy --needed --noconfirm archlinux-keyring` then `-Su --noconfirm` and
  returns True only if both succeed. A failed sync counts as a failure too: `-Su` would otherwise "succeed"
  against stale DBs and chwd's own `-Sy` would bring the partial upgrade back.
- New `_stream_in_chroot()` pipes pacman output through `line_cb`, so Calamares shows progress during a long
  upgrade (kernel + mkinitcpio + DKMS). The old 180 s timeout is gone; killing pacman partway through a
  transaction is worse than waiting.
- The skip breadcrumb now tells the user to run `sudo pacman -Syu` before retrying `chwd --autoconfigure`.

### Files Modified
- `usr/lib/calamares/modules/chwd/main.py`

## 2026.10.04

### What Changed
- `chwd` module: the `driver=nonfreechwd` (auto-detect) boot entry now really installs legacy NVIDIA drivers.
  Before, on a Pascal card (GTX 1050 Ti), chwd picked `nvidia-dkms-580xx.prime`, pacman stopped on
  `libxnvctrl-580xx and libxnvctrl-615 are in conflict. Remove libxnvctrl? [y/N]`, the non-interactive run answered
  no, and the install finished on nouveau without showing an error. The module now removes the baked `libxnvctrl`
  before chwd runs.
- Ported from kiro-calamares-config-next (`b13a81c`) after a full install on the MSI GP73 passed: after first boot
  it ran `nvidia-580xx` 580.178.04 with PRIME offload working and suspend/resume clean.

### Technical Details
- `libxnvctrl` survives `kiro_remove_nvidia`'s `pacman -Rns` because `xfce4-sensors-plugin` depends on it.
  `_drop_baked_libxnvctrl` removes it with `pacman -Rdd` inside the chroot, only on `nonfreechwd` and only when it's
  installed. That's safe because `libxnvctrl-580xx` provides `libxnvctrl`, and current profiles pull it back in
  through `nvidia-settings`. If chwd still fails, the module reinstalls `libxnvctrl` so `xfce4-sensors-plugin` isn't
  left with a missing dependency on the nouveau fallback.
- The file is identical to the `-next` copy again.

### Files Modified
- `usr/lib/calamares/modules/chwd/main.py`

## 2026.10.03

### What Changed
- `kiro_remove_nvidia` now also removes **`libva-nvidia-driver`** (VA-API for NVIDIA, newly baked into open/580xx
  kiro-iso builds) on `driver=free` and `nonfreechwd` installs. It doesn't depend on `nvidia-utils`, so
  `pacman -Rns` of the driver stack left it behind. On `nonfreechwd`, chwd installs it again with its NVIDIA profile.
- `kiro_final` now removes `/etc/udev/rules.d/99-kiro-free-nouveau.rules`, the live-only rule kiro-iso uses to load
  `nouveau` on the `driver=free` boot entry.
- Ported from kiro-calamares-config-next after the kiro-iso-next ISO passed on an RTX 3070 desktop.

### Technical Details
- `nvidia_stack_from_names` matches `libva-nvidia-driver` by exact name next to the `nvidia-*-{dkms,utils,settings}`
  pattern, so it goes in the same single `pacman -Rns` transaction.
- The udev rule is added to the existing live-only `paths_to_remove` list. Installed systems have no `driver=` on the
  kernel cmdline, so a leftover rule would never fire; it's removed so live-session plumbing doesn't stay on installs.

### Files Modified
- `usr/lib/calamares/modules/kiro_final/main.py`
- `usr/lib/calamares/modules/kiro_remove_nvidia/main.py`

## 2026.10.01

### What Changed
- `kiro_final` now removes **`broadcom-wl-dkms`** from the installed system unless the machine actually has a
  Broadcom Wi-Fi card. The driver's only hardware match is `pci:v*d*sv*sd*bc02sc80i*`, meaning *any* vendor's PCI
  network controller of class 0280, which is how Intel, Realtek and MediaTek Wi-Fi cards identify themselves too.
  So udev loaded the proprietary `wl` module on nearly every install. Found on the real-metal NUC "mmc" (Intel
  Wireless 7265, v26.10.01): the kernel logged "You are using the broadcom-wl driver, which is not maintained
  and is incompatible with Linux kernel security mitigations", then `WARNING: … Unpatched return thunk in use`
  with a call trace, and marked the kernel tainted (P/O/E). Wi-Fi itself still worked through iwlwifi. The
  package's blacklist file also blocks the open Broadcom drivers (brcmfmac, brcmsmac, b43, bcma) on every machine.
- `kiro_final` now also removes GPU userspace drivers the machine can't use: `vulkan-intel` and
  `intel-media-driver` when there's no Intel GPU, `vulkan-radeon` when there's no AMD GPU. kiro-iso ships both
  Vulkan drivers (added 2026-10-01) so either GPU works live; an install keeps only its own vendor's, which saves
  up to ~62 MB.

### Technical Details
- New `has_pci_device(vendor, class_prefix)` (generalised from the first `has_broadcom_wifi()` the same day):
  scans the **live host's** `/sys/bus/pci/devices`, not the chroot's. Calamares runs on the hardware the
  installed system will boot on. Broadcom = `0x14e4` + `0x0280`.
- New "Broadcom wl cleanup" step after the VM cleanup (pacman lock already awaited), before the installer
  removes itself: Broadcom present → skip; otherwise `pacman -R --noconfirm broadcom-wl-dkms` in the target.
  Plain `-R`, not `-Rns`, so `dkms` stays for NVIDIA and VirtualBox modules. Logged in the kiro_final results table.
- The live ISO keeps the package, so Broadcom users still have Wi-Fi during the install.
- Promoted from kiro-calamares-config-next after an install test on mmc (12:11 -next ISO, UEFI). The Calamares log
  showed `Broadcom wl cleanup: SUCCESS (removed broadcom-wl-dkms)`; the package and its blacklist file were gone, `wl` was not
  loaded, `/proc/sys/kernel/tainted` = 0, dkms was kept, iwlwifi scanned networks, and kiro-audit gave 132/0/0. The
  Broadcom keep-it path is checked by code review only; no Broadcom machine was available.
- New "GPU driver cleanup" step right after it: Intel = `0x8086`, AMD = `0x1002`, class prefix `0x03`, which
  covers VGA (0300), 3D (0302) and display (0380) controllers; the Yoga 510's Radeon R5 M330 reports as 0380.
  Plain `-R`, so `mesa` and the Vulkan loader stay.
- Promoted from kiro-calamares-config-next after two installs from the 18:07 -next ISO: Yoga 510 (Intel + AMD)
  logged "GPU driver cleanup: SKIPPED (all drivers match the hardware)" with ANV + RADV in `vulkaninfo`; picard
  (Intel only) logged "SUCCESS (removed vulkan-radeon)", kept `vulkan-intel` + `intel-media-driver`, taint 0.

### Files Modified
- `usr/lib/calamares/modules/kiro_final/main.py`
- `CLAUDE.md`

## 2026.09.28

### What Changed
- Installer slideshow: desktop count **30 → 29**, Wayland sessions **15 → 14**. Miracle has been
  dropped from Kiro — `mir` broke on the boost 1.92 soname bump and can no longer be rebuilt (its
  `wlcs` build dependency is gone), so `kiro-miracle`, `miracle-wm-git` and `mir` left nemesis_repo
  and ATT's Wayland page.
- Added `ruff.toml` pinning ruff to the classic rule set (ruff 0.16 widened its defaults and the
  pre-commit hook began failing on untouched code), and fixed the 8 classic findings it still reported.

### Technical Details
- The count is ATT's two lists, counted from source: `desktopr.py` `desktops` (15) + `wayland.py`
  `WAYLAND_WMS` (now 14) = 29.
- Lint fixes are behavior-neutral dead code inherited from upstream Calamares: an unused `progress_match`
  regex and its `import re` in `kiro_packages`, a stray semicolon in `run_xbps`, unused `as e` bindings in
  two test scripts, and a `noqa: F401` on the test's `toml` availability import.

### Files Modified
- `etc/calamares/branding/kiro/show.qml`
- `ruff.toml` (new)
- `usr/lib/calamares/modules/kiro_packages/main.py`
- `usr/lib/calamares/modules/kiro_bootloader/tests/test-bootloader-efiname.py`
- `usr/lib/calamares/modules/kiro_displaymanager/tests/test-dm-greetd.py`

## 2026.09.12

### The installed system now boots the kernel the user actually booted live

Which kernel an installed Kiro defaults to was **incidental**. Three facts combined:
`/etc/os-release` ships `IMAGE_ID=kiro`, and Arch's
`/usr/lib/kernel/install.d/90-loaderentry.install` derives its sort-key from it, so **every**
kernel got the identical `sort-key kiro`; `kiro_bootloader.create_loader()` writes
`default <machine-id>*`, a glob matching every entry; and nothing carried the ISO's kernel
choice into the target at all — `kiro_kernel` stored `names[0]` from `sorted(glob(...))`,
alphabetical order, which no module read. The tie therefore fell to the version string.

With a `linux-cachyos` + `linux-zen` ISO that happened to pick cachyos, the intended primary.
It was luck: a pairing whose version strings sort the other way would boot the secondary kernel
by default, and the October `linux` + `linux-lts` pairing is exactly such a case.

`kiro_kernel` now resolves the kernel the **live session actually booted** and records it as the
primary. In the ordinary case that is the first kernel selected in the ISO builder, because the
live default boot entry is the primary one — so the builder's order is honoured. When a user
picks the *fallback* live entry because the primary will not boot on their hardware, the
installed system follows them there instead of defaulting back to the kernel that just failed.

### Technical Details

- **`kiro_kernel`**: new `booted_kernel_package()` reads `/usr/lib/modules/<uname -r>/pkgbase`.
  That file is Arch's own version → package mapping and the only reliable one: the plain `linux`
  package builds `<ver>-arch1-N`, a version string carrying no package name, so neither suffix
  matching nor a glob can identify it. Verified against all three shapes — `7.2.4-1-cachyos` →
  `linux-cachyos`, `7.2.4-zen2-1-zen` → `linux-zen`, `7.2.4-arch1-2` → `linux`.
- The resolved package is written to **`/etc/kiro/primary-kernel`** in the target and stored in
  globalstorage as `kiroKernel`, **replacing** the alphabetical `names[0]`. That closes a latent
  bug: for a `linux-zen linux-lts` pairing the old value named `linux-lts` as "primary" while the
  ISO's primary was `linux-zen`. It had no teeth only because nothing read the key; this change
  makes it the value everything reads.
- Falls back to `names[0]` with a warning if the booted package cannot be resolved or is not among
  the kernels found on the live medium.
- **`kiro_bootloader`**: new `set_grub_top_level()` writes
  `GRUB_TOP_LEVEL="/boot/vmlinuz-<primary>"` into `/etc/default/grub` before either
  `grub-mkconfig` call site. `/etc/grub.d/10_linux` moves that kernel to the front of the list,
  and since Kiro ships `GRUB_DEFAULT=saved` — which falls back to entry 0 until the user picks
  something — being first is what makes it the default. Rewrites rather than appends, so repeated
  runs cannot stack duplicate keys.
- The systemd-boot half is handled by `95-kiro-sort-key.install` in **`kiro-system-files`**.
  `create_loader()` is deliberately **unchanged**: the `default <machine-id>*` glob resolves to
  the first entry in sort order, so differentiating the sort-keys is enough.

### Verification

- **The load-bearing assumption was tested, not assumed.** `man 5 loader.conf` documents `default`
  only as "a glob pattern to select the default entry by id" and does not say which match wins.
  On a live two-kernel install, setting `sort-key kiro-0` on the zen entry and `kiro-1` on cachyos
  — with `loader.conf` untouched — moved zen to the top of `bootctl list` and marked it
  `(default)`. The glob is sort-order aware; the machine was restored to `sort-key kiro` after.
- An explicit `default <machine-id>-<version>.conf` was rejected: the entry id embeds the kernel
  version, so it would go stale on every kernel update and need a pacman hook to re-resolve.
- **The GRUB path was read out of `10_linux`, not assumed.** The variable `GRUB_TOP_LEVEL` feeds is
  called `reverse_sorted_list`, which invites the opposite conclusion — but "reverse" refers to
  `version_sort -r` (newest first), not to emission order: `for linux in ${reverse_sorted_list}`
  walks it forwards, and `grub_move_to_front` prepends. Because Kiro also sets
  `GRUB_DISABLE_SUBMENU: true`, the submenu branch at `10_linux:290` never fires and every kernel
  is emitted at top level in list order, so the primary is menu entry 0.
- **Correction, from the BIOS install on 2026-09-12.** An earlier draft of this entry reasoned from
  `grubcfg.conf`'s `GRUB_DEFAULT: "saved"` and `GRUB_DISABLE_SUBMENU: true`. Neither reaches the
  installed `/etc/default/grub`: that file is owned by the `grub` package, `grubcfg` runs with
  `overwrite: false`, and the installed copy carries `GRUB_DEFAULT=0` with no `GRUB_DISABLE_SUBMENU`
  at all. The real chain is simpler and stronger than the one described: `GRUB_DEFAULT=0` produces
  a literal `set default="0"` in `grub.cfg`, and entry 0 is the single top-level
  `menuentry 'kiro Linux'` that `10_linux` builds from the first kernel in its list — the one
  `GRUB_TOP_LEVEL` moves to the front. A submenu ("Advanced options for kiro Linux") is generated
  and holds every kernel; it does not affect which entry is 0.
- `set_grub_top_level()` is called unconditionally, including on systemd-boot installs. That is
  safe rather than sloppy: `grub 2:2.14-1` is on the ISO package list, so `/etc/default/grub` is
  always owned by the `grub` package and the function can never leave an unowned file behind to
  collide with a later `pacman -S grub`.

### Files Modified

- `usr/lib/calamares/modules/kiro_kernel/main.py`
- `usr/lib/calamares/modules/kiro_bootloader/main.py`

## 2026.09.12

### `kiro_final` no longer deletes the installed kernel's mkinitcpio preset

`kiro-audit` on a fresh **v26.09.12** install reported `FAIL linux.preset missing` (130 / 0 / 1).
The target had `/boot/initramfs-linux.img` and `linux-lts.preset`, but no `linux.preset` — so
`mkinitcpio -P` silently skipped the primary kernel and its initramfs could no longer be
regenerated.

**What Changed** — the `etc/mkinitcpio.d/linux.preset` entry is removed from `kiro_final`'s
`paths_to_remove` list, replaced by a comment recording why it must not come back.

**Why:** the entry predates the `kiro_kernel` module. It assumed `linux.preset` is always an
archiso live-only artifact and that the real kernel ships a differently-named preset (e.g.
`linux-cachyos.preset`). That assumption breaks on the default `kernel="linux linux-lts"` build,
where `linux` *is* an installed target kernel and `linux.preset` is its real preset.

### Technical Details

Install order is `unpackfs@rootfs` → `kiro_kernel` → `initcpiocfg` → `initcpio` → … → `kiro_final`:

1. `unpackfs` copies the airootfs in, bringing the live `etc/mkinitcpio.d/linux.preset` (210 b).
2. `kiro_kernel` removes the live artifacts **first**, then writes a real preset for every
   detected kernel — including `linux.preset`. Its inline comment already names this hazard;
   the module was correct and is unchanged.
3. `initcpio` runs `mkinitcpio -P`, which built from both presets (`Calamares.log`, 07:59:31:
   `Building image from preset: /etc/mkinitcpio.d/linux.preset`).
4. `kiro_final` then deleted that freshly written preset.

Because `kiro_kernel` has already cleaned up and regenerated by the time `kiro_final` runs, the
entry could only ever delete a legitimate file. `kiro_kernel` returns an error tuple when no
kernel is found, which aborts the install, so no safety-net path needs it — hence a deletion
rather than a new conditional.

Note on diagnosis: a bare-metal box appeared to pass this check, but its `linux.preset` was the
588-byte **stock Arch** file with an mtime *after* Calamares' deletion — Arch's
`90-mkinitcpio-install.hook` had regenerated it during a later kernel-touching transaction. The
defect was present there too; it had simply self-healed.

`etc/mkinitcpio.d/kiro` is still removed by `kiro_kernel` — no kernel is ever named `kiro`.

### Files Modified

- `usr/lib/calamares/modules/kiro_final/main.py`

---

## 2026.08.23

### Sidebar current-step colours restored (pre-3.4 branding keys renamed)

**What Changed**

The two branding keys that colour the *selected* step in the installer sidebar were still using
the names Calamares used before 3.4, so Calamares 3.4.2 did not recognise them and silently
dropped both colours. Every install logged:

```
WARNING: Unknown branding *style* entry "SidebarSelect"
WARNING:     ..  Unknown branding *style* entry "SidebarTextHighlight"
```

and the current step in the sidebar fell back to the application palette instead of the intended
cyan-on-white treatment. Renaming the keys makes the branding take effect again.

Found by `/kiro-check` against a real-metal install (Calamares.log lines 17-18), not by reading
source — the keys were syntactically fine and only the runtime warning exposed them.

**Technical Details**

- `SidebarTextHighlight` → `SidebarBackgroundCurrent` (keeps `#0EA5E9`) and `SidebarSelect` →
  `SidebarTextCurrent` (keeps `#FFFFFF`). Values are unchanged; only the key names move.
- The mapping is not guesswork: `Branding.h` declares exactly four `StyleEntry` values
  (`SidebarBackground`, `SidebarText`, `SidebarTextCurrent`, `SidebarBackgroundCurrent`), and
  `ProgressTreeDelegate.cpp` uses `SidebarTextCurrent` as the pen and `SidebarBackgroundCurrent`
  as the fill — so the cyan belongs on the background key and the white on the text key.
- `sidebar: widget` is in use, which is the code path `ProgressTreeDelegate` drives, so the fix
  applies to the shipped layout rather than only to a QML sidebar.
- The explanatory comment block above the `style:` section was rewritten to use the real key
  names (it had documented the dead ones) and now records that 3.4 renamed them.

**Files Modified**

- `etc/calamares/branding/kiro/branding.desc`

---

## 2026.08.22

### Hostname template reverted to the Calamares default

**What Changed**

The `hostname.template` key added earlier today is removed again, so Calamares falls back to its
built-in default `${first}-${product}` — the behaviour that shipped in every previous ISO.

The key was first set to `kiro-${cpu}`, which reads as if it names the processor but does not:
Calamares expands `${cpu}` to `QSysInfo::currentCpuArchitecture()` — the *architecture* — cleaned
to `x8664`, so every x86_64 machine on earth would have been offered the identical hostname
`kiro-x8664`. Switching to `${product}` was no better in practice: `guessProductName()` reads
`/sys/devices/virtual/dmi/id/product_name`, and most desktop boards ship the placeholder string
`System Product Name`, which cleans up to `kiro-systemproductname`.

Neither variant beat the stock default, so the key is gone rather than replaced. Removing it is
also the smaller surface: one less setting that has to stay correct against upstream.

**Technical Details**

- `etc/calamares/modules/users.conf` — the `template:` line under `hostname:` is deleted. The
  other two changes from this morning stay: `forbidden_names` is still the expanded
  `[ localhost, localhost.localdomain, local ]`, and the system-account `forbidden_names` list
  under `user:` is untouched.
- `${product2}` was considered and rejected — it is `QSysInfo::prettyProductName()`, the OS name,
  not the hardware.

**Files Modified**
- `etc/calamares/modules/users.conf`

### Calamares config pass against the CachyOS study (3 adopted, 7 rejected)

**What Changed**

Worked the full 10-item action list of `Kiro-HQ/STUDIES/CACHYOS-CALAMARES-STUDY.md`
to a close. Four items landed as config changes; six were deliberately rejected
(one of them because the study's claim was simply wrong). Nothing is left open.

- **ESP minimum size raised, 32MiB → 1024MiB.** `kiro_bootloader` installs
  systemd-boot and calls `kernel-install`, which puts the kernel and initramfs on
  the ESP. A 32MiB floor let Calamares accept a tiny pre-existing ESP (the classic
  100MB Windows dual-boot one), which then fails on install or on a later kernel
  update.
- **Per-filesystem mount options for ext4 / xfs / f2fs.** These previously fell
  through to a generic `defaults, noatime` — including ext4, which is the default
  filesystem. The btrfs entry is deliberately left unchanged
  (`defaults, noatime, compress=zstd`); see Technical Details.
- **`hostname.template: "kiro-${cpu}"`** so users who skip the field get a
  machine-specific name, and **`forbidden_names` expanded from `[root]` to 40
  entries**.
- **`screen` requirement added** to the welcome page's check list (warn-only).

**Technical Details**

- `forbidden_names` was built from Kiro's own reality rather than copied from
  CachyOS: `awk -F: '$3 < 1000 {print $1}' /etc/passwd` on an installed system,
  plus `nobody`. This is a UX fix, not a security fix — `useradd` already refuses
  an existing account, so the old behaviour was an install that failed partway
  through instead of a clear message on the users page.
- `screen` is a bare check name with no companion config key; Calamares compares
  the largest screen's `availableSize()` against branding's minimum window size.
  Kept out of `required:` on purpose — a cramped display should warn, not block an
  install the user can still drive.
- **The btrfs device-class split was tried and reverted; the btrfs line is
  unchanged.** CachyOS's block uses `nvmeOptions: [ compress=zstd:1 ]`, which is
  implemented only in their `cachyos-calamares-next` fork — stock Calamares does
  not read the key at all (absent from both `mount/main.py` and
  `mount.schema.yaml`), so it would have been silently inert. Falling back to
  `hddOptions`/`ssdOptions` with the same value in both branches is equally
  pointless: stock buckets solely on
  `/sys/block/<dev>/queue/rotational == 0` (`is_ssd_disk()`), so NVMe and SATA SSD
  share one bucket and the split resolves to exactly what the single line already
  said. Left as `options: [ defaults, noatime, compress=zstd ]` with a comment.
- **`@snapshots` is kept.** Briefly dropped, then reversed: ATT already depends on
  the subvolume being pre-staged — its snapper path (`functions.py:1790-1803`)
  detaches `/.snapshots`, lets `snapper create-config` run, then remounts
  `@snapshots` as the store. Calamares pre-stages, ATT consumes; that is not a
  half-state. snapper is still not shipped — Timeshift remains the snapshot tool.
- `hostname.template`/`${cpu}` and the welcome `screen` check were verified
  against stock Calamares source before being added, and both are supported.
- **`mount.conf` is authoritative for the installed system's fstab**, not
  `fstab.conf`: `mount` publishes `mountOptionsList` to global storage
  (`mount/main.py:392`) and `fstab` consumes it (`fstab/main.py:408`). Only
  `crypttabOptions` and `tmpOptions` remain live keys in `fstab.conf` — noted
  because Kiro's `fstab.conf` still carries `mountOptions`, `efiMountOptions` and
  `ssdExtraMountOptions`, which stock never reads. Left untouched this pass.
- Rejections worth recording: the bootloader chooser is **not** added to Calamares
  because kiro-calamares-tweak-tool already makes that choice pre-launch
  (`BOOTLOADERS = ("systemd-boot", "grub")`, written straight into
  `kiro_bootloader.conf`); mirror ranking is skipped because only the
  `driver=nonfreechwd` boot entry goes online and the shipped mirrorlist is
  already tier-1 geo-CDNs, which ranking can only make worse; the keyring retry
  loop is skipped because `pacman-key --populate` reads keyrings from local disk
  and is deterministic, unlike CachyOS's networked `pacman -Sy`.
- One study claim was **withdrawn as false**: `fstrim.timer`, `bluetooth.service`
  and `avahi-daemon` are all enabled, via `.wants` symlinks in the ISO's airootfs
  that `unpackfs` clones into the target. The original audit missed them because
  it was a content grep, and symlinks have no content to match.

### fstab.conf — remove three keys dead since 2021, add the required `tmpOptions`

**What Changed**

`fstab.conf` was validated against the real schema in
`/home/erik/DATA/code-berg-calamares-erik/src/modules/fstab/fstab.schema.yaml`
and was invalid four ways: it carried `mountOptions`, `efiMountOptions` and
`ssdExtraMountOptions` — none of which the module reads — and lacked
`tmpOptions`, which the schema marks required. The file is now
`crypttabOptions` + `tmpOptions` only and validates clean.

**Technical Details**

- All three keys were removed upstream in one commit, `03f2e4560`
  *"[mount,fstab] Move mounting logic to the mount module"* (2021-12-26), which
  replaced them with `global_storage.value("mountOptionsList")`. They were never
  reintroduced — `git grep` at HEAD returns 0 — so they had been inert for four
  years and eight months. Per-filesystem options come from `mount.conf` via the
  mount module; `fstab.conf` never had a say.
- Nothing warns about this: schema validation is CI-only
  (`ci/configvalidator.py`), and nothing in the C++ runtime validates module
  configs. Unknown keys are silently dropped, missing ones silently defaulted.
- `ssdExtraMountOptions: btrfs: discard=async,ssd` was **dropped rather than
  migrated** to `mount.conf`'s `ssdOptions`. It had never applied to any install,
  and continuous discard is the worse choice beside the periodic `fstrim.timer`
  Kiro already enables via airootfs `.wants` symlinks. No installed system
  changes behaviour.
- `mountOptions.btrfs` here carried `noautodefrag`, which `mount.conf` does not —
  a silent disagreement that `mount.conf` has been winning all along.
- `tmpOptions` is set to exactly the values Calamares was already falling back to
  internally (`fstab/main.py:224-238`: `tmpfs = ssd.get("tmpfs", True)`,
  `options = ssd.get("options", "defaults,noatime,mode=1777")`). **Behaviour is
  unchanged** — every SSD/NVMe install already got
  `tmpfs /tmp tmpfs defaults,noatime,mode=1777 0 0`; it is now a decision in the
  file rather than a default inherited from Calamares' source. The block is gated
  on the root disk being non-rotational, so spinning-disk roots get no `/tmp`
  line and systemd's `tmp.mount` applies.

**Files Modified**

- `etc/calamares/modules/fstab.conf`
- `etc/calamares/modules/partition.conf`
- `etc/calamares/modules/mount.conf` (ext4/xfs/f2fs entries + btrfs comment only)
- `etc/calamares/modules/users.conf`
- `etc/calamares/modules/welcome.conf`

---

## 2026.08.18

### Slideshow — correct the desktop count (13 → 30)
- **`etc/calamares/branding/kiro/show.qml`** — the ATT slide now reads
  "Swap between 30 desktops on demand." and the Desktop slide reads
  "30 desktops — 6 full DEs, 9 tilers, 15 Wayland sessions — on demand from ATT."
- **Why:** the old "13 desktops — 7 tilers, 6 full DEs" line predated both the
  two extra X11 tilers and ATT's whole Wayland tab. ATT ships two independent
  lists: `desktopr.py` (15 = 9 tilers + 6 full DEs) and `wayland.py`
  (15 sessions, all `ready`, served from `nemesis_repo`), so the real figure a
  stock Kiro install can reach is 30.

---

## 2026.08.15

### `kiro_bootloader` — surface `bootctl install` failures instead of crashing on `loader.conf`
- **`usr/lib/calamares/modules/kiro_bootloader/main.py`** — `install_systemd_boot()`
  now runs `bootctl install` through `subprocess.run(capture_output=True, text=True)`
  instead of `subprocess.call()`, warns with the exit code and stderr when it fails,
  and logs its stdout. A non-zero exit is deliberately **not** fatal on its own:
  new `systemd_boot_is_installed()` checks the ESP for `loader/` and an `.efi` under
  `EFI/systemd/`, and only when that postcondition fails is a
  `subprocess.CalledProcessError` raised. `create_loader()` additionally creates the
  `loader/` directory with `os.makedirs(..., exist_ok=True)` before writing
  `loader.conf`.
- **Why:** a real-hardware install (Intel, NVMe, systemd-boot, ESP on
  `/dev/nvme0n1p5` mounted at `/boot/efi`) failed at job 38/41 with
  `FileNotFoundError: '<root>/boot/efi/loader/loader.conf'`. `bootctl install`
  creates that directory, so it had clearly failed — but its exit code was
  discarded and its output went to Calamares' stdout rather than the log, so the
  real cause appeared nowhere in the 3766-line install log. The installer then
  ran on for two more `kernel-install` invocations before dying on an unrelated
  traceback. The failure is now reported at the point it happens and lands in the
  existing `subprocess.CalledProcessError` handler in `run()`, which shows the
  command, the exit code and the captured output to the user.
- **Why gate on the postcondition rather than the exit code:** `bootctl install`
  writes the ESP layout and *then* updates EFI variables, and can fail the second
  having completed the first (read-only efivarfs, quirky firmware, VMs). Those
  installs are bootable and used to succeed; failing them on exit code alone would
  have been a regression. Checking what bootctl actually left on the ESP keeps the
  new diagnostics without changing which installs pass.
- **Note:** this converts a misleading traceback into a named cause — it does not
  by itself repair the underlying `bootctl` failure, which is still unidentified.
- Fixed the pre-existing `aditional` → `additional` typo in a debug string
  (codespell).

### `kiro_ucode` — never downgrade microcode already present in the target
- **`usr/lib/calamares/modules/kiro_ucode/main.py`** — added
  `installed_version_in_target()` and `target_has_newer_or_equal()`, which compare
  the bundled package version against what the target already has using `vercmp`
  in the target env. `install_ucode_package()` skips the `pacman -U` when the
  installed version is equal or newer. `find_package_file()` now returns
  `max(files)` instead of an arbitrary `glob` result.
- **Why:** the same install log shows
  `warning: downgrading package intel-ucode (20260812-1 => 20260512-1)` — the ISO
  airootfs already ships current microcode, and the copy bundled in
  `/etc/calamares/packages` is three months older, so every Intel install was
  rolled back to May microcode. The guard makes an ageing bundle inert instead of
  destructive, which is durable in a way that periodically refreshing the blobs is
  not.
- **Still stale (now harmless):** `intel-ucode-20260512-1`,
  `amd-ucode-20260622-1` in `etc/calamares/packages/`.

---

## 2026.06.30

### `kiro_ucode` — bound the detection subprocesses with timeouts (install-hang fix)
- **`usr/lib/calamares/modules/kiro_ucode/main.py`** — added `timeout=` to the two
  detection calls that previously had none: `_detect_target_virt()`'s
  `chroot <target> systemd-detect-virt` (30s) and `detect_cpu_vendor()`'s
  `hwinfo --cpu` probe (60s, switched from `subprocess.getoutput` to a bounded
  `subprocess.run`). On timeout each falls back to its safe default — `"none"`
  (treat as bare metal) and `None` (skip microcode) respectively.
- **Why:** an install was observed wedged indefinitely at this module
  ("Execute CPU microcode configuration", 91%) in a KVM guest — ~1% vCPU, **zero
  disk I/O** for 12+ minutes. Zero disk writes means it never reached `pacman -U`,
  so it was stuck in detection. Both detection calls had no timeout, so a single
  wedged probe could freeze the entire installer with no recovery. The bounded
  fallbacks degrade to "do a little harmless extra work" instead of hanging forever.
- The `pacman -U`/`-R` paths (via `target_env_call`) are unchanged — they were not
  the offender (no disk activity), and the libcalamares chroot helpers don't accept
  a timeout. Bare-metal behaviour is unchanged in the normal (fast) case.

## 2026.06.26

### Default shell for the installed user: bash → fish
- **`etc/calamares/modules/users.conf`** line 33: `user.shell` changed from `/bin/bash` to
  `/bin/fish`. Calamares' standard `users` module passes this to `useradd -s`, so the human
  user created during install gets fish as their login shell.
- **Why:** make fish Kiro's default interactive shell out of the box. `kiro-fish-config` ships
  the matching `config.fish` into `/etc/skel/.config/fish/` and `depends=('fish')`, so config +
  binary are guaranteed present — full parity with the bash/zsh setup, no regression.
  `.bashrc`/`.zshrc` stay in skel so `tobash`/`tozsh` revert in one command. Root stays on bash.
- The `kiro_final` route (`chsh` after install) was rejected as the wrong layer — `users.conf`
  is the canonical knob. The `kiro_displaymanager` `useradd -s /bin/bash` (greeter system
  account) is intentionally left as-is; it is not the human user.
- **Paired with** the live-session half in **`kiro-iso`** (`airootfs/etc/passwd` liveuser →
  `/bin/fish`). Decision record: `KIRO-PROJECTS/kiro-iso/bash-to-fish-conversion.md`.

## 2026.06.24

### Propagate the chosen keyboard layout to Plasma Wayland (AZERTY fix)
- `kiro_final` now writes `XKBLAYOUT=` (+ `XKBMODEL`/`XKBVARIANT`) into the target's
  `/etc/vconsole.conf`, mirrored from the `Option "XkbLayout"` Calamares wrote to
  `/etc/X11/xorg.conf.d/00-keyboard.conf`. New `configure_x11_keymap()` helper, called as
  step 6, layout-agnostic (no hardcoding, no GlobalStorage threading).
- **Why:** Kiro Plasma is a **Wayland-only** edition. Calamares writes `KEYMAP=` (console) to
  `vconsole.conf` and the layout to `00-keyboard.conf`, but `systemd-localed` sources its X11
  layout from `vconsole.conf`'s `XKBLAYOUT=` — which was never written. Result: `localectl`
  reported X11 Layout `unset`, and KWin (Wayland) fell back to `us` regardless of the user's
  choice (e.g. Belgian/AZERTY came up QWERTY). Verified on a live VM.
- Runs for **all** editions (DE-agnostic) — harmless on the X11 editions (XFCE / tiling WMs),
  which already read the layout from `00-keyboard.conf`; it just keeps `localectl` consistent.
- **Paired with** `kiro-plasma-system-settings` shipping `/etc/skel/.config/kwinrc`
  `[Wayland] FollowLocale1=true` (KWin must be told to follow `locale1`). Both halves required.

## 2026.06.21

### Add the installed user to the `i2c` group
- `users.conf` `defaultGroups` now includes `i2c`, so every account Calamares creates can access
  `/dev/i2c-*` from the first instant of the session.
- **Why:** on Plasma, `powerdevil` probes external-monitor brightness over DDC/CI (i2c) at session
  startup, *before* `systemd-logind` applies its `uaccess` ACL — losing the race and flooding the journal
  with `Open failed for /dev/i2c-1, errno=EACCES`. Group membership is present from login, so it removes
  the race and makes external-monitor brightness work immediately. Harmless on non-Plasma editions
  (XFCE/MATE/Cinnamon/tiling) — the group is simply unused there.
- The `i2c` group already exists on installed systems (created by i2c-tools/ddcutil). The live ISO is
  intentionally **not** changed — its session only runs for the ~15-minute install, so the spam there is
  irrelevant.

## 2026.06.19

### Restore the GRUB theme to /boot before grub-mkconfig
- `kiro_before` now copies `/usr/share/grub/themes/kiro` →
  `/boot/grub/themes/kiro` in the target (new `install_grub_theme()` step).
- **Why:** the `kiro-grub-theme` package installs to both `/boot/grub/themes/kiro`
  and `/usr/share/grub/themes/kiro`, but `mkarchiso` strips `airootfs/boot` at
  ISO-build time — so the unpacked target only has the `/usr/share` copy. With
  `GRUB_THEME="/boot/grub/themes/kiro/theme.txt"` in `/etc/default/grub`,
  `kiro_bootloader`'s `grub-mkconfig` wrote the theme path into `grub.cfg` but the
  files weren't there → unthemed boot menu. Restoring to `/boot` (not repointing
  `GRUB_THEME` at `/usr/share`, which would break a LUKS root) fixes it.
- Best-effort: guarded on the source dir existing; a missing theme only costs
  branding, never a bootable system. No-op on UEFI/systemd-boot (theme later
  removed by `kiro_final`).

### Files Modified
- `usr/lib/calamares/modules/kiro_before/main.py`

### Remove the GRUB theme on systemd-boot installs
- `kiro_final`'s systemd-boot cleanup (step 9) now also removes the new
  **`kiro-grub-theme`** package and the **`update-grub`** helper, alongside
  `kiro-bootloader-grub` and `grub`. Both depend on `grub`, so they are listed
  before it in the single `pacman -R` transaction. On BIOS/GRUB installs they
  stay (update-grub is a useful helper there).
- **Why:** on UEFI installs `kiro_bootloader` lays down systemd-boot, so GRUB and
  its theme are dead weight. `kiro-grub-theme` `depends=('grub')`, so it is
  removed in the same `pacman -R` transaction (dependents listed before `grub`,
  or the removal fails). Guarded by `is_package_installed`, so it is a no-op when
  the theme was never installed (BIOS installs keep GRUB + theme).

## 2026.06.13

### Trust the Kiro signing key on the installed target (production)
- `kiro_before`'s `initialize_pacman_keys()` now runs `pacman-key --populate kiro` after archlinux/chaotic. Without it, the re-init drops the Kiro key, leaving `nemesis_repo`/`kiro_repo` (now `SigLevel Required` via the inherited global on prod ISOs) unverifiable → broken syncs on a fresh install. Promotes the fix proven in `kiro-calamares-config-next` to production, paired with the `kiro-iso` enforcement flip (same release).
- `qdd-kiro-repo` already appends `[kiro_repo]` with no per-repo `SigLevel` (inherits global) — no change.

### Files Modified
- `usr/lib/calamares/modules/kiro_before/main.py`

## 2026-06-09 — Custom kiro_bootloader / kiro_displaymanager / kiro_packages modules

**What Changed**
- Replaced three stock Calamares modules with in-tree custom Python modules, wired into `settings.conf`:
  - **`kiro_bootloader`** (`bootloader.conf` → `kiro_bootloader.conf`) — handles both branches: systemd-boot on UEFI and `grub-install --target=i386-pc` + `grub-mkconfig` on BIOS.
  - **`kiro_displaymanager`** (`displaymanager.conf` → `kiro_displaymanager.conf`) — configures the display manager / default session.
  - **`kiro_packages`** (`packages.conf` → `kiro_packages.conf`) — install + post-install removal of installer-only packages.
- Modules ship with their own `module.desc`, schema, and test suites under `usr/lib/calamares/modules/`.

**Why**
- Owning the bootloader/displaymanager/packages logic as Kiro modules gives full control over the install sequence (e.g. the DE-agnostic session mirror and the GRUB-on-systemd-boot cleanup) rather than depending on stock module behaviour.

**Technical Details**
- Validated on production ISO **v26.06.09** across both firmware paths and both `kiro_bootloader` branches — UEFI/systemd-boot (VM, picard, riker) and BIOS/grub (worf, `grub-install i386-pc → /dev/sda` → SUCCESS); kiro-audit 134–139 PASS / 0 FAIL on every target. See [kiro-iso/DISTRO_TESTING.md](../kiro-iso/DISTRO_TESTING.md) 2026-06-09.

**Files Modified**
- `etc/calamares/settings.conf`, `etc/calamares/modules/{kiro_bootloader,kiro_displaymanager,kiro_packages}.conf`
- `usr/lib/calamares/modules/{kiro_bootloader,kiro_displaymanager,kiro_packages}/` (new module trees + tests)

## 2026-06-09 — Fix install-time package removal (production names, not beta)

**What Changed**
- The post-install cleanup targeted **beta** package names, so on a production install nothing
  matched and the installer tools leaked onto the user's system. Swapped to production names:
  - `kiro_packages.conf` `try_remove`: `calamares-next` → **`calamares`**,
    `kiro-calamares-tweak-tool-nemesis` → **`kiro-calamares-tweak-tool`**.
  - `kiro_final/main.py`: the systemd-boot GRUB removal `kiro-bootloader-grub-nemesis` →
    **`kiro-bootloader-grub`** (now matches what the 2026-06-08 entry already described); the
    self-removal of the installer config `kiro-calamares-config-next` → **`kiro-calamares-config`**
    (+ its warning message).

**Why**
- This repo had been copied from `kiro-calamares-config-next` without reverting the `-next` /
  `-nemesis` suffixes, so the removal logic referenced packages that a production ISO never
  installs. Result on a real install: `calamares`, `kiro-calamares-tweak-tool`, and
  `kiro-calamares-config` itself all stayed installed ("install-time tool leaked to user"), plus
  GRUB was not removed on systemd-boot installs. The `-next` repo correctly keeps the beta names.

**Files Modified**
- `etc/calamares/modules/kiro_packages.conf`
- `usr/lib/calamares/modules/kiro_final/main.py`

## 2026-06-08 — Promote GRUB boot-safety + spice-vdagent handling from -next

**What Changed**
- `kiro_final`: **(a)** added `spice-vdagent` to the `qemu` VM-cleanup profile (`("qemu-guest-agent", "spice-vdagent")`); **(b)** the systemd-boot bootloader branch now removes `kiro-bootloader-grub` **together with** `grub` in one `pacman -R` transaction (hook package first).

**Why**
- Promoting two changes validated in `kiro-calamares-config-next` (VirtualBox BIOS, QEMU BIOS, worf bare metal, fresh KVM install). **(a)** keeps the SPICE clipboard agent on kvm/qemu installs and strips it on VMware/VirtualBox/bare-metal (same lifecycle as `qemu-guest-agent`). **(b)** `kiro-bootloader-grub` (the new GRUB boot-safety hook package) `depends=grub`, so a plain `pacman -R grub` would fail the dependency — they must be removed in one transaction, hook package first. On grub installs both are kept.

**Files Modified**
- `usr/lib/calamares/modules/kiro_final/main.py` — `qemu` profile + bootloader removal branch.

**What Changed**
- `kiro_remove_nvidia/main.py` now discovers the **actually-installed** NVIDIA driver stack and removes those real package names, instead of the hardcoded open-variant list `["nvidia-open-dkms","nvidia-utils","nvidia-settings"]`. New `installed_nvidia_stack()` (via `pacman -Qq`) + pure, testable `nvidia_stack_from_names()` matching `nvidia-*` packages ending in `dkms`/`utils`/`settings` — covers open, 390xx and 580xx. Removed `_is_installed_in_target` and the hardcoded `candidates`.

**Why**
- A 390xx (or 580xx) ISO ships `nvidia-390xx-{dkms,utils,settings}`, not `nvidia-utils`/`nvidia-settings`. The old check used `pacman -Q nvidia-utils`, which **resolves the provide** (`nvidia-390xx-utils`, exit 0) so the module thought `nvidia-utils` was installed — but `pacman -Rns nvidia-utils` does **not** resolve provides → `error: target not found` → `nvidia-remove-failed` → **install aborted on non-NVIDIA hardware**. Confirmed from a real Calamares install log. Removing the whole stack (dkms+utils+settings) in one transaction also avoids the dependency-order failure (the dkms driver depends on its `-utils`).

**Technical Details**
- `nvidia_stack_from_names()` is a pure function (no libcalamares) so the variant matching is unit-tested directly; verified it returns the right three packages for open/390xx/580xx and excludes decoys (`nvidia-prime`, `opencl-nvidia`, `lib32-nvidia-utils`).

**Files Modified**
- `usr/lib/calamares/modules/kiro_remove_nvidia/main.py`

### Design decision — root-on-ZFS and install-time snapshots ruled out (no config change)

**What Changed**
- Studied the CachyOS Calamares fork (`~/Documents/cachyos-calamares/`, see its `ZFS_STUDY.md`) for features Kiro might adopt. Outcome: **no config changes** — two candidate features were explicitly rejected and recorded here so they aren't re-proposed.
- **Root-on-ZFS:** declined. ZFS's real wins (RAID-Z, ARC/L2ARC caching, `send`/`receive` replication) are multi-disk/server/NAS scenarios; Kiro's single-disk desktop audience is already served by the shipped btrfs stack. ZFS is out-of-tree (CDDL), so it rides on DKMS/prebuilt modules and a bad kernel bump can leave a box unbootable — against the kernel-agnostic rule.
- **Install-time baseline snapshot** (the ArcoLinux / CachyOS `btrfs-installation-snapshot` pattern): declined. Kiro's reset story is user-driven — format-and-reinstall or take/restore a timeshift snapshot yourself. The empty `/@snapshots` subvolume in `mount.conf` is for the opt-in snapper + snap-pac + btrfs-assistant path, not for the installer to populate.

**Why**
- Everything else in the CachyOS fork is either already matched or beaten by Kiro (driver handling via `chwd` + 3 driver modes, offline microcode via `kiro_ucode`, kernel-agnostic install via `kiro_kernel`, firewalld instead of ufw) or conflicts with a deliberate Kiro decision (cachyos v3/v4/znver4 repos, bootloader/desktop packagechoosers). Recording the rejections keeps the lean, opinionated config from accreting showcase features that add maintenance cost without serving the typical user.

**Files Modified**
- None — decision record only.

---

## 2026-06-05 — LUKS2 default + firmware-correct partition table (ported from `-next`)

**What Changed**
- **`partition.conf`**: `luksGeneration: luks1 → luks2`.
- **`partition.conf`**: `defaultPartitionTableType: gpt → ""` (empty) so Calamares auto-picks **gpt on UEFI, msdos on BIOS**.

**Why**
- GRUB 2.14 (Arch `grub 2:2.14-1`, Jan 2026) added Argon2i/Argon2id KDF support, so GRUB now unlocks LUKS2/Argon2id. The old reason for forcing luks1 on GRUB machines is gone — every install can use the stronger LUKS2/Argon2id.
- The empty partition-table is a **required companion**: a hardcoded `gpt` breaks legacy-BIOS GRUB installs (`grub-install` "embedding is not possible" — GPT has no `bios_grub` partition). Empty lets Calamares give BIOS an MBR (GRUB embeds in the post-MBR gap) and UEFI a GPT+ESP.
- **Validated on real hardware before this port** (test-first rule): BIOS+grub+luks2 on *worf* and UEFI+grub+luks2 on *picard* both completed and booted — GRUB prompted for the passphrase and unlocked the LUKS2/Argon2id volume (up to ~1 GiB Argon2 memory cost). Full write-up in the nemesis CTT fork's `GRUB+LUKS2.md`.

---

## 2026-06-04 — systemd initramfs hooks (visible encrypted-boot LUKS prompt), ported from `-next`

**What Changed**
- **New `etc/calamares/modules/initcpiocfg.conf`** with `useSystemdHook: true` (+ `source: /etc/mkinitcpio.conf`).
- **`settings.conf`**: removed `kiro_plymouth` from the exec sequence (`initcpiocfg → initcpio`).
- **Deleted the `usr/lib/calamares/modules/kiro_plymouth/` module** entirely — redundant with stock `initcpiocfg` *and* buggy (it inserted `plymouth` only after a `udev` hook and silently no-op'd on systemd HOOKS, the cause of the invisible/text LUKS prompt).

**Why**
- Switching to the systemd hooks (`systemd` + `sd-encrypt`) makes `sd-encrypt` ask via `systemd-ask-password`, which Plymouth's built-in password agent renders reliably as a themed prompt (the CachyOS approach). Stock `initcpiocfg` (`detect_plymouth()`) then adds the `plymouth` hook before the encrypt hook, and `bootloader` writes `rd.luks.uuid=…` + `splash`. One flag, whole chain.
- **Validated on fresh `-next` installs before this port** (per the test-first rule): encrypted (LUKS2 btrfs) renders the graphical "Enter Password" prompt; unencrypted (ext4) boots cleanly with no prompt and no failed units. The `initcpiocfg` log confirmed `which plymouth → /usr/sbin/plymouth` → `Running build hook: [plymouth]` for both kernels.
- Tradeoff: no busybox emergency recovery shell. **Switches ALL installs to the systemd initramfs** (both install types tested).

### Also ported from `-next` the same day (full config sync, minus intentional prod/next divergence)
- **`partition.conf`**: dropped the `availableFileSystemTypes: ["ext4"]` restriction → **btrfs** is now a selectable filesystem at install (default stays ext4). Encryption settings were already identical to `-next`; this is purely the btrfs enablement.
- **`mount.conf`**: added the `/.snapshots → /@snapshots` btrfs subvolume (for snapshot tooling shipped opt-in via ATT).
- **`usr/local/bin/add-kiro-repo` + `qdd-kiro-repo`**: idempotency bugfix — guard on an existing `[kiro_repo]` section + `set -euo pipefail`, so re-running can't create a duplicate section (which made pacman fail with "database already registered").
- **Left intentionally divergent** (not synced): `packages.conf` (`calamares` vs `calamares-next`), `kiro_final/main.py` (self-removes `kiro-calamares-config` vs `…-next`), `CLAUDE.md` (repo role).
- **Open decision flagged:** `luksGeneration: luks1` is unchanged in both, but the `-next` encrypted test install produced **LUKS2** — to reconcile before the next ISO ships (LUKS2 is fine for our layout: encrypted root, unencrypted `/boot` on the ESP, systemd-boot + sd-encrypt).
- This config is **installer-only** (kiro_repo) — it reaches no existing user; it changes only what the next production ISO offers.

## 2026-06-01 — packages: `update_db: false` so a failing `pacman -Sy` no longer aborts the install

**What Changed**
- `packages.conf`: `update_db: true` → `false`.

**Why**
- A user (kiro-discussions #10) hit *"Package Manager error — pacman returned error code 1"* at ~99% on bare metal, on both NVIDIA boot entries. Root cause: the Calamares `packages@choice` module ran its own `pacman -Sy` on **every** install, and with `skip_if_no_internet: false` a failed `-Sy` (no internet / unreachable mirror in the live `pacman.conf`) is **fatal**, aborting near the end of the exec sequence. VMs passed only because NAT gave them internet.
- The module's only operation here is `try_remove` of the live-only packages, and `pacman -R` resolves entirely against the **local** db — it never reads the sync dbs. So the `-Sy` was a gratuitous network precondition that bought the removals nothing while introducing the late, fatal failure mode. Disabling it removes the abort with no real loss.

**Technical Details — consequence analysis**
- **Orthogonal to driver install.** `update_db: false` touches *only* the `packages` module. Driver installation happens in the separate `chwd` module (`chwd --autoconfigure` → `pacman -S`), which is the part that genuinely needs a synced sync-db — and is untouched.
- **`chwd` runs *before* `packages@choice`** in the sequence (`kiro_before → kiro_remove_nvidia → chwd → … → packages@choice`). So even when `packages` had `update_db: true`, that `-Sy` fired *after* chwd had already run — chwd never drew db freshness from the packages module. Its freshness has always come from `kiro_before.sync_pacman_databases()`'s best-effort `pacman -Sy`, which still runs. The change is therefore 100% orthogonal to all three `driver=` boot lines, including `nonfreechwd`.
- **Boot line 3 (`driver=nonfreechwd`, "NVIDIA proprietary, auto-detect") is unaffected.** Online: `kiro_before` refreshes the db before `chwd` installs the detected profile — works as before. Offline / dead-mirror: `kiro_before`'s `-Sy` is skipped (`hasInternet=False`) or fails (caught → warn only), so chwd's `pacman -S` can't fetch — but `chwd` is **non-fatal by design** (atomic pacman transaction = nothing half-installed; its pre_remove hook cleans up its mkinitcpio drop-ins; it writes `/var/log/kiro-chwd-skipped.log` and the install continues on nouveau/mesa). No `~99%` abort on line 3 either way.
- **Net:** the only signal `update_db: false` suppresses is the offline/dead-mirror condition, which is already treated as non-fatal upstream in `kiro_before`. Removing the packages-module `-Sy` eliminates the abort and *reduces* coupling (the module no longer depends on db state left by earlier modules).
- **Follow-up trap to remember:** `update_db: false` is only safe while `operations:` stays removal-only. If a future `install:`/`try_install` is ever added here, it WILL need a synced db and this setting becomes dangerous — guard it at the `operations:` edit site.

**Testing**
- Needs a full **offline** install run (no network in the live session): confirm the install reaches 100% without aborting at `packages@choice`, and on the installed system `pacman -Q calamares-next mkinitcpio-archiso memtest86+ memtest86+-efi` shows all four removed.

**Files Modified**
- `etc/calamares/modules/packages.conf`

## 2026-05-31 — Three NVIDIA driver modes (free / nonfree / nonfreechwd)

**What Changed**
- `driver=` now has three modes. `kiro_remove_nvidia` removes the baked NVIDIA packages on `free` **and** `nonfreechwd`; plain `nonfree` keeps `nvidia-open-dkms` untouched. `chwd` runs **only** on `nonfreechwd` (was: any non-`free` value).

**Why**
- `nonfree` becomes a chwd-free express lane to the baked `nvidia-open-dkms` for modern Turing+ GPUs (proven on real hardware). On `nonfreechwd`, wiping the baked driver first gives chwd a clean slate — fixes a latent conflict where chwd picking an older branch (`470xx`/`390xx`) would collide with the baked `nvidia-open-dkms`/`nvidia-utils` and fail its non-interactive pacman call.

**Technical Details**
- `kiro_remove_nvidia/main.py`: removal condition widened to `selection in ("free", "nonfreechwd")`.
- `chwd/main.py`: gate changed from `selection == "free"` (skip) to `selection != "nonfreechwd"` (skip); docstring rewritten for the 3 modes. Module order (`kiro_remove_nvidia` before `chwd`) makes pre-removal effective.

**Files Modified**
- `usr/lib/calamares/modules/kiro_remove_nvidia/main.py`
- `usr/lib/calamares/modules/chwd/main.py`
- `CLAUDE.md`

## 2026-05-29 — Dark installer: KiroDark Kvantum theme (mirrored from beta)

**What Changed**

Promoted the dark Calamares installer from `kiro-calamares-config-next` to production after a confirmed full install + reboot. The installer now renders dark (navy `#0F172A`, sky-blue `#0EA5E9` accent) matching the website, instead of the old light-grey default. The grey was caused by `-style breeze` falling back to the light default (breeze was never installed); the fix is a custom **KiroDark** Kvantum theme launched via `-style kvantum`.

**Technical Details**

- **branding.desc** — dark sidebar (`#0F172A`/`#E2E8F0`), `SidebarTextHighlight #0EA5E9` + `SidebarSelect #FFFFFF`, `productIcon` + `productWelcome` → `welcome.png` (dark-navy K).
- **stylesheet.qss** — accent `#58B2D7` → `#0284C7`, nav-button `:hover` text → white, selections → white on `#0284C7`, dark scrollbar track.
- **show.qml** — the dark text slideshow (brand slides + slate gradient backdrop that blends with KiroDark).
- **welcome.png** — new dark-navy K (blends into the panel, no white box).
- **kiro_final** — now removes `root/.config/Kvantum` from the target (KiroDark styles the installer-as-root but is live-only cruft on the installed system; verified gone post-install).
- Paired: `kiro-iso` ships the KiroDark theme + `kvantum`; the production `calamares` package launcher drops `calamares-wrapper` and uses `-style kvantum`.

**Files Modified**
- `etc/calamares/branding/kiro/branding.desc`
- `etc/calamares/branding/kiro/stylesheet.qss`
- `etc/calamares/branding/kiro/show.qml`
- `etc/calamares/branding/kiro/welcome.png` (new)
- `usr/lib/calamares/modules/kiro_final/main.py`

---

## 2026-05-29 — `kiro_plymouth` module: Kiro boot splash built into every kernel's initramfs

**What Changed**

New Calamares job module `kiro_plymouth` adds the `plymouth` hook to the target's `/etc/mkinitcpio.conf`, so the Kiro boot splash (`plymouth-theme-kiro-logo`, shipped on the ISO) is built into the initramfs of **every** kernel the user selected — automatically, with no per-kernel work. It runs between `initcpiocfg` (which writes the HOOKS line) and `initcpio` (which runs `mkinitcpio -P` for all presets), inserting `plymouth` right after `udev` and leaving every other hook `initcpiocfg` decided untouched.

Rationale: `initcpiocfg` recomputes HOOKS from the partition layout and never adds plymouth, so the hook had to be injected after it but before the single `mkinitcpio -P`. The splash is kernel-agnostic — that one rebuild embeds it into each preset, and any kernel installed later picks it up via pacman's own `mkinitcpio` run against the same conf. The `splash` cmdline param is already auto-appended by the `bootloader` module when plymouth is present, and the default theme is set at ISO-build time by the package's `.install`, so this module is the only missing piece.

**Technical Details**

- [usr/lib/calamares/modules/kiro_plymouth/main.py](usr/lib/calamares/modules/kiro_plymouth/main.py) — `add_hook()` inserts `plymouth` after `udev` via a `\budev\b` word-anchored regex (count=1), idempotent (no-op if `plymouth` already in HOOKS). Guarded by `plymouth_installed()` (checks `usr/bin/plymouth` in the target) so it never adds a hook that `mkinitcpio` can't satisfy. `module.desc` mirrors `kiro_kernel` (python job, `noconfig: true`).
- [etc/calamares/settings.conf](etc/calamares/settings.conf) — `kiro_plymouth` added to the `exec` sequence between `initcpiocfg` and `initcpio`.
- Mirrored verbatim into the `kiro-calamares-config-next` tree (module + sequence) per the lockstep convention.

**Files Modified**
- `usr/lib/calamares/modules/kiro_plymouth/main.py` (new)
- `usr/lib/calamares/modules/kiro_plymouth/module.desc` (new)
- `etc/calamares/settings.conf`

## 2026-05-29 — `[cachyos]` repo disabled by default on the installed system

**What Changed**

`kiro_final` now comments out the `[cachyos]` repo (header + its `Include` line) in the target `/etc/pacman.conf` at the end of the install. cachyos stays **enabled during** the install — chwd pulls its driver packages from it — and is only disabled afterward, so nothing about driver selection changes. The keyring and mirrorlist remain installed; a user re-enables cachyos by uncommenting the two lines.

Rationale: keeps `pacman -Syu` from silently swapping base packages for cachyos-optimized rebuilds, leaving the installed system closer to stock Arch with cachyos as opt-in. Safe for the **default kernel** because `chaotic-aur` stays enabled and carries `linux-cachyos`/`-headers`, so updates keep flowing. (If `chaotic-aur` is ever dropped, this must be revisited — cachyos would become the sole source for `linux-cachyos`.)

**Technical Details**

- [usr/lib/calamares/modules/kiro_final/main.py](usr/lib/calamares/modules/kiro_final/main.py) — new private `_disable_repo(target_root, repo)` helper comments a repo section (header + body lines until a blank line or next `[section]`); idempotent. Called for `cachyos` from `run()`, after the tuned pin and before bootloader config. Placement is well after chwd in the exec sequence, so drivers install before the repo is disabled.
- chwd skip-marker text ([chwd/main.py](usr/lib/calamares/modules/chwd/main.py)) updated: the retry hint now tells the user to uncomment `[cachyos]` if a driver package can't be found.
- Verified post-install by `kiro-audit`'s `check_pacman_repos` ([edu-system-files](/home/erik/EDU/edu-system-files/CHANGELOG.md)): PASS when cachyos is commented, soft WARN if re-enabled or absent.

**Files Modified**
- `usr/lib/calamares/modules/kiro_final/main.py`
- `usr/lib/calamares/modules/chwd/main.py`

## 2026-05-29 — chwd failure is now non-fatal (install no longer aborts)

**What Changed**

On a laptop install, `chwd --autoconfigure` selected a driver profile whose package set included a package that none of the configured target repos carried. pacman aborted the transaction, the chwd module returned a `(error_title, error_description)` tuple, and Calamares **aborted the whole installation** — leaving the user with no installed system over a missing driver package.

The chwd module now treats a chwd failure as **non-fatal**. When `chwd --autoconfigure` exits non-zero, the module logs a `libcalamares.utils.warning`, writes a breadcrumb to `/var/log/kiro-chwd-skipped.log` on the target, and returns `None` so the install completes on the open driver (nouveau/mesa, already in the ISO). This is safe because pacman transactions are atomic (a missing target installs nothing) and chwd's own `pre_remove` hook removes any mkinitcpio drop-ins it had written, so a failed run leaves no half-configured state.

**Technical Details**

- [usr/lib/calamares/modules/chwd/main.py](usr/lib/calamares/modules/chwd/main.py) — `run()` no longer returns the error tuple from `run_in_host`; on failure it warns, calls the new private `_record_skip(root_mount_point, detail)` helper, sets progress to 1.0, and returns `None`.
- `_record_skip` writes `/var/log/kiro-chwd-skipped.log` (reason + retry hint) into the chroot; an `OSError` while writing is itself non-fatal (warn only).
- Considered a true pre-flight `pacman -Sp` dry-run (the original ask) but chose best-effort: identical end state (drivers if available, else open driver + install intact), ~5 lines, and zero coupling to chwd internals so it survives chwd upstream changes.
- The skip is **not silent**: `kiro-audit`'s new `check_chwd` ([edu-system-files](/home/erik/EDU/edu-system-files/CHANGELOG.md)) surfaces the marker as a WARN on the installed system.

**Files Modified**
- `usr/lib/calamares/modules/chwd/main.py`

## 2026-05-28 — Hardware-aware install via **chwd** (synced from `kiro-calamares-config-next`)

The chwd Calamares module developed and validated in [kiro-calamares-config-next](../kiro-calamares-config-next/) on this same date is now mirrored here. Validated end-to-end on a VirtualBox install: module loaded correctly, read `driver=nonfree` from `/proc/cmdline`, invoked `arch-chroot $rootMountPoint chwd --autoconfigure` inside the target chroot, returned cleanly. All 42 Calamares jobs completed; install booted successfully. The companion package [chwd in nemesis_repo](../../EDU-PKG-BUILD/edu-pkgbuild-3party/chwd/) ships a patched profiles.toml fixing the upstream CachyOS `[virtualbox]` / `[vmware]` vendor_id swap, so VirtualBox guests now match the correct profile and install `virtualbox-guest-utils` via chwd's `--autoconfigure` path.

### Changes synced

**New module: `usr/lib/calamares/modules/chwd/`**

Two-file Python jobmodule modelled after CachyOS's own `cachyos-calamares/src/modules/chwd/`. `module.desc` declares a Python `job` module pointing at `main.py`. `main.py` runs `arch-chroot $rootMountPoint chwd --autoconfigure` inside the target chroot — chwd then inspects PCI/USB devices, matches them against priority-ranked TOML profiles in `/var/lib/chwd/db/`, and installs the right driver bundle (NVIDIA 470xx / 580xx / nvidia-open-dkms / nouveau / AMD / Intel / Broadcom / hybrid PRIME variants for laptops via DMI chassis types 8/9/10/11). The module honours the existing GRUB-menu `driver=` kernel cmdline: on `driver=free` it skips itself entirely so `kiro_remove_nvidia` keeps owning that path; on `driver=nonfree` chwd does the smart hardware-detection install.

**Settings.conf — chwd added to exec sequence**

[etc/calamares/settings.conf](etc/calamares/settings.conf) — `chwd` inserted between `kiro_remove_nvidia` and `initcpiocfg`. Position matters: DKMS modules that chwd installs need to be present before `initcpiocfg` writes the mkinitcpio preset and `initcpio` regenerates the initramfs.

### Why keep `kiro_remove_nvidia`

The two modules are complementary, not overlapping: `kiro_remove_nvidia` is the fast path for `driver=free` (removes baked-in `nvidia-open-dkms` for a pure nouveau install); chwd is the smart path for `driver=nonfree` (looks at the actual GPU and picks the right proprietary variant). Folding them into one is a future cleanup once chwd is fully trusted across hardware variants.

### Pairs With

- [kiro-iso](../kiro-iso/) — needs the same package-list updates as `kiro-iso-next` got: add `chwd`, `b43-fwcutter`, `broadcom-wl-dkms`, `hwdetect` to `archiso/packages.x86_64`. Without these the live ISO has no chwd to run.
- [edu-pkgbuild-3party/chwd](../../EDU-PKG-BUILD/edu-pkgbuild-3party/chwd/) — the patched chwd PKGBUILD in nemesis_repo. Self-validating sed in `prepare()` fixes upstream's swapped vendor_ids for the `[virtualbox]` and `[vmware]` graphic_drivers profiles.

**Files modified**
- `usr/lib/calamares/modules/chwd/module.desc` (new)
- `usr/lib/calamares/modules/chwd/main.py` (new)
- `etc/calamares/settings.conf` — `chwd` inserted between `kiro_remove_nvidia` and `initcpiocfg`

---

## 2026-05-28 — kiro_final pins tuned ppd_base_profile = performance

**Symptom:** Both bare-metal pre-release installs (Picard + Riker, v26.05.28) reported `tuned-adm active = balanced` instead of `throughput-performance`. `/etc/tuned/ppd_base_profile` contained `balanced` and was owned by `tuned 2.27.0-1` per `pacman -Qo`.

**Root cause:** The earlier "fix" assumed `/etc/tuned/ppd_base_profile` was "intentionally absent" so that ppd.conf's `default=performance` fallback would win. That assumption was wrong — the upstream `tuned` package's pacman install writes the file fresh during Calamares' package phase, with content `balanced`. The fall-through to `default=performance` therefore never fires.

**Fix:** New step in `kiro_final/main.py` (between "Configure Bluetooth and PulseAudio" and "Configure bootloader" — last module, so it runs after every package install and overlay write): open `<target>/etc/tuned/ppd_base_profile` and write `performance\n`. Logged as `Pin tuned ppd_base_profile: SUCCESS` in the module result summary. Tradeoff: unconditional overwrite — a user who has manually changed the file and then reinstalls will lose their setting, which is the correct behavior on a fresh install.

Paired with a new `check_tuned_profile` in [edu-system-files/usr/local/bin/kiro-audit](/home/erik/EDU/edu-system-files/usr/local/bin/kiro-audit) that asserts the pinned value + `tuned-adm active == throughput-performance` post-install, so the regression is caught by audit on every future install instead of via syscheck spelunk.

**Files Modified**
- `usr/lib/calamares/modules/kiro_final/main.py`

---

## 2026-05-28 — multi-kernel install: cmdline-duplication fix + mkinitcpio churn cut

Two install-time fixes surfaced by the first multi-kernel install (cachyos + zen, see [kiro-iso/DISTRO_TESTING.md](/home/erik/KIRO/kiro-iso/DISTRO_TESTING.md)).

### Bug fix — duplicated `rw root=UUID=…` in second kernel's boot-loader entry

**Symptom:** On a 2-kernel install, the first kernel's `/boot/efi/loader/entries/*.conf` had a clean `options` line; the second kernel's entry had `rw root=UUID=…` appearing **twice**. Root cause traced to `/etc/kernel/cmdline` itself being written with the duplicates — so any subsequent kernel install (`pacman -U linux-foo`) on the user's system would also inherit them.

**Root cause:** [bootloader/main.py:133-148](etc/calamares/pkgbuild/modules/bootloader/main.py) — `get_kernel_params(uuid)` did:

```python
kernel_params = libcalamares.job.configuration.get("kernelParams", ["quiet"])
```

`libcalamares.job.configuration.get()` returns a **reference** to the config-stored list, not a copy. Every subsequent `.append("rw")` / `.append("root=UUID=…")` / `.extend(…)` mutated that shared, config-backed list. When `get_kernel_params()` is called more than once per install — which happens because `create_systemd_boot_conf()` is invoked once per installed kernel — the second call starts from the already-mutated list and re-appends, producing the duplicates.

`quiet nowatchdog` come from config and never duplicate (they're already in the list before any `.append`); only the runtime-appended `rw` + `root=UUID=` show the doubling. That signature confirmed the diagnosis precisely.

**Fix:** defensive copy via `list(…)` wrapper. One line:

```python
kernel_params = list(libcalamares.job.configuration.get("kernelParams", ["quiet"]))
```

Now every call starts from a fresh local list; the config-stored value is never mutated. Long comment block left in the code explaining why — the bug is the kind that takes hours to re-diagnose if it ever regresses.

### Performance — collapsed mkinitcpio passes from 5 → 1 during install

**Observation:** A 2-kernel install ran `==> Building image from preset` **5 times** (10 image builds total) during a ~4-minute Calamares run — `~30-60s of pure churn`. Root cause: every package operation in the install pipeline triggers the upstream `/usr/share/libalpm/hooks/90-mkinitcpio-install.hook`, which rebuilds initramfs for every installed kernel. Triggering events seen 2026-05-28:

1. `nvidia-*` DKMS removal in `kiro_remove_nvidia` (modules dir change)
2. The official Calamares `initcpiocfg` + `Creating initramfs with mkinitcpio…` job (job 23-24 of 41)
3. `pacman -Rs --noconfirm mkinitcpio-archiso` in the packages module (initcpio files dir change)
4. Microcode reinstall in `kiro_ucode`
5. Second pass after another microcode-related action

Only **#2** is needed — it's the explicit Calamares job that invokes `mkinitcpio -P` directly (not via the hook) with the final `/etc/mkinitcpio.conf`. The other four are hook-triggered duplicates of the same work.

**Fix:** standard `etc/pacman.d/hooks/<hookname>` override pattern:

- **`kiro_before`** (job 21/41, early): new `suppress_mkinitcpio_hook()` step that symlinks `<target>/etc/pacman.d/hooks/90-mkinitcpio-install.hook` → `/dev/null`. Pacman's hook-resolver prefers `/etc/pacman.d/hooks/` over `/usr/share/libalpm/hooks/`, so a `/dev/null` override silently nullifies the upstream hook. Best-effort: a failure here only loses the optimisation, doesn't break the install.

- **`kiro_final`** (job 39/41, end): new restore block at the very end of `run()`, after every package operation in this module. Removes the symlink so the user's first `pacman -Syu` rebuilds initramfs normally on kernel upgrades. **MUST run** — a stuck `/dev/null` symlink would leave the user's system unable to refresh initramfs after any future kernel package change. Wrapped in its own try/except so an earlier kiro_final failure can't skip it.

The explicit Calamares mkinitcpio job at step 23-24 still runs because it invokes mkinitcpio directly, not via the pacman hook — so the source-of-truth initramfs pass is preserved. Estimated save: ~30-60s on a 2-kernel install (5 hook-triggered passes × 2 kernels = 10 image builds → 1 pass × 2 kernels = 2 image builds).

### Performance — extended hook suppression to 6 more cache-rebuild hooks

Same pattern as the mkinitcpio fix above, generalised to the other heavyweight cache-rebuild pacman hooks that fire per transaction during install. With 4+ pacman transactions in the pipeline (`kiro_remove_nvidia`, `packages`, `kiro_ucode`, `kiro_final` removals) each one re-runs the same expensive chain from scratch.

Hooks now shadowed to `/dev/null` in the chroot (in addition to `90-mkinitcpio-install.hook`):

- `gtk-update-icon-cache.hook` — icon theme caches
- `update-desktop-database.hook` — `.desktop` MIME cache
- `30-update-mime-database.hook` — shared MIME database
- `fontconfig.hook` — `fc-cache`
- `dconf-update.hook` — system dconf databases
- `xorg-mkfontscale.hook` — X font dir indices

**`kiro_before/main.py`** — `suppress_mkinitcpio_hook()` renamed to `suppress_pacman_hooks()` and now iterates a module-level `SUPPRESSED_HOOKS` tuple. Same `/dev/null` shadow-symlink trick under `/etc/pacman.d/hooks/`.

**`kiro_final/main.py`** — old single-hook restore replaced with two helpers: `restore_suppressed_hooks()` (loops over the same tuple, unlinks each shadow symlink) and `rebuild_caches_once()` (runs each hook's underlying command exactly ONCE in the chroot via a `CACHE_REBUILD_STEPS` table). Without the one-shot rebuild the installed system would boot with stale caches (missing icons, unknown MIME types, blank font lists, no dconf defaults). The mkinitcpio hook has no entry in the rebuild table — Calamares' explicit `initcpio` job already rebuilt initramfs before kiro_final runs.

Realistic save: 15-30s on top of the existing mkinitcpio fix. VM-install benchmark vs the post-mkinitcpio-fix baseline still pending.

### Performance — guard `kiro_ucode.remove_ucode_package()` with a pre-existence check

[kiro_ucode/main.py](usr/lib/calamares/modules/kiro_ucode/main.py): the "wrong microcode" removal previously called `pacman -R --noconfirm <pkg>` unconditionally and caught the failure when the package wasn't there. Added a `pacman -Q` guard via a new `is_installed_in_target()` method mirroring the `kiro_remove_nvidia._is_installed_in_target()` pattern. When the wrong-vendor microcode isn't installed (the normal case — the live ISO ships microcode as bundled `.pkg.tar.zst` rather than as installed packages) we now skip the `pacman -R` call entirely.

Save: small (~2-3s per install), but free. Counterpart fix for `kiro_remove_nvidia` was unnecessary — that module already had `_is_installed_in_target()` guarding the candidate list.

### Performance — mtime-gated cache rebuilds + VM-skip for kiro_ucode

Follow-up to the earlier "extended hook suppression" change. The first measurement showed install was actually ~6 s **slower** with all 6 cache rebuilds running unconditionally in `kiro_final` (`update-mime-database` alone cost ~8 s, fc-cache ~2 s, while the corresponding hooks would only have fired for transactions that touch their trigger paths — which the Kiro install pipeline mostly doesn't). Two changes to recover that time without giving up the first-boot freshness guarantee:

**`kiro_before/main.py`** — new `snapshot_cache_trigger_mtimes()` step that records the pristine mtime of every cache trigger dir (`usr/share/icons`, `usr/share/applications`, `usr/share/mime/packages`, `usr/share/fonts`, `etc/dconf/db`) into `libcalamares.globalstorage` under key `kiroCacheMtimeBaseline`. Runs after the lock wait and before any pacman op, so we capture the post-unpackfs state.

**`kiro_final/main.py`** — `CACHE_REBUILD_STEPS` now carries the trigger dir alongside the description and command. New `_cache_trigger_changed()` helper compares current mtime against the baseline; `rebuild_caches_once()` skips any step whose trigger dir mtime is unchanged. Defensive default: when the baseline is missing or the dir can't be stat'd, we rebuild (favour correctness over speed). Limit: only the top-level dir's own mtime is checked, not files inside its subdirs — that matches pacman's hook trigger semantics without an expensive recursive walk.

**`kiro_ucode/main.py`** — added `_detect_target_virt()` and an early-return at the top of `run()` when `systemd-detect-virt` in the target chroot reports anything other than `none`. The hypervisor handles guest microcode, so the `pacman -U <vendor>-ucode` + `pacman -R <other-vendor>-ucode` work is pure waste on a VM (~5 s per install). Bare metal is untouched. Both ucode packages stay installed in their live-ISO state; the kernel ignores them on a guest CPU. Counterpart of `kiro_final`'s existing `VM_CLEANUP_BY_TYPE` logic.

Expected combined save vs the previous build: ~10-12 s on VM installs (skip kiro_ucode + skip mime/font/dconf/mkfontscale rebuilds when triggers untouched); ~5-10 s on bare metal.

### Ruff cleanups (incidental, in the same file)

[bootloader/main.py](etc/calamares/pkgbuild/modules/bootloader/main.py): four pre-existing lint hits in upstream-derived code, fixed while in the file:

- L659: `not (x in y)` → `x not in y` (E713)
- L858 (refind branch): removed unused `install_efi_directory = …` assignment (F841)
- L896: stripped unnecessary `f""` prefix (F541)
- L949: `install_hybrid_grub == True` → `install_hybrid_grub` (E712)

### Files modified

- `etc/calamares/pkgbuild/modules/bootloader/main.py` (cmdline defensive copy + 4 ruff fixes)
- `usr/lib/calamares/modules/kiro_before/main.py` (`suppress_mkinitcpio_hook` + register)
- `usr/lib/calamares/modules/kiro_final/main.py` (restore block at end of `run()`)

### Follow-ups

- Mirror to `kiro-calamares-config-next` once verified.
- Verification path: rebuild `kiro-calamares-config-git`, rebuild ISO, re-test VM install, then bare metal — confirm zen entry's cmdline is single-`rw`-single-`root=UUID=` AND grep `==> Building image` in Calamares.log returns 2 lines (one per kernel) instead of 10.

---

## 2026-05-27 — kiro_final: remove the live-only desktop-launcher trust helper

`kiro_final` now removes **`/usr/local/bin/kiro-trust-desktop-launchers`** from the installed system. That helper is a new live-ISO autostart (added in `kiro-iso`) that pre-trusts the **Install kiro** desktop launcher so XFCE/Thunar doesn't prompt — useful only on the live session, so it's added to the `paths_to_remove` list. Its autostart entry under `/home/liveuser/.config/autostart/` needs no explicit cleanup: `removeuser` deletes the live user's home earlier in the sequence, so listing it could even error depending on timing.

## 2026-05-27 — kernel-agnostic installer (new `kiro_kernel` module)

### What Changed

- **New `kiro_kernel` module makes the installer independent of the ISO's kernel package.** Previously three places hardcoded `linux-lqx`: the `unpackfs@vmlinuz` job (copied `vmlinuz-linux-lqx` from the live medium), `kiro_before`'s preset rename (`kiro` → `linux-lqx.preset`), and the static `kiro` preset. `kiro_kernel` now **loops over every** `vmlinuz-*` on the live medium (`/run/archiso/bootmnt/arch/boot/x86_64/`), copying each image to `/boot/vmlinuz-<kernel>`, generating a matching `/etc/mkinitcpio.d/<kernel>.preset`, and removing the live-only preset artifacts (`kiro`, `linux.preset`) **first** so the plain `linux` kernel's preset isn't clobbered. So an ISO built with any kernel — or several — installs correctly with **zero edits to the calamares config**.
- **`unpackfs@vmlinuz` removed**, replaced by `kiro_kernel` in the exec sequence (same slot, after `unpackfs@rootfs`); the `vmlinuz` unpackfs instance and `unpackfs2.conf` deleted.
- **`kiro_before` no longer renames the preset** — `move_mkinitcpio_preset()` and its step removed; preset handling lives entirely in `kiro_kernel`. Stores `kiroKernels` (list) + `kiroKernel` (primary) in globalstorage.

### Technical Details

- Developed and validated on `kiro-calamares-config-next` first, then mirrored here byte-for-byte (the kernel-touched files diff identical to the proven `-next` versions). **Proven end-to-end on real installs:** CachyOS (single kernel) and `linux-lts` + `linux-zen` (multi-kernel) both installed and booted, with all kernels' images, initramfs, and intact headers present. Paired with `kiro-iso`'s build-side kernel selector.
- `initcpio.conf` runs `mkinitcpio -P` (all presets), so each generated `<kernel>.preset` yields one initramfs; `kiro_final`'s `linux.preset` removal is left as a guarded no-op.

### Files Modified

- [usr/lib/calamares/modules/kiro_kernel/main.py](usr/lib/calamares/modules/kiro_kernel/main.py) (new)
- [usr/lib/calamares/modules/kiro_kernel/module.desc](usr/lib/calamares/modules/kiro_kernel/module.desc) (new)
- [etc/calamares/settings.conf](etc/calamares/settings.conf)
- [usr/lib/calamares/modules/kiro_before/main.py](usr/lib/calamares/modules/kiro_before/main.py)
- [etc/calamares/modules/unpackfs2.conf](etc/calamares/modules/unpackfs2.conf) (deleted)

## 2026-05-26 — cups printing + logrotate.timer enabled on installed system

### What Changed

- **`services-systemd` now enables `cups.socket`.** Printing was off after a fresh install + reboot. The live ISO enabled CUPS via airootfs symlinks, but those are not carried into the installed system, and the Calamares `services-systemd` unit list (ananicy-cpp, tuned, tuned-ppd, firewalld) never enabled cups. Added a `cups.socket` → `enable` → `mandatory: true` entry. Socket activation only — `cups.service` starts on demand when a client opens the print socket, so there is no always-running daemon. Paired with `kiro-iso`, which trims its airootfs cups symlinks to socket-only.
- **`services-systemd` now enables `logrotate.timer`.** On a fresh install the timer was active-but-not-enabled (`is-enabled` = disabled), so its persistence wasn't guaranteed. Enabling it explicitly caps unbounded growth of file-based logs (`pacman.log`, Xorg/app logs); journald rotates its own store separately via `SystemMaxUse`. Set `mandatory: false` so a log-rotation timer can never abort an install. `man-db.timer` was reviewed alongside and **declined** (only refreshes the apropos index; periodic SSD/laptop wakeup churn for marginal benefit). Mirrored to `kiro-calamares-config-next`.

### Files Modified

- [etc/calamares/modules/services-systemd.conf](etc/calamares/modules/services-systemd.conf)

## 2026-05-26 — README: community framing, dropped "personal"

### What Changed

- **README no longer calls Kiro "my personal choice".** The defaults list (systemboot, ext4, sddm, xfce4 and chadwm, free software) is now introduced as "Kiro ships with opinionated defaults so it works out of the box" — community framing instead of the early single-user wording. Rule codified in [Kiro-HQ/ASSISTANT.md](../../Insync/Kiro/Kiro-HQ/ASSISTANT.md). README only; no installer behaviour changed, no rebuild needed.

## 2026-05-25 — kiro_final: remove live-only do-not-suspend.conf

### What Changed

- **`kiro_final` now removes `/etc/systemd/logind.conf.d/do-not-suspend.conf` on the installed system.** This drop-in (`HandleSuspendKey` / `HandleHibernateKey` / `HandleLidSwitch=ignore`) ships in the airootfs overlay so the live ISO does not suspend mid-install, but it was never cleaned up afterward — it persisted on every installed system and silently disabled suspend / hibernate / lid handling for end users (notably on laptops). Added it to the `paths_to_remove` list alongside the other live-only artifacts.

### Technical Details

- One-line addition to `paths_to_remove` in `kiro_final/main.py`, grouped with the existing live-only cleanups (getty autologin, `linux.preset`, `10-archiso.conf`); reuses the existing `remove_path()` helper, so no change to the removal loop.
- Caught by `kiro-check` on an installed Kiro system. `kiro-audit` has no check for this file, so the leak had been passing the audit clean.

### Files Modified

- `usr/lib/calamares/modules/kiro_final/main.py`
- `CHANGELOG.md`

## 2026-05-24 — PKGBUILD Promotion, Swap Options, Repo Sync

### What Changed

- **PKGBUILD identity flipped to canonical** — the package now `provides=('calamares')` and `conflicts=('calamares-next' 'calamares-git')`, the reverse of the previous `provides=('calamares-next')` / `conflicts=('calamares' 'calamares-git')`. This config repo's build is now the production `calamares` package, with the `-next` repo holding the beta. `pkgver` placeholder bumped `3.3.14.r132` → `3.4.2.r4`, `pkgrel` `3` → `1`, and the `calamares-wrapper` sha256 refreshed.
- **partition.conf swap choices expanded** — re-enabled the previously commented-out `small` (up to 4GB) and `suspend` (≥ RAM size) options. `userSwapChoices` now offers `none / small / suspend / file`; `suspend` enables hibernation.
- **cal-kiro.desktop rebranded** — `Name`/`Comment` changed from "Install ArcoLinux" / "Installer for ArcoLinux" to "Install kiro" / "Installer for kiro". The live-desktop copy is now installed executable (`-Dm755` + explicit `chmod +x`) so it launches without the "untrusted desktop file" prompt.
- **amd-ucode bundle updated** `20260410-1` → `20260519-1` (`.pkg.tar.zst` + `.sig` swapped).
- **`calamares-widget-tree` branding file removed** (572 lines) — stale/unused.

### Technical Details

- **`up.sh` gained two sync functions.** `update_ucode()` refreshes the bundled microcode packages; `update_pkgbuild()` copies the latest hand-built PKGBUILD folder from `~/KIRO-PKG-BUILD` into `etc/calamares/pkgbuild/`. The sync only considers `calamares-3*` folders (skipping the `calamares-next-*` beta folders that belong to the `-next` config repo), picks the highest version via `sort -V`, and **strips** `up.sh`, `setup.sh`, `.current-version`, `.previous-version` from the destination after the copy — those belong to `KIRO-PKG-BUILD`, not this repo. Stripping is unconditional so it also clears remnants from earlier syncs.
- A `build.sh` helper was added under `etc/calamares/pkgbuild/`. **Remember:** the PKGBUILD and its build helpers are authored in `~/KIRO/kiro-pkgbuild/` (now synced via `~/KIRO-PKG-BUILD`) — do not hand-edit them here.

### Files Modified

- `etc/calamares/pkgbuild/PKGBUILD`, `etc/calamares/pkgbuild/cal-kiro.desktop`, `etc/calamares/pkgbuild/build.sh` (added)
- `etc/calamares/modules/partition.conf`
- `etc/calamares/packages/amd-ucode-20260519-1-any.pkg.tar.zst` (+ `.sig`); removed `20260410-1`
- Deleted: `etc/calamares/branding/kiro/calamares-widget-tree`
- `up.sh`

---

## 2026-05-23 — README Polish

- **README.md** — logo switched to centered HTML (`<p align="center"><img src="kiro.jpg" width="220">`) instead of a full-width markdown image.
- **kiro.jpg** recompressed 196 KB → 37 KB.

---

## 2026-05-22 — VM Cleanup Correctness, tuned, pacman -Sy, gpt default

### Bare-metal VM cleanup was silently skipped (kiro_final)

`systemd-detect-virt` **exits 1 on bare metal** while still printing `none` to stdout. The previous `subprocess.run(check=True)` raised `CalledProcessError`, the handler returned `"unknown"`, and all three VM-cleanup branches were skipped — so `open-vm-tools`, `qemu-guest-agent`, and `virtualbox-guest-utils` (plus their orphan service symlinks) shipped through to installed bare-metal systems.

- Dropped `check=True` so stdout is captured regardless of exit code; empty output falls back to `"unknown"`.
- Refactored the three nested `if vm_type in [...]` blocks into a declarative `VM_CLEANUP_PROFILES` + `VM_CLEANUP_BY_TYPE` table dispatched through a single `cleanup_vm_profile()` helper. Behaviour preserved for all existing `vm_type` values; `none` (bare metal) strips all three profiles.
- Orphan `multi-user.target.wants/` symlinks (`vmtoolsd`, `vmware-vmblock-fuse`, `qemu-guest-agent`, `vboxservice`) are now unlinked **unconditionally** per profile — `pacman -Rns` removes the unit file but not the enable-time symlink, and `systemctl disable` inside the chroot is unreliable without a running dbus.

### tuned enabled on install (services-systemd.conf)

Added `tuned.service` and `tuned-ppd.service` (both `mandatory: true`) to `services-systemd`. The kiro-iso airootfs enables them and pins `throughput-performance`, but Calamares does not preserve the airootfs `.wants/` symlinks across install — packages landed but services came up disabled, so installed systems fell back to tuned's `balanced` default. `/etc/tuned/active_profile` already copies through `unpackfs`, so enabling the service restores the intended profile.

### pacman sync DBs refreshed (kiro_before)

Added a `sync_pacman_databases()` step (after key init, before any later pacman use) running `pacman -Sy --noconfirm` in the chroot. Without it the ISO's bundled `/var/lib/pacman/sync/` is empty/stale, and `kiro_remove_nvidia` / `kiro_ucode` / `kiro_final` emitted ~20 `database file for 'core' does not exist (use '-Sy')` warnings. Best-effort: a flaky mirror is logged and swallowed. Gated on Calamares' `hasInternet` globalstorage flag — explicit `False` skips cleanly instead of waiting on a pacman timeout; unset/unknown still attempts.

### gpt as default partition table (partition.conf)

Set `defaultPartitionTableType: gpt` to silence the install-time "setting is unset, will use gpt/msdos" warning. Matches Kiro's EFI-first stance; BIOS installs still get the correct table per medium.

### Silenced "No config file" warnings (kiro_* module.desc)

Added `noconfig: true` to all four custom modules' `module.desc` and removed four misplaced dummy `.conf` files that had been dropped inside the module code directories. Calamares only searches `/etc/calamares/modules/` and `/usr/share/calamares/modules/` for configs — never the module's own code dir — so those dummies were invisible and the warnings kept firing. None of the four modules read module-level config (they use only `globalstorage` + `utils`), and Calamares supports `noconfig: true` ([Descriptor.cpp:96](https://codeberg.org/erikdubois/calamares/src/branch/master/src/libcalamares/modulesystem/Descriptor.cpp#L96) / [ModuleManager.cpp:165](https://codeberg.org/erikdubois/calamares/src/branch/master/src/libcalamaresui/modulesystem/ModuleManager.cpp#L165)) for exactly this case. If a module ever grows real config, flip the flag off and ship a real `<module>.conf` under `etc/calamares/modules/`.

### Files Modified

- `usr/lib/calamares/modules/kiro_final/main.py`
- `usr/lib/calamares/modules/kiro_before/main.py`
- `etc/calamares/modules/services-systemd.conf`
- `etc/calamares/modules/partition.conf`
- `usr/lib/calamares/modules/{kiro_before,kiro_final,kiro_remove_nvidia,kiro_ucode}/module.desc`
- Deleted: the four misplaced `usr/lib/calamares/modules/<module>/<module>.conf` dummies

---

## 2026-05-19 — Liquorix Kernel Promoted to Production

### Kernel Switch: linux → linux-lqx

The Liquorix kernel (`linux-lqx`) has been validated in `kiro-calamares-config-next` and is now the default kernel for production Kiro installs.

**`unpackfs2.conf`** — source path updated from `vmlinuz-linux` to `vmlinuz-linux-lqx`, and destination from `/boot/vmlinuz-linux` to `/boot/vmlinuz-linux-lqx`. This is the step that copies the kernel into the installed target.

**`kiro_before/main.py`** — preset rename now targets `linux-lqx.preset` instead of `linux.preset`. The installed mkinitcpio preset must match the kernel package name.

**`kiro_final/main.py`** — two changes:

- Added `etc/mkinitcpio.d/linux.preset` to the live-only artifact cleanup list. The archiso live environment ships a `linux.preset`; with `linux-lqx` as the installed kernel, the correct preset (`linux-lqx.preset`) comes from the kernel package and `linux.preset` is a stale artifact that should not persist into the installed system.
- Self-removal step confirmed to remove `kiro-calamares-config` (the production package name).

**`kiro_ucode/main.py`** — gained a `remove_ucode_package()` method that cleans up the non-matching microcode package after installing the correct one. For example, on an Intel machine it installs `intel-ucode` and removes `amd-ucode`, and vice versa. Previously only the correct package was installed; the wrong one could linger.

**`displaymanager.conf`** — trailing newline normalised (cosmetic only).

---

## 2026-04-26
- **`amd-ucode`** package updated → `20260410-1`

---

## 2026-04-15 — Major Module Rewrite Day

### Python Modules
- **`kiro_before/main.py`** — 40+22+8 lines added across 3 commits; expanded pre-install setup logic
- **`kiro_final/main.py`** — 335+171 lines changed across 2 commits; major post-install logic rewrite
- **`kiro_remove_nvidia/main.py`** — 19+11 lines changed; improved Nvidia removal logic
- **`kiro_ucode/main.py`** — 48 lines added (expanded microcode detection), then 6 lines fixed

### Installer Flow
- **Removed `kiro-postinstall`** script (141 lines) — logic fully absorbed into `kiro_final`
- **Removed `shellprocess-final.conf`** + its `settings.conf` entries — now handled natively
- **Removed `pacman-init.service`** symlink — no longer needed at install time
- **`__pycache__`** binaries removed from repo

### Bundled Microcode
- **`intel-ucode-20260227-1`** added as bundled `.pkg.tar.zst`
- **`amd-ucode-20260309-1`** updated
- **`unpackfs2.conf`** updated to reference new ucode paths

### `up.sh`
- Rewritten from 5 → 60 lines — now handles full build-and-deploy flow

---

## 2026-04-14 — Slideshow Overhaul

- **Removed** 3 branding slides (`02cal`, `03cal`, `04cal`) — large originals
- **Replaced** `show.qml` with `show-backup.qml` (209-line full QML slideshow with transitions)
- **Compressed** remaining slides (`09cal`, `10cal`, `11cal`, `12cal`)

---

## 2026-04-09
- **`pkgbuild/`** — added bootloader module schema, tests, `test.yaml`
- **`branding.desc`** — updated product info
- **`up.sh`** — updated

---

## 2026-04-05
- **Branding slides** `06cal`, `07cal`, `08cal` — re-compressed (significant size reduction)

---

## 2026-01-31
- **`kiro_remove_nvidia/main.py`** — expanded (+24 lines), improved detection logic
- **`unpackfs1/2.conf`** — reordered unpack sequences
- **`settings.conf`** — module order updated

---

## 2026-01-11
- **`PKGBUILD`** — version bump, dependency update
- **`packages/main.py`** — minor fix

---

## 2025-12-21
- **`kiro_remove_nvidia/main.py`** — single-line fix

---

## 2025-11-29
- **Branding slides** `01–08cal` — rotated/replaced (6 slides swapped)

## 2025-11-28
- **`partition.conf`** — updated partition layout settings

---

## 2025-11-26
- **`pkgbuild/bootloader/main.py`** — added (966 lines) — custom bootloader module

---

## 2025-11-08/09 — Module Cleanup

- **Removed `displaymanager` module** from pkgbuild (1053-line `main.py`, schema, tests — all gone)
- **`displaymanager.conf`** added to `modules/` (now uses upstream module)
- **`unpackfs1.conf`** — removed (simplified to single unpack)
- **`settings.conf`** — updated module pipeline

---

## 2025-10-21
- **`PKGBUILD`** — version bump

## 2025-10-09
- **Branding** `01cal`, `05cal`, `08cal` — compressed
- **`up.sh`** — rewritten with deploy logic

---

## 2025-07-16 — Full Slideshow Added

- **Added 11 branding slides** (`01cal` through `12cal`) — complete installer slideshow
- **`show.qml`** — rewritten (134 lines) — proper QML slideshow with timed transitions

---

## 2025-07-07
- **`bootloader.conf`** — updated bootloader settings
- **`partition.conf`** — 2 settings added

## 2025-07-03
- **`PKGBUILD`** — significant refactor
- **`build-calamares`** — renamed from `.sh`, logic updated
- **`up.sh`** — rewritten (30 lines changed)

## 2025-07-01
- **`settings.conf`** — module pipeline reordered

---

## 2025-06-25 — PKGBUILD & Wrapper Cleanup

- **Removed `cal-kiro-debugging.desktop`** — debug launcher gone
- **Added `calamares-wrapper`** — proper launch wrapper (38 lines)
- **`PKGBUILD`** — refactored (25 lines changed)
- **Renamed** `calamares-3.3.14.r25.g95aa33f/` → `pkgbuild/` (cleaner folder name)
- **Removed `ucode` module** from pkgbuild (59-line `main.py` gone — now `kiro_ucode` handles it)

---

## 2025-06-24 — Custom Modules Born

All four `kiro_*` Python modules added:
- **`kiro_before/main.py`** — 122 lines — pre-install setup
- **`kiro_final/main.py`** — 304 lines — post-install finalization
- **`kiro_remove_nvidia/main.py`** — 74 lines — Nvidia driver removal
- **`kiro_ucode/main.py`** — 57 lines — CPU microcode installation
- **`pacman-init.service`** added (keyring init at install time)
- **`settings.conf`** simplified — removed many upstream modules
- Added helper scripts: `add-kiro-repo`, `dev`, `kiro-postinstall` (141 lines), `qdd-kiro-repo`

---

## 2025-06-20
- **`services-systemd.conf`** module added (57 lines) — systemd service enable/disable list

---

## 2025-05-29 — Alternate Config Cleanup

- **Removed** all "alternate settings" files: `settings-advanced-remove.conf`, `settings-beginner-remove.conf`, `settings-advanced-no-nivida-remove.conf`
- **Removed** offline/online shellprocess-before variants
- **Renamed** partition/packages configs to `-remove` suffix (cleanup pass)

---

## 2025-05-28 — ArcoLinux Removal

- **Removed all `arcolinux-*` binaries** from `usr/local/bin/` (21 scripts, ~1100 lines total):
  - `arcolinux-all-cores`, `arcolinux-before`, `arcolinux-displaymanager-check`
  - `arcolinux-nvidia-settings` (304 lines), `arcolinux-graphical-target` (60 lines)
  - `arcolinux-virtual-machine-check` (191 lines), `arcolinux-set-bootloader` (87 lines)
  - `arconet-remove-xfce`, `arcopro-remove-sddm`, `arcopro-remove-xfce`, etc.
- **Removed** bundled bootloader `.pkg.tar.zst` files
- **`pacman-init.service`** removed from systemd wants
- All files moved under `etc/calamares/` (was at root `calamares/`)

---

## 2025-05-17 — Build System Bootstrap

- **PKGBUILD** — multiple iterations finalizing calamares build config
- **`build-calamares`** — rewritten from scratch (35→13 line simplification)
- **`.gitignore`** — binary artifacts excluded

---

## 2025-04-29
- **`settings.conf`** — expanded with advanced/beginner/LUKS config variants
- **`unpackfs1/2.conf`** — dual-unpack setup

---

## 2025-04-27 — Initial Commit

- **Full Calamares config bootstrapped** (55 files, 2026 insertions)
  - Branding: `kiro/` theme with logo, stylesheet, language files, 9 slide images
  - Modules: all standard Calamares modules configured
  - Settings: beginner + advanced installer flows
  - PKGBUILD for custom Calamares build
