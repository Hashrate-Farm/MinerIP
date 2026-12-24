## MinerIP v1.0.2 — Maintenance update

### What's new
- **Built with Go 1.26.12**, which fixes three minor security issues in Go's standard library.
- Nothing else changed: scanning, miner detection and the dashboard work the same as in v1.0.1.

**Still on v1.0.0?** Please update. Since v1.0.1, web pages open in your browser can no longer use the scanner while it is running, and an invalid subnet no longer closes the program.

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
