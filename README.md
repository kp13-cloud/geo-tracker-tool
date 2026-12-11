# Geo-Tracker & Visitor Intelligence Tool

An educational security awareness and intelligence tool built with Python and Flask. It demonstrates how web applications capture visitor metadata (IP, User-Agent, timestamps) and request browser-based Geolocation permissions.

## Features

- **Local Web Server**: Built using Flask to host a lightweight verification page.
- **Visitor Metadata Logging**: Captures incoming public IPs, User-Agent strings, and precise timestamps, storing them securely in `visitor_logs.json`.
- **Browser Geolocation Prompt**: Requests high-accuracy GPS coordinates via HTML5 Geolocation API with user consent.
- **CLI Interface**: Colored terminal dashboard displaying live visitor requests as they occur.
- **Convenience Shortcuts**: Includes shell scripts for quick launching in Termux or Linux environments.

---

## Files Included

- `visitor_tracker.py`: Main Flask application and CLI dashboard.
- `location_shortcut.sh`: Bash script to launch the tracker quickly.
- `adb_pin_tool.py`: Additional security utility for testing ADB connectivity and lock screen mechanics.

---

## Disclaimer

> **WARNING:** This tool is created strictly for **educational purposes, security awareness, and authorized penetration testing**. Do not use this tool against targets without explicit prior written authorization. The author assumes no liability for misuse.

---

## Installation & Usage

### Prerequisites
Make sure you have Python 3 and pip installed.

```bash
git clone https://github.com/YOUR_USERNAME/geo-tracker-tool.git
cd geo-tracker-tool
pip install flask pyfiglet
```

### Running the Tool
```bash
python3 visitor_tracker.py
```

To expose it publicly for testing (e.g., via port forwarding or tunneling like Cloudflare Tunnels / ngrok):
```bash
# Example using cloudflare tunnel
cloudflared tunnel --url http://127.0.0.1:5000
```

---

## License
Educational Use Only. See code headers for details.
