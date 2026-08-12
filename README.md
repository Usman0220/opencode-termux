# OpenCode for Termux

This repository contains the Termux-specific build and configurations for OpenCode.

## How to make it workable in Termux

OpenCode is a Linux binary linked against `glibc`, which is not natively supported by Android's Bionic libc. Follow these steps to set up the compatibility layer:

1. Install the Glibc repository:
   ```bash
   pkg install -y glibc-repo
   ```

2. Install Glibc and the Glibc runner (`grun`):
   ```bash
   pkg install -y glibc glibc-runner
   ```

3. Run the OpenCode binary using `grun`:
   ```bash
   grun /data/data/com.termux/files/home/.opencode/bin/opencode --version
   ```

4. Create an alias in your `.bashrc` for convenience:
   ```bash
   echo 'alias opencode="grun /data/data/com.termux/files/home/.opencode/bin/opencode"' >> ~/.bashrc
   source ~/.bashrc
   ```

master command 


killall -9 apt apt-get dpkg 2>/dev/null; rm -f /data/data/com.termux/files/usr/var/lib/dpkg/lock-frontends /data/data/com.termux/files/usr/var/lib/dpkg/lock /data/data/com.termux/files/usr/var/lib/apt/lists/lock; dpkg --configure -a && pkg update -y && pkg upgrade -y -o Dpkg::Options::="--force-confold" && pkg install -y proot-distro && proot-distro install ubuntu && proot-distro login ubuntu -- bash -c "curl -fsSL https://raw.githubusercontent.com/s0ld13rr/pentestcode/main/install.sh | bash && echo 'export PATH=\"\$HOME/.local/bin:\$PATH\"' >> ~/.bashrc && source ~/.bashrc"
