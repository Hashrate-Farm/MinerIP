## MinerIP v1.0.1 — Security update

Recommended for everyone. Replace your old MinerIP.exe with this one.

### What's fixed
- **Other websites can no longer use the scanner.** While MinerIP was running, a web page open in your browser could start a scan, stop it, or close MinerIP, and with a DNS trick could read the list of miners it found. MinerIP now only answers its own dashboard.
- **An invalid subnet no longer crashes MinerIP.** Typing something that isn't an IP address now shows a message instead of closing the program.
- **Built with Go 1.26.11**, which includes the latest security fixes in Go's networking and TLS code.

Scanning, miner detection and the dashboard work the same as in v1.0.0.

### Features
- One-click subnet scan — miners appear in real time
- Identifies brand & model (Antminer, Whatsminer, Avalon, Bitaxe, IceRiver, Goldshell, and 20+ more)
- Shows live hashrate, temperature, fan speed, and power consumption
- Clean web UI opens automatically in your browser
- Single portable `.exe` — no installation required

### Download
1. Download **MinerIP.zip** below
2. Extract and run **MinerIP.exe**
3. A browser tab opens with the scanner UI
4. Click **Start Scan**

### Windows SmartScreen
This executable is unsigned, so Windows SmartScreen may show a warning. Click **"More info"** → **"Run anyway"**. The full source code is available for review in this repository.
