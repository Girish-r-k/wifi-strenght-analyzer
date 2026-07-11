# aetherguard

A lightweight macOS network diagnostic and security auditing tool. It scans your local subnet, checks the encryption status of your connected Wi-Fi network, and audits your default gateway for legacy or unencrypted admin ports.

The project runs a Flask backend to fetch network statistics and serves a glassmorphic dashboard interface in the browser.

## Getting Started

This tool is designed specifically for **macOS** because the Wi-Fi metrics parser relies on macOS-native diagnostic commands.

1. Navigate to the project directory:
   ```bash
   cd /Users/girish/Desktop/project/wifi_security_analyzer
   ```

2. Set up a virtual environment and install Flask:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install flask
   ```

3. Run the development server:
   ```bash
   python app.py
   ```

4. Open the web interface in your browser:
   [http://localhost:1111](http://localhost:1111)

## How it works

- **Non-Root Subnet Sweep:** Instead of using raw sockets (which require root/sudo access), the app spins up 254 threads to concurrently ping every IP address on your `/24` subnet. This populates your local system ARP cache in under 2 seconds. The backend then reads and parses the `arp -an` command output to map out active IP/MAC pairs and identify vendors.
- **Gateway Security Check:** Runs a fast TCP connection test (`socket.connect_ex`) against common administration ports (22, 23, 80, 443, 8080) on your gateway IP to warn if unencrypted protocols (like HTTP or Telnet) are left open.
- **Wi-Fi Diagnostics:** Regex-parses output from macOS's internal `airport` utility (`/System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport -I`) to report signal parameters (RSSI, SNR, Noise) and security types.
