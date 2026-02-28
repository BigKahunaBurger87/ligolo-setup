# Ligolo-ng Setup Script

A simple bash script to automate the initial setup of the Ligolo-ng tunneling interface on Kali.

## Usage
1. Place this script in the same directory as your `proxy` binary.
2. Make it executable:
   ```bash
   chmod +x ligolo_setup.sh
   ```
3. Run it:
   ```bash
   ./ligolo_setup.sh
   ```

## What it does
1. Creates the `ligolo` TUN interface (if it doesn't exist).
2. Brings the interface UP.
3. Prints step-by-step instructions for the target agent and routing.
4. Optionally starts the proxy listener.
