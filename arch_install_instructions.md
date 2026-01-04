Here is your comprehensive installation guide. I have expanded the explanations to detail exactly **why** we are doing each step and **how** the specific commands and flags function.

You can save this as `arch_install_guide.md`.

---

# Arch Linux Installation Guide: Mini PC (Intel/NVMe + SATA)

**Target Hardware:**

* **System:** Mini PC (Intel CPU)
* **OS Drive (/dev/sdb):** NVMe (~1TB)
* **Data Drive (/dev/sda):** SATA SSD (~450GB)
* **Bootloader:** systemd-boot
* **Shell:** Zsh

---

## Phase 1: Disk Partitioning

We need to define the structure of the drives before we can store data on them.

### 1. Prepare the NVMe Drive (OS)

**Why:** The NVMe is your fastest drive, so it will hold the OS. We use GPT (GUID Partition Table) because it is the modern standard for UEFI systems.
**How:** `gdisk` is a specialized interactive tool for GPT disks.

```bash
gdisk /dev/sdb

```

* **`o`**: Creates a new, empty **GPT** partition table (wiping old data).
* **Partition 1 (EFI System):**
* `n` (New) -> Enter (Default #) -> Enter (Default Start) -> `+1G` (Size).
* Code `EF00`: Defines this as the **EFI System Partition** so the motherboard knows to look here for bootloaders.


* **Partition 2 (Root Filesystem):**
* `n` -> Enter -> Enter -> Enter (Default End/Full Size).
* Code `8300`: Defines this as a standard **Linux Filesystem**.


* **`w`**: Writes these changes to the physical disk.

### 2. Prepare the SATA SSD (Data)

**Why:** This drive is for bulk storage. We only need a single partition taking up the whole drive.
**How:** We use `echo` to pipe a script of keystrokes directly into `fdisk`, automating the manual process.

```bash
echo -e "o\nn\np\n1\n\n\nw" | fdisk /dev/sda

```

* **`echo -e`**: Tells the system to interpret `\n` as the "Enter" key.
* **`|` (Pipe)**: Takes the text on the left and feeds it into the command on the right (`fdisk`).
* **The sequence:** Create table (`o`), New partition (`n`), Primary (`p`), Partition 1 (`1`), Default size (`\n\n`), Write (`w`).

---

## Phase 2: Formatting & Mounting

We need to put a file system on the partitions and then attach them to the directory tree.

### 1. Format the Partitions

**Why:** Raw partitions cannot store files. They need a filesystem structure (like lines in a notebook).

```bash
# Format EFI as FAT32
mkfs.fat -F 32 /dev/sdb1

```

* **Why FAT32?** The UEFI specification *requires* the boot partition to be FAT32. It cannot read Linux formats like ext4.

```bash
# Format Root (OS) as ext4
mkfs.ext4 /dev/sdb2

# Format Data (SSD) as ext4
mkfs.ext4 /dev/sda1

```

* **Why ext4?** It is the standard, stable Linux filesystem that supports permissions and journaling (prevents corruption during crashes).

### 2. Mount the Filesystems

**Why:** Linux views all storage as a single tree of folders starting at `/`. We must "graft" your drives onto this tree.
**How:** We mount to `/mnt` (a temporary workspace) for the installation.

```bash
# 1. Mount Root (The foundation)
mount /dev/sdb2 /mnt

# 2. Mount Boot (The entry point)
mount --mkdir /dev/sdb1 /mnt/boot

```

* **`--mkdir`**: A convenience flag that creates the folder `/mnt/boot` and mounts the drive in one step.

```bash
# 3. Mount Data (The extra storage)
mkdir /mnt/data && mount /dev/sda1 /mnt/data

```

* **`&&`**: The "AND" operator. It runs the `mount` command **only if** the `mkdir` command succeeds. This prevents errors.

---

## Phase 3: Base Installation

We install the core OS files onto the mounted drives.

### 1. Update Keyring

**Why:** Package developers sign their work with digital keys. If your USB stick is old, it won't recognize the new keys used by the servers, causing "Corrupt Package" errors.

```bash
pacman -Sy archlinux-keyring

```

* **`-Sy`**: Syncs the database (`y`) and installs the package (`S`).

### 2. Install Essentials

**Why:** These are the bricks and mortar of the OS.

```bash
pacstrap -K /mnt base linux linux-firmware nano vim intel-ucode

```

* **`pacstrap`**: A script that installs packages into a mounted directory (`/mnt`) rather than the current live system.
* **`linux-firmware`**: Drivers for hardware (Wi-Fi, etc.).
* **`intel-ucode`**: Essential CPU stability patches for Intel processors.

### 3. Generate Fstab

**Why:** The computer "forgets" mounts when it reboots. The `fstab` (File System Table) file tells it what drives to mount automatically at startup.

```bash
genfstab -U /mnt > /mnt/etc/fstab

```

* **`-U`**: Uses **UUIDs** (e.g., `a1b2-c3d4`) instead of device names (`/dev/sda`). UUIDs never change, even if you swap drive cables.
* **`>`**: Overwrites the target file with the output.

---

## Phase 4: System Configuration (Chroot)

We now "enter" the new system to configure it from the inside.

### 1. Enter the Environment

**Why:** We want to run commands *as if* we were booted into the NVMe drive.

```bash
arch-chroot /mnt

```

### 2. Network Manager

**Why:** This tool manages Wi-Fi and Ethernet automatically.

```bash
pacman -S networkmanager
systemctl enable NetworkManager

```

* **`systemctl enable`**: Tells the initialization system (systemd) to start this background service automatically on every boot.

### 3. Time & Localization

**Why:** Ensures clocks and text encoding are correct.

```bash
# Set Timezone
ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
hwclock --systohc

```

* **`ln -sf`**: Creates a **S**ymbolic link (shortcut) pointing `/etc/localtime` to your specific timezone file.
* **`--systohc`**: Sets the hardware clock (on the motherboard) to match the system time.

```bash
# Generate Locale
vim /etc/locale.gen  # (Uncomment 'en_US.UTF-8 UTF-8')
locale-gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf

```

### 4. Hostname & Security

**Why:** Naming the computer and securing the boot partition.

```bash
echo "harch" > /etc/hostname

```

**Fixing Boot Permissions:**
The FAT32 boot partition is readable by everyone by default. We lock it down.

* Edit `/etc/fstab`.
* Find the `/boot` line.
* Add `,umask=0077` to the options.
* **How it works:** `0077` is an octal mask that subtracts permissions. It means "User gets full access; Group gets Zero; Others get Zero."

---

## Phase 5: Bootloader (systemd-boot)

We configure the software that loads the Linux Kernel.

### 1. Install Bootloader

**Why:** Puts the necessary `.efi` binaries onto the EFI partition.

```bash
bootctl install

```

### 2. Configure Loader (Global Settings)

**Why:** Sets the menu timeout and default selection.
Edit: `/boot/loader/loader.conf`

```text
default      arch.conf
timeout      3
console-mode max
editor       no

```

### 3. Configure Entry (The Specific OS)

**Why:** Tells the bootloader precisely where the Kernel and Root Filesystem are.

**Step A: Generate the UUID line**
We use command substitution to grab the ID of `/dev/sdb2` so we don't have to type it.

```bash
echo "options root=PARTUUID=$(blkid -s PARTUUID -o value /dev/sdb2) rw" > /boot/loader/entries/arch.conf

```

* **`$(...)`**: Runs the command inside first, then pastes the result into the `echo` command.
* **`blkid`**: A tool that locates/identifies block devices (drives).

**Step B: Add the Kernel Images**
Edit `/boot/loader/entries/arch.conf` and add the top 4 lines:

```text
title   Arch Linux
linux   /vmlinuz-linux
initrd  /intel-ucode.img
initrd  /initramfs-linux.img
options root=PARTUUID=... (Keep the generated line here)

```

* **Crucial Order:** `intel-ucode.img` **MUST** come before `initramfs-linux.img`. The CPU needs to be patched before the OS loads drivers.

---

## Phase 6: User & Software Setup

### 1. Install Utilities

**Why:** Setting up a comfortable environment before rebooting.

```bash
pacman -S sudo openssh git man-db zsh zsh-completions curl wget rsync unzip htop

```

### 2. Enable Remote Access (SSH)

**Why:** Allows you to control the Mini PC from another computer immediately after boot.

```bash
systemctl enable sshd

```

### 3. Create User

**Why:** Running as root is dangerous. We create a standard user with admin privileges.

```bash
useradd -m -G wheel -s /bin/zsh your_username
passwd your_username

```

* **`-m`**: Creates `/home/your_username`.
* **`-G wheel`**: Adds user to the 'wheel' group (admins).
* **`-s`**: Sets Zsh as the default shell.

### 4. Grant Sudo Privileges

**Why:** The 'wheel' group exists, but `sudo` doesn't trust it yet.
**How:** We use `visudo`, which checks for syntax errors before saving.

```bash
EDITOR=vim visudo

```

* Uncomment: `%wheel ALL=(ALL:ALL) ALL`

---

## Phase 7: Finalization

### 1. Clean Up and Reboot

**Why:** Ensures all data is flushed from RAM to disk and filesystems are closed safely.

```bash
exit                # Leave the chroot environment
umount -R /mnt      # Recursively unmount everything in /mnt
reboot              # Restart the machine

```

### 2. Post-Reboot

Login as your new user. Install **Oh My Zsh**:

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

```
