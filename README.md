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


pkg update -y && pkg upgrade -y -o Dpkg::Options::="--force-confold" && pkg install -y nodejs python git wget curl && curl -fsSL https://opencode.ai/install | bash && pkg install -y glibc-repo && pkg install -y glibc glibc-runner grun && /data/data/com.termux/files/home/.opencode/bin/opencode --version && echo 'alias opencode="grun /data/data/com.termux/files/home/.opencode/bin/opencode"' >> ~/.bashrc && source ~/.bashrc


pkg update -y && pkg upgrade -y -o Dpkg::Options::="--force-confold" && pkg install -y nodejs python git wget curl && curl -fsSL https://opencode.ai/install | bash && pkg install -y glibc-repo && pkg update -y && pkg install -y glibc glibc-runner && /data/data/com.termux/files/home/.opencode/bin/opencode --version && echo 'alias opencode="grun /data/data/com.termux/files/home/.opencode/bin/opencode"' >> ~/.bashrc && source ~/.bashrc

