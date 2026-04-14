# Automated Kali Linux "Everything" Lab (VMware)

This project provides an automated Vagrant configuration to deploy a full Kali Linux "Everything" installation. It is designed for offline research and comprehensive tool access.

## Technical Specifications
- **Box**: kalilinux/rolling
- **Metapackage**: kali-linux-everything
- **Desktop**: Xfce
- **Virtual Hardware**: Version 17 (optimized for modern host compatibility)

## Key Features & Fixes
- **Mouse & GUI Integration**: Uses Virtual Hardware Version 17 and `open-vm-tools-desktop` to resolve invisible or "stuck" cursor issues common in VMware environments.
- **Thin Provisioning**: Configured with dynamic disk allocation to prevent the 80GB+ installation from occupying all host storage immediately.
- **Automated Provisioning**: Zero-interaction setup including desktop environment and all Kali tools.

## Prerequisites
- VMware Workstation 17.x or VMware Player.
- Vagrant & Vagrant VMware Utility.
- Recommended: Minimum 50GB free space on the target drive.

## Usage
1. Clone the repository.
2. Define your external working directory in the Vagrantfile if necessary.
3. Launch the build:
   ```bash
   vagrant up
